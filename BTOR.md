Perfect! I'll create a comprehensive plan for your BTOR (Business Trip Operations Report) system. This will be a well-organized structure for managing and exporting activity reports with different views based on activity types.[1][2][3]

## 📋 Complete BTOR System Architecture Plan

### 1. 📁 Directory Structure

```
app/
├── Models/
│   ├── Export/
│   │   ├── BTOR.php                           # Main BTOR Export Model
│   │   ├── BTORAssessment.php                 # Assessment specific export
│   │   ├── BTORSosialisasi.php                # Sosialisasi specific export
│   │   ├── BTORPelatihan.php                  # Pelatihan specific export
│   │   ├── BTORPembelanjaan.php               # Pembelanjaan specific export
│   │   ├── BTORPengembangan.php               # Pengembangan specific export
│   │   ├── BTORKampanye.php                   # Kampanye specific export
│   │   ├── BTORPemetaan.php                   # Pemetaan specific export
│   │   ├── BTORMonitoring.php                 # Monitoring specific export
│   │   ├── BTORKunjungan.php                  # Kunjungan specific export
│   │   ├── BTORKonsultasi.php                 # Konsultasi specific export
│   │   └── BTORLainnya.php                    # Lainnya specific export
│   └── Kegiatan.php                           # Existing model

app/Http/Controllers/
├── BTORController.php                          # Main BTOR Controller

resources/views/
├── tr/
│   └── btor/
│       ├── index.blade.php                    # Main listing page
│       ├── show.blade.php                     # Detail view (all types)
│       ├── print.blade.php                    # Print-ready format
│       ├── export.blade.php                   # Export configuration page
│       ├── layouts/
│       │   ├── master.blade.php               # BTOR layout template
│       │   └── print-layout.blade.php         # Print-specific layout
│       ├── partials/
│       │   ├── header.blade.php               # Report header
│       │   ├── footer.blade.php               # Report footer
│       │   ├── beneficiaries.blade.php        # Beneficiaries table
│       │   └── location.blade.php             # Location information
│       └── jeniskegiatan/
│           ├── assessment.blade.php           # jeniskegiatan_id = 1
│           ├── sosialisasi.blade.php          # jeniskegiatan_id = 2
│           ├── pelatihan.blade.php            # jeniskegiatan_id = 3
│           ├── pembelanjaan.blade.php         # jeniskegiatan_id = 4
│           ├── pengembangan.blade.php         # jeniskegiatan_id = 5
│           ├── kampanye.blade.php             # jeniskegiatan_id = 6
│           ├── pemetaan.blade.php             # jeniskegiatan_id = 7
│           ├── monitoring.blade.php           # jeniskegiatan_id = 8
│           ├── kunjungan.blade.php            # jeniskegiatan_id = 9
│           ├── konsultasi.blade.php           # jeniskegiatan_id = 10
│           └── lainnya.blade.php              # jeniskegiatan_id = 11

routes/
└── web.php                                     # BTOR routes
```

***

## 2. 🗂️ Model Structure

### **app/Models/Export/BTOR.php** (Main Export Model)

