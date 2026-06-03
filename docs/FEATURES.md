# FEATURES.md — Selaras
### Spesifikasi Fitur & Implementation Guide

**Versi:** 1.0  
**Tanggal:** Juni 2026  
**Dibaca oleh:** Developer, AI coding tools (Cline, Claude, dll.)

> ⚠️ Dokumen ini adalah **panduan implementasi fitur**. Setiap fitur didefinisikan dengan scope, tabel DB yang digunakan, komponen Vue, store, composable, dan UI behavior. Baca bersama `PROJECT.md` dan `DATABASE.md`.

---

## Daftar Fitur

| ID | Fitur | Fase | Status |
|---|---|---|---|
| F01 | Onboarding & Couple Setup | MVP | 🔲 Belum |
| F02 | Shared Dashboard | MVP | 🔲 Belum |
| F03 | Topics to Explore | MVP | 🔲 Belum |
| F04 | Decision Journal | MVP | 🔲 Belum |
| F05 | Wedding Budget Planner | MVP | 🔲 Belum |
| F06 | Question of the Week | MVP | 🔲 Belum |
| F07 | Monthly Check-in | MVP | 🔲 Belum |
| F08 | Household Agreement | Fase 2 | 🔲 Belum |
| F09 | Shared Financial Plans | Fase 2 | 🔲 Belum |
| F10 | Financial Check | Fase 2 | 🔲 Belum |

---

## F01 — Onboarding & Couple Setup

### Deskripsi
Alur pertama yang dilalui user dari registrasi hingga terhubung dengan pasangannya. Harus selesai dalam < 3 menit.

### Scope
- Registrasi via Google OAuth atau Magic Link (email)
- Pilih fase kehidupan aktif
- Generate `invite_code` unik (6 digit) dan link undangan
- Partner join via kode atau link
- Ice-breaker: satu pertanyaan pertama yang dijawab bersama setelah terhubung

### Tabel DB
- `auth.users` — dikelola Supabase Auth
- `profiles` — dibuat otomatis via trigger `handle_new_user`
- `couples` — dibuat oleh user pertama (owner)
- `couple_members` — satu row per user, max 2 per couple

### Alur Detail

```
User A registrasi
  → profile dibuat otomatis (trigger)
  → couples baru dibuat (A sebagai owner)
  → couple_members: {couple_id, user_id: A, role: 'owner'}
  → invite_code & link dibuat, ditampilkan ke A

User B buka link / masukkan kode
  → registrasi / login
  → couple_members: {couple_id, user_id: B, role: 'member'}
  → couple.is_active = true
  → redirect ke ice-breaker bersama
```

### Komponen & File

```
pages/auth/LoginPage.vue
pages/auth/OnboardingPage.vue       ← pilih fase, buat couple
pages/auth/InvitePage.vue           ← join via kode/link
pages/auth/IcebreakerPage.vue       ← pertanyaan pertama bersama
composables/useAuth.js
composables/useCouple.js
stores/auth.js
stores/couple.js
```

### State Pinia (`couple.js`)
```javascript
coupleId          // UUID couple aktif
coupleData        // object data couple
members           // array [userA, userB] dengan profile
currentPhase      // fase kehidupan aktif
isFullyConnected  // true jika kedua partner sudah join
```

### Acceptance Criteria
- Pasangan terhubung dalam < 3 menit
- Tidak ada form panjang — maksimal 3 input field per langkah
- Jika partner belum join, dashboard tetap bisa diakses dengan state "Menunggu pasangan"
- `invite_code` expire setelah 1 hari atau setelah digunakan

---

## F02 — Shared Dashboard

### Deskripsi
Halaman utama setelah login. Memberikan snapshot kondisi pasangan dalam satu layar tanpa scroll.

### Scope
- Progress ring per kategori fitur (Topics, Wedding Budget, Financial Check, Shared Financial Plans, Check-in)
- Streak check-in bersama
- Upcoming tasks & reminders
- Quick actions: tambah catatan jurnal, jawab Question of the Week
- Konten dashboard berubah sesuai `currentPhase`

