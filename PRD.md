# Product Requirements Document (PRD): Aplikasi Manajemen Pengguna Fullstack

Dokumen ini menjadi acuan kebutuhan produk untuk sistem fullstack User Management System pada repositori `workspace-user-management`. Spesifikasi ini menetapkan arsitektur RESTful API, otorisasi granular (FGAC), proteksi sesi, orkestrasi multi-layanan Docker Compose, serta standar pengujian produksi.

## 1. Gambaran Umum dan Struktur Multi-Repo

Sistem menyediakan layanan autentikasi berbasis JWT dengan rotasi refresh token di Redis, manajemen pengguna berkapasitas dataset besar (>= 5000 baris), pencatatan jejak audit atomik di MySQL, ekspor CSV streaming, serta antarmuka web responsif untuk pengelolaan akun.

| Repositori | Peran | Direktori |
| :--- | :--- | :--- |
| `workspace-user-management` | Orkestrator Docker Compose, konfigurasi `.env` workspace, dan PRD | `.` |
| `express-user-management` | Backend RESTful API (Express 4, TypeScript 5.6+, Prisma 5, Redis 8, OpenAPI 3.0.3) | `./express-user-management` |
| `react-user-management` | Frontend SPA (React 19, Vite 7, Tailwind CSS 4, TypeScript 5.9, TanStack Query 5, Zod 4) | `./react-user-management` |

## 2. Ketentuan Teknis dan Infrastruktur

- **Backend:** Node.js 20 LTS (`>= 20.19.0`, image `node:20-alpine3.21`, peningkatan dari baseline Node.js 18), Express 4 (`4.22.3`, dependensi `^4.18.2`), TypeScript 5.6+ (`^5.6.0`, terpasang `5.9.2`, `strict: true`, tanpa tipe `any`), Prisma 5 (`5.22.0`), `bcrypt` v6 (`6.0.0`), `zod` v4 (`4.6.7`), dan `tsx` v4 (`4.23.15`, menggantikan `ts-node` serta `ts-node-dev` untuk mode pengembangan dan eksekusi skrip TypeScript).
- **Frontend:** Node.js 20 LTS (`>= 20.19.0`), React 19 (`^19.3.1`), React DOM (`^19.3.1`), TypeScript (`^5.9.3`, `strict: true`, `noImplicitAny: true`), Vite 7 (`^7.3.8`, `@vitejs/plugin-react` `^5.2.0`), `@tailwindcss/vite` dan Tailwind CSS 4 (`^4.3.5`, tanpa `daisyui`, `postcss`, maupun `autoprefixer`), `react-router-dom` (`^7.18.7`), `@tanstack/react-query` (`^5.108.7`), `react-hook-form` (`^7.93.0`), `@hookform/resolvers` (`^5.9.2`), `zod` v4 (`^4.6.7`), `lucide-react` (`^1.89.0`), serta aset font lokal `@fontsource/ibm-plex-sans` (`^5.3.1`) dan `@fontsource/jetbrains-mono` (`^5.3.1`) tanpa CDN eksternal.
- **Basis Data:** MySQL 8.0 (`local-mysql` pada jaringan eksternal `services_default`, skema `user_management` dan `user_management_test`), migrasi Prisma 5, seeder >= 5000 baris dummy memakai `@faker-js/faker` v10 (`10.6.0`), stored procedure `sp_count_active_users_by_role`, dan berkas SQL dump `express-user-management/prisma/dump.sql`.
- **Cache dan Sesi:** Redis 8 (`local-redis` pada jaringan eksternal `services_default`) dengan klien `redis` v4 (`4.7.1`).
- **Dokumentasi API:** Spesifikasi OpenAPI 3.0.3 tersaji di `/api/docs` (Swagger UI) dan `/api/docs.json`.
- **Kualitas Kode dan Audit Dependensi:** ESLint v10 (`10.16.0` / `^10.16.0`) Flat Config (`eslint.config.mjs` bersama `@eslint/js`, `typescript-eslint`, `eslint-config-prettier`, dan `globals`; ditambah `eslint-plugin-react-hooks` serta `eslint-plugin-react-refresh` pada frontend), Prettier v3 (`3.6.2` di backend dan `^3.10.2` di frontend, dengan `*.md` di `.prettierignore`), Vitest v4 (`4.1.12`) + `@vitest/coverage-v8` (`4.1.12`) + Supertest (`7.3.2`) pada backend serta `@testing-library/react` (`^16.3.3`) + `jsdom` (`^27.4.0`) pada frontend, serta audit dependensi `npm audit` dan `npm audit --omit=dev` dengan `0 vulnerabilities` di kedua repositori.
- **Port dan Kredensial Workspace:**
  - Seluruh kredensial dan variabel lingkungan dibaca dari berkas `.env` workspace (`env_file`), tanpa nilai rahasia literal di `docker-compose.yml` maupun `.env.example`.
  - Port host default terikat pada loopback `127.0.0.1` dengan pemetaan non-bentrok: `BACKEND_PORT=4040` (mengarah ke port container `4000`) dan `FRONTEND_PORT=3040` (mengarah ke port container `3000`).
  - Image produksi backend menggunakan multi-stage build `node:20-alpine3.21` dengan user non-root (`node`), paket `openssl` untuk query engine Prisma, exec-form `CMD`, dan `HEALTHCHECK` menuju `/api/v1/health`.
  - Image produksi frontend menggunakan multi-stage build `node:20-alpine3.21` menuju `nginx/nginx-unprivileged:1.30.9-alpine3.24` (user non-root UID `101`, listen port `3000`, `HEALTHCHECK` menuju `/healthz`), menyalurkan reverse proxy `/api/` ke `http://backend:4000` dengan `proxy_buffering off` pada `/api/v1/users/export`, serta fallback SPA. Mode pengembangan Compose (`docker-compose.override.yml`) memakai `Dockerfile.dev` (`PORT=3000`, `VITE_API_BASE_URL=/api/v1`, `VITE_API_PROXY_TARGET=http://backend:4000`).

