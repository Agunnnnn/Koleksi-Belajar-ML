# Studi Kasus 1 — Customer Churn Prediction

Studi kasus machine learning untuk memprediksi pelanggan layanan internet yang berpotensi berhenti berlangganan (*churn*).

**Status:** ✅ selesai

> Dataset yang dipakai adalah **data sintetis (800 baris)**, bukan data pelanggan nyata. Pola di dalamnya tidak boleh dianggap sebagai fakta industri.

## Tujuan

Membangun model klasifikasi untuk memperkirakan pelanggan yang akan churn, supaya tim terkait bisa mempertimbangkan tindakan retensi.

## Dataset

| Kolom | Arti |
|---|---|
| `customer_id` | ID unik pelanggan |
| `tenure_months` | Lama berlangganan (bulan) |
| `monthly_charges` | Biaya berlangganan per bulan |
| `contract_type` | Jenis kontrak: Bulanan, 1 Tahun, 2 Tahun |
| `internet_service` | Jenis layanan: Fiber, DSL, Tidak Ada |
| `support_calls_3m` | Jumlah panggilan bantuan dalam 3 bulan |
| `payment_method` | Metode pembayaran |
| `autopay` | Apakah pembayaran otomatis aktif |
| `senior_customer` | Penanda pelanggan senior |
| `churn` | **Target**: 0 = tidak churn, 1 = churn |

## Alur Pengerjaan

1. **Memahami masalah**: jenis task (supervised, classification), target, dan risiko class imbalance.
2. **EDA**: cek ukuran data, tipe data, missing values, proporsi kelas `churn`, dan churn rate per `contract_type`.
3. **Preprocessing**: tangani missing values dan lakukan encoding.
4. **Train-test split**: bagi data dulu, lalu pelajari preprocessing hanya dari data training (hindari data leakage).
5. **Training model**: bandingkan Logistic Regression, Decision Tree, Random Forest, dan KNN.
6. **Evaluasi**: confusion matrix, precision, recall, F1-score, dan accuracy.
7. **Kesimpulan**: pilih model, jelaskan trade-off, dan sebutkan risikonya.

## Metrik Evaluasi

Jangan hanya melihat accuracy. Untuk kasus churn, perhatikan juga:

- **Precision**: dari pelanggan yang diprediksi churn, berapa yang benar-benar churn?
- **Recall**: dari pelanggan yang benar-benar churn, berapa yang berhasil terdeteksi?
- **F1-score**: gabungan precision dan recall.

## Prinsip Penting

- Bagi data **sebelum** imputasi, encoding, atau scaling.
- Jangan pakai informasi test set untuk melatih atau menentukan preprocessing.
- Resampling (jika dipakai) hanya pada data training.
- Jangan terus mengubah model berdasarkan test set. Untuk tuning, pakai cross-validation pada data training.

## Tools

Python, Pandas, scikit-learn, Matplotlib, Jupyter Notebook
