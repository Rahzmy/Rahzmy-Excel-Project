# Sales Dashboard (Excel)

Proyek analisis penjualan dengan data dummy: dari data mentah, pembersihan data, PivotTable, sampai dashboard interaktif.

![Dashboard](dashboard.png)

## Alur Data
`orders` + `customers` + `products` → `masterdata` → `pivot` → `dashboard`

## Penjelasan Setiap Sheet

### 1. payments (50.000 baris)
Data pembayaran per order.
Kolom: `PaymentID`, `OrderID`, `PaymentDate`, `PaymentStatus` (misalnya Paid, Failed, Refunded). Status pembayaran tidak ikut digabung ke `masterdata`.

### 2. customers (10.000 baris)
Data pelanggan.
Kolom: `CustomerID`, `Age`, `City`, `SignupDate`, `CustomerSegment` (New, Regular, VIP).

### 3. products (20 baris)
Daftar produk.
Kolom: `ProductID`, `ProductName`, `Category`, `UnitPrice`.

### 4. orders (50.120 baris)
Data transaksi mentah, masih mengandung duplikat dan nilai kosong.
Kolom: `OrderID`, `CustomerID`, `OrderDate`, `ProductID`, `Quantity`, `Discount`, `PaymentMethod`, `Status`.

### 5. cleanlog
Catatan pembersihan data: masalah, jumlah data, tindakan, dan rumus yang dipakai. Contohnya:
- 120 baris order duplikat tidak dimasukkan ke `masterdata`.
- 35 order tanpa tanggal dihapus.
- 450 metode pembayaran kosong diisi `Unknown`.
- Ejaan nama kota diseragamkan.

### 6. masterdata (49.965 baris)
Data bersih gabungan order, pelanggan, dan produk. Kolom tambahannya antara lain `OrderDay`, `OrderMonth`, `OrderYear`, `AgeGroup`, `Sales` (sebelum diskon), dan `OrderValue` (setelah diskon).

### 7. pivot
PivotTable sebagai sumber grafik: ringkasan per produk, bulan, hari, status order, kelompok usia, segmen pelanggan, metode pembayaran, dan kategori.

### 8. dashboard
Ringkasan visual:
- Total penjualan per bulan-tahun
- Top 5 produk berdasarkan jumlah terjual
- Distribusi status order
- Top 10 pelanggan berdasarkan belanja
- Transaksi bulanan
- Tabel order dan penjualan per hari

Slicer: `OrderMonth`, `OrderYear`, `PaymentMethod`, `Status`.

## Insight
Akhir pekan paling ramai: Minggu memiliki 7.750 order dengan penjualan 606.485 (sebelum diskon, semua status order).

## Tools
Microsoft Excel (Power Query, PivotTable, PivotChart, Slicer)

## Cara Melihat
Unduh [file Excel](Dummy_Project_Dashboard_perbaikan.xlsx), lalu buka dengan Microsoft Excel.