## 3. Spesifikasi Fungsional Backend API

### 3.1 Standar REST dan Versi URI

- Seluruh jalur endpoint bisnis memakai prefiks versi mayor `/api/v1/*`.
- Semantik metode dan kode status HTTP diterapkan secara ketat:
  - `GET`: baca idempoten (`200 OK`).
  - `POST`: pembuatan resource atau aksi sesi (`201 Created` disertai header `Location` pada pembuatan pengguna; `200 OK` pada `/auth/login` dan `/auth/refresh`; `204 No Content` pada `/auth/logout`).
  - `PUT`: penggantian utuh resource (`200 OK` pada profil pengguna; `204 No Content` pada penggantian kata sandi).
  - `PATCH`: mutasi parsial resource (`200 OK` pada profil pengguna).
  - `DELETE`: penghapusan lunak (`204 No Content`).
- Seluruh nilai waktu pada payload JSON memakai format ISO 8601 UTC (`YYYY-MM-DDTHH:mm:ss.sssZ`).
- Amplop galat baku di seluruh endpoint:
  - Validasi input gagal (`400 Bad Request`): `{ "message": "Invalid Input", "validations": { "<field>": "<alasan>" } }`.
  - Permintaan rusak atau sintaks JSON tidak sah (`400 Bad Request`): `{ "message": "Bad Request" }`.
  - Kredensial login salah (`401 Unauthorized`): `{ "message": "username atau password salah" }`.
  - Token tidak sah, kedaluwarsa, atau reuse terdeteksi (`401 Unauthorized`): `{ "message": "Unauthorized" }`.
  - Hak akses atau kepemilikan tidak terpenuhi (`403 Forbidden`): `{ "message": "Forbidden" }`.
  - Resource tidak ditemukan (`404 Not Found`): `{ "message": "User tidak ditemukan" }`.
  - Duplikasi `username` (`409 Conflict`): `{ "message": "Username sudah digunakan" }`.
  - Batas laju terlampaui (`429 Too Many Requests`): `{ "message": "Terlalu banyak permintaan, coba lagi nanti" }`.
  - Galat server internal (`500 Internal Server Error`): `{ "message": "Internal Server Error" }` tanpa stack trace atau detail SQL.

