# Fase 0.1 — Struktur Data Dasar 🐹

## Deskripsi Singkat
Struktur data adalah cara sistematis buat nyimpen dan mengatur data di dalam program, supaya data itu bisa diakses, ditambah, diubah, atau dihapus secara **efisien**. Ada 6 struktur data primitif/atomik yang jadi fondasi dari hampir semua struktur data lain — struktur data yang "lebih canggih" (Graph, Trie, LRU Cache, B-Tree, dst) itu sebenarnya adalah **kombinasi atau variasi** dari 6 dasar ini. Memahami 6 dasar ini dengan bener bikin struktur data lanjutan jadi jauh lebih gampang dipahami, karena kamu udah kenal "bahan bakunya".

## Overview
| Struktur Data | Analoginya | Kelebihan Utama | Kelemahan Utama |
|---|---|---|---|
| Array | Deretan kotak kos bernomor urut | Akses langsung ke index manapun (O(1)) | Insert/delete di tengah mahal (O(n)) |
| Linked List | Treasure hunt — tiap titik cuma tau petunjuk ke titik berikutnya | Insert/delete di tengah murah (O(1) kalau posisi udah dipegang) | Akses ke posisi tertentu harus jalan dari awal (O(n)) |
| Stack (LIFO) | Tumpukan piring — terakhir masuk, pertama keluar | Sangat pas buat kasus "undo" atau pelacakan proses berlapis | Gak cocok kalau butuh akses data di tengah tumpukan |
| Queue (FIFO) | Antrian kasir — pertama masuk, pertama keluar | Pas buat kasus antrian tugas/proses yang harus urut | Gak cocok kalau ada prioritas berbeda antar item |
| Hashmap | Kamus fisik — kasih kata kunci, langsung dapet artinya | Akses/insert/delete rata-rata O(1), sangat cepat | Data gak terurut sama sekali |
| Tree | Silsilah keluarga / struktur folder | Basis pencarian cepat berbasis hierarki (O(log n)) | Lebih kompleks diimplementasi dibanding struktur linear |

**Kaitan penting dengan pemrograman backend Go:** semua 6 struktur data ini kepake di REST API/backend Go, tapi porsinya beda-beda. Array/Slice dan Hashmap (`map`) itu yang paling sering kamu tulis langsung tiap hari — dari query result database, request body, sampai response JSON. Stack dan Queue lebih sering kepake **secara otomatis di balik layar** (call stack tiap function manggil function lain, Go channel yang literally implementasi queue). Tree paling jarang kamu implementasi manual, tapi konsepnya jadi basis kenapa index database bisa secepat itu (B-Tree).

---

## 1. Array

### Analogi
Bayangin sebuah **kompleks perumahan/kos-kosan** yang nomor kamarnya urut dari 0, 1, 2, 3, dan seterusnya. Karena nomornya urut dan diketahui, kamu bisa **langsung** menuju ke kamar nomor berapapun tanpa harus lewat kamar-kamar sebelumnya — ini yang bikin akses array itu **O(1)**, alias super cepat, gak peduli array-nya punya 10 elemen atau 10 juta elemen.

### Kelemahan
Masalahnya muncul kalau kamu mau **nyisipin** kamar baru di tengah-tengah kompleks (misal antara kamar nomor 3 dan 4). Karena penomoran harus tetap urut, **semua kamar setelah posisi itu harus digeser** — kamar 4 jadi kamar 5, kamar 5 jadi kamar 6, dan seterusnya. Ini yang bikin insert/delete di tengah array itu **O(n)** — makin banyak elemen, makin lama waktu yang dibutuhin buat geser semuanya.

### Kepake di mana di backend Go
- Query result dari database (`[]Order`, `[]User`, dst — daftar hasil query itu bentuknya slice/array)
- Request body yang berisi list (misal checkout dengan banyak item sekaligus)
- Response JSON yang isinya daftar data
- **Ini yang paling sering kamu tulis dan pakai sehari-hari**, hampir gak terhindarkan di backend development.

---

## 2. Linked List

### Analogi
Bayangin kamu lagi ikut **treasure hunt** (permainan cari harta karun). Kamu ada di titik A, dapet kertas petunjuk yang bilang "lanjut ke titik B". Sampai di titik B, dapet petunjuk lagi "lanjut ke titik C". Kamu **gak bisa langsung loncat** ke titik C tanpa lewat A dan B dulu — ini beda banget sama array yang bisa langsung akses index manapun tanpa lewat yang lain.

