# Catatan Riwayat Pembaruan ASTIPA

Dokumen ini memuat perjalanan pengembangan sistem **Analitik Statistik Pengadilan Agama (ASTIPA)** dari versi paling mutakhir di bagian atas hingga versi awal di bagian bawah, disusun dengan bahasa yang mudah dipahami oleh pimpinan, aparatur pengadilan, instansi mitra, dan masyarakat.

---

## Versi 3.6.11 — Perbaikan Pembersihan Memori Aman pada Hosting Tanpa Ekstensi Tambahan
- **Perbaikan Layanan Masuk & Enkripsi Lintas Hosting:** Memperbaiki kendala gagal masuk pada server hosting yang memakai mode penyandian bawaan tanpa ekstensi tambahan, sehingga proses masuk akun, verifikasi dua langkah, dan seluruh layanan keamanan kembali berjalan normal.

---

## Versi 3.6.1 — Dukungan Penuh Penyandian Modern & Tanda Tangan Digital di Seluruh Hosting
- **Kesiapan Lintas Hosting Satuan Kerja:** Menambahkan dukungan pengamanan bawaan tanpa bergantung pada pengaturan tambahan server hosting, sehingga perlindungan data rahasia modern, pembersihan memori sensitif, dan pemeriksaan keaslian tanda tangan digital paket pembaruan tetap aktif penuh di berbagai konfigurasi layanan web.
- **Pelaporan Status Kepatuhan Lebih Jelas:** Menampilkan keterangan mode perlindungan aktif secara akurat pada menu Rapor Kepatuhan Keamanan agar pimpinan dan pengelola langsung mengetahui status pengamanan server.

---

## Versi 3.6.0 — Penguatan Keamanan Berlapis, Perlindungan Data Pribadi, & Verifikasi Pembaruan Resmi
- **Penguatan Penyimpanan Rahasia & Kata Sandi:** Memperbarui perlindungan data rahasia tersimpan ke standar penyandian modern yang tetap mengenali data lama secara otomatis, menambah dukungan lapisan pengaman tambahan untuk kata sandi akun, serta menghapus jejak data rahasia dari memori segera setelah selesai dipakai.
- **Keamanan Pencarian, Ekspor, & Validasi Server:** Memindahkan pencarian dan ekspor data sensitif (seperti NIK, nama pihak, orang tua, dan akta cerai) agar tidak pernah muncul di alamat tautan peramban, membersihkan tampilan kata sandi sementara saat halaman ditutup, serta memperketat pembatasan panjang, format, dan metode permintaan di seluruh layanan data.
- **Keutuhan Audit & Verifikasi Pembaruan Resmi:** Meningkatkan ketahanan segel berantai riwayat akses instansi mitra agar tahan modifikasi dengan tetap membaca catatan lama secara utuh, serta mengaktifkan verifikasi tanda tangan digital resmi pada paket pembaruan sistem sehingga hanya rilis sah yang dapat dipasang.

---

## Versi 3.5.28 — Penyelarasan Data & Peran Federasi, Sinkronisasi 18 Tabel SIPP, & Tipografi Kartu Perkara Editorial
- **Penyelarasan Data & Peran Federasi:** Menyelaraskan paket ringkasan federasi agar 100% bersumber dari data aktif satuan kerja (bebas data pribadi), memblokir akses instansi mitra ke hub federasi tingkat satuan kerja, serta mengunci cakupan wilayah provinsi pada tingkat Pengadilan Tinggi Agama.
- **Kelengkapan Sinkronisasi Mirror SIPP (18 Tabel):** Menambahkan dukungan sinkronisasi alasan perkara non-cerai, referensi wilayah resmi hingga tingkat desa/kelurahan, dan data amar nafkah istri, dengan deteksi tabel otomatis yang aman untuk versi SIPP lama maupun baru.
- **Tipografi Kartu Perkara & Panduan Instalasi:** Memperbesar judul pada kartu foto jenis perkara di beranda dengan huruf serif putih formal bergaya editorial, melengkapi tutorial pembangkitan kunci pengaman dan jadwal otomatis di Buku Panduan Instalasi, serta memperbarui 4 buku panduan PDF ke versi 3.5.28.

---

## Versi 3.5.27 — Penguatan Keamanan & Audit Mendalam, Perbaikan Analitik, & Pembaruan 4 Buku Panduan Ramah Awam
- **Penguatan Keamanan & Rotasi Kunci:** Menambah dukungan verifikasi berlapis agar kode QR laporan resmi lama tetap sah saat kunci pengaman diganti berkala, pelacakan identitas kunci pada dokumen terverifikasi, peningkatan pengamanan otorisasi instansi asal, serta pembersihan konfigurasi lama yang sudah tidak terpakai.
- **Perlindungan Audit, Akun, & Privasi:** Memperkuat verifikasi keutuhan rantai catatan audit, memperbaiki kesinambungan sesi setelah aktivasi verifikasi dua langkah (kode pengaman 6 digit), menerapkan kode pengaman terbaru sekali pakai untuk aksi sensitif manajemen pengguna, memperketat pemeriksaan alamat jaringan jarak jauh, serta menyamarkan nama desa mitra pada tajuk dokumen ekspor.
- **Perbaikan Analitik, Ekspor, & Media Beranda:** Memperbaiki ketepatan penyimpanan sementara dasbor untuk filter multi-klasifikasi dan simulasi instansi, menyinkronkan seluruh filter lanjutan ke ekspor PDF dan Excel, memperbaiki perhitungan durasi akta cerai dan skor risiko, menambah jeda ketik otomatis pada pencarian, menyegarkan cache foto Hero dan 17 foto jenis perkara, serta membangun ulang 4 buku panduan PDF versi 3.5.27 dengan bahasa ramah awam.

---

## Versi 3.5.26 — Filter Multi-Select Klasifikasi & Desa, Target Satker Dinamis, Peta Mode Gelap Bebas API Key, & Halaman Verifikasi Editorial
- **Filter Multi-Select & Desa / Kelurahan:** Klasifikasi Perkara kini mendukung pemilihan multi-jenis (`IN (...)` dengan validasi RBAC/Casbin per item) dan filter Desa / Kelurahan dikembalikan pada bar filter utama — tersinkron penuh ke ekspor Excel & PDF.
- **Target Rasio Penyelesaian per Satker:** Metrik `Target SEMA 85%` diganti menjadi `Target Satker {N}%` yang dapat dikonfigurasi secara persisten di server melalui Pengaturan Sistem (`50%–100%`, default `85%`), serta menghapus duplikasi metrik SEMA & memperbaiki bug `7370%` pada Sorotan Prioritas.
- **Peta Sebaran Wilayah & Mode Gelap:** Mengganti tile CARTO mode gelap (`API KEY REQUIRED`) dengan OpenStreetMap gratis + raster dark paint, menambah pencarian cepat kecamatan, popup transparan ber-blur dengan tombol tutup besar + dukungan tombol `Esc`, serta memperbaiki lebar sidebar saat diciutkan.
- **Kepatuhan Dispensasi Kawin & Halaman Verifikasi:** Memisahkan Calon Mempelai dan Pemohon Orang Tua/Wali pada ekspor PDF & Excel (PERMA No. 5/2019), serta memutakhirkan halaman verifikasi dokumen dengan masthead gelap, ledger editorial bersih, dan footer kaca transparan.

---

## Versi 3.5.25 — Penyempurnaan Beranda Publik, 17 Foto Kartu Perkara 9:16, Alasan Perkara Non-Cerai SIPP, & Ekspor PDF Register Lengkap
- **Beranda Publik & Statistik Perkara:** Grafik tren bulanan monotone cubic dengan area fill & titik data bulanan, dropdown tahun pembanding flat institutional, tabel 4 kolom CSS Grid rapi, 3 kartu foto ber-accordion dengan rincian rata-rata/bulan serta sebaran hingga 5 kabupaten/kota dinamis, modal *Cek detail* kaca zamrud transparan, Hero Slide 2 baru bebas artefak, serta optimasi `poster` & `prefers-reduced-motion` untuk koneksi daerah.
- **17 Foto Kartu Perkara Netral (9:16):** Seluruh 17 klasifikasi perkara kini menggunakan seri fotografi *editorial still-life* 9:16 yang seragam, bebas wajah (aman UU PDP), dan bebas teks/logo satker (siap replikasi seluruh PA se-Indonesia).
- **Perbaikan Persistensi Instansi Mitra (`Bank`):** Mengganti `array_replace_recursive` dengan penggabungan list-safe di `SettingsService` agar pilihan mitra yang di-uncheck tidak muncul kembali setelah pembaruan versi.
- **Register Induk, Dispensasi Kawin, & Format Tanggal Indonesia:** Menyelaraskan seluruh tanggal tampilan ke format Indonesia, mengintegrasikan alasan terstruktur SIPP (`perkara_alasan_nikah`) untuk 6 perkara non-cerai, menyesuaikan drawer Dispensasi Kawin dengan UU No. 16/2019 & PERMA No. 5/2019, merapikan tabel Register Induk & label Cerai Talak/Gugat, serta menyederhanakan dropdown profil.
- **Ekspor PDF & Excel:** PDF kini menyertakan lampiran Register Induk lengkap, sebaran geografis dinamis (Top Desa / Top Kecamatan / Lintas Kabupaten), watermark tanggal cetak tipis di setiap halaman, dan peringatan kerahasiaan UU PDP di footer; Excel ikut memuat alasan non-cerai & tanggal format Indonesia.

