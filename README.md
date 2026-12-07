# Bioskop Layar Mas

Aplikasi loket tiket bioskop. Setiap pembelian disimpan sebagai **nota JSON** di Cloud Object Storage S3 (RustFS), sehingga semua replika membaca data yang sama.
Bilah atas menampilkan nama replika (hostname container) yang melayani permintaan.

## Kebutuhan
- Node.js 20 atau lebih baru
- Object Storage S3 (RustFS) dengan bucket **tiket-nota**

## Konfigurasi
Semua pengaturan ada di file `.env`.

## Menjalankan tanpa Docker
```
npm install
npm start
```
Aplikasi berjalan di port **3001**. Endpoint cek kesehatan: `/health`.

## Tugas
Repository ini **belum memiliki Dockerfile** dan **konfigurasinya belum benar**.
Perbaiki konfigurasi, tulis Dockerfile, lalu jalankan aplikasi sebagai container.
