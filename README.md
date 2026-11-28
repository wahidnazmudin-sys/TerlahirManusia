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

### Opsi C — GitHub Pages + domain sendiri (terlahirmanusia.my.id)

**1. Push & aktifkan Pages di GitHub**

1. Push repo ini ke GitHub (repo baru, misal `terlahir-manusia-website`).
2. Di repo → **Settings → Pages** → Source: **Deploy from a branch**.
3. Branch: `main`, folder: `/ (root)`. Save.
4. Di kolom **Custom domain**, isi: `terlahirmanusia.my.id` → Save.
   File `CNAME` berisi domain ini sudah ada di repo, jadi GitHub tidak akan
   menghapusnya saat deploy ulang.
5. Tunggu sampai muncul centang **DNS check successful**, lalu centang
   **Enforce HTTPS** (sertifikat gratis GitHub, biasanya jadi dalam
   beberapa menit–jam setelah DNS benar).

**2. Atur DNS di DomainMurah**

Login ke DomainMurah → cari domain `terlahirmanusia.my.id` → **DNS Management /
Kelola DNS**. Hapus record A lama yang mengarah ke IP DomainMurah, lalu buat:

| Type | Host / Name | Value |
| --- | --- | --- |
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| CNAME | `www` | `<username>.github.io` |

Ganti `<username>` dengan username GitHub BOS. Contoh: kalau username-nya
`wahidnazmudin`, isinya `wahidnazmudin.github.io` — tanpa `https://`, tanpa
garis miring di akhir.

> Catatan: saat dicek 28 Nov 2026, `terlahirmanusia.my.id` masih mengarah ke
> `198.18.43.59` (IP default DomainMurah). Itu yang harus diganti dengan
> 4 IP GitHub di atas. DNS bisa butuh sampai 24 jam untuk tersebar penuh,
> biasanya 15 menit–2 jam sudah bisa dibuka.

**3. Cek**

Buka https://terlahirmanusia.my.id — kalau masih muncul halaman lama /
parkir DomainMurah, DNS-nya belum tersebar. Cek di
[dnschecker.org](https://dnschecker.org/#A/terlahirmanusia.my.id),
harusnya muncul 4 IP GitHub di atas.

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
