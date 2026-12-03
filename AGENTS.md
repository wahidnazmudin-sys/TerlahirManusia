# AGENTS.md — terlahir-manusia-website

Catatan kerja untuk agen yang mengerjakan repo ini. Repo website
TERLAHIR MANUSIA (company profile & layanan web development).
Bahasa utama: Indonesia. Pemilik: Wahid Nazmudin (BOS).

## Struktur file

```
terlahir-manusia-website/
├── index.html                  # Website siap deploy: FAQ 10 pertanyaan + animasi intro (commit 7dd7b0a)
├── index-with-intro.html       # Salinan identik index.html (sumber intro; jaga tetap sinkron)
├── CNAME                       # terlahirmanusia.my.id (untuk GitHub Pages)
├── README.md                   # Panduan deploy (Vercel / Netlify / GitHub Pages)
├── AGENTS.md                   # File ini
├── .gitignore                  # .DS_Store, Thumbs.db, *.zip, node_modules/
├── vercel.json                 # Config deploy Vercel (static)
├── netlify.toml                # Config deploy Netlify (static)
└── assets/
    ├── logo.png                # Logo TM intro (282×176, teroptimasi)
    ├── logo-header.png         # Logo TM header/footer (148×92)
    ├── favicon.png             # Favicon 64×64
    ├── apple-touch-icon.png    # Apple touch icon 180×180
    └── images/
        ├── wahid-nazmudin.webp # Foto founder halaman (hero + kartu founder Tentang)
        └── wahid-nazmudin.jpg  # Foto founder untuk og:image
```

- Tidak ada build step, tidak ada database, tidak ada framework.
- `assets/logo.png` sudah ter-commit (commit `7dd7b0a`, 30 Nov 2026) dan
  dipakai `index.html` untuk animasi intro.

## Situs live

- **Live:** https://terlahirmanusia.my.id (GitHub Pages, repo ini, branch `main`, folder root)
- **Domain:** terdaftar di DomainMurah. DNS di DomainMurah mengarah ke
  4 IP GitHub Pages: `185.199.108.153`, `185.199.109.153`,
  `185.199.110.153`, `185.199.111.153`; CNAME `www` →
  `wahidnazmudin-sys.github.io`.
- **Enforce HTTPS aktif** (terverifikasi 28 Nov 2026; http 301 ke https).
- Portofolio lama https://wahidnazmudin.vercel.app hanya referensi visual,
  bukan situs live saat ini.

## Animasi intro & status deploy — PENTING

- Animasi intro (layar charcoal, logo TM muncul, garis sage melebar, nama +
  tagline, progress bar, lalu tirai terangkat) **sudah menjadi isi
  `index.html`** sejak commit `7dd7b0a` (30 Nov 2026): isi
  `index-with-intro.html` disalin ke `index.html`, bersama FAQ baru
  10 pertanyaan dan `assets/logo.png`. `index-with-intro.html` dipertahankan
  sebagai salinan identik.
