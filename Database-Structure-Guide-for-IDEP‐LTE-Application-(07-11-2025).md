# 📘 Database Structure Guide for IDEP-LTE Application

## 🎯 Purpose
This guide helps AI assistants understand the complete database structure to generate accurate show pages, detail views, print pages, and reports for the IDEP-LTE application.

---

## 🗂️ Database Architecture Overview

### Three Main Categories:
1. **Master Data (Reference Tables)** - Prefix: `m` or geographic tables
2. **Transaction Data (Business Process)** - Prefix: `tr`
3. **System & Logging** - `users`, `roles`, `permissions`, etc.

---

## 🔗 Core Data Flow (Logframe Hierarchy)

### The Main Hierarchical Structure:

```
┌─────────────────────────────────────────────────────────────┐
│                        TRPROGRAM                            │
│  (Main Program/Project Container)                           │
│  - id, nama, kode, tanggalmulai, tanggalselesai            │
│  - totalnilai, ekspektasipenerimamanfaat                    │
│  - deskripsiprojek, analisamasalah                          │
└────────────────┬────────────────────────────────────────────┘
                 │
                 │ FK: program_id
                 ↓
┌─────────────────────────────────────────────────────────────┐
│                   TRPROGRAMOUTCOME                          │
│  (Expected Results/Impacts)                                 │
│  - id, program_id, deskripsi, indikator, target            │
└────────────────┬────────────────────────────────────────────┘
                 │
                 │ FK: programoutcome_id
                 ↓
┌─────────────────────────────────────────────────────────────┐
│                 TRPROGRAMOUTCOMEOUTPUT                      │
│  (Deliverables/Products)                                    │
│  - id, programoutcome_id, deskripsi, indikator, target     │
└────────────────┬────────────────────────────────────────────┘
                 │
                 │ FK: programoutcomeoutput_id
                 ↓
┌─────────────────────────────────────────────────────────────┐
│            TRPROGRAMOUTCOMEOUTPUTACTIVITY                   │
│  (Activity Plans)                                           │
│  - id, programoutcomeoutput_id, kode, nama                 │
│  - deskripsi, indikator, target                             │
└────────────────┬────────────────────────────────────────────┘
                 │
                 │ FK: programoutcomeoutputactivity_id
                 ↓
┌─────────────────────────────────────────────────────────────┐
│                     TRKEGIATAN                              │
│  (Activity Implementation Reports)                          │
│  - id, programoutcomeoutputactivity_id                     │
│  - jeniskegiatan_id, tanggalmulai, tanggalselesai          │
│  - penerimamanfaat* (multiple demographic fields)           │
└─────────────────────────────────────────────────────────────┘
```

---

## 📊 TRPROGRAM (Main Program Entity)

### Core Fields:
```sql
id, nama, kode, tanggalmulai, tanggalselesai, totalnilai,
ekspektasipenerimamanfaat, ekspektasipenerimamanfaatwoman,
ekspektasipenerimamanfaatman, ekspektasipenerimamanfaatgirl,
ekspektasipenerimamanfaatboy, ekspektasipenerimamanfaattidaklangsung,
deskripsiprojek, analisamasalah, user_id, status
```

### Related Tables (One-to-Many):

#### 1. Program Planning Tables:
- **`trprogramgoal`** - Program goals (deskripsi, indikator, target)
- **`trprogramobjektif`** - Program objectives (deskripsi, indikator, target)
- **`trprogramoutcome`** - Expected outcomes

#### 2. Program Stakeholder Tables (Many-to-Many):
- **`trprogrampartner`** → `mpartner` (Partners/Collaborators)
  - Fields: program_id, partner_id, email, phone
- **`trprogrampendonor`** → `mpendonor` (Donors/Funders)
  - Fields: program_id, pendonor_id, nilaidonasi
- **`trprogramuser`** → `users` + `mperan` (Team Members with Roles)
  - Fields: program_id, user_id, peran_id

#### 3. Program Classification Tables (Many-to-Many):
- **`trprogramlokasi`** → `provinsi` (Program Locations)
- **`trprogramkaitansdg`** → `mkaitansdg` (SDG Alignment)
- **`trprogramkelompokmarjinal`** → `mkelompokmarjinal` (Marginalized Groups)
- **`trprogramtargetreinstra`** → `mtargetreinstra` (Strategic Plan Targets)

#### 4. Program Scheduling:
- **`trprogramreportschedule`** - Reporting schedule (tanggal, keterangan)

