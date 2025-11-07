```Siap, saya paham sekali maksud Anda. Ini adalah skenario yang sangat umum untuk aplikasi enterprise: **membuat laporan dinamis berdasarkan filter yang bertingkat (cascading) dan opsional**.`

`Anda ingin membuat halaman filter di mana pilihan pada satu *dropdown* (seperti Program) akan memuat ulang pilihan di *dropdown* lain (seperti Kode Aktivitas atau Laporan Kegiatan), dan kemudian *query* ke database harus cukup pintar untuk menangani filter mana saja yang diisi oleh pengguna.`

`Anda benar, inti dari laporan ini adalah **me-looping data `trkegiatan`**. Filter yang Anda sebutkan (Program, Jenis Kegiatan, dll.) berfungsi sebagai "penyaring" untuk menentukan *kegiatan mana saja* yang akan kita tampilkan dalam *loop* tersebut.`

`Mari kita bangun ini langkah demi langkah, dengan asumsi kita menggunakan **Laravel**, karena struktur tabel dan penamaan file Anda (seperti `created_at`, `updated_at`, `model_type`) sangat mengindikasikan framework tersebut.```

-----

### 🏛️ 1. Penjelasan Model & Relasi (PENTING)

Langkah pertama adalah memastikan semua Model Eloquent Anda memiliki relasi (relationship) yang tepat. Inilah yang membuat *query* nanti menjadi sangat mudah.

Berdasarkan struktur DB Anda, ini adalah relasi minimal yang kita butuhkan:

**File: `app/Models/TrProgram.php`**

```php
class TrProgram extends Model
{
    // Relasi untuk mendapatkan semua 'outcome' dari program ini
    public function outcomes()
    {
        return $this->hasMany(TrProgramOutcome::class, 'program_id');
    }
}
```

**File: `app/Models/TrProgramOutcome.php`**

```php
class TrProgramOutcome extends Model
{
    // Relasi untuk mendapatkan 'program' induk
    public function program()
    {
        return $this->belongsTo(TrProgram::class, 'program_id');
    }

    // Relasi untuk mendapatkan semua 'output' dari outcome ini
    public function outputs()
    {
        return $this->hasMany(TrProgramOutcomeOutput::class, 'programoutcome_id');
    }
}
```

**File: `app/Models/TrProgramOutcomeOutput.php`**

```php
class TrProgramOutcomeOutput extends Model
{
    // Relasi untuk mendapatkan 'outcome' induk
    public function outcome()
    {
        return $this->belongsTo(TrProgramOutcome::class, 'programoutcome_id');
    }

    // Relasi untuk mendapatkan semua 'rencana aktivitas' dari output ini
    public function activities()
    {
        // 'trprogramoutcomeoutputactivity' [sumber 160]
        return $this->hasMany(TrProgramOutcomeOutputActivity::class, 'programoutcomeoutput_id');
    }
}
```

**File: `app/Models/TrProgramOutcomeOutputActivity.php`** (Kode Aktivitas Anda)

```php
class TrProgramOutcomeOutputActivity extends Model
{
    protected $table = 'trprogramoutcomeoutputactivity'; // [sumber 160]

    // Relasi untuk mendapatkan 'output' induk
    public function output()
    {
        return $this->belongsTo(TrProgramOutcomeOutput::class, 'programoutcomeoutput_id');
    }

    // Relasi untuk mendapatkan semua 'laporan kegiatan' dari rencana aktivitas ini
    public function kegiatanReports()
    {
        // 'trkegiatan' [sumber 78]
        return $this->hasMany(TrKegiatan::class, 'programoutcomeoutputactivity_id');
    }
}
```

**File: `app/Models/TrKegiatan.php`** (Laporan Kegiatan Anda)

