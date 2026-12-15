# Risiko Hipertensi Warga Usia Produktif Sungai Tabuk

UAS Visualisasi Data 2026
Muhammad Azma Al Faqih (2410817110008)
Teknologi Informasi, Fakultas Teknik, Universitas Lambung Mangkurat

Proyek ini mengolah data program Cek Kesehatan Gratis (CKG) Puskesmas Sungai Tabuk 1 periode 2 Januari sampai 29 Juni 2026, lalu menyajikannya dalam dashboard Tableau Public dan poster A3. Fokusnya warga usia produktif (15 sampai 64 tahun): seberapa banyak yang hipertensi, siapa yang paling berisiko, dan desa mana yang perlu didahulukan.

Dashboard interaktif: [Tableau Public](https://public.tableau.com/app/profile/faqih.azma/viz/dashboardUAS_17959368841670/Dashboard1)

![Dashboard Tableau](export_tableau/00_Dashboard_Lengkap.png)

![Poster A3](screenshots/poster_a3.jpg)

## Pertanyaan analitik

1. Bagaimana kondisi tekanan darah, gula darah, dan IMT warga usia 15 sampai 64 tahun?
2. Siapa yang paling berisiko jika dilihat dari usia, jenis kelamin, dan faktor risiko penyerta?
3. Desa mana yang paling perlu didahulukan untuk skrining dan edukasi?

## Data

Data mentah berupa file Excel rekap CKG (7.591 baris, 64 kolom). File ini memuat NIK, nama, nomor HP, dan alamat peserta, jadi **data mentah maupun data bersih tidak diunggah ke repositori ini**. Folder `src/datasets/` sengaja diabaikan lewat `.gitignore`.

Tahapan pembersihan di notebook:

| Tahap | Jumlah data |
|---|---|
| Data mentah | 7.591 |
| Hapus baris uji coba, filter usia 15 sampai 64 | 6.782 |
| Ambil pemeriksaan terakhir per NIK | 6.287 |

Nama desa yang ditulis dalam 126 variasi disatukan menjadi 12 desa wilayah kerja. Nilai ukur yang tidak wajar ditandai, tidak dihapus. Kolom identitas dibuang sebelum ekspor, dan hasil akhirnya 6.287 baris × 24 kolom.

## KPI

| KPI | Nilai |
|---|---|
| Warga usia produktif diperiksa | 6.287 |
| Terdeteksi hipertensi | 28,8% |
| Pra-diabetes dan diabetes | 27,6% |
| IMT berlebih (gemuk dan obesitas) | 47,8% |
| Lingkar perut berisiko | 17,9% |
| Punya 2 faktor risiko atau lebih | 32,7% |

## Temuan utama

- 28,8% warga usia produktif terdeteksi hipertensi. Jika ditambah pra-hipertensi, 46,8% tensinya sudah di atas normal.
- Hipertensi pada usia 15 sampai 24 tahun (28,5%) hampir sama dengan usia 55 sampai 64 tahun (29,2%). Korelasi usia dan sistol hanya 0,05.
- Gudang Tengah, Sungai Tabuk Kota, dan Pemakuan menyumbang 41% kasus (670 dari 1.627).
- Hipertensi 4,5 kali lebih sering pada peserta pra-diabetes (63,0%) dibanding yang gula darahnya normal (14,0%).
- Obesitas sentral pada perempuan 29,1%, pada laki-laki 5,7%.

## Struktur repositori

```
.
├── src/
│   └── notebooks/
│       └── preprocessing_visdat.ipynb   # seluruh tahapan pengolahan data
├── export_tableau/                      # tangkapan layar dashboard dan tiap grafik
├── screenshots/                         # poster A3
├── pyproject.toml, uv.lock              # dependensi Python
└── README.md
```

## Cara menjalankan

1. Pasang Python 3.12 dan [uv](https://docs.astral.sh/uv/).
2. Jalankan `uv sync` di folder proyek.
3. Taruh file Excel mentah di `src/datasets/DAKUNG_USPRO_TW_2_2026.xlsx` (tidak tersedia di repositori).
4. Buka `src/notebooks/preprocessing_visdat.ipynb`, pilih kernel `.venv`, lalu jalankan semua sel. Hasilnya tersimpan di `src/datasets/processed/data_bersih_tableau.csv` dan siap dipakai di Tableau.

## Alat

Excel, Python (pandas, NumPy), Jupyter di VS Code, Tableau Public, Figma.
