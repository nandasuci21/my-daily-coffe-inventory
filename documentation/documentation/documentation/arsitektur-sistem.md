# Arsitektur Sistem - My Daily Coffee Inventory

## 1. Deskripsi

Arsitektur sistem menggambarkan susunan komponen teknologi yang digunakan dalam pengembangan My Daily Coffee Inventory serta hubungan komunikasi antarbagian sistem.

Sistem ini dirancang menggunakan pendekatan client-server dengan REST API sebagai penghubung antara aplikasi mobile, backend, database, dan komponen Machine Learning.

## 2. Komponen Sistem

### 2.1 Mobile Application

Aplikasi mobile dikembangkan menggunakan Flutter. Aplikasi digunakan oleh admin dan pemilik usaha untuk mengakses fitur pengelolaan dan pemantauan persediaan.

### 2.2 Backend

Backend dikembangkan menggunakan Laravel sebagai pusat pengolahan data dan logika bisnis.

Backend menyediakan REST API untuk menerima permintaan dari aplikasi mobile, memproses data, dan mengirimkan respons dalam format JSON.

### 2.3 Authentication

Laravel Sanctum digunakan untuk mengelola autentikasi berbasis token sehingga akses ke endpoint tertentu dapat dibatasi berdasarkan status login pengguna.

### 2.4 Database

Database direncanakan menggunakan MySQL untuk menyimpan data pengguna, kategori, barang, transaksi persediaan, dan hasil prediksi stok.

### 2.5 Machine Learning

Komponen Machine Learning dikembangkan menggunakan Python untuk menganalisis riwayat penggunaan barang dan memperkirakan kebutuhan stok pada periode berikutnya.

## 3. Diagram Arsitektur Sistem

```mermaid id="m7v2az"
flowchart TD
    A[Admin] --> C[Flutter Mobile Application]
    B[Pemilik Usaha] --> C

    C <-->|HTTP Request dan JSON Response| D[Laravel REST API]

    D --> E[Laravel Sanctum]
    D <--> F[(MySQL Database)]

    F --> G[Data Riwayat Penggunaan]
    G --> H[Machine Learning Python]
    H --> I[Prediksi Kebutuhan Stok]
    I --> D
    D --> C
```

## 4. Alur Komunikasi Sistem

1. Admin atau pemilik usaha membuka aplikasi mobile.
2. Aplikasi Flutter mengirimkan permintaan ke Laravel REST API.
3. Laravel memeriksa autentikasi dan hak akses pengguna.
4. Backend memproses permintaan dan berkomunikasi dengan database MySQL.
5. Database menyimpan atau menyediakan data yang dibutuhkan.
6. Komponen Machine Learning menganalisis riwayat penggunaan barang.
7. Hasil prediksi dikirimkan melalui backend.
8. Backend mengirimkan respons dalam format JSON kepada aplikasi mobile.
9. Aplikasi menampilkan informasi kepada pengguna.

## 5. Teknologi yang Digunakan

| Komponen | Teknologi |
|---|---|
| Mobile Application | Flutter |
| Backend | Laravel |
| API | REST API |
| Authentication | Laravel Sanctum |
| Data Exchange | JSON |
| Database | MySQL |
| Machine Learning | Python |

## 6. Kesimpulan

Arsitektur My Daily Coffee Inventory dirancang agar setiap komponen dapat bekerja secara terintegrasi. Flutter berfungsi sebagai aplikasi pengguna, Laravel menangani proses backend dan REST API, MySQL menyimpan data, sedangkan Python digunakan untuk mengembangkan fitur prediksi kebutuhan stok.

Arsitektur ini diharapkan dapat mendukung pengembangan sistem inventaris yang terstruktur dan mudah dikembangkan lebih lanjut.
