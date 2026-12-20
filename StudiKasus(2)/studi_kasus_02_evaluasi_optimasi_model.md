# Studi Kasus ML #02 — Evaluasi dan Optimasi Model Customer Churn

## Cara menggunakan file ini

File ini adalah panduan belajar, bukan jawaban lengkap. Kerjakan secara bertahap dan coba pikirkan jawabannya sendiri sebelum meminta bantuan. Kamu boleh bertanya kapan saja jika bingung atau ingin membahas hasil coding.

**Dataset:** `studi_kasus_02_customer_churn_dataset.csv` atau `studi_kasus_02_customer_churn_dataset.xlsx`

Dataset ini berisi 800 baris data sintetis (buatan untuk latihan), bukan data pelanggan nyata.

## Konteks kasus

Kamu berperan sebagai junior ML Engineer di perusahaan layanan internet. Perusahaan ingin mengenali pelanggan yang berpotensi berhenti berlangganan (*churn*).

Di studi kasus sebelumnya, kamu sudah membangun Decision Tree dan mencoba:
- evaluasi dengan accuracy, precision, recall, F1-score, dan confusion matrix;
- memahami FP dan FN;
- `class_weight='balanced'`;
- threshold prediksi;
- mengatur kompleksitas Decision Tree menggunakan `max_depth`.

Model dengan `max_depth=5` memberikan hasil terbaik di antara eksperimen yang sudah dicoba pada test set saat itu. Hasil tersebut belum membuktikan bahwa model itu paling baik secara keseluruhan.

## Arti kolom

| Kolom | Arti |
|---|---|
| `customer_id` | ID unik pelanggan; umumnya tidak dipakai sebagai fitur prediksi |
| `tenure_months` | Lama berlangganan dalam bulan |
| `monthly_charges` | Biaya bulanan |
| `contract_type` | Jenis kontrak: Bulanan, 1 Tahun, atau 2 Tahun |
| `internet_service` | Jenis layanan internet |
| `support_calls_3m` | Jumlah panggilan bantuan dalam tiga bulan |
| `payment_method` | Metode pembayaran |
| `autopay` | Status pembayaran otomatis |
| `senior_customer` | Kategori pelanggan senior dalam dataset latihan |
| `churn` | Target: `0` = tidak churn, `1` = churn |

## Aturan kerja penting

1. Jangan langsung melihat atau menebak solusi lengkap. Coba dulu, lalu minta petunjuk jika buntu.
2. Jangan gunakan `X_test` atau `y_test` untuk memilih parameter, threshold, atau model berulang kali.
3. Gunakan cross-validation pada data training untuk membandingkan konfigurasi.
4. Semua langkah preprocessing yang mempelajari sesuatu dari data harus di-fit di dalam proses training tiap fold. `Pipeline` membantu menjaga proses ini tetap benar.
5. Setelah model dipilih menggunakan training data dan cross-validation, lakukan evaluasi akhir pada test set yang disimpan.
6. Jangan menilai model hanya dari accuracy. Untuk kasus churn, recall kelas `1`, precision, F1-score, confusion matrix, dan biaya bisnis FP/FN juga penting.

---

# Misi 1 — Cross-Validation

## Tujuan
Memahami apakah performa model cukup konsisten pada beberapa pembagian data, bukan hanya pada satu pembagian training/testing.

## Pertanyaan konsep
1. Apa perbedaan test set dengan validation fold?
2. Dalam 5-Fold Cross-Validation, berapa kali model dilatih dan divalidasi?
3. Mengapa cross-validation dilakukan pada data training, bukan dengan ikut memakai test set?
4. Jika dua model memiliki rata-rata accuracy serupa tetapi variasi skor berbeda, apa yang bisa kita pelajari dari variasi tersebut?
5. Mengapa kita dapat memakai `StratifiedKFold` untuk kasus ini?

## Tugas praktik
- Gunakan kembali fitur dan target yang sudah ditentukan pada studi kasus sebelumnya.
- Pastikan `customer_id` tidak menjadi fitur prediksi.
- Buat `Pipeline` yang memuat preprocessing dan Decision Tree dengan `max_depth=5`.
- Jalankan 5-Fold Stratified Cross-Validation pada data training.
- Catat skor setiap fold dan rata-rata untuk accuracy, precision, recall, serta F1-score.
- Amati juga variasi skor antarfold.

