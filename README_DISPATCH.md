# Go Exspress Sangkura — Sistem Operator Otomatis (Pelanggan + Driver + Admin)

Paket ini berisi **3 aplikasi web terpisah** yang terhubung secara *real-time* untuk mempertemukan **Pelanggan** dan **Driver** layaknya Gojek/Grab dengan sistem antrean **FIFO** (driver yang **lebih dulu online** dan **memiliki saldo cukup** akan berbunyi dan menerima tawaran terlebih dahulu):

- `index.html` — Halaman utama pemilih portal
- `customer.html` — **Aplikasi Pelanggan** (pesan driver, peta satelit, tarif Rp 7.500/KM, pantau status)
- `driver.html` — **Aplikasi Driver** (Online/Offline FIFO, saldo dompet, dering suara, **Terima / Lewati**)
- `admin.html` — **Panel Operator / Admin** (kelola driver, top-up saldo, komisi %, minimal saldo, monitor order)
- `js/config.js` — Tempat menaruh **Firebase Config**
- `js/dispatch-db.js` — Mesin antrean FIFO real-time (otomatis mendukung Firebase RTDB & Simulasi Lokal)

## Langkah 1: Uji Coba Cepat (Tanpa Firebase)
1. Ekstrak ZIP ini, lalu upload ke repository GitHub Pages baru (misalnya `sangkura-dispatch`).
2. Buka 3 tab browser berbeda di perangkat yang sama:
   - Tab 1: `customer.html`
   - Tab 2: `driver.html` (tekan tombol **ONLINE**)
   - Tab 3: `admin.html`
3. Buat pesanan dari **Tab Pelanggan** → Tab **Driver** langsung berbunyi dan menampilkan tawaran **TERIMA / LEWATI**!

## Langkah 2: Aktifkan Real-Time Antar HP Asli (Firebase Gratis)
1. Buka [Firebase Console](https://console.firebase.google.com/) → **Add project** (paket gratis *Spark*).
2. Masuk ke **Build → Realtime Database → Create Database** (pilih lokasi `Singapore (asia-southeast1)`).
3. Di menu **Project Settings → Your apps → Web (`</>`)**, daftarkan aplikasi web lalu salin objek `firebaseConfig`.
4. Buka file **`js/config.js`**, tempel nilai `firebaseConfig` Anda, lalu ubah:
   ```js
   USE_FIREBASE: true,
   ```
5. Simpan dan upload ulang `js/config.js` ke GitHub Pages. Sekarang **Pelanggan**, **Driver**, dan **Admin** di HP yang berbeda langsung tersinkron *real-time*!

## Langkah 3: Aturan Produksi (Penting Sebelum Operasional Nyata)
- Jangan biarkan aturan (*Rules*) Realtime Database dalam mode *public write* untuk jangka panjang. Aktifkan **Firebase Authentication** agar setiap driver hanya bisa mengakses order/saldonya sendiri dan hanya Admin yang bisa melakukan Top-Up saldo.
- Untuk notifikasi berbunyi saat layar HP driver terkunci/diminimalkan, tingkatkan ke **Firebase Cloud Messaging (FCM)** + Android APK/TWA wrapper (seperti PWABuilder).
