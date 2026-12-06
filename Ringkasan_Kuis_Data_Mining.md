# Ringkasan Kuis Data Mining (Pertemuan 9, 10, 14)

Isi file ini: konsep inti, rumus, cara hitung langkah demi langkah, penyelesaian semua latihan, dan latihan soal tambahan di bagian akhir.

**Peta materi:**

| Pertemuan | Topik | Jenis soal yang mungkin keluar |
|---|---|---|
| 9 | Supervised Learning: Decision Tree dan KNN | Hitung entropy / gain / Gini, buat tree, hitung KNN |
| 10 | Unsupervised Learning: DBSCAN | Tentukan core / border / noise, bentuk klaster |
| 14 | Hyperparameter Optimization | Konsep dan perbedaan metode, hitung jumlah kombinasi |

---

# BAGIAN 1. Supervised vs Unsupervised Learning

| | Supervised | Unsupervised |
|---|---|---|
| Data | Berlabel (pre-categorized atau numerik) | Tidak berlabel |
| Tujuan | "Melatih model", lalu memprediksi data baru | Menemukan pola atau informasi dari data |
| Tugas utama | Klasifikasi (prediksi kategori/diskrit), Regresi (prediksi angka) | Klasterisasi (kelompokkan berdasarkan kemiripan), Asosiasi, Reduksi dimensi |
| Contoh algoritma | Logistic Regression, KNN, Decision Tree, Random Forest, SVM, Naive Bayes, SGD | K-Means, Hierarchical, DBSCAN, Mean Shift, GMM, Agglomerative |

**Hafal:** Klasifikasi memprediksi label atau kelas yang **diskrit/kategorikal**. Klasterisasi **mengelompokkan data berdasarkan kesamaan karakteristik**.

---

# BAGIAN 2. DECISION TREE

## 2.1 Konsep dasar

- Decision Tree memecah data berdasarkan nilai atribut sehingga membentuk struktur pohon keputusan. **Daun (leaf) = label kelas.**
- Istilah: **Dataset, Atribut** (age, income, ...), **Label/class** (buys_computer), **Tipe data**.
- Tree bisa diubah menjadi aturan IF-THEN.
- Atribut dipilih sebagai pemisah jika: **more predictiveness, less impurity, lower entropy**. Node yang berisi satu kelas saja disebut **pure node**.

## 2.2 Rumus (WAJIB HAFAL)

**1) Entropy (ukuran ketidakmurnian/randomness)**

```
Info(D) = - Σ pi · log2(pi)
```

- Entropy = **0** → node murni (semua satu kelas, contoh 0 yes 8 no)
- Entropy = **1** → paling campur (contoh 4 yes 4 no)
- Makin kecil entropy → makin homogen → makin bagus

**2) Entropy setelah split dengan atribut A**

```
Info_A(D) = Σ ( |Dj| / |D| ) × Info(Dj)
```

Ini rata-rata berbobot entropy tiap cabang (bobot = proporsi jumlah data di cabang).

**3) Information Gain**

```
Gain(A) = Info(D) − Info_A(D)
```

**Pilih atribut dengan Gain TERBESAR** sebagai node (root pertama).

**4) Gini Index (cara alternatif)**

```
Gini = 1 − Σ (pi)²
```

**Pilih atribut dengan Gini TERKECIL** sebagai root. Ulangi sampai Gini = 0.

> **Pembeda yang sering ditanyakan:** Entropy/Gain → pilih **gain terbesar**. Gini → pilih **gini terkecil**.

## 2.3 Tabel pintas nilai entropy (hemat waktu saat kuis)

| Komposisi (yes, no) | Entropy |
|---|---|
| (n, 0) atau (0, n) | 0 |
| (1, 1) atau (3, 3) atau (4, 4) | 1 |
| (2, 3) atau (3, 2) | 0,971 |
| (6, 2) atau (2, 6) | 0,811 |
| (3, 1) atau (1, 3) | 0,811 |
| (4, 2) atau (2, 4) | 0,918 |
| (6, 1) | 0,592 |
| (3, 4) | 0,985 |
| (9, 5) | 0,940 |

**Rumus cepat kalau tidak ada kalkulator log:** `log2(x) = ln(x) / ln(2)`.

## 2.4 Contoh lengkap dari slide: dataset `buys_computer` (14 data)

Hitung langkah demi langkah:

**Langkah 1. Entropy data (label buys_computer):** yes = 9, no = 5, total 14.

```
Info(D) = -(9/14)log2(9/14) - (5/14)log2(5/14) = 0,940
```

