# PRD — Selaras
### *A Marriage Journey App for Modern Couples*

**Versi:** 1.0  
**Tanggal:** Juni 2026  
**Status:** Draft  

---

## 1. Overview

### 1.1 Latar Belakang

Sebagian besar konflik dalam pernikahan bukan disebabkan oleh ketidakcocokan, melainkan oleh **ekspektasi yang tidak pernah dikomunikasikan secara eksplisit**. Pasangan sering baru menyadari perbedaan nilai, gaya hidup, dan tujuan hidup *setelah* masalah muncul — bukan sebelumnya.

Di sisi lain, aplikasi perencanaan pernikahan yang ada saat ini fokus pada *event* (vendor, undangan, hari H), bukan pada *perjalanan hidup bersama* yang jauh lebih panjang.

### 1.2 Visi Produk

> **"Selaras"** adalah ruang digital yang menemani pasangan dari masa tunangan hingga kehidupan berkeluarga — bukan sebagai alat administratif, tapi sebagai *teman perjalanan* yang mendorong komunikasi, perencanaan, dan pertumbuhan bersama.

### 1.3 Misi

Membantu pasangan milenial dan Gen Z untuk:
1. Mengenali dan mendiskusikan perbedaan nilai sebelum menjadi konflik
2. Merencanakan kehidupan bersama secara finansial dan non-finansial
3. Membangun kebiasaan komunikasi yang sehat sejak awal

---

## 2. Target Pengguna

### 2.1 Profil Utama

| Dimensi | Deskripsi |
|---|---|
| **Usia** | 22–35 tahun |
| **Fase Hidup** | Tunangan hingga awal pernikahan (0–5 tahun menikah) |
| **Karakter** | Tech-savvy, terbiasa dengan aplikasi mobile, menghargai authenticity |
| **Platform** | Web + Mobile (PWA) |
| **Penggunaan** | Berdua dalam satu shared account |

### 2.2 Persona

**Persona A — Dira & Raka (Calon Pengantin)**
- Dira (27) & Raka (29), baru bertunangan 3 bulan
- Keduanya bekerja, income berbeda, gaya hidup berbeda
- Merasa perlu "ngobrolin banyak hal" tapi tidak tahu harus mulai dari mana
- Pain point: takut ada ekspektasi yang tidak dibicarakan

**Persona B — Nadya & Faris (Baru Menikah)**
- Nadya (26) & Faris (30), menikah 1 tahun lalu
- Sudah punya rencana beli rumah dan rencana punya anak
- Butuh alat untuk tracking keuangan bersama dan dokumentasi keputusan penting
- Pain point: sering lupa hasil diskusi penting, tidak ada catatan bersama

---

## 3. Problem Statement

1. **Komunikasi tidak terstruktur** — Pasangan membicarakan hal penting secara ad-hoc tanpa dokumentasi, sehingga mudah terlupakan atau diperdebatkan ulang.
2. **Perencanaan finansial terasa berat** — Aplikasi keuangan yang ada terasa seperti "kerja", bukan aktivitas bersama yang menyenangkan.
3. **Tidak ada ruang untuk Selaras** — Setelah hari H pernikahan, tidak ada aplikasi yang mendampingi pasangan menavigasi fase-fase kehidupan berikutnya.
4. **Topik sensitif sulit diinisiasi** — Topik seperti parenting, tempat tinggal, atau pembagian peran domestik sulit dimulai secara organik tanpa "pemantik".

---

## 4. Solusi

Aplikasi **"Selaras"** dengan pendekatan:

- **Phase-based experience** — Fitur menyesuaikan fase kehidupan pasangan secara otomatis
- **Conversational UI** — Input terasa seperti ngobrol, bukan mengisi form
- **Bite-sized interactions** — Setiap sesi bisa selesai dalam 2–5 menit
- **Shared space** — Satu akun bersama, semua terasa kolaboratif
- **Low pressure, high insight** — Tidak membebani tapi menghasilkan pemahaman yang dalam

---

## 5. Fitur & Scope

### 5.1 Fase Kehidupan (Phase System)

Pengguna memilih fase aktif saat onboarding dan dapat mengubahnya kapan saja:

```
[ ] Masa Tunangan
[ ] Persiapan Pernikahan  
[ ] Baru Menikah (0–2 tahun)
[ ] Menantikan Anak
[ ] Keluarga Muda
[ ] Keluarga Berkembang
```

Fitur yang tampil di dashboard otomatis disesuaikan dengan fase aktif.

---

### 5.2 MVP (Fase 1 — Masa Tunangan & Persiapan Nikah)

