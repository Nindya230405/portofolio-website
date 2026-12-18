---
name: Junior Web Developer CV Landing Page
version: 1.0.0
target: Google Stitch Handover
audience:
  - Recruiter Perusahaan (HR & Tech Recruiter)
  - Klien Freelance
persona: Mahasiswa Semester 7 — Junior Web Developer
themes:
  - light
  - dark
colors:
  light:
    background: "#F8FAFC"
    surface: "#FFFFFF"
    surfaceSubtle: "#F1F5F9"
    border: "#E2E8F0"
    textPrimary: "#0F172A"
    textSecondary: "#475569"
    textMuted: "#64748B"
    primary: "#2563EB"
    primaryHover: "#1D4ED8"
    primaryForeground: "#FFFFFF"
    accentSuccess: "#059669"
    accentSuccessBg: "#ECFDF5"
  dark:
    background: "#0B1120"
    surface: "#111827"
    surfaceSubtle: "#1E293B"
    border: "#1F2937"
    textPrimary: "#F8FAFC"
    textSecondary: "#CBD5E1"
    textMuted: "#94A3B8"
    primary: "#60A5FA"
    primaryHover: "#93C5FD"
    primaryForeground: "#0B1120"
    accentSuccess: "#34D399"
    accentSuccessBg: "#064E3B"
typography:
  fontSans: "Plus Jakarta Sans"
  fontMono: "JetBrains Mono"
  scale:
    display:
      fontSize: "2.75rem"
      lineHeight: "1.15"
      fontWeight: 700
      letterSpacing: "-0.025em"
    h2:
      fontSize: "1.875rem"
      lineHeight: "1.25"
      fontWeight: 700
      letterSpacing: "-0.02em"
    h3:
      fontSize: "1.25rem"
      lineHeight: "1.35"
      fontWeight: 600
    body:
      fontSize: "1rem"
      lineHeight: "1.65"
      fontWeight: 400
    small:
      fontSize: "0.875rem"
      lineHeight: "1.5"
      fontWeight: 500
    tag:
      fontSize: "0.8125rem"
      lineHeight: "1.2"
      fontWeight: 500
spacing:
  xs: "4px"
  sm: "8px"
  md: "16px"
  lg: "24px"
  xl: "32px"
  2xl: "48px"
  3xl: "72px"
  sectionGap: "88px"
rounded:
  sm: "6px"
  md: "12px"
  lg: "16px"
  xl: "24px"
  full: "9999px"
---

# DESIGN.md — Junior Web Developer CV Landing Page

## 1. Overview
**Clean Technical Editorial**: Desain landing page CV untuk mahasiswa semester 7 yang melamar posisi **Junior Web Developer** sekaligus menerima proyek **freelance**. Nuansa visual dirancang bersih, terstruktur, dan modern seperti portofolio engineering masa kini—cukup formal untuk meyakinkan **recruiter perusahaan**, namun tetap ramah dan komunikatif untuk **klien freelance**.

Prioritas utama desain ini adalah **kecepatan pemindaian (*scannability*)**: dalam 30 detik pertama, pengunjung harus langsung melihat siapa pemilik profil, 3 kalimat pengenalan diri, kategori keahlian teknis, 3 bukti proyek nyata, serta jalur kontak langsung melalui LinkedIn dan Gmail.

---

## 2. Colors
Sistem warna mendukung **Light Mode** (default) dan **Dark Mode** melalui toggle di header, dengan rasio kontras minimal **WCAG AA (4.5:1)** untuk seluruh teks dan tombol utama.

### Light Mode (Default — Crisp Paper & Cobalt)
- **Background (`#F8FAFC`):** Kanvas utama abu-abu sangat muda agar mata nyaman dan kartu `#FFFFFF` terlihat kontras tanpa bayangan berat.
- **Surface (`#FFFFFF`) & Surface Subtle (`#F1F5F9`):** Latar kartu proyek, form kontak, dan tag skill.
- **Text Primary (`#0F172A`) & Secondary (`#475569`):** Tinta slate gelap untuk keterbacaan optimal.
- **Primary (`#2563EB`) / Foreground (`#FFFFFF`):** Biru kobalt profesional untuk tombol aksi utama (CTA), tautan aktif, dan aksen fokus.
- **Status / Availability (`#059669` di atas `#ECFDF5`):** Digunakan khusus untuk badge status *"Open to Work & Freelance"*.

