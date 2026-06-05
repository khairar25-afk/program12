# Penjelasan Program 12

Program mendeteksi jumlah orang dalam gambar menggunakan empat Haar Cascade classifier dari OpenCV: frontal face, full body, upper body, dan profile face. Jumlah akhir diambil dari nilai tertinggi di antara semua classifier.

## Hasil Pengujian

### 01.jpg

| Classifier       | Jumlah Deteksi |
|------------------|----------------|
| Muka (frontal)   | 0            |
| Tubuh penuh      | 0            |
| Tubuh atas       | 5            |
| Wajah samping    | 0            |
| Wajah samping flip | 2          |
| **Total terdeteksi** | **5**       |

**Analisis:**

- Classifier yang paling banyak mendeteksi adalah **Atas** dengan 5 deteksi.
- Terdapat selisih moderat (5) antar classifier, menunjukkan tidak semua orang menghadap ke depan.
- Deteksi wajah samping lebih dominan dari wajah frontal, kemungkinan banyak orang menghadap ke samping atau membelakangi kamera.
- Classifier tubuh penuh tidak mendeteksi siapapun, kemungkinan gambar hanya menampilkan bagian atas tubuh atau orang saling menutupi satu sama lain.

### 02.jpg

| Classifier       | Jumlah Deteksi |
|------------------|----------------|
| Muka (frontal)   | 26            |
| Tubuh penuh      | 1            |
| Tubuh atas       | 3            |
| Wajah samping    | 6            |
| Wajah samping flip | 14          |
| **Total terdeteksi** | **26**       |

**Analisis:**

- Classifier yang paling banyak mendeteksi adalah **Muka** dengan 26 deteksi.
- Terdapat selisih besar (25) antara hasil classifier tertinggi dan terendah, menunjukkan gambar memiliki variasi pose yang signifikan.
- Classifier tubuh hanya mendeteksi 1 orang jauh lebih sedikit dari classifier muka (26), kemungkinan tubuh banyak yang terpotong atau tertutup.
- Meskipun terdeteksi 26 orang, jumlah sebenarnya kemungkinan lebih banyak karena Haar Cascade tidak mampu mendeteksi wajah yang saling menutupi atau berukuran terlalu kecil di kerumunan padat.

### 03.jpg

| Classifier       | Jumlah Deteksi |
|------------------|----------------|
| Muka (frontal)   | 8            |
| Tubuh penuh      | 2            |
| Tubuh atas       | 5            |
| Wajah samping    | 2            |
| Wajah samping flip | 2          |
| **Total terdeteksi** | **8**       |

**Analisis:**

- Classifier yang paling banyak mendeteksi adalah **Muka** dengan 8 deteksi.
- Terdapat selisih moderat (6) antar classifier, menunjukkan tidak semua orang menghadap ke depan.
- Classifier tubuh hanya mendeteksi 2 orang jauh lebih sedikit dari classifier muka (8), kemungkinan tubuh banyak yang terpotong atau tertutup.

## Kesimpulan

Haar Cascade bekerja paling baik pada kondisi berikut:
- Wajah menghadap lurus ke depan
- Tidak saling menutupi antar orang
- Ukuran wajah cukup besar dalam gambar
- Pencahayaan yang cukup dan merata

Untuk deteksi yang lebih akurat pada kerumunan padat atau berbagai pose, disarankan menggunakan metode deep learning seperti YOLO atau HOG+SVM.
