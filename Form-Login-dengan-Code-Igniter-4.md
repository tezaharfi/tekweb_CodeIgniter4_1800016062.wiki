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
[konek database](https://user-images.githubusercontent.com/62320683/87046413-5ee60c00-c223-11ea-9dbd-ab8c74884fe6.PNG)
5. kemudian buat M_user.php didalam model lalu buat struktur didalam file yang sudah dibuat. masukkan kodenya seperti dibawah ini. 
![muser](https://user-images.githubusercontent.com/62320683/87047637-f730c080-c224-11ea-8717-2cd7aa2fd983.PNG)
6. 