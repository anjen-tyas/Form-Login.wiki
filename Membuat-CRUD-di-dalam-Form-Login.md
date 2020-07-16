##  Membuat menu CRUD dalam login form dengan Codeigniter dan mysql ##

###   Langkah awal untuk membuat menu CRUD ini adalah menyiapkan : ### 
* Mendownload Codeigniter
* Mendownload Bootstrap
* Mendownload jQuery

### Setelah ketiga hal diatas dipersiapkan, maka selanjutnya : ###
1. Membuka folder login form yang berada pada folder xampp/htdocs/login-ci/.
2. Membuat sebuah folder dengan nama css, lalu simpan pada folder xampp/htdocs/login-ci/.
3. Membuat sebuah folder dengan nama js, lalu simpan pada folder xampp/htdocs/login-ci/.
4. Mengesktrak file bootstrap yang telah didownload sebelumnya.
5. Mengcopy and paste folder fonts dari folder bootstrap yang telah diekstrak tadi ke folder xampp/htdocs/login-ci/.
6. Mengcopy and paste file bootstrap.min.css dari folder bootstrap/css/ yang telah diekstrak tadi ke folder xampp/htdocs/login-ci/css/.
7. Mengcopy and paste file bootstrap.min.js dari folder bootstrap/js/ yang telah diekstrak tadi ke folder xampp/htdocs/login-ci/js/.
8. Mengcopy and paste file jquery.min.js yang telah di download tadi ke folder xampp/htdocs/login-ci/js/.

