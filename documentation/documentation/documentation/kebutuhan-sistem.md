# Kebutuhan Sistem - My Daily Coffee Inventory

## 1. Deskripsi

Dokumen kebutuhan sistem menjelaskan kebutuhan fungsional dan nonfungsional yang menjadi dasar pengembangan aplikasi My Daily Coffee Inventory.

Sistem ini bertujuan membantu pengelolaan persediaan bahan baku dan perlengkapan operasional pada kedai kopi My Daily Coffee.

## 2. Kebutuhan Fungsional

Kebutuhan fungsional merupakan fitur dan layanan yang harus disediakan oleh sistem.

| Kode | Kebutuhan Fungsional | Keterangan |
|---|---|---|
| KF-01 | Login | Sistem menyediakan fitur login untuk pengguna. |
| KF-02 | Pengelolaan Pengguna | Admin dapat mengelola data pengguna sesuai hak akses. |
| KF-03 | Pengelolaan Kategori | Admin dapat menambah, melihat, mengubah, dan menghapus kategori barang. |
| KF-04 | Pengelolaan Barang | Admin dapat mengelola data bahan baku dan perlengkapan. |
| KF-05 | Barang Masuk | Admin dapat mencatat barang yang masuk ke persediaan. |
| KF-06 | Barang Keluar | Admin dapat mencatat barang yang digunakan atau keluar dari persediaan. |
| KF-07 | Monitoring Stok | Sistem menampilkan jumlah stok barang yang tersedia. |
| KF-08 | Riwayat Stok | Sistem menyimpan dan menampilkan riwayat transaksi persediaan. |
| KF-09 | Notifikasi Stok | Sistem memberikan peringatan ketika stok mencapai batas minimum. |
| KF-10 | Laporan Persediaan | Pemilik usaha dapat melihat informasi dan laporan persediaan. |
| KF-11 | Prediksi Stok | Sistem menampilkan hasil prediksi kebutuhan stok dari Machine Learning. |

## 3. Kebutuhan Nonfungsional

Kebutuhan nonfungsional merupakan standar kualitas dan batasan teknis yang diharapkan dari sistem.

| Kode | Kebutuhan Nonfungsional | Keterangan |
|---|---|---|
| KNF-01 | Keamanan | Sistem menggunakan autentikasi dan token untuk membatasi akses API. |
| KNF-02 | Kemudahan Penggunaan | Tampilan aplikasi dibuat sederhana dan mudah dipahami. |
| KNF-03 | Kinerja | Sistem diharapkan dapat memproses permintaan data dengan baik. |
| KNF-04 | Integrasi | Backend menyediakan REST API dengan format JSON. |
| KNF-05 | Kompatibilitas | Aplikasi mobile dikembangkan menggunakan Flutter. |
| KNF-06 | Penyimpanan Data | Database menyimpan data secara terstruktur. |
| KNF-07 | Pengembangan | Sistem dirancang agar fitur baru dapat ditambahkan sesuai kebutuhan. |

## 4. Pengguna Sistem

Sistem My Daily Coffee Inventory memiliki dua jenis pengguna utama:

### 4.1 Admin

Admin memiliki akses untuk:
- Mengelola kategori dan data barang.
- Mencatat transaksi barang masuk dan keluar.
- Memantau jumlah persediaan.
- Melihat riwayat transaksi.
- Memantau notifikasi stok menipis.

### 4.2 Pemilik Usaha

Pemilik usaha memiliki akses untuk:
- Melihat daftar persediaan barang.
- Memantau kondisi stok.
- Melihat laporan persediaan.
- Melihat hasil prediksi kebutuhan stok.

## 5. Kesimpulan

Kebutuhan sistem My Daily Coffee Inventory menjadi pedoman dalam proses perancangan dan pengembangan aplikasi. Kebutuhan fungsional menjelaskan fitur utama yang harus tersedia, sedangkan kebutuhan nonfungsional menjelaskan kualitas sistem yang diharapkan.

Dokumen ini dapat digunakan sebagai acuan dalam pengembangan backend Laravel, aplikasi mobile Flutter, database MySQL, dan integrasi Machine Learning.
