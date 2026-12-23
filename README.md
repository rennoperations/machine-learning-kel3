# Klasifikasi Varietas Beras Cammeo dan Osmancik

Proyek akhir mata kuliah Pembelajaran Mesin (KEB354), Topik 1, Program Studi Sarjana Kecerdasan Buatan, IPB University.

Proyek ini membandingkan **KNN**, **Decision Tree**, dan **SVM (RBF)** untuk membedakan dua varietas beras asal Turki, Cammeo dan Osmancik, berdasarkan tujuh fitur morfologi biji. Fitur sudah diekstraksi dari citra oleh pembuat dataset, sehingga tugasnya adalah klasifikasi biner pada data tabular.

## Hasil

| Model | CV macro-F1 (data latih) | Accuracy (uji) | Macro-F1 (uji) | Salah dari 762 |
|---|---|---|---|---|
| Baseline kelas mayoritas | 0,3639 ± 0,0002 | 0,5722 | 0,3639 | 326 |
| KNN (k = 21) | 0,9280 ± 0,0092 | 0,9134 | 0,9112 | 66 |
| Decision Tree (max_depth = 3) | 0,9247 ± 0,0079 | 0,9160 | 0,9136 | 64 |
| **SVM RBF (C = 10, gamma = 0,1), terpilih** | **0,9320 ± 0,0122** | 0,9134 | 0,9110 | 66 |

- SVM dipilih karena skor validasi silangnya tertinggi, sebelum data uji dibuka.
- Selisihnya dengan KNN (p = 1,0000) dan Decision Tree (p = 0,7744) tidak signifikan menurut uji McNemar.
- Fitur ukuran biji paling berpengaruh, sedangkan `Extent` hampir tidak berpengaruh.
- Kesalahan terutama terjadi pada biji yang ukurannya beririsan antarvarietas.

![Confusion matrix SVM pada data uji](hasil_rice/figures/11_confusion_matrix_terpilih.png)

## Metode

1. Audit data: 3.810 observasi, tanpa nilai hilang dan duplikat.
2. Stratified split 80:20 (3.048 latih, 762 uji), dengan `SEED = 42`.
3. EDA hanya pada data latih.
4. Tuning dengan `GridSearchCV`, stratified 5-fold, metrik macro-F1. `StandardScaler` berada di dalam `Pipeline` untuk KNN dan SVM agar tidak terjadi kebocoran data.
5. Evaluasi pada data uji, uji McNemar, dan analisis kesalahan.
6. Uji ketahanan: repeated CV 50 lipatan, ROC-AUC, dan grouped permutation importance.

## Isi repositori

| Berkas | Isi |
|---|---|
| `Topik1_Rice_Klasifikasi_Notebook_Final.ipynb` | Seluruh kode eksperimen beserta outputnya |
| `hasil_rice/` | Tabel CSV, `ringkasan.txt`, dan gambar di `figures/` |
| `Laporan_Proyek_Akhir_Topik1_Rice.docx`, `.pdf`, `.typ` | Laporan akhir dan sumber Typst |
| `assets/` | Logo, diagram alir, dan gambar lampiran laporan |

## Menjalankan ulang

```bash
pip install numpy==2.3.5 pandas==2.3.3 scikit-learn==1.8.0 scipy==1.16.3 matplotlib==3.10.7 ucimlrepo==0.0.7 jupyter
jupyter nbconvert --to notebook --execute --inplace Topik1_Rice_Klasifikasi_Notebook_Final.ipynb
```

Hasil di repositori ini dibuat dengan Python 3.14.4. Dataset diunduh otomatis dari UCI melalui `ucimlrepo`, jadi diperlukan koneksi internet.

## Dataset

Rice (Cammeo and Osmancik), UCI Machine Learning Repository, ID 545.
[Halaman dataset](https://archive.ics.uci.edu/dataset/545/rice+cammeo+and+osmancik) · DOI [10.24432/C5MW4Z](https://doi.org/10.24432/C5MW4Z) · Lisensi CC BY 4.0

> Cinar, I., & Koklu, M. (2019). Classification of rice varieties using artificial intelligence methods. *International Journal of Intelligent Systems and Applications in Engineering*, 7(3), 188-194.

## Keterbatasan

Dataset hanya memuat dua varietas asal Turki. Hasilnya belum tentu berlaku untuk varietas beras Indonesia, dan model lebih tepat dipakai sebagai alat bantu penyaringan awal.

## Kelompok 3

Sarah Aliyah, Muhammad Ridho Dwi Kuncoro, Nayla Shifa Aurelia, Ahmad Sauqhi Badrani, Muhammad Reza Ramadhan
