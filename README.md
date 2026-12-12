# Remedial Praktikum PAW 2026 — Manajemen Menu & Stok Kafe

Aplikasi full-stack katalog menu & manajemen stok kafe.

| Folder | Isi | Stack |
|---|---|---|
| `remedial-api-kafe/` | Backend REST API + Auth JWT | Express 5, TypeORM 1, PostgreSQL 16, TypeScript 7 |
| `remedial-web-kafe/` | Frontend SPA | SvelteKit 3, Svelte 5 (Runes), Vite 8, adapter-static |

**Nama:** Ayub Annur Iman Almadjid · **NBI:** 1462400012
Program Studi Teknik Informatika, Universitas 17 Agustus 1945 Surabaya

## Menjalankan

1. Buat database: `psql -U postgres -c "CREATE DATABASE kafe_db;"`
2. Backend (Terminal 1):
   ```bash
   cd remedial-api-kafe
   cp .env.example .env   # sesuaikan DB_PASSWORD
   npm install
   npm run dev            # http://localhost:4000
   ```
3. Daftarkan admin pertama:
   ```bash
   curl -X POST http://localhost:4000/api/auth/register -H "Content-Type: application/json" -d '{"email":"admin@kafe.com","password":"rahasia123"}'
   ```
4. Frontend (Terminal 2):
   ```bash
   cd remedial-web-kafe
   cp .env.example .env
   npm install
   npm run dev            # http://localhost:5173
   ```
5. Build SPA: `npm run check && npm run build && npm run preview`

## Endpoint API

| Method | Endpoint | Akses |
|---|---|---|
| GET | `/api/health` | Publik |
| POST | `/api/auth/register` | Publik |
| POST | `/api/auth/login` | Publik |
| GET | `/api/menu` | Publik |
| POST | `/api/menu` | JWT |
| PUT | `/api/menu/:id` | JWT |
| DELETE | `/api/menu/:id` | JWT |
