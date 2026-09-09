# Fase 0.3 — Git & GitHub Workflow 🐹

## Deskripsi Singkat
Git adalah sebuah **version control system** (sistem pengendali versi) yang digunakan untuk melacak setiap perubahan yang terjadi pada kode program dari waktu ke waktu, sementara GitHub adalah platform hosting berbasis Git yang memungkinkan kolaborasi antar developer. Sub-fase ini tidak dibahas secara mendalam pada sesi belajar karena kamu sudah cukup terbiasa menggunakannya (terlihat dari 18+ repository aktif pada profil GitHub kamu, serta pengalaman bekerja dalam tim di beberapa project freelance). File ini disusun sebagai rangkuman referensi lengkap yang dapat digunakan sewaktu-waktu untuk menyegarkan kembali konsep-konsep dasar dan lanjutan dari Git & GitHub workflow.

## Overview
| Topik | Keterangan Singkat |
|---|---|
| Branching | Metode untuk bekerja secara paralel tanpa mengganggu kode utama |
| Pull Request (PR) | Mekanisme peninjauan (review) sebelum kode digabungkan ke branch utama |
| Merge Conflict | Situasi ketika dua perubahan bertabrakan pada baris kode yang sama |

---

## 1. Branching

### Konsep Dasar
Branch (cabang) adalah sebuah "salinan kerja" terpisah dari kode utama (umumnya bernama `main` atau `master`), yang memungkinkan seorang developer untuk mengembangkan fitur baru atau memperbaiki bug **tanpa langsung memengaruhi** kode yang sudah stabil dan digunakan secara nyata.

### Perintah Dasar
```bash
git checkout -b feature/nama-fitur   # membuat sekaligus berpindah ke branch baru
git add .
git commit -m "pesan commit yang jelas dan deskriptif"
git push origin feature/nama-fitur
```

### Konvensi Penamaan Branch yang Umum di Industri
- `feature/nama-fitur` — digunakan untuk pengembangan fitur baru
- `fix/nama-bug` atau `bugfix/nama-bug` — digunakan untuk perbaikan bug
- `hotfix/nama-masalah` — digunakan untuk perbaikan mendesak pada environment production
- `refactor/nama-bagian` — digunakan untuk restrukturisasi kode tanpa mengubah fungsionalitas yang ada
- `chore/nama-tugas` — digunakan untuk pekerjaan pemeliharaan yang tidak berkaitan langsung dengan fitur (misalnya update dependency)

### Manfaat Utama
Dengan menggunakan branch, beberapa developer dapat bekerja secara bersamaan pada fitur-fitur yang berbeda tanpa saling mengganggu satu sama lain. Kode utama (`main`) tetap terjaga stabilitasnya, karena hanya kode yang sudah melalui proses review yang diperbolehkan masuk ke dalamnya.

---

## 2. Pull Request (PR)

### Konsep Dasar
Pull Request adalah sebuah "permintaan" untuk menggabungkan (merge) perubahan dari suatu branch ke branch utama, sekaligus menjadi tempat dilakukannya **code review** — proses di mana developer lain (atau bahkan diri sendiri di kemudian hari) dapat melihat perubahan yang dilakukan, memberikan komentar atau masukan, sebelum perubahan tersebut resmi digabungkan ke dalam kode utama.

### Kenapa PR Sangat Penting dalam Kerja Tim
PR berfungsi sebagai "gerbang kualitas" (quality gate) yang mencegah kode yang belum melalui proses review langsung masuk ke branch yang digunakan bersama oleh seluruh tim. Dalam praktik industri, proses PR biasanya dipasangkan dengan sistem **CI/CD** (Continuous Integration/Continuous Deployment, yang akan dibahas lebih dalam pada Fase 8 roadmap) yang secara otomatis menjalankan serangkaian test begitu sebuah PR dibuka — dan PR tersebut baru diperbolehkan untuk digabungkan (merge) apabila seluruh test tersebut berhasil (passed).

