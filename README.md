# Proyek Kunjungan Wisata Bali

Repository ini digunakan untuk mengelola proses pengolahan data kunjungan wisata Bali, mulai dari data mentah, pembersihan, transformasi, penyusunan dataset final, hingga penyimpanan menggunakan SQLite.

## Struktur Folder

```text
Proyek_Kunjungan_Wisata_Bali/
├── data/
│   ├── raw/          transaksi_wisata_raw_2026-12-11.csv   (69 baris, kotor, READ-ONLY)
│   │                 transaksi_wisata_raw_2026-12-11.provenance.json
│   │                 event_budaya_latihan.csv              (data latihan)
│   ├── interim/      ← diisi 08_cleaning
│   ├── processed/    ← diisi 09_transformasi
│   └── final/        ← diisi 10_dataset_final dan 11_sqlite
├── docs/             erd_contoh.png (+ dokumentasi yang dibuat notebook)
├── src/              01_skema.sql … 04_query_analitik.sql
├── notebooks/        08_cleaning → 09_transformasi → 10_dataset_final → 11_sqlite
├── reports/figures/
└── logs/

```

## Urutan Pengerjaan

1. `08_cleaning.ipynb` — membersihkan data dan menyimpan hasil ke `data/interim/`.
2. `09_transformasi.ipynb` — melakukan transformasi/agregasi dan menyimpan hasil ke `data/processed/`.
3. `10_dataset_final.ipynb` — menyusun dataset final dan menyimpan CSV/JSON ke `data/final/`.
4. `11_sqlite.ipynb` — membuat database SQLite dan menjalankan query.

## File Data

Letakkan file sumber berikut di `data/raw/`:
- `transaksi_wisata_raw_2026-12-11.csv`
- `transaksi_wisata_raw_2026-12-11.provenance.json`
- `event_budaya_latihan.csv`

**Catatan:** file data mentah harus dipertahankan apa adanya (read-only secara prosedural). Jangan mengganti file sumber dengan hasil cleaning.

## Menjalankan di Google Colab

1. Unggah repository atau buka notebook melalui Google Colab.
2. Pastikan file data tersedia pada lokasi yang dirujuk oleh kode notebook.
3. Jalankan notebook sesuai urutan di atas.
4. Periksa hasil keluaran di folder `data/interim`, `data/processed`, dan `data/final`.

## Status

Struktur folder awal disediakan sebagai kerangka proyek. Folder hasil pengolahan akan terisi setelah notebook dijalankan menggunakan dataset yang sesuai.
