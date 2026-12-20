# Studi Kasus 2 — Evaluasi dan Optimasi Model Customer Churn

Memprediksi pelanggan layanan internet yang berpotensi berhenti berlangganan
(*churn*), lalu mengevaluasi dan mengoptimasi modelnya.

- **Jenis task:** klasifikasi biner (supervised)
- **Target:** `churn` — `0` = tidak churn, `1` = churn (proporsi ±69% : 31%, tidak seimbang)
- **Dataset:** `Data/studi_kasus_02_customer_churn_dataset.csv` — 800 baris sintetis, 10 kolom
- **Status:** ✅ selesai (Misi 1–5)

## Isi folder

| Path | Keterangan |
|---|---|
| `Data/studi_kasus_02_customer_churn_dataset.csv` | Dataset mentah — **dipakai untuk modeling** |
| `Data/churn_clean.csv` | Hasil preprocessing yang **leaky** — jangan dipakai untuk modeling |
| `Notebooks/EDA.ipynb` | Eksplorasi data |
| `Notebooks/PreProcessing.ipynb` | Preprocessing versi **keliru** (sengaja disimpan) |
| `Notebooks/Modeling.ipynb` | Split → imputasi → encoding manual, lalu Misi 1: Pipeline + CV; Misi 2–5: tuning, Random Forest, threshold, evaluasi akhir |
| `Hubungan.md` | Catatan cara memeriksa hubungan antar variabel saat EDA |
| `studi_kasus_02_evaluasi_optimasi_model.md` | Panduan 5 misi |

## Yang dipelajari

1. Cross-validation
2. Hyperparameter tuning
3. Random Forest vs Decision Tree
4. Memilih model sesuai kebutuhan bisnis (recall/precision, biaya FP/FN)
5. Evaluasi akhir di test set

## ⚠️ Kesalahan yang sengaja disimpan

**Imputasi sebelum split → data leakage.**

`Notebooks/PreProcessing.ipynb` mengisi missing value (`monthly_charges`,
`support_calls_3m`, `internet_service`, `payment_method`) ke **seluruh 800
baris** sebelum train-test split, lalu menyimpan hasilnya ke
`Data/churn_clean.csv`. Artinya statistik dari data test ikut dipakai untuk
imputasi, sehingga skor model yang memakai file itu akan terlalu optimis.

Folder ini sengaja tidak diperbaiki. Versi yang benar akan ditulis di
`StudiKasus(3)` memakai `Pipeline`. Untuk modeling di sini, pakai
`Notebooks/Modeling.ipynb` — notebook itu membaca CSV mentah dan melakukan
split lebih dulu.
