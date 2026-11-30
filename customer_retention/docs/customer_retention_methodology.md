# Customer Retention — Methodology, Actual Findings & Data Dictionary

## 1. Objective and workflow

**Objective:** mengukur pembelian ulang, retensi cohort, jeda pembelian, dan faktor yang berkaitan.
**Rationale:** order items bukan pembelian unik; perbedaan follow-up dapat menyesatkan perbandingan.
**Process:** notebook 01 memahami/validasi tujuh tabel; 02 cleaning/revalidasi/transformation; 03 EDA/diagnosis/rekomendasi.
**Code:** lihat notebook 01–03; semua telah dijalankan dengan kernel terpisah dari awal hingga akhir sebelum reorganisasi folder.
**Actual Findings:** semua angka di dokumen ini berasal dari laporan JSON yang dihasilkan notebook.
**Conclusion:** empat pertanyaan dapat dijawab secara deskriptif, dengan batasan snapshot dan censoring.
**Power BI:** file yang diberikan pengguna tersedia di [CustomerRetention_2Pages.pbix](../dashboard/CustomerRetention_2Pages.pbix). Panduan tetap tersedia untuk memahami atau membangun ulang dashboard.

Sales Performance 01–03 dan output sebelumnya dipertahankan. Semua CSV mentah tetap pada `../../../dataset/`.
Hasil retensi berada di `../outputs/`; grafik di `../images/`.

## 2. Data Understanding

| Table | Rows | Columns |
| --- | --- | --- |
| distribution_centers | 10 | 4 |
| inventory_items | 490705 | 12 |
| order_items | 181759 | 11 |
| orders | 125226 | 9 |
| products | 29120 | 9 |
| users | 100000 | 15 |
| events | 2431963 | 13 |

Grain: distribution_centers = pusat distribusi; inventory_items = unit inventori; order_items = item pesanan;
orders = pesanan; products = produk; users = akun; events = event aktivitas.
PK adalah `orders.order_id`, serta `id` pada enam tabel lain. Semua PK terverifikasi unik.
Relasi FK yang diminta diperiksa aktual, termasuk item→inventory dan product→distribution center.
Relasi order_items.inventory_item_id→inventory_items.id diverifikasi sebagai FK; tidak diasumsikan sebagai key pelanggan.

Tabel analisis terpilih: **orders**, **order_items**, **products**, **users**.
Inventory/distribution diperiksa tetapi tidak diperlukan untuk Q1–Q4. Events diperiksa seluruhnya secara chunked,
tetapi tidak dijadikan faktor karena anonim, tidak punya order_id, dan memerlukan desain atribusi/window terpisah.
Ada 2,431,963 event, termasuk 1,125,671 user anonim.
`event_type=purchase` bukan pengganti COUNT DISTINCT order_id.

Order coverage UTC: **2019-01-06 05:30:00+00:00 — 2024-01-17 19:46:14.316147+00:00**.
Q2/Q4 memakai cutoff **2023-12-31 23:59:59.999999+00:00** (akhir bulan penuh terakhir sebelum bulan batas akhir).
Q1/Q3 menggunakan seluruh order Complete pada snapshot. Batas ini tidak membuktikan kelengkapan ekstraksi.


### Rentang waktu inventory_items

| column | min | max |
| --- | --- | --- |
| created_at | 2018-11-08 04:14:18+00:00 | 2024-01-21 03:29:15.939041+00:00 |
| sold_at | 2019-01-06 02:25:41+00:00 | 2024-01-21 18:02:23.533893+00:00 |

### Rentang waktu order_items

| column | min | max |
| --- | --- | --- |
| created_at | 2019-01-06 02:25:41+00:00 | 2024-01-21 18:02:23.533893+00:00 |
| shipped_at | 2019-01-09 04:36:00+00:00 | 2024-01-20 17:57:00+00:00 |
| delivered_at | 2019-01-18 04:47:00+00:00 | 2024-01-24 22:14:42.220676+00:00 |
| returned_at | 2019-01-21 03:46:00+00:00 | 2024-01-27 05:16:19.046968+00:00 |

### Rentang waktu orders

| column | min | max |
| --- | --- | --- |
| created_at | 2019-01-06 05:30:00+00:00 | 2024-01-17 19:46:14.316147+00:00 |
| returned_at | 2019-01-21 03:46:00+00:00 | 2024-01-27 05:16:19.046968+00:00 |
| shipped_at | 2019-01-09 04:36:00+00:00 | 2024-01-20 17:57:00+00:00 |
| delivered_at | 2019-01-18 04:47:00+00:00 | 2024-01-24 22:14:42.220676+00:00 |

### Rentang waktu users

| column | min | max |
| --- | --- | --- |
| created_at | 2019-01-02 00:06:00+00:00 | 2024-01-16 19:46:14.316147+00:00 |

### Rentang waktu events

| column | min | max |
| --- | --- | --- |
| created_at | 2019-01-02 00:05:00+00:00 | 2024-01-21 18:02:23.533893+00:00 |

## 3. Business Questions & Metrics

