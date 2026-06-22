# <center> LAPORAN UAS STATISTIKA: PENGARUH PENGELUARAN PER KAPITA TERHADAP KEMISKINAN DI KABUPATEN/KOTA PROVINSI JAWA BARAT </center>

#### Disusun Oleh Kelompok 6:

Muhamad Yusuf - 25552011061

Muhammad Akmalu Rizki - [NIM]

Muhamad Ikbar Rifa - 25552011002

Hani Handayani - 25552011282

# <center> BAB I: MATERI DASAR REGRESI </center>

## 1.1 Definisi

Analisis Regresi Linear Sederhana adalah metode statistik yang digunakan untuk menguji hubungan fungsional (sebab-akibat) antara satu variabel independen/bebas ($X$) terhadap satu variabel dependen/terikat ($Y$). Dalam studi kasus ini, variabel bebas ($X$) adalah Pengeluaran Per Kapita Disesuaikan (mewakili daya beli), sedangkan variabel terikat ($Y$) adalah Persentase Penduduk Miskin.

Tujuan analisis ini adalah untuk mengetahui seberapa besar kontribusi daya beli masyarakat terhadap tingkat kemiskinan di tingkat Kabupaten/Kota wilayah Provinsi Jawa Barat.

## 1.2 Scatter Plot

Sebelum melakukan analisis regresi formal, langkah awal yang krusial adalah membentuk _scatter plot_ (diagram pencar). _Scatter plot_ ini berfungsi sebagai visualisasi grafis untuk melihat persebaran data riil dari 27 Kabupaten/Kota di Jawa Barat berdasarkan titik koordinat $(x, y)$, di mana sumbu horizontal ($X$) mewakili pengeluaran per kapita dan sumbu vertikal ($Y$) mewakili tingkat kemiskinan.

Secara teoritis, grafik ini sangat penting karena memiliki tiga fungsi utama:

1. **Mendeteksi Pola Hubungan Awal:** Mengetahui secara cepat apakah hubungan antar variabel bersifat linear naik (positif), linear turun (negatif), atau acak (tidak berpola).
2. **Mengidentifikasi Outlier:** Menemukan adanya data pencilan atau anomali yang letaknya terlalu jauh dari kelompok data lainnya.
3. **Validasi Kelayakan Model:** Memastikan secara visual apakah pendekatan model linear logis untuk digunakan pada data tersebut.

Berdasarkan data BPS yang diolah, hubungan yang terbentuk antara pengeluaran per kapita dan tingkat kemiskinan menunjukkan tren linear negatif (bergerak menurun dari kiri atas ke kanan bawah). Berikut adalah visualisasi _scatter plot_ beserta garis tren regresi ringkasnya:

<p align="center">
  <img src="scatter_plot_jabar.png" width="70%">
</p>

## 1.3 Persamaan Matematika

Persamaan umum regresi linear sederhana dirumuskan sebagai:

$$Y = a + bX$$

Di mana:

$Y$ = Variabel Dependen (Persentase Kemiskinan)

$X$ = Variabel Independen (Pengeluaran Per Kapita Disesuaikan)

$a$ = Konstanta (Intercept / titik potong sumbu Y)

$b$ = Koefisien Regresi (Slope / kemiringan garis)

Menggunakan metode Kuadrat Terkecil atau Ordinary Least Squares (OLS), rumus pencarian parameter $a$ dan $b$ adalah:

$$b = \frac{n\sum XY - (\sum X)(\sum Y)}{n\sum X^2 - (\sum X)^2}$$

$$a = \frac{\sum Y - b\sum X}{n}$$

<div style="page-break-after: always;"></div>

# <center>BAB II: STUDI KASUS</center>

## 2.1 Permasalahan

- Apakah Pengeluaran Per Kapita Disesuaikan ($X$) memiliki pengaruh yang signifikan terhadap tingkat kemiskinan ($Y$) di Kabupaten/Kota Provinsi Jawa Barat?

- Bagaimana bentuk hubungan fungsional (persamaan regresi) antara daya beli masyarakat terhadap tingkat kemiskinan di Jawa Barat?

## 2.2 Data yang Digunakan

<p align="justify">Data yang digunakan bersumber dari Badan Pusat Statistik (BPS) Jawa Barat tahun terbaru, terdiri dari 27 data tingkat Kabupaten/Kota (baris agregat Provinsi Jawa Barat dikeluarkan agar analisis homogen pada level daerah tingkat II).

