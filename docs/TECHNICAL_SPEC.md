# Technical Specification — Puri Cinere

## 1. Ringkasan

Aplikasi monitoring kunjungan dokter/fisioterapis untuk layanan home-care geriatri. Staf klinik (admin) memantau jadwal kunjungan, status real-time (terjadwal/berlangsung/selesai), data pasien, dan aktivitas dokter dari satu dashboard.

## 2. Arsitektur

```
Flutter Web (frontend repo)  --HTTP/JSON-->  Cloudflare Worker + Hono (worker repo)  -->  Cloudflare D1
```

- **Frontend** dan **backend** adalah repo Git terpisah (`puri-cinere-frontend`, `puri-cinere-worker`), masing-masing punya versioning, dependency, dan build sendiri.
- Komunikasi hanya lewat REST API berformat JSON, tidak ada shared code/state antara keduanya.
- Autentikasi: session token (JWT) dikirim via header `Authorization: Bearer <token>`, ditandatangani dengan `hono/jwt` (HMAC via Web Crypto).
- Seluruh stack (Worker + D1 + Pages) berjalan di tier gratis Cloudflare.

## 3. Backend (Cloudflare Worker, TypeScript + Hono) — repo `puri-cinere-worker`

### 3.1 Struktur folder

```
puri-cinere-worker/
├── src/
│   ├── index.ts             # entrypoint, routing + CORS
│   ├── routes/              # handler per resource (dashboard, visits, patients, doctors, whatsapp, auth)
│   ├── sql.ts                # query SQL bersama (VISIT_SELECT)
│   └── types.ts              # Bindings + tipe data
├── migrations/                # file SQL migrasi schema (dialek SQLite/D1)
├── wrangler.toml
└── package.json
```

### 3.2 Konfigurasi (`wrangler.toml` / secrets)

```
[[d1_databases]]
binding = "DB"
database_name = "puri-cinere-db"
database_id = "..."          # dari `wrangler d1 create`

[vars]
JWT_SECRET = "..."            # ganti dengan `wrangler secret put JWT_SECRET` untuk produksi
```

### 3.3 Skema database (Cloudflare D1 / SQLite)

**patients** (Pasien)
| kolom | tipe | keterangan |
|---|---|---|
| id | INTEGER PK AUTOINCREMENT | |
| name | TEXT | |
| address | TEXT | |
| phone | TEXT | |
| status | TEXT CHECK IN ('active','inactive') | |
| created_at | TEXT (ISO datetime) | |

**doctors** (Dokter/Fisioterapis)
| kolom | tipe | keterangan |
|---|---|---|
| id | INTEGER PK AUTOINCREMENT | |
| name | TEXT | |
| role | TEXT CHECK IN ('dokter','fisioterapis') | |
| phone | TEXT | |

**visits** (Kunjungan)
| kolom | tipe | keterangan |
|---|---|---|
| id | INTEGER PK AUTOINCREMENT | |
| patient_id | INTEGER FK → patients | |
| doctor_id | INTEGER FK → doctors | |
| visit_type | TEXT | mis. "Kontrol kardiologi" |
| location | TEXT | |
| scheduled_at | TEXT (ISO datetime) | |
| started_at | TEXT NULL | |
| finished_at | TEXT NULL | |
| status | TEXT CHECK IN ('terjadwal','berlangsung','selesai','batal') | |
| duration_minutes | INTEGER NULL | |
| on_time | INTEGER NULL (0/1) | dihitung dari scheduled_at vs started_at |

**vitals** (Data vital, dicatat manual oleh dokter saat kunjungan)
| kolom | tipe | keterangan |
|---|---|---|
| id | INTEGER PK AUTOINCREMENT | |
| visit_id | INTEGER FK → visits | |
| blood_pressure | TEXT | |
| heart_rate | INTEGER | |
| temperature | REAL | |
| notes | TEXT | |

**whatsapp_settings**
| kolom | tipe | keterangan |
|---|---|---|
| id | INTEGER PK (selalu 1) | |
| api_key | TEXT | |
| sender_number | TEXT | |
| reminder_enabled | INTEGER (0/1) | |

**admins** (login dashboard)
| kolom | tipe | keterangan |
|---|---|---|
| id | INTEGER PK AUTOINCREMENT | |
| name | TEXT | |
| email | TEXT UNIQUE | |
| password_hash | TEXT | bcrypt (via `bcryptjs`) |

### 3.4 API Endpoints

| Method | Path | Keterangan |
|---|---|---|
| GET | `/api/dashboard/summary` | Kartu statistik (kunjungan hari ini, ketepatan waktu, pasien aktif, dll.) |
| GET | `/api/visits?date=&status=` | Daftar kunjungan (aktivitas hari ini) |
| GET | `/api/visits?upcoming=true&limit=` | Jadwal berikutnya |
| POST | `/api/visits` | Buat jadwal kunjungan |
| PATCH | `/api/visits/{id}/status` | Update status (mulai/selesai/batal) |
| GET | `/api/patients` | Daftar pasien |
| POST | `/api/patients` | Tambah pasien |
| GET | `/api/patients/{id}` | Detail pasien |
| GET | `/api/doctors` | Daftar dokter/fisioterapis |
| GET | `/api/doctors/{id}/activity` | Aktivitas dokter |
| GET/PUT | `/api/settings/whatsapp` | Pengaturan notifikasi WhatsApp |
| POST | `/api/auth/login` | Login admin |

### 3.5 Backend lama (diarsipkan)

Versi pertama (Go + MySQL, repo `puri-cinere-backend`) diarsipkan di GitHub — tidak dihapus, hanya read-only, sebagai referensi. Diganti karena Cloudflare tidak punya cara gratis menjalankan proses Go long-lived dengan koneksi MySQL persisten.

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

## 5. Deployment (Cloudflare, gratis)

- Database: Cloudflare D1, dibuat via `wrangler d1 create puri-cinere-db`.
- Backend: `wrangler deploy`, atau auto-deploy lewat Cloudflare dashboard (Connect to Git) tiap push ke `puri-cinere-worker`.
- Frontend: `flutter build web`, hasil static di-hosting di Cloudflare Pages — auto-deploy lewat Connect to Git tiap push ke `puri-cinere-frontend`.

## 6. Di luar cakupan versi awal

- Aplikasi mobile native (bisa reuse Flutter codebase untuk Android/iOS nanti).
- Rekam medis elektronik penuh — saat ini hanya data vital dasar per kunjungan.
