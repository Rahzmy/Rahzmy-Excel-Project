# Sales Performance Dashboard (Excel)

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=flat-square)
![Power Query](https://img.shields.io/badge/Power_Query-1F4E79?style=flat-square)
![Data](https://img.shields.io/badge/Data-Dummy-6c757d?style=flat-square)

Proyek analisis penjualan dari data mentah hingga dashboard interaktif: pembersihan data, penggabungan tabel, analisis dengan PivotTable, dan visualisasi.

![Dashboard](Dashboard.gif)

---

## Ringkasan Proyek

| Aspek | Keterangan |
|---|---|
| **Tujuan** | Memantau performa penjualan, produk, pelanggan, dan status order |
| **Periode data** | Januari 2024 – Juni 2026 |
| **Data** | 49.965 baris order bersih (data dummy) |
| **Tools** | Excel: Power Query, PivotTable, PivotChart, Slicer |

## Angka Utama

| Total Order | Quantity | Order Value | Order Completed |
|:---:|:---:|:---:|:---:|
| **49.965** | **93.918** | **3.495.254** | **92,0%** |

*Mencakup seluruh status. Order Value adalah nilai setelah diskon.*

## Temuan Utama

- **Produk:** Notebook (10.425), Phone Case (9.598), dan USB-C Cable (9.062) memiliki quantity tertinggi.
- **Status order:** 4,9% order dibatalkan dan 3,1% dikembalikan.
- **Order Completed:** menyumbang 3.209.928 atau sekitar 91,8% dari total Order Value.
- **Pola harian:** Minggu paling ramai dengan 7.750 order.

## Alur Data

`orders` + `customers` + `products` → `masterdata` → `pivot` → `dashboard`

## Kualitas Data

| Masalah | Jumlah | Penanganan |
|---|---:|---|
| Baris order duplikat | 120 | Tidak dimasukkan ke `masterdata` |
| Tanggal order kosong | 35 | Baris dihapus |
| Metode pembayaran kosong | 450 | Diisi `Unknown` |
| Pelanggan tanpa usia | 180 | Kelompok usia `Unknown` |
| Quantity kosong atau nol | 86 | Ditandai untuk diperiksa |

Rincian lengkap ada di sheet `cleanlog`.

## Struktur Workbook

| Sheet | Isi |
|---|---|
| `payments` | Data dan status pembayaran (belum digabung ke `masterdata`) |
| `customers` | Profil dan segmen pelanggan |
| `products` | Daftar 20 produk, kategori, dan harga |
| `orders` | Data transaksi mentah |
| `cleanlog` | Dokumentasi pembersihan data |
| `masterdata` | Data bersih gabungan order, pelanggan, dan produk |
| `pivot` | PivotTable sumber grafik |
| `dashboard` | Grafik dan slicer bulan, tahun, metode pembayaran, serta status |

## Cara Menggunakan

Unduh [file Excel](Dummy_Project_Dashboard_perbaikan.xlsx), lalu buka dengan Microsoft Excel versi desktop dan gunakan slicer pada sheet `dashboard`.
