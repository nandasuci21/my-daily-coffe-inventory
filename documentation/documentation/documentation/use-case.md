# Use Case Diagram - My Daily Coffee Inventory

## 1. Deskripsi

Use Case Diagram menggambarkan hubungan antara aktor dengan sistem My Daily Coffee Inventory. Sistem ini dirancang untuk membantu pengelolaan persediaan bahan baku dan perlengkapan operasional pada kedai kopi My Daily Coffee.

Melalui sistem ini, admin dapat mengelola data barang, mencatat barang masuk dan keluar, serta memantau kondisi persediaan. Sementara itu, pemilik usaha dapat melihat informasi stok, laporan persediaan, dan prediksi kebutuhan bahan baku.

## 2. Aktor Sistem

### 2.1 Admin

Admin merupakan pengguna yang bertanggung jawab mengelola data dan aktivitas persediaan barang dalam sistem.

Aktivitas Admin:
- Melakukan login.
- Mengelola data barang.
- Mencatat barang masuk.
- Mencatat barang keluar.
- Melihat riwayat stok.
- Melihat notifikasi stok menipis.

### 2.2 Pemilik Usaha

Pemilik usaha merupakan pengguna yang bertanggung jawab memantau persediaan dan memperoleh informasi untuk membantu pengambilan keputusan.

Aktivitas Pemilik Usaha:
- Melakukan login.
- Melihat daftar stok barang.
- Melihat laporan persediaan.
- Melihat prediksi kebutuhan stok.

## 3. Daftar Use Case

| No. | Aktor | Use Case |
|---|---|---|
| 1 | Admin | Login |
| 2 | Admin | Mengelola Data Barang |
| 3 | Admin | Mencatat Barang Masuk |
| 4 | Admin | Mencatat Barang Keluar |
| 5 | Admin | Melihat Riwayat Stok |
| 6 | Admin | Melihat Notifikasi Stok Menipis |
| 7 | Pemilik Usaha | Login |
| 8 | Pemilik Usaha | Melihat Daftar Stok |
| 9 | Pemilik Usaha | Melihat Laporan Persediaan |
| 10 | Pemilik Usaha | Melihat Prediksi Kebutuhan Stok |

## 4. Diagram Use Case

```mermaid
flowchart LR
    Admin[Admin]
    Pemilik[Pemilik Usaha]

    subgraph Sistem["My Daily Coffee Inventory"]
        Login((Login))
        Barang((Mengelola Data Barang))
        Masuk((Mencatat Barang Masuk))
        Keluar((Mencatat Barang Keluar))
        Riwayat((Melihat Riwayat Stok))
        Notifikasi((Melihat Notifikasi Stok Menipis))
        Daftar((Melihat Daftar Stok))
        Laporan((Melihat Laporan Persediaan))
        Prediksi((Melihat Prediksi Kebutuhan Stok))
    end

    Admin --- Login
    Admin --- Barang
    Admin --- Masuk
    Admin --- Keluar
    Admin --- Riwayat
    Admin --- Notifikasi

    Pemilik --- Login
    Pemilik --- Daftar
    Pemilik --- Laporan
    Pemilik --- Prediksi
```

## 5. Penjelasan Diagram

Berdasarkan diagram di atas, terdapat dua aktor utama yang berinteraksi dengan sistem My Daily Coffee Inventory, yaitu Admin dan Pemilik Usaha.

Admin memiliki hak akses untuk mengelola data barang, mencatat transaksi barang masuk dan keluar, melihat riwayat persediaan, serta memantau notifikasi stok menipis.

Pemilik usaha memiliki akses untuk melihat daftar stok, laporan persediaan, dan prediksi kebutuhan stok. Fitur prediksi direncanakan memanfaatkan pengolahan data riwayat penggunaan barang menggunakan Machine Learning.

## 6. Kesimpulan

Use Case Diagram My Daily Coffee Inventory menggambarkan fungsi utama sistem serta hak akses masing-masing aktor. Dengan adanya sistem ini, proses pengelolaan persediaan bahan baku dan perlengkapan operasional di My Daily Coffee diharapkan menjadi lebih teratur, mudah dipantau, dan membantu pemilik usaha dalam merencanakan pembelian stok. 
