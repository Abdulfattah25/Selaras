# PROJECT.md — Selaras
### Technical Specification & Architecture Guide

**Versi:** 1.0  
**Tanggal:** Juni 2026  
**Dibaca oleh:** Developer, AI coding tools (Cline, Claude, dll.)

> ⚠️ Dokumen ini adalah **sumber kebenaran teknis**. Setiap keputusan arsitektur, konvensi, dan pattern yang digunakan dalam proyek ini didefinisikan di sini. Jangan membuat keputusan teknis yang bertentangan dengan dokumen ini tanpa memperbarui dokumen terlebih dahulu.

---

## 1. Tech Stack

| Layer | Teknologi | Versi | Keterangan |
|---|---|---|---|
| **Framework** | Vue 3 | ^3.4 | Composition API only, tidak pakai Options API |
| **Build Tool** | Vite | ^5.x | |
| **Styling** | Tailwind CSS | ^3.x | Utility-first, tidak pakai custom CSS kecuali terpaksa |
| **State Management** | Pinia | ^2.x | Centralized store, tidak pakai Vuex |
| **Routing** | Vue Router | ^4.x | Hash mode untuk PWA compatibility |
| **PWA** | vite-plugin-pwa + Workbox | latest | Cache-only strategy (basic offline) |
| **Backend** | Supabase | latest JS SDK | PostgreSQL + Auth + Realtime + Storage |
| **Auth** | Supabase Auth | — | Google OAuth + Magic Link |
| **Hosting** | Netlify | — | Auto-deploy dari main branch |
| **Language** | JavaScript | ES2022+ | Tidak pakai TypeScript untuk kecepatan MVP |
| **Package Manager** | npm | — | Tidak pakai yarn atau pnpm |

---

## 2. Struktur Folder

```
selaras/
├── docs/
│   ├── PRD.md
│   ├── PROJECT.md
│   ├── DATABASE.md
│   └── FEATURES.md
├── public/
│   ├── icons/
│   └── manifest.webmanifest
├── src/
│   ├── assets/
│   ├── components/
│   │   ├── common/           # Button, Input, Modal, dll.
│   │   ├── wedding-budget/
│   │   ├── financial-check/
│   │   ├── financial-plans/
│   │   ├── journal/
│   │   ├── topics/
│   │   └── checkin/
│   ├── composables/
│   │   ├── useCouple.js
│   │   ├── useWeddingBudget.js
│   │   ├── useFinancialCheck.js
│   │   ├── useJournal.js
│   │   ├── useTopics.js
│   │   ├── useFinancialPlans.js
│   │   └── useAuth.js
│   ├── layouts/
│   │   ├── AppLayout.vue
│   │   └── AuthLayout.vue
│   ├── pages/
│   │   ├── auth/
│   │   ├── dashboard/
│   │   ├── topics/
│   │   ├── journal/
│   │   ├── wedding-budget/
│   │   ├── financial-check/
│   │   ├── financial-plans/
│   │   └── settings/
│   ├── router/
│   │   └── index.js
│   ├── stores/
│   │   ├── auth.js
│   │   ├── couple.js
│   │   ├── weddingBudget.js
│   │   ├── financialCheck.js
│   │   ├── journal.js
│   │   ├── topics.js
│   │   └── financialPlans.js
│   ├── lib/
│   │   ├── supabase.js       # Supabase client singleton
│   │   ├── realtime.js       # Realtime subscription manager
│   │   └── constants.js
│   ├── utils/
│   │   ├── formatters.js
│   │   └── helpers.js
│   ├── App.vue
│   └── main.js
├── .env.example
├── vite.config.js
└── tailwind.config.js
```

---

## 3. Arsitektur & Data Flow

### 3.1 Prinsip Utama

```
Pages         → orchestrate saja, tidak pegang business logic
Pinia Stores  → source of truth untuk semua state
Composables   → wrapper untuk Supabase calls, dipanggil dari stores
Supabase      → database, auth, realtime, storage
```

### 3.2 Flow Data Normal

```
User Action (komponen)
  → memanggil action di Pinia Store
    → Store memanggil composable
      → Composable memanggil Supabase
        → Response update state di Store
          → Komponen re-render otomatis
```

### 3.3 Flow Realtime

```
Supabase Realtime (server event)
  → realtime.js menangkap event
    → Memanggil action di store terkait
      → Store update state
        → Komponen re-render otomatis
```

