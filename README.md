# Mekari Landing Page — Slicing Challenge

Proyek slicing landing page Mekari menggunakan React, TypeScript, dan Tailwind CSS. Dibuat sebagai bagian dari tantangan frontend slicing berbasis desain Figma.

Live demo: https://slicing-mekari-com-tailwinds-react.vercel.app/

---

## Tech Stack

- **React 19** — UI library
- **TypeScript** — type safety
- **Tailwind CSS v4** — utility-first styling
- **React Router v7** — client-side routing
- **Vite** — build tool & dev server

---

## Fitur

- Halaman utama (Home) dengan section: Navbar, Hero, Brand Bar, Solutions, Why Mekari, Ecosystem, Client Insights, FAQ, CTA, Footer
- Halaman detail produk (Product Detail) dengan section dinamis berdasarkan data produk
- Data tiap section dipisahkan ke folder `services/` agar komponen tetap bersih
- Routing berbasis React Router dengan halaman Home dan Product Detail
- Fully responsive

---

## Struktur Folder

```
src/
├── components/       # Komponen section yang dipakai di halaman Home
├── routes/           # Halaman: Home.tsx, ProductDetail.tsx
├── services/         # Data statis untuk tiap section
└── assets/           # Gambar (brand, product, testimonial, dll)
```

---

## Menjalankan Proyek

```bash
# Install dependencies
npm install

# Jalankan dev server
npm run dev

# Build untuk production
npm run build

# Preview hasil build
npm run preview
```

---

## Scripts

| Perintah | Keterangan |
|---|---|
| `npm run dev` | Jalankan development server |
| `npm run build` | Build production (type-check + vite build) |
| `npm run lint` | Jalankan ESLint |
| `npm run preview` | Preview hasil build lokal |
