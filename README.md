# Pembuat Tier List

Aplikasi tier list ringan berbasis HTML, CSS, dan JavaScript murni. Semua proses berjalan langsung di browser tanpa backend atau dependensi build.

![Screenshot Pembuat Tier List](docs/screenshot.png)

## Fitur

- Menambahkan banyak gambar dari perangkat atau dengan drag-and-drop.
- Menyusun gambar ke baris S, A, B, C, dan D dengan drag-and-drop.
- Menambah, menghapus, mengubah nama, mengganti warna, serta mengurutkan baris.
- Memberi label, crop, zoom, dan mengatur posisi gambar.
- Mode terang dan gelap.
- Ekspor project ke JSON dan impor kembali pada waktu lain.
- Menyimpan hasil tier list sebagai PNG.
- Tampilan responsif untuk desktop dan perangkat mobile.

## Cara menjalankan

Tidak ada instalasi atau proses build yang diperlukan.

1. Buka `index.html` di browser modern.
2. Klik **Tambah gambar** atau seret file gambar ke halaman.
3. Seret gambar dari bagian **Belum diurutkan** ke baris tier yang diinginkan.

Untuk menjalankannya melalui server lokal, gunakan perintah berikut dari folder proyek:

```bash
python -m http.server 8000
```

Kemudian buka <http://localhost:8000>.

## Catatan

- Gambar hanya diproses dan disimpan sementara di browser.
- Data akan hilang ketika halaman ditutup, kecuali project disimpan melalui **Ekspor project**.
- Project yang diekspor berbentuk file `.tierlist.json` dan hanya dapat diimpor kembali jika mengikuti format aplikasi ini.

## Struktur proyek

```text
.
- index.html
- README.md
- docs/
  - screenshot.png
```
