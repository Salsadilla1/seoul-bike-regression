# Prediksi Jumlah Sewa Sepeda per Jam Berdasarkan Cuaca dan Waktu dengan Regresi Linear

> Judul proyek: **Prediksi Jumlah Sewa Sepeda per Jam (Seoul Bike Sharing Demand) menggunakan algoritma Regresi Linear (Linear Regression)**

## Deskripsi Singkat

Proyek Project-Based Learning (PjBL) mata kuliah Machine Learning ini memprediksi **jumlah sepeda yang disewa per jam** di Seoul berdasarkan faktor **cuaca** (suhu, kelembapan, kecepatan angin, curah hujan, salju, dll.) dan **waktu** (jam, hari, bulan, musim, hari libur). Model yang dipakai adalah **Regresi Linear**, dengan perbandingan terhadap baseline dan model pembanding. Seluruh analisis dilakukan di **Google Colab** dan versi finalnya disimpan di repositori GitHub ini.

## Informasi Dataset

| Keterangan | Nilai |
|---|---|
| Nama dataset | Seoul Bike Sharing Demand |
| Sumber | UCI Machine Learning Repository — <https://archive.ics.uci.edu/dataset/560/seoul+bike+sharing+demand> |
| Lisensi | **CC BY 4.0** |
| Ukuran | **8.760 baris × 14 kolom** (13 fitur + 1 target) |
| Target | `Rented Bike Count` (jumlah sepeda disewa per jam) |
| Rentang waktu | 01-12-2017 s.d. 30-11-2018 (365 hari × 24 jam) |
| Tanggal akses data | 11 Desember 2026 |

### Referensi & Sumber Nyata

- Lisensi **CC BY 4.0**, Easwaramoorthy, S. (2020), DOI: <https://doi.org/10.24432/C5F62R>.
- Sumber data nyata: data penyewaan sepeda dan cuaca di Seoul dari UCI Machine Learning Repository. Dataset ini digunakan dalam jurnal terbitan **European Journal of Remote Sensing** (Sathishkumar & Cho, 2020).
- Dosen pengampu: Marisha Pertiwi, S.Tr.Kom., M.Kom.

## Struktur Repositori

Struktur datar (file sejajar di root) dipakai agar path relatif di notebook dan modul preprocessing langsung berjalan di Colab.

```text
seoul-bike-regression/            # root repo (public)
├── README.md                     # deskripsi proyek (file ini)
├── requirements.txt              # daftar library yang dipakai
├── .gitignore
├── PANDUAN_COLAB_GITHUB.md       # langkah menghubungkan Colab ↔ GitHub
├── 00_colab_setup.ipynb          # sel clone/pull + pengecekan awal
├── preprocessing.py              # modul preprocessing
├── 01_eda.ipynb                  # EDA
├── 02_preprocessing.ipynb        # preprocessing
├── 03_modeling.ipynb             # pemodelan (Regresi Linear)
├── 04_evaluation.ipynb           # evaluasi model
├── data/
│   └── SeoulBikeData.csv         # data mentah (baca dengan encoding="latin1")
└── outputs/
    ├── eda/                      # gambar & tabel hasil EDA
    ├── figures/                  # gambar hasil preprocessing
    └── tables/                   # tabel hasil preprocessing
```

> **Catatan:** `preprocessing.py`, `01_eda.ipynb`, `02_preprocessing.ipynb`, `data/`, dan `outputs/` belum disertakan dalam commit awal karena berasal dari folder bersama kelompok. Unggah file-file tersebut ke branch masing-masing sesuai pembagian tugas di bawah.

## Cara Menjalankan di Google Colab

1. Buka <https://colab.research.google.com> dan login dengan akun Google.
2. `File > Open notebook > tab GitHub`, masukkan URL repo ini, pilih branch, lalu pilih notebook.
3. Jalankan sel pertama di `00_colab_setup.ipynb` untuk meng-clone repo ke `/content`:

```python
import os
REPO = "seoul-bike-regression"
if not os.path.exists(REPO):
    !git clone https://github.com/Salsadilla1/seoul-bike-regression.git
%cd seoul-bike-regression
!git pull
!ls
```

4. Jalankan notebook berurutan dari atas (`Runtime > Run all`): `01_eda.ipynb` → `02_preprocessing.ipynb` → `03_modeling.ipynb` → `04_evaluation.ipynb`.
5. Simpan hasil kembali ke GitHub: `File > Save a copy in GitHub` (pilih repo & branch), atau commit lewat terminal Colab. Detail lengkap ada di [`PANDUAN_COLAB_GITHUB.md`](PANDUAN_COLAB_GITHUB.md).

Instalasi library lokal (opsional):

```bash
pip install -r requirements.txt
```

## Branch & Pembagian Tugas

| Branch | Pemilik | Fokus |
|---|---|---|
| `main` | bersama | Versi stabil/rilis |
| `development` | bersama | Integrasi semua pekerjaan sebelum merge ke `main` |
| `sadil/eda` | Sadil | `01_eda.ipynb`, `outputs/eda/`, data dictionary |
| `titin/preprocessing` | Titin | `preprocessing.py`, `02_preprocessing.ipynb`, `outputs/figures`, `outputs/tables` |
| `aisyah/modeling` | Aisyah | `03_modeling.ipynb`, model tersimpan |
| `titin/evaluation` | Titin | `04_evaluation.ipynb` |
| `ripa/docs` | Ripa | README, requirements, teori & pustaka (Bab I–II) |

### Aturan Kerja

- Ambil versi terbaru sebelum mulai (`!git pull`) agar tidak menimpa pekerjaan teman.
- Satu orang mengerjakan satu notebook/file; hindari edit file yang sama bersamaan.
- Commit sering dengan pesan yang jelas, misalnya `Tambah EDA pola jam dan musim`, bukan sekadar `update`.
- Merge ke `development` dulu, baru ke `main` setelah saling dicek.
- **Jangan** memasukkan token, kata sandi, atau data pribadi ke repo.

## Status Lisensi

Dataset berlisensi **CC BY 4.0** — silakan digunakan dengan atribusi sesuai referensi di atas. Kode proyek dibuat untuk keperluan tugas akademik mata kuliah Machine Learning.
