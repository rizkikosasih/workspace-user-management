# Workspace User Management

![Pratinjau aplikasi manajemen pengguna](./docs/og-image.png)

Workspace ini menjalankan API manajemen pengguna dan antarmuka web melalui Docker Compose. Kedua aplikasi berada di repositori terpisah.

| Aplikasi | Teknologi |
| :--- | :--- |
| [Backend API](https://github.com/rizkikosasih/express-user-management) | Express 5, TypeScript 6.0, Prisma 7 dengan adapter MariaDB, MySQL 8.0, Redis 8, OpenAPI 3.0.3 |
| [Frontend SPA](https://github.com/rizkikosasih/react-user-management) | React 19, Vite 8, Tailwind CSS 4, TypeScript 6.0, TanStack Query 5, Zod 4, Nginx non-root di produksi |

## Pemasangan dari Nol

1. Clone workspace dan kedua sub-repo sebelum menjalankan Compose workspace. Direktori backend dan frontend dipakai sebagai konteks build.

   ```bash
   git clone https://github.com/rizkikosasih/workspace-user-management.git
   cd workspace-user-management
   git clone https://github.com/rizkikosasih/express-user-management.git
   git clone https://github.com/rizkikosasih/react-user-management.git
   ```

2. Siapkan Docker dengan Docker Compose, serta Node.js 24 LTS (minimal `24.15.0`) dan npm di host. Compose workspace terhubung ke MySQL 8.0 (`local-mysql`) dan Redis 8 (`local-redis`) di jaringan eksternal `services_default`. Lewati perintah berikut jika keduanya sudah berjalan.

   ```bash
   docker network create services_default
   export MYSQL_ROOT_PASSWORD="$(openssl rand -hex 16)"
   export MYSQL_PASSWORD="$(openssl rand -hex 16)"
   docker run -d --name local-mysql --network services_default \
     -p 127.0.0.1:24306:3306 -v user-management-mysql:/var/lib/mysql \
     -e MYSQL_ROOT_PASSWORD -e MYSQL_PASSWORD \
     -e MYSQL_USER=app -e MYSQL_DATABASE=user_management \
     mysql:8.0 --log-bin-trust-function-creators=ON
   docker run -d --name local-redis --network services_default \
     -p 127.0.0.1:24379:6379 redis:8.10-alpine
   printenv MYSQL_PASSWORD
   ```

   Pada contoh ini pengguna MySQL adalah `app`, dan kata sandinya dicetak oleh perintah terakhir. Dari host, MySQL tersedia di port `24306` dan Redis di port `24379`. Tunggu sampai MySQL menerima koneksi sebelum menjalankan migrasi. Tes integrasi backend juga memerlukan basis data `user_management_test`:

   ```bash
   docker exec -e MYSQL_PWD="$MYSQL_ROOT_PASSWORD" local-mysql mysql -uroot -e "CREATE DATABASE user_management_test; GRANT ALL ON user_management_test.* TO 'app'@'%';"
   ```

3. Dari root workspace, salin kedua templat. Isi kredensial basis data, kunci JWT, dan kredensial seeder sesuai lingkungan. Jangan commit berkas `.env`.

   ```bash
   cp .env.example .env
   cp express-user-management/.env.example express-user-management/.env
   ```

   - `.env` di root dipakai oleh Compose. Gunakan `local-mysql:3306` pada `DATABASE_URL` dan `local-redis:6379` pada `REDIS_URL`.
   - `express-user-management/.env` dipakai oleh perintah backend dari host. Gunakan `127.0.0.1` dan port MySQL yang dipublikasikan pada `DATABASE_URL`, sesuai [templat backend](./express-user-management/.env.example). Isi kredensial seeder di berkas ini karena seeder dijalankan dari host. Untuk menjalankan backend di host, arahkan juga `REDIS_URL` ke Redis yang dipublikasikan di `127.0.0.1`.

4. Instal dependensi backend, hasilkan Prisma Client, terapkan migrasi yang tersimpan, pasang stored procedure, lalu jalankan seeder. Setelah itu kembali ke root workspace.

   ```bash
   cd express-user-management
   npm ci
   npm run prisma:generate
   npm run prisma:migrate:deploy
   npm run db:procedure
   npm run seed
   cd ..
   ```

5. Jalankan salah satu mode Compose di bawah.

## Mode Docker Compose

Mode pengembangan menggabungkan [docker-compose.yml](./docker-compose.yml) dengan [docker-compose.override.yml](./docker-compose.override.yml). Backend memakai `NODE_ENV=development`, port container `4000`, dan `TRUST_PROXY_HOPS=0`. Vite meneruskan permintaan `/api` ke `http://backend:4000`.

```bash
docker compose config
docker compose up -d --build
```

Mode produksi hanya memakai `docker-compose.yml`. Backend memakai `NODE_ENV=production`, port container `4000`, dan `TRUST_PROXY_HOPS=1`. Kedua build memakai `node:24-alpine3.24`. Frontend disajikan oleh `nginx/nginx-unprivileged:1.30.9-alpine3.24` (UID `101`). Nginx meneruskan `/api/` ke backend dan mematikan buffering pada ekspor CSV. Cookie refresh memakai atribut `Secure`; gunakan mode pengembangan untuk menguji sesi lewat HTTP jika browser tidak menerima cookie tersebut.

```bash
docker compose -f docker-compose.yml config
docker compose -f docker-compose.yml up -d --build
```

`NODE_ENV` dan `PORT` ditetapkan oleh Compose. Nilai keduanya di `.env` tidak berpengaruh dan tidak lagi dicantumkan di `.env.example` workspace.

| Variabel workspace | Bawaan | Keterangan |
| :--- | :--- | :--- |
| `BACKEND_PORT` | `4040` | Port host `127.0.0.1` menuju port backend `4000` |
| `FRONTEND_PORT` | `3040` | Port host `127.0.0.1` menuju port frontend `3000` |
| `VITE_API_BASE_URL` | `/api/v1` | Prefiks API frontend dalam mode pengembangan; build produksi memakai `/api/v1` |

**Jangan membuka port backend ke jaringan luar.** Dalam mode produksi, permintaan langsung ke `127.0.0.1:4040` tidak melewati Nginx. Backend tetap mempercayai satu hop, sehingga pemanggil lokal dapat menentukan IP yang dibaca backend lewat `X-Forwarded-For`.

Dengan port bawaan, frontend tersedia di `http://127.0.0.1:3040`. Backend menyediakan Swagger UI di `http://127.0.0.1:4040/api/docs`, OpenAPI JSON di `http://127.0.0.1:4040/api/docs.json`, dan pemeriksaan kesehatan di `http://127.0.0.1:4040/api/v1/health`.

## Pengembangan di Host

Jika tidak memakai container aplikasi, jalankan `npm run dev` di backend dengan `PORT=4040` pada `express-user-management/.env`. Di terminal lain, jalankan `npm ci` dan `npm run dev` dari direktori frontend. Vite mendengarkan di `http://127.0.0.1:3040` dan meneruskan `/api` ke `http://127.0.0.1:4040`. Jangan jalankan proses host dan container aplikasi pada port yang sama.

## Hasil Verifikasi dan Audit

- CI workspace memeriksa konfigurasi Compose produksi dan pengembangan melalui pemeriksaan `verifikasi`.
- CI backend dan frontend menjalankan lint, pemeriksaan format dan tipe, tes dengan cakupan, build aplikasi, audit dependensi produksi, dan build image. Temuan audit produksi tingkat tinggi atau lebih berat menggagalkan pemeriksaan.
- Audit mingguan mencakup dependensi produksi dan pengembangan. Hasilnya dilaporkan terpisah dan tidak menahan penggabungan PR. Aturan proyek mewajibkan pemeriksaan `verifikasi` lulus sebelum PR digabung ke `main` di ketiga repo.

## Dokumentasi Terkait

- [Panduan backend](./express-user-management/README.md)
- [Panduan frontend](./react-user-management/README.md)
- [Kontrak autentikasi](./express-user-management/docs/api/contracts/auth.md)
- [Kontrak manajemen pengguna](./express-user-management/docs/api/contracts/users.md)
