# DATABASE.md — Selaras
### Skema Database, RLS Policy, & Konvensi Query

**Versi:** 1.0  
**Tanggal:** Juni 2026  
**Dibaca oleh:** Developer, AI coding tools (Cline, Claude, dll.)

> ⚠️ Dokumen ini adalah **sumber kebenaran database**. Semua perubahan skema harus diupdate di sini sebelum diimplementasi. Selalu gunakan UUID sebagai primary key. Semua tabel wajib punya RLS enabled.

---

## 1. Ringkasan Tabel

| Tabel | Deskripsi | RLS |
|---|---|---|
| `profiles` | Data profil user (extend auth.users) | ✅ |
| `couples` | Data pasangan / relasi dua user | ✅ |
| `couple_members` | Junction table user ↔ couple | ✅ |
| `wedding_budgets` | Target total budget pernikahan per couple | ✅ |
| `wedding_budget_categories` | Kategori budget pernikahan default + custom | ✅ |
| `wedding_budget_items` | Item pengeluaran pernikahan per kategori | ✅ |
| `financial_checks` | Ringkasan kondisi finansial pasangan per bulan | ✅ |
| `journal_entries` | Entri jurnal pasangan | ✅ |
| `topics` | Topik diskusi pasangan | ✅ |
| `topic_responses` | Jawaban masing-masing partner per topik | ✅ |
| `shared_financial_plans` | Rencana finansial bersama dan catatan kesepakatan pasangan | ✅ |
| `checkins` | Daily / weekly check-in pasangan | ✅ |

---

## 2. Konvensi Global

### 2.1 Kolom Standar

Setiap tabel wajib memiliki kolom berikut:

```sql
id          UUID    DEFAULT gen_random_uuid() PRIMARY KEY
created_at  TIMESTAMPTZ DEFAULT now() NOT NULL
updated_at  TIMESTAMPTZ DEFAULT now() NOT NULL
deleted_at  TIMESTAMPTZ DEFAULT NULL  -- soft delete, NULL = aktif
```

### 2.2 Soft Delete

- **Tidak ada hard delete** untuk data milik user.
- Query selalu filter `deleted_at IS NULL` kecuali untuk keperluan admin/audit.
- Composable `deleteWeddingBudgetItem` dan sejenisnya hanya mengisi `deleted_at`, tidak menjalankan `DELETE`.

### 2.3 Trigger `updated_at`

Pasang trigger berikut di semua tabel:

```sql
CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = now();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Pasang ke setiap tabel, contoh:
CREATE TRIGGER trg_wedding_budget_items_updated_at
BEFORE UPDATE ON wedding_budget_items
FOR EACH ROW EXECUTE FUNCTION update_updated_at();
```

### 2.4 Foreign Key ke `auth.users`

Kolom yang merujuk ke user Supabase menggunakan:

```sql
user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE
```

---

## 3. Skema Tabel

### 3.1 `profiles`

Extend data dari `auth.users`. Dibuat otomatis via trigger saat user sign up.

```sql
CREATE TABLE profiles (
  id          UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  display_name  TEXT,
  avatar_url    TEXT,
  created_at  TIMESTAMPTZ DEFAULT now() NOT NULL,
  updated_at  TIMESTAMPTZ DEFAULT now() NOT NULL
);
```

**Trigger otomatis buat profil saat sign up:**

```sql
CREATE OR REPLACE FUNCTION handle_new_user()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO profiles (id, display_name, avatar_url)
  VALUES (
    NEW.id,
    NEW.raw_user_meta_data->>'full_name',
    NEW.raw_user_meta_data->>'avatar_url'
  );
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

CREATE TRIGGER trg_on_auth_user_created
AFTER INSERT ON auth.users
FOR EACH ROW EXECUTE FUNCTION handle_new_user();
```

---

### 3.2 `couples`

Satu baris = satu pasangan. Dibuat saat user mengundang partner.