### Anatomi
Setiap "titik" dalam linked list disebut **node**, dan tiap node punya 2 bagian:
1. **Value** — data yang disimpan di node itu
2. **Next** — pointer/petunjuk ke node berikutnya (atau `nil`/`null` kalau itu node terakhir)

```go
type Node struct {
    Value int
    Next  *Node
}
```

`head` adalah "titik awal" yang nunjuk ke node pertama dalam list. Dari `head`, kamu bisa jalan node demi node lewat `next` sampai ketemu node yang `next`-nya `nil` — itu tandanya udah sampai di ujung list.

### Kenapa insert/delete di tengah murah
Kalau kamu mau nyisipin node baru (misal antara node "10" dan node "20"), kamu **tidak perlu** menggeser data apapun. Yang perlu kamu lakukan cuma:
1. Bikin node baru
2. Ubah `next` dari node "10" supaya nunjuk ke node baru
3. Ubah `next` dari node baru supaya nunjuk ke node "20"

Ini semua cuma "mengubah arah panah", bukan menggeser data fisik — makanya insert di posisi yang udah kamu pegang itu **O(1)**.

### Kenapa akses ke posisi tertentu itu mahal
Kalau kamu mau ambil elemen di posisi ke-5 misalnya, kamu **harus** mulai dari `head`, lompat ke `next`, lompat lagi, sampai 5 kali lompatan. Gak ada cara buat "langsung loncat" ke posisi ke-5 seperti di array. Ini yang bikin akses random di linked list itu **O(n)**.

### Varian
- **Singly Linked List** — tiap node cuma tau `next` (satu arah)
- **Doubly Linked List** — tiap node tau `next` DAN `prev` (dua arah), bisa jalan maju-mundur

### Kepake di mana di backend Go
Paling jarang diimplementasi manual di web backend dibanding struktur data lain — biasanya kepake internal di library tertentu, misalnya implementasi **LRU Cache** (Least Recently Used cache, yang butuh cepat mindahin/menghapus elemen tanpa peduli posisi index-nya), atau paket `container/list` bawaan Go standard library.

---

## 3. Stack (LIFO — Last In, First Out)

### Analogi
Bayangin **tumpukan piring** di rak dapur. Kamu naruh piring satu-satu ke atas tumpukan. Kalau mau ambil piring buat dipakai, kamu **harus** ambil dari yang paling atas — piring yang **terakhir** kamu taruh, itu yang **pertama** diambil. Kamu gak bisa asal narik piring dari tengah tumpukan tanpa merusak susunan di atasnya.

### Operasi Utama
- **`Push`** — menaruh elemen baru di posisi paling atas
- **`Pop`** — mengambil (dan menghapus) elemen paling atas
- **`Peek`** (kadang disebut `Top`) — mengintip elemen paling atas tanpa menghapusnya

### Implementasi di Go
```go
type Stack struct {
    items []int
}

func (s *Stack) Push(val int) {
    s.items = append(s.items, val)
}

func (s *Stack) Pop() (int, bool) {
    if len(s.items) == 0 {
        return 0, false
    }
    last := len(s.items) - 1
    val := s.items[last]
    s.items = s.items[:last] // buang elemen paling atas
    return val, true
}
```

### Ilustrasi urutan
Kalau kamu `Push(10)`, `Push(20)`, `Push(30)` secara berurutan, maka urutan dari atas ke bawah tumpukan adalah: **30** (paling atas, terakhir masuk), 20, **10** (paling bawah, pertama masuk). Kalau kamu panggil `Pop()`, yang keluar duluan adalah **30**, bukan 10 — karena LIFO, bukan FIFO.

### Kepake di mana di backend Go
- **Call stack** — ini yang paling penting untuk dipahami. Setiap kali sebuah function memanggil function lain, itu **secara literal** adalah operasi push ke stack. Ketika function itu selesai (return), itu adalah operasi pop. Kalau ada recursion yang gak punya titik berhenti (base case), stack akan terus menumpuk sampai penuh — inilah yang menyebabkan error **stack overflow**.
- **Undo/Redo** — aplikasi editor teks menyimpan setiap aksi ke dalam stack; `Ctrl+Z` artinya "pop aksi terakhir dan batalkan".
- **Error wrapping di Go** — fungsi seperti `errors.Wrap()` (atau `fmt.Errorf` dengan `%w`) itu prinsipnya mirip stack: error yang paling "dalam" (root cause) itu yang terbentuk paling awal, tapi saat kamu meng-unwrap, kamu melihat error paling luar dulu.

