# PEMBERITAHUAN LISENSI PIHAK KETIGA (THIRD-PARTY NOTICES)

Dokumen ini merupakan bagian tidak terpisahkan dari [LICENSE](LICENSE) dan merinci seluruh pustaka perangkat lunak sumber terbuka, komponen turunan, tipografi, ikon, data geospasial, serta layanan opsional pihak ketiga yang digunakan oleh **ASTIPA (Analitik Statistik Pengadilan Agama)**.

Seluruh dependensi produksi telah diaudit dan **bebas dari pustaka berlisensi *copyleft* ketat (`GPL`, `AGPL`, `SSPL`, `BUSL`) maupun pembatasan non-komersial (`CC-BY-NC`)**.

---

## 1. Dependensi Backend PHP (`vendor/`)

Manifest deklaratif tercatat pada `composer.json`, kunci deterministik pada `composer.lock`, dan metadata instalasi pada `vendor/composer/installed.json`.

| Paket | Versi | Lisensi | Berkas Lisensi Lokal | Catatan Kepatuhan |
| --- | :---: | --- | --- | --- |
| `dompdf/dompdf` | `v3.1.6` | **LGPL-2.1** | `vendor/dompdf/dompdf/LICENSE.LGPL` | Mesin render PDF A4 (pembaruan tambalan keamanan) |
| `dompdf/php-font-lib` | `1.0.2` | **LGPL-2.1-or-later** | `vendor/dompdf/php-font-lib/LICENSE` | Pembaca/subsetting font PDF |
| `dompdf/php-svg-lib` | `1.0.2` | **LGPL-3.0-or-later** | `vendor/dompdf/php-svg-lib/LICENSE` & `LICENSES/GPL-3.0.txt` | Parser SVG vektor PDF; `LICENSES/GPL-3.0.txt` disertakan semata-mata untuk memenuhi `LGPL-3.0 §4(d)` dan tidak berlaku atas kode sumber ASTIPA |
| `masterminds/html5` | `2.12.0` | **MIT** | `vendor/masterminds/html5/LICENSE.txt` | Parser HTML5 untuk Dompdf |
| `sabberworm/php-css-parser` | `v9.5.0` | **MIT** | `vendor/sabberworm/php-css-parser/LICENSE` | Parser CSS untuk Dompdf |

### Aset Bundelan `vendor/dompdf/dompdf/lib/`
- **Font `DejaVu` (`DejaVuSans`, `DejaVuSansMono`, `DejaVuSerif`):** Lisensi **Bitstream Vera / Arev / Public Domain** (`vendor/dompdf/dompdf/lib/fonts/`).
- **Metrik Font AFM (`Courier*.afm`, `Helvetica*.afm`, `Times*.afm`):** `Copyright (c) 1989–1997 Adobe Systems Incorporated` (`vendor/dompdf/dompdf/lib/fonts/`), disertakan resmi oleh bundel Dompdf.
- **Profil Warna `sRGB2014.icc`:** Lisensi permisif **International Color Consortium (ICC)** (`vendor/dompdf/dompdf/lib/res/sRGB2014.icc.LICENSE`).

### Pemberitahuan Kepatuhan LGPL (`LGPL-2.1 §6` & `LGPL-3.0 §4`)
Pustaka `dompdf/dompdf`, `dompdf/php-font-lib`, dan `dompdf/php-svg-lib` digunakan secara dinamis (*dynamic autoload*) melalui `vendor/autoload.php` tanpa modifikasi terhadap kode sumber aslinya. Seluruh berkas lisensi hulu tetap dipertahankan utuh di dalam `vendor/` bersama teks rujukan `LICENSES/GPL-3.0.txt` (`LGPL-3.0 §4(d)`), dan administrator sistem bebas memperbarui atau mengganti pustaka Dompdf tersebut secara mandiri melalui `composer.json`.

---

## 2. Dependensi Frontend (`frontend/package.json` & `package-lock.json`)

Dari total **694 paket NPM** (produksi & pengembangan), **0 paket** menggunakan `GPL`, `AGPL`, `SSPL`, `BUSL`, atau `CC-BY-NC`. Dalam distribusi produksi terkompilasi, salinan ringkas pemberitahuan lisensi turut disertakan pada `public/assets/THIRD_PARTY_LICENSES.txt` serta header komentar terjaga pada berkas JS entri.