### Tabel DB
- `couples` — phase aktif
- `checkins` — streak data
- `topics` — progress topik
- `shared_financial_plans` — rencana finansial bersama (Fase 2)
- `wedding_budget_items` — ringkasan budget pernikahan
- `financial_checks` — ringkasan kondisi finansial bulanan

### Komponen & File

```
pages/dashboard/DashboardPage.vue
components/dashboard/PhaseHeader.vue       ← nama fase + tombol ganti fase
components/dashboard/ProgressRing.vue      ← ring per kategori
components/dashboard/StreakCard.vue        ← streak check-in bersama
components/dashboard/QuickActions.vue      ← tombol aksi cepat
components/dashboard/UpcomingReminders.vue
stores/couple.js                           ← currentPhase
```

### Logic Progress Ring
```javascript
// Contoh kalkulasi progress Topics
const topicsProgress = computed(() => {
  const total = topics.value.length
  const discussed = topics.value.filter(t => t.status === 'discussed').length
  return total > 0 ? Math.round((discussed / total) * 100) : 0
})
```

### Phase-based Content

| Fase | Widget yang tampil |
|---|---|
| Masa Tunangan | Topics, Budget (wedding), Q of Week, Check-in |
| Baru Menikah | Topics, Financial Check, Shared Financial Plans, Check-in |
| Menantikan Anak | Shared Financial Plans, Topics (parenting), Check-in |

### Acceptance Criteria
- Semua info utama tampil dalam satu layar tanpa scroll di mobile
- Progress ring update realtime saat pasangan melakukan perubahan
- Fase bisa diganti kapan saja dari dashboard (modal konfirmasi)

---

## F03 — Topics to Explore

### Deskripsi
Daftar topik penting yang bisa dijelajahi pasangan bersama dalam format conversational. Setiap topik punya beberapa pertanyaan yang dijawab masing-masing.

### Scope
- Tampilan card yang bisa di-swipe / di-tap
- Kategori: Keuangan, Tempat Tinggal, Parenting, Karir, Nilai & Gaya Hidup, Keluarga Besar
- Setiap topik: 3–5 pertanyaan conversational
- Status per topik: `open` / `discussed` / `archived`
- Emoji reaction dari pasangan di setiap jawaban
- Bank topik default tersedia sejak awal, couple bisa tambah topik custom

### Tabel DB
- `topics` — daftar topik (default + custom per couple)
- `topic_responses` — jawaban per user per topik (`UNIQUE topic_id + user_id`)

### Komponen & File

```
pages/topics/TopicsPage.vue              ← list semua topik dengan filter kategori
pages/topics/TopicDetailPage.vue         ← pertanyaan + jawaban dalam satu topik
components/topics/TopicCard.vue          ← card di list
components/topics/TopicQuestion.vue      ← satu pertanyaan + textarea jawaban
components/topics/PartnerAnswer.vue      ← jawaban pasangan (tampil setelah keduanya jawab)
components/topics/EmojiReaction.vue      ← reaksi emoji
composables/useTopics.js
stores/topics.js
```

### State Pinia (`topics.js`)
```javascript
topics          // array semua topik couple (default + custom)
activeTopicId   // topik yang sedang dibuka
responses       // map: { [topicId]: { mine: {...}, partner: {...} } }
```

### Behavior Jawaban
```
User membuka topik → status topik → 'open', opened_at = now()
User submit jawaban → INSERT topic_responses
Jika KEDUA partner sudah jawab → jawaban pasangan dibuka (reveal)
Jika baru satu yang jawab → tampil "Menunggu jawaban pasangan 💬"
```

### Realtime
Subscribe ke channel `couple:{id}:topics` — saat partner submit jawaban, jawaban langsung terbuka di sisi user.

### Acceptance Criteria
- Satu topik bisa diselesaikan dalam < 5 menit
- Jawaban pasangan hanya terlihat setelah keduanya menjawab (tidak bisa dilihat duluan)
- Status topik update otomatis ke `discussed` setelah semua pertanyaan dijawab keduanya

---