### 3.2 Autentikasi dan Manajemen Sesi

1. **Login (`POST /api/v1/auth/login`)**
   - Body: `username` (wajib, 4 sampai 100 karakter), `password` (wajib, 8 sampai 100 karakter).
   - Menolak pengguna tidak ditemukan, pengguna yang sudah dihapus (`deleted_at IS NOT NULL`), maupun kata sandi tidak cocok dengan respons seragam `401` `{ "message": "username atau password salah" }`.
   - Respons `200 OK`: `{ "data": { "token": "<jwt-access-token>", "user": { ...tanpa password_hash }, "expiredAt": "<ISO-8601-UTC>" } }`.
   - Masa berlaku access token adalah 60 menit dan ditandatangani dengan `JWT_SECRET`.
   - Refresh token (masa berlaku 7 hari, memuat `jti` acak kriptografis dan `familyId`, ditandatangani dengan `JWT_REFRESH_SECRET` terpisah) disimpan di Redis dengan TTL 7 hari dan dikirim hanya melalui header `Set-Cookie` (`refresh_token`, `HttpOnly`, `SameSite=Lax`, `Secure` di produksi, `Path=/api/v1/auth`), tidak diekspos di body JSON.

2. **Refresh Token (`POST /api/v1/auth/refresh`)**
   - Membaca refresh token dari cookie `refresh_token`, dengan fallback `body.refreshToken` untuk klien non-browser atau pengujian API.
   - Setiap penggunaan yang sah merotasi token secara atomik di Redis (mencabut `jti` lama, menyimpan `jti` baru dengan TTL 7 hari pada `familyId` yang sama), memverifikasi akun masih aktif di MySQL, mengembalikan `200 OK` `{ "data": { "token", "user", "expiredAt" } }`, dan memperbarui cookie `refresh_token`.
   - **Reuse Detection:** Apabila token yang sudah dicabut/dirotasi dikirim ulang pada `familyId` yang masih aktif, seluruh sesi dalam keluarga tersebut dicabut dari Redis dan permintaan ditolak dengan `401 Unauthorized`.

3. **Logout (`POST /api/v1/auth/logout`)**
   - Membaca refresh token dari cookie `refresh_token` atau fallback `body.refreshToken`.
   - Menghapus kunci sesi terkait dari Redis secara idempoten, membersihkan cookie `refresh_token`, dan mengembalikan `204 No Content`.

### 3.3 Otorisasi RBAC dan Policy-Based FGAC

Sistem menerapkan dua peran (`admin` dan `user`) dengan kebijakan Fine-Grained Access Control (FGAC) di lapisan aplikasi tanpa menambah tabel basis data di luar spesifikasi skema.

| Permission | `admin` | `user` | Keterangan |
| :--- | :---: | :---: | :--- |
| `users:list` | Ya | Tidak | Mengakses daftar pengguna terpaginasi |
| `users:summary` | Ya | Tidak | Mengakses ringkasan jumlah pengguna aktif per peran |
| `users:export` | Ya | Tidak | Mengekspor daftar pengguna ke CSV |
| `users:read:any` | Ya | Tidak | Melihat detail profil pengguna mana pun |
| `users:read:own` | Ya | Ya | Melihat detail profil sendiri (`params.id === actor.id`) |
| `users:create` | Ya | Tidak | Membuat pengguna baru |
| `users:edit:any` | Ya | Tidak | Mengubah profil pengguna mana pun |
| `users:edit:own` | Ya | Ya | Mengubah profil sendiri (`params.id === actor.id`) |
| `users:edit:role` | Ya | Tidak | Mengubah kolom `role` pengguna (mencegah eskalasi peran) |
| `users:password:any` | Ya | Tidak | Mengubah kata sandi pengguna mana pun |
| `users:password:own` | Ya | Ya | Mengubah kata sandi sendiri (`params.id === actor.id`) |
| `users:delete:any` | Ya | Tidak | Menghapus lunak pengguna lain (dilarang menghapus akun sendiri) |
| `users:restore:any` | Ya | Tidak | Memulihkan pengguna berstatus terhapus lunak (`deleted_at = null`) |

