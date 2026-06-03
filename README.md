# Selaras

**Selaras** adalah aplikasi perjalanan pernikahan untuk pasangan modern. Aplikasi ini membantu pasangan membicarakan hal penting, mencatat keputusan bersama, menyusun rencana finansial, dan menjaga kebiasaan komunikasi sehat dari masa tunangan hingga kehidupan berkeluarga.

> **Tagline:** Rencanakan hidup, jalani bersama.

## Tentang Selaras

Banyak konflik dalam hubungan muncul karena ekspektasi tidak pernah dibahas secara terbuka. Selaras hadir sebagai ruang digital privat untuk membantu pasangan memulai percakapan penting dengan cara yang ringan, terstruktur, dan tidak menghakimi.

Selaras bukan sekadar *wedding planner*. Fokus utama aplikasi ini adalah perjalanan hidup setelah hari pernikahan: komunikasi, keputusan, keuangan, kebiasaan bersama, dan pertumbuhan keluarga.

## Tujuan Produk

Selaras dirancang untuk membantu pasangan:

* mengenali perbedaan nilai dan ekspektasi sejak awal;
* membahas topik sensitif melalui pertanyaan yang ringan;
* mencatat hasil diskusi agar keputusan tidak mudah terlupakan;
* menyusun rencana pernikahan dan tujuan finansial bersama;
* membangun kebiasaan refleksi secara rutin;
* menyesuaikan penggunaan aplikasi dengan fase kehidupan pasangan.

## Target Pengguna

Selaras ditujukan untuk pasangan berusia 22–35 tahun yang sedang berada pada salah satu fase berikut:

* masa tunangan;
* persiapan pernikahan;
* baru menikah;
* menantikan anak;
* keluarga muda;
* keluarga berkembang.

## Fitur Utama MVP

### 1. Couple Setup

* Registrasi menggunakan Google OAuth atau email.
* Mengundang pasangan melalui tautan unik atau kode enam digit.
* Memilih fase kehidupan aktif.
* Memulai percakapan pertama melalui pertanyaan pembuka.

### 2. Shared Dashboard

* Ringkasan progres perencanaan.
* Daftar tugas dan pengingat terdekat.
* *Streak* check-in pasangan.
* Akses cepat untuk menjawab pertanyaan mingguan atau menambah catatan.

### 3. Topics to Explore

Kumpulan topik penting dalam bentuk kartu yang mudah diselesaikan secara bertahap.

Kategori awal:

* keuangan;
* tempat tinggal;
* parenting;
* karier;
* nilai dan gaya hidup;
* keluarga besar.

Setiap topik memiliki status:

* belum dibahas;
* sedang dibahas;
* sudah sepakat.

### 4. Decision Journal

* Mencatat keputusan dan hasil diskusi.
* Menambahkan kategori dan label status.
* Menandai catatan sebagai keputusan final atau masih dalam diskusi.
* Mencari dan memfilter catatan.
* Mengekspor jurnal ke PDF.

### 5. Wedding Budget Planner

* Menentukan total anggaran pernikahan.
* Mengatur kategori pengeluaran.
* Mencatat status biaya: *planned*, *booked*, atau *paid*.
* Membandingkan rencana dan realisasi anggaran.
* Melihat sisa anggaran secara cepat.

### 6. Question of the Week

* Satu pertanyaan refleksi setiap minggu.
* Jawaban diisi secara terpisah oleh masing-masing pasangan.
* Jawaban terbuka setelah keduanya selesai menjawab.
* Arsip pertanyaan dan jawaban sebelumnya.

### 7. Monthly Check-in

* Refleksi bulanan melalui 3–5 pertanyaan ringan.
* Format seperti *monthly date night questions*.
* Rekap tren jawaban dari bulan ke bulan.

## Roadmap Fitur

### Fase 2: Baru Menikah

* Household Agreement
* Shared Financial Plans — menyepakati prioritas finansial bersama
* Financial Check — refleksi dan ringkasan finansial bulanan tanpa pencatatan transaksi harian

### Fase 3: Keluarga Muda

* Parenting Plan
* Family Financial Planning
* Child Milestone Tracker

### Fase 4: Jangka Panjang

* Annual Family Review
* Legacy Planning
* Resource Library

## Prinsip Pengalaman Pengguna

Selaras menggunakan prinsip berikut:

* **Hangat dan intim:** seperti teman yang peduli, bukan aplikasi administratif.
* **Ringan:** setiap sesi dirancang selesai dalam 2–5 menit.
* **Kolaboratif:** setiap pasangan memiliki ruang privat bersama.
* **Bertahap:** fitur menyesuaikan fase kehidupan aktif.
* **Tidak menghakimi:** pengguna dapat membahas topik sensitif dengan tekanan minimal.
* **Mobile-first:** pengalaman utama dioptimalkan untuk penggunaan satu tangan.

## Tech Stack