## F04 — Decision Journal

### Deskripsi
Ruang dokumentasi hasil diskusi dan keputusan penting pasangan. Bisa dicari, difilter, dan di-export.

### Scope
- Tulis entri bebas (text) + pilih tag kategori
- Tandai status: `final` (Keputusan Final) atau `draft` (Masih Diskusi)
- Mood indicator opsional saat menulis
- Arsip dengan pencarian full-text dan filter tag
- Export entri sebagai PDF
- Entri bisa bersifat private (`is_private = true`) — hanya bisa dilihat sendiri

### Tabel DB
- `journal_entries` — semua entri jurnal

### Komponen & File

```
pages/journal/JournalPage.vue          ← list entri dengan search + filter
pages/journal/JournalNewPage.vue       ← form tulis entri baru
pages/journal/JournalDetailPage.vue    ← detail entri + tombol edit/delete
components/journal/JournalCard.vue     ← card di list
components/journal/MoodPicker.vue      ← pilih mood (emoji)
components/journal/TagSelector.vue     ← pilih / buat tag
components/journal/ExportButton.vue    ← trigger export PDF
composables/useJournal.js
stores/journal.js
```

### State Pinia (`journal.js`)
```javascript
entries         // array entri (sudah filter deleted_at IS NULL)
searchQuery     // string pencarian aktif
activeFilter    // { mood, status, tag }
isLoading
error
```

### Query Pencarian
```javascript
async function searchJournal(coupleId, query) {
  return await supabase
    .from('journal_entries')
    .select('*')
    .eq('couple_id', coupleId)
    .is('deleted_at', null)
    .ilike('content', `%${query}%`)  // full-text sederhana via ILIKE
    .order('created_at', { ascending: false })
}
```

### Export PDF
- Gunakan `window.print()` dengan print stylesheet khusus, atau library `jspdf` untuk generate di client
- Format: daftar entri dengan tanggal, tag, dan konten

### Acceptance Criteria
- Pencarian hasil jurnal < 2 detik
- Entri private tidak muncul di list pasangan
- Soft delete — entri tidak hilang permanen, ada tombol "Pulihkan" dalam 30 hari

---

## F05 — Wedding Budget Planner

### Deskripsi
Alat perencanaan budget pernikahan yang simpel dan bisa dioperasikan satu tangan di mobile.

### Scope
- Setup total budget target
- Kategori default wedding: Venue, Catering, Dokumentasi, Busana, Dekorasi, Hiburan, Lain-lain
- Kategori bisa ditambah / diubah (custom)
- Input item per kategori dengan status: `planned` / `booked` / `paid`
- Progress bar budget vs aktual per kategori
- Summary: total planned, total paid, sisa budget
- Realtime update saat pasangan menambah atau mengubah item

### Tabel DB
- `wedding_budgets` — target total budget per couple
- `wedding_budget_categories` — kategori wedding default dan custom
- `wedding_budget_items` — setiap item pengeluaran wedding

### Komponen & File

```
pages/wedding-budget/WeddingBudgetPage.vue               ← overview + summary
pages/wedding-budget/WeddingBudgetCategoryPage.vue       ← list item per kategori
components/wedding-budget/WeddingBudgetSummaryCard.vue   ← total budget vs aktual
components/wedding-budget/CategoryProgressBar.vue        ← progress per kategori
components/wedding-budget/WeddingBudgetItemCard.vue      ← satu item (nama, nominal, status)
components/wedding-budget/WeddingBudgetItemForm.vue      ← form tambah / edit item
components/wedding-budget/WeddingBudgetCategoryForm.vue  ← form tambah kategori custom
composables/useWeddingBudget.js
stores/weddingBudget.js
```

### State Pinia (`weddingBudget.js`)
```javascript
budgetTarget      // nominal target total budget
categories        // array kategori aktif
items             // array semua budget items
summary           // { totalPlanned, totalPaid, remaining }
isLoading
error
```