| Q | Tujuan / alasan | Rumus | Tabel/kolom dan aturan |
|---|---|---|---|
| Q1 | Mengukur proporsi pembeli yang kembali | Customers dengan ≥2 order unik / customers dengan ≥1 order unik ×100 | orders.user_id, order_id, status; Complete; akun belum membeli tidak dihitung |
| Q2 | Membandingkan aktivitas pada umur cohort sama | Pelanggan aktif pada bulan n / pelanggan awal cohort ×100 | orders.user_id, created_at, status; Complete; bulan pertama tercatat; denominator tetap |
| Q3 | Memahami jeda pembelian kedua | Sum(second−first dalam hari) / repeat customers; median pendukung | orders.created_at; urutan timestamp lalu order_id; Complete; hanya pelanggan repeat |
| Q4 | Membandingkan hubungan faktor dengan follow-up setara | Repeat dalam 90 hari / eligible customers ×100 per kelompok | Karakteristik order pertama dari orders, order_items.sale_price, products.category, users.traffic_source |

Satu purchase = order_id unik, bukan item. Complete adalah proxy transaksi berhasil karena status dan delivery timestamp konsisten;
tidak mencakup Shipped/Processing yang belum final, Cancelled, atau Returned.
Cohort bulan 0 = 100%; pelanggan boleh kembali setelah melewatkan satu bulan.
Periode sudah teramati tanpa aktivitas = 0%; periode belum teramati = blank.
First/second adalah pembelian Complete pertama/kedua yang **tercatat**, bukan pasti sepanjang hidup pelanggan.


## 4. Validation and Cleaning

**Objective:** memastikan input mendukung grain order/customer dan urutan waktu yang diperlukan.
**Rationale:** ketidaksesuaian ID, FK, status atau harga dapat menghasilkan double counting atau segmentasi salah.
**Process / Code:** notebook 01 memiliki **127 checks**; notebook 02 memvalidasi ulang setelah bekerja pada salinan.
**Actual Findings:** 0 blocking/review issue counts. Peringatan yang tetap disimpan:

| check | count | reason |
| --- | --- | --- |
| order_items.shipped_at_before_created_at | 35872 | Timestamp item tidak dipakai sebagai waktu pembelian. |
| events.anonymous_user | 1125671 | Aktivitas anonim; tidak diimputasi. |
| events.decimal_form_integer_user_id | 1306292 | Format .0 valid setelah verifikasi integer; events tidak dipakai sebagai faktor. |

Missing values yang ditemukan (bukan semuanya error):

| table | column | missing |
| --- | --- | --- |
| inventory_items | sold_at | 308946 |
| inventory_items | product_name | 29 |
| inventory_items | product_brand | 401 |
| order_items | shipped_at | 63478 |
| order_items | delivered_at | 117918 |
| order_items | returned_at | 163527 |
| orders | returned_at | 112696 |
| orders | shipped_at | 43765 |
| orders | delivered_at | 81342 |
| products | name | 2 |
| products | brand | 24 |
| events | user_id | 1125671 |

Delivered_at kosong pada Processing/Cancelled sesuai status, tidak diimputasi. Nama/brand kosong tidak diperlukan untuk metrik.
Anomali item.created_at tidak diperbaiki dengan tebakan; pembelian memakai orders.created_at.
Format events.user_id berakhiran `.0` diverifikasi numerik sebelum FK; tidak dibandingkan sebagai string dengan ID users.
Seluruh known event user_id cocok dengan users setelah pemeriksaan format integer; user anonim tetap kosong.

Cleaning log:

| table | column | method | changed | reason |
| --- | --- | --- | --- | --- |
| orders | status | strip edge whitespace if found | 0 | Spasi label tidak mengubah arti status/kategori. |
| order_items | status | strip edge whitespace if found | 0 | Spasi label tidak mengubah arti status/kategori. |
| products | category | strip edge whitespace if found | 0 | Spasi label tidak mengubah arti status/kategori. |

**Conclusion:** tidak ada penghapusan baris, imputasi identitas/harga, atau koreksi timestamp tanpa bukti.
**Next Steps:** konversi tipe/format dan pembuatan fitur merupakan transformation, bukan klaim perbaikan sumber.


## 5. Transformation

**Objective:** menyiapkan order fact dan customer features dengan grain eksplisit.
**Rationale:** item harus diagregasi sebelum customer counting; faktor harus berdasarkan transaksi pertama.
**Process / Code:** notebook 02:

1. Konversi ID menjadi integer; parse timestamp UTC; urutkan timestamp asli lalu order_id untuk tie.
2. Normalisasi harga ke enam desimal (Decimal, ROUND_HALF_UP), simpan jumlah eksak dalam integer microunits.
3. Join item→product dengan many-to-one; agregasi item menjadi satu order, lalu join order satu-ke-satu.
4. Filter Complete untuk seluruh pertanyaan utama; sumber dan laporan tetap menyimpan distribusi semua status.
5. Bentuk first/second purchase, cohort/month, purchase number, total_orders, repeat flag, interval hari, first value/category.
6. First category = kategori tunggal, atau `Mixed categories` bila order multikategori; customer tidak digandakan.
7. Tambahkan profil traffic, gender/country; age tidak dianggap informasi historis saat pembelian.
8. Tentukan eligible90 dari first_purchase_at +90 hari ≤ cutoff, dan repeat90 dari second_purchase_at dalam 90 hari.
9. Delivery = created→delivered. Landmark penerimaan pertama; keluarkan repeat sebelum/pada landmark, lalu follow-up 90 hari.
10. Potong timestamp **ekspor** sampai detik; hitung durasi dan urutan dari timestamp asli. Raw CSV tidak berubah.

