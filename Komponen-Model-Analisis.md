Looking at your database structure, I can identify several tables related to "komponen model" functionality. The main tables are:

## Key Related Tables:
1. **`trmeals_komponen_model`** - Core component model data
2. **`trmeals_komponen_model_lokasi`** - Location details for each component
3. **`trmeals_komponen_model_targetreinstra`** - Target strategic links
4. **`mkomponenmodel`** - Master component model types
5. **`trprogram`** - Program information (for filtering)
6. **`msatuan`** - Units of measurement

Based on these tables and your filter requirements (program_id, komponenmodel_id, tahun), here are the dashboard and detailed page possibilities:Based on your database schema, I've created a comprehensive dashboard and detailed page structure for the **Komponen Model** system. Here are the key insights and recommendations:

## SQL Queries You'll Need

Here are the main queries to power this dashboard with your 3 filter parameters:

### 1. Main Dashboard Statistics
```sql
-- Total komponen with filters
SELECT COUNT(*) as total_komponen 
FROM trmeals_komponen_model tkm
JOIN trprogram tp ON tkm.program_id = tp.id
WHERE 
  (tp.id = ? OR ? IS NULL) AND 
  (tkm.komponenmodel_id = ? OR ? IS NULL) AND 
  (YEAR(tp.tanggalmulai) = ? OR ? IS NULL);

-- Total locations
SELECT COUNT(*) as total_lokasi 
FROM trmeals_komponen_model_lokasi tkmL
JOIN trmeals_komponen_model tkm ON tkmL.mealskomponenmodel_id = tkm.id
JOIN trprogram tp ON tkm.program_id = tp.id
WHERE [same filters];

-- Total units
SELECT SUM(tkm.totaljumlah) as total_units
FROM trmeals_komponen_model tkm
JOIN trprogram tp ON tkm.program_id = tp.id  
WHERE [same filters];
```

### 2. Detailed Table Query
```sql
SELECT 
    tp.nama as program_name,
    mk.nama as komponen_name,
    tkm.totaljumlah,
    COUNT(DISTINCT tkmL.id) as jumlah_lokasi,
    GROUP_CONCAT(DISTINCT p.nama) as provinsi_list,
    tp.status,
    GROUP_CONCAT(DISTINCT mtr.nama) as target_reinstra
FROM trmeals_komponen_model tkm
JOIN trprogram tp ON tkm.program_id = tp.id
JOIN mkomponenmodel mk ON tkm.komponenmodel_id = mk.id
LEFT JOIN trmeals_komponen_model_lokasi tkmL ON tkm.id = tkmL.mealskomponenmodel_id
LEFT JOIN provinsi p ON tkmL.provinsi_id = p.id
LEFT JOIN trmeals_komponen_model_targetreinstra tkmtr ON tkm.id = tkmtr.mealskomponenmodel_id
LEFT JOIN mtargetreinstra mtr ON tkmtr.targetreinstra_id = mtr.id
WHERE [filters]
GROUP BY tkm.id;
```

### 3. Location Details Query
```sql
SELECT 
    k.nama as desa_name,
    kec.nama as kecamatan_name,
    kab.nama as kabupaten_name,
    p.nama as provinsi_name,
    tkmL.jumlah,
    ms.nama as satuan_name,
    tkmL.lat,
    tkmL.long
FROM trmeals_komponen_model_lokasi tkmL
JOIN kelurahan k ON tkmL.desa_id = k.id
JOIN kecamatan kec ON tkmL.kecamatan_id = kec.id
JOIN kabupaten kab ON tkmL.kabupaten_id = kab.id
JOIN provinsi p ON tkmL.provinsi_id = p.id
LEFT JOIN msatuan ms ON tkmL.satuan_id = ms.id
WHERE tkmL.mealskomponenmodel_id = ?;
```

## Dashboard Features

**Main Dashboard Sections:**
1. **Filter Panel** - Dynamic filtering by program_id, komponenmodel_id, tahun
2. **Statistics Cards** - Key metrics (total components, locations, units, active programs)
3. **Charts** - Distribution, trends, geographic spread, target achievements
4. **Detailed Table** - Comprehensive listing with drill-down capabilities

**Detail Modal Features:**
1. **Component Details** - Complete information about selected component
2. **Location Breakdown** - All implementation locations with coordinates
3. **Target Mapping** - Strategic targets linked to the component

## Additional Dashboard Ideas

You could also create specialized dashboards for:

1. **Geographic Dashboard** - Map-based visualization of component locations
2. **Performance Dashboard** - Target vs achievement tracking
3. **Timeline Dashboard** - Implementation progress over time
4. **Budget Dashboard** - Cost analysis per component/location

Would you like me to elaborate on any specific aspect or create additional dashboard variations?