## Pertanyaan analisis
1. Apakah recall churn konsisten di setiap fold?
2. Apakah rata-rata cross-validation lebih informatif daripada satu skor saja? Mengapa?
3. Apakah cross-validation menjamin hasil pada data baru akan sama? Jelaskan.

---

# Misi 2 — Hyperparameter Tuning

## Tujuan
Menguji beberapa konfigurasi model secara sistematis menggunakan cross-validation.

## Pertanyaan konsep
1. Apa yang dimaksud hyperparameter?
2. Apa perbedaan `max_depth` dan parameter yang dipelajari model dari data?
3. Mengapa kita tidak sebaiknya memilih parameter berdasarkan hasil test set berulang kali?
4. Apakah parameter dengan accuracy tertinggi selalu paling sesuai untuk tujuan bisnis churn?

## Tugas praktik
- Bandingkan beberapa nilai `max_depth`, misalnya `3`, `5`, `7`, dan `10`.
- Gunakan pembagian fold yang sama untuk perbandingan yang lebih adil.
- Bandingkan rata-rata dan variasi accuracy serta recall kelas churn.
- Pilih kandidat model berdasarkan tujuan bisnis dan hasil validasi, bukan satu angka saja.

**Catatan:** daftar nilai tersebut adalah titik awal eksperimen, bukan jaminan bahwa salah satunya terbaik.

---

# Misi 3 — Mencoba Random Forest

## Tujuan
Membandingkan Decision Tree tunggal dengan model yang menggabungkan banyak pohon.

## Pertanyaan konsep
1. Apa perbedaan cara kerja Decision Tree dan Random Forest?
2. Mengapa menggabungkan banyak pohon bisa membantu?
3. Apa trade-off Random Forest dibanding Decision Tree dari sisi interpretasi, kompleksitas, dan waktu komputasi?
4. Apakah Random Forest pasti lebih baik? Mengapa?

## Tugas praktik
- Buat model Random Forest dengan preprocessing yang sesuai.
- Evaluasi menggunakan fold yang sama seperti kandidat Decision Tree.
- Bandingkan accuracy, precision, recall churn, F1-score, dan variasi antarfold.
- Catat alasan memilih model sementara.

---

# Misi 4 — Menentukan model sesuai kebutuhan bisnis

Perusahaan lebih khawatir melewatkan pelanggan yang akan churn daripada menghubungi beberapa pelanggan yang sebenarnya tidak akan churn. Namun, menghubungi pelanggan juga memiliki biaya.

Jawab:
1. Metrik apa yang perlu diprioritaskan dan mengapa?
2. Apa konsekuensi jika recall meningkat tetapi precision menurun?
3. Bagaimana biaya FP dan FN memengaruhi keputusan?
4. Apakah threshold harus dipilih berdasarkan test set atau data validasi? Jelaskan.

## Tugas praktik
- Bandingkan model menggunakan metrik yang sesuai tujuan.
- Jika menguji threshold, pilih threshold dengan data validasi atau prediksi out-of-fold dari training data.
- Jangan menganggap threshold lebih rendah pasti menghasilkan model bisnis yang lebih baik.

---

# Misi 5 — Evaluasi akhir

## Tujuan
Melakukan penilaian akhir yang lebih adil setelah model dan konfigurasi dipilih.

Langkah:
1. Tetapkan model dan parameter berdasarkan hasil training serta cross-validation.
2. Latih pipeline terpilih menggunakan seluruh data training.
3. Gunakan test set yang sejak awal disimpan dan tidak dipakai untuk pemilihan model.
4. Hitung confusion matrix, accuracy, precision, recall, dan F1-score.
5. Bandingkan hasil akhir dengan ekspektasi dari cross-validation.
6. Jelaskan keterbatasan hasil dan apakah model siap digunakan di dunia nyata.

## Kesimpulan untuk perusahaan

Tulis ringkasan singkat:
- Model yang dipilih dan alasannya.
- Rata-rata cross-validation dan variasi skornya.
- Hasil evaluasi akhir pada test set.
- Metrik churn yang paling relevan.
- Risiko, keterbatasan, dan data tambahan yang diperlukan sebelum penerapan nyata.

---

## Cara melanjutkan belajar

Mulai dari **Misi 1**. Jangan merasa harus menyelesaikan semua misi sekaligus. Kamu bisa mengirim pertanyaan, potongan kode, atau hasil output kapan pun kamu siap. Bantuan akan diberikan sesuai pertanyaanmu, tanpa langsung membocorkan seluruh solusi.
