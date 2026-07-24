# Puri Cinere — Monitoring Kunjungan Dokter

Dashboard internal untuk **Klinik Geriatri & Home Service Puri Cinere** (Cinere, Depok) untuk memonitor kunjungan dokter/fisioterapis ke rumah pasien: jadwal, status kunjungan (terjadwal/berlangsung/selesai), data pasien, aktivitas dokter, laporan, dan integrasi notifikasi WhatsApp.

## Stack

| Layer    | Teknologi |
|----------|-----------|
| Frontend | Flutter Web |
| Backend  | Go (REST API) |
| Database | MySQL (hosted, free-tier provider) |

## Struktur Repo

Backend dan frontend adalah **repo Git terpisah** (masing-masing dengan GitHub remote sendiri), dinest fisik di dalam folder `puri-cinere/` ini untuk kemudahan buka satu workspace:

```
puri-cinere/
├── docs/                     # dokumentasi proyek (repo ini)
├── puri-cinere-backend/      # repo Git terpisah — Go REST API, koneksi MySQL
└── puri-cinere-frontend/     # repo Git terpisah — Flutter Web app
```

Backend dan frontend berkomunikasi lewat REST API (JSON over HTTP) saja — tidak ada shared code, dependency, atau git history antara keduanya.

## Menjalankan secara lokal

### Backend (`puri-cinere-backend/`)

```
cd puri-cinere-backend
copy .env.example .env   # isi kredensial MySQL
go run ./cmd/api
```

API berjalan di `http://localhost:8080`.

### Frontend (`puri-cinere-frontend/`)

```
cd puri-cinere-frontend
flutter pub get
flutter run -d chrome
```

## Dokumentasi

Lihat [docs/TECHNICAL_SPEC.md](docs/TECHNICAL_SPEC.md) untuk spesifikasi teknis: skema database, daftar endpoint API, dan struktur halaman frontend.

## Status

🚧 Dalam pengembangan awal.
