# Koding Ceria

Game pembelajaran logika dan pemrograman dasar untuk balita yang berjalan sepenuhnya di browser. Tampilan dirancang mobile-first dengan kontrol besar, warna ceria, dan efek suara.

## Fitur

- **Kereta Pola** - Melanjutkan urutan gambar dan mengenali pola berulang.
- **Kode Warna Arah** - Memasangkan warna dengan arah panah.
- **Koding Huruf** - Menerjemahkan urutan warna menjadi huruf menggunakan kamus warna. Jumlah warna dan panjang urutan bertambah pada setiap tahap.
- **Arah Mobil** - Menyusun blok arah dan loop untuk menggerakkan mobil.
- **Pilih Kelompok** - Mengelompokkan benda berdasarkan kategori.
- **Hitung Emoji** - Berlatih penjumlahan menggunakan emoji.
- **Cari dan Hitung** - Menghitung emoji tertentu di antara emoji acak sebelum waktu habis. Tahap Mudah menggunakan 5 emoji dan 60 detik, Sedang 8 emoji dan 45 detik, dan Pintar 12 emoji dan 35 detik.
- **Koordinat Emoji** - Mengenal posisi pada grid berlabel kolom dan baris.
- **Tebak Emoji** - Menebak emoji yang berada di koordinat tertentu pada grid.
- Tingkat kesulitan otomatis: Mudah, Sedang, dan Pintar.
- Sistem bintang dan pencatatan progres soal yang sudah selesai.
- Efek konfeti dan suara permainan.
- Laporan progres untuk orang tua dengan parental gate.
- Penyimpanan progres dan pengaturan suara menggunakan `localStorage`.

## Teknologi

- HTML5
- CSS dan Tailwind CSS CDN
- JavaScript vanilla
- Tone.js untuk efek suara
- Canvas API untuk efek konfeti

Tidak diperlukan proses build atau instalasi package JavaScript.

## Cara Menjalankan

### Melalui Laragon

1. Pastikan folder proyek berada di:
   `C:\laragon-6.0.0\www\koding_game`
2. Jalankan Laragon.
3. Buka situs proyek di browser, misalnya:
   `http://koding_game.test`

### Membuka Langsung

Buka file berikut menggunakan browser modern:

`game_koding_balita_petualangan_logika_ceria.html`

Untuk pengalaman terbaik, disarankan menjalankan proyek melalui server lokal seperti Laragon atau HTTP server.

### Contoh dengan Python

```bash
cd C:\laragon-6.0.0\www\koding_game
python -m http.server 8080
```

Kemudian buka `http://localhost:8080/game_koding_balita_petualangan_logika_ceria.html`.

## Struktur Proyek

```text
koding_game/
├── game_koding_balita_petualangan_logika_ceria.html
└── README.md
```

## Penyimpanan Data

Progres disimpan secara lokal pada browser melalui `localStorage`:

- `balita_koding_stars` - jumlah bintang.
- `balita_koding_progress` - jumlah soal selesai untuk setiap kategori.

Data dapat dihapus melalui tombol **Reset Semua Progres Belajar** pada dashboard orang tua.