---

## 📋 TRKEGIATAN (Activity Report Entity)

### Core Fields:
```sql
id, programoutcomeoutputactivity_id, fasepelaporan, jeniskegiatan_id,
user_id, tanggalmulai, tanggalselesai, status,
deskripsilatarbelakang, deskripsitujuan, deskripsikeluaran, deskripsiyangdikaji
```

### Beneficiary Demographics (All integer fields):
```
penerimamanfaatdewasaperempuan, penerimamanfaatdewasalakilaki, penerimamanfaatdewasatotal,
penerimamanfaatlansiaperempuan, penerimamanfaatlansialakilaki, penerimamanfaatlansiatotal,
penerimamanfaatremajaperempuan, penerimamanfaatremajalakilaki, penerimamanfaatremajatotal,
penerimamanfaatanakperempuan, penerimamanfaatanaklakilaki, penerimamanfaatanaktotal,
penerimamanfaatdisabilitasperempuan, penerimamanfaatdisabilitaslakilaki, penerimamanfaatdisabilitastotal,
penerimamanfaatnondisabilitasperempuan, penerimamanfaatnondisabilitaslakilaki, penerimamanfaatnondisabilitastotal,
penerimamanfaatmarjinalperempuan, penerimamanfaatmarjinallakilaki, penerimamanfaatmarjinaltotal,
penerimamanfaatperempuantotal, penerimamanfaatlakilakitotal, penerimamanfaattotal
```

### Related Tables:

#### 1. Activity Context Tables (Many-to-Many):
- **`trkegiatan_lokasi`** → `kelurahan` (Activity Locations with coordinates)
  - Fields: kegiatan_id, desa_id, lokasi, long, lat
- **`trkegiatan_mitra`** → `mpartner` (Partners Involved)
- **`trkegiatan_sektor`** → `mtargetreinstra` (Sectors/Strategic Targets)
- **`trkegiatanpenulis`** → `users` + `mperan` (Report Authors with Roles)

#### 2. Activity Type-Specific Tables (One-to-One, based on jeniskegiatan_id):

**Assessment (`trkegiatanassessment`)**:
- assessmentyangterlibat, assessmenttemuan, assessmenttambahan, assessmentkendala, assessmentisu, assessmentpembelajaran

**Campaign (`trkegiatankampanye`)**:
- kampanyeyangdikampanyekan, kampanyejenis, kampanyebentukkegiatan, kampanyeyangterlibat, kampanyeyangdisasar, kampanyejangkauan, kampanyerencana

**Consultation (`trkegiatankonsultasi`)**:
- konsultasilembaga, konsultasikomponen, konsultasiyangdilakukan, konsultasihasil, konsultasipotensipendapatan, konsultasirencana

**Visit (`trkegiatankunjungan`)**:
- kunjunganlembaga, kunjunganpeserta, kunjunganyangdilakukan, kunjunganhasil, kunjunganpotensipendapatan, kunjunganrencana

**Training (`trkegiatanpelatihan`)**:
- pelatihanpelatih, pelatihanhasil, pelatihandistribusi, pelatihanrencana, pelatihanunggahan, pelatihanisu, pelatihanpembelajaran

**Monitoring (`trkegiatanmonitoring`)**:
- monitoringyangdipantau, monitoringdata, monitoringyangterlibat, monitoringmetode, monitoringhasil, monitoringkegiatanselanjutnya

**Procurement (`trkegiatanpembelanjaan`)**:
- pembelanjaandetailbarang, pembelanjaanmulai, pembelanjaanselesai, pembelanjaandistribusimulai, pembelanjaandistribusiselesai, pembelanjaanterdistribusi

**Mapping (`trkegiatanpemetaan`)**:
- pemetaanyangdihasilkan, pemetaanluasan, pemetaanunit, pemetaanyangterlibat, pemetaanrencana

**Development (`trkegiatanpengembangan`)**:
- pengembanganjeniskomponen, pengembanganberapakomponen, pengembanganlokasikomponen, pengembanganyangterlibat, pengembanganrencana

**Socialization (`trkegiatansosialisasi`)**:
- sosialisasiyangterlibat, sosialisasitemuan, sosialisasitambahan, sosialisasikendala, sosialisasiisu, sosialisasipembelajaran

**Other (`trkegiatanlainnya`)**:
- lainnyamengapadilakukan, lainnyadampak, lainnyasumberpendanaan, lainnyayangterlibat, lainnyarencana

