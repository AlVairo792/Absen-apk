# PullCable Attendance — Paket Aplikasi (v2)

Isi folder:
- index.html            → aplikasi (data tersimpan di perangkat via localStorage)
- manifest.webmanifest  → identitas aplikasi (nama, ikon, tema)
- sw.js                 → cache supaya jalan offline
- icons/                → ikon 192, 512, maskable
- capacitor.config.json → untuk membuat APK

## Fitur baru
1. Slip gaji bisa diunduh: PDF (1 halaman A4), gambar PNG, atau Bagikan (WhatsApp dll).
2. Data absensi tersimpan otomatis di HP + menu Pengaturan → "Data & Cadangan"
   (unduh / pulihkan file JSON). Ada peringatan bila cadangan > 7 hari.
3. Absen sidik jari memakai sensor HP sungguhan, dengan PIN cadangan bila sensor gagal.
4. Perbaikan zona waktu: tanggal absensi & periode tutup buku kini memakai jam lokal
   (sebelumnya UTC, sehingga absen pagi bisa tercatat di tanggal kemarin).

## Cara 1 — Pasang dari browser (PWA)  ← sidik jari berjalan di sini
Syarat sidik jari: halaman harus HTTPS (hosting seperti Netlify/Vercel/GitHub Pages/Cloudflare Pages).
1. Upload seluruh isi folder ke hosting HTTPS.
2. Buka di Chrome Android → menu ⋮ → "Instal aplikasi".
3. Admin: Karyawan → Edit → "Daftarkan Sidik Jari" → buat PIN cadangan → tempelkan jari.
Jika kamu mengganti alamat/domain hosting, sidik jari harus didaftarkan ulang (PIN tetap jalan).

## Cara 2 — Jadi APK (Capacitor)
Butuh: Node.js 18+ dan Android Studio.

    mkdir www && cp -r index.html manifest.webmanifest sw.js icons www/
    npm init -y
    npm i @capacitor/core @capacitor/cli @capacitor/android
    npm i @capacitor/filesystem @capacitor/share capacitor-native-biometric
    npx cap add android
    npx cap sync
    npx cap open android

- Plugin filesystem + share → tombol PDF/PNG/Cadangan membuka menu simpan/bagikan Android.
- Plugin capacitor-native-biometric → sidik jari asli di APK. Pastikan di
  android/app/src/main/AndroidManifest.xml ada:
  <uses-permission android:name="android.permission.USE_BIOMETRIC" />
- Build → Build APK(s). Rilis Play Store: Generate Signed Bundle (AAB).

## Penting soal sidik jari
Sensor HP hanya membuktikan "ada jari yang terdaftar di HP ini", bukan jari milik siapa.
- Satu HP dipakai bersama (kios): jari siapa pun yang terdaftar di HP itu bisa lolos untuk
  karyawan mana pun yang dipilih. Cocok bila HP dipegang/diawasi admin.
- Ingin identitas per orang: tiap karyawan memakai HP sendiri.
Untuk absen yang benar-benar tidak bisa dititipkan butuh mesin fingerprint khusus / server.

## Catatan
- Data lokal per perangkat; ganti HP / hapus data aplikasi = data hilang → buat cadangan berkala.
- File cadangan berisi PIN karyawan, simpan di tempat aman.
- Font Google dimuat dari internet; saat offline dipakai font cadangan sistem.
