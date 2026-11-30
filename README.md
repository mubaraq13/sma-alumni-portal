# SMA Alumni Portal

Portal alumni SMA dengan fitur pendaftaran, profil alumni, galeri kegiatan, majalah digital, dan peta distribusi alumni berbasis Next.js 15.

## Fitur Utama

### Halaman Publik
- **Beranda** - Landing page dengan informasi singkat portal
- **Berita & Artikel** - Berita dan artikel terbaru dari alumni
- **Kegiatan** - Dokumentasi kegiatan alumni
- **Prestasi** - Prestasi siswa dan alumni
- **Acara** - Jadwal acara dan reuni
- **Majalah Digital** - Baca majalah alumni secara online
- **Informasi** - Informasi umum tentang sekolah dan alumni
- **Penelusuran Alumni** - Cari dan filter alumni berdasarkan kriteria
- **Jumlah Alumni** - Statistik dan distribusi alumni

### Halaman Alumni
- **Dashboard Alumni** - Kelola profil dan data pribadi
- **Profil** - Edit informasi profil alumni

### Admin Panel
- **Kelola Alumni** - CRUD data alumni
- **Kelola Konten** - Manajemen berita, kegiatan, prestasi, acara
- **Kelola Majalah** - Upload dan kelola majalah digital
- **Kelola Pengurus** - Kelola data pengurus alumni

## Struktur Proyek

```
sma-alumni-portal/
├── public/                 # Asset statis (gambar, ikon)
├── src/
│   ├── actions/            # Server Actions untuk mutations
│   │   ├── auth.ts         # Autentikasi
│   │   ├── contents.ts     # CRUD konten
│   │   ├── leaders.ts      # CRUD pengurus
│   │   ├── magazines.ts    # CRUD majalah
│   │   └── profile.ts      # Profil alumni
│   ├── app/
│   │   ├── (auth)/         # Halaman autentikasi
│   │   │   ├── login/      # Login page
│   │   │   └── register/   # Register page
│   │   ├── (public)/       # Halaman publik
│   │   │   ├── acara/      # Halaman acara
│   │   │   ├── berita/     # Halaman berita
│   │   │   ├── informasi/  # Halaman informasi
│   │   │   ├── kegiatan/   # Halaman kegiatan
│   │   │   ├── konten/     # Detail konten dinamis [slug]
│   │   │   ├── majalah/    # Halaman majalah
│   │   │   ├── prestasi/   # Halaman prestasi
│   │   │   └── ...
│   │   ├── admin/          # Admin panel
│   │   │   ├── alumni/     # Kelola alumni
│   │   │   ├── konten/     # Kelola konten
│   │   │   ├── majalah/    # Kelola majalah
│   │   │   └── pengurus/   # Kelola pengurus
│   │   ├── alumni/         # Halaman alumni
│   │   │   ├── profil/     # Profil alumni
│   │   │   └── page.tsx    # Dashboard alumni
│   │   └── auth/           # Auth callback route
│   ├── components/
│   │   ├── dashboard/      # Komponen admin
│   │   ├── maps/           # Komponen peta alumni
│   │   ├── public/         # Komponen publik
│   │   └── ui/             # Komponen UI (shadcn/ui)
│   ├── lib/                # Utility functions
│   │   └── indonesia-coords.ts
│   └── types/              # TypeScript types
│       └── database.ts
├── .env.local              # Environment variables
├── components.json         # shadcn/ui config
├── next.config.ts          # Next.js config
├── postcss.config.mjs      # PostCSS config
└── package.json
```

## Tech Stack

- **Framework:** Next.js 15 (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS
- **UI Components:** shadcn/ui
- **Database:** (Configure sesuai kebutuhan)
- **Authentication:** NextAuth.js / Custom Auth

## Menjalankan Development Server

```bash
npm run dev
```

Buka [http://localhost:3000](http://localhost:3000) di browser.

## Deploy

Deploy ke Vercel atau platform pilihan:

```bash
# Vercel (recommended)
vercel deploy

# Atau build production
npm run build
npm start
```

## Lisensi

MIT