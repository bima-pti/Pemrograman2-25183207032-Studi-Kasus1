Studi Kasus 1 - Abstract Class: Sistem Rental Kendaraan
Nama : Muhammad Bima Athar Rasydan
NPM : 25183207032
Kelas : PTI 3A
Cara Menjalankan
javac *.java
java Main
Screenshot Output
<img width="637" height="328" alt="Cuplikan layar 2026-12-13 171342" src="https://github.com/user-attachments/assets/475d29c0-4591-4141-8b64-0452e8618840" />



1. Mengapa class Kendaraan dibuat abstract? Apa yang terjadi jika menulis new Kendaraan(...)?

Kendaraan hanyalah konsep umum. Di dunia nyata tidak ada "kendaraan" yang berdiri sendiri, yang ada adalah mobil atau motor. Rumus biaya sewanya juga belum bisa ditentukan di level Kendaraan, karena tiap jenis punya aturan berbeda. Dengan abstract, class ini berfungsi sebagai kerangka yang memaksa semua subclass mengimplementasikan hitungBiayaSewa(), sambil tetap berbagi atribut dan method umum. Jika ditulis new Kendaraan(...), kompilator menampilkan error.

2. Apa keuntungan menyimpan Mobil dan Motor dalam satu list bertipe Kendaraan?

Semua objek bisa diproses dengan satu perulangan, tanpa memisahkan list mobil dan list motor.
Terjadi polymorphism: saat k.hitungBiayaSewa(hari) dipanggil, Java otomatis memakai versi milik Mobil atau Motor sesuai objek aslinya.
Mudah dikembangkan: jika ada jenis baru (misalnya Bus), cukup buat subclass baru dan masukkan ke list tanpa mengubah kode perulangan.