### 3.4 Manajemen Pengguna (`/api/v1/users`)

Seluruh endpoint pada bagian ini wajib melewati autentikasi JWT dan pemeriksaan FGAC.

1. **Daftar Pengguna (`GET /api/v1/users`)**
   - Permission: `users:list`.
   - Query: `page` (integer >= 1, default `1`), `limit` (integer 1..100, default `10`), `q` (pencarian parsial pada `username` dan `name`, max 100 karakter), `role` (`admin` atau `user`), `status` (`active`, `deleted`, atau `all`; default `active`), `createdFrom` dan `createdTo` (ISO 8601 date, `createdFrom <= createdTo`), `sortBy` (allowlist: `id`, `username`, `name`, `role`, `created_at`, `updated_at`; default `created_at`), `sortDir` (`asc` atau `desc`, default `desc`).
   - Respons `200 OK`: `{ "data": [ ... ], "meta": { "totalData", "totalPage", "currentPage", "perPage" } }`.
   - Menyaring `deleted_at IS NULL` untuk `active`, `deleted_at IS NOT NULL` untuk `deleted`, atau semua baris untuk `all` tanpa pernah menyertakan `password_hash`.
   - Cache Redis TTL 60 detik dengan kunci berbasis counter versi `users:list:version` dan hash query yang menyertakan parameter `status` sehingga mutasi pengguna menginvalidasi seluruh cache daftar secara O(1) tanpa `KEYS *`.

2. **Ringkasan Pengguna Aktif per Peran (`GET /api/v1/users/summary`)**
   - Permission: `users:summary`.
   - Mengeksekusi stored procedure MySQL `sp_count_active_users_by_role()` dan mengembalikan `200 OK` `{ "data": [{ "role": "admin", "total": <number> }, { "role": "user", "total": <number> }] }`.

3. **Ekspor CSV Streaming (`GET /api/v1/users/export`)**
   - Permission: `users:export`.
   - Menerapkan filter (`q`, `role`, `status`, `createdFrom`, `createdTo`) dan pengurutan (`sortBy`, `sortDir`) yang sama dengan daftar pengguna.
   - Mengalirkan data per potongan 500 baris ke respons `text/csv; charset=utf-8` dengan header `Content-Disposition: attachment; filename="users-export.csv"` agar dataset >= 5000 baris tetap hemat memori.
   - Menerapkan sanitasi CSV Formula Injection pada nilai sel yang diawali `=`, `+`, `-`, `@`, `\t`, atau `\r`, dan tidak menyertakan `password_hash`.

4. **Detail Pengguna (`GET /api/v1/users/:id`)**
   - Permission: `users:read:any` atau `users:read:own`.
   - Mengembalikan `200 OK` `{ "data": { ... } }` untuk akun aktif, atau `404 Not Found` bila tidak ada/terhapus.
   - Cache Redis TTL 60 detik (`users:detail:<id>`), diinvalidasi saat data pengguna diubah atau dihapus.

5. **Pembuatan Pengguna (`POST /api/v1/users`)**
   - Permission: `users:create`.
   - Body: `name` (wajib, 4..100), `username` (wajib, 4..100), `password` (wajib, 8..100, memenuhi kebijakan kompleksitas minimal 1 huruf besar, 1 huruf kecil, 1 angka, dan 1 simbol), `confirm_password` (wajib, cocok dengan `password`), `role` (wajib, `admin | user`).
   - Kata sandi di-hash dengan bcrypt, konflik `username` ditolak `409 Conflict`, data disimpan bersama entri `audit_logs` (`action: CREATE`, tanpa `password_hash`) dalam satu transaksi MySQL, lalu cache diinvalidasi.
   - Respons `201 Created` disertai header `Location: /api/v1/users/<id>` dan `{ "data": { ... } }`.

