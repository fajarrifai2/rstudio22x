### 1. Persiapan Awal: Instalasi dan Setup R Studio
Jika Anda belum punya R dan R Studio, ikuti langkah ini. (Jika sudah, skip ke langkah 3.)

#### Langkah 1: Install R
- Kunjungi situs resmi: https://cran.r-project.org/
- Pilih mirror terdekat (misalnya, Indonesia: IPB atau UI).
- Download versi terbaru untuk OS Anda (Windows/Mac/Linux). Ukuran ~100MB.
- Install seperti software biasa (jalankan installer, ikuti wizard).
- Verifikasi: Buka Command Prompt/Terminal, ketik `R` (atau jalankan R.exe). Jika muncul prompt `>`, sukses.

#### Langkah 2: Install R Studio
- Kunjungi: https://posit.co/download/rstudio-desktop/
- Download versi gratis (RStudio Desktop Open Source Edition).
- Install seperti biasa.
- Buka R Studio: Akan otomatis terhubung ke R. Jika error, pastikan R terinstall dulu.

#### Langkah 3: Setup Environment di R Studio
1. Buka R Studio.
2. Di Console (panel bawah kiri), ketik perintah satu per satu dan tekan Enter untuk jalankan.
3. Install package yang diperlukan (hanya sekali, kecuali update):
   ```r
   install.packages(c("ggplot2", "corrplot"))  # ggplot2 untuk visualisasi, corrplot untuk matriks korelasi
   ```
   - Ini akan download ~50-100MB. Tunggu hingga selesai (lihat progress di Console).
   - Jika error "no package called", jalankan ulang.

4. Load library dan dataset:
   ```r
   library(ggplot2)     # Load ggplot2
   library(corrplot)    # Load corrplot (untuk Exercise 4)
   data(mtcars)         # Load dataset mtcars (32 baris, 11 kolom tentang mobil)
   head(mtcars)         # Preview 6 baris pertama
   ```
   - Output `head(mtcars)`: Tabel dengan kolom seperti `mpg` (efisiensi bahan bakar), `cyl` (silinder), `hp` (horsepower), `wt` (berat), dll.
   - Simpan script: File > New File > R Script. Ketik kode di sini, lalu Ctrl+Enter untuk jalankan baris per baris.

5. Verifikasi setup:
   ```r
   str(mtcars)  # Harus tampil: 'data.frame': 32 obs. of 11 variables
   dim(mtcars)  # Output: [1] 32 11
   ```
   - Jika error, restart R Studio (Session > Restart R).

**Tips R Studio:**
- Panel: Source (script), Console (jalankan kode), Environment (lihat variabel), Plots (lihat grafik).
- Jalankan kode: Highlight baris, tekan Ctrl+Enter (Windows) atau Cmd+Enter (Mac).
- Save project: File > Save As > nama_file.R. Atau buat R Markdown untuk report (lihat bagian akhir).

### 2. Exercise 1: Basic Data Structure and Dimensions
**Tujuan:** Pahami bentuk dan ukuran dataset.

**Langkah Lengkap:**
1. Di script baru, ketik dan jalankan:
   ```r
   # Exercise 1: Struktur dan Dimensi
   str(mtcars)  # Overview lengkap: tipe data, contoh nilai
   ```
   - Output: `num [1:32]` untuk variabel numerik seperti `mpg`. `cyl`, `vs`, dll. adalah integer/factor.

2. Cek dimensi:
   ```r
   dim(mtcars)        # [1] 32 11 (baris x kolom)
   nrow(mtcars)       # 32 observasi (mobil)
   ncol(mtcars)       # 11 variabel
   names(mtcars)      # Daftar nama kolom: "mpg" "cyl" "disp" "hp" "drat" "wt" "qsec" "vs" "am" "gear" "carb"
   ```

3. Cek tipe variabel spesifik:
   ```r
   class(mtcars$mpg)  # "numeric"
   class(mtcars$cyl)  # "numeric" (tapi bisa diubah ke factor: mtcars$cyl <- as.factor(mtcars$cyl))
   ```

**Output yang Diharapkan:** Dataset adalah data frame 32x11, mostly numeric.
**Insight:** Ini data tabular siap analisis. Jika dimensi salah, cek apakah `data(mtcars)` dijalankan.
**Troubleshooting:** Jika `str()` error, restart R.

**Tugas Latihan:** Ubah `cyl` jadi factor dan jalankan `str()` lagi. Apa bedanya?

### 3. Exercise 2: Summary Statistics
**Tujuan:** Hitung statistik deskriptif untuk variabel utama.

**Langkah Lengkap:**
1. Summary keseluruhan:
   ```r
   # Exercise 2: Summary Statistics
   summary(mtcars)  # Min, Q1, Median, Mean, Q3, Max untuk semua variabel
   ```
   - Fokus: `mpg` (Mean=20.09, Median=19.2), `hp` (Mean=146.7), `wt` (Mean=3.217).

