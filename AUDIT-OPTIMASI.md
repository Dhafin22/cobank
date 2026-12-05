# COMA BANK — Laporan Audit & Optimasi

Tanggal pemeriksaan: 6 Desember 2026  
File: `Index.html`  
Jenis aplikasi: simulasi perbankan lokal berbasis HTML/CSS/JavaScript (single-file SPA)

## Ringkasan

Struktur aplikasi dipertahankan. Tidak ada perubahan pada daftar route utama, pola `PAGES`/`renderPage`, mekanisme navigasi, atau alur inti transaksi. Patch berfokus pada aksesibilitas form dan insight keuangan lokal yang dapat dijelaskan.

**Status:** pemeriksaan sintaks dan smoke test browser lulus pada cakupan yang tercantum di bawah. Ini bukan penetration test, bukan validasi seluruh integrasi jaringan, dan bukan sertifikasi aplikasi perbankan.

## Perubahan yang diterapkan

1. **Label dan nama aksesibel untuk form** — saat route dirender, kontrol yang memiliki label visual tetapi belum terhubung akan dihubungkan melalui `label[for]`. Kontrol yang tidak memiliki label eksplisit memperoleh `aria-label` yang sesuai. Penanganan ini juga diterapkan kembali ketika form kalkulator berubah tab.
2. **Insight Pintar di Statistik** — menampilkan ringkasan rule-based berdasarkan transaksi berhasil, seperti kategori pengeluaran dominan, pengeluaran yang melebihi pemasukan, atau rasio pengeluaran terhadap pemasukan. Perhitungan berjalan di perangkat dan tidak mengirim riwayat transaksi ke layanan AI cloud.
3. **Nama aksesibel pemilih gambar QR** — input file tersembunyi diberi nama aksesibel agar lebih mudah dikenali teknologi bantu.
4. **Versi aplikasi** — dinaikkan menjadi `2.5.1` untuk menandai patch ini.

## Hasil pengujian ulang

| Pemeriksaan | Hasil |
|---|---|
| Parse JavaScript dengan Node.js | Lulus, tidak ada syntax error |
| Onboarding → registrasi → pembuatan PIN → Beranda | Lulus pada Chromium headless |
| Render route SPA non-crypto | 30 route diuji, tidak ada route error |
| JavaScript runtime exception | 0 pada sesi uji |
| Console error | 0 pada sesi uji |
| Kontrol form tanpa nama aksesibel | 0 ditemukan setelah patch pada route yang diuji |
| Horizontal overflow pada 320, 360, 375, 393, 430 px | Tidak ditemukan pada `#app` dan `#pageContainer` |
| Insight lokal | Lulus; kategori dominan dan persentase dihitung sesuai data uji |
| Mutasi transaksi simulasi | Lulus; saldo berkurang sesuai nominal plus biaya simulasi dan ledger bertambah |

**Batasan harness:** test browser memakai shim `localStorage` in-memory dan stub Web Locks agar alur aplikasi dapat disimulasikan dalam konteks pengujian. IndexedDB, kamera fisik, QR scanner perangkat, dan API market eksternal tidak diverifikasi secara end-to-end. Karena itu hasil tersebut tidak boleh ditafsirkan sebagai bukti kompatibilitas di semua perangkat Android.

## Kritik yang paling mungkin muncul dari pengguna

Ini prediksi berdasarkan karakteristik kode dan alur aplikasi, bukan hasil survei pengguna sungguhan.