Realtime subscription **diinisiasi di store**, bukan di komponen.

### 3.4 Supabase Client — Singleton

```javascript
// src/lib/supabase.js
// INI SATU-SATUNYA tempat Supabase client dibuat.
// Jangan membuat instance baru di tempat lain.
import { createClient } from '@supabase/supabase-js'

export const supabase = createClient(
  import.meta.env.VITE_SUPABASE_URL,
  import.meta.env.VITE_SUPABASE_ANON_KEY
)
```

---

## 4. Pinia Store — Konvensi

### 4.1 Struktur Store

```javascript
// stores/[nama].js
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'

export const useNamaStore = defineStore('nama', () => {
  // --- STATE ---
  const items = ref([])
  const isLoading = ref(false)
  const error = ref(null)

  // --- GETTERS ---
  const itemCount = computed(() => items.value.length)

  // --- ACTIONS ---
  async function fetchItems() {
    isLoading.value = true
    error.value = null
    try {
      const { data, error: err } = await composable.getItems()
      if (err) throw err
      items.value = data
    } catch (err) {
      error.value = parseError(err)
    } finally {
      isLoading.value = false
    }
  }

  return { items, isLoading, error, itemCount, fetchItems }
})
```

### 4.2 Aturan Store

- Setiap store wajib punya `isLoading` dan `error` state
- Selalu handle error di store, bukan di komponen
- Jangan panggil Supabase langsung dari store — selalu via composable
- Nama store: `use[Nama]Store`

---

## 5. Composables — Konvensi

Composables hanya berisi **Supabase API calls**. Tidak ada state di sini.

```javascript
// composables/useWeddingBudget.js
import { supabase } from '@/lib/supabase'

export function useWeddingBudget() {
  async function getWeddingBudgetItems(coupleId) {
    return await supabase
      .from('wedding_budget_items')
      .select('*')
      .eq('couple_id', coupleId)
      .order('created_at', { ascending: false })
  }

  async function createWeddingBudgetItem(payload) {
    return await supabase
      .from('wedding_budget_items')
      .insert(payload)
      .select()
      .single()
  }

  async function deleteWeddingBudgetItem(id) {
    // Selalu soft delete
    return await supabase
      .from('wedding_budget_items')
      .update({ deleted_at: new Date().toISOString() })
      .eq('id', id)
  }

  return { getWeddingBudgetItems, createWeddingBudgetItem, deleteWeddingBudgetItem }
}
```

---

## 6. Auth & Session Management

### 6.1 Flow Auth

```
App mount
  → authStore.initialize()
    → supabase.auth.getSession()
      → Ada session  → load couple data → masuk app
      → Tidak ada    → redirect ke /login
```

### 6.2 Session Refresh (Tab Visibility)

Wajib ada di `App.vue` — handle session expired saat tab tidak aktif:

```javascript
// App.vue
function handleVisibilityChange() {
  if (document.visibilityState === 'visible') {
    authStore.refreshSession()
  }
}

onMounted(() => document.addEventListener('visibilitychange', handleVisibilityChange))
onUnmounted(() => document.removeEventListener('visibilitychange', handleVisibilityChange))
```

### 6.3 Auth Guard

```javascript
// router/index.js
router.beforeEach(async (to) => {
  const authStore = useAuthStore()
  const publicRoutes = ['/login', '/onboarding', '/invite']
  if (!publicRoutes.includes(to.path) && !authStore.isAuthenticated) {
    return '/login'
  }
})
```

---

## 7. Realtime — Konvensi

### 7.1 Channel Naming

```
couple:{couple_id}:wedding-budget
couple:{couple_id}:financial-check
couple:{couple_id}:journal
couple:{couple_id}:topics
couple:{couple_id}:financial-plans
```

### 7.2 Subscribe di Store

```javascript
function subscribeRealtime(coupleId) {
  return supabase
    .channel(`couple:${coupleId}:wedding-budget`)
    .on('postgres_changes', {
      event: '*',
      schema: 'public',
      table: 'wedding_budget_items',
      filter: `couple_id=eq.${coupleId}`
    }, handleRealtimeEvent)
    .subscribe()
}

function handleRealtimeEvent(payload) {
  if (payload.eventType === 'INSERT') items.value.push(payload.new)
  else if (payload.eventType === 'UPDATE') {
    const idx = items.value.findIndex(i => i.id === payload.new.id)
    if (idx !== -1) items.value[idx] = payload.new
  } else if (payload.eventType === 'DELETE') {
    items.value = items.value.filter(i => i.id !== payload.old.id)
  }
}
```

