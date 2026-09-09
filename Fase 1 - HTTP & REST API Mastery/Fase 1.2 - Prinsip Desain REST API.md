# Fase 1.2 — Prinsip Desain REST API 🐹

## Deskripsi Singkat
Prinsip desain REST API yang baik menentukan apakah sebuah API terasa profesional, konsisten, dan mudah digunakan oleh developer lain, ataukah justru terasa berantakan dan membingungkan. Sub-fase ini membahas empat pilar utama: resource naming (penamaan resource), versioning (pengelolaan versi API), pagination (pembagian data ke dalam halaman), serta filtering & sorting (penyaringan dan pengurutan data).

## Overview
| Topik | Keterangan Singkat |
|---|---|
| Resource Naming | Aturan penamaan URL yang konsisten dan mudah dipahami |
| Versioning | Cara mengelola perubahan API tanpa merusak klien yang masih menggunakan versi lama |
| Pagination | Membagi data besar menjadi beberapa halaman agar tidak membebani server dan klien |
| Filtering & Sorting | Menyaring dan mengurutkan data melalui query parameter secara konsisten |

---

## 1. Resource Naming

### Aturan #1: Gunakan Kata Benda (Noun), Bukan Kata Kerja (Verb)
Ini merupakan kesalahan **paling umum** yang dilakukan pemula. Filosofi REST menyatakan: URL merepresentasikan **alamat resource**, bukan "perintah aksi" — aksinya sendiri sudah diwakili oleh HTTP method yang digunakan.

```
❌ SALAH (berbasis verb, gaya RPC):
GET  /getUser?id=5
POST /createOrder
POST /deleteProduct?id=10
POST /updateUserEmail

✅ BENAR (berbasis noun, gaya REST):
GET    /users/5        → HTTP method (GET) yang menunjukkan aksinya "mengambil"
POST   /orders         → HTTP method (POST) yang menunjukkan aksinya "membuat"
DELETE /products/10    → HTTP method (DELETE) yang menunjukkan aksinya "menghapus"
PATCH  /users/5        → body-nya berisi { "email": "baru@mail.com" }
```

Logikanya: **method HTTP sudah menjadi "kata kerja"**, sehingga URL cukup berfungsi sebagai "kata benda" saja. Menuliskan `POST /createOrder` sebenarnya bersifat **redundant** — kata "create" disebutkan dua kali (baik pada method POST maupun pada nama endpoint).

### Aturan #2: Gunakan Bentuk Jamak (Plural), Bukan Tunggal (Singular)
```
❌ /user/5
✅ /users/5
```
Alasannya: `/users` merepresentasikan sebuah **koleksi**, sedangkan `/users/5` merepresentasikan **satu item spesifik dari koleksi tersebut**. Konsistensi menggunakan bentuk jamak membuat pola API menjadi lebih mudah diprediksi — developer lain yang membaca API tersebut dapat langsung memahami polanya tanpa perlu menebak-nebak.

**Pengecualian: Singleton Resource.** Terdapat pengecualian untuk resource yang bersifat "singleton" — yaitu resource yang **hanya ada 1** untuk suatu konteks tertentu, sehingga tidak masuk akal apabila menggunakan bentuk jamak:
```
GET /users/5/profile   ← bukan /profiles, karena setiap user hanya memiliki 1 profile
GET /cart              ← keranjang belanja milik user yang sedang login, hanya ada 1
GET /settings          ← pengaturan akun, hanya ada 1 per user
```
Prinsip yang dapat dipegang: apabila dapat dibayangkan sebagai "daftar dari banyak item" → gunakan bentuk jamak. Apabila konsepnya adalah "satu hal unik" untuk suatu konteks tertentu (tidak ada "daftar profile", hanya ada 1 profile per user) → gunakan bentuk tunggal. Kasus singleton ini tergolong jarang ditemui, dan secara default sebaiknya selalu menggunakan bentuk jamak apabila ragu.

### Aturan #3: Nested Resource untuk Merepresentasikan Relasi
Apabila terdapat hubungan parent-child yang jelas antar resource:
```
GET /users/5/orders        → seluruh order milik user 5
GET /users/5/orders/12     → order spesifik dengan id 12, milik user 5
```

