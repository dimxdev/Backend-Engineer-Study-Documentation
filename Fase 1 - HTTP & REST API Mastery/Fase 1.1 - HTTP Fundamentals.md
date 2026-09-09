# Fase 1.1 — HTTP Fundamentals 🐹

## Deskripsi Singkat
HTTP (HyperText Transfer Protocol) adalah "bahasa" dasar yang digunakan oleh klien (browser, aplikasi mobile, atau tools seperti Postman) dan server untuk saling berkomunikasi di setiap REST API. Memahami cara kerja HTTP secara mendalam — mulai dari method, status code, header, body, hingga cookie dan session — merupakan fondasi mutlak yang akan digunakan pada seluruh sub-fase Fase 1 lainnya, dan sebenarnya pada hampir seluruh pekerjaan backend development secara umum.

## Overview
| Topik | Keterangan Singkat |
|---|---|
| HTTP Method | Setiap method memiliki "kontrak" tersendiri, khususnya sifat safe dan idempotent |
| Idempotency | Properti krusial yang menentukan aman atau tidaknya sebuah request untuk di-retry |
| Status Code | Terbagi menjadi 5 kelas, masing-masing kelas menunjukkan "pihak mana yang bertanggung jawab" atas hasil request |
| Header | Metadata yang menyertai request maupun response, terbagi ke dalam 4 kategori |
| Body | Format data yang dikirimkan dalam request, tidak selalu berupa JSON |
| Cookie & Session | Mekanisme yang memungkinkan server "mengingat" identitas user meskipun HTTP bersifat stateless |
| Bonus: GraphQL | Pendekatan alternatif dari REST, di mana klien yang menentukan field data yang diminta |
| Bonus: HTTP QUERY | Method HTTP yang baru distandarisasi (RFC 10008, Juni 2026) — bersifat safe dan idempotent namun tetap dapat membawa body |

---

## 1. HTTP Method — Bukan Sekadar Perbedaan Nama, Melainkan Perbedaan Kontrak

Setiap method HTTP memiliki dua properti penting yang menjadi "janji" ke seluruh sistem (browser, cache, proxy, maupun developer lain yang menggunakan API tersebut):

- **Safe** — method yang tidak mengubah apapun pada sisi server (hanya membaca data)
- **Idempotent** — method yang apabila dipanggil berulang kali dengan input yang sama, hasil akhirnya akan **tetap sama** (tidak menambah efek samping baru)

| Method | Safe? | Idempotent? | Penjelasan |
|---|---|---|---|
| `GET` | ✅ | ✅ | Hanya mengambil data, dipanggil 100 kali pun hasilnya tetap sama |
| `POST` | ❌ | ❌ | Membuat data baru — dipanggil 2 kali berarti 2 data baru akan tercipta |
| `PUT` | ❌ | ✅ | Menggantikan seluruh field (replace) — dipanggil 2 kali dengan body yang sama, hasil akhirnya tetap sama |
| `PATCH` | ❌ | ❌* | Memperbarui sebagian data — *tergantung implementasi, bisa bersifat idempotent maupun tidak |
| `DELETE` | ❌ | ✅ | Menghapus data — dipanggil 2 kali, data pertama akan terhapus, panggilan kedua tidak menemukan data tersebut lagi, namun hasil akhirnya (data tidak ada) tetap sama |

### Kenapa Properti Ini Sangat Penting dalam Praktik Nyata
- Browser maupun CDN **diperbolehkan melakukan cache** terhadap response `GET` secara otomatis karena sifatnya "safe" — namun **tidak akan pernah** melakukan cache terhadap `POST`, karena berpotensi berbahaya (bayangkan apabila request "transfer sejumlah uang" ter-cache dan kemudian diputar ulang tanpa sepengetahuan pengguna).
- Ketika koneksi internet klien terputus saat sedang melakukan request ke API, klien (misalnya aplikasi mobile) seringkali melakukan **retry secara otomatis**. Apabila endpoint tersebut bersifat `POST` untuk membuat sebuah order namun tanpa mekanisme mitigasi tambahan, retry tersebut **berpotensi berbahaya** (dapat menyebabkan duplikasi data). Namun apabila endpoint tersebut didesain menyerupai `PUT` yang bersifat idempotent (misalnya dengan memanfaatkan idempotency key), retry tersebut menjadi **aman** untuk dilakukan.

---

## 2. Idempotency — Penjelasan Mendalam

### Definisi
Idempotent berarti apabila sebuah operasi yang sama diulang berkali-kali, **hasil akhir (state) pada server akan tetap sama** seperti ketika operasi tersebut hanya dilakukan satu kali. Kata kunci di sini adalah hasil **akhir**, bukan berarti "prosesnya tidak berjalan lagi" pada pemanggilan berikutnya.

