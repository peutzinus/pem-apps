# PEM Apps — versi aplikasi ter-install (GitHub Pages)

Halaman pembuka kecil yang membuat **PEM Apps** bisa di-install seperti aplikasi:
ikon tajam, jendela sendiri tanpa bar alamat. Data tetap di Google Sheet / Apps Script.

## Isi folder

| File | Fungsi |
|---|---|
| `index.html` | Halaman pembuka (logo + PEM Apps dibuka di dalamnya) |
| `config.js` | **Satu-satunya file yang perlu diubah** — link /exec aplikasi |
| `manifest.webmanifest` | Nama, warna, dan ikon aplikasi untuk proses Install |
| `sw.js` | Service worker (syarat tombol Install muncul) |
| `icons/` | Ikon 3D PEM: 192, 512, maskable (Android), apple-touch (iPhone), favicon |

## Langkah upload (sekali saja, ±10 menit)

1. **Isi link aplikasi**: buka `config.js` dengan Notepad → ganti
   `https://script.google.com/macros/s/GANTI_DENGAN_ID_DEPLOY_ANDA/exec`
   dengan link **Web app URL** PEM Apps (Apps Script → Deploy → Manage deployments). Simpan.
2. **Buat akun** di https://github.com (gratis) → login.
3. Klik **+** (kanan atas) → **New repository**
   - Repository name: `pem-apps`
   - Pilih **Public** (GitHub Pages gratis hanya untuk repo Public)
   - Klik **Create repository**.
4. Di halaman repo baru, klik link **uploading an existing file**
   (atau **Add file → Upload files**).
5. **Seret semua isi folder ini** (index.html, config.js, manifest.webmanifest, sw.js, README.md,
   dan **folder `icons`**) ke kotak upload → tunggu selesai → klik **Commit changes**.
   > Seret isinya, bukan folder induknya. `index.html` harus berada di halaman utama repo.
6. Buka **Settings → Pages** (menu kiri)
   - Source: **Deploy from a branch**
   - Branch: **main** — folder **/ (root)** → **Save**.
7. Tunggu 1–3 menit, muat ulang halaman Settings → Pages. Link muncul di atas:
   `https://NAMA-AKUN-ANDA.github.io/pem-apps/`
8. (Disarankan) Isi link itu di **Code.gs** PEM Apps:
   `const PWA_URL = 'https://NAMA-AKUN-ANDA.github.io/pem-apps/';`
   → Deploy → Manage deployments → Edit → **New version** → Deploy.
   Tombol **Pasang** di PEM Apps akan menyarankan link ini.

## Cara install di perangkat

- **Laptop (Chrome/Edge):** buka link → klik ikon **Install** di ujung kanan address bar
  (atau menu ⋮ → *Cast, save, and share* → **Install PEM Apps**). Ikon muncul di Desktop & Start Menu.
- **Android (Chrome):** buka link → muncul ajakan **Install** di atas, atau menu ⋮ → **Install app**.
- **iPhone/iPad:** buka link di **Safari** → **Share** → **Add to Home Screen** → **Add**.

## Perlu diketahui

- Web app Apps Script harus di-deploy **Who has access: Anyone** dan
  `setXFrameOptionsMode(ALLOWALL)` (Code.gs PEM Apps sudah memakainya).
  Akses "Anyone with Google account" tidak disarankan: halaman login Google
  tidak bisa tampil di dalam aplikasi ter-install.
- Masalah **beberapa akun Google di satu browser** tetap berlaku seperti di browser biasa.
- Mengubah isi PEM Apps (slot, ikon, teks berjalan) **tidak perlu** upload ulang ke GitHub.
  Upload ulang hanya jika mengganti `config.js` atau ikon.
- Setelah mengganti ikon, ubah `CACHE` di `sw.js` (mis. `v1` → `v2`) agar perangkat memuat ikon baru.
- Kit yang sama bisa dipakai untuk aplikasi lain (mis. CAPEX Control): buat repo baru,
  ganti `config.js`, nama di `manifest.webmanifest`, dan file di `icons/`.
