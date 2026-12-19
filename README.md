# Yuk, Mengenal Bagian-bagian Tumbuhan — Kuis Interaktif + Dashboard Guru

Game kuis edukasi (5 soal, 12 halaman) yang hasil pengerjaan siswanya disimpan ke **Supabase** dan direkap di **Dashboard Guru** mandiri (`admin.html`). Semua file frontend bersifat statis — cukup diunggah ke hosting statis seperti Vercel.

---

## 1. Struktur File

```
kuis1/
├── index.html                               # Game kuis (desain & alur asli) + integrasi Supabase
├── admin.html                               # Dashboard Guru mandiri (HTML/CSS/JS inline, tanpa build)
├── config.js                                # URL + anon/public key Supabase + PIN guru (placeholder → isi sendiri)
├── supabase_schema.sql                      # Skema tabel public.hasil_kuis + RLS + grant (idempotent)
├── README.md                                # Petunjuk ini
├── yuk_mengenal_bagian_bagian_tumbuhan.html # Salinan ASLI game sebelum integrasi (cadangan, tidak dipakai halaman lain)
└── assets/                                  # Folder kosong (tidak ada aset runtime yang dipakai game)
```

**Catatan tentang folder sumber:** folder kerja yang diterima hanya berisi `yuk_mengenal_bagian_bagian_tumbuhan.html` dan folder `assets/` yang kosong. File yang disebut di beberapa catatan lama — `generate_assets.py`, `assets/bg01.jpg`–`bg12.jpg`, 4 file PNG, dan `assets/1.jpeg`–`12.jpeg` — **tidak ada** di folder ini (tidak dibuat ulang/dipalsukan). Game aslinya memang *self-contained*: latar halaman digambar prosedural di `<canvas>` (data URL JPEG) dan aset tumbuhan berupa SVG inline, sehingga tidak ada gambar eksternal yang bisa rusak. `index.html` adalah salinan terintegrasi dari file asli tersebut; file aslinya dipertahankan utuh sebagai cadangan.

Tidak ada skrip bootstrap Canva di `<head>` file asli, jadi tidak ada yang perlu dihapus. `<head>` `index.html` hanya ditambah dua tag pemuat: `config.js` lalu CDN `@supabase/supabase-js@2`.

---

## 2. Ringkasan Integrasi

### Game (`index.html`)

- **Mode uji coba (placeholder/kosong):** jika `config.js` masih berisi placeholder `GANTI_...`, URL bukan `http(s)://`, atau pustaka Supabase gagal dimuat, game tetap berjalan normal. `#stStore` menampilkan info mode uji coba, hasil hanya tersimpan di `localStorage` perangkat, dan `#hSave` memberi tahu hasil belum dikirim ke Supabase.
- **Mode online:** saat siswa menekan mulai setelah mengisi Nama/Kelas/Absen:
  1. Sistem memeriksa kunci unik `kunciOf(kelas, absen)` di tabel `hasil_kuis` (`kunci` = hash dari kelas + absen yang dinormalisasi).
  2. Jika `kunci` sudah ada (status `sedang` maupun `selesai`), muncul peringatan bahwa kuis hanya bisa dikerjakan sekali dan siswa tidak masuk ke soal.
  3. Jika belum ada, dibuat baris awal `status: 'sedang'` berisi data siswa, `mulai` (ISO), dan nilai default. Jika gagal, muncul peringatan dan siswa tidak masuk ke soal.
  4. Setelah setiap soal dijawab, progres di-upsert (`status: 'sedang'`, `onConflict: 'kunci'`).
  5. Saat selesai, hasil akhir di-upsert (`status: 'selesai'`, `selesai` ISO, `durasi_detik`, `benar`, `salah`, `skor`, `nilai`, `jawaban_1..5`, `hasil_1..5`).
- **Antrean tulis (`writeQueue`):** semua penulisan ke Supabase dijalankan berurutan, sehingga upsert progres yang lambat tidak mungkin menimpa hasil akhir `selesai`.
- **Gagal simpan hasil akhir:** `#hSave` menampilkan pesan gagal dan tombol **Coba Kirim Ulang** (`#btnUlang`) muncul. Klik berulang dicegah dengan flag `sending`; setelah berhasil, tombol disembunyikan dan pesan sukses tampil.
- Desain, tata letak panggung 1440×810, CSS, animasi, Web Audio, alur kuis, dan 5 soal tidak diubah. Tombol dan modal “Rekap Guru” lokal **tidak ada lagi di dalam game**; rekap nilai hanya tersedia di Dashboard Guru (`admin.html`). Pencatatan `localStorage` internal tetap dipakai untuk mencegah siswa mengulang kuis pada mode uji coba.

