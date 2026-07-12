# Online Retail Data Cleaning & SQL Analysis

Analisis data transaksi e-commerce (UK-based online retail, Des 2010 – Des 2011) menggunakan Python (pandas) untuk data cleaning dan SQL (SQLite) untuk analisis bisnis.

**Dataset sumber:** [Online Retail Dataset – UCI Machine Learning Repository](https://www.kaggle.com/datasets/jihyeseo/online-retail-data-set-from-uci-ml-repo)

---

## 1. Ringkasan Project

Dataset awal berisi 541.909 baris transaksi mentah dengan berbagai masalah kualitas data (data cancellation tercampur dengan sales, stock adjustment, biaya non-produk, duplikat, missing values). Project ini mendokumentasikan proses cleaning end-to-end beserta *alasan bisnis* di tiap keputusan, dilanjutkan dengan analisis SQL untuk menjawab pertanyaan bisnis kunci.

**Tools:** Python (pandas), SQL (SQLite)
**Skills yang dipraktikkan:** Data cleaning, deteksi outlier & data quality issue, GROUP BY & agregasi, window function (`RANK() OVER`), `strftime` untuk analisis time-series.

---

## 2. Proses Data Cleaning

| Langkah | Baris Sebelum | Baris Dibuang/Diubah | Alasan |
|---|---|---|---|
| Pisah transaksi **cancellation** (InvoiceNo diawali "C") | 541.909 | 9.288 dipisah ke tabel `cancellations` | Bukan penjualan asli, dianalisis terpisah |
| Buang baris **stock adjustment** (UnitPrice = 0) | 532.621 | 2.515 dibuang | Bukan transaksi jualan (catatan gudang: "damages", "check", "mouldy, thrown away", dll) |
| Buang baris **bad debt write-off** (UnitPrice negatif ekstrem) | — | 2 dibuang | Catatan akuntansi ("Adjust bad debt"), bukan penjualan produk |
| Buang **duplikat penuh** | 530.106 | 5.226 dibuang | Data ter-input ganda |
| Tandai **CustomerID kosong** sebagai "Unknown" | 524.878 | 132.220 baris (24,9%) ditandai, bukan dibuang | Tetap valid untuk analisis produk, hanya tidak bisa dianalisis per-individu |
| **Normalisasi StockCode** (uppercase) | — | Menggabungkan `15056bl` → `15056BL` | Kode sama, beda huruf besar/kecil, terhitung sebagai 2 produk berbeda sebelum diperbaiki |
| Flag **kode non-produk** (biaya, ongkir, gift voucher) | — | 2.338 baris ditandai `IsProduct = False` | `POST`, `DOT`, `C2`, `M`, `BANK CHARGES`, `AMAZONFEE`, gift voucher, dll bukan barang dagangan |

**Hasil akhir:** 524.878 baris transaksi sales bersih, siap dianalisis (522.540 di antaranya produk asli).

---

## 3. Refleksi Pribadi (Temuan & Insight)

**Temuan menarik:** Produk PAPER CRAFT, LITTLE BIRDIE awalnya terlihat sebagai produk terlaris karena unit terjualnya sangat tinggi (80.995 unit). Tapi setelah dicek lebih detail, ternyata semua unit itu berasal dari hanya 1 transaksi/invoice saja. Ini penting karena kalau tim bisnis langsung percaya angka ini, mereka bisa salah ambil keputusan — misalnya menganggap produk ini populer di banyak pelanggan dan menaikkan stok besar-besaran, padahal kenyataannya cuma 1 pembeli borongan (kemungkinan reseller).

**Insight bisnis:** Karena revenue naik signifikan menjelang bulan September ke November, perusahaan bisa memanfaatkan pola musiman ini dengan menyiapkan promosi dan strategi stok lebih awal sebelum periode tersebut, supaya bisa memaksimalkan momentum kenaikan permintaan menjelang musim belanja akhir tahun.

---

## 4. Temuan Data Quality Lainnya

- **Outlier order borongan:** Produk "PAPER CRAFT, LITTLE BIRDIE" (kode `23843`) mendominasi ranking unit terjual (80.995 unit) hanya dari **1 transaksi** oleh **1 customer** (CustomerID 16446). Valid, bukan error, tapi tidak representatif sebagai pola pembelian umum — perlu dianotasi saat dilaporkan.
- **Data Desember 2011 tidak lengkap:** Dataset berakhir 9 Desember 2011, sehingga tren bulan Desember terlihat "anjlok" padahal hanya karena data belum lengkap sebulan penuh. Bulan ini di-exclude dari perbandingan tren bulanan apple-to-apple.
- **Kode produk tidak konsisten:** Ditemukan kode yang sama dengan huruf besar/kecil berbeda (`15056BL` vs `15056bl`) yang perlu dinormalisasi sebelum agregasi.
- **Campuran customer individu & wholesaler:** Beberapa top customer (misal CustomerID 16446, 12346) punya transaksi sangat sedikit namun nilai belanja sangat besar — mengindikasikan reseller/wholesaler, bukan pembeli individu biasa.

---

## 5. Insight Bisnis Utama (Detail Query)

### Produk Terlaris (berdasarkan Revenue)
| Produk | Revenue | Unit Terjual |
|---|---|---|
| REGENCY CAKESTAND 3 TIER | £174.156 | 13.851 |
| PAPER CRAFT, LITTLE BIRDIE* | £168.470 | 80.995 |
| WHITE HANGING HEART T-LIGHT HOLDER | £106.237 | 37.872 |
| PARTY BUNTING | £99.445 | 18.283 |
| JUMBO BAG RED RETROSPOT | £94.160 | 48.371 |

*\*didominasi 1 transaksi borongan, lihat catatan data quality di atas.*

### Tren Revenue Bulanan
Revenue meningkat signifikan dari September ke November 2011 (£1.03 juta → £1.45 juta), mengindikasikan pola musiman pra-Natal yang kuat. Data Desember tidak dapat dibandingkan karena tidak lengkap.

### Top Customer
Customer 14646 (Belanda) adalah top spender dengan total belanja £279.138 dari 72 transaksi — pola pembelian reguler yang sehat, berbeda dengan beberapa top customer lain yang polanya lebih mengarah ke wholesaler.

---

## 6. Rekomendasi Bisnis

1. **Verifikasi transaksi borongan besar** (seperti kasus CustomerID 16446) sebelum dimasukkan ke laporan performa produk reguler, agar tidak menyesatkan keputusan stok/marketing.
2. **Perbaiki konsistensi input StockCode** di sistem sumber (case-sensitivity) untuk mencegah data terpecah di masa depan.
3. **Manfaatkan pola musiman** (lonjakan Sep–Nov) untuk perencanaan stok dan kampanye marketing menjelang musim belanja akhir tahun.
4. **Pertimbangkan program khusus wholesaler** — pola belanja customer seperti 16446 dan 12346 berbeda signifikan dari customer individu, berpotensi untuk segmentasi/pricing khusus.

---

## 7. Struktur File

```
├── data/
│   ├── sales_cleaned.csv        # Data sales yang sudah dibersihkan
│   ├── cancellations_raw.csv    # Data cancellation (belum diproses lanjut)
│   └── online_retail.db         # Database SQLite (tabel: sales, cancellations)
├── README.md                    # Dokumen ini
```
