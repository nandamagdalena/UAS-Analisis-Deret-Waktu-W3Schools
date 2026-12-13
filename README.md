# Analisis Deret Waktu Minat Pencarian W3Schools Menggunakan SARIMA

## Deskripsi Penelitian

Penelitian ini bertujuan menganalisis pola deret waktu minat pencarian terhadap W3Schools menggunakan metode Seasonal Autoregressive Integrated Moving Average (SARIMA).

Data yang digunakan berasal dari Google Trends dengan periode pengamatan 1 Juli sampai 30 November 2026.

## Informasi Dataset

- Sumber data: Google Trends
- Objek penelitian: W3Schools
- Periode: 1 Juli – 30 November 2026
- Frekuensi: Harian
- Jumlah observasi: 153
- Variabel: indeks_w3schools

Catatan: Indeks Google Trends menunjukkan minat pencarian relatif, bukan jumlah pengguna aktual W3Schools.

## Metode Analisis

1. Statistik deskriptif
2. Visualisasi deret waktu
3. Uji stasioneritas ADF dan KPSS
4. Analisis ACF dan PACF
5. Pemodelan SARIMA
6. Diagnostik residual
7. Uji Ljung-Box
8. Evaluasi MAE, RMSE, dan MAPE
9. Peramalan (forecasting)

## Struktur Repository

- Analisis_Deret_Waktu_W3Schools_SARIMA.ipynb
- dataset_w3schools.csv
- requirements.txt
- DESKRIPSI_DATA.md
- hasil_analisis/

## Cara Menjalankan Program

1. Unduh repository ini.
2. Instal Python.
3. Instal library dengan perintah:

pip install -r requirements.txt

4. Buka notebook menggunakan Jupyter Notebook.
5. Jalankan seluruh sel menggunakan Run All.

## Tujuan Repository

Repository ini disediakan sebagai lampiran kode program, dataset, dan dokumentasi untuk keperluan reproduksi analisis penelitian UAS.