```php
<?php

namespace App\Models\Export;

use App\Models\Kegiatan;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Support\Collection;

class BTOR extends Model
{
    /**
     * BTOR doesn't have its own table, it uses Kegiatan
     */
    protected $table = 'trkegiatan';

    /**
     * Jenis Kegiatan ID Mapping
     */
    const JENIS_ASSESSMENT = 1;
    const JENIS_SOSIALISASI = 2;
    const JENIS_PELATIHAN = 3;
    const JENIS_PEMBELANJAAN = 4;
    const JENIS_PENGEMBANGAN = 5;
    const JENIS_KAMPANYE = 6;
    const JENIS_PEMETAAN = 7;
    const JENIS_MONITORING = 8;
    const JENIS_KUNJUNGAN = 9;
    const JENIS_KONSULTASI = 10;
    const JENIS_LAINNYA = 11;

    /**
     * Get export class based on jeniskegiatan_id
     */
    public static function getExportClass(int $jenisKegiatanId): string
    {
        $mapping = [
            self::JENIS_ASSESSMENT => BTORAssessment::class,
            self::JENIS_SOSIALISASI => BTORSosialisasi::class,
            self::JENIS_PELATIHAN => BTORPelatihan::class,
            self::JENIS_PEMBELANJAAN => BTORPembelanjaan::class,
            self::JENIS_PENGEMBANGAN => BTORPengembangan::class,
            self::JENIS_KAMPANYE => BTORKampanye::class,
            self::JENIS_PEMETAAN => BTORPemetaan::class,
            self::JENIS_MONITORING => BTORMonitoring::class,
            self::JENIS_KUNJUNGAN => BTORKunjungan::class,
            self::JENIS_KONSULTASI => BTORKonsultasi::class,
            self::JENIS_LAINNYA => BTORLainnya::class,
        ];

        return $mapping[$jenisKegiatanId] ?? self::class;
    }

    /**
     * Get blade view path based on jeniskegiatan_id
     */
    public static function getViewPath(int $jenisKegiatanId): string
    {
        $mapping = [
            self::JENIS_ASSESSMENT => 'tr.btor.jeniskegiatan.assessment',
            self::JENIS_SOSIALISASI => 'tr.btor.jeniskegiatan.sosialisasi',
            self::JENIS_PELATIHAN => 'tr.btor.jeniskegiatan.pelatihan',
            self::JENIS_PEMBELANJAAN => 'tr.btor.jeniskegiatan.pembelanjaan',
            self::JENIS_PENGEMBANGAN => 'tr.btor.jeniskegiatan.pengembangan',
            self::JENIS_KAMPANYE => 'tr.btor.jeniskegiatan.kampanye',
            self::JENIS_PEMETAAN => 'tr.btor.jeniskegiatan.pemetaan',
            self::JENIS_MONITORING => 'tr.btor.jeniskegiatan.monitoring',
            self::JENIS_KUNJUNGAN => 'tr.btor.jeniskegiatan.kunjungan',
            self::JENIS_KONSULTASI => 'tr.btor.jeniskegiatan.konsultasi',
            self::JENIS_LAINNYA => 'tr.btor.jeniskegiatan.lainnya',
        ];

        return $mapping[$jenisKegiatanId] ?? 'tr.btor.jeniskegiatan.default';
    }

    /**
     * Get BTOR data for specific kegiatan
     */
    public static function getData(int $kegiatanId)
    {
        return Kegiatan::with([
            'programOutcomeOutputActivity.program_outcome_output.program_outcome.program.goals',
            'jenisKegiatan',
            'lokasi.desa.kecamatan.kabupaten.provinsi',
            'datapenulis',
            'monitoring',
            'assessment',
            'kampanye',
            'konsultasi',
            'kunjungan',
            'lainnya',
            'pelatihan',
            'pembelanjaan',
            'pemetaan',
            'pengembangan',
            'sosialisasi',
            'mitra',
            'sektor',
            'user'
        ])->findOrFail($kegiatanId);
    }

    /**
     * Get filtered BTOR list
     */
    public static function getFilteredList(array $filters = []): Collection
    {
        $query = Kegiatan::with([
            'jenisKegiatan',
            'programOutcomeOutputActivity.program_outcome_output.program_outcome.program',
            'user'
        ]);

        // Filter by jenis kegiatan
        if (!empty($filters['jeniskegiatan_id'])) {
            $query->where('jeniskegiatan_id', $filters['jeniskegiatan_id']);
        }

        // Filter by date range
        if (!empty($filters['start_date'])) {
            $query->where('tanggalmulai', '>=', $filters['start_date']);
        }
        if (!empty($filters['end_date'])) {
            $query->where('tanggalselesai', '<=', $filters['end_date']);
        }

        // Filter by status
        if (!empty($filters['status'])) {
            $query->where('status', $filters['status']);
        }

        // Filter by program
        if (!empty($filters['program_id'])) {
            $query->whereHas('programOutcomeOutputActivity.program_outcome_output.program_outcome.program', function($q) use ($filters) {
                $q->where('id', $filters['program_id']);
            });
        }

        return $query->orderBy('tanggalmulai', 'desc')->get();
    }

    /**
     * Prepare data for export (PDF, Excel, etc.)
     */
    public function prepareExportData(Kegiatan $kegiatan): array
    {
        return [
            'basic_info' => $this->getBasicInfo($kegiatan),
            'program_info' => $this->getProgramInfo($kegiatan),
            'location_info' => $this->getLocationInfo($kegiatan),
            'beneficiaries' => $this->getBeneficiariesInfo($kegiatan),
            'specific_data' => $this->getSpecificData($kegiatan),
            'media' => $this->getMediaInfo($kegiatan),
        ];
    }

    /**
     * Get basic information
     */
    protected function getBasicInfo(Kegiatan $kegiatan): array
    {
        return [
            'id' => $kegiatan->id,
            'kode' => $kegiatan->programOutcomeOutputActivity?->kode,
            'nama' => $kegiatan->programOutcomeOutputActivity?->nama,
            'jenis_kegiatan' => $kegiatan->jenisKegiatan?->nama,
            'tanggal_mulai' => $kegiatan->tanggalmulai,
            'tanggal_selesai' => $kegiatan->tanggalselesai,
            'durasi' => $kegiatan->getDurationInDays(),
            'status' => $kegiatan->status,
            'fase_pelaporan' => $kegiatan->fasepelaporan,
        ];
    }

    /**
     * Get program information
     */
    protected function getProgramInfo(Kegiatan $kegiatan): array
    {
        $program = $kegiatan->programOutcomeOutputActivity?->program_outcome_output?->program_outcome?->program;
        
        return [
            'program_kode' => $program?->kode,
            'program_nama' => $program?->nama,
            'outcome_target' => $kegiatan->programOutcomeOutputActivity?->program_outcome_output?->program_outcome?->target,
            'output_target' => $kegiatan->programOutcomeOutputActivity?->program_outcome_output?->target,
            'activity_target' => $kegiatan->programOutcomeOutputActivity?->target,
            'goals' => $program?->goals?->pluck('nama')->toArray() ?? [],
        ];
    }

    /**
     * Get location information
     */
    protected function getLocationInfo(Kegiatan $kegiatan): array
    {
        return $kegiatan->lokasi->map(function($lokasi) {
            return [
                'lokasi' => $lokasi->lokasi,
                'desa' => $lokasi->desa?->nama,
                'kecamatan' => $lokasi->desa?->kecamatan?->nama,
                'kabupaten' => $lokasi->desa?->kecamatan?->kabupaten?->nama,
                'provinsi' => $lokasi->desa?->kecamatan?->kabupaten?->provinsi?->nama,
                'latitude' => $lokasi->lat,
                'longitude' => $lokasi->long,
            ];
        })->toArray();
    }

    /**
     * Get beneficiaries information
     */
    protected function getBeneficiariesInfo(Kegiatan $kegiatan): array
    {
        return [
            'dewasa' => [
                'perempuan' => $kegiatan->penerimamanfaatdewasaperempuan ?? 0,
                'lakilaki' => $kegiatan->penerimamanfaatdewasalakilaki ?? 0,
                'total' => $kegiatan->penerimamanfaatdewasatotal ?? 0,
            ],
            'lansia' => [
                'perempuan' => $kegiatan->penerimamanfaatlansiaperempuan ?? 0,
                'lakilaki' => $kegiatan->penerimamanfaatlansialakilaki ?? 0,
                'total' => $kegiatan->penerimamanfaatlansiatotal ?? 0,
            ],
            'remaja' => [
                'perempuan' => $kegiatan->penerimamanfaatremajaperempuan ?? 0,
                'lakilaki' => $kegiatan->penerimamanfaatremajalakilaki ?? 0,
                'total' => $kegiatan->penerimamanfaatremajatotal ?? 0,
            ],
            'anak' => [
                'perempuan' => $kegiatan->penerimamanfaatanakperempuan ?? 0,
                'lakilaki' => $kegiatan->penerimamanfaatanaklakilaki ?? 0,
                'total' => $kegiatan->penerimamanfaatanaktotal ?? 0,
            ],
            'disabilitas' => [
                'perempuan' => $kegiatan->penerimamanfaatdisabilitasperempuan ?? 0,
                'lakilaki' => $kegiatan->penerimamanfaatdisabilitaslakilaki ?? 0,
                'total' => $kegiatan->penerimamanfaatdisabilitastotal ?? 0,
            ],
            'marjinal' => [
                'perempuan' => $kegiatan->penerimamanfaatmarjinalperempuan ?? 0,
                'lakilaki' => $kegiatan->penerimamanfaatmarjinallakilaki ?? 0,
                'total' => $kegiatan->penerimamanfaatmarjinaltotal ?? 0,
            ],
            'grand_total' => [
                'perempuan' => $kegiatan->penerimamanfaatperempuantotal ?? 0,
                'lakilaki' => $kegiatan->penerimamanfaatlakilakitotal ?? 0,
                'total' => $kegiatan->penerimamanfaattotal ?? 0,
            ],
        ];
    }

    /**
     * Get specific data based on jeniskegiatan_id
     * Override in child classes
     */
    protected function getSpecificData(Kegiatan $kegiatan): array
    {
        return [];
    }

    /**
     * Get media information
     */
    protected function getMediaInfo(Kegiatan $kegiatan): array
    {
        return [
            'dokumen' => $kegiatan->getDokumenPendukung()?->map(function($doc) {
                return [
                    'name' => $doc->file_name,
                    'url' => $doc->getUrl(),
                    'size' => $doc->size,
                ];
            })->toArray() ?? [],
            'media' => $kegiatan->getMediaPendukung()?->map(function($media) {
                return [
                    'name' => $media->file_name,
                    'url' => $media->getUrl(),
                    'thumb' => $media->getUrl('thumb'),
                ];
            })->toArray() ?? [],
        ];
    }
}
```