---

## Versi 3.5.24 — Optimasi Paket Rilis Hosting (~4x Lebih Ringkas), Cache Video 1 Tahun, & Pembaruan Skrinsut 4 Buku Panduan
- **Optimasi Ukuran Paket Rilis Hosting:** Mengecualikan berkas pengembangan, tangkapan layar mentah, dan arsip buku panduan versi lama dari paket distribusi hosting sehingga ukuran paket menyusut drastis dan proses pembaruan otomatis di satuan kerja berjalan jauh lebih cepat.
- **Performa & Cache Media:** Menambahkan kebijakan cache 1 tahun untuk media video beranda/login/sidebar, dimensi eksplisit pada logo masthead, kompresi gambar hero seluler, serta membersihkan tautan ganda pada tampilan seluler.
- **Pembaruan 4 Buku Panduan Resmi PDF (`v3.5.24`):** Memutakhirkan seluruh buku panduan resmi dengan tangkapan layar antarmuka terbaru.

---

## Versi 3.5.23 — Penyempurnaan Responsif Seluler, Netralisasi Box Pengaturan, & Pembersihan Widget Verifikasi Masuk
- **Responsif Seluler & Tata Letak Beranda:** Mencegah tabrakan antara logo ASTIPA dan tombol Masuk Portal pada layar ponsel, mengembalikan alur gulir natural pada perangkat seluler sambil mempertahankan 3 layar penuh pada desktop, serta memperbesar area sentuh tautan navigasi gulir.
- **Poles Antarmuka Pengaturan & Halaman Masuk:** Menetralkan latar kotak hijau muda pada tab Pengaturan Sistem agar serasi di mode terang maupun gelap, serta menghapus kotak pembungkus dan label berlebih di sekitar widget verifikasi keamanan pada halaman masuk.
- **Pembaruan 4 Buku Panduan Resmi PDF:** Memutakhirkan seluruh buku panduan resmi ke edisi 3.5.23.

---

## Versi 3.5.22 — Beranda 3 Layar Penuh dengan Hero Video Ambient, Navbar & Login Kaca Transparan, Sidebar Ambient, & SEO 100
- **Beranda Publik 3 Layar Penuh & Hero Video Ambient:** Menata ulang beranda publik menjadi tiga layar penuh yang rapi (Beranda Hero, Seputar Perkara, dan Instansi Mitra beserta Footer) dengan navigasi gulir halus, animasi ikon gulir di setiap layar, tiga video ambient ringan untuk perangkat desktop (otomatis berganti saat selesai diputar) dengan gambar cepat untuk perangkat seluler, menu slide vertikal di sisi kiri, serta navbar transparan di atas hero yang dilengkapi animasi logo transparan penuh.
- **Halaman Masuk, Footer, & Modal Dokumentasi Kaca Transparan:** Menghadirkan kartu masuk, footer beranda dan halaman masuk, serta jendela dokumentasi (Keamanan Sistem, Privasi & UU PDP, Hak Cipta & Lisensi, Panduan Fitur, dan Riwayat Versi) bergaya kaca gelap transparan yang tetap tajam dibaca, didukung video latar ambient tanpa jeda pada halaman masuk.
- **Sidebar Dasbor Ambient & Optimasi Performa/SEO:** Menambahkan latar video ambient bergerak halus bertema transformasi berkas menuju data digital aman pada sidebar dasbor yang terkunci rapi di layar, menyelaraskan sorotan tombol menu aktif bergaya kaca beraksen emas, menghaluskan pergerakan deretan instansi mitra, menambahkan berkas petunjuk indeks peramban untuk skor SEO 100, serta memutakhirkan empat buku panduan resmi PDF ke edisi 3.5.22.

---

## Versi 3.5.21 — Poles Visual Beranda, Animasi Masthead Reveal, Hero PTSP & Merah Putih, & Tata Letak Panel MoU
- **Animasi Masthead & Proporsi Navbar:** Memperbesar dan menyempurnakan animasi reveal logo ASTIPA pada navbar beranda publik dengan latar putih menyatu sempurna serta logo putih-emas pada footer Zamrud gelap.
- **Poles Beranda Publik & Hero:** Menambahkan Bendera Merah Putih pada foto gedung prototipe Pengadilan Agama, memperbarui visual layanan PTSP Pengadilan Agama, membersihkan indikator pill atas dan titik kuning pada hero, menghapus kotak tanda tambah pada tiga kartu perkara utama, serta menyelaraskan latar seksi Instansi Mitra menjadi putih bersih tanpa garis batas.
- **Perbaikan Antarmuka Dasbor & Tata Kelola MoU:** Memperbaiki pemotongan nama akun pada bilah atas, merapikan judul halaman masuk menjadi dua baris seimbang, serta memperbarui panel Masa Berlaku MoU dengan filter sejajar, sakelar aktif/nonaktif ringkas, dan baris tombol simpan yang rapi.

---

## Versi 3.5.20 — Identitas Brand Baru ASTIPA, Animasi Masthead & Login, Visual Hero Prototipe PA, & Koreksi Logika Perkara
- **Pembaruan Identitas Brand Menyeluruh:** Menghadirkan logo ASTIPA baru berdesain datar geometris (huruf A Zamrud dengan segitiga 3 simpul data Emas) di seluruh antarmuka (header, sidebar, halaman masuk, footer, favicon, laporan PDF, dan materi cetak/panduan), dilengkapi animasi masthead ringan pada beranda publik serta video latar ambient pada halaman masuk yang menghormati preferensi pengurangan gerak.
- **Visual Hero Umum Prototipe Pengadilan Agama:** Memperbarui tiga gambar utama beranda menjadi visual umum berstandar prototipe gedung Pengadilan Agama Mahkamah Agung RI, ruang koordinasi analitik, dan layanan publik (PTSP) berseragam Batik Mahkamah Agung RI agar siap direplikasi di seluruh satuan kerja.
- **Koreksi Akurasi Hukum Acara Perkara:** Menyelaraskan urutan pihak pada Cerai Gugat (Istri sebagai Penggugat pada baris pertama) dan Cerai Talak (Suami sebagai Pemohon pada baris pertama), membedakan pemisah pihak kontensius (*lawan*) dan permohonan (*&*), menampilkan orang tua/wali pemohon pada Register Induk Dispensasi Kawin sambil mempertahankan analitik pada calon mempelai, mengkhususkan penanda inisiator hanya untuk perkara perceraian, menangkap Pemohon II pada perkara permohonan, serta menempatkan Izin Poligami sebagai perkara kontensius.
- **Penyempurnaan Antarmuka & 4 Buku Panduan Resmi:** Menyembunyikan scrollbar horizontal pada marquee instansi mitra, meringkas judul tab peramban menjadi `ASTIPA`, serta memutakhirkan empat buku panduan resmi PDF ke edisi terbaru.

---

## Versi 3.5.19 — Penguatan Keamanan Maksimum, Penyempurnaan Antarmuka 5 Fase, Laporan Cetak Eksekutif 2 Halaman, & 4 Buku Panduan Resmi
- **Penguatan Keamanan Maksimum & Autentikasi Dua Faktor (2FA):** Meningkatkan kekuatan kode pemulihan darurat 2FA menjadi 64-bit, mewajibkan konfirmasi kata sandi saat ini untuk pembuatan ulang maupun penonaktifan 2FA dengan pembatasan percobaan, serta menghapus bersih kunci rahasia dan kode pemulihan saat 2FA dinonaktifkan.
- **Perlindungan Lapisan Server, Sinkronisasi, & Federasi:** Menambahkan header keamanan isolasi sumber daya, menyembunyikan informasi versi server, memperketat perlindungan direktori internal, memperketat penyaringan kueri pada sinkronisasi mirror satu arah, membatasi beban payload federasi, serta memperkuat perlindungan hak akses dan sanitasi tautan.
- **Penyempurnaan Antarmuka & Pengalaman Pengguna:** Menyelaraskan tampilan datar dan editorial pada mode terang, gelap, dan kontras tinggi, meningkatkan aksesibilitas serta tampilan perangkat seluler, dan menyamakan validasi masukan di sisi peramban maupun server.
- **Laporan Cetak Eksekutif 2 Halaman:** Menghadirkan laporan cetak eksekutif 2 halaman dengan grafik vektor tajam yang mengikuti seluruh filter aktif serta membersihkan komponen usang yang tidak lagi dipakai.
- **Pembaruan 4 Buku Panduan Resmi:** Memutakhirkan empat buku panduan resmi PDF beserta daftar rilis agar selaras dengan seluruh peningkatan keamanan dan antarmuka terbaru.

---

## Versi 3.5.18 — Laporan PDF A4 Portrait, Idle Sesi 15 Menit, Bahasa Umum, & Perapian Konfigurasi
- **Laporan PDF A4 Portrait Resmi:** Mengubah orientasi ekspor PDF ke A4 Portrait agar ruang baca lebih lega, proporsional, dan rapi saat dicetak maupun diarsipkan.
- **Pengetatan Idle Sesi (15 Menit):** Menurunkan batas waktu tidak aktif sesi dari 60 menit menjadi 15 menit (dapat diatur melalui `SESSION_IDLE_TIMEOUT` antara 5–60 menit).
- **Penyederhanaan Istilah & Perbaikan Tombol Filter:** Mengganti istilah teknis `LI.PA.8` menjadi bahasa umum (*Alasan Utama Resmi*), menghapus tombol `Ringkas` ganda pada bilah filter dasbor, serta menetralkan warnanya.
- **Perapian Contoh Konfigurasi:** Menyusun ulang berkas contoh lingkungan sehingga hanya memuat variabel yang masih aktif dan berlaku.