### Kalkulasi Summary
```javascript
const summary = computed(() => {
  const totalPlanned = items.value.reduce((sum, i) => sum + Number(i.amount), 0)
  const totalPaid = items.value
    .filter(i => i.status === 'paid')
    .reduce((sum, i) => sum + Number(i.amount), 0)
  return {
    totalPlanned,
    totalPaid,
    remaining: budgetTarget.value - totalPlanned
  }
})
```

### Acceptance Criteria
- Bisa dioperasikan satu tangan di mobile (semua tombol aksi di area bawah layar)
- Progress bar update realtime saat pasangan menambah/edit item
- Status item bisa diubah dengan single tap (toggle)

---

## F06 — Question of the Week

### Deskripsi
Satu pertanyaan refleksi per minggu yang dijawab masing-masing pasangan secara terpisah. Jawaban dibuka bersama setelah keduanya selesai.

### Scope
- Pertanyaan baru muncul setiap Senin (atau hari yang dikonfigurasi)
- Masing-masing menjawab secara terpisah — tidak bisa melihat jawaban pasangan sebelum menjawab
- Reveal bersama setelah keduanya submit
- Push notification / in-app reminder saat pertanyaan baru tersedia
- Arsip semua pertanyaan + jawaban lama

### Tabel DB
- `topics` — pertanyaan mingguan disimpan sebagai topik dengan `category = 'weekly_question'`
- `topic_responses` — jawaban per user

> **Catatan:** Menggunakan kembali tabel `topics` dan `topic_responses` dengan kategori khusus `'weekly_question'`. Tidak perlu tabel baru.

### Komponen & File

```
pages/checkin/QuestionOfWeekPage.vue       ← pertanyaan aktif + form jawab
pages/checkin/QuestionArchivePage.vue      ← arsip pertanyaan lama
components/checkin/WeeklyQuestionCard.vue  ← card pertanyaan di dashboard
components/checkin/RevealAnimation.vue     ← animasi buka jawaban bersama
composables/useTopics.js                   ← reuse composable topics
stores/topics.js                           ← reuse store topics
```

### Behavior
```
Setiap Senin → pertanyaan baru di-insert ke topics (weekly_question)
User buka pertanyaan → tampil textarea untuk jawaban
User submit → INSERT topic_responses
Jika partner juga sudah submit → reveal jawaban keduanya dengan animasi
Jika belum → tampil "Menunggu jawaban [nama pasangan] 💬"
```

### Seed Pertanyaan Awal
Siapkan minimal 12 pertanyaan default (3 bulan) yang bisa dipakai langsung tanpa konfigurasi manual:

```javascript
const weeklyQuestions = [
  "Apa satu hal yang paling kamu syukuri dari kita bulan ini?",
  "Adakah sesuatu yang ingin kamu bicarakan tapi belum sempat?",
  "Bagaimana perasaanmu tentang kondisi keuangan kita saat ini?",
  "Apa impian jangka pendek yang ingin kita wujudkan bersama?",
  // ... dst
]
```

### Acceptance Criteria
- Pertanyaan baru otomatis tersedia setiap minggu tanpa input manual
- Jawaban pasangan 100% tersembunyi sebelum user sendiri menjawab
- Arsip bisa di-scroll ke belakang tanpa batas

---

## F07 — Monthly Check-in

### Deskripsi
Check-in harian mood + energy per user, dengan rekap bulanan berbentuk visualisasi tren. Framing "date night questions" bukan "laporan bulanan".

### Scope
- Check-in harian: mood score (1–5) + energy score (1–5) + catatan opsional
- Rekap bulanan: visualisasi tren mood kedua pasangan
- 3–5 pertanyaan refleksi ringan di akhir bulan
- Streak counter check-in bersama (keduanya check-in di hari yang sama)
- Reminder harian via push notification / in-app

### Tabel DB
- `checkins` — satu row per user per hari (`UNIQUE couple_id + user_id + checkin_date`)

### Komponen & File

