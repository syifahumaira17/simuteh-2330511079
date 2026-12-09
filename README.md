# SIMUTEH – Praktikum Computer Vision

Repository ini berisi dokumentasi dan hasil praktikum mata kuliah Computer Vision dengan studi kasus **SIMUTEH (Sistem Informasi Mutu Daun Teh)**. Proyek ini berfokus pada penerapan teknik pengolahan citra digital untuk menganalisis kondisi daun teh berdasarkan karakteristik warna, bentuk, tekstur, serta jumlah dan persentase bercak. Hasil analisis digunakan untuk mengklasifikasikan mutu daun ke dalam tiga kategori, yaitu sehat, bercak ringan, dan bercak berat.

## Identitas

- **Nama:** Syifa Humaira
- **NIM:** 2330511079
- **Kelas:** 7B
- **SEED:** 1079
- **Program Studi:** Teknik Informatika
- **Universitas:** Universitas Muhammadiyah Sukabumi
- **Tahun Akademik:** 2026/2027

## Repository dan Versi

- **Repository GitHub:** https://github.com/syifahumaira17/simuteh-2330511079
- **Tag versi terakhir:** `v0.8-cnn`

**Daftar tag versi repository:**

- `v0.1-praproses`
- `v0.2-tepi`
- `v0.3-morfologi`
- `v0.4-segmentasi`
- `v0.5-fitur`
- `v0.6-geometri`
- `v0.7-klasifikasi`
- `v0.8-cnn`

## Deskripsi Proyek

SIMUTEH merupakan proyek pengolahan citra digital untuk membantu proses penyortiran mutu daun teh berdasarkan kondisi bercak pada permukaan daun.

Proyek ini menggunakan dataset sintetis untuk menguji berbagai tahapan pengolahan citra, mulai dari persiapan lingkungan, prapemrosesan, deteksi tepi, morfologi, segmentasi, ekstraksi fitur, transformasi geometri, hingga klasifikasi menggunakan Machine Learning dan Deep Learning.

## Tujuan Proyek

1. Menerapkan teknik pengolahan citra digital menggunakan Python dan OpenCV.
2. Menganalisis karakteristik warna dan kualitas citra daun teh.
3. Melakukan prapemrosesan dan segmentasi daun serta bercak.
4. Mengekstraksi fitur warna, bentuk, dan tekstur.
5. Menerapkan transformasi geometri dan pencocokan citra.
6. Mengembangkan model klasifikasi mutu daun teh.
7. Membandingkan pendekatan Machine Learning dan Deep Learning.

## Dataset

Dataset dibuat secara sintetis menggunakan script `src/buat_dataset_sintetis.py` dengan SEED 1079.

Jumlah dataset awal sebanyak 60 citra:

- 20 citra daun sehat.
- 20 citra daun bercak ringan.
- 20 citra daun bercak berat.

Dataset memiliki lima kondisi pencahayaan:

- Normal.
- Gelap.
- Terang.
- Kontras rendah.
- Bayangan.

Dataset digunakan untuk pengujian berbagai metode pengolahan citra dan klasifikasi selama praktikum.

## Teknologi yang Digunakan

- Python
- OpenCV
- NumPy
- Matplotlib
- Pandas
- Scikit-image
- Scikit-learn
- TensorFlow dan Keras
- Google Colab
- Git dan GitHub

## Cara Menjalankan Proyek

1. Clone repository ke komputer:

   ```bash
   git clone https://github.com/syifahumaira17/simuteh-2330511079.git
   ```

2. Masuk ke direktori proyek:

   ```bash
   cd simuteh-2330511079
   ```

3. Instal library yang dibutuhkan:

   ```bash
   pip install -r requirements.txt
   ```

4. Buka notebook pada folder `notebook/` menggunakan Google Colab atau Jupyter Notebook.

5. Pastikan dataset dan modul pendukung tersedia pada direktori yang sesuai.

6. Jalankan notebook sesuai urutan praktikum menggunakan **Runtime > Restart session and run all**.

Dataset sintetis dibuat menggunakan SEED 1079 agar proses pembangkitan data dapat dilakukan secara konsisten.

## Struktur Repository

```text
simuteh-2330511079/
│
├── data/
│   └── sintetis/
│       ├── citra/
│       ├── mask_bercak/
│       └── mask_daun/
│
├── hasil/
│
├── laporan/
│
├── notebook/
│
├── src/
│
├── requirements.txt
└── README.md
```

**Keterangan folder:**

- `data/` berisi dataset sintetis berupa citra daun teh, mask bercak, dan mask daun.
- `hasil/` menyimpan visualisasi, tabel evaluasi, parameter, dan hasil eksperimen.
- `laporan/` berisi laporan serta slide presentasi praktikum.
- `notebook/` berisi notebook untuk pelaksanaan setiap pertemuan praktikum.
- `src/` berisi script Python dan modul pendukung pengolahan citra.
- `requirements.txt` berisi daftar library Python yang diperlukan.
- `README.md` berisi dokumentasi proyek dan hasil praktikum.