---

## Versi 3.5.17 — Akselerasi Basis Data Snapshot Terindeks (16x–96x Lebih Cepat) & Pembaruan 4 Buku Panduan Resmi
- **Akselerasi Muat Halaman via Snapshot Terindeks:** Menambahkan pembangunan ulang tabel snapshot perkara terindeks secara atomik tanpa henti layanan pada setiap siklus sinkronisasi dan penyegaran data, sehingga kueri beranda dan dasbor meningkat kecepatannya 16 hingga 96 kali lipat tanpa menyentuh basis data SIPP kantor.
- **Penyempurnaan Analisis Indeks Mirror:** Memastikan seluruh 12 tabel mirror teranalisis penuh setelah setiap sinkronisasi agar perencana kueri langsung memakai indeks komposit terbaru.
- **Pembaruan 4 Buku Panduan PDF Resmi:** Menyelaraskan sampul dan blok kode buku panduan ke gaya editorial terbuka tanpa kotak hijau penuh maupun latar mint, serta memutakhirkan bab instalasi dan arsitektur teknis sesuai metode sinkronisasi mirror satu arah terbaru.

---

## Versi 3.5.16 — Rombak Halaman Awal & Tabel PDF Publikasi Eksekutif + Penyelarasan Judul Login
- **Halaman Awal PDF Eksekutif Asimetris:** Merombak halaman pertama laporan PDF resmi menjadi masthead yudisial rata kiri dengan stempel kendali dokumen di kanan atas, garis aksen ganda Zamrud-Emas, dossier bar 4 kolom berlapis ivory, KPI ledger asimetris, serta susunan dua kolom sejajar untuk Klasifikasi Perkara dan Faktor Penyebab Perceraian Utama.
- **Tabel Publikasi dengan Bar Proporsi Inline:** Menghapus header abu-abu generik, menggantinya dengan header tipografi transparan micro-tracked bergaris atas Zamrud, menambahkan bar distribusi proporsional inline pada rekap klasifikasi, alasan cerai, dan sebaran kecamatan, serta memisahkan sebaran kecamatan dan register perkara ke halaman tersendiri.
- **Penyelarasan Judul Halaman Login:** Mengganti judul utama halaman masuk menjadi kepanjangan resmi **Analitik Statistik Pengadilan Agama**.

---

## Versi 3.5.15 — Portal Login Full-Bleed, Sumber Sinkronisasi Tunggal + Auto-Index DB Mirror, & Akurasi PDF Perkara
- **Desain Ulang Halaman Login:** Menghadirkan tata letak dua kolom penuh di atas latar gedung dengan scrim Zamrud gelap, kartu autentikasi semi-transparan gelap, tombol utama emas, serta Cloudflare Turnstile mode gelap sambil mempertahankan seluruh alur 2FA, CAPTCHA lokal, dan identitas satker dinamis.
- **Sumber Sinkronisasi Tunggal & Auto-Index DB Mirror:** Mengunci sumber data perkara pada basis data mirror lokal yang dipasok satu arah via agen push bertanda tangan kriptografis (tanpa port MySQL kantor terbuka ke internet), sekaligus memasang 15 indeks komposit kinerja tinggi + `ANALYZE TABLE` secara otomatis pada setiap siklus sinkronisasi.
- **Akurasi Laporan PDF & Perhitungan Sumber Data:** Memperbaiki label pihak perkara kontensius (`lawan`) vs permohonan/voluntair (`&` atau tunggal), mengecualikan perkara permohonan dari kolom penggugat, menyaring perkara non-akta (Dicabut/Gugur/NO/Ditolak) dari hitungan alasan cerai publik, menambahkan seksi rekapitulasi faktor penyebab perceraian utama pada PDF, serta meluweskan tipografi PDF memakai pasangan Serif/Sans dan garis batu halus.
- **Kesiapan Replikasi Satker:** Menghilangkan path hardcoded berkas state pada skrip agen sinkronisasi dan fallback nama satker pada footer dasbor.

---

## Versi 3.5.14 — Pembersihan Total Elemen Kotak/Pill, Gaya Editorial PDF Resmi, & Penguatan Sinkronisasi
- **Pembersihan Elemen Kotak & Pill Lintas Halaman:** Menetralkan seluruh latar kotak berwarna hijau, krem, dan merah muda pada token tema, modal dokumentasi, panel keamanan, dan halaman bukti zona integritas menjadi garis aksen tipis dan tipografi datar yang tenang, serta memindahkan seluruh gradasi statis ke berkas gaya terpusat.
- **Pembaruan Tata Letak PDF Resmi & 4 Buku Panduan:** Menyelaraskan tampilan cetak laporan PDF dasbor dan empat buku panduan resmi ke gaya editorial bergaris tipis yang bersih (tanpa kotak hijau, tanpa pill pastel, serta tabel horizontal rapi dengan penomoran halaman konsisten).
- **Penguatan Keamanan Sinkronisasi & Bypass Darurat 2FA:** Menambahkan dukungan akun penulis terpisah untuk basis data mirror, pengamanan tanda tangan kriptografis berantai dengan penanda sekali pakai anti-ulang pada sinkronisasi 12 tabel lokal, serta pencatatan audit dan peringatan dasbor bila mode pemulihan darurat 2FA diaktifkan.

---

## Versi 3.5.13 — Poles Visual Seputar Perkara & Dukungan Tabel Jadwal Sidang
- **Poles Visual Seputar Perkara:** Menyelaraskan warna grafik (Zamrud untuk tahun berjalan, abu batu netral untuk tahun pembanding, emas putus-putus untuk perkara lain), sumbu Y kelipatan bulat, dropdown perbandingan bersih tanpa aksen mint, tipografi editorial `Newsreader` + `Public Sans`, serta baseline sejajar pada tiga kartu perkara utama.
- **Dukungan Tabel `perkara_jadwal_sidang`:** Menambahkan `perkara_jadwal_sidang` ke daftar tabel sinkronisasi (total 12 tabel) pada basis data mirror lokal.

---

## Versi 3.5.12 — Kompatibilitas Penuh Dump MySQL 5 pada Sinkronisasi SIPP
- **Kompatibilitas Output MySQL 5:** Mengizinkan direktif standar `saved_cs_client` serta `DISABLE/ENABLE KEYS` khusus 11 tabel whitelist pada endpoint penerima sinkronisasi SIPP.
- **Pencegahan False Reject Teks Perkara:** Mengabaikan isi string literal dan komentar kolom saat memindai kata kunci terlarang sehingga teks perkara yang mengandung tanda baca atau kata teknis umum tetap diterima dengan aman.

---

## Versi 3.5.11 — Perbaikan Pemuatan Konfigurasi Awal Sinkronisasi SIPP
- **Perbaikan Pembacaan Token Sinkronisasi:** Memuat konfigurasi lingkungan lebih awal pada endpoint penerima sinkronisasi SIPP agar token, status produksi, dan daftar proxy tepercaya terbaca sejak awal permintaan.
- **Dokumentasi Cadangan DB Mirror:** Memperjelas panduan penggunaan basis data mirror terpisah agar basis data SIPP Web tetap utuh sebagai cadangan rollback.

---

## Versi 3.5.10 — Push Sinkronisasi Langsung DB SIPP Lokal ke Hosting cPanel
- **Sinkronisasi Otomatis Tanpa SIPP Web:** Menambahkan endpoint penerima HTTPS bertanda tangan kriptografis khusus 11 tabel pilihan yang dibutuhkan dasbor, lengkap dengan penyegaran otomatis tampilan data dan pembersihan cache statistik.
- **Agen Pengirim Ringan untuk Server Linux Kantor:** Menambahkan skrip Bash otomatis yang kompatibel dengan MySQL 5 dan berjalan terjadwal via cron memakai akun basis data baca-saja tanpa membuka port basis data ke internet publik.

---

## Versi 3.5.9 — Penguatan Keamanan Proxy/IP, Akurasi Data & Label Editorial, serta Pembaruan 4 Buku Panduan Resmi
- **Penguatan Keamanan & Kepatuhan UU PDP:** Memperketat validasi Pakta Integritas agar menolak nilai string non-persetujuan, memvalidasi header proxy tepercaya hanya dari loopback atau daftar proxy resmi, menyamakan respons penolakan kode verifikasi QR agar bebas enumerasi, memperketat validasi domain anti-bot Turnstile, dan mensterilkan awalan formula pada ekspor CSV data terbuka.
- **Tampilan Wilayah Desa & Akurasi Label Dasbor:** Menampilkan nama desa sesuai kewenangan wilayah secara bawaan bagi instansi terkait, menyeragamkan label `Calon <17 Th` dan satuan calon pada dispensasi kawin, memformat angka desimal koma Indonesia secara konsisten, memisahkan menu *Register Induk* di sidebar tanpa sorotan ganda, serta menghadirkan *Ringkasan Naratif* sesuai permintaan.
- **Poles Halaman Publik & 4 Buku Panduan Resmi:** Merapikan spasi periode, persentase koma Indonesia, garis dasar tiga kartu utama, navigasi panah serta gradasi tepi pada daftar instansi mitra, memperbarui 17 tangkapan layar terbaru, dan menerbitkan ulang empat buku panduan resmi PDF.