**Actual Findings:** 27,703 customer rows, 31,354 order rows.
97,687 representasi harga item berubah oleh pembulatan enam desimal;
delta total seluruh item = 0.0133498100854906 unit uang sumber. Ini bukan penghapusan/rekayasa nilai transaksi.
Batas kuartil first-value (hanya customer eligible90) = [None, 29.879999, 55.0, 109.984999, None] (`None` = batas tak terhingga).
91 pelanggan memiliki order kedua dengan timestamp sama; dipertahankan sebagai order berbeda.
170 pelanggan repeat sebelum/pada first delivery, sehingga tidak masuk risk set delivery.
897 order Complete memiliki delivery setelah max order created_at;
max created_at bukan waktu ekstraksi/penyelesaian yang dapat diverifikasi.

**Conclusion:** nilai first order berasal dari harga item aktual, customer tidak tergandakan akibat join.
**Next Steps:** notebook 03 membaca hasil ini, bukan melakukan cleaning ulang.

## 6. Q1 — Repeat Purchase Rate

**Objective / Rationale:** mengukur pembelian ulang dari pembeli, bukan seluruh akun terdaftar.
**Process / Code:** `is_repeat = total_orders >= 2` pada satu baris per customer; numerator/denominator dijumlahkan.
**Actual Findings:** **3,309/27,703 = 11.94%**.
One-time customers = 24,394; Complete orders = 31,354.

| total_orders | customers |
| --- | --- |
| 1 | 24394 |
| 2 | 2978 |
| 3 | 320 |
| 4 | 11 |

Status sensitivity (baris kedua bukan definisi utama):

| definition | customers | repeat_customers | rpr_pct |
| --- | --- | --- | --- |
| Complete | 27703 | 3309 | 11.945 |
| Complete + Shipped (sensitivity only) | 52911 | 12760 | 24.116 |

Horizon sensitivity (setiap horizon memiliki populasi eligible sendiri, jadi bukan kurva survival populasi tetap):

| horizon_days | eligible_customers | repeat_customers | rpr_pct |
| --- | --- | --- | --- |
| 30 | 24116 | 300 | 1.244 |
| 60 | 22681 | 488 | 2.152 |
| 90 | 21423 | 626 | 2.922 |
| 180 | 18229 | 888 | 4.871 |

**Conclusion:** one-time belum berarti churn; RPR snapshot mencampur follow-up yang berbeda.
**Next Steps:** gunakan cohort dan 90-day eligible rate untuk perbandingan faktor.

## 7. Q2 — Monthly Cohort Retention

**Objective / Rationale:** bandingkan aktivitas pembelian pada umur cohort yang sama.
**Process / Code:** satu customer-month; denominator ukuran awal; index selisih bulan kalender. Blank dipisahkan dari 0%.
**Actual Findings:** 60 cohort bulanan sampai Desember 2023; month 0 =100%.
Month-1 pooled **313/24,075 = 1.300%**.
Penurunan dari month 0 ke month 1 = 98.700 percentage points; ini perubahan dari baseline konstruksi cohort, bukan estimasi churn.
Month-1 tertinggi pada cohort nonparsial n≥100: 2023-11 (4.017%, n=1,444).
Terendah: 2019-12 (0.000%, n=105).

| cohort_index | active_customers | eligible_customers | eligible_cohorts | retention_pct |
| --- | --- | --- | --- | --- |
| 0 | 25,812.000 | 25812 | 60 | 100.000 |
| 1 | 313.000 | 24075 | 59 | 1.300 |
| 2 | 247.000 | 22631 | 58 | 1.091 |
| 3 | 214.000 | 21366 | 57 | 1.002 |
| 4 | 194.000 | 20198 | 56 | 0.960 |
| 5 | 190.000 | 19145 | 55 | 0.992 |
| 6 | 157.000 | 18080 | 54 | 0.868 |
| 7 | 126.000 | 17135 | 53 | 0.735 |
| 8 | 123.000 | 16215 | 52 | 0.759 |
| 9 | 119.000 | 15419 | 51 | 0.772 |
| 10 | 124.000 | 14625 | 50 | 0.848 |
| 11 | 104.000 | 13910 | 49 | 0.748 |
| 12 | 95.000 | 13165 | 48 | 0.722 |

Setelah baseline, penurunan terbesar pada perbandingan cohort yang sama di dua umur (minimal 1.000 customer dan 5 cohort)
adalah bulan 39 → 40:
0.693% → 0.266%
(-0.426 percentage points).

**Conclusion:** cohort aktif dapat naik kembali; garis pooled menggunakan bobot denominator dan komposisinya berubah antar-age.
Perbandingan terbesar month0→month1 bersifat mekanis karena month0 berisi semua pembeli pertama; tidak cukup untuk diagnosis penyebab.
**Next Steps:** lihat interval dan faktor; pertahankan blank masa depan dan label cohort awal parsial.

## 8. Q3 — Time to second purchase

**Objective / Rationale:** memahami timing di antara pelanggan yang benar-benar sudah repeat.
**Process / Code:** second−first, `total_seconds()/86400`, mean/median; retain valid zero/extreme values.
**Actual Findings:** mean **286.94 hari**, median **189.00 hari**,
n=3,309; 129 interval di atas upper IQR fence tidak dibuang.
Bin dengan lebar 30 hari paling sering: [0, 30) hari,
524 customer. Tabel band di bawah memiliki lebar berbeda dan bukan dasar penentuan modal bin.

