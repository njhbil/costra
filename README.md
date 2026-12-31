# Costra

Costra adalah platform manajemen bisnis sederhana: pengguna mendaftar, membuat perusahaan, lalu mengelola produk beserta harga pokok (HPP), margin keuntungan, harga jual, dan stok. Repo ini berisi dua bagian: backend REST API (`api/`) dan frontend web (`web/`).

Project ini masih dalam pengembangan. Lihat bagian [Status](#status) untuk bagian yang belum tersambung.

## Fitur

**API (`api/`)**
- Registrasi dan login dengan JWT (berlaku 1 hari), password di-hash dengan argon2
- Perusahaan: lihat perusahaan milik pengguna, buat perusahaan (pembuatnya otomatis jadi `owner`), hapus perusahaan (khusus owner)
- Produk: tambah, lihat, ubah, dan hapus produk; harga jual dihitung otomatis dari HPP dan keuntungan (persen atau nominal), barcode dibuat otomatis
- Peran anggota perusahaan: `owner`, `admin`, `staff`, `viewer`

**Web (`web/`)**
- Halaman beranda, login, dan registrasi
- Dashboard yang hanya bisa dibuka setelah login (token disimpan di localStorage)
- Form buat perusahaan bila pengguna belum punya perusahaan
- Tampilan menu Company, Product, Transaction, dan User

## Tech stack

| Bagian | Teknologi |
| --- | --- |
| API | Node.js, Express 5, TypeScript (dijalankan dengan `tsx`), MySQL (`mysql2`), JSON Web Token, argon2, nanoid, dotenv, cors |
| Web | React 19, TypeScript, Vite 7, React Router 7, Tailwind CSS 4, daisyUI 5, lucide-react |

## Struktur folder

```
api/
  src/server.ts          entry point Express (port 3000)
  src/auth/              register dan login
  src/company/           endpoint perusahaan
  src/product/           endpoint produk
  src/user/              data pengguna yang sedang login
  src/middleware/        verifikasi JWT dan cek peran
  src/config/            koneksi MySQL dan database.sql
web/
  src/pages/             Home, auth (Login, Register), dashboard, management
  src/component/         navbar, footer, protectedRoute
```

## Endpoint API

Semua endpoint kecuali `/register` dan `/login` butuh header `Authorization: Bearer <token>`.

| Method | Path | Fungsi |
| --- | --- | --- |
| POST | `/register` | Daftar akun |
| POST | `/login` | Login, mengembalikan token |
| GET | `/user` | Data pengguna yang login |
| GET | `/company` | Perusahaan milik pengguna |
| POST | `/company` | Buat perusahaan |
| DELETE | `/company/:id` | Hapus perusahaan (owner) |
| GET | `/products` | Daftar produk |
| GET | `/products/:id` | Detail produk |
| POST | `/products` | Tambah produk |
| PUT | `/products/:id` | Ubah produk |
| DELETE | `/products/:id` | Hapus produk |

## Cara menjalankan

Butuh Node.js, npm, dan MySQL.

### 1. Database

Buat database kosong, lalu import skemanya:

```bash
mysql -u root -p -e "CREATE DATABASE costra"
mysql -u root -p costra < api/src/config/database.sql
```

### 2. API

Buat file `api/.env` dengan variabel berikut:

```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=
DB_NAME=costra
DB_PORT=3306
JWT_SECRET=isi_dengan_string_acak
```

Lalu jalankan:

```bash
cd api
npm install
npm run dev
```

API berjalan di http://localhost:3000.

### 3. Web

Di terminal lain:

```bash
cd web
npm install
npm run dev
```

Buka alamat yang ditampilkan Vite (biasanya http://localhost:5173). Frontend memanggil API di `http://localhost:3000` (alamatnya ditulis langsung di kode halaman).

Perintah lain di `web/`: `npm run build`, `npm run preview`, `npm run lint`.

## Status

Hal yang terlihat di kode dan perlu dibereskan:

- `api/src/auth/controllerAuth.ts` memakai paket `argon2` dan controller memakai `nanoid`, tetapi keduanya belum tercantum di `api/package.json`. Tambahkan dulu (`npm install argon2 nanoid`) sebelum menjalankan API.
- Registrasi menyimpan kolom `name` dan `phone_number`, sedangkan tabel `users` di `database.sql` belum punya kedua kolom itu.
- Halaman Product, Transaction, User, dan Company di web masih berupa tampilan, belum memanggil API. Belum ada endpoint transaksi.
- Middleware cek peran (`checkCompanyAcces.ts`) sudah ada tetapi belum dipasang di route.
