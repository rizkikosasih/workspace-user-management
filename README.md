# Workspace User Management

Orkestrator multi-repo untuk aplikasi fullstack User Management System yang menggabungkan layanan RESTful API Express dan antarmuka web SPA React.

- Repositori Backend API: [rizkikosasih/express-user-management](https://github.com/rizkikosasih/express-user-management)
- Repositori Frontend SPA: [rizkikosasih/react-user-management](https://github.com/rizkikosasih/react-user-management)

## Daftar Sub-Repositori

| Direktori | Repositori Remote & Tautan Publik | Keterangan |
| :--- | :--- | :--- |
| [express-user-management](./express-user-management/README.md) | [GitHub](https://github.com/rizkikosasih/express-user-management) (`git@github.com:rizkikosasih/express-user-management.git`) | Backend RESTful API (Express 4, TypeScript 5.9, Prisma 5, MySQL 8.0, Stored Procedure, Redis 8, OpenAPI 3.0.3) |
| [react-user-management](./react-user-management/README.md) | [GitHub](https://github.com/rizkikosasih/react-user-management) (`git@github.com:rizkikosasih/react-user-management.git`) | Frontend SPA (React 19, Vite 7, Tailwind CSS 4, TypeScript 5.9, TanStack Query 5, Zod 4, Nginx non-root) |

## Prasyarat Infrastruktur dan Variabel Lingkungan

Layanan backend membutuhkan MySQL 8.0 (`local-mysql`, basis data `user_management` dan `user_management_test`) serta Redis 8 (`local-redis`) dari repositori `docker-local-services` pada jaringan eksternal `services_default`.

Salin templat `.env.example` menjadi `.env` di root workspace, lalu isi nilai kredensial lokal (`DATABASE_URL`, `REDIS_URL`, `JWT_SECRET`, `JWT_REFRESH_SECRET`, serta kredensial seeder). Berkas `.env` masuk ke `.gitignore` dan tidak di-commit ke repositori.

```bash
cp .env.example .env
```

Variabel pemetaan layanan pada [docker-compose.yml](./docker-compose.yml) dan [docker-compose.override.yml](./docker-compose.override.yml):

| Variabel | Default | Keterangan |
| :--- | :--- | :--- |
| `BACKEND_PORT` | `4040` | Port host loopback `127.0.0.1` menuju port container backend (`4000`) |
| `FRONTEND_PORT` | `3040` | Port host loopback `127.0.0.1` menuju port container frontend (`3000`) |
| `VITE_API_BASE_URL` | `/api/v1` | Prefiks API yang dikonsumsi frontend SPA melalui proxy same-origin |

## Orkestrasi Docker Compose

Mode pengembangan dengan hot-reload memakai gabungan [docker-compose.yml](./docker-compose.yml) dan [docker-compose.override.yml](./docker-compose.override.yml) (`react-user-management/Dockerfile.dev` dengan `PORT=3000`, `VITE_API_BASE_URL=/api/v1`, serta `VITE_API_PROXY_TARGET=http://backend:4000`):

```bash
docker compose config
docker compose up -d
```

Mode produksi memakai multi-stage build `react-user-management/Dockerfile` (`node:20-alpine3.21` menuju `nginx/nginx-unprivileged:1.30.9-alpine3.24`, user non-root UID `101`, port `3000`, `HEALTHCHECK` `/healthz`, reverse proxy `/api/` ke `http://backend:4000`, dan `proxy_buffering off` pada `/api/v1/users/export`):

```bash
docker compose -f docker-compose.yml config
docker compose -f docker-compose.yml up -d --build
```

Titik akses layanan saat container berjalan pada `127.0.0.1`:

- Frontend SPA: `http://127.0.0.1:3040`
- Backend Swagger UI: `http://127.0.0.1:4040/api/docs`
- Backend OpenAPI JSON: `http://127.0.0.1:4040/api/docs.json`
- Backend Healthcheck: `http://127.0.0.1:4040/api/v1/health`

## Menjalankan Pengembangan Lokal di Host

Clone kedua sub-repositori pada direktori ini lalu buka `workspace-user-management.code-workspace` di editor:

```bash
git clone git@github.com:rizkikosasih/express-user-management.git
git clone git@github.com:rizkikosasih/react-user-management.git
```

Pada mode host tanpa container frontend/backend, jalankan backend (`http://127.0.0.1:4040` atau sesuai konfigurasi port lokal) dan `npm run dev` pada `react-user-management` (Vite dev server di `http://127.0.0.1:3040` dengan proxy `/api` ke `http://127.0.0.1:4040`).

## Hasil Verifikasi dan Audit

- `express-user-management`: `npm audit` dan `npm audit --omit=dev` mencatat `0 vulnerabilities`; `typecheck`, `lint`, `format`, dan `build` lulus; `12` berkas uji (`86` pengujian lulus terhadap `user_management_test`) dengan cakupan V8 Lines `98.58%`, Statements `98.58%`, Functions `97.04%`, dan Branches `90.38%`.
- `react-user-management`: `npm audit` dan `npm audit --omit=dev` mencatat `0 vulnerabilities`; `npm run typecheck`, `npm run lint`, `npm run format`, dan `npm run build` lulus; `npm run test:coverage` mencatat `8` berkas uji (`64` pengujian lulus) dengan cakupan V8 Statements `94.24%`, Branches `84.47%`, Functions `97.61%`, dan Lines `94.18%`.
- Container dan E2E browser: `docker compose -f docker-compose.yml build backend frontend` dan `docker compose -f docker-compose.yml up -d` menghasilkan status `Up (healthy)` untuk `user-management-backend` dan `user-management-frontend` pada `127.0.0.1:4040` serta `127.0.0.1:3040`. Seluruh alur E2E lulus tanpa galat console maupun HTTP 5xx (login, dashboard `5.001` pengguna aktif, validasi kebijakan kompleksitas kata sandi, dialog konfirmasi ganda mutasi, strict conditional rendering per izin, filter status `Aktif` / `Terhapus` / `Semua` serta pemulihan akun, dan pembatasan peran `user` di `/profile`).

## Dokumentasi Terkait

- [PRD.md](./PRD.md): spesifikasi kebutuhan produk dan kriteria penerimaan fullstack.
- [express-user-management/README.md](./express-user-management/README.md): panduan layanan backend API.
- [express-user-management/DEV_LOG.md](./express-user-management/DEV_LOG.md): log harian backend.
- [express-user-management/docs/KNOWN_ISSUES.md](./express-user-management/docs/KNOWN_ISSUES.md): catatan kendala teknis backend.
- [react-user-management/README.md](./react-user-management/README.md): panduan antarmuka frontend SPA.
- [react-user-management/DEV_LOG.md](./react-user-management/DEV_LOG.md): log harian frontend.
- [react-user-management/docs/STATE_MANAGEMENT_MAP.md](./react-user-management/docs/STATE_MANAGEMENT_MAP.md): peta state memori, React Context, dan cache TanStack Query.
- [react-user-management/docs/MODULE_BOUNDARY_MAP.md](./react-user-management/docs/MODULE_BOUNDARY_MAP.md): peta rute SPA, guard FGAC, dan batas modul.
- [react-user-management/docs/KNOWN_ISSUES.md](./react-user-management/docs/KNOWN_ISSUES.md): catatan kendala teknis frontend.
