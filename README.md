# aplikasi-rekap-penilaian-tkj-smk-bm3
PAKET APLIKASI KALKULATOR PENILAIAN UJI PRAKTEK TKJ

ISI PAKET:
1. www/index.html        -> Aplikasi web standalone siap pakai (bisa langsung dibuka di browser PC/HP tanpa internet).
2. desktop/BUILD_EXE.bat -> Script otomatis 1-klik untuk mem-build file .exe portable Windows.
3. android/BUILD_APK.bat -> Script otomatis 1-klik untuk mem-build file .apk Android.

FITUR HARDENING YANG DITERAPKAN:
- Content-Security-Policy (CSP) ketat & konteks terisolasi (contextIsolation: true, sandbox: true).
- Sanitasi HTML penuh (anti-XSS) untuk setiap input nama siswa, kelas, kelompok, dan unggahan file Excel.
- Validasi skema & pemulihan otomatis apabila localStorage rusak.
- Dukungan Service Worker & Manifest agar berjalan offline penuh.

CARA BUILD KE .EXE (WINDOWS LAPTOP / PC):
1. Pastikan Node.js (https://nodejs.org) sudah terpasang.
2. Buka folder `desktop/` lalu klik ganda `BUILD_EXE.bat`.
3. File `.exe` portable akan otomatis muncul di folder `desktop/dist/`.

CARA BUILD KE .APK (ANDROID):
1. Pastikan Node.js, JDK 17+, dan Android SDK / Android Studio sudah terpasang.
2. Buka folder `android/` lalu klik ganda `BUILD_APK.bat`.
3. File `app-debug.apk` siap instal akan dihasilkan di folder `android/android/app/build/outputs/apk/debug/`.
