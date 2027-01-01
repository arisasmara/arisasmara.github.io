# Asmara site project

Struktur Jekyll lokal untuk situs Azmara (rencana GitHub Pages: https://arisasmara.github.io).
Belum di-push ke repo mana pun.

Judul baku: **Azmara**
Deskripsi baku: "Diari daring, kode desain web, dan pengalaman kripto."

## Struktur

- `_config.yml`—judul, deskripsi, URL, permalink `/artikel/:title/`
- `_layouts/default.html`—kerangka dari template v11 (header, pencarian, drawer, footer, toggle tema)
- `_layouts/post.html`—artikel dengan breadcrumb dan tanggal
- `_layouts/page.html`—halaman biasa
- `_posts/`—artikel (contoh: tipografi responsif, 30 Des 2026)
- `index.html`—beranda, daftar artikel
- `arsip.html`, `kategori.html`, `tentang.md`, `kontak.html`—halaman utama
- `cari.html` + `search.json`—pencarian sisi klien
- `assets/css/azmara.css`—stylesheet template v11

## Menjalankan lokal

Butuh Ruby + Bundler:

```sh
bundle install
bundle exec jekyll serve
```

Lalu buka http://127.0.0.1:4000

## Catatan

- Formulir kontak masih contoh tampilan, belum terhubung layanan pengiriman.
- Halaman Tentang, Penafian, dan Kebijakan Privasi masih kerangka.