### Analogi
Bayangkan tombol pada sebuah lift. Menekan tombol lantai 5 satu kali, atau menekannya 10 kali secara berturut-turut, hasil akhirnya **tetap sama** — lift akan menuju ke lantai 5. Menekan tombol berulang kali tidak membuat lift menuju ke lantai 50. Inilah yang dimaksud dengan idempotent.

Bandingkan dengan mencetak struk pembayaran pada mesin kasir. Setiap kali tombol cetak ditekan, akan keluar 1 lembar struk baru. Menekan tombol tersebut 3 kali berarti akan keluar 3 lembar struk fisik. Ini **bukan** contoh idempotent — setiap pemanggilan menambahkan efek baru yang terpisah.

### Contoh Konkret dalam API

```
PUT /users/5
Body: { "name": "Dimas", "email": "dimas@mail.com" }
```
Memanggil endpoint ini 1 kali atau 10 kali, hasilnya akan tetap sama: user dengan id 5 akan memiliki `name: "Dimas"` dan `email: "dimas@mail.com"`. Tidak ada "efek yang menumpuk". Inilah yang disebut **idempotent**.

```
POST /orders
Body: { "product": "Kaos", "qty": 2 }
```
Setiap kali endpoint ini dipanggil, server akan membuat **baris data baru** pada database dengan ID yang baru pula. Memanggilnya 3 kali berarti akan tercipta 3 order yang berbeda, meskipun sebenarnya niatnya hanya ingin membuat 1 order saja. Inilah yang disebut **bukan idempotent** — sehingga berbahaya apabila di-retry secara otomatis tanpa mitigasi tambahan.

### Kenapa DELETE Tetap Dianggap Idempotent
Ini adalah poin yang cukup menarik untuk dipahami — mengapa "penghapusan data" tetap dianggap idempotent? Karena yang diukur adalah **state akhirnya**, bukan response yang diberikan. Memanggil `DELETE /orders/5` untuk pertama kalinya akan menghapus order 5, dan mengembalikan status `200`. Memanggilnya lagi untuk kedua kalinya, order 5 sudah tidak ada lagi, sehingga kemungkinan mengembalikan status `404`. Namun **state akhir pada database tetap sama**: order 5 tidak ada. Itulah sebabnya operasi ini tetap dianggap idempotent, meskipun kode status pada response-nya berbeda antara pemanggilan pertama dan berikutnya.

### Kasus Nyata: Retry Saat Koneksi Internet Terputus

**Skenario dengan menggunakan POST (berpotensi berbahaya):**
1. Pengguna menekan tombol "Checkout" pada aplikasi → aplikasi mengirimkan `POST /orders`
2. Request **berhasil sampai** ke server, order **berhasil dibuat** di dalam database
3. Namun sesaat sebelum response tersebut kembali ke aplikasi, **koneksi internet terputus** (aplikasi tidak mengetahui apakah request tersebut sukses atau gagal)
4. Aplikasi, karena tidak menerima response, menganggap request tersebut gagal, sehingga **secara otomatis melakukan retry**
5. Retry ini mengirimkan `POST /orders` **kembali** dengan data yang identik
6. Server menerima ini sebagai request yang **baru sepenuhnya**, sehingga membuat order **kedua**
7. **Hasil akhirnya: pengguna melakukan checkout sebanyak 1 kali, namun tercatat order (bahkan berpotensi ter-charge) sebanyak 2 kali**

**Skenario yang sama namun didesain menggunakan PUT dengan ID yang ditentukan sejak awal (misalnya menggunakan UUID yang di-generate pada sisi klien):**
1. Aplikasi men-generate `order_id: "abc-123"` terlebih dahulu, kemudian mengirimkan `PUT /orders/abc-123`
2. Request berhasil sampai, order `abc-123` berhasil dibuat
3. Koneksi terputus tepat sebelum response kembali ke aplikasi
4. Aplikasi melakukan retry, mengirimkan `PUT /orders/abc-123` kembali dengan data yang sama
5. Server memeriksa: "order dengan ID `abc-123` sudah ada, maka cukup **perbarui saja** (isinya identik dengan yang sebelumnya)"
6. **Hasil akhirnya: hanya terdapat 1 order saja** — proses retry menjadi "aman" karena sifatnya idempotent

### Penjelasan Detail Mengenai Alasan Perbedaan Ini
Penting untuk diluruskan: sebenarnya perbedaan ini **bukan** disebabkan oleh "server mengingat PUT namun melupakan POST" — kedua method tersebut **sama-sama diproses dan disimpan** ke dalam database. Perbedaan sesungguhnya terletak pada **siapa yang menentukan ID/alamat dari resource tersebut**.

