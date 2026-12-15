# Pemetaan genangan banjir di Tanjung Morawa dengan Sentinel-1C

**Pengolahan Citra Digital · Kelompok B1 · Informatika, Institut Teknologi Kalimantan · Gasal 2026/2027**

Berapa luas genangan yang masih terlihat di Kecamatan Tanjung Morawa, Deli Serdang, setelah banjir 27–29 Oktober 2026? Dari sembilan citra radar, metode deteksi perubahan (M2) mengidentifikasi **2,59 km² dalam 144 bercak**. Jika area yang sudah gelap pada 19 Oktober ikut dikeluarkan (M4), estimasinya turun menjadi **1,16 km²**.

Citra terakhir direkam pada **31 Oktober 2026 pukul 23.11 UTC**, setara dengan **1 November 2026 pukul 06.11 WIB**. Genangan mungkin sudah menyusut saat itu. Nilai *recall* yang rendah juga membatasi ketepatan estimasi, sehingga angka ini hanya menunjukkan indikasi genangan pada saat perekaman.

[Notebook utama](SentinelFlood_TanjungMorawa.ipynb) · [Data citra](Tiff/) · [Metadata akuisisi](hasil/tabel_scene.csv) · [Tabel hasil](hasil/ringkasan_luas.csv) · [Evaluasi](hasil/evaluasi.csv)

![Perbandingan genangan hasil Otsu berbasis ubin, deteksi perubahan, dan deteksi perubahan ketat di Kecamatan Tanjung Morawa](hasil/peta1_kecamatan.png)

*Contains modified Copernicus Sentinel data 2026. Batas wilayah © OpenStreetMap contributors.*

## Menjalankan ulang

Lingkungan acuan menggunakan **Python 3.14.7 pada Windows 64-bit** dan benih acak **42**. Versi pustaka yang digunakan tercantum di [requirements.txt](requirements.txt). Seluruh input untuk pengolahan lokal tersedia dalam repositori.

### 1. Siapkan folder proyek

Jika sudah memiliki salinan proyek, buka terminal di folder yang memuat notebook. Untuk mengambil salinan baru dari GitHub, gunakan perintah berikut.

```bash
git clone https://github.com/XTheGreat/CitraSentinel01PCD.git
cd CitraSentinel01PCD
```

### 2. Pasang dependensi dan buka Jupyter

Di **Windows PowerShell**, jalankan perintah berikut dari folder proyek. Penggunaan Python di dalam `.venv` memisahkan dependensi proyek dari instalasi Python utama.

```powershell
py -3.14 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m notebook SentinelFlood_TanjungMorawa.ipynb
```

<details>
<summary>Perintah untuk Linux atau macOS</summary>

```bash
python3.14 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m notebook SentinelFlood_TanjungMorawa.ipynb
```

</details>

### 3. Jalankan seluruh sel

Pilih kernel Python dari lingkungan proyek, lalu **Restart Kernel and Run All Cells**. Notebook membaca data dari folder proyek dan memperbarui tabel, peta, grafik, serta halaman pelabelan di `hasil/`. Label bersama sudah tersedia sehingga pelabelan ulang tidak diperlukan.

Untuk menjalankan seluruh sel langsung dari PowerShell, gunakan perintah berikut. Hasil eksekusi disimpan di `cek.ipynb` agar notebook utama tetap utuh.

```powershell
.\.venv\Scripts\python.exe -m nbconvert --to notebook --execute --ExecutePreprocessor.timeout=600 --output cek.ipynb SentinelFlood_TanjungMorawa.ipynb
```

<details>
<summary>Alternatif Google Colab</summary>

Buka notebook utama di Colab. Pada sesi baru, tambahkan dan jalankan sel berikut sebelum sel pertama notebook.

```python
!git clone https://github.com/XTheGreat/CitraSentinel01PCD.git
%cd CitraSentinel01PCD
```

Sel pertama menyiapkan `rasterio` dan `gdown` di Colab. Versi paket bawaan Colab dapat berbeda dari lingkungan acuan Windows. Gunakan lingkungan lokal untuk membandingkan angka dengan hasil yang tersimpan.