6. **Penggantian Profil Pengguna (`PUT /api/v1/users/:id`)**
   - Permission: `users:edit:any` atau `users:edit:own`, disertai guard field-level `users:edit:role`.
   - Body (penggantian utuh): `name` (wajib, 4..100), `username` (wajib, 4..100), `role` (wajib, `admin | user`). Apabila aktor tanpa `users:edit:role` mengirim nilai `role` yang berbeda dari peran saat ini, permintaan ditolak `403 Forbidden`.
   - Konflik `username` ditolak `409 Conflict`. Perubahan dan `audit_logs` (`action: UPDATE`, memuat `before` dan `after` tanpa `password_hash`) disimpan dalam satu transaksi, lalu cache diinvalidasi. Respons `200 OK` `{ "data": { ... } }`.

7. **Mutasi Parsial Profil Pengguna (`PATCH /api/v1/users/:id`)**
   - Permission: `users:edit:any` atau `users:edit:own`, disertai guard field-level `users:edit:role`.
   - Body: minimal satu field opsional dari `name` (4..100), `username` (4..100), `role` (`admin | user`). Pengiriman field `role` oleh aktor tanpa `users:edit:role` ditolak `403 Forbidden`.
   - Konflik `username`, transaksi `audit_logs` (`action: UPDATE`), invalidasi cache, dan respons `200 OK` mengikuti ketentuan yang sama dengan `PUT`.

8. **Pengubahan Kata Sandi (`PUT /api/v1/users/:id/password`)**
   - Permission: `users:password:any` atau `users:password:own`.
   - Body: `password` (wajib, 8..100, memenuhi kebijakan kompleksitas minimal 1 huruf besar, 1 huruf kecil, 1 angka, dan 1 simbol), `confirm_password` (wajib, cocok dengan `password`).
   - Kata sandi baru di-hash dengan bcrypt, dicatat ke `audit_logs` (`action: UPDATE_PASSWORD`, `before: null`, `after: { "passwordChanged": true }` tanpa menyimpan plaintext maupun hash kata sandi) dalam satu transaksi, cache diinvalidasi, dan mengembalikan `204 No Content`.

9. **Penghapusan Lunak Pengguna (`DELETE /api/v1/users/:id`)**
   - Permission: `users:delete:any`.
   - Menolak penghapusan diri sendiri (`actor.id === targetId`) dengan `403 Forbidden`.
   - Body: `confirm_password` (wajib, 8..100), diverifikasi terhadap `password_hash` milik admin yang sedang login. Ketidakcocokan ditolak dengan `400 Bad Request` `{ "message": "Invalid Input", "validations": { "confirm_password": "..." } }`.
   - Mengisi kolom `deleted_at`, mencatat `audit_logs` (`action: DELETE`, memuat `before` dan `after`) dalam satu transaksi, menginvalidasi cache, dan mengembalikan `204 No Content`.

10. **Pemulihan Pengguna Terhapus Lunak (`POST /api/v1/users/:id/restore`)**
    - Permission: `users:restore:any`.
    - Memulihkan pengguna dengan `deleted_at !== null` (`deleted_at = null`, `updated_by = actor.id`), mengembalikan `409 Conflict` jika status sudah aktif atau `404 Not Found` bila ID tidak ada.
    - Mencatat `audit_logs` (`action: RESTORE`, memuat `before` dan `after` tanpa `password_hash`) dalam transaksi MySQL yang sama, menginvalidasi cache, dan mengembalikan `200 OK` `{ "data": PublicUser }`.

### 3.5 Endpoint Operasional dan Dokumentasi

- `GET /api/v1/health`: Memeriksa konektivitas MySQL dan Redis, mengembalikan `200 OK` saat kedua layanan siap atau `503 Service Unavailable` saat salah satu terganggu.
- `GET /api/docs`: Menyajikan Swagger UI interaktif.
- `GET /api/docs.json`: Menyajikan dokumen OpenAPI 3.0.3 berformat JSON.

## 4. Kebutuhan Non-Fungsional dan Proteksi