- **POST** — server yang menentukan ID (sehingga setiap pemanggilan menghasilkan data baru): klien tidak memberitahukan ID yang diinginkan, sehingga server yang membuatkan ID baru setiap kali (baik melalui auto-increment ataupun random UUID). Karena setiap request tidak menunjuk ke resource spesifik yang sudah ada sebelumnya, server akan selalu menganggap "ini adalah permintaan untuk membuat data **baru**" → sehingga tercipta order baru pada setiap pemanggilan.
- **PUT** — klien yang menentukan ID/alamat dari resource tersebut: klien secara eksplisit menyatakan "perbarui/buat resource yang **alamatnya** adalah `abc-123`". Server akan memeriksa: apakah resource dengan alamat `abc-123` sudah ada? Apabila sudah ada, timpa datanya dengan yang baru. Apabila belum ada, buat resource baru dengan ID tersebut. Karena klien **selalu menunjuk ke alamat yang sama** setiap kali melakukan retry, hasil akhirnya **pasti** hanya akan ada 1 resource pada alamat tersebut — baik dipanggil 1 kali maupun 100 kali, tetap akan menimpa alamat yang sama.

### Analogi Paling Tepat: Mengirimkan Surat
Bayangkan proses pengiriman surat sebagai analogi:
- **POST** ibarat mengirimkan surat **tanpa alamat penerima yang spesifik** — setiap kali dikirimkan, surat tersebut dianggap sebagai surat yang **baru**, walaupun isinya persis sama. Mengirimkan 3 kali berarti akan ada 3 surat yang berbeda menumpuk di kotak pos.
- **PUT** ibarat menulis surat kemudian **menempelkannya pada alamat rumah tertentu** (misalnya ditempelkan di pintu rumah nomor 5). Mengirim/menempelkan surat yang sama ke alamat tersebut sebanyak 3 kali, hasilnya tetap hanya **1 surat** yang tertempel di sana (surat lama akan tertimpa oleh surat baru yang isinya identik).

### Idempotency Key — Konsep yang Digunakan dalam Industri Nyata
Konsep ini banyak diterapkan pada industri, terutama pada **payment gateway** (seperti Stripe atau Midtrans) — bahkan untuk endpoint yang secara alami seharusnya menggunakan `POST` (seperti "membuat sebuah pembayaran"), mereka tetap meminta klien untuk mengirimkan header khusus bernama `Idempotency-Key` yang berisi nilai unik. Dengan cara ini, server dapat "mengingat" request mana yang sudah pernah diproses sebelumnya, sehingga walaupun klien melakukan retry menggunakan `POST`, server mengetahui bahwa itu adalah request yang sama dan tidak akan menyebabkan terjadinya transaksi ganda.

---

## 3. Status Code — Terbagi Menjadi 5 Kelas Berdasarkan Digit Pertama

Status code HTTP terbagi menjadi 5 kelas berdasarkan digit pertamanya, dan pembagian ini **bukanlah kebetulan**:

- **1xx (Informational)** — jarang digunakan secara manual, umumnya berada pada level protokol
- **2xx (Success)** — menandakan bahwa request berhasil diproses
- **3xx (Redirection)** — menandakan bahwa klien perlu mengambil langkah tambahan (misalnya melakukan redirect)
- **4xx (Client Error)** — **kesalahan berada pada sisi klien** (input yang salah, tidak memiliki akses, dan sebagainya) — server tidak melakukan kesalahan apapun
- **5xx (Server Error)** — **kesalahan berada pada sisi server** (bug pada kode, database yang sedang down, dan sebagainya) — klien sudah melakukan request dengan benar, namun server yang gagal memprosesnya

### Kenapa Pembedaan Antara 4xx dan 5xx Sangat Krusial
Pembagian ini menentukan **pihak mana yang bertanggung jawab** untuk memperbaikinya. Apabila sebuah aplikasi mengembalikan status `500` padahal seharusnya `400` (misalnya karena pengguna salah memasukkan format email), tim monitoring bisa saja menerima alert yang salah, padahal sebenarnya itu bukanlah sebuah bug — hanya kesalahan input dari pengguna. Sebaliknya, apabila terdapat bug yang sesungguhnya namun aplikasi mengembalikan status `400`, alert yang seharusnya terpicu tidak akan berjalan, sehingga bug tersebut berpotensi tidak terdeteksi dalam waktu yang lama.

### Detail Kode-Kode yang Sering Disalahpahami