![b](https://user-images.githubusercontent.com/62319995/87628303-d0114c00-c75a-11ea-964f-c02b7ca216f5.JPG)

9. Membuat tabel baru dengan nama "siswa" pada database "tekwebform" yang sebelumnya saya gunakan untuk membuat login form. Berikut struktur tabel nya :

![a](https://user-images.githubusercontent.com/62319995/87628573-70677080-c75b-11ea-8ace-8f5862ce2a60.JPG)


### Setelah melakukan hal-hal diatas, maka selanjutnya : ###
1. Setelah membuat table pada database maka langkah selanjutnya adalah melakukan konfigurasi pada framework codeigniter, caranya : 
* Buka folder /xampp/htdocs/login_ci/application/config/.
* Buka file config.php dan membuat codingan tetap menjadi seperti sebelumnya: 

![1](https://user-images.githubusercontent.com/62319995/87133138-1846ef00-c2c1-11ea-90b6-fc66d6d5a277.JPG)

Code diatas berfungsi untuk menset baseurlnya.

* Buka file autoload.php dan merubah codingan menjadi seperti ini : 
 
![1a](https://user-images.githubusercontent.com/62319995/87628830-fbe10180-c75b-11ea-8e73-7c849a0757d9.JPG)
![1b](https://user-images.githubusercontent.com/62319995/87628835-fe435b80-c75b-11ea-9386-1c40ebb6df6a.JPG)

Code diatas digunakan untuk membuat atau meload class database, form dan url.

* Buka file routes.php dan membuat codingan tetap menjadi seperti sebelumnya:

![3](https://user-images.githubusercontent.com/62319995/87133521-a91dca80-c2c1-11ea-99a9-4828a5325392.JPG)

Code diatas digunakan untuk menset controller mana yang akan dibaca pertama kali. dan disini yang akan dibaca pertama kali adalah "auth".

* Buka file database.php dan membuat codingan tetap menjadi seperti sebelumnya :
 
![4](https://user-images.githubusercontent.com/62319995/87133697-e41ffe00-c2c1-11ea-8f29-0c731e10df09.JPG)

Code diatas digunakan untuk mengoneksikan halaman kepada database.

2. Setelah membuat konfigurasi pada framework codeigniter, maka langkah selanjutnya adalah membuat modelnya, yaitu dengan cara membuat file dengan nama "SiswaModel.php" pada folder /xampp/htdocs/login_ci/application/models/. dengan code sebagai berikut : 

![2a](https://user-images.githubusercontent.com/62319995/87629293-f3d59180-c75c-11ea-9f52-60bf6cd871fe.JPG)
![2b](https://user-images.githubusercontent.com/62319995/87629303-fa640900-c75c-11ea-9e3c-a328e5d60915.JPG)

3. Membuat controller Siswa, dengan cara membuat file "Siswa.php" pada folder /xampp/htdocs/login_ci/application/controller/. dengan code sebagai berikut : 

![3a](https://user-images.githubusercontent.com/62319995/87629479-5333a180-c75d-11ea-8458-d7049731b7e0.JPG)
![3b](https://user-images.githubusercontent.com/62319995/87629486-5595fb80-c75d-11ea-98f1-fbcd0da1f8bb.JPG)

4. Membuat file views untuk menampilkan data siswa, dengan cara membuat folder siswa pada folder /xampp/htdocs/login_ci/application/views/, lalu membuat file "index.php" pada folder /xampp/htdocs/login_ci/application/views/siswa/. Dengan code sebagai berikut : 

![4a](https://user-images.githubusercontent.com/62319995/87629781-d523ca80-c75d-11ea-9b32-6e95daf0bfe9.JPG)
![4b](https://user-images.githubusercontent.com/62319995/87629784-d654f780-c75d-11ea-9053-997890aa28de.JPG)
![4c](https://user-images.githubusercontent.com/62319995/87629768-d05f1680-c75d-11ea-8f83-1fcbb6d4eb8c.JPG)
![4d](https://user-images.githubusercontent.com/62319995/87629776-d228da00-c75d-11ea-9cae-fe2d2d0e2131.JPG)
![4e](https://user-images.githubusercontent.com/62319995/87629777-d3f29d80-c75d-11ea-82b2-64adc8e43bca.JPG)

5. Membuat file views untuk berisi tabel yang menampung data dari hasil query ke tabel siswa di database, dengan cara membuat  file "view.php" pada folder /xampp/htdocs/login_ci/application/views/siswa/. Dengan code sebagai berikut : 

![5a](https://user-images.githubusercontent.com/62319995/87629982-43688d00-c75e-11ea-8cad-b723925c0608.JPG)

6. Membuat code javascript dan jquery ajax untuk mengirim datanya ke file proses, dengan cara membuat file dengan nama "custom.js" dan simpan pada folder /xampp/htdocs/login_ci/js/. Dengan code sebagai berikut : 

![6a](https://user-images.githubusercontent.com/62319995/87630148-a9551480-c75e-11ea-89a2-198226e0fe7b.JPG)
![6b](https://user-images.githubusercontent.com/62319995/87630150-ab1ed800-c75e-11ea-8015-71b6dfa15a9c.JPG)
![6c](https://user-images.githubusercontent.com/62319995/87630145-a35f3380-c75e-11ea-81d6-0d17a1f763f7.JPG)
![6d](https://user-images.githubusercontent.com/62319995/87630147-a5c18d80-c75e-11ea-951f-8f6511dda5f1.JPG)

7. Untuk menggabungkan menu CRUD dengan login form yang telah dibuat pada tugas sebelumnya, maka saya menambahkan link pada views welcome.php, dengan code sebagai berikut : 

![c](https://user-images.githubusercontent.com/62319995/87630271-ede0b000-c75e-11ea-91a6-7727ba975a31.JPG)

### Setelah melakukan langkah-langkah diatas maka hasil dari halaman form login dan CRUD yang telah saya buat adalah sebagai berikut : ### 
1. Login Page

* ![7](https://user-images.githubusercontent.com/62319995/87630447-52037400-c75f-11ea-9f4b-f624c78c3fe5.JPG)

2.  Welcome Page
Pada halaman welcome page yang hanya dapat diakses setelah melakukan login maka saya tambahkan link "Lihat Data Siswa", dan "Logout".

![8](https://user-images.githubusercontent.com/62319995/87630500-72333300-c75f-11ea-985c-7ac74f2ee760.JPG)

3. CRUD Page

![9](https://user-images.githubusercontent.com/62319995/87630596-a9094900-c75f-11ea-9807-4fdbe83e571e.JPG)

4. Tambah Data atau Create Data
Untuk menambahkan data siswa ke dalam tabel data base, maka lakukan : 
* Klik Tambah data

![10](https://user-images.githubusercontent.com/62319995/87630666-d0f8ac80-c75f-11ea-820b-e041bc37d888.JPG)

* Setelah itu akan muncul kotak dialog sebagai berikut : 

![10a](https://user-images.githubusercontent.com/62319995/87630658-cc33f880-c75f-11ea-887e-6eb273ddfe76.JPG)

* Isi data-data siswa pada kotak dialog tersebut, jika sudah klik simpan.

![10b](https://user-images.githubusercontent.com/62319995/87630662-ce965280-c75f-11ea-8666-6f59c7d83c2a.JPG)

* Dan data akan muncul pada tabel data siswa
 
![10c](https://user-images.githubusercontent.com/62319995/87630664-d0601600-c75f-11ea-8838-6a8e8acc644c.JPG)

5. Ubah Data atau Update Data
Untuk mengupdate data pada tabel, maka lakukan : 
* Klik icon berikut : 

![11a](https://user-images.githubusercontent.com/62319995/87630948-93485380-c760-11ea-93a9-b4cc5eab9098.JPG)

* Setelah itu akan muncul kotak dialog sebagai berikut, lalu edit bagian yang diinginkan dan klik ubah : 

![11b](https://user-images.githubusercontent.com/62319995/87630945-904d6300-c760-11ea-906e-871993efe215.JPG)

* Setelah itu data akan berubah seperti di bawah ini : 

![11c](https://user-images.githubusercontent.com/62319995/87630947-92afbd00-c760-11ea-8fd5-4fd891d1f1ca.JPG)

6. Menghapus Data atau Delete Data
Untuk menghapus data dari tabel data siswa, maka lakukan : 
* Klik icon berikut : 

![12a](https://user-images.githubusercontent.com/62319995/87632227-1d91b700-c763-11ea-8a15-45dcc8e19807.JPG)

* Setelah itu akan muncul alert atau notifikasi seperti di bawah ini : 

![12b](https://user-images.githubusercontent.com/62319995/87632229-1e2a4d80-c763-11ea-9134-79db91d990ee.JPG)

![12c](https://user-images.githubusercontent.com/62319995/87632217-19659980-c763-11ea-9b21-0e632172830d.JPG)

* Setelah itu data akan berubah seperti di bawah ini : 

![12d](https://user-images.githubusercontent.com/62319995/87632224-1bc7f380-c763-11ea-81c7-84628060c644.JPG)
