# Catatan ML: Mengenali Variabel dan Mengeksplorasi Hubungannya

Catatan ini dipakai saat EDA (Exploratory Data Analysis), terutama ketika kita belum tahu variabel mana yang mungkin berhubungan dengan variabel lain.

## 1. Kenali tipe data

Lihat tipe data setiap kolom:

```python
print(df.dtypes)
```

Kelompokkan kolom secara otomatis berdasarkan tipe data Python:

```python
kolom_numerik = df.select_dtypes(include=['number']).columns.tolist()
kolom_kategorikal = df.select_dtypes(include=['object', 'category']).columns.tolist()

print("Kolom numerik:", kolom_numerik)
print("Kolom kategorikal:", kolom_kategorikal)
```

Catatan: tipe data Python belum tentu sama dengan makna variabel. Kolom `senior_customer` bernilai 0/1 mungkin merupakan kategori. Kolom `churn` bernilai 0/1 adalah target klasifikasi. Periksa arti setiap kolom, bukan hanya tipe datanya.

Lihat nilai dan jumlah kategori:

```python
print(df['internet_service'].value_counts(dropna=False))
```

## 2. Mulai dari pertanyaan, bukan menebak jawaban

Misalnya, kita ingin memahami `monthly_charges` (biaya bulanan pelanggan). Pertanyaan yang bisa diselidiki:
- Apakah biaya bulanan berbeda menurut `internet_service`?
- Apakah biaya bulanan berbeda menurut `contract_type`?
- Apakah biaya bulanan berhubungan dengan `tenure_months`?
- Apakah biaya bulanan berbeda menurut `payment_method`?

Kolom-kolom tersebut adalah kandidat untuk diperiksa, bukan berarti pasti memengaruhi biaya. Pilih kandidat berdasarkan arti kolom, pengetahuan konteks bisnis, dan pertanyaan yang ingin dijawab.

## 3. Pilih metode berdasarkan jenis dua variabel

### A. Numerik dengan numerik

Contoh: `monthly_charges` dengan `tenure_months`.

```python
print(df[['monthly_charges', 'tenure_months']].corr(method='pearson'))
print(df[['monthly_charges', 'tenure_months']].corr(method='spearman'))

import matplotlib.pyplot as plt
df.plot.scatter(x='tenure_months', y='monthly_charges')
plt.show()
```

- Pearson mengukur hubungan linear.
- Spearman mengukur hubungan monotonik berdasarkan peringkat.
- Korelasi mendekati +1 berarti hubungan positif kuat; mendekati -1 berarti hubungan negatif kuat; mendekati 0 berarti hubungan linear/monotonik tidak kuat menurut metrik tersebut.
- Korelasi tidak membuktikan sebab-akibat. Korelasi mendekati nol juga tidak menyingkirkan semua pola non-linear.

### B. Numerik dengan kategorikal

Contoh: membandingkan `monthly_charges` berdasarkan `internet_service`.

```python
print(
    df.groupby('internet_service', dropna=False)['monthly_charges']
      .agg(['count', 'mean', 'median', 'std'])
)
```

Visualisasikan perbandingan dengan boxplot:

```python
import matplotlib.pyplot as plt

df.boxplot(column='monthly_charges', by='internet_service')
plt.title('Monthly Charges berdasarkan Internet Service')
plt.suptitle('')
plt.xlabel('Internet Service')
plt.ylabel('Monthly Charges')
plt.show()
```

- `count`: jumlah nilai yang tersedia.
- `mean`: rata-rata.
- `median`: nilai tengah.
- `std`: ukuran sebaran.
- Boxplot membantu membandingkan median, variasi, dan calon outlier antarkelompok.
- Perbedaan statistik antarkelompok adalah pola yang perlu diperiksa, bukan bukti sebab-akibat.

Kita juga boleh mengelompokkan berdasarkan dua kolom sekaligus:

```python
df.groupby(['internet_service', 'contract_type'], dropna=False)['monthly_charges'].agg(
    ['count', 'mean', 'median']
)
```

Ini membandingkan biaya menurut kombinasi jenis layanan dan kontrak. Periksa `count`, karena semakin banyak kelompok bisa berarti jumlah data di tiap kelompok makin sedikit.

### C. Kategorikal dengan kategorikal

Contoh: `internet_service` dan `churn`.

```python
import pandas as pd
pd.crosstab(df['internet_service'], df['churn'], normalize='index') * 100
```