**Namun perlu berhati-hati agar tidak melakukan nesting terlalu dalam** — umumnya maksimal 2 level sudah cukup:
```
❌ /users/5/orders/12/items/3/reviews/1  ← sudah terlalu dalam, sulit dibaca
✅ /reviews/1  ← apabila review memiliki ID unik tersendiri, dapat diakses secara langsung
```

### Aturan #4: Gunakan Huruf Kecil (Lowercase) dan Kebab-Case untuk Multi-Word
```
❌ /userOrders atau /user_orders atau /UserOrders
✅ /user-orders
```
URL bersifat case-sensitive pada banyak server, sehingga konsistensi menggunakan huruf kecil sangat penting untuk menghindari ambiguitas.

---

## 2. Versioning

### Latar Belakang Kebutuhan
API akan senantiasa berubah seiring berjalannya waktu, namun terdapat aplikasi/klien lama yang mungkin **belum diperbarui** dan masih mengandalkan struktur API yang lama. Versioning menjadi cara untuk menangani situasi ini tanpa "merusak secara mendadak" klien-klien lama tersebut.

### Tiga Pendekatan Umum

**a) URL Path Versioning (paling umum & paling mudah dipahami)**
```
GET /v1/users/5
GET /v2/users/5
```
Kelebihan: sangat jelas terlihat langsung dari URL, mudah untuk di-cache, mudah untuk dilakukan routing. Ini merupakan pendekatan yang **paling disarankan bagi pemula** — dan yang paling sering ditemui pada API-API besar (Stripe, GitHub, dan hampir seluruh API besar lainnya menggunakan pendekatan ini).

**b) Header Versioning**
```
GET /users/5
Header: Accept-Version: v2
```
Kelebihan: URL tetap "bersih" tanpa embel-embel versi. Kekurangan: kurang eksplisit, sehingga developer harus membaca dokumentasi terlebih dahulu untuk mengetahui adanya sistem versioning.

**c) Query Parameter Versioning**
```
GET /users/5?version=2
```
Jarang digunakan karena dianggap kurang "REST-ful" secara filosofi (versi bukanlah sebuah parameter query, melainkan bagian dari identitas resource itu sendiri).

### Kapan Diperlukan Membuat Versi Baru
Versi baru hanya diperlukan apabila terdapat **breaking change** — misalnya mengubah nama field (dari `nama` menjadi `full_name`), mengubah tipe data, atau menghapus field yang sebelumnya bersifat wajib. Apabila hanya **menambahkan** field baru (yang sifatnya opsional), itu **tidak memerlukan** versi baru — karena klien lama tetap dapat berjalan dengan normal, hanya saja "tidak mengetahui" adanya field baru tersebut (dan hal ini tidak masalah).

### Kapan Sebaiknya Mulai Menerapkan Versioning
Untuk project personal/belajar/berskala kecil, **tidak diperlukan** membuat sistem versioning sejak awal, karena yang menggunakan API tersebut hanya diri sendiri (atau tim kecil yang dapat langsung berkoordinasi apabila terjadi perubahan). Apabila ingin mengubah struktur API, cukup diubah langsung, kemudian kode frontend juga diperbarui secara bersamaan. Tidak ada risiko "merusak" pihak manapun.

Namun begitu API tersebut **digunakan oleh pihak lain** (baik itu aplikasi mobile publik, ataupun tim lain di kantor yang melakukan integrasi terhadap API tersebut) — pada saat itulah kontrol penuh untuk memaksa semua pengguna melakukan pembaruan secara bersamaan sudah tidak dimiliki lagi, sehingga versioning menjadi wajib diterapkan.

### Kenapa Tidak Cukup "Ditimpa Saja" Tanpa Versioning
Permasalahannya bukan terletak pada sisi server, melainkan pada **klien yang sudah terlanjur menggunakan versi lama, sementara pengembang tidak memiliki kendali untuk memaksa mereka melakukan update secara instan**.

**Contoh skenario nyata:** Bayangkan terdapat 10.000 pengguna yang telah menginstal aplikasi mobile versi lama pada perangkat mereka. Suatu ketika, struktur response API diubah dari `{ "nama": "Dimas" }` menjadi `{ "full_name": "Dimas" }`. Apabila perubahan tersebut **langsung ditimpa** tanpa sistem versioning, maka **pada saat itu juga**, seluruh 10.000 aplikasi yang telah terinstal akan **langsung mengalami error atau crash**, karena kode pada aplikasi mereka mencari field `nama`, padahal field tersebut sudah tidak ada lagi (telah digantikan oleh `full_name`). Para pengguna tersebut **tidak dapat langsung memperbarui aplikasinya secara instan** (proses review pada app store membutuhkan waktu, dan pengguna juga tidak selalu langsung memperbarui aplikasi pada perangkat mereka).

