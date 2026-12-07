# Tugas Praktikum JS 15

**Nama:** Muhammad Fattahul Alim
**NIM:** 244107020018
**Kelas:** TI - 3G

## Deskripsi
Praktikum ini melanjutkan praktikum 1, yaitu model klasifikasi gambar Day vs Night yang memakai fitur HOG dan Neural Network. Di praktikum 2, model (`day_night_model.h5`) dan scaler (`scaler.pkl`) dibungkus jadi aplikasi web Flask, lalu dijalankan di dalam Docker container.

Rencana awalnya adalah deploy ke Hugging Face Spaces. Tapi saat membuat Space, opsi Docker dan Gradio ditandai berbayar (Paid) dan hanya Static yang bisa dipilih, sedangkan Static tidak bisa menjalankan Flask dan TensorFlow. Jadi deployment dilakukan secara lokal memakai Docker Desktop. Tujuan praktikum tetap tercapai karena aplikasi berjalan penuh di dalam container.

## Dokumentasi 
1.  build image dan menjalankan container
```
docker build -t daynight .
``` 

```
docker run -p 7860:7860 daynight
```
Setelah berjalan, log menampilkan tulisan "System Loaded Successfully", artinya model dan scaler berhasil dimuat.

![Terminal: System Loaded Successfully](daynight-project/screenshots/build-success.png)

2. Tampilan awal aplikasi:
![Tampilan awal](daynight-project/screenshots/tampilan-awal.png)

3. Pengujian: Aplikasi dibuka lewat `http://localhost:7860`. Gambar siang dan gambar malam diupload satu per satu, lalu tombol Prediksi diklik.

**Prediksi Siang**
![Gambar siang](daynight-project/screenshots/gambar-siang.png)
![Prediksi siang](daynight-project/screenshots/prediksi-siang.png)
**Prediksi Malam**
![Gambar malam](daynight-project/screenshots/gambar-malam.png)
![Prediksi malam](daynight-project/screenshots/prediksi-malam.png)   