| days_band | customers | share_pct |
| --- | --- | --- |
| 0-30 | 528 | 15.956 |
| >30-60 | 297 | 8.976 |
| >60-90 | 240 | 7.253 |
| >90-180 | 547 | 16.531 |
| >180-365 | 716 | 21.638 |
| >365-730 | 671 | 20.278 |
| >730 | 310 | 9.368 |

**Conclusion:** median lebih rendah dari mean; jeda panjang menarik mean ke atas. Ini conditional-on-repeat,
bukan estimasi waktu pembelian kedua seluruh pelanggan; one-time dicensor dan tidak diberi waktu nol.
**Next Steps:** uji timing reminder dengan kontrol; jangan menetapkan semua customer pada satu jadwal mean.

## 9. Q4 — Retention Factors

**Objective / Rationale:** membandingkan hubungan pada horizon sebanding, tanpa klaim sebab-akibat.
**Process / Code:** first category/value/traffic memakai eligible90; delivery memakai 90 hari setelah first delivery pada risk set belum repeat.
Interval Wilson 95% menunjukkan ketidakpastian proporsi, bukan bukti kausal atau koreksi multiple testing.
**Actual Findings:** baseline **626/21,423 = 2.922%**.
Delivery risk set n=21,266, repeat setelah landmark=621.


### traffic_source

| traffic_source | customers | repeat_customers | rpr_pct | ci_low_pct | ci_high_pct |
| --- | --- | --- | --- | --- | --- |
| Display | 854 | 28 | 3.279 | 2.278 | 4.698 |
| Email | 1020 | 28 | 2.745 | 1.906 | 3.939 |
| Facebook | 1260 | 35 | 2.778 | 2.004 | 3.839 |
| Organic | 3233 | 97 | 3.000 | 2.466 | 3.646 |
| Search | 15056 | 438 | 2.909 | 2.652 | 3.190 |

### first_purchase_category

| first_purchase_category | customers | repeat_customers | rpr_pct | ci_low_pct | ci_high_pct |
| --- | --- | --- | --- | --- | --- |
| Accessories | 830 | 25 | 3.012 | 2.048 | 4.409 |
| Active | 767 | 20 | 2.608 | 1.694 | 3.993 |
| Blazers & Jackets | 283 | 10 | 3.534 | 1.930 | 6.381 |
| Clothing Sets | 14 | 0 | 0.000 | 0.000 | 21.532 |
| Dresses | 422 | 13 | 3.081 | 1.809 | 5.199 |
| Fashion Hoodies & Sweatshirts | 984 | 34 | 3.455 | 2.483 | 4.790 |
| Intimates | 1125 | 39 | 3.467 | 2.546 | 4.704 |
| Jeans | 1084 | 32 | 2.952 | 2.099 | 4.138 |
| Jumpsuits & Rompers | 90 | 3 | 3.333 | 1.140 | 9.347 |
| Leggings | 274 | 3 | 1.095 | 0.373 | 3.169 |
| Maternity | 425 | 9 | 2.118 | 1.118 | 3.975 |
| Mixed categories | 6110 | 172 | 2.815 | 2.429 | 3.260 |
| Outerwear & Coats | 741 | 24 | 3.239 | 2.186 | 4.774 |
| Pants | 662 | 18 | 2.719 | 1.727 | 4.257 |
| Pants & Capris | 280 | 5 | 1.786 | 0.765 | 4.111 |
| Plus | 355 | 12 | 3.380 | 1.944 | 5.815 |
| Shorts | 962 | 27 | 2.807 | 1.936 | 4.053 |
| Skirts | 176 | 6 | 3.409 | 1.572 | 7.237 |
| Sleep & Lounge | 976 | 30 | 3.074 | 2.161 | 4.354 |
| Socks | 529 | 13 | 2.457 | 1.442 | 4.159 |
| Socks & Hosiery | 311 | 11 | 3.537 | 1.986 | 6.222 |
| Suits | 76 | 2 | 2.632 | 0.725 | 9.097 |
| Suits & Sport Coats | 403 | 7 | 1.737 | 0.844 | 3.542 |
| Sweaters | 943 | 33 | 3.499 | 2.502 | 4.874 |
| Swim | 974 | 27 | 2.772 | 1.912 | 4.003 |
| Tops & Tees | 1006 | 31 | 3.082 | 2.179 | 4.341 |
| Underwear | 621 | 20 | 3.221 | 2.094 | 4.922 |

### first_value_band

| first_value_band | customers | repeat_customers | rpr_pct | ci_low_pct | ci_high_pct |
| --- | --- | --- | --- | --- | --- |
| Q1 lowest | 5361 | 154 | 2.873 | 2.458 | 3.355 |
| Q2 | 5380 | 165 | 3.067 | 2.639 | 3.562 |
| Q3 | 5326 | 153 | 2.873 | 2.457 | 3.356 |
| Q4 highest | 5356 | 154 | 2.875 | 2.460 | 3.358 |

### delivery_band

| delivery_band | customers | repeat_customers | rpr_pct | ci_low_pct | ci_high_pct |
| --- | --- | --- | --- | --- | --- |
| 0-2 days | 2831 | 96 | 3.391 | 2.785 | 4.123 |
| >2-4 days | 7687 | 227 | 2.953 | 2.597 | 3.356 |
| >4-6 days | 7838 | 222 | 2.832 | 2.488 | 3.223 |
| >6 days | 2910 | 76 | 2.612 | 2.092 | 3.257 |

