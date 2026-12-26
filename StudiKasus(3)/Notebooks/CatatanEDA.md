# CATATAN EDA 

## Missing Values
- distance_km (40)
- package_weight_kg (30)
- warehouse (40)
- weather (50)

## Persentase Target (Tepat Waktu vs Telat)
- Tepat Waktu: 73,1%
- Terlambat: 26,9%

## Kolom
- Numerikal = distance_km / package_weight_kg / processing_days / driver_experience_years
- Kategorikal = shipping_mode / warehouse / weather / vehicle_type
- Target = late_delivery (biner 0/1)
- ID = shipment_id (diabaikan)

## Proporsi Keterlambatan
Baseline (rata-rata keseluruhan): 26,9%
- shipping_mode: keterlambatan cenderung terjadi pada kelas Ekonomi (45,7%, selisih 
); Express paling rendah (9,9%, selisih -17,0 poin)
- warehouse: Gudang C punya proporsi telat paling tinggi (33,0%, selisih +6,1 poin), tapi selisihnya kecil dan hanya 194 baris -> pengaruhnya lemah
- weather: Badai paling tinggi (47,0%, selisih +20,1 poin), lalu Hujan (34,2%, +7,3 poin), Cerah paling rendah (20,2%, -6,7 poin)
- vehicle_type: tidak berhubungan dengan keterlambatan (Motor 27,0%, Truk Kecil 25,9%, Truk Besar 28,3% vs baseline 26,9%; selisih semua hanya sekitar 1-1,4 poin)

## Median Keterlambatan pada Kolom Numerikal
- distance_km: tepat waktu mediannya = 90,55; terlambat mediannya = 114,25; selisih median = 23,7 <b>Menunjukkan bahwa keterlambatan paket cenderung memiliki jarak yang lebih jauh.</b>
- package_weight_kg: tepat waktu mediannya = 2,530; terlambat mediannya = 2,935; selisih median = 0,405 <b>Menunjukkan bahwa hubungan berat paket dengan keterlambatan lemah.</b>
- processing_days: tepat waktu mediannya = 2,0; terlambat mediannya = 3,0; selisih median = 1,0 <b>Menunjukkan bahwa keterlambatan dipengaruhi oleh lamanya proses (paling kuat di antara kolom numerik, r = 0,264, tapi tetap lemah-sedang).</b>
- driver_experience_years: tepat waktu mediannya = 5,6; terlambat mediannya = 4,3; selisih median = 1,3 <b>Menunjukkan bahwa driver yang lebih berpengalaman cenderung tepat waktu.</b>


## Korelasi Tiap Kolom Numerik

| Kolom | Korelasi | Arah Hubungan | 
|---|---:|---|
| distance_km | 0.164 | Positif (+) |
| package_weight_kg | 0.121 | Positif (+) |
| processing_days | 0.264 | Positif (+) |
| driver_experience_years | -0.120 | Negatif (-) |


- kolom distance menunjukan bahwan semakin tinggi jarak antar paket , maka keterlambatan sangat sedikit meningkat (korelasi sangat lemah)
- kolom package_weight menunjukan bahawan semakin berat paket , maka katerlambatan sangat sedikit meningkat (korelasi sanagat lemah)
- kolom processing menunjukan bahwa semakin lama proses di gudang, maka katerlambatan sedikit meningkat
- kolom driver_exp menunjukan bahwa semakin tinggi pengalaman driver, maka cenderung  sedikit berkurang dari keterlambatan paketnya

# BOX PLOT Jarak vs Tipe_pengantara
- median antar kelompok tidak beda jauh
- pesebaran data yang lebih lebar berada di expresss
- distribusi menceng ke kekanan lebih ke arah upper wihsker
- terdapat banyak outlier di reguler

# BOX PLOT Jarak vs Keterlamabtan
- median antar kelompok cukup jauh ~23.7
- pesebaran data yang lebih lebar berada di 1 (terlambat) 
- distribusi menceng ke kekanan lebih ke arah upper wihsker
- terdapat banyak outlier di 0 (tepat waktu)

