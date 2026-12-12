# SentinelFlood: Tanjung Morawa

Pemetaan genangan banjir 27-29 Oktober 2026 di Kecamatan Tanjung Morawa, Deli Serdang, dengan citra radar Sentinel-1 GRD.
Tugas besar Pengolahan Citra Digital, Informatika, Institut Teknologi Kalimantan (kelompok B1).

## Hasil ringkas

| Ukuran | Nilai |
|---|---|
| Genangan terindikasi (deteksi perubahan) | 2,59 km2 dalam 144 bercak |
| Estimasi ketat (tanpa yang sudah gelap 19 Oktober) | 1,16 km2 |
| Presisi / recall / IoU terhadap 109 titik berlabel | 0,60 / 0,09 / 0,09 |

Recall dan IoU rendah, jadi luas di atas adalah indikasi, bukan angka pasti.

## Isi repositori

| Berkas | Isi |
|---|---|
| `SentinelFlood_TanjungMorawa.ipynb` | seluruh tahap, dari data sampai angka akhir |
| `Tiff/` | 18 GeoTIFF Sentinel-1 (9 tanggal, VV dan VH, 10 m, EPSG:32647) |
| `AOI.geojson` | batas area kajian |
| `batas_tanjung_morawa.geojson` | batas kecamatan dari OpenStreetMap |
| `label_gt_bersama.csv` | label titik acuan (1 banjir, 0 bukan, 9 ragu) |
| `hasil/` | gambar, tabel, titik acuan (`titik_gt.csv`), halaman pelabelan |

## Cara menjalankan

Di komputer sendiri:

```bash
git clone https://github.com/XTheGreat/CitraSentinel01PCD.git
cd CitraSentinel01PCD
pip install numpy scipy scikit-image opencv-python matplotlib tifffile jupyter
jupyter notebook SentinelFlood_TanjungMorawa.ipynb
```

Lalu pilih **Run All**. Sudah diuji di Windows, sekitar setengah menit.

Di Google Colab, jalankan ini di sel baru paling atas sebelum Run All (belum diuji):

```
!git clone https://github.com/XTheGreat/CitraSentinel01PCD.git
%cd CitraSentinel01PCD
```

## Versi pustaka

Python 3.14.7, NumPy 2.5.4, SciPy 1.18.1, scikit-image 0.26.0, OpenCV 5.0.0, Matplotlib 3.11.2, tifffile 2026.11.16.

Benih acak: 42.

## Sumber data dan atribusi

- Contains modified Copernicus Sentinel data 2026 (Copernicus Data Space Ecosystem). Daftar scene: `hasil/tabel_scene.csv`.
- Batas wilayah (c) OpenStreetMap contributors, ODbL.

Penggunaan alat bantu AI diungkap di lampiran laporan.
