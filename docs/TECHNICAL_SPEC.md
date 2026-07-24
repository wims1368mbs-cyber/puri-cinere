# Technical Specification — Puri Cinere

## 1. Ringkasan

Aplikasi monitoring kunjungan dokter/fisioterapis untuk layanan home-care geriatri. Staf klinik (admin) memantau jadwal kunjungan, status real-time (terjadwal/berlangsung/selesai), data pasien, dan aktivitas dokter dari satu dashboard.

## 2. Arsitektur

```
Flutter Web (frontend repo)  --HTTP/JSON-->  Go REST API (backend repo)  -->  MySQL
```

- **Frontend** dan **backend** adalah repo Git terpisah (`puri-cinere-frontend`, `puri-cinere-backend`), masing-masing punya versioning, dependency, dan build sendiri.
- Komunikasi hanya lewat REST API berformat JSON, tidak ada shared code/state antara keduanya.
- Autentikasi: session token (JWT) dikirim via header `Authorization: Bearer <token>`.

## 3. Backend (Go) — repo `puri-cinere-backend`

### 3.1 Struktur folder

```
puri-cinere-backend/
├── cmd/api/main.go          # entrypoint
├── internal/
│   ├── handler/             # HTTP handlers per resource
│   ├── service/              # business logic
│   ├── repository/          # query MySQL
│   └── model/                # struct data
├── migrations/                # file SQL migrasi schema
├── go.mod
└── .env.example
```

### 3.2 Konfigurasi (`.env`)

```
DB_HOST=
DB_PORT=3306
DB_USER=
DB_PASSWORD=
DB_NAME=puri_cinere
JWT_SECRET=
PORT=8080
```

### 3.3 Skema database (MySQL)

**patients** (Pasien)
| kolom | tipe | keterangan |
|---|---|---|
| id | BIGINT PK | |
| name | VARCHAR(120) | |
| address | VARCHAR(255) | |
| phone | VARCHAR(30) | |
| status | ENUM('active','inactive') | |
| created_at | DATETIME | |

**doctors** (Dokter/Fisioterapis)
| kolom | tipe | keterangan |
|---|---|---|
| id | BIGINT PK | |
| name | VARCHAR(120) | |
| role | ENUM('dokter','fisioterapis') | |
| phone | VARCHAR(30) | |

**visits** (Kunjungan)
| kolom | tipe | keterangan |
|---|---|---|
| id | BIGINT PK | |
| patient_id | BIGINT FK → patients | |
| doctor_id | BIGINT FK → doctors | |
| visit_type | VARCHAR(120) | mis. "Kontrol kardiologi" |
| location | VARCHAR(255) | |
| scheduled_at | DATETIME | |
| started_at | DATETIME NULL | |
| finished_at | DATETIME NULL | |
| status | ENUM('terjadwal','berlangsung','selesai','batal') | |
| duration_minutes | INT NULL | |
| on_time | BOOLEAN NULL | dihitung dari scheduled_at vs started_at |

**vitals** (Data vital, dicatat manual oleh dokter saat kunjungan)
| kolom | tipe | keterangan |
|---|---|---|
| id | BIGINT PK | |
| visit_id | BIGINT FK → visits | |
| blood_pressure | VARCHAR(20) | |
| heart_rate | INT | |
| temperature | DECIMAL(4,1) | |
| notes | TEXT | |

**whatsapp_settings**
| kolom | tipe | keterangan |
|---|---|---|
| id | BIGINT PK | |
| api_key | VARCHAR(255) | |
| sender_number | VARCHAR(30) | |
| reminder_enabled | BOOLEAN | |

### 3.4 API Endpoints

| Method | Path | Keterangan |
|---|---|---|
| GET | `/api/dashboard/summary` | Kartu statistik (kunjungan hari ini, ketepatan waktu, pasien aktif, dll.) |
| GET | `/api/visits?date=&status=` | Daftar kunjungan (aktivitas hari ini / jadwal berikutnya) |
| POST | `/api/visits` | Buat jadwal kunjungan |
| PATCH | `/api/visits/{id}/status` | Update status (mulai/selesai/batal) |
| GET | `/api/patients` | Daftar pasien |
| POST | `/api/patients` | Tambah pasien |
| GET | `/api/patients/{id}` | Detail pasien + riwayat kunjungan |
| GET | `/api/doctors` | Daftar dokter/fisioterapis |
| GET | `/api/doctors/{id}/activity` | Aktivitas dokter |
| GET | `/api/reports?range=` | Data laporan (kunjungan, durasi, ketepatan) |
| GET/PUT | `/api/settings/whatsapp` | Pengaturan notifikasi WhatsApp |
| POST | `/api/auth/login` | Login admin |

## 4. Frontend (Flutter Web) — repo `puri-cinere-frontend`

### 4.1 Struktur folder

```
puri-cinere-frontend/
├── lib/
│   ├── main.dart
│   ├── screens/       # Dashboard, JadwalKunjungan, Pasien, AktivitasDokter, Laporan, PengaturanWhatsApp, CallCenter
│   ├── widgets/        # StatCard, VisitListItem, SidebarNav, StatusBadge
│   ├── models/          # Visit, Patient, Doctor
│   └── services/        # ApiClient (http calls ke backend)
└── pubspec.yaml
```

### 4.2 Halaman (mengacu pada desain dashboard)

- **Dashboard** — 5 stat card (kunjungan hari ini, ketepatan waktu, pasien aktif, kunjungan minggu ini, rata-rata durasi), panel "Aktivitas kunjungan hari ini", panel "Jadwal berikutnya", panel "Perlu perhatian".
- **Jadwal Kunjungan** — kalender/list kunjungan, buat & edit jadwal.
- **Pasien** — daftar & detail pasien.
- **Aktivitas Dokter** — log aktivitas per dokter/fisioterapis.
- **Laporan** — grafik/tabel ringkasan periode.
- **Pengaturan WhatsApp** — konfigurasi reminder otomatis.
- **Call Center RS** — kontak/eskalasi ke rumah sakit rujukan.

State management: `Provider` atau `Riverpod` (sederhana, cukup untuk kebutuhan CRUD + fetch).

## 5. Deployment (rencana awal)

- Database: MySQL free-tier (provider dipilih terpisah — lihat catatan di README).
- Backend: bisa dijalankan sebagai single Go binary di VPS kecil atau container.
- Frontend: `flutter build web`, hasil static di-hosting di Cloudflare Pages/Netlify.

## 6. Di luar cakupan versi awal

- Aplikasi mobile native (bisa reuse Flutter codebase untuk Android/iOS nanti).
- Rekam medis elektronik penuh — saat ini hanya data vital dasar per kunjungan.
