# Harta: Multi-Asset Financial Goal Tracker

Harta adalah aplikasi web mobile-first untuk melacak goal finansial di beberapa jenis aset: **Tabungan Biasa, Valas (USD/SGD/KRW), Bond, dan Stock**. Semua nilai dikonversi ke Rupiah memakai kurs real-time. Seluruh aplikasi ada di **satu file `index.html`**, tanpa build dan tanpa Node.js.

## Fitur
- **Kunci PIN 4 digit**: PIN dibuat saat pertama kali membuka aplikasi. Ada tombol kunci manual di header, reset PIN (konfirmasi 2-tap), dan kunci otomatis setelah aplikasi ditinggal 1 menit.
- **Ticker kurs live** dari `open.er-api.com`. Kalau API tidak bisa dihubungi, aplikasi memakai cache terakhir, lalu kurs cadangan offline.
- **Hero card** berisi total aset (IDR) dengan angka bergulir, total target, progres keseluruhan, dan bar alokasi bersegmen per jenis aset.
- **Filter pills** (Semua, Tabungan, Valas, Bond, Stock) dan Floating Action Button (+).
- **Stock & Bond**: mencatat modal vs nilai pasar, menampilkan badge Profit/Loss % otomatis, dan punya dua mode update (*Setor Modal (+)* atau *Update Nilai Pasar*).
- **Tabungan & Valas**: mode *Setor (+)* dan *Tarik (−)*, dengan estimasi ≈ Rp secara real-time.
- **Input nominal** dengan pemisah ribuan otomatis (`inputmode="decimal"`) dan quick chips yang menyesuaikan mata uang. Menghapus goal butuh konfirmasi 2-klik.
- **Animasi**: transisi berbasis fisika pegas (CSS `linear()` hasil simulasi), kartu yang "tumbuh" menjadi detail (shared element), kemunculan kartu bertahap (stagger 40 ms), animasi keluar modal yang cepat, tombol morphing (Simpan → spinner → centang), dan dukungan `prefers-reduced-motion`.
- **Siap PWA**: meta `apple-mobile-web-app-capable` membuat aplikasi tampil full-screen setelah *Add to Home Screen*.

## Teknologi
HTML5, Tailwind CSS (CDN), Supabase JS v2 (CDN), Lucide Icons (CDN), font Bricolage Grotesque, Geist, dan Geist Mono.

## Mode data
| Konfigurasi | Perilaku |
|---|---|
| `SUPABASE_URL` & `SUPABASE_ANON_KEY` kosong | **Mode Demo**: data tersimpan di `localStorage` browser, lengkap dengan 7 goal contoh. |
| Keduanya diisi | **Mode Cloud**: data dibaca dan ditulis ke tabel `goals` di Supabase. |

## Panduan deploy (3 langkah)
1. **Siapkan Supabase.** Buat project di [supabase.com](https://supabase.com), buka **SQL Editor**, tempel isi [`supabase/schema.sql`](supabase/schema.sql), lalu klik **Run**.
2. **Hubungkan aplikasi.** Salin *Project URL* dan *anon public key* dari **Project Settings → API**, lalu isi konstanta di bagian atas `<script>` dalam `index.html`:
   ```js
   const SUPABASE_URL = 'https://xxxx.supabase.co';
   const SUPABASE_ANON_KEY = 'eyJhbGciOi...';
   ```
   (Lewati langkah ini kalau ingin mencoba Mode Demo dulu.)
3. **Deploy ke Netlify.** Buka [app.netlify.com/drop](https://app.netlify.com/drop), lalu drag & drop folder yang berisi `index.html`. Situs langsung online. Di HP, buka situsnya lalu pilih **Add to Home Screen**.

## Menjalankan secara lokal
Buka `index.html` langsung di browser, atau sajikan foldernya dengan server statis apa pun (misalnya `npx serve .`).

## Catatan keamanan
- Kebijakan RLS di skema ini **publik**: siapa pun yang memegang URL dan anon key dapat membaca dan mengubah data. Ini cocok untuk penggunaan pribadi. Untuk multi-pengguna, tambahkan autentikasi dan kebijakan RLS per pengguna.
- PIN disimpan sebagai hash SHA-256 di perangkat. Fungsinya mengunci tampilan, bukan mengenkripsi data.

## Struktur
```
index.html            ← seluruh aplikasi (UI, logika, animasi)
supabase/schema.sql   ← tabel goals + kebijakan RLS publik
netlify.toml          ← publish folder root, tanpa build
```
