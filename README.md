# TERLAHIR MANUSIA — Website

Website company profile & layanan web development **TERLAHIR MANUSIA**.

> Sebuah Karya Tetap Terlahir dari Manusia.

- Bahasa: Indonesia
- Kontak: WhatsApp 0899-8702-799 · wahidnazmudin@gmail.com
- Live (saat ini): https://wahidnazmudin.vercel.app

## Isi repo

```
terlahir-manusia-website/
├── index.html                  # Satu file website (HTML + CSS + JS)
├── assets/
│   └── images/
│       └── wahid-nazmudin.png  # Foto Wahid Nazmudin (Founder)
├── vercel.json                 # Config deploy Vercel (static)
├── netlify.toml                # Config deploy Netlify (static)
└── README.md
```

Website ini satu file statis — tidak ada build step, tidak ada database.
Foto founder dipakai di 2 tempat:

1. **Hero** — foto kecil menggantikan inisial "WN" di kartu `philosophy.ts`.
2. **Section Tentang** — kartu founder lengkap dengan nama & peran.

## Deploy (paling gampang: Vercel)

### Opsi A — Vercel (direkomendasikan)

1. Buat repo baru di GitHub, misal `terlahir-manusia-website`, lalu push repo ini:
   ```bash
   git remote add origin https://github.com/<username>/terlahir-manusia-website.git
   git push -u origin main
   ```
2. Buka [vercel.com/new](https://vercel.com/new) → **Import** repo tersebut.
3. Framework Preset: **Other**. Tidak perlu isi Build Command / Output Directory.
4. Klik **Deploy**. Selesai — setiap `git push` ke `main` otomatis deploy ulang.

> Kalau domain `wahidnazmudin.vercel.app` sudah dipakai project lama, hapus / ganti
> project lama itu dulu, atau hubungkan domain sendiri di Vercel → Settings → Domains.

### Opsi B — Netlify

1. Push repo ini ke GitHub seperti di atas.
2. Buka [app.netlify.com](https://app.netlify.com) → **Add new site → Import an existing project**.
3. Pilih repo ini, Build Command dikosongkan, Publish Directory: `.` (root).
4. Klik **Deploy**.

Bisa juga drag-and-drop: zip folder ini, lalu drop di Netlify Drop.

### Opsi C — GitHub Pages

1. Push repo ini ke GitHub.
2. Di repo → **Settings → Pages** → Source: **Deploy from a branch**.
3. Branch: `main`, folder: `/ (root)`. Save.
4. Website live di `https://<username>.github.io/terlahir-manusia-website/`.

## Jalankan lokal

```bash
# dari dalam folder repo ini
python3 -m http.server 8000
# lalu buka http://localhost:8000
```

Atau cukup buka `index.html` langsung di browser (form WhatsApp tetap jalan).

## Ganti foto

Timpa file ini dengan foto baru, **nama file tetap sama**:

```
assets/images/wahid-nazmudin.png
```

Foto tampil di hero dan di section Tentang. Ukuran ideal: portrait 686×772 atau
lebih besar, format PNG/JPG. Setelah ganti, commit + push — deploy ikut update.

## Edit konten

Semua teks ada di `index.html` — cari section-nya:

| Bagian | ID di `index.html` |
| --- | --- |
| Hero | `atas` |
| Tentang + foto founder | `tentang` |
| Layanan (6 layanan) | `layanan` |
| Portofolio | `portofolio` |
| Proses | `proses` |
| Paket / harga | `paket` |
| Testimoni | `testimoni` |
| FAQ | `faq` |
| Kontak & form konsultasi | `kontak` |

Harga di website memakai label "Mulai dari". Harga final tetap via konsultasi.