---

## 🎯 MEALS System (Monitoring, Evaluation, Accountability, Learning)

### 1. Beneficiary Management

**`trmeals_penerima_manfaat`** (Beneficiary Master Data)
```sql
id, program_id, user_id, dusun_id, nama, no_telp, jenis_kelamin, rt, rw, umur,
is_head_family, head_family_name, keterangan, is_non_activity
```

**Related Tables:**
- **`trmeals_penerima_manfaat_activity`** → Links beneficiaries to specific activities
  - FK: trmeals_penerima_manfaat_id, programoutcomeoutputactivity_id
- **`trmeals_penerima_manfaat_jenis_kelompok`** → Group types
  - FK: trmeals_penerima_manfaat_id, jenis_kelompok_id
- **`trmeals_penerima_manfaat_kelompok_marjinal`** → Marginalized group categories
  - FK: trmeals_penerima_manfaat_id, kelompok_marjinal_id

### 2. Model Components

**`trmeals_komponen_model`** (Development Model Components)
```sql
id, program_id, user_id, komponenmodel_id, totaljumlah
```

**Related Tables:**
- **`trmeals_komponen_model_lokasi`** → Component locations with coordinates
  - FK: mealskomponenmodel_id, dusun_id, desa_id, kecamatan_id, kabupaten_id, provinsi_id
  - Fields: long, lat, satuan_id, jumlah
- **`trmeals_komponen_model_targetreinstra`** → Strategic targets
  - FK: mealskomponenmodel_id, targetreinstra_id

### 3. Progress Tracking

**`trmeals_target_progress`** (Progress Reports)
```sql
id, program_id, tanggal
```

**`trmeals_target_progress_detail`** (Polymorphic Progress Details)
```sql
id, id_meals_target_progress, targetable_id, targetable_type, level, tipe,
achievements, progress, persentase_complete, status, challenges, mitigation, risk, notes
```
**Note:** Uses polymorphic relationship - targetable_type can be: outcome, output, or activity

### 4. Pre-Post Test

**`trmealspreposttest`** (Training Assessment)
```sql
id, programoutcomeoutputactivity_id, user_id, trainingname, tanggalmulai, tanggalselesai
```

**`trmealspreposttestpeserta`** (Test Participants)
```sql
id, preposttest_id, dusun_id, nama, jeniskelamin, notelp,
prescore, filedbytraineepre, postscore, filedbytraineepost, valuechange, keterangan
```

### 5. Feedback & Response Mechanism

**`trmealsfrm`** (Feedback/Complaint Management)
```sql
id, program_id, tanggalregistrasi, umur, jeniskelamin, statuskomplain, notelp, alamat,
userpenerima_id, jabatanpenerima_id, notelppenerima, channels, channelslainnya,
kategorikomplain, deskripsikomplain, tanggalselesai,
userhandler_id, jabatanhandler_id, notelphandler, deskripsi
```

---

## 🗺️ Geographic Reference Tables

Hierarchical structure:
```
country (negara)
  ↓
provinsi (province) - FK: negara_id
  ↓
kabupaten (district/city) - FK: provinsi_id
  ↓
kecamatan (sub-district) - FK: kabupaten_id
  ↓
kelurahan/desa (village) - FK: kecamatan_id
  ↓
dusun (hamlet) - FK: desa_id
```

All geographic tables include:
- `kode` (code), `nama` (name), `aktif` (active status)
- `latitude`, `longitude`, `coordinates` (for mapping)

---

## 📚 Master Reference Tables

### 1. Program Classification:
- **`mkaitansdg`** - SDG alignment categories
- **`msektor`** - Work sectors
- **`mtargetreinstra`** - Strategic plan targets
- **`mkelompokmarjinal`** - Marginalized group types
- **`master_jenis_kelompok`** - Group types

### 2. Activity Classification:
- **`mjeniskegiatan`** - Activity types (Assessment, Campaign, Training, etc.)
- **`mjenisbantuan`** - Aid/assistance types
- **`mkategorilokasikegiatan`** - Activity location categories
- **`mkomponenmodel`** - Model component types

### 3. Stakeholders:
- **`mpartner`** - Partner organizations (nama, keterangan, aktif)
- **`mpendonorkategori`** - Donor categories
- **`mpendonor`** - Donors (nama, pic, email, phone, mpendonorkategori_id)
- **`mperan`** - Role types (for team members)

### 4. Measurements:
- **`msatuan`** - Units of measurement