**Langkah 2. Entropy tiap atribut:**

| Atribut | Nilai: (yes, no) | Info_A(D) |
|---|---|---|
| **age** | ≤30: (2,3), 31..40: (4,0), >40: (3,2) | 5/14·0,971 + 4/14·0 + 5/14·0,971 = **0,694** |
| **income** | low: (3,1), medium: (4,2), high: (2,2) | 4/14·0,811 + 6/14·0,918 + 4/14·1 = **0,911** |
| **student** | yes: (6,1), no: (3,4) | 7/14·0,592 + 7/14·0,985 = **0,788** |
| **credit_rating** | fair: (6,2), excellent: (3,3) | 8/14·0,811 + 6/14·1 = **0,892** |

**Langkah 3. Information Gain:**

| Atribut | Gain = 0,940 − Info_A |
|---|---|
| **age** | 0,940 − 0,694 = **0,246 (TERTINGGI → ROOT)** |
| income | 0,940 − 0,911 = 0,029 |
| student | 0,940 − 0,788 = 0,152 |
| credit_rating | 0,940 − 0,892 = 0,048 |

> **Catatan koreksi slide:** di slide 25 tertulis "buys_computer = 0,904". Itu salah ketik, yang benar **0,940**.

**Langkah 4. Cabang `age`:**

- **31..40** → semua yes → langsung jadi daun **yes** (pure, tidak diproses lagi).
- **≤30** (5 data: 2 yes, 3 no) → perlu dipecah lagi. Info = 0,97.
  - Gain(income) = 0,97 − 0,4 = 0,57
  - Gain(student) = 0,97 − 0 = **0,97 (TERTINGGI)** → student?
  - Gain(credit_rating) = 0,97 − 0,95 = 0,02
  - student = no → **no**; student = yes → **yes**
- **>40** (5 data: 3 yes, 2 no) → ("LANJUTKAN" di slide, saya lengkapi):
  - credit_rating = fair → (3 yes, 0 no) → **yes**
  - credit_rating = excellent → (0 yes, 2 no) → **no**
  - Gain(credit_rating) = 0,971 (tertinggi); income dan student gain-nya hanya 0,02.

**Tree akhir:**

```
                    age?
          /          |           \
       <=30        31..40         >40
        |            |             |
     student?       YES       credit_rating?
     /     \                    /        \
   no      yes             excellent    fair
   NO      YES                NO         YES
```

**Aturan:** `IF (age<=30 AND student=yes) OR (age=31..40) OR (age>40 AND credit_rating=fair) THEN buys_computer = YES`

### Cara Gini untuk dataset yang sama (bonus kalau soal minta Gini)

`Gini(D) = 1 − (9/14)² − (5/14)² = 0,459`

| Atribut | Gini tertimbang |
|---|---|
| **age** | 5/14·0,48 + 4/14·0 + 5/14·0,48 = **0,343 (TERKECIL → ROOT)** |
| student | 0,367 |
| credit_rating | 0,429 |
| income | 0,440 |

Hasilnya sama: **root = age**.

## 2.5 LATIHAN SLIDE: PlayTennis (dikerjakan lengkap)

Data: 14 hari. PlayTennis = Yes: 9, No: 5.

**Langkah 1. Entropy data**

```
Info(D) = I(9,5) = 0,940
```

**Langkah 2. Hitung tiap atribut**

**Outlook**

| Nilai | Yes | No | Entropy | Hari |
|---|---|---|---|---|
| Sunny | 2 | 3 | 0,971 | D1, D2, D8, D9, D11 |
| Overcast | 4 | 0 | 0 | D3, D7, D12, D13 |
| Rain | 3 | 2 | 0,971 | D4, D5, D6, D10, D14 |

`Info_Outlook = 5/14·0,971 + 4/14·0 + 5/14·0,971 = 0,694`

**Temperature**

| Nilai | Yes | No | Entropy |
|---|---|---|---|
| Hot | 2 | 2 | 1 |
| Mild | 4 | 2 | 0,918 |
| Cool | 3 | 1 | 0,811 |

`Info_Temp = 4/14·1 + 6/14·0,918 + 4/14·0,811 = 0,911`

**Humidity**

| Nilai | Yes | No | Entropy |
|---|---|---|---|
| High | 3 | 4 | 0,985 |
| Normal | 6 | 1 | 0,592 |

`Info_Humidity = 7/14·0,985 + 7/14·0,592 = 0,788`

**Wind**

| Nilai | Yes | No | Entropy |
|---|---|---|---|
| Weak | 6 | 2 | 0,811 |
| Strong | 3 | 3 | 1 |

