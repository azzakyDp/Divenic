# Divenic

**Divenic** adalah aplikasi web berbasis komunitas/organisasi yang dilengkapi dengan sistem autentikasi, manajemen profil, direktori member dan mentor, galeri album, event, serta panel admin.

---

## Fitur Utama

- **Landing Page & Onboarding** (`landing.html`, `intro.html`, `index.html`): Halaman pengenalan aplikasi sebelum pengguna masuk ke dalam sistem.
- **Autentikasi & Registrasi** (`login.html`, `register.html`, `/api/auth`): Sistem login dan pendaftaran akun dengan enkripsi password (`bcrypt`) dan autentikasi berbasis JWT (`jsonwebtoken`) serta HTTP-only cookies.
- **Dashboard Utama** (`dashboard.html`): Pusat informasi dan navigasi utama setelah pengguna berhasil login.
- **Profil & Pemilihan Gender** (`gender.html`, `/api/profile`): Pengelolaan data profil pengguna.
- **Direktori & Pemilihan Member** (`member.html`, `member-selection.html`, `/api/members`): Menampilkan daftar member serta fitur pemilihan member/divisi.
- **Direktori Mentor** (`mentor.html`, `/api/mentors`): Menampilkan informasi dan daftar mentor.
- **Galeri & Album** (`gallery.html`, `/api/albums`): Menampilkan dokumentasi foto dan album kegiatan.
- **Event & Pesan** (`/api/events`, `/api/messages`): Pengelolaan jadwal/agenda kegiatan dan fitur pesan.
- **Panel Admin** (`admin/`): Halaman khusus untuk pengelolaan data aplikasi oleh administrator.

---

## Tech Stack

- **Frontend:** HTML5, CSS3, Vanilla JavaScript
- **Backend:** Node.js (ES Modules), Express.js (`^5.2.1`)
- **Database:** PostgreSQL (`pg`)
- **Keamanan & Middleware:**
  - `jsonwebtoken` (Autentikasi JWT)
  - `bcrypt` (Hashing password)
  - `helmet` (Keamanan HTTP headers)
  - `cors` & `cookie-parser`
  - `express-rate-limit` (Pembatasan request / rate limiting)
- **Deployment:** Vercel (`vercel.json` dengan serverless entry point `/api/index.js`)

---

## Cara Penggunaan (Menjalankan Secara Lokal)

### 1. Prasyarat
Pastikan Anda sudah menginstal:
- [Node.js](https://nodejs.org/) (disarankan versi LTS)
- [PostgreSQL](https://www.postgresql.org/)

### 2. Clone Repository
```bash
git clone https://github.com/<username>/divenic.git
cd divenic
```

### 3. Instalasi Dependensi
Instal dependensi di root dan di folder `server`:
```bash
npm install
cd server
npm install
```

### 4. Konfigurasi Environment (`.env`)
Buat atau sesuaikan file `.env` di root proyek dengan konfigurasi database PostgreSQL dan secret key Anda (misalnya `DATABASE_URL`, `JWT_SECRET`, `PORT`, dll.).

### 5. Menjalankan Aplikasi
Dari dalam folder `server`, jalankan server backend:
```bash
# Mode development (dengan nodemon)
npm run dev

# Mode production
npm start
```

Setelah server berjalan, buka browser dan akses halaman utama aplikasi (seperti `landing.html` atau `index.html`) melalui server lokal yang Anda gunakan.

---

## Deployment

Proyek ini sudah dikonfigurasi untuk **Vercel** melalui `vercel.json`:
- Rute `/` diarahkan ke `/landing.html`
- Rute `/api/(.*)` diarahkan ke serverless function `/api/index.js`
