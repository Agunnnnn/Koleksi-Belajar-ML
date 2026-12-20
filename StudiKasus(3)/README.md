# Studi Kasus 3 — Prediksi Keterlambatan Pengiriman

Kamu berperan sebagai junior data analyst di perusahaan logistik. Tim operasi
ingin tahu **pengiriman mana yang berpotensi terlambat** supaya bisa
mengantisipasi lebih awal (menyiapkan kurir cadangan, memberi tahu pelanggan,
atau memilih rute lain).

- **Jenis task:** klasifikasi biner (supervised)
- **Target:** `late_delivery` — `0` = tepat waktu, `1` = terlambat (±27% data terlambat → kelas tidak seimbang)
- **Dataset:** `Data/studi_kasus_03_keterlambatan_pengiriman.csv` — 1000 baris, 10 kolom, data **sintetis** (bukan data perusahaan nyata)
- **Status:** 🚧 baru mulai (belum ada notebook)

## Kenapa studi kasus ini ada

Ini latihan **mulai dari nol dengan alur yang benar**, setelah StudiKasus(2)
menunjukkan versi yang salah. Di sini tidak ada file `*_clean.csv`: semua
pembersihan dilakukan di dalam alur yang benar — **split data dulu**, lalu
preprocessing dipelajari dari data training saja (`Pipeline`).

## Kolom dataset

| Kolom | Arti | Tipe |
|---|---|---|
| `shipment_id` | ID unik pengiriman | teks — bukan fitur prediksi |
| `distance_km` | Jarak dari gudang ke tujuan (km) | numerik |
| `package_weight_kg` | Berat paket (kg) | numerik |
| `shipping_mode` | Layanan pengiriman: `Reguler`, `Express`, `Ekonomi` | kategorikal |
| `warehouse` | Gudang asal: `Gudang A`, `Gudang B`, `Gudang C` | kategorikal |
| `weather` | Cuaca saat pengiriman: `Cerah`, `Hujan`, `Badai` | kategorikal |
| `processing_days` | Lama proses di gudang (hari) | numerik |
| `driver_experience_years` | Pengalaman kurir (tahun) | numerik |
| `vehicle_type` | Kendaraan: `Motor`, `Truk Kecil`, `Truk Besar` | kategorikal |
| `late_delivery` | **Target**: `1` = terlambat, `0` = tepat waktu | target |

## Fakta awal tentang data

- 1000 baris, 10 kolom, tidak ada ID ganda.
- Ada **missing value** di beberapa kolom — jumlah dan penyebabnya belum
  diperiksa. Jangan dibersihkan dulu sebelum EDA.
- Sebagian fitur kategorikal, sebagian numerik.
- Tidak semua kolom tentu berguna untuk prediksi. Itu dibuktikan lewat data,
  bukan ditebak dari nama kolom.

## Alur yang akan dilewati

1. Baca konteks dan kenali dataset
2. EDA: kondisi data, distribusi target, hubungan fitur–target
3. Split train/test (stratified) **sebelum** transformasi apa pun
4. `Pipeline` + `ColumnTransformer`: imputasi, encoding, scaling bila perlu
5. Training + cross-validation di data training; pilih model & threshold
6. Evaluasi akhir di test set + kesimpulan

## Aturan main

1. Split data **sebelum** mempelajari statistik apa pun dari data (median,
   modus, kategori).
2. Semua transformasi yang "belajar" dari data masuk ke dalam `Pipeline`.
3. `X_test`/`y_test` hanya untuk evaluasi akhir, bukan untuk memilih model.
4. Jangan menilai model hanya dari accuracy — kelas tidak seimbang.
5. Catat alasan setiap keputusan di notebook atau README ini.