**`401` vs `403`** — ini adalah dua kode yang paling sering tertukar penggunaannya:
- **`401 Unauthorized`** = identitas pengguna **belum diketahui sama sekali** (belum login, atau token yang digunakan tidak valid/sudah kedaluwarsa) — analoginya seperti seseorang yang mencoba masuk ke sebuah gedung tanpa membawa kartu akses sama sekali
- **`403 Forbidden`** = identitas pengguna **sudah diketahui**, namun pengguna tersebut **tidak memiliki izin** untuk mengakses resource yang diminta — analoginya seperti seseorang yang sudah memiliki kartu akses, namun kartu tersebut hanya berlaku untuk lantai 1, sementara ia mencoba mengakses lantai 5 yang khusus diperuntukkan bagi admin

**`422 Unprocessable Entity`** — kode ini sering terlewatkan, namun sebenarnya cukup penting. Perbedaannya dengan `400`: kode `400` menandakan request tersebut **secara struktur** bermasalah (format JSON yang tidak valid, atau field wajib yang tidak disertakan). Kode `422` menandakan struktur JSON tersebut **sudah valid**, namun **nilai** yang terkandung di dalamnya tidak masuk akal secara aturan bisnis (misalnya umur diisi dengan nilai -5, atau format email yang salah).

### Daftar Kode Umum yang Sering Digunakan
- `200 OK` — request berhasil diproses
- `201 Created` — berhasil membuat data baru (umumnya setelah melakukan `POST`)
- `400 Bad Request` — input dari klien tidak valid/tidak sesuai format
- `401 Unauthorized` — belum melakukan login atau token yang digunakan tidak valid
- `403 Forbidden` — sudah login, namun tidak memiliki izin akses
- `404 Not Found` — resource yang dicari tidak ditemukan
- `409 Conflict` — terjadi konflik data (misalnya email yang sudah digunakan sebelumnya)
- `500 Internal Server Error` — terjadi kesalahan pada sisi server, bukan kesalahan dari klien

---

## 4. Header — Terbagi Menjadi 4 Kategori

Header dapat dianalogikan sebagai "amplop surat" — isi suratnya (body) merupakan data utama, sementara amplopnya (header) memberikan informasi tambahan seperti "dari siapa", "formatnya seperti apa", "harus dibuka dengan cara bagaimana" — tanpa perlu membuka isi surat terlebih dahulu.

### a) General Headers (berlaku baik pada request maupun response)
| Header | Fungsi |
|---|---|
| `Date` | Menunjukkan kapan pesan tersebut dibuat |
| `Connection` | Menentukan apakah koneksi TCP tetap dipertahankan (`keep-alive`) atau ditutup setelah request selesai |

### b) Request Headers (hanya terdapat pada request, dari klien menuju server)
| Header | Fungsi | Contoh |
|---|---|---|
| `Host` | Domain tujuan dari request | `api.example.com` |
| `User-Agent` | Informasi mengenai klien yang mengirimkan request (browser/aplikasi apa) | `Mozilla/5.0...` atau `PostmanRuntime/7.32` |
| `Accept` | Format response yang diinginkan oleh klien | `application/json` |
| `Accept-Language` | Bahasa yang menjadi preferensi klien | `id-ID, en-US` |
| `Authorization` | Kredensial yang digunakan untuk proses autentikasi | `Bearer eyJhbGc...` |
| `Content-Type` | Format dari body **yang dikirimkan** (apabila terdapat body) | `application/json` |
| `Content-Length` | Ukuran body dalam satuan bytes | `128` |
| `Cookie` | Cookie yang secara otomatis disertakan oleh browser | `session_id=abc123` |
| `Origin` | Domain asal dari request tersebut (penting dalam konteks CORS) | `https://myapp.com` |
| `If-None-Match` | Digunakan untuk conditional request (validasi cache) | `"etag-value"` |
| `Idempotency-Key` | Kunci unik agar server dapat mengenali sebuah retry (bukan standar resmi HTTP, namun merupakan konvensi umum di industri) | `7f3e9a21-...` |

### c) Response Headers (hanya terdapat pada response, dari server menuju klien)
| Header | Fungsi | Contoh |
|---|---|---|
| `Content-Type` | Format dari body **yang dikembalikan** | `application/json` |
| `Content-Length` | Ukuran response dalam satuan bytes | `512` |
| `Set-Cookie` | Server "menitipkan" cookie kepada browser | `session_id=abc123; HttpOnly` |
| `Cache-Control` | Instruksi mengenai caching (dibahas lebih detail pada bagian berikutnya) | `public, max-age=300` |
| `ETag` | "Sidik jari" unik dari sebuah resource, digunakan untuk validasi cache | `"33a64df5"` |
| `Location` | URL dari resource yang baru saja dibuat (umumnya disertakan bersamaan dengan status `201`) | `/orders/123` |
| `Access-Control-Allow-Origin` | Domain mana saja yang diperbolehkan mengakses (CORS) | `https://myapp.com` atau `*` |
| `X-RateLimit-Remaining` | Sisa kuota request yang masih tersedia (rate limiting) | `42` |

