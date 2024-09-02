# Dokumentasi ERD : Sistem Wedding Invitation Database

![ERD-WIS (1)](https://github.com/user-attachments/assets/913e1b37-5881-44e6-b060-19ec75614d9e)

ERD (Entity Relationship Diagram) ini dirancang untuk merepresentasikan struktur data dari sistem pengelolaan Wedding invitation. 
Diagram ini menggambarkan entitas-entitas yang terlibat dalam sistem, atribut-atribut yang dimiliki oleh setiap entitas, serta hubungan antar entitas.

## **Entitas dan Atribut**

***

### **1. User**
* Id: Merupakan identitas unik (primary key) untuk setiap pengguna. Setiap pengguna akan memiliki nilai Id yang berbeda.
* IdRole (FK): Ini adalah kunci asing (foreign key) yang merujuk ke tabel lain, kemungkinan besar tabel "Role". Kunci asing ini digunakan untuk menghubungkan pengguna dengan peran yang dimilikinya dalam sistem. Misalnya, seorang pengguna bisa memiliki peran "admin", "pengguna biasa", atau peran lainnya.
* name: Menyimpan nama lengkap pengguna.
* email: Menyimpan alamat email pengguna. Nilai pada kolom ini harus unik untuk setiap pengguna.
* no_handphone: Menyimpan nomor handphone pengguna. Nilai pada kolom ini juga harus unik untuk setiap pengguna.
* gender: Menyimpan jenis kelamin pengguna. Tipe data ENUM digunakan untuk membatasi nilai yang bisa dimasukkan, hanya "male" atau "female".
* password: Menyimpan kata sandi pengguna dalam bentuk hash untuk keamanan.
* refresh_token: Digunakan untuk menyimpan token refresh yang diperlukan untuk autentikasi berbasis token.
* created_at: Mencatat tanggal dan waktu saat data pengguna pertama kali dimasukkan ke dalam sistem.
* updated_at: Mencatat tanggal dan waktu terakhir kali data pengguna diperbarui.

### **2. Role**
* id: Identifikasi unik peran (primary key)
* name: Nama peran (misal: admin, user)

### **3. Payment**
* id: Identifikasi unik pembayaran (primary key)
* paymentDate: Tanggal pembayaran
* status: Status pembayaran (pending,complite, failed)
* paymentMethod: Metode pembayaran

### **4. Subscribe**
* id: Identifikasi unik langganan (primary key)
* idUser: Kunci asing yang mengacu ke tabel User
* expiredAt: Tanggal kadaluarsa langganan
* status: Status langganan (Active,Expired,Suspend)

### **5. Media**
* id: Identifikasi unik media (primary key)
* idWr : Kunci asing yang mengacu ke tabel Wedding Reception
* photo: Link atau path ke foto
* created_at: Tanggal pembuatan media

### **6. Wedding Reception**
* id: Identifikasi unik untuk setiap resepsi pernikahan. Ini adalah kunci utama (primary key) yang membedakan setiap baris data.
* idTheme: Kunci asing (foreign key) yang mengacu ke tabel "Theme". Kolom ini digunakan untuk menghubungkan resepsi dengan tema yang dipilih. Dengan kata lain, setiap resepsi akan memiliki satu tema tertentu.
* idUser: Kunci asing (foreign key) yang mengacu ke tabel "User". Kolom ini digunakan untuk menghubungkan resepsi dengan pengguna yang membuat atau mengelola resepsi tersebut.
* title: Judul atau nama untuk resepsi pernikahan.
* name_man, title_man, parent_man, description_man: Informasi mengenai mempelai pria, termasuk nama, gelar, orang tua, dan deskripsi singkat.
* name_woman, title_woman, parent_woman, description_woman: Informasi mengenai mempelai wanita, termasuk nama, gelar, orang tua, dan deskripsi singkat.
* title_invitation: Judul atau teks yang akan digunakan pada undangan pernikahan.
* start_date: Tanggal mulai resepsi pernikahan.
* end_date: Tanggal selesai resepsi pernikahan.
* location: Lokasi tempat berlangsungnya resepsi.
* address: Alamat lengkap lokasi resepsi.
* created_at: Tanggal dan waktu saat data resepsi pertama kali dibuat.
* updated_at: Tanggal dan waktu terakhir kali data resepsi diperbarui.

### **7. Wedding Ceremony**
* Id: Merupakan identitas unik (primary key) untuk setiap upacara pernikahan. Setiap baris data dalam tabel ini akan memiliki nilai Id yang berbeda.
* IdWR (FK): Ini adalah kunci asing (foreign key) yang merujuk ke tabel lain, kemungkinan besar tabel "Wedding Reception". Kunci asing ini digunakan untuk menghubungkan upacara pernikahan dengan resepsi pernikahan yang lebih besar. Dengan kata lain, setiap upacara pernikahan akan terkait dengan satu resepsi tertentu.
* title: Kolom ini menyimpan judul atau nama untuk upacara pernikahan. Misalnya, "Upacara Pemberkatan", "Ijab Kabul", atau "Pinangan".
* start_date: Mencatat tanggal dan waktu dimulainya upacara pernikahan.
* end_date: Mencatat tanggal dan waktu berakhirnya upacara pernikahan.
* created_at: Mencatat tanggal dan waktu saat data upacara pertama kali dimasukkan ke dalam sistem.
* updated_at: Mencatat tanggal dan waktu terakhir kali data upacara diperbarui.

### **8. Theme**
* id: Identifikasi unik tema (primary key)
* name: Nama tema
// ... atribut lainnya ...


### Deskripsi Singkat Tabel
* User: Menyimpan data pengguna sistem.
* Role: Menyimpan jenis-jenis peran pengguna.
* Payment: Menyimpan data transaksi pembayaran.
* Subscribe: Menyimpan data langganan pengguna.
* Media: Menyimpan data media (foto) yang terkait dengan table pernikahan.
* WeddingCeremony: Menyimpan detail upacara pernikahan.
* WeddingReception: Menyimpan detail resepsi pernikahan.
* Theme: Menyimpan data tema pernikahan.

### Hubungan Antar Tabel 
* User > Role : One To One
* User > Subscribe : One To One
* Subscribe > Payment : One To Many
* Wedding Ceremony > Theme : One To Many
* Wedding Ceremony > Wedding Reception : One To One
* Wedding Ceremony > Media : One To Many
* User > Wedding Ceremony : One To Many