1. **Kepercayaan dan privasi.** Tampilan menyerupai bank nyata, sedangkan saldo, rekening, dan transaksi adalah simulasi. Data profil dan state aplikasi disimpan di browser; hash PIN/password tidak berarti seluruh data lokal terenkripsi.
2. **Ekspektasi fitur.** Pengguna dapat mengira transfer, QRIS, pembayaran, deposito, pinjaman, atau investasi benar-benar tersambung ke institusi keuangan. Disclaimer sudah ada, tetapi perlu tetap terlihat pada titik-titik transaksi penting.
3. **Kompatibilitas transaksi.** Penulisan transaksi memakai Web Locks untuk mencegah race antar-tab. Pada browser/WebView yang tidak menyediakan API tersebut, transaksi sengaja diblokir demi mencegah saldo ganda atau state tertimpa.
4. **QR dan koneksi.** Browser modern dapat menggunakan `BarcodeDetector`; fallback `jsQR` dimuat dari CDN. Jika browser tidak mendukung API native dan koneksi/CDN gagal, pemindaian gambar dapat gagal dan pengguna harus memasukkan kode manual.
5. **Harga aset dan ketergantungan API.** Data market bergantung pada provider eksternal. Rate limit, CORS, gangguan jaringan, atau keterlambatan provider dapat membuat harga/grafik terlambat atau memakai cache.
6. **Kompleksitas fitur.** Banyaknya menu layanan, pengelolaan rekening, simulasi keuangan, dan investasi dapat terasa padat bagi pengguna baru. Pengelompokan dan penjelasan konteks perlu dijaga konsisten.
7. **Pemulihan data.** LocalStorage dan IndexedDB membantu persistensi, tetapi bukan backup server. Penghapusan data browser, pembersihan storage, atau uninstall dapat menyebabkan data hilang.

## Risiko arsitektur yang tidak diubah

- **Bukan sistem perbankan produksi.** Tidak ada backend otoritatif untuk autentikasi, saldo, ledger, otorisasi, settlement, atau rekonsiliasi. Saldo dan transaksi di sisi klien dapat diubah oleh pemilik perangkat melalui developer tools atau modifikasi storage.
- **PBKDF2 bukan pengganti backend.** Kode memakai PBKDF2-HMAC-SHA256 dengan 600.000 iterasi dan salt per akun untuk hash kredensial. Ini memperbaiki penyimpanan hash, tetapi tidak mengamankan seluruh state simulasi atau mencegah manipulasi client-side.
- **Belum ada AI generatif.** Insight Pintar yang ditambahkan adalah analisis lokal berbasis aturan yang deterministik. Untuk AI generatif yang sebenarnya diperlukan backend/proxy aman; API key tidak boleh ditanam di HTML/JavaScript klien.
- **Single-file SPA cukup besar.** Memudahkan distribusi satu file, tetapi menyulitkan pemeliharaan, unit test, dan pengembangan paralel. Pemecahan modul sebaiknya menjadi tahap terpisah setelah kebutuhan menjaga distribusi single-file diputuskan.

## Rekomendasi prioritas berikutnya

### P0 — sebelum dipakai di luar simulasi

- Pertahankan label simulasi pada onboarding, detail transaksi, bukti pembayaran, dan halaman investasi.
- Jangan meminta atau menyimpan password, PIN, nomor rekening, atau data pribadi asli.
- Jika akan menjadi layanan sungguhan, bangun backend dengan autentikasi server, otorisasi per transaksi, ledger immutable, idempotency key, audit log, rate limiting, dan validasi saldo atomik.

### P1 — kualitas aplikasi simulasi

- Tambahkan pemeriksaan kompatibilitas Web Locks saat aplikasi mulai dan tampilkan instruksi yang jelas jika browser tidak mendukungnya.
- Sediakan export/import backup terenkripsi untuk data demo, dengan verifikasi integritas dan peringatan bahwa backup dapat berisi informasi sensitif.
- Bundel library QR secara lokal bila ingin pemindaian gambar tetap berjalan offline; tinjau lisensi dependency sebelum membundel.
- Tambahkan automated test untuk PIN salah/lockout, transaksi ganda, saldo tidak cukup, tab bersamaan, kegagalan storage, pemulihan sesi, dan migrasi versi data.
- Uji perangkat fisik Android pada Chrome dan WebView, termasuk mode file lokal, kamera, safe-area, rotasi, serta kondisi jaringan buruk.

### P2 — pengalaman dan pemeliharaan

- Evaluasi ulang hierarki menu dan onboarding dengan pengujian pengguna; utamakan tugas inti sebelum menambah fitur.
- Pisahkan JavaScript menjadi modul dan buat test unit untuk perhitungan biaya, transfer, deposito, dan klasifikasi arus kas; hasil build tetap dapat digabung menjadi satu HTML jika distribusi single-file wajib dipertahankan.
- Tambahkan monitoring lokal yang tidak mengumpulkan data pribadi untuk mencatat error UI dan kegagalan integrasi API.