```sql
CREATE TABLE couples (
  id          UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  name        TEXT,                          -- nama pasangan opsional, e.g. "Dika & Rara"
  invite_code TEXT UNIQUE,                   -- kode unik untuk undang partner
  is_active   BOOLEAN DEFAULT true,
  created_at  TIMESTAMPTZ DEFAULT now() NOT NULL,
  updated_at  TIMESTAMPTZ DEFAULT now() NOT NULL,
  deleted_at  TIMESTAMPTZ DEFAULT NULL
);
```

---

### 3.3 `couple_members`

Junction table yang menghubungkan user ke couple. Satu couple maksimal 2 member.

```sql
CREATE TABLE couple_members (
  id         UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  couple_id  UUID NOT NULL REFERENCES couples(id) ON DELETE CASCADE,
  user_id    UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  role       TEXT DEFAULT 'member' CHECK (role IN ('owner', 'member')),
  joined_at  TIMESTAMPTZ DEFAULT now() NOT NULL,
  UNIQUE (couple_id, user_id)
);
```

**Index:**

```sql
CREATE INDEX idx_couple_members_user_id ON couple_members(user_id);
CREATE INDEX idx_couple_members_couple_id ON couple_members(couple_id);
```

---

### 3.4 `wedding_budgets`

Target total budget pernikahan untuk satu couple. Satu couple hanya memiliki satu target aktif.

```sql
CREATE TABLE wedding_budgets (
  id            UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  couple_id     UUID NOT NULL REFERENCES couples(id) ON DELETE CASCADE,
  target_amount NUMERIC(15, 2) NOT NULL CHECK (target_amount >= 0),
  created_at    TIMESTAMPTZ DEFAULT now() NOT NULL,
  updated_at    TIMESTAMPTZ DEFAULT now() NOT NULL,
  deleted_at    TIMESTAMPTZ DEFAULT NULL,
  UNIQUE (couple_id)
);
```

**Index:**

```sql
CREATE INDEX idx_wedding_budgets_couple_id ON wedding_budgets(couple_id);
```

---

### 3.5 `wedding_budget_categories`

Kategori budget pernikahan. Kategori default menggunakan `couple_id = NULL`, kategori custom menggunakan `couple_id` couple terkait.

```sql
CREATE TABLE wedding_budget_categories (
  id          UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  couple_id   UUID REFERENCES couples(id) ON DELETE CASCADE,
  name        TEXT NOT NULL,
  icon        TEXT,
  is_default  BOOLEAN DEFAULT false,
  created_at  TIMESTAMPTZ DEFAULT now() NOT NULL,
  updated_at  TIMESTAMPTZ DEFAULT now() NOT NULL,
  deleted_at  TIMESTAMPTZ DEFAULT NULL
);
```

**Data default (seed):**

```sql
INSERT INTO wedding_budget_categories (name, is_default) VALUES
  ('Venue', true),
  ('Catering', true),
  ('Dokumentasi', true),
  ('Busana', true),
  ('Dekorasi', true),
  ('Hiburan', true),
  ('Lain-lain', true);
```

**Index:**

```sql
CREATE INDEX idx_wedding_budget_categories_couple_id ON wedding_budget_categories(couple_id);
```

---

### 3.6 `wedding_budget_items`

Item pengeluaran wedding per couple dan per kategori.

```sql
CREATE TABLE wedding_budget_items (
  id           UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  couple_id    UUID NOT NULL REFERENCES couples(id) ON DELETE CASCADE,
  created_by   UUID NOT NULL REFERENCES auth.users(id),
  category_id  UUID REFERENCES wedding_budget_categories(id),
  title        TEXT NOT NULL,
  amount       NUMERIC(15, 2) NOT NULL CHECK (amount > 0),
  status       TEXT NOT NULL CHECK (status IN ('planned', 'booked', 'paid')),
  vendor       TEXT,
  notes        TEXT,
  created_at   TIMESTAMPTZ DEFAULT now() NOT NULL,
  updated_at   TIMESTAMPTZ DEFAULT now() NOT NULL,
  deleted_at   TIMESTAMPTZ DEFAULT NULL
);
```

**Index:**

