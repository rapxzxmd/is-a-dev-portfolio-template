# Template Portofolio + Panduan Claim Subdomain is-a.dev

Template portofolio satu file dan panduan langkah demi langkah untuk mengajukan subdomain gratis `namamu.is-a.dev` dari layanan [is-a.dev](https://is-a.dev), sesuai aturan resminya.

> **Penting:** Panduan ini untuk **satu orang, satu subdomain, untuk portofolio pribadi yang asli**. Tidak ada jaminan pengajuanmu diterima — keputusan akhir ada di maintainer is-a.dev. Jangan dipakai untuk garap massal, multi-akun, komersial, atau phishing.

## Apa itu is-a.dev?

[is-a.dev](https://is-a.dev) adalah layanan gratis yang menyediakan subdomain `*.is-a.dev` untuk developer, misalnya `namamu.is-a.dev`. Subdomain diajukan lewat Pull Request ke repo [is-a-dev/register](https://github.com/is-a-dev/register) dan ditinjau manual oleh maintainer.

## Syarat resmi

Berdasarkan [Terms of Service is-a.dev](https://is-a.dev/terms) dan template Pull Request resminya, websitemu harus:

- [ ] Portofolio developer **pribadi** (terkait software development)
- [ ] **Non-komersial** — bukan untuk bisnis, jualan, atau menghasilkan uang
- [ ] Website **sudah jadi dan bisa dibuka** (bukan "Hello, world!", bukan halaman kosong, bukan template mentah tanpa diubah)
- [ ] **Satu subdomain per orang** — jangan mengajukan banyak subdomain / banyak akun
- [ ] Mematuhi [Terms of Service is-a.dev](https://is-a.dev/terms)
- [ ] Info kontak (email) yang cukup di file domain

Kalau websitemu belum jadi, selesaikan dulu sebelum mengajukan. Mengajukan website yang belum selesai adalah alasan penolakan yang paling umum.

## Langkah-langkah

### 1. Buat repo portofoliomu dari template ini

Klik tombol **Use this template** di repo ini, lalu buat repo baru dengan nama persis:

```
username.github.io
```

Ganti `username` dengan username GitHub kamu. Contoh: kalau username kamu `budi123`, nama reponya `budi123.github.io`. Repo harus **publik**.

> Kalau tombol template tidak ada, kamu juga bisa membuat repo publik baru bernama `username.github.io` lalu menyalin file `index.html` dari repo ini.

### 2. Edit index.html jadi portofolio aslimu

Buka `index.html` dan ganti semua placeholder:

- `Nama Kamu` → nama aslimu
- `Developer` → peran/judulmu (mis. "Web Developer")
- Bagian **Tentang**, **Proyek**, dan **Kontak** → isi dengan info dan proyek aslimu
- Link GitHub dan media sosial → link akunmu sendiri

Isi dengan konten asli tentang dirimu. Jangan biarkan placeholder, dan jangan meniru portofolio orang lain.

### 3. Aktifkan GitHub Pages

Di repo `username.github.io` kamu:

1. Buka **Settings → Pages**
2. Di bagian **Build and deployment**, pilih **Deploy from a branch**
3. Pilih branch `main` dan folder `/ (root)`, lalu **Save**
4. Tunggu beberapa menit, lalu buka `https://username.github.io` dan pastikan portofoliomu tampil

### 4. Fork repo is-a-dev/register

Buka [github.com/is-a-dev/register](https://github.com/is-a-dev/register), klik **Fork**, dan buat fork ke akunmu.

### 5. Buat file domains/namamu.json di fork kamu

Di fork kamu, buat file baru di folder `domains/` dengan nama subdomain yang kamu inginkan, misalnya `domains/namamu.json`. Isinya mengikuti format resmi (lihat juga file `contoh-domain.json` di repo ini):

```json
{
  "description": "Personal portfolio of Nama Kamu",
  "repo": "https://github.com/username",
  "owner": {
    "username": "username",
    "email": "emailkamu@example.com"
  },
  "record": {
    "CNAME": "username.github.io"
  }
}
```

Ganti:

- `namamu` (nama file) → subdomain yang kamu mau, huruf kecil, tanpa spasi
- `Nama Kamu` → nama aslimu
- `username` → username GitHub kamu (di semua tempat)
- `emailkamu@example.com` → email aktifmu

Pastikan JSON-nya valid (tanda koma dan kurung benar). Commit file ini, sebaiknya di branch baru kalau GitHub menawarkannya.

### 6. Buat Pull Request dan isi template-nya dengan jujur

Buat Pull Request dari fork kamu ke `is-a-dev/register` branch `main`. Judul contoh: `Add namamu.is-a.dev`.

Isi template PR yang muncul **sepenuhnya dan dengan jujur**:

- Centang kotak persyaratan hanya kalau memang benar untuk websitemu
- **Website Preview**: link websitemu yang sudah online, contoh `https://username.github.io`
- **Website Purpose**: jelaskan tujuan websitemu, misalnya portofolio pribadi

Jangan menghapus atau mengubah template PR — PR yang templatenya diubah akan gagal validasi otomatis.

### 7. Tunggu review maintainer

Review biasanya memakan waktu **beberapa jam sampai 3 hari**. Selama menunggu:

- Jangan membuat PR duplikat
- Kalau ada komentar dari bot/maintainer yang meminta perbaikan, perbaiki di branch yang sama
- Kalau ditolak, baca alasannya, perbaiki websitemu, baru ajukan lagi dengan benar

Setelah PR di-merge, subdomain `namamu.is-a.dev` akan aktif dan mengarah ke portofoliomu (propagasi DNS bisa memakan waktu).

## Peringatan

- **Tidak ada jaminan diterima.** Maintainer berhak menolak pengajuan yang tidak memenuhi syarat.
- **Jangan garap massal / multi-akun.** Satu orang hanya boleh punya satu subdomain. Pelanggaran bisa membuat semua subdomainmu dicabut.
- **Jangan pakai untuk komersial** (toko, jasa berbayar, iklan) — subdomain ini untuk portofolio pribadi non-komersial.
- **Jangan pakai untuk phishing, penipuan, atau konten berbahaya.** Selain melanggar ToS, itu juga melanggar hukum.
- Jaga websitemu tetap online dan sesuai syarat, supaya subdomainmu tidak dicabut saat pemeriksaan berkala.

## Isi repo ini

- `README.md` — panduan ini
- `index.html` — template portofolio satu file (HTML + CSS inline, tanpa aset eksternal)
- `contoh-domain.json` — contoh file `domains/namamu.json`

## Kredit

Panduan ini disusun berdasarkan aturan resmi [is-a.dev](https://is-a.dev), [Terms of Service](https://is-a.dev/terms), dan [dokumentasi is-a.dev](https://docs.is-a.dev). Template ini bukan bagian resmi dari is-a.dev.