#### F01 — Onboarding & Couple Setup
- Registrasi dengan Google OAuth atau email
- Invite pasangan via link unik atau kode 6 digit
- Pilih fase kehidupan aktif
- Ice-breaker pertanyaan pertama bersama
- **Acceptance criteria:** Pasangan terhubung dalam < 3 menit, tanpa form panjang

#### F02 — Shared Dashboard
- Snapshot kondisi perencanaan (progress ring per kategori)
- Upcoming tasks & reminders
- Streak check-in bersama
- Quick action: tambah catatan, jawab pertanyaan mingguan
- **Acceptance criteria:** Semua info utama terlihat dalam satu layar tanpa scroll

#### F03 — Topics to Explore *(Life Decision Checklist versi chill)*
- Daftar topik penting dalam format card yang bisa di-swipe
- Kategori: Keuangan, Tempat Tinggal, Parenting, Karir, Nilai & Gaya Hidup, Keluarga Besar
- Setiap topik berisi 3–5 pertanyaan conversational
- Status per topik: Belum Dibahas / Sedang Dibahas / Sudah Sepakat
- Emoji reaction dari pasangan di setiap jawaban
- **Acceptance criteria:** Satu topik bisa diselesaikan dalam < 5 menit

#### F04 — Decision Journal
- Catatan hasil diskusi dan keputusan bersama
- Format bebas (text) + tag kategori
- Bisa ditandai sebagai "Keputusan Final" atau "Masih Diskusi"
- Arsip yang bisa dicari dan difilter
- Export sebagai PDF
- **Acceptance criteria:** Pencarian hasil jurnal < 2 detik

#### F05 — Wedding Budget Planner
- Setup total budget target
- Kategori default: Venue, Catering, Dokumentasi, Busana, Dekorasi, Hiburan, Lain-lain (customizable)
- Input pengeluaran per item dengan status: Planned / Booked / Paid
- Progress bar budget vs aktual per kategori
- Summary total sisa budget
- **Acceptance criteria:** Bisa dioperasikan satu tangan di mobile

#### F06 — Question of the Week
- Satu pertanyaan refleksi dikirim setiap minggu (push notification / in-app)
- Masing-masing menjawab secara terpisah
- Jawaban dibuka bersama setelah keduanya selesai menjawab
- Arsip pertanyaan & jawaban lama
- **Acceptance criteria:** Engagement rate > 50% pasangan yang aktif menjawab tiap minggu

#### F07 — Monthly Check-in
- Check-in harian singkat: mood, energy, dan catatan opsional
- Rekap bulanan dengan tren mood/energy dan 3–5 pertanyaan refleksi ringan
- Framing rekap: "Monthly Date Night Questions" bukan review bulanan
- **Acceptance criteria:** Check-in harian selesai < 1 menit dan rekap bulanan selesai < 5 menit

---

### 5.3 Fase 2 — Baru Menikah

#### F08 — Household Agreement
- Template kesepakatan rumah tangga (pembagian tugas, pengelolaan uang, dll.)
- Format conversational, bisa dicicil
- Versi final bisa di-export sebagai PDF

#### F09 — Shared Financial Plans
- Ruang diskusi untuk menyepakati prioritas finansial bersama
- Catatan kesepakatan, prioritas, target waktu opsional, dan status diskusi
- Tidak mencatat transaksi, kontribusi tabungan, progress tracker detail, atau milestone finansial

#### F10 — Financial Check
- Input ringkasan pemasukan, pengeluaran, tabungan/investasi, dan kewajiban bersama satu kali per bulan
- Refleksi finansial singkat untuk membaca kondisi pasangan tanpa mencatat transaksi harian
- Summary bulanan: surplus/defisit dihitung otomatis
- Histori check-in bulanan yang dapat dikaitkan dengan Shared Financial Plans

---

### 5.4 Fase 3 — Keluarga Muda *(Roadmap)*

- **F11 — Parenting Plan:** Dokumentasi kesepakatan pola asuh
- **F12 — Family Financial Planning:** Dana pendidikan anak, asuransi
- **F13 — Child Milestone Tracker:** Dikaitkan dengan keputusan finansial

### 5.5 Fase 4 — Jangka Panjang *(Roadmap)*

- **F14 — Annual Family Review:** Refleksi tahunan terstruktur
- **F15 — Legacy Planning:** Rencana pensiun dan aset keluarga
- **F16 — Resource Library:** Konten edukatif per fase

---

## 6. UX & Design Principles

### 6.1 Tone of Voice
- **Warm & intimate** — seperti teman yang peduli, bukan aplikasi korporat
- **Playful tapi dewasa** — tidak childish, tidak kaku
- **Encouraging** — setiap progress dirayakan, tidak ada judgement

