# Dokumentasi ERD : Sistem Wedding Invitation Database

![ERD_WIS](https://github.com/user-attachments/assets/8f0e05b9-aa58-4af9-8bea-a549603f9c13)


ERD (Entity Relationship Diagram) ini dirancang untuk merepresentasikan struktur data dari sistem pengelolaan Wedding invitation. 
Diagram ini menggambarkan entitas-entitas yang terlibat dalam sistem, atribut-atribut yang dimiliki oleh setiap entitas, serta hubungan antar entitas.


***

#### **Tabel `user`**

* **Deskripsi** : tabel `user` menyimpan informasi terkait pengguna seperti nama, email, password, nomor telepon, gender, token refresh, serta relasi dengan role, subscription, dan wedding_reception.
* **Relasi** :
* `role`: Relasi *many-to-one* dengan `role`. Setiap `user` dapat memiliki satu `role`. Ketika `role` dihapus, `role_id` pada `user` akan di- *set null* .
* `subscription`: Relasi *one-to-one* dengan `subscription`. Setiap `user` hanya bisa memiliki satu langganan (subscription).
* `wedding_receptions`: Relasi *one-to-many* dengan `wedding_reception`. Setiap `user` dapat memiliki banyak wedding receptions.

---

#### **Tabel `role`**

* **Deskripsi** : tabel `role` menyimpan informasi terkait peran yang dimiliki oleh pengguna.
* **Relasi** :
* `users`: Relasi *one-to-many* dengan `user`. Setiap `role` bisa dimiliki oleh beberapa `user`.

---

#### **Tabel `wedding_reception`**

* **Deskripsi** : tabel `wedding_reception` menyimpan informasi terkait resepsi pernikahan.
* **Relasi** :
* `user`: Relasi *many-to-one* dengan `user`. Setiap `wedding_reception` dimiliki oleh satu `user`. Jika `user` dihapus, semua `wedding_reception` terkait akan ikut terhapus (Cascade).
* `theme`: Relasi *many-to-one* dengan `theme`. Setiap `wedding_reception` bisa memiliki satu `theme`. Jika `theme` dihapus, `theme_id` akan di- *set null* .
* `media_wedding`: Relasi *one-to-many* dengan `media`. Setiap `wedding_reception` bisa memiliki banyak media.
* `wedding_ceremony`: Relasi *one-to-one* dengan `wedding_ceremony`. Setiap resepsi memiliki satu upacara (ceremony).

---

#### **Tabel `wedding_ceremony`**

* **Deskripsi** : tabel `wedding_ceremony` menyimpan informasi terkait upacara pernikahan yang terhubung dengan `wedding_reception`.
* **Relasi** :
* `wedding_reception`: Relasi *one-to-one* dengan `wedding_reception`. Setiap `wedding_ceremony` terhubung dengan satu `wedding_reception`. Jika `wedding_reception` dihapus, `wedding_ceremony` terkait juga akan terhapus (Cascade).

---

#### **Tabel `theme`**

* **Deskripsi** : tabel `theme` menyimpan informasi tema yang dipilih untuk resepsi pernikahan.
* **Relasi** :
* `wedding_receptions`: Relasi *one-to-many* dengan `wedding_reception`. Setiap `theme` bisa digunakan di banyak `wedding_reception`.

---

#### **Model `media`**

* **Deskripsi** : tabel `media` menyimpan informasi media (foto, video) yang terkait dengan resepsi pernikahan.
* **Relasi** :
* `wedding_reception`: Relasi *many-to-one* dengan `wedding_reception`. Setiap `media` terhubung dengan satu `wedding_reception`. Jika `wedding_reception` dihapus, media terkait juga akan dihapus (Cascade).

---

#### **TABEL `subscription`**

* **Deskripsi** : tabel `subscription` menyimpan informasi langganan pengguna, termasuk status dan tanggal kadaluarsa.
* **Relasi** :
* `user`: Relasi *one-to-one* dengan `user`. Setiap langganan (subscription) terhubung dengan satu pengguna. Jika pengguna dihapus, subscription juga ikut dihapus (Cascade).
* `payment`: Relasi *one-to-many* dengan `payment`. Setiap `subscription` bisa memiliki beberapa pembayaran (payment).

---

#### **Tabel `payment`**

* **Deskripsi** : tabel `payment` menyimpan informasi pembayaran yang dilakukan oleh pengguna, termasuk metode pembayaran dan jumlah.
* **Relasi** :
* `subscription`: Relasi *many-to-one* dengan `subscription`. Setiap pembayaran (payment) terhubung dengan satu `subscription`. Jika `subscription` dihapus, `subscription_id` akan di- *set null* .

---

### Relasi Utama:

1. **user & role** : Satu pengguna memiliki satu peran, dan satu peran bisa dimiliki banyak pengguna.
2. **user & subscription** : Satu pengguna memiliki satu langganan, dan langganan ini bisa memiliki banyak pembayaran.
3. **wedding reception & wedding ceremony** : Satu resepsi pernikahan terhubung dengan satu upacara pernikahan.
4. **wedding reception & media** : Satu resepsi pernikahan bisa memiliki banyak media (foto, video).
5. **wedding reception & theme** : Satu resepsi bisa menggunakan satu tema, namun satu tema bisa digunakan di banyak resepsi.