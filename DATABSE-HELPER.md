Tentu, saya bantu petakan struktur database Anda. Ini adalah langkah yang sangat bagus untuk memahami alur data dalam aplikasi.

Berdasarkan file SQL yang Anda berikan, saya bisa melihat ada pola yang jelas dalam penamaan tabel, terutama penggunaan prefix `m` (Master) dan `tr` (Transaksi).

Mari kita bedah bersama.

---

## 🏁 Analisis Awal: Master vs. Transaksi

Pertama, mari kita bedakan kedua jenis data ini dalam konteks database Anda.

* **Data Master (Data Referensi):** Ini adalah data yang relatif statis dan menjadi acuan untuk data transaksi. Data ini jarang berubah. Contohnya adalah daftar provinsi, daftar kategori, atau daftar mitra. Di database Anda, ini sering diawali dengan `m` atau merupakan data geografis.
* **Data Transaksi (Data Proses Bisnis):** Ini adalah data dinamis yang mencatat aktivitas atau kejadian bisnis. Data ini terus bertambah seiring penggunaan aplikasi. Contohnya adalah data program yang dibuat, laporan kegiatan yang diisi, atau data MEALS. Di database Anda, ini jelas ditandai dengan prefix `tr`.
* **Data Sistem & Logging:** Ini adalah data pendukung aplikasi, seperti data pengguna, hak akses, log aktivitas, dan media.

### 📁 Data Master (Data Referensi)

Ini adalah data-data acuan yang Anda gunakan di seluruh aplikasi:

* **Data Wilayah:**
    * `country` [sumber 9]
    * `provinsi` [sumber 70]
    * `kabupaten` [sumber 15]
    * `kecamatan` [sumber 17]
    * `kelurahan` [sumber 19]
    * `dusun` [sumber 11]
* **Data Kategori & Jenis (Prefix `m`):**
    * `master_jenis_kelompok` [sumber 21]
    * `mjabatan` [sumber 28]
    * `mjenisbantuan` [sumber 30]
    * `mjeniskegiatan` [sumber 32]
    * `mkaitansdg` [sumber 34]
    * `mkategorilokasikegiatan` [sumber 36]
    * `mkelompokmarjinal` [sumber 38]
    * `mkomponenmodel` [sumber 40]
    * `msatuan` [sumber 54]
    * `msektor` [sumber 56]
    * `mtargetreinstra` [sumber 58]
* **Data Pihak Eksternal (Prefix `m`):**
    * `mpartner` (Mitra) [sumber 46]
    * `mpendonorkategori` [sumber 50]
    * `mpendonor` (Donor) [sumber 48]
    * `mperan` (Peran dalam program/kegiatan) [sumber 52]

### 🔄 Data Transaksi (Data Proses Bisnis)

Ini adalah data utama yang mencatat semua proses bisnis Anda:

* **Program & MEALS (Monitoring, Evaluation, Accountability, and Learning):**
    * `trprogram` (Induk dari semua program) [sumber 143]
    * Tabel-tabel detail Program (cth: `trprogramgoal`, `trprogramobjektif`, `trprogramoutcome`, `trprogramoutcomeoutput`, `trprogramoutcomeoutputactivity`) [sumber 146, 154, 156, 158, 160]
    * Tabel-tabel pivot Program (cth: `trprogrampartner`, `trprogrampendonor`, `trprogramuser`, `trprogramlokasi`) [sumber 162, 164, 170, 152]
    * Semua tabel `trmeals_*` (cth: `trmeals_penerima_manfaat`, `trmeals_komponen_model`, `trmeals_target_progress`, `trmealspreposttest`, `trmealsfrm`) [sumber 120, 113, 129, 138, 134]
* **Kegiatan / Laporan (Activity):**
    * `trkegiatan` (Induk untuk setiap laporan kegiatan) [sumber 78]
    * Tabel-tabel detail/pivot Kegiatan (cth: `trkegiatan_lokasi`, `trkegiatan_mitra`, `trkegiatan_sektor`, `trkegiatanpenulis`) [sumber 82, 84, 86, 109]
    * Tabel-tabel 1-to-1 Kegiatan (cth: `trkegiatanassessment`, `trkegiatankampanye`, `trkegiatanpelatihan`, `trkegiatanmonitoring`, dll.) [sumber 88, 90, 100, 98]

### ⚙️ Data Sistem & Logging

Data ini penting untuk fungsionalitas aplikasi:

* **Autentikasi & Otorisasi:** `users` [sumber 174], `roles` [sumber 74], `permissions` [sumber 66], `model_has_roles` [sumber 44], `permission_role` [sumber 64], dll.
* **Logging:** `activity_log` [sumber 5], `audit_logs` [sumber 7]
* **Lain-lain:** `media` [sumber 23], `failed_jobs` [sumber 13], `sessions` [sumber 76], `upload_status` [sumber 172]

---

## 🗺️ Peta Relasi Data (Top-to-Bottom)

Ini adalah bagian terpenting. Anda benar sekali, `trprogram` tidak berhubungan *langsung* dengan `trkegiatan`. Ada hierarki yang mengikat mereka.

Struktur ini disebut **Logframe (Logical Framework)**. Alurnya adalah dari **Program** -> **Outcome** -> **Output** -> **Activity (Rencana)** -> **Kegiatan (Laporan Implementasi)**.