### d) Entity/Representation Headers (mendeskripsikan isi body, dapat muncul baik pada request maupun response)
| Header | Fungsi |
|---|---|
| `Content-Type` | Format dari data yang dikirimkan (JSON/form/dan lain sebagainya) |
| `Content-Encoding` | Menunjukkan apabila body telah di-compress (misalnya menggunakan `gzip`) |
| `Content-Language` | Bahasa dari konten yang dikirimkan |

### Header yang Paling Sering Digunakan dalam Praktik Sehari-Hari
Dari seluruh daftar di atas, `Content-Type: application/json` dan `Authorization: Bearer <token>` merupakan dua header yang digunakan pada lebih dari 90% kasus REST API modern. Header lainnya baru menjadi relevan sesuai dengan kasus penggunaannya masing-masing — misalnya `Set-Cookie`/`Cookie` baru relevan apabila strategi autentikasi yang dipilih berbasis session (akan dibahas pada Fase 3), `Cache-Control`/`ETag` baru relevan ketika optimasi performa API sudah menjadi perhatian (Fase 6), sementara `Access-Control-Allow-Origin` (CORS) akan muncul secara otomatis sebagai error pada browser console ketika frontend dan backend berada pada domain/port yang berbeda.

---

## 5. Body — Tidak Selalu Berbentuk JSON

Format body ditentukan oleh header `Content-Type`, dan terdapat beberapa format yang umum digunakan:

**1. `application/json`** — format paling umum digunakan pada REST API modern
```json
{ "product": "Kaos", "qty": 2 }
```

**2. `application/x-www-form-urlencoded`** — format yang lebih lama, umum digunakan pada HTML form standar
```
product=Kaos&qty=2
```
Ini merupakan format default ketika sebuah `<form>` HTML disubmit tanpa menggunakan JavaScript.

**3. `multipart/form-data`** — digunakan ketika diperlukan **upload file** bersamaan dengan data lainnya
```
------WebKitBoundary
Content-Disposition: form-data; name="product"

Kaos
------WebKitBoundary
Content-Disposition: form-data; name="image"; filename="kaos.jpg"
Content-Type: image/jpeg

<binary data gambar di sini>
------WebKitBoundary--
```
Format ini digunakan misalnya ketika membangun fitur upload foto profil.

**4. `text/plain`** atau raw bytes — digunakan untuk kasus-kasus khusus, jarang digunakan pada REST API pada umumnya

### Catatan Penting
`Content-Type` pada header **wajib sesuai** dengan format body yang sebenarnya dikirimkan. Apabila body yang dikirimkan berformat JSON namun header `Content-Type: application/json` tidak disertakan, server (termasuk framework Gin) dapat **gagal melakukan parsing** — ini merupakan bug klasik yang seringkali membuat pemula kebingungan mengapa fungsi `c.ShouldBindJSON()` pada Gin tidak berjalan sebagaimana mestinya, padahal body yang dikirimkan "terlihat benar".

### Cara Memeriksa Header dan Body Secara Langsung
Menggunakan Postman atau perintah `curl -v`, seluruh header dan body yang benar-benar terkirim/diterima dapat diperiksa secara langsung. Contoh:
```bash
curl -v -X POST http://localhost:8080/orders \
  -H "Content-Type: application/json" \
  -d '{"product":"Kaos","qty":2}'
```
Flag `-v` (verbose) akan menampilkan **seluruh** header yang sesungguhnya terkirim — sehingga tidak hanya berupa teori, namun benar-benar dapat diamati secara nyata.

---

## 6. Cookie & Session

### Latar Belakang: HTTP Bersifat Stateless
HTTP dirancang bersifat **stateless** — artinya, setiap request berdiri sendiri, dan server **tidak mengingat** apa yang telah dilakukan pada request-request sebelumnya (berbeda dengan percakapan antar manusia yang mengingat konteks sebelumnya). Agar server dapat "mengingat" bahwa seorang pengguna telah melakukan login, diperlukan sebuah mekanisme tambahan — inilah peran dari cookie dan session.