```sql
CREATE INDEX idx_wedding_budget_items_couple_id ON wedding_budget_items(couple_id);
CREATE INDEX idx_wedding_budget_items_category ON wedding_budget_items(category_id);
CREATE INDEX idx_wedding_budget_items_status ON wedding_budget_items(couple_id, status);
```

---

### 3.7 `financial_checks`

Ringkasan kondisi finansial pasangan yang diisi manual satu kali setiap bulan. Tidak ada pencatatan transaksi harian di Selaras.

```sql
CREATE TABLE financial_checks (
  id                UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  couple_id         UUID NOT NULL REFERENCES couples(id) ON DELETE CASCADE,
  created_by        UUID NOT NULL REFERENCES auth.users(id),
  month             DATE NOT NULL,
  total_income      NUMERIC(15, 2) DEFAULT 0 CHECK (total_income >= 0),
  total_expense     NUMERIC(15, 2) DEFAULT 0 CHECK (total_expense >= 0),
  total_savings     NUMERIC(15, 2) DEFAULT 0 CHECK (total_savings >= 0),
  total_obligations NUMERIC(15, 2) DEFAULT 0 CHECK (total_obligations >= 0),
  notes             TEXT,
  created_at        TIMESTAMPTZ DEFAULT now() NOT NULL,
  updated_at        TIMESTAMPTZ DEFAULT now() NOT NULL,
  deleted_at        TIMESTAMPTZ DEFAULT NULL,
  UNIQUE (couple_id, month)
);
```

**Index:**

```sql
CREATE INDEX idx_financial_checks_couple_month ON financial_checks(couple_id, month DESC);
```

**Kalkulasi di aplikasi:**

```javascript
const surplus = totalIncome - totalExpense - totalObligations
```

Jangan simpan nilai surplus dalam tabel karena nilainya dapat dihitung dari data sumber.

---

### 3.8 `journal_entries`

Entri jurnal bersama pasangan. Bisa ditulis oleh salah satu atau keduanya.

```sql
CREATE TABLE journal_entries (
  id          UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  couple_id   UUID NOT NULL REFERENCES couples(id) ON DELETE CASCADE,
  created_by  UUID NOT NULL REFERENCES auth.users(id),
  title       TEXT,
  content     TEXT NOT NULL,
  mood        TEXT CHECK (mood IN ('happy', 'sad', 'neutral', 'excited', 'anxious', 'grateful')),
  is_private  BOOLEAN DEFAULT false,  -- true = hanya bisa dilihat sendiri
  created_at  TIMESTAMPTZ DEFAULT now() NOT NULL,
  updated_at  TIMESTAMPTZ DEFAULT now() NOT NULL,
  deleted_at  TIMESTAMPTZ DEFAULT NULL
);
```

**Index:**

```sql
CREATE INDEX idx_journal_entries_couple_id ON journal_entries(couple_id, created_at DESC);
CREATE INDEX idx_journal_entries_created_by ON journal_entries(created_by);
```

---

### 3.9 `topics`

Topik diskusi yang bisa dibuka pasangan — bisa dari bank topik default atau custom.

```sql
CREATE TABLE topics (
  id          UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  couple_id   UUID REFERENCES couples(id) ON DELETE CASCADE,  -- NULL = topik default/global
  title       TEXT NOT NULL,
  description TEXT,
  category    TEXT,              -- e.g. "keuangan", "masa depan", "hubungan"
  is_default  BOOLEAN DEFAULT false,
  status      TEXT DEFAULT 'open' CHECK (status IN ('open', 'discussed', 'archived')),
  opened_at   TIMESTAMPTZ,       -- kapan couple ini mulai topik ini
  created_at  TIMESTAMPTZ DEFAULT now() NOT NULL,
  updated_at  TIMESTAMPTZ DEFAULT now() NOT NULL,
  deleted_at  TIMESTAMPTZ DEFAULT NULL
);
```

---

### 3.10 `topic_responses`

Jawaban / respons masing-masing partner terhadap sebuah topik.

