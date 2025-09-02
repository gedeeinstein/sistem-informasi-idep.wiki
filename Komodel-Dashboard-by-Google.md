
***
# v3 Using AdminLTE3 Structure & Layout

the dashboard using the AdminLTE 3 framework. To make it immediately usable for demonstration, I have also included mock data directly within the script. You can click the "Preview" button to see the dashboard in action.



```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dashboard Komponen Model | AdminLTE 3</title>
    
    <!-- Google Font: Source Sans Pro -->
    <link rel="stylesheet" href="https://fonts.googleapis.com/css?family=Source+Sans+Pro:300,400,400i,700&display=fallback">
    <!-- Font Awesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.4/css/all.min.css">
    <!-- AdminLTE css -->
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/admin-lte@3.2/dist/css/adminlte.min.css">
    <!-- Chart.js for data visualization -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <!-- Leaflet.js for maps -->
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>

    <style>
        /* Custom styles to match original layout */
        body {
            /* Ensures the body doesn't have extra margin when the sidebar is not present */
            margin: 0;
        }
        .content-wrapper { 
            background-color: #f4f6f9; 
            /* Remove left margin that's usually there for a sidebar */
            margin-left: 0 !important; 
        }
        .leaflet-container { 
            height: 400px; 
            width: 100%; 
            border-radius: 0.25rem; 
        }
        #loading-overlay { 
            display: none; /* Hidden by default */ 
        }
        .loader {
            border: 5px solid #f3f3f3;
            border-top: 5px solid #007bff; /* AdminLTE primary color */
            border-radius: 50%;
            width: 50px;
            height: 50px;
            animation: spin 1s linear infinite;
        }
        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
        .small-box .icon { 
            font-size: 70px; /* Make icons in small boxes more prominent */
            top: 10px;
        }
        .small-box h3 {
            font-size: 2.2rem;
        }
    </style>
</head>
<body class="hold-transition">
<div class="wrapper">
    <!-- Main content moved inside the content-wrapper for AdminLTE compatibility -->
    <div class="content-wrapper">

        <!-- Loading Overlay -->
        <div id="loading-overlay" class="position-fixed w-100 h-100" style="background-color: rgba(0,0,0,0.5); z-index: 1055; top: 0; left: 0; display: flex; justify-content: center; align-items: center;">
            <div class="loader"></div>
        </div>

        <!-- Content Header (Page header) -->
        <section class="content-header">
            <div class="container-fluid">
                <div class="row mb-2 pt-3">
                    <div class="col-sm-12">
                        <h1 class="m-0">Dashboard Komponen Model</h1>
                        <p class="text-muted">Analisis dan Monitoring Implementasi Program di Lapangan</p>
                    </div>
                </div>
            </div><!-- /.container-fluid -->
        </section>

        <!-- Main content -->
        <section class="content">
            <div class="container-fluid">
                <!-- Filter Panel -->
                <div class="card card-primary card-outline">
                    <div class="card-header">
                        <h3 class="card-title">
                            <i class="fas fa-filter mr-1"></i>
                            Filter Data
                        </h3>
                    </div>
                    <div class="card-body">
                        <div class="row">
                            <div class="col-md-3">
                                <div class="form-group">
                                    <label for="program_id">Program</label>
                                    <select id="program_id" class="form-control">
                                        <option value="all">Semua Program</option>
                                    </select>
                                </div>
                            </div>
                            <div class="col-md-3">
                                <div class="form-group">
                                    <label for="komponenmodel_id">Tipe Komponen</label>
                                    <select id="komponenmodel_id" class="form-control">
                                        <option value="all">Semua Tipe</option>
                                    </select>
                                </div>
                            </div>
                            <div class="col-md-3">
                                <div class="form-group">
                                    <label for="tahun">Tahun</label>
                                    <select id="tahun" class="form-control">
                                        <option value="all">Semua Tahun</option>
                                    </select>
                                </div>
                            </div>
                            <div class="col-md-3 align-self-end">
                                <div class="form-group">
                                    <button id="applyFilters" class="btn btn-primary btn-block">
                                        <i class="fas fa-check mr-1"></i> Terapkan Filter
                                    </button>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Statistics Cards (Small Boxes) -->
                <div id="stats-cards" class="row">
                    <!-- Cards will be injected by JS -->
                </div>
                
                <div class="row">
                    <div class="col-lg-4 d-flex flex-column">
                        <!-- Pie Chart Card -->
                        <div class="card flex-grow-1">
                            <div class="card-header">
                                <h3 class="card-title">Distribusi Tipe Komponen</h3>
                            </div>
                            <div class="card-body">
                                <canvas id="komponenPieChart"></canvas>
                            </div>
                        </div>
                        <!-- Map Card -->
                        <div class="card flex-grow-1">
                            <div class="card-header">
                                <h3 class="card-title">Peta Sebaran Lokasi</h3>
                            </div>
                            <div class="card-body p-0">
                                <div id="map"></div>
                            </div>
                        </div>
                    </div>

                    <div class="col-lg-8 d-flex">
                        <!-- Table Card -->
                        <div class="card flex-grow-1">
                            <div class="card-header">
                                <h3 class="card-title">Rincian Komponen Program</h3>
                            </div>
                            <div class="card-body table-responsive p-0">
                                <table class="table table-hover text-nowrap">
                                    <thead>
                                        <tr>
                                            <th>Program</th>
                                            <th>Tipe Komponen</th>
                                            <th>Total Unit</th>
                                            <th>Jml. Lokasi</th>
                                            <th>Status</th>
                                        </tr>
                                    </thead>
                                    <tbody id="komponen-table-body"></tbody>
                                </table>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </div>

    <!-- Detail Modal -->
    <div class="modal fade" id="detailModal" tabindex="-1" role="dialog" aria-labelledby="modal-title-heading" aria-hidden="true">
        <div class="modal-dialog modal-xl" role="document">
            <div class="modal-content">
                <div class="modal-header">
                    <div>
                        <h5 class="modal-title" id="modal-title-heading">Detail Komponen</h5>
                        <p id="modal-subtitle" class="text-muted mb-0"></p>
                    </div>
                    <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                        <span aria-hidden="true">&times;</span>
                    </button>
                </div>
                <div class="modal-body">
                    <div class="callout callout-info">
                        <p id="modal-key-info" class="mb-0"></p>
                    </div>
                    <div class="mb-3">
                        <h5 class="mb-2">Target Reinstra yang Didukung</h5>
                        <ul id="modal-targets" class="list-unstyled"></ul>
                    </div>
                    <div>
                        <h5>Rincian Lokasi Implementasi</h5>
                        <div class="table-responsive">
                            <table class="table table-bordered table-striped">
                                <thead>
                                    <tr>
                                        <th>Provinsi</th>
                                        <th>Kabupaten</th>
                                        <th>Kecamatan</th>
                                        <th>Desa</th>
                                        <th>Jumlah</th>
                                    </tr>
                                </thead>
                                <tbody id="modal-locations-body"></tbody>
                            </table>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</div>
<!-- ./wrapper -->

<!-- REQUIRED SCRIPTS -->
<!-- jQuery -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/3.6.0/jquery.min.js"></script>
<!-- Bootstrap 4 -->
<script src="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/js/bootstrap.bundle.min.js"></script>
<!-- AdminLTE App -->
<script src="https://cdn.jsdelivr.net/npm/admin-lte@3.2/dist/js/adminlte.min.js"></script>

<script>
    // --- MOCK DATA FOR DEMONSTRATION ---
    // In a real application, this data would come from the API.
    // This allows the dashboard to be previewed without a running backend.
    const MOCK_INIT_DATA = {
        filters: {
            programs: [
                { id: 1, nama: "Program Pertanian Cerdas 2024" },
                { id: 2, nama: "Program Irigasi Modern 2023" },
                { id: 3, nama: "Bantuan Bibit Unggul 2024" }
            ],
            komponen_models: [
                { id: 10, nama: "Sensor Tanah" },
                { id: 11, nama: "Drone Penyiram" },
                { id: 12, nama: "Pompa Air Tenaga Surya" },
                { id: 13, nama: "Bibit Padi Hibrida" }
            ],
            years: ["2024", "2023"]
        },
        dashboard_data: [
            { komponen_id: 101, komponen_tipe: "Sensor Tanah", total_unit: 500, satuan_unit: "Unit", program_id: 1, nama_program: "Program Pertanian Cerdas 2024", status_program: "Active", tahun_program: "2024", provinsi: "Bali", kabupaten: "Tabanan", kecamatan: "Penebel", desa: "Jatiluwih", jumlah_per_lokasi: 20, satuan_per_lokasi: "Unit", lat: -8.3752, long: 115.1321, target_reinstra: "Peningkatan efisiensi air 20%;Peningkatan hasil panen 15%" },
            { komponen_id: 101, komponen_tipe: "Sensor Tanah", total_unit: 500, satuan_unit: "Unit", program_id: 1, nama_program: "Program Pertanian Cerdas 2024", status_program: "Active", tahun_program: "2024", provinsi: "Bali", kabupaten: "Badung", kecamatan: "Mengwi", desa: "Sembung", jumlah_per_lokasi: 30, satuan_per_lokasi: "Unit", lat: -8.5489, long: 115.1673, target_reinstra: "Peningkatan efisiensi air 20%;Peningkatan hasil panen 15%" },
            { komponen_id: 102, komponen_tipe: "Drone Penyiram", total_unit: 20, satuan_unit: "Unit", program_id: 1, nama_program: "Program Pertanian Cerdas 2024", status_program: "Active", tahun_program: "2024", provinsi: "Bali", kabupaten: "Tabanan", kecamatan: "Penebel", desa: "Jatiluwih", jumlah_per_lokasi: 1, satuan_per_lokasi: "Unit", lat: -8.3752, long: 115.1321, target_reinstra: "Pengurangan penggunaan pestisida 30%" },
            { komponen_id: 103, komponen_tipe: "Pompa Air Tenaga Surya", total_unit: 50, satuan_unit: "Set", program_id: 2, nama_program: "Program Irigasi Modern 2023", status_program: "Completed", tahun_program: "2023", provinsi: "Bali", kabupaten: "Gianyar", kecamatan: "Tegallalang", desa: "Tegallalang", jumlah_per_lokasi: 5, satuan_per_lokasi: "Set", lat: -8.4310, long: 115.2817, target_reinstra: "Kemandirian energi untuk irigasi" },
             { komponen_id: 104, komponen_tipe: "Bibit Padi Hibrida", total_unit: 10000, satuan_unit: "Kg", program_id: 3, nama_program: "Bantuan Bibit Unggul 2024", status_program: "Active", tahun_program: "2024", provinsi: "Bali", kabupaten: "Klungkung", kecamatan: "Dawan", desa: "Besan", jumlah_per_lokasi: 500, satuan_per_lokasi: "Kg", lat: -8.5404, long: 115.4239, target_reinstra: "Peningkatan produktivitas padi nasional" },
        ]
    };

    // --- GLOBAL VARIABLES ---
    let komponenPieChart, map;
    let allData = []; 
    // IMPORTANT: Change this to your actual Laravel development server URL if you have one.
    // If not, the script will use the mock data above.
    const API_BASE_URL = 'http://127.0.0.1:8000'; 
    const USE_MOCK_DATA = true; // Set to false to use the real API

    // --- UI HELPER FUNCTIONS ---
    const showLoading = () => document.getElementById('loading-overlay').style.display = 'flex';
    const hideLoading = () => document.getElementById('loading-overlay').style.display = 'none';
    
    // --- UTILITY FUNCTIONS (Unchanged) ---
    const groupDataByKomponen = (data) => {
        const grouped = data.reduce((acc, current) => {
            const kompoId = current.komponen_id;
            if (!acc[kompoId]) {
                acc[kompoId] = {
                    komponen_id: current.komponen_id,
                    komponen_tipe: current.komponen_tipe,
                    total_unit: current.total_unit,
                    satuan_unit: current.satuan_unit,
                    program_id: current.program_id,
                    nama_program: current.nama_program,
                    status_program: current.status_program,
                    tahun_program: current.tahun_program,
                    locations: [],
                    targets: new Set()
                };
            }
            acc[kompoId].locations.push({
                provinsi: current.provinsi,
                kabupaten: current.kabupaten,
                kecamatan: current.kecamatan,
                desa: current.desa,
                jumlah_per_lokasi: current.jumlah_per_lokasi,
                satuan_per_lokasi: current.satuan_per_lokasi,
                lat: current.lat,
                long: current.long,
            });
            if (current.target_reinstra) {
                current.target_reinstra.split(';').map(t => t.trim()).filter(Boolean).forEach(t => acc[kompoId].targets.add(t));
            }
            return acc;
        }, {});

        return Object.values(grouped).map(item => ({ ...item, targets: Array.from(item.targets) }));
    };

    // --- UPDATED RENDERING FUNCTIONS ---
    const renderStatsCards = (data) => {
        const groupedData = groupDataByKomponen(data);
        const totalKomponen = groupedData.length;
        const totalLokasi = data.length;
        const totalUnit = groupedData.reduce((sum, item) => sum + (item.total_unit || 0), 0);
        const activePrograms = new Set(groupedData.filter(d => d.status_program === 'Active').map(d => d.program_id)).size;

        document.getElementById('stats-cards').innerHTML = `
            <div class="col-lg-3 col-6">
                <div class="small-box bg-info">
                    <div class="inner"><h3>${totalKomponen}</h3><p>Total Komponen</p></div>
                    <div class="icon"><i class="fas fa-cogs"></i></div>
                </div>
            </div>
            <div class="col-lg-3 col-6">
                <div class="small-box bg-success">
                    <div class="inner"><h3>${totalLokasi}</h3><p>Total Lokasi Tersebar</p></div>
                    <div class="icon"><i class="fas fa-map-marker-alt"></i></div>
                </div>
            </div>
            <div class="col-lg-3 col-6">
                <div class="small-box bg-warning">
                    <div class="inner"><h3>${totalUnit.toLocaleString('id-ID')}</h3><p>Total Unit Implementasi</p></div>
                    <div class="icon"><i class="fas fa-tools"></i></div>
                </div>
            </div>
            <div class="col-lg-3 col-6">
                <div class="small-box bg-danger">
                    <div class="inner"><h3>${activePrograms}</h3><p>Program Aktif</p></div>
                    <div class="icon"><i class="fas fa-tasks"></i></div>
                </div>
            </div>
        `;
    };

    const renderPieChart = (data) => {
        const ctx = document.getElementById('komponenPieChart').getContext('2d');
        const groupedData = groupDataByKomponen(data);
        const distribution = groupedData.reduce((acc, item) => {
            acc[item.komponen_tipe] = (acc[item.komponen_tipe] || 0) + 1;
            return acc;
        }, {});

        if (komponenPieChart) komponenPieChart.destroy();
        komponenPieChart = new Chart(ctx, {
            type: 'pie',
            data: {
                labels: Object.keys(distribution),
                datasets: [{ data: Object.values(distribution), backgroundColor: ['#007bff', '#28a745', '#ffc107', '#dc3545', '#17a2b8', '#6c757d'] }]
            },
            options: { responsive: true, maintainAspectRatio: false }
        });
    };

    const renderMap = (data) => {
        const ensureMapVisible = () => {
            if (map && document.getElementById('map').offsetParent !== null) {
                map.invalidateSize();
            }
        };

        if (!map) {
            map = L.map('map').setView([-8.409518, 115.188919], 10);
            L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', { maxZoom: 19, attribution: '&copy; OpenStreetMap' }).addTo(map);
        }
        
        setTimeout(() => ensureMapVisible(), 200);

        map.eachLayer(layer => { if (layer instanceof L.Marker) map.removeLayer(layer); });

        const validLocations = data.filter(item => item.lat && item.long);

        if(validLocations.length > 0) {
            const markers = validLocations.map(item => L.marker([item.lat, item.long]).bindPopup(`<b>${item.desa}</b><br>${item.komponen_tipe}`));
            const group = new L.featureGroup(markers).addTo(map);
            map.fitBounds(group.getBounds().pad(0.5));
        } else {
            map.setView([-8.409518, 115.188919], 10);
        }
    };
    
    const renderTable = (data) => {
        const tableBody = document.getElementById('komponen-table-body');
        tableBody.innerHTML = '';
        const groupedData = groupDataByKomponen(data);
        
        if (groupedData.length === 0) {
            tableBody.innerHTML = `<tr><td colspan="5" class="text-center py-4 text-muted">Tidak ada data yang cocok dengan filter.</td></tr>`;
            return;
        }

        groupedData.forEach(item => {
            const row = document.createElement('tr');
            row.style.cursor = 'pointer';
            row.dataset.komponenId = item.komponen_id;
            const statusClass = item.status_program === 'Active' ? 'badge-success' : 'badge-warning';
            row.innerHTML = `
                <td>${item.nama_program}</td>
                <td><strong>${item.komponen_tipe}</strong></td>
                <td>${(item.total_unit || 0).toLocaleString('id-ID')} ${item.satuan_unit || ''}</td>
                <td>${item.locations.length}</td>
                <td><span class="badge ${statusClass}">${item.status_program}</span></td>
            `;
            row.addEventListener('click', () => showDetailModal(item.komponen_id));
            tableBody.appendChild(row);
        });
    };

    const renderDashboard = (data) => {
        renderStatsCards(data);
        renderPieChart(data);
        renderMap(data);
        renderTable(data);
    };

    // --- UPDATED MODAL FUNCTIONS ---
    const showDetailModal = (komponenId) => {
        const groupedData = groupDataByKomponen(allData);
        const data = groupedData.find(item => item.komponen_id == komponenId);
        if (!data) return;

        document.getElementById('modal-title-heading').textContent = data.komponen_tipe;
        document.getElementById('modal-subtitle').textContent = `Bagian dari ${data.nama_program} (Tahun ${data.tahun_program})`;
        document.getElementById('modal-key-info').textContent = `Total ${(data.total_unit || 0).toLocaleString('id-ID')} ${data.satuan_unit || ''} diimplementasikan di ${data.locations.length} lokasi.`;
        
        const targetsList = document.getElementById('modal-targets');
        targetsList.innerHTML = data.targets.map(t => `<li><i class="fas fa-check-circle text-success mr-2"></i>${t}</li>`).join('') || '<li>Tidak ada target yang terhubung.</li>';
        
        const locationsBody = document.getElementById('modal-locations-body');
        locationsBody.innerHTML = data.locations.map(loc => `
            <tr>
                <td>${loc.provinsi || '-'}</td>
                <td>${loc.kabupaten || '-'}</td>
                <td>${loc.kecamatan || '-'}</td>
                <td>${loc.desa || '-'}</td>
                <td>${(loc.jumlah_per_lokasi || 0).toLocaleString('id-ID')} ${loc.satuan_per_lokasi || ''}</td>
            </tr>
        `).join('');

        $('#detailModal').modal('show');
    };

    const hideDetailModal = () => $('#detailModal').modal('hide');

    // --- DATA FETCHING & FILTERING ---
    const applyFiltersAndFetch = async () => {
        if (USE_MOCK_DATA) {
            // Simple client-side filtering for the demo
            let filteredData = MOCK_INIT_DATA.dashboard_data;
            const programId = document.getElementById('program_id').value;
            const komponenModelId = document.getElementById('komponenmodel_id').value;
            const tahun = document.getElementById('tahun').value;

            if (programId !== 'all') {
                filteredData = filteredData.filter(d => d.program_id == programId);
            }
            if (komponenModelId !== 'all') {
                // Mock filtering by component type name since IDs are not in sync
                const selectedKomponen = MOCK_INIT_DATA.filters.komponen_models.find(k => k.id == komponenModelId);
                if(selectedKomponen) {
                     filteredData = filteredData.filter(d => d.komponen_tipe === selectedKomponen.nama);
                }
            }
            if (tahun !== 'all') {
                filteredData = filteredData.filter(d => d.tahun_program == tahun);
            }
            allData = filteredData;
            renderDashboard(allData);
            return;
        }

        // Real API call logic
        showLoading();
        const programId = document.getElementById('program_id').value;
        const komponenModelId = document.getElementById('komponenmodel_id').value;
        const tahun = document.getElementById('tahun').value;
        
        const params = new URLSearchParams();
        if (programId !== 'all') params.append('program_id', programId);
        if (komponenModelId !== 'all') params.append('komponenmodel_id', komponenModelId);
        if (tahun !== 'all') params.append('tahun', tahun);

        try {
            const response = await fetch(`${API_BASE_URL}/api/dashboard-data?${params.toString()}`);
            if (!response.ok) throw new Error(`HTTP error! status: ${response.status}`);
            const data = await response.json();
            
            allData = data.dashboard_data; 
            renderDashboard(allData);
            
        } catch (error) {
            console.error("Could not fetch dashboard data:", error);
            document.getElementById('komponen-table-body').innerHTML = `<tr><td colspan="5" class="text-center py-4 text-danger">Gagal memuat data. Periksa koneksi atau hubungi administrator.</td></tr>`;
        } finally {
            hideLoading();
        }
    };
    
    const initializeDashboard = async () => {
        showLoading();
        try {
            let initData;
            if (USE_MOCK_DATA) {
                initData = MOCK_INIT_DATA;
            } else {
                 const response = await fetch(`${API_BASE_URL}/api/dashboard-init`);
                if (!response.ok) throw new Error('Failed to initialize from API');
                initData = await response.json();
            }

            const programSelect = document.getElementById('program_id');
            initData.filters.programs.forEach(p => programSelect.innerHTML += `<option value="${p.id}">${p.nama}</option>`);

            const komponenSelect = document.getElementById('komponenmodel_id');
            initData.filters.komponen_models.forEach(k => komponenSelect.innerHTML += `<option value="${k.id}">${k.nama}</option>`);
            
            const tahunSelect = document.getElementById('tahun');
            initData.filters.years.forEach(y => tahunSelect.innerHTML += `<option value="${y}">${y}</option>`);

            allData = initData.dashboard_data;
            renderDashboard(allData);

        } catch(error) {
            console.error("Could not initialize dashboard:", error);
            document.getElementById('komponen-table-body').innerHTML = `<tr><td colspan="5" class="text-center py-4 text-danger">Gagal menginisialisasi dashboard. Pastikan server backend berjalan atau aktifkan mode data tiruan.</td></tr>`;
        } finally {
            hideLoading();
        }
    };

    // --- MAIN EXECUTION ---
    document.addEventListener('DOMContentLoaded', () => {
        initializeDashboard();
        document.getElementById('applyFilters').addEventListener('click', applyFiltersAndFetch);
    });
</script>
</body>
</html>

```



