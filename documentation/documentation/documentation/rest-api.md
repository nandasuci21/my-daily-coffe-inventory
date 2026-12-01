# Dokumentasi REST API - My Daily Coffee Inventory

## 1. Deskripsi

REST API My Daily Coffee Inventory dirancang sebagai penghubung antara aplikasi mobile dengan server backend. API dikembangkan menggunakan Laravel dan menggunakan format JSON untuk pertukaran data.

Sistem menggunakan Laravel Sanctum untuk membantu proses autentikasi dan pengamanan akses API.

## 2. Teknologi yang Digunakan

- Laravel: Framework backend untuk membangun REST API.
- Laravel Sanctum: Autentikasi pengguna menggunakan token.
- JSON: Format pertukaran data.
- MySQL: Database untuk menyimpan data persediaan.
- Flutter: Teknologi untuk pengembangan aplikasi mobile.
- Python: Teknologi untuk pengembangan komponen Machine Learning.

## 3. Rancangan Endpoint API

Berikut merupakan rancangan endpoint yang akan dikembangkan.

| Method | Endpoint | Fungsi |
|---|---|---|
| POST | /api/register | Mendaftarkan pengguna |
| POST | /api/login | Login pengguna |
| POST | /api/logout | Logout pengguna |
| GET | /api/profile | Melihat profil pengguna |
| GET | /api/categories | Melihat daftar kategori |
| POST | /api/categories | Menambahkan kategori |
| GET | /api/items | Melihat daftar barang |
| POST | /api/items | Menambahkan barang |
| GET | /api/items/{id} | Melihat detail barang |
| PUT | /api/items/{id} | Memperbarui data barang |
| DELETE | /api/items/{id} | Menghapus data barang |
| POST | /api/stock-transactions | Mencatat transaksi stok |
| GET | /api/stock-transactions | Melihat riwayat transaksi |
| GET | /api/stock-predictions | Melihat hasil prediksi stok |

Catatan: Endpoint di atas merupakan rancangan awal dan dapat disesuaikan saat proses implementasi.

## 4. Format Request JSON

Contoh request untuk menambahkan data barang:

```json
{
    "category_id": 1,
    "item_name": "Biji Kopi Arabika",
    "unit": "kg",
    "current_stock": 20,
    "minimum_stock": 5
}
```

## 5. Format Response JSON

Contoh response ketika data barang berhasil ditambahkan:

```json
{
    "success": true,
    "message": "Data barang berhasil ditambahkan",
    "data": {
        "id": 1,
        "category_id": 1,
        "item_name": "Biji Kopi Arabika",
        "unit": "kg",
        "current_stock": 20,
        "minimum_stock": 5
    }
}
```

## 6. Autentikasi API

Sistem menggunakan Laravel Sanctum untuk mengelola autentikasi berbasis token.

Setelah pengguna berhasil login, server akan memberikan token yang digunakan untuk mengakses endpoint yang membutuhkan autentikasi.

Token dikirim melalui HTTP Header dengan format:

```http
Authorization: Bearer TOKEN_PENGGUNA
Accept: application/json
```

## 7. Integrasi dengan Aplikasi Mobile

Aplikasi mobile yang dikembangkan menggunakan Flutter akan berkomunikasi dengan backend melalui REST API.

Proses pertukaran data dilakukan menggunakan HTTP Request dan Response dalam format JSON.

## 8. Integrasi Machine Learning

Komponen Machine Learning direncanakan untuk menganalisis riwayat penggunaan barang dan menghasilkan prediksi kebutuhan stok.

Hasil prediksi nantinya dapat disimpan melalui backend dan ditampilkan pada aplikasi mobile.

## 9. Kesimpulan

REST API My Daily Coffee Inventory dirancang untuk menghubungkan aplikasi mobile, backend Laravel, database, dan komponen Machine Learning.

Dengan menggunakan REST API dan JSON, pertukaran data antarbagian sistem dapat dilakukan secara terstruktur dan memudahkan pengembangan aplikasi.
