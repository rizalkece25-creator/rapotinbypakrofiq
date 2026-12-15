# Rapotin by Pak Rofiq — frontend Vercel + database Apps Script

- `apps-script/Code.gs` : backend Apps Script (data tetap di Spreadsheet, logika & password sama seperti sebelumnya)
- `public/`             : halaman (index.html, style.css, app.js) dihosting Vercel
- `api/rpc.js`          : proxy Vercel -> Apps Script

## 1. Apps Script
1. Buka proyek Apps Script lama. Ganti isi `Code.gs` dengan `apps-script/Code.gs`. Hapus file `index`, `stylesheet`, `javascript` (HTML) karena tidak dipakai lagi.
2. Jalankan sekali `aturApiKey('string-acak-panjang')` dari editor.
3. Deploy > Manage deployments > Edit (ikon pensil) > Version: New version > Deploy.
   Pengaturan: Execute as **Me**, Who has access **Anyone**. Salin URL `/exec`.
   (Jika membuat deployment baru, URL berubah.)

## 2. Vercel
1. Upload folder ini ke GitHub, import di Vercel (tanpa build command).
2. Environment Variables: `APPS_SCRIPT_URL` (URL /exec) dan `APPS_SCRIPT_KEY` (kunci yang sama dengan langkah 1.2).
3. Deploy.

Fungsi admin (aturPasswordSiswa, aturPasswordGuru, bersihkanCache, cekFoto) tetap dijalankan dari editor Apps Script.
