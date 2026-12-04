# Simulasi Monte Carlo Penyebaran Penyakit Menular
## Perbandingan Implementasi Serial dan Paralel CUDA

Proyek ini dibuat untuk memenuhi tugas UAS mata kuliah
Pemrosesan Paralel (FSK3101), Kelas 261P1.

### Anggota Kelompok

1. Zinniarethie Andari Kostiene (Ketua) - 09011482528012
2. Kheiza Azzahra                       - 09011382429131
3. Charen Atifah Palingga               - 09011382429135
4. Zakiah Rahmah Arrindani              - 09011382429151

## Deskripsi Proyek

Proyek ini mengimplementasikan simulasi penyebaran penyakit
menular menggunakan model SIR (Susceptible, Infected,
Recovered) berbasis agen dan metode Monte Carlo.

Implementasi dibuat dalam dua versi:
- Serial menggunakan CPU.
- Paralel menggunakan GPU dengan CUDA dan Numba.

Tujuan proyek adalah membandingkan waktu eksekusi,
speedup, throughput, dan kesesuaian hasil kedua implementasi.

## Teknologi

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Numba
- CUDA GPU

## Konfigurasi Pengujian Utama

- Jumlah agen: 10.000
- Lama simulasi: 120 hari
- Jumlah replikasi: 1.000
- Pengulangan pengukuran: 5 kali
- GPU: NVIDIA Tesla T4

## Hasil Pengujian Utama

| Implementasi | Waktu rata-rata |
|---|---:|
| Serial CPU | 6,8516 detik |
| Paralel CUDA | 0,4008 detik |

Speedup yang diperoleh: 17,09 kali.

Hasil tersebut merupakan hasil pengujian pada runtime
Google Colab yang digunakan saat eksperimen.

## Validasi

Perbandingan statistik dilakukan terhadap:
- Jumlah agen yang pernah terinfeksi.
- Puncak infeksi.
- Hari terjadinya puncak infeksi.

Ketiga metrik memenuhi batas pemeriksaan statistik
yang digunakan pada notebook.

## Struktur Repository

- notebook/: notebook implementasi dan pengujian.
- results/: hasil eksperimen dalam format CSV.
- docs/: proposal dan laporan proyek.
- presentation/: materi presentasi.

## Cara Menjalankan

1. Buka file notebook pada folder notebook.
2. Pilih Open in Colab.
3. Aktifkan GPU melalui Runtime > Change runtime type.
4. Pilih T4 GPU jika tersedia.
5. Jalankan seluruh cell secara berurutan.

## Catatan

Hasil waktu eksekusi dapat berbeda tergantung perangkat
dan kondisi runtime Google Colab.
