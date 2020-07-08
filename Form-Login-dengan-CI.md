**Langkah-langkah**
1. Pertama **Instalasi CI**. dapat diinstal dalam beberapa cara yaitu: secara manual, menggunakan Composer , atau menggunakan Git. Kemudian setelah diinstal jangan lupa menyalakan xampp damn SQLyog.

2. Tes Instalasi CI 4 dilengkapi dengan web server bawaan, untuk menjalankan gunakan command line console masuk ke folder aplikasi, misalnya (C:\xampp\htdocs\ci) kemudian tuliskan perintah: php spark serve.

![cmd](https://user-images.githubusercontent.com/62319615/86919661-c718ed00-c152-11ea-9786-d21503e211c9.JPG)

3. Buat file Personal.php sebagai controller pada folder “app/Controllers”: Cotroller akan menampilkan suatu view dengan perintah view.

![personalphp](https://user-images.githubusercontent.com/62319615/86919593-aea8d280-c152-11ea-9bf7-cf83d59f2e56.JPG)


4. Buat file login,dasbord dan sigup di folder “app/Views”. 

**Login**

![login](https://user-images.githubusercontent.com/62319615/86919580-a8b2f180-c152-11ea-8652-9c57fc8ec9c4.JPG)

**dasbord**

![dasbord](https://user-images.githubusercontent.com/62319615/86919610-b49eb380-c152-11ea-9ecd-32d60caf8d77.JPG)

**Sigup**

![Sigup](https://user-images.githubusercontent.com/62319615/86919622-b9fbfe00-c152-11ea-9fc6-89356928e017.JPG)


5. Koneksi ke Database, Untuk membuat database. Kemudian masukkan data contoh dalam tabel tersebut.

![sql2](https://user-images.githubusercontent.com/62319615/86919649-c1bba280-c152-11ea-85d1-e72b16af6196.JPG)


6. Konfigurasi database. Ubah konfigurasi database di file env di root direktori CI. Hapus penanda komentar “#” di setiap baris yang akan diaktifkan.

![evn](https://user-images.githubusercontent.com/62319615/86919550-9d5fc600-c152-11ea-9133-dd41dbe75acd.JPG)


**Hasilnya:**
Untuk menjalankan di browser tuliskan : http://localhost:8080

![login](https://user-images.githubusercontent.com/62319615/86920659-48bd4a80-c154-11ea-8f91-6f081843aafc.JPG)

**Jika login berhasil.** 

![loginberhasil](https://user-images.githubusercontent.com/62319615/86920671-4fe45880-c154-11ea-994d-1d1893a3d2d4.JPG)

**Jika login gagal.**
![login gagal](https://user-images.githubusercontent.com/62319615/86920680-54107600-c154-11ea-892f-72143298f9d9.JPG)


Setelah semuanya selesai, kemudian hasilnya di-push.

![gitbash](https://user-images.githubusercontent.com/62319615/86921469-6343f380-c155-11ea-8fa9-ad53206b13de.JPG)

![gitbash2](https://user-images.githubusercontent.com/62319615/86921666-ae5e0680-c155-11ea-86c0-673eed72be90.JPG)