```sql
CREATE TABLE topic_responses (
  id         UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  topic_id   UUID NOT NULL REFERENCES topics(id) ON DELETE CASCADE,
  couple_id  UUID NOT NULL REFERENCES couples(id) ON DELETE CASCADE,
  user_id    UUID NOT NULL REFERENCES auth.users(id),
  response   TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now() NOT NULL,
  updated_at TIMESTAMPTZ DEFAULT now() NOT NULL,
  deleted_at TIMESTAMPTZ DEFAULT NULL,
  UNIQUE (topic_id, user_id)    -- satu user satu respons per topik
);
```

**Index:**

```sql
CREATE INDEX idx_topic_responses_topic_id ON topic_responses(topic_id);
CREATE INDEX idx_topic_responses_couple_id ON topic_responses(couple_id);
```

---

### 3.11 `shared_financial_plans`

Rencana finansial bersama yang dipakai Selaras untuk mencatat prioritas, status diskusi, dan kesepakatan pasangan. Selaras tidak menyimpan transaksi, kontribusi tabungan, atau progres goal detail.

```sql
CREATE TABLE shared_financial_plans (
  id                UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  couple_id         UUID NOT NULL REFERENCES couples(id) ON DELETE CASCADE,
  created_by        UUID NOT NULL REFERENCES auth.users(id),
  title             TEXT NOT NULL,
  description       TEXT,
  priority          TEXT DEFAULT 'medium'
                    CHECK (priority IN ('low', 'medium', 'high')),
  target_date       DATE,
  discussion_status TEXT DEFAULT 'discussing'
                    CHECK (discussion_status IN ('discussing', 'agreed', 'paused')),
  notes             TEXT,
  created_at        TIMESTAMPTZ DEFAULT now() NOT NULL,
  updated_at        TIMESTAMPTZ DEFAULT now() NOT NULL,
  deleted_at        TIMESTAMPTZ DEFAULT NULL
);
```

**Index:**

```sql
CREATE INDEX idx_shared_financial_plans_couple_id
  ON shared_financial_plans(couple_id);

CREATE INDEX idx_shared_financial_plans_status
  ON shared_financial_plans(couple_id, discussion_status);
```

---

### 3.12 `checkins`

Daily atau weekly check-in kondisi pasangan.

```sql
CREATE TABLE checkins (
  id            UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  couple_id     UUID NOT NULL REFERENCES couples(id) ON DELETE CASCADE,
  user_id       UUID NOT NULL REFERENCES auth.users(id),
  mood_score    INTEGER NOT NULL CHECK (mood_score BETWEEN 1 AND 5),
  energy_score  INTEGER CHECK (energy_score BETWEEN 1 AND 5),
  note          TEXT,
  checkin_date  DATE NOT NULL DEFAULT CURRENT_DATE,
  created_at    TIMESTAMPTZ DEFAULT now() NOT NULL,
  updated_at    TIMESTAMPTZ DEFAULT now() NOT NULL,
  UNIQUE (couple_id, user_id, checkin_date)  -- satu check-in per user per hari
);
```

**Index:**

```sql
CREATE INDEX idx_checkins_couple_id ON checkins(couple_id, checkin_date DESC);
```

---

---

## 4. Row Level Security (RLS)

> Semua tabel wajib RLS enabled. User hanya bisa akses data couple-nya sendiri.

### 4.1 Helper Function

```sql
-- Cek apakah current user adalah member dari couple tertentu
CREATE OR REPLACE FUNCTION is_couple_member(p_couple_id UUID)
RETURNS BOOLEAN AS $$
  SELECT EXISTS (
    SELECT 1 FROM couple_members
    WHERE couple_id = p_couple_id
    AND user_id = auth.uid()
  );
$$ LANGUAGE sql SECURITY DEFINER STABLE;
```

### 4.2 `profiles` — RLS

```sql
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;

-- User hanya bisa lihat & edit profil sendiri
CREATE POLICY "profiles_select_own"
  ON profiles FOR SELECT
  USING (id = auth.uid());

CREATE POLICY "profiles_update_own"
  ON profiles FOR UPDATE
  USING (id = auth.uid());
```

### 4.3 `couples` — RLS