### Dashboard Guru (`admin.html`)

- **Layar kunci PIN:** PIN dibandingkan dengan `window.APP_CONFIG.ADMIN_PIN`. PIN salah memunculkan pesan error + animasi getar; PIN benar membuka dashboard dan menyimpan status buka di `sessionStorage`. Ada tombol **Tampilkan/Sembunyikan PIN** dan tombol **Keluar / Kunci** yang mengunci ulang, menghapus `sessionStorage`, serta membersihkan tampilan/data. Jika `config.js` gagal dimuat atau `ADMIN_PIN` kosong, muncul peringatan dan form PIN dinonaktifkan.
- **Jika Supabase masih placeholder:** panduan setup ditampilkan, dashboard tetap bisa dibuka dengan PIN, tombol **Refresh** dan **Download Excel (CSV)** dinonaktifkan, ringkasan menampilkan `0` / `—`, dan tidak ada request jaringan.
- **Pengambilan data:** seluruh baris `hasil_kuis` diambil bertahap per 1000 baris (`.range()`), diurutkan `id` menurun. Saat gagal, banner error + tombol **Coba Lagi** muncul; data lama yang sudah tampil tetap dipertahankan dan waktu pembaruan terakhir tidak berubah.
- **Kartu ringkasan (mengikuti filter/pencarian aktif):** Total Siswa, Selesai Mengerjakan (beserta jumlah yang masih mengerjakan), Rata-rata Nilai, dan Nilai Tertinggi. Rata-rata & tertinggi hanya dihitung dari baris `selesai`; jika belum ada, tampil `—`.
- **Toolbar:** dropdown kelas (nilai unik, urut alami), pencarian Nama/Absen tidak peka huruf besar-kecil dengan debounce 250 ms, dan tombol Refresh.
- **Tabel 22 kolom** dengan header dua baris yang menempel (*sticky*) dan gulir horizontal: `No, Nama, Kelas, Absen, Status, Benar, Salah, Skor, Nilai, Durasi, Mulai, Selesai`, lalu untuk soal 1–5: `Jawaban n, Hasil n`.
  - Badge status: `selesai` hijau, `sedang` kuning, status lain abu-abu.
  - Badge hasil: `benar`/`tepat` hijau; `kurang lengkap`/`kurang tepat`/`kurang` kuning; `salah`/`waktu habis`/`tidak dijawab` merah; kosong `—` abu-abu.
  - Durasi: `X dtk` atau `M mnt SS dtk`. Waktu memakai format lokal Indonesia (`id-ID`). Semua data di-escape terhadap injeksi HTML.
- **State kosong kontekstual:** belum terhubung, sedang memuat, gagal memuat, belum ada hasil kuis, atau tidak ada yang cocok dengan filter/pencarian (dengan tombol reset). Info jumlah baris dan waktu pembaruan terakhir selalu ditampilkan.
- **Export CSV (“Download Excel (CSV)”):** mengekspor baris yang sedang tampil (setelah filter/pencarian). Format: UTF-8 BOM (`\uFEFF`), pemisah koma, akhir baris `\r\n`, semua sel diapit tanda kutip dengan kutip ganda di-escape menjadi `""`. Header: `No, Nama, Kelas, Absen, Status, Benar, Salah, Skor, Nilai, Durasi (detik), Mulai, Selesai, Jawaban 1, Hasil 1, …, Jawaban 5, Hasil 5`. Angka ditulis polos tanpa pemisah ribuan; label status `Selesai` / `Sedang Mengerjakan`; sel teks yang diawali `=`, `+`, `@`, tab, CR, atau `-` diikuti huruf/angka diberi awalan `'` (formula injection guard). Nama file: `rekap-nilai-kuis[-kelas]-YYYYMMDD-HHmm.csv`. Tombol dinonaktifkan saat memuat, belum siap, atau tidak ada baris.
- **Mobile:** kartu ringkasan 2 kolom, toolbar menumpuk vertikal, tabel tetap bisa digulir horizontal.

---

## 3. Menyiapkan Supabase

> Semua langkah di bawah dilakukan di akun Supabase milikmu. Tidak ada kredensial yang ditanam di file frontend selain URL project dan anon/public key.

