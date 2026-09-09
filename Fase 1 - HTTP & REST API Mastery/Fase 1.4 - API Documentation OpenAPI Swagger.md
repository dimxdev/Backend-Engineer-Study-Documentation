# Fase 1.4 — API Documentation (OpenAPI/Swagger) 🐹

## Deskripsi Singkat
Dokumentasi API yang baik berfungsi sebagai "kontrak" resmi antara backend dan siapapun yang mengonsumsi API tersebut (frontend, aplikasi mobile, tim lain, bahkan pihak ketiga/third-party). Tanpa dokumentasi yang jelas, satu-satunya cara untuk mengetahui struktur endpoint adalah dengan membaca kode secara langsung — yang tentunya memakan waktu dan rawan terjadi kesalahan interpretasi. OpenAPI dan Swagger merupakan standar serta tools yang digunakan secara luas di industri untuk membangun dokumentasi API secara otomatis dan interaktif.

## Overview
| Topik | Keterangan Singkat |
|---|---|
| OpenAPI vs Swagger | OpenAPI adalah spesifikasi/standar, Swagger adalah kumpulan tools yang dibangun di atasnya |
| Cara Kerja di Go | Generate otomatis dari comment menggunakan library `swaggo/swag` |
| Setup Swagger UI di Gin | Menampilkan dokumentasi interaktif langsung dari browser |
| Perbandingan Antar Framework | Setiap bahasa/framework memiliki cara generate yang berbeda, namun hasil akhirnya tetap format OpenAPI yang universal |

---

## 1. Kenapa Dokumentasi API Penting

Bayangkan sebuah API dibangun untuk digunakan oleh sebuah tim, kemudian beberapa bulan kemudian rekan tim (atau bahkan diri sendiri!) lupa mengenai struktur endpoint tersebut — field apa saja yang bersifat wajib, bagaimana bentuk response yang dikembalikan. Tanpa dokumentasi, satu-satunya cara untuk mengetahuinya adalah dengan **membaca kode secara langsung**, yang jelas memakan waktu dan berisiko menimbulkan kesalahan interpretasi. Dokumentasi API yang baik menjadi "kontrak" resmi yang menjembatani komunikasi antara backend dan pihak-pihak yang mengonsumsi API tersebut.

## 2. OpenAPI vs Swagger — Perbedaan yang Sering Tertukar

Penting untuk memahami perbedaan mendasar ini:

- **OpenAPI** adalah sebuah **spesifikasi/standar** — yaitu format YAML/JSON yang mendeskripsikan struktur sebuah API secara terstandarisasi: endpoint apa saja yang tersedia, parameter apa yang dibutuhkan, bagaimana bentuk response yang dikembalikan, dan sebagainya.
- **Swagger** adalah **kumpulan tools** yang dibangun di atas spesifikasi OpenAPI tersebut — salah satu yang paling terkenal adalah **Swagger UI**, yaitu halaman web interaktif yang secara otomatis ter-generate dari spesifikasi OpenAPI, memungkinkan siapapun untuk melihat seluruh endpoint sekaligus **mencoba langsung** (melakukan request) dari dalam browser tanpa perlu menggunakan tools tambahan seperti Postman.

Alur kerjanya: menulis atau men-generate spesifikasi **OpenAPI** terlebih dahulu, kemudian **Swagger UI** akan menampilkan spesifikasi tersebut dalam bentuk halaman interaktif yang mudah dibaca dan digunakan.

## 3. Cara Kerja di Go — Generate Otomatis dari Comment

Pada ekosistem Go (termasuk framework Gin), pendekatan yang paling umum digunakan **bukan** dengan menulis file YAML secara manual, melainkan menggunakan library `swaggo/swag` yang **secara otomatis men-generate** spesifikasi OpenAPI dari **comment** yang dituliskan di atas kode handler. Pendekatan ini menguntungkan karena dokumentasi akan selalu "menempel" dengan kode aslinya — apabila terjadi perubahan pada kode, comment yang bersangkutan cukup diperbarui, kemudian generator dijalankan kembali, dan dokumentasi akan ikut ter-update secara otomatis.

**Contoh comment yang dituliskan di atas handler:**
```go
// CreateOrder godoc
// @Summary      Membuat order baru
// @Description  Membuat order baru untuk produk yang dipilih
// @Tags         orders
// @Accept       json
// @Produce      json
// @Param        input body CreateOrderInput true "Data order"
// @Success      201  {object}  Order
// @Failure      400  {object}  ErrorResponse
// @Failure      422  {object}  ErrorResponse
// @Router       /orders [post]
func CreateOrder(c *gin.Context) {
    // ... isi handler
}
```

Penjelasan tag-tag yang digunakan:
- `@Summary` — ringkasan singkat mengenai fungsi endpoint tersebut
- `@Description` — deskripsi lebih detail mengenai endpoint tersebut
- `@Tags` — pengelompokan endpoint (misalnya seluruh endpoint terkait order dikelompokkan dalam tag `orders`)
- `@Accept` dan `@Produce` — format data yang diterima dan dihasilkan (umumnya `json`)
- `@Param` — parameter yang dibutuhkan, baik dari body, query, maupun path
- `@Success` dan `@Failure` — kemungkinan response yang dihasilkan beserta status code dan struktur data-nya
- `@Router` — path endpoint beserta HTTP method yang digunakan

Setelah comment ditulis, generator dijalankan menggunakan perintah:
```bash
swag init
```
Perintah ini akan menghasilkan file `docs/swagger.json` (spesifikasi OpenAPI) secara otomatis berdasarkan comment-comment yang telah dituliskan sebelumnya.