Berikut adalah pemetaan utamanya:

### Alur 1: Perencanaan (Program s/d Rencana Aktivitas)

Ini adalah alur "dari atas ke bawah" yang mendefinisikan apa yang akan dikerjakan.

1.  **`trprogram`** [sumber 143]
    * Ini adalah tabel **Induk Utama** (Proyek atau Program besar).
    * Memiliki banyak tabel detail yang mendefinisikannya, seperti:
        * `trprogrampartner` [sumber 162] (Terhubung ke `mpartner` [sumber 46])
        * `trprogrampendonor` [sumber 164] (Terhubung ke `mpendonor` [sumber 48])
        * `trprogramuser` [sumber 170] (Terhubung ke `users` [sumber 174] dan `mperan` [sumber 52])
        * `trprogramlokasi` [sumber 152] (Terhubung ke `provinsi` [sumber 70])
        * `trprogramgoal` [sumber 146], `trprogramobjektif` [sumber 154], `trprogramkaitansdg` [sumber 148], dll.

2.  **`trprogramoutcome`** [sumber 156]
    * Tabel **Anak** dari `trprogram`.
    * Relasi: `trprogramoutcome.program_id` -> `trprogram.id` [sumber 156].
    * Satu program bisa memiliki banyak outcome.

3.  **`trprogramoutcomeoutput`** [sumber 158]
    * Tabel **Anak** dari `trprogramoutcome`.
    * Relasi: `trprogramoutcomeoutput.programoutcome_id` -> `trprogramoutcome.id` [sumber 158].
    * Satu outcome bisa memiliki banyak output.

4.  **`trprogramoutcomeoutputactivity`** [sumber 160]
    * Tabel **Anak** dari `trprogramoutcomeoutput`.
    * Relasi: `trprogramoutcomeoutputactivity.programoutcomeoutput_id` -> `trprogramoutcomeoutput.id` [sumber 160].
    * Ini adalah **Rencana Aktivitas** (Activity Plan). Satu output bisa memiliki banyak rencana aktivitas.

---

### Alur 2: Pelaporan (Implementasi Kegiatan)

Ini adalah alur "dari bawah ke atas" yang melaporkan apa yang *sudah* dikerjakan. Di sinilah letak tabel `trkegiatan`.

1.  **`trkegiatan`** [sumber 78]
    * Ini adalah tabel **Induk Laporan**. Setiap baris di sini adalah satu laporan kegiatan yang di-input oleh user.
    * **Inilah penghubungnya:**
        * `trkegiatan.programoutcomeoutputactivity_id` -> `trprogramoutcomeoutputactivity.id` [sumber 80]. Ini menghubungkan laporan kembali ke rencana aktivitas di Alur 1.
    * Tabel ini juga menentukan **Jenis Laporannya**:
        * `trkegiatan.jeniskegiatan_id` -> `mjeniskegiatan.id` [sumber 80]. Ini menghubungkan ke master data jenis kegiatan.

2.  **Detail Laporan Kegiatan**
    * Sama seperti `trprogram`, tabel `trkegiatan` punya banyak tabel detail:
        * `trkegiatan_lokasi` [sumber 82] (Terhubung ke `kelurahan` [sumber 19])
        * `trkegiatan_mitra` [sumber 84] (Terhubung ke `mpartner` [sumber 46])
        * `trkegiatan_sektor` [sumber 86] (Terhubung ke `mtargetreinstra` [sumber 58])
        * `trkegiatanpenulis` [sumber 109] (Terhubung ke `users` [sumber 174] dan `mperan` [sumber 52])

3.  **Detail Spesifik per Jenis Laporan**
    * Bergantung pada `jeniskegiatan_id` di atas, `trkegiatan` akan memiliki satu entri di salah satu tabel berikut (relasi 1-to-1):
        * `trkegiatanassessment` [sumber 88]
        * `trkegiatankampanye` [sumber 90]
        * `trkegiatankonsultasi` [sumber 92]
        * `trkegiatanpelatihan` [sumber 100]
        * `trkegiatanmonitoring` [sumber 98]
        * `trkegiatanpembelanjaan` [sumber 102]
        * ...dan seterusnya.
    * Semua tabel ini memiliki *foreign key* `kegiatan_id` yang merujuk kembali ke `trkegiatan.id`.

### Ringkasan Alur Utama

Secara sederhana, alur relasi yang Anda tanyakan adalah:

> `trprogram` (1) -> (N) `trprogramoutcome` (1) -> (N) `trprogramoutcomeoutput` (1) -> (N) `trprogramoutcomeoutputactivity` (1) -> (N) **`trkegiatan`**

Ini menjelaskan mengapa `trprogram` dan `trkegiatan` tidak terhubung langsung. Sebuah laporan `trkegiatan` terhubung ke *salah satu* aktivitas spesifik, yang merupakan bagian dari *salah satu* output, yang merupakan bagian dari *salah satu* outcome, yang akhirnya menjadi bagian dari `trprogram` induk.

---

Semoga pemetaan ini membantu Anda memahami struktur dan alur data di aplikasi.

Apakah Anda ingin saya bantu jelaskan alur untuk tabel **MEALS** (seperti `trmeals_penerima_manfaat` atau `trmeals_target_progress`) selanjutnya?