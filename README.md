# Adzan Maps (Android)

Aplikasi adzan Android berbasis **Kotlin + Jetpack Compose** dengan:

- **Waktu sholat seluruh dunia otomatis mengikuti peta** (OpenStreetMap gratis tanpa API key):
  - Ketuk titik mana pun di peta, seret pin, gunakan tombol GPS, atau cari kota/negara di seluruh dunia.
  - Deteksi zona waktu IANA otomatis (termasuk DST Eropa/Amerika/Australia) via Open-Meteo, dengan fallback offline berdasarkan garis bujur.
  - Perhitungan astronomis offline untuk 10 metode global: **Kemenag RI**, MUIS/JAKIM, MWL, Umm Al-Qura (Makkah), Egypt, ISNA, Karachi, Diyanet Turki, Dubai, Tehran.
  - Pilihan mazhab Ashar (Syafi'i/Standar vs Hanafi), aturan lintang tinggi, ihtiyat Kemenag (+2 menit), dan koreksi manual.
- **Otomatis berbunyi di background & saat layar mati / terkunci**:
  - Menggunakan `AlarmManager.setAlarmClock(...)` yang menembus mode Doze agar tetap tepat waktu.
  - Menggunakan `ForegroundService` (`mediaPlayback`) + `WakeLock` + `AdzanAlertActivity` layar penuh di atas lock screen.
  - Mendukung `BOOT_COMPLETED`, `TIME_SET`, dan `TIMEZONE_CHANGED` sehingga alarm otomatis terjadwal ulang setelah HP restart atau pindah zona waktu.
  - Audio menggunakan saluran **Alarm** (opsional) agar tetap terdengar walau HP mode senyap/getar.
- **Audio Adzan bawaan sudah terpasang & bisa diganti**:
  - `res/raw/adzan_regular.mp3`: otomatis diputar untuk **Dzuhur, Ashar, Maghrib, dan Isya**.
  - `res/raw/adzan_subuh.mp3`: otomatis diputar khusus untuk **Subuh**.
  - Di tab **Pengaturan**, kamu tetap bisa menggantinya dengan file MP3/WAV/OGG lain kapan saja atau mengetes keduanya langsung.
- **Kompas Arah Kiblat** akurat dari koordinat pin di peta beserta jarak ke Ka'bah.
- **Tanggal Hijriah & countdown** ke waktu sholat berikutnya.

> **Catatan jujur tentang "HP mati":**
> - Jika maksudnya **layar mati / terkunci / tidur (Doze mode)** atau **aplikasi ditutup**, adzan **tetap berbunyi otomatis tepat waktu**.
> - Jika **daya HP benar-benar dimatikan total (power off)**, sistem operasi Android tidak mengizinkan aplikasi pihak ketiga berjalan atau memutar suara; namun begitu HP dinyalakan kembali, semua alarm otomatis dijadwalkan ulang.

## Cara Build Menjadi File `.apk`

### Opsi 1: Android Studio (Paling Mudah di Komputer)
1. Install **Android Studio** (termasuk JDK 17 & Android SDK 35).
2. Buka folder `AdzanMapsAndroid`.
3. Tunggu proses Gradle Sync selesai.
4. Klik menu **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. File `app-debug.apk` siap dipindah dan di-install di HP Android.

### Opsi 2: GitHub Actions (Tanpa Install Android Studio!)
1. Upload isi folder `AdzanMapsAndroid` ke repository GitHub baru.
2. Buka tab **Actions** → pilih workflow **Build Android APK** → klik **Run workflow** (otomatis jalan juga setiap `push`).
3. Setelah selesai, unduh artifact **AdzanMaps-debug-apk** berisi `app-debug.apk`.

## Pengaturan Wajib di HP Setelah Install

Agar adzan selalu berbunyi tepat waktu saat aplikasi ditutup dan layar mati:
1. Buka tab **Pengaturan** di aplikasi lalu aktifkan:
   - **Izin Notifikasi**
   - **Izin Alarm Tepat Waktu**
   - **Bebas Optimasi Baterai**
2. Khusus HP merek berikut, aktifkan juga di Pengaturan HP:
   - **Xiaomi / Redmi / Poco (MIUI/HyperOS):** Info Aplikasi → *Autostart* (Aktif) & *Penghemat Baterai* → *Tidak ada pembatasan*.
   - **Oppo / Realme (ColorOS):** Info Aplikasi → *Penggunaan Baterai* → *Izinkan aktivitas latar belakang* & *Mulai otomatis*.
   - **Vivo (FuntouchOS):** Info Aplikasi → *Baterai* → *Penggunaan daya latar belakang tinggi*.
   - **Samsung (OneUI):** Info Aplikasi → *Baterai* → *Tidak dibatasi (Unrestricted)*.