### A. Dependensi Langsung Produksi (33 Paket Terverifikasi)
| Paket | Lisensi | Peran |
| --- | --- | --- |
| `react`, `react-dom` | **MIT** | Kerangka antarmuka pengguna |
| `@tanstack/react-router`, `@tanstack/react-query` | **MIT** | Perutean halaman SPA & manajemen state asinkron |
| `@radix-ui/react-alert-dialog`, `@radix-ui/react-avatar`, `@radix-ui/react-collapsible`, `@radix-ui/react-dialog`, `@radix-ui/react-direction`, `@radix-ui/react-dropdown-menu`, `@radix-ui/react-scroll-area`, `@radix-ui/react-separator`, `@radix-ui/react-slot`, `@radix-ui/react-switch`, `@radix-ui/react-tabs`, `@radix-ui/react-tooltip` | **MIT** | 12 primitif komponen UI aksesibel (`shadcn/ui`, **MIT**) |
| `tailwindcss`, `@tailwindcss/vite`, `tw-animate-css` | **MIT** | Sistem gaya & kompilasi utilitas CSS |
| `clsx`, `tailwind-merge`, `cmdk`, `sonner`, `@casl/ability`, `qrcode`, `react-map-gl`, `echarts-for-react`, `react-top-loading-bar` | **MIT** | Utilitas kelas, palet perintah, notifikasi, kontrol akses UI, QR verifier, & pembungkus grafik/peta |
| `echarts`, `class-variance-authority` | **Apache-2.0** | Mesin grafik statistik & varian komponen UI |
| `lucide-react` | **ISC** | Koleksi ikon vektor antarmuka |
| `maplibre-gl` | **BSD-3-Clause** | Mesin rendering peta WebGL/Canvas |
| `@turf/turf` | **MIT** | Kalkulasi spasial *bounding-box* & jarak udara |

### B. Atribusi Scaffold & Pola Antarmuka Turunan
1. **Fondasi Tata Letak Awal `shadcn-admin` (MIT):**
   Sejumlah komponen cangkang admin internal awal pada `frontend/src/` mengadaptasi pola tata letak dari proyek sumber terbuka **`shadcn-admin`** dengan pemberitahuan lisensi MIT asli yang dipertahankan berikut ini:
   ```text
   MIT License
   Copyright (c) 2024 Sat Naing

   Permission is hereby granted, free of charge, to any person obtaining a copy
   of this software and associated documentation files (the "Software"), to deal
   in the Software without restriction, including without limitation the rights
   to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
   copies of the Software, and to permit persons to whom the Software is
   furnished to do so, subject to the following conditions:

   The above copyright notice and this permission notice shall be included in all
   copies or substantial portions of the Software.
   ```
2. **Pola Komponen `Tremor Raw` (`Apache-2.0`):**
   Komponen `frontend/src/components/ui/institutional-analytics.tsx` mengadaptasi pola desain **Tremor Raw (`Apache-2.0`)** dengan implementasi Tailwind v4 internal tanpa dependensi NPM tambahan.

### C. Pemberitahuan Wajib Apache-2.0 (`NOTICE`)
Sesuai **Apache License 2.0 Section 4(d)**, berikut adalah salinan resmi berkas `NOTICE` dari `frontend/node_modules/echarts/NOTICE`:
```text
Apache ECharts
Copyright 2017-2026 The Apache Software Foundation

This product includes software developed at
The Apache Software Foundation (https://www.apache.org/).
```

### D. Dependensi Transitif & Pilihan Lisensi Ganda Khusus
| Paket | Versi | Lisensi Hulu | Kepatuhan ASTIPA |
| --- | :---: | --- | --- |
| `@turf/jsts` & `jsts` | `2.7.2` / `2.7.1` | `(EDL-1.0 OR EPL-1.0)` | **ASTIPA secara eksplisit memilih `EDL-1.0` (*Eclipse Distribution License 1.0*)** — setara BSD-3-Clause permisif (bukan EPL-1.0). |
| `@maplibre/mlt` | `1.4.0` | `(MIT OR Apache-2.0)` | Dependensi transitif `maplibre-gl` untuk vektor tile; ASTIPA mematuhi ketentuan permisif `MIT` / `Apache-2.0`. |
| `splaytree-ts` | `1.0.2` | **BSD-3-Clause** *(catatan: tertulis `BDS-3-Clause` di `package.json` hulu; teks fisik di `LICENSE` adalah BSD 3-Clause)* | Disertakan teks BSD-3-Clause sesuai berkas `LICENSE` paket. |
| `arc` | `0.2.0` | **BSD-2-Clause** *(Hak Cipta Dane Springmeyer)* | Digunakan transitif oleh `@turf/turf`; berkas `LICENSE.md` dipertahankan di lock tree dan tercantum dalam `THIRD_PARTY_LICENSES.txt`. |
| `isbot`, `robust-predicates` | `5.2.5` / `2.0.4`, `3.0.3` | **Unlicense** | Domain publik / permisif tanpa batasan. |
| `tslib` | `2.8.1`, `2.9.1`, `2.3.0` | **0BSD** | *Zero-Clause BSD*. |
| `graceful-fs`, `minimatch`, `@isaacs/nonrecursive-glob-match` | `4.2.12`, `11.0.10`, `1.1.0` | **BlueOak-1.0.0** | Lisensi modern permisif. |
| `lightningcss` (& biner platform `lightningcss-*`) | `1.33.0` | **MPL-2.0** | **Hanya dijalankan saat *build-time*** oleh `@tailwindcss/vite`; 0 kode biner atau sumber `lightningcss` yang dibundel ke browser produksi `public/assets/`. |