---

## Versi 3.5.8 — Integrasi Cloudflare Turnstile Anti-Bot (dengan Fallback CAPTCHA Lokal) & Pembersihan Kode Uji
- **Cloudflare Turnstile Anti-Bot di Halaman Masuk:** Menyambungkan `TurnstileService` ke endpoint autentikasi (validasi token `≤2048` karakter, `action=login`, dan kecocokan hostname), memperbarui CSP untuk `https://challenges.cloudflare.com`, serta menambahkan widget Turnstile (`render=explicit`) di halaman login yang otomatis menggantikan CAPTCHA SVG lokal saat `TURNSTILE_ENABLED=true` di `.env` dan jatuh balik otomatis ke CAPTCHA lokal bila nonaktif.
- **Pembersihan Total Referensi Lama:** Menghapus seluruh sisa referensi modul lama di berkas pengujian, komentar CSS, dan standar kode.

---

## Versi 3.5.7 — Token Desain Editorial Kertas Hangat, Primitif Zero-Shadow & Pembersihan Anti-Slop Lintas Halaman
- **Token Semantik & Primitif UI Zero-Shadow:** Menambahkan 12 token status bernuansa kertas hangat (`--status-ok/warn/danger/neutral` + surface/border) di `theme.css`, menyeragamkan radius seluruh dialog, sheet, dropdown, alert, avatar, card, dan sidebar ke `2px` tanpa drop-shadow, serta memigrasikan seluruh warna dingin di halaman login ke token hangat.
- **Pembersihan Kotak Bersarang, Chip Pastel & Tombol Baris Berulang:** Mengganti seluruh banner `border-l-2`/`border-l-4` pastel, kotak bersarang di *Evaluasi Kinerja*, chip kuning `+Ke-2` di *Faktor Penyebab*, tombol kotak berulang per baris di *Register Induk*, serta merapikan popup peta kecamatan menjadi daftar ledger datar berlebar proporsional.

---

## Versi 3.5.6 — Penyempurnaan UI Halaman Perkara (Anti-Slop Data-Dense) & Pemulihan Pustaka Panduan
- **UI Halaman Perkara Lebih Tajam & Padat Data:** Menghilangkan baris filter kedua yang redundan pada kondisi default, meratakan toolbar pencarian & kuota buka masking di atas tabel Register Induk menjadi satu baris datar, serta mengganti kurva grafik tren bulanan yang terlalu melengkung dengan garis lurus tajam bertitik data.
- **Pemulihan Pustaka Panduan (Manual Book):** Mengembalikan menu dan layanan *Pustaka Panduan* multi-versi lengkap dengan kontrol akses RBAC per peran (internal maupun instansi mitra).

---

## Versi 3.5.5 — Pemfokusan Ruang Lingkup ASTIPA & Pemangkasan Modul Non-Inti
- **Pemangkasan Modul Non-Inti (~4.959 baris):** Menghapus modul operasional internal yang tumpang tindih dengan SIPP/KINSATKER (`Pantau PTSP & Putusan`, `Keuangan & Panjar`, `Sosio-Ekonomi & ASN`, `Upaya Hukum & Kualitas`), tab `Laporan & Analisis`, `Pustaka Panduan`, Survei IKM, Tunnel Helper, serta sisa halaman template bawaan (`apps`, `tasks`).
- **Sidebar & Navigasi Lebih Ringkas:** Memfokuskan menu hanya pada inti ASTIPA (*Statistik & Layanan*, *Tata Kelola Mitra & UU PDP*, *Sistem & Regulasi* dengan satu pintu *Pedoman Regulasi*), sambil mempertahankan penuh dukungan **Federasi Multi-Satker / PTA**.

---

## Versi 3.5.4 — Tata Letak Editorial Peradilan V2, Penguatan Audit Keamanan, Metrik Akta Cerai & Penghapusan Onboarding
- **Tata Letak Editorial Peradilan V2 (Ruang Kerja Internal):** Menerapkan pembaruan visual bergaya editorial resmi di seluruh ruang kerja terautentikasi — garis identitas emas-zamrud, kartu datar bergaris halus, baris filter 1-baris ringkas di desktop, tab garis bawah, palet grafik monokrom zamrud, panel *Catatan Anomali & Sorotan*, peta wilayah terintegrasi tabel peringkat kecamatan, serta penyeragaman tipografi dan radius komponen (`2px`).
- **Penguatan Keamanan Lanjutan:** Memperketat validasi pengalihan pasca-login (*open redirect*) terhadap segmen jalur relatif, menormalisasi parameter kunci cache dasbor beserta pembersihan otomatis berkas cache kedaluwarsa (*garbage collection*), menyeragamkan respons perubahan email mitra agar anti-enumerasi, serta menambahkan lapisan cache dan header `Cache-Control` pada endpoint Open Data SDI.
- **Metrik Akta Cerai (BHT) di Gerbang Publik:** Menambahkan sub-metrik jumlah **Akta Cerai** yang telah berkekuatan hukum tetap (BHT) pada kartu Perceraian di halaman depan agar publik dapat melihat perbandingan langsung antara beban perkara perceraian dan perceraian yang tuntas.
- **Penghapusan Total Tutorial Onboarding & Daftar Periksa Awal:** Menghapus seluruh komponen tur interaktif, widget misi, kartu daftar periksa penyiapan awal, endpoint API onboarding, serta skema dan migrasi tabel `user_onboarding_progress` agar ruang kerja langsung siap pakai tanpa gangguan pop-up.

---

## Versi 3.5.3 — Penguatan Keamanan Berlapis (Autentikasi, RBAC, Rate-Limiting & Minimisasi Data UU PDP)
- **Isolasi Akses & Kewenangan Buka Masking:** Menolak metode HTTP selain `GET`/`POST` dan mengunci atribusi `as_instansi` di register buka masking, membatasi perubahan konfigurasi jaringan *remote* SIPP serta operasi DDL skema khusus untuk Administrator, memvalidasi cakupan kabupaten/kota pada pembaruan MoU mitra, dan mewajibkan pergantian kata sandi saat login pertama (`force_reset`) untuk akun yang baru dibuat Administrator.
- **Penguatan Sesi, 2FA & Pemulihan Akun:** Memblokir perpanjangan sesi usang pada rotasi ID sesi berkala, melarang reset 2FA terhadap akun sendiri lewat jalur darurat admin serta mewajibkan verifikasi OTP segar sekali pakai, menonaktifkan perubahan otomatis kebijakan global 2FA oleh non-Administrator, mengikat sidik jari sesi seketika pasca-login, mencabut token perubahan email tertunda ketika kata sandi direset/diubah, dan mencegah enumerasi email pada akun mitra.
- **Rate-Limiting Atomik & Minimisasi Cache PDP:** Memperbaiki celah deteksi pencarian data sensitif ketika parameter `search_mode` dikosongkan pada instansi mitra, menjadikan pencatatan batas laju (*rate limiter*) atomik dan *fail-closed* untuk bucket autentikasi kritis, membatasi pengajuan kuota tambahan tertunda maksimal 3 per hari, menghapus penyimpanan sementara daftar perkara mentah dari cache gerbang publik, serta menggunakan kelas pengecualian domain aman dan penulisan berkas gambar unggahan secara atomik.

---

## Versi 3.5.2 — Penguatan Proteksi Arsip Pembaruan, Persistensi Mode Pembaruan & Perbaikan Akurasi Analitik
- **Penguatan Pemeriksaan Keamanan Arsip Pembaruan:** Memperbaiki pemeriksaan atribut tautan simbolis pada ekstraktor arsip bawaan agar perlindungan keamanan paket pembaruan berjalan penuh pada seluruh konfigurasi peladen bersama maupun mandiri.
- **Persistensi Sakelar Mode Pembaruan Sistem:** Memperbaiki penyimpanan pilihan mode pembaruan (*Notifikasi*, *Otomatis*, *Manual*) di menu Pengaturan agar selalu tersimpan permanen.
- **Perbaikan Akurasi Analitik & Performa Dasbor:** Memperbaiki penetapan kelompok usia dominan pada analisis sosio-demografi, menjaga ketahanan filter kuota saat parameter tidak baku, menambahkan nilai bawaan aman pada narasi ikhtisar, serta menstabilkan cache daftar kecamatan di dasbor.

---

## Versi 3.5.1 — Sinkronisasi Otomatis Master Wilayah dari SIPP & Pembersihan Skema Replikasi
- **Sinkronisasi Otomatis Master Wilayah Nasional (Baca-Saja SIPP):** Saat satuan kerja pengadopsi memilih kabupaten yurisdiksi di menu Pengaturan atau menjalankan instalasi awal, ASTIPA kini otomatis mengisi nama lengkap provinsi, kabupaten/kota, kecamatan, hingga desa/kelurahan langsung dari tabel referensi resmi SIPP secara baca-saja tanpa memerlukan berkas daftar wilayah eksternal.
- **Perbaikan Keselarasan Skema & Pembersihan Tabel Lama:** Memperbaiki pengisian kode provinsi pada daftar kabupaten untuk kompatibilitas mode ketat basis data serta membersihkan tabel wilayah tunggal lama yang sudah tidak digunakan.

