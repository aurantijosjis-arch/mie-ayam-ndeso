---
name: "Mie Ayam Ndeso Design System"
description: "Sistem desain kuliner Nusantara modern yang mewah, hangat, dan profesional dengan palet Forest Teal dan Copper Spice."
---

## Overview

**Mie Ayam Ndeso** memadukan kehangatan kuliner Nusantara autentik dengan estetika editorial modern yang mewah dan profesional. Antarmuka dirancang agar terasa bersih, mudah dibaca, dan menggugah selera bagi pembeli, sekaligus sigap, kontras tinggi, dan terstruktur rapi bagi pengelola kasir dan dapur di halaman admin.

Gaya desain ini mengedepankan **Editorial Luxury Minimalism**: ruang napas yang lega, fotografi hidangan sebagai pusat perhatian, tipografi serif berkarakter untuk judul, dan kartu menu lembut dengan animasi mikro yang halus dan responsif.

## Colors

Palet warna menggunakan **Forest Teal** (`#003441` / `#0F4C5C`) sebagai warna utama yang memberikan kesan profesional, bersih, dan premium, dipadukan dengan **Copper Spice** (`#994700` / `#B85D19`) sebagai aksen hangat yang membangkitkan selera makan. Latar belakang menggunakan **Mist Cream** (`#F8FAF9`) yang nyaman di mata.

- **Primary:** Warna utama merek untuk tombol CTA utama, status aktif, dan elemen navigasi penting.
- **Secondary (Copper Spice):** Aksen hangat untuk badge terlaris, penanda promo, dan tombol tambah keranjang.
- **Success & Warning:** Warna semantik khusus status pesanan (Selesai / Dimasak / Menunggu).

```yaml
colors:
  success: "#15803D"
  on-success: "#FFFFFF"
  success-container: "#DCFCE7"
  on-success-container: "#14532D"
  warning: "#B45309"
  on-warning: "#FFFFFF"
  warning-container: "#FEF3C7"
  on-warning-container: "#78350F"
  light:
    primary: "#003441"
    on-primary: "#FFFFFF"
    primary-container: "#0F4C5C"
    on-primary-container: "#87BBCE"
    secondary: "#994700"
    on-secondary: "#FFFFFF"
    secondary-container: "#FD934C"
    on-secondary-container: "#6C3000"
    tertiary: "#482700"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#623D13"
    on-tertiary-container: "#DDA975"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#F8FAF9"
    on-background: "#191C1C"
    surface: "#F8FAF9"
    surface-dim: "#D8DADA"
    surface-bright: "#F8FAF9"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F2F4F3"
    surface-container: "#ECEEED"
    surface-container-high: "#E6E9E8"
    surface-container-highest: "#E1E3E2"
    on-surface: "#191C1C"
    surface-variant: "#DCE4E7"
    on-surface-variant: "#40484B"
    outline: "#70787C"
    outline-variant: "#C0C8CB"
    inverse-surface: "#2E3131"
    inverse-on-surface: "#EFF1F0"
    inverse-primary: "#9ACEE1"
  dark:
    primary: "#9ACEE1"
    on-primary: "#003542"
    primary-container: "#0F4C5C"
    on-primary-container: "#87BBCE"
    secondary: "#FFB68B"
    on-secondary: "#522300"
    secondary-container: "#9D4900"
    on-secondary-container: "#FFD4BC"
    tertiary: "#F3BC87"
    on-tertiary: "#492901"
    tertiary-container: "#623D13"
    on-tertiary-container: "#DDA975"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#111414"
    on-background: "#E1E3E2"
    surface: "#111414"
    surface-dim: "#111414"
    surface-bright: "#363A39"
    surface-container-lowest: "#0B0F0F"
    surface-container-low: "#191C1C"
    surface-container: "#1D2020"
    surface-container-high: "#272B2A"
    surface-container-highest: "#323535"
    on-surface: "#E1E3E2"
    surface-variant: "#40484B"
    on-surface-variant: "#C0C8CB"
    outline: "#8A9295"
    outline-variant: "#40484B"
    inverse-surface: "#E1E3E2"
    inverse-on-surface: "#2E3131"
    inverse-primary: "#306576"
```

## Typography

Sistem tipografi memadukan **Playfair Display** untuk judul editorial yang berkelas, **Raleway** untuk teks antarmuka dan deskripsi menu yang bersih, serta **Red Hat Mono** untuk harga, nomor pesanan, dan angka tabular pada kasir admin.

```yaml
typography:
  display-lg:
    fontFamily: "Playfair Display"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 56px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Playfair Display"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 40px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Playfair Display"
    fontSize: 34px
    fontWeight: 700
    lineHeight: 42px
    letterSpacing: -0.25px
  headline-lg-mobile:
    fontFamily: "Playfair Display"
    fontSize: 26px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: 0px
  headline-md:
    fontFamily: "Playfair Display"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Raleway"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Raleway"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0.1px
  body-lg:
    fontFamily: "Raleway"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0.15px
  body-md:
    fontFamily: "Raleway"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 21px
    letterSpacing: 0.15px
  label-lg:
    fontFamily: "Raleway"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.25px
  label-sm:
    fontFamily: "Raleway"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.4px
  mono-md:
    fontFamily: "Red Hat Mono"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "Red Hat Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

Tata letak menggunakan grid 12 kolom dengan lebar maksimal `1280px` pada desktop dan grid responsif 1–2 kolom pada perangkat seluler. Skala jarak berbasis kelipatan `4px` dan `8px` menjaga ritme visual yang konsisten antara kartu menu, bagian halaman, dan tabel pesanan admin.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 56px
  page-margin: 24px
```

## Elevation & Depth

Hierarki visual mengandalkan **Tonal Layers** (perbedaan halus antara `surface`, `surface-container-lowest`, dan `surface-container-low`) dipadukan dengan garis tepi tipis (`outline-variant`) serta bayangan ambient lembut saat kartu disorot (*hover*). Hindari bayangan tebal yang kasar.

## Shapes

Bahasa bentuk menggunakan sudut lembut editorial (`16px`) untuk kartu menu dan panel ringkasan, `12px` untuk input formulir dan item ringkas, serta bentuk pil penuh (`9999px`) untuk tombol aksi utama dan chip kategori agar terasa ramah namun tetap presisi.

```yaml
rounded:
  sm: 6px
  DEFAULT: 12px
  md: 16px
  lg: 20px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Animasi dirancang terasa hidup, mewah, dan mulus tanpa mengganggu kecepatan transaksi. Kartu menu muncul dengan efek *staggered fade-up*, gambar hidangan melakukan *subtle zoom* saat disentuh kursor, dan notifikasi pesanan baru di halaman admin memicu efek *pulse* halus disertai sinyal suara otomatis. Hanya properti `transform`, `opacity`, dan warna yang dianimasikan.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  card-hover:
    duration: 280ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-enter:
    duration: 320ms
    delay: 0ms
    timingFunction: cubic-bezier(0.16, 1, 0.3, 1)
```

## Voice & Content Strategy

- **Nada bicara:** Ramah, hangat, menggugah selera untuk halaman pembeli ("Selamat Datang di Mie Ayam Ndeso"); ringkas, tegas, dan operasional untuk halaman admin ("Pesanan Baru Masuk").
- **Label tombol:** Gunakan kata kerja yang jelas hasilnya seperti `Tambah ke Keranjang`, `Kirim Pesanan`, `Masuk ke Dashboard`, atau `Tandai Selesai`.
- **Format angka & mata uang:** Gunakan format Rupiah Indonesia standar (`Rp 22.000`) dengan perataan `tabular-nums`.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