**Conclusion:** first category, first value dan traffic memberi kelompok deskriptif; delivery rate memiliki denominator/horizon berbeda.
Tidak menyebut kelompok delivery lebih lama sebagai terlambat karena tidak ada estimated delivery date.
**Next Steps:** diagnosis cohort mix dan ketidakpastian; pilih eksperimen, bukan langsung melakukan perubahan anggaran.

## 10. Business Analysis & Diagnostic Analysis

**Objective:** memeriksa penjelasan alternatif atas perbedaan kelompok.
**Rationale:** pelanggan one-time baru memiliki follow-up pendek; faktor dapat tercampur dengan cohort/calendar effects.
**Process / Code:** perbandingan profil, cohort year, traffic×year, standardisasi traffic pada bobot tahun sama,
sensitivitas status dan horizon; ukuran sampel tetap ditampilkan.

Repeat vs one-time (deskriptif, bukan prediktif):


| is_repeat | customers | median_followup_days | median_first_value | median_delivery_days |
| --- | --- | --- | --- | --- |
| 0 | 24394 | 332.578 | 55.300 | 4.034 |
| 1 | 3309 | 525.319 | 54.990 | 4.002 |


RPR90 per first-cohort year:

| first_cohort_year | customers | repeat_customers | rpr_pct | ci_low_pct | ci_high_pct |
| --- | --- | --- | --- | --- | --- |
| 2019 | 616 | 8 | 1.299 | 0.660 | 2.542 |
| 2020 | 2109 | 34 | 1.612 | 1.156 | 2.244 |
| 2021 | 3895 | 56 | 1.438 | 1.109 | 1.862 |
| 2022 | 6545 | 143 | 2.185 | 1.858 | 2.568 |
| 2023 | 8258 | 385 | 4.662 | 4.228 | 5.138 |


Gap kelompok berukuran ≥100 customer:

| factor | lowest_group | highest_group | gap_percentage_points | low_n | high_n | intervals_overlap |
| --- | --- | --- | --- | --- | --- | --- |
| traffic_source | Email | Display | 0.534 | 1020 | 854 | True |
| first_purchase_category | Leggings | Socks & Hosiery | 2.442 | 274 | 311 | True |
| first_value_band | Q1 lowest | Q2 | 0.194 | 5361 | 5380 | True |
| delivery_band | >6 days | 0-2 days | 0.779 | 2910 | 2831 | True |


Traffic standardized by first-cohort year (same weights; tiap source-year n≥30):

| traffic_source | year_standardized_rpr_pct |
| --- | --- |
| Display | 3.604 |
| Email | 2.753 |
| Facebook | 2.871 |
| Organic | 3.025 |
| Search | 2.954 |

Temuan diagnosis aktual: median follow-up repeat customers **525,3 hari** vs one-time **332,6 hari**,
sehingga perbandingan snapshot dapat tercampur lama observasi. Pada horizon90 yang sama, RPR cohort 2019 = **1,30%**
(n=616) dan 2023 = **4,66%** (n=8.258); calendar/cohort mix tetap relevan.
Rate kuartil nilai pertama hanya **2.87–3.07%**,
tanpa kenaikan berurutan mengikuti nilai. Delivery 0–2 hari = **3.39%**
(n=2,831) vs >6 hari = **2.61%** (n=2,910),
tetapi interval masih overlap. Semua pasangan ekstrem faktor berukuran n≥100 memiliki interval Wilson yang overlap;
ini bukan uji formal kesamaan dan tidak menetapkan hubungan sebab-akibat.



**Actual Findings / Conclusion:** lihat besar gap dan interval, bukan ranking saja. Standardisasi mengurangi perbedaan komposisi tahun,
tetapi tidak mengontrol campaign exposure, CAC, margin, atau seluruh confounder. Tidak ada dasar untuk mengklaim faktor penyebab retensi.
Pelanggan repeat dan one-time pada seluruh snapshot dapat memiliki follow-up berbeda; Q4 memakai horizon setara untuk mengurangi bias ini.
**Next Steps:** rekomendasi pengukuran dan hipotesis eksperimen di bawah.

## 11. Business Recommendations


### Recommendation 1

- **finding:** RPR snapshot 11.94%; RPR 90 hari 2.92% pada n=21,423.
- **opportunity:** Pembelian kedua masih terbatas dalam horizon 90 hari.
- **action:** Uji reminder/penawaran relevan setelah pembelian pertama dengan kelompok kontrol acak; mulai dari timing bin repeat yang teramati.
- **reason:** Jeda pembelian memiliki distribusi lebar; mean bukan satu jadwal optimal untuk semua orang.
- **expected_impact:** Menguji peningkatan pembelian kedua, tanpa menjanjikan besarnya dampak.
- **kpi:** Incremental RPR 90 hari; margin kontribusi; unsubscribe sebagai guardrail.
- **evidence_type:** Experiment hypothesis

### Recommendation 2

- **finding:** Month-1 retention pooled 1.30% dan cohort akhir memiliki follow-up lebih pendek.
- **opportunity:** Pelaporan dapat menyamakan belum teramati dengan tidak kembali.
- **action:** Gunakan cohort matrix dengan blank untuk periode mendatang; pantau month-1 dan RPR 90 hari pada cohort matang.
- **reason:** Denominator dan horizon harus tetap sebanding.
- **expected_impact:** Keputusan retention memakai ukuran yang konsisten.
- **kpi:** Month-1 active customers/cohort size; repeat90/eligible90; kelengkapan data.
- **evidence_type:** Measurement recommendation