---

## Versi 3.5.0 — Analitik Bawaan 100% Lokal Deterministik, Peningkatan UX Pencarian & Tampilan Tersimpan, serta Konsistensi Hak Cipta Penuh
- **Mesin Analitik 100% Lokal Deterministik (Mandiri & Patuh UU PDP Penuh):** Seluruh komponen pratinjau antarmuka eksperimental telah dihapus tuntas sehingga ASTIPA 100% menjalankan mesin analisis statistik lokal deterministik di server satuan kerja tanpa ketergantungan layanan eksternal, lengkap dengan penyegaran panduan pengguna, buku pedoman PDF, dan uji regresi otomatis.
- **Peningkatan Kemudahan Pakai Dasbor (UX Gelombang 1 & 2):** Menambahkan pencarian cerdas deteksi otomatis (NIK, nomor perkara, akta cerai, nama pihak), pencarian perintah cepat berbahasa Indonesia (`Ctrl+K`), kamus istilah peradilan kontekstual, sinkronisasi filter ke tautan URL siap salin, tampilan filter tersimpan per pengguna, tombol urungkan filter, serta pita perhatian eksekutif pada halaman Ikhtisar.
- **Standarisasi Penuh Header Hak Cipta & Pembaruan Rapor Kepatuhan:** Menyeragamkan seluruh 101 berkas PHP sesuai UU No. 28 Tahun 2014 (skor kepatuhan hak cipta 100%) dan memperbarui Rapor Kepatuhan Keamanan & SPBE agar memverifikasi pemrosesan analitik lokal penuh.

---

## Versi 3.4.0 — Panduan Interaktif Berbasis Peran & Kewenangan Mitra serta Filter Alasan Cerai
- **Panduan Interaktif Berbasis Peran & Kewenangan Mitra:** Kartu Sambutan Kewenangan (cakupan perkara, wilayah hukum, hak ekspor maupun kuota pembukaan penyamaran, serta dasar mandat) diikuti tur sorotan interaktif aksi langsung lintas tab dasbor (*Ikhtisar*, *Sebaran Wilayah*, *Faktor Penyebab*, *Daftar Perkara*), tiga jalur tujuan cepat, daftar misi mengambang lintas perangkat, dan bilah navigasi samping yang menyesuaikan enam profil pengguna internal maupun instansi mitra.
- **Sinkronisasi Progres Lintas Perangkat & Putar Ulang Kapan Saja:** Status penyelesaian panduan tersimpan di basis data aplikasi per akun pengguna, disertai tombol putar ulang **Panduan** pada tajuk dasbor, ikon kompas di bilah atas, serta menu **Profil → Mulai Ulang Panduan Interaktif**.
- **Filter Alasan Cerai pada Bilah Penyaring & Lencana Aktif:** Menyediakan pilihan alasan perceraian langsung di bilah penyaring maupun laci filter lanjutan beserta penanda aktif sekali hapus yang menyaring alasan utama maupun kedua.

---

## Versi 3.3.0 — Penyempurnaan Pengalaman Dasbor, Identitas Visual & Analitik Lapis Ganda Alasan Perceraian
- **Analitik Lapis Ganda Alasan Perceraian (Utama & Kedua):** Membaca faktor penyebab utama maupun faktor kedua/penyerta secara terpisah tanpa penghitungan ganda pada total resmi laporan, lengkap dengan deteksi ketersediaan kolom lintas satuan kerja serta pembaruan tampilan data otomatis saat peningkatan versi.
- **Jendela Rincian Faktor Penyebab & Ketahanan:** Mengeklik faktor penyebab pada tabel silang atau daftar alasan dominan kini membuka jendela analisis berisi perbandingan peran utama vs kedua, peta kombinasi pasangan faktor, proporsi gugat vs talak, dampak anak, rerata usia perkawinan, sebaran kecamatan teratas, tren bulanan, serta filter instan ke daftar perkara.
- **Penyempurnaan Pengalaman Pengguna Dasbor:** Menambahkan pita judul ringkas, bilah aksi cepat satu klik, papan penyaring yang ringkas di komputer dan laci filter ramah seluler, telusur langsung dari kartu ringkasan angka, navigasi cepat bawah di ponsel, panduan singkat 3 langkah, daftar kesiapan 4 langkah di Pengaturan, serta penyederhanaan istilah bilah samping ke bahasa Indonesia yang lugas.
- **Pembaruan Identitas Visual & Pratinjau Tautan:** Menambahkan spanduk pratinjau tautan resmi, kit panduan identitas visual beserta kunci tata letak terang/gelap dan poster layanan ruang tunggu, serta menyelaraskan kartu visual perkara agar seragam.

---

## Versi 3.2.10 — Perbaikan Cetak Laporan PDF Resmi, Progres Pembaruan Real-Time & Penyempurnaan Evaluasi Bawaan
- **Perbaikan Unduhan Dokumen Laporan Resmi (.PDF):** Mengatasi kendala galat peladen (500) saat mencetak laporan PDF pada peladen bersama dengan memindahkan penyimpanan sementara cetak ke ruang kerja yang aman, menyesuaikan penyematan kode verifikasi QR agar kompatibel penuh di seluruh konfigurasi peladen, serta menyediakan pratinjau cetak cadangan yang aman dan siap simpan.
- **Indikator Persentase Progres Pembaruan (0%–100%):** Menambahkan bilah persentase waktu nyata beserta status setiap tahap (unduh paket, verifikasi keutuhan, ekstraksi, penerapan, hingga migrasi basis data) saat administrator menekan tombol penerapan versi baru di menu Pengaturan.
- **Penyempurnaan Ringkasan Evaluasi Bawaan:** Memperjelas kartu ringkasan evaluasi deterministik lokal pada Pusat Analitik & Laporan agar langsung menampilkan indikator tren, anomali, dan rekomendasi operasional berbasis filter aktif.

---

## Versi 3.2.9 — Penguatan Keamanan Berlapis (Audit Keamanan Menyeluruh)
- **Penguatan Proteksi Peramban, Pengalihan & Anti-Skrip Berbahaya:** Mengunci pengalihan halaman masuk khusus ke jalur internal aplikasi, menghilangkan seluruh perenderan HTML mentah dan skrip inline pada halaman publik, serta memperketat kebijakan keamanan konten peramban ke standar tertinggi.
- **Pengamanan Unggahan Gambar, Verifikasi Email 2 Langkah & Pembaruan Sistem:** Memvalidasi struktur serta menyaring ulang gambar unggahan (logo mitra dan media beranda), menerapkan halaman konfirmasi dua langkah pada tautan penggantian email agar aman dari pemindai tautan otomatis, dan mewajibkan verifikasi integritas checksum SHA-256 secara bawaan pada pembaruan satu klik di peladen produksi.
- **Pertahanan Sesi, Federasi & Paket Hosting Produksi Bersih:** Menambahkan perlindungan waktu konstan pada proses masuk, membatasi masa berlaku sesi lama pascarotasi, menambahkan batas ukuran payload serta penolakan pengiriman ulang duplikat pada layanan federasi, mengunci skrip administratif khusus antarmuka perintah, dan membersihkan berkas alat uji/pengembangan dari arsip rilis hosting produksi.

---

## Versi 3.2.8 — Penguatan Kepatuhan Hak Cipta & Lisensi, Pembersihan Merek Komersial & Penyempurnaan Tampilan Seluler
- **Penguatan Kepatuhan Hak Cipta, Lisensi & Kesiapan Pencatatan DJKI:** Melengkapi pemberitahuan lisensi terbuka pihak ketiga (termasuk rujukan pendamping lisensi pustaka cetak PDF, atribusi grafik analitik serta tata letak antarmuka), menambahkan baris hak cipta di seluruh halaman internal aplikasi, serta menyertakan panduan lengkap pencatatan hak cipta program komputer ke Direktorat Jenderal Kekayaan Intelektual.
- **Penghapusan Bundelan Logo Merek Komersial:** Menghapus berkas logo merek perbankan komersial dari paket distribusi bawaan agar paket replikasi nasional bersih dari merek dagang pihak ketiga; satuan kerja yang memiliki kerja sama perbankan aktif tetap dapat mengunggah logo mitra masing-masing secara mandiri melalui menu Pengaturan.
- **Penyempurnaan Tampilan Seluler & Kelola Akun:** Menghilangkan gulir mendatar pada tajuk beranda di layar ponsel kecil, menata tajuk lembaga puncak menjadi dua baris rapi, meringkas label "Perkara Lain", menyederhanakan tajuk halaman masuk, merapikan tombol aksi kelola akun (Tinjau, Bantu Akun, Hapus), serta menambahkan jendela pop-up daftar lengkap jenis perkara yang diizinkan saat mengeklik indikator jumlah perkara lainnya.

---

## Versi 3.2.7 — Perbaikan Sinkronisasi Token Keamanan Sesi & Stabilitas Penyimpanan Pengaturan
- **Perbaikan Sinkronisasi Token Keamanan Sesi (Anti Kedaluwarsa Mendadak):** Mencegah pemutusan sesi mendadak akibat permintaan latar belakang yang berjalan bersamaan di halaman pengaturan, serta menyinkronkan ulang token keamanan secara otomatis sebelum dan saat penyimpanan perubahan agar tidak muncul pesan token keamanan kedaluwarsa.
- **Stabilitas Penyimpanan Pengaturan Lintas Konfigurasi Hosting:** Memastikan seluruh aksi penyimpanan konfigurasi satuan kerja, validasi data, dan pemeriksaan status berjalan mulus pada peladen bersama tanpa konflik sesi.