### Elemen-Elemen PR yang Baik
- **Judul dan deskripsi yang jelas** — menjelaskan secara ringkas apa yang diubah dan mengapa perubahan tersebut dilakukan
- **Referensi ke issue/ticket terkait** (apabila ada) — memudahkan pelacakan konteks perubahan
- **Perubahan yang fokus dan terbatas** — sebaiknya hindari menggabungkan banyak fitur yang tidak saling berhubungan ke dalam satu PR, karena hal ini menyulitkan proses review
- **Screenshot atau demo** (untuk perubahan UI) — membantu reviewer memahami dampak visual dari perubahan yang dilakukan

### Alur Umum PR dalam Tim
1. Developer membuat branch baru dari `main`
2. Developer melakukan perubahan dan melakukan commit
3. Developer membuka Pull Request, menjelaskan perubahan yang dilakukan
4. Reviewer (developer lain dalam tim) memeriksa perubahan tersebut, memberikan komentar apabila diperlukan
5. Setelah disetujui (approved) dan seluruh test otomatis berhasil, PR digabungkan (merge) ke branch `main`
6. Branch yang sudah tidak diperlukan dapat dihapus

---

## 3. Merge Conflict

### Kapan Terjadi
Merge conflict terjadi ketika dua branch yang berbeda memiliki perubahan pada **baris kode yang sama persis** dalam file yang sama, sehingga Git tidak dapat menentukan secara otomatis versi mana yang seharusnya dipertahankan.

### Contoh Tampilan Conflict
```
<<<<<<< HEAD
kode versi branch yang sedang kamu gunakan saat ini
=======
kode versi dari branch yang ingin digabungkan
>>>>>>> feature/nama-fitur
```

Penjelasan marker:
- `<<<<<<< HEAD` menandai awal dari versi kode pada branch yang sedang aktif
- `=======` menjadi pemisah antara dua versi yang saling bertabrakan
- `>>>>>>> feature/nama-fitur` menandai akhir dari versi kode pada branch yang ingin digabungkan

### Langkah-Langkah Menyelesaikan Conflict
1. Buka file yang mengalami conflict, cari marker `<<<<<<<`, `=======`, dan `>>>>>>>`
2. Tentukan versi kode mana yang seharusnya dipertahankan (bisa salah satu, bisa juga gabungan dari keduanya)
3. Hapus seluruh marker tersebut setelah keputusan diambil
4. Jalankan `git add` pada file yang telah diperbaiki
5. Jalankan `git commit` untuk menyelesaikan proses merge

### Strategi untuk Mengurangi Risiko Merge Conflict
- Secara rutin melakukan `git pull` atau `git rebase` dari branch utama, sehingga branch yang sedang dikerjakan tidak tertinggal terlalu jauh dari kode terbaru
- Melakukan komunikasi yang baik dalam tim, agar tidak ada dua orang yang mengerjakan bagian file yang sama secara bersamaan tanpa koordinasi
- Membagi perubahan menjadi commit-commit yang lebih kecil dan sering, dibandingkan satu commit besar yang menggabungkan banyak perubahan sekaligus

---

## Kesimpulan
Branching, Pull Request, dan Merge Conflict merupakan tiga pilar utama dalam workflow kolaborasi menggunakan Git. Branching memungkinkan pekerjaan dilakukan secara paralel tanpa saling mengganggu, Pull Request menjaga kualitas kode melalui proses review sebelum digabungkan ke kode utama, sedangkan kemampuan menyelesaikan merge conflict diperlukan untuk menggabungkan perubahan-perubahan yang saling bertabrakan secara aman. Mengingat kamu sudah cukup terbiasa menerapkan hal ini pada berbagai project (termasuk pengalaman kerja freelance dalam tim), bagian ini lebih berfungsi sebagai "formalisasi" dari kebiasaan yang sudah dijalankan, bukan sebagai konsep yang benar-benar baru.
