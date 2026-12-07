Technical Test – Fullstack Developer

Ketentuan Umum - Backend: Node.js 18 + Express.js + TypeScript - Frontend: ReactJs / NextJs - Database: MySQL (ORM: Sequelize atau Prisma) - Cache/Session: Redis - Dokumentasi: Swagger/OpenAPI - Version Control: Git (Bitbucket/GitHub repo wajib) - Code Quality: ESLint + Prettier

1. Autentikasi & Otorisasi
   Login
   Endpoint: POST /api/auth/login
   Body Params: - username: required, min:4, max:100 - password: required, min:8, max:100
   Response 200:
   { "data": { "token": "{jwt access token}", "user": "{data lengkap user tanpa password}",
   "expiredAt": "{kapan token expired}" } }
   Response 401:
   { "message": "username atau password salah" }
   Token expired: 60 menit
   Refresh Token
   Endpoint: POST /api/auth/refresh - Refresh token disimpan di Redis dengan TTL 7 hari - Refresh token di-rotate setiap kali digunakan
   Logout
   Endpoint: POST /api/auth/logout - Menghapus refresh token dari Redis
   RBAC (Role-based Access Control) - Role: admin dan user - admin: bisa CRUD semua user - user: hanya bisa melihat & update profil sendiri
2. User Management
   Semua endpoint harus memverifikasi JWT & role
   GET List Users
   Endpoint: GET /api/users - Pagination (page, limit) - Metadata response (totalData, totalPage, currentPage, perPage) - Filter (q, role, createdFrom, createdTo) - Sorting (sortBy, sortDir) - Data dummy ≥ 5000 (faker) - Cache Redis TTL 60 detik
   GET Detail User
   Endpoint: GET /api/users/:id - Cache Redis TTL 60 detik
   CREATE User
   Endpoint: POST /api/users
   Body Params: - name: required, min:4, max:100 - username: required, min:4, max:100 - password: required, min:8, max:100 - confirm_password: required, match with password - role: required, enum: admin|user
   Password wajib bcrypt hash
   Audit log untuk setiap CREATE
   UPDATE User
   Endpoint: PUT /api/users/:id - Body Params: name, username, role
   UPDATE Password
   Endpoint: PUT /api/users/:id/password - Body Params: password, confirm_password
   DELETE User
   Endpoint: DELETE /api/users/:id - Wajib kirim confirm_password milik admin - Soft delete (deleted_at)
   Export CSV
   Endpoint: GET /api/users/export - Menghasilkan file CSV sesuai filter & sort
3. Keamanan - Validasi input: Joi/Zod/Express Validator - Rate limiting: max 100 requests/10 menit per IP - Audit log: semua CREATE/UPDATE/DELETE masuk ke tabel audit_logs - Logging: Winston/Pino + requestId - Error handling standar:
   { "message": "Invalid Input", "validations": { "field": "alasan" } }
   { "message": "Bad Request" }
4. Database - MySQL tables: - users (id, username, name, password_hash, role, created_by, updated_by, created_at,
   updated_at, deleted_at) - audit_logs (id, actor_id, entity, entity_id, action, before, after, created_at) - Migration & seeder wajib - 1 stored procedure (contoh: jumlah user aktif per role) - Sertakan SQL dump
5. Testing - Unit test (service/helper) - Integration test (auth, user CRUD) - Coverage minimal 80%
6. Frontend (Next.js / ReactJs) - Login Page (HttpOnly cookie atau localStorage, refresh otomatis) - Dashboard (list user, pagination, filter, search, sort) - Detail User + form update - Create/Update/Delete User - Export CSV button - Responsive design

Acceptance Criteria

1. Endpoint sesuai RBAC
2. Redis aktif untuk cache list & detail user
3. Refresh token aman & di-rotate
4. Export CSV berfungsi untuk data besar
5. Audit log mencatat semua perubahan data
6. Coverage ≥ 80%
7. Project jalan dengan docker-compose up -d
8. Repo dengan README jelas

Struktur folder

project-root/
│
├─ backend/
│ ├─ src/
│ │ ├─ controllers/
│ │ │ ├─ auth.controller.ts
│ │ │ └─ user.controller.ts
│ │ ├─ services/
│ │ │ ├─ audit.service.ts
│ │ │ ├─ auth.service.ts
│ │ │ └─ user.service.ts
│ │ ├─ repositories/
│ │ │ ├─ audit.repository.ts
│ │ │ ├─ auth.repository.ts
│ │ │ └─ user.repository.ts
│ │ ├─ middlewares/
│ │ │ ├─ auth.middleware.ts
│ │ │ ├─ validation.middleware.ts
│ │ │ ├─ error.middleware.ts
│ │ │ └─ rbac.middleware.ts
│ │ ├─ utils/
│ │ │ ├─ jwt.ts
│ │ │ ├─ logger.ts
│ │ │ ├─ hash.ts
│ │ │ └─ redis.ts
│ │ ├─ types/
│ │ │ └─ index.d.ts
│ │ ├─ prisma/
│ │ │ └─ client.ts
│ │ ├─ routes/
│ │ │ ├─ auth.route.ts
│ │ │ └─ user.route.ts
│ │ └─ app.ts
│ ├─ prisma/
│ │ ├─ stored_procedure.sql
│ │ ├─ schema.prisma
│ │ └─ seed.ts
│ ├─ tsconfig.json
│ ├─ package.json
│ ├─ .eslintrc.js
│ ├─ .prettierrc
│ └─ Dockerfile
│
├─ frontend/
│ ├─ src/
│ │ ├─ pages/
│ │ ├─ components/
│ │ ├─ services/
│ │ ├─ types/
│ │ └─ app.ts
│ ├─ package.json
│ ├─ tsconfig.json
│ └─ Dockerfile
│
├─ docker-compose.yml
├─ docker-compose.override.yml
└─ README.md

mulai dari mana dulu
repository sudah dibuat
harapan struktur folder akhir seperti itu
bisa digunakan dengan docker-compose up -d dengan lengkap sesuai dengan ketentuan dan kriteria