### 6.2 Micro-copy Examples

| Generic | Selaras |
|---|---|
| "Data tidak lengkap" | "Hmm, kayaknya ada yang kelewat 👀" |
| "Selamat datang" | "Hei, senang kalian di sini 🌱" |
| "Error terjadi" | "Aduh, ada yang error. Coba lagi ya?" |
| "Simpan" | "Oke, tersimpan!" |

### 6.3 Visual Direction
- **Palet warna:** Warm neutrals + satu accent color yang bold (sage green atau terracotta)
- **Tipografi:** Display font yang berkarakter + body font yang bersih dan readable
- **Dark mode:** Tersedia sebagai opsi default
- **Ilustrasi:** Minimal, lebih ke iconography yang bersih
- **Whitespace:** Generous — tidak crowded
- **Animasi:** Micro-interactions pada milestone & celebration moments

### 6.4 Prinsip Interaksi
- Progressive disclosure — satu hal pada satu waktu
- Bite-sized — setiap sesi ≤ 5 menit
- Conversational — pertanyaan, bukan form label
- Shared reactions — emoji reaction di setiap konten bersama

---

## 7. Technical Requirements

### 7.1 Stack

| Layer | Teknologi |
|---|---|
| Frontend | Vue 3 (Composition API) + Vite |
| Styling | Tailwind CSS |
| PWA | vite-plugin-pwa + Workbox |
| Backend | Supabase (PostgreSQL + Auth + Realtime + Storage) |
| Hosting | Netlify |
| Auth | Google OAuth + Magic Link |
| Notifikasi | Web Push Notification (PWA) |

### 7.2 Non-functional Requirements

| Aspek | Target |
|---|---|
| **Performance** | First Contentful Paint < 1.5 detik |
| **Offline** | Core features tersedia offline (PWA) |
| **Mobile** | Touch-first, operasional satu tangan |
| **Realtime** | Perubahan dari satu pasangan langsung terlihat di pasangan lain |
| **Security** | Row Level Security (RLS) — data pasangan tidak bisa diakses akun lain |
| **Availability** | 99.5% uptime |

### 7.3 Data Privacy
- Semua data bersifat private per couple
- Tidak ada iklan, tidak ada data yang dijual ke pihak ketiga
- Export data tersedia (GDPR-friendly)
- Soft delete — data tidak langsung hilang saat dihapus

---

## 8. Success Metrics

### 8.1 Activation
- % pasangan yang terhubung dalam 24 jam setelah registrasi > 70%
- % yang menyelesaikan onboarding + 1 topik pertama > 60%

### 8.2 Engagement
- Weekly active couples > 40% dari total registered
- Question of the Week answer rate > 50%
- Average session duration: 3–7 menit (bite-sized, bukan lama)

### 8.3 Retention
- Month 1 retention > 50%
- Month 3 retention > 30%

---

## 9. Risiko & Mitigasi

| Risiko | Dampak | Mitigasi |
|---|---|---|
| Engagement drop setelah wedding | Tinggi | Phase system yang membuat app tetap relevan post-wedding |
| Topik sensitif memicu konflik | Sedang | Framing non-judgmental + disclaimer di topik sensitif |
| Salah satu pasangan tidak aktif | Tinggi | Gentle reminder + fitur tetap berguna untuk satu orang |
| Data privacy concern | Tinggi | Transparency page + mudah export/delete data |
| Scope creep saat development | Sedang | MVP strict sesuai F01–F07, fase 2 hanya setelah validasi |

---

## 10. Timeline & Milestone

| Milestone | Target | Scope |
|---|---|---|
| **M1 — MVP Alpha** | Bulan 1–2 | F01, F02, F03, F04 |
| **M2 — MVP Beta** | Bulan 3 | F05, F06, F07 |
| **M3 — Public Launch** | Bulan 4 | Bug fixes, polish, onboarding optimization |
| **M4 — Fase 2** | Bulan 5–7 | F08, F09, F10 |
| **M5 — Fase 3** | Bulan 8–12 | F11, F12, F13 |

---

## 11. Open Questions

- [ ] Bagaimana handle jika pasangan berpisah/batal menikah? (data ownership)
pemilik akun bisa menghapus akun dan data yang ada
- [ ] Apakah "Question of the Week" dibuat manual atau AI-generated?
buat AI-generated
- [ ] Nama aplikasi final — "Selaras" atau nama lain?
ya, nama final menggunakan Selaras

---

*Dokumen ini adalah living document. Update seiring perkembangan diskusi dan validasi.*
