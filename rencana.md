# Rencana Landing Page CV — Junior Web Developer

## 1. Ringkasan Produk
- **Profil Pemilik:** Mahasiswa Semester 7 yang melamar posisi **Junior Web Developer** serta membuka layanan proyek **freelance**.
- **Target Pembaca:**
  - **Recruiter Perusahaan:** Membutuhkan gambaran cepat mengenai keahlian teknis, pengalaman proyek, dan tautan profil profesional (LinkedIn).
  - **Klien Freelance:** Membutuhkan bukti hasil karya nyata dan jalur komunikasi yang cepat, profesional, dan mudah diakses (Gmail).
- **Tujuan Utama:** Pengunjung dapat memahami kapabilitas dan kesiapan kerja dalam waktu kurang dari 30 detik, lalu terdorong untuk menghubungi lewat jalur yang tersedia.

---

## 2. Alur Pengguna (*User Flow*)
- **Alur Recruiter:** Masuk ke halaman → membaca profil singkat & status ketersediaan di Hero → memindai 3 kalimat *About* → mengecek *Skills* per kategori & 3 *Projects* → klik **Link LinkedIn** untuk meninjau riwayat profesional atau mengirim pesan resmi.
- **Alur Klien Freelance:** Masuk ke halaman → melihat hasil karya pada 3 kartu *Projects* → mengisi **Form Gmail** atau langsung menekan **Tombol Gmail** untuk mulai diskusi proyek.

---

## 3. Rencana Struktur Halaman & Konten

### A. Header / Navigasi (Minimalis)
- **Kiri:** Nama atau inisial pemilik.
- **Kanan:** Tautan navigasi antar-section (`About`, `Skills`, `Projects`, `Contact`) + **Dark Mode Toggle** agar mudah dijangkau di seluruh halaman.

### B. Hero (`Split + Foto`)
- **Kolom Kiri (Teks & Aksi):**
  - Label status: *"Mahasiswa Semester 7 • Terbuka untuk Junior Web Dev & Freelance"*.
  - Headline: Nama lengkap + role utama (**Junior Web Developer**).
  - Sub-headline singkat (1–2 baris): Nilai jual utama dalam membangun aplikasi web yang rapi, fungsional, dan responsif.
  - Tombol CTA utama: Mengarah ke bagian *Projects* dan *Contact*.
- **Kolom Kanan (Visual):**
  - Foto diri yang bersih, pencahayaan jelas, dan terlihat profesional/ramah.

### C. About (`3 Kalimat Tentang Saya`)
Menggunakan formula 3 kalimat agar padat dan cepat dipahami:
1. **Identitas:** Siapa kamu saat ini (mahasiswa semester 7 + fokus di pengembangan web).
2. **Kekuatan / Kebiasaan:** Apa yang biasa kamu kerjakan atau bangun (misal: mengubah kebutuhan/desain menjadi aplikasi web menggunakan teknologi modern).
3. **Tujuan:** Kesempatan apa yang sedang kamu cari (posisi Junior Web Developer *full-time/internship* atau proyek freelance).

### D. Skills (`Tag per Kategori`)
Dikelompokkan dalam bentuk *badge/tag* agar mudah dipindai tanpa terasa menumpuk:
- **Frontend:** Bahasa, styling, atau framework antarmuka yang dikuasai.
- **Backend & Database:** Bahasa/framework server dan database yang pernah digunakan.
- **Tools & Workflow:** Alat kerja sehari-hari (version control, API testing, desain, editor).

### E. Projects (`Grid 3 Kartu`)
Menampilkan **3 proyek terbaik** dalam layout grid 3 kolom di desktop (otomatis menjadi 1 kolom di layar HP). Setiap kartu memiliki struktur seragam:
- **Thumbnail / Preview** proyek.
- **Judul & Konteks Peran** (proyek kuliah, proyek pribadi, atau proyek klien).
- **Deskripsi Singkat (2 baris):** Masalah yang diselesaikan dan hasilnya.
- **Tag Tech Stack** yang dipakai pada proyek tersebut.
- **Tautan:** Demo langsung (*Live Site*) dan/atau repositori kode (*GitHub*).

### F. Contact (`Tombol Gmail + Link LinkedIn`) & Interaksi (`Form Gmail`)
- **Link LinkedIn:** Jalur profesional utama bagi recruiter perusahaan untuk meninjau profil dan menghubungi.
- **Tombol Gmail:** Akses cepat 1 klik bagi recruiter maupun klien freelance untuk langsung membuka jendela tulis email (Compose Gmail / mailto) ke alamat email pemilik.
- **Form Gmail *(Catatan Teknis PM)*:**
  - Karena landing page CV umumnya berupa halaman statis tanpa backend email sendiri, **Form Gmail** dapat langsung menyusun subjek & isi email secara otomatis.
  - **Alur UX yang disiapkan:** Pengunjung mengisi form singkat (*Nama*, *Keperluan: Rekrutmen / Freelance*, dan *Pesan*). Saat tombol kirim ditekan, halaman membuka **Gmail Compose** di tab baru (dengan alamat tujuan, subjek, dan isi pesan sudah terisi otomatis), disertai tombol salin alamat email sebagai cadangan jika pengunjung tidak menggunakan Gmail di browser. *(Jika nanti ingin kirim pesan langsung tanpa pindah tab, form ini dapat dihubungkan ke layanan form statis seperti Formspree).*

### G. Interaksi: `Dark Mode Toggle`
- Mengubah tampilan antara tema terang (*light*) dan gelap (*dark*) dengan kontras teks yang tetap nyaman dibaca.
- Menyimpan preferensi tema pengunjung di browser agar tidak reset saat halaman dimuat ulang.

---

## 4. Roadmap Pengerjaan (Bertahap)
1. **Fase 1 — Siapkan Konten & Aset:** Kumpulkan foto profil, tulis 3 kalimat *About*, susun daftar *Skills* per kategori, serta lengkapi judul, deskripsi, screenshot, dan link untuk 3 *Projects*.
2. **Fase 2 — Handover Desain:** Gunakan dokumen spesifikasi visual di [DESIGN.md](./DESIGN.md) sebagai acuan saat menyusun UI di Google Stitch.
3. **Fase 3 — Bangun Struktur & Responsivitas:** Implementasikan tata letak Hero hingga Contact agar tampil rapi di layar laptop maupun HP.
4. **Fase 4 — Pasang Interaksi:** Implementasikan *Dark Mode Toggle* dan alur otomatis pada *Form Gmail*.
5. **Fase 5 — Uji Kelayakan (*QA Check*):** Uji semua link (LinkedIn, Gmail, demo & GitHub proyek), periksa keterbacaan di light & dark mode, serta pastikan profil dapat dipahami dalam 15–30 detik.

---

## 5. Catatan Tambahan PM (Opsional)
Karena jalur kontak email sudah tersedia lewat **Tombol Gmail** dan **Form Gmail**, kebutuhan administrasi HR untuk menghubungi via email sudah terpenuhi. Kamu tinggal menambahkan tombol **Unduh CV (PDF)** di area Hero atau di dekat tautan LinkedIn secara opsional apabila dokumen CV sudah siap.
