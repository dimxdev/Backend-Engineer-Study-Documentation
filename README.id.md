[English](README.md) | **Bahasa Indonesia**

# Backend Engineer Study Documentation

Kumpulan catatan belajar yang ditulis saat mempelajari backend engineering dengan Go. Setiap catatan adalah berkas Markdown mandiri yang menjelaskan satu topik dengan analogi, tabel, dan contoh kode Go, sehingga dapat dibaca ulang sewaktu-waktu sebagai referensi. Catatan itu sendiri ditulis dalam bahasa Indonesia.

Catatan dikelompokkan ke dalam fase pada sebuah peta belajar (roadmap). Baru dua fase yang sudah ditulis (8 catatan, sekitar 15.000 kata secara keseluruhan). Repositori ini adalah repositori dokumentasi: tidak ada yang perlu dibangun atau dijalankan, dan potongan kode Go adalah contoh di dalam catatan, bukan proyek yang dapat dijalankan.

## Isi

### Fase 0: Fondasi (`Fase 0 - Fondasi/`)

| Catatan | Topik |
|---|---|
| Fase 0.1 - Struktur Data Dasar | Enam struktur data dasar (array, linked list, stack, queue, hashmap, tree): analogi, kelebihan dan kekurangan masing-masing, dan tempatnya dipakai di backend Go |
| Fase 0.2 - Kompleksitas Big-O | Notasi Big-O untuk waktu dan memori: O(1), O(log n), O(n), O(n²), perbandingan visual, dan kegunaan Big-O yang sebenarnya |
| Fase 0.3 - Git dan GitHub Workflow | Branching, pull request, dan merge conflict, termasuk konvensi penamaan branch dan cara menyelesaikan conflict |
| Fase 0.4 - OOP dan SOLID | OOP di Go tanpa class (encapsulation, abstraction, composition, polymorphism) dan lima prinsip SOLID |

### Fase 1: HTTP dan REST API Mastery (`Fase 1 - HTTP & REST API Mastery/`)

| Catatan | Topik |
|---|---|
| Fase 1.1 - HTTP Fundamentals | Method dan idempotency, status code, header, format body, cookie dan session, ditambah bagian bonus singkat tentang GraphQL dan method HTTP QUERY |
| Fase 1.2 - Prinsip Desain REST API | Penamaan resource, versioning, pagination (offset dan cursor), filtering dan sorting, dengan contoh Gin |
| Fase 1.3 - Request Validation dan Error Handling | Tiga level validasi, format respons error standar, penanganan error terpusat dengan middleware, validator kustom dan lintas-field, sanitasi, dan struct bersarang |
| Fase 1.4 - API Documentation OpenAPI Swagger | OpenAPI dibandingkan Swagger, membuat dokumentasi dari komentar di Go dengan `swaggo/swag`, menampilkan Swagger UI di Gin, dan perbandingan dengan framework lain |

## Cara catatan disusun

Setiap catatan memakai tata letak yang sama: deskripsi singkat, tabel ikhtisar, bagian bernomor yang dimulai dengan analogi lalu detail teknis, dan kesimpulan. Contoh kodenya memakai Go, sebagian besar dengan framework Gin.

## Cara memakai

Kloning repositori, lalu buka berkas Markdown di editor apa pun atau di GitHub, sesuai urutan nomor fase (0.1 sampai 1.4).

```bash
git clone https://github.com/dimxdev/Backend-Engineer-Study-Documentation.git
```

## Konteks

Catatan belajar pribadi, dimulai pada September 2026 sebagai bagian dari peta belajar backend engineering.