`Info_Wind = 8/14·0,811 + 6/14·1 = 0,892`

**Langkah 3. Gain**

| Atribut | Gain |
|---|---|
| **Outlook** | 0,940 − 0,694 = **0,246 (TERBESAR → ROOT)** |
| Temperature | 0,029 |
| Humidity | 0,152 |
| Wind | 0,048 |

> Perhatikan: angkanya **identik** dengan contoh buys_computer. Strukturnya sama (9 yes/5 no, pola 2-3 / 4-0 / 3-2). Kalau lihat pola ini di soal, Anda sudah tahu jawabannya.

**Langkah 4. Cabang**

- **Overcast** → semua Yes → daun **Yes**.
- **Sunny** (D1 N, D2 N, D8 N, D9 Y, D11 Y; Info = 0,971):
  - Gain(Humidity) = 0,971 − 0 = **0,971 (TERBESAR)**. High → (0 yes, 3 no) → **No**. Normal → (2 yes, 0 no) → **Yes**.
  - Gain(Temperature) = 0,571, Gain(Wind) = 0,020.
- **Rain** (D4 Y, D5 Y, D6 N, D10 Y, D14 N; Info = 0,971):
  - Gain(Wind) = 0,971 − 0 = **0,971 (TERBESAR)**. Weak → (3 yes, 0 no) → **Yes**. Strong → (0 yes, 2 no) → **No**.
  - Gain(Temperature) = 0,020, Gain(Humidity) = 0,020.

**Tree akhir PlayTennis:**

```
                     Outlook?
          /             |             \
       Sunny         Overcast         Rain
         |              |              |
     Humidity?         YES           Wind?
     /      \                       /     \
   High    Normal               Weak    Strong
    NO      YES                  YES      NO
```

**Aturan:** `PlayTennis = Yes JIKA (Outlook=Overcast) ATAU (Outlook=Sunny DAN Humidity=Normal) ATAU (Outlook=Rain DAN Wind=Weak)`

## 2.6 Kapan dan kenapa Decision Tree

**Kapan dipakai:** data berbentuk atribut-nilai (ideal jika jumlah nilai sedikit, misal panas/sedang/dingin), output **diskrit**, training data boleh tidak lengkap.

| Kelebihan | Kekurangan |
|---|---|
| Mudah diimplementasikan | **Overfitting** (terlalu mengikuti training data, cabang terlalu banyak, merefleksikan noise/outlier, akurasi data baru rendah) |
| Hipotesis mudah dipahami | Data numerik lebih rumit dan bisa kehilangan informasi |
| Efisien | Bisa tumbuh sangat kompleks pada data rumit |

**Mengatasi overfitting:**

- **Pre-pruning:** hentikan pembuatan tree lebih awal (tidak split node jika goodness measure di bawah threshold).
- **Post-pruning:** buang cabang **setelah** tree jadi.

**Pengembangan:** C4.5, C5.0, Conditional Decision Tree, Gradient-boosted Trees, Random Forest.

---

# BAGIAN 3. K-NEAREST NEIGHBOR (KNN)

## 3.1 Konsep

- Metode supervised untuk **klasifikasi** berdasarkan **kedekatan** data baru dengan data latih.
- Keputusan lewat **majority voting** dari k tetangga terdekat.
- Tidak ada fase training sebenarnya (lazy learner). Semua jarak dihitung saat ada data uji.
- Nilai **k** = banyaknya tetangga terdekat yang dilibatkan. Nilai k penting dan mempengaruhi hasil klasifikasi.

## 3.2 Algoritma (urutan WAJIB hafal)

1. Tentukan parameter **k**.
2. Hitung **jarak Euclidean** data uji ke semua data training.
3. **Urutkan** jarak secara **ascending** (kecil ke besar).
4. Ambil **k data teratas**, kumpulkan kelasnya.
5. **Majority voting** → itulah prediksi.

## 3.3 Rumus jarak

| Jarak | Rumus |
|---|---|
| **Euclidean** | √[ Σ (v1(k) − v2(k))² ] |
| **City-block (Manhattan)** | Σ \|v1(k) − v2(k)\| |
| **Chebychev (kotak catur)** | max \|v1(k) − v2(k)\| |
| Minkowski | (Σ \|v1(k) − v2(k)\|^p)^(1/p) |

Lainnya yang disebut di slide: Canberra, Bray-Curtis (Sorensen), Divergensi Kullback-Leibler, Divergensi Jensen-Shannon.

