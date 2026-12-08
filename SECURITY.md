# Kebijakan & Arsitektur Keamanan Sistem (SECURITY)

**ASTIPA — Sistem Informasi Analitika Statistik Perkara Terpadu**  
Dokumen ini berlaku sebagai referensi resmi keamanan sistem untuk repositori GitHub maupun halaman *Keamanan Sistem* pada aplikasi web ASTIPA.

---

## 1. Prinsip Arsitektur Keamanan (*Defense-in-Depth*)

ASTIPA memproses metadata perkara peradilan agama yang bersifat sensitif dan dilindungi oleh hukum. Oleh karena itu, keamanan dibangun berlapis dari tingkat basis data hingga peramban pengguna:

### A. Akses Sumber Data SIPP 100% Read-Only (Nol Duplikasi)
- **Mode `view` (Hosting cPanel / Same-Host MariaDB):** ASTIPA membaca data secara langsung melalui SQL VIEW (`v_astipa_perkara`, `SQL SECURITY INVOKER` tanpa `DEFINER`) menggunakan akun basis data yang hanya memiliki hak `SELECT` pada basis data SIPP. Tidak ada penyalinan tabel staging (`stg_sipp_*`) dan tidak ada operasi `INSERT`/`UPDATE`/`DELETE` ke basis data SIPP.
- **Mode `remote` (Server SIPP Lokal Kantor / LAN):** Koneksi PDO terpisah melalui `CaseRepository::getRemoteSippPdo()` secara eksplisit menegakkan perintah `SET SESSION TRANSACTION READ ONLY` pada level mesin MariaDB/MySQL sehingga seluruh perintah tulis ditolak otomatis oleh server basis data.
- **Prepared Statements & Strict Whitelist:** Seluruh kueri SQL memakai *native prepared statements* (`PDO::ATTR_EMULATE_PREPARES => false`, `MYSQL_ATTR_MULTI_STATEMENTS => false`) dan validasi *whitelist* ketat untuk nama tabel/kolom/pengurutan.

### B. Kriptografi, Kesiapan *Post-Quantum* & Perlindungan Rahasia (*Data-at-Rest*)
| Komponen | Standar Kriptografi | Implementasi di ASTIPA |
|---|---|---|
| **Kesiapan *Post-Quantum* & *Crypto-Agility*** | **Simetris 256-bit & Hash 256/512-bit (0 RSA/DSA/ECDSA/DH)** | Bebas algoritma asimetris klasik di lapisan aplikasi (kebal Algoritma Shor; ketahanan Grover ≥ 128-bit), CSPRNG OS penuh (`random_bytes()`/`random_int()`), nol hash lemah `MD5` / `uniqid`, perbandingan `hash_equals()`, & penolakan *placeholder* `APP_KEY`. |
| **Enkripsi Rahasia at-Rest** | **AES-256-GCM Berversi (`enc:v1:`)** (NIST FIPS-197) | `App\Services\CryptoVault` — melindungi secret 2FA (`user_2fa.secret_enc`, termasuk *transparent re-encryption* secret warisan saat dibaca) serta kredensial sensitif di `storage/settings.json` (`sipp.pass`, `sipp_remote.pass`). |
| **Derivasi Kunci (KDF)** | **HKDF-SHA512** (`hash_hkdf('sha512', ...)`) | Menurunkan sub-kunci terpisah per domain (`enc:totp_2fa`, `enc:settings:*`, `mac:pdp_unmask_chain`, `mac256:partner_zi_chain`, `mac256:partner_zi_session`, `mac:doc_verify`) dari kunci master `APP_KEY` 256-bit di `.env` (independen dari kata sandi DB). |
| **Segel Integritas Audit Ganda & Dokumen** | **HMAC-SHA512** & **HMAC-SHA256** (*Tamper-Evident Hash-Chain*, Jangkar Rantai, & *Verify-by-QR*) | Rantai audit `pdp_unmask_logs` terikat `actor_user_id` (**HMAC-SHA512**, verifikasi mandiri via `unmask.php?action=verify_chain`), rantai log mitra `partner_access_logs` (**HMAC-SHA256** + `GET_LOCK` + InnoDB, verifikasi via `partner_zi_logs.php?action=verify_chain`), jangkar anti-truncation pada `audit_chain_anchors` + mirror file JSON, serta stempel **Verify-by-QR** (`HMAC-SHA512` + QR PHP murni ISO 18004, Zero-PII) pada ekspor PDF/XLSX dan `/verify`. |
| **Hashing Kata Sandi** | **`Argon2id` Adaptif** (`PASSWORD_ARGON2ID`, fallback `PASSWORD_BCRYPT` cPanel) | `CryptoVault::hashPassword()` memakai 32 MiB memory cost ramah *shared hosting* cPanel dengan fallback aman ke Bcrypt cost 12 serta *transparent auto-rehash* (`passwordNeedsRehash()`) otomatis saat login. |
| **Penyamaran Data & Anti-Injeksi Ekspor** | **Default Masking Ketat & Sanitasi Formula Spreadsheet** | `PdpUnmaskService` menyamarkan nama (`B*** S***`), NIK (hanya 4 digit terakhir `************0001`), nomor perkara & desa bagi mitra sebelum unmask resmi per-aktor; `NativeXlsxWriter` & `output_csv()` menetralkan karakter awal rumus (`=`, `+`, `-`, `@`). |
| **Transmisi Jaringan** | **HTTPS / TLS 1.2+** | Dipaksakan melalui `public/.htaccess` dan atribut cookie `Secure`. |