## 4. Menyalakan Swagger UI pada Gin

```go
import (
    swaggerFiles "github.com/swaggo/files"
    ginSwagger "github.com/swaggo/gin-swagger"
)

r.GET("/swagger/*any", ginSwagger.WrapHandler(swaggerFiles.Handler))
```

Setelah konfigurasi ini ditambahkan, membuka `http://localhost:8080/swagger/index.html` akan menampilkan sebuah halaman interaktif yang berisi seluruh endpoint yang telah diberikan comment sebelumnya, lengkap dengan tombol "Try it out" yang memungkinkan pengujian API secara langsung dari dalam browser tanpa memerlukan tools tambahan.

## 5. Perbandingan Cara Generate Dokumentasi Antar Framework

Penting untuk dipahami bahwa yang **berbeda** antar framework/bahasa pemrograman adalah cara/tools untuk **men-generate** spesifikasinya — hal ini wajar karena setiap bahasa memiliki gaya annotation/decorator masing-masing. Namun yang **sama** adalah hasil akhirnya: file spesifikasi **OpenAPI (dalam format JSON/YAML)** bersifat **universal dan terstandarisasi**. Sehingga meskipun cara penulisannya berbeda-beda, begitu telah menjadi file OpenAPI, **Swagger UI dapat menampilkannya dengan cara yang sama persis**, terlepas dari apakah spesifikasi tersebut dihasilkan dari Go, Python, ataupun Java sekalipun.

| Framework/Bahasa | Cara Generate | Gaya Penulisan |
|---|---|---|
| **Go (Gin/Echo/Fiber)** | `swaggo/swag` — generate dari **comment** di atas function | Comment annotation (`@Summary`, `@Param`, dan sebagainya) |
| **Node.js (Express)** | `swagger-jsdoc` — generate dari **JSDoc comment**, atau menulis YAML secara manual kemudian disajikan menggunakan `swagger-ui-express` | JSDoc comment, dengan sintaks yang berbeda dari Go |
| **NestJS** | Built-in `@nestjs/swagger` — menggunakan **decorator** langsung pada kode (bukan comment) | Decorator (`@ApiOperation()`, `@ApiResponse()`) |
| **Laravel (PHP)** | `l5-swagger` — mirip dengan swaggo, generate dari **comment** (format PHPDoc) di atas controller | Comment annotation |
| **Spring Boot (Java)** | `springdoc-openapi` — menggunakan **annotation** Java langsung pada kode | Annotation (`@Operation`, `@ApiResponse`) |
| **FastAPI (Python)** | **Otomatis ter-generate tanpa memerlukan comment/decorator tambahan** — cukup berdasarkan type hint dan Pydantic model yang sudah ada | Otomatis dihasilkan dari struktur kode itu sendiri |

### Contoh Perbandingan Langsung

**Go (swaggo):**
```go
// @Summary      Membuat order baru
// @Param        input body CreateOrderInput true "Data order"
// @Success      201  {object}  Order
```

**NestJS — menggunakan decorator, bukan comment:**
```typescript
@ApiOperation({ summary: 'Membuat order baru' })
@ApiResponse({ status: 201, type: Order })
@Post('orders')
createOrder(@Body() input: CreateOrderInput) { ... }
```

**FastAPI — paling minim effort tambahan:**
```python
@app.post("/orders", response_model=Order)
def create_order(input: CreateOrderInput):
    ...
# Swagger UI otomatis muncul di /docs, TANPA perlu menulis comment/decorator dokumentasi terpisah!
```
FastAPI menjadi contoh menarik — karena Python menggunakan **type hint** yang eksplisit (`CreateOrderInput`, `Order`), framework tersebut dapat "membaca" langsung struktur data dari kode function tanpa memerlukan instruksi tambahan apapun.

## 6. Kenapa Penting Memahami Pola Ini, Bukan Sekadar Menghafal Satu Cara

Dalam dunia kerja, terdapat kemungkinan untuk berpindah pekerjaan atau bekerja pada project yang menggunakan stack teknologi berbeda dari Go. Apabila konsep dasarnya sudah dipahami (OpenAPI merupakan standar universal, sementara tools seperti Swagger hanyalah "penerjemah" dari kode menjadi spesifikasi tersebut), maka ketika berhadapan dengan framework baru, yang perlu dicari hanyalah "bagaimana cara men-generate dokumentasi pada framework ini" — tanpa perlu mempelajari ulang dari awal mengenai **apa itu OpenAPI/Swagger**, karena konsep dasarnya tetap sama di manapun diterapkan.

---

## Kesimpulan
Dokumentasi API menggunakan OpenAPI dan Swagger menjadi jembatan komunikasi yang krusial antara backend dan seluruh pihak yang mengonsumsi API tersebut. OpenAPI berperan sebagai standar/spesifikasi universal, sementara Swagger (khususnya Swagger UI) berperan sebagai tools untuk menampilkan spesifikasi tersebut secara interaktif. Pada ekosistem Go, library `swaggo/swag` memungkinkan dokumentasi di-generate secara otomatis dari comment di atas kode handler, sehingga dokumentasi tetap selaras dengan perubahan kode yang terjadi. Meskipun setiap framework/bahasa pemrograman memiliki cara generate yang berbeda-beda, pemahaman terhadap konsep dasar OpenAPI sebagai standar universal akan memudahkan adaptasi ke framework/bahasa manapun di kemudian hari.