### Apa Itu Cookie
Cookie adalah **potongan data kecil (berukuran maksimal sekitar 4KB) yang disimpan pada browser**, dengan karakteristik utama: cookie akan **secara otomatis ikut terkirim** pada setiap request menuju domain yang sama, tanpa perlu ditambahkan secara manual pada kode. Ini berbeda dengan **localStorage**, yang **tidak** otomatis terkirim — data pada localStorage harus diambil secara manual dan kemudian dimasukkan ke dalam header secara eksplisit (inilah yang umumnya dilakukan ketika menggunakan JWT: mengambil token dari localStorage lalu memasukkannya secara manual ke dalam header `Authorization`).

### Bagaimana Cookie Dibuat
Alur pembuatan cookie tidak memerlukan penulisan kode JavaScript secara khusus:
1. Pengguna melakukan login, mengirimkan `POST /login`
2. Server melakukan verifikasi, kemudian pada **response**, server menambahkan header:
   ```
   Set-Cookie: session_id=abc123; HttpOnly; Secure; SameSite=Strict
   ```
3. Browser **secara otomatis** menyimpan cookie ini (tanpa memerlukan JavaScript sama sekali)
4. Pada request-request berikutnya menuju domain yang sama, browser **secara otomatis** menyertakan header:
   ```
   Cookie: session_id=abc123
   ```
5. Server membaca cookie tersebut, mencocokkannya dengan data session yang tersimpan, sehingga dapat mengetahui request tersebut berasal dari pengguna yang mana

Pada sisi backend Go menggunakan framework Gin, penulisan cookie umumnya cukup sederhana:
```go
c.SetCookie("session_id", "abc123", 3600, "/", "", false, true)
```

### Apakah Cookie Selalu Diperlukan?
**Tidak selalu wajib** — hal ini bergantung pada strategi autentikasi yang dipilih. Terdapat dua pendekatan besar yang umum digunakan:

| | Cookie + Session | JWT + localStorage |
|---|---|---|
| **Data autentikasi disimpan di** | Server (session), klien hanya menyimpan ID-nya saja | Sepenuhnya tersimpan pada sisi klien (localStorage) |
| **Terkirim secara otomatis?** | Ya, browser secara otomatis menyertakannya | Tidak, harus ditambahkan secara manual ke dalam header |
| **Rentan terhadap serangan XSS?** | Lebih aman **apabila** menggunakan atribut `HttpOnly` (JavaScript sama sekali tidak dapat membaca cookie tersebut) | Rentan — apabila terdapat celah XSS pada website, penyerang dapat **mencuri token secara langsung dari localStorage** menggunakan JavaScript |
| **Cocok digunakan untuk** | Aplikasi web tradisional (server-rendered ataupun SPA yang berada pada domain yang sama) | API yang digunakan oleh berbagai jenis klien (aplikasi mobile, SPA pada domain yang berbeda, integrasi pihak ketiga) |
| **Memerlukan penyimpanan state di server?** | Ya (data session tersimpan di memori atau Redis) | Tidak — inilah sebabnya disebut "stateless", karena seluruh informasi sudah terkandung di dalam token itu sendiri |

### Mengapa Cookie Tidak Selalu Digunakan pada Setiap Project
Tidak menggunakan cookie pada suatu project **bukan berarti sebuah kesalahan** — ini hanya pilihan pendekatan yang berbeda. Menggunakan JWT yang disimpan pada localStorage merupakan pilihan yang valid dan umum digunakan, terutama untuk Single Page Application (SPA) yang backend-nya berupa REST API yang terpisah. Banyak project modern — terutama yang backend-nya berfungsi sebagai "hanya" API yang digunakan oleh berbagai platform (mobile dan web sekaligus) — cenderung lebih memilih JWT karena sifatnya yang lebih fleksibel untuk kebutuhan multi-platform.

### Apakah Session Harus Selalu Berpasangan dengan Cookie?
**Tidak harus**, namun **paling umum** dipasangkan bersama. Cookie hanyalah "kendaraan pengangkut" — session ID sebenarnya dapat dikirimkan melalui cara lain (misalnya melalui header custom), namun cookie merupakan cara yang paling praktis karena dapat terkirim secara **otomatis** tanpa memerlukan usaha tambahan dari sisi frontend.

### Apakah Cookie Disimpan di localStorage?
**Tidak.** Ini merupakan poin penting yang perlu diluruskan — cookie dan localStorage merupakan **dua mekanisme penyimpanan yang sepenuhnya terpisah** pada browser:

- **Cookie** — media penyimpanan berukuran kecil (sekitar 4KB), secara otomatis terkirim pada setiap HTTP request, dapat diatur menjadi `HttpOnly` (sehingga sama sekali tidak dapat diakses oleh JavaScript, hanya dapat "dipegang" oleh browser dan server)
- **localStorage** — media penyimpanan dengan kapasitas yang jauh lebih besar (sekitar 5-10MB), **HARUS** diambil secara manual menggunakan JavaScript (`localStorage.getItem()`), **TIDAK** otomatis terkirim ke server, dan **selalu** dapat diakses oleh JavaScript (inilah yang membuatnya rentan apabila terdapat celah XSS)

