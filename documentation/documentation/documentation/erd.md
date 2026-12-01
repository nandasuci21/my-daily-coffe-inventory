# Entity Relationship Diagram (ERD) - My Daily Coffee Inventory

## 1. Deskripsi

Entity Relationship Diagram (ERD) merupakan diagram yang menggambarkan hubungan antarentitas dalam database My Daily Coffee Inventory.

Database ini dirancang untuk menyimpan informasi pengguna, data bahan baku, kategori barang, transaksi barang masuk dan keluar, serta hasil prediksi kebutuhan stok.

## 2. Entitas Database

Sistem My Daily Coffee Inventory memiliki lima entitas utama:

### 2.1 Users

Tabel users digunakan untuk menyimpan informasi akun pengguna yang dapat mengakses sistem.

Atribut:
- id (Primary Key)
- name
- email
- password
- role
- created_at
- updated_at

### 2.2 Categories

Tabel categories digunakan untuk mengelompokkan bahan baku dan perlengkapan operasional kedai kopi.

Atribut:
- id (Primary Key)
- category_name
- description
- created_at
- updated_at

### 2.3 Items

Tabel items digunakan untuk menyimpan informasi barang atau bahan baku yang tersedia.

Atribut:
- id (Primary Key)
- category_id (Foreign Key)
- item_name
- unit
- current_stock
- minimum_stock
- created_at
- updated_at

### 2.4 Stock Transactions

Tabel stock_transactions digunakan untuk mencatat aktivitas barang masuk dan barang keluar.

Atribut:
- id (Primary Key)
- item_id (Foreign Key)
- user_id (Foreign Key)
- transaction_type
- quantity
- transaction_date
- notes
- created_at
- updated_at

### 2.5 Stock Predictions

Tabel stock_predictions digunakan untuk menyimpan hasil prediksi kebutuhan stok yang dihasilkan melalui proses Machine Learning.

Atribut:
- id (Primary Key)
- item_id (Foreign Key)
- predicted_date
- predicted_quantity
- recommendation
- created_at
- updated_at

## 3. Diagram ERD

```mermaid
erDiagram
    USERS ||--o{ STOCK_TRANSACTIONS : mencatat
    CATEGORIES ||--o{ ITEMS : memiliki
    ITEMS ||--o{ STOCK_TRANSACTIONS : memiliki
    ITEMS ||--o{ STOCK_PREDICTIONS : diprediksi

    USERS {
        bigint id PK
        string name
        string email
        string password
        string role
        timestamp created_at
        timestamp updated_at
    }

    CATEGORIES {
        bigint id PK
        string category_name
        text description
        timestamp created_at
        timestamp updated_at
    }

    ITEMS {
        bigint id PK
        bigint category_id FK
        string item_name
        string unit
        integer current_stock
        integer minimum_stock
        timestamp created_at
        timestamp updated_at
    }

    STOCK_TRANSACTIONS {
        bigint id PK
        bigint item_id FK
        bigint user_id FK
        string transaction_type
        integer quantity
        date transaction_date
        text notes
        timestamp created_at
        timestamp updated_at
    }

    STOCK_PREDICTIONS {
        bigint id PK
        bigint item_id FK
        date predicted_date
        integer predicted_quantity
        text recommendation
        timestamp created_at
        timestamp updated_at
    }
```

## 4. Relasi Antarentitas

Hubungan antarentitas dalam database My Daily Coffee Inventory adalah sebagai berikut:

1. Users dengan Stock Transactions: Satu pengguna dapat mencatat banyak transaksi barang.
2. Categories dengan Items: Satu kategori dapat memiliki banyak barang.
3. Items dengan Stock Transactions: Satu barang dapat memiliki banyak catatan transaksi barang masuk maupun keluar.
4. Items dengan Stock Predictions: Satu barang dapat memiliki banyak hasil prediksi kebutuhan stok.

## 5. Kesimpulan

ERD My Daily Coffee Inventory dirancang untuk mendukung pengelolaan persediaan bahan baku dan perlengkapan operasional kedai kopi.

Dengan struktur database tersebut, sistem dapat menyimpan data barang, mengelola transaksi stok, memantau persediaan, serta mendukung integrasi Machine Learning untuk memprediksi kebutuhan stok pada periode berikutnya.