### Recommendation 3

- **finding:** Traffic: Display 3.28% (n=854) vs Email 2.75% (n=1,020); interval dan standardisasi tersedia.
- **opportunity:** Sumber akuisisi mungkin memiliki perilaku berbeda, tetapi belum terbukti kausal atau ekonomis.
- **action:** Audit atribusi historis dan biaya akuisisi; uji onboarding per sumber sebelum mengalihkan anggaran.
- **reason:** Profil snapshot dan cohort mix dapat memengaruhi ranking; CAC/margin belum tersedia.
- **expected_impact:** Menentukan apakah personalisasi akuisisi/onboarding layak diterapkan.
- **kpi:** Incremental RPR 90 hari, CAC, margin per acquired customer.
- **evidence_type:** Experiment hypothesis

### Recommendation 4

- **finding:** 170 pelanggan repeat sebelum/pada delivery; timestamp item memiliki anomali.
- **opportunity:** Analisis delivery dapat memakai informasi setelah outcome jika urutan diabaikan.
- **action:** Pertahankan analisis landmark dan audit timestamp upstream; ukur sejak created hingga delivered tanpa label terlambat.
- **reason:** Tidak ada estimated delivery date dan anomali sumber tidak boleh dikoreksi dengan tebakan.
- **expected_impact:** Interpretasi faktor delivery lebih dapat dipertanggungjawabkan.
- **kpi:** Timestamp consistency; RPR 90 hari setelah delivery pada risk set yang tepat.
- **evidence_type:** Data/measurement recommendation

## 12. Limitations

- Synthetic historical snapshot; tidak mewakili perusahaan nyata dan tidak menetapkan sebab-akibat.
- Status snapshot tidak direkonstruksi as-of. Delivery dapat melewati max order created_at.
- Ekstraksi/kelengkapan kalender tidak terverifikasi; awal Januari 2019 parsial dan akhir Januari 2024 parsial.
- Q1/Q3 seluruh snapshot; Q2/Q4 cutoff bulan penuh. Angka antarhorizon tidak boleh dianggap metrik identik.
- First observed Complete purchase tidak menjamin first-ever purchase; pelanggan lintas akun tidak disatukan.
- Mean/median interval bersyarat pada repeat yang sudah teramati; censoring belum dimodelkan dengan survival analysis.
- Horizon90 membatasi follow-up, tetapi status snapshot/cohort confounding masih mungkin.
- Delivery landmark memiliki seleksi risk set dan time origin berbeda dari faktor lain.
- Traffic/profile historis tidak terverifikasi; age tidak digunakan sebagai usia pembelian; events tidak dipaksakan.
- Mixed category menyederhanakan basket; kategori dan harga tetap dapat berkaitan dengan komposisi lain.
- Tidak ada rating, estimated delivery, biaya kampanye, margin tervalidasi, pajak, refund kas, atau currency terverifikasi.
- Interval Wilson bukan pengganti eksperimen atau pengujian kausal; tidak melakukan multiple-comparison significance ranking.

## 13. Outputs, reproducibility and verification