Euclidean 2D: `d = √[(x2−x1)² + (y2−y1)²]`. Euclidean 3D: tambahkan `(z2−z1)²` di dalam akar.

## 3.4 CONTOH 1 dari slide: Kualitas kertas tissue (data baru: X1=7, X2=4)

| X1 | X2 | Y | Jarak ke (7,4) | Urutan |
|---|---|---|---|---|
| 8 | 4 | BAIK | √(1+0) = 1,00 | 1 |
| 4 | 5 | JELEK | √(9+1) = 3,16 | 5 |
| 4 | 6 | JELEK | √(9+4) = 3,61 | 6 |
| 7 | 7 | BAIK | √(0+9) = 3,00 | 4 |
| 5 | 6 | JELEK | √(4+4) = 2,83 | 3 |
| 6 | 5 | BAIK | √(1+1) = 1,41 | 2 |

- **k = 3** → urutan 1, 2, 3 = BAIK, BAIK, JELEK → BAIK 2 : JELEK 1 → **BAIK**
- **k = 4** → urutan 1 sampai 4 = BAIK, BAIK, JELEK, BAIK → BAIK 3 : JELEK 1 → **BAIK**

(Di slide tertulis 3,60 untuk jarak (4,6); nilai tepatnya 3,606 ≈ 3,61. Tidak mengubah urutan.)

## 3.5 CONTOH 2 dari slide: Approval pinjaman (data baru: X1=50, X2=3, X3=40)

| X1 | X2 | X3 | Y | Perhitungan | Jarak | Urutan |
|---|---|---|---|---|---|---|
| 40 | 5 | 60 | TOLAK | √(100+4+400) | 22,45 | 3 |
| 50 | 8 | 40 | TERIMA | √(0+25+0) | 5,00 | 1 |
| 50 | 7 | 30 | TOLAK | √(0+16+100) | 10,77 | 2 |
| 70 | 4 | 60 | TERIMA | √(400+1+400) | 28,30 | 5 |
| 80 | 4 | 80 | TERIMA | √(900+1+1600) | 50,01 | 6 |
| 60 | 6 | 60 | TERIMA | √(100+9+400) | 22,56 | 4 |

- **k = 3** → TERIMA (5,00), TOLAK (10,77), TOLAK (22,45) → TERIMA 1 : TOLAK 2 → **DITOLAK**
- **k = 4** → tambah TERIMA (22,56) → TERIMA 2 : TOLAK 2 → **SERI (voting berimbang)**.
  **Solusi dari slide: kurangi k sebesar 1** (jadi k=3) → **DITOLAK**.

> Tips: pakai **k ganjil** untuk 2 kelas agar tidak seri.

## 3.6 Kelebihan dan kekurangan KNN

| Kelebihan | Kekurangan |
|---|---|
| Cocok untuk data numerik | **Waktu komputasi tinggi** jika data latih besar (semua data diukur jaraknya untuk tiap data uji) |
| Simpel dan intuitif | **Sensitif** terhadap ciri redundan/tidak relevan (solusi: seleksi ciri atau pembobotan ciri) |
| Efektif jika data besar | Tidak diketahui jarak mana yang paling cocok untuk suatu dataset |
| Performa cukup baik | Sensitif terhadap skala fitur |
| Tahan terhadap data latih yang noisy | |

---

# BAGIAN 4. DBSCAN (Density-Based Spatial Clustering of Applications with Noise)

## 4.1 Konsep

DBSCAN adalah algoritma klasterisasi berbasis **kepadatan (density)**.

Keunggulan:
- Dapat **mengidentifikasi outlier (noise)**.
- **Tidak perlu menentukan jumlah klaster** (beda dengan K-Means).
- Mampu mendeteksi klaster **bentuk tidak beraturan** (contoh: dua lingkaran konsentris, di mana K-Means gagal).
- Tahan noise dan bisa menangani klaster berbagai bentuk dan ukuran.

## 4.2 Istilah inti

| Istilah | Arti |
|---|---|
| **ε (Epsilon / Eps)** | Radius untuk menentukan kedekatan antar titik |
| **MinPts** | Jumlah minimum titik untuk membentuk klaster |
| **Core Point** | Titik dengan **cukup tetangga dalam radius ε** (jumlah ≥ MinPts) |
| **Border Point** | Titik yang berada di dekat klaster (di radius ε dari suatu core point) tapi **tidak memenuhi MinPts** sendiri |
| **Noise Point** | Titik yang **tidak termasuk klaster manapun** (bukan core, dan tidak dekat core point manapun) |

