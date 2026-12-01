# 叠号 (Multi-Agent Account Manager)

[![LINUX DO](https://img.shields.io/badge/Community-LINUX%20DO-0064e0?style=flat-square)](https://linux.do/)

Alat isolasi multi-akun dan pengalih cepat asisten AI lintas platform (macOS / Windows / Android / iOS) berbasis Tauri 2. Nama aplikasi setelah terpasang adalah **叠号**.

## Layanan yang Didukung & Fitur Utama

| Layanan | Status | Keterangan |
| --- | --- | --- |
| **Muse · Meta** | Aktif | Isolasi sesi terpisah, deteksi email otomatis, sinkronisasi detail kuota & kuota tambahan, pratinjau Space |
| **Hark** | Aktif | Isolasi sesi terpisah, deteksi email otomatis, sinkronisasi batas kuota harian/bulanan ganda |
| **API Eksternal / CLI Agent** | Tersedia di Obrolan Grup (Desktop) | Mendukung integrasi API kompatibel OpenAI dan alat CLI lokal untuk ikut dalam obrolan grup campuran |

- **Isolasi Multi-Akun Tingkat Native**: macOS & iOS (iOS 17+) menggunakan UUID `WKWebsiteDataStore` terpisah, Windows menggunakan `UserDataFolder` WebView2 terpisah, dan Android menggunakan `MULTI_PROFILE` WebView terpisah.
- **Kolaborasi Obrolan Grup Multi-Akun (Desktop)**:
  - Mendukung pembuatan/pengeditan/penghapusan grup chat yang menggabungkan akun Muse, Hark, API eksternal kompatibel OpenAI, serta CLI Agent lokal.
  - Mendukung 3 mode kolaborasi: **Diskusi Paralel**, **Alur Review**, dan **Estafet A2A**, lengkap dengan routing `@anggota`, `@channel`, dan `@semua`; pemilihan akun otomatis per channel memilih berdasarkan sisa kuota dan mendukung *cooldown* otomatis saat gagal.
  - Mendukung **Konteks Bersama & Skills**, **Peran Anggota**, **Simpan Kesimpulan Putaran**, **Topik Baru**, serta **Kustomisasi Adapter Selektor Situs**.
- **Sinkronisasi Terenkripsi End-to-End Lintas Perangkat (4 Platform)**:
  - **Transfer Langsung LAN via Scan QR**: Melewati TUN proxy / adapter virtual secara otomatis dan mendeteksi IP LAN fisik asli, menggunakan enkripsi E2EE `AES-256-GCM`, otomatis mati setelah 3 menit atau maksimal 3 kali penarikan; iOS / Android mendukung scan kamera native untuk langsung tarik & gabung tanpa salin manual.
  - **Kanal Relay Terenkripsi Zero-Knowledge Cloudflare Opsional (Default Nonaktif)**: Dapat diaktifkan manual saat lintas jaringan atau terhalang proxy (default ke `https://sync.ldjx7.qzz.io`, atau *self-host* lewat [`relay-worker/`](relay-worker)); setiap transfer membuat kunci acak 256-bit sekali pakai secara lokal yang hanya ada di QR/tautan sinkronisasi, server hanya menampung ciphertext sementara tanpa bisa mendekripsi, lalu dihapus setelah 3 menit atau selesai ditarik.
  - **Sinkronisasi Cloud WebDAV Terenkripsi E2EE**: Mendukung Jianguoyun, Nextcloud, AList / OpenList, NAS, dan layanan WebDAV standar lainnya (HTTPS wajib untuk jaringan publik, HTTP didukung untuk LAN); dienkripsi lokal dengan `AES-256-GCM` sebelum diunggah, kata sandi enkripsi tidak disimpan maupun diunggah.
  - **File Backup Terenkripsi `.maam`**: Mendukung ekspor & impor konfigurasi akun, proxy, zona waktu, grup chat, serta status login cookie kontainer terisolasi secara inkremental (menambah tanpa menghapus data lokal yang sudah ada).
- **Login via Impor Cookie & Deteksi Email (Semua Platform)**:
  - Tempel **array JSON**, **Netscape `cookies.txt`**, atau **header HTTP `Cookie:`** di jendela «Tambah Akun» atau «Pengaturan Akun» untuk mengimpor langsung ke kontainer terisolasi akun (didukung di macOS / Windows / Android / iOS).
  - Impor saat pembuatan akun akan memvalidasi dan menulis cookie sebelum halaman dibuka sehingga langsung masuk dalam status login.
  - Secara otomatis mengekstrak email asli dari cookie, data halaman, serta Meta Accounts Center (`accountscenter.meta.com`); jika cookie yang diimpor tidak menyertakan kredensial `.meta.com`, akun akan ditandai sebagai «Akun Sudah Login» dengan tombol cepat **«Email belum didapat · Ubah Nama Manual»**.
- **Keep-Alive Anti Rate-Limit per Proxy & Kontrol Frekuensi (Desktop)**:
  - Di **Pengaturan**, Anda dapat mengaktifkan «Keep-alive hanya untuk akun aktif pada proxy yang sama» (aktif secara default): akun pada platform yang sama yang memakai proxy yang sama atau tanpa proxy khusus hanya mempertahankan jendela aktif saat ini; nonaktifkan jika ingin *pre-warm* semua akun di latar belakang.
  - Mendukung pengaturan «Interval keep-alive diam / cek kuota latar belakang» (default 15 menit, `0–120` menit, atur `0` untuk manual saja); penyegaran manual beberapa akun ber-proxy terpisah otomatis diberi jeda 1,2 detik.
- **Persetujuan Otomatis Izin Alat (Desktop)**:
  - Setelah mengaktifkan «Setujui otomatis permintaan izin (akun aktif & latar belakang)» di **Pengaturan**, kartu/popup izin akan dikenali dan tombol izin sekali pakai («Izinkan sekali», «Izinkan», «Setujui», dll.) akan diklik otomatis, sambil memblokir ketat operasi berisiko tinggi seperti hapus, tutup akun, logout, pembayaran, dan ubah kata sandi.
- **Validasi Sesi & Pemulihan Status Error**:
  - Deteksi status login aktif dan pasif; sesi yang kedaluwarsa otomatis dibersihkan, halaman error/terbatas ditandai merah «Status Bermasalah» dengan tombol **Bersihkan & Login Ulang**, serta otomatis dilewati oleh grup chat & pemilihan akun otomatis.
- **Pintasan Cepat, System Tray, Proxy & Mode Gelap**:
  - Mendukung pintasan cepat `⌘1~9` / `Ctrl+1~9` serta `⌘↑`/`⌘↓`/`⌘[`/`⌘]` untuk pindah akun, pintasan global tampil/sembunyi, minimalkan ke system tray saat ditutup, dan mode gelap mengikuti sistem.
  - Mendukung proxy HTTP CONNECT per akun (`http://host:port`, untuk macOS / Windows / iOS) dengan uji kecepatan sekali klik, tampilan sisa masa berlaku cookie autentikasi, salin cookie akun sekali klik, dan pembaruan dalam aplikasi dengan verifikasi `SHA-256` dari GitHub Releases.

---

## Panduan Fitur Utama

### 1. Kolaborasi Obrolan Grup Multi-Akun (Desktop)

1. Klik **«Grup Chat» → «+ Buat Grup»** di bilah kiri, centang akun lintas platform yang ingin diikutsertakan atau klik **«API/CLI»** untuk menambahkan model eksternal / alat command-line lokal.
2. Di toolbar atas, Anda dapat mengatur **Konteks Bersama & Skills**, mengedit peran anggota, **Menyimpan Kesimpulan Putaran**, memulai **Topik Baru**, atau mengatur **Adapter Situs**.
3. Di bawah kotak input, pilih mode **Paralel / Alur Review / Estafet A2A**, lalu kirim pesan dengan `@anggota`, `@channel`, atau `Semua Anggota`.

### 2. Impor Cookie untuk Login (Solusi Jika Google OAuth Tidak Bisa di WebView)

1. **Perbedaan Dua Cara Impor Cookie (Muse · Meta)**:
   - **Hanya impor cookie `muse.ai`**: Anda dapat **login dan memakai chat Muse, Space, serta sinkronisasi kuota secara normal**, namun karena halaman `muse.ai` tidak mengembalikan email dan tidak ada kredensial `.meta.com`, **email tidak terdeteksi otomatis** (akun tampil sebagai «Akun Sudah Login» dan bisa diberi nama manual).
   - **Impor cookie `muse.ai` + `meta.com` sekaligus (Disarankan)**: Selain memakai Muse secara normal, aplikasi akan **otomatis membaca email asli dari `accountscenter.meta.com`** dan menjaga status login Meta Account tetap aktif.
2. **Cara Ekspor Cookie Multi-Domain**: Gunakan ekstensi Chrome **Get cookies.txt LOCALLY**, klik **Export All Cookies** lalu tempel langsung; aplikasi otomatis memfilter dan hanya mengimpor cookie milik domain layanan yang diizinkan (`.muse.ai`, `.meta.com`, dll.).
3. **Lokasi Impor**: Klik **«+ Tambah»** di bilah layanan kanan atas, tempel pada kolom **«Impor Cookie (Opsional)»** lalu klik **«Buat & Buka»**; atau perbarui melalui **«Pengaturan Akun»** pada akun yang sudah ada.

### 3. Sinkronisasi Terenkripsi Multi-Perangkat (Desktop ↔ iOS / Android)

1. **Transfer Langsung LAN via Scan QR (Default)**:
   - Pengirim klik **«Sinkronisasi» → «Mulai Berbagi»** untuk membuat QR berisi kunci sementara (otomatis mati setelah 3 menit atau maksimal 3 kali penarikan).
   - Pada iOS / Android di jaringan LAN yang sama, klik **«Scan QR Sinkronisasi»** untuk menarik, mendekripsi, dan menggabungkan data secara inkremental.
2. **Kanal Relay Terenkripsi Cloudflare (Default Nonaktif, Opsional)**:
   - Jika lintas jaringan atau terhalang proxy, centang **«Aktifkan Kanal Relay Terenkripsi Cloudflare»** di perangkat pengirim (default `https://sync.ldjx7.qzz.io`, atau pakai Worker Anda sendiri dari direktori `relay-worker/` dengan `npx wrangler deploy`).
3. **Sinkronisasi Cloud WebDAV**:
   - Buka tab **«Sinkronisasi WebDAV»**, isi URL WebDAV (misal `https://dav.jianguoyun.com/dav/diehao/`), username, dan app password, lalu gunakan **«Uji Koneksi»**, **«Enkripsi & Unggah ke WebDAV»**, atau **«Tarik & Gabungkan dari WebDAV»** dengan kata sandi E2EE minimal 4 karakter.
4. **File Backup Terenkripsi `.maam`**:
   - Buka tab **«File Backup Terenkripsi»** untuk ekspor/impor bundel `.maam` terenkripsi secara inkremental tanpa menghapus data yang sudah ada di perangkat tujuan.

### 4. Keep-Alive Proxy & Frekuensi Cek Kuota (Desktop)

1. Klik **«Pengaturan»** di kiri bawah untuk mengatur **«Keep-alive hanya akun aktif pada proxy yang sama»** dan **«Interval keep-alive diam / cek kuota (menit)»** (default 15 menit, mendukung `5 / 15 / 30 / Manual(0)`).
2. Perangkat mobile (iOS / Android) hanya membuka satu sesi akun aktif tanpa keep-alive latar belakang.

### 5. Mengatur Proxy Terpisah per Akun (Contoh Windows Clash Verge)

1. Tambahkan skrip ekstensi global pada Clash Verge untuk membuat listener port lokal per akun (misalnya `127.0.0.1:17891` s/d `17895`):

   ```js
   function main(config) {
     const count = 5;
     const startPort = 17891;
     const allNames = (config.proxies || []).map(p => p.name);

     const accGroups = [];
     const accListeners = [];
     for (let i = 1; i <= count; i++) {
       const name = `Akun${i}-Exit`;
       accGroups.push({ name, type: "select", proxies: [...allNames] });
       accListeners.push({
         name: `acc${i}`,
         type: "http",
         port: startPort + i - 1,
         listen: "127.0.0.1",
         proxy: name,
       });
     }

     config["proxy-groups"] = [...accGroups, ...(config["proxy-groups"] || [])];
     config.listeners = [...(config.listeners || []), ...accListeners];
     return config;
   }
   ```

2. Pilih node proxy berbeda untuk setiap grup `AkunX-Exit`, lalu masukkan alamat `http://127.0.0.1:17891` dst. di **«Pengaturan Akun» → «Proxy HTTP CONNECT»** dan klik **«Uji Koneksi»**.

> **Catatan Platform**: Android belum mendukung proxy per akun karena keterbatasan sistem.

---

## Unduh & Pemasangan

Unduh installer sesuai platform dari halaman [GitHub Releases](https://github.com/ldjx7/multi-agent-account-manager/releases):

| Platform | File Unduhan | Arsitektur / Syarat Sistem |
| --- | --- | --- |
| macOS | `account-manager-macos-universal.dmg` | Apple Silicon & Intel (macOS 14.0+) |
| Windows | `account-manager-windows-x64-setup.exe` | x64 (Windows 10 / 11) |
| Android | `account-manager-android-universal-release.apk` | Universal ABI (Android 7.0+) |
| iOS | `account-manager-ios-unsigned.ipa` | arm64 unsigned IPA (iOS 17.0+, perlu *self-sign*) |

> `account-manager-macos-universal.app.tar.gz` hanya digunakan untuk pembaruan otomatis di dalam aplikasi macOS. Untuk instalasi pertama, unduh `.dmg`.

### Catatan macOS
1. Seret `叠号.app` ke folder `/Applications` setelah membuka `.dmg`.
2. Jika muncul peringatan «damaged» atau «unverified developer» karena belum ditandatangani sertifikat Apple berbayar, jalankan `xattr -rd com.apple.quarantine /Applications/叠号.app` di Terminal atau izinkan lewat *System Settings → Privacy & Security*.
3. Data konfigurasi tersimpan di `~/Library/Application Support/com.ldjx.accountmanager/`.

### Catatan Windows
1. Jika muncul peringatan **Microsoft Defender SmartScreen**, klik **More info → Run anyway** (karena installer belum memakai sertifikat EV/OV berbayar).
2. Anda dapat memverifikasi hash file dengan `Get-FileHash .\account-manager-windows-x64-setup.exe -Algorithm SHA256` terhadap nilai `sha256` di `latest.json`.
3. Memerlukan **Microsoft Edge WebView2 Runtime** (sudah terpasang bawaan di Windows 11). Data akun tersimpan di `%APPDATA%\com.ldjx.accountmanager\`.

### Catatan Android & iOS
- **Android**: Memerlukan izin pemasangan dari sumber tidak dikenal dan Android System WebView dengan dukungan `MULTI_PROFILE`.
- **iOS**: Gunakan Sideloadly / SideStore / AltStore dengan Apple ID pribadi untuk menandatangani `.ipa` (perlu perpanjangan setiap 7 hari untuk akun gratis).

---

## Pengembangan Lokal

Kebutuhan lingkungan: Node.js 22+, Rust 1.85+; Android SDK & NDK 26+ untuk Android; Xcode di macOS untuk iOS.

```bash
npm ci
npm run tauri -- dev
npm run tauri -- build
bash scripts/build-ios-ipa.sh
cd relay-worker && npx wrangler deploy
```

---

## Komunitas & Lisensi

Proyek ini berpartisipasi dalam komunitas open-source [LINUX DO](https://linux.do/) dan dilisensikan di bawah [Apache-2.0](LICENSE).
