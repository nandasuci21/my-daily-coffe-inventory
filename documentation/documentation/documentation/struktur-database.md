# Struktur Database - My Daily Coffee Inventory

## 1. Deskripsi

Struktur database My Daily Coffee Inventory dirancang untuk menyimpan dan mengelola seluruh informasi persediaan bahan baku serta perlengkapan operasional kedai kopi.

Database ini terdiri dari lima tabel utama, yaitu users, categories, items, stock_transactions, dan stock_predictions.

## 2. Rancangan Tabel Database

### 2.1 Tabel Users

Tabel users digunakan untuk menyimpan informasi akun pengguna yang memiliki akses ke sistem.

| Nama Kolom | Tipe Data | Keterangan |
|---|---|---|
| id | BIGINT | Primary Key |
| name | VARCHAR(255) | Nama pengguna |
| email | VARCHAR(255) | Email pengguna |
| password | VARCHAR(255) | Password pengguna |
| role | VARCHAR(50) | Hak akses pengguna |
| created_at | TIMESTAMP | Waktu data dibuat |
| updated_at | TIMESTAMP | Waktu data diperbarui |

### 2.2 Tabel Categories

Tabel categories digunakan untuk mengelompokkan jenis bahan baku dan perlengkapan operasional.

| Nama Kolom | Tipe Data | Keterangan |
|---|---|---|
| id | BIGINT | Primary Key |
| category_name | VARCHAR(255) | Nama kategori |
| description | TEXT | Deskripsi kategori |
| created_at | TIMESTAMP | Waktu data dibuat |
| updated_at | TIMESTAMP | Waktu data diperbarui |

Contoh kategori: bahan baku, produk susu, pemanis, dan perlengkapan.

### 2.3 Tabel Items

Tabel items digunakan untuk menyimpan informasi barang dan jumlah stok yang tersedia.

| Nama Kolom | Tipe Data | Keterangan |
|---|---|---|
| id | BIGINT | Primary Key |
| category_id | BIGINT | Foreign Key ke categories |
| item_name | VARCHAR(255) | Nama barang |
| unit | VARCHAR(50) | Satuan barang |
| current_stock | INTEGER | Jumlah stok saat ini |
| minimum_stock | INTEGER | Batas minimum stok |
| created_at | TIMESTAMP | Waktu data dibuat |
| updated_at | TIMESTAMP | Waktu data diperbarui |

Contoh barang: biji kopi, susu, gula, sirup, gelas, dan sedotan.

### 2.4 Tabel Stock Transactions

Tabel stock_transactions digunakan untuk mencatat aktivitas barang masuk dan barang keluar.

| Nama Kolom | Tipe Data | Keterangan |
|---|---|---|
| id | BIGINT | Primary Key |
| item_id | BIGINT | Foreign Key ke items |
| user_id | BIGINT | Foreign Key ke users |
| transaction_type | VARCHAR(50) | Jenis transaksi masuk atau keluar |
| quantity | INTEGER | Jumlah barang |
| transaction_date | DATE | Tanggal transaksi |
| notes | TEXT | Catatan transaksi |
| created_at | TIMESTAMP | Waktu data dibuat |
| updated_at | TIMESTAMP | Waktu data diperbarui |

### 2.5 Tabel Stock Predictions

Tabel stock_predictions digunakan untuk menyimpan hasil prediksi kebutuhan stok dari komponen Machine Learning.

| Nama Kolom | Tipe Data | Keterangan |
|---|---|---|
| id | BIGINT | Primary Key |
| item_id | BIGINT | Foreign Key ke items |
| predicted_date | DATE | Tanggal prediksi |
| predicted_quantity | INTEGER | Perkiraan kebutuhan barang |
| recommendation | TEXT | Rekomendasi pengadaan stok |
| created_at | TIMESTAMP | Waktu data dibuat |
| updated_at | TIMESTAMP | Waktu data diperbarui |

## 3. Relasi Antar Tabel

Relasi antar tabel pada database My Daily Coffee Inventory adalah:

1. Users memiliki relasi one-to-many dengan Stock Transactions.
2. Categories memiliki relasi one-to-many dengan Items.
3. Items memiliki relasi one-to-many dengan Stock Transactions.
4. Items memiliki relasi one-to-many dengan Stock Predictions.

## 4. Kesimpulan

Struktur database My Daily Coffee Inventory dibuat untuk mendukung proses pengelolaan persediaan secara terorganisir. Setiap tabel memiliki fungsi masing-masing dan saling terhubung melalui Primary Key dan Foreign Key.

Struktur ini juga menjadi dasar untuk pengembangan REST API menggunakan Laravel, pengelolaan database, aplikasi mobile, dan integrasi Machine Learning. 