### Dark Mode (Deep Slate & Sky Cobalt)
- **Background (`#0B1120`) & Surface (`#111827`):** Latar gelap bernuansa midnight slate yang nyaman untuk developer dan recruiter saat membaca malam hari.
- **Surface Subtle (`#1E293B`) & Border (`#1F2937`):** Pemisah halus antar kartu dan tag skill.
- **Text Primary (`#F8FAFC`) & Secondary (`#CBD5E1`):** Teks terang dengan kontras tinggi tanpa silau putih murni.
- **Primary (`#60A5FA`) / Foreground (`#0B1120`):** Biru langit cerah agar tombol utama dan tautan tetap menonjol di atas latar gelap sambil menjaga kontras teks tombol.

---

## 3. Typography
Menggunakan pasangan font yang rapi, modern, dan mendukung karakter Bahasa Indonesia & Inggris dengan jelas:
- **Heading & Body (`Plus Jakarta Sans`):** Memberi kesan profesional, bersih, dan humanis untuk profil, deskripsi proyek, serta salinan *About*.
- **Technical Metadata & Tags (`JetBrains Mono`):** Digunakan secara hemat pada label kategori skill, badge tech stack di kartu proyek, dan label kecil (*eyebrow label*) untuk memperkuat identitas seorang web developer.

### Hirarki Teks
- **Hero Display (`2.75rem` desktop / `2rem` mobile, Bold):** Nama lengkap + role (*Junior Web Developer*).
- **Section Heading (`1.875rem`, Bold):** Judul tiap bagian (`About`, `Skills`, `Projects`, `Contact`).
- **Card Title (`1.25rem`, SemiBold):** Judul proyek dan sub-kategori skill.
- **Body (`1rem`, Regular, line-height `1.65`):** Paragraf 3 kalimat di *About* dan deskripsi proyek.
- **Tag / Pill (`0.8125rem`, Medium):** Label teknologi di *Skills* dan *Projects*.

---

## 4. Layout
- **Container:** `max-width: 1120px`, rata tengah (*centered*), dengan horizontal padding `20px` (mobile) dan `32px` (desktop).
- **Spacing Scale:** Mengikuti kelipatan dasar **8px** (`8px`, `16px`, `24px`, `32px`, `48px`, `72px`) dengan jarak antar-section `88px` di desktop dan `64px` di mobile.
- **Grid System:**
  - **Desktop (`>= 1024px`):** 12-column grid untuk section split (*Hero* & *Contact*) dan 3-column equal grid untuk *Projects*.
  - **Tablet (`768px - 1023px`):** 2-column grid untuk *Projects*, Hero tetap split atau menumpuk rapi.
  - **Mobile (`< 768px`):** Seluruh layout menjadi 1 kolom vertikal (*single-column stack*); pada Hero, foto boleh berada di atas atau tepat di bawah headline agar langsung terlihat di *above-the-fold*.

---

## 5. Elevation & Depth
Menggunakan pendekatan **Flat Tonal Layering + Subtle Hairline Borders** (minim bayangan tebal agar terasa ringan dan modern):
- **Level 0 (Canvas):** Background halaman (`#F8FAFC` / `#0B1120`).
- **Level 1 (Cards & Form Surface):** Surface `#FFFFFF` / `#111827` dengan border tipis `1px solid` (`#E2E8F0` / `#1F2937`).
- **Level 2 (Interactive Hover):** Kartu proyek naik halus (`translateY(-2px)`), warna border menguat ke aksen `Primary` opacity rendah, dan shadow lembut `0 10px 25px -5px rgba(15, 23, 42, 0.08)` (light mode).
- **Sticky Header:** Latar semi-transparan dengan efek *backdrop blur* dan border bawah `1px solid`.

---