| Layer          | Teknologi                                |
| -------------- | ---------------------------------------- |
| Frontend       | Vue 3 + Composition API                  |
| Build Tool     | Vite                                     |
| Styling        | Tailwind CSS                             |
| PWA            | vite-plugin-pwa + Workbox                |
| Backend        | Supabase                                 |
| Database       | PostgreSQL                               |
| Authentication | Supabase Auth: Google OAuth + Magic Link |
| Realtime       | Supabase Realtime                        |
| Storage        | Supabase Storage                         |
| Hosting        | Netlify                                  |
| Notification   | Web Push Notification                    |

## Persyaratan Sistem

Pastikan perangkat pengembangan sudah memiliki:

* Node.js versi 20 atau lebih baru;
* npm versi 10 atau lebih baru;
* akun Supabase;
* akun Netlify untuk deployment;
* Git.

## Menjalankan Proyek Secara Lokal

### 1. Clone repository

```bash
git clone <repository-url>
cd selaras
```

### 2. Install dependencies

```bash
npm install
```

### 3. Buat file environment

Salin file contoh environment:

```bash
cp .env.example .env
```

Isi konfigurasi Supabase pada file `.env`:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

### 4. Jalankan development server

```bash
npm run dev
```

Aplikasi dapat dibuka melalui alamat yang tampil pada terminal, biasanya:

```text
http://localhost:3000
```

## Script yang Tersedia

| Perintah          | Fungsi                                                     |
| ----------------- | ---------------------------------------------------------- |
| `npm run dev`     | Menjalankan development server                             |
| `npm run build`   | Membuat production build                                   |
| `npm run preview` | Melihat hasil build secara lokal                           |
| `npm run lint`    | Memeriksa konsistensi kode jika ESLint sudah dikonfigurasi |

## Struktur Folder yang Direkomendasikan

```text
src/
├── assets/              # Icon, ilustrasi, dan aset visual
├── components/          # Komponen UI yang dapat digunakan kembali
├── composables/         # Reusable Composition API logic
├── layouts/             # Layout halaman
├── pages/               # Halaman utama aplikasi
├── router/              # Konfigurasi Vue Router
├── services/            # Supabase client dan layanan eksternal
├── stores/              # State management
├── types/               # Type definitions
├── utils/               # Helper functions
├── App.vue
└── main.js
```

## Modul Halaman MVP

```text
pages/
├── auth/
│   ├── LoginPage.vue
│   ├── RegisterPage.vue
│   └── InvitePartnerPage.vue
├── onboarding/
│   └── OnboardingPage.vue
├── dashboard/
│   └── DashboardPage.vue
├── topics/
│   ├── TopicListPage.vue
│   └── TopicDetailPage.vue
├── journal/
│   ├── JournalListPage.vue
│   └── JournalEditorPage.vue
├── budget/
│   └── WeddingBudgetPage.vue
├── weekly-question/
│   └── WeeklyQuestionPage.vue
└── check-in/
    └── MonthlyCheckInPage.vue
```

## Keamanan dan Privasi

Selaras menyimpan data pribadi pasangan. Karena itu, privasi menjadi bagian inti dari produk.

Prinsip keamanan utama:

* setiap pasangan hanya dapat mengakses ruang bersama miliknya;
* Row Level Security wajib diterapkan pada seluruh tabel Supabase;
* data tidak dijual kepada pihak ketiga;
* aplikasi tidak menampilkan iklan;
* pengguna dapat mengekspor data;
* penghapusan data menggunakan mekanisme *soft delete*;
* data sensitif tidak boleh ditampilkan pada log aplikasi.

## Target Performa

| Aspek                  | Target                                       |
| ---------------------- | -------------------------------------------- |
| First Contentful Paint | Kurang dari 1,5 detik                        |
| Penggunaan mobile      | Touch-first dan nyaman digunakan satu tangan |
| Realtime update        | Perubahan langsung terlihat oleh pasangan    |
| Offline support        | Fitur inti tetap tersedia melalui PWA        |
| Availability           | 99,5% uptime                                 |

## Milestone Pengembangan

| Milestone     | Target Scope                                                       |
| ------------- | ------------------------------------------------------------------ |
| MVP Alpha     | Couple Setup, Dashboard, Topics to Explore, Decision Journal       |
| MVP Beta      | Wedding Budget Planner, Question of the Week, Monthly Check-in     |
| Public Launch | Perbaikan bug, penyempurnaan UI, optimasi onboarding               |
| Fase 2        | Household Agreement, Shared Financial Plans, Financial Check       |
| Fase 3        | Parenting Plan, Family Financial Planning, Child Milestone Tracker |

## Status Proyek

🚧 **Dalam tahap pengembangan awal**

Fokus saat ini adalah membangun MVP yang ringan, stabil, dan mudah digunakan oleh pasangan pada fase tunangan dan persiapan pernikahan.

## Catatan Pengembangan

Beberapa keputusan produk masih terbuka untuk validasi:

* kebutuhan fitur chat internal;
* mekanisme kepemilikan data jika pasangan berpisah;
* penggunaan AI untuk membuat pertanyaan mingguan;
* kemungkinan integrasi layanan konseling;
* strategi notifikasi yang tetap membantu tanpa terasa mengganggu.

