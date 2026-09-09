# Fase 0.4 — OOP & SOLID 🐹

## Deskripsi Singkat
OOP (Object-Oriented Programming) adalah paradigma pemrograman yang menyusun kode berdasarkan konsep "objek" — entitas yang memiliki data (state) dan perilaku (behavior) sekaligus. Perlu dicatat, Go **tidak memiliki** konsep `class` seperti pada bahasa Java atau PHP — namun konsep OOP tetap dapat diterapkan menggunakan kombinasi `struct` dan `interface`. SOLID adalah kumpulan lima prinsip tambahan yang membantu menjaga kode tetap terstruktur dengan baik dan tidak menjadi "kode spageti" — kumpulan prinsip ini sangat sering ditanyakan dalam technical interview posisi backend developer.

## Overview
| Konsep | Keterangan Singkat |
|---|---|
| Encapsulation | Menyembunyikan detail implementasi internal dari dunia luar |
| Abstraction | Berfokus pada "apa yang dilakukan", bukan "bagaimana cara melakukannya" |
| Composition (pengganti Inheritance di Go) | Menggabungkan struct, bukan "mewarisi" seperti pada bahasa OOP klasik |
| Polymorphism | Satu interface yang dapat memiliki banyak bentuk implementasi berbeda |
| S — Single Responsibility | Satu struct/function seharusnya hanya memiliki satu alasan untuk berubah |
| O — Open/Closed | Kode harus terbuka untuk ditambahkan fitur baru, namun tertutup untuk dimodifikasi |
| L — Liskov Substitution | Setiap implementasi interface harus dapat saling menggantikan tanpa menimbulkan perilaku aneh |
| I — Interface Segregation | Interface sebaiknya berukuran kecil dan spesifik, bukan "gendut" berisi banyak method |
| D — Dependency Inversion | Kode seharusnya bergantung pada abstraksi/interface, bukan pada implementasi konkret |

---

## 4 Pilar OOP di Go

### 1. Encapsulation (Penyembunyian Detail Internal)
Analogi yang paling tepat adalah **remote TV** — pengguna cukup menekan tombol untuk mengganti channel, tanpa perlu mengetahui rangkaian sirkuit elektronik yang bekerja di dalamnya. Dalam bahasa Go, encapsulation diatur melalui **kapitalisasi huruf pertama** pada nama field atau function:

```go
type Account struct {
    Balance float64 // huruf besar di awal = dapat diakses dari luar package (exported)
    pin     string  // huruf kecil di awal = bersifat "private", hanya dapat diakses dari dalam package yang sama (unexported)
}
```

Prinsip ini penting karena membatasi akses langsung terhadap data internal, sehingga perubahan pada data tersebut hanya dapat dilakukan melalui method-method yang telah disediakan secara sengaja (misalnya method `Deposit()` atau `Withdraw()`), bukan dengan mengubah nilai field secara sembarangan dari luar.

### 2. Abstraction (Fokus pada "Apa", Bukan "Bagaimana")
Prinsip ini menekankan pada kemampuan menggunakan sebuah fungsi tanpa perlu memahami detail implementasi di baliknya. Sebagai contoh, seorang developer yang memanggil fungsi `SaveToDatabase()` cukup mengetahui bahwa fungsi tersebut akan menyimpan data — tanpa perlu mengetahui detail query SQL yang dijalankan setiap kali fungsi tersebut dipanggil. Abstraction mempermudah kolaborasi tim, karena developer lain tidak perlu memahami seluruh detail implementasi sebuah modul untuk dapat menggunakannya.

### 3. Composition — Pengganti Inheritance di Go
Bahasa pemrograman OOP klasik seperti Java atau PHP menggunakan konsep **inheritance** (pewarisan) melalui keyword `extends`, di mana sebuah class dapat "mewarisi" seluruh properti dan method dari class lainnya. Go dengan sengaja **tidak menyediakan** mekanisme inheritance seperti ini. Sebagai gantinya, Go menggunakan pendekatan **composition** — yaitu menyisipkan (embed) satu struct ke dalam struct lainnya:

```go
type Animal struct {
    Name string
}
func (a Animal) Eat() string { 
    return a.Name + " sedang makan" 
}

type Dog struct {
    Animal // struct Animal "disisipkan" ke dalam struct Dog, bukan "diwarisi"
    Breed string
}
```

Dengan pendekatan ini, struct `Dog` secara otomatis memperoleh akses terhadap field dan method milik `Animal` (misalnya `dog.Eat()` dapat langsung dipanggil), namun hubungan antar keduanya bersifat "memiliki" (has-a), bukan "adalah" (is-a) seperti pada inheritance klasik. Filosofi ini dikenal luas dalam dunia pemrograman sebagai **"favor composition over inheritance"** — bahkan pada bahasa pemrograman lain yang mendukung inheritance sekalipun, prinsip ini tetap dianjurkan karena composition menghasilkan struktur kode yang lebih fleksibel dan mudah dipelihara dibandingkan hierarki inheritance yang dalam dan rumit.

### 4. Polymorphism (Satu Interface, Banyak Bentuk)
Polymorphism di Go diimplementasikan melalui `interface` — sebuah kontrak yang mendefinisikan method apa saja yang harus dimiliki oleh sebuah tipe data, tanpa mempedulikan bagaimana tipe data tersebut mengimplementasikannya:

```go
type Shape interface {
    Area() float64
}

type Circle struct{ Radius float64 }
func (c Circle) Area() float64 { 
    return 3.14 * c.Radius * c.Radius 
}

type Rectangle struct{ Width, Height float64 }
func (r Rectangle) Area() float64 { 
    return r.Width * r.Height 
}

// fungsi ini dapat menerima Circle ATAUPUN Rectangle,
// karena keduanya sama-sama mengimplementasikan interface Shape
func PrintArea(s Shape) {
    fmt.Println(s.Area())
}
```

