# Aplikasi Bahasa Sahabat Nabi — Al-Qalam (القَلَم)

Aplikasi web pembelajaran bahasa Arab interaktif bergaya Duolingo untuk anak-anak, remaja, dan dewasa — mencakup **4 Mustawa** bertingkat, dengan **Mustawa 1** disusun mengikuti kurikulum resmi **Silsilah Ta'lim al-Lughah al-'Arabiyyah** (Universitas Islam Imam Muhammad bin Su'ud).

## Fitur Utama

### 1. Mustawa 1 — Kurikulum Silsilah (4 Materi • 96 Pelajaran • 480 Soal)
Setiap pelajaran terdiri dari **2 Bagian**:
- **Bagian 1 (`الدَّرْسُ` — Materi Pembelajaran)**: kosakata baru beraudio, dialog/kalimat bacaan/ayat tafsir, papan latihan Khat (khusus Qira'ah), serta tombol *Dengar Semua Materi*.
- **Bagian 2 (`التَّدْرِيبَاتُ` — Latihan Tanya Jawab)**: 5 soal interaktif per pelajaran (4 pilihan ganda + 1 susun kalimat/kata).

Rincian 4 Materi Mustawa 1:
1. **الاستماع (*Marhalah Istima' / Kitabush Shuwar*)** — 17 pelajaran dalam 5 tema percakapan dasar.
2. **القراءة والكتابة والخط (*Qira'ah, Kitabah & Khat*)** — 32 pelajaran sesuai urutan huruf resmi Silsilah (`ب ت م ر ف د ل ن س ش ز ج ث ذ ك ق ص ض ط ظ خ غ ح هـ ع أ/ء و ي`) + 4 kaidah (*Tasydid*, *Al Qamariyah & Syamsiyah*, *Tanwin*, *Ta' Marbuthah*), dilengkapi tabel 4 bentuk huruf & **papan kanvas latihan menulis Khat interaktif**.
3. **التعبير (*Ta'bir*)** — 32 pelajaran dalam 9 tema ungkapan & dialog sehari-hari.
4. **التفسير (*Tafsir*)** — 15 pelajaran (*Isti'adzah & Basmalah*, *Al-Fatihah*, *Al-'Ashr* s.d. *An-Nas*) lengkap dengan ayat, kosakata, dan faidah tafsir.

### 2. Kamus Mu'jam Mustawa 1 Terintegrasi
- Memuat **357 kosakata** Mustawa 1 dari kitab *Mu'jam*.
- Pencarian cepat berdasarkan tulisan Arab (dengan/tanpa harakat) maupun arti Bahasa Indonesia, filter per materi, dan tombol audio pengucapan di setiap kata.

### 3. Mustawa 2 – Mustawa 4
- Masing-masing terdiri dari 30 level tanya jawab bertingkat (total **186 pelajaran** untuk seluruh 4 Mustawa).

### 4. Pengalaman Belajar Interaktif & Suara Emosional Alami
- **4 Ekspresi Maskot Onta + Zoom Spotlight**: bengong/netral, tertawa saat benar, menangis saat salah, dan tertawa melompat saat naik level.
- **Kesempatan Kedua**: jawaban salah pertama memberi kesempatan mencoba lagi sebelum menampilkan jawaban benar.
- **Efek Suara Menang & Sorakan Meriah**: fanfare kemenangan + tepuk tangan di setiap jawaban benar, serta sorak meriah saat naik level/mustawa.
- **Suara Alami (Neural-Ranked Web Speech)**: pilihan suara Arab & Indonesia yang dapat diatur dan diuji langsung di menu Pengaturan.

### 5. Manajemen Akun, Database Admin & Laporan WhatsApp
- **Registrasi & Login Peserta** serta **Panel Database Admin** untuk memantau progres tiap peserta (termasuk rincian 4 materi Mustawa 1), mengedit akses level, reset/hapus peserta, dan ekspor/backup CSV & JSON.
- **Tombol Laporan Naik Level ke WhatsApp Admin** (`085159900486`) otomatis dengan format ucapan pencapaian level/materi.

## Cara Menjalankan

Aplikasi ini bersifat **mandiri (single-file HTML)** tanpa perlu instalasi *build tool* atau server backend:

1. Buka file [`index.html`](./index.html) langsung di browser modern (Chrome, Edge, Safari, atau Firefox), **atau**
2. Aktifkan **GitHub Pages** pada repositori ini (Settings → Pages → Branch `main` / root) agar bisa diakses langsung secara daring dari HP maupun komputer.

### Akun Demo Bawaan
- **Peserta**: username `ahmad`, password `1234`
- **Admin**: username `admin`, password `admin123`
