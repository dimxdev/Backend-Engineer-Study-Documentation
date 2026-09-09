# Fase 1.3 — Request Validation & Error Handling 🐹

## Deskripsi Singkat
Validasi request adalah proses memastikan data yang dikirimkan oleh klien memenuhi aturan-aturan yang diharapkan sebelum data tersebut diproses lebih lanjut oleh server. Error handling yang konsisten memastikan setiap kesalahan yang terjadi — baik dari sisi klien maupun server — dikomunikasikan dengan format yang seragam di seluruh endpoint API. Kedua hal ini merupakan pembeda signifikan antara API yang terasa "asal jalan" dengan API yang benar-benar production-ready.

## Overview
| Topik | Keterangan Singkat |
|---|---|
| Kenapa Validasi Wajib di Backend | Validasi di frontend saja tidak cukup dan mudah dilewati |
| 3 Level Validasi | Structural, type/field, dan business rule |
| Standard Error Response Format | Struktur JSON error yang konsisten di seluruh endpoint |
| Centralized Error Handling | Pattern middleware untuk menangani error di satu tempat |
| Custom Validator | Aturan validasi spesifik untuk kebutuhan bisnis tertentu |
| Cross-Field Validation | Validasi yang bergantung pada nilai field lain |
| Sanitization | Membersihkan input sebelum diproses, berbeda dari validasi |
| Pesan Error yang User-Friendly | Menerjemahkan pesan teknis menjadi pesan yang mudah dipahami |
| Validasi pada Nested Struct | Validasi otomatis untuk data bersarang seperti array of object |

---

## 1. Kenapa Validasi itu Krusial (Bukan Sekadar "Nice to Have")

Prinsip paling fundamental dalam pengembangan backend adalah: **jangan pernah percaya data yang datang dari klien**. Sekalipun frontend telah melakukan validasi pada sisi client (misalnya menggunakan atribut HTML `required` atau validasi menggunakan JavaScript), validasi tersebut **sangat mudah dilewati** — seseorang dapat langsung melakukan request ke API menggunakan Postman atau curl tanpa melalui frontend sama sekali. Oleh karena itu, validasi **wajib** dilakukan pada sisi backend, terlepas dari seberapa "aman" validasi pada frontend terlihat.

**Analogi:** Validasi pada frontend ibarat satpam yang berjaga di pintu depan sebuah mall — dapat dicegat dengan mudah, namun apabila ada seseorang yang memanjat pagar belakang (langsung melakukan request ke API), tidak ada yang memeriksa. Validasi pada backend ibarat metal detector yang **wajib** dilalui oleh siapapun, terlepas dari pintu mana yang digunakan untuk masuk.

## 2. Tiga Level Validasi yang Perlu Dipahami

### Level 1 — Structural Validation (Apakah Format JSON Valid)
Ini merupakan level validasi paling dasar: apakah body request tersebut **dapat diproses (parse)** sebagai JSON sama sekali.

```go
var input CreateOrderInput
if err := c.ShouldBindJSON(&input); err != nil {
    c.JSON(400, gin.H{"error": "format JSON tidak valid"})
    return
}
```

Apabila klien mengirimkan JSON yang rusak (misalnya terdapat koma yang salah tempat, atau kurung kurawal yang tidak tertutup dengan benar), kegagalan akan langsung terjadi pada tahap ini. Inilah alasan mengapa `400 Bad Request` cocok digunakan pada kasus ini — permasalahan terletak pada struktur request itu sendiri, bukan pada logika bisnisnya.

### Level 2 — Type & Field Validation (Tipe Data & Field Wajib)
Level ini memeriksa: apakah field yang bersifat wajib benar-benar disertakan? Apakah tipe data yang dikirimkan sudah sesuai (misalnya angka, bukan string)?

Pada Go, hal ini paling mudah ditangani menggunakan struct tag beserta library `go-playground/validator` (yang telah terintegrasi secara built-in pada Gin melalui tag `binding`):

```go
type CreateOrderInput struct {
    ProductName string  `json:"product_name" binding:"required"`
    Quantity    int     `json:"quantity" binding:"required,gt=0"`
    Price       float64 `json:"price" binding:"required,gt=0"`
    Email       string  `json:"email" binding:"required,email"`
}
```