### C. Autentikasi, Anti-Brute-Force & Pengelolaan Sesi
1. **Login CAPTCHA Self-Hosted (`LoginCaptchaService`):** Tantangan SVG vektor murni 5 karakter non-ambigu (zero `<text>`, tanpa pelacak eksternal), tersimpan sebagai hash salted SHA-256, *single-use*, dan kedaluwarsa 5 menit.
2. **Pembatasan Laju Login (*Rate Limiting*):** Maksimum 5 percobaan gagal per kombinasi `email + IP` (dan batas per-IP anti password-spraying) dalam jendela 15 menit (tercatat pada `login_attempts`).
3. **2FA TOTP Anti-Replay & Step-Up (`TotpTwoFactorService` — RFC 6238):** Autentikasi dua faktor berbasis Authenticator (6 digit TOTP dengan pelacakan `last_used_slice` pencegah replay + 8 *recovery codes* sekali pakai dengan optimistic lock) serta gerbang wajib *step-up* 2FA untuk mutasi sensitif administrator (`AuthTwoFactorHandler` & `RbacPolicy::enforceSettingsMutation2fa()`).
4. **Pengamanan Sesi & Revalidasi Real-Time (`src/Core/auth.php`):**
   - Cookie `HttpOnly`, `SameSite=Strict`, `Secure` (HTTPS), `session.use_only_cookies=1`, `session.use_strict_mode=1`.
   - **Revalidasi real-time `auth_revalidate_session_user()`:** Memutus sesi seketika jika `users.is_active`, `is_locked`, `role`, atau `instansi_id` berubah di DB.
   - **Idle timeout 60 menit**, **batas mutlak sesi 8 jam**, **rotasi ID sesi setiap 15 menit**, dan deteksi perubahan *User-Agent* + subnet jaringan (`/24`).

