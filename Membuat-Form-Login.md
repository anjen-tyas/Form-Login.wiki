##  Membuat Form Login dengan Codeigniter dan mysql ##

###   Langkah awal untuk membuat login form ini adalah menyiapkan : ### 
* Mendownload Codeigniter
* Mendownload Bootstrap
* Membuat Database

### Setelah ketiga hal diatas dipersiapkan, maka selanjutnya : ### 
1. Membuat sebuah folder baru dengan nama "login_ci", dan simpan pada /xampp/htdocs/.
2. Mengekstrak codeigniter yang telah di download dan memasukan ke dalam folder "login_ci"
3. Membuat sebuah folder baru dengan nama "vendor" dan simpan pada /xampp/htdocs/login_ci/.
4. Mengekstrak bootstrap yang telah di download dan memasukan ke dalam folder "vendor".
5. Setelah itu membuat database dengan nama "tekwebform".
6. Mengisi database tersebut dengan data sebagai berikut :  

![database](https://user-images.githubusercontent.com/62319995/87132993-e33a9c80-c2c0-11ea-871d-296ff5a0fc1c.JPG)

7. Setelah membuat table pada database maka langkah selanjutnya adalah melakukan konfigurasi pada framework codeigniter, caranya : 
* Buka folder /xampp/htdocs/login_ci/application/config/.
* Buka file config.php dan merubah codingan menjadi seperti ini : 

![1](https://user-images.githubusercontent.com/62319995/87133138-1846ef00-c2c1-11ea-90b6-fc66d6d5a277.JPG)
Code diatas berfungsi untuk menset baseurlnya.

* Buka file autoload.php dan merubah codingan menjadi seperti ini : 
 
![2a](https://user-images.githubusercontent.com/62319995/87133247-3f052580-c2c1-11ea-9ee6-e3bb786abeb3.JPG)
![2b](https://user-images.githubusercontent.com/62319995/87133272-46c4ca00-c2c1-11ea-9758-edad6df89c53.JPG)
