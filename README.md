# Arah — Financial Goal Tracker

Aplikasi statis satu halaman; tidak memerlukan build, Node.js, atau backend sendiri. PIN hanya mengunci tampilan pada perangkat dan bukan pengganti autentikasi/database access policy.

## Deploy: 3 langkah

1. Buat proyek Supabase, jalankan isi [`schema.sql`](schema.sql) di SQL Editor, lalu salin Project URL dan anon/publishable key dari Project Settings → API.
2. Buka [`index.html`](index.html), isi `SUPABASE_URL` dan `SUPABASE_ANON_KEY` di awal `<script>`. Jika dibiarkan kosong, aplikasi otomatis memakai localStorage dengan data demo.
3. Taruh `index.html` dalam folder lalu drag & drop folder ke [Netlify Drop](https://app.netlify.com/drop). Untuk mode demo, cukup deploy `index.html` saja; untuk Supabase sertakan `schema.sql` sebagai catatan setup.

**Catatan keamanan:** kebijakan CRUD pada SQL mengizinkan siapa pun yang mengetahui anon key membaca, menambah, mengubah, dan menghapus seluruh goals. Gunakan hanya untuk data non-sensitif/demo; proteksi PIN di browser tidak mengamankan data Supabase. Tambahkan Supabase Auth dan RLS per pengguna sebelum menyimpan data pribadi.
