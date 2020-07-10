**CodeIgniter4**
CodeIgniter (CI) adalah framework untuk membangun aplikasi web menggunakan PHP. Tujuan
framework CI yaitu agar pengembangan proyek aplikasi lebih cepat daripada menulis kode dari
awal, dengan cara menyediakan serangkaian pustaka (library) biasa dibutuhkan, serta antarmuka
yang sederhana dan struktur logis untuk mengakses pustaka. CI memungkinkan pengembang
fokus pada proyek dengan meminimalkan penulisan kode yang diperlukan.

Kebutuhan
Web server dengan PHP versi 7.2 ke atas dan MYSQL 5.1 ke atas jika menggunakan basisdata.
Instalasi **fremwork-4.0.3** dan **stisla-master**, kemuadian file ini di extract dan foldernya diletakkan di xampp/htdoc
![1](https://user-images.githubusercontent.com/62321231/87164370-92ee1b00-c27d-11ea-88e7-aac15aeacf5f.png)

Ganti nama folder **framework-4.0.3** sesuai yang anda inginkan misalnya, **login-form**
![2](https://user-images.githubusercontent.com/62321231/87164374-95507500-c27d-11ea-8d45-fc5a756f73de.png)

Kemudian masukkan **isi** stisla-master ke **public**
![3](https://user-images.githubusercontent.com/62321231/87164381-9681a200-c27d-11ea-8990-d3381bca920f.png)

![4](https://user-images.githubusercontent.com/62321231/87164385-971a3880-c27d-11ea-82e4-986012755a0d.png)

Untuk menjalankan di browser tuliskan : http://localhos/login-form/
Jangan lupa jalankan xampp agar dapat terhubung dengan localhost
![5](https://user-images.githubusercontent.com/62321231/87164391-97b2cf00-c27d-11ea-853a-61e37574e19d.png)

Buat database (firstname, lastname, email, password, date_created, date_updated)
![6](https://user-images.githubusercontent.com/62321231/87164393-984b6580-c27d-11ea-9949-596821d605db.png)

![7](https://user-images.githubusercontent.com/62321231/87164395-997c9280-c27d-11ea-937a-f38dd675005b.png)

Masukkan root di **username** dan masukkan login-form di **datebase**
![8](https://user-images.githubusercontent.com/62321231/87164401-9a152900-c27d-11ea-8060-fffac67b482d.png)

Rename **env**, dengan menambahkan **titik** didepannya
![9](https://user-images.githubusercontent.com/62321231/87164405-9aadbf80-c27d-11ea-8ee9-fa3263850a34.png)

Jadi seperti ini
![10](https://user-images.githubusercontent.com/62321231/87164406-9b465600-c27d-11ea-860a-7ab0cd1bc029.png)

Buat folder baru di **Views**, beri nama **templates**
![11](https://user-images.githubusercontent.com/62321231/87164410-9bdeec80-c27d-11ea-8887-e3741b69826f.png)

Buat 4 file baru di **templates**. Beri nama **header.php, footer.php, wrapper.php, dan content.php**
![12](https://user-images.githubusercontent.com/62321231/87164414-9c778300-c27d-11ea-9ae5-092fffacd4ce.png)

Buat 2 file baru di folder **Views**. Beri nama **login.php**, dan **register.php**
![13](https://user-images.githubusercontent.com/62321231/87164418-9d101980-c27d-11ea-8cfe-65efbb4338ba.png)

Copy semua codingan di **auth-login.html**
![14](https://user-images.githubusercontent.com/62321231/87164421-9da8b000-c27d-11ea-8b5c-7ca06418def1.png)

Kemudian paste di **login.php**
![15](https://user-images.githubusercontent.com/62321231/87164429-9ed9dd00-c27d-11ea-9411-439ae131a369.png)

Masukkan kode yang ada di login.php dari line 1-18 dan paste di **header.php**
![16](https://user-images.githubusercontent.com/62321231/87164437-a00b0a00-c27d-11ea-81ac-959349347765.png)

Masukkan kode yang ada di login.php dari line 84-100 dan paste di **footer.php**
![17](https://user-images.githubusercontent.com/62321231/87164439-a0a3a080-c27d-11ea-90c1-287dcfa3efca.png)

Buat file baru di **Controllers**, beri nama **User.php**
![18](https://user-images.githubusercontent.com/62321231/87164443-a13c3700-c27d-11ea-94f3-75e90574a76f.png)

Isi bagian content seperti dibawah ini
![19](https://user-images.githubusercontent.com/62321231/87164446-a26d6400-c27d-11ea-9aee-0e010b6a18ec.png)

Masukkan templates/header, templates/content, templates/footer seperti dibawah ini
![20](https://user-images.githubusercontent.com/62321231/87164450-a305fa80-c27d-11ea-9852-a5683ab8dab8.png)

![21](https://user-images.githubusercontent.com/62321231/87164453-a4372780-c27d-11ea-95c6-dfb962650423.png)

Ganti $routes->setDefaultController(‘Home’) menjadi $routes->setDefaultController(‘User’) dan $routes->get(‘/’, ‘Home::index’;) menjadi $routes->get(‘/’, ‘User::index’;)
![22](https://user-images.githubusercontent.com/62321231/87164454-a4cfbe00-c27d-11ea-8528-2cb9f9e66469.png)

Bagian line 16-17 ditambahkan   <?= base_url(‘tamplate’) ?>
![23](https://user-images.githubusercontent.com/62321231/87164459-a5685480-c27d-11ea-8e7e-9eadb20b1051.png)

Bagian line 12-13 ditambahkan   <?= base_url(‘tamplate’) ?>
![24](https://user-images.githubusercontent.com/62321231/87164460-a6998180-c27d-11ea-83df-dcca0552dff1.png)

Tampilan Login
![25](https://user-images.githubusercontent.com/62321231/87164462-a7321800-c27d-11ea-98ce-5cec66caf659.png)

![26](https://user-images.githubusercontent.com/62321231/87164463-a7caae80-c27d-11ea-85a4-6d6863f086c6.png)

![27](https://user-images.githubusercontent.com/62321231/87164465-a8634500-c27d-11ea-86f1-c88d1402893f.png)

![28](https://user-images.githubusercontent.com/62321231/87164467-a8fbdb80-c27d-11ea-8984-5c1096cf1810.png)

Pengisian database secara komplit
![29](https://user-images.githubusercontent.com/62321231/87164470-a9947200-c27d-11ea-9edb-f1aee0570947.png)

Jika memasukkan email yang tidak terdaftar
![30](https://user-images.githubusercontent.com/62321231/87164472-aa2d0880-c27d-11ea-8d51-396b430618e9.png)

Maka hasilnya akan seperti dibawah ini
![31](https://user-images.githubusercontent.com/62321231/87164474-aac59f00-c27d-11ea-8062-2112bbfe6528.png)

Jika memasukkan password yang salah
![32](https://user-images.githubusercontent.com/62321231/87164476-ab5e3580-c27d-11ea-973b-6ab9170f2e56.png)

Maka hasilnya akan seperti dibawah ini
![33](https://user-images.githubusercontent.com/62321231/87164481-ab5e3580-c27d-11ea-9140-e600892f909d.png)

Memasukkan email dan password yang benar kemudian login
![34](https://user-images.githubusercontent.com/62321231/87164482-abf6cc00-c27d-11ea-9fdd-1106da0483ca.png)

Jika memasukkan email dan sandi yang benar maka akan tampil seperti di bawah ini
![35](https://user-images.githubusercontent.com/62321231/87164485-ac8f6280-c27d-11ea-8067-6facff5f1a37.png)

![36](https://user-images.githubusercontent.com/62321231/87164489-adc08f80-c27d-11ea-9e3a-4423f3cc55b8.png)