Apabila sebelumnya pernah membangun sistem autentikasi menggunakan JWT yang disimpan pada localStorage, hal tersebut **tidak ada kaitannya sama sekali** dengan cookie — keduanya merupakan dua pendekatan yang berdiri sendiri-sendiri, dan dapat dipilih salah satu (atau bahkan digabungkan: JWT yang disimpan di dalam cookie yang bersifat `HttpOnly` — pendekatan yang semakin populer karena menggabungkan keamanan dari cookie dengan fleksibilitas dari token).

### Mengenai Popup "Accept All Cookies"
Popup ini umumnya muncul ketika pertama kali membuka sebuah website (terutama website yang berbasis atau menargetkan pengguna di Eropa/mematuhi regulasi GDPR). Tujuannya, sebuah website biasanya menggunakan **beberapa jenis cookie sekaligus**:

1. **Essential/functional cookies** — digunakan untuk fungsi dasar website (misalnya menyimpan isi keranjang belanja, preferensi bahasa). Jenis ini umumnya **tidak dapat ditolak**, karena tanpa cookie ini website tidak dapat berfungsi dengan semestinya.
2. **Analytics cookies** — digunakan untuk mengukur perilaku pengguna (misalnya Google Analytics), melihat halaman mana yang paling sering dikunjungi, berapa lama pengguna bertahan pada suatu halaman.
3. **Advertising/marketing cookies** — digunakan untuk melakukan **tracking** pengguna **lintas website**, sehingga iklan yang ditampilkan dapat bersifat "personalized" (inilah alasan mengapa setelah melihat produk tertentu pada satu website, iklan produk serupa kemudian muncul pada website lain — ini merupakan efek dari tracking cookie).

Popup "Accept All" pada dasarnya merupakan bentuk **kepatuhan terhadap regulasi hukum** (GDPR di Eropa, dan regulasi serupa di berbagai negara lainnya) — website **diwajibkan** untuk meminta izin secara eksplisit sebelum memasang cookie tracking/marketing (di luar cookie yang bersifat essential). Apabila tombol "Accept All" ditekan, artinya izin diberikan untuk seluruh jenis cookie termasuk yang digunakan untuk tracking iklan. Apabila terdapat opsi "Reject" atau "Manage Preferences", pengguna dapat memilih untuk hanya menyetujui cookie yang bersifat essential saja.

---

## Bonus: GraphQL

### Apa Itu GraphQL
GraphQL adalah sebuah **query language untuk API**, dikembangkan oleh Facebook (Meta) pada tahun 2015, yang menjadi salah satu pendekatan alternatif dari REST yang telah dipelajari sebelumnya.

### Perbedaan Fundamental dengan REST
Pada **REST**, setiap resource memiliki endpoint tersendiri, dan **server-lah yang menentukan** field apa saja yang akan dikembalikan:
```
GET /users/5        → mengembalikan SEMUA field pada user (nama, email, alamat, dan lain-lain)
GET /users/5/orders → mengembalikan SEMUA field pada order
```
Apabila frontend hanya membutuhkan field `nama` saja, server tetap akan mengembalikan seluruh field yang ada — inilah yang disebut **over-fetching** (data yang diterima terlalu banyak, memboroskan bandwidth). Di sisi lain, apabila frontend membutuhkan data dari 2 resource sekaligus (misalnya nama user beserta daftar order-nya), diperlukan **2 kali request** — inilah yang disebut **under-fetching**.

Pada **GraphQL**, hanya terdapat **1 endpoint** (`POST /graphql`), dan **klien-lah yang menentukan** field apa saja yang diinginkan, dalam satu kali request saja:
```graphql
query {
  user(id: 5) {
    name
    orders {
      product
      total
    }
  }
}
```
Response yang dikembalikan akan **persis** sesuai dengan yang diminta — tidak lebih, tidak kurang.

### Konsep Penting dalam GraphQL
- **Schema** — kontrak yang mendefinisikan tipe-tipe data yang tersedia beserta relasinya (mirip dengan blueprint database, namun diterapkan untuk API)
- **Query** — digunakan untuk **membaca** data (setara dengan `GET` pada REST)
- **Mutation** — digunakan untuk **mengubah** data, baik create/update/delete (setara dengan `POST`/`PUT`/`DELETE` pada REST)
- **Resolver** — fungsi pada sisi server yang bertugas "mengetahui cara mengambil" setiap field yang diminta

