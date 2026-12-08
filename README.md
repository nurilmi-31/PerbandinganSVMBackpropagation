# Analisis Komparatif Kinerja Algoritma Backpropagation dan Support Vector Machine dalam Deteksi Phishing Menggunakan Dataset PhiUSIIL

Repositori ini berisi dataset dan notebook penelitian yang membandingkan kinerja algoritma Backpropagation dan Support Vector Machine (SVM) dalam mendeteksi URL phishing dan legitimate menggunakan dataset PhiUSIIL. Penelitian dilakukan melalui pengujian beberapa fungsi aktivasi dan kernel, serta optimasi hyperparameter untuk memperoleh konfigurasi model terbaik.

## Dataset

Dataset yang digunakan adalah **PhiUSIIL Phishing URL Dataset** yang diperoleh dari UCI Machine Learning Repository. Dataset awal terdiri atas 235.795 data URL dengan 56 kolom, termasuk fitur karakteristik URL dan halaman web serta label klasifikasi.

Dataset memiliki dua kelas:

| Label | Kelas | Jumlah Data Awal |
|---|---|---:|
| 0 | Phishing | 100.945 |
| 1 | Legitimate | 134.850 |
| | **Total** | **235.795** |

Berdasarkan pemeriksaan kualitas data, ditemukan 425 URL duplikat yang kemudian dihapus. Setelah pembersihan, dataset berjumlah 235.370 data, tanpa nilai kosong, nilai tak hingga, maupun URL dengan label yang bertentangan.

Penelitian menggunakan 20.000 sampel yang dipilih secara stratified dengan `random_state=42`. Dari 45 fitur kandidat, dipilih 20 fitur terbaik menggunakan metode Mutual Information (`SelectKBest`).

Prapemrosesan dilakukan melalui tahapan pemeriksaan kualitas data, penghapusan URL duplikat, pemisahan fitur dan label, seleksi fitur, imputasi menggunakan median, serta normalisasi menggunakan `MinMaxScaler`. Proses seleksi fitur, imputasi, dan normalisasi diterapkan melalui pipeline untuk menghindari kebocoran data.

## Konfigurasi Eksperimen

Dataset dibagi menjadi data latih dan data uji menggunakan Stratified Train-Test Split dengan proporsi 80:20.

Penelitian menggunakan dua algoritma dengan beberapa skenario pengujian:

**1. Backpropagation**

Pengujian dilakukan menggunakan empat fungsi aktivasi:

- Sigmoid
- Tanh
- ReLU
- Leaky ReLU

Parameter dasar yang digunakan adalah hidden neuron = 10, learning rate = 0,1, maksimum epoch = 100, batch size = 64, validation fraction = 0,1, dan patience = 10.

Optimasi hyperparameter dilakukan terhadap variasi fungsi aktivasi, jumlah hidden neuron (10, 20, 40), dan learning rate sesuai masing-masing fungsi aktivasi.

Konfigurasi terbaik:
- Activation: `tanh`
- Hidden neuron: `40`
- Learning rate: `0.5`
- F1-Score CV: `0.9945`

**2. Support Vector Machine (SVM)**

Pengujian dilakukan menggunakan empat kernel:

- Linear
- Polynomial (Poly)
- Radial Basis Function (RBF)
- Sigmoid

Optimasi hyperparameter dilakukan terhadap parameter C, gamma, dan degree sesuai jenis kernel.

Konfigurasi terbaik:
- Kernel: `rbf`
- C: `100`
- Gamma: `scale`
- F1-Score CV: `0.9961`

Optimasi kedua algoritma menggunakan GridSearchCV dengan Stratified 5-Fold Cross-Validation. Pemilihan model terbaik didasarkan pada nilai rata-rata F1-Score cross-validation.

Evaluasi dilakukan menggunakan Accuracy, Precision, Recall, F1-Score, ROC-AUC, Confusion Matrix, dan waktu komputasi. Kelas positif dalam evaluasi adalah phishing (label 0).