### **Example: app/Models/Export/BTORAssessment.php**

```php
<?php

namespace App\Models\Export;

use App\Models\Kegiatan;

class BTORAssessment extends BTOR
{
    /**
     * Get specific data for Assessment type
     */
    protected function getSpecificData(Kegiatan $kegiatan): array
    {
        if (!$kegiatan->assessment) {
            return [];
        }

        return [
            'yang_dipantau' => $kegiatan->assessment->assessmentyangdipantau,
            'data' => $kegiatan->assessment->assessmentdata,
            'yang_terlibat' => $kegiatan->assessment->assessmentyangterlibat,
            'metode' => $kegiatan->assessment->assessmentmetode,
            'hasil' => $kegiatan->assessment->assessmenthasil,
            'kendala' => $kegiatan->assessment->assessmentkendala,
            'isu' => $kegiatan->assessment->assessmentisu,
            'pembelajaran' => $kegiatan->assessment->assessmentpembelajaran,
        ];
    }
}
```

***

## 3. 🎮 Controller Structure

### **app/Http/Controllers/BTORController.php**

```php
<?php

namespace App\Http\Controllers;

use App\Models\Kegiatan;
use App\Models\Export\BTOR;
use Illuminate\Http\Request;
use Barryvdh\DomPDF\Facade\Pdf;
use Maatwebsite\Excel\Facades\Excel;
use App\Exports\BTORExport;

class BTORController extends Controller
{
    /**
     * Display a listing of BTOR reports
     */
    public function index(Request $request)
    {
        $filters = [
            'jeniskegiatan_id' => $request->input('jeniskegiatan_id'),
            'start_date' => $request->input('start_date'),
            'end_date' => $request->input('end_date'),
            'status' => $request->input('status'),
            'program_id' => $request->input('program_id'),
        ];

        $kegiatanList = BTOR::getFilteredList($filters);

        // Get filter options
        $jenisKegiatanList = \App\Models\JenisKegiatan::all();
        $programList = \App\Models\Program::all();

        return view('tr.btor.index', compact('kegiatanList', 'jenisKegiatanList', 'programList', 'filters'));
    }

    /**
     * Display the specified BTOR report
     */
    public function show($id)
    {
        $kegiatan = BTOR::getData($id);
        $viewPath = BTOR::getViewPath($kegiatan->jeniskegiatan_id);

        return view('tr.btor.show', compact('kegiatan', 'viewPath'));
    }

    /**
     * Show print preview
     */
    public function print($id)
    {
        $kegiatan = BTOR::getData($id);
        $viewPath = BTOR::getViewPath($kegiatan->jeniskegiatan_id);

        return view('tr.btor.print', compact('kegiatan', 'viewPath'));
    }

    /**
     * Export to PDF
     */
    public function exportPdf($id)
    {
        $kegiatan = BTOR::getData($id);
        $viewPath = BTOR::getViewPath($kegiatan->jeniskegiatan_id);
        
        $pdf = Pdf::loadView('tr.btor.print', compact('kegiatan', 'viewPath'))
            ->setPaper('a4', 'portrait')
            ->setOption('margin-top', 10)
            ->setOption('margin-bottom', 10)
            ->setOption('margin-left', 15)
            ->setOption('margin-right', 15);

        $filename = 'BTOR_' . $kegiatan->id . '_' . date('Ymd') . '.pdf';
        
        return $pdf->download($filename);
    }

    /**
     * Export to Excel
     */
    public function exportExcel(Request $request)
    {
        $filters = [
            'jeniskegiatan_id' => $request->input('jeniskegiatan_id'),
            'start_date' => $request->input('start_date'),
            'end_date' => $request->input('end_date'),
            'status' => $request->input('status'),
            'program_id' => $request->input('program_id'),
        ];

        $filename = 'BTOR_Report_' . date('Ymd_His') . '.xlsx';
        
        return Excel::download(new BTORExport($filters), $filename);
    }

    /**
     * Export multiple reports to ZIP
     */
    public function exportBulkPdf(Request $request)
    {
        $ids = $request->input('ids', []);
        
        if (empty($ids)) {
            return back()->with('error', 'Pilih minimal 1 laporan untuk diekspor');
        }

        $zip = new \ZipArchive();
        $zipFileName = 'BTOR_Bulk_' . date('Ymd_His') . '.zip';
        $zipPath = storage_path('app/temp/' . $zipFileName);

        // Create temp directory if not exists
        if (!file_exists(storage_path('app/temp'))) {
            mkdir(storage_path('app/temp'), 0755, true);
        }

        if ($zip->open($zipPath, \ZipArchive::CREATE) === TRUE) {
            foreach ($ids as $id) {
                $kegiatan = BTOR::getData($id);
                $viewPath = BTOR::getViewPath($kegiatan->jeniskegiatan_id);
                
                $pdf = Pdf::loadView('tr.btor.print', compact('kegiatan', 'viewPath'))
                    ->setPaper('a4', 'portrait');

                $pdfContent = $pdf->output();
                $pdfFileName = 'BTOR_' . $kegiatan->id . '_' . str_slug($kegiatan->programOutcomeOutputActivity?->nama ?? 'report') . '.pdf';
                
                $zip->addFromString($pdfFileName, $pdfContent);
            }
            $zip->close();
        }

        return response()->download($zipPath)->deleteFileAfterSend(true);
    }

    /**
     * Show export configuration page
     */
    public function exportConfig()
    {
        $jenisKegiatanList = \App\Models\JenisKegiatan::all();
        $programList = \App\Models\Program::all();

        return view('tr.btor.export', compact('jenisKegiatanList', 'programList'));
    }
}
```

