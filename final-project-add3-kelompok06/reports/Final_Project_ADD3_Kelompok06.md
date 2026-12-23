# FINAL PROJECT
## DESKRIPSI ARSITEKTUR PERANGKAT LUNAK
### Attribute-Driven Design (ADD) 3.0
**Academic Management: Layanan Jadwal Kuliah dan Ruang (SIAKAD UMI)**

- **Kelompok:** 6 | **Kelas:** [Isi Kelas]
- **Anggota:** Fajar (13020240083), Hasyim Muzadi (13020240099), Ashadul Muslihun (13020240351), Dwi Andhika Putra (13020240119)
- **Dosen Pengampu:** Mardiyyah Hasnawi, S.Kom., M.T.
- **Institusi:** Program Studi Teknik Informatika, Fakultas Ilmu Komputer, Universitas Muslim Indonesia, Makassar, 2026
- **Repository:** [Tautan GitHub Kelompok 6]

## BAB I. PENDAHULUAN
### 1.1 Latar Belakang dan Masalah Utama
Layanan *Academic Management* (sub-modul Jadwal Kuliah dan Ruang) pada SIAKAD UMI mengelola jadwal mingguan, ruang kelas fisik, validasi jam mengajar dosen, pengajuan/persetujuan *rescheduling*, serta dasbor jadwal pribadi. Masalah utama adalah tingginya potensi bentrok jadwal dan ketidaksesuaian kapasitas ruang karena verifikasi belum terintegrasi secara otomatis dan sinkron.

### 1.2 Tujuan Desain dan Jenis Proyek
- **Tujuan:** Merancang arsitektur sub-modul Jadwal Kuliah dan Ruang menggunakan ADD 3.0 dengan validasi bentrok sinkron, akses dasbor cepat, dan sinkronisasi teraudit.
- **Jenis proyek:** Perancangan ulang (*redesign* / *brownfield enhancement*).
- **Kriteria keberhasilan (target/asumsi):** 100% penolakan bentrok, validasi ≤ 500 ms, dasbor < 1,5 dtk (≤ 3 klik), sinkronisasi < 5 dtk, availability 99,9%.

### 1.3 Ruang Lingkup dan Stakeholder
- **Termasuk:** penyusunan jadwal, validasi bentrok & kapasitas, *rescheduling*, dasbor pribadi, notifikasi, dan *audit log*.
- **Tidak termasuk:** pembayaran SPP/UKT, KRS awal massal di luar alokasi jadwal, penilaian akhir, dan penggantian ERP kampus.

## BAB II. DRIVER ARSITEKTUR
Lihat `diagrams/src/utility-tree.mmd` untuk pohon utilitas dan prioritas driver `QA-01` s.d. `QA-04`, serta `CON-01`–`CON-03` dan `CRN-01`–`CRN-03`.

## BAB III. ITERASI ADD 3.0
Lihat `diagrams/src/add-iterations-detail.md` untuk detail langkah 2–7 pada Iterasi 1–4.

## BAB IV. DESAIN ARSITEKTUR DAN VIEWS
Seluruh diagram 4+1 views, gaya/pola arsitektur, blueprint, dan 3 pola desain tersedia di `diagrams/src/*.puml` dan alokasi cloud di `reports/cloud-allocation.md`.

## BAB V. EVALUASI ARSITEKTUR
Lihat `evaluations/atam-evaluation.md`, `evaluations/tradeoff-matrix.md`, `evaluations/traceability-matrix.md`, serta `/adr`.

## BAB VI. PENUTUP
Rancangan ADD 3.0 memetakan masalah UTS Kelompok 6 secara terstruktur, namun seluruh target numerik masih memerlukan pengujian beban, *cache invalidation*, dan *failover* aktual sebelum produksi.

### Daftar Pustaka (IEEE)
[1] L. Bass, P. Clements, and R. Kazman, *Software Architecture in Practice*, 4th ed. Boston, MA: Addison-Wesley, 2021.  
[2] H. Cervantes and R. Kazman, *Designing Software Architectures*. Boston, MA: Addison-Wesley, 2016.  
[3] N. Richards and M. Ford, *Fundamentals of Software Architecture*. Sebastopol, CA: O'Reilly Media, 2020.  
[4] A. Fernandes, R. Santos, and M. Silva, "Performance evaluation of event-driven architecture versus API-driven architecture in microservices-based systems," *IEEE Access*, vol. 11, pp. 45210–45222, 2023.  
[5] K. Sharma and R. Kumar, "Optimizing data access and fault tolerance in distributed cloud-native microservice architectures using in-memory caching," *IEEE Trans. Services Comput.*, vol. 17, no. 4, pp. 1820–1835, 2024.
