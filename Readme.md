# 🌱 Prediksi Luas Panen Sayuran Kabupaten Bogor (2020 - 2026)

Halo! Selamat datang di repositori ini. Dokumentasi ini disusun oleh **Taufik Ramlan Alfiansyah** untuk merangkum perjalanan data di balik pemodelan _Machine Learning_ yang memprediksi luas panen sayuran di Kabupaten Bogor.

Proyek ini tidak hanya sekadar tentang menulis kode, tetapi tentang bagaimana kita bisa memanfaatkan data historis untuk meraba masa depan, sehingga pengambilan keputusan di sektor pertanian bisa lebih terukur dan efisien.

---

## 🎯 Mengapa Proyek Ini Penting?

Sektor pertanian sangat rentan terhadap fluktuasi—baik karena faktor iklim, ketersediaan lahan, maupun tren pasar. Lewat proyek ini, kita membangun sebuah **Sistem Peramalan (Forecasting)** menggunakan algoritma _Random Forest Regressor_.

Tujuannya? Agar pemerintah daerah, penyuluh pertanian, maupun pemangku kepentingan lainnya bisa memiliki "radar" mengenai seberapa besar potensi panen di tahun 2026. Dengan begitu, alokasi subsidi pupuk, distribusi bibit, dan infrastruktur bisa diarahkan tepat sasaran.

---

## 💡 Insight & Temuan Utama (2020 - 2025)

Dari proses _Exploratory Data Analysis_ (EDA) dan hasil prediksi, kita menemukan beberapa _insight_ krusial yang bisa menjadi landasan kebijakan:

1. **Dominasi Wilayah (The Powerhouses):** Kecamatan **Kemang** secara konsisten mendominasi sebagai sentra produksi sayuran terbesar di Kabupaten Bogor. Ini mengindikasikan bahwa Kemang adalah wilayah strategis yang infrastruktur pertanian dan rantai pasoknya (seperti akses jalan dan irigasi) harus diprioritaskan perawatannya.
2. **Komoditas Bertahan Banting:** Sayuran daun seperti **Bayam** dan **Kangkung** memimpin grafik luas panen. Karakteristik pertumbuhannya yang cepat dan permintaan pasar harian yang tinggi menjadikannya komoditas "tulang punggung" bagi para petani lokal.
3. **Pentingnya Rekam Jejak (Lag Factors):** Dari analisis _Feature Importance_, kita melihat bahwa luas panen satu tahun sebelumnya (`lag_1`) sangat memengaruhi hasil tahun berikutnya. Pertanian adalah siklus; keberhasilan modal dan panen petani di tahun ini menentukan seberapa luas lahan yang berani mereka garap di tahun depan.

---

## 🧠 Dapur Algoritma: Bagaimana Model Ini Belajar?

Membangun prediksi untuk data dunia nyata yang rentang nilainya sangat ekstrem (ada kecamatan yang panen hanya 10 hektar, ada yang menembus 50.000 hektar) bukanlah hal yang mudah. Berikut adalah racikan teknis yang membuat model kita bisa bekerja dengan baik:

- **Meredam Ekstremitas dengan _Log Transformation_:** Untuk mencegah AI kita "kaget" dengan angka puluhan ribu hektar, kita menekan rentang data tersebut menggunakan transformasi logaritmik (`np.log1p`). Hasilnya? Model menjadi jauh lebih stabil, error (MAE/RMSE) menyusut tajam, dan prediksi menjadi lebih masuk akal.
- **Melawan _Overfitting_ dengan Penalti:** Awalnya, model kita terlalu "menghafal" data lama (_overfitting_). Untuk mengatasinya, kita membatasi kedalaman cara berpikirnya (`max_depth=7`) dan memaksanya untuk tidak hanya fokus pada satu faktor saja (`max_features=0.8`). Hal ini terbukti menyempitkan jarak antara _Training_ dan _Validation Score_ pada _Learning Curve_, menandakan model sudah siap untuk melihat data baru.

- **Metode Ujian (Proxy Evaluation):** Karena tahun 2026 belum terjadi, kita tidak bisa secara matematis menilai keakuratannya. Oleh karena itu, kita melakukan simulasi: kita uji AI ini untuk menebak tahun **2025** yang datanya sudah kita ketahui. Setelah AI terbukti mencetak akurasi (_R2 Score_) yang solid dan selisih _error_ yang wajar di tahun 2025, barulah kita mempercayakan algoritma tersebut untuk meramal tahun 2026.

---

## 🚀 Kesimpulan & Rekomendasi Masa Depan

Model _Random Forest_ yang telah dioptimasi ini sudah cukup andal untuk dijadikan _baseline_ prediksi tata guna lahan. Angka proyeksi 2026 bisa langsung digunakan oleh Dinas Pertanian untuk memetakan kuota program subsidi tingkat kecamatan.

**Ruang untuk Berkembang:**
Di masa depan, keakuratan model ini bisa didongkrak secara eksponensial dengan menambahkan variabel eksternal seperti:

- **Data Cuaca (BMKG):** Curah hujan dan suhu rata-rata bulanan.
- **Faktor Ekonomi:** Harga jual rata-rata komoditas di tahun sebelumnya.

---

### 🛠️ Tech Stack

- **Bahasa:** Python 3.11
- **Manipulasi Data:** Pandas, NumPy
- **Visualisasi:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-Learn (_Random Forest Regressor, Validation Curves_)

*(Terima kasih telah membaca! Jangan ragu untuk mengeksplorasi file *Jupyter Notebook* di repositori ini untuk melihat *source code* lengkap dan proses visualisasinya secara langsung.)*
