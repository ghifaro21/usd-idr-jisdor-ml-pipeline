# Prediksi Kurs dan Volatilitas USD/IDR dengan JISDOR

**Analisis Komparatif Random Forest dan XGBoost dalam Prediksi Nilai Tukar dan Klasifikasi Tingkat Volatilitas USD/IDR Berbasis Feature Engineering pada Data JISDOR**

Repositori ini berisi pipeline *machine learning* terstruktur dari pembacaan data mentah hingga pengujian dan ekspor model menggunakan data historis kurs referensi **Jakarta Interbank Spot Dollar Rate (JISDOR)** dari Bank Indonesia.

---

## Alur Pipeline

Notebook disusun ke dalam enam tahap berurutan:

```text
S1 Baca Data → S2 Bersihkan → S3 Buat Fitur & Target → S4 Latih Model → S5 Bandingkan → S6 Uji & Ekspor
```

| Tahap | Deskripsi |
| :--- | :--- |
| **S1 — Import Library & Data Understanding** | Memuat pustaka, membaca `Kurs_JISDOR.xlsx`, memeriksa dimensi/tipe data/duplikat/nilai kosong, melakukan parsing `Tanggal` dan `Kurs`, serta EDA (tren publikasi, rata-rata tahunan, histogram, boxplot, return antarpublikasi, dan volatilitas historis 5 return). |
| **S2 — Data Cleaning** | Memeriksa kolom tambahan, membuang baris kosong/gagal parsing dan duplikat persis, mendeteksi konflik dua kurs berbeda pada tanggal yang sama, memvalidasi kurs positif & *finite*, memastikan tanggal unik & urut menaik, serta memeriksa lonjakan dan jeda publikasi. |
| **S3 — Feature Engineering & Target** | Membangun indikator teknikal (`SMA`, `EMA`, *Daily Return*, `MACD`, `MACD_Signals`, dan `RSI_14` / Wilder RSI), membentuk target prediksi nilai tukar (horizon `t+1` dan `t+5`) serta kelas tingkat volatilitas (`Low`, `Medium`, `High`). |
| **S4 — Modeling** | Melatih model regresi (`RandomForestRegressor`, `XGBRegressor`) dan klasifikasi (`RandomForestClassifier`, `XGBClassifier`) dengan skema pembagian deret waktu (`TimeSeriesSplit`), *baseline* *random walk*, serta *hyperparameter tuning*. |
| **S5 — Evaluasi & Perbandingan** | Membandingkan performa model sebelum dan sesudah *tuning* antara Random Forest, XGBoost, dan *baseline*. |
| **S6 — Pengujian & Ekspor Model** | Menjalankan uji akhir dan mengekspor artefak model terlatih menggunakan `joblib` dan/atau `cloudpickle`. |

---

## Ringkasan Dataset Baseline

Data historis yang digunakan saat notebook dibangun:

* **File:** `Kurs_JISDOR.xlsx`
* **Nama sheet:** `Informasi Kurs Jisdor`
* **Kolom:** `NO`, `Tanggal`, `Kurs` (`3.269` baris × `3` kolom; `0` nilai kosong, `0` duplikat)
* **Periode:** `2013-06-20` s.d. `2026-12-18` (nilai awal `Rp 9.927,00`, nilai akhir `Rp 18.423,00`)
* **Hasil validasi S2:** `Awal 3269 | Kosong/gagal 0 | Duplikat 0 | Kurs tidak valid 0 | Bersih 3269`

| Statistik | Nilai (Rp/USD) |
| :--- | ---: |
| Jumlah data | 3.269 |
| Rata-rata (*mean*) | 14.411,60 |
| Standar deviasi (*std*) | 1.612,72 |
| Minimum | 9.927,00 |
| Kuartil 1 (25%) | 13.358,00 |
| Median (50%) | 14.293,00 |
| Kuartil 3 (75%) | 15.490,00 |
| Maksimum | 18.448,00 |

---

## Kebutuhan & Instalasi

### 1. Clone repositori

```bash
git clone [https://github.com/ghifaro21/usd-idr-jisdor-ml-pipeline.git](https://github.com/ghifaro21/usd-idr-jisdor-ml-pipeline.git)
cd usd-idr-jisdor-ml-pipeline
```

### 2. Instal dependensi

Buat *virtual environment* (opsional namun disarankan), lalu instal paket yang dipakai di notebook (`openpyxl` diperlukan oleh `pandas.read_excel` untuk membaca file `.xlsx`):

```bash
python -m venv .venv
source .venv/bin/activate      # Linux/macOS
# .venv\Scripts\activate       # Windows

pip install pandas numpy matplotlib seaborn scikit-learn xgboost joblib cloudpickle openpyxl jupyter
```

Atau menggunakan `requirements.txt`:

```text
pandas
numpy
matplotlib
seaborn
scikit-learn
xgboost
joblib
cloudpickle
openpyxl
```

*(Untuk reproduktibilitas penuh di masa depan, jalankan `pip freeze > requirements.txt` setelah seluruh sel notebook berjalan lancar di lingkungan lokal atau Google Colab.)*

---

## Cara Menjalankan Notebook

### Lokal (Jupyter / VS Code)
1. Pastikan file `Kurs_JISDOR.xlsx` berada di direktori kerja yang sama dengan notebook (atau sesuaikan path pada sel `S1`: `pd.read_excel("Kurs_JISDOR.xlsx", sheet_name="Informasi Kurs Jisdor")`).
2. Jalankan seluruh sel secara berurutan mulai dari **S1** hingga **S6** (*Run All*).

### Google Colab
1. Buka notebook di Google Colab.
2. Unggah `Kurs_JISDOR.xlsx` ke panel *Files* (`/content/Kurs_JISDOR.xlsx`).
3. Jalankan seluruh sel berurutan dari **S1** hingga **S6**.