Penjelasan masing-masing tag yang digunakan:
- `required` — field wajib disertakan, tidak boleh kosong atau bernilai zero-value
- `gt=0` — singkatan dari "greater than 0", nilai angka harus lebih besar dari 0
- `email` — otomatis memvalidasi apakah format yang dimasukkan sesuai dengan format email
- Terdapat puluhan validator bawaan lainnya: `min=`, `max=`, `len=`, `oneof=` (nilai harus merupakan salah satu dari beberapa pilihan yang ditentukan), `url`, `uuid`, dan sebagainya

Apabila salah satu aturan validasi tersebut gagal dipenuhi, `ShouldBindJSON` akan secara otomatis mengembalikan error, yang kemudian dapat ditangkap:
```go
if err := c.ShouldBindJSON(&input); err != nil {
    c.JSON(400, gin.H{"error": err.Error()})
    return
}
```

Level ini **cocok** menggunakan status `400 Bad Request` — struktur data "salah" berdasarkan aturan dasar (field kosong, tipe data yang tidak sesuai).

### Level 3 — Business Rule Validation (Logika Bisnis)
Level ini **tidak dapat** ditangani hanya dengan struct tag, karena membutuhkan **logika tambahan** atau bahkan pemeriksaan langsung ke database.

**Contoh kasus nyata:**
- "Quantity tidak boleh melebihi stok yang tersedia" → membutuhkan query ke database terlebih dahulu untuk mengetahui jumlah stok
- "Email harus bersifat unik, tidak boleh terdapat duplikasi" → membutuhkan pemeriksaan ke database
- "Tanggal checkout tidak boleh berada di masa lalu" → membutuhkan logika perbandingan tanggal
- "Seorang user hanya boleh memiliki maksimal 1 order yang sedang aktif" → membutuhkan pemeriksaan terhadap state lain pada database

```go
func CreateOrder(c *gin.Context) {
    var input CreateOrderInput
    if err := c.ShouldBindJSON(&input); err != nil {
        c.JSON(400, gin.H{"error": "input tidak valid: " + err.Error()})
        return
    }

    // business rule validation
    product, err := getProductByID(input.ProductID)
    if err != nil {
        c.JSON(404, gin.H{"error": "produk tidak ditemukan"})
        return
    }

    if input.Quantity > product.Stock {
        c.JSON(422, gin.H{"error": "stok tidak mencukupi, tersisa " + strconv.Itoa(product.Stock)})
        return
    }

    // ... lanjut proses pembuatan order
}
```

Level ini **cocok** menggunakan status `422 Unprocessable Entity` — perbedaannya dengan `400`: struktur JSON sudah benar, tipe data juga sudah sesuai, namun **nilai** yang terkandung di dalamnya tidak masuk akal secara aturan bisnis (misalnya quantity melebihi stok yang tersedia).

## 3. Standard Error Response Format — Konsistensi Adalah Kunci

**Format error harus konsisten di SELURUH endpoint.** Apabila endpoint A mengembalikan error dengan format `{ "error": "email tidak valid" }`, sementara endpoint B mengembalikan `{ "message": "Terjadi kesalahan", "code": "INVALID_EMAIL" }`, hal ini akan menyulitkan frontend developer (atau bahkan diri sendiri, beberapa bulan kemudian) karena harus menebak-nebak struktur mana yang digunakan pada endpoint tertentu. Ini merupakan permasalahan nyata dalam dunia kerja — API yang tidak konsisten merupakan salah satu tanda paling jelas dari codebase yang "belum matang".