```
pages/checkin/CheckinPage.vue           ← form check-in harian
pages/checkin/CheckinHistoryPage.vue    ← rekap + visualisasi tren
components/checkin/MoodSlider.vue       ← input mood score 1–5
components/checkin/EnergySlider.vue     ← input energy score 1–5
components/checkin/MoodTrendChart.vue   ← line chart tren bulanan
components/checkin/StreakBadge.vue      ← streak counter
composables/useCheckin.js
stores/checkin.js
```

### State Pinia (`checkin.js`)
```javascript
todayCheckin      // check-in user hari ini (null jika belum)
partnerCheckin    // check-in partner hari ini
history           // array checkins 30 hari terakhir (kedua user)
streak            // jumlah hari streak bersama
isLoading
error
```

### Kalkulasi Streak
```javascript
// Streak = hari berturut-turut di mana KEDUA partner check-in
function calculateStreak(history) {
  // Group by date → cek apakah ada 2 entries per hari
  // Hitung hari berturut-turut ke belakang dari hari ini
}
```

### Visualisasi Tren
- Gunakan library chart sederhana (Chart.js atau Recharts jika pakai React — di sini gunakan Chart.js via CDN atau vue-chartjs)
- Line chart: x = tanggal, y = mood score, dua garis (aku vs pasangan)
- Warna berbeda per user

### Acceptance Criteria
- Check-in harian bisa diselesaikan dalam < 1 menit
- Rekap bulanan bisa diselesaikan dalam < 5 menit
- Streak update realtime saat partner melakukan check-in

---

## F08 — Household Agreement

### Deskripsi
Template kesepakatan rumah tangga yang diisi secara conversational dan bisa di-export sebagai PDF.

### Scope
- Template default: pembagian tugas rumah, pengelolaan uang, jadwal keluarga, dll.
- Format conversational — satu pertanyaan per layar, bisa dicicil
- Simpan sebagai draft, bisa dilanjutkan kapan saja
- Versi final bisa di-export sebagai PDF
- Status per section: `draft` / `agreed`

### Tabel DB
- `topics` — setiap section agreement disimpan sebagai topik dengan `category = 'household_agreement'`
- `topic_responses` — jawaban per user per section

### Komponen & File

```
pages/agreement/AgreementPage.vue         ← overview semua section
pages/agreement/AgreementSectionPage.vue  ← isi satu section
components/agreement/SectionCard.vue
components/agreement/AgreementExport.vue  ← preview + tombol export PDF
composables/useTopics.js                  ← reuse
stores/topics.js                          ← reuse
```

### Acceptance Criteria
- Bisa dikerjakan cicil — progress tersimpan otomatis
- Export PDF menampilkan semua section yang sudah `agreed` dengan format yang rapi
- Bisa direvisi kapan saja setelah `agreed`

---

## F09 — Shared Financial Plans

### Deskripsi
Ruang bagi pasangan untuk menentukan prioritas finansial bersama, mencatat hasil diskusi, dan meninjau kembali rencana yang sudah disepakati. Selaras tidak mencatat transaksi, kontribusi tabungan, atau progres goal secara detail.

### Scope
- Buat rencana finansial bersama secara manual
- Isi nama rencana dan deskripsi singkat
- Tentukan prioritas: `low` / `medium` / `high`
- Tentukan target waktu opsional
- Tentukan status diskusi: `discussing` / `agreed` / `paused`
- Tambahkan catatan hasil diskusi pasangan
- Tampilkan histori perubahan rencana

### Tabel DB
- `shared_financial_plans` — rencana finansial bersama per couple

### Komponen & File

```
pages/financial-plans/FinancialPlansPage.vue
pages/financial-plans/FinancialPlanDetailPage.vue
pages/financial-plans/FinancialPlanFormPage.vue

components/financial-plans/FinancialPlanCard.vue
components/financial-plans/PriorityBadge.vue
components/financial-plans/DiscussionStatusBadge.vue

composables/useFinancialPlans.js
stores/financialPlans.js
```

### State Pinia (`financialPlans.js`)
```javascript
plans          // daftar shared financial plans
activePlanId   // ID rencana yang sedang dibuka
isLoading
error
```