**Aturan inklusi dari slide:** titik masuk radius jika **jarak ≤ ε** (sama dengan masih masuk).

**Cara menghitung dari slide:** jumlah titik dalam radius **sudah termasuk titik itu sendiri** (jarak 0 ke dirinya sendiri dihitung "ya"). Core jika `Total ≥ MinPts`.

## 4.3 Cara mengerjakan (resep cepat)

1. Hitung **jarak Euclidean semua pasangan titik** (buat tabel).
2. Untuk tiap titik, daftar **tetangga dengan jarak ≤ ε**.
3. Tentukan **core point**: jumlah titik dalam radius (termasuk dirinya) **≥ MinPts**.
4. Titik non-core yang berada dalam radius suatu core → **border point**.
5. Titik non-core yang tidak dekat core manapun → **noise**.
6. Core point yang saling berdekatan (density reachable) digabung jadi **satu klaster**; border point ikut klaster core-nya.

## 4.4 TUGAS SLIDE: ε = 3,5 dan MinPts = 3 (dikerjakan lengkap)

Data:

| Titik | S1 | S2 | S3 | S4 | S5 | S6 | S7 | S8 |
|---|---|---|---|---|---|---|---|---|
| (x, y) | (5,7) | (8,4) | (3,3) | (4,4) | (3,7) | (6,7) | (6,1) | (5,5) |

**Langkah 1. Matriks jarak Euclidean** (angka yang penting):

| | S1 | S2 | S3 | S4 | S5 | S6 | S7 | S8 |
|---|---|---|---|---|---|---|---|---|
| S1 | 0 | | | | | | | |
| S2 | 4,24 | 0 | | | | | | |
| S3 | 4,47 | 5,10 | 0 | | | | | |
| S4 | 3,16 | 4,00 | 1,41 | 0 | | | | |
| S5 | 2,00 | 5,83 | 4,00 | 3,16 | 0 | | | |
| S6 | 1,00 | 3,61 | 5,00 | 3,61 | 3,00 | 0 | | |
| S7 | 6,08 | 3,61 | 3,61 | 3,61 | 6,71 | 6,00 | 0 | |
| S8 | 2,00 | 3,16 | 2,83 | 1,41 | 2,83 | 2,24 | 4,12 | 0 |

Contoh hitung: S1–S4 = √[(5−4)² + (7−4)²] = √10 = 3,16.

**Langkah 2. Tetangga dengan jarak ≤ 3,5:**

| Titik | Tetangga (jarak ≤ 3,5) | Jumlah + dirinya | ≥ MinPts (3)? |
|---|---|---|---|
| S1 | S4, S5, S6, S8 | 5 | Ya, **Core** |
| S2 | S8 | 2 | Tidak |
| S3 | S4, S8 | 3 | Ya, **Core** |
| S4 | S1, S3, S5, S8 | 5 | Ya, **Core** |
| S5 | S1, S4, S6, S8 | 5 | Ya, **Core** |
| S6 | S1, S5, S8 | 4 | Ya, **Core** |
| S7 | (tidak ada) | 1 | Tidak |
| S8 | S1, S2, S3, S4, S5, S6 | 7 | Ya, **Core** |

**Langkah 3. Klasifikasi titik:**

- **Core:** S1, S3, S4, S5, S6, S8
- **S2:** bukan core, tapi berada dalam radius core S8 (jarak 3,16 ≤ 3,5) → **Border**
- **S7:** bukan core dan tidak ada core dalam radius 3,5 (S2, S3, S4 berjarak 3,61 > 3,5) → **Noise**

**Langkah 4. Klaster:**

Core saling terhubung: S1–S4, S1–S5, S1–S6, S1–S8, S3–S4, S3–S8. Semuanya satu rantai, jadi **satu klaster**.

> **HASIL AKHIR**
> - **Klaster 1 = {S1, S2, S3, S4, S5, S6, S8}** (S2 sebagai border point)
> - **Noise = {S7}**

Catatan: di slide 22 baris S4 tertulis "S1, S3, S8" (S5 terlewat). Yang benar S4 punya tetangga S1, S3, S5, S8. Status core tidak berubah.

## 4.5 CONTOH SLIDE: 16 titik A sampai P, ε = 3 dan MinPts = 4

Data: A(2,1) B(3,2) C(2,4) D(4,3) E(3,5) F(4,6) G(3,8) H(4,9) I(9,1) J(9,3) K(11,2) L(10,4) M(8,9) N(9,10) O(10,11) P(8,11).

Alur di slide (versi pengajar):