- **Validasi Lingkungan Fail-Fast:** Aplikasi memvalidasi `DATABASE_URL`, `REDIS_URL`, `JWT_SECRET` (minimal 32 karakter), `JWT_REFRESH_SECRET` (minimal 32 karakter dan wajib berbeda dari `JWT_SECRET`), `CORS_ORIGIN`, dan konfigurasi rate limit menggunakan Zod v4 sebelum menerima trafik.
- **Pembatasan Laju (Rate Limiting):** Maksimal 100 permintaan per 10 menit per alamat IP menggunakan `express-rate-limit`.
- **Proteksi Transport:** Header HTTP melalui `helmet`, batas ukuran payload JSON `100kb`, dan CORS allowlist ketat berbasis `CORS_ORIGIN` dengan `credentials: true`.
- **Logging Terstruktur:** Winston berformat JSON yang menempelkan `requestId` (dari header `X-Request-Id` atau UUID baru) pada setiap permintaan, tanpa mencatat header `Authorization`, cookie, maupun nilai kata sandi.
- **Audit Trail Atomik:** Seluruh operasi `CREATE`, `UPDATE`, `UPDATE_PASSWORD`, `DELETE`, dan `RESTORE` pada pengguna dicatat ke tabel `audit_logs` di dalam transaksi basis data yang sama dengan mutasi utama.

## 5. Spesifikasi Basis Data (MySQL 8.0)

### 5.1 Tabel `users`

| Kolom | Tipe Fisik | Keterangan |
| :--- | :--- | :--- |
| `id` | `INT AUTO_INCREMENT PK` | Identitas pengguna |
| `username` | `VARCHAR(100) UNIQUE NOT NULL` | Unik termasuk terhadap baris terhapus demi keutuhan jejak audit |
| `name` | `VARCHAR(100) NOT NULL` | Nama lengkap pengguna |
| `password_hash` | `VARCHAR(120) NOT NULL` | Hash bcrypt kata sandi |
| `role` | `ENUM('admin', 'user') NOT NULL` | Peran pengguna |
| `created_by` | `INT NULL` | ID aktor pembuat |
| `updated_by` | `INT NULL` | ID aktor pengubah terakhir |
| `created_at` | `DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)` | Waktu pembuatan |
| `updated_at` | `DATETIME(3) NOT NULL` | Waktu pembaruan terakhir |
| `deleted_at` | `DATETIME(3) NULL` | Penanda soft delete |

Indeks B-Tree: `idx_users_deleted_role_created(deleted_at, role, created_at)`, `idx_users_deleted_created(deleted_at, created_at)`, dan `idx_users_deleted_name(deleted_at, name)`.

### 5.2 Tabel `audit_logs`

| Kolom | Tipe Fisik | Keterangan |
| :--- | :--- | :--- |
| `id` | `INT AUTO_INCREMENT PK` | Identitas entri audit |
| `actor_id` | `INT NOT NULL FK -> users(id)` | ID aktor pelaksana |
| `entity` | `VARCHAR(30) NOT NULL` | Nama entitas (misal `users`) |
| `entity_id` | `INT NOT NULL` | ID entitas terdampak |
| `action` | `VARCHAR(30) NOT NULL` | `CREATE`, `UPDATE`, `UPDATE_PASSWORD`, `DELETE`, atau `RESTORE` |
| `before` | `JSON NULL` | Snapshot data publik sebelum mutasi |
| `after` | `JSON NULL` | Snapshot data publik sesudah mutasi |
| `created_at` | `DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)` | Waktu pencatatan |

Indeks B-Tree: `idx_audit_logs_actor_id(actor_id)`, `idx_audit_logs_entity(entity, entity_id)`, dan `idx_audit_logs_created_at(created_at)`.

### 5.3 Migrasi, Seeder, Stored Procedure, dan SQL Dump

