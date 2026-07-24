# Puri Cinere — Monitoring Kunjungan Dokter

Dashboard internal untuk **Klinik Geriatri & Home Service Puri Cinere** (Cinere, Depok) untuk memonitor kunjungan dokter/fisioterapis ke rumah pasien: jadwal, status kunjungan (terjadwal/berlangsung/selesai), data pasien, aktivitas dokter, laporan, dan integrasi notifikasi WhatsApp.

## Stack

| Layer    | Teknologi |
|----------|-----------|
| Frontend | Flutter Web, di-hosting di Cloudflare Pages |
| Backend  | Cloudflare Worker (TypeScript + [Hono](https://hono.dev)) |
| Database | Cloudflare D1 (serverless SQLite) |

Seluruh stack berjalan di tier gratis Cloudflare.

> **Riwayat:** versi pertama backend ditulis di Go + MySQL ([puri-cinere-backend](https://github.com/wims1368mbs-cyber/puri-cinere-backend), sekarang **diarsipkan**/read-only) — diganti karena Go+MySQL tidak bisa berjalan di tier gratis Cloudflare. Logic-nya diporting ke [puri-cinere-worker](https://github.com/wims1368mbs-cyber/puri-cinere-worker).

## Struktur Repo

Setiap bagian adalah **repo Git terpisah** (masing-masing dengan GitHub remote sendiri), dinest fisik di dalam folder `puri-cinere/` ini untuk kemudahan buka satu workspace:

```
puri-cinere/
├── docs/                     # dokumentasi proyek (repo ini)
├── puri-cinere-worker/        # repo Git terpisah — Cloudflare Worker API (TypeScript + D1), AKTIF
├── puri-cinere-frontend/      # repo Git terpisah — Flutter Web app
└── puri-cinere-backend/       # repo Git terpisah — Go + MySQL, DIARSIPKAN (referensi saja)
```

Backend dan frontend berkomunikasi lewat REST API (JSON over HTTP) saja — tidak ada shared code, dependency, atau git history antara keduanya.

## Menjalankan secara lokal

### Backend (`puri-cinere-worker/`)

```
cd puri-cinere-worker
npm install
npx wrangler login
npx wrangler d1 create puri-cinere-db   # lalu isi database_id ke wrangler.toml
npm run db:migrate:local
npm run dev
```

Serves di `http://localhost:8787`.

### Frontend (`puri-cinere-frontend/`)

```
cd puri-cinere-frontend
flutter pub get
flutter run -d chrome
```

## Deploy (Cloudflare, gratis)

- **Backend**: `npm run deploy` di `puri-cinere-worker/`, atau hubungkan repo ke Cloudflare dashboard (Workers & Pages → Connect to Git) untuk auto-deploy tiap push.
- **Frontend**: hubungkan repo `puri-cinere-frontend` ke Cloudflare Pages (Workers & Pages → Create → Pages → Connect to Git) untuk auto-deploy tiap push.

## Dokumentasi

Lihat [docs/TECHNICAL_SPEC.md](docs/TECHNICAL_SPEC.md) untuk spesifikasi teknis: skema database, daftar endpoint API, dan struktur halaman frontend.

## Status

🚧 Dalam pengembangan awal.
