# 🐢 Roadmap Backend Engineer — Dimas Brotowali

> "I may be slow, but I never stop crawling forward"

**Catatan:** Roadmap ini fokus ke *kompetensi backend engineer secara umum*. Detail bahasa Go (syntax, package, goroutine, dsb) sengaja **tidak** dimasukkan karena sudah kamu pelajari di sesi lain. Anggap Go sebagai "alat" yang kamu asah sendiri, roadmap ini adalah "peta"-nya.

Kalau semua fase ini selesai + ada portofolio yang solid, secara kompetensi kamu sudah setara junior/mid backend engineer yang siap kerja (remote maupun onsite).

---

## Fase 0 — Fondasi (kamu sudah lumayan kuat di sini ✅)
Ini cek ulang aja, bukan hal baru buatmu:
- [ ] Algoritma & struktur data dasar (array, linked list, stack, queue, hashmap, tree dasar)
- [ ] Kompleksitas Big-O (biar ngerti kenapa query N+1 itu dosa besar)
- [ ] Git & GitHub workflow (branching, PR, merge conflict) — kamu sudah biasa pakai ini
- [ ] Paham konsep OOP & prinsip dasar SOLID

---

## Fase 1 — HTTP & REST API Mastery
Inti dari kerjaan backend sehari-hari.
- [ ] Cara kerja HTTP: method, status code, header, cookie, session
- [ ] Prinsip desain REST API yang benar (resource naming, versioning, pagination, filtering, sorting)
- [ ] Request validation & error handling yang konsisten (standard error response format)
- [ ] API Documentation pakai OpenAPI/Swagger
- [ ] Rate limiting & idempotency dasar
- [ ] **Latihan:** refactor Order Tracker kamu supaya endpoint-nya rapi sesuai standar REST + kasih dokumentasi Swagger

---

## Fase 2 — Database Mastery (ini yang sering jadi pembeda junior vs mid)
- [ ] SQL tingkat lanjut: JOIN kompleks, subquery, window function, CTE
- [ ] Normalisasi database (1NF–3NF) dan kapan boleh denormalisasi
- [ ] Indexing — cara kerja index, kapan bikin lambat kapan bikin cepat
- [ ] Transaction & ACID (kamu wajib paham ini kalau mau pegang sistem uang/order)
- [ ] N+1 query problem dan cara menghindarinya
- [ ] Migration tools (kamu sudah pakai GORM, lanjut latihan migration manual juga)
- [ ] Database design dari requirement mentah ke ER diagram
- [ ] **Latihan:** ambil salah satu project lama (ReuseMart/Order Tracker), coba redesign skema DB-nya biar lebih optimal + kasih index yang tepat

---

## Fase 3 — Authentication & Authorization
- [ ] Session-based auth vs Token-based auth (JWT)
- [ ] Refresh token flow yang aman
- [ ] OAuth2 dasar (login via Google/GitHub)
- [ ] Role-Based Access Control (RBAC) — kamu udah pernah bikin multi-role di ReuseMart, tinggal diperdalam konsepnya
- [ ] Password hashing best practice (bcrypt/argon2) — kamu udah pakai bcrypt, pahami *kenapa* bukan cuma pakai

---

## Fase 4 — Testing (ini sering diskip pemula, jangan!)
- [ ] Unit testing (test function/logic secara terisolasi)
- [ ] Integration testing (test endpoint API + database beneran)
- [ ] Mocking dependency (database, external API)
- [ ] Table-driven test (pattern umum di Go, tapi konsepnya universal)
- [ ] Target: minimal 1 project kamu punya test coverage yang jelas

---

## Fase 5 — Software Architecture
- [ ] Layered architecture (handler → service → repository)
- [ ] Clean Architecture / Hexagonal Architecture dasar
- [ ] Dependency Injection (kenapa penting buat testability)
- [ ] Domain-Driven Design (DDD) — cukup level pengantar, gak perlu expert
- [ ] **Latihan:** restructure Order Tracker dari struktur MVC sederhana ke layered architecture yang proper

