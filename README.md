# Klasifikasi Citra Digital (jenis jenis kendaraan bermotor)
Proyek ini bertujuan untuk mengklasifikasikan jenis sepeda motor di lingkungan parkiran Institut Teknologi Sumatera (ITERA) menggunakan metode Convolutional Neural Network (CNN) dengan arsitektur MobileNetV2. Penelitian ini berfokus pada pengembangan model yang dapat membedakan empat jenis motor: bebek, sport, matic, dan trail, dengan tingkat akurasi tinggi.


### Read our paper on [Laporan Akhir](PCD_Kelompok01_REVISI.pdf)


## Gambaran Umum Sistem
Proyek ini memanfaatkan kecerdasan buatan, khususnya deep learning, untuk mengenali dan mengklasifikasikan objek. Kami mengimplementasikan arsitektur CNN, yang dikenal efisien dalam pengenalan citra, untuk menganalisis karakteristik visual unik dari setiap jenis motor. MobileNetV2 dipilih karena efisiensinya yang tinggi dalam komputasi dan kemampuannya untuk beroperasi pada perangkat dengan sumber daya terbatas, menjadikannya ideal untuk aplikasi praktis.

</br>
</br>

## Arsitektur

####  Ide Utama
Kami mengadopsi dan mengimplementasikan arsitektur MobileNetV2 untuk klasifikasi citra. Arsitektur ini dirancang untuk perangkat seluler dengan mengoptimalkan penggunaan memori dan daya komputasi melalui konsep depthwise separable convolutions. Dengan arsitektur ini, model dapat belajar mengenali fitur-fitur spasial dari gambar motor (seperti bentuk bodi, posisi setang, dan jenis ban) untuk membedakan antar jenis.

#### Arsitektur MobileNetV2:
![Alt text](images/arsitekturMobileNetV2.jpeg)

Figure 1. Diagram ini menunjukkan arsitektur MobileNetV2 yang digunakan dalam penelitian. Model ini terdiri dari lapisan konvolusi mendalam (depthwise) dan titik (pointwise) yang terhubung secara sekuensial. Arsitektur ini memungkinkan model untuk mencapai akurasi tinggi dengan jumlah parameter yang jauh lebih sedikit, sehingga efisien untuk digunakan.

#### Implementasi Penelitin:
![Alt text](images/implementasiModel.jpg)

Figure 2. Implementasi model dikembangkan menggunakan Deep Learning Frameworks dan dilatih selama 10 epoch dengan dataset yang dibagi menjadi 70% untuk data latih, 20% validasi dan 10% untuk pengujian.
1. Pengumpulan Data: Mengumpulkan 400 gambar untuk setiap jenis motor (bebek, sport, matic, trail) dari lingkungan parkiran ITERA.
2. Preprocessing Data: Melakukan normalisasi, resizing, dan augmentasi data untuk meningkatkan variasi dataset dan mencegah overfitting.
3. Pelatihan Model: Melatih model menggunakan arsitektur MobileNetV2 pada dataset yang sudah diproses.
4. Evaluasi Model: Mengevaluasi performa model menggunakan metrik akurasi dan loss untuk memastikan keandalannya.


## Visualisasi Hasil:
![Alt text](images/akurasi_loss_train.png)

Figure 3. Gambar di atas menunjukkan contoh hasil klasifikasi model. Model berhasil mengidentifikasi jenis motor yang berbeda dengan akurasi yang tinggi, seperti yang terlihat dari label yang sesuai pada setiap gambar. Visualisasi ini membuktikan kemampuan model dalam mengenali objek secara visual.

## Kesimpulan
Hasil implementasi menunjukkan bahwa model yang dibangun menggunakan arsitektur 
MobileNetV2 berhasil. Hal ini juga didukung oleh visualisasi grafik, di mana training loss 
menurun signifikan sementara validation loss cenderung stagnan pada akhir epoch. mencapai 
akurasi pelatihan sebesar 79.00% dan akurasi validasi sebesar 78.21% pada epoch ke-10.
Hasil evaluasi menunjukkan bahwa model yang dikembangkan mampu mengklasifikasikan jenis motor dengan akurasi tinggi, membuktikan efektivitas metode CNN dan arsitektur MobileNetV2 dalam tugas pengenalan objek di lingkungan nyata.

## Logsheet
1. Solafide Zamili | 121140201 | Teknik Informatika
2. Nasrul Alfin Prassetyo | 121140001 | Teknik informatika
3. Joanne Polama Putri Sembiring | 121140128 | Teknik Informatika
4. Dea Lisriani Safitri Waruwu | 121140208 | Teknik Informatika
5. Fadillah Rizky Jungjunan | 121140194 | Teknik Informatika
