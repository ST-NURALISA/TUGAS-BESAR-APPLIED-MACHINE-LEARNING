TUGAS MID
APPLIED MACHINE LEARNING
RUNAL REZKIAWAN, S.KOM.,M.T
  
 

OLEH:
NAMA 	: ST.NURALISA
NIM 	: 105841108123
KELAS	 : 5AI-B


PROGRAM STUDI INFORMATIKA
FAKULTAS TEKNIK
UNIVERSITAS MUHAMMADIYAH MAKASSAR
   					2025

1.	MATERI RINGKAS
Random Forest Classifier (Ringkas)
Random Forest Classifier adalah algoritma machine learning berbasis ensemble, yaitu menggabungkan banyak Decision Tree untuk menghasilkan prediksi yang lebih akurat dan stabil. Setiap pohon keputusan dalam hutan dibuat dari sampel data yang berbeda, lalu hasil prediksi seluruh pohon digabungkan melalui voting.
Kelebihan Random Forest
•	Akurat dan stabil, karena menggabungkan banyak pohon.
•	Tahan terhadap overfitting dibanding single decision tree.
•	Dapat menangani data numerik maupun kategorikal.
•	Cocok untuk dataset dengan banyak fitur.
•	Memberikan feature importance untuk melihat fitur paling berpengaruh.
Cara Kerja Singkat
•	Dataset di-sampling berkali-kali (bootstrap).
•	Untuk tiap sampel, dibentuk satu decision tree.
•	Semua pohon melakukan prediksi.
•	Hasil akhir diambil dari mayoritas voting.
Alasan Dipilih untuk Proyek Ini
•	Data berupa jumlah siswa numerik, cocok untuk Random Forest.
•	Model mampu mencari pola perbandingan laki-laki dan perempuan dengan stabil.
•	Memberikan akurasi tinggi untuk klasifikasi dominasi gender.
•	Tidak mudah terpengaruh noise atau outlier.




2.	LANGKAH LANGKAH PROGRAM 
A.	Source Code Import Library
 tahap awal dalam proses analisis data, yaitu import library yang diperlukan untuk menjalankan seluruh tahapan machine learning. Pada bagian ini, berbagai pustaka penting disiapkan untuk membantu pengolahan data, visualisasi, pemodelan, dan evaluasi. Library seperti pandas dan numpy digunakan untuk membaca serta memanipulasi data, sementara matplotlib dan seaborn digunakan untuk menampilkan grafik dan visualisasi statistik. Selain itu, fungsi-fungsi dari sklearn juga diimpor, seperti train_test_split untuk membagi data latih dan uji, MinMaxScaler dan OneHotEncoder untuk melakukan transformasi data, RandomForestClassifier untuk membangun model prediksi, serta berbagai metrik evaluasi seperti confusion_matrix, accuracy_score, f1_score, dan classification_report untuk menilai kinerja model. Tahap ini memastikan seluruh alat siap digunakan pada proses selanjutnya.
B.	Source Code
untuk memuat dataset dari file ba.xlsx ke dalam dataframe dan menampilkan lima baris pertama untuk melihat isi data awal. Ini termasuk tahap Data Understanding untuk memastikan data berhasil dibaca dan memahami struktur dasarnya.
Output 
 C.	Source Code
 untuk menampilkan informasi struktur data seperti jumlah baris, jumlah kolom, tipe data, dan data yang kosong. Sementara itu, df.describe() menampilkan statistik deskriptif seperti nilai minimum, maksimum, mean, dan standar deviasi untuk kolom numerik. Tahap ini membantu memahami kondisi awal data sebelum dilakukan pembersihan.
Output
 D.	Source Code
 Narasi