```php
class TrKegiatan extends Model
{
    protected $table = 'trkegiatan'; // [sumber 78]

    // Relasi untuk mendapatkan 'rencana aktivitas' (Kode Activity) induknya
    public function activityPlan()
    {
        // 'trprogramoutcomeoutputactivity' [sumber 160]
        return $this->belongsTo(TrProgramOutcomeOutputActivity::class, 'programoutcomeoutputactivity_id');
    }

    // Relasi untuk mendapatkan data 'jenis kegiatan'
    public function jenisKegiatan()
    {
        // 'mjeniskegiatan' [sumber 32]
        return $this->belongsTo(MJenisKegiatan::class, 'jeniskegiatan_id');
    }

    // Relasi untuk data detail lainnya (summary & detail)
    public function lokasi()
    {
        return $this->hasMany(TrKegiatanLokasi::class, 'kegiatan_id');
    }

    public function mitra()
    {
        return $this->hasMany(TrKegiatanMitra::class, 'kegiatan_id');
    }
    
    // ...tambahkan relasi lain seperti 'penulis', 'sektor', dll.
}
```

-----

### 🎮 2. Controller (Logika Backend & AJAX)

Ini adalah otak dari proses. Kita akan membuat satu *controller* untuk menangani form, *query* AJAX, dan pembuatan laporan.

**File: `app/Http/Controllers/ReportController.php`**

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Models\TrProgram;
use App\Models\MJenisKegiatan;
use App\Models\TrKegiatan;
use App\Models\TrProgramOutcomeOutputActivity;

class ReportController extends Controller
{
    /**
     * Menampilkan halaman form filter laporan
     */
    public function showFilterForm()
    {
        // Ambil data master untuk filter awal
        $programs = TrProgram::where('status', 'active')->orderBy('nama')->get(); // [sumber 143]
        $jenisKegiatans = MJenisKegiatan::where('aktif', 1)->orderBy('nama')->get(); // [sumber 32]

        return view('reports.kegiatan_filter', compact('programs', 'jenisKegiatans'));
    }

    /**
     * Menghasilkan laporan berdasarkan filter yang diterima
     */
    public function generateReport(Request $request)
    {
        // 1. Mulai query dasar dari trkegiatan
        $query = TrKegiatan::query();

        // 2. Eager Loading (Ambil data relasi untuk "summary & detail")
        // Ini adalah kunci agar looping di view tidak lambat (N+1 problem)
        $query->with(
            'jenisKegiatan', // [sumber 80]
            'lokasi.desa', // [sumber 82]
            'mitra.mitraDetail', // [sumber 84]
            'activityPlan.output.outcome.program' // Ini adalah relasi berantai!
        );

        // 3. Terapkan Filter Opsional (Conditional Query)
        // Ini adalah bagian "pintar" yang Anda minta.
        // Kita menggunakan `when()` untuk menambahkan 'where' HANYA JIKA filter ada isinya.

        // Filter A: Berdasarkan Program (trprogram->id)
        // Ini adalah query relasi yang kompleks
        $query->when($request->input('filter_program_id'), function ($q, $programId) {
            // "Cari semua trkegiatan...
            // ...yang 'activityPlan'-nya...
            // ...yang 'output'-nya...
            // ...yang 'outcome'-nya...
            // ...yang 'program'-nya memiliki ID = $programId"
            return $q->whereHas('activityPlan.output.outcome.program', function ($subQuery) use ($programId) {
                $subQuery->where('id', $programId);
            });
        });

        // Filter B: Berdasarkan Laporan Kegiatan (trkegiatan->id)
        $query->when($request->input('filter_kegiatan_id'), function ($q, $kegiatanId) {
            return $q->where('id', $kegiatanId); // [sumber 78]
        });

        // Filter C: Berdasarkan Jenis Kegiatan (mjeniskegiatan->id)
        $query->when($request->input('filter_jenis_kegiatan_id'), function ($q, $jenisId) {
            return $q->where('jeniskegiatan_id', $jenisId); // [sumber 80]
        });

        // Filter D: Berdasarkan Activity Kode (trprogramoutcomeoutputactivity->id)
        $query->when($request->input('filter_activity_id'), function ($q, $activityId) {
            return $q->where('programoutcomeoutputactivity_id', $activityId); // [sumber 80]
        });

        // 4. Eksekusi Query
        $kegiatanList = $query->orderBy('tanggalmulai', 'desc')->get();

        // 5. Kirim data ke view laporan
        return view('reports.kegiatan_result', [
            'kegiatanList' => $kegiatanList,
            'filters' => $request->all() // Kirim filter untuk ditampilkan di header laporan
        ]);
    }