</details>

## Data masukan

| Berkas | Isi dan fungsi |
|---|---|
| [Tiff/](Tiff/) | 18 GeoTIFF Sentinel-1C GRD, masing-masing satu VV dan satu VH untuk sembilan tanggal. Total sekitar 139 MB. |
| [AOI.geojson](AOI.geojson) | Area kajian berukuran sekitar 15 × 14,4 km dengan luas 215,1 km². |
| [batas_tanjung_morawa.geojson](batas_tanjung_morawa.geojson) | Batas kecamatan dari OpenStreetMap. Bagian yang tercakup AOI seluas 121,7 km² atau sekitar 91,9% kecamatan. |
| [hasil/titik_gt.csv](hasil/titik_gt.csv) | ID, lokasi, dan strata untuk 120 titik acuan. Pertahankan berkas ini bersama labelnya agar ID tetap sesuai dengan lokasi. |
| [label_gt_bersama.csv](label_gt_bersama.csv) | Label akhir per ID. Kode `1` menandakan banjir, `0` bukan banjir, dan `9` ragu. |
| [label_awal/](label_awal/) | Tiga CSV anonim dari putaran pertama untuk menghitung kesepakatan antarpelabel. |

Data utama berasal dari [Copernicus Browser](https://browser.dataspace.copernicus.eu/). [Tabel sembilan akuisisi](hasil/tabel_scene.csv) memuat ID produk, tanggal, jam UTC, level pemrosesan, kanal, ukuran piksel, dan sistem koordinat. Citra direkam pada orbit relatif 62 arah *descending* dan diekspor dalam skala linear Gamma0, resolusi 10 m, EPSG:32647.

Jika citra di komputer lokal belum lengkap, gunakan [folder data di Google Drive](https://drive.google.com/drive/folders/1lxqumoA2eQcKtzsD_C91ZweG5YMhkVd9) atau [folder Tiff di repositori](Tiff/). Letakkan 18 berkas langsung di `Tiff/`, misalnya `Tiff/S1_20261031_VV.tif.tiff`. Pertahankan kedua berkas GeoJSON, titik acuan, dan label dari salinan repositori yang sama.

## Tujuh tahap pengolahan

| Tahap | Proses | Bukti hasil |
|---|---|---|
| 1. Akuisisi | Memeriksa kesamaan ukuran, posisi piksel, dan proyeksi pada sembilan pasang citra. | [Peta AOI](hasil/peta0_aoi.png) |
| 2. Eksplorasi | Membandingkan kanal VV dan VH, piksel kosong, sebaran nilai, dan perubahan antartanggal. | [Statistik](hasil/statistik_kanal.csv) · [Histogram](hasil/eda2_histogram_sebelum_sesudah.png) · [Deret waktu](hasil/eda1_deret_waktu.png) |
| 3. Prapemrosesan | Menerapkan filter Lee 5 × 5 pada intensitas linear VV, mengonversi hasil ke dB, lalu menormalkan antarwaktu. | [Perbandingan citra](hasil/pra1_filter_lee.png) |
| 4. Segmentasi | Mengecualikan area yang sering basah, membandingkan M0–M4, membersihkan hasil dengan morfologi, dan membuang bercak di bawah 30 piksel. | [Area basah](hasil/basah1_frekuensi.png) · [Luas dan jumlah bercak](hasil/ringkasan_luas.csv) |
| 5. Ekstraksi fitur | Menghitung bentuk objek, rerata hamburan balik, dan tekstur GLCM. | [Atribut M2](hasil/atribut_objek_M2.csv) · [Atribut M4](hasil/atribut_objek_M4.csv) |
| 6. Representasi | Menelusuri kontur dengan kode rantai delapan arah dan menyajikan peta hasil. | [Kontur](hasil/repr1_kontur.png) · [Peta kecamatan](hasil/peta1_kecamatan.png) · [Sekitar Dalu Sepuluh B](hasil/peta2_desa.png) |
| 7. Analisis dan evaluasi | Membandingkan metode dengan titik berlabel, menguji sensitivitas parameter, dan menelusuri galat. | [Evaluasi](hasil/evaluasi.csv) · [Sensitivitas](hasil/sensitivitas.csv) · [Galat](hasil/penelusuran_galat.csv) |

Notebook membandingkan implementasi Otsu dan GLCM dengan scikit-image, *region growing* dengan SciPy, serta keliling dari kode rantai dengan OpenCV.

## Memeriksa hasil

Gunakan baris **Kec. Tanjung Morawa** pada [ringkasan luas](hasil/ringkasan_luas.csv). Berkas tersebut juga memuat seluruh AOI dan area dalam radius 1,5 km dari titik Dalu Sepuluh B. Radius ini digunakan karena batas resmi desa belum tersedia.

| Metode | Luas (km²) | Bercak | Presisi | Recall | IoU | Akurasi |
|---|---:|---:|---:|---:|---:|---:|
| M0 · Otsu global | 37,75 | 1.185 | 0,188 | 0,562 | 0,164 | 0,628 |
| M1 · Otsu berbasis ubin | 10,37 | 494 | 0,326 | 0,213 | 0,148 | 0,840 |
| **M2 · Deteksi perubahan** | **2,59** | **144** | **0,600** | **0,091** | **0,086** | **0,874** |
| M3 · Region growing | 2,53 | 133 | 0,600 | 0,091 | 0,086 | 0,874 |
| M4 · Perubahan ketat | 1,16 | 120 | 0,750 | 0,046 | 0,045 | 0,874 |

M2 memilih piksel dengan VV di bawah −12 dB pada 31 Oktober dan penurunan lebih dari 3 dB terhadap median delapan citra prabanjir. Piksel yang sudah gelap pada sedikitnya 75% pengamatan prabanjir yang valid dikeluarkan. Pada [uji sensitivitas](hasil/sensitivitas.csv), perubahan parameter membuat luas M2 berkisar antara 0,81 dan 3,14 km².

Dari 120 titik sampel, terdapat 30 titik banjir, 79 bukan banjir, dan 11 ragu. Evaluasi menggunakan **109 titik** dengan pembobotan menurut luas strata. M2 mendeteksi 6 dari 30 titik banjir. Rasio mentah itu berbeda dari *recall* berbobot pada tabel. Label dibuat melalui interpretasi citra radar yang sama sehingga belum memberikan validasi lapangan independen.

## Sumber dan atribusi

- Contains modified Copernicus Sentinel data 2026. [Copernicus Data Space Ecosystem](https://dataspace.copernicus.eu/).
- [Batas Kecamatan Tanjung Morawa, relasi 20048807](https://www.openstreetmap.org/relation/20048807) © OpenStreetMap contributors, [ODbL](https://www.openstreetmap.org/copyright).
- Lee, J.-S. (1980). Digital image enhancement and noise filtering by use of local statistics. *IEEE Transactions on Pattern Analysis and Machine Intelligence*, PAMI-2(2), 165–168.
- Otsu, N. (1979). A threshold selection method from gray-level histograms. *IEEE Transactions on Systems, Man, and Cybernetics*, 9(1), 62–66.
- Haralick, R. M., Shanmugam, K. dan Dinstein, I. (1973). Textural features for image classification. *IEEE Transactions on Systems, Man, and Cybernetics*, SMC-3(6), 610–621.
- Freeman, H. (1961). On the encoding of arbitrary geometric configurations. *IRE Transactions on Electronic Computers*, EC-10(2), 260–268.
- Olofsson, P. et al. (2014). Good practices for estimating area and assessing accuracy of land change. *Remote Sensing of Environment*, 148, 42–57.

Penggunaan alat bantu AI dalam pengerjaan proyek dijelaskan pada lampiran laporan. Codex membantu menyiapkan dependensi, dokumentasi, dan pemeriksaan reproduksibilitas repositori.
