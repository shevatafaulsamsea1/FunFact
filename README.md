# Sela

Sela adalah situs belajar ringan berbahasa Indonesia: jeda dari scroll tanpa akhir dengan fakta lintas topik, sumber yang bisa diperiksa, dan latihan berpikir kritis.

**Situs live:** https://portfolio-91uq.freemilk.app

## Fitur

- 180 fakta, masing-masing 30 untuk enam kategori.
- Tebak jawaban dan tingkat keyakinan sebelum membuka penjelasan.
- Tautan sumber pada setiap fakta.
- Sesi singkat lima fakta, dengan progres membaca dan tebakan.
- Simpan fakta untuk dibaca kembali.
- Katalog dan progres berjalan di browser; progres disimpan secara lokal dan tidak disinkronkan antarperangkat.

## Kategori

- Antariksa
- Hewan
- Sejarah
- Botani
- Bumi & Laut
- Fisika

## Menjalankan secara lokal

Tidak ada dependensi atau proses build. Dari folder proyek, jalankan server statis:

```sh
python3 -m http.server 8000
```

Lalu buka http://localhost:8000. Alternatifnya, buka `index.html` langsung di browser.

## Struktur proyek

- `index.html` — antarmuka, gaya, dan logika interaksi.
- `facts.js` — fakta tambahan beserta sumbernya.
- `README.md` — panduan proyek.

## Publikasi dengan GitHub Pages

1. Push proyek ke GitHub.
2. Buka **Settings → Pages** pada repository.
3. Pilih **Deploy from a branch**, branch `main`, folder `/(root)`, lalu klik **Save**.

GitHub akan menampilkan URL Pages setelah publikasi selesai. Situs ini juga dapat dipublikasikan melalui **Project Details → Publish** di FreeMilk.

## Catatan

Fakta harian otomatis belum diaktifkan. Katalog yang tersedia saat ini bersifat statis; setiap fakta menyertakan sumber untuk pemeriksaan lebih lanjut.

Belum ada lisensi yang ditambahkan ke repository.
