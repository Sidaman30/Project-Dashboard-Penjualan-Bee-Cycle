# 🚴‍♂️ Dashboard Interaktif Penjualan Bee Cycle

Dashboard interaktif ini dibangun menggunakan **Streamlit** dan **Plotly** untuk menganalisis dan memvisualisasikan data penjualan sepeda dan aksesori dari Bee Cycle. Analisis ini berfokus pada tren waktu, demografi pelanggan (usia & gender), dan kinerja produk/wilayah.

## 🎯 Tujuan Proyek

1.  **Memuat Data:** Memproses file penjualan (`dataset_bee_cycle.xlsx - Sheet1.csv`).
2.  **Interaktivitas:** Menyediakan filter berbasis *sidebar* untuk segmentasi data (Wilayah dan Rentang Harga).
3.  **Wawasan Cepat:** Menampilkan visualisasi kunci untuk pengambilan keputusan bisnis.

---

## 🚀 Cara Menjalankan Aplikasi

Ikuti langkah-langkah berikut untuk menjalankan dashboard secara lokal di komputer Anda.

### 1. Prasyarat

Pastikan Anda telah menginstal **Python 3.x**.

### 2. Instalasi Library

Instal semua library yang dibutuhkan menggunakan `pip`:

```bash
pip install streamlit pandas plotly openpyxl