### D. Otorisasi Berlapis (RBAC + ABAC Territorial) & Proteksi Web
- **Sovereign Policy Engine (`SovereignPolicyEngine`):** Penegakan hak akses pure-PHP berdimensi ganda `(Instansi, Wilayah Kabupaten, Klasifikasi Perkara, Kapabilitas)`. Akun mitra eksternal **dikunci permanen** pada wilayah kabupaten dan mandat jenis perkaranya di sisi server (tidak dapat dimanipulasi lewat parameter URL).
- **Proteksi CSRF Multi-Lapis (`csrf_origin_check()`):** Memeriksa header `Sec-Fetch-Site`, `Origin`/`Referer`, serta token `X-CSRF-Token` pada seluruh permintaan mutasi (`POST`/`PUT`/`DELETE`).
- **WAF & Header Keamanan (`src/Core/SecurityGuard.php` & `public/.htaccess`):**
  - Mitigasi CVE-2024-4577, *path traversal*, *null-byte*, *protocol wrapper*, dan heuristik XSS/SQLi.
  - Header `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, `Referrer-Policy`, `Permissions-Policy`, `Content-Security-Policy`, dan `Options -Indexes`.
- **Isolasi Berkas Sensitif:** `.env`, `scripts/`, `src/`, `config/`, dan `storage/` berada di **luar docroot `public/`**. Folder `storage/` dan `storage/cache/` dilindungi `.htaccess` (`Require all denied`) serta cache disk PII dilewati (*bypassed*) saat pengguna mengaktifkan tampilan terbuka per-aktor. Izin `settings.json` dijaga `0600`. Seluruh skrip utilitas CLI (termasuk `scripts/rotate_app_key_cli.php` dan `cron/retention_audit_logs.php`) berada di luar `public/`.

### E. Peta Jalan Kriptografi Lanjutan (*Roadmap `v3.2+`* — Kompatibilitas cPanel Nasional)
Untuk menjaga kompatibilitas penuh di *shared hosting* cPanel PHP 8.3 pada ratusan satuan kerja, peningkatan berikut dijadwalkan bertahap tanpa memutus replikasi:
- **Tanda Tangan Asimetris Pasca-Kuantum (`ML-DSA` NIST FIPS 204 / `ML-KEM` FIPS 203):** Untuk penandatanganan dokumen ekspor saat dukungan OpenSSL ≥ 3.5 merata di lingkungan hosting satker.
- **Jalur Enkripsi Opsional `enc:v2:` (`libsodium` `XChaCha20-Poly1305`):** Mode *opt-in* crypto-agile tanpa mewajibkan `ext-sodium` pada cPanel minimal.
- **Paket Penguatan Basis Data (*Database Hardening Pack* Mode VPS/Dedicated):** `TRIGGER BEFORE UPDATE/DELETE` *append-only* dan peran basis data *insert-only* untuk instalasi server mandiri (tidak dipaksakan di cPanel agar aman dari galat hak `SUPER`/`DEFINER`).
- ***Daily Root Hash External Anchoring*:** Penyetoran *root hash* harian rantai audit secara berjenjang ke Hub Federasi PTA/Ditjen via `FederationHubService` (Zero-PII).

---

## 2. Daftar Periksa Keamanan Produksi (Administrator Satker)

Sebelum mengaktifkan ASTIPA di server produksi, administrator wajib memastikan:
- [ ] `APP_ENV=production` dan `APP_KEY` terisi 64 karakter hex acak unik (`php -r "echo bin2hex(random_bytes(32));"`).
- [ ] `CRON_TOKEN` terisi minimal 32 karakter acak unik.
- [ ] Akun basis data SIPP (`SIPP_DB_USER`) **hanya** diberi hak `SELECT` (tidak pernah `ALL PRIVILEGES`).
- [ ] SSL/HTTPS aktif valid pada domain aplikasi.
- [ ] Tidak ada berkas `.sql`, `.zip`, atau skrip probe sementara yang tertinggal di server.
- [ ] Pemeriksaan integritas rantai log `pdp_unmask_logs` dan pengujian otomatis (`php tests/run.php`) lulus 100%.

---

## 3. Pelaporan Kerentanan (*Responsible Disclosure*) & Respons Insiden

Jika Anda menemukan potensi celah keamanan pada ASTIPA:
1. **Jangan** mempublikasikan detail kerentanan secara terbuka maupun mengeksploitasi data perkara nyata.
2. Laporkan secara tertutup kepada **Administrator TI / Pejabat Pengelola Informasi dan Dokumentasi (PPID) Satuan Kerja Pengadilan Agama** terkait atau pengelola repositori melalui kanal resmi instansi dengan menyertakan langkah reproduksi minimal dan dampak yang ditemukan.
3. Bila terjadi dugaan insiden kebocoran atau akses tidak sah atas data pribadi pihak berperkara, tim pengelola wajib segera mengisolasi akun/sesi terdampak, memverifikasi integritas `pdp_unmask_logs` & `audit_logs`, dan melaksanakan kewajiban pemberitahuan tertulis paling lambat **3×24 jam** sesuai **Pasal 46 UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi**.

---

## 4. Prosedur Pemulihan Darurat (*Disaster Recovery*) & Retensi Log

### A. *Break-Glass Recovery* Jika Super Administrator Kehilangan Perangkat 2FA + Recovery Code
1. Masuk ke terminal SSH / Terminal cPanel server (akses CLI wajib — tidak tersedia via web).
2. Verifikasi akun target lalu reset 2FA satu akun secara teraudit tanpa mematikan proteksi 2FA akun lain:
   ```bash
   php scripts/reset_2fa_cli.php --email="admin@satker.go.id"
   php scripts/reset_2fa_cli.php --email="admin@satker.go.id" --ya
   ```
3. Sebagai opsi darurat sementara tingkat server saat insiden infrastruktur, ubah `.env` menjadi `LOGIN_2FA_EMERGENCY_BYPASS=true`, masuk dan daftarkan perangkat baru, lalu segera kembalikan ke `false`.

### B. Rotasi Kunci Master Enkripsi (`APP_KEY`)
1. Buat cadangan berkas `.env`, `storage/settings.json`, dan database ASTIPA.
2. Jalankan simulasi dan eksekusi rotasi agar seluruh rahasia `user_2fa`, `fed_satker_registry`, dan `storage/settings.json` dienkripsi ulang dengan kunci baru secara atomik:
   ```bash
   php scripts/rotate_app_key_cli.php --generate
   php scripts/rotate_app_key_cli.php --generate --ya
   ```

### C. Kebijakan Retensi Log Audit (`cron/retention_audit_logs.php`)
- `rate_limits`: 7 hari · `email_change_requests`: 30 hari · `login_attempts`: 90 hari.
- `audit_logs`: 2 tahun operasional.
- `pdp_unmask_logs` (`HMAC-SHA512`) & `partner_access_logs` (`HMAC-SHA256`): **5 tahun immutable** tanpa penghapusan parsial guna menjaga keutuhan rantai & jangkar `audit_chain_anchors`.