Dengan menerapkan versioning, `v1` tetap dapat berjalan seperti biasa (melayani 10.000 aplikasi lama), sementara `v2` menjadi versi baru (melayani aplikasi yang telah diperbarui). Keduanya **berjalan secara bersamaan** untuk sementara waktu, memberikan kesempatan (misalnya 6 bulan hingga 1 tahun) bagi seluruh pengguna untuk berpindah ke aplikasi versi baru, **baru** setelah itu `v1` dapat dinonaktifkan secara resmi (umumnya disertai pengumuman jauh-jauh hari sebelumnya).

**Analogi:** Bayangkan PLN tiba-tiba mengganti standar colokan listrik dari 2 lubang menjadi 3 lubang, kemudian **langsung** mencabut seluruh stop kontak lama tanpa pemberitahuan apapun. Seluruh alat elektronik di rumah yang masih menggunakan colokan lama akan langsung tidak dapat digunakan. Itulah yang akan terjadi apabila API "ditimpa" tanpa adanya sistem versioning. Sebaliknya, apabila terdapat masa transisi (rumah memiliki 2 jenis stop kontak untuk sementara waktu), pengguna memiliki waktu untuk membeli adaptor/mengganti peralatan mereka secara bertahap.

---

## 3. Pagination

### Latar Belakang Kebutuhan
Bayangkan sebuah endpoint `GET /orders` pada aplikasi yang telah memiliki **1 juta order**. Apabila seluruh data tersebut dikembalikan **sekaligus** dalam satu response, hal ini akan menjadi bencana — response tersebut dapat berukuran ratusan MB, membuat server menjadi lambat, dan klien juga akan kesulitan untuk melakukan rendering terhadap data sebanyak itu.

### Analogi
Bayangkan kamu memiliki **100 buku** yang tersusun di sebuah rak, dan ingin menampilkan daftar buku tersebut kepada pembaca — namun **tidak mungkin** menampilkan seluruh 100 buku sekaligus dalam satu layar, karena akan terlalu panjang dan membuat pengguna malas untuk melakukan scroll. Solusinya adalah membagi daftar tersebut menjadi beberapa "halaman", misalnya 20 buku per halaman — persis seperti konsep hasil pencarian pada Google, di mana tidak seluruh 10 juta hasil pencarian ditampilkan sekaligus, melainkan hanya 10 hasil per halaman, dengan tombol "halaman selanjutnya".

### a) Offset-Based Pagination (paling mudah dipahami)
```
GET /orders?page=2&limit=20
```
Artinya: "berikan 20 data, dimulai dari data ke-21 (dengan melewati 20 data pertama)".

**Ilustrasi pembagian halaman:**
```
Halaman 1 = data ke-1  sampai ke-20  (id 1-20)
Halaman 2 = data ke-21 sampai ke-40  (id 21-40)  ← ini yang sedang diminta
Halaman 3 = data ke-41 sampai ke-60  (id 41-60)
```

Server menghitung berapa data yang harus **dilewati (skip)** terlebih dahulu sebelum mulai mengambil data:
```
skip = (page - 1) * limit
skip = (2 - 1) * 20 = 20
```
Artinya: "lewati 20 data pertama, kemudian ambil 20 data berikutnya". Query SQL yang dihasilkan:
```sql
SELECT * FROM orders LIMIT 20 OFFSET 20;
```
`OFFSET 20` berarti "lewati 20 baris pertama". `LIMIT 20` berarti "setelah itu, ambil hanya 20 baris saja, jangan seluruhnya".

**Format response yang umum digunakan (menyertakan metadata):**
```json
{
  "data": [ /* 20 item order pada halaman ini */ ],
  "pagination": {
    "current_page": 2,
    "per_page": 20,
    "total_items": 100,
    "total_pages": 5
  }
}
```
Metadata `pagination` ini diperlukan agar frontend dapat mengetahui **berapa total halaman** yang tersedia, untuk keperluan menampilkan tombol navigasi halaman ("1, 2, 3, ... 50000") atau menentukan kapan tombol "berikutnya" harus dinonaktifkan (apabila sudah berada di halaman terakhir).