    // --- FUNGSI UNTUK AJAX (SELECT2) ---

    /**
     * API untuk Select2: Mencari Activity (Kode) berdasarkan Program ID
     */
    public function getActivitiesForProgram(Request $request)
    {
        $programId = $request->query('program_id');
        $search = $request->query('q');

        $activities = TrProgramOutcomeOutputActivity::query() // [sumber 160]
            ->where('nama', 'LIKE', "%{$search}%")
            ->whereHas('output.outcome.program', function ($q) use ($programId) {
                $q->where('id', $programId); // [sumber 143]
            })
            ->select('id', 'nama as text', 'kode') // Format untuk Select2
            ->get();
            
        // Kita bisa tambahkan 'kode' di text
        $activities->transform(function($item) {
            $item->text = $item->kode . ' - ' . $item->text;
            return $item;
        });

        return response()->json(['results' => $activities]);
    }

    /**
     * API untuk Select2: Mencari Laporan Kegiatan (trkegiatan) berdasarkan Program ID
     */
    public function getKegiatanForProgram(Request $request)
    {
        $programId = $request->query('program_id');
        $search = $request->query('q');
        
        $kegiatan = TrKegiatan::query() // [sumber 78]
            ->where('deskripsilatarbelakang', 'LIKE', "%{$search}%") // Asumsi kita cari di deskripsi
            ->whereHas('activityPlan.output.outcome.program', function ($q) use ($programId) {
                $q->where('id', $programId); // [sumber 143]
            })
            ->select('id', 'deskripsilatarbelakang as text') // [sumber 78]
            ->limit(50)
            ->get();
            
        // Kita bisa perpendek teksnya
        $kegiatan->transform(function($item) {
            $item->text = 'ID: ' . $item->id . ' - ' . substr($item->text, 0, 70) . '...';
            return $item;
        });

        return response()->json(['results' => $kegiatan]);
    }
}
```

-----

### 🗺️ 3. Routes (Definisi Rute)

Sekarang kita definisikan rute untuk memanggil fungsi-fungsi di *controller* tadi.

**File: `routes/web.php`**

```php
use App\Http\Controllers\ReportController;

// Rute untuk menampilkan form filter
Route::get('/reports/kegiatan-filter', [ReportController::class, 'showFilterForm'])
     ->name('reports.kegiatan.filter');

// Rute untuk memproses form dan menampilkan hasil laporan
// Kita pakai POST agar filternya bisa kompleks
Route::post('/reports/kegiatan-generate', [ReportController::class, 'generateReport'])
     ->name('reports.kegiatan.generate');

// --- Rute untuk AJAX Select2 ---
Route::prefix('api/select2')->group(function () {
    Route::get('/activities-by-program', [ReportController::class, 'getActivitiesForProgram'])
         ->name('api.select2.activities');
         
    Route::get('/kegiatan-by-program', [ReportController::class, 'getKegiatanForProgram'])
         ->name('api.select2.kegiatan');
});
```

-----

### 🖥️ 4. View Filter (Form HTML)

Ini adalah halaman di mana pengguna memilih filter.

**File: `resources/views/reports/kegiatan_filter.blade.php`**

```html
{{-- Asumsi Anda sudah punya layout utama (app.blade.php) --}}
@extends('layouts.app')