proses pembersihan data agar siap digunakan dalam pemodelan. Pertama, df.drop_duplicates() digunakan untuk menghapus baris data yang duplikat. Setelah itu, kolom numerik dan kategorikal dipisahkan menggunakan select_dtypes(). Nilai kosong pada kolom numerik diisi menggunakan median, sedangkan nilai kosong pada kolom kategorikal diisi menggunakan mode (nilai yang paling sering muncul). Langkah ini memastikan data bebas duplikasi dan tidak memiliki nilai hilang sebelum masuk ke tahap transformasi dan modeling.
E.	Source Code
 merupakan bagian dari Data Preparation, khususnya untuk menangani outlier. Fungsi remove_outliers_iqr() digunakan untuk mendeteksi dan membatasi nilai outlier pada setiap kolom numerik menggunakan metode IQR (Interquartile Range). Pada setiap kolom, dihitung Q1, Q3, dan IQR, lalu ditentukan batas bawah dan batas atas. Nilai yang berada di luar rentang tersebut diganti dengan batas terdekat (lower atau upper) agar tidak terlalu ekstrem. Setelah fungsi dijalankan pada semua kolom numerik, data menjadi lebih bersih dan stabil untuk diproses oleh model. Output "Data Cleaning Selesai!" menandakan pembersihan outlier selesai, lalu df.head() menampilkan hasil data yang telah dibersihkan.
  G.	Source Code
 merupakan tahap Feature Engineering, yaitu proses menciptakan fitur-fitur baru dari data yang sudah ada untuk memperkaya informasi yang dapat digunakan dalam analisis atau pemodelan. Dalam hal ini, kamu membuat dua fitur baru berupa Total_Laki dan Total_Perempuan dengan menjumlahkan seluruh kategori jumlah siswa laki-laki dan perempuan. Selanjutnya, kamu membuat fitur Gender_Dominance yang menunjukkan kelompok mana yang lebih dominan di setiap provinsi, dengan memberikan nilai 1 jika jumlah laki-laki lebih besar, dan 0 jika perempuan lebih banyak atau sama. Pembuatan fitur tambahan seperti ini membantu model memahami pola secara lebih baik dan meningkatkan kualitas proses analisis data secara keseluruhan.
H.	Source Code
tahap Data Transformation, khususnya normalisasi fitur numerik. Pada tahap ini, kolom-kolom numerik yang berisi jumlah siswa (baik laki-laki maupun perempuan) diubah skala nilainya menjadi 0–1 menggunakan MinMaxScaler. Normalisasi ini bertujuan agar semua fitur berada pada skala yang sama, sehingga tidak ada fitur yang mendominasi model saat proses training. Setelah normalisasi selesai, data siap digunakan untuk pemodelan, dan df.head() menampilkan beberapa baris pertama hasil transformasi.
I.	Source Code
tahap Modeling dan Evaluation dalam proses CRISP-DM. Berikut penjelasan secara paragraf:
Pada tahap ini, data sudah dipersiapkan untuk pemodelan. Pertama, kolom target Gender_Dominance dipisahkan dari fitur (X untuk fitur, y untuk target). Kolom non-numerik yang tersisa dihapus agar model hanya menerima input numerik. Selanjutnya, dataset dibagi menjadi data latih dan data uji dengan rasio 80:20 menggunakan train_test_split dan stratifikasi berdasarkan target. Model Random Forest Classifier dibuat dan dilatih menggunakan data latih, kemudian dilakukan prediksi pada data uji. Hasil prediksi dievaluasi dengan accuracy, F1-score, dan classification report untuk melihat performa model pada tiap kelas. Selain itu, confusion matrix divisualisasikan menggunakan heatmap dari Seaborn untuk menampilkan jumlah prediksi benar dan salah pada masing-masing kelas dominasi gender. Tahap ini memastikan model tidak hanya dilatih, tetapi juga dievaluasi performanya sebelum diterapkan.
Output
3.	KESIMPULAN
Proyek ini berhasil menerapkan metode CRISP-DM untuk membangun model prediksi dominasi gender siswa antarprovinsi menggunakan Random Forest Classifier. Seluruh tahapan mulai dari pembersihan data, penanganan missing value, normalisasi, pembuatan fitur baru (feature engineering), hingga pemodelan dan evaluasi dilakukan secara sistematis. Model yang dibangun mampu mengklasifikasikan provinsi dengan dominasi laki-laki atau perempuan secara akurat dan stabil, dibuktikan dengan metrik evaluasi seperti accuracy, F1-score, dan confusion matrix.
Selain itu, deployment model dalam bentuk aplikasi web menggunakan Gradio memudahkan pengguna, termasuk dinas pendidikan atau sekolah, untuk memanfaatkan model tanpa perlu pengetahuan teknis. Prediksi dominasi gender ini dapat menjadi dasar pengambilan keputusan terkait pemerataan pendidikan, identifikasi provinsi yang perlu perhatian khusus, dan intervensi untuk mencapai kesetaraan gender. Secara keseluruhan, sistem ini terbukti efektif sebagai alat bantu analisis dan kebijakan berbasis data.