| Iterasi | Titik pusat | Density reachable (jarak ≤ 3) | Total | Titik berikutnya |
|---|---|---|---|---|
| 1 | B (acak, unvisited) | A, B, C, D, E | 5 (≥4, core) | E (jarak terjauh dari B = 3,000) |
| 2 | E | B, C, D, E, F, G | 6 (core) | G (terjauh dari E = 3,000) |
| 3 | G | E, F, G, H | 4 (core) | E sudah visited, F sudah border dari E → selesai untuk klaster ini |
| 4 | J (acak lagi) | I, J, K, L | 4 (core) | K |
| 5 | K | I, J, K, L | 4 | Hasil sama, tidak ada titik baru |
| 6 | N (acak) | M, N, O, P | 4 (core) | Hasil sama → **proses selesai** |

**Hasil akhir: 3 klaster, tanpa noise**
- Klaster 1: A, B, C, D, E, F, G, H
- Klaster 2: I, J, K, L
- Klaster 3: M, N, O, P

**Cara menjawab di kuis:** jelaskan alurnya: pilih titik acak yang belum dikunjungi → cari titik dalam radius ε → jika jumlah ≥ MinPts maka core → perluas ke tetangga (density reachable) → ulangi sampai tidak ada titik baru → pilih titik acak berikutnya yang belum dikunjungi → titik yang tidak masuk klaster manapun = noise.

## 4.6 Perbandingan singkat

| | K-Means | DBSCAN |
|---|---|---|
| Jumlah klaster | **Harus ditentukan (k)** | **Tidak perlu** |
| Noise/outlier | Tidak ditangani (semua titik masuk klaster) | **Dideteksi sebagai noise** |
| Bentuk klaster | Cenderung bulat | **Bebas/tidak beraturan** |
| Parameter | k | ε dan MinPts |

---

# BAGIAN 5. HYPERPARAMETER OPTIMIZATION (HPO)

## 5.1 Konsep dasar

- **Hyperparameter** = konfigurasi model yang **ditentukan manusia sebelum pelatihan** dan **tidak dipelajari otomatis dari data**. Contoh: learning rate, epoch, batch size, regularisasi, kedalaman pohon, k pada KNN.
- **Parameter model** (beda!) = dipelajari dari data saat training (contoh: bobot).
- **HPO** = proses mencari kombinasi hyperparameter terbaik, dinilai pada **data validasi** dengan metrik seperti akurasi atau error rate.

**Mengapa perlu:** algoritma dan data yang sama bisa menghasilkan model yang kualitasnya jauh berbeda hanya karena hyperparameter. Pengaturan buruk → **underfitting atau overfitting**. Pengaturan tepat → model menggeneralisasi dengan baik ke data baru.

## 5.2 Langkah-langkah HPO (7 langkah, urut)

1. **Tentukan metrik evaluasi** (error rate, F1-score, RMSE).
2. **Pilih hyperparameter** yang di-tuning (yang paling berpengaruh).
3. **Tentukan ruang pencarian (search space).** Learning rate pakai **skala logaritmik** (misal 0,0001 sampai 0,1), bukan linear.
4. **Pilih metode pencarian** (Grid Search, Random Search, Bayesian Optimization).
5. **Evaluasi dengan validasi yang benar:** validation set terpisah atau cross-validation. **JANGAN pakai test set untuk tuning** agar hasil tidak bias.
6. **Jalankan pencarian dengan anggaran terbatas** (batas jumlah percobaan atau waktu).
7. **Pilih konfigurasi terbaik, latih ulang, uji di test set.** Test set dipakai **sekali saja** di akhir.

## 5.3 Empat metode HPO

| Metode | Cara kerja | Catatan |
|---|---|---|
| **Grid Search** | Mencoba **SELURUH kombinasi** dari kandidat yang ditentukan | Menyeluruh tapi mahal |
| **Random Search** | Mengambil kombinasi **secara acak** dari ruang pencarian; hanya mencoba **sejumlah tertentu** | Lebih hemat dari Grid Search |
| **Bayesian Optimization** | **Belajar dari hasil percobaan sebelumnya** untuk menentukan percobaan berikutnya | Tidak sistematis, tidak acak: berbasis pembelajaran |
| **Evolutionary / Population-based** | Memakai sekumpulan kandidat (populasi), terinspirasi evolusi alam (seleksi, perkawinan, mutasi) | Contoh: GA, PSO, Bee Colony, DE |

## 5.4 Grid Search

**Contoh slide (KNN):**