### 5. Organization:
- **`mjabatan`** - Job positions/titles

---

## 🎨 When Building Show/Detail/Print Pages

### For PROGRAM Detail Page, Include:

#### Section 1: Program Header
- Program name, code, dates, total value, status
- Description and problem analysis

#### Section 2: Goals & Objectives
- Loop through `trprogramgoal` (description, indicator, target)
- Loop through `trprogramobjektif` (description, indicator, target)

#### Section 3: Logframe Structure
```
Outcomes (trprogramoutcome)
  ├── Outputs (trprogramoutcomeoutput)
  │     └── Activities (trprogramoutcomeoutputactivity)
```
Display as nested expandable/collapsible structure

#### Section 4: Stakeholders
- **Donors**: Join `trprogrampendonor` → `mpendonor` → `mpendonorkategori`
  - Show: donor name, category, donation amount
- **Partners**: Join `trprogrampartner` → `mpartner`
  - Show: partner name, email, phone
- **Team**: Join `trprogramuser` → `users` + `mperan`
  - Show: user name, role, position

#### Section 5: Locations & Classifications
- **Locations**: Join `trprogramlokasi` → `provinsi`
- **SDG Links**: Join `trprogramkaitansdg` → `mkaitansdg`
- **Marginalized Groups**: Join `trprogramkelompokmarjinal` → `mkelompokmarjinal`
- **Strategic Targets**: Join `trprogramtargetreinstra` → `mtargetreinstra`

#### Section 6: Expected Beneficiaries
- Display all `ekspektasipenerimamanfaat*` fields in a table/chart

#### Section 7: Reporting Schedule
- List all from `trprogramreportschedule`

#### Section 8: MEALS Data (if applicable)
- Beneficiary count from `trmeals_penerima_manfaat`
- Components from `trmeals_komponen_model`
- Latest progress from `trmeals_target_progress`
- Training assessments from `trmealspreposttest`

---

### For KEGIATAN Detail Page, Include:

#### Section 1: Activity Header
- Activity dates, status, phase (fasepelaporan)
- Link back to parent: Activity Plan → Output → Outcome → Program
- Activity type from `mjeniskegiatan`

#### Section 2: Activity Description
- Background (deskripsilatarbelakang)
- Purpose (deskripsitujuan)
- Outputs (deskripsikeluaran)
- What was assessed (deskripsiyangdikaji)

#### Section 3: Beneficiary Demographics
Display in table/chart format:
```
Category        | Female | Male | Total
----------------|--------|------|-------
Adults (Dewasa) |   X    |  Y   |  Z
Elderly (Lansia)|   X    |  Y   |  Z
Youth (Remaja)  |   X    |  Y   |  Z
Children (Anak) |   X    |  Y   |  Z
Disability      |   X    |  Y   |  Z
Non-disability  |   X    |  Y   |  Z
Marginalized    |   X    |  Y   |  Z
----------------|--------|------|-------
TOTAL           |   X    |  Y   |  Z
```

#### Section 4: Activity Context
- **Locations**: Join `trkegiatan_lokasi` → `kelurahan` → `kecamatan` → `kabupaten` → `provinsi`
  - Show: full address, coordinates (display on map if possible)
- **Partners**: Join `trkegiatan_mitra` → `mpartner`
- **Sectors**: Join `trkegiatan_sektor` → `mtargetreinstra`
- **Authors**: Join `trkegiatanpenulis` → `users` + `mperan`

#### Section 5: Activity Type-Specific Details
Based on `jeniskegiatan_id`, fetch ONE of these tables:
- `trkegiatanassessment`
- `trkegiatankampanye`
- `trkegiatankonsultasi`
- `trkegiatankunjungan`
- `trkegiatanpelatihan`
- `trkegiatanmonitoring`
- `trkegiatanpembelanjaan`
- `trkegiatanpemetaan`
- `trkegiatanpengembangan`
- `trkegiatansosialisasi`
- `trkegiatanlainnya`

Display all fields from the matching table with proper labels

#### Section 6: Media/Attachments
- Fetch from `media` table where:
  - `model_type` = 'App\Models\Trkegiatan' (or similar)
  - `model_id` = kegiatan_id
- Display images, documents by collection_name

---

## 🖨️ For Print/Report Pages

### General Print Layout:
1. **Header**: Organization logo, report title, date generated
2. **Program Summary**: Key metrics at a glance
3. **Main Content**: Structured sections as above
4. **Footer**: Page numbers, contact information

