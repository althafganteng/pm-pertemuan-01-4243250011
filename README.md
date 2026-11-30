# Tugas Rutin 1 — Setup Environment & Aplikasi Hello World Flutter

## 1. Identitas Mahasiswa

| Keterangan | Data |
|---|---|
| Nama | Jatmiko Althaf Aziz |
| NIM | 4243250011 |
| Program Studi | Ilmu Komputer |
| Mata Kuliah | Pemrograman Mobile |
| Tugas | Tugas Rutin 1 — Pertemuan 1 |

## 2. Environment Pengembangan

Aplikasi dikembangkan menggunakan Flutter dan bahasa pemrograman Dart dengan Visual Studio Code sebagai code editor serta Android Studio sebagai penyedia Android SDK dan emulator.

**Versi Flutter**

```text
Flutter 3.47.7 
Dart 3.13.5 
DevTools 2.60.0
```

## 3. Hasil Pemeriksaan Environment

Pemeriksaan environment dilakukan menggunakan perintah `flutter doctor`.

![Hasil Flutter Doctor](screenshots/flutter-doctor.png)

## 4. Tampilan Aplikasi

Berikut merupakan hasil aplikasi Hello World yang berhasil dijalankan melalui Android Emulator.

![Aplikasi Hello World](screenshots/hello-world.png)

Aplikasi menampilkan logo Flutter, tulisan Hello, World!, nama, NIM, dan program studi mahasiswa.

## 5. Kendala dan Solusi

**Muncul pemberitahuan bahwa terdapat package dengan versi lebih baru saat menjalankan `flutter pub get`.**

Solusi: Pemberitahuan tersebut bukan error. Proses pengunduhan dependensi tetap berhasil karena terminal menampilkan pesan `Got dependencies!`. Oleh karena itu, package tidak perlu diperbarui selama aplikasi dapat berjalan dengan baik.

## 6. Esai: Perbandingan Native, Hybrid, dan Cross-platform

Dalam pengembangan aplikasi mobile, terdapat tiga pendekatan yang umum digunakan, yaitu Native, Hybrid, dan Cross-platform. Ketiganya memiliki cara kerja dan kebutuhan yang berbeda.

Native merupakan pendekatan yang mengembangkan aplikasi secara khusus untuk satu sistem operasi. Android biasanya menggunakan Kotlin atau Java, sedangkan iOS menggunakan Swift. Pendekatan ini cocok untuk aplikasi mobile banking yang membutuhkan performa optimal, keamanan, dan integrasi fitur perangkat secara mendalam. Namun, pengembang perlu memelihara basis kode yang berbeda untuk setiap platform.

Hybrid menggunakan teknologi web seperti HTML, CSS, dan JavaScript yang dibungkus dalam WebView. Contohnya adalah aplikasi berbasis Ionic atau Apache Cordova. Pendekatan ini cocok untuk aplikasi katalog produk sederhana yang sebagian besar menampilkan informasi dan konten web karena pengembang dapat memanfaatkan kemampuan pengembangan web.

Cross-platform memungkinkan satu basis kode digunakan untuk membangun aplikasi di beberapa platform. Contohnya adalah Flutter dan React Native. Pendekatan ini cocok untuk aplikasi pencatatan hasil panen yang ingin tersedia di Android dan iOS dengan biaya serta waktu pengembangan lebih efisien. Flutter menggunakan mesin rendering sendiri untuk menggambar antarmuka aplikasi.

Berdasarkan perbandingan tersebut, pemilihan pendekatan harus disesuaikan dengan kebutuhan aplikasi, performa, biaya, dan waktu pengembangan.

## 7. Pernyataan Penggunaan AI

Dalam pengerjaan tugas ini, saya menggunakan bantuan AI untuk memahami tahapan instalasi Flutter, mengatasi kendala teknis, mempelajari struktur kode, serta memperoleh panduan penggunaan Git dan GitHub. Saya tetap menjalankan perintah, memeriksa hasil, dan menguji aplikasi secara mandiri.

## 8. Kesimpulan

Melalui praktikum ini, saya telah mempelajari persiapan environment Dart dan Flutter, membuat proyek Flutter, serta menjalankan aplikasi Hello World menggunakan Android Emulator. Praktikum ini juga memberikan pemahaman awal mengenai pendekatan pengembangan aplikasi mobile dan penggunaan GitHub untuk menyimpan serta mengelola proyek.