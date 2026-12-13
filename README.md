# Sales Data Analysis

Analisis data penjualan model diecast (cars, motorcycles, planes, dll.) menggunakan **Python (pandas, matplotlib)** dan **Power BI**. Ini project analisis data pertamaku.

## Dataset
Sample Sales Data (Kaggle), 2.824 baris transaksi, periode 2003 sampai Mei 2005.
Kolom utama: ORDERNUMBER, QUANTITYORDERED, PRICEEACH, ORDERDATE, STATUS, PRODUCTLINE, CUSTOMERNAME, CITY, DEALSIZE.

## Tujuan
- Mengetahui lini produk dengan penjualan tertinggi
- Melihat tren penjualan dari waktu ke waktu
- Melihat kontribusi tiap ukuran deal (small, medium, large)
- Menganalisis status order dan performa customer

## Temuan Utama
- Total penjualan: **±$8 juta** (USD, periode 2003 sampai Mei 2005)
- Lini produk terbesar: **Classic Cars**
- Total order: **307**, dengan shipped rate sekitar **93%**
- Jumlah customer: **92**

## Dashboard Power BI
![Sales Overview](images/Sales-Dashboard-1_page-0002.jpg)
![Product Performance](images/Sales-Dashboard-1_page-0001.jpg)
![Order and Status Analysis](images/Sales-Dashboard-1_page-0003.jpg)
![Customer and Regional Insights](images/Sales-Dashboard-1_page-0004.jpg)

## Struktur Repo
- `data/` : dataset mentah
- `sales.ipynb` : analisis dan visualisasi dengan pandas
- `images/` : screenshot dan PDF dashboard Power BI

## Cara Menjalankan
1. Install library: `pip install pandas matplotlib jupyter`
2. Buka `sales.ipynb` dengan Jupyter dan jalankan semua sel

## Yang Ingin Kupelajari Selanjutnya
- Merapikan layout dashboard
- Menambah analisis per kota dan per customer di notebook
