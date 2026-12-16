MENDEL MISSION — PAKET WEBSITE UNTUK APK (CAPACITOR)
====================================================

ISI ZIP
-------
www/index.html          Website MENDEL MISSION versi final
package.json            Konfigurasi proyek dan dependensi Capacitor
capacitor.config.json   Konfigurasi aplikasi Android

CARA MEMBUKA DI VS CODE
-----------------------
1. Ekstrak ZIP ke sebuah folder.
2. Buka VS Code.
3. Pilih File > Open Folder, lalu pilih folder Mendel_Mission_APK_Project.
4. Buka Terminal > New Terminal.
5. Pastikan Node.js dan npm sudah terpasang dengan menjalankan:
      node -v
      npm -v
6. Instal dependensi:
      npm install
7. Tambahkan proyek Android (cukup sekali):
      npx cap add android
8. Sinkronkan website ke proyek Android:
      npx cap sync android
9. Buka proyek Android:
      npx cap open android
10. Di Android Studio, tunggu Gradle Sync selesai, lalu pilih Build > Build Bundle(s) / APK(s) > Build APK(s).

SETIAP KALI WEBSITE DIPERBARUI
------------------------------
Ganti file www/index.html dengan versi website terbaru, lalu jalankan:
      npx cap sync android
Kemudian build APK lagi dari Android Studio.

PENTING
-------
- ZIP ini adalah paket SOURCE proyek untuk dibuka di VS Code dan dibungkus menjadi APK menggunakan Capacitor.
- ZIP ini belum berupa file APK yang sudah dikompilasi.
- Untuk menghasilkan APK, komputer perlu Node.js/npm, Android Studio, Android SDK, dan koneksi internet saat instalasi dependensi pertama kali.
- VS Code berfungsi untuk mengedit kode; proses build Android dilakukan melalui Android Studio/Gradle.
- Login siswa dan progres website saat ini tersimpan secara lokal pada perangkat/browser aplikasi, belum tersinkron ke server sekolah.
