# Keva: Data Saver (SharedPreferences & File Handling)

Proyek ini adalah bagian dari **Modul Praktikum #5 Mobile Programming 20251** yang berfokus pada teknik penyimpanan data sederhana di Android menggunakan **Jetpack Compose**. Aplikasi ini mendemonstrasikan cara kerja penyimpanan berbasis kunci-nilai (Key-Value) dan sistem file internal.

## 🛠️ Fitur Utama
* **Persistent Theme**: Implementasi tema Material3 yang mendukung mode Terang dan Gelap.
* **Preferences Storage**: Menggunakan `SharedPreferences` untuk menyimpan data sederhana seperti preferensi pengguna atau status aplikasi.
* **Internal File Management**: Fitur untuk membuat, menyimpan, dan membaca file teks secara langsung di penyimpanan internal (sandbox) aplikasi.
* **Custom UI System**: Penggunaan sistem tipografi (`KevaTypography`) dan bentuk (`KevaShapes`) yang konsisten di seluruh aplikasi.

## 📂 Struktur Folder Tema (/ui/theme)
Aplikasi ini memiliki sistem desain yang terpusat di folder tema:
* **`Colors.kt`**: Definisi warna brand (KevaBlue, KevaTeal, KevaGreen) serta skema `LightColors` dan `DarkColors`.
* **`Typography.kt`**: Konfigurasi gaya teks mulai dari `titleLarge` hingga `labelSmall`.
* **`Shapes.kt`**: Definisi tingkat kebulatan sudut komponen (RoundedCornerShape).
* **`Theme.kt`**: Logika utama pengalihan tema otomatis berdasarkan sistem perangkat.

## 🚀 Cara Menjalankan Proyek
1.  **Clone atau Salin Kode**: Pastikan package name sesuai dengan `id.antasari.p5datasave_nimanda`.
2.  **Konfigurasi Gradie**: Gunakan Library Material3 terbaru di `build.gradle.kts`.
3.  **Implementasi MainActivity**: Pastikan `MainActivity` dibungkus dengan `KevaTheme { ... }` agar gaya visual diterapkan dengan benar.
4.  **Run**: Jalankan di Emulator atau Perangkat Fisik dengan minimal API Level 24+ (disarankan).

## 📝 Catatan Praktikum
Modul ini menekankan pentingnya pemisahan antara logika UI dan logika penyimpanan data (Data Persistence) untuk menjaga kode tetap bersih dan mudah dikelola.
