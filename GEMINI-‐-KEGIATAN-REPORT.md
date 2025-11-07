Tentu, ini adalah contoh file HTML mandiri (self-contained) yang bisa Anda simpan sebagai `report_preview.html` dan buka di browser Anda.

File ini berisi **contoh hasil laporan yang sudah jadi (generated report)**, lengkap dengan data dummy, berdasarkan struktur yang kita diskusikan sebelumnya.

### 📝 Preview Laporan Kegiatan (Contoh HTML)

Anda bisa menyalin semua kode di bawah ini dan menyimpannya dalam satu file.

```html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Preview Laporan Kegiatan</title>
    
    <style>
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
            line-height: 1.6;
            background-color: #f8f9fa;
            color: #212529;
            margin: 0;
            padding: 20px;
        }
        .container {
            max-width: 960px;
            margin: 0 auto;
            background-color: #ffffff;
            border: 1px solid #dee2e6;
            border-radius: 8px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.05);
        }
        .report-header {
            padding: 24px;
            background-color: #f1f3f5;
            border-bottom: 1px solid #dee2e6;
            border-top-left-radius: 8px;
            border-top-right-radius: 8px;
        }
        .report-header h1 {
            margin: 0 0 10px 0;
            color: #0d6efd; /* Biru */
        }
        .report-header p {
            margin: 0;
            font-style: italic;
            color: #495057;
        }
        .report-body {
            padding: 24px;
        }
        .report-summary-bar {
            padding: 12px 16px;
            background-color: #e6f7ff;
            border: 1px solid #b3e0ff;
            border-radius: 6px;
            margin-bottom: 20px;
        }
        .kegiatan-item {
            border: 1px solid #ced4da;
            padding: 20px;
            margin-bottom: 24px;
            border-radius: 6px;
            background: #fff;
            box-shadow: 0 2px 4px rgba(0,0,0,0.05);
            /* Mencegah item terpotong saat di-print */
            page-break-inside: avoid;
        }
        .kegiatan-item h3 {
            margin-top: 0;
            color: #1971c2; /* Biru tua */
            border-bottom: 2px solid #e9ecef;
            padding-bottom: 8px;
        }
        .kegiatan-item h4 {
            color: #343a40;
            margin-top: 20px;
            margin-bottom: 10px;
        }
        .summary-table {
            width: 100%;
            margin-bottom: 15px;
            border-collapse: collapse;
        }
        .summary-table td {
            padding: 10px;
            border-bottom: 1px dotted #dee2e6;
            font-size: 0.95rem;
        }
        .summary-table td:first-child {
            font-weight: 600;
            width: 200px; /* Lebar label */
            color: #495057;
        }
        .detail-content {
            background-color: #fdfdfd;
            border: 1px solid #f1f3f5;
            padding: 15px;
            border-radius: 4px;
        }
        .detail-content strong {
            display: block;
            margin-bottom: 5px;
            color: #000;
        }
        .detail-content div, .detail-content p {
            margin: 0 0 15px 0;
            color: #343a40;
        }
        hr {
            border: 0;
            border-top: 1px solid #e9ecef;
            margin: 20px 0;
        }
        /* Style untuk "data tidak ditemukan" */
        .alert-warning {
            padding: 16px;
            background-color: #fff3cd;
            border: 1px solid #ffe69c;
            color: #664d03;
            border-radius: 6px;
        }
    </style>
</head>
<body>

    <div class="container">
        
        <div class="report-header">
            <h1>Laporan Kegiatan</h1>
            <p>
                Laporan ini dibuat pada: 07 Nov 2025<br>
                <strong>Filter Aktif:</strong> Program: "Program Ketahanan Pangan Nasional 2025"
            </p>
        </div>

        <div class="report-body">

            <div class="report-summary-bar">
                Ditemukan <strong>3</strong> data kegiatan yang sesuai dengan filter Anda.
            </div>


            <div class="kegiatan-item">
                <h3>Kegiatan: (ID: 101) Pelatihan Petani Muda</h3>
                
                <h4>Ringkasan (Summary)</h4>
                <table class="summary-table">
                    <tbody>
                        <tr>
                            <td>Program</td>
                            <td>Program Ketahanan Pangan Nasional 2025</td>
                        </tr>
                        <tr>
                            <td>Activity (Kode)</td>
                            <td>A-01.1.2 - Pelatihan Teknis Budidaya Organik</td>
                        </tr>
                        <tr>
                            <td>Jenis Kegiatan</td>
                            <td>Pelatihan</td>
                        </tr>
                        <tr>
                            <td>Tanggal</td>
                            <td>01 Okt 2025 - 03 Okt 2025</td>
                        </tr>
                        <tr>
                            <td>Total Penerima Manfaat</td>
                            <td>45 orang (20 Laki-laki, 25 Perempuan)</td>
                        </tr>
                    </tbody>
                </table>

                <hr>

                <h4>Detail Laporan</h4>
                <div class="detail-content">
                    <strong>Latar Belakang:</strong>
                    <div>
                        Lorem ipsum dolor sit amet, consectetur adipiscing elit. Minat generasi muda terhadap sektor pertanian di Desa Sukamaju menurun drastis. Diperlukan intervensi untuk meningkatkan kapasitas dan minat mereka.
                    </div>

                    <strong>Tujuan:</strong>
                    <div>
                        Meningkatkan pengetahuan teknis 45 petani muda mengenai metode budidaya organik yang ramah lingkungan dan memiliki nilai jual lebih tinggi.
                    </div>

                    <strong>Keluaran (Output):</strong>
                    <p>
                        Terlatihnya 45 petani muda (25 perempuan, 20 laki-laki) yang mampu mengaplikasikan teknik pupuk kompos dan pestisida nabati.
                    </p>
                </div>
            </div>
            <div class="kegiatan-item">
                <h3>Kegiatan: (ID: 105) Monitoring Lahan Percontohan</h3>
                
                <h4>Ringkasan (Summary)</h4>
                <table class="summary-table">
                    <tbody>
                        <tr>
                            <td>Program</td>
                            <td>Program Ketahanan Pangan Nasional 2025</td>
                        </tr>
                        <tr>
                            <td>Activity (Kode)</td>
                            <td>A-01.1.3 - Pendampingan dan Monitoring Lahan Demo Plot</td>
                        </tr>
                        <tr>
                            <td>Jenis Kegiatan</td>
                            <td>Monitoring</td>
                        </tr>
                        <tr>
                            <td>Tanggal</td>
                            <td>15 Okt 2025 - 15 Okt 2025</td>
                        </tr>
                        <tr>
                            <td>Total Penerima Manfaat</td>
                            <td>10 orang (Kelompok Tani Tunas Harapan)</td>
                        </tr>
                    </tbody>
                </table>

                <hr>

                <h4>Detail Laporan</h4>
                <div class="detail-content">
                    <strong>Latar Belakang:</strong>
                    <div>
                        Setelah diadakannya pelatihan, perlu dilakukan pemantauan langsung ke lahan percontohan (demo plot) untuk memastikan penerapan teknik baru berjalan dengan baik dan mengidentifikasi kendala di lapangan.
                    </div>

                    <strong>Tujuan:</strong>
                    <div>
                        Memantau perkembangan demo plot, memberikan masukan teknis langsung, dan mencatat permasalahan yang dihadapi petani pasca-pelatihan.
                    </div>

                    <strong>Keluaran (Output):</strong>
                    <p>
                        Adanya catatan kemajuan (progress note) dari 3 demo plot yang dikelola kelompok. Teridentifikasinya masalah hama wereng dan solusi yang direkomendasikan.
                    </p>
                </div>
            </div>
            <div class="kegiatan-item">
                <h3>Kegiatan: (ID: 109) Pembelian Alat Pasca Panen</h3>
                
                <h4>Ringkasan (Summary)</h4>
                <table class="summary-table">
                    <tbody>
                        <tr>
                            <td>Program</td>
                            <td>Program Ketahanan Pangan Nasional 2025</td>
                        </tr>
                        <tr>
                            <td>Activity (Kode)</td>
                            <td>A-01.2.1 - Pengadaan Sarana Pasca Panen</td>
                        </tr>
                        <tr>
                            <td>Jenis Kegiatan</td>
                            <td>Pembelanjaan / Distribusi</td>
                        </tr>
                        <tr>
                            <td>Tanggal</td>
                            <td>20 Okt 2025 - 25 Okt 2025</td>
                        </tr>
                        <tr>
                            <td>Total Penerima Manfaat</td>
                            <td>2 Kelompok Tani (via distribusi)</td>
                        </tr>
                    </tbody>
                </table>

                <hr>

                <h4>Detail Laporan</h4>
                <div class="detail-content">
                    <strong>Latar Belakang:</strong>
                    <div>
                        Hasil panen petani seringkali mengalami penurunan kualitas karena proses pengeringan dan penyimpanan yang tidak memadai. Dibutuhkan alat bantu untuk meningkatkan efisiensi pasca panen.
                    </div>

                    <strong>Tujuan:</strong>
                    <div>
                        Menyediakan 2 unit mesin perontok padi dan 4 unit terpal jemur untuk 2 kelompok tani penerima manfaat.
                    </div>

                    <strong>Keluaran (Output):</strong>
                    <p>
                        Telah dibeli dan didistribusikan 2 unit mesin perontok dan 4 unit terpal. Proses serah terima telah dilakukan dan didokumentasikan.
                    </p>
                </div>
            </div>
            <hr>
            
            <h3>Contoh Tampilan Jika Data Kosong</h3>
            <div class="alert-warning" role="alert">
                <strong>Tidak ada data ditemukan.</strong> Silakan coba ubah filter Anda atau pilih program yang berbeda.
            </div>

        </div> </div> </body>
</html>
```

Semoga preview ini memberikan gambaran jelas tentang bagaimana laporan akhirnya akan terlihat\!

Apakah Anda ingin saya membuatkan contoh *query* SQL murni (tanpa Eloquent) untuk skenario filter yang sama?