| File | Grain / function | Actual rows |
|---|---|---:|
| outputs/customer_summary.csv | One purchasing customer | 27,703 |
| outputs/completed_orders.csv | One Complete order | 31,354 |
| outputs/cohort_retention.csv | Cohort × age, includes blank future cells | 3,600 |
| outputs/validation_report.json | Profiles, column schema, checks, raw hashes | — |
| outputs/transformation_report.json | Cleaning/revalidation, features, handoff hashes | — |
| outputs/analysis_report.json | Actual metrics, diagnostics, recommendations, checks | — |
| outputs/final_verification_report.json | Notebook execution + preservation audit | — |
| images/*.png | Eight Matplotlib charts | — |

From `customer_retention/`, install shared dependencies with `python -m pip install -r ../requirements.txt` and run **01 → 02 → 03**, each with a fresh Python kernel / Run All.
All seven CSVs must exist in the shared workspace dataset folder (`../../dataset/` from the analysis folder). No SQL, Seaborn, external scripts, or Sales rerun is required.
The notebook cells are the maintained implementation. Reports bind stages via SHA-256 checksums; do not bypass failed gates.
If source data changes, rerun from 01. If outputs are edited, regenerate their owning stage.
Notebook 01 writes findings before cleaning; 02 blocks exports on unresolved blocking/review issues.

All 11 transformation checks and 20 analysis checks passed, including unique grain, customer/order reconciliation,
nonnegative intervals, month0=100%, 0–100% retention, blank future periods, factor numerator/denominator reconciliation,
CSV roundtrip, raw hashes and prepared-input hashes. Retention notebooks 01–03 were executed completely before folder reorganization (then numbered 04–06), without notebook errors.
Preservation of raw CSVs and original Sales artifacts is independently recorded in final_verification_report.json.
Power BI requires manual dashboard assembly; see customer_retention_power_bi_guide.md for measures/layout/filters and acceptance checks.

## 14. Complete source column dictionary

Meanings below follow local names/relations and must not be treated as an independently verified source-system contract.
All raw columns are deliberately loaded as `object` strings (no default NA coercion). `sample_inferred_dtype`
is pandas' automatic inference on the first 1,000 rows, not a claim about all values.
The semantic target type and full-table missing counts are provided separately. Time ranges use full data;
events is read in chunks. Missing means blank CSV field, without treating valid text such as `NA` as missing.


### distribution_centers

| Column | Meaning | Semantic type | Sample inferred dtype | Missing |
| --- | --- | --- | --- | --- |
| id | ID pusat distribusi (PK) | Integer | int64 | 0 |
| name | Nama pusat distribusi | Text | object | 0 |
| latitude | Lintang lokasi | Decimal/numeric | float64 | 0 |
| longitude | Bujur lokasi | Decimal/numeric | float64 | 0 |

### inventory_items

| Column | Meaning | Semantic type | Sample inferred dtype | Missing |
| --- | --- | --- | --- | --- |
| id | ID unit inventori (PK) | Integer | int64 | 0 |
| product_id | ID produk (FK products.id) | Integer | int64 | 0 |
| created_at | Waktu unit inventori dibuat/dicatat (UTC) | UTC datetime (nullable bila status sesuai) | object | 0 |
| sold_at | Waktu unit terjual; kosong pada unit belum terjual | UTC datetime (nullable bila status sesuai) | object | 308946 |
| cost | Biaya unit tercatat | Decimal/numeric | float64 | 0 |
| product_category | Kategori produk pada catatan inventori | Text | object | 0 |
| product_name | Nama produk pada inventori | Text | object | 29 |
| product_brand | Brand produk pada inventori | Text | object | 401 |
| product_retail_price | Harga retail produk pada inventori | Decimal/numeric | float64 | 0 |
| product_department | Departemen produk pada inventori | Text | object | 0 |
| product_sku | Kode SKU produk | Text | object | 0 |
| product_distribution_center_id | ID pusat distribusi (FK distribution_centers.id) | Integer | int64 | 0 |

### order_items

| Column | Meaning | Semantic type | Sample inferred dtype | Missing |
| --- | --- | --- | --- | --- |
| id | ID item pesanan (PK) | Integer | int64 | 0 |
| order_id | ID pesanan (FK orders.order_id) | Integer | int64 | 0 |
| user_id | ID pelanggan (FK users.id) | Integer | int64 | 0 |
| product_id | ID produk (FK products.id) | Integer | int64 | 0 |
| inventory_item_id | ID unit inventori (FK inventory_items.id) | Integer | int64 | 0 |
| status | Status item saat snapshot | Text | object | 0 |
| created_at | Timestamp item; semantik/urutan bermasalah pada sebagian baris, bukan dasar waktu pembelian | UTC datetime (nullable bila status sesuai) | object | 0 |
| shipped_at | Waktu item dikirim (UTC) | UTC datetime (nullable bila status sesuai) | object | 63478 |
| delivered_at | Waktu item diterima (UTC) | UTC datetime (nullable bila status sesuai) | object | 117918 |
| returned_at | Waktu item dikembalikan (UTC) | UTC datetime (nullable bila status sesuai) | object | 163527 |
| sale_price | Harga jual item aktual tercatat; satuan uang mengikuti sumber | Decimal/numeric | float64 | 0 |

### orders

| Column | Meaning | Semantic type | Sample inferred dtype | Missing |
| --- | --- | --- | --- | --- |
| order_id | ID pesanan (PK) | Integer | int64 | 0 |
| user_id | ID pelanggan (FK users.id) | Integer | int64 | 0 |
| status | Status pesanan saat snapshot | Text | object | 0 |
| gender | Gender pelanggan tercatat pada pesanan | Text | object | 0 |
| created_at | Waktu pesanan dibuat (UTC); dasar waktu pembelian | UTC datetime (nullable bila status sesuai) | object | 0 |
| returned_at | Waktu pengembalian (UTC) | UTC datetime (nullable bila status sesuai) | float64 | 112696 |
| shipped_at | Waktu pengiriman (UTC) | UTC datetime (nullable bila status sesuai) | float64 | 43765 |
| delivered_at | Waktu penerimaan (UTC) | UTC datetime (nullable bila status sesuai) | float64 | 81342 |
| num_of_item | Jumlah item pesanan yang harus cocok dengan order_items | Integer | int64 | 0 |

### products

| Column | Meaning | Semantic type | Sample inferred dtype | Missing |
| --- | --- | --- | --- | --- |
| id | ID produk (PK) | Integer | int64 | 0 |
| cost | Biaya produk tercatat | Decimal/numeric | float64 | 0 |
| category | Kategori produk | Text | object | 0 |
| name | Nama produk | Text | object | 2 |
| brand | Brand produk | Text | object | 24 |
| retail_price | Harga retail, bukan sale_price aktual | Decimal/numeric | float64 | 0 |
| department | Departemen produk | Text | object | 0 |
| sku | Kode SKU produk | Text | object | 0 |
| distribution_center_id | ID pusat distribusi (FK distribution_centers.id) | Integer | int64 | 0 |

### users

| Column | Meaning | Semantic type | Sample inferred dtype | Missing |
| --- | --- | --- | --- | --- |
| id | ID akun pelanggan (PK) | Integer | int64 | 0 |
| first_name | Nama depan; tidak diekspor | Text | object | 0 |
| last_name | Nama belakang; tidak diekspor | Text | object | 0 |
| email | Email; tidak diekspor | Text | object | 0 |
| age | Usia tercatat; bukan usia historis saat pembelian | Integer | int64 | 0 |
| gender | Gender profil | Text | object | 0 |
| state | Provinsi/state profil | Text | object | 0 |
| street_address | Alamat jalan; tidak diekspor | Text | object | 0 |
| postal_code | Kode pos, pertahankan sebagai teks | Text | object | 0 |
| city | Kota profil | Text | object | 0 |
| country | Negara profil | Text | object | 0 |
| latitude | Lintang lokasi profil | Decimal/numeric | float64 | 0 |
| longitude | Bujur lokasi profil | Decimal/numeric | float64 | 0 |
| traffic_source | Sumber traffic pada profil; proxy akuisisi, riwayat atribusi tidak tersedia | Text | object | 0 |
| created_at | Waktu pendaftaran akun (UTC) | UTC datetime (nullable bila status sesuai) | object | 0 |

### events

| Column | Meaning | Semantic type | Sample inferred dtype | Missing |
| --- | --- | --- | --- | --- |
| id | ID event (PK) | Integer | int64 | 0 |
| user_id | ID pelanggan jika diketahui (nullable FK users.id); string sumber dapat berakhiran .0 | Integer; events.user_id nullable setelah normalisasi .0 | float64 | 1125671 |
| sequence_number | Nomor urut event tercatat | Integer | int64 | 0 |
| session_id | ID sesi; satu sesi dapat memiliki banyak event | Text | object | 0 |
| created_at | Waktu event (UTC) | UTC datetime (nullable bila status sesuai) | object | 0 |
| ip_address | Alamat IP; tidak diekspor | Text | object | 0 |
| city | Kota event | Text | object | 0 |
| state | State event | Text | object | 0 |
| postal_code | Kode pos event | Text | object | 0 |
| browser | Browser event | Text | object | 0 |
| traffic_source | Traffic source event, tidak otomatis sama dengan atribusi akun | Text | object | 0 |
| uri | Path halaman/aksi | Text | object | 0 |
| event_type | Jenis event seperti product/cart/purchase; bukan order unik | Text | object | 0 |

## 15. Exported customer feature dictionary

| column | meaning |
| --- | --- |
| user_id | Verified customer identity, unique in customer summary |
| first_order_id | First Complete order sorted by original UTC time, then order ID |
| second_order_id | Second Complete order; blank for one-time customer |
| first_purchase_at | First Complete purchase UTC; output truncated to seconds |
| second_purchase_at | Second Complete purchase UTC; blank if absent |
| first_purchase_month | First Complete purchase month, YYYY-MM-01; cohort |
| total_orders | Distinct Complete orders across entire snapshot |
| is_repeat | 1 if total_orders >= 2 else 0 |
| days_to_second_purchase | Original second-first timestamp difference in days; blank if absent |
| first_value_microunits | Sum of first-order item prices normalized to six decimals, stored as integer millionths |
| first_purchase_value | first_value_microunits / 1,000,000; source money units |
| first_purchase_category | Single first-order category or Mixed categories |
| first_order_category_count | Distinct categories in first Complete order |
| first_delivered_at | First order delivered UTC, truncated to seconds in export |
| delivery_duration_days | First delivered_at minus first created_at in days |
| followup_days | Last recorded order creation minus first purchase, not certified extraction follow-up |
| eligible_90d | 1 if first purchase + 90 days <= full-month cutoff |
| repeat_90d | 1 if second purchase within 90 days of first; only interpret for eligible_90d=1 |
| repeat_before_delivery | 1 if second purchase before/on first delivery; excluded only from delivery risk set |
| delivery_eligible_90d | 1 if first delivery +90 days <= cutoff and no prior/on-delivery repeat |
| repeat_after_delivery_90d | Second purchase after first delivery and <= delivery +90 days; use only delivery-eligible rows |
| user_registered_at | Account created UTC |
| traffic_source | Profile source, unverified historical attribution |
| gender | Profile gender; retained as descriptive field |
| country | Profile country; retained as descriptive field |
| first_cohort_year | Year of first recorded Complete purchase |
| first_value_band | Q1–Q4 based on eligible90 first-value quartiles, thresholds in preparation report |
| delivery_band | Created-to-delivered duration: 0–2, >2–4, >4–6, >6 days |

## 16. Other exported columns

CompletedOrders: `order_id`, `user_id`, `status` (always Complete), `order_created_at_utc`, `order_shipped_at_utc`,
`order_delivered_at_utc`, `order_month`, `purchase_number` (1-based per customer), `order_value_microunits`,
`order_value` (microunits / 1e6), and `item_count` (actual items, not purchase count).

CohortRetention: `cohort_month`, `cohort_index` (0-based calendar-month age), `cohort_customers` (fixed initial size),
`active_customers` (unique purchasers from that cohort at that age), `retention_pct` (active/base ×100),
`is_observed` (1 when within cutoff), `is_partial_start_cohort` (1 for first partial source month), and `observation_cutoff`.
Future active/retention values are blank; denominators remain cohort sizes. Empty observable activity is zero.



## Folder reorganization note

Notebook numbering is local to Customer Retention: 01 (understanding/validation), 02 (cleaning/transformation), 03 (analysis). Sales Performance has its own independent 01-03 sequence. The code and output locations were updated for the separate analysis folders. Full notebook execution evidence refers to the run before reorganization; after the move, paths and documentation links were checked statically. Metric findings and existing CSV contents were preserved. Paths in the output inventory are relative to the `customer_retention/` analysis folder. Shared dependencies remain at `../../requirements.txt` relative to this docs directory.