### CSS Considerations:
```css
@media print {
  /* Avoid page breaks inside tables */
  table { page-break-inside: avoid; }
  
  /* Hide navigation, buttons */
  .no-print { display: none; }
  
  /* Adjust for A4 paper */
  @page { size: A4; margin: 2cm; }
}
```

### Data Aggregation for Reports:
- **Sum beneficiaries** across all activities
- **Count activities** by type (`jeniskegiatan_id`)
- **Calculate progress** from MEALS target progress
- **List all locations** covered
- **Show timeline** of activities

---

## 🔍 Query Examples

### Get Program with Full Hierarchy:
```sql
SELECT 
  p.*,
  o.deskripsi as outcome_deskripsi,
  ot.deskripsi as output_deskripsi,
  a.nama as activity_nama,
  k.id as kegiatan_id
FROM trprogram p
LEFT JOIN trprogramoutcome o ON o.program_id = p.id
LEFT JOIN trprogramoutcomeoutput ot ON ot.programoutcome_id = o.id
LEFT JOIN trprogramoutcomeoutputactivity a ON a.programoutcomeoutput_id = ot.id
LEFT JOIN trkegiatan k ON k.programoutcomeoutputactivity_id = a.id
WHERE p.id = ?
```

### Get Activity with All Context:
```sql
SELECT 
  k.*,
  mk.nama as jenis_kegiatan,
  u.nama as user_nama,
  GROUP_CONCAT(DISTINCT kl.lokasi) as lokasi_list,
  GROUP_CONCAT(DISTINCT mp.nama) as partner_list
FROM trkegiatan k
JOIN mjeniskegiatan mk ON mk.id = k.jeniskegiatan_id
JOIN users u ON u.id = k.user_id
LEFT JOIN trkegiatan_lokasi kl ON kl.kegiatan_id = k.id
LEFT JOIN trkegiatan_mitra km ON km.kegiatan_id = k.id
LEFT JOIN mpartner mp ON mp.id = km.mitra_id
WHERE k.id = ?
GROUP BY k.id
```

### Get Beneficiary Summary:
```sql
SELECT 
  p.nama as program_nama,
  COUNT(pm.id) as total_beneficiaries,
  SUM(CASE WHEN pm.jenis_kelamin = 'Perempuan' THEN 1 ELSE 0 END) as female_count,
  SUM(CASE WHEN pm.jenis_kelamin = 'Laki-laki' THEN 1 ELSE 0 END) as male_count,
  AVG(pm.umur) as avg_age
FROM trprogram p
LEFT JOIN trmeals_penerima_manfaat pm ON pm.program_id = p.id
WHERE p.id = ?
GROUP BY p.id
```

---

## ✅ Checklist for AI Code Generation

When asked to create a show/detail/print page:

- [ ] Identify the main entity (Program or Kegiatan)
- [ ] Fetch core entity data
- [ ] Include all related one-to-many relationships
- [ ] Join all many-to-many pivot tables
- [ ] Fetch master reference data (names, not just IDs)
- [ ] Include geographic hierarchy (full address path)
- [ ] For Kegiatan: determine activity type and fetch type-specific table
- [ ] Aggregate beneficiary data properly
- [ ] Include MEALS data if applicable
- [ ] Fetch media/attachments
- [ ] Structure data hierarchically (not flat)
- [ ] Format dates consistently (Indonesian locale)
- [ ] Handle NULL values gracefully
- [ ] Add print-specific CSS
- [ ] Include summary statistics/charts where appropriate

---

## 🚀 Quick Reference

**Main Entities:**
- `trprogram` = Main program container
- `trkegiatan` = Activity implementation report

**Key Relationships:**
- Program ➜ Outcome ➜ Output ➜ Activity ➜ Kegiatan
- Program ➜ MEALS Beneficiaries ➜ Activities
- Kegiatan ➜ Type-specific detail table (based on jeniskegiatan_id)

**Always Join These for Context:**
- Geographic tables (for full location names)
- Master tables (for readable names instead of IDs)
- User tables (for author/team member names)
- Media tables (for attachments)

**Common Aggregations:**
- Sum of beneficiaries (by gender, age, disability, marginalized status)
- Count of activities (by type, by location)
- Progress percentage (from MEALS target progress)
- Budget utilization (from pendonor donations)

---

*This guide ensures consistent and complete data presentation across all show pages, detail views, and reports in the IDEP-LTE application.*