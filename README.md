# BLACKY V2.0 — Riding Blacky ke Tugu Jogja

Game web endless-runner ringan bertema perjalanan **Blacky 175 SE** menuju **Tugu Jogja** (`1.200 m`), dibangun sebagai single-file HTML5 Canvas yang terintegrasi dengan **Firebase Auth**, **Cloud Firestore**, dan **Firebase Hosting**.

- **Live Demo:** https://blacky-ke-tugu.web.app  
- **Alternatif URL:** https://blacky-ke-tugu.firebaseapp.com  
- **Repositori:** https://github.com/jaysyumanjaya/blacky-ke-tugu  
- **Firebase Project ID:** `blacky-ke-tugu` (Spark / gratis)

## Ringkasan Fitur & Fungsi Utama

### 1. Gameplay & Fisika
- **Lintasan 1.200 meter ke Tugu Jogja** dengan 4 zona rute:
  - `Jalan Solo` (`0–399 m`)
  - `Jalan Jenderal Sudirman` (`400–849 m`)
  - `Jalan P. Mangkubumi` (`850–1.124 m`)
  - `Tugu Jogja` (`1.200 m` — garis finis + Brand Zone)
- **Kontrol sederhana & responsif:** ketuk layar / `Spasi` untuk lompat, `2×` untuk lompat ganda, tombol `M` untuk mute/unmute, `P` untuk jeda.
- **Animasi pengendara & motor realistis:**
  - Pengendara berpindah mulus dari posisi duduk ke berdiri di *footpeg* saat melompat (`drawRider()`).
  - Roda depan & belakang bulat penuh (sprite kanvas `524 × 288` tanpa terpotong) dengan putaran searah jarum jam yang tersinkron dengan kecepatan motor (`drawRotatingWheel()`), lengkap dengan jari-jari silang transparan, pelek krom, pentil ban, cakram rem berlubang, dan *sidewall* berputar.
- **Sistem rintangan, BBM, nyawa, & koin:**
  - Nyawa default **3×** (siap ditingkatkan hingga **5×** lewat Toko Tools).
  - Manajemen tangki **BBM** dengan jeriken merah di lintasan.
  - Kumpulan **Coin Emas** (`s.coins`) dengan efek suara kombo dan bonus finis Tugu Jogja (`fuel * 5 + life * 200`).
- **Audio sintesis Web Audio API:** suara mesin V-twin / gaspol, hentakan suspensi (*bumping*) saat mendarat, efek koin, dan efek finis/tabrakan.
- **Visual atmosferik:** latar Gunung Merapi dengan efek kabut halus dan peralihan cahaya menuju senja.

### 2. Antarmuka Mobile-First (iPhone 13 Pro & Android)
- Pada layar ≤ `560 px`, tombol kanan atas disusun **vertikal 1 kolom** agar tidak terpotong:
  1. `🏆` **Top 10 Global**
  2. `🔊` **Sound**
  3. `⏸` **Pause**
- Bar progres rute & indikator BBM dirampingkan agar lega di layar sempit.
- Pada layar lebar/desktop, tombol tetap tampil horizontal.

### 3. Autentikasi Akun & Profil Pengguna
- **Single-button Google Sign-In (`Masuk dengan Google`):** menarik `displayName` dan `photoURL` otomatis, dilengkapi fallback `signInWithRedirect` untuk browser mobile/WebView.
- **Mode Pratinjau otomatis** jika dibuka di origin non-`http/https` yang tidak mendukung OAuth popup.
- **Update No. WhatsApp dengan verifikasi OTP 6 digit** (`#ovWa`) — simulasi di sisi browser dengan hook `sendWaOtpToEmail()` untuk integrasi backend email/WA mendatang.
- **Perlindungan nomor WhatsApp saat re-login:** `saveUserProfileToFirebase()` hanya menulis field `whatsapp` jika tidak kosong (atau dipaksa via opsi `forceWhatsapp`).

### 4. Wallet Coin Emas & Isolasi Akun Lintas Perangkat
- **Penyimpanan cloud pribadi:** `users/{uid}` di Firestore menyimpan `totalDist`, `totalScore`, `totalCoins`, `totalRuns`, `lastDist`, `lastScore`, `lastCoins`, `lastPlayedAt`, dan `updatedAt` menggunakan `FieldValue.increment()`.
- **Sinkronisasi real-time (`onSnapshot()`):** saldo langsung pulih saat login di perangkat baru maupun setelah logout/hapus cache browser.
- **Isolasi ketat per akun (`blacky_wallet_v2_<uid>`):** login dengan email baru di HP yang sama **tidak pernah** mewarisi saldo Wallet akun sebelumnya.
- **Antrean offline (`blacky_wallet_pending_v2_<uid>`):** perubahan saat offline atau sebelum sesi auth siap otomatis dikirim ke Firestore pada login berikutnya.
- **Panel Wallet (`#ovWallet`):** menampilkan saldo Coin Emas akumulasi, Total Jarak, Total Skor, Total Main, ringkasan lari terakhir, etalase **Toko Tools Game** (*Segera Hadir*: **Booster Kecepatan** & **Nyawa Tambahan** default 3× maks. 5×), serta informasi **Transfer Coin Emas Antar Pemain** (dijadwalkan dibuka saat rilis **Google Play Store Q1 2027**).