## 6. Shapes
Konsisten menggunakan sudut membulat modern tanpa tercampur sudut tajam ekstrem:
- **Buttons & Inputs (`12px` / `md`):** Terasa ramah namun tegas untuk tombol CTA, input form, dan tombol toggle.
- **Project Cards, Photo Frame & Contact Box (`16px` / `lg`):** Memberi struktur bersih pada kartu proyek dan bingkai foto Hero.
- **Skill Tags, Status Badge & Icon Toggle (`9999px` / `full`):** Bentuk pil (*pill*) untuk membedakan tag/kategori dari tombol aksi utama.

---

## 7. Components & Page Blueprint (Handover Spec)

### 7.1 Sticky Top Navigation
- **Kiri:** Wordmark nama / monogram developer.
- **Tengah/Kanan:** 4 tautan anchor (`About`, `Skills`, `Projects`, `Contact`).
- **Ujung Kanan:** **Dark Mode Toggle** (ikon matahari/bulan dalam tombol pil/bulat `40x40px`, dengan state jelas untuk Light & Dark Mode dan status tersimpan di preferensi browser).

### 7.2 Hero Section (`Split + Foto`)
- **Layout:** 2 kolom asimetris (7 kolom teks di kiri, 5 kolom foto di kanan; gap `48px`).
- **Konten Kiri:**
  1. **Status Pill:** Titik hijau kecil + teks *"Mahasiswa Semester 7 • Open to Junior Web Dev & Freelance"*.
  2. **Headline (H1):** Nama Lengkap + sub-title peran **Junior Web Developer**.
  3. **Value Statement (1-2 baris):** Ringkasan singkat fokus membangun web aplikasi yang cepat, responsif, dan terstruktur.
  4. **Action Group:**
     - Primary Button: *"Lihat Proyek"* (scroll ke `#projects`).
     - Secondary Outlined Button: *"Hubungi Saya"* (scroll ke `#contact`).
- **Konten Kanan:**
  - **Foto Profil:** Rasio `4:5` atau `1:1`, sudut `16px`, border tipis `1px solid`, latar netral agar wajah terlihat jelas dan profesional.

### 7.3 About Section (`3 Kalimat Tentang Saya`)
- **Layout:** Kartu/blok editorial lebar maksimal `720px` agar nyaman dibaca (*optimal reading measure*), dengan judul section *"Tentang Saya"* di kiri atau atas.
- **Struktur 3 Kalimat Wajib:**
  - *Kalimat 1 (Identitas):* Status sebagai mahasiswa semester 7 yang berfokus pada pengembangan web.
  - *Kalimat 2 (Kompetensi):* Kebiasaan membangun aplikasi web end-to-end (tampilan antarmuka hingga integrasi backend/database).
  - *Kalimat 3 (Tujuan):* Kesiapan bergabung sebagai Junior Web Developer di tim perusahaan maupun membantu kebutuhan klien freelance.

### 7.4 Skills Section (`Tag per Kategori`)
- **Layout:** Daftar atau grid kategori yang terstruktur rapi (3 kelompok kategori dalam kartu ringan atau baris terpisah):
  1. **Frontend:** Tag pil untuk teknologi antarmuka (contoh placeholder: `HTML5`, `CSS3`, `JavaScript`, `React`, `Tailwind CSS`).
  2. **Backend & Database:** Tag pil untuk teknologi server & data (contoh placeholder: `Node.js`, `PHP / Laravel`, `REST API`, `MySQL`, `PostgreSQL`).
  3. **Tools & Workflow:** Tag pil untuk alat kerja (contoh placeholder: `Git & GitHub`, `Postman`, `Figma`, `VS Code`).
- **Visual Tag:** Background `surfaceSubtle`, teks `textPrimary`, ukuran `0.8125rem`, padding `6px 14px`, sudut `full`.