---

## Versi 3.2.6 — Pembaruan Satu Klik Mandiri Tanpa Ekstensi Tambahan & Pembaruan Buku Panduan
- **Pembaruan Satu Klik Bebas Ekstensi Arsip Tambahan:** Menambahkan mesin pembaca arsip bawaan agar fitur pembaruan satu klik pada halaman pengaturan tetap berjalan mulus di seluruh peladen bersama meskipun ekstensi arsip bawaan peladen belum diaktifkan, lengkap dengan pemeriksaan keutuhan berkas dan perlindungan keamanan jalur.
- **Pesan Status Pembaruan Lebih Informatif:** Halaman pengaturan pembaruan kini menampilkan keterangan penyebab secara jelas apabila prasyarat peladen tidak terpenuhi.
- **Pemutakhiran Buku Panduan & Pustaka Resmi:** Menyegarkan seluruh panduan instalasi, panduan operator terjadwal, panduan pengguna internal, panduan instansi mitra, dan empat buku panduan resmi PDF guna mencakup fitur bantuan pemulihan akun, ganti kata sandi mandiri, serta dukungan pembaruan peladen bersama.

---

## Versi 3.2.5 — Bantuan Pemulihan Akun Admin, Ganti Kata Sandi Mandiri & Normalisasi Izin Hosting Menyeluruh
- **Bantuan Pemulihan Akun oleh Administrator:** Menambahkan menu bantuan akun pada daftar aparatur dan operator mitra agar Administrator dapat membantu mereset kata sandi (manual atau acak aman sekali tampil), membuka kunci akun dan riwayat gagal masuk, serta memperbarui alamat surat elektronik pengguna secara langsung saat pengguna mengalami kendala akses.
- **Ganti Kata Sandi Mandiri Akun:** Seluruh pengguna terautentikasi (aparatur internal maupun operator instansi mitra) kini dapat mengganti kata sandi akun secara mandiri melalui menu profil dengan konfirmasi kata sandi lama dan verifikasi dua langkah bila aktif.
- **Normalisasi Rekursif Izin Folder & Berkas Hosting:** Pembaruan satu klik kini secara menyeluruh menormalkan izin seluruh folder aplikasi, berkas reguler, serta mengunci akses berkas konfigurasi rahasia demi keamanan dan kesesuaian peladen hosting bersama.

---

## Versi 3.2.4 — Perbaikan Halaman Depan, Penyelarasan Izin Folder Hosting & Ketahanan Migrasi Otomatis
- **Perbaikan Pemuatan Halaman Depan:** Memperbaiki proses pemuatan antarmuka pada beranda utama agar tampilan langsung terbuka penuh dan interaktif serta selalu melewati gerbang peladen resmi.
- **Perbaikan Pemuatan Lembar Gaya Dasbor:** Mempertahankan berkas lembar gaya statis untuk seluruh modul dasbor yang dimuat dinamis agar navigasi ke mode dasbor internal tidak lagi mengalami kegagalan pemuatan.
- **Penyelarasan Otomatis Izin Folder dan Berkas Hosting:** Paket rilis dan pembaruan satu klik kini otomatis menyetel izin folder standar (`755`) dan berkas (`644`) secara konsisten guna mencegah galat peladen bersama akibat izin tulis grup.
- **Ketahanan Penyesuaian Skema Register Audit:** Memperkuat penyesuaian otomatis tabel catatan pembukaan penyamaran identitas dan migrasi basis data agar dasbor internal tetap berjalan mulus selama maupun setelah pembaruan versi.

---

## Versi 3.2.3 — Dukungan Verifikasi Google Search Console, Tautan Kanonis Dinamis & Penyempurnaan SEO Publik
- **Dukungan Verifikasi Google Search Console Tahan Pembaruan:** Menambahkan dukungan verifikasi kepemilikan situs melalui pengaturan lingkungan khusus yang otomatis disisipkan pada halaman publik tanpa perlu menyunting berkas tampilan inti, sehingga tidak pernah hilang saat pembaruan satu klik.
- **Tautan Kanonis & Identitas Berbagi Dinamis:** Halaman beranda kini otomatis menyertakan tautan kanonis, alamat logo lengkap sesuai domain satuan kerja, dan larangan pengindeksan pada halaman internal agar mesin pencari mengindeks portal publik lebih cepat dan rapi.
- **Panduan Lengkap Pendaftaran Google Search Console:** Menambahkan panduan langkah demi langkah pendaftaran properti, pengiriman peta situs, dan permintaan pengindeksan cepat pada buku panduan instalasi satuan kerja.

---

## Versi 3.2.2 — Penyempurnaan Panduan Konfigurasi Satker, Penjadwalan Tugas & Peta Multi-Wilayah
- **Panduan Praktis Konfigurasi Token, Email & Peta Wilayah:** Menambahkan langkah demi langkah pembuatan token pengaman tugas terjadwal, pengaturan akun surat elektronik pada panel hosting beserta verifikasi pengirimannya, serta panduan menyiapkan dan menggabungkan peta batas kecamatan untuk satuan kerja dengan wilayah hukum satu hingga lima kabupaten/kota.
- **Keseragaman Jalur Penjadwalan Tugas Terjadwal:** Menyeragamkan seluruh contoh perintah penjadwalan otomatis (penyegaran ringkasan, pemeriksaan pembaruan, retensi log berkala, ringkasan eksekutif harian opsional, dan pengiriman berjenjang opsional) ke satu direktori instalasi baku satuan kerja.
- **Pembaruan Edisi Buku Panduan PDF & Paket Siap Pasang:** Mengompilasi ulang empat buku panduan resmi PDF beserta paket distribusi produksi bersih versi `3.2.2`.

---

## Versi 3.2.1 — Kanal Pembaruan Publik Tanpa Token & Sinkronisasi Kepatuhan Hak Cipta
- **Kanal Pembaruan Publik Tanpa Token & Integritas Berkas:** Pembaruan satu klik kini terhubung langsung ke repositori distribusi rilis publik dengan verifikasi sidik jari digital SHA-256 otomatis dan pembaruan struktur basis data mandiri, sehingga satuan kerja replikasi tidak lagi memerlukan token akses maupun pengaturan ulang berkala.
- **Sinkronisasi Penuh Dokumentasi Hak Cipta & Lisensi Pihak Ketiga:** Menyelaraskan dokumen kepatuhan hak cipta kelembagaan dengan pemisahan tegas hak ekonomi satuan kerja dan hak moral pencipta (UU No. 28 Tahun 2014), memperbarui daftar pustaka pihak ketiga aktif serta catatan merek terdaftar mitra, dan melengkapi rincian pemberitahuan lisensi pihak ketiga di halaman distribusi rilis publik.
- **Pembaruan Penanda Versi & Paket Siap Pasang:** Menyinkronkan versi aplikasi otomatis pada bagian bawah halaman serta menyiapkan paket distribusi produksi bersih siap pasang.

---

## Versi 3.2.0 — Penguatan Keamanan Berlapis, Penyamaran Ketat Pelindungan Data Pribadi, Pengikatan Petugas & Panduan Uji Lokal Satuan Kerja
- **Pengikatan Aktor & Segel Puncak Riwayat Audit:** Setiap pembukaan penyamaran identitas kini terikat langsung ke akun petugas yang menjalankannya sehingga petugas lain tidak dapat mewarisi tampilan data terbuka tanpa pencatatan tersendiri, disertai jangkar puncak riwayat audit guna mendeteksi pemotongan catatan secara instan.
- **Penyamaran Ketat Data Pribadi & Keamanan Unduhan Lembar Kerja:** Sebelum dibuka secara resmi oleh petugas berkuasa, daftar perkara menyamarkan nama pihak menjadi huruf awal, menyisakan empat angka terakhir nomor kependudukan, menyamarkan nomor perkara dan nama desa bagi mitra eksternal, serta menetralkan awalan karakter rumus pada ekspor lembar kerja agar aman saat dibuka.
- **Penghentian Sesi Seketika & Penguatan Verifikasi Dua Langkah:** Sesi aktif pengguna langsung dihentikan saat akun dinonaktifkan, dikunci, dihapus, atau diubah kewenangannya, dilengkapi pencegah penggunaan ulang kode verifikasi sekali pakai serta perlindungan langkah tambahan untuk aksi administratif penting.
- **Penyaringan Pencarian Sensitif, Isolasi Cache & Panduan Uji Lokal Satker:** Memperketat penyaringan karakter liar pada pencarian nama dan akta, memastikan berkas penyangga tidak menyimpan data pribadi terbuka, merapikan batas kelompok data kecil pada ringkasan analitik bawaan, menambahkan tugas pembersihan riwayat usang terjadwal serta pergantian kunci utama, dan menyertakan panduan langkah demi langkah uji coba pada basis data lokal satuan kerja sebelum diterapkan di layanan web.

---

