# Two Colors, Fourteen Days

Website satu halaman untuk Marcelline. Semua ada di `index.html` (HTML+CSS+JS jadi satu file, nggak perlu build tool apa-apa).

## 1. Tambahin foto & video (bisa lebih dari satu per hari)

Sekarang tiap hari bisa punya banyak foto/video sekaligus — orang bisa geser (swipe) buat liat semuanya, dan tap buat buka tampilan penuh (lightbox), termasuk bisa swipe di lightbox-nya juga.

**Langkah-langkahnya:**

1. Taruh file foto/video di folder `assets/`. Nama bebas, tapi biar rapi disaranin pakai pola `day-01-1.jpg`, `day-01-2.jpg`, `day-01-3.mp4`, dst.
2. Buka `index.html`, cari bagian `const dayMedia = {` di dalam `<script>` (paling bawah file).
3. Tiap hari punya array-nya sendiri, contoh:

```js
const dayMedia = {
  "01": ["day-01-1.png", "day-01-2.png", "day-01-3.jpeg"],
  "02": ["day-02-1.jpg"],
  "03": [],
  ...
};
```

4. Tinggal isi array hari yang mau ditambahin filenya, urutan di array = urutan tampil. Kosongin array (`[]`) kalau belum ada foto — nanti otomatis muncul placeholder rapi, nggak akan error.

**Format yang didukung:**
- Foto: `.jpg` `.jpeg` `.png` `.webp`
- Video: `.mp4` `.webm` `.mov` — otomatis dikasih ikon play kecil di thumbnail, dan bisa diputer di lightbox waktu di-tap

## 2. Update hari 9–14 (10–15 Juli)

Cari komentar `<!-- DAY 9 -->` sampai `<!-- DAY 14 -->` di `index.html`. Tiap hari ada 3 bagian yang bisa diganti:

```html
<h3 class="day-title">Sedang Ditulis...</h3>
<p class="day-text">Halaman ini menunggu harinya dulu sebelum bisa diceritakan.</p>
```

Ganti jadi cerita beneran, dan hapus class `pending` di baris `<article class="day pending reveal">` (jadi `<article class="day reveal">` aja) biar nggak keliatan pudar lagi.

Hari 14 (15 Juli, hari perpisahan) sudah ada teks pembuka, tapi ganti sesuka lo begitu harinya tiba.

## 4. Tambahin lagu

Taruh file musiknya di `assets/song.mp3` (nama filenya harus persis `song.mp3`). Format lain kayak `.ogg` juga bisa asal ganti nama file & baris `src="assets/song.mp3"` di `index.html`.

Musiknya otomatis mulai begitu Marcelline scroll atau tap pertama kali di halaman (browser emang nggak ngizinin audio nyala sendiri tanpa ada interaksi dulu — ini batasan semua browser, bukan bug). Ada tombol kecil bulat di pojok kanan bawah buat pause/play manual kalau dia mau matiin.

Kalau file `song.mp3` belum ada, tombolnya tetap muncul tapi diem aja (nggak error, cuma nggak ada suara) — jadi aman kalau lo mau tes tampilan dulu sebelum nambahin lagu.

## 5. Deploy ke Vercel

Paling gampang, tanpa install apapun:

1. Buka https://vercel.com, login (bisa pakai akun GitHub/Google).
2. Klik "Add New" → "Project" → pilih "Deploy without Git" / drag & drop folder ini (folder `marcelline-site`, isinya `index.html` dan `assets/`).
3. Vercel otomatis detect ini static site, langsung klik Deploy.
4. Selesai — lo dapet link `namaproyek.vercel.app`. Bisa diganti nama domainnya di Project Settings → Domains.

Kalau mau update foto/teks setelah deploy: cukup drag & drop ulang foldernya ke Vercel (re-deploy), atau kalau connect ke GitHub, tinggal push perubahan dan Vercel auto-deploy.

### Alternatif via CLI (kalau lo lebih suka terminal)
```bash
npm i -g vercel
cd marcelline-site
vercel
```
Ikutin promptnya, pilih default semua, selesai.

## Warna & font (kalau mau di-tweak)

Semua warna ada di bagian atas `<style>`, di dalam `:root { ... }`:
- `--pink-bright` / `--pink-soft` → warna dia
- `--navy-deep` / `--navy-mid` / `--navy-line` → warna lo
- Font judul: Fraunces (serif), font body: Inter — bisa diganti di link Google Fonts kalau mau font lain.
