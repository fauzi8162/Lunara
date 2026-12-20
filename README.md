# Lunara — Pencatat Siklus Menstruasi & Analisis Masa Subur

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)
![JavaScript](https://img.shields.io/badge/Vanilla_JS-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Local-First](https://img.shields.io/badge/Storage-IndexedDB_%2B_LocalStorage-0D9488?style=flat-square)
![Privacy](https://img.shields.io/badge/Privacy-100%25_Offline_%2F_No_Server-E11D48?style=flat-square)

**Lunara** adalah aplikasi web *single-file* bergaya feminin dan modern untuk mencatat siklus menstruasi, memprediksi haid berikutnya serta ovulasi, menganalisis status normalitas siklus, dan memetakan peluang kehamilan (HB) harian berdasarkan model ilmiah. Seluruh data disimpan **100% secara lokal** di browser perangkat pengguna tanpa server maupun pengiriman data ke pihak ketiga.

---

## Daftar Isi

- [Fitur Utama](#fitur-utama)
- [Pratinjau Tampilan](#pratinjau-tampilan)
- [Metodologi & Landasan Ilmiah](#metodologi--landasan-ilmiah)
- [Teknologi & Penyimpanan Data](#teknologi--penyimpanan-data)
- [Cara Menjalankan](#cara-menjalankan)
- [Publikasi Gratis ke GitHub Pages](#publikasi-gratis-ke-github-pages)
- [Struktur Proyek](#struktur-proyek)
- [Privasi & Backup Data](#privasi--backup-data)
- [Disclaimer Medis](#disclaimer-medis)
- [Rencana Pengembangan](#rencana-pengembangan)
- [Lisensi](#lisensi)

---

## Fitur Utama

### 1. Peta Siklus Melingkar Interaktif (Beranda)
- Grafik lingkaran siklus yang dibaca searah jarum jam mulai dari posisi jam 12 (**Awal Haid / HPHT**).
- Dilengkapi **7 titik penanda & garis penunjuk (*callout lines*)** lengkap dengan tanggal otomatis yang disusun agar tidak saling bertumpuk maupun bersilangan:
  - **Awal Haid** (merah)
  - **Suci / Est. Suci** (toska)
  - **Awal Masa Subur** (hijau)
  - **Ovulasi** (ungu)
  - **Akhir Ovulasi** (hijau tua)
  - **Hari ini** (merah tebal, termasuk penanda *Telat* bila melewati prediksi)
  - **Prediksi Haid** (lingkaran merah putus-putus)
- Tombol toggle **Label Garis: Aktif / Ringkas** untuk beralih antara tampilan grafik berlabel lengkap atau tampilan minimalis.
- **4 Kartu KPI Utama**: HPHT Terakhir (lengkap dengan tombol cepat *Isi Suci*), Prediksi Haid Berikutnya, Prediksi Ovulasi & Rentang Masa Subur, serta Peluang HB Hari Ini.
- **Prediksi 7 Hari ke Depan**: Strip harian yang dapat diklik langsung menuju detail tanggal pada tab Kalender.
- **Status Normalitas Siklus (FIGO 2018 & ACOG)**: Memberikan indikator yang jelas (*Normal & Teratur*, *Siklus Pendek*, *Siklus Panjang*, *Sedikit Tidak Teratur*, *Durasi Memanjang*, atau *Data Belum Cukup* lengkap dengan tombol **`+ Isi Data Haid Sebelumnya`**).

### 2. Modal Pencatatan Periode yang Intuitif
- Menampilkan ringkasan **Data Siklus Haid Tersimpan** di bagian atas modal (*Terbaru* dan *Sebelumnya*), dilengkapi tombol **Lihat Data Lengkap** tanpa harus meninggalkan modal.
- Pemisahan visual tegas antara **Mode Tambah** dan **Mode Edit** (dengan tombol *Batal Edit / Tambah Baru*) agar pengguna tidak keliru saat ingin menambahkan catatan periode lama.
- Validasi otomatis untuk mencegah duplikasi tanggal mulai haid (HPHT), memastikan tanggal suci berada setelah HPHT, serta menampilkan perkiraan tanggal periode sebelumnya saat baru terdapat 1 catatan.
- Dukungan pencatatan opsional **Volume Darah (*Flow*)**: ringan, sedang, atau deras, beserta catatan gejala/keluhan.

### 3. Kalender Bulanan Interaktif
- Pewarnaan intuitif untuk **Haid Tercatat** (merah muda), **Prediksi Haid** (arsir putus-putus), **Masa Subur** (hijau), dan **Ovulasi** (ungu dengan ikon bintang).
- Setiap tanggal menampilkan estimasi persentase peluang HB harian.
- Panel detail tanggal menunjukkan hari siklus, fase, hormon dominan, rekomendasi kontekstual (termasuk tips promil), serta tombol aksi cepat untuk mencatat mulai haid atau menyetel tanggal suci tepat di tanggal yang dipilih.

### 4. Analisis Masa Subur & Rekomendasi HB
- **Kurva Peluang HB per Hari Siklus** interaktif berbasis Chart.js.
- **Rencana Tanggal & Rekomendasi HB** yang dibagi per zona: *Setelah Suci (+3 hari)*, *Awal Masa Subur*, *Puncak Subur & Ovulasi*, dan *Pasca-Ovulasi / Pra-Haid*.
- **Grafik Riwayat Panjang Siklus** (diagram batang) untuk membandingkan siklus dari waktu ke waktu terhadap rentang normal FIGO.

### 5. Multi-Profil, Onboarding & Mode Demo
- Pengisian awal yang sederhana: cukup **Nama Profil**, **HPHT**, dan opsional **Tanggal Suci** serta **Tanggal Lahir**.
- Pengaturan lanjutan opsional: estimasi awal siklus (20--45 hari), panjang fase luteal (10--17 hari), tujuan pemantauan (*Umum*, *Promil*, atau *Kenali Masa Subur*), dan opsi mengabaikan siklus ekstrem ($> 60$ hari).
- Tombol **Coba Data Contoh (Demo)** untuk langsung mengeksplorasi seluruh grafik dan kalender menggunakan data simulasi.
- Dukungan **Multi-Profil**: tambah, beralih, ubah pengaturan, atau hapus profil dari header maupun tab *Profil & Data*.

### 6. Tema Gelap / Terang & Responsif
- Mendukung **Dark Mode** dan **Light Mode** secara otomatis mengikuti preferensi sistem atau tombol pengubah tema (tersimpan di `localStorage`).
- Desain responsif dengan navigasi tab di desktop dan bilah navigasi bawah (*bottom navigation bar*) di perangkat seluler.

---

## Pratinjau Tampilan

> *Tip: Setelah mengunggah proyek ini ke GitHub, Anda dapat menambahkan tangkapan layar aplikasi di folder `screenshots/` lalu mengganti baris di bawah ini.*

- **Beranda & Peta Siklus** — Ringkasan harian, lingkaran siklus berlabel, status normalitas, dan proyeksi 7 hari.
- **Kalender Bulanan** — Visualisasi fase haid, masa subur hijau, puncak ovulasi ungu, dan detail per tanggal.
- **Masa Subur & HB** — Kurva probabilitas konsepsi dan riwayat panjang siklus.

---

## Metodologi & Landasan Ilmiah

Lunara menghitung prediksi siklus dan peluang konsepsi harian dengan mengacu pada publikasi medis dan statistik reproduksi berikut:

1. **Standar Normalitas Siklus — FIGO (2018) & ACOG**
   - Rentang panjang siklus normal: $24\text{--}38$ hari untuk dewasa (atau $21\text{--}45$ hari untuk usia $< 20$ tahun).
   - Batas variasi antar siklus: $\le 7$ hari (usia $26\text{--}41$ tahun) atau $\le 9$ hari untuk kelompok usia lainnya.
   - Durasi haid normal: $\le 8$ hari.
   - Jika variasi antar siklus melebihi $7$ hari, batas jendela subur diperluas menggunakan pendekatan **Ogino-Knaus** (`minCycle - 18` hingga `maxCycle - 11`).

2. **Probabilitas Konsepsi Harian — Wilcox et al. (1995, *NEJM*; 2000, *BMJ*) & Dunson et al. (1999, *Human Reproduction*)**
   Probabilitas dasar relatif terhadap hari ovulasi $O$:

   | Hari Relatif ke Ovulasi ($d - O$) | $-6$ | $-5$ | $-4$ | $-3$ | $-2$ | $-1$ | $0$ (Ovulasi) | $+1$ |
   | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
   | Peluang Dasar | $1\%$ | $10\%$ | $16\%$ | $14\%$ | $27\%$ | $31\%$ | $33\%$ | $2\%$ |

3. **Konvolusi Gaussian untuk Ketidakpastian Ovulasi**
   Untuk merepresentasikan pergeseran waktu ovulasi alami antar siklus, Lunara melakukan konvolusi bobot Gaussian campuran terhadap peluang dasar pada rentang pergeseran $k \in [-16, 16]$:

   $$w(k) = 0.92 \cdot \mathcal{G}(k, 0, \sigma) + 0.08 \cdot \mathcal{G}(k, 0, 5.5)$$

   Nilai simpangan $\sigma$ disesuaikan otomatis dari simpangan baku riwayat siklus pengguna (dibatasi pada rentang $1.5 \le \sigma \le 5.5$ hari; standar awal $2.6$ hari jika riwayat belum mencukupi).

4. **Penyesuaian Usia Opsional — Dunson et al. (2002, *Human Reproduction*)**
   Jika pengguna mengisi tanggal lahir, probabilitas harian dikalikan faktor penyesuaian usia:

   | Rentang Usia (tahun) | $\le 26$ | $27\text{--}29$ | $30\text{--}34$ | $35\text{--}39$ | $\ge 40$ |
   | --- | :---: | :---: | :---: | :---: | :---: |
   | Faktor Pengali | $1.00$ | $0.90$ | $0.80$ | $0.58$ | $0.35$ |

   Hasil akhir dibatasi secara realistis antara $0.5\%$ hingga $34\%$ agar aplikasi tidak pernah mengklaim peluang kehamilan $0\%$ mutlak pada metode kalender.

---

## Teknologi & Penyimpanan Data

- **Arsitektur**: *Single-file HTML* (`index.html`) — tanpa bundler, tanpa Node.js, tanpa server backend.
- **Antarmuka**: HTML5, [Tailwind CSS](https://tailwindcss.com/) (CDN), Google Fonts (*Plus Jakarta Sans* & *Playfair Display*), dan [Lucide Icons](https://lucide.dev/) (CDN).
- **Visualisasi Data**: SVG kustom dinamis (peta siklus melingkar) dan [Chart.js v4.4.3](https://www.chartjs.org/) (CDN) untuk kurva peluang HB dan grafik riwayat siklus.
- **Penyimpanan Lokal**:
  - Utama: **IndexedDB** (`LunaraDB` versi `1` dengan object store `profiles` dan `meta`).
  - Fallback otomatis: `localStorage` (`lunara_profiles`, `lunara_meta_*`, dan `lunara_theme`).
  - Meminta izin penyimpanan persisten browser (`navigator.storage.persist()`) agar data lebih tahan dari pembersihan cache otomatis.

> *Catatan: Karena Tailwind CSS, Lucide Icons, Chart.js, dan font dimuat melalui CDN, koneksi internet diperlukan saat membuka halaman pertama kali agar tampilan dan grafik termuat sempurna. Meskipun demikian, data siklus Anda **tidak pernah** dikirim keluar dari perangkat.*

---

## Cara Menjalankan

Tidak diperlukan proses instalasi maupun *build*.

1. **Unduh atau Clone repositori ini:**
   ```bash
   git clone https://github.com/USERNAME/NAMA-REPO.git
   cd NAMA-REPO
   ```
2. **Buka aplikasi:**
   Klik dua kali file `index.html` untuk langsung membukanya di browser modern (Chrome, Edge, Firefox, atau Safari).
3. **Opsional — Jalankan dengan server lokal:**
   Jika ingin mencoba fitur penyimpanan persisten pada origin HTTP lokal, Anda bisa menggunakan ekstensi *Live Server* di VS Code atau menjalankan:
   ```bash
   python -m http.server 8000
   ```
   Lalu buka `http://localhost:8000` di browser.

---

## Publikasi Gratis ke GitHub Pages

Karena seluruh aplikasi berada di satu file `index.html`, Lunara sangat mudah diakses dari HP maupun laptop melalui **GitHub Pages**:

1. Unggah `index.html` dan `README.md` ke repositori GitHub Anda.
2. Buka tab **Settings** $\rightarrow$ **Pages** di repositori tersebut.
3. Pada bagian **Build and deployment** $\rightarrow$ **Source**, pilih **Deploy from a branch**.
4. Pilih branch `main` (folder `/ (root)`), lalu klik **Save**.
5. Tunggu beberapa saat hingga tautan `https://USERNAME.github.io/NAMA-REPO/` aktif.

> *Pengguna dapat menambahkan tautan tersebut ke layar utama ponsel (**Add to Home Screen**) untuk pengalaman layaknya aplikasi mobile.*

---

## Struktur Proyek

```text
.
├── index.html    # Seluruh kode aplikasi Lunara (HTML, CSS, JS, & Engine Siklus)
└── README.md     # Dokumentasi proyek
```

---

## Privasi & Backup Data

- **Tanpa Akun & Tanpa Server**: Seluruh catatan tersimpan lokal pada browser perangkat yang digunakan.
- **Ekspor & Impor JSON**: Cadangkan semua profil dan riwayat ke file `lunara-backup-YYYY-MM-DD.json`. Saat mengimpor ulang, tersedia opsi **Gabungkan dengan Data Saat Ini** atau **Timpa Semua Data Lama**.
- **Ekspor CSV Medis**: Unduh riwayat periode aktif ke file `lunara-riwayat-<nama>.csv` yang mudah dibuka di Excel/Google Sheets atau ditunjukkan saat berkonsultasi dengan dokter/bidan.
- **Penting**: Menghapus *site data* / cache penyimpanan browser atau berpindah perangkat tanpa backup akan menghilangkan data lokal. Lakukan ekspor JSON secara berkala.

---

## Disclaimer Medis

Perhitungan **Lunara** disusun berdasarkan statistik kalender untuk tujuan **edukasi dan pemantauan pribadi**. Aplikasi ini **bukan pengganti diagnosis dokter kandungan/bidan** dan **tidak boleh digunakan sebagai alat kontrasepsi medis**. Segera konsultasikan ke tenaga kesehatan profesional apabila mengalami siklus yang sangat tidak teratur, perdarahan berkepanjangan ($> 8$ hari), nyeri hebat, atau keterlambatan haid yang signifikan.

---

## Rencana Pengembangan

Beberapa ide pengembangan lanjutan yang dapat ditambahkan di versi berikutnya:
- [ ] Dukungan PWA (*manifest.json* & *service worker*) agar 100% dapat dibuka tanpa internet setelah kunjungan pertama.
- [ ] Pengingat lokal / ekspor jadwal prediksi haid & masa subur ke file kalender (`.ics`).
- [ ] Pencatatan gejala harian tambahan (suhu basal tubuh/BBT, lendir serviks, suasana hati, hasil tes LH/ovulasi).
- [ ] Kunci PIN opsional untuk privasi tambahan pada perangkat bersama.

---

## Lisensi

Proyek ini dapat dirilis di bawah lisensi **MIT** (silakan tambahkan file `LICENSE` di repositori Anda apabila ingin membagikannya sebagai proyek *open-source*).