## Versi 3.1.0 — Verifikasi Keaslian Laporan Kode QR, Bukti Zona Integritas, Pengamanan Siap Masa Depan & Perlindungan Hak Cipta
- **Verifikasi Keaslian Laporan Melalui Kode QR:** Setiap unduhan laporan resmi dalam format PDF maupun lembar kerja Excel kini mencetak kode verifikasi unik, segel keaslian, dan Kode QR yang dapat dipindai ke halaman verifikasi terbuka sehingga masyarakat maupun pemeriksa dapat membuktikan keaslian dokumen secara langsung tanpa menampilkan identitas pribadi siapa pun.
- **Kesiapan Layanan Survei Kepuasan & Data Terbuka (Penayangan Publik Ditangguhkan):** Fondasi layanan survei kepuasan serta penyiapan data statistik agregat standar Satu Data Indonesia telah disiapkan dengan penyaring pelindungan data pribadi otomatis; namun penayangannya pada beranda publik maupun antarmuka mitra sengaja ditangguhkan pada rilis 3.1.0 sesuai prioritas tata kelola satuan kerja.
- **Paket Bukti Dukung Zona Integritas & Rapor Kepatuhan Keamanan:** Pimpinan dan tim pengelola kini dapat mengunduh ringkasan lengkap bukti dukung Zona Integritas dalam satu dokumen PDF siap lampir (memuat aktivitas mitra, status perjanjian kerja sama, mutu kelengkapan data, validasi dua rantai riwayat audit, dan skor kepuasan layanan) serta memeriksa Rapor Kepatuhan Keamanan beserta pernyataan siap cetak pada halaman pengaturan.
- **Penguatan Pengamanan Sandi Siap Masa Depan & Rantai Audit Ganda:** Memperkuat perlindungan kata sandi pengguna secara bertahap dan otomatis setiap kali masuk portal, meningkatkan pengamanan rahasia verifikasi dua langkah format lama secara otomatis, melengkapi pencatatan akses mitra dengan segel rantai keutuhan anti-manipulasi, menyediakan tombol pemeriksaan rantai audit mandiri pada buku register pembukaan penyamaran identitas, serta menghapus seluruh sisa teknik pengamanan lawas.
- **Kepatuhan Hak Cipta Resmi & Perapian Tampilan Kelembagaan:** Menetapkan dokumen lisensi pemanfaatan kelembagaan bebas biaya bagi seluruh satuan kerja peradilan agama di Indonesia berlandaskan Undang-Undang Hak Cipta disertai rincian atribusi perangkat terbuka dan data peta resmi, menyesuaikan pasangan nama lembaga pembina di bagian bawah halaman secara otomatis mengikuti tingkatan satuan kerja hingga pusat, serta merapikan penulisan nama kabupaten mitra tanpa kotak kapsul berlebihan.

---

## Versi 3.0.1 — Perapian Minor Antarmuka Tajuk, Dasbor & Menu Samping
- **Tajuk Halaman Depan:** Menghilangkan titik aksen setelah tulisan ASTIPA agar tampilan judul lebih bersih.
- **Tajuk Dasbor:** Menghilangkan penanda status yang tidak diperlukan pada tampilan internal pengadilan.
- **Menu Samping:** Memastikan judul menu panjang seperti Upaya Hukum & Kualitas Data tampil utuh tanpa terpotong.

---

## Versi 3.0.0 — Pembaruan Menyeluruh Pondasi Sistem, Kendali Aktif/Nonaktif Kerja Sama, Mitra Per Kabupaten (Hingga 5 Wilayah), 17 Foto Perkara & Pustaka Panduan
- **Pembaruan Menyeluruh Pondasi & Kinerja Sistem:** Penataan ulang struktur inti aplikasi dan antarmuka secara menyeluruh sehingga terasa lebih cepat, stabil, aman, bebas komponen usang, dan mudah diterapkan pada berbagai satuan kerja.
- **Kendali Aktif atau Nonaktif Perjanjian Kerja Sama:** Pengelola satuan kerja kini dapat menyalakan atau menonaktifkan status kerja sama tiap instansi mitra secara langsung melalui sakelar pada panel manajemen kerja sama sehingga akses akun mitra terkait otomatis menyesuaikan.
- **Tampilan Mitra Halaman Depan Per Kabupaten/Kota (Hingga 5 Wilayah):** Satuan kerja dengan wilayah hukum lebih dari satu kabupaten atau kota kini dapat memilih secara terpisah instansi mitra dari kabupaten mana yang ditayangkan di halaman depan sesuai kesiapan kerja sama masing-masing daerah.
- **Kelengkapan Tujuh Belas Kartu Foto Editorial Perkara Utama:** Melengkapi seluruh tujuh belas jenis perkara utama dengan foto ilustrasi editorial berkualitas tinggi beserta pengaturan penggantian media pada menu pengaturan.
- **Pustaka Panduan Resmi Multi-Versi & Pratinjau Ber-Ikon Hijau:** Menghadirkan menu khusus Pustaka Panduan Resmi dengan pratinjau langsung serta pengunduhan empat buku panduan resmi yang menyimpan arsip versi terdahulu secara berkesinambungan.
- **Perapian Antarmuka Lembaga:** Menyeragamkan judul lembaga pada menu samping serta merapikan tautan kontak dan alamat situs pada bagian bawah halaman.

---

## Versi 2.9.0 — Penyatuan Beban Perkara, Penguatan Hak Akses & Verifikasi Dua Langkah, Analitik Bawaan Tajam, dan Bukti Dukung Zona Integritas
- **Penyatuan Hitungan Beban Perkara Halaman Depan dan Dasbor:** Jumlah perkara di halaman depan dan menu Keadaan Perkara kini selalu seragam karena keduanya menghitung beban perkara secara utuh (perkara masuk tahun berjalan ditambah sisa perkara tahun sebelumnya), sekaligus tetap memisahkan penanda mana perkara masuk baru dan mana sisa tahun lalu.
- **Pembaruan Riwayat Sinkronisasi Otomatis:** Saat tombol validasi dan penyegaran data ditekan di menu pengaturan, panel riwayat pemutakhiran data di sebelahnya kini langsung terbarui otomatis tanpa perlu memuat ulang halaman.
- **Tata Kelola Peran, Pengaturan Terproteksi, dan Ubah Email Mandiri:** Penamaan pengelola satuan kerja disederhanakan menjadi **Administrator**, menu Pengaturan dibatasi khusus bagi pimpinan dan pengelola berwenang, seluruh pengelolaan pengguna dipusatkan di menu Daftar Aparatur, dan setiap pengguna dapat mengganti alamat email secara mandiri melalui konfirmasi kata sandi, verifikasi dua langkah, serta tautan validasi di email baru.
- **Perbaikan Tuntas Verifikasi Dua Langkah & Perlindungan Konfigurasi Sensitif:** Verifikasi kode dua langkah kini konsisten aktif setiap kali masuk akun, delapan kode pemulihan hanya tampil sekali pakai dan langsung hilang saat halaman disegarkan, serta perubahan konfigurasi penting di Pengaturan wajib melalui verifikasi dua langkah dengan penyimpanan tersandi terautentikasi.
- **Mesin Analisis Bawaan Non-Generik & Pusat Analitik dan Laporan:** Sistem dilengkapi mesin analisis deterministik bawaan yang tajam (menghitung perubahan antar-bulan dan antar-tahun, mendeteksi lonjakan tidak wajar, rasio penyelesaian tepat waktu, faktor pemicu utama, dan sebaran wilayah). Menu Monitor Ruang diubah menjadi **Pusat Analitik & Laporan** yang dilengkapi penyaringan data langsung di tempat, ringkasan eksekutif lokal otomatis, serta tombol rincian per perkara pada modul Sosial-Ekonomi, Hak Istri, dan Aparatur Sipil Negara dengan penyamaran inisial nama pihak.
- **Penambahan Mitra KPU, Istilah Kualitas Data, dan Bukti Dukung Zona Integritas:** Komisi Pemilihan Umum kini tersedia di pengaturan tampilan instansi mitra halaman depan, istilah pemeriksaan kebersihan data diperbarui menjadi **Kualitas Data**, serta hadir menu khusus **Akses Mitra (Bukti ZI)** untuk mencatat frekuensi kunjungan dan unduhan instansi mitra secara patuh pelindungan data pribadi lengkap dengan unduhan laporan resmi bukti dukung Zona Integritas.

---

## Versi 2.8.0 — Tata Kelola Kerja Sama Terjadwal, Verifikasi Dua Langkah, Personalisasi Replikasi & Fondasi Pelaporan Berjenjang
- **Masa Berlaku Nota Kesepahaman & Pemutusan Akses Otomatis:** Administrator kini dapat mencatat nomor perjanjian kerja sama, tanggal mulai, dan tanggal berakhir langsung pada pengaturan setiap instansi mitra. Ketika masa berlaku perjanjian berakhir, hak akses akun instansi terkait otomatis dihentikan untuk menjaga kepatuhan tata kelola pertukaran data antarinstansi.
- **Verifikasi Dua Langkah pada Pengaturan Keamanan Akun:** Tersedia menu khusus bagi administrator dan petugas untuk mengaktifkan keamanan tambahan menggunakan aplikasi pemindai kode pada ponsel serta kode pemulihan cadangan, lengkap dengan verifikasi bertahap saat masuk ke sistem.
- **Pengaturan Tautan Informasi & Penanda Replikasi Satuan Kerja:** Tautan media sosial dan informasi kontak pada bagian bawah halaman tidak lagi bersifat tetap dan dapat disesuaikan mandiri melalui menu pengaturan. Hak cipta sistem juga otomatis menyesuaikan identitas satuan kerja serta menampilkan penanda **REPLIKASI** apabila digunakan di luar pengadilan pemrakarsa.
- **Penyempurnaan Pemantauan Kualitas Data Modern & Penamaan Menu Lebih Jelas:** Tolok ukur pemeriksaan mutu data perkara difokuskan mulai awal tahun 2024 agar catatan lama pra-standarisasi kode wilayah maupun data uji coba tidak mengganggu indeks mutu pencatatan terkini, disertai penyempurnaan penamaan menu layanan publik dan pengawasan mitra.
- **Fondasi Pelaporan Berjenjang Tingkat Banding dan Nasional dalam Satu Aplikasi:** Sistem kini memiliki fondasi pengiriman ringkasan statistik tanpa data pribadi secara terjadwal dari satuan kerja tingkat pertama menuju tingkat banding dan tingkat direktorat jenderal dalam satu basis aplikasi yang sama, guna mendukung pemantauan makro lintas wilayah tanpa mengganggu operasional satuan kerja.

