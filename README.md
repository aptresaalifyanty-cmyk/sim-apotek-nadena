# SIM APOTEK NADENA – Basic

Aplikasi web React + Vite yang terhubung ke Supabase. Fitur awal: login, dashboard ringkas, data obat, dan pencatatan stok masuk per batch.

## Penting
Paket ini adalah versi awal untuk uji coba. Belum siap digunakan untuk transaksi apotek nyata. Stok keluar, FEFO otomatis, pembelian, penjualan, laporan, audit trail, dan kebijakan hak akses per peran belum selesai. Jangan masukkan data pasien atau data operasional sensitif sebelum pengamanan dan pengujian selesai.

## Menyiapkan koneksi Supabase
1. Ekstrak ZIP ini di komputer.
2. Salin file `.env.example`, lalu ubah namanya menjadi `.env`.
3. Buka `.env` menggunakan Notepad.
4. Isi `VITE_SUPABASE_URL` dengan Project URL Supabase.
5. Isi `VITE_SUPABASE_ANON_KEY` dengan Publishable Key Supabase (`sb_publishable_...`). Jangan gunakan Secret Key atau service_role.
6. Simpan file.

## Menjalankan di komputer
Perlu Node.js versi 20 atau lebih baru.

```bash
npm install
npm run dev
```

Buka alamat lokal yang ditampilkan Vite.

## Build
```bash
npm run build
```
Hasil build ada di folder `dist` dan dapat di-host pada layanan static hosting seperti Cloudflare Pages.

## Catatan database
Aplikasi ini menggunakan tabel yang dibuat melalui SQL Editor Supabase. RLS perlu ditinjau lebih lanjut sebelum aplikasi dipakai sungguhan. Kebijakan SQL awal yang dibuat sebelumnya mengizinkan semua pengguna yang login mengakses tabel operasional; jangan gunakan untuk data sensitif atau multi-pengguna tanpa pembatasan peran.
