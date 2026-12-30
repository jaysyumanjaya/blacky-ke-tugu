# Panduan Deploy Firebase Hosting — Riding Blacky ke Tugu Jogja V2.0

Paket ini sudah terhubung ke proyek Firebase **`blacky-ke-tugu`**. Setelah di-deploy, game bisa langsung diakses via HTTPS di:
- **https://blacky-ke-tugu.web.app**
- **https://blacky-ke-tugu.firebaseapp.com**

Kedua domain tersebut biasanya otomatis masuk ke **Authorized domains**, sehingga tombol **Masuk dengan Google** langsung berjalan normal di HP & laptop.

## Langkah Deploy (Sekali Setup)

1. Ekstrak file `blacky-firebase-hosting.zip` di komputer/Mac kamu.
2. Pastikan **Node.js** sudah terpasang (cek dengan `node -v`).
3. Buka Terminal di dalam folder hasil ekstrak (`blacky-firebase-hosting`), lalu jalankan:

```bash
npm install -g firebase-tools
firebase login
firebase deploy --only hosting,firestore:rules
```

4. Selesai! Buka **https://blacky-ke-tugu.web.app** di Safari/Chrome HP untuk tes login Google asli & simpan skor real-time.

## Update Game di Kemudian Hari
Cukup timpa file `public/index.html` dengan versi terbaru, lalu jalankan:

```bash
firebase deploy --only hosting
```

## Catatan Keamanan
- Field `email` tidak lagi dikirim ke koleksi publik `leaderboard`.
- Profil pengguna (`nickname`, `whatsapp`, `email`, `photoURL`) hanya disimpan ke `users/{uid}` dan hanya bisa dibaca/diubah oleh pemilik `uid` tersebut.
- Fitur OTP saat **Update No. WhatsApp** saat ini berjalan dalam mode simulasi di browser. Untuk pengiriman email OTP asli ke Gmail pengguna, hubungkan fungsi `sendWaOtpToEmail()` di `public/index.html` ke Firebase Cloud Function / SMTP / ekstensi *Trigger Email*.