### 7.3 Fallback Polling

Jika realtime connection gagal, fallback ke polling 30 detik:

```javascript
// lib/realtime.js
supabase.realtime.onOpen(() => clearPollingFallback())
supabase.realtime.onClose(() => startPollingFallback())
```

---

## 8. Error Handling — Konvensi

```javascript
// utils/helpers.js
export function parseError(err) {
  const messages = {
    '23505': 'Data ini sudah ada sebelumnya.',
    'PGRST116': 'Data tidak ditemukan.',
    '42501': 'Kamu tidak punya akses ke data ini.',
  }
  if (err?.code && messages[err.code]) return messages[err.code]
  return 'Aduh, ada yang error. Coba lagi ya?'
}
```

**Aturan:**
- Error tidak pernah ditampilkan dalam format teknis ke user
- Semua error di-catch di store level
- Komponen hanya membaca `store.error`

---

## 9. Naming Conventions

| Tipe | Konvensi | Contoh |
|---|---|---|
| Komponen Vue | PascalCase | `BudgetCard.vue` |
| Pages | PascalCase + Page | `BudgetPage.vue` |
| Composables | camelCase + use | `useBudget.js` |
| Store file | camelCase | `weddingBudget.js` |
| Store export | use + PascalCase + Store | `useBudgetStore` |
| Tabel DB | snake_case plural | `wedding_budget_items` |
| Kolom DB | snake_case | `created_at`, `couple_id` |
| Foreign key | `{singular}_id` | `couple_id` |
| Primary key | `id` (UUID) | — |
| Constants | UPPER_SNAKE_CASE | `MAX_BUDGET_ITEMS` |
| Events | kebab-case | `@update-item` |
| Methods | kata kerja | `fetchItems`, `createItem` |
| Computed | kata benda / is / has | `itemCount`, `isLoading` |

---

## 10. Environment Variables

```bash
# .env.example — COMMIT ke git
VITE_SUPABASE_URL=https://xxxx.supabase.co
VITE_SUPABASE_ANON_KEY=eyJxxx...

# Hanya prefix VITE_ yang ter-expose ke client
# .env.local — JANGAN commit ke git
```

---

## 11. PWA Configuration

**Strategy:**
- Cache-only untuk static assets (JS, CSS, fonts, icons)
- Network-first untuk semua Supabase API calls
- Tidak ada offline data — user perlu internet untuk read/write

---

## 12. Git & Deployment

### Branch Strategy

```
main        → production (auto-deploy ke Netlify)
develop     → staging
feature/*   → fitur baru
fix/*       → bug fix
```

### Commit Convention

```
feat(wedding-budget): tambah kategori custom
fix(auth): handle session expired saat tab kembali aktif
refactor(store): pindah API calls ke composable
docs: update DATABASE.md
```

Types: `feat` `fix` `refactor` `style` `docs` `chore`

### Netlify Config

```toml
# netlify.toml
[build]
  command = "npm run build"
  publish = "dist"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

---

## 13. Security Checklist

Verifikasi sebelum setiap deploy ke production:

- [ ] Semua tabel Supabase punya RLS enabled
- [ ] Tidak ada query tanpa filter `couple_id` untuk couple-specific data
- [ ] Tidak ada secret key ter-expose di client
- [ ] Semua route protected kecuali yang memang public
- [ ] Soft delete dipakai — data tidak hilang permanen tanpa konfirmasi
- [ ] Input user tidak langsung di-inject ke query

---

## 14. Do & Don't

### ✅ DO
- Selalu pakai Composition API (`<script setup>`)
- Selalu handle `isLoading` dan `error` di setiap async operation
- Selalu pakai composable sebagai layer antara store dan Supabase
- Subscribe Realtime di store level
- Soft delete untuk semua data user

### ❌ DON'T
- Jangan pakai Options API
- Jangan panggil Supabase langsung dari komponen atau page
- Jangan buat instance Supabase baru selain di `src/lib/supabase.js`
- Jangan simpan data sensitif di localStorage
- Jangan commit `.env.local`

---

*Dokumen ini wajib di-paste ke konteks AI coding tools di awal setiap sesi development.*