**Kelemahan offset-based:** apabila jumlah data sangat besar (jutaan baris), nilai `OFFSET` yang besar akan menjadi **lambat**, karena database tetap harus "menghitung dan melewati" seluruh baris sebelumnya walaupun baris tersebut tidak digunakan. Hal ini berkaitan dengan konsep **B-Tree index** yang telah dibahas pada Fase 0 — index membantu mempercepat proses, namun tetap memiliki batasannya sendiri.

### b) Cursor-Based Pagination (lebih efisien untuk data besar, digunakan platform besar seperti Twitter/Instagram feed)
```
GET /orders?cursor=eyJpZCI6MTAwfQ&limit=20
```
Konsepnya: bukan "melewati N data", melainkan "berikan data **setelah** posisi tertentu" (umumnya berdasarkan ID atau timestamp terakhir yang sudah dilihat sebelumnya).

```sql
SELECT * FROM orders WHERE id > 100 ORDER BY id LIMIT 20;
```
Pendekatan ini jauh lebih cepat karena database dapat langsung "meloncat" ke posisi yang tepat menggunakan index (mengingat kembali konsep Fase 0: ini merupakan contoh nyata dari `O(log n)` dibandingkan `O(n)`), tanpa perlu "menghitung dan melewati" data-data sebelumnya.

**Kesimpulan praktis:** offset-based pagination sudah **cukup memadai** dan lebih mudah untuk diimplementasikan pada kondisi umum — cursor-based baru menjadi penting apabila bekerja pada sistem dengan data berskala sangat besar (skala jutaan data ke atas).

---

## 4. Filtering & Sorting

### Konsep Dasar
```
GET /orders?status=pending&sort=-created_at&category=elektronik
```

**Pola umum yang digunakan:**
- Filter menggunakan **query parameter** dengan nama field yang bersangkutan secara langsung: `?status=pending`
- Sorting umumnya menggunakan format `sort=field` (ascending/menaik) atau `sort=-field` (descending/menurun, ditandai dengan tanda minus di depan nama field)
- Beberapa filter dapat digabungkan sekaligus dalam satu request

### Implementasi Konkret di Go (Gin)
```go
func GetOrders(c *gin.Context) {
    status := c.Query("status")     // mengambil dari ?status=pending
    sort := c.DefaultQuery("sort", "-created_at") // nilai default apabila tidak diisi
    page, _ := strconv.Atoi(c.DefaultQuery("page", "1"))
    limit, _ := strconv.Atoi(c.DefaultQuery("limit", "20"))
    
    query := db.Model(&Order{})
    if status != "" {
        query = query.Where("status = ?", status)
    }
    
    offset := (page - 1) * limit
    query.Order(sort).Limit(limit).Offset(offset).Find(&orders)
}
```

### Pentingnya Konsistensi
Pola filtering dan sorting ini sebaiknya diterapkan secara **konsisten di seluruh endpoint** yang memiliki kebutuhan serupa — apabila satu endpoint menggunakan `sort=-created_at` sementara endpoint lain menggunakan `order_by=created_at&direction=desc`, hal ini akan membingungkan developer yang mengkonsumsi API tersebut, karena mereka harus mengingat pola yang berbeda-beda untuk tiap endpoint.

---

## Kesimpulan
Empat pilar desain REST API ini saling melengkapi dalam membentuk API yang terasa profesional dan mudah digunakan. **Resource naming** yang konsisten (noun, plural, lowercase-kebab-case, dengan method HTTP yang berperan sebagai "kata kerja") membuat struktur API mudah diprediksi. **Versioning** melindungi klien lama dari perubahan mendadak yang bersifat breaking change. **Pagination** mencegah beban berlebih pada server dan klien ketika berhadapan dengan data dalam jumlah besar. **Filtering & sorting** yang konsisten memudahkan konsumen API dalam menyaring dan mengurutkan data sesuai kebutuhan mereka. Keempat prinsip ini dapat langsung diterapkan pada project Order Tracker sebagai latihan nyata, sebelum melangkah ke sub-fase berikutnya: Request Validation & Error Handling.