---

## 4. Queue (FIFO — First In, First Out)

### Analogi
Bayangin **antrian di kasir minimarket**. Orang yang **datang duluan**, dilayani **duluan** juga. Ini kebalikan total dari Stack — kalau Stack itu "tumpukan piring", Queue itu "barisan orang ngantri".

### Operasi Utama
- **`Enqueue`** — memasukkan elemen baru dari posisi **belakang** antrian
- **`Dequeue`** — mengeluarkan elemen dari posisi **paling depan** antrian

### Implementasi di Go
```go
type Queue struct {
    items []int
}

func (q *Queue) Enqueue(val int) {
    q.items = append(q.items, val) // masuk dari belakang
}

func (q *Queue) Dequeue() (int, bool) {
    if len(q.items) == 0 {
        return 0, false
    }
    val := q.items[0]        // ambil dari depan
    q.items = q.items[1:]    // geser semua ke depan
    return val, true
}
```

### Ilustrasi urutan
Kalau kamu `Enqueue(10)`, `Enqueue(20)`, `Enqueue(30)` secara berurutan, urutan dari depan ke belakang adalah: **10** (paling depan, pertama masuk), 20, **30** (paling belakang, baru masuk). Kalau kamu panggil `Dequeue()`, yang keluar duluan adalah **10**, bukan 30.

### Kepake di mana di backend Go — ini penting banget!
1. **Go channel** — ini yang paling relevan buat kamu. Tipe `chan int` di Go itu **secara literal** adalah implementasi Queue. Data yang dikirim duluan (`ch <- 10`) akan diterima duluan juga (`<-ch`). Ini yang jadi fondasi konsep goroutine & concurrency yang sudah kamu pelajari.
2. **Worker pool pattern** — job/task masuk ke antrian, lalu worker mengambil dari depan satu-satu untuk diproses. Pattern umum buat handle banyak request secara paralel tanpa membuat server kewalahan.
3. **Message queue** (RabbitMQ, Kafka) — akan dibahas lebih dalam di Fase 7 roadmap. Prinsipnya sama persis dengan Queue di atas, cuma di-scale menjadi sistem terpisah yang bisa menampung jutaan pesan antar service.
4. **Algoritma BFS (Breadth-First Search)** — algoritma untuk "menjelajah" graph/tree secara level-per-level, menggunakan queue untuk menentukan urutan node mana yang diperiksa duluan.

---

## 5. Hashmap (Key-Value Store)

### Analogi
Bayangin **kamus fisik**. Kamu tidak membaca dari halaman pertama untuk mencari kata "apel" — kamu langsung "loncat" ke bagian yang relevan berdasarkan huruf awalnya. Hashmap bekerja mirip seperti ini, tetapi jauh lebih ekstrem: hashmap bisa langsung "menemukan" data hanya dengan satu langkah, tidak peduli berapa banyak data yang tersimpan di dalamnya.

### Cara Kerja (versi sederhana)
1. Kamu memberikan sebuah `key` (misalnya string `"nama"`)
2. Key tersebut diproses melalui sebuah **hash function** — fungsi matematis yang mengubah key menjadi sebuah angka/alamat tertentu
3. Value-nya (misalnya `"Dimas"`) langsung disimpan di alamat tersebut (biasa disebut **bucket**)
4. Saat kamu ingin mengambil kembali, key yang sama akan diproses oleh hash function yang sama, menghasilkan alamat yang sama pula — sehingga langsung ditemukan tanpa perlu mencari satu per satu

Karena mekanisme ini, rata-rata operasi pada hashmap (insert, cari, hapus) memiliki kompleksitas **O(1)** — inilah contoh nyata dari garis paling datar pada grafik perbandingan Big-O.

### Implementasi di Go
```go
data := make(map[string]string)
data["nama"] = "Dimas"
data["role"] = "backend developer"

fmt.Println(data["nama"]) // langsung ditemukan "Dimas", tanpa perlu loop
```