**Standar yang umum digunakan dalam industri** (menyerupai struktur yang digunakan oleh banyak API besar):

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Input tidak valid",
    "details": [
      {
        "field": "email",
        "message": "Format email tidak valid"
      },
      {
        "field": "quantity",
        "message": "Quantity harus lebih dari 0"
      }
    ]
  }
}
```

**Alasan struktur ini dianggap baik:**
- `success: false` — frontend dapat langsung memeriksa nilai boolean ini tanpa harus mengetahui detail status code secara spesifik
- `error.code` — sebuah kode yang **konsisten dan dapat dipetakan (mapping)** ke pesan lokal pada frontend (misalnya frontend memiliki tabel translasi untuk setiap `code`, bukan melakukan parsing terhadap string `message` yang berpotensi berubah-ubah)
- `error.details` — berbentuk array, karena **memungkinkan terdapat lebih dari 1 field yang mengalami error dalam satu waktu** (bayangkan sebuah form dengan 5 field, di mana 3 di antaranya tidak valid — pengguna ingin melihat seluruh error tersebut sekaligus, bukan harus submit ulang satu per satu)

**Response ketika berhasil, agar tetap konsisten:**
```json
{
  "success": true,
  "data": {
    "id": "abc-123",
    "product_name": "Kaos",
    "quantity": 2
  }
}
```

## 4. Implementasi Konkret di Go/Gin

**Membuat struct standar untuk error response:**
```go
type ErrorDetail struct {
    Field   string `json:"field"`
    Message string `json:"message"`
}

type ErrorInfo struct {
    Code    string        `json:"code"`
    Message string        `json:"message"`
    Details []ErrorDetail `json:"details,omitempty"`
}

type ErrorResponse struct {
    Success bool      `json:"success"`
    Error   ErrorInfo `json:"error"`
}
```

**Fungsi helper agar tidak perlu menulis ulang kode yang sama pada tiap endpoint:**
```go
func RespondError(c *gin.Context, status int, code string, message string, details []ErrorDetail) {
    c.JSON(status, ErrorResponse{
        Success: false,
        Error: ErrorInfo{
            Code:    code,
            Message: message,
            Details: details,
        },
    })
}

// digunakan seperti ini:
RespondError(c, 422, "INSUFFICIENT_STOCK", "Stok tidak mencukupi", nil)
```

## 5. Centralized Error Handling — Middleware Pattern

Daripada menuliskan `c.JSON(500, ...)` secara berulang-ulang pada setiap handler, pendekatan yang lebih rapi (dan akan digunakan kembali pada Fase 5 — Software Architecture) adalah membuat sebuah **middleware** yang menangkap seluruh error pada satu tempat:

```go
func ErrorHandlerMiddleware() gin.HandlerFunc {
    return func(c *gin.Context) {
        c.Next() // menjalankan handler terlebih dahulu

        if len(c.Errors) > 0 {
            err := c.Errors.Last()
            RespondError(c, 500, "INTERNAL_ERROR", "Terjadi kesalahan di server", nil)
            log.Println("Error:", err.Error()) // catat detail untuk keperluan debugging, JANGAN dikembalikan ke klien
        }
    }
}
```

**Alasan pentingnya pendekatan ini:** detail error teknis (misalnya `pq: duplicate key value violates unique constraint`) **tidak boleh** dikembalikan secara mentah kepada klien — selain tidak informatif bagi pengguna, hal ini juga berpotensi **membocorkan informasi sensitif** mengenai struktur database kepada pihak yang seharusnya tidak mengetahuinya (merupakan celah keamanan). Detail teknis sebaiknya dicatat (log) pada server, sementara pesan yang dikembalikan kepada klien bersifat aman dan bersifat umum.

## 6. Custom Validator — Ketika Validasi Bawaan Tidak Mencukupi

Tag bawaan (`required`, `email`, `gt=0`) sudah cukup untuk kasus-kasus umum, namun terkadang dibutuhkan aturan yang **spesifik sesuai kebutuhan bisnis**. Contoh: nomor telepon Indonesia yang harus diawali dengan `08` atau `+62`.

```go
import "github.com/go-playground/validator/v10"

func ValidateIndonesianPhone(fl validator.FieldLevel) bool {
    phone := fl.Field().String()
    matched, _ := regexp.MatchString(`^(08|\+62)[0-9]{9,12}$`, phone)
    return matched
}