### 7.5 Projects Section (`Grid 3 Kartu`)
- **Layout:** Grid 3 kolom sejajar (`grid-cols-3` desktop, `1` kolom mobile, gap `24px`).
- **Struktur Tiap Kartu Proyek:**
  1. **Thumbnail Preview:** Rasio `16:9` di bagian atas kartu (gambar/mockup UI proyek, sudut melengkung mengikuti kartu).
  2. **Project Category / Context Label:** Label mono kecil (misal: *"Proyek Kuliah"*, *"Personal Project"*, atau *"Freelance"*).
  3. **Project Title (H3):** Nama proyek yang jelas dan deskriptif.
  4. **Summary (maks. 2-3 baris):** Masalah yang diselesaikan & hasil utamanya.
  5. **Tech Stack Tags:** 3-4 pill kecil di bagian bawah deskripsi.
  6. **Card Footer Links:** 2 tautan ringkas (*Live Demo* + *GitHub Repo*) dengan ikon eksternal.

### 7.6 Contact Section (`Tombol Gmail + Link LinkedIn` & `Form Gmail`)
- **Layout:** 2 kolom seimbang (Split kiri: Profil Kontak & CTA cepat; Split kanan: Form Gmail).
- **Kolom Kiri — Direct Channels:**
  - Headline ajakan: *"Mari Terhubung"* + 1 kalimat ajakan untuk recruiter & klien freelance.
  - **Tombol Gmail (Primary/Featured Action):** Tombol tegas dengan ikon email/Gmail untuk langsung membuka compose email ke alamat pemilik (disertai opsi salin alamat email).
  - **Link LinkedIn (Professional Link):** Tombol/kartu tautan rapi dengan ikon LinkedIn khusus untuk recruiter meninjau profil lengkap.
- **Kolom Kanan — Form Gmail (Interactive Handoff):**
  - **Field Input:**
    1. *Nama Lengkap* (Text input)
    2. *Keperluan* (Select/Pill toggle: *"Rekrutmen Perusahaan"* atau *"Proyek Freelance"*)
    3. *Pesan Singkat* (Textarea)
  - **Tombol Submit:** *"Kirim via Gmail"*
  - **Alur Interaksi (UX Behavior):**
    - Untuk landing page statis tanpa backend email: saat user menekan submit:
      1. Validasi field wajib terisi.
      2. Susun parameter subjek & isi pesan secara otomatis dari input form.
      3. Buka **Gmail Compose** di tab baru (dengan `to`, `subject`, dan `body` sudah terisi otomatis) serta tampilkan **Toast Notification** konfirmasi (*"Draft email dibuka di Gmail."*).

### 7.7 Footer (Minimalis)
- Satu baris ringkas: Copyright nama pemilik + pengingat tautan cepat ke LinkedIn & Gmail.

---

## 8. Do's and Don'ts

### Do's
- **Jaga keterbacaan 30 detik:** Pastikan ukuran font, jarak antar-bagian, dan kontras Light/Dark mode membuat recruiter langsung menangkap *Role*, *About*, *Skills*, dan *Projects*.
- **Gunakan tinggi kartu seragam:** Pastikan ketiga kartu di *Projects* memiliki tinggi sejajar di desktop agar grid terlihat presisi.
- **Prioritaskan aksesibilitas keyboard & mobile:** Semua tombol, tautan, form input, dan Dark Mode toggle harus nyaman ditekan di layar sentuh (minimal touch target `40x40px`) dan memiliki *focus ring* yang jelas.
- **Berikan umpan balik visual yang jelas pada Form Gmail:** Pastikan validasi input jelas dan beri notifikasi singkat saat draft email dibuka di Gmail (atau saat email disalin).

### Don'ts
- **Jangan penuhi layar dengan dekorasi berlebihan:** Hindari animasi berat, partikel, atau *gradient* warna-warni yang menurunkan kesan profesional bagi recruiter.
- **Jangan gunakan progress bar persentase di bagian Skills** (misal *"HTML 85%"*): Tetap gunakan **tag per kategori** sesuai spesifikasi karena jauh lebih objektif dan dipercaya tech recruiter.
- **Jangan sembunyikan link LinkedIn:** Pastikan link LinkedIn terlihat jelas di area Contact sebagai jalur utama recruiter perusahaan.
- **Jangan campur gaya sudut ekstrem:** Jangan menggabungkan kartu bersudut tajam (`0px`) dengan tombol bulat penuh di komponen sejenis di luar aturan *Shapes* di atas.
