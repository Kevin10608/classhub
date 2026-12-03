# ClassHub

Web app manajemen kelas berbasis HTML, CSS, dan JavaScript murni.

## Menjalankan lokal
1. Ekstrak folder `classhub`.
2. Buka `index.html` di browser, atau gunakan ekstensi Live Server di VS Code.
3. Login dengan akun demo:
   - Admin: `admin@classhub.demo`
   - Mahasiswa: `raka@classhub.demo`
   - Password demo: `classhub123` (untuk demo saja; login versi ini hanya mencocokkan email dan tidak memvalidasi password).

## Deploy ke Vercel
1. Upload seluruh isi folder ini ke repository GitHub.
2. Di Vercel pilih **Add New → Project** lalu import repository.
3. Framework Preset: **Other**.
4. Build Command: kosongkan.
5. Output Directory: `.` (root).
6. Install Command: kosongkan.
7. Klik Deploy.

`vercel.json` sudah menyertakan rewrite agar semua rute kembali ke `index.html`.

## Fitur
- Dashboard ringkasan.
- Role demo Admin/Mahasiswa.
- CRUD kelas, tugas, jadwal, pengumuman, pengguna.
- Catat dan hapus absensi.
- Pengumpulan tugas demo.
- Activity log lokal dan export CSV.
- Dark/light theme.
- Responsive layout.

## Batasan keamanan penting
Ini adalah prototipe frontend. Data disimpan di `localStorage` browser, bukan database bersama. Login dan role tidak aman karena seluruh kode berjalan di browser. Activity log dapat dimodifikasi oleh pengguna perangkat. Jangan gunakan data pribadi atau password sungguhan.

Untuk penggunaan produksi, tambahkan backend/API, database (mis. PostgreSQL), autentikasi server, role-based authorization, penyimpanan file, dan audit log server-side. Jangan menaruh secret atau credential di JavaScript frontend.