| Hyperparameter | Kandidat |
|---|---|
| n_neighbors (K) | 3, 5, 7 |
| weights | uniform, distance |
| metric | euclidean, manhattan |

**Jumlah kombinasi = 3 × 2 × 2 = 12 konfigurasi.**

Dengan **5-fold Cross Validation**, tiap konfigurasi dilatih dan diuji 5 kali → **12 × 5 = 60 kali pelatihan.**

**Cross Validation:** data latih dibagi menjadi 5 fold. Tiap putaran, 1 fold jadi data validasi dan 4 fold jadi data latih. Skor akhir = **rata-rata** 5 fold. (Test set tetap di luar, tidak ikut.)

**Contoh hasil slide (rata-rata fold):**

| Konfigurasi | Rata-rata |
|---|---|
| K=3, uniform, euclidean | 91% |
| K=3, distance, euclidean | 92% |
| K=5, uniform, euclidean | 93% |
| **K=5, distance, manhattan** | **94% ← TERBAIK** |
| K=7, uniform, manhattan | 92% |

Ambil konfigurasi dengan rata-rata tertinggi → dipakai untuk **pengujian** (test set).

## 5.5 Random Search

Ruang pencarian di slide: K = {3, 5, 7, 9, 11}, weights = {uniform, distance}, metric = {euclidean, manhattan}.

Total kombinasi = 5 × 2 × 2 = **20**. Grid Search akan mencoba semua 20, sedangkan Random Search hanya mencoba **sejumlah yang ditentukan** (misal 6) yang dipilih acak.

## 5.6 Bayesian Optimization (BO)

Dua komponen utama:

| Komponen | Fungsi |
|---|---|
| **Surrogate Model** | Model probabilistik yang **memperkirakan hubungan antara hyperparameter dan performa**. Belajar dari percobaan sebelumnya untuk **memprediksi performa konfigurasi yang belum diuji**. Yang sering dipakai: **Gaussian Process (GP)**. |
| **Acquisition Function** | **Menentukan kombinasi hyperparameter mana yang sebaiknya diuji berikutnya.** Contoh populer: **Expected Improvement (EI)**. |

**Hafal kalimat kunci:** *Surrogate Model memperkirakan performa, sedangkan Acquisition Function menentukan titik percobaan berikutnya.*

**Acquisition Function mempertimbangkan 2 hal:**
1. **Prediksi accuracy (Mean):** seberapa bagus kemungkinan performanya.
2. **Uncertainty:** seberapa besar ketidakpastian prediksinya.

**Expected Improvement (EI)** = ukuran **seberapa besar harapan peningkatan** performa dibanding hasil terbaik yang sudah ditemukan.

**Contoh slide:** KNN, akurasi K=3: 88%, K=5: 92%, K=7: 95%, K=9: 93%. Untuk K=6, tidak perlu melatih ulang: Surrogate Model memperkirakan akurasinya dari hasil K tetangga yang sudah diketahui, lalu Acquisition Function memilih kandidat paling menarik berikutnya.

## 5.7 Evolutionary / Population-based dan Genetic Algorithm (GA)

- Metode: **Genetic Algorithm (GA), Particle Swarm Optimization (PSO), Bee Colony Optimization, Differential Evolution (DE).**
- **Satu kombinasi hyperparameter = satu individu.**
- GA pada KNN bisa mengoptimalkan: **hyperparameter** (k, metrik jarak, skema bobot), **pemilihan fitur** (fitur dipakai/dibuang), dan **bobot fitur** (pengaruh tiap fitur dalam jarak).

**Istilah GA (sering jadi soal definisi):**

| Istilah | Arti |
|---|---|
| **Individu (kromosom)** | Satu kandidat solusi, misal `[k=7, metric=manhattan, weights=distance]` |
| **Populasi** | Kumpulan individu (misal 20 kandidat) |
| **Fitness** | Skor kualitas individu, biasanya **akurasi cross-validation KNN** dengan pengaturan itu |
| **Seleksi** | Memilih individu **fitness tinggi** sebagai "orang tua" |
| **Crossover** | **Menggabungkan gen** dua orang tua menjadi anak |
| **Mutasi** | **Mengubah sedikit gen secara acak** agar tetap ada variasi |
| **Generasi** | Satu putaran seleksi, crossover, dan mutasi |

## 5.8 Perbandingan 4 metode (cheat sheet jawaban esai)