2. Statistik spesifik:
   ```r
   # Untuk mpg
   mean(mtcars$mpg)     # 20.09062
   median(mtcars$mpg)   # 19.2
   sd(mtcars$mpg)       # 6.026948 (penyebaran)
   range(mtcars$mpg)    # [1] 10.4 33.9 (min-max)
   quantile(mtcars$mpg) # Kuartil lengkap

   # Untuk hp
   summary(mtcars$hp)   # Min=52, Max=335

   # Untuk wt
   summary(mtcars$wt)   # Min=1.513, Max=5.424

   # Untuk cyl (kategorikal: gunakan table)
   table(mtcars$cyl)    # 4:11, 6:7, 8:14 mobil
   ```

**Output yang Diharapkan:** Tabel summary dengan nilai numerik. `table()` untuk frekuensi.
**Insight:** Distribusi `mpg` skewed (median < mean), ada variasi besar di `hp`.
**Troubleshooting:** Jika NaN, cek data kosong: `any(is.na(mtcars))` (harus FALSE).

**Tugas Latihan:** Hitung variance `wt` dengan `var(mtcars$wt)`. Bandingkan dengan sd.

### 4. Exercise 3: Data Visualization - Basic Plots
**Tujuan:** Buat grafik dasar untuk eksplorasi visual.

**Langkah Lengkap:**
1. Scatter plot (mpg vs hp):
   ```r
   # Exercise 3: Visualisasi Dasar
   plot(mtcars$hp, mtcars$mpg,
        main = "Scatter Plot: MPG vs Horsepower",
        xlab = "Horsepower (hp)",
        ylab = "Miles per Gallon (mpg)",
        pch = 16, col = "blue", cex = 1.2)  # pch=shape, cex=ukuran titik
   abline(lm(mpg ~ hp, data=mtcars), col="red")  # Tambah garis regresi (opsional)
   ```
   - Output: Plot di panel Plots. Tren negatif terlihat.

2. Histogram mpg:
   ```r
   hist(mtcars$mpg,
        main = "Histogram of MPG",
        xlab = "MPG",
        ylab = "Frequency",
        col = "lightblue",
        breaks = 8,  # Jumlah bin
        border = "black")
   ```

3. Boxplot mpg by cyl:
   ```r
   boxplot(mpg ~ cyl, data = mtcars,
           main = "Boxplot: MPG by Number of Cylinders",
           xlab = "Cylinders",
           ylab = "MPG",
           col = c("red", "orange", "blue"),
           notch = TRUE)  # Notch untuk confidence interval
   ```

4. Upgrade ke ggplot2 (lebih modern):
   ```r
   # Scatter dengan ggplot
   ggplot(mtcars, aes(x = hp, y = mpg)) +
     geom_point(color = "blue", size = 2) +
     geom_smooth(method = "lm", se = TRUE, color = "red") +  # Garis + interval
     labs(title = "MPG vs HP (ggplot)", x = "HP", y = "MPG") +
     theme_minimal()

   # Histogram ggplot
   ggplot(mtcars, aes(x = mpg)) +
     geom_histogram(bins = 8, fill = "lightblue", color = "black") +
     labs(title = "Histogram MPG", x = "MPG", y = "Count")

   # Boxplot ggplot
   ggplot(mtcars, aes(x = factor(cyl), y = mpg, fill = factor(cyl))) +
     geom_boxplot() +
     labs(title = "Boxplot MPG by Cyl", x = "Cylinders", y = "MPG") +
     theme_minimal()
   ```
   - Output: Grafik lebih cantik, otomatis di panel Plots.

**Output yang Diharapkan:** 3-6 plot muncul. Zoom/export: Klik Export di panel Plots.
**Insight:** Outlier di hp tinggi (mpg rendah). 4-cyl paling efisien.
**Troubleshooting:** Jika plot kosong, cek `dev.off()` untuk reset. Install ggplot jika error.

**Tugas Latihan:** Buat scatter `mpg` vs `wt`. Tambah color berdasarkan `cyl` di ggplot: `aes(color = factor(cyl))`.

### 5. Exercise 4: Correlation Analysis
**Tujuan:** Analisis hubungan antar variabel.

**Langkah Lengkap:**
1. Matriks korelasi:
   ```r
   # Exercise 4: Korelasi
   # Korelasi semua variabel numerik
   cor_matrix <- cor(mtcars)  # Pearson correlation
   print(round(cor_matrix, 2))  # Bulatkan ke 2 desimal

   # Fokus subset (exclude faktor)
   cor_subset <- cor(mtcars[, c("mpg", "cyl", "disp", "hp", "wt", "qsec")])
   print(cor_subset)
   ```