### Catatan Penting: Hashmap Tidak Terurut
Salah satu batasan besar hashmap adalah **data di dalamnya tidak memiliki urutan yang pasti**. Jika kamu membutuhkan data yang tersusun urut (misalnya berdasarkan tanggal atau nama secara alfabetis), hashmap **bukan** pilihan struktur data yang tepat — kamu perlu struktur lain (misalnya array yang di-sort, atau tree).

### Kepake di mana di backend Go
1. **JSON object dalam response API** — ketika kamu menggunakan `map[string]interface{}` untuk parsing atau membangun JSON, itu adalah hashmap.
2. **Cache in-memory** — menyimpan hasil query yang sering diakses agar tidak perlu terus-menerus meng-hit database.
3. **Grouping/counting data** — misalnya "hitung berapa jumlah order per kategori", biasanya menggunakan pola `map[string]int`.
4. **Config/environment variable lookup** — fungsi seperti `os.Getenv()` secara internal juga menggunakan konsep hashmap.
5. **Database indexing** — beberapa jenis index database (khususnya **hash index**) menggunakan prinsip yang persis sama dengan ini.

---

## 6. Tree

### Analogi
Bayangin **silsilah keluarga** atau **struktur folder** pada komputer. Ada satu "akar" (root) di paling atas, yang kemudian bercabang menjadi "anak-anak" (children), dan anak-anak tersebut bisa memiliki anaknya sendiri lagi, dan seterusnya — membentuk struktur hierarkis, berbeda dari struktur linear seperti array, linked list, stack, atau queue.

### Istilah Penting
- **Root** — node paling atas, titik awal dari keseluruhan tree
- **Parent/Child** — hubungan node "atas" dan "bawah" yang saling terhubung langsung
- **Leaf** — node paling bawah yang sudah tidak memiliki anak lagi
- **Height/Depth** — ukuran seberapa "dalam" struktur tree tersebut

### Varian Paling Umum: Binary Tree
Pada Binary Tree, setiap node memiliki **maksimal 2 anak** — biasa disebut anak kiri (left) dan anak kanan (right).

### Kenapa Tree Sangat Penting untuk Backend — Ini yang Paling Krusial
Index pada database (PostgreSQL, MySQL) secara internal dibangun menggunakan struktur data yang mirip tree, dinamakan **B-Tree**. Mari bandingkan skenarionya:

- **Tanpa index** — database harus memeriksa setiap baris data satu per satu dari awal hingga akhir (mirip cara kerja linked list) — kompleksitasnya **O(n)**.
- **Dengan index (berbasis B-Tree)** — database bisa "meloncat" langsung ke cabang yang relevan, membuang setengah kemungkinan pada setiap langkah, mirip cara kamu mencari kata dalam kamus fisik — kompleksitasnya menjadi **O(log n)**.

Perbedaan ini sangat signifikan pada data berskala besar — bisa berarti perbedaan antara query yang berjalan dalam hitungan detik versus milidetik.

### Kepake di mana lagi
- **Nested JSON/struct** — response API yang memiliki data bersarang (nested), bentuknya adalah tree.
- **File system** — struktur folder di dalam folder adalah tree.
- **Routing tree** — beberapa HTTP router (termasuk yang digunakan oleh Go Fiber) secara internal menggunakan struktur **trie** (varian dari tree) untuk melakukan pencocokan URL path dengan sangat cepat.

---

## Kesimpulan
Keenam struktur data dasar ini — Array, Linked List, Stack, Queue, Hashmap, dan Tree — adalah fondasi dari hampir seluruh struktur data yang lebih kompleks. Dalam praktik backend Go sehari-hari, **Array/Slice dan Hashmap** adalah yang paling sering ditulis secara eksplisit (query result, request/response JSON). **Stack dan Queue** lebih sering bekerja secara implisit di balik layar (call stack, Go channel). **Linked List dan Tree** paling jarang diimplementasikan secara manual, namun pemahaman konsepnya sangat krusial — Linked List membantu memahami trade-off insert vs akses, sementara Tree menjadi kunci untuk memahami **mengapa** database index bisa membuat query jauh lebih cepat, sebuah topik yang akan dibahas lebih mendalam pada Fase 2 (Database Mastery).
