# Rangkuman: Pengantar Pemodelan Stokastik dalam Sains Data

## 1. Deterministik vs Stokastik

**Deterministik**
- Model yang bisa menghitung hasil dengan pasti, tanpa unsur keacakan
- Kondisi awal yang sama → selalu menghasilkan output yang sama
- Contoh: matahari terbit, alarm, kalkulator, `x + 5 = 10`, `x² = 4` (walau punya 2 solusi, tetap pasti dan tidak berubah)

**Stokastik**
- Model yang punya keacakan bawaan (inherent randomness)
- Parameter dan kondisi awal yang sama bisa menghasilkan kumpulan output berbeda-beda (ensemble)
- Contoh: harga saham, lalu lintas, penyebaran penyakit, lempar dadu/koin

**Perbedaan bukan cuma soal ada/tidaknya ketidakpastian**, tapi juga menyentuh:
| Aspek | Deterministik | Stokastik |
|---|---|---|
| Basis matematis | Persamaan diferensial biasa | Branching process, Markov chain, Network |
| Kondisi awal | Menentukan hasil secara pasti | Bisa hasilkan banyak kemungkinan berbeda |
| Bentuk output | Angka pasti | Ekspektasi/rata-rata + distribusi |
| Jenis pertanyaan | Bisa dijawab pasti (ya/tidak) | Hanya bisa dibedakan kemungkinan besar/kecil |
| Cocok untuk skala | Kurang cocok untuk populasi kecil | Lebih realistis, tapi butuh komputasi lebih berat |

---

## 2. Random Variable (Variabel Acak)

Variabel yang nilainya ditentukan oleh hasil suatu eksperimen acak.

- **Diskrit** — nilai spesifik dan bisa dihitung (countable). Contoh: hasil lempar koin (Head=1, Tail=0)
- **Kontinu** — bisa bernilai apa saja dalam suatu rentang, termasuk desimal tak terbatas. Contoh: tinggi badan, suhu

---

## 3. Probabilitas

- **Ruang Sampel (S)** — kumpulan semua hasil yang mungkin. Contoh: lempar dadu → S = {1,2,3,4,5,6}
- **Kejadian (Event, A)** — subset dari ruang sampel. Contoh: bilangan genap → A = {2,4,6}
- **Rumus Probabilitas Kejadian** (jika semua outcome sama-sama mungkin):

  P(A) = jumlah outcome A / jumlah outcome ruang sampel

  Contoh: peluang bilangan genap pada dadu = 3/6 = 0,5

---

## 4. Distribusi Probabilitas: PMF, PDF, CDF

Cara menggambarkan bagaimana peluang tersebar pada berbagai kemungkinan hasil dari suatu variabel acak.

**PMF (Probability Mass Function)** — untuk variabel **diskrit**
- Menyatakan peluang variabel acak bernilai **tepat sama** dengan suatu angka tertentu
- Bisa dijawab langsung karena nilainya terbatas/countable

**PDF (Probability Density Function)** — untuk variabel **kontinu**
- Tidak menyatakan peluang langsung, tapi **kepadatan peluang**
- Karena ada tak terhingga kemungkinan nilai desimal, peluang di satu titik spesifik ≈ 0
- Peluang dihitung dari **luas area di bawah kurva PDF** pada suatu rentang nilai
- Analogi: peta kepadatan penduduk — warna gelap di satu titik bukan langsung "jumlah orang", tapi kepadatan; jumlah orang beneran didapat dari kepadatan × luas wilayah

**CDF (Cumulative Distribution Function)** — untuk diskrit & kontinu
- Menyatakan peluang variabel acak bernilai **kurang dari atau sama dengan** suatu angka (P(X ≤ x))
- Merupakan **akumulasi** dari PMF (dijumlahkan) atau PDF (diintegralkan)
- Grafik CDF selalu naik dari 0 sampai 1

| Fungsi | Menjawab pertanyaan | Untuk |
|---|---|---|
| PMF | Peluang PERSIS nilai X? | Diskrit |
| PDF | Kepadatan peluang di titik X (perlu luas area untuk peluang beneran) | Kontinu |
| CDF | Peluang nilai ≤ X (akumulasi dari PMF/PDF) | Diskrit & Kontinu |

---

## 5. Proses Stokastik

**Definisi**: kumpulan variabel acak {X(t)} yang diindeks oleh waktu (atau ruang) — menggambarkan bagaimana suatu sistem berkembang secara acak dari waktu ke waktu. Karena melibatkan probabilitas, hasilnya tidak pasti dan hanya bisa diprediksi dalam bentuk distribusi peluang.

- **Discrete-time process**: himpunan indeks waktu T finite/countable (T = {0,1,2,3,...})
- **Continuous-time process**: T tidak finite/countable (T = [0,∞))

### 6 Karakteristik Proses Stokastik

1. **Indeks Waktu** — diskrit (tiap jam/hari, misal deret waktu finansial) atau kontinu (tiap detik, misal Brownian motion)
2. **Ruang State** — diskrit (jumlah pelanggan: 0,1,2,...) atau kontinu (harga saham, suhu, kecepatan partikel)
3. **Distribusi Probabilitas** — tiap Xt mengikuti distribusi tertentu (Bernoulli, Poisson, Normal); distribusi gabungan antar waktu menentukan dinamika proses
4. **Ketergantungan Waktu** — independen (proses i.i.d, contoh: lempar koin berulang) atau bergantung (mengikuti aturan tertentu, misal Markov property)
5. **Sifat Stasioner** — stasioner (mean, varians, autokorelasi konstan sepanjang waktu) vs non-stasioner (parameter berubah, contoh: tren harga saham naik)
6. **Memori Proses** — bergantung hanya pada keadaan terakhir (Markov) atau bergantung pada seluruh sejarah (ARIMA, proses autoregresif)

### Contoh Proses Stokastik

| Proses | Contoh Aplikasi |
|---|---|
| Random Walk | Harga saham naik/turun secara acak setiap hari |
| Markov Chain | Cuaca hari ini memengaruhi cuaca besok |
| Poisson Process | Menghitung jumlah kedatangan pelanggan per jam |
| Brownian Motion | Pergerakan acak partikel di cairan |

---

## 6. Contoh Aplikasi dalam Sains Data

- **Prediksi**: cuaca, harga saham (random walk)
- **Optimasi**: sistem antrian, kapasitas server
- **Machine Learning**: Bayesian inference, Hidden Markov Model untuk NLP
- **Analisis Risiko**: Monte Carlo untuk keuangan/asuransi

---

## Poin Penting yang Sering Bikin Bingung

- **Banyak solusi ≠ stokastik.** `x² = 4` punya 2 solusi (2 dan -2), tapi kedua solusi itu **tetap dan pasti** — bukan hasil peluang. Bedakan dengan lempar koin: hanya 1 hasil yang muncul per percobaan, dan bisa berbeda tiap kali dicoba.
- **PDF ≠ peluang langsung.** Nilai kurva PDF di satu titik adalah kepadatan, bukan peluang. Peluang baru didapat dari luas area (rentang), bukan titik tunggal.
- **Ketergantungan waktu (poin 4) vs Memori proses (poin 6)** mirip tapi beda level: poin 4 nanya "bergantung atau tidak", poin 6 nanya "kalau bergantung, seberapa jauh ingatannya" (1 langkah / Markov vs seluruh sejarah / ARIMA).
