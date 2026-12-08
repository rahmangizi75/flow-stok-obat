# Flow Stok Obat

Aplikasi web sederhana untuk mencatat alur stok vitamin dan susu program gizi di tingkat puskesmas: barang masuk, barang keluar, sisa stok, dan peringatan kedaluwarsa.

## Fitur

- **Posisi stok**: sisa stok per barang, status (cukup, perlu permintaan, habis), dan sisa per batch.
- **Catat masuk / keluar**: barang keluar diambil per batch dengan urutan kedaluwarsa terdekat lebih dulu (FEFO).
- **Distribusi ke pustu**: pilih nama pustu dari daftar yang dikelola di tab Daftar barang.
- **Riwayat**: filter per barang, bulan, dan kata kunci; transaksi bisa diubah atau dihapus; unduh CSV.
- **Rekap bulanan**: stok awal, masuk, keluar, ke pustu, sisa akhir; unduh CSV atau salin ke Excel/Word.
- **Peringatan**: stok di bawah minimum dan batch yang kedaluwarsa dalam 90 hari.

## Barang bawaan

Vitamin Sirup Lytacur, Suplemen Stimuno, Suplemen ASI Herbasimor, Susu SGM Optigrow PMK, Susu Ibu Hamil Mamavita. Daftar barang bisa ditambah atau diubah di aplikasi.

## Cara memakai

Aplikasi ini satu berkas `index.html` tanpa proses build.

Penyimpanan data memakai layanan basis data Artifact di claude.ai (`window.claude.use('db')`). Jika `index.html` dibuka langsung di browser atau di GitHub Pages, tampilan tetap berjalan tetapi data **tidak tersimpan**. Untuk dipakai di luar claude.ai, bagian penyimpanan (fungsi `put`, `del`, `savePustu`, dan bagian *connect* di akhir skrip) perlu diganti dengan penyimpanan lain, misalnya `localStorage` atau server sendiri.

Stok yang sudah ada di gudang saat mulai memakai aplikasi dicatat sebagai **Barang masuk** dengan asal "Stok awal".