### 5. Papan Peringkat Global: Top 10 & All-Players Global
- **Top 10 Rider (`#ovBoard`):** menampilkan **TOTAL akumulasi** `JARAK`, `KOIN`, dan `SKOR` secara live dan seragam di semua HP/akun melalui koleksi publik `public_stats/{uid}` (tanpa `email` maupun `whatsapp`), dilengkapi penggabungan sementara untuk data lama dari `leaderboard`.
- **Card `All-Players Global` (`#allPlayersCard`):** terletak tepat di bawah Top 10, menampilkan daftar seluruh pemain lengkap dengan jumlah total (`N Rider`), scroll rapi di mobile, dan penyorotan badge **`KAMU`** pada akun yang sedang login.
- **Identitas berbasis akun unik:** pengelompokan memakai Firebase Auth `uid` (1-ke-1 dengan email Google) atau `legacyEmail` untuk data lama, sehingga **dua akun berbeda dengan nama panggilan sama tetap dapat tampil masing-masing** tanpa duplikasi.

### 6. Slot Sponsor & Tracking Event
- **Billboard & toko 2 lantai sepanjang rute** (`isPlaceholder: true`, siap diganti aset brand resmi):
  - `100 / 300 / 500 / 800 m`: KitKat Billboard (`Chocolate Drink 220 ml`)
  - `600 m`: KitKat Roadside Banner
  - `200 / 700 m`: Indomaret 2-story Store
  - `400 / 1000 m`: Alfamart 2-story Store
  - `900 m`: Circle K 2-story Store
- **Brand Zone di Tugu Jogja (`1.200 m`):** 6 slot Smartphone (`Samsung`, `OPPO`, `vivo`, `Xiaomi`, `realme`, `Infinix`), 5 slot Skincare (`Wardah`, `Scarlett`, `Skintific`, `Somethinc`, `Emina`), dan 5 slot Gadget (`Smartwatch`, `Headphones`, `Power Bank`, `Action Cam`, `Moto Gear`).
- **Analitik Firestore (`sponsor_events` & `sponsor_stats`):** mencatat `billboard_impression`, `zone_product_open`, `view_product_click`, `game_start`, dan `game_finish` (jarak akurat `Math.floor(s.m || 0)`), dapat dibaca lewat helper `window.getBlackySponsorStats()`.

## Struktur Koleksi Firestore

| Koleksi | Akses Baca | Akses Tulis | Fungsi |
| :--- | :--- | :--- | :--- |
| `leaderboard/{scoreId}` | Publik | Create (validasi tipe, `score <= 100000`, `dist <= 2000`) | Riwayat skor tunggal terbaik per lari |
| `users/{userId}` | Pemilik (`uid`) | Pemilik (`uid`) | Profil privat (email, WA) & akumulasi Wallet |
| `public_stats/{userId}` | Publik | Pemilik (`uid`, validasi angka ≥ 0) | Total akumulasi publik (`JARAK`, `KOIN`, `SKOR`, `Runs`) tanpa email/WA |
| `sponsor_events/{eventId}` | Tertutup | Create (event allowlist) | Log interaksi sponsor mentah |
| `sponsor_stats/{sponsorId}` | Publik | Create/Update (`sponsorId <= 48`) | Agregasi impresi & klik sponsor |

## Struktur File Proyek

```text
blacky-ke-tugu/
├── .firebaserc                 # Default Firebase project: blacky-ke-tugu
├── firebase.json               # Konfigurasi Firebase Hosting & Firestore rules
├── firestore.rules             # Aturan keamanan Firestore (Spark plan)
├── DEPLOY_FIREBASE_HOSTING.md  # Panduan deploy singkat
├── README.md                   # Dokumentasi fitur & arsitektur ini
└── public/
    └── index.html              # Game tunggal lengkap (HTML + CSS + JS + Base64 sprite)
```

## Cara Deploy ke Firebase Hosting

Pastikan sudah login dengan Firebase CLI (`firebase login`) dan berada di folder proyek yang berisi `firebase.json`:

```bash
# Deploy hosting saja (tanpa mengubah firestore.rules)
firebase deploy --only hosting --project blacky-ke-tugu

# Deploy hosting sekaligus memperbarui firestore.rules (diperlukan saat menambah public_stats)
firebase deploy --only hosting,firestore:rules --project blacky-ke-tugu
```

## Roadmap
- **Toko Tools Game:** pembelian **Booster Kecepatan** dan **Nyawa Tambahan** (default 3× hingga maks. 5×) menggunakan Coin Emas.
- **Transfer Coin Emas Antar Pemain:** dibuka bersamaan dengan peluncuran di **Google Play Store (Q1 2027)**.
- **Campaign Sponsor 2027:** aktivasi slot pilot brand resmi menggantikan aset placeholder.