## Cara Menjalankan

1. Unduh atau clone repositori:

```bash
git clone https://github.com/nurilmi-31/PerbandinganSVMBackpropagation.git
```

2. Masuk ke direktori repositori:

```bash
cd REPOSITORY
```

3. Instal Python dan pustaka yang digunakan:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

4. Pastikan file `PhiUSIIL_Phishing_URL_Dataset.csv` berada pada direktori yang sama dengan notebook.

5. Jalankan Jupyter Notebook:

```bash
jupyter notebook
```

6. Buka notebook `svmbackpropagation.ipynb` dan jalankan seluruh sel secara berurutan dari atas ke bawah.

Notebook akan menjalankan pemeriksaan dataset, prapemrosesan, seleksi fitur, pengujian baseline, optimasi hyperparameter, evaluasi model, dan visualisasi hasil eksperimen.

## Ringkasan Hasil

Hasil perbandingan konfigurasi terbaik dari masing-masing algoritma:

| Metrik | Backpropagation (Tanh) | SVM (RBF) |
|---|---:|---:|
| F1-Score CV | 0,9945 | **0,9961** |
| Accuracy | 0,9958 | **0,9970** |
| Precision | 0,9959 | **0,9971** |
| Recall | 0,9941 | **0,9959** |
| F1-Score | 0,9950 | **0,9965** |
| ROC-AUC | **0,9998** | 0,9998 |
| Waktu komputasi total (s) | 199,30 | **99,83** |

Confusion Matrix dari kedua model:

**Backpropagation (Tanh)**

| Aktual / Prediksi | Phishing | Legitimate |
|---|---:|---:|
| Phishing | 1.698 | 10 |
| Legitimate | 7 | 2.285 |

**SVM (RBF)**

| Aktual / Prediksi | Phishing | Legitimate |
|---|---:|---:|
| Phishing | 1.701 | 7 |
| Legitimate | 5 | 2.287 |

Berdasarkan hasil pengujian, SVM dengan kernel RBF menghasilkan kinerja terbaik dengan F1-Score sebesar 0,9965 dan Accuracy sebesar 0,9970. Model ini juga menghasilkan kesalahan klasifikasi lebih sedikit, yaitu 12 kesalahan, dibandingkan Backpropagation dengan 17 kesalahan.

Dari sisi komputasi, SVM (RBF) membutuhkan waktu sekitar 99,83 detik, sedangkan Backpropagation membutuhkan sekitar 199,30 detik, termasuk proses tuning, pelatihan, dan prediksi.

Hasil tersebut menunjukkan bahwa SVM dengan kernel RBF memberikan kinerja klasifikasi dan efisiensi komputasi yang lebih baik pada skenario pengujian yang dilakukan.

## Keterbatasan

Beberapa keterbatasan dalam penelitian ini meliputi:

1. Pengujian menggunakan 20.000 sampel dari dataset PhiUSIIL setelah proses pembersihan, sehingga belum mencakup seluruh data yang tersedia.
2. Seleksi fitur dibatasi pada 20 fitur terbaik berdasarkan Mutual Information, sehingga fitur lain yang berpotensi memberikan informasi tambahan tidak digunakan.
3. Variasi hyperparameter yang diuji terbatas pada ruang pencarian yang telah ditentukan dalam GridSearchCV.
4. Penelitian hanya membandingkan dua algoritma, yaitu Backpropagation dan SVM, sehingga belum menggambarkan perbandingan dengan algoritma klasifikasi lainnya.
5. Waktu komputasi dapat berbeda bergantung pada spesifikasi perangkat keras dan lingkungan eksekusi.

Penelitian selanjutnya dapat menggunakan seluruh dataset, menguji variasi seleksi fitur dan hyperparameter yang lebih luas, serta membandingkan algoritma klasifikasi lainnya untuk memperoleh gambaran kinerja deteksi phishing yang lebih komprehensif.
