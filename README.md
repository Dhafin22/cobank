# COMA BANK

COMA BANK adalah aplikasi simulasi perbankan digital berbasis HTML, CSS, dan JavaScript. Seluruh saldo, rekening, dan transaksi di aplikasi ini bersifat virtual.

> **Peringatan:** COMA BANK bukan bank sungguhan, bukan penyedia jasa keuangan, dan tidak memproses pembayaran nyata. Jangan masukkan PIN, password, identitas, atau data rekening asli.

## Demo melalui GitHub Pages

Setelah repository dibuat sebagai **Public**:

1. Upload seluruh isi repository ini ke branch `main`.
2. Buka **Settings → Pages**.
3. Pada **Build and deployment**, pilih **Deploy from a branch** jika ingin memakai konfigurasi branch, atau gunakan workflow GitHub Actions yang disediakan.
4. Jika memakai workflow, buka **Settings → Pages**, lalu pilih **GitHub Actions** sebagai source.
5. Tunggu workflow `Deploy static site to GitHub Pages` selesai.
6. URL demo akan berbentuk `https://USERNAME.github.io/NAMA-REPOSITORY/`.

Workflow di `.github/workflows/pages.yml` mengunggah isi repository sebagai static site. Tidak diperlukan build step atau dependency Node.js.

## Menjalankan secara lokal

Buka `index.html` melalui browser. Untuk hasil yang lebih konsisten, jalankan static server lokal, misalnya:

```bash
python -m http.server 8000
```

Kemudian buka `http://localhost:8000`.

## Batasan dan keamanan

- Data aplikasi disimpan di browser/perangkat pengguna melalui mekanisme penyimpanan lokal. Data tidak tersinkron ke akun atau server pusat.
- Hash PIN/password di sisi browser bukan pengganti autentikasi server. Jangan gunakan credential asli.
- Saldo dan histori transaksi dapat dimodifikasi oleh pengguna yang menguasai browser/perangkat.
- Harga aset dan kurs menggunakan API publik pihak ketiga. Ketersediaan, akurasi, rate limit, dan kebijakan CORS mengikuti provider masing-masing.
- Pemindaian QR dapat memakai library jsQR yang dimuat dari CDN sebagai fallback. Fitur ini memerlukan koneksi jaringan ketika library belum tersedia.
- GitHub Pages hanya meng-host file statis; Pages tidak menyediakan database, backend transaksi, atau sistem autentikasi.
- Source code repository Public dapat dilihat dan disalin. Jangan commit API key, token, password, data pengguna, backup browser, atau file `.env`.

## Struktur

```text
.
├── index.html
├── README.md
├── SECURITY.md
├── .gitignore
└── .github/
    └── workflows/
        └── pages.yml
```

## Lisensi

Belum ada lisensi open-source yang disertakan. Repository Public membuat source code dapat dilihat, tetapi tidak otomatis memberi izin untuk menggunakan ulang, memodifikasi, atau mendistribusikannya. Tambahkan lisensi setelah pemilik menentukan ketentuannya.