@section('content')
<div class="container">
    <h2>Laporan Kegiatan</h2>
    <p>Silakan pilih filter di bawah ini untuk membuat laporan.</p>

    {{-- Kita gunakan POST untuk mengirim ke controller --}}
    <form action="{{ route('reports.kegiatan.generate') }}" method="POST" target="_blank">
        @csrf

        <div class="card">
            <div class="card-body">
                <div class="row">

                    {{-- Filter 1: Program (trprogram) --}}
                    <div class="col-md-6 mb-3">
                        <label for="filter_program_id" class="form-label">Program</label>
                        <select name="filter_program_id" id="filter_program_id" class="form-control select2-basic">
                            <option value="">-- Semua Program --</option>
                            @foreach($programs as $program)
                                <option value="{{ $program->id }}">{{ $program->nama }}</option>
                            @endforeach
                        </select>
                    </div>

                    {{-- Filter 2: Jenis Kegiatan (mjeniskegiatan) --}}
                    <div class="col-md-6 mb-3">
                        <label for="filter_jenis_kegiatan_id" class="form-label">Jenis Kegiatan</label>
                        <select name="filter_jenis_kegiatan_id" id="filter_jenis_kegiatan_id" class="form-control select2-basic">
                            <option value="">-- Semua Jenis --</option>
                            @foreach($jenisKegiatans as $jenis)
                                <option value="{{ $jenis->id }}">{{ $jenis->nama }}</option>
                            @endforeach
                        </select>
                    </div>

                    {{-- Filter 3: Activity Kode (trprogramoutcomeoutputactivity) --}}
                    {{-- Ini akan diisi oleh AJAX --}}
                    <div class="col-md-6 mb-3">
                        <label for="filter_activity_id" class="form-label">Activity Kode (Tergantung Program)</label>
                        <select name="filter_activity_id" id="filter_activity_id" class="form-control select2-ajax-activity" disabled>
                            <option value="">-- Pilih Program Dulu --</option>
                        </select>
                    </div>

                    {{-- Filter 4: Laporan Kegiatan (trkegiatan) --}}
                    {{-- Ini akan diisi oleh AJAX --}}
                    <div class="col-md-6 mb-3">
                        <label for="filter_kegiatan_id" class="form-label">Laporan Kegiatan Spesifik (Tergantung Program)</label>
                        <select name="filter_kegiatan_id" id="filter_kegiatan_id" class="form-control select2-ajax-kegiatan" disabled>
                            <option value="">-- Pilih Program Dulu --</option>
                        </select>
                    </div>

                </div>
            </div>

            <div class="card-footer text-end">
                <button type="submit" class="btn btn-primary">
                    <i class="fas fa-search"></i> Buat Laporan
                </button>
            </div>
        </div>
    </form>
</div>
@endsection

@push('scripts')
{{-- Ini akan kita isi di langkah 5 --}}
@endpush
```

-----

### ⚡ 5. JavaScript (AJAX & Select2)

Ini adalah "lem" yang membuat filter Anda dinamis. (Membutuhkan jQuery & Select2).

**File: `resources/views/reports/kegiatan_filter.blade.php` (di dalam `@push('scripts')`)**

```javascript
<script>
    // Pastikan DOM sudah siap
    $(document).ready(function() {

        // Inisialisasi Select2 standar
        $('.select2-basic').select2({
            theme: 'bootstrap-5' // Sesuaikan dengan tema Anda
        });

        // URL untuk AJAX
        const activityUrl = "{{ route('api.select2.activities') }}";
        const kegiatanUrl = "{{ route('api.select2.kegiatan') }}";

        // Inisialisasi Select2 untuk Activity Kode
        const $activitySelect = $('#filter_activity_id').select2({
            theme: 'bootstrap-5',
            placeholder: 'Ketik untuk mencari Kode Activity...',
            allowClear: true,
            ajax: {
                url: activityUrl,
                dataType: 'json',
                delay: 250,
                data: function(params) {
                    return {
                        q: params.term, // Teks pencarian
                        program_id: $('#filter_program_id').val() // AMBIL VALUE DARI FILTER PROGRAM
                    };
                },
                processResults: function(data) {
                    return {
                        results: data.results
                    };
                },
                cache: true
            }
        });

        // Inisialisasi Select2 untuk Laporan Kegiatan
        const $kegiatanSelect = $('#filter_kegiatan_id').select2({
            theme: 'bootstrap-5',
            placeholder: 'Ketik untuk mencari Laporan Kegiatan...',
            allowClear: true,
            ajax: {
                url: kegiatanUrl,
                dataType: 'json',
                delay: 250,
                data: function(params) {
                    return {
                        q: params.term, // Teks pencarian
                        program_id: $('#filter_program_id').val() // AMBIL VALUE DARI FILTER PROGRAM
                    };
                },
                processResults: function(data) {
                    return {
                        results: data.results
                    };
                },
                cache: true
            }
        });


        // === INI LOGIKA DEPENDENSI-NYA ===
        $('#filter_program_id').on('change', function() {
            const programId = $(this).val();

            // Kosongkan dan aktifkan/nonaktifkan dropdown anak
            if (programId) {
                // Jika Program dipilih
                $activitySelect.val(null).trigger('change').prop('disabled', false);
                $kegiatanSelect.val(null).trigger('change').prop('disabled', false);
            } else {
                // Jika Program dikosongkan
                $activitySelect.val(null).trigger('change').prop('disabled', true);
                $kegiatanSelect.val(null).trigger('change').prop('disabled', true);
            }
        });

    });