### Acceptance Criteria
- Pasangan dapat membuat rencana finansial bersama tanpa mencatat transaksi
- Pasangan dapat menentukan prioritas dan status diskusi
- Catatan kesepakatan dapat diperbarui oleh anggota pasangan
- Data terbaru langsung terlihat oleh kedua pasangan
- Tidak ada kalkulator kontribusi, update saldo, atau tracking progres detail

---

## F10 — Financial Check

### Deskripsi
Ringkasan kondisi finansial pasangan yang diisi satu kali setiap bulan. Fitur ini bukan pencatatan transaksi harian, melainkan momen check-in singkat untuk melihat arah finansial bersama.

### Scope
- Input total pemasukan bersama bulan ini
- Input total pengeluaran bersama bulan ini
- Input jumlah tabungan atau investasi bulan ini
- Input total cicilan atau kewajiban bulan ini
- Hitung surplus atau defisit secara otomatis
- Tambahkan catatan singkat
- Tambahkan 2–4 pertanyaan refleksi finansial
- Hubungkan hasil ringkasan dengan Shared Financial Plans
- Tampilkan histori check-in bulanan

### Tabel DB
- `financial_checks` — ringkasan finansial bulanan per couple

### Komponen & File

```
pages/financial-check/FinancialCheckPage.vue
pages/financial-check/FinancialCheckHistoryPage.vue
components/financial-check/FinancialSummaryCard.vue
components/financial-check/FinancialReflectionForm.vue
components/financial-check/FinancialHistoryCard.vue
composables/useFinancialCheck.js
stores/financialCheck.js
```

### State Pinia (`financialCheck.js`)
```javascript
currentCheckin     // ringkasan bulan aktif
history            // array check-in bulanan sebelumnya
linkedPlans        // rencana finansial bersama yang relevan
summary            // { surplus, totalIncome, totalExpense, totalSavings, totalObligations }
isLoading
error
```

### Kalkulasi Summary
```javascript
const surplus = totalIncome - totalExpense - totalObligations
```

Nilai `surplus` tidak disimpan di database karena dapat dihitung ulang dari data sumber.

### Acceptance Criteria
- Satu check-in selesai dalam maksimal 5 menit
- Hanya ada satu check-in aktif per pasangan per bulan
- Surplus atau defisit dihitung otomatis
- Data terbaru langsung terlihat oleh kedua pasangan
- Tidak ada input transaksi harian

---

## Konvensi Lintas Fitur

### Realtime Update
Semua fitur yang melibatkan data bersama pasangan wajib subscribe realtime. Referensi channel di `DATABASE.md` Section 6.

### Soft Delete
Semua aksi "hapus" oleh user mengisi `deleted_at`, tidak pernah `DELETE`. Tampilkan opsi "Pulihkan" dalam 30 hari.

### Loading & Error State
Setiap halaman wajib handle tiga state:
```
isLoading = true   → tampil skeleton / spinner
error != null      → tampil error message dengan tombol retry
data kosong        → tampil empty state yang encouraging (bukan tabel kosong)
```

### Empty State Messaging
Sesuai tone of voice aplikasi — encouraging, tidak dingin:

| Fitur | Empty State |
|---|---|
| Topics | "Belum ada topik yang dibuka. Mulai dari yang ringan dulu yuk! 🌱" |
| Journal | "Belum ada catatan. Hasil diskusi pertama kalian bisa dimulai di sini ✍️" |
| Shared Financial Plans | "Belum ada rencana finansial bersama. Mulai dari satu tujuan yang paling penting untuk kalian 🌱" |
| Budget | "Budget pernikahan belum diatur. Yuk mulai rencanakan! 💍" |
| Financial Check | "Belum ada ringkasan keuangan bulan ini. Yuk luangkan beberapa menit untuk melihat kondisi finansial kalian 💰" |

### Navigasi
- Bottom navigation bar dengan 4–5 tab utama sesuai fase aktif
- Floating action button (FAB) untuk aksi utama per halaman (tambah item, tulis entri, dll.)

---

*Dokumen ini wajib di-paste ke konteks AI coding tools di awal setiap sesi development, bersama PROJECT.md dan DATABASE.md.*