---

## Versi 2.7.0 — Lembaran Resmi, Layanan Pemilih Pemula, Modul Pengawasan Operasional & Aksesibilitas Inklusif
- **Gaya Lembaran Resmi & Fitur Sesuai Mandat Instansi:** Dasbor ditata menjadi lembaran laporan resmi yang tegas tanpa hiasan kapsul berlebihan. Kolom pencarian dan penyaringan otomatis menyesuaikan kewenangan tiap instansi, sekaligus memisahkan profil mitra **KPU** dan **Bawaslu** untuk memantau calon pemilih pemula di bawah usia tujuh belas tahun pada perkara dispensasi kawin.
- **Kepatuhan Tanggal & Panel Tanpa Ruang Kosong:** Penyaringan tahun dan bulan mematuhi basis tanggal pendaftaran maupun putusan secara ketat, serta otomatis menyembunyikan panel atau tab yang datanya kosong.
- **Empat Modul Pengawasan & Analitik Operasional:** Menghadirkan menu khusus untuk memantau penyelesaian arsip dan layanan pasca-putusan, transparansi panjar serta sisa panjar keuangan perkara, profil sosial-ekonomi beserta hak perempuan dan aparatur sipil negara, hingga pemantauan upaya hukum dan daftar periksa mutu pengisian data.
- **Pemulihan Peta Tahun Lama & Penguatan Keamanan:** Berkas perkara sebelum tahun 2024 tetap dapat dipetakan ke kecamatannya lewat pencocokan teks alamat disertai indikator cakupan data, disertai pengetatan hak kelola pengaturan dan pencegahan permintaan berulang.
- **Panel Aksesibilitas Lengkap & Pembaca Suara Bahasa Indonesia:** Seluruh halaman dilengkapi tombol aksesibilitas untuk memperbesar huruf, mengaktifkan mode kontras tinggi atau monokrom, melonggarkan spasi baca, memunculkan garis panduan baca, menghentikan animasi bergerak, serta membacakan isi halaman maupun teks pilihan secara bersuara dalam bahasa Indonesia.

---

## Versi 2.6.0 — Percepatan Akses & Penyempurnaan Tampilan Ponsel
- **Beban Halaman Lebih Ringan:** Optimasi gambar sampul, foto perkara, lambang mitra, dan tampilan grafik membuat portal terasa jauh lebih cepat dibuka dari jaringan kantor maupun ponsel.
- **Nyaman di Berbagai Ukuran Layar:** Ditambahkan menu navigasi khusus ponsel, tata letak kartu ringkasan yang menyesuaikan lebar layar, serta jendela rincian yang utuh tanpa terpotong di layar kecil.

---

## Versi 2.5.0 — Identitas Visual Peradilan Agama & Laporan Cetak Resmi
- **Tampilan Khas Peradilan Agama:** Menyeragamkan perpaduan warna hijau zamrud dan emas khas peradilan agama di seluruh halaman, sekaligus menata ulang bilah menu samping agar ringkas dan bebas tumpang tindih.
- **Statistik Halaman Depan yang Utuh:** Bagian Seputar Perkara menghitung seluruh jenis perkara pilihan satuan kerja, menampilkan tiga perkara terbanyak pada kartu utama, dan merangkum sisanya dalam rincian interaktif.
- **Format Laporan Cetak Resmi Satuan Kerja:** Unduhan dokumen cetak resmi dilengkapi kop surat satuan kerja, garis ganda hijau-emas, tanggal berformat Indonesia, pernyataan kepatuhan privasi, dan kolom pengesahan elektronik.
- **Kontrol Pembaruan Terpusat:** Administrator pengadilan memperoleh menu pengaturan pembaruan versi stabil tanpa mengganggu data maupun gambar milik satuan kerja.

---

## Versi 2.4.0 — Pelindungan Data Pribadi & Kesiapan Replikasi Satuan Kerja
- **Kepatuhan Undang-Undang Nomor 27 Tahun 2022:** Nama lengkap dan nomor kependudukan para pihak otomatis disamarkan di seluruh tampilan dan unduhan.
- **Buku Kendali Buka Penyamaran:** Pembukaan identitas hanya dapat dilakukan oleh petugas berwenang dengan mengisi nomor surat permohonan resmi, menyetujui pakta integritas, serta dibatasi kuota harian per instansi.
- **Siap Diterapkan Satuan Kerja Lain:** Identitas pengadilan, pengadilan tingkat banding, cakupan satu hingga lima kabupaten atau kota, lambang mitra, dan jenis perkara prioritas dapat diatur langsung melalui menu pengaturan.

---

## Versi 2.3.0 — Penguatan Keamanan Akun & Pengawasan Riwayat Akses
- **Masuk Akun Lebih Aman:** Melengkapi halaman masuk portal dengan pemeriksaan kode keamanan gambar untuk mencegah akses otomatis yang tidak sah.
- **Catatan Jejak Penggunaan:** Setiap aktivitas masuk akun, penyaringan pencarian sensitif, dan unduhan laporan dicatat rapi untuk keperluan pemeriksaan dan pertanggungjawaban dinas.

---

## Versi 2.2.0 — Kerja Sama Instansi Mitra & Pemisahan Ruang Kerja
- **Portal Khusus Instansi Mitra:** Mulai memisahkan tampilan dan hak akses antara aparatur internal pengadilan dengan perwakilan instansi pemerintah yang bekerja sama dengan pengadilan.
- **Etalase Sinergi Lintas Sektor:** Menampilkan profil pemerintah daerah serta instansi mitra pendukung pelayanan masyarakat pada halaman depan.

---

## Versi 2.1.0 — Peta Sebaran Kecamatan & Analisis Faktor Penyebab
- **Peta Sebaran Interaktif:** Menghadirkan peta wilayah per kecamatan lengkap dengan penanda tingkat kerawanan tinggi, sedang, dan terkendali sehingga daerah prioritas penyuluhan hukum mudah dikenali.
- **Membaca Penyebab & Ketahanan Keluarga:** Menambahkan rangkuman alasan penyebab perceraian, rentang usia, tingkat pendidikan, serta dampak perkara terhadap anak.

---

## Versi 2.0.0 — Peluncuran Gerbang Data Publik & Dasbor Analitik Terpadu
- **Wajah Baru Keterbukaan Informasi:** Meluncurkan Gerbang Data Publik yang dapat diakses masyarakat secara langsung untuk melihat informasi statistik perkara tanpa membuka identitas pribadi para pihak.
- **Dasbor Statistik Terpadu:** Menggabungkan ringkasan angka utama, grafik perbandingan antar-tahun, serta ringkasan penyelesaian perkara dalam satu layar terpadu bagi pimpinan dan petugas.

---

## Versi 1.2.0 — Penyaringan Wilayah Kecamatan & Unduhan Laporan Awal
- **Saring Per Wilayah Kecamatan:** Petugas mulai dapat menelusuri jumlah perkara berdasarkan kecamatan tempat tinggal para pihak di wilayah hukum pengadilan.
- **Ekspor Tabel Kerja Awal:** Menyediakan kemudahan mengunduh rekapitulasi angka ke dalam format lembar kerja untuk kebutuhan pelaporan berkala.

---

## Versi 1.1.0 — Pengelompokan Klasifikasi Perkara & Ringkasan Bulanan
- **Pengelompokan Jenis Perkara:** Mulai memisahkan statistik perkara gugatan dan permohonan secara terstruktur, termasuk perceraian, dispensasi kawin, dan pengesahan nikah.
- **Catatan Perkembangan Bulanan:** Menambahkan penyajian perubahan jumlah perkara dari bulan ke bulan agar pimpinan dapat melihat pola kenaikan atau penurunan beban kerja sepanjang tahun.

---

## Versi 1.0.0 — Pondasi Pembacaan Aman & Rekapitulasi Dasar Perkara
- **Sambungan Khusus Baca:** ASTIPA hadir dengan prinsip utama hanya membaca catatan resmi perkara secara aman tanpa pernah mengubah, menghapus, atau menyalin paksa catatan asli pengadilan.
- **Ringkasan Angka Pokok:** Menyediakan penghitungan dasar jumlah perkara masuk, perkara diputus, dan sisa perkara tahun berjalan untuk membantu bahan laporan pimpinan secara cepat.