</script>
```

-----

### 📄 6. View Laporan (Hasil Output)

Ini adalah halaman akhir yang menampilkan data sesuai permintaan Anda: **di-looping dengan summary dan detail**.

**File: `resources/views/reports/kegiatan_result.blade.php`**

```html
{{-- Ini adalah halaman hasil, bisa dibuat layout cetak yang simpel --}}
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <title>Laporan Kegiatan</title>
    {{-- Load CSS (Bootstrap dll) untuk styling --}}
    <style>
        body { font-family: sans-serif; }
        .report-header { padding: 20px; background: #f4f4f4; margin-bottom: 20px; }
        .kegiatan-item {
            border: 1px solid #ccc;
            padding: 15px;
            margin-bottom: 20px;
            page-break-inside: avoid; /* Agar tidak terpotong saat print */
        }
        .summary-table { width: 100%; margin-bottom: 10px; }
        .summary-table td { padding: 5px; border-bottom: 1px dotted #eee; }
        .summary-table td:first-child { font-weight: bold; width: 180px; }
    </style>
</head>
<body>

    <div class="report-header">
        <h1>Laporan Kegiatan</h1>
        <p>Laporan ini dibuat berdasarkan filter yang dipilih.</p>
        {{-- Kita bisa tampilkan filter yang aktif --}}
    </div>

    @if($kegiatanList->isEmpty())
        <div class="alert alert-warning" role="alert">
            <strong>Tidak ada data ditemukan.</strong> Silakan coba ubah filter Anda.
        </div>
    @else
        <p>Ditemukan <strong>{{ $kegiatanList->count() }}</strong> data kegiatan.</p>

        <hr>

        {{-- INI ADALAH LOOPING YANG ANDA MAKSUD --}}
        @foreach($kegiatanList as $kegiatan)
            <div class="kegiatan-item">
                <h3>Kegiatan: (ID: {{ $kegiatan->id }})</h3>
                
                <h4>Ringkasan (Summary)</h4>
                <table class="summary-table">
                    <tr>
                        <td>Program</td>
                        {{-- Hati-hati jika relasi bisa null --}}
                        <td>{{ $kegiatan->activityPlan?->output?->outcome?->program?->nama ?? 'N/A' }}</td>
                    </tr>
                    <tr>
                        <td>Activity (Kode)</td>
                        <td>{{ $kegiatan->activityPlan?->kode ?? 'N/A' }} - {{ $kegiatan->activityPlan?->nama ?? 'N/A' }}</td>
                    </tr>
                    <tr>
                        <td>Jenis Kegiatan</td>
                        <td>{{ $kegiatan->jenisKegiatan?->nama ?? 'N/A' }}</td>
                    </tr>
                    <tr>
                        <td>Tanggal</td>
                        <td>{{ \Carbon\Carbon::parse($kegiatan->tanggalmulai)->format('d M Y') }} - {{ \Carbon\Carbon::parse($kegiatan->tanggalselesai)->format('d M Y') }}</td>
                    </tr>
                    <tr>
                        <td>Total Penerima Manfaat</td>
                        <td>{{ $kegiatan->penerimamanfaattotal ?? 0 }} orang</td>
                    </tr>
                </table>

                <hr>

                <h4>Detail Laporan</h4>
                <strong>Latar Belakang:</strong>
                <div>{!! $kegiatan->deskripsilatarbelakang !!}</div>

                <strong>Tujuan:</strong>
                <div>{!! $kegiatan->deskripsitujuan !!}</div>

                <strong>Keluaran (Output):</strong>
                <div>{!! $kegiatan->deskripsikeluaran !!}</div>

                {{-- Tampilkan detail lain seperti lokasi, mitra, dll --}}

            </div>
        @endforeach
        {{-- AKHIR DARI LOOP --}}

    @endif

</body>
</html>
```

-----

***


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