# ✅ Tuntas — Simple Task Manager

**Tuntas** adalah aplikasi manajemen tugas harian yang sederhana, cepat, dan bersih. Proyek ini dibuat sebagai sarana belajar dan eksplorasi integrasi *frontend* reaktif dengan *backend-as-a-service* (BaaS) modern.

## 🚀 Teknologi yang Digunakan

* **[Vue.js 3](https://vuejs.org)** — *Framework* JavaScript progresif (menggunakan Composition API) untuk membangun antarmuka pengguna yang interaktif.
* **[Tailwind CSS](https://tailwindcss.com)** — *Framework* CSS *utility-first* untuk *styling* yang cepat dan responsif.
* **[Supabase](https://supabase.com)** — Alternatif Firebase *open-source* yang menyediakan database PostgreSQL, API otomatis, dan sistem autentikasi.
* **[Vite](https://vitejs.dev)** — *Build tool* modern yang ringan dan super cepat untuk pengembangan web.

## ✨ Fitur Utama

* **Autentikasi Pengguna:** Sistem daftar (Register) dan masuk (Login) aman menggunakan email dan kata sandi.
* **Manajemen Tugas (CRUD):** Tambah tugas baru, lihat daftar tugas, tandai tugas selesai, dan hapus tugas.
* **Keamanan Data (RLS):** Setiap pengguna hanya dapat melihat dan mengelola daftar tugas milik mereka sendiri berkat fitur *Row Level Security* dari Supabase.
* **Antarmuka Minimalis:** Desain bersih dan responsif yang nyaman digunakan di perangkat desktop maupun ponsel.

## 🛠️ Cara Menjalankan di Lokal

Ikuti langkah-langkah berikut untuk menjalankan proyek ini di komputer Anda:

1. **Clone repositori ini:**
   ```bash
   git clone https://github.com/NovebrianSP/tuntas.git
   cd tuntas
   ```

2. **Instal semua dependensi:**
   ```bash
   npm install
   ```

3. **Konfigurasi Environment Variables:**
   Buat file `.env` di direktori utama proyek, lalu tambahkan kredensial proyek Supabase Anda:
   ```env
   VITE_SUPABASE_URL=project_url_supabase_anda
   VITE_SUPABASE_ANON_KEY=anon_public_key_supabase_anda
   ```

4. **Jalankan server pengembangan:**
   ```bash
   npm run dev
   ```

5. Buka browser dan akses `http://localhost:5173`.

## 📚 Tujuan Pembelajaran

Proyek ini mencakup konsep-konsep dasar pengembangan aplikasi web modern:
* Pengelolaan *state* reaktif di Vue 3 (`ref`, `onMounted`).
* Komunikasi asinkron dengan REST API menggunakan `async/await`.
* Perancangan skema tabel dan kebijakan keamanan (*Row Level Security*) di PostgreSQL.
* Penerapan *utility classes* Tailwind CSS untuk tata letak modern.