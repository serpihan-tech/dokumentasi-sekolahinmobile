# Dokumentasi Sekolahin Mobile

Dokumentasi pengguna **Sekolahin Mobile** dibangun dengan VitePress. Panduan
ini menjelaskan penggunaan aplikasi berdasarkan role pengguna:

| Role | Fokus utama |
| --- | --- |
| Wali Murid | Memantau kegiatan, kehadiran, tugas, nilai, rapor, dan komunikasi terkait anak |
| Admin | Mengelola data siswa, guru, kelas, keuangan, absensi, pengumuman, dan surat |
| Guru | Mengelola pembelajaran, absensi, tugas, nilai, monitoring, dan komunikasi |
| Siswa | Mengakses jadwal, materi, tugas, ujian, nilai, rapor, dan layanan BK |

Dokumentasi tersedia dalam format situs web dan PDF. File PDF hasil ekspor
tersimpan sebagai `dokumentasi-sekolahin-mobile.pdf`.

## Prasyarat

- Node.js dan npm
- Python 3 untuk membuat PDF
- Paket Python `beautifulsoup4`, `markdown`, dan `reportlab`

## Instalasi

Pasang dependensi VitePress dari root repository:

```bash
npm ci
```

Pasang dependensi Python untuk ekspor PDF:

```bash
python -m pip install beautifulsoup4 markdown reportlab
```

## Menjalankan Dokumentasi

Jalankan server pengembangan:

```bash
npm run docs:dev
```

Buka alamat yang ditampilkan VitePress di terminal. Secara default,
dokumentasi tersedia di `http://localhost:5173`.

Untuk membuat versi produksi:

```bash
npm run docs:build
```

Hasil build tersimpan di `.vitepress/dist`. Untuk melihat hasil build secara
lokal:

```bash
npm run docs:preview
```

## Membuat PDF

Pastikan font `Inter-Regular.ttf` dan `Inter-Bold.ttf` tersedia di
`docs/public/fonts`, lalu jalankan:

```bash
python generate_full_documentation_pdf.py
```

Script membaca halaman role dan modul dari `docs/index.md` serta
`docs/roles`, lalu menghasilkan `dokumentasi-sekolahin-mobile.pdf` di root
repository.

## Struktur Proyek

```text
.
├── .vitepress/
│   ├── config.mts          # Navigasi, sidebar, judul, dan tema
│   └── theme/              # Kustomisasi tampilan
├── docs/
│   ├── index.md            # Halaman beranda dan daftar role
│   ├── public/
│   │   ├── fonts/          # Font untuk PDF
│   │   ├── images/         # Gambar dokumentasi
│   │   └── logo.jpeg
│   └── roles/
│       ├── admin.md        # Ringkasan role Admin
│       ├── admin/          # Modul role Admin
│       ├── guru.md         # Ringkasan role Guru
│       ├── guru/           # Modul role Guru
│       ├── siswa.md        # Ringkasan role Siswa
│       ├── siswa/          # Modul role Siswa
│       ├── wali-murid.md   # Ringkasan role Wali Murid
│       └── wali-murid/     # Modul role Wali Murid
├── generate_full_documentation_pdf.py
├── dokumentasi-sekolahin-mobile.pdf
└── package.json
```

## Menambah atau Mengubah Dokumentasi

1. Tambahkan atau ubah halaman Markdown di `docs/roles/<role>/`.
2. Tambahkan tautan modul pada halaman ringkasan role di
   `docs/roles/<role>.md`.
3. Tambahkan role baru pada fitur beranda di `docs/index.md` agar ikut
   diproses saat membuat PDF.
4. Perbarui navigasi dan sidebar pada `.vitepress/config.mts`.
5. Simpan gambar di `docs/public/images/<role>/<modul>/` dan gunakan URL
   seperti `/images/<role>/<modul>/nama-gambar.png`.
6. Jalankan `npm run docs:build` untuk memeriksa seluruh tautan dan halaman.

Jika sebuah modul memiliki subhalaman, tambahkan tautannya di bagian
`## Halaman` pada halaman modul tersebut agar subhalaman ikut dimasukkan ke
PDF. Seluruh file Markdown di `docs/roles` harus terhubung melalui halaman
role atau bagian tersebut.