***
# v2 of Dashboard by Gemini Template

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dashboard Komponen Model</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Chart.js for data visualization -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <!-- Leaflet.js for maps -->
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" integrity="sha256-p4NxAoJBhIIN+hmNHrzRCf9tD/miZyoHS5obTRR9BMY=" crossorigin="" />
    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js" integrity="sha256-20nQCchB9co0qIjJZRGuk2/Z9VM+kNiyxNV1lvTlZBo=" crossorigin=""></script>
    <script>
      tailwind.config = {
        theme: {
          extend: {
            fontFamily: {
              sans: ['Inter', 'sans-serif'],
            },
          }
        }
      }
    </script>
    <style>
        body { background-color: #f1f5f9; font-family: 'Inter', 'sans-serif'; }
        .leaflet-container { height: 400px; width: 100%; border-radius: 0.5rem; }
        #detailModal, #loading-overlay { display: none; } /* Hidden by default */
        .loader {
            border: 5px solid #f3f3f3;
            border-top: 5px solid #4f46e5;
            border-radius: 50%;
            width: 50px;
            height: 50px;
            animation: spin 1s linear infinite;
        }
        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
    </style>
</head>
<body class="p-4 md:p-8">

    <!-- Loading Overlay -->
    <div id="loading-overlay" class="fixed inset-0 bg-black bg-opacity-50 z-50 flex justify-center items-center">
        <div class="loader"></div>
    </div>

    <div class="max-w-7xl mx-auto">
        <!-- Header -->
        <header class="mb-8">
            <h1 class="text-3xl font-bold text-slate-800">Dashboard Komponen Model</h1>
            <p class="text-slate-500 mt-1">Analisis dan Monitoring Implementasi Program di Lapangan</p>
        </header>

        <!-- Filter Panel -->
        <div class="grid grid-cols-1 md:grid-cols-4 gap-4 mb-8 p-4 bg-white rounded-lg shadow">
            <h3 class="col-span-1 md:col-span-4 text-lg font-semibold text-slate-700">Filter Data</h3>
            <div>
                <label for="program_id" class="block text-sm font-medium text-slate-600">Program</label>
                <select id="program_id" class="mt-1 block w-full rounded-md border-slate-300 shadow-sm focus:border-indigo-300 focus:ring focus:ring-indigo-200 focus:ring-opacity-50">
                    <option value="all">Semua Program</option>
                </select>
            </div>
            <div>
                <label for="komponenmodel_id" class="block text-sm font-medium text-slate-600">Tipe Komponen</label>
                <select id="komponenmodel_id" class="mt-1 block w-full rounded-md border-slate-300 shadow-sm focus:border-indigo-300 focus:ring focus:ring-indigo-200 focus:ring-opacity-50">
                    <option value="all">Semua Tipe</option>
                </select>
            </div>
            <div>
                <label for="tahun" class="block text-sm font-medium text-slate-600">Tahun</label>
                <select id="tahun" class="mt-1 block w-full rounded-md border-slate-300 shadow-sm focus:border-indigo-300 focus:ring focus:ring-indigo-200 focus:ring-opacity-50">
                    <option value="all">Semua Tahun</option>
                </select>
            </div>
            <div class="self-end">
                <button id="applyFilters" class="w-full bg-indigo-600 text-white font-bold py-2 px-4 rounded-md hover:bg-indigo-700 transition duration-300">
                    Terapkan Filter
                </button>
            </div>
        </div>

        <!-- Main Content -->
        <main>
            <!-- Statistics Cards -->
            <section id="stats-cards" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 mb-8">
                <!-- Cards will be injected by JS -->
            </section>
            
            <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
                <div class="lg:col-span-1 flex flex-col gap-8">
                    <div class="bg-white p-6 rounded-lg shadow">
                        <h3 class="text-lg font-semibold text-slate-800 mb-4">Distribusi Tipe Komponen</h3>
                        <canvas id="komponenPieChart"></canvas>
                    </div>
                    <div class="bg-white p-6 rounded-lg shadow">
                        <h3 class="text-lg font-semibold text-slate-800 mb-4">Peta Sebaran Lokasi</h3>
                        <div id="map"></div>
                    </div>
                </div>

                <div class="lg:col-span-2 bg-white p-6 rounded-lg shadow">
                    <h3 class="text-lg font-semibold text-slate-800 mb-4">Rincian Komponen Program</h3>
                    <div class="overflow-x-auto">
                        <table class="min-w-full divide-y divide-slate-200">
                            <thead class="bg-slate-50">
                                <tr>
                                    <th class="px-6 py-3 text-left text-xs font-medium text-slate-500 uppercase tracking-wider">Program</th>
                                    <th class="px-6 py-3 text-left text-xs font-medium text-slate-500 uppercase tracking-wider">Tipe Komponen</th>
                                    <th class="px-6 py-3 text-left text-xs font-medium text-slate-500 uppercase tracking-wider">Total Unit</th>
                                    <th class="px-6 py-3 text-left text-xs font-medium text-slate-500 uppercase tracking-wider">Jml. Lokasi</th>
                                    <th class="px-6 py-3 text-left text-xs font-medium text-slate-500 uppercase tracking-wider">Status</th>
                                </tr>
                            </thead>
                            <tbody id="komponen-table-body" class="bg-white divide-y divide-slate-200"></tbody>
                        </table>
                    </div>
                </div>
            </div>
        </main>
    </div>

    <!-- Detail Modal (structure is the same) -->
    <div id="detailModal" class="fixed inset-0 bg-black bg-opacity-50 z-50 flex justify-center items-center p-4">
        <div class="bg-white rounded-lg shadow-xl w-full max-w-4xl max-h-[90vh] overflow-y-auto">
             <div class="sticky top-0 bg-white border-b border-slate-200 p-6 flex justify-between items-center">
                <div>
                    <h2 id="modal-title" class="text-2xl font-bold text-slate-800">Detail Komponen</h2>
                    <p id="modal-subtitle" class="text-slate-500 mt-1"></p>
                </div>
                <button id="closeModal" class="text-slate-500 hover:text-slate-800">
                    <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M18 6 6 18"/><path d="m6 6 12 12"/></svg>
                </button>
            </div>
            <div class="p-6">
                <div class="bg-slate-50 p-4 rounded-lg mb-6">
                    <p id="modal-key-info" class="text-slate-700"></p>
                </div>
                <div class="mb-6">
                    <h3 class="text-xl font-semibold text-slate-800 mb-3">Target Reinstra yang Didukung</h3>
                    <ul id="modal-targets" class="list-disc list-inside text-slate-600 space-y-1"></ul>
                </div>
                <div>
                    <h3 class="text-xl font-semibold text-slate-800 mb-3">Rincian Lokasi Implementasi</h3>
                    <div class="overflow-x-auto border border-slate-200 rounded-lg">
                        <table class="min-w-full divide-y divide-slate-200">
                            <thead class="bg-slate-50">
                                <tr>
                                    <th class="px-4 py-2 text-left text-xs font-medium text-slate-500 uppercase tracking-wider">Provinsi</th>
                                    <th class="px-4 py-2 text-left text-xs font-medium text-slate-500 uppercase tracking-wider">Kabupaten</th>
                                    <th class="px-4 py-2 text-left text-xs font-medium text-slate-500 uppercase tracking-wider">Kecamatan</th>
                                    <th class="px-4 py-2 text-left text-xs font-medium text-slate-500 uppercase tracking-wider">Desa</th>
                                    <th class="px-4 py-2 text-left text-xs font-medium text-slate-500 uppercase tracking-wider">Jumlah</th>
                                </tr>
                            </thead>
                            <tbody id="modal-locations-body" class="bg-white divide-y divide-slate-200"></tbody>
                        </table>
                    </div>
                </div>
            </div>
        </div>
    </div>


    <script>
    // --- GLOBAL VARIABLES ---
    let komponenPieChart, map;
    let allData = []; // This will be populated by the API call
    // --- FIXED: Added a base URL for the API endpoints ---
    // IMPORTANT: Change this to your actual Laravel development server URL
    const API_BASE_URL = 'http://127.0.0.1:8000'; 

    // --- UI HELPER FUNCTIONS ---
    const showLoading = () => document.getElementById('loading-overlay').style.display = 'flex';
    const hideLoading = () => document.getElementById('loading-overlay').style.display = 'none';
    
    // --- UTILITY FUNCTIONS ---
    const groupDataByKomponen = (data) => {
        const grouped = data.reduce((acc, current) => {
            const kompoId = current.komponen_id;
            if (!acc[kompoId]) {
                acc[kompoId] = {
                    komponen_id: current.komponen_id,
                    komponen_tipe: current.komponen_tipe,
                    total_unit: current.total_unit,
                    satuan_unit: current.satuan_unit,
                    program_id: current.program_id,
                    nama_program: current.nama_program,
                    status_program: current.status_program,
                    tahun_program: current.tahun_program,
                    locations: [],
                    targets: new Set()
                };
            }
            acc[kompoId].locations.push({
                provinsi: current.provinsi,
                kabupaten: current.kabupaten,
                kecamatan: current.kecamatan,
                desa: current.desa,
                jumlah_per_lokasi: current.jumlah_per_lokasi,
                satuan_per_lokasi: current.satuan_per_lokasi,
                lat: current.lat,
                long: current.long,
            });
            if (current.target_reinstra) {
                 current.target_reinstra.split(';').map(t => t.trim()).filter(Boolean).forEach(t => acc[kompoId].targets.add(t));
            }
            return acc;
        }, {});

        return Object.values(grouped).map(item => ({ ...item, targets: Array.from(item.targets) }));
    };

    // --- RENDERING FUNCTIONS (similar to before) ---
    const renderStatsCards = (data) => {
        const groupedData = groupDataByKomponen(data);
        const totalKomponen = groupedData.length;
        const totalLokasi = data.length;
        const totalUnit = groupedData.reduce((sum, item) => sum + (item.total_unit || 0), 0);
        const activePrograms = new Set(groupedData.filter(d => d.status_program === 'Active').map(d => d.program_id)).size;

        document.getElementById('stats-cards').innerHTML = `
            <div class="bg-white p-6 rounded-lg shadow"> <p class="text-sm text-slate-500">Total Komponen</p> <p class="text-3xl font-bold text-slate-800">${totalKomponen}</p> </div>
            <div class="bg-white p-6 rounded-lg shadow"> <p class="text-sm text-slate-500">Total Lokasi Tersebar</p> <p class="text-3xl font-bold text-slate-800">${totalLokasi}</p> </div>
            <div class="bg-white p-6 rounded-lg shadow"> <p class="text-sm text-slate-500">Total Unit Implementasi</p> <p class="text-3xl font-bold text-slate-800">${totalUnit.toLocaleString('id-ID')}</p> </div>
            <div class="bg-white p-6 rounded-lg shadow"> <p class="text-sm text-slate-500">Program Aktif</p> <p class="text-3xl font-bold text-slate-800">${activePrograms}</p> </div>
        `;
    };

    const renderPieChart = (data) => {
        const ctx = document.getElementById('komponenPieChart').getContext('2d');
        const groupedData = groupDataByKomponen(data);
        const distribution = groupedData.reduce((acc, item) => {
            acc[item.komponen_tipe] = (acc[item.komponen_tipe] || 0) + 1;
            return acc;
        }, {});

        if (komponenPieChart) komponenPieChart.destroy();
        komponenPieChart = new Chart(ctx, {
            type: 'pie',
            data: {
                labels: Object.keys(distribution),
                datasets: [{ data: Object.values(distribution), backgroundColor: ['#4f46e5', '#7c3aed', '#db2777', '#f97316', '#16a34a', '#0ea5e9'] }]
            },
            options: { responsive: true, maintainAspectRatio: false }
        });
    };

    const renderMap = (data) => {
        if (!map) {
            map = L.map('map').setView([-8.409518, 115.188919], 9);
            L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', { maxZoom: 19, attribution: '&copy; OpenStreetMap' }).addTo(map);
        }
        map.eachLayer(layer => { if (layer instanceof L.Marker) map.removeLayer(layer); });

        const validLocations = data.filter(item => item.lat && item.long);

        if(validLocations.length > 0) {
            const markers = validLocations.map(item => L.marker([item.lat, item.long]).bindPopup(`<b>${item.desa}</b><br>${item.komponen_tipe}`));
            const group = new L.featureGroup(markers).addTo(map);
            map.fitBounds(group.getBounds().pad(0.5));
        } else {
            map.setView([-8.409518, 115.188919], 9);
        }
    };
    
    const renderTable = (data) => {
        const tableBody = document.getElementById('komponen-table-body');
        tableBody.innerHTML = '';
        const groupedData = groupDataByKomponen(data);
        
        if (groupedData.length === 0) {
            tableBody.innerHTML = `<tr><td colspan="5" class="text-center py-8 text-slate-500">Tidak ada data yang cocok dengan filter.</td></tr>`;
            return;
        }

        groupedData.forEach(item => {
            const row = document.createElement('tr');
            row.className = 'hover:bg-slate-50 cursor-pointer';
            row.dataset.komponenId = item.komponen_id;
            row.innerHTML = `
                <td class="px-6 py-4 whitespace-nowrap text-sm text-slate-700">${item.nama_program}</td>
                <td class="px-6 py-4 whitespace-nowrap text-sm font-medium text-slate-900">${item.komponen_tipe}</td>
                <td class="px-6 py-4 whitespace-nowrap text-sm text-slate-700">${(item.total_unit || 0).toLocaleString('id-ID')} ${item.satuan_unit || ''}</td>
                <td class="px-6 py-4 whitespace-nowrap text-sm text-slate-700">${item.locations.length}</td>
                <td class="px-6 py-4 whitespace-nowrap text-sm"><span class="px-2 inline-flex text-xs leading-5 font-semibold rounded-full ${item.status_program === 'Active' ? 'bg-green-100 text-green-800' : 'bg-yellow-100 text-yellow-800'}">${item.status_program}</span></td>
            `;
            row.addEventListener('click', () => showDetailModal(item.komponen_id));
            tableBody.appendChild(row);
        });
    };
    
    // --- MODAL FUNCTIONS ---
    const showDetailModal = (komponenId) => {
        const groupedData = groupDataByKomponen(allData);
        const data = groupedData.find(item => item.komponen_id == komponenId);
        if (!data) return;

        document.getElementById('modal-title').textContent = data.komponen_tipe;
        document.getElementById('modal-subtitle').textContent = `Bagian dari ${data.nama_program} (Tahun ${data.tahun_program})`;
        document.getElementById('modal-key-info').textContent = `Total ${(data.total_unit || 0).toLocaleString('id-ID')} ${data.satuan_unit || ''} diimplementasikan di ${data.locations.length} lokasi.`;
        
        const targetsList = document.getElementById('modal-targets');
        targetsList.innerHTML = data.targets.map(t => `<li>${t}</li>`).join('') || '<li>Tidak ada target yang terhubung.</li>';
        
        const locationsBody = document.getElementById('modal-locations-body');
        locationsBody.innerHTML = data.locations.map(loc => `
            <tr>
                <td class="px-4 py-3 text-sm text-slate-700">${loc.provinsi || '-'}</td>
                <td class="px-4 py-3 text-sm text-slate-700">${loc.kabupaten || '-'}</td>
                <td class="px-4 py-3 text-sm text-slate-700">${loc.kecamatan || '-'}</td>
                <td class="px-4 py-3 text-sm font-medium text-slate-900">${loc.desa || '-'}</td>
                <td class="px-4 py-3 text-sm text-slate-700">${(loc.jumlah_per_lokasi || 0).toLocaleString('id-ID')} ${loc.satuan_per_lokasi || ''}</td>
            </tr>
        `).join('');

        document.getElementById('detailModal').style.display = 'flex';
    };

    const hideDetailModal = () => document.getElementById('detailModal').style.display = 'none';

    // --- DATA FETCHING & FILTERING ---
    const fetchDashboardData = async () => {
        showLoading();
        const programId = document.getElementById('program_id').value;
        const komponenModelId = document.getElementById('komponenmodel_id').value;
        const tahun = document.getElementById('tahun').value;
        
        const params = new URLSearchParams();
        if (programId !== 'all') params.append('program_id', programId);
        if (komponenModelId !== 'all') params.append('komponenmodel_id', komponenModelId);
        if (tahun !== 'all') params.append('tahun', tahun);

        try {
            // --- FIXED: Used API_BASE_URL to create a full URL ---
            const response = await fetch(`${API_BASE_URL}/api/dashboard-data?${params.toString()}`);
            if (!response.ok) throw new Error(`HTTP error! status: ${response.status}`);
            const data = await response.json();
            
            allData = data.dashboard_data; 
            renderDashboard(allData);
            
        } catch (error) {
            console.error("Could not fetch dashboard data:", error);
            document.getElementById('komponen-table-body').innerHTML = `<tr><td colspan="5" class="text-center py-8 text-red-500">Gagal memuat data. Periksa koneksi atau hubungi administrator.</td></tr>`;
        } finally {
            hideLoading();
        }
    };
    
    const initializeFiltersAndLoadData = async () => {
        showLoading();
        try {
            // --- FIXED: Used API_BASE_URL to create a full URL ---
            const response = await fetch(`${API_BASE_URL}/api/dashboard-init`);
            if (!response.ok) throw new Error('Failed to initialize');
            const initData = await response.json();

            const programSelect = document.getElementById('program_id');
            initData.filters.programs.forEach(p => programSelect.innerHTML += `<option value="${p.id}">${p.nama}</option>`);

            const komponenSelect = document.getElementById('komponenmodel_id');
            initData.filters.komponen_models.forEach(k => komponenSelect.innerHTML += `<option value="${k.id}">${k.nama}</option>`);
            
            const tahunSelect = document.getElementById('tahun');
            initData.filters.years.forEach(y => tahunSelect.innerHTML += `<option value="${y}">${y}</option>`);

            allData = initData.dashboard_data;
            renderDashboard(allData);

        } catch(error) {
            console.error("Could not initialize dashboard:", error);
            document.getElementById('komponen-table-body').innerHTML = `<tr><td colspan="5" class="text-center py-8 text-red-500">Gagal menginisialisasi dashboard. Pastikan server backend berjalan.</td></tr>`;
        } finally {
            hideLoading();
        }
    };

    // --- MAIN EXECUTION ---
    document.addEventListener('DOMContentLoaded', () => {
        initializeFiltersAndLoadData();

        document.getElementById('applyFilters').addEventListener('click', fetchDashboardData);
        document.getElementById('closeModal').addEventListener('click', hideDetailModal);
        
        window.addEventListener('keydown', e => e.key === 'Escape' && hideDetailModal());
        document.getElementById('detailModal').addEventListener('click', e => e.target.id === 'detailModal' && hideDetailModal());
    });
    </script>
</body>
</html>


```

# v1 Komodel Dashboard
## this below are previous version with mock data

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dashboard Komponen Model</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Chart.js for data visualization -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <!-- Leaflet.js for maps -->
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" integrity="sha256-p4NxAoJBhIIN+hmNHrzRCf9tD/miZyoHS5obTRR9BMY=" crossorigin="" />
    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js" integrity="sha256-20nQCchB9co0qIjJZRGuk2/Z9VM+kNiyxNV1lvTlZBo=" crossorigin=""></script>
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide-react@0.294.0/dist/lucide-react.js"></script>
    <script>
      tailwind.config = {
        theme: {
          extend: {
            fontFamily: {
              sans: ['Inter', 'sans-serif'],
            },
          }
        }
      }
    </script>
    <style>
        body { background-color: #f1f5f9; font-family: 'Inter', sans-serif; }
        .leaflet-container { height: 400px; width: 100%; border-radius: 0.5rem; }
        #detailModal { display: none; } /* Hidden by default */
    </style>
</head>
<body class="p-4 md:p-8">

    <div class="max-w-7xl mx-auto">
        <!-- Header -->
        <header class="mb-8">
            <h1 class="text-3xl font-bold text-slate-800">Dashboard Komponen Model</h1>
            <p class="text-slate-500 mt-1">Analisis dan Monitoring Implementasi Program di Lapangan</p>
        </header>

        <!-- Filter Panel -->
        <div class="grid grid-cols-1 md:grid-cols-4 gap-4 mb-8 p-4 bg-white rounded-lg shadow">
            <h3 class="col-span-1 md:col-span-4 text-lg font-semibold text-slate-700">Filter Data</h3>
            <div>
                <label for="program_id" class="block text-sm font-medium text-slate-600">Program</label>
                <select id="program_id" class="mt-1 block w-full rounded-md border-slate-300 shadow-sm focus:border-indigo-300 focus:ring focus:ring-indigo-200 focus:ring-opacity-50">
                    <option value="all">Semua Program</option>
                </select>
            </div>
            <div>
                <label for="komponenmodel_id" class="block text-sm font-medium text-slate-600">Tipe Komponen</label>
                <select id="komponenmodel_id" class="mt-1 block w-full rounded-md border-slate-300 shadow-sm focus:border-indigo-300 focus:ring focus:ring-indigo-200 focus:ring-opacity-50">
                    <option value="all">Semua Tipe</option>
                </select>
            </div>
            <div>
                <label for="tahun" class="block text-sm font-medium text-slate-600">Tahun</label>
                <select id="tahun" class="mt-1 block w-full rounded-md border-slate-300 shadow-sm focus:border-indigo-300 focus:ring focus:ring-indigo-200 focus:ring-opacity-50">
                    <option value="all">Semua Tahun</option>
                </select>
            </div>
            <div class="self-end">
                <button id="applyFilters" class="w-full bg-indigo-600 text-white font-bold py-2 px-4 rounded-md hover:bg-indigo-700 transition duration-300">
                    Terapkan Filter
                </button>
            </div>
        </div>

        <!-- Main Content -->
        <main>
            <!-- Statistics Cards -->
            <section id="stats-cards" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 mb-8">
                <!-- Cards will be injected by JS -->
            </section>
            
            <!-- Visualizations and Table -->
            <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
                <!-- Left Column: Charts & Map -->
                <div class="lg:col-span-1 flex flex-col gap-8">
                    <div class="bg-white p-6 rounded-lg shadow">
                        <h3 class="text-lg font-semibold text-slate-800 mb-4">Distribusi Tipe Komponen</h3>
                        <canvas id="komponenPieChart"></canvas>
                    </div>
                    <div class="bg-white p-6 rounded-lg shadow">
                        <h3 class="text-lg font-semibold text-slate-800 mb-4">Peta Sebaran Lokasi</h3>
                        <div id="map"></div>
                    </div>
                </div>

                <!-- Right Column: Detailed Table -->
                <div class="lg:col-span-2 bg-white p-6 rounded-lg shadow">
                    <h3 class="text-lg font-semibold text-slate-800 mb-4">Rincian Komponen Program</h3>
                    <div class="overflow-x-auto">
                        <table class="min-w-full divide-y divide-slate-200">
                            <thead class="bg-slate-50">
                                <tr>
                                    <th class="px-6 py-3 text-left text-xs font-medium text-slate-500 uppercase tracking-wider">Program</th>
                                    <th class="px-6 py-3 text-left text-xs font-medium text-slate-500 uppercase tracking-wider">Tipe Komponen</th>
                                    <th class="px-6 py-3 text-left text-xs font-medium text-slate-500 uppercase tracking-wider">Total Unit</th>
                                    <th class="px-6 py-3 text-left text-xs font-medium text-slate-500 uppercase tracking-wider">Jml. Lokasi</th>
                                    <th class="px-6 py-3 text-left text-xs font-medium text-slate-500 uppercase tracking-wider">Status</th>
                                </tr>
                            </thead>
                            <tbody id="komponen-table-body" class="bg-white divide-y divide-slate-200">
                                <!-- Table rows will be injected by JS -->
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
        </main>
    </div>

    <!-- Detail Modal -->
    <div id="detailModal" class="fixed inset-0 bg-black bg-opacity-50 z-50 flex justify-center items-center p-4">
        <div class="bg-white rounded-lg shadow-xl w-full max-w-4xl max-h-[90vh] overflow-y-auto">
            <!-- Modal Header -->
            <div class="sticky top-0 bg-white border-b border-slate-200 p-6 flex justify-between items-center">
                <div>
                    <h2 id="modal-title" class="text-2xl font-bold text-slate-800">Detail Komponen</h2>
                    <p id="modal-subtitle" class="text-slate-500 mt-1"></p>
                </div>
                <button id="closeModal" class="text-slate-500 hover:text-slate-800">
                    <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-x"><path d="M18 6 6 18"/><path d="m6 6 12 12"/></svg>
                </button>
            </div>
            
            <!-- Modal Content -->
            <div class="p-6">
                <!-- Key Info -->
                <div class="bg-slate-50 p-4 rounded-lg mb-6">
                    <p id="modal-key-info" class="text-slate-700"></p>
                </div>
                
                <!-- Strategic Goals -->
                <div class="mb-6">
                    <h3 class="text-xl font-semibold text-slate-800 mb-3">Target Reinstra yang Didukung</h3>
                    <ul id="modal-targets" class="list-disc list-inside text-slate-600 space-y-1">
                        <!-- Targets will be injected here -->
                    </ul>
                </div>

                <!-- Location Breakdown -->
                <div>
                    <h3 class="text-xl font-semibold text-slate-800 mb-3">Rincian Lokasi Implementasi</h3>
                    <div class="overflow-x-auto border border-slate-200 rounded-lg">
                        <table class="min-w-full divide-y divide-slate-200">
                            <thead class="bg-slate-50">
                                <tr>
                                    <th class="px-4 py-2 text-left text-xs font-medium text-slate-500 uppercase tracking-wider">Provinsi</th>
                                    <th class="px-4 py-2 text-left text-xs font-medium text-slate-500 uppercase tracking-wider">Kabupaten</th>
                                    <th class="px-4 py-2 text-left text-xs font-medium text-slate-500 uppercase tracking-wider">Kecamatan</th>
                                    <th class="px-4 py-2 text-left text-xs font-medium text-slate-500 uppercase tracking-wider">Desa</th>
                                    <th class="px-4 py-2 text-left text-xs font-medium text-slate-500 uppercase tracking-wider">Jumlah</th>
                                </tr>
                            </thead>
                            <tbody id="modal-locations-body" class="bg-white divide-y divide-slate-200">
                                <!-- Location rows will be injected here -->
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
        </div>
    </div>


    <script>
    // --- MOCK DATA ---
    // This simulates the result of the complex SQL query.
    // In a real application, you would fetch this data from an API.
    const mockApiData = [
        { komponen_id: 1, komponen_tipe: 'Bibit Pohon Bakau', total_unit: 10000, satuan_unit: 'Pohon', program_id: 1, nama_program: 'Konservasi Mangrove Pesisir Utara', status_program: 'Active', tahun_program: 2024, jumlah_lokasi: 2, daftar_provinsi: 'Bali', lat: -8.04, long: 114.45, provinsi: 'Bali', kabupaten: 'Buleleng', kecamatan: 'Gerokgak', desa: 'Sumberklampok', jumlah_per_lokasi: 7000, satuan_per_lokasi: 'Pohon', target_reinstra: 'Meningkatkan tutupan lahan; Mendukung keanekaragaman hayati' },
        { komponen_id: 1, komponen_tipe: 'Bibit Pohon Bakau', total_unit: 10000, satuan_unit: 'Pohon', program_id: 1, nama_program: 'Konservasi Mangrove Pesisir Utara', status_program: 'Active', tahun_program: 2024, jumlah_lokasi: 2, daftar_provinsi: 'Bali', lat: -8.08, long: 114.52, provinsi: 'Bali', kabupaten: 'Buleleng', kecamatan: 'Gerokgak', desa: 'Pejarakan', jumlah_per_lokasi: 3000, satuan_per_lokasi: 'Pohon', target_reinstra: 'Meningkatkan tutupan lahan; Mendukung keanekaragaman hayati' },
        { komponen_id: 2, komponen_tipe: 'Pupuk Organik Cair', total_unit: 500, satuan_unit: 'Liter', program_id: 2, nama_program: 'Pemberdayaan Petani Kopi Kintamani', status_program: 'Finished', tahun_program: 2023, jumlah_lokasi: 1, daftar_provinsi: 'Bali', lat: -8.27, long: 115.33, provinsi: 'Bali', kabupaten: 'Bangli', kecamatan: 'Kintamani', desa: 'Suter', jumlah_per_lokasi: 500, satuan_per_lokasi: 'Liter', target_reinstra: 'Meningkatkan hasil panen; Pertanian berkelanjutan' },
        { komponen_id: 3, komponen_tipe: 'Instalasi Biogas', total_unit: 20, satuan_unit: 'Unit', program_id: 2, nama_program: 'Pemberdayaan Petani Kopi Kintamani', status_program: 'Finished', tahun_program: 2023, jumlah_lokasi: 1, daftar_provinsi: 'Bali', lat: -8.29, long: 115.34, provinsi: 'Bali', kabupaten: 'Bangli', kecamatan: 'Kintamani', desa: 'Belancan', jumlah_per_lokasi: 20, satuan_per_lokasi: 'Unit', target_reinstra: 'Energi terbarukan; Mengurangi limbah ternak' },
        { komponen_id: 4, komponen_tipe: 'Bibit Pohon Aren', total_unit: 2500, satuan_unit: 'Pohon', program_id: 3, nama_program: 'Penghijauan Hulu Sungai Ayung', status_program: 'Active', tahun_program: 2024, jumlah_lokasi: 3, daftar_provinsi: 'Bali', lat: -8.32, long: 115.26, provinsi: 'Bali', kabupaten: 'Badung', kecamatan: 'Petang', desa: 'Carangsari', jumlah_per_lokasi: 1000, satuan_per_lokasi: 'Pohon', target_reinstra: 'Menjaga sumber mata air; Mencegah erosi' },
        { komponen_id: 4, komponen_tipe: 'Bibit Pohon Aren', total_unit: 2500, satuan_unit: 'Pohon', program_id: 3, nama_program: 'Penghijauan Hulu Sungai Ayung', status_program: 'Active', tahun_program: 2024, jumlah_lokasi: 3, daftar_provinsi: 'Bali', lat: -8.35, long: 115.27, provinsi: 'Bali', kabupaten: 'Badung', kecamatan: 'Petang', desa: 'Getasan', jumlah_per_lokasi: 800, satuan_per_lokasi: 'Pohon', target_reinstra: 'Menjaga sumber mata air; Mencegah erosi' },
        { komponen_id: 4, komponen_tipe: 'Bibit Pohon Aren', total_unit: 2500, satuan_unit: 'Pohon', program_id: 3, nama_program: 'Penghijauan Hulu Sungai Ayung', status_program: 'Active', tahun_program: 2024, jumlah_lokasi: 3, daftar_provinsi: 'Bali', lat: -8.37, long: 115.25, provinsi: 'Bali', kabupaten: 'Badung', kecamatan: 'Petang', desa: 'Pangsang', jumlah_per_lokasi: 700, satuan_per_lokasi: 'Pohon', target_reinstra: 'Menjaga sumber mata air; Mencegah erosi' },
        { komponen_id: 5, komponen_tipe: 'Rumah Ikan (Fish Apartment)', total_unit: 50, satuan_unit: 'Unit', program_id: 1, nama_program: 'Konservasi Mangrove Pesisir Utara', status_program: 'Active', tahun_program: 2024, jumlah_lokasi: 1, daftar_provinsi: 'Bali', lat: -8.11, long: 114.63, provinsi: 'Bali', kabupaten: 'Buleleng', kecamatan: 'Seririt', desa: 'Penyabangan', jumlah_per_lokasi: 50, satuan_per_lokasi: 'Unit', target_reinstra: 'Meningkatkan populasi ikan; Mendukung keanekaragaman hayati' },
    ];
    
    // --- GLOBAL VARIABLES ---
    let komponenPieChart, map;
    const allData = mockApiData;

    // --- UTILITY FUNCTIONS ---
    const groupDataByKomponen = (data) => {
        const grouped = data.reduce((acc, current) => {
            if (!acc[current.komponen_id]) {
                acc[current.komponen_id] = {
                    ...current, // Copy all properties from the first occurrence
                    locations: [], // Add a new property to hold location details
                    targets: new Set((current.target_reinstra || '').split(';').map(t => t.trim()).filter(Boolean))
                };
            }
            acc[current.komponen_id].locations.push({
                provinsi: current.provinsi,
                kabupaten: current.kabupaten,
                kecamatan: current.kecamatan,
                desa: current.desa,
                jumlah_per_lokasi: current.jumlah_per_lokasi,
                satuan_per_lokasi: current.satuan_per_lokasi,
                lat: current.lat,
                long: current.long,
            });
            // Add targets from subsequent rows
            (current.target_reinstra || '').split(';').map(t => t.trim()).filter(Boolean).forEach(t => acc[current.komponen_id].targets.add(t));
            return acc;
        }, {});

        // Convert the accumulator object back to an array and targets Set to array
        return Object.values(grouped).map(item => {
            item.targets = Array.from(item.targets);
            return item;
        });
    };

    // --- RENDERING FUNCTIONS ---
    
    const renderStatsCards = (data) => {
        const groupedData = groupDataByKomponen(data);
        const totalKomponen = groupedData.length;
        const totalLokasi = data.length; // Each row is a unique location
        const totalUnit = groupedData.reduce((sum, item) => sum + item.total_unit, 0);
        const activePrograms = new Set(groupedData.filter(d => d.status_program === 'Active').map(d => d.program_id)).size;

        const container = document.getElementById('stats-cards');
        container.innerHTML = `
            <div class="bg-white p-6 rounded-lg shadow flex items-center gap-4">
                <div>
                    <p class="text-sm text-slate-500">Total Komponen</p>
                    <p class="text-3xl font-bold text-slate-800">${totalKomponen}</p>
                </div>
            </div>
            <div class="bg-white p-6 rounded-lg shadow flex items-center gap-4">
                <div>
                    <p class="text-sm text-slate-500">Total Lokasi Tersebar</p>
                    <p class="text-3xl font-bold text-slate-800">${totalLokasi}</p>
                </div>
            </div>
            <div class="bg-white p-6 rounded-lg shadow flex items-center gap-4">
                <div>
                    <p class="text-sm text-slate-500">Total Unit Implementasi</p>
                    <p class="text-3xl font-bold text-slate-800">${totalUnit.toLocaleString('id-ID')}</p>
                </div>
            </div>
             <div class="bg-white p-6 rounded-lg shadow flex items-center gap-4">
                <div>
                    <p class="text-sm text-slate-500">Program Aktif</p>
                    <p class="text-3xl font-bold text-slate-800">${activePrograms}</p>
                </div>
            </div>
        `;
    };

    const renderPieChart = (data) => {
        const ctx = document.getElementById('komponenPieChart').getContext('2d');
        const groupedData = groupDataByKomponen(data);
        const distribution = groupedData.reduce((acc, item) => {
            acc[item.komponen_tipe] = (acc[item.komponen_tipe] || 0) + 1;
            return acc;
        }, {});

        if (komponenPieChart) {
            komponenPieChart.destroy();
        }

        komponenPieChart = new Chart(ctx, {
            type: 'pie',
            data: {
                labels: Object.keys(distribution),
                datasets: [{
                    label: 'Jumlah Komponen',
                    data: Object.values(distribution),
                    backgroundColor: [
                        '#4f46e5', '#7c3aed', '#db2777', '#f97316', '#16a34a', '#0ea5e9'
                    ],
                    hoverOffset: 4
                }]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false
            }
        });
    };

    const renderMap = (data) => {
        if (!map) {
            map = L.map('map').setView([-8.409518, 115.188919], 9); // Centered on Bali
            L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
                maxZoom: 19,
                attribution: '&copy; <a href="http://www.openstreetmap.org/copyright">OpenStreetMap</a>'
            }).addTo(map);
        }

        // Clear existing markers
        map.eachLayer((layer) => {
            if (layer instanceof L.Marker) {
                map.removeLayer(layer);
            }
        });

        if(data.length > 0) {
            const markers = [];
            data.forEach(item => {
                const marker = L.marker([item.lat, item.long]).addTo(map)
                    .bindPopup(`<b>${item.desa}, ${item.kecamatan}</b><br>${item.komponen_tipe}`);
                markers.push(marker);
            });
            // Auto-zoom to fit all markers
            const group = new L.featureGroup(markers);
            map.fitBounds(group.getBounds().pad(0.5));
        } else {
             map.setView([-8.409518, 115.188919], 9);
        }
    };
    
    const renderTable = (data) => {
        const tableBody = document.getElementById('komponen-table-body');
        tableBody.innerHTML = ''; // Clear existing table
        const groupedData = groupDataByKomponen(data);
        
        if (groupedData.length === 0) {
            tableBody.innerHTML = `<tr><td colspan="5" class="text-center py-8 text-slate-500">Tidak ada data yang sesuai dengan filter.</td></tr>`;
            return;
        }

        groupedData.forEach(item => {
            const row = document.createElement('tr');
            row.className = 'hover:bg-slate-50 cursor-pointer';
            row.dataset.komponenId = item.komponen_id;
            row.innerHTML = `
                <td class="px-6 py-4 whitespace-nowrap text-sm text-slate-700">${item.nama_program}</td>
                <td class="px-6 py-4 whitespace-nowrap text-sm font-medium text-slate-900">${item.komponen_tipe}</td>
                <td class="px-6 py-4 whitespace-nowrap text-sm text-slate-700">${item.total_unit.toLocaleString('id-ID')} ${item.satuan_unit}</td>
                <td class="px-6 py-4 whitespace-nowrap text-sm text-slate-700">${item.locations.length}</td>
                <td class="px-6 py-4 whitespace-nowrap text-sm">
                    <span class="px-2 inline-flex text-xs leading-5 font-semibold rounded-full ${item.status_program === 'Active' ? 'bg-green-100 text-green-800' : 'bg-yellow-100 text-yellow-800'}">
                        ${item.status_program}
                    </span>
                </td>
            `;
            row.addEventListener('click', () => showDetailModal(item.komponen_id));
            tableBody.appendChild(row);
        });
    };
    
    // --- MODAL FUNCTIONS ---
    const showDetailModal = (komponenId) => {
        const groupedData = groupDataByKomponen(allData);
        const data = groupedData.find(item => item.komponen_id === komponenId);
        if (!data) return;

        // Populate modal
        document.getElementById('modal-title').textContent = data.komponen_tipe;
        document.getElementById('modal-subtitle').textContent = `Bagian dari ${data.nama_program} (Tahun ${data.tahun_program})`;
        document.getElementById('modal-key-info').textContent = `Total ${data.total_unit.toLocaleString('id-ID')} ${data.satuan_unit} diimplementasikan di ${data.locations.length} lokasi.`;
        
        const targetsList = document.getElementById('modal-targets');
        targetsList.innerHTML = '';
        data.targets.forEach(target => {
            const li = document.createElement('li');
            li.textContent = target;
            targetsList.appendChild(li);
        });
        
        const locationsBody = document.getElementById('modal-locations-body');
        locationsBody.innerHTML = '';
        data.locations.forEach(loc => {
            locationsBody.innerHTML += `
                <tr>
                    <td class="px-4 py-3 whitespace-nowrap text-sm text-slate-700">${loc.provinsi}</td>
                    <td class="px-4 py-3 whitespace-nowrap text-sm text-slate-700">${loc.kabupaten}</td>
                    <td class="px-4 py-3 whitespace-nowrap text-sm text-slate-700">${loc.kecamatan}</td>
                    <td class="px-4 py-3 whitespace-nowrap text-sm font-medium text-slate-900">${loc.desa}</td>
                    <td class="px-4 py-3 whitespace-nowrap text-sm text-slate-700">${loc.jumlah_per_lokasi.toLocaleString('id-ID')} ${loc.satuan_per_lokasi}</td>
                </tr>
            `;
        });

        // Show modal
        document.getElementById('detailModal').style.display = 'flex';
    };

    const hideDetailModal = () => {
        document.getElementById('detailModal').style.display = 'none';
    };


    // --- INITIALIZATION & EVENT LISTENERS ---
    
    const populateFilters = () => {
        const programs = [...new Set(allData.map(item => JSON.stringify({id: item.program_id, name: item.nama_program})))].map(item => JSON.parse(item));
        const komponenTypes = [...new Set(allData.map(item => JSON.stringify({id: item.komponen_id, name: item.komponen_tipe})))].map(item => JSON.parse(item)); // Note: this should be mkomponenmodel.id in reality
        const years = [...new Set(allData.map(item => item.tahun_program))].sort((a,b) => b-a);

        const programSelect = document.getElementById('program_id');
        programs.forEach(p => programSelect.innerHTML += `<option value="${p.id}">${p.name}</option>`);

        const komponenSelect = document.getElementById('komponenmodel_id');
        // A real app would use a master table, here we just use the unique names
        const uniqueKomponenTipes = [...new Set(allData.map(item => item.komponen_tipe))];
        uniqueKomponenTipes.forEach(k => komponenSelect.innerHTML += `<option value="${k}">${k}</option>`);
        
        const tahunSelect = document.getElementById('tahun');
        years.forEach(y => tahunSelect.innerHTML += `<option value="${y}">${y}</option>`);
    };

    const applyFilters = () => {
        const programId = document.getElementById('program_id').value;
        const komponenTipe = document.getElementById('komponenmodel_id').value; // Using name for mock data
        const tahun = document.getElementById('tahun').value;

        let filteredData = allData;

        if (programId !== 'all') {
            filteredData = filteredData.filter(item => item.program_id == programId);
        }
        if (komponenTipe !== 'all') {
            filteredData = filteredData.filter(item => item.komponen_tipe == komponenTipe);
        }
        if (tahun !== 'all') {
            filteredData = filteredData.filter(item => item.tahun_program == tahun);
        }

        renderDashboard(filteredData);
    };

    const renderDashboard = (data) => {
        renderStatsCards(data);
        renderPieChart(data);
        renderMap(data);
        renderTable(data);
    };

    // --- MAIN EXECUTION ---
    document.addEventListener('DOMContentLoaded', () => {
        populateFilters();
        renderDashboard(allData);

        document.getElementById('applyFilters').addEventListener('click', applyFilters);
        document.getElementById('closeModal').addEventListener('click', hideDetailModal);
        
        // Close modal on escape key
        window.addEventListener('keydown', (event) => {
            if (event.key === 'Escape') {
                hideDetailModal();
            }
        });
        
        // Close modal on backdrop click
        document.getElementById('detailModal').addEventListener('click', (event) => {
            if (event.target.id === 'detailModal') {
                hideDetailModal();
            }
        });
    });

    </script>

</body>
</html>

```



***

***

***