|     No     | Kabupaten/Kota          | X (Juta Rp) |   Y (%)    |
| :--------: | :---------------------- | :---------: | :--------: |
|     1      | Kabupaten Bogor         |   11.933    |    6.26    |
|     2      | Kabupaten Sukabumi      |   10.244    |    6.41    |
|     3      | Kabupaten Cianjur       |    9.173    |    9.82    |
|     4      | Kabupaten Bandung       |   11.619    |    6.04    |
|     5      | Kabupaten Garut         |    9.479    |    9.39    |
|     6      | Kabupaten Tasikmalaya   |    9.258    |   10.15    |
|     7      | Kabupaten Ciamis        |   10.406    |    7.19    |
|     8      | Kabupaten Kuningan      |   10.707    |   10.74    |
|     9      | Kabupaten Cirebon       |   11.769    |   10.23    |
|     10     | Kabupaten Majalengka    |   11.094    |   10.31    |
|     11     | Kabupaten Sumedang      |   11.963    |    8.81    |
|     12     | Kabupaten Indramayu     |   11.316    |   11.02    |
|     13     | Kabupaten Subang        |   12.144    |    9.23    |
|     14     | Kabupaten Purwakarta    |   13.400    |    7.87    |
|     15     | Kabupaten Karawang      |   13.251    |    7.08    |
|     16     | Kabupaten Bekasi        |   13.004    |    4.36    |
|     17     | Kabupaten Bandung Barat |    9.862    |    9.87    |
|     18     | Kabupaten Pangandaran   |    9.995    |    8.03    |
|     19     | Kota Bogor              |   13.571    |    5.89    |
|     20     | Kota Sukabumi           |   12.692    |    6.90    |
|     21     | Kota Bandung            |   19.280    |    3.78    |
|     22     | Kota Cirebon            |   13.341    |    8.66    |
|     23     | Kota Bekasi             |   17.216    |    3.96    |
|     24     | Kota Depok              |   17.279    |    2.31    |
|     25     | Kota Cimahi             |   13.697    |    4.20    |
|     26     | Kota Tasikmalaya        |   11.849    |   10.84    |
|     27     | Kota Banjar             |   12.222    |    5.73    |
| **$\sum$** | **TOTAL**               | **331.764** | **205.08** |

Statistik Deskriptif Akumulatif (Output Kalkulator/Excel Pembantu):

Jumlah data ($n$) = $27$

$\sum X$ = $331.764$

$\sum Y$ = $205.08$

$\sum X^2$ = $4233.906$

$\sum Y^2$ = $1720.179$

$\sum XY$ = $2403.955$

## 2.3 Hasil dan Pembahasan

### A. Perhitungan Manual Koefisien Regresi ($b$ dan $a$):

#### 1. Mencari nilai $b$ (Slope):

$$b = \frac{n\sum XY - (\sum X)(\sum Y)}{n\sum X^2 - (\sum X)^2}$$

$$b = \frac{27(2403.955) - (331.764)(205.08)}{27(4233.906) - (331.764)^2}$$

$$b = \frac{64906.785 - 68038.16112}{114315.462 - 110067.351696}$$

$$b = \frac{-3131.37612}{4248.110304}$$

$$b \approx \mathbf{-0.7371}$$

<div style="page-break-after: always;"></div>

#### 2. Mencari nilai $a$ (Intercept):

$$a = \frac{\sum Y - b\sum X}{n}$$

$$a = \frac{205.08 - (-0.7371 \times 331.764)}{27}$$

$$a = \frac{205.08 + 244.5432}{27}$$

$$a = \frac{449.6232}{27}$$

$$a \approx \mathbf{16.6530}$$

#### 3. Bentuk Persamaan Regresi Linear Sederhana:

$$Y = 16.6530 - 0.7371X$$

### B. Pembahasan dan Interpretasi Hasil:

- Nilai Konstanta ($a = 16.6530$): Artinya, jika variabel Pengeluaran Per Kapita ($X$) bernilai nol, maka persentase kemiskinan ($Y$) diestimasi mencapai $16.6530\%$.

- Nilai Koefisien Regresi ($b = -0.7371$): Tanda negatif menunjukkan adanya hubungan terbalik (negatif). Setiap kenaikan rata-rata pengeluaran per kapita sebesar 1 juta rupiah, maka tingkat kemiskinan di Kabupaten/Kota Jawa Barat diprediksi akan mengalami penurunan sebesar $0.7371\%$. Hal ini membuktikan bahwa program peningkatan daya beli masyarakat sangat efektif untuk menekan angka kemiskinan.

<div style="page-break-after: always;"></div>

# <center>DAFTAR PUSTAKA</center>

Sugiyono. (2018). Metode Penelitian Kuantitatif, Kualitatif, dan R&D. Alfabeta.

Walpole, R. E. (2012). Probability & Statistics for Engineers & Scientists (9th ed.). Pearson Education.

Badan Pusat Statistik Provinsi Jawa Barat. (2025). Provinsi Jawa Barat Dalam Angka 2025. BPS Jabar.