- Migrasi Prisma tersimpan di `express-user-management/prisma/migrations/`.
- Seeder idempoten (`express-user-management/prisma/seed.ts`) dijalankan via `tsx` v4 (`4.23.15`) untuk membentuk akun admin dan minimal 5000 akun dummy menggunakan `@faker-js/faker` v10 (`10.6.0`) dengan hashing `bcrypt` v6 (`6.0.0`) dilakukan sekali di luar loop dan kredensial dibaca dari variabel lingkungan `.env`.
- Stored procedure `sp_count_active_users_by_role` menghitung pengguna aktif (`deleted_at IS NULL`) yang dikelompokkan per `role` dengan urutan deterministik `ORDER BY role ASC`.
- Berkas SQL dump (`express-user-management/prisma/dump.sql`) memuat struktur tabel, indeks, relasi, dan routine `sp_count_active_users_by_role` tanpa kredensial maupun `DEFINER` yang mengikat host.

## 6. Spesifikasi Pengujian dan Cakupan Kode

- Framework pengujian menggunakan Vitest v4 (`4.1.12`), `@vitest/coverage-v8` (`4.1.12`), dan Supertest (`7.3.2`) dengan pemisahan inisialisasi `src/app.ts` dari `src/server.ts`.
- **Unit Test (`tests/unit/`):** Memverifikasi validasi env fail-fast, matriks FGAC, utilitas JWT (pemisahan secret dan `jti`), skema validasi Zod, sanitasi CSV, middleware autentikasi/FGAC/error, serta logika `AuthService` dan `UserService` menggunakan mock.
- **Integration Test (`tests/integration/`):** Berjalan langsung terhadap basis data terisolasi `user_management_test` di `local-mysql` dan Redis DB index `1` di `local-redis` untuk memverifikasi autentikasi, rotasi & reuse detection refresh token, FGAC penuh, CRUD, cache TTL 60 detik & invalidasi otomatis, stored procedure `sp_count_active_users_by_role`, streaming CSV untuk dataset >= 5000 baris, spesifikasi OpenAPI `/api/docs.json`, dan rate limiter (`429`).
- **Target Cakupan:** Minimal 80% untuk seluruh metrik (`Lines`, `Functions`, `Branches`, dan `Statements`).

## 7. Spesifikasi Frontend (`react-user-management`)

Bagian ini mendefinisikan kebutuhan antarmuka pengguna pada sub-repositori `./react-user-management` yang mengonsumsi Backend API lewat `VITE_API_BASE_URL=/api/v1` secara same-origin melalui proxy Vite saat pengembangan (target `http://127.0.0.1:4040` di host atau `http://backend:4000` di Compose override) maupun reverse proxy Nginx `/api/` menuju `http://backend:4000` pada produksi Compose:

- **Halaman Login dan Pemulihan Sesi:** Autentikasi menggunakan `POST /api/v1/auth/login` dengan `credentials: 'include'` untuk menerima cookie `HttpOnly` `refresh_token`, menyimpan access token dan `expiredAt` murni di memori klien (tanpa `localStorage` atau `sessionStorage`), memulihkan sesi saat reload halaman via single-flight refresh mutex (`refreshAccessTokenMutex`), dan menjadwalkan refresh proaktif 2 menit sebelum access token kedaluwarsa (60 menit).
- **Dashboard Pengguna (Admin):** Menampilkan daftar pengguna dari `GET /api/v1/users` dengan navigasi paginasi, pencarian `q` (debounced 400 ms), filter `role`, filter `status` (`Aktif` / `Terhapus` / `Semua`), filter rentang tanggal (`createdFrom`/`createdTo` dengan validasi penahan permintaan), kolom `Status` beserta informasi waktu terhapus, sorting kolom sesuai allowlist (`aria-sort`), ringkasan pengguna aktif per peran dari `GET /api/v1/users/summary`, aksi `Pulihkan` berkonfirmasi ganda untuk akun terhapus lunak (`POST /api/v1/users/:id/restore`), dan tombol Ekspor CSV yang mengunduh blob dari `GET /api/v1/users/export` (`proxy_buffering off` di Nginx).
- **Detail dan Pembaruan Profil:** Menampilkan detail pengguna (`GET /api/v1/users/:id` pada rute `/users/:id` dan `/profile`), formulir pembaruan profil (`PUT`/`PATCH /api/v1/users/:id`), dan formulir ubah kata sandi (`PUT /api/v1/users/:id/password`) dengan daftar periksa kompleksitas kata sandi waktu nyata (`PasswordPolicyChecklist`) serta dialog konfirmasi sebelum eksekusi mutasi. Untuk peran `user`, akses rute `/users` diarahkan ke `/profile`, sementara elemen dan kontrol di luar hak akses (`role`, daftar pengguna, aksi admin) tidak dimuat ke DOM.
- **Manajemen Akun, Dialog Konfirmasi, dan Kebijakan Kata Sandi (Admin):** Slide-over drawer pembuatan pengguna (`POST /api/v1/users`) dengan validasi kompleksitas kata sandi + dialog konfirmasi, dialog konfirmasi sebelum mutasi profil maupun kata sandi, serta modal hapus lunak (`DELETE /api/v1/users/:id`) yang mewajibkan input `confirm_password` milik admin aktif dengan penegakan strict conditional rendering (elemen tak berizin atau baris `actor.id` / terhapus lunak tidak dirender ke DOM).
- **Desain Responsif dan Aksesibilitas:** Tata letak sidebar desktop dan drawer seluler (`aria-expanded`, tutup via `Escape`), tabel desktop dan daftar kartu seluler, skip-to-content link, tipografi lokal IBM Plex Sans dan JetBrains Mono tanpa CDN eksternal, serta dukungan `prefers-reduced-motion`.