1. **Buat project** gratis di [supabase.com](https://supabase.com) → **New project** → tentukan nama, password database, dan region.
2. **Jalankan skema:** buka **SQL Editor → New query**, tempel seluruh isi `supabase_schema.sql`, lalu klik **Run**.
   - File ini **idempotent**: aman dijalankan berulang kali.
   - Isinya: tabel `public.hasil_kuis` dengan kolom `id, kunci (unik), status, nama, kelas, absen, benar, salah, nilai, skor, mulai, selesai, durasi_detik, jawaban_1..5, hasil_1..5, created_at`; mengaktifkan RLS; menghapus semua policy lama di tabel itu; membuat tepat 3 policy untuk role `anon` (`hasil_kuis_select_anon`, `hasil_kuis_insert_anon`, `hasil_kuis_update_anon`); serta memberi `anon` hak `usage` schema, `select/insert/update` tabel, dan `usage, select` sequence id.
3. **Salin kredensial:** buka **Project Settings → API** (atau menu **Connect**), salin **Project URL** dan **anon / public key** (pada project baru bisa berupa *publishable key* `sb_publishable_...`). **Jangan** pernah memakai `service_role` / secret key di frontend.
4. **Isi `config.js`:**

   ```js
   window.APP_CONFIG = {
     SUPABASE_URL: 'GANTI_DENGAN_PROJECT_URL_KAMU',
     SUPABASE_KEY: 'GANTI_DENGAN_ANON_KEY_KAMU',
     ADMIN_PIN: '1234'
   };
   ```

   Ganti ketiganya dengan Project URL, anon/public key, dan PIN guru pilihanmu. (Jika `config.js` di foldermu sudah berisi nilai asli, langsung lanjut ke langkah berikut.)
5. **Uji:** buka `index.html`, isi biodata, kerjakan kuis sampai selesai, lalu buka `admin.html`, masukkan PIN, dan klik **Refresh** — data siswa seharusnya muncul. Buka lagi `index.html` dan coba mulai dengan Kelas + Absen yang sama; harus ditolak dengan peringatan “sudah pernah mengerjakan”.

### Jika muncul error

| Gejala | Kemungkinan penyebab & solusi |
|---|---|
| Dashboard: “Belum terhubung ke Supabase” + panduan setup | `config.js` masih placeholder / belum diisi. Isi URL & anon key lalu muat ulang. |
| Banner: “Pustaka Supabase (CDN) tidak termuat” | CDN `cdn.jsdelivr.net` tidak bisa diakses. Periksa koneksi/CSP lalu **Coba Lagi**. |
| HTTP 401/403 dari Supabase | Key salah, atau `supabase_schema.sql` belum dijalankan (grant/RLS belum lengkap). |
| HTTP 404 / “relation does not exist” | Tabel `public.hasil_kuis` belum dibuat — jalankan `supabase_schema.sql`. |
| “Gagal menyimpan data ke server” di game | Koneksi terputus atau policy/grant belum terpasang; jalankan ulang `supabase_schema.sql`. |
| Data tidak muncul di dashboard | Pastikan siswa benar-benar selesai / memulai kuis online (lihat `#stStore` di halaman biodata), lalu klik Refresh. |

---

## 4. Menjalankan Secara Lokal

Jangan membuka file lewat `file://` (beberapa browser membatasi pemuatan `config.js` / request). Gunakan server statis sederhana dari folder proyek:

```bash
python -m http.server 5500
```

Lalu buka:

- Game: <http://localhost:5500/index.html>
- Dashboard Guru: <http://localhost:5500/admin.html>

Hentikan server dengan `Ctrl+C`.

---

## 5. Deploy ke Vercel

Semua file statis; tidak perlu build command. Pilih salah satu cara:

### A. Lewat GitHub (disarankan)

1. Buat repositori GitHub baru dan unggah isi folder ini (termasuk `index.html`, `admin.html`, `config.js`, `supabase_schema.sql`, `README.md`).
2. Buka [vercel.com/new](https://vercel.com/new) → **Import** repositori tersebut.
3. Framework preset: **Other**; Build Command & Output Directory dibiarkan kosong/default (root). Klik **Deploy**.
4. Setiap `git push` ke branch utama akan otomatis di-deploy ulang.

### B. Lewat Vercel CLI

Di folder proyek, jalankan (tanpa perlu instalasi global):

```bash
npx vercel          # deploy preview
npx vercel --prod   # deploy produksi
```

Atau jika ingin memasang CLI global: `npm install -g vercel`, lalu `vercel` dan `vercel --prod`.

Jawab pertanyaan wizard dengan pengaturan default (tidak ada framework/build). Setelah selesai, buka `https://<domain-vercel>/index.html` dan `https://<domain-vercel>/admin.html`.

> `config.js` ikut terunggah dan dapat dibaca publik — itu wajar karena hanya berisi URL, anon/public key, dan PIN tampilan. Jangan pernah menaruh kunci rahasia di file frontend mana pun.

---

## 6. Catatan Keamanan (Penting)

- **PIN guru hanya kunci tampilan di sisi browser.** PIN tersimpan sebagai teks biasa di `config.js` dan bisa dilihat siapa pun yang membuka halaman/source. Ini bukan autentikasi sungguhan.
- **Dashboard memakai anon key + RLS yang mengizinkan anon membaca/menulis.** Policy di `supabase_schema.sql` sengaja membuka `select`, `insert`, dan `update` untuk role `anon` (tanpa `delete`) agar game dan dashboard statis bisa berjalan tanpa server. Konsekuensinya, siapa pun yang mengetahui Project URL + anon/public key dapat mengakses REST API Supabase dan membaca/mengubah baris di `hasil_kuis` (misalnya lewat `curl`/PostgREST) meskipun tidak tahu PIN atau halaman admin. Ini trade-off yang disadari untuk penggunaan kelas/internal.
- **Jangan pernah menaruh `service_role` key atau secret lain** (misalnya di `config.js`, `index.html`, `admin.html`, atau variabel yang diekspos ke browser). Kunci itu melewati RLS dan dapat merusak seluruh database.
- **Jika butuh keamanan lebih kuat:** aktifkan Supabase Auth untuk guru, ubah policy RLS agar menulis hanya lewat Edge Function/server dengan verifikasi, batasi akses baca berdasarkan peran, dan jangan andalkan PIN di frontend. Untuk perlindungan tambahan sederhana, batasi penyalahgunaan dengan Supabase Rate Limiting / log audit.
- **Privasi data siswa:** data yang disimpan adalah nama, kelas, nomor absen, jawaban, dan nilai. Sesuaikan dengan kebijakan sekolah sebelum memakai project publik.

---

## 7. Format Data Singkat (`public.hasil_kuis`)

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id` | `bigint identity PK` | dibuat otomatis |
| `kunci` | `text unique not null` | hash `kunciOf(kelas, absen)`, dipakai untuk upsert & cegah pengulangan |
| `status` | `text not null default 'sedang'` | `sedang` / `selesai` |
| `nama`, `kelas`, `absen` | `text not null default ''` | identitas siswa |
| `benar`, `salah`, `skor`, `nilai` | `integer not null default 0` | rekap skor (nilai 0–100) |
| `mulai`, `selesai` | `timestamptz` | waktu ISO; `selesai` null saat masih `sedang` |
| `durasi_detik` | `integer not null default 0` | lama pengerjaan |
| `jawaban_1..5`, `hasil_1..5` | `text not null default ''` | jawaban siswa & status hasil per soal |
| `created_at` | `timestamptz not null default now()` | waktu baris dibuat |

Kebijakan RLS: `hasil_kuis_select_anon` (SELECT `using (true)`), `hasil_kuis_insert_anon` (INSERT `with check (true)`), `hasil_kuis_update_anon` (UPDATE `using (true) with check (true)`), semuanya untuk role `anon`.

---

## 8. Catatan Pengujian

Pengujian end-to-end dijalankan di browser (Chrome headless) memakai **server tiruan Supabase lokal** — bukan project Supabase asli — sehingga tidak ada data yang dikirim ke layanan sungguhan. Yang diverifikasi antara lain:

- Game: mode uji coba & online, 12 halaman (latar kanvas, SVG, tanpa gambar rusak, tanpa error runtime), validasi biodata, kunci ganda, klik ganda tombol mulai, urutan upsert progres → hasil akhir, retry saat gagal simpan, dan CDN tidak tersedia.
- Dashboard: PIN salah/benar/getar/toggle, sesi & kunci, config hilang/PIN kosong/placeholder, paginasi 1000 baris, 22 kolom + header sticky, badge, format durasi & waktu, escape XSS, filter/pencarian + ringkasan, state kosong/error + Coba Lagi dengan data lama tetap ada, ekspor CSV (BOM, CRLF, kutip, formula guard, nama file), serta tata letak mobile.
