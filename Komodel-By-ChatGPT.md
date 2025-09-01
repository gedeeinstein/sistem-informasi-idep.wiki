```typescript
import { useState } from "react";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from "@/components/ui/select";
import { Dialog, DialogContent, DialogHeader, DialogTitle } from "@/components/ui/dialog";
import { BarChart, Bar, XAxis, YAxis, Tooltip, ResponsiveContainer } from "recharts";

export default function KomponenModelDashboard() {
  const [filters, setFilters] = useState({ program: null, komponen: null, tahun: null });
  const [selectedRow, setSelectedRow] = useState(null);

  // Dummy data for preview
  const stats = {
    totalKomponen: 124,
    totalLokasi: 58,
    totalUnits: 3400,
    activePrograms: 8,
  };

  const chartData = [
    { name: "Program A", komponen: 45 },
    { name: "Program B", komponen: 32 },
    { name: "Program C", komponen: 20 },
    { name: "Program D", komponen: 27 },
  ];

  const detailData = [
    {
      id: 1,
      program: "Program A",
      komponen: "Komponen 1",
      jumlah: 500,
      lokasi: 10,
      provinsi: "Bali, NTB",
      status: "Aktif",
      targets: "Target 1, Target 2",
      lokasiDetail: [
        { desa: "Desa A", kecamatan: "Kec X", kabupaten: "Kab Y", provinsi: "Bali", jumlah: 200, satuan: "Unit", lat: "-8.65", long: "115.22" },
        { desa: "Desa B", kecamatan: "Kec Z", kabupaten: "Kab W", provinsi: "NTB", jumlah: 300, satuan: "Unit", lat: "-8.76", long: "116.22" },
      ],
    },
    {
      id: 2,
      program: "Program B",
      komponen: "Komponen 2",
      jumlah: 300,
      lokasi: 5,
      provinsi: "Jawa Timur",
      status: "Aktif",
      targets: "Target 3",
      lokasiDetail: [
        { desa: "Desa C", kecamatan: "Kec A", kabupaten: "Kab B", provinsi: "Jawa Timur", jumlah: 150, satuan: "Unit", lat: "-7.25", long: "112.73" },
        { desa: "Desa D", kecamatan: "Kec D", kabupaten: "Kab E", provinsi: "Jawa Timur", jumlah: 150, satuan: "Unit", lat: "-7.45", long: "113.12" },
      ],
    },
  ];

  return (
    <div className="p-6 space-y-6">
      {/* Filter Panel */}
      <Card className="p-4">
        <h2 className="text-xl font-bold mb-4">Filter</h2>
        <div className="grid grid-cols-3 gap-4">
          <Select onValueChange={(val) => setFilters({ ...filters, program: val })}>
            <SelectTrigger>
              <SelectValue placeholder="Pilih Program" />
            </SelectTrigger>
            <SelectContent>
              <SelectItem value="1">Program A</SelectItem>
              <SelectItem value="2">Program B</SelectItem>
            </SelectContent>
          </Select>

          <Select onValueChange={(val) => setFilters({ ...filters, komponen: val })}>
            <SelectTrigger>
              <SelectValue placeholder="Pilih Komponen" />
            </SelectTrigger>
            <SelectContent>
              <SelectItem value="1">Komponen 1</SelectItem>
              <SelectItem value="2">Komponen 2</SelectItem>
            </SelectContent>
          </Select>

          <Select onValueChange={(val) => setFilters({ ...filters, tahun: val })}>
            <SelectTrigger>
              <SelectValue placeholder="Pilih Tahun" />
            </SelectTrigger>
            <SelectContent>
              <SelectItem value="2024">2024</SelectItem>
              <SelectItem value="2025">2025</SelectItem>
            </SelectContent>
          </Select>
        </div>
      </Card>

      {/* Stats Cards */}
      <div className="grid grid-cols-4 gap-4">
        <Card><CardContent className="p-4 text-center"><p className="text-2xl font-bold">{stats.totalKomponen}</p><p>Total Komponen</p></CardContent></Card>
        <Card><CardContent className="p-4 text-center"><p className="text-2xl font-bold">{stats.totalLokasi}</p><p>Total Lokasi</p></CardContent></Card>
        <Card><CardContent className="p-4 text-center"><p className="text-2xl font-bold">{stats.totalUnits}</p><p>Total Units</p></CardContent></Card>
        <Card><CardContent className="p-4 text-center"><p className="text-2xl font-bold">{stats.activePrograms}</p><p>Active Programs</p></CardContent></Card>
      </div>

      {/* Chart */}
      <Card className="p-4">
        <h2 className="text-lg font-semibold mb-4">Distribusi Komponen per Program</h2>
        <ResponsiveContainer width="100%" height={300}>
          <BarChart data={chartData}>
            <XAxis dataKey="name" />
            <YAxis />
            <Tooltip />
            <Bar dataKey="komponen" fill="#3b82f6" radius={[8, 8, 0, 0]} />
          </BarChart>
        </ResponsiveContainer>
      </Card>

      {/* Detail Table */}
      <Card className="p-4">
        <h2 className="text-lg font-semibold mb-4">Detail Komponen</h2>
        <table className="w-full text-sm border-collapse">
          <thead>
            <tr className="bg-gray-100 text-left">
              <th className="p-2">Program</th>
              <th className="p-2">Komponen</th>
              <th className="p-2">Jumlah</th>
              <th className="p-2">Lokasi</th>
              <th className="p-2">Provinsi</th>
              <th className="p-2">Status</th>
              <th className="p-2">Targets</th>
              <th className="p-2">Action</th>
            </tr>
          </thead>
          <tbody>
            {detailData.map((row) => (
              <tr key={row.id} className="border-t">
                <td className="p-2">{row.program}</td>
                <td className="p-2">{row.komponen}</td>
                <td className="p-2">{row.jumlah}</td>
                <td className="p-2">{row.lokasi}</td>
                <td className="p-2">{row.provinsi}</td>
                <td className="p-2">{row.status}</td>
                <td className="p-2">{row.targets}</td>
                <td className="p-2"><Button size="sm" onClick={() => setSelectedRow(row)}>Detail</Button></td>
              </tr>
            ))}
          </tbody>
        </table>
      </Card>

      {/* Detail Modal */}
      <Dialog open={!!selectedRow} onOpenChange={() => setSelectedRow(null)}>
        <DialogContent className="max-w-3xl">
          <DialogHeader>
            <DialogTitle>Detail Komponen - {selectedRow?.komponen}</DialogTitle>
          </DialogHeader>
          {selectedRow && (
            <div className="space-y-4">
              <p><strong>Program:</strong> {selectedRow.program}</p>
              <p><strong>Status:</strong> {selectedRow.status}</p>
              <p><strong>Targets:</strong> {selectedRow.targets}</p>
              <h3 className="font-semibold mt-4">Lokasi Breakdown</h3>
              <table className="w-full text-sm border-collapse">
                <thead>
                  <tr className="bg-gray-100 text-left">
                    <th className="p-2">Desa</th>
                    <th className="p-2">Kecamatan</th>
                    <th className="p-2">Kabupaten</th>
                    <th className="p-2">Provinsi</th>
                    <th className="p-2">Jumlah</th>
                    <th className="p-2">Satuan</th>
                    <th className="p-2">Lat</th>
                    <th className="p-2">Long</th>
                  </tr>
                </thead>
                <tbody>
                  {selectedRow.lokasiDetail.map((loc, idx) => (
                    <tr key={idx} className="border-t">
                      <td className="p-2">{loc.desa}</td>
                      <td className="p-2">{loc.kecamatan}</td>
                      <td className="p-2">{loc.kabupaten}</td>
                      <td className="p-2">{loc.provinsi}</td>
                      <td className="p-2">{loc.jumlah}</td>
                      <td className="p-2">{loc.satuan}</td>
                      <td className="p-2">{loc.lat}</td>
                      <td className="p-2">{loc.long}</td>
                    </tr>
                  ))}
                </tbody>
              </table>
            </div>
          )}
        </DialogContent>
      </Dialog>
    </div>
  );
}


```