---

## Cara Menggunakan Ulang dengan Data Terbaru

Pipeline ini dirancang agar dapat dijalankan ulang kapan saja saat Bank Indonesia merilis data JISDOR baru tanpa perlu mengubah logika pemodelan.

### Langkah 1 — Unduh data terbaru dari Bank Indonesia
1. Kunjungi halaman resmi JISDOR Bank Indonesia: [https://www.bi.go.id/id/statistik/informasi-kurs/jisdor](https://www.bi.go.id/id/statistik/informasi-kurs/jisdor) (tersedia juga versi Inggris di `/en/statistik/informasi-kurs/jisdor`).
2. Tentukan rentang **Dari Tanggal** dan **Sampai Tanggal** (JISDOR diterbitkan setiap hari kerja pukul **15.15 WIB** dari rata-rata tertimbang transaksi spot antarbank pukul 09.00–15.00 WIB).
3. Unduh atau salin data terbaru untuk rentang tanggal setelah `2026-12-18` (atau tarik ulang seluruh periode sejak 2013 jika ingin memastikan revisi historis ikut tersinkronisasi).

### Langkah 2 — Sesuaikan file `Kurs_JISDOR.xlsx` agar cocok dengan parser S1
Pastikan file Excel memenuhi kontrak berikut sebelum dijalankan ulang:

| Elemen | Ketentuan Wajib |
| :--- | :--- |
| **Nama file** | `Kurs_JISDOR.xlsx` (kecuali path di sel S1 diubah) |
| **Nama sheet** | `Informasi Kurs Jisdor` (perhatikan huruf besar/kecil) |
| **Kolom wajib** | `Tanggal` dan `Kurs` (kolom `NO` boleh tetap diisi berurutan agar rapi, akan diabaikan saat cleaning) |

Perhatikan **aturan format parsing** dari fungsi `baca_tanggal()` dan `baca_kurs()` di sel S1:
* **Kolom `Tanggal`:**
  * Simpan sebagai **tipe Date/Datetime asli Excel**, *atau*
  * Teks format Amerika `MM/DD/YYYY HH:MM:SS AM/PM` (contoh: `12/22/2026 12:00:00 AM`).
  * ⚠️ **Hindari** menempel teks tanggal berbahasa Indonesia seperti `22 Desember 2026` atau format `DD/MM/YYYY` karena parser memakai format `%m/%d/%Y %I:%M:%S %p` dan akan mengubahnya menjadi `NaT` (*gagal parsing*).
* **Kolom `Kurs`:**
  * Simpan sebagai **angka numerik Excel** (contoh: `18440` atau `18440.0`), *atau*
  * Teks angka format Indonesia **tanpa awalan `Rp`** (contoh: `18.440,00`).
  * ⚠️ **Hapus prefiks `Rp `** jika menyalin langsung dari tabel web BI (misalnya `Rp 18.440,00` → `18.440,00` atau `18440`), karena regex pada `baca_kurs()` tidak menerima simbol mata uang dan akan mengembalikan `NaN`.

### Langkah 3 — Verifikasi integritas di tahap S2
Jalankan ulang notebook mulai dari **S1** hingga **S6**, lalu periksa output ringkasan **S2**:
* Pastikan **`Kosong/gagal 0`** dan **`Kurs tidak valid 0`**. Jika muncul angka > 0, periksa kembali format tanggal atau prefiks `Rp` pada baris baru yang baru ditambahkan.
* Jika muncul error **`ValueError: Dua kurs berbeda pada tanggal yang sama. Periksa sumber.`**, artinya terdapat tanggal ganda dengan nilai kurs berbeda akibat penggabungan file lama dan baru atau adanya data revisi dari BI. Pertahankan satu nilai resmi terbaru dari Bank Indonesia.
* Pastikan baris `Periode:` di S1 sudah menampilkan tanggal terbaru yang diharapkan.

### Langkah 4 — Catatan data historis Bank Indonesia
* Bank Indonesia mencatat penetapan JISDOR tanggal **26 November 2021** dan **17 Desember 2021** menggunakan data H-1 akibat kendala teknis, serta adanya catatan revisi pada **2 April 2024**. Tidak perlu mengedit nilai tersebut secara manual kecuali BI mengeluarkan pembaruan resmi di situs statistiknya.

### Langkah 5 — Hasil retraining & pembaruan artefak
Setelah seluruh sel **S3–S6** selesai dieksekusi:
* Periksa perubahan distribusi fitur, nilai metrik evaluasi di S5, serta hasil uji di S6 pada dataset terbaru.
* Simpan ulang artefak model hasil ekspor di folder `models/` agar selaras dengan tanggal *cutoff* data terbaru (catat tanggal *cutoff* pada pesan *commit* Git, misalnya: `chore: retrain models with JISDOR data through 2026-12-22`).

---

## Saran `.gitignore`

```text
.venv/
__pycache__/
.ipynb_checkpoints/
.DS_Store
*.log
```

*(Opsional: tambahkan `models/*.pkl` atau `models/*.joblib` jika ukuran artefak model melebihi batas GitHub atau dikelola terpisah melalui GitHub Releases / Git LFS.)*

---

## Kontributor & Konteks Proyek

* **Penulis:** Ilham Taufiq Ghifari ([@ghifaro21](https://github.com/ghifaro21))
* **Afiliasi:** S1 Sains Data, Universitas Logistik dan Bisnis Internasional (ULBI) - Mata Kuliah *Machine Learning dan Prediksi Pasar*
* **Sumber Data:** [Bank Indonesia — Informasi Kurs JISDOR](https://www.bi.go.id/id/statistik/informasi-kurs/jisdor)
