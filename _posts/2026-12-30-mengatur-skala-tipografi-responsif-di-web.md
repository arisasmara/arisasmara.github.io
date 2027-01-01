---
layout: post
title: Mengatur Skala Tipografi Responsif di Web
date: 2026-12-30
categories: [CSS]
tags: [tipografi, responsif, keterbacaan]
published: false
description: Skala tipografi yang terukur menjaga kenyamanan membaca di layar ponsel maupun monitor lebar tanpa memerlukan banyak aturan pemutus layar.
---

<p class="lead">Skala tipografi yang terukur menjaga kenyamanan membaca di layar ponsel maupun monitor lebar tanpa memerlukan banyak aturan pemutus layar.</p>

Dalam praktik penulisan editorial, Anda dapat menggunakan penanda <mark>sorotan kuning lembut</mark> untuk kata kunci penting, <ins>sisipan teks teal lembut</ins> untuk pembaruan informasi, serta <big>teks diperbesar</big> atau <small>catatan kecil (small)</small> sesuai kebutuhan hierarki bacaan. Gulir ke bagian bawah untuk mencoba tombol pengalih tema **Gelap / Terang** di sebelah kanan menu informasi.

---

## Hierarki Judul dari H2 hingga H6

Setiap tingkatan judul memiliki peran struktural yang jelas agar pembaca dapat memindai alur tulisan dengan cepat.

### Sub-Bagian Tingkat Tiga (Heading 3)

Digunakan untuk memecah pembahasan utama menjadi beberapa pokok pikiran yang lebih terfokus.

#### Penekanan Khusus Tingkat Empat (Heading 4)

Menggunakan ketebalan huruf `font-weight: 700` agar tetap tegas meskipun ukurannya mendekati teks paragraf utama.

##### Label Bagian Tingkat Lima (Heading 5)

Menggunakan huruf kapital dengan `letter-spacing: 0.05em` untuk sub-bagian ringkas.

###### Catatan Kecil Tingkat Enam (Heading 6)

Tingkatan terkecil dengan huruf kapital berjarak `0.06em` untuk keterangan tambahan atau catatan struktural.

## Daftar Poin dan Penomoran

- Menghormati pengaturan font bawaan peramban menggunakan `font-size: 100%`.
- Menggunakan fungsi `clamp()` berbasis `rem + vw` agar fitur perbesaran layar tetap berfungsi.
  - Sub-poin pertama di dalam daftar bersarang (*nested list*).
  - Sub-poin kedua dengan jarak vertikal yang tetap rapat.
- Membatasi lebar kontainer baca pada `max-width: 68ch` agar panjang baris tetap ideal.

1. Muat *reset stylesheet* di bagian paling atas berkas CSS.
2. Tetapkan skala huruf dasar pada elemen `body`.
3. Uji tampilan pada mode terang maupun mode gelap secara berkala.

## Kutipan (Blockquote)

> Elemen blockquote mewakili bagian yang dikutip dari sumber lain, dengan gaya teks miring dan garis batas kiri yang sejajar dengan daftar.
>
> <cite>Standar Hidup HTML</cite>

## Blok Kode dan Keluaran

Potongan kode multi-baris menggunakan `<pre><code>` dengan latar `var(--bg-surface)` dan garis tepi `1px solid var(--border-color)`, sedangkan contoh hasil keluaran memakai <samp>Teks berhasil dirender pada 16px–18px</samp>.

```css
body {
  background-color: var(--bg-page);
  color: var(--text-main);
  font-size: clamp(1rem, 0.95rem + 0.25vw, 1.125rem);
  line-height: 1.6;
}
```

## Gambar dan Keterangan (Figure)

<figure>
      <img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='800' height='360' viewBox='0 0 800 360'%3E%3Crect width='800' height='360' fill='%23f1f3f4'/%3E%3Crect x='140' y='70' width='130' height='220' rx='10' fill='%23fafafa' stroke='%239aa0a6' stroke-width='2'/%3E%3Crect x='160' y='95' width='70' height='12' rx='3' fill='%23202123'/%3E%3Crect x='160' y='120' width='90' height='8' rx='2' fill='%235f6368'/%3E%3Crect x='160' y='136' width='82' height='8' rx='2' fill='%235f6368'/%3E%3Crect x='160' y='152' width='88' height='8' rx='2' fill='%235f6368'/%3E%3Cpath d='M290 180h50m-10-10l10 10-10 10' fill='none' stroke='%235f6368' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'/%3E%3Crect x='360' y='55' width='300' height='250' rx='10' fill='%23fafafa' stroke='%239aa0a6' stroke-width='2'/%3E%3Crect x='390' y='85' width='160' height='16' rx='3' fill='%23202123'/%3E%3Crect x='390' y='118' width='240' height='10' rx='2' fill='%235f6368'/%3E%3Crect x='390' y='138' width='225' height='10' rx='2' fill='%235f6368'/%3E%3Crect x='390' y='158' width='235' height='10' rx='2' fill='%235f6368'/%3E%3Crect x='390' y='190' width='240' height='65' rx='4' fill='%23f1f3f4' stroke='%23e0e0e0' stroke-width='1.5'/%3E%3C/svg%3E" alt="Ilustrasi perbandingan skala tipografi responsif pada layar ponsel dan desktop" width="800" height="360">
      <figcaption>Perbandingan skala tipografi responsif menggunakan fungsi clamp() pada lebar layar ponsel dan desktop.</figcaption>
    </figure>

## Tabel Ringkasan Skala

<div class="table-wrap" markdown="1">

| Elemen | Ukuran Teks | Line-Height |
| --- | --- | --- |
| Paragraf (`p`) | 16px – 18px | 1.6 |
| Heading 1 (`h1`) | 28px – 42px | 1.15 |
| Heading 2 (`h2`) | 22px – 32px | 1.2 |
| Heading 3 (`h3`) | 19px – 24px | 1.25 |
| Heading 4 (`h4`) | 17px – 20px | 1.3 |
| Heading 5 (`h5`) | 14px – 16px | 1.35 |
| Heading 6 (`h6`) | 13px – 14px | 1.4 |

</div>