| | Grid | Random | Bayesian | Evolutionary |
|---|---|---|---|---|
| Strategi | Coba semua kombinasi | Acak, jumlah terbatas | Belajar dari hasil sebelumnya | Populasi: seleksi, crossover, mutasi |
| Memakai hasil sebelumnya? | Tidak | Tidak | **Ya** | Ya (lewat seleksi generasi) |
| Biaya | Tertinggi (kombinasi meledak) | Lebih murah | Efisien pada percobaan | Banyak individu per generasi |
| Komponen kunci | Daftar kandidat | Sampling acak | Surrogate + Acquisition | Populasi, fitness, crossover, mutasi |

---

# BAGIAN 6. LATIHAN SOAL TAMBAHAN (cek pemahaman, jawaban di bawah)

**Soal 1.** Entropy node dengan 4 yes dan 4 no adalah...? Dengan 0 yes dan 8 no?

**Soal 2.** Di Decision Tree, atribut dipilih sebagai root berdasarkan Gain yang ...? Jika memakai Gini, dipilih yang ...?

**Soal 3.** Pada KNN dengan k=4 terjadi voting 2:2. Apa yang dilakukan menurut materi?

**Soal 4.** Ada 4 hyperparameter dengan kandidat 3, 2, 2, 4. Dengan 5-fold CV dan Grid Search, berapa kali model dilatih?

**Soal 5.** Dalam DBSCAN, titik X bukan core tapi berjarak ≤ ε dari core point. Statusnya?

**Soal 6.** Apa beda Surrogate Model dan Acquisition Function?

**Soal 7.** Kenapa test set tidak boleh dipakai untuk tuning?

**Soal 8.** Apa kelebihan DBSCAN dibanding K-Means? (sebutkan 3)

**Soal 9.** Data baru (5,5) dengan data latih: (3,5)=A, (6,5)=B, (5,8)=A, (4,4)=B. k=3. Kelas?

**Soal 10.** Apa itu overfitting pada Decision Tree dan dua cara mengatasinya?

---

## Jawaban

1. **1** dan **0**.
2. Gain **terbesar**. Gini **terkecil**.
3. Kurangi k satu (k=3) dan voting ulang.
4. 3 × 2 × 2 × 4 = 48 kombinasi × 5 fold = **240 kali pelatihan**.
5. **Border point.**
6. Surrogate **memperkirakan performa** konfigurasi yang belum diuji. Acquisition **memilih konfigurasi mana yang diuji berikutnya** (berdasar mean dan uncertainty).
7. Agar hasil akhir **tidak bias**. Test set hanya dipakai **sekali di akhir** untuk mengukur performa sebenarnya. Tuning memakai validation set atau cross-validation.
8. Tidak perlu menentukan jumlah klaster; dapat mendeteksi outlier/noise; dapat menemukan klaster berbentuk tidak beraturan.
9. Jarak ke (5,5): A(3,5) = 2,00; B(6,5) = 1,00; A(5,8) = 3,00; B(4,4) = 1,41. Urutan: B(1,00), B(1,41), A(2,00) → **B (2:1)**.
10. Overfitting = tree terlalu mengikuti training data (cabang terlalu banyak, ikut noise/outlier), akurasi data baru rendah. Solusi: **pre-pruning** (hentikan pembuatan tree lebih awal) dan **post-pruning** (buang cabang setelah tree jadi).

---

# CHECKLIST SEBELUM KUIS

- [ ] Hafal 4 rumus: **Entropy, Info_A(D), Gain, Gini**
- [ ] Hafal tabel pintas entropy (bagian 2.3)
- [ ] Hafal 5 langkah algoritma KNN dan rumus Euclidean
- [ ] Hafal definisi **core, border, noise**, ε, MinPts
- [ ] Tahu aturan DBSCAN: jarak **≤ ε** masuk radius, jumlah titik **termasuk dirinya**
- [ ] Hafal 7 langkah HPO, 4 metode, dan peran Surrogate vs Acquisition
- [ ] Hafal istilah GA (individu, populasi, fitness, seleksi, crossover, mutasi, generasi)
- [ ] Ingat jawaban tiga latihan: PlayTennis (root **Outlook**), DBSCAN S1 sampai S8 (**1 klaster + S7 noise**), KNN (**BAIK**, **DITOLAK**)

**Tips kuis:**
1. Kalau soal menyuruh "buat Decision Tree", **tulis perhitungan Gain tiap atribut dulu**, baru gambar tree. Nilai tinggi ada di langkah hitungnya.
2. Kalau hasil hitungan Anda berbeda tipis di desimal ketiga, itu wajar (pembulatan). Yang penting atribut terpilih sama.
3. Pada DBSCAN, **buat tabel jarak dulu**, jangan langsung menebak dari gambar.