### Kapan GraphQL Cocok Digunakan Dibandingkan REST
REST tetap menjadi fondasi yang **wajib** dikuasai terlebih dahulu (dan itulah yang sedang dipelajari saat ini), karena mayoritas lowongan pekerjaan backend mencari kemampuan REST API. GraphQL merupakan **skill tambahan** yang baik untuk dipelajari **setelah** REST sudah dikuasai dengan baik — beberapa perusahaan besar (GitHub, Shopify) menggunakan GraphQL, namun porsinya masih jauh lebih sedikit dibandingkan REST pada lowongan pekerjaan secara umum.

---

## Bonus: HTTP QUERY — Method HTTP yang Baru Distandarisasi

Ini merupakan method HTTP baru yang secara resmi telah distandarisasi oleh IETF sebagai **RFC 10008** pada bulan Juni 2026 — sehingga ini benar-benar merupakan perkembangan yang sangat baru. Method ini dirancang untuk mengisi celah antara `GET` dan `POST`.

### Latar Belakang Kebutuhan
`GET` bersifat aman, idempoten, dan dapat di-cache, namun parameter query harus disematkan pada URL — hal ini menimbulkan keterbatasan panjang yang berbeda-beda pada berbagai proxy, dan URL cenderung lebih mudah tercatat pada log dibandingkan body request. Filter yang kompleks akan menjadi string yang sulit dibaca. Di sisi lain, `POST` mendukung body request yang besar, namun tanpa pengetahuan khusus mengenai resource dan server, tidak ada sinyal pada protokol yang menunjukkan bahwa operasi tersebut bersifat aman dan hanya untuk membaca data (read-only).

### Definisi QUERY
QUERY meminta agar target request memproses konten yang disertakan secara **aman dan idempoten**, kemudian merespons dengan hasil pemrosesan tersebut — serupa dengan request POST, namun request QUERY dapat secara otomatis diulang atau dimulai kembali tanpa perlu khawatir mengenai perubahan state yang parsial.

### Kegunaan Praktis
Digunakan untuk kasus-kasus di mana diperlukan pengiriman **query/filter yang kompleks** (misalnya mencari produk dengan 10 kriteria filter sekaligus) yang apabila menggunakan `GET`, query string-nya akan menjadi sangat panjang dan sulit dikelola — namun tetap menginginkan sifat "safe & idempotent" seperti `GET` (bukan `POST` yang tidak memiliki jaminan tersebut). Sebelumnya, developer seringkali **terpaksa** menggunakan `POST` untuk kasus seperti ini walaupun operasinya sebenarnya hanya "membaca data" saja — inilah yang menjadi solusi dari `QUERY`.

### Status Adopsi Saat Ini
Karena baru saja distandarisasi, tingkat adopsinya masih bergantung pada implementasi di seluruh lapisan stack teknologi — untuk aplikasi server-side di mana keseluruhan stack berada di bawah kendali sendiri, penggunaan QUERY dapat langsung dimulai. Namun untuk API publik, langkah yang lebih pragmatis kemungkinan adalah menunggu hingga klien-klien besar dan perantara (proxy/CDN) turut mendukungnya. Terdapat pula catatan terkait keamanan — WAF (Web Application Firewall), proxy, framework, dan load-balancer versi lama kemungkinan belum mengenali method QUERY, sehingga beberapa stack berpotensi menolaknya, sementara yang lain mungkin memperlakukannya secara berbeda dibandingkan POST.

### Rekomendasi Praktis
Untuk saat ini, dalam pengembangan project Go/Gin, belum perlu terburu-buru untuk menggunakan `QUERY` — pengetahuan mengenai keberadaannya sudah cukup baik untuk saat ini, namun dalam dunia kerja nyata (terutama pada perusahaan yang stack teknologinya belum diperbarui), pola lama akan tetap lebih sering ditemukan: `GET` untuk query sederhana, atau `POST` yang "dipaksakan" untuk digunakan sebagai search endpoint pada query yang kompleks.

---

## Kesimpulan
HTTP Fundamentals menjadi bahasa dasar yang digunakan pada setiap REST API. Method HTTP beserta konsep idempotency menentukan desain endpoint yang aman untuk di-retry, status code menentukan komunikasi error yang jelas kepada klien, header dan body menentukan format komunikasi yang digunakan, sedangkan cookie/session (atau alternatifnya, JWT) menentukan cara server "mengingat" identitas pengguna pada protokol yang secara alami bersifat stateless. Keseluruhan pemahaman ini menjadi basis penting untuk sub-fase selanjutnya pada Fase 1: REST Design Principles, Request Validation & Error Handling, API Documentation, serta Rate Limiting & Idempotency.