```sql
ALTER TABLE couples ENABLE ROW LEVEL SECURITY;

CREATE POLICY "couples_select_member"
  ON couples FOR SELECT
  USING (is_couple_member(id));

CREATE POLICY "couples_insert_authenticated"
  ON couples FOR INSERT
  WITH CHECK (auth.uid() IS NOT NULL);

CREATE POLICY "couples_update_member"
  ON couples FOR UPDATE
  USING (is_couple_member(id));
```

### 4.4 `couple_members` — RLS

```sql
ALTER TABLE couple_members ENABLE ROW LEVEL SECURITY;

CREATE POLICY "couple_members_select"
  ON couple_members FOR SELECT
  USING (is_couple_member(couple_id));

CREATE POLICY "couple_members_insert_self"
  ON couple_members FOR INSERT
  WITH CHECK (user_id = auth.uid());
```

### 4.5 Pola Umum untuk Tabel Couple-Scoped

Tabel dengan kolom `couple_id` (`wedding_budgets`, `wedding_budget_items`, `financial_checks`, `journal_entries`, `topics`, `topic_responses`, `shared_financial_plans`, `checkins`, `wedding_budget_categories`) menggunakan pola RLS berikut:

```sql
-- Contoh untuk wedding_budget_items (terapkan pola sama ke tabel lain)
ALTER TABLE wedding_budget_items ENABLE ROW LEVEL SECURITY;

CREATE POLICY "wedding_budget_items_select"
  ON wedding_budget_items FOR SELECT
  USING (is_couple_member(couple_id) AND deleted_at IS NULL);

CREATE POLICY "wedding_budget_items_insert"
  ON wedding_budget_items FOR INSERT
  WITH CHECK (is_couple_member(couple_id));

CREATE POLICY "wedding_budget_items_update"
  ON wedding_budget_items FOR UPDATE
  USING (is_couple_member(couple_id));

-- Tidak ada policy DELETE — gunakan soft delete
```

> **Catatan:** Policy `SELECT` selalu sertakan `deleted_at IS NULL` untuk otomatis filter data terhapus.

Untuk `wedding_budget_categories`, policy `SELECT` perlu mengizinkan kategori default:

```sql
USING ((couple_id IS NULL OR is_couple_member(couple_id)) AND deleted_at IS NULL)
```

Policy `INSERT` dan `UPDATE` tetap wajib membatasi data custom ke `couple_id` milik pasangan. Tidak ada policy `DELETE` untuk seluruh tabel baru.

---

## 5. Query Patterns

### 5.1 Ambil couple_id dari user yang login

Selalu fetch `couple_id` via `couple_members` — jangan hardcode di client:

```javascript
// composables/useCouple.js
async function getCoupleByUser(userId) {
  return await supabase
    .from('couple_members')
    .select('couple_id, role, couples(*)')
    .eq('user_id', userId)
    .maybeSingle()
}
```

### 5.2 Query dengan soft delete filter

Soft delete filter **sudah di-handle RLS** (policy SELECT sudah include `deleted_at IS NULL`), tapi tetap sertakan di query sebagai defense-in-depth:

```javascript
async function getWeddingBudgetItems(coupleId) {
  return await supabase
    .from('wedding_budget_items')
    .select('*, wedding_budget_categories(name, icon)')
    .eq('couple_id', coupleId)
    .is('deleted_at', null)
    .order('created_at', { ascending: false })
}
```

### 5.3 Soft delete

```javascript
async function deleteWeddingBudgetItem(id) {
  return await supabase
    .from('wedding_budget_items')
    .update({ deleted_at: new Date().toISOString() })
    .eq('id', id)
}
```

### 5.4 Ringkasan wedding budget

```javascript
async function getWeddingBudgetSummary(coupleId) {
  return await supabase
    .from('wedding_budget_items')
    .select('status, amount')
    .eq('couple_id', coupleId)
    .is('deleted_at', null)
}
// Hitung total planned, total paid, dan sisa budget di aplikasi
```

### 5.5 Ambil Financial Check bulan aktif

```javascript
async function getFinancialCheck(coupleId, month) {
  return await supabase
    .from('financial_checks')
    .select('*')
    .eq('couple_id', coupleId)
    .eq('month', month)
    .maybeSingle()
}
```

