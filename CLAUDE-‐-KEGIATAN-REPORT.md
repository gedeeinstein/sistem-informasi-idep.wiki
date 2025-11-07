```html

<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Laporan Kegiatan - Program Pemberdayaan Masyarakat Bali</title>
    <style>
        @media print {
            .no-print { display: none !important; }
            table, .activity-card, .info-box, .summary-box { page-break-inside: avoid; }
            .page-break { page-break-before: always; }
            @page { 
                size: A4; 
                margin: 2cm; 
            }
            body {
                background: #fff;
                font-size: 10pt; /* Sedikit lebih kecil untuk print */
            }
            .container {
                box-shadow: none;
                border: none;
                padding: 0;
                max-width: 100%;
            }
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            font-size: 11pt;
            line-height: 1.6;
            color: #333;
            background: #f5f5f5;
            padding: 20px;
        }
        
        .container {
            max-width: 1200px; /* Lebih lebar untuk tampilan modern */
            margin: 0 auto;
            background: white;
            padding: 40px;
            box-shadow: 0 0 20px rgba(0,0,0,0.1);
            border-radius: 8px; /* Tambahan */
        }
        
        .header {
            text-align: center;
            border-bottom: 3px solid #2c3e50;
            padding-bottom: 20px;
            margin-bottom: 30px;
            display: flex; /* Menggunakan flexbox */
            align-items: center;
            justify-content: space-between;
        }

        .header-text {
            flex-grow: 1;
            text-align: center;
            padding-left: 100px; /* Beri ruang agar logo tidak tumpang tindih */
        }
        
        .header h1 {
            font-size: 24pt;
            margin: 0 0 10px 0; /* Hilangkan margin atas */
            color: #2c3e50;
        }
        
        .header .subtitle {
            font-size: 12pt;
            color: #7f8c8d;
        }
        
        .logo {
            width: 80px;
            height: 80px;
            background: #3498db;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 32pt;
            font-weight: bold;
            flex-shrink: 0; /* Agar logo tidak mengecil */
        }
        
        .info-box {
            background: #ecf0f1;
            padding: 20px;
            border-radius: 8px;
            margin-bottom: 25px;
            border: 1px solid #dfe6e9; /* Tambahan */
        }
        
        .info-box table {
            width: 100%;
            border-collapse: collapse;
        }
        
        .info-box td {
            padding: 8px 5px;
            vertical-align: top;
        }
        
        .info-box td:first-child {
            font-weight: bold;
            width: 180px;
            color: #555;
        }
        
        .summary-box {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 25px;
            border-radius: 8px;
            margin-bottom: 30px;
        }
        
        .summary-box h2 {
            margin-top: 0;
            border-bottom: 2px solid rgba(255,255,255,0.3);
            padding-bottom: 15px;
            margin-bottom: 20px;
            font-size: 18pt;
        }
        
        .summary-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            margin-top: 15px;
        }
        
        .summary-item {
            background: rgba(255, 255, 255, 0.15);
            padding: 20px;
            border-radius: 8px;
            text-align: center;
            transition: transform 0.2s;
        }
        
        .summary-item:hover {
            transform: translateY(-5px);
            background: rgba(255, 255, 255, 0.25);
        }
        
        .summary-item .value {
            font-size: 32pt;
            font-weight: bold;
            display: block;
            margin-bottom: 5px;
        }
        
        .summary-item .label {
            font-size: 10pt;
            opacity: 0.9;
        }
        
        .demographics-table {
            width: 100%;
            border-collapse: collapse;
            margin: 20px 0;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }
        
        .demographics-table th,
        .demographics-table td {
            border: 1px solid #ddd;
            padding: 12px;
            text-align: center;
        }
        
        .demographics-table th {
            background: #34495e;
            color: white;
            font-weight: bold;
            text-transform: uppercase;
            font-size: 10pt;
        }
        
        .demographics-table tbody tr:nth-child(even) {
            background: #f8f9fa;
        }
        
        .demographics-table tbody tr:hover {
            background: #e3f2fd;
        }
        
        .demographics-table tfoot {
            background: #3498db;
            color: white;
            font-weight: bold;
            font-size: 11pt;
        }
        
        .activity-card {
            border: 2px solid #e0e0e0;
            border-radius: 8px;
            padding: 20px;
            margin-bottom: 25px;
            background: white;
            transition: box-shadow 0.3s;
        }
        
        .activity-card:hover {
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }
        
        .activity-card h3 {
            color: #2c3e50;
            margin-top: 0;
            border-bottom: 3px solid #3498db;
            padding-bottom: 10px;
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            justify-content: space-between;
        }
        
        .activity-meta {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 12px;
            margin: 15px 0;
        }
        
        .activity-meta .item {
            background: #f8f9fa;
            padding: 12px;
            border-radius: 5px;
            border-left: 4px solid #3498db;
        }
        
        .activity-meta .item strong {
            display: block;
            color: #7f8c8d;
            font-size: 9pt;
            margin-bottom: 5px;
            text-transform: uppercase; /* Tambahan */
        }
        
        .breadcrumb {
            background: #f8f9fa;
            padding: 12px;
            border-radius: 5px;
            font-size: 10pt;
            margin-bottom: 15px;
            color: #7f8c8d;
            border-left: 4px solid #95a5a6;
        }
        
        .badge {
            display: inline-block;
            padding: 5px 12px;
            border-radius: 20px;
            font-size: 9pt;
            font-weight: bold;
            margin-left: 10px;
            white-space: nowrap; /* Mencegah badge patah baris */
        }
        
        .badge-success { background: #27ae60; color: white; }
        .badge-warning { background: #f39c12; color: white; }
        .badge-info { background: #3498db; color: white; }
        .badge-danger { background: #e74c3c; color: white; } /* Tambahan */
        
        .group-header {
            background: linear-gradient(135deg, #2c3e50 0%, #34495e 100%);
            color: white;
            padding: 20px;
            margin-top: 40px;
            margin-bottom: 20px;
            border-radius: 8px;
        }
        
        .group-header h2 {
            margin: 0;
            font-size: 16pt;
        }
        
        .group-header .subtitle {
            font-size: 10pt;
            opacity: 0.85;
            margin-top: 8px;
        }
        
        .section-title {
            color: #2c3e50;
            border-bottom: 3px solid #3498db;
            padding-bottom: 10px;
            margin: 30px 0 20px 0;
            font-size: 16pt;
        }
        
        .print-btn {
            position: fixed;
            bottom: 30px;
            right: 30px;
            padding: 15px 30px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            font-size: 12pt;
            box-shadow: 0 5px 20px rgba(102, 126, 234, 0.4);
            transition: all 0.3s;
            z-index: 1000;
        }
        
        .print-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(102, 126, 234, 0.6);
        }
        
        .description-text {
            text-align: justify;
            margin: 10px 0;
            line-height: 1.8;
        }
        
        .detail-section {
            background: #f8f9fa;
            padding: 15px;
            border-radius: 5px;
            margin: 15px 0;
            border-left: 4px solid #3498db;
        }
        
        .detail-section h4 {
            margin: 0 0 10px 0;
            color: #2c3e50;
        }
        /* Penambahan list style di dalam detail */
        .detail-section ul, .detail-section ol {
            margin-left: 20px;
            padding-left: 15px;
        }
        .detail-section p {
            margin-bottom: 10px;
        }
        .detail-section p:last-child {
            margin-bottom: 0;
        }
    </style>
</head>
<body>

    <div class="container">
        <!-- HEADER -->
        <div class="header">
            <div class="logo">ID</div>
            <div class="header-text">
                <h1>LAPORAN KEGIATAN</h1>
                <div class="subtitle">IDEP Foundation - Yayasan Pembangunan Berkelanjutan</div>
            </div>
            <!-- Placeholder untuk spasi simetris dengan logo -->
            <div style="width: 80px; flex-shrink: 0;"></div> 
        </div>

        <!-- PROGRAM INFO -->
        <div class="info-box">
            <table>
                <tbody>
                    <tr>
                        <td>Program</td>
                        <td>: <strong>Pemberdayaan Masyarakat Pesisir Bali</strong> (PMPB-2024)</td>
                    </tr>
                    <tr>
                        <td>Periode Program</td>
                        <td>: 1 Januari 2024 - 31 Desember 2024</td>
                    </tr>
                    <tr>
                        <td>Total Nilai Program</td>
                        <td>: Rp 2.500.000.000</td>
                    </tr>
                    <tr>
                        <td>Tanggal Generate</td>
                        <td>: 7 November 2024, 14:30 WIB</td>
                    </tr>
                </tbody>
            </table>
        </div>

        <!-- SUMMARY STATISTICS -->
        <div class="summary-box">
            <h2>📊 RINGKASAN KEGIATAN</h2>
            
            <div class="summary-grid">
                <div class="summary-item">
                    <span class="value">12</span>
                    <span class="label">Total Kegiatan</span>
                </div>
                <div class="summary-item">
                    <span class="value">1,247</span>
                    <span class="label">Total Penerima Manfaat</span>
                </div>
                <div class="summary-item">
                    <span class="value">15</span>
                    <span class="label">Lokasi Terlibat</span>
                </div>
                <div class="summary-item">
                    <span class="value">687</span>
                    <span class="label">Penerima Manfaat Perempuan</span>
                </div>
                <div class="summary-item">
                    <span class="value">560</span>
                    <span class="label">Penerima Manfaat Laki-laki</span>
                </div>
                <div class="summary-item">
                    <span class="value">8</span>
                    <span class="label">Mitra Terlibat</span>
                </div>
            </div>
            
            <p style="margin-top: 20px; text-align: center; font-size: 11pt; opacity: 0.9;">
                <strong>Rentang Waktu Kegiatan:</strong> 15 Januari 2024 - 25 Oktober 2024
            </p>
        </div>

        <!-- DEMOGRAPHICS TABLE -->
        <h2 class="section-title">👥 Demografi Penerima Manfaat</h2>
        
        <table class="demographics-table">
            <thead>
                <tr>
                    <th>Kategori</th>
                    <th>Perempuan</th>
                    <th>Laki-laki</th>
                    <th>Total</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td><strong>Dewasa</strong></td>
                    <td>345</td>
                    <td>298</td>
                    <td><strong>643</strong></td>
                </tr>
                <tr>
                    <td><strong>Lansia</strong></td>
                    <td>87</td>
                    <td>72</td>
                    <td><strong>159</strong></td>
                </tr>
                <tr>
                    <td><strong>Remaja</strong></td>
                    <td>156</td>
                    <td>124</td>
                    <td><strong>280</strong></td>
                </tr>
                <tr>
                    <td><strong>Anak-anak</strong></td>
                    <td>99</td>
                    <td>66</td>
                    <td><strong>165</strong></td>
                </tr>
                <tr>
                    <td><strong>Disabilitas</strong></td>
                    <td>42</td>
                    <td>38</td>
                    <td><strong>80</strong></td>
                </tr>
                <tr>
                    <td><strong>Kelompok Marjinal</strong></td>
                    <td>134</td>
                    <td>89</td>
                    <td><strong>223</strong></td>
                </tr>
            </tbody>
            <tfoot>
                <tr>
                    <td>TOTAL</td>
                    <td>687</td>
                    <td>560</td>
                    <td>1,247</td>
                </tr>
            </tfoot>
        </table>

        <!-- Halaman baru untuk print -->
        <div class="page-break no-print"></div>

        <!-- ACTIVITY LIST -->
        <h2 class="section-title">📋 Daftar Kegiatan</h2>

        <!-- GROUP 1: Activity Plan A1 -->
        <div class="group-header">
            <h2>A1.1.1 - Pelatihan Pengolahan Hasil Laut</h2>
            <div class="subtitle">
                Output: Peningkatan Kapasitas Masyarakat Pesisir | 
                Outcome: Ekonomi Masyarakat Pesisir Meningkat
            </div>
            <div class="subtitle">Target: 200 orang terlatih dalam pengolahan hasil laut</div>
        </div>

        <!-- Activity 1 -->
        <div class="activity-card">
            <h3>
                <span>
                    <span class="badge badge-info">#1</span>
                    Pelatihan
                </span>
                <span class="badge badge-success">Completed</span>
            </h3>
            
            <div class="breadcrumb">
                📍 Pemberdayaan Masyarakat Pesisir Bali → A1.1.1
            </div>
            
            <div class="activity-meta">
                <div class="item">
                    <strong>📅 Tanggal</strong>
                    15 Jan 2024 - 17 Jan 2024
                </div>
                
                <div class="item">
                    <strong>👥 Penerima Manfaat</strong>
                    45 orang (28 P, 17 L)
                </div>
                
                <div class="item">
                    <strong>📍 Lokasi</strong>
                    Desa Sanur, Kecamatan Denpasar Selatan
                </div>
                
                <div class="item">
                    <strong>🤝 Mitra</strong>
                    Dinas Kelautan Bali, KUD Mina Jaya
                </div>
            </div>
            
            <div class="description-text">
                <strong>Latar Belakang:</strong>
                <p>Masyarakat pesisir Sanur memiliki potensi besar dalam pengolahan hasil laut namun belum memiliki keterampilan yang memadai. Pelatihan ini bertujuan untuk meningkatkan nilai tambah produk hasil laut melalui teknik pengolahan modern yang higienis.</p>
            </div>
            
            <div class="description-text">
                <strong>Tujuan:</strong>
                <p>Meningkatkan keterampilan masyarakat dalam mengolah hasil laut menjadi produk bernilai ekonomi tinggi seperti abon ikan, kerupuk ikan, dan produk olahan lainnya.</p>
            </div>

            <div class="detail-section">
                <h4>🎓 Detail Pelatihan</h4>
                <p><strong>Pelatih/Fasilitator:</strong> Dr. Made Suryani (Ahli Teknologi Pangan), Tim dari Dinas Kelautan</p>
                <p><strong>Hasil Pelatihan:</strong> Peserta mampu membuat 5 jenis produk olahan hasil laut dengan standar SNI. Terbentuk 3 kelompok usaha bersama untuk produksi berkelanjutan.</p>
                <p><strong>Material Didistribusikan:</strong> Ya - Modul pelatihan, starter kit pengolahan, dan sertifikat keikutsertaan</p>
            </div>
        </div>

        <!-- Activity 2 -->
        <div class="activity-card">
            <h3>
                <span>
                    <span class="badge badge-info">#2</span>
                    Monitoring
                </span>
                <span class="badge badge-success">Completed</span>
            </h3>
            
            <div class="breadcrumb">
                📍 Pemberdayaan Masyarakat Pesisir Bali → A1.1.1
            </div>
            
            <div class="activity-meta">
                <div class="item">
                    <strong>📅 Tanggal</strong>
                    15 Feb 2024 - 15 Feb 2024
                </div>
                
                <div class="item">
                    <strong>👥 Penerima Manfaat</strong>
                    45 orang (28 P, 17 L)
                </div>
                
                <div class="item">
                    <strong>📍 Lokasi</strong>
                    Desa Sanur, Kecamatan Denpasar Selatan
                </div>
                
                <div class="item">
                    <strong>🤝 Mitra</strong>
                    KUD Mina Jaya
                </div>
            </div>
            
            <div class="description-text">
                <strong>Latar Belakang:</strong>
                <p>Monitoring dilakukan 1 bulan setelah pelatihan untuk melihat perkembangan dan tantangan yang dihadapi peserta dalam mengimplementasikan pengetahuan yang didapat.</p>
            </div>

            <div class="detail-section">
                <h4>🔍 Detail Monitoring</h4>
                <p><strong>Yang Dipantau:</strong> Implementasi teknik pengolahan, tingkat produksi, kualitas produk, dan keberlanjutan usaha kelompok</p>
                <p><strong>Metode:</strong> Wawancara mendalam, observasi langsung proses produksi, review kualitas produk</p>
                <p><strong>Hasil:</strong> 38 dari 45 peserta (84%) aktif memproduksi, 3 kelompok usaha telah memasarkan produk ke 12 outlet lokal. Omzet rata-rata Rp 3.5 juta per kelompok per bulan.</p>
                <p><strong>Kendala:</strong> Keterbatasan modal untuk pembelian bahan baku dalam jumlah besar, akses ke pasar yang lebih luas masih terbatas</p>
            </div>
        </div>

        <!-- GROUP 2: Activity Plan A1.2.1 -->
        <div class="group-header" style="margin-top: 50px;">
            <h2>A1.2.1 - Kampanye Konservasi Laut</h2>
            <div class="subtitle">
                Output: Kesadaran Masyarakat tentang Konservasi Meningkat | 
                Outcome: Ekosistem Laut Terjaga
            </div>
            <div class="subtitle">Target: 500 orang teredukasi tentang konservasi laut</div>
        </div>

        <!-- Activity 3 -->
        <div class="activity-card">
            <h3>
                <span>
                    <span class="badge badge-info">#3</span>
                    Kampanye
                </span>
                <span class="badge badge-success">Completed</span>
            </h3>
            
            <div class="breadcrumb">
                📍 Pemberdayaan Masyarakat Pesisir Bali → A1.2.1
            </div>
            
            <div class="activity-meta">
                <div class="item">
                    <strong>📅 Tanggal</strong>
                    8 Maret 2024 - 10 Maret 2024
                </div>
                
                <div class="item">
                    <strong>👥 Penerima Manfaat</strong>
                    320 orang (180 P, 140 L)
                </div>
                
                <div class="item">
                    <strong>📍 Lokasi</strong>
                    Pantai Sanur, Pantai Sindhu (+2 lokasi lainnya)
                </div>
                
                <div class="item">
                    <strong>🤝 Mitra</strong>
                    Conservation International, Dinas Lingkungan Hidup, Komunitas Pecinta Laut Bali
                </div>
            </div>
            
            <div class="description-text">
                <strong>Latar Belakang:</strong>
                <p>Meningkatnya kerusakan ekosistem laut di pesisir Bali akibat polusi plastik dan praktik penangkapan ikan yang tidak ramah lingkungan. Kampanye ini bertujuan mengedukasi masyarakat tentang pentingnya konservasi laut.</p>
            </div>

            <div class="detail-section">
                <h4>📢 Detail Kampanye</h4>
                <p><strong>Yang Dikampanyekan:</strong> Bahaya plastik sekali pakai, teknik penangkapan ikan ramah lingkungan, pentingnya menjaga terumbu karang, dan gerakan beach clean up</p>
                <p><strong>Jenis Kampanye:</strong> Kampanye massa dengan metode door-to-door, penyuluhan kelompok, dan media sosial</p>
                <p><strong>Bentuk Kegiatan:</strong></p>
                <ul>
                    <li>Beach clean up dengan 200 relawan</li>
                    <li>Penyuluhan ke 15 kelompok nelayan</li>
                    <li>Lomba poster konservasi laut untuk pelajar</li>
                    <li>Distribusi tas belanja ramah lingkungan</li>
                </ul>
                <p><strong>Jangkauan:</strong> 320 orang terlibat langsung, 1,500+ reach di media sosial, 5 sekolah berpartisipasi dalam lomba poster</p>
                <p><strong>Hasil:</strong> Terkumpul 850 kg sampah plastik, 15 kelompok nelayan menandatangani komitmen praktik penangkapan ramah lingkungan, 80% peserta menyatakan akan mengurangi penggunaan plastik sekali pakai</p>
            </div>
        </div>

        <!-- Activity 4 -->
        <div class="activity-card">
            <h3>
                <span>
                    <span class="badge badge-info">#4</span>
                    Assessment
                </span>
                <span class="badge badge-warning">In Progress</span>
            </h3>
            
            <div class="breadcrumb">
                📍 Pemberdayaan Masyarakat Pesisir Bali → A1.2.1
            </div>
            
            <div class="activity-meta">
                <div class="item">
                    <strong>📅 Tanggal</strong>
                    15 Apr 2024 - 18 Apr 2024
                </div>
                
                <div class="item">
                    <strong>👥 Penerima Manfaat</strong>
                    85 orang (45 P, 40 L)
                </div>
                
                <div class="item">
                    <strong>📍 Lokasi</strong>
                    Desa Serangan, Desa Sanur
                </div>
                
                <div class="item">
                    <strong>🤝 Mitra</strong>
                    Universitas Udayana, Balai Riset Kelautan
                </div>
            </div>
            
            <div class="description-text">
                <strong>Latar Belakang:</strong>
                <p>Assessment dilakukan untuk mengukur dampak kampanye konservasi dan mengidentifikasi area yang memerlukan intervensi lebih lanjut.</p>
            </div>

            <div class="detail-section">
                <h4>📋 Detail Assessment</h4>
                <p><strong>Yang Terlibat:</strong> Tim peneliti dari Universitas Udayana (4 orang), fasilitator IDEP (3 orang), enumerator lokal (8 orang), dan perwakilan masyarakat</p>
                <p><strong>Temuan:</strong></p>
                <ul>
                    <li>78% masyarakat mulai mengurangi penggunaan plastik sekali pakai</li>
                    <li>Penurunan volume sampah plastik di pantai sebesar 35% dalam 2 bulan</li>
                    <li>60% nelayan mulai menerapkan teknik ramah lingkungan</li>
                    <li>Masih ditemukan praktik penangkapan ilegal di 2 lokasi</li>
                </ul>
                <p><strong>Assessment Tambahan:</strong> Ya - Dilakukan assessment kondisi terumbu karang dengan metode diving survey</p>
                <p><strong>Pembelajaran:</strong> Pendekatan partisipatif dengan melibatkan tokoh masyarakat lokal sangat efektif. Perlu program lanjutan untuk penguatan ekonomi alternatif bagi nelayan yang beralih ke praktik ramah lingkungan.</p>
            </div>
        </div>
        
        <!-- Halaman baru untuk print -->
        <div class="page-break no-print"></div>

        <!-- GROUP 3: Activity Plan A2.1.1 -->
        <div class="group-header">
            <h2>A2.1.1 - Pengembangan Ekowisata Berbasis Masyarakat</h2>
            <div class="subtitle">
                Output: Model Ekowisata Berkelanjutan Terbangun | 
                Outcome: Diversifikasi Ekonomi Masyarakat Pesisir
            </div>
            <div class="subtitle">Target: 3 desa wisata ekowisata terbentuk</div>
        </div>

        <!-- Activity 5 -->
        <div class="activity-card">
            <h3>
                <span>
                    <span class="badge badge-info">#5</span>
                    Konsultasi
                </span>
                <span class="badge badge-success">Completed</span>
            </h3>
            
            <div class="breadcrumb">
                📍 Pemberdayaan Masyarakat Pesisir Bali → A2.1.1
            </div>
            
            <div class="activity-meta">
                <div class="item">
                    <strong>📅 Tanggal</strong>
                    5 Mei 2024 - 7 Mei 2024
                </div>
                
                <div class="item">
                    <strong>👥 Penerima Manfaat</strong>
                    65 orang (32 P, 33 L)
                </div>
                
                <div class="item">
                    <strong>📍 Lokasi</strong>
                    Desa Serangan, Desa Sanur, Desa Benoa
                </div>
                
                <div class="item">
                    <strong>🤝 Mitra</strong>
                    Dinas Pariwisata Bali, ASITA Bali, Komunitas Guide Lokal
                </div>
            </div>
            
            <div class="description-text">
                <strong>Tujuan:</strong>
                <p>Memberikan konsultasi dan pendampingan kepada 3 desa pesisir dalam mengembangkan konsep ekowisata berbasis masyarakat yang berkelanjutan dan memberikan manfaat ekonomi langsung kepada warga.</p>
            </div>

            <!-- INI BAGIAN YANG DILENGKAPI -->
            <div class="detail-section">
                <h4>💬 Detail Konsultasi</h4>
                <p><strong>Lembaga:</strong> Pokdarwis (Kelompok Sadar Wisata) dari 3 desa, Dinas Pariwisata Provinsi Bali, ASITA Bali Chapter</p>
                <p><strong>Komponen yang Dikonsultasikan:</strong></p>
                <ul>
                    <li>Pengembangan paket wisata ekowisata (mangrove tour, turtle conservation, fishing experience)</li>
                    <li>Sistem manajemen keuangan Pokdarwis</li>
                    <li>Standar pelayanan homestay</li>
                    <li>Strategi pemasaran digital dan kemitraan dengan agen travel</li>
                </ul>
                <p><strong>Hasil:</strong> 3 Pokdarwis kini memiliki draf Rencana Bisnis (business plan) untuk ekowisata, 12 paket wisata baru telah dirancang. Teridentifikasi potensi pendapatan Rp 50-80 juta per desa per tahun.</p>
                <p><strong>Rencana Tindak Lanjut:</strong> Pendampingan implementasi paket wisata, fasilitasi kerjasama dengan ASITA, dan pelatihan pemandu lokal.</p>
            </div>
            <!-- AKHIR BAGIAN YANG DILENGKAPI -->
        </div>

    </div> <!-- / .container -->

    <!-- Tombol Cetak -->
    <button class="print-btn no-print" onclick="window.print()">
        🖨️ Cetak Laporan
    </button>

</body>
</html>

```