// registrasi validator custom
validate := validator.New()
validate.RegisterValidation("id_phone", ValidateIndonesianPhone)
```

```go
type CreateUserInput struct {
    Phone string `json:"phone" binding:"required,id_phone"`
}
```

## 7. Cross-Field Validation — Validasi Antar Field

Terkadang validitas suatu field **bergantung** pada nilai field lainnya. Contoh klasik: `password_confirmation` harus sama persis dengan `password`.

```go
type RegisterInput struct {
    Password        string `json:"password" binding:"required,min=8"`
    PasswordConfirm string `json:"password_confirmation" binding:"required,eqfield=Password"`
}
```

`eqfield=Password` berarti "harus sama persis dengan nilai pada field `Password`". Terdapat pula `gtfield`, `ltfield` untuk melakukan perbandingan dengan field lainnya (misalnya: `tanggal_selesai` harus lebih besar dari `tanggal_mulai`).

## 8. Sanitization — Berbeda dari Validasi, Namun Sering Digabungkan

**Validasi** = menolak input yang tidak sesuai aturan. **Sanitization** = "membersihkan" input sebelum diproses lebih lanjut, agar tetap aman dan konsisten walaupun format yang dimasukkan sedikit "kotor".

```go
input.Email = strings.ToLower(strings.TrimSpace(input.Email))
input.Phone = strings.ReplaceAll(input.Phone, "-", "")
```

Sanitization penting terutama untuk mencegah terjadinya data duplikat yang sebenarnya sama namun berbeda format (misalnya `Dimas@Mail.com` dan `dimas@mail.com` akan dianggap sebagai 2 email yang berbeda apabila tidak diubah menjadi huruf kecil terlebih dahulu sebelum disimpan atau diperiksa).

## 9. Pesan Error yang User-Friendly (Localization)

Pesan default yang dihasilkan oleh `go-playground/validator` berbahasa Inggris dan bersifat teknis (contoh: `"Key: 'CreateOrderInput.Email' Error:Field validation for 'Email' failed on the 'email' tag"`) — pesan seperti ini **tidak boleh** langsung dikembalikan kepada pengguna. Pesan tersebut perlu dipetakan (mapping) menjadi pesan yang lebih mudah dipahami:

```go
func getErrorMessage(fe validator.FieldError) string {
    switch fe.Tag() {
    case "required":
        return fe.Field() + " wajib diisi"
    case "email":
        return "Format email tidak valid"
    case "gt":
        return fe.Field() + " harus lebih dari " + fe.Param()
    case "eqfield":
        return fe.Field() + " tidak sama dengan " + fe.Param()
    default:
        return fe.Field() + " tidak valid"
    }
}
```

## 10. Validasi pada Nested Struct

Apabila body request memiliki struct yang bersarang (misalnya checkout dengan daftar item), validator dapat berjalan secara otomatis ke dalam nested struct tersebut menggunakan tag `dive`:

```go
type OrderItem struct {
    ProductID string `json:"product_id" binding:"required"`
    Qty       int    `json:"qty" binding:"required,gt=0"`
}

type CheckoutInput struct {
    Items []OrderItem `json:"items" binding:"required,min=1,dive"`
}
```

Tag `dive` berarti "masuk ke dalam setiap elemen array `Items`, kemudian lakukan validasi pada masing-masing elemen tersebut sesuai dengan aturan yang telah didefinisikan pada struct `OrderItem`".

## Ringkasan Mapping Status Code untuk Validation & Error

| Situasi | Status Code |
|---|---|
| JSON rusak / tidak dapat diproses (parse) | 400 |
| Field wajib kosong / tipe data tidak sesuai | 400 |
| Data valid secara struktur, namun melanggar aturan bisnis | 422 |
| Resource yang direferensikan tidak ditemukan (misalnya `product_id` tidak ditemukan) | 404 |
| Pengguna tidak memiliki izin (misalnya mengedit order milik orang lain) | 403 |
| Error yang tidak terduga dari sisi server (bug, database down) | 500 |

---

## Kesimpulan
Validasi merupakan hal yang **wajib** diterapkan pada backend, terlepas dari apakah sudah divalidasi pada frontend atau belum. Terdapat 3 level validasi: structural (JSON valid), type/field (menggunakan struct tag `binding`), dan business rule (membutuhkan logika tambahan/pemeriksaan ke database). Format error response **harus konsisten** di seluruh endpoint — menggunakan struktur standar (`success`, `error.code`, `error.message`, `error.details`) agar dapat diprediksi oleh siapapun yang mengonsumsi API tersebut. Untuk kebutuhan yang lebih kompleks, terdapat custom validator, cross-field validation, sanitization, penerjemahan pesan error, serta validasi pada nested struct. Detail error teknis **tidak boleh** dikembalikan secara mentah kepada klien — dicatat (log) pada server, sementara pesan yang dikembalikan kepada klien bersifat aman.
