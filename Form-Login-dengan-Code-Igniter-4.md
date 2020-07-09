CodeIgniter4
CodeIgniter (CI) adalah framework untuk membangun aplikasi web menggunakan PHP. Tujuan
framework CI yaitu agar pengembangan proyek aplikasi lebih cepat daripada menulis kode dari
awal, dengan cara menyediakan serangkaian pustaka (library) biasa dibutuhkan, serta antarmuka
yang sederhana dan struktur logis untuk mengakses pustaka. CI memungkinkan pengembang
fokus pada proyek dengan meminimalkan penulisan kode yang diperlukan.

* Membuat Login Form dengan CodeIgniter 4

1. pertama instal CodeIgniter dengan mengekstrak file CI yang sudah didownload dan dipindahkan ke file htdocs yang berada di xampp. CI 4 dilengkapi dengan web server bawaan, untuk menjalankan gunakan command line console masuk ke folder aplikasi anda, misalnya (C:\xampp\htdocs\ci) kemudian tuliskan perintah: php spark serve, jika sudah terinstal akan seperti gambar dibaha ini. 
![1](https://user-images.githubusercontent.com/62320683/87043923-05c8a900-c220-11ea-9ac8-2d9466fa723b.PNG)
2. File Codeigniter terdapat file dan struktur seperti dibawah ini

![2](https://user-images.githubusercontent.com/62320683/87044911-673d4780-c221-11ea-9a20-641e7a94d7c3.PNG)

3. selanjutnya membuat database didalam localhot/phpmyadmin, karena pada pembuatan login form ini harus mempunyai database.Buat database dengan nama yang diinginkan dan buat datanya seperti dibawah ini. 
![database](https://user-images.githubusercontent.com/62320683/87045920-a7e99080-c222-11ea-9686-1428d04f5484.PNG)
4. Setelah membuat database, kita harus menghubungkan database yang sudah dibuat ke dalam file database.php yang ada di file config dalam CI4. Isikan seperti kode dibawah ini. 
![konek database](https://user-images.githubusercontent.com/62320683/87046413-5ee60c00-c223-11ea-9dbd-ab8c74884fe6.PNG)
5. kemudian buat M_user.php didalam model lalu buat struktur didalam file yang sudah dibuat. masukkan kodenya seperti dibawah ini. 
![muser](https://user-images.githubusercontent.com/62320683/87047637-f730c080-c224-11ea-8717-2cd7aa2fd983.PNG)
6. Selanjutnya membuat Controller dengan nama Login.php, lalu vuat strukturnya dan masukkan kodennya seperti dibawah ini.
![-loginn](https://user-images.githubusercontent.com/62320683/87048643-2bf14780-c226-11ea-8845-dcead3d81230.PNG)
7. Setelah membuat login.php didalam controler, kita membuat view dengan nama user_form.php. Didalam user_form ini terdapat kode html nya yang nanti akan jadi tampilan dari form login. masukkan kode nya seperti dibawah ini. 
![user form](https://user-images.githubusercontent.com/62320683/87049001-9f935480-c226-11ea-96f7-3bec93181829.PNG)
8. kemudian kita balik ke dalam login.php dalam controler dan menambahkan function login_action yang nantinya kita menginputkan data di form akan bisa di akses. masukkan kodenya seperti dibawah ini. dan sesuaikan dengan parameter yang dibuat di database agar apa yang diinputkan nanti sama dengan database . 
![login](https://user-images.githubusercontent.com/62320683/87050568-a327db00-c228-11ea-8f75-d228f9f4bc89.PNG)
9. Untuk mengecek data yang kita input itu benar/salah kita tambahkan untuk kode pengecekan nya jika data benar akan masuk ke halaman yang ditujukan , dan jika salah nanti akan tertahan di menu awal login. masukkan kodenya seperti dibawah ini.
![login](https://user-images.githubusercontent.com/62320683/87050568-a327db00-c228-11ea-8f75-d228f9f4bc89.PNG)
10. kemudian kita buat user_view didalam folder view yang nantinya akan ditampilkan jika berhasil login dengan data yang benar. masukkan kodenya sperti dibawah ini. 
![user view](https://user-images.githubusercontent.com/62320683/87051590-f8182100-c229-11ea-9c7d-d390d2e11500.PNG)
11. setelah membuat view kita harus membuat controler untuk user_view nya dengan nama User.php lalu masukkan kodenya sepeerti ini. 
![user](https://user-images.githubusercontent.com/62320683/87052306-d53a3c80-c22a-11ea-9f83-359e44960c02.PNG)
12. Untuk menambahkan Alert peringatan jika login gagal , kita bisa menambahkan kode di login.php nya dan di user_form.php nya. masukkan kodenya seperti ini. 
untuk yang didalam login.php
![alert](https://user-images.githubusercontent.com/62320683/87053000-a2dd0f00-c22b-11ea-8a15-ebe6059abf8b.PNG)
untuk yang didalam user_form
![alert 2](https://user-images.githubusercontent.com/62320683/87053021-a7a1c300-c22b-11ea-890c-b3b91917c3c0.PNG)
13. jika sudah kita bisa cooba login form yang sudah dibuat . kita harus terhubung dengan CI4 nya melalui ComandPromt lalu ketik php park serve. nanti kita bisa akses dengan localhost:8080/login. 
![1](https://user-images.githubusercontent.com/62320683/87043923-05c8a900-c220-11ea-9ac8-2d9466fa723b.PNG)
14. ini untuk tampilan awal login form nya
![tampilan login](https://user-images.githubusercontent.com/62320683/87053392-1a12a300-c22c-11ea-8f41-3f0be1623e39.PNG)
15. kita coba login dengan masukkan data email dan pass 
![login awal](https://user-images.githubusercontent.com/62320683/87054155-00be2680-c22d-11ea-9376-8130b21221d1.PNG)
16. lalu klik login , dan kita akan beerhasil login . akan tertuju ke user_view yang sudah kita buat tadi. Tampilan ketika sukses masuk akan seperti ini. 
![login sukses](https://user-images.githubusercontent.com/62320683/87054364-382cd300-c22d-11ea-876b-3f93c2ee59d1.PNG)
16. kita bisa langsung klik logut agar bisa kembali ke halaman login kembali.
17. Namun jika gagal akan seperti dibawah ini. 
masuk dengan data email dan password yang salah 
![gaga (2)](https://user-images.githubusercontent.com/62320683/87054558-732f0680-c22d-11ea-8fee-c7ffc82fd3c6.jpeg)
kita tidak bisa masuk dan akan tetap didalam awalan login dan ada peringatan user/ Password yang dimasukkan gagal 
![gaga (1)](https://user-images.githubusercontent.com/62320683/87054683-9eb1f100-c22d-11ea-9e94-b1383a9f4323.jpeg)