***

## 4. 🛣️ Routes Configuration

### **routes/web.php**

```php
<?php

use App\Http\Controllers\BTORController;

// BTOR Routes Group
Route::middleware(['auth'])->prefix('btor')->name('btor.')->group(function () {
    
    // Main routes
    Route::get('/', [BTORController::class, 'index'])->name('index');
    Route::get('/show/{id}', [BTORController::class, 'show'])->name('show');
    Route::get('/print/{id}', [BTORController::class, 'print'])->name('print');
    
    // Export routes
    Route::get('/export', [BTORController::class, 'exportConfig'])->name('export.config');
    Route::get('/export/pdf/{id}', [BTORController::class, 'exportPdf'])->name('export.pdf');
    Route::post('/export/excel', [BTORController::class, 'exportExcel'])->name('export.excel');
    Route::post('/export/bulk-pdf', [BTORController::class, 'exportBulkPdf'])->name('export.bulk');
    
});
```

***

## 5. 📄 Key View Files Structure

### **resources/views/tr/btor/index.blade.php** (Overview)

```blade
@extends('layouts.app')

@section('content')
<div class="container-fluid">
    <div class="card">
        <div class="card-header">
            <h3>BTOR - Business Trip Operations Report</h3>
        </div>
        <div class="card-body">
            {{-- Filters --}}
            <form method="GET" class="mb-4">
                <div class="row">
                    <div class="col-md-3">
                        <select name="jeniskegiatan_id" class="form-control">
                            <option value="">All Activity Types</option>
                            @foreach($jenisKegiatanList as $jenis)
                                <option value="{{ $jenis->id }}" {{ $filters['jeniskegiatan_id'] == $jenis->id ? 'selected' : '' }}>
                                    {{ $jenis->nama }}
                                </option>
                            @endforeach
                        </select>
                    </div>
                    <div class="col-md-2">
                        <input type="date" name="start_date" class="form-control" value="{{ $filters['start_date'] }}" placeholder="Start Date">
                    </div>
                    <div class="col-md-2">
                        <input type="date" name="end_date" class="form-control" value="{{ $filters['end_date'] }}" placeholder="End Date">
                    </div>
                    <div class="col-md-2">
                        <button type="submit" class="btn btn-primary">Filter</button>
                        <a href="{{ route('btor.index') }}" class="btn btn-secondary">Reset</a>
                    </div>
                </div>
            </form>

            {{-- Data Table --}}
            <table class="table table-bordered">
                <thead>
                    <tr>
                        <th><input type="checkbox" id="select-all"></th>
                        <th>ID</th>
                        <th>Activity</th>
                        <th>Type</th>
                        <th>Date</th>
                        <th>Status</th>
                        <th>Actions</th>
                    </tr>
                </thead>
                <tbody>
                    @forelse($kegiatanList as $kegiatan)
                        <tr>
                            <td><input type="checkbox" class="select-item" value="{{ $kegiatan->id }}"></td>
                            <td>{{ $kegiatan->id }}</td>
                            <td>{{ $kegiatan->programOutcomeOutputActivity?->nama }}</td>
                            <td>{{ $kegiatan->jenisKegiatan?->nama }}</td>
                            <td>{{ $kegiatan->tanggalmulai }}</td>
                            <td><span class="badge badge-{{ $kegiatan->status === 'completed' ? 'success' : 'warning' }}">{{ $kegiatan->status }}</span></td>
                            <td>
                                <a href="{{ route('btor.show', $kegiatan->id) }}" class="btn btn-sm btn-info">View</a>
                                <a href="{{ route('btor.print', $kegiatan->id) }}" class="btn btn-sm btn-secondary" target="_blank">Print</a>
                                <a href="{{ route('btor.export.pdf', $kegiatan->id) }}" class="btn btn-sm btn-danger">PDF</a>
                            </td>
                        </tr>
                    @empty
                        <tr>
                            <td colspan="7" class="text-center">No data available</td>
                        </tr>
                    @endforelse
                </tbody>
            </table>
        </div>
    </div>
</div>
@endsection
```