---

## Fase 6 — Caching & Performance
- [ ] Redis dasar: caching strategy (cache-aside, write-through)
- [ ] Kapan harus cache, kapan jangan
- [ ] Session store pakai Redis
- [ ] Basic query optimization & profiling

---

## Fase 7 — Asynchronous & Message Queue
- [ ] Konsep message queue (kenapa butuh, kapan butuh)
- [ ] Coba salah satu: RabbitMQ atau Kafka (basic producer-consumer)
- [ ] Background job / worker pattern
- [ ] Event-driven architecture dasar

---

## Fase 8 — Containerization & Deployment
- [ ] Docker: Dockerfile, docker-compose, multi-stage build
- [ ] Environment variable & config management yang aman (jangan hardcode secret!)
- [ ] CI/CD dasar (GitHub Actions: auto test → auto build → auto deploy)
- [ ] Deploy ke VPS atau cloud (Railway, Render, atau VPS + Nginx sebagai reverse proxy)
- [ ] **Latihan:** dockerize Order Tracker + bikin pipeline CI/CD sederhana

---

## Fase 9 — Security Fundamentals
- [ ] OWASP Top 10 (SQL Injection, XSS, CSRF, dll — minimal paham konsep & mitigasinya)
- [ ] Input sanitization & validation di setiap layer
- [ ] Secrets management (jangan commit `.env` ke Git — pengalaman umum semua dev pernah salah di sini 😅)
- [ ] HTTPS & CORS handling yang benar

---

## Fase 10 — System Design (buat interview & scaling mindset)
- [ ] Monolith vs Microservices — trade-off-nya apa
- [ ] Load balancing dasar
- [ ] Horizontal vs vertical scaling
- [ ] Database replication & sharding (level konsep dulu, gak perlu implementasi rumit)
- [ ] Latihan soal system design level junior/mid (contoh: "desain sistem URL shortener", "desain sistem order tracking")

---

## Fase 11 — Observability
- [ ] Structured logging (bukan cuma `fmt.Println` semua tempat)
- [ ] Basic monitoring (health check endpoint, metrics dasar)
- [ ] Error tracking (misal Sentry)

---

## Fase 12 — Portfolio & Job Readiness
Ini fase "pembuktian" — teori doang gak cukup buat lamar kerja.
- [ ] Minimal **2 project backend Go** yang serius: pakai proper architecture, auth, testing, docker, dan deploy live (bukan cuma di localhost)
- [ ] README project yang niat (bukan cuma "ini project X", tapi ada arsitektur, cara run, API doc)
- [ ] GitHub profile rapi & aktif (kamu sudah lumayan bagus soal ini)
- [ ] CV & LinkedIn yang highlight backend skill + project real (YBF Restaurant, Build A New You bisa jadi bukti pengalaman nyata)
- [ ] Latihan soal interview: DSA ringan (LeetCode Easy-Medium) + system design + behavioral questions
- [ ] Kontribusi open source (opsional tapi jadi nilai plus besar)

---

## 🎯 Definisi "Siap Kerja Backend"
Kamu bisa bilang siap kalau:
1. Bisa bikin REST API dari nol dengan arsitektur rapi, auth, dan testing
2. Paham database sampai level optimasi, bukan cuma CRUD
3. Bisa deploy aplikasi sendiri (Docker + CI/CD) tanpa bantuan orang lain
4. Punya minimal 2 project backend serius yang bisa didemoin ke interviewer
5. Bisa jawab pertanyaan system design level junior dengan percaya diri

---

## Estimasi Waktu
Realistis untuk kamu yang kuliah + freelance sambil jalan: **6–9 bulan** kalau konsisten (bukan ngebut). Sesuai motto kamu — pelan tapi jangan berhenti. 🐢

Saran urutan prioritas kalau waktu terbatas: **Fase 1 → 2 → 3 → 5 → 4 → 8**, baru lanjut ke sisanya. Itu kombinasi yang paling langsung berdampak ke "kelayakan kerja".