2. Korelasi spesifik:
   ```r
   cor(mtcars$mpg, mtcars$hp)   # -0.776 (negatif kuat)
   cor(mtcars$mpg, mtcars$wt)   # -0.887 (terkuat)
   cor(mtcars$mpg, mtcars$disp) # -0.848
   ```

3. Visualisasi matriks:
   ```r
   corrplot(cor_matrix, method = "color", type = "upper", order = "hclust",
            tl.cex = 0.8, tl.col = "black", title = "Correlation Matrix")
   ```
   - Output: Heatmap di Plots. Warna biru=positif, merah=negatif.

**Output yang Diharapkan:** Matriks dengan nilai -1 hingga 1. `mpg` paling berkorelasi negatif dengan `wt` dan `disp`.
**Insight:** Variabel seperti `hp` dan `wt` saling positif, tapi buruk untuk `mpg`.
**Troubleshooting:** Jika corrplot error, install ulang. Gunakan `round()` jika terlalu banyak desimal.

**Tugas Latihan:** Hitung korelasi `hp` vs `disp`. Apa artinya? (Positif: engine besar = tenaga lebih).

### 6. Exercise 5: Subsetting and Filtering
**Tujuan:** Ekstrak subset data berdasarkan kondisi.

**Langkah Lengkap:**
1. Subset mpg > 20:
   ```r
   # Exercise 5: Subsetting
   high_mpg <- subset(mtcars, mpg > 20)
   dim(high_mpg)      # [1] 14 11
   head(high_mpg)     # Preview
   summary(high_mpg$mpg)  # Mean ~25.3

   # Alternatif dengan indexing
   high_mpg2 <- mtcars[mtcars$mpg > 20, ]
   identical(high_mpg, high_mpg2)  # TRUE
   ```

2. Subset cyl == 6:
   ```r
   cyl6 <- subset(mtcars, cyl == 6)
   nrow(cyl6)         # 7
   mean(cyl6$mpg)     # ~19.74
   summary(cyl6[, c("mpg", "hp", "wt")])  # Summary kolom spesifik
   ```

3. Subset gabungan (mpg >20 & cyl==4):
   ```r
   efficient <- subset(mtcars, mpg > 20 & cyl == 4)
   print(efficient[, c("model", "mpg", "cyl", "hp")])  # Tampilkan (mtcars butuh $model? Wait, mtcars tak punya 'model', ganti ke rownames)
   rownames(efficient)  # Nama mobil seperti "Mazda RX4"
   ```

**Output yang Diharapkan:** Subset baru muncul di Environment. Gunakan `View(high_mpg)` untuk lihat tabel.
**Insight:** Subset cyl=6 punya mpg lebih rendah dari overall.
**Troubleshooting:** Jika subset kosong, cek kondisi (e.g., `mpg >= 20`). Gunakan `&` untuk AND, `|` untuk OR.

**Tugas Latihan:** Subset hp <100, hitung mean(wt): `mean(subset(mtcars, hp < 100)$wt)` (~2.5).

### 7. Dokumentasi dan Report (Opsional tapi Direkomendasikan)
Untuk tugas, buat report rapi:
1. File > New File > R Markdown.
2. Pilih Document > knit to HTML/PDF.
3. Di file .Rmd, tambah kode dari atas dengan chunk: ```` ```{r} kode di sini ```` ````.
4. Tambah teks: # Judul, ## Exercise 1, dll. Interpretasi hasil.
5. Knit: Klik tombol Knit (atau Ctrl+Shift+K). Output: File HTML dengan kode, plot, dan teks.

**Contoh Chunk di Rmd:**
````
```{r setup, include=FALSE}
knitr::opts_chunk$set(echo = TRUE)
library(ggplot2)
data(mtcars)
```

## Exercise 1
```{r}
str(mtcars)
```
Interpretasi: Dataset punya 32 observasi...
````

### Tips Akhir dan Troubleshooting Umum
- **Waktu Eksekusi:** Jalankan satu exercise per script terpisah untuk organisasi.
- **Error Umum:**
  - "Object not found": Jalankan `data(mtcars)` dulu.
  - "Package not installed": Install ulang.
  - Plot tidak muncul: `windows()` (Windows) atau `quartz()` (Mac) untuk buka window baru.
  - Memory low: Restart R (Session > Restart R).
- **Belajar Lebih Lanjut:** Jalankan `?function` (e.g., `?plot`) untuk help. Coba `help(mtcars)` untuk deskripsi dataset.
- **Insight Keseluruhan:** Dari exercise ini, Anda belajar eksplorasi data dasar: dari struktur ke visual dan subset. `mtcars` tunjukkan pola otomotif (efisiensi vs performa).
- **Backup:** Save script sering. Jika stuck, bagikan error message (copy dari Console) untuk bantuan lebih lanjut.