Inilah yang menjadikan interface di Go begitu powerful — satu fungsi (`PrintArea`) dapat bekerja dengan berbagai jenis struct yang berbeda-beda, selama struct tersebut memenuhi kontrak interface yang disyaratkan.

---

## SOLID — Lima Prinsip untuk Menjaga Kualitas Kode

### S — Single Responsibility Principle
Prinsip ini menyatakan bahwa satu struct atau function seharusnya hanya memiliki **satu alasan untuk berubah**. Apabila sebuah `UserService` menangani validasi, penyimpanan ke database, DAN pengiriman email sekaligus dalam satu tempat, itu adalah tanda bahwa tanggung jawab tersebut perlu dipecah menjadi bagian-bagian yang lebih kecil dan fokus:

```go
// ❌ Melanggar prinsip - terlalu banyak tanggung jawab dalam satu struct
type UserService struct{}
func (s UserService) CreateUser() {}
func (s UserService) SendWelcomeEmail() {}

// ✅ Sesuai prinsip - tanggung jawab dipisahkan berdasarkan fungsinya masing-masing
type UserService struct{}
type EmailService struct{}
```

Manfaat utama dari prinsip ini adalah memudahkan pengujian (testing) dan pemeliharaan kode di masa depan, karena perubahan pada satu tanggung jawab (misalnya cara pengiriman email) tidak akan memengaruhi bagian lain (misalnya logika pembuatan user).

### O — Open/Closed Principle
Prinsip ini menyatakan bahwa kode harus **terbuka untuk ditambahkan fitur baru** (open for extension), namun **tertutup untuk dimodifikasi** (closed for modification). Contoh interface `Shape` pada bagian sebelumnya adalah ilustrasi yang sangat baik untuk prinsip ini — apabila ingin menambahkan bentuk baru seperti `Triangle`, developer cukup membuat struct baru yang mengimplementasikan interface `Shape`, tanpa perlu mengubah fungsi `PrintArea()` yang sudah ada sebelumnya. Ini mengurangi risiko munculnya bug baru pada kode yang sebelumnya sudah berjalan dengan baik.

### L — Liskov Substitution Principle
Prinsip ini menyatakan bahwa apabila `B` merupakan sebuah implementasi dari interface `A`, maka `B` harus dapat "menggantikan" `A` di manapun digunakan, tanpa menimbulkan error atau perilaku yang tidak diharapkan. Intinya, setiap implementasi dari sebuah interface harus tetap konsisten dengan "janji" atau kontrak yang telah didefinisikan oleh interface tersebut — tidak boleh ada implementasi yang justru menyimpang dari perilaku yang seharusnya.

### I — Interface Segregation Principle
Prinsip ini menganjurkan untuk **tidak membuat satu interface besar** yang berisi banyak method sekaligus, melainkan memecahnya menjadi beberapa interface yang lebih kecil dan spesifik sesuai kebutuhan:

```go
// ❌ Interface terlalu besar (gendut)
type Worker interface {
    Work()
    Eat()
    Sleep()
}

// ✅ Dipecah menjadi interface-interface kecil sesuai kebutuhan
type Workable interface { Work() }
type Eatable interface { Eat() }
```

Dengan pendekatan ini, sebuah struct tidak "dipaksa" untuk mengimplementasikan method yang sebenarnya tidak relevan dengan fungsinya (misalnya sebuah robot yang mengimplementasikan interface `Worker` tidak seharusnya dipaksa untuk mengimplementasikan method `Eat()`).

### D — Dependency Inversion Principle
Prinsip ini menyatakan bahwa kode pada level yang lebih tinggi (high-level) **tidak boleh bergantung langsung** pada detail implementasi konkret, melainkan harus bergantung pada **interface/abstraksi**. Prinsip inilah yang menjadi basis dari konsep **Dependency Injection**, yang akan sangat berguna pada Fase 5 (Software Architecture) untuk membuat kode yang lebih mudah diuji (testable):

```go
// ❌ Bergantung langsung pada implementasi konkret (PostgreSQL)
type OrderService struct {
    db *PostgresDB
}

// ✅ Bergantung pada interface/abstraksi, implementasinya dapat berupa apa saja
// (PostgreSQL, MySQL, bahkan mock database untuk keperluan testing)
type Repository interface {
    Save(order Order) error
}
type OrderService struct {
    repo Repository
}
```

Dengan pendekatan ini, saat melakukan unit testing, `OrderService` dapat diuji menggunakan implementasi `Repository` palsu (mock) tanpa perlu benar-benar terhubung ke database PostgreSQL yang sesungguhnya — inilah alasan mengapa prinsip ini sangat penting untuk topik testing pada Fase 4 roadmap.

---

## Kesimpulan
Penerapan OOP di Go memiliki pendekatan yang berbeda dibandingkan bahasa pemrograman OOP klasik lainnya, karena tidak adanya konsep `class` maupun `inheritance` — sebagai gantinya, Go mengandalkan kombinasi `struct`, `interface`, dan `composition` untuk mencapai empat pilar OOP (encapsulation, abstraction, composition, polymorphism). Sementara itu, kelima prinsip SOLID menjadi fondasi penting dalam membangun kode yang mudah dipelihara (maintainable) dan mudah diuji (testable) — pemahaman ini akan langsung dipraktikkan secara nyata pada **Fase 5 (Software Architecture)** saat melakukan refactoring project menuju layered/clean architecture, khususnya prinsip Dependency Inversion yang menjadi dasar dari penerapan Dependency Injection dalam pengembangan backend Go secara profesional.
