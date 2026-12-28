# Studio Konten Affiliate (Siap Deploy Browser & HP)

Paket ini berisi `index.html` dan `manifest.webmanifest` yang siap dijalankan di browser HP maupun desktop (termasuk mode *Add to Home Screen*).

> **Keamanan API Key:** Kode di repositori ini **tidak menyimpan API Key Anda**. Gemini API Key, pola Gaya FYP, foto produk (`IndexedDB`), dan arsip tersimpan hanya hidup secara lokal di browser HP/perangkat Anda sendiri.

## Opsi 1: Benar-Benar Private & Gratis (Repo GitHub Private + Cloudflare Pages)
1. Buat repositori **Private** baru di GitHub, lalu unggah `index.html` dan `manifest.webmanifest`.
2. Buka [Cloudflare Pages](https://pages.cloudflare.com/) (gratis), hubungkan akun GitHub Anda, lalu pilih repositori **Private** tadi.
3. Biarkan *Build command* kosong dan *Build output directory* `/` (root), lalu klik **Save and Deploy**.
4. *(Opsional agar 100% terkunci hanya untuk email Anda)*: Di dashboard Cloudflare Pages proyek Anda, buka **Settings → Access Policy → Enable Access Policy** untuk membatasi akses hanya dengan verifikasi email OTP milik Anda.

## Opsi 2: GitHub Pages (Langsung di GitHub)
- **Akun GitHub Free:** GitHub Pages hanya tersedia untuk repositori **Public** (tetap aman karena API Key & data Anda tidak ada di repositori, hanya di browser HP).
- **Akun GitHub Pro / Enterprise:** Bisa memakai repositori **Private** (akses situs privat penuh tersedia di paket Enterprise).
1. Unggah `index.html` dan `manifest.webmanifest` ke repositori GitHub Anda.
2. Buka **Settings → Pages**.
3. Di bagian **Build and deployment**, pilih **Deploy from a branch**, pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
4. Tunggu 1–2 menit hingga muncul tautan `https://<username>.github.io/<nama-repo>/`.

## Pasang di Layar Utama HP
Buka tautan hasil deploy di Chrome (Android) atau Safari (iPhone), lalu pilih **Tambahkan ke Layar Utama** (*Add to Home Screen*) agar terbuka layar penuh seperti aplikasi native.