## 8. Kriteria Penerimaan (Acceptance Criteria)

1. Seluruh endpoint mematuhi prefiks `/api/v1/*`, metode HTTP yang tepat, kode status REST akurat, kebijakan kompleksitas kata sandi pada pembuatan akun dan pengubahan kata sandi, serta kebijakan RBAC/FGAC (termasuk kepemilikan resource, pencegahan eskalasi peran, larangan self-delete admin, dan izin pemulihan `users:restore:any`).
2. Redis aktif melayani cache TTL 60 detik untuk daftar dan detail pengguna serta melakukan invalidasi O(1) pada setiap mutasi (termasuk isolasi kunci cache per `status`).
3. Refresh token dikirim via cookie `HttpOnly` (dengan fallback body pada `/refresh` dan `/logout`), ber-TTL 7 hari di Redis, dirotasi pada setiap penggunaan, dan mencabut seluruh keluarga sesi saat reuse token lama terdeteksi.
4. Ekspor CSV mengalirkan dataset besar (>= 5000 baris) sesuai filter (termasuk `status`) dan urutan aktif tanpa menyertakan `password_hash` serta terlindung dari CSV Formula Injection.
5. Tabel `audit_logs` mencatat seluruh operasi `CREATE`, `UPDATE`, `UPDATE_PASSWORD`, `DELETE`, dan `RESTORE` secara atomik tanpa menyimpan plaintext maupun hash kata sandi.
6. Stored procedure `sp_count_active_users_by_role` terpasang, terekspos melalui `GET /api/v1/users/summary`, dan tercermin dalam berkas `express-user-management/prisma/dump.sql`.
7. Seluruh rangkaian unit test dan integration test pada `express-user-management` maupun `react-user-management` lulus dengan cakupan kode >= 80%, bebas galat `tsc --noEmit`, ESLint v10 Flat Config, dan Prettier v3, serta mencatat `0 vulnerabilities` pada `npm audit` dan `npm audit --omit=dev`.
8. Konfigurasi `docker-compose.yml` dan `docker-compose.override.yml` valid (`docker compose config`), image produksi dan pengembangan `backend` (`user-management-backend`) serta `frontend` (`user-management-frontend`, Nginx non-root UID `101` dengan reverse proxy `/api/` dan penyajian `public/og-image.svg`) berhasil dibangun dan berstatus sehat (`Up (healthy)`), memakai port non-bentrok (`BACKEND_PORT=4040`, `FRONTEND_PORT=3040`) dan kredensial dari `.env` workspace, serta seluruh repositori dilengkapi `README.md` dan dokumentasi teknis terkait.
