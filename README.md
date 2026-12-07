# Workspace Technical Test

Orkestrator multi-repo untuk aplikasi fullstack Express + Prisma + Redis dan React + Vite.

## Daftar Sub-Repositori

| Direktori | Repositori Remote | Keterangan |
| :--- | :--- | :--- |
| `express-technical-test` | `git@github.com:rizkikosasih/express-technical-test.git` | Backend API (Express, TypeScript, Prisma MySQL, Stored Procedure, Redis) |
| `react-technical-test` | `git@github.com:rizkikosasih/react-technical-test.git` | Frontend SPA (React 18, Vite, Tailwind CSS, TypeScript) |

## Prasyarat Infrastruktur Bersama

Proyek backend membutuhkan layanan MySQL (Stored Procedure & Prisma enum) dan Redis dari repositori `docker-local-services` melalui jaringan eksternal `services_default`.

```bash
cp .env.example .env
docker compose config
docker compose up -d
```

## Menjalankan Workspace

Clone kedua sub-repositori pada direktori ini lalu buka `workspace-technical-test.code-workspace` di editor:

```bash
git clone git@github.com:rizkikosasih/express-technical-test.git
git clone git@github.com:rizkikosasih/react-technical-test.git
```