---

# Dokumentasi Praktikum

## P1: Persiapan Lingkungan dan Dataset

Praktikum P1 membahas persiapan lingkungan pemrograman yang digunakan dalam pengembangan proyek SIMUTEH. Tahapan pengerjaan meliputi pemeriksaan lingkungan kerja, persiapan library pengolahan citra, pengaturan struktur direktori, serta pembuatan dataset sintetis.

**Hasil praktikum:**

- Lingkungan pemrograman disiapkan untuk menjalankan proses pengolahan citra.
- Library yang diperlukan berhasil digunakan.
- Dataset sintetis daun teh dibuat menggunakan script `src/buat_dataset_sintetis.py`.
- SEED yang digunakan adalah 1079.

## P2: Citra Digital dan Ruang Warna

Praktikum P2 membahas konsep dasar citra digital, representasi piksel, sampling, kuantisasi, serta ruang warna. Pengujian dilakukan untuk memahami informasi yang terkandung dalam setiap kanal warna citra daun teh.

**Hasil praktikum:**

- Melakukan pemisahan kanal warna B, G, dan R.
- Melakukan konversi citra ke grayscale dan HSV.
- Mengamati kanal H, S, dan V.
- Membandingkan hasil sampling dan kuantisasi citra.
- Menganalisis keterpisahan kanal warna terhadap area bercak.

## P3: Histogram dan Perbaikan Kontras

Praktikum P3 membahas analisis distribusi intensitas piksel menggunakan histogram untuk memahami karakteristik citra daun teh pada berbagai kondisi pencahayaan.

**Hasil praktikum:**

- Membuat histogram citra untuk menganalisis distribusi intensitas piksel.
- Membandingkan histogram pada beberapa kondisi pencahayaan.
- Menguji metode perbaikan kontras menggunakan Histogram Equalization dan CLAHE.
- Mengamati perubahan kualitas citra setelah proses peningkatan kontras.

## P4: Penapisan Citra

Praktikum P4 membahas penerapan metode penapisan untuk mengurangi derau dan memperbaiki kualitas citra daun teh sebelum dilakukan tahapan pengolahan lebih lanjut.

**Hasil praktikum:**

- Menguji beberapa metode penapisan citra.
- Membandingkan hasil filter berdasarkan kemampuan mengurangi derau.
- Mengamati perubahan detail dan kualitas citra setelah proses penapisan.
- Menganalisis metode penapisan yang sesuai untuk citra daun teh.

**Tag versi P1–P4:** `v0.1-praproses`

## P5: Deteksi Tepi

Praktikum P5 membahas penerapan metode deteksi tepi untuk memperoleh informasi batas objek daun serta area bercak pada permukaan daun teh.

Pengujian dilakukan menggunakan metode deteksi tepi Canny dengan variasi parameter dan kondisi pencahayaan.

**Hasil praktikum:**

- Menguji metode deteksi tepi Canny.
- Membandingkan hasil deteksi tepi pada beberapa kondisi citra.
- Mengamati pengaruh parameter terhadap hasil deteksi batas objek.
- Menyimpan hasil visualisasi pengujian dalam folder `hasil`.

**Tag versi:** `v0.2-tepi`

## P6: Morfologi dan Analisis Bercak

Praktikum P6 membahas operasi morfologi dan analisis komponen untuk mengidentifikasi area bercak pada daun teh.

**Hasil praktikum:**

- Melakukan operasi morfologi untuk memperbaiki mask bercak.
- Melakukan pengukuran komponen dan penyaringan bercak.
- Menghitung persentase area bercak.
- Mengelompokkan mutu daun menjadi sehat, bercak ringan, dan bercak berat.

Pengujian dilakukan terhadap 60 citra daun teh.

**Hasil evaluasi:**

- Galat absolut rerata persentase bercak: 0,615.
- Korelasi persentase bercak prediksi dan acuan: 0,954.
- Akurasi klasifikasi: 86,7%.
- Jumlah citra yang diuji: 60.

**Tag versi:** `v0.3-morfologi`

## P7: Segmentasi Citra

Praktikum P7 membahas proses segmentasi untuk memisahkan objek daun dari latar belakang serta memperoleh area yang akan dianalisis lebih lanjut.

**Hasil praktikum:**

- Menerapkan metode segmentasi pada citra daun teh.
- Membandingkan hasil segmentasi berdasarkan metode yang digunakan.
- Mengamati hasil pemisahan objek daun dan area bercak.
- Melakukan evaluasi terhadap hasil segmentasi.

