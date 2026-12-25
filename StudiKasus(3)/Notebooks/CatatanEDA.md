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
- driver_experience_years: tepat waktu mediannya = 5,6; terlambat mediannya = 4,3; selisih median = 1,3 <b>Menunjukkan bahwa driver yang lebih berpengalaman cenderung tepat waktu (r = -0,120, lemah).</b>