Hasilnya menunjukkan persentase kategori `churn` di dalam tiap jenis layanan. Untuk pengujian statistik, uji chi-square bisa dipertimbangkan jika syaratnya sesuai.

## 4. Membaca histogram dan boxplot

Histogram:
- Sumbu X menunjukkan rentang nilai numerik.
- Sumbu Y menunjukkan jumlah data pada setiap rentang.
- Amati lokasi data paling banyak berkumpul, bentuk distribusi, kemencengan, celah, dan nilai yang jauh dari mayoritas.
- Histogram menunjukkan distribusi satu variabel, bukan hubungan dengan variabel lain.

Boxplot:
- Garis di dalam kotak: median.
- Kotak: 50% data bagian tengah (Q1 sampai Q3).
- Titik di luar whisker: calon outlier, belum tentu data salah.
- Saat membandingkan grup, amati median, lebar kotak, rentang, dan titik ekstrem.

## 5. Apa maksudnya variabel “berpengaruh”?

Dalam percakapan sehari-hari, “berpengaruh” sering dipakai untuk maksud “berhubungan”. Dalam analisis, bedakan:
- **Asosiasi/hubungan:** dua variabel berubah bersama atau distribusinya berbeda.
- **Prediksi:** suatu variabel membantu model memperkirakan target.
- **Sebab-akibat:** perubahan satu faktor benar-benar menyebabkan perubahan hasil; ini memerlukan rancangan dan asumsi yang lebih kuat daripada korelasi atau `groupby`.

Alur praktis:
1. Tentukan variabel utama atau target yang ingin dipahami.
2. Pahami arti setiap kolom, tipe data, dan nilai uniknya.
3. Pilih kandidat variabel berdasarkan konteks dan pertanyaan.
4. Pilih metode berdasarkan tipe pasangan:
   - numerik–numerik: scatter plot + Pearson/Spearman;
   - numerik–kategorikal: statistik `groupby` + boxplot;
   - kategorikal–kategorikal: tabel silang persentase, lalu pertimbangkan chi-square.
5. Periksa jumlah data, missing value, distribusi, dan outlier.
6. Tulis temuan secara hati-hati: “terlihat berhubungan” atau “terdapat perbedaan”, bukan langsung “menyebabkan”.
7. Untuk prediksi ML, evaluasi model dengan benar dan cegah data leakage. Feature importance atau koefisien model juga bukan bukti kausalitas.

## 6. Contoh alur untuk missing value `monthly_charges`

Tujuan: memahami pola biaya bulanan sebelum memilih cara mengisi nilai yang hilang.

Lihat distribusi:

```python
import matplotlib.pyplot as plt

df['monthly_charges'].hist(bins=30)
plt.xlabel('Monthly Charges')
plt.ylabel('Frekuensi')
plt.show()
```

Hitung jumlah dan persentase missing:

```python
print(df['monthly_charges'].isna().sum())
print(round(df['monthly_charges'].isna().mean() * 100, 2), '%')
```

Periksa kandidat kelompok, misalnya `internet_service`:

```python
print(
    df.groupby('internet_service', dropna=False)['monthly_charges']
      .agg(['count', 'mean', 'median', 'std'])
)
```

Bandingkan median dan distribusi antarkelompok. Jika pola berbeda dan tiap kelompok punya cukup data, median per kelompok bisa dipertimbangkan. Jika tidak ada alasan kuat membagi kelompok atau beberapa kelompok terlalu kecil, median keseluruhan bisa menjadi pilihan sederhana.

Dalam evaluasi ML, hitung nilai imputasi dari data training saja, lalu terapkan nilai tersebut ke data validation/test (idealnya dengan pipeline). Jangan menghitung statistik dari seluruh data sebelum split jika hal itu menyebabkan data leakage.

## 7. Checklist sebelum menyimpulkan

- [ ] Aku memahami arti variabel yang dibandingkan.
- [ ] Aku tahu tipe data dan distribusinya.
- [ ] Aku punya alasan memilih variabel pembanding.
- [ ] Aku memilih metode sesuai tipe kedua variabel.
- [ ] Aku memeriksa jumlah data dan missing value.
- [ ] Aku membedakan hubungan, prediksi, dan sebab-akibat.
- [ ] Kesimpulanku tidak melebihi bukti yang tersedia.

**Prinsip utama:** jangan mulai dari “kolom mana yang pasti berpengaruh?” Mulai dari “variabel apa yang ingin kupahami, pertanyaan apa yang ingin kujawab, dan bukti apa yang bisa kuperiksa?”
