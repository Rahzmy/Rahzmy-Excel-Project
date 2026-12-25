# Analisis Penjualan Fashion 2025 dengan Microsoft Excel

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=flat-square)
![VBA](https://img.shields.io/badge/VBA-Automation-1F4E79?style=flat-square)
![Data](https://img.shields.io/badge/Data-Dummy-6c757d?style=flat-square)

**Rahmad Azmy Rizkiyansyah Dalimunthe** · [github.com/Rahzmy](https://github.com/Rahzmy)

Portofolio analisis data penjualan, mulai dari pengolahan data dengan formula, PivotTable, dashboard interaktif, hingga otomatisasi laporan dengan VBA. Disusun dalam Bootcamp Sertifikasi MS. Excel Specialist Batch 8 (KarirNex, 2–15 Juni 2026).

[Dashboard](#sales-dashboard) · [Otomatisasi](#otomatisasi-vba) · [Struktur Proyek](#struktur-proyek) · [Kompetensi](#kompetensi)

---

## Ringkasan Proyek

| Aspek | Keterangan |
|---|---|
| **Tujuan** | Memantau performa penjualan untuk mendukung pengambilan keputusan |
| **Data** | 15.000 baris transaksi penjualan fashion tahun 2025 (data dummy) |
| **Hasil** | Dashboard interaktif dan ringkasan eksekutif otomatis |
| **Tools** | Excel: Formula, PivotTable, PivotChart, Slicer, Timeline, VBA |

## Sales Dashboard

![Demo dashboard](assets/dashboard.gif)

| Net Sales | Quantity | Rata-rata Rating | Shipping Fee |
|:---:|:---:|:---:|:---:|
| **Rp6,98 miliar** | **26.453** | **2,97** | **Rp358 juta** |

*Angka mencakup seluruh status order.*

**Pertanyaan bisnis yang dijawab:** tren penjualan bulanan, kota dan produk dengan penjualan tertinggi, kontribusi tiap platform, serta komposisi status order.

### Temuan Utama

| Area | Temuan |
|---|---|
| Platform | Toko Fashion App memimpin dengan sekitar Rp2,46 miliar |
| Kota | Jakarta tertinggi dengan Rp338,9 juta |
| Produk | Gamis memiliki net sales tertinggi |
| Tren | Puncak penjualan pada Oktober, disusul Juni |
| Retur | Sekitar 13,9% quantity berstatus Returned, serupa pada COD dan non-COD |

### Rekomendasi

1. Telusuri penyebab retur per produk, ukuran, dan material, karena tingkat retur tidak hanya berkaitan dengan COD.
2. Evaluasi kualitas produk dan layanan untuk menaikkan rating pelanggan.
3. Pelajari faktor pendorong penjualan di Toko Fashion App untuk diterapkan pada platform lain.

## Otomatisasi VBA

![Demo VBA](assets/vba.gif)

| Macro | Fungsi |
|---|---|
| `GenerateSummary` | Membuat ringkasan eksekutif sesuai bulan pilihan dan memberi warna berdasarkan performa |
| Text to Columns | Memisahkan data berpemisah `;` dan menambahkan kolom Bulan |

[Lihat kode VBA](Project%201%20%3A%20KarirNext%20Assignment/VBA%20Code)

## Struktur Proyek

| Tahap | Fokus | File |
|:---:|---|---|
| 1 | Analisis dasar: AVERAGEIFS, SUMIFS, UNIQUE, PivotTable | [Day 1](Project%201%20%3A%20KarirNext%20Assignment/Latihan_Day1.xlsx) |
| 2 | Logika dan segmentasi harga: IF, IFS, AND, OR | [Day 2](Project%201%20%3A%20KarirNext%20Assignment/Latihan_Day2.xlsx) |
| 3 | VLOOKUP, HLOOKUP, Data Validation, COUNTIFS | [Day 3](Project%201%20%3A%20KarirNext%20Assignment/Latihan_Day3.xlsx) |
| 4 | PivotTable, PivotChart, Slicer, INDEX MATCH | [Day 4](Project%201%20%3A%20KarirNext%20Assignment/Latihan_Day4.xlsx) |
| 5 | Dashboard interaktif | [Day 5](Project%201%20%3A%20KarirNext%20Assignment/Latihan_Day5_Pivot___Dashboard.xlsx) |
| 6 | Otomatisasi laporan dengan VBA | [Day 6](Project%201%20%3A%20KarirNext%20Assignment/Latihan_Day6_Case_Study_VBA.xlsm) |

**Dataset:** [DummyDataExcel_Fashion_2025.xlsx](Project%201%20%3A%20KarirNext%20Assignment/DummyDataExcel_Fashion_2025.xlsx)

## Kompetensi

| Bidang | Kemampuan |
|---|---|
| Pengolahan data | Text to Columns, Data Validation, fungsi teks dan tanggal |
| Formula | SUMIFS, COUNTIFS, AVERAGEIFS, IFS, VLOOKUP, INDEX MATCH |
| Analisis | PivotTable, segmentasi, analisis tren |
| Visualisasi | PivotChart, Slicer, Timeline, dashboard |
| Otomatisasi | Record Macro, VBA |

## Cara Menggunakan

1. Unduh file yang ingin dilihat.
2. Buka dengan Microsoft Excel versi desktop (Microsoft 365 disarankan).
3. Untuk file `.xlsm`, periksa kodenya, lalu aktifkan macro.