### 5.6 Check membership sebelum insert

Jangan percaya input `couple_id` dari client — validasi via RLS sudah cukup, tapi composable tetap wajib pass `couple_id` yang berasal dari store, bukan dari user input.

```javascript
// ✅ BENAR — couple_id dari store (hasil fetch dari couple_members)
async function createWeddingBudgetItem(payload) {
  const coupleId = coupleStore.coupleId  // dari Pinia store
  return await supabase
    .from('wedding_budget_items')
    .insert({ ...payload, couple_id: coupleId, created_by: authStore.userId })
    .select()
    .single()
}
```

---

## 6. Realtime — Channel & Filter

Referensi naming convention dari PROJECT.md:

| Channel | Tabel | Filter |
|---|---|---|
| `couple:{id}:wedding-budget` | `wedding_budgets`, `wedding_budget_categories`, `wedding_budget_items` | `couple_id=eq.{id}` |
| `couple:{id}:financial-check` | `financial_checks` | `couple_id=eq.{id}` |
| `couple:{id}:journal` | `journal_entries` | `couple_id=eq.{id}` |
| `couple:{id}:topics` | `topics`, `topic_responses` | `couple_id=eq.{id}` |
| `couple:{id}:financial-plans` | `shared_financial_plans` | `couple_id=eq.{id}` |
| `couple:{id}:checkins` | `checkins` | `couple_id=eq.{id}` |

> Realtime hanya subscribe ke event `INSERT`, `UPDATE`, `DELETE` — soft delete akan muncul sebagai event `UPDATE` (kolom `deleted_at` berubah). Handle di `handleRealtimeEvent` dengan filter `payload.new.deleted_at !== null` untuk remove dari local state.

---

## 7. Migration & Versioning

### 7.1 Urutan Migration

Jalankan SQL berikut secara berurutan di Supabase SQL Editor:

```
001_create_profiles.sql
002_create_couples.sql
003_create_couple_members.sql
004_create_wedding_budgets.sql
005_create_wedding_budget_categories.sql
006_create_wedding_budget_items.sql
007_create_financial_checks.sql
008_create_journal_entries.sql
009_create_topics.sql
010_create_topic_responses.sql
011_create_shared_financial_plans.sql
012_create_checkins.sql
013_rls_policies.sql
014_seed_wedding_budget_categories.sql
015_triggers.sql
```

### 7.2 Naming File Migration

```
{nomor_urut}_{aksi}_{nama_tabel}.sql

Contoh:
016_add_energy_score_to_checkins.sql
017_add_index_journal_entries_mood.sql
```

---

## 8. ERD Ringkas

```
auth.users
  └─ profiles (1:1)
  └─ couple_members (1:N)
        └─ couples (N:M via couple_members)
              ├─ wedding_budgets (1:1)
              ├─ wedding_budget_categories (1:N, bisa NULL untuk default)
              ├─ wedding_budget_items (1:N) → wedding_budget_categories
              ├─ financial_checks (1:N, unik per month)
              ├─ journal_entries (1:N)
              ├─ topics (1:N, bisa NULL untuk default)
              │     └─ topic_responses (1:N per topic per user)
              ├─ shared_financial_plans (1:N)
              └─ checkins (1:N per user per date)
```

---

## 9. Checklist Sebelum Deploy

- [ ] Semua tabel punya `ENABLE ROW LEVEL SECURITY`
- [ ] Semua tabel punya trigger `update_updated_at`
- [ ] Tidak ada query tanpa filter `couple_id` untuk couple-scoped data
- [ ] Seed data `wedding_budget_categories` sudah dijalankan
- [ ] Function `is_couple_member` sudah dibuat
- [ ] Trigger `handle_new_user` untuk auto-create profile sudah aktif
- [ ] Semua kolom `amount` bertipe `NUMERIC(15, 2)`, bukan `FLOAT`
- [ ] Tidak ada kolom password atau secret tersimpan di tabel custom

---

*Dokumen ini wajib di-paste ke konteks AI coding tools di awal setiap sesi development, bersama PROJECT.md.*