### E. Perkakas Pengembangan & Pengujian (`devDependencies` — Tidak Didistribusikan ke Produksi)
`vite`, `vitest`, `@vitejs/plugin-react`, `eslint`, `typescript-eslint`, `prettier` (**MIT**); `typescript`, `playwright`, `@trivago/prettier-plugin-sort-imports` (**Apache-2.0**); `knip` (**ISC**); `caniuse-lite` (**CC-BY-4.0**, basis data dukungan peramban *dev-only*).

---

## 3. Tipografi & Aset Visual

| Kelompok Aset | Nama Aset | Lisensi | Sumber / Keterangan |
| --- | --- | --- | --- |
| **Font Aplikasi Web** (`frontend/index.html`) | `Newsreader`, `Public Sans`, `IBM Plex Mono` | **SIL Open Font License 1.1 (OFL-1.1)** | Dimuat asinkron dari Google Fonts |
| **Font Buku Panduan PDF** (`docs/manuals/_template.typ`) | `Fira Sans`, `Fira Mono`, `Libertinus Serif` | **SIL Open Font License 1.1 (OFL-1.1)** | Kompilasi Typst buku panduan resmi |
| **Vektor & Ikon UI** | `Lucide Icons` + logo/segel vektor ASTIPA (`public/images/astipa-logo-full.svg`, `seal-pdp-verified.svg`, `favicon.svg`) | **ISC** & Karya Orisinal ASTIPA | Bebas klaim hak cipta komersial |
| **Kartu Perkara & Banner** (`public/images/card-*.webp`, `hero-*.webp`) | 17 kartu klasifikasi perkara & 3 banner tajuk | Aset generatif / olahan internal | Bebas watermark stok berbayar |
| **Lambang Instansi Pemerintah & Mitra Negara** (`public/images/partners/*`) | Lambang Pemda Sanggau, Pemda Sekadau, Kemenag, Dukcapil, Bawaslu, BPS, Kejaksaan, Polres, Dinkes, Dinsos, Disdikbud, PPPA, & Posbakum/MA RI | Pemanfaatan Informasi Publik Kelembagaan (**Pasal 43 huruf b UU No. 28/2014**) | Identifikasi resmi instansi pemerintah/lembaga mitra kerja sama layanan publik |
| **Logo Mitra Perbankan Syariah (Tidak Dibundel)** | Lambang *placeholder* vektor netral (`BNK`); **0 logo merek dagang komersial (termasuk Bank Syariah Indonesia / BSI) dibundel** di repositori maupun paket rilis resmi | **Merek Terdaftar (UU No. 20 Tahun 2016 tentang Merek dan Indikasi Geografis)** | Pengelola satuan kerja dengan Perjanjian Kerja Sama (PKS) aktif mengunggah logo bank mitra masing-masing secara lokal melalui Pengaturan (`public/images/partners/bank.*` diabaikan Git) |

---

## 4. Data Geospasial & Peta Dasar (*Basemap*)

1. **Peta Jalan (*Light Mode* — `tile.openstreetmap.org`):**
   - Atribusi Wajib: **`© OpenStreetMap contributors`** — berlisensi **Open Database License (ODbL)**.
2. **Peta Gelap (*Dark Mode* — `basemaps.cartocdn.com/dark_all`):**
   - Atribusi Wajib: **`© OpenStreetMap contributors · © CARTO`** — sesuai ketentuan *CARTO Basemap Styles* & ODbL.
3. **Batas Administratif Wilayah Hukum (`public/geo/yurisdiksi_sanggau_sekadau.geojson`):**
   - Merujuk data kode & wilayah **Keputusan Menteri Dalam Negeri No. 300.2.2-2138 Tahun 2025** serta dataset geospasial terbuka komunitas **`cahyadsn/wilayah` (`MIT`)** dan **`superpikar/indonesia-geojson` (`MIT`)**.

---

## 5. Kebijakan Pemanfaatan Layanan Tile Peta Publik

1. **Kebijakan Pemakaian Tile Peta Publik (`OSM Tile Usage Policy` & `CARTO`):**
   - Pengambilan *raster tile* dari `tile.openstreetmap.org` dan `basemaps.cartocdn.com` tunduk pada kebijakan pemakaian wajar (*fair use* / atribusi wajib di UI peta dan footer). Untuk replikasi skala nasional dengan trafik publik sangat tinggi, administrator disarankan mengonfigurasi server *tile caching* atau *self-hosted basemap* lokal.
2. **Kemandirian Analitik Lokal:**
   - Seluruh perhitungan statistik perkara dan penyusunan ringkasan eksekutif ASTIPA berjalan 100% secara lokal deterministik di peladen satuan kerja tanpa memanfaatkan API layanan pihak ketiga eksternal.