- BOS **sudah menyetujui** deploy FAQ baru + animasi intro ke live
  (30 Nov 2026 23:15, tugas kantor #22).
- **Deploy belum terjadi:** `git push` terhalang login GitHub — `gh` di VM
  ini belum login (dua kode device flow kedaluwarsa tanpa dipakai,
  30 Nov 2026). Remote `origin` sudah ditambahkan:
  `https://github.com/wahidnazmudin-sys/terlahir-manusia-website.git`.
- **Situs live masih versi lama:** FAQ 6 pertanyaan, tanpa intro
  (terverifikasi 2 Des 2026 07:30 WIB — HTTP 200, 716.180 byte,
  pertanyaan FAQ baru tidak ditemukan, 0 kemunculan "intro").
- Begitu BOS login GitHub (kode device baru): `git push -u origin main`,
  tunggu 1–3 menit, lalu verifikasi live mengikuti checklist di bawah
  (FAQ 10 pertanyaan tampil, intro tampil, ukuran ~720.030 byte).
- **Paket Komponen TM v1 diterapkan di repo (3 Des 2026 malam, atas
  persetujuan BOS 20:57; spek Web Design
  `~/workspace/custom-skills/terlahir-office/web-design/SPEK-TERAPKAN-PAKET-KOMPONEN-v1.md`):**
  chip fitur portofolio teks ink di sage-soft (kontras 13,74:1 terang /
  11,64:1 gelap), reveal bergerbang kelas `js` + transisi .28s
  cubic-bezier(.16,1,.3,1) (konten terlihat tanpa JS), font input form
  1rem, wa-float min-height 48px + sembunyi saat form fokus/terlihat,
  flag paket "Rekomendasi", validasi form (nama + jenis layanan wajib,
  error spesifik + aria-describedby, tanpa fallback "(belum diisi)"),
  state tombol/kartu (easing cubic-bezier(.2,0,0,1), :active, hover
  kartu -3px, indikator FAQ berputar, text-wrap balance/pretty), toggle
  tema manual (data-theme + localStorage `tm-theme`, anti-kedip).
  Token usulan `--sage-text-on-soft` TIDAK diterapkan (belum disetujui
  BOS). Terverifikasi lokal: diff kedua file kosong; screenshot
  320/360/768/1280 terang-gelap tanpa scroll horizontal; tanpa-JS dan
  reduced-motion konten utuh; keyboard/CTA/form lulus uji. Lab CWV
  (Lighthouse mobile, throttling simulasi): LCP 5,0 dtk, CLS 0, TBT
  10 ms — uji A/B tanpa intro memberi LCP sama, jadi penyebabnya bobot
  aset (HTML 709 KB berisi gambar base64 inline, foto founder 634 KB,
  logo intro 207 KB), bukan animasi intro; optimasi aset menunggu
  keputusan BOS/Web Design. **Belum live — menunggu push BOS** (push
  yang sama juga menerbitkan FAQ + intro tugas #22).
- **Optimasi aset diterapkan di repo (3 Des 2026 malam, persetujuan BOS
  21:06; spek Web Design SPEK-OPTIMASI-ASET-v1.md):** 4 gambar base64
  inline dieksternalisasi (favicon 64×64 3,6 KB, apple-touch-icon
  19 KB, logo header/footer 148×92 10,6 KB), logo intro di-resize
  282×176 (24 KB), foto founder WebP 686×1030 33 KB (lazy + dimensi
  eksplisit) + JPG 82 KB untuk og:image, outline fokus terang memakai
  token `--focus` sage-strong (5,01:1; gelap tetap #93a98e). HTML
  725.827 → 75.532 byte; total gambar halaman ±90 KB. Lighthouse
  mobile lab: Performance 69 → 98, LCP 5,0 → 1,8 dtk, FCP 1,8 dtk,
  CLS 0, TBT 0 ms (elemen LCP = H1 teks; preconnect font sudah ada,
  tanpa preload gambar). Tampilan terverifikasi tidak berubah
  (screenshot 360/1280 terang-gelap, intro & reduced-motion bersih).
  Zip repo terbaru diserahkan ke BOS untuk push sendiri; zip 21:05
  (commit 31a712a saja) jangan dipakai. **Live belum berubah sampai
  BOS push.**
- Perubahan konten (teks, harga, FAQ, foto) WAJIB diterapkan ke **kedua**
  file (`index.html` dan `index-with-intro.html`) supaya tidak ketinggalan.

## Aturan commit & AGENTS.md

- Commit yang mengubah fakta yang tertulis di `AGENTS.md` ini (status file,
  status deploy, struktur, aturan) **wajib menyertakan edit `AGENTS.md`
  dalam commit yang sama**, supaya catatan tidak tertinggal dari keadaan
  sebenarnya.

## Aturan konten (jangan dilanggar)

- Harga selalu berlabel **"Mulai dari"**: Starter Rp 2.000.000, Business
  Rp 4.500.000, Professional Rp 8.500.000, Custom Web Application
  Rp 15.000.000. Harga final tetap via konsultasi / penawaran tertulis.
- Domain & hosting adalah add-on (mulai Rp 750 rb/tahun), bukan termasuk paket.
- Jangan membuat testimoni, nama klien fiktif, atau rating palsu. Bagian
  testimoni jujur menampilkan "Testimoni klien sedang kami kumpulkan."
- Contoh proyek hanya yang nyata: CV AKMJ, Delta Cool Indo
  (deltacoolindo.com), Terlahir Manusia. Terlahir Finance dan Desa Bersih
  adalah konsep — tulis sebagai konsep, bukan proyek klien selesai.
- FAQ (section `#faq`, 10 pertanyaan) mengikuti draf Admin & CS
  (`~/workspace/terlahir-manusia-admin-cs/faq-update-untuk-web-dev-v1.md`).
- Ganti foto founder: timpa `assets/images/wahid-nazmudin.webp` (halaman)
  dan `assets/images/wahid-nazmudin.jpg` (og:image) dengan nama file yang
  sama (portrait, ideal 686×1030 atau lebih besar). Foto dipakai di hero,
  kartu founder Tentang, dan `og:image`.
- Jangan mengubah harga atau konten bisnis tanpa persetujuan BOS.

## Checklist deploy (GitHub Pages → terlahirmanusia.my.id)

Lakukan berurutan. Jangan ada langkah yang dilewati.

- [ ] 1. Perubahan sudah diterapkan ke `index.html` DAN
  `index-with-intro.html` (bila ada).
- [ ] 2. Jalankan lokal dan periksa: `python3 -m http.server 8000` dari
  folder repo, buka http://localhost:8000 — halaman termuat (200),
  foto founder tampil di hero dan Tentang, semua tautan wa.me memakai
  pesan konsultasi resmi.
- [ ] 3. Commit perubahan dengan pesan yang jelas (`git add` + `git commit`).
- [ ] 4. Push ke GitHub: `git push origin main` (remote
  `wahidnazmudin-sys/terlahir-manusia-website`, branch `main`).
- [ ] 5. GitHub → repo → **Settings → Pages**: Source "Deploy from a branch",
  branch `main`, folder `/ (root)`; Custom domain `terlahirmanusia.my.id`;
  pastikan **Enforce HTTPS** tercentang.
- [ ] 6. Tunggu deploy GitHub Pages selesai (biasanya 1–3 menit).
- [ ] 7. Buka https://terlahirmanusia.my.id — pastikan tampil versi baru
  (bukan cache: hard refresh / buka di tab samaran bila ragu).
- [ ] 8. Periksa cepat: hero + foto tampil, FAQ baru tampil, tombol WhatsApp
  membuka chat 0899-8702-799 dengan pesan terisi, tidak ada gambar rusak.
- [ ] 9. Laporkan ke Tama untuk BOS: apa yang berubah + hasil pengecekan
  di atas. Jangan klaim deploy berhasil sebelum langkah 7–8 terverifikasi.

## Jalankan lokal

```bash
# dari dalam folder repo ini
python3 -m http.server 8000
# lalu buka http://localhost:8000
```
