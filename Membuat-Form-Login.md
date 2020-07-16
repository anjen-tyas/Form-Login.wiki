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

Code diatas digunakan untuk membuat atau meload class database dan url.

* Buka file routes.php dan merubah codingan menjadi seperti ini :

![3](https://user-images.githubusercontent.com/62319995/87133521-a91dca80-c2c1-11ea-99a9-4828a5325392.JPG)

Code diatas digunakan untuk menset controller mana yang akan dibaca pertama kali. dan disini yang akan dibaca pertama kali adalah "auth".

* Buka file database.php dan merubah codingan menjadi seperti ini :
 
![4](https://user-images.githubusercontent.com/62319995/87133697-e41ffe00-c2c1-11ea-8f29-0c731e10df09.JPG)

Code diatas digunakan untuk mengoneksikan halaman kepada database.

8. Setelah membuat konfigurasi pada framework codeigniter, maka langkah selanjutnya adalah membuat modelnya, yaitu dengan cara membuat file dengan nama "UserModel.php" pada folder /xampp/htdocs/login_ci/application/models/. dengan code sebagai berikut : 


![5](https://user-images.githubusercontent.com/62319995/87133708-e71aee80-c2c1-11ea-859b-eee5dcf3d901.JPG)
Fungsi get() diatas digunakan untuk melakukan query ke tabel user berdasarkan username yang diimput pada form login.

9. Membuat controller Auth, dengan cara membuat file "Auth.php" pada folder /xampp/htdocs/login_ci/application/controller/ yang akan terbaca pertama kali saat halaman url dibuka : 

![6](https://user-images.githubusercontent.com/62319995/87133715-eb470c00-c2c1-11ea-8622-57ceb65307ee.JPG)
 
10. Membuat FORM LOGIN dengan cara membuat file "login.php" pada folder /xampp/htdocs/login_ci/application/views/. Tampilan login saya buat dengan memanfaatkan bootstrap SB-ADMIN-2 yang telah saya download, dengan sedikit penyesuaian sesuai dengan yang saya inginkan, sehingga hasilnya adalah seperti ini : 

![login](https://user-images.githubusercontent.com/62319995/87134730-45949c80-c2c3-11ea-944b-a763f626ca1c.JPG)

11. Membuat CORE dengan cara membuat file "MY_Controller.php" pada folder /xampp/htdocs/login_ci/application/core/ dengan codingan seperti ini : 

![8](https://user-images.githubusercontent.com/62319995/87134992-a3c17f80-c2c3-11ea-9fcb-e1ca15ba90e1.JPG)

12. Membuat Controller Page dengan cara membuat file "Page.php" pada folder /xampp/htdocs/login_ci/application/controller/ dengan codingan seperti ini :

![9](https://user-images.githubusercontent.com/62319995/87135134-d8353b80-c2c3-11ea-8f55-62d5762a95bb.JPG)

13. Membuat View Welcome dengan cara membuat file "Welcome.php" pada folder /xampp/htdocs/login_ci/application/views/ dengan codingan seperti ini :

![10](https://user-images.githubusercontent.com/62319995/87135397-35c98800-c2c4-11ea-835e-4ac34a9bcb83.JPG)

14. Membuat View Thanks dengan cara membuat file "Thanks.php" pada folder /xampp/htdocs/login_ci/application/views/ dengan codingan seperti ini :

![11](https://user-images.githubusercontent.com/62319995/87135409-3b26d280-c2c4-11ea-8765-fb2697af3af2.JPG)


Setelah melakukan langkah-langkah diatas maka hasil dari halaman form login yang telah saya buat adalah sebagai berikut : 

* Jika Password tidak ada pada tabel user : 

![pass salah](https://user-images.githubusercontent.com/62319995/87136052-21d25600-c2c5-11ea-8c19-a5f9dce0b98d.JPG)

* Jika Username tidak ada pada tabel user : 

![user salah](https://user-images.githubusercontent.com/62319995/87136077-272fa080-c2c5-11ea-93c9-8f22ca9fb53c.JPG)

* Jika Password dan Username ada pada tabel user maka user akan berhasil masuk ke dalam halaman welcome page.

![masuk](https://user-images.githubusercontent.com/62319995/87136035-1b43de80-c2c5-11ea-9f83-ab6e37ea4a17.JPG)

* Thanks Page sebagai berikut : 

![thanks](https://user-images.githubusercontent.com/62319995/87136062-2434b000-c2c5-11ea-8393-1fe3cb7aaef5.JPG)