***

## 6. 📊 Summary of Files to Create

### Models (12 files)
1. `app/Models/Export/BTOR.php` ✅
2. `app/Models/Export/BTORAssessment.php`
3. `app/Models/Export/BTORSosialisasi.php`
4. `app/Models/Export/BTORPelatihan.php`
5. `app/Models/Export/BTORPembelanjaan.php`
6. `app/Models/Export/BTORPengembangan.php`
7. `app/Models/Export/BTORKampanye.php`
8. `app/Models/Export/BTORPemetaan.php`
9. `app/Models/Export/BTORMonitoring.php`
10. `app/Models/Export/BTORKunjungan.php`
11. `app/Models/Export/BTORKonsultasi.php`
12. `app/Models/Export/BTORLainnya.php`

### Controllers (1 file)
1. `app/Http/Controllers/BTORController.php` ✅

### Views (19 files)
1. `resources/views/tr/btor/index.blade.php`
2. `resources/views/tr/btor/show.blade.php`
3. `resources/views/tr/btor/print.blade.php`
4. `resources/views/tr/btor/export.blade.php`
5. `resources/views/tr/btor/layouts/master.blade.php`
6. `resources/views/tr/btor/layouts/print-layout.blade.php`
7. `resources/views/tr/btor/partials/header.blade.php`
8. `resources/views/tr/btor/partials/footer.blade.php`
9. `resources/views/tr/btor/partials/beneficiaries.blade.php`
10. `resources/views/tr/btor/partials/location.blade.php`
11-21. 11 jenis kegiatan views in `jeniskegiatan/` folder

### Routes
1. Update `routes/web.php` ✅

***

This architecture provides a **clean, scalable, and maintainable** structure for your BTOR system with proper separation of concerns and easy extensibility for future activity types!

[1](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/104303840/29dd3cab-1b89-4880-bc09-575a2ca619e3/Kegiatan.php)
[2](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/104303840/81e24697-be66-4e74-a552-296540e1645a/show.blade.php)
[3](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/104303840/f285016f-b1f8-42ba-be12-43af9c5c4374/sql-idep-structure.sql.txt)