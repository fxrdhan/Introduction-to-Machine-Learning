# Introduction to Machine Learning with Python

**Nama:** Firdaus Arif Ramadhani
**NIM:** 101032300131

Repositori ini berisi reproduksi kode, ringkasan, dan penjelasan teori per bab dari buku *Introduction to Machine Learning with Python* oleh Andreas C. Müller dan Sarah Guido. Dasar kode: [notebook pendamping penulis](https://github.com/amueller/introduction_to_ml_with_python).

## Bab 1 — Introduction

[Notebook reproduksi](01_Introduction_Reproduksi.ipynb)

Machine learning mempelajari pola dari data untuk membuat prediksi pada contoh baru. Bab ini memperkenalkan supervised dan unsupervised learning, generalisasi, serta alat Python: NumPy, SciPy, Matplotlib, pandas, dan scikit-learn.

Contoh klasifikasi Iris menggunakan 150 bunga dari tiga kelas dengan empat ukuran sepal dan petal. Data dibagi menjadi 112 sampel latih dan 38 sampel uji; scatter matrix membantu eksplorasi fitur. Model k-nearest neighbors dengan satu tetangga dilatih pada data latih dan dievaluasi terpisah. Pada split ini akurasi uji 0.97; angka tersebut adalah perkiraan untuk satu pembagian, bukan jaminan performa pada semua data baru.

## Bab 2 — Supervised Learning

[Notebook reproduksi](02_Supervised_Learning_Reproduksi.ipynb)

Pembelajaran terawasi memetakan fitur ke target berlabel untuk klasifikasi atau regresi. Bab ini membandingkan k-NN, model linear dan regularisasi, Naive Bayes, pohon keputusan, random forest, gradient boosting, SVM, serta jaringan saraf. Kompleksitas model menentukan trade-off underfitting dan overfitting; skor data uji membantu menilai generalisasi, bukan memilih parameter berulang kali.

Contoh juga menunjukkan pentingnya penskalaan berdasarkan data latih, perbedaan decision function dan probabilitas, serta klasifikasi multikelas. Beberapa contoh disesuaikan untuk pustaka modern dan CPU; grafik MLP inisialisasi menggunakan dua lapisan berisi 20 neuron, bukan 100 pada sumber. Peringatan konvergensi berarti optimisasi belum tentu mencapai toleransi.

## Bab 3 — Unsupervised Learning and Preprocessing

[Notebook reproduksi](03_Unsupervised_Learning_Reproduksi.ipynb)

Preprocessing mempelajari skala dari data latih agar evaluasi tidak bocor. PCA merangkum variasi, NMF membentuk representasi aditif nonnegatif, dan t-SNE memvisualisasikan kedekatan lokal. Bab ini juga membandingkan K-Means, clustering aglomeratif, dan DBSCAN serta metrik evaluasi seperti ARI.

Contoh NMF wajah disederhanakan untuk CPU: citra diperkecil dan model dilatih pada 120 wajah. Hasilnya tidak identik dengan buku; peringatan konvergensi menunjukkan batas iterasi tercapai sebelum toleransi.

## Bab 4 — Representing Data and Feature Engineering

[Notebook reproduksi](04_Representing_Data_Feature_Engineering_Reproduksi.ipynb)

Bab ini membahas one-hot encoding, binning, interaksi dan fitur polinomial, transformasi nonlinear, seleksi fitur, serta contoh data deret waktu. Transformasi harus dipelajari pada data latih dan diterapkan konsisten pada data uji.

Contoh polinomial menggunakan dataset diabetes sebagai pengganti Boston yang dihapus dari scikit-learn modern, sehingga hasilnya berbeda dari buku. API encoder disesuaikan; peringatan konvergensi pada beberapa model perlu diperhatikan.

## Menjalankan notebook

Buka notebook melalui tautan di atas atau tombol Open in Colab, lalu jalankan sel dari atas ke bawah pada runtime Python 3. Bab 2–4 memasang `mglearn` dari PyPI di sel persiapan. Contoh diuji pada CPU; versi pustaka dan inisialisasi dapat memengaruhi hasil.

## Status

Bab 1–4 telah direproduksi dan diuji. Bab 5–8 di luar lingkup saat ini.