**Tag versi:** `v0.4-segmentasi`

## P8: Ujian Tengah Semester

P8 merupakan kegiatan Ujian Tengah Semester (UTS), sehingga tidak terdapat praktikum yang dimasukkan ke dalam dokumentasi praktikum.

## P9: Ekstraksi Fitur

Praktikum P9 membahas proses ekstraksi fitur untuk memperoleh karakteristik citra daun teh yang dapat digunakan sebagai masukan dalam proses klasifikasi.

**Hasil praktikum:**

- Mengekstraksi fitur warna.
- Mengekstraksi fitur bentuk.
- Mengekstraksi fitur tekstur.
- Menganalisis karakteristik fitur yang dihasilkan.
- Menyiapkan fitur sebagai masukan untuk proses klasifikasi.

**Tag versi:** `v0.5-fitur`

## P10: Transformasi Geometri dan Pencocokan Citra

Praktikum P10 membahas transformasi geometri dan pencocokan citra untuk memahami perubahan posisi, ukuran, dan orientasi citra serta kesesuaian fitur antar citra.

**Hasil praktikum:**

- Menguji transformasi geometri pada citra.
- Membandingkan metode interpolasi.
- Melakukan pencocokan fitur antar citra.
- Mengevaluasi hasil pencocokan dan transformasi.

**Tag versi:** `v0.6-geometri`

## P11: Klasifikasi Menggunakan KNN dan SVM

Praktikum P11 membahas penerapan algoritma Machine Learning untuk mengklasifikasikan mutu daun teh berdasarkan fitur hasil ekstraksi.

Algoritma yang digunakan adalah K-Nearest Neighbors (KNN) dan Support Vector Machine (SVM).

**Hasil praktikum:**

- Melakukan pengujian algoritma KNN.
- Melakukan pengujian algoritma SVM.
- Membandingkan hasil klasifikasi menggunakan metrik evaluasi.
- Mengevaluasi performa model berdasarkan hasil pengujian.

**Hasil pengujian SVM:**

- Akurasi: 98,3%.
- F1-score: 0,983.

**Tag versi:** `v0.7-klasifikasi`

## P12: CNN dan Transfer Learning

Praktikum P12 membahas penerapan Deep Learning menggunakan Convolutional Neural Network (CNN), augmentasi data, dan transfer learning dengan arsitektur MobileNetV2.

**Hasil praktikum:**

- Melatih model CNN dari awal.
- Menguji CNN dengan augmentasi data.
- Menerapkan transfer learning MobileNetV2.
- Melakukan fine-tuning model.
- Membandingkan hasil evaluasi setiap model.

**Perbandingan hasil pengujian:**

| Metode | Akurasi | F1-score |
|---|---:|---:|
| CNN from Scratch | 61,7% | 0,611 |
| CNN + Augmentasi | 51,7% | 0,441 |
| MobileNetV2 Head Only | 95,0% | 0,949 |
| MobileNetV2 Fine-Tuning | 95,0% | 0,950 |

Hasil pengujian menunjukkan bahwa MobileNetV2 dengan fine-tuning memperoleh F1-score tertinggi di antara eksperimen P12.

**Tag versi:** `v0.8-cnn`

---

## Kesimpulan

Berdasarkan rangkaian praktikum Computer Vision, proyek SIMUTEH dikembangkan melalui beberapa tahapan, mulai dari pengenalan citra digital, prapemrosesan, deteksi tepi, morfologi, segmentasi, ekstraksi fitur, transformasi geometri, hingga klasifikasi menggunakan Machine Learning dan Deep Learning.

Hasil pengujian menunjukkan bahwa metode SVM pada praktikum P11 memperoleh akurasi sebesar 98,3% dan F1-score sebesar 0,983. Sementara itu, pada praktikum P12, transfer learning MobileNetV2 dengan fine-tuning memperoleh akurasi 95,0% dan F1-score 0,950.

Melalui rangkaian praktikum ini, diperoleh pemahaman mengenai penerapan teknik pengolahan citra digital untuk membantu proses analisis dan klasifikasi mutu daun teh.

## Catatan

Seluruh hasil evaluasi dalam dokumentasi ini mengacu pada hasil eksperimen dan dataset yang digunakan selama praktikum. Hasil tersebut merupakan hasil pengujian pada dataset SIMUTEH dan belum dapat digeneralisasikan untuk seluruh kondisi daun teh di lapangan.

## Sumber dan Penggunaan Bantuan

Dalam pengerjaan proyek ini, referensi pembelajaran dan bantuan AI digunakan secara bertanggung jawab untuk membantu memahami materi, pemrograman, dan penyelesaian kendala teknis. Kode dan hasil praktikum diperiksa serta disesuaikan dengan kebutuhan proyek.
