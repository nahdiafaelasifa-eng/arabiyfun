# ArabiyFun — Petualangan Bahasa Arab

Website edukasi gamifikasi orisinal untuk MI (kelas 1–6), MTs (kelas 7–9), dan MA (kelas 10–12). Versi 1.0 / MVP. Dibuat dengan HTML, CSS, JavaScript dan ilustrasi SVG lokal; tidak memerlukan npm, API key, atau database.

## Jalankan di komputer

Buka `public/index.html` di browser, atau gunakan server lokal (disarankan):

```bash
python -m http.server 8000 --directory public
```

Buka `http://localhost:8000`.

## Deploy melalui GitHub dan Vercel

1. Ekstrak ZIP. Pastikan `vercel.json` dan folder `public` berada di root proyek.
2. Buat repository baru di https://github.com/new, misalnya `arabiyfun`.
3. Unggah **isi** folder hasil ekstrak (termasuk folder `public`), bukan ZIP. Commit ke branch `main`.
4. Masuk ke https://vercel.com/dashboard dengan GitHub. Pilih Add New → Project, lalu Import repository `arabiyfun`.
5. Pengaturan: Framework Preset **Other**, Root Directory `.` (root repository), Output Directory `public`, Build Command kosong (tidak perlu build), Install Command kosong (tidak perlu install). Tidak perlu environment variables. `vercel.json` sudah menyiapkan konfigurasi.
6. Klik Deploy. Setelah sukses, gunakan alamat `*.vercel.app` yang diberikan Vercel. Commit baru pada branch yang dihubungkan akan memicu deployment baru.

Alternatif upload lewat terminal:

```bash
git init
git add .
git commit -m "Initial ArabiyFun project"
git branch -M main
git remote add origin https://github.com/USERNAME/arabiyfun.git
git push -u origin main
```

Ganti USERNAME dengan username GitHub Anda. Buat repository kosong terlebih dahulu.

Referensi resmi: https://vercel.com/docs/builds/configure-a-build dan https://vercel.com/docs/git/vercel-for-github

## Fitur versi awal

- Beranda dengan maskot Lughi, ilustrasi petualangan, navigasi desktop dan HP.
- Tiga jenjang, 12 kelas, 36 unit dan 217 pasangan kosakata/kalimat awal (jumlah soal setiap sesi mengikuti unit).
- Materi/kamus dengan harakat, Arab RTL, dan audio jika suara Arab tersedia pada browser/perangkat.
- Kuis terjemahan dua arah dan menyimak dengan pilihan menampilkan teks Arab jika audio tidak tersedia.
- 5 nyawa tiap sesi, +10 XP per jawaban benar, minimal 80% akurasi untuk membuka unit berikutnya; +5 koin pada kelulusan pertama.
- Misi harian, klaim koin, streak, peringkat pribadi, trofi, dan pengulangan kesalahan.
- Nama panggilan, mode gelap dan reset progres. Data disimpan di localStorage browser.

## Struktur file

```
vercel.json
README.md
.gitignore
public/
  index.html
  style.css
  app.js
  data.js
  assets/
    mascot.svg
    world.svg
```

Edit `public/data.js` untuk mengembangkan materi. Setiap unit berbentuk `[judul Indonesia, judul Arab, [[kata Arab, makna Indonesia], ...]]`. Gunakan sedikitnya empat pasangan unik per unit agar pilihan jawaban memadai. Logika permainan terdapat di `public/app.js`, gaya visual di `public/style.css`.

## Batasan dan pengembangan berikutnya

Materi merupakan contoh awal, belum pemetaan resmi capaian pembelajaran madrasah dan perlu validasi guru bahasa Arab. Platform ini belum memiliki akun online, dashboard guru/admin, leaderboard multipemain, sertifikat, atau sinkronisasi lintas perangkat. Koin tidak bernilai uang. Audio memakai sintesis suara bawaan perangkat, bukan rekaman penutur asli; kualitas dan ketersediaan berbeda. Font Google bersifat opsional dan memiliki fallback lokal. Jangan mengumpulkan data pribadi siswa tanpa kebijakan privasi dan mekanisme pengamanan yang sesuai. Untuk versi multi-pengguna, integrasikan autentikasi dan database dengan aturan akses yang tepat, misalnya Supabase.

## Pengujian

Sintaks JavaScript diperiksa dengan Node.js. Alur UI diuji pada Chromium menggunakan pemuatan HTML/CSS/JS lokal secara inline dan simulasi localStorage (navigasi URL dibatasi oleh lingkungan pengujian): skor, kelulusan, pembukaan level, penulisan progres, klaim misi, pemilihan kelas, kamus, mode gelap dan lebar layar HP. Pengujian deployment Vercel, penyimpanan lintas reload nyata, dan suara Arab pada perangkat pengguna belum dilakukan.
