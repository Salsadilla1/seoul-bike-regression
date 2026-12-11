# Panduan Menghubungkan Google Colab ↔ GitHub

Proyek: **Prediksi Jumlah Sewa Sepeda per Jam Berdasarkan Cuaca dan Waktu dengan Regresi Linear**
Repo: <https://github.com/Salsadilla1/seoul-bike-regression>

> **Prinsip penting:** Colab **tidak menyimpan file permanen**. Saat sesi berakhir, semua file di `/content` hilang. Setiap kali mulai sesi, jalankan sel clone/pull. Setiap kali selesai, simpan kembali ke GitHub.

---

## 1. Siapkan GitHub (sudah dilakukan)

- Repo publik: `Salsadilla1/seoul-bike-regression`
- Branch yang tersedia:

| Branch | Kegunaan |
|---|---|
| `main` | Versi stabil |
| `development` | Integrasi sebelum rilis |
| `sadil/eda` | EDA — Sadil |
| `titin/preprocessing` | Preprocessing — Titin |
| `aisyah/modeling` | Pemodelan — Aisyah |
| `titin/evaluation` | Evaluasi — Titin |
| `ripa/docs` | README & dokumentasi — Ripa |

Tambahkan anggota lain lewat **Settings → Collaborators → Add people**, lalu mereka menerima undangan dari email/notifikasi GitHub.

---

## 2. Buka notebook dari GitHub di Colab

1. Buka <https://colab.research.google.com>, login dengan akun Google.
2. Pilih **File → Open notebook → tab GitHub**.
3. Isi `Salsadilla1/seoul-bike-regression` atau tempel URL repo.
4. Pilih **branch** tempat kamu bekerja (misalnya `sadil/eda`), lalu pilih notebook.
5. Colab menyalin notebook ke storage Colab. Itu **bukan** commit — tetap perlu disimpan balik (bagian 5).

---

## 3. Sel pertama: clone repo ke Colab

Tambahkan sel ini di **paling atas** notebook, lalu jalankan (`Shift+Enter`) setiap kali sesi baru:

```python
import os

REPO = "seoul-bike-regression"
URL = f"https://github.com/Salsadilla1/{REPO}.git"

if not os.path.exists(REPO):
    !git clone {URL}

os.chdir(REPO)
!git pull
!ls
```

`!ls` harus menampilkan `README.md`, `requirements.txt`, `00_colab_setup.ipynb`, `data/`, dan `outputs/`.

**Kalau notebook dibuka lewat menu GitHub**, salin juga file notebook-nya ke dalam folder repo supaya path relatif berjalan:

```python
import shutil
# Ubah nama file sesuai notebook yang kamu buka:
# shutil.copy("/content/01_eda.ipynb", "./01_eda.ipynb")
```

Setelah itu jalankan notebook dari atas (`Runtime → Run all`).

---

## 4. Pengecekan cepat data

Dataset dibaca dengan `encoding="latin1"` (mengandung simbol derajat `°`) dan tanggal berformat `DD/MM/YYYY`:

```python
import pandas as pd

df = pd.read_csv("data/SeoulBikeData.csv", encoding="latin1")
df["Date"] = pd.to_datetime(df["Date"], format="%d/%m/%Y")

print(df.shape)                    # (8760, 14)
print(df.isna().sum().sum())       # 0
print(df.duplicated().sum())       # 0
print(df["Date"].min(), df["Date"].max())
```

Kalau `data/SeoulBikeData.csv` belum ada, unggah lewat panel folder kiri atau `git pull` dari branch yang menyimpannya.

---

## 5. Menyimpan kembali ke GitHub

### Cara A — Paling mudah (disarankan)

`File → Save a copy in GitHub` → pilih repo `Salsadilla1/seoul-bike-regression`, pilih branch (misal `sadil/eda`), isi pesan commit, lalu **OK**.

Kali pertama Colab akan meminta izin akses GitHub. **Cara ini hanya menyimpan notebook**, bukan gambar/tabel di `outputs/`.

### Cara B — Commit notebook + outputs lewat terminal Colab

Siapkan identitas sekali per sesi:

```python
!git config --global user.email "2401020164@student.umrah.ac.id"
!git config --global user.name "2401020164"
```

Commit & push:

```python
!git add 01_eda.ipynb outputs/eda
!git commit -m "Tambah EDA pola jam dan musim"
!git push origin sadil/eda
```

Kalau `git push` meminta login, buat **Personal Access Token (PAT)** di GitHub: *Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate new token*, centang scope **`repo`**, salin token-nya. Lalu di Colab:

```python
from getpass import getpass
import subprocess

token = getpass("Masukkan GitHub PAT: ")
url = f"https://Salsadilla1:{token}@github.com/Salsadilla1/seoul-bike-regression.git"
subprocess.run(["git", "push", url, "HEAD:sadil/eda"], check=True)
```

> ⚠️ **Jangan pernah** menuliskan token langsung di sel notebook atau meng-commit-nya. Sel di atas sudah memakai `getpass` agar token tidak tampil di output.

### Cara C — Unduh zip lalu upload via web (paling aman untuk pemula)

```python
!zip -r hasil_eda.zip outputs
from google.colab import files
files.download("hasil_eda.zip")
```

Di halaman GitHub: **Add file → Upload files**, tarik folder hasil, tulis pesan commit, **Commit changes**. Pastikan commit dilakukan dari akun GitHub masing-masing.

---

## 6. Alur kerja branch (aturan kelompok)

```text
tarik dulu    ->   kerjakan file sendiri   ->   commit jelas   ->   push ke branch sendiri
!git pull         01/02/03/04 + outputs        "Tambah EDA..."     git push origin <branch>
                                                     |
                                                     v
                                             PR ke development -> PR ke main
```

- Sebelum mulai: `!git pull` (atau buka lagi notebook dari GitHub).
- Satu orang satu notebook. Hindari edit file yang sama bersamaan.
- Pesan commit harus menjelaskan perubahan, bukan sekadar `update`.
- Jangan commit token, kata sandi, atau data pribadi.

---

## 7. Troubleshooting cepat

| Masalah | Solusi |
|---|---|
| `UnicodeDecodeError: 'utf-8' codec...` | Pakai `encoding="latin1"` saat `read_csv` |
| `FileNotFoundError: data/SeoulBikeData.csv` | Jalankan `os.chdir("seoul-bike-regression")`, cek `!ls` |
| `ModuleNotFoundError: preprocessing` | `preprocessing.py` harus sefolder dengan notebook; Pastikan sudah `%cd` ke root repo |
| `fatal: destination path already exists` | Jangan clone ulang; cukup `!git pull` |
| `ModuleNotFoundError: statsmodels` | `!pip install statsmodels`, lalu restart session |
| Semua file hilang | Sesi Colab berakhir — ulangi sel clone (bagian 3) |
| Variabel tidak dikenal (`NameError`) | `Runtime → Run all` dari sel pertama |
| Tanggal tertukar | Pakai `format="%d/%m/%Y"` |
| `git push` minta login | Gunakan PAT dengan scope `repo` (bagian 5) |
