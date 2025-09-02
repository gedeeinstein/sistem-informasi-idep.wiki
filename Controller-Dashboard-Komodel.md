```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\Support\Facades\DB;
use App\Models\Trprogram;
use App\Models\Mkomponenmodel;

class DashboardKomodelController extends Controller
{
    /**
     * Provides the initial data for dashboard filters and the initial unfiltered view.
     */
    public function getInitialData()
    {
        try {
            // Fetch all data required for the dashboard view
            $dashboard_data = $this->fetchData();

            // Fetch data for filters
            $programs = Trprogram::select('id', 'nama')->where('status', 'Active')->orderBy('nama')->get();
            $komponen_models = Mkomponenmodel::select('id', 'nama')->orderBy('nama')->get();
            // Extract unique years from the 'tanggalmulai' field of all programs
            $years = Trprogram::select(DB::raw('YEAR(tanggalmulai) as year'))
                ->distinct()
                ->orderBy('year', 'desc')
                ->pluck('year');

            return response()->json([
                'filters' => [
                    'programs' => $programs,
                    'komponen_models' => $komponen_models,
                    'years' => $years,
                ],
                'dashboard_data' => $dashboard_data
            ]);
        } catch (\Exception $e) {
            // Log the error and return an error response
            \Log::error('Dashboard Initialization Error: ' . $e->getMessage());
            return response()->json(['error' => 'Could not initialize dashboard data.'], 500);
        }
    }

    /**
     * Provides filtered dashboard data based on request parameters.
     */
    public function getDashboardData(Request $request)
    {
        try {
            // Fetch data using the reusable fetchData method with request filters
            $dashboard_data = $this->fetchData($request);

            return response()->json([
                'dashboard_data' => $dashboard_data
            ]);
        } catch (\Exception $e) {
            // Log the error and return an error response
            \Log::error('Dashboard Data Fetch Error: ' . $e->getMessage());
            return response()->json(['error' => 'Could not retrieve dashboard data.'], 500);
        }
    }

    /**
     * A reusable private method to fetch and structure dashboard data.
     * It can accept an optional request object for filtering.
     *
     * @param Request|null $request
     * @return \Illuminate\Support\Collection
     */
    private function fetchData(Request $request = null)
    {
        // Start building the query
        $query = DB::table('trmeals_komponen_model as tkm')
            ->join('trprogram as tp', 'tkm.program_id', '=', 'tp.id')
            ->join('mkomponenmodel as mkm', 'tkm.komponenmodel_id', '=', 'mkm.id')
            ->join('trmeals_komponen_model_lokasi as tkml', 'tkm.id', '=', 'tkml.mealskomponenmodel_id')
            ->leftJoin('msatuan as ms', 'tkml.satuan_id', '=', 'ms.id')
            ->leftJoin('provinsi as p', 'tkml.provinsi_id', '=', 'p.id')
            ->leftJoin('kabupaten as kab', 'tkml.kabupaten_id', '=', 'kab.id')
            ->leftJoin('kecamatan as kec', 'tkml.kecamatan_id', '=', 'kec.id')
            ->leftJoin('kelurahan as kel', 'tkml.desa_id', '=', 'kel.id')
            ->select(
                'tkm.id as komponen_id',
                'mkm.nama as komponen_tipe',
                'tkm.totaljumlah as total_unit',
                'ms.nama as satuan_unit', // Assuming the main unit is tied to the location's unit
                'tp.id as program_id',
                'tp.nama as nama_program',
                'tp.status as status_program',
                DB::raw('YEAR(tp.tanggalmulai) as tahun_program'),
                'p.nama as provinsi',
                'kab.nama as kabupaten',
                'kec.nama as kecamatan',
                'kel.nama as desa',
                'tkml.jumlah as jumlah_per_lokasi',
                'ms.nama as satuan_per_lokasi',
                'tkml.lat',
                'tkml.long'
            )
            ->whereNull('tkm.deleted_at')
            ->whereNull('tkml.deleted_at');

        // Apply filters if a request object is provided
        if ($request) {
            if ($request->filled('program_id')) {
                $query->where('tkm.program_id', $request->program_id);
            }
            if ($request->filled('komponenmodel_id')) {
                $query->where('tkm.komponenmodel_id', $request->komponenmodel_id);
            }
            if ($request->filled('tahun')) {
                $query->whereYear('tp.tanggalmulai', $request->tahun);
            }
        }
        
        // Execute the main query
        $results = $query->get();

        // Get all related strategic targets (reinstra) in a separate efficient query
        $komponenIds = $results->pluck('komponen_id')->unique();
        $targets = DB::table('trmeals_komponen_model_targetreinstra as tkmtr')
            ->join('mtargetreinstra as mtr', 'tkmtr.targetreinstra_id', '=', 'mtr.id')
            ->whereIn('tkmtr.mealskomponenmodel_id', $komponenIds)
            ->whereNull('tkmtr.deleted_at')
            ->select('tkmtr.mealskomponenmodel_id as komponen_id', 'mtr.nama as target_reinstra')
            ->get()
            ->groupBy('komponen_id');

        // Map the targets back to the main results
        return $results->map(function ($item) use ($targets) {
            $itemTargets = $targets->get($item->komponen_id);
            $item->target_reinstra = $itemTargets ? $itemTargets->pluck('target_reinstra')->implode(';') : null;
            return $item;
        });
    }
}

```


***

This controller can be named, ```DashboardKomodelController.php```, contains the logic to fetch both the initial data for the filters and the detailed, filtered data for the dashboard visualizations.
Here is the Laravel controller file.

## How This Controller Works

1. Routes: You will need to add two routes in your routes/api.php file to make this controller accessible:
```php
PHP
use App\Http\Controllers\DashboardKomodelController;
```
and web.php for route
```php
Route::get('/dashboard-init', [DashboardKomodelController::class, 'getInitialData']);
Route::get('/dashboard-data', [DashboardKomodelController::class, 'getDashboardData']);
```


1. **getInitialData():**

* This function is called when the dashboard first loads.
* It fetches all unique programs, component types (mkomponenmodel), and years from your database to populate the dropdown filters.
* It also calls the fetchData() method without any filters to get the complete dataset for the initial view.
* It returns a single JSON object containing both the filters and the initial dashboard_data.

2. **getDashboardData(Request $request)**:
* This function is called when the user clicks the "Terapkan Filter" button.
* It receives the selected filter values (program_id, komponenmodel_id, tahun) from the request.
* It passes these filters to the fetchData() method to get a refined dataset.
* It returns a JSON object containing only the filtered dashboard_data.

3. **fetchData(Request $request = null)** :
* This is the core, reusable method for querying the database.
* It uses Laravel's Query Builder to construct a complex query, joining all the necessary tables (trprogram, mkomponenmodel, trmeals_komponen_model_lokasi, etc.) to gather all required fields in a flat structure, just as the frontend JavaScript expects.
* It efficiently fetches the strategic targets (target_reinstra) in a separate query and maps them back to the main data, avoiding performance issues.
* If filter parameters are provided in the $request, it dynamically adds WHERE clauses to the query.
* This controller is designed to be efficient and provides the exact data structure needed by your AdminLTE dashboard, allowing it to become fully dynamic.
