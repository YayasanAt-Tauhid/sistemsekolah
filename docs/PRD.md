# Product Requirements Document (PRD)
## Sistem ERP & Manajemen Sekolah Terpadu — "SIMAT" (Sistem Informasi Manajemen At-Tauhid)

> **Versi Dokumen:** 1.0
> **Tanggal:** 9 Juni 2026
> **Status:** Disetujui untuk Pengembangan (Production-Ready Blueprint)
> **Bahasa:** Bahasa Indonesia
> **Klasifikasi:** Internal — Enterprise Grade
> **Pemilik Dokumen:** Tim Produk & Arsitektur Yayasan At-Tauhid

---

## Daftar Isi

1. [Ringkasan Eksekutif (Executive Summary)](#1-ringkasan-eksekutif)
2. [Visi Produk (Product Vision)](#2-visi-produk)
3. [Tujuan Bisnis (Business Goals)](#3-tujuan-bisnis)
4. [Pemangku Kepentingan (Stakeholders)](#4-pemangku-kepentingan)
5. [Peran Pengguna (User Roles)](#5-peran-pengguna)
6. [Matriks Hak Akses (Permissions Matrix)](#6-matriks-hak-akses)
7. [Kebutuhan Fungsional (Functional Requirements)](#7-kebutuhan-fungsional)
8. [Kebutuhan Non-Fungsional (Non-Functional Requirements)](#8-kebutuhan-non-fungsional)
9. [Fitur Inti — MoSCoW (Core Features)](#9-fitur-inti--moscow)
10. [Perjalanan Pengguna (User Journey)](#10-perjalanan-pengguna)
11. [Alur Pengguna (User Flows)](#11-alur-pengguna)
12. [Arsitektur Informasi (Information Architecture)](#12-arsitektur-informasi)
13. [Arsitektur Sistem (System Architecture)](#13-arsitektur-sistem)
14. [Diagram Alir — Mermaid Flowchart](#14-diagram-alir-mermaid-flowchart)
15. [Diagram Urutan — Mermaid Sequence Diagram](#15-diagram-urutan-mermaid-sequence-diagram)
16. [Desain Basis Data (Database Design)](#16-desain-basis-data)
17. [Diagram ER — Mermaid ER Diagram](#17-diagram-er-mermaid-er-diagram)
18. [Tabel Basis Data Terperinci (Detailed Database Tables)](#18-tabel-basis-data-terperinci)
19. [Desain API (API Design)](#19-desain-api)
20. [Strategi Autentikasi (Authentication Strategy)](#20-strategi-autentikasi)
21. [Strategi Otorisasi (Authorization Strategy)](#21-strategi-otorisasi)
22. [Strategi Supabase Row Level Security (RLS)](#22-strategi-supabase-row-level-security)
23. [Desain Jejak Audit (Audit Trail Design)](#23-desain-jejak-audit)
24. [Desain Mesin Akuntansi (Accounting Engine Design)](#24-desain-mesin-akuntansi)
25. [Desain Pelaporan Keuangan (Financial Reporting Design)](#25-desain-pelaporan-keuangan)
26. [Pemetaan ISAK 35 (ISAK 35 Mapping)](#26-pemetaan-isak-35)
27. [Pemetaan PSAK 118 (PSAK 118 Mapping)](#27-pemetaan-psak-118)
28. [Integrasi Payment Gateway](#28-integrasi-payment-gateway)
29. [Arsitektur Notifikasi (Notification Architecture)](#29-arsitektur-notifikasi)
30. [Analitik Dasbor (Dashboard Analytics)](#30-analitik-dasbor)
31. [Kebutuhan Keamanan (Security Requirements)](#31-kebutuhan-keamanan)
32. [Strategi Pencadangan (Backup Strategy)](#32-strategi-pencadangan)
33. [Rencana Pemulihan Bencana (Disaster Recovery Plan)](#33-rencana-pemulihan-bencana)
34. [Strategi Skalabilitas (Scalability Strategy)](#34-strategi-skalabilitas)
35. [Pemantauan & Logging (Monitoring & Logging)](#35-pemantauan--logging)
36. [Ruang Lingkup MVP (MVP Scope)](#36-ruang-lingkup-mvp)
37. [Peta Jalan Fase 1 (Phase 1 Roadmap)](#37-peta-jalan-fase-1)
38. [Peta Jalan Fase 2 (Phase 2 Roadmap)](#38-peta-jalan-fase-2)
39. [Peta Jalan Fase 3 (Phase 3 Roadmap)](#39-peta-jalan-fase-3)
40. [Pengembangan Masa Depan (Future Enhancements)](#40-pengembangan-masa-depan)

---

## 1. Ringkasan Eksekutif

**SIMAT** adalah platform **ERP & Manajemen Sekolah** kelas enterprise yang dirancang untuk mengelola seluruh siklus operasional yayasan pendidikan — mulai dari akademik, keuangan, akuntansi berbasis standar (ISAK 35 & PSAK 118), sumber daya manusia, aset & inventaris, perpustakaan, hingga komunikasi dengan orang tua dan siswa.

Platform ini bersifat **multi-tenant, multi-sekolah, dan multi-tahun-ajaran**, sehingga satu instalasi mampu melayani sebuah yayasan yang menaungi banyak unit sekolah (TK, SD, SMP, SMA/SMK) sekaligus, dengan isolasi data yang ketat melalui **Row Level Security (RLS)** PostgreSQL.

Diferensiasi utama produk:

- **Akuntansi Otomatis Terintegrasi.** Setiap transaksi keuangan (tagihan, pembayaran, penggajian, pembelian aset, denda) **secara otomatis** menghasilkan jurnal akuntansi berpasangan (double-entry) sesuai *Chart of Accounts* yayasan. Tidak ada transaksi keuangan tanpa jejak akuntansi.
- **Kepatuhan Standar Nirlaba Indonesia.** Pelaporan keuangan mengikuti **ISAK 35** (entitas berorientasi nonlaba) dengan klasifikasi aset neto *dengan/tanpa pembatasan*, dan menyiapkan struktur penyajian sesuai **PSAK 118** (Penyajian dan Pengungkapan dalam Laporan Keuangan, efektif 1 Januari 2027).
- **Portal Multi-peran.** Portal khusus untuk Orang Tua dan Siswa, aplikasi mobile (React Native/Expo), serta dasbor web untuk staf.
- **Real-time & Omnichannel.** Notifikasi *push*, WhatsApp, dan Email; pembaruan data *real-time* via Supabase Realtime.

**Tech stack inti:** React + TypeScript + Tailwind (web), React Native/Expo (mobile), Supabase (PostgreSQL, Auth, Storage, Realtime, Edge Functions), dengan deployment di Vercel (frontend) dan VPS/Docker (layanan pendukung).

**Hasil yang diharapkan:** efisiensi administrasi >40%, transparansi keuangan penuh bagi pengurus yayasan dan orang tua, pelaporan keuangan yang siap audit, serta pengalaman digital modern bagi seluruh pemangku kepentingan.

---

## 2. Visi Produk

> *"Menjadi sistem operasi digital tunggal bagi yayasan pendidikan Indonesia — menyatukan akademik, keuangan, dan akuntansi dalam satu platform yang transparan, akuntabel, dan dapat diaudit, sehingga pemimpin yayasan dapat mengambil keputusan berbasis data dan tenaga pendidik dapat fokus pada pendidikan."*

**Pilar Visi:**

1. **Satu Sumber Kebenaran (Single Source of Truth).** Semua data sekolah berada dalam satu basis data tertata, terhindar dari silo Excel dan aplikasi terpisah.
2. **Akuntabilitas Otomatis.** Keuangan dan akuntansi terhubung secara *real-time*; laporan keuangan selalu siap, bukan hasil rekonsiliasi manual akhir tahun.
3. **Aksesibilitas.** Web responsif + aplikasi mobile, dapat digunakan administrator hingga orang tua dengan literasi digital beragam.
4. **Kepatuhan & Audit.** Mematuhi standar akuntansi nirlaba, jejak audit penuh, dan siap menghadapi pemeriksaan internal maupun eksternal.
5. **Skala Yayasan.** Dirancang tumbuh dari satu sekolah menjadi puluhan unit tanpa perubahan arsitektur fundamental.

---

## 3. Tujuan Bisnis

| Kode | Tujuan Bisnis | Indikator Keberhasilan (KPI) | Target |
|------|---------------|------------------------------|--------|
| BG-01 | Mengurangi beban administrasi manual | Waktu pemrosesan tagihan & rekap nilai | -50% dalam 6 bulan |
| BG-02 | Meningkatkan tingkat pembayaran tepat waktu | Rasio kolektibilitas SPP bulanan | ≥ 92% |
| BG-03 | Mempercepat tutup buku & pelaporan keuangan | Waktu penyusunan laporan bulanan | Dari ~14 hari → ≤ 2 hari |
| BG-04 | Transparansi bagi orang tua | Adopsi portal orang tua (MAU) | ≥ 75% wali aktif |
| BG-05 | Kepatuhan standar akuntansi | Laporan keuangan sesuai ISAK 35 | 100% periode |
| BG-06 | Konsolidasi multi-sekolah | Laporan konsolidasi yayasan | Otomatis, real-time |
| BG-07 | Mengurangi kebocoran/keterlambatan kas | Selisih rekonsiliasi bank | < 0,1% nilai transaksi |
| BG-08 | Retensi & kepuasan pengguna | CSAT staf & orang tua | ≥ 4,3 / 5,0 |

---

## 4. Pemangku Kepentingan

| Kelompok | Peran dalam Sistem | Kepentingan Utama |
|----------|--------------------|-------------------|
| **Pengurus Yayasan** | Pemilik produk, pengambil keputusan strategis | Konsolidasi keuangan multi-sekolah, akuntabilitas, kepatuhan |
| **Kepala Sekolah** | Penanggung jawab unit | Operasional akademik & keuangan unit, laporan kinerja |
| **Bagian Keuangan / Bendahara** | Operator transaksi keuangan | Penagihan, penerimaan, kas/bank, rekonsiliasi |
| **Bagian Akuntansi** | Penyaji laporan keuangan | COA, jurnal, buku besar, laporan keuangan |
| **Tata Usaha (TU) / Admin Sekolah** | Operator data master & akademik | PPDB, data siswa, kelas, jadwal |
| **Guru** | Pelaksana KBM | Presensi, nilai, tugas, e-learning, rapor |
| **Wali Kelas** | Guru + pemegang rombel | Rekap presensi & nilai kelas, pengisian rapor |
| **Staf HR/SDM** | Pengelola kepegawaian | Data pegawai, penggajian, cuti, presensi |
| **Pustakawan** | Pengelola perpustakaan | Katalog, peminjaman, denda |
| **Siswa** | Pengguna akhir akademik | Jadwal, tugas, nilai, presensi, pengumuman |
| **Orang Tua / Wali** | Pengguna akhir & pembayar | Informasi anak, tagihan, pembayaran, komunikasi |
| **Auditor (Internal/Eksternal)** | Pengawas | Jejak audit, laporan keuangan, bukti transaksi |
| **Super Administrator / DevOps** | Pengelola platform | Konfigurasi tenant, keamanan, uptime, backup |

---

## 5. Peran Pengguna

Sistem menggunakan **RBAC (Role-Based Access Control)** dengan peran berikut. Satu pengguna dapat memiliki **lebih dari satu peran** dan dapat dibatasi pada **satu atau beberapa sekolah** dalam yayasan (lihat tabel `user_school_access`).

| Kode Peran | Peran | Cakupan | Deskripsi |
|------------|-------|---------|-----------|
| `SUPERADMIN` | Super Administrator | Platform | Mengelola seluruh tenant/yayasan, konfigurasi sistem, tidak terlihat oleh tenant. |
| `FOUNDATION_ADMIN` | Admin Yayasan | Yayasan (semua sekolah) | Konfigurasi yayasan, akses konsolidasi, kelola pengguna lintas sekolah. |
| `PRINCIPAL` | Kepala Sekolah | Sekolah | Pengawasan & persetujuan tingkat unit. |
| `FINANCE` | Staf Keuangan/Bendahara | Sekolah/Yayasan | Penagihan, penerimaan, kas, bank, rekonsiliasi. |
| `ACCOUNTING` | Staf Akuntansi | Yayasan | COA, jurnal, buku besar, laporan keuangan. |
| `ADMIN_STAFF` | Tata Usaha | Sekolah | Data master akademik, PPDB, administrasi. |
| `HR` | Staf SDM | Yayasan/Sekolah | Kepegawaian, penggajian, cuti. |
| `TEACHER` | Guru | Sekolah/Kelas | Presensi, nilai, tugas, e-learning. |
| `HOMEROOM_TEACHER` | Wali Kelas | Kelas | Hak guru + pengelolaan rombel & rapor. |
| `LIBRARIAN` | Pustakawan | Sekolah | Modul perpustakaan. |
| `STUDENT` | Siswa | Diri sendiri | Portal siswa (read-mostly). |
| `PARENT` | Orang Tua/Wali | Anak terkait | Portal orang tua, pembayaran. |
| `AUDITOR` | Auditor | Yayasan/Sekolah (read-only) | Akses baca penuh atas data keuangan & audit. |

---

## 6. Matriks Hak Akses

Legenda: **C**=Create, **R**=Read, **U**=Update, **D**=Delete (soft), **A**=Approve, **X**=Export, **—**=Tidak ada akses. Akses selalu dibatasi oleh cakupan tenant/sekolah melalui RLS.

| Modul / Sumber Daya | SUPER | FND_ADMIN | PRINCIPAL | FINANCE | ACCT | ADMIN | HR | TEACHER | HOMEROOM | LIBRARIAN | STUDENT | PARENT | AUDITOR |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Yayasan & Sekolah | CRUD | RU | R | R | R | R | R | — | — | — | — | — | R |
| Pengguna & Peran | CRUD | CRUD | R | — | — | RU* | RU* | — | — | — | — | — | R |
| Data Siswa | CRUD | CRUD | R | R | R | CRUD | — | R | RU | — | R(self) | R(anak) | R |
| Data Guru/Pegawai | CRUD | CRUD | R | R | R | RU | CRUD | R(self) | R(self) | — | — | — | R |
| Kelas & Jadwal | CRUD | CRUD | RA | — | — | CRUD | — | R | RU | — | R | R | R |
| Mata Pelajaran | CRUD | CRUD | R | — | — | CRUD | — | R | R | — | R | R | R |
| Presensi | CRUD | R | R | — | — | RU | — | CRU | CRUD | — | R(self) | R(anak) | R |
| Nilai & Gradebook | CRUD | R | RA | — | — | R | — | CRU | CRUD | — | R(self) | R(anak) | R |
| Rapor | CRUD | R | RA | — | — | R | — | CR | CRUA | — | R(self) | R(anak) | R |
| E-learning/Tugas/Ujian | CRUD | R | R | — | — | R | — | CRUD | CRUD | — | R+submit | R(anak) | R |
| Tagihan & Biaya | CRUD | CRUD | RA | CRUD | R | R | — | — | — | — | R(self) | R(anak) | RX |
| Pembayaran | CRUD | R | RA | CRUD | R | — | — | — | — | — | R+pay | R+pay | RX |
| Kas & Bank | CRUD | RA | R | CRUD | R | — | — | — | — | — | — | — | RX |
| Anggaran (Budget) | CRUD | CRUDA | RA | CRU | R | — | — | — | — | — | — | — | RX |
| Rekonsiliasi | CRUD | RA | R | CRUDA | R | — | — | — | — | — | — | — | RX |
| COA & Jurnal | CRUD | RA | R | R | CRUD | — | — | — | — | — | — | — | RX |
| Buku Besar & Laporan Keuangan | CRUD | RX | RX | RX | CRUDX | — | — | — | — | — | — | — | RX |
| Penggajian (Payroll) | CRUD | RA | R | R(post) | R | — | CRUDA | — | — | — | — | — | RX |
| Cuti (Leave) | CRUD | RA | RA | — | — | — | CRUDA | CR(self) | CR(self) | CR(self) | — | — | R |
| Aset & Inventaris | CRUD | CRUD | R | R | R | RU | — | — | — | — | — | — | R |
| Perpustakaan | CRUD | R | R | — | — | — | — | R | R | CRUD | R | R | R |
| Pengumuman | CRUD | CRUD | CRU | CR | — | CRU | CR | CR | CRU | CR | R | R | R |
| Pesan/Notifikasi | CRUD | CRUD | CRU | CR | — | CRU | CR | CRU | CRU | CR | R | R | R |
| Jejak Audit (Audit Log) | R | R | R | — | R | — | — | — | — | — | — | — | R |
| Pengaturan Sistem | CRUD | CRU | R | — | — | — | — | — | — | — | — | — | R |

> *`RU*` pada Pengguna & Peran untuk ADMIN/HR dibatasi hanya pada atribut non-keamanan (mis. profil), bukan penetapan peran.

Matriks ini diimplementasikan sebagai data di tabel `permissions` + `role_permissions`, **bukan** di-hardcode. RLS menegakkan cakupan baris (row scope) dan permission menegakkan cakupan aksi (action scope).

---

## 7. Kebutuhan Fungsional

Penomoran: `FR-<MODUL>-<NN>`.

### 7.1 Modul Akademik (ACA)
- **FR-ACA-01** Sistem dapat mendaftarkan, mengubah, menonaktifkan (soft delete), dan mencari data siswa beserta data wali, dokumen, dan riwayat akademik.
- **FR-ACA-02** Sistem mengelola data guru & pegawai termasuk penugasan mengajar (mapel × kelas).
- **FR-ACA-03** Sistem membentuk kelas (rombel) per tingkat per tahun ajaran dan menempatkan siswa ke kelas.
- **FR-ACA-04** Sistem mengelola mata pelajaran, KKM/kriteria, dan pemetaan kurikulum.
- **FR-ACA-05** Sistem menyusun jadwal pelajaran per kelas/guru/ruangan dengan deteksi bentrok.
- **FR-ACA-06** Sistem mencatat presensi siswa per sesi (hadir, sakit, izin, alpa, terlambat).
- **FR-ACA-07** Sistem menyediakan gradebook (komponen nilai berbobot: tugas, UH, UTS, UAS) dan menghitung nilai akhir.
- **FR-ACA-08** Sistem menghasilkan rapor (PDF) per siswa per semester, termasuk deskripsi capaian.
- **FR-ACA-09** Sistem mengelola kalender akademik & event.
- **FR-ACA-10** Sistem memproses kenaikan kelas (promotion) dan kelulusan (graduation) secara batch dengan aturan kriteria.
- **FR-ACA-11** Sistem menyediakan e-learning: materi, modul, pengumpulan tugas, dan ujian online (dengan bank soal & penilaian otomatis untuk pilihan ganda).

### 7.2 Modul Keuangan (FIN)
- **FR-FIN-01** Sistem mendefinisikan jenis biaya: SPP, uang gedung, uang kegiatan, seragam, dan biaya custom.
- **FR-FIN-02** Sistem menetapkan struktur biaya per tingkat/kelas/tahun ajaran, termasuk skema cicilan & diskon/beasiswa.
- **FR-FIN-03** Sistem men-generate tagihan (invoice) massal & individual secara terjadwal (mis. SPP bulanan).
- **FR-FIN-04** Sistem menerima pembayaran online (payment gateway) dan offline (tunai/transfer manual) dengan alokasi ke tagihan.
- **FR-FIN-05** Sistem memelihara piutang siswa (receivables) dengan aging dan pengingat otomatis.
- **FR-FIN-06** Sistem mengelola kas & rekening bank, mutasi, dan transfer antar akun.
- **FR-FIN-07** Sistem menyusun & memantau anggaran (budget vs realisasi).
- **FR-FIN-08** Sistem melakukan rekonsiliasi bank (mencocokkan mutasi bank dengan catatan internal).
- **FR-FIN-09** **Setiap** transaksi keuangan otomatis memicu pembuatan jurnal akuntansi (lihat §24).

### 7.3 Modul Akuntansi (ACC)
- **FR-ACC-01** Sistem memelihara *Chart of Accounts* (COA) hierarkis multi-level per yayasan.
- **FR-ACC-02** Sistem menghasilkan jurnal otomatis berbasis *journal template* dan jurnal manual (dengan approval).
- **FR-ACC-03** Sistem menyajikan Jurnal Umum, Buku Besar, dan Neraca Saldo (Trial Balance).
- **FR-ACC-04** Sistem menyusun Laporan Keuangan: Posisi Keuangan, Penghasilan Komprehensif, Perubahan Aset Neto, Arus Kas, dan Catatan (sesuai ISAK 35).
- **FR-ACC-05** Sistem mendukung multi-sekolah & multi-tahun-ajaran dengan konsolidasi.
- **FR-ACC-06** Sistem melakukan tutup buku periode & jurnal penutup.

### 7.4 Portal Orang Tua (PAR) & Siswa (STU)
- **FR-PAR-01..09** Lihat info siswa, presensi, nilai, rapor, pengumuman, tagihan, pembayaran online, riwayat pembayaran, notifikasi, dan pesan.
- **FR-STU-01..05** Lihat jadwal, tugas (+submit), nilai, presensi, pengumuman.

### 7.5 Modul SDM (HR)
- **FR-HR-01** Data kepegawaian, kontrak, dan dokumen.
- **FR-HR-02** Penggajian (komponen gaji, tunjangan, potongan), generate slip gaji, posting ke akuntansi.
- **FR-HR-03** Manajemen cuti (pengajuan, persetujuan, saldo).
- **FR-HR-04** Presensi pegawai (clock-in/out, integrasi mesin absensi opsional).

### 7.6 Modul Aset & Inventaris (AST)
- **FR-AST-01** Registrasi aset, kategori, lokasi, dan label.
- **FR-AST-02** Pelacakan inventaris (stok) dan transaksi keluar/masuk.
- **FR-AST-03** Pemeliharaan aset terjadwal.
- **FR-AST-04** Penyusutan aset otomatis (garis lurus/saldo menurun) + jurnal penyusutan.

### 7.7 Modul Perpustakaan (LIB)
- **FR-LIB-01** Katalog buku & eksemplar (copy) dengan barcode/ISBN.
- **FR-LIB-02** Peminjaman & pengembalian.
- **FR-LIB-03** Perhitungan denda keterlambatan (terhubung ke keuangan).

### 7.8 Modul Komunikasi (COM)
- **FR-COM-01** Notifikasi push (mobile/web).
- **FR-COM-02** Integrasi WhatsApp (template & broadcast).
- **FR-COM-03** Notifikasi email.
- **FR-COM-04** Pengumuman sekolah tersegmentasi (per sekolah/kelas/peran).

### 7.9 Lintas Modul (SYS)
- **FR-SYS-01** Multi-tenant dengan isolasi data via RLS.
- **FR-SYS-02** Audit trail untuk semua operasi tulis sensitif.
- **FR-SYS-03** Soft delete dengan kemampuan restore (peran berwenang).
- **FR-SYS-04** Penomoran dokumen otomatis (invoice, jurnal, slip) per sekolah/periode.
- **FR-SYS-05** Ekspor data (PDF/Excel/CSV) dengan watermark & kontrol akses.

---

## 8. Kebutuhan Non-Fungsional

| Kode | Kategori | Kebutuhan | Target Terukur |
|------|----------|-----------|----------------|
| NFR-01 | Performa | Waktu respons API p95 | ≤ 400 ms (operasi baca), ≤ 800 ms (tulis) |
| NFR-02 | Performa | Pemuatan halaman web (LCP) | ≤ 2,5 dtk pada 4G |
| NFR-03 | Skalabilitas | Pengguna konkuren | ≥ 5.000 tanpa degradasi |
| NFR-04 | Skalabilitas | Volume data | ≥ 100 sekolah, jutaan baris transaksi |
| NFR-05 | Ketersediaan | Uptime layanan inti | ≥ 99,9% bulanan |
| NFR-06 | Keandalan | RPO / RTO | RPO ≤ 5 menit (PITR), RTO ≤ 1 jam |
| NFR-07 | Keamanan | Enkripsi | TLS 1.2+ in-transit, AES-256 at-rest |
| NFR-08 | Keamanan | Isolasi tenant | 0 kebocoran lintas tenant (diuji otomatis) |
| NFR-09 | Privasi | Kepatuhan | UU PDP (Perlindungan Data Pribadi) Indonesia |
| NFR-10 | Auditabilitas | Cakupan audit | 100% transaksi keuangan & perubahan data sensitif |
| NFR-11 | Usability | Aksesibilitas | WCAG 2.1 AA |
| NFR-12 | Lokalisasi | Bahasa & format | Bahasa Indonesia, Rupiah (IDR), zona WIB/WITA/WIT |
| NFR-13 | Pemeliharaan | Cakupan test | ≥ 80% pada logika domain kritikal (akuntansi) |
| NFR-14 | Kompatibilitas | Browser/OS | 2 versi terakhir Chrome/Edge/Safari/Firefox; Android 9+/iOS 14+ |
| NFR-15 | Observabilitas | Telemetri | Log terstruktur, metrik, tracing, alerting |
| NFR-16 | Konsistensi Keuangan | Integritas double-entry | Total debit = total kredit pada setiap jurnal (dipaksa DB) |

---

## 9. Fitur Inti — MoSCoW

### Must Have (Wajib — MVP)
- Multi-tenant + RBAC + RLS, manajemen yayasan/sekolah/tahun ajaran.
- Manajemen siswa, guru/pegawai, kelas, mapel, jadwal.
- Presensi & gradebook & rapor dasar.
- Tagihan (SPP & biaya), pembayaran online + offline, piutang.
- Kas & bank, **mesin jurnal otomatis**, COA, buku besar, neraca saldo.
- Laporan keuangan ISAK 35 dasar.
- Portal orang tua (info, tagihan, bayar) & siswa (jadwal, nilai, presensi).
- Notifikasi (email + push) & pengumuman.
- Audit trail & soft delete.

### Should Have (Sebaiknya Ada — Fase 2)
- Penggajian & cuti & presensi pegawai (HR penuh).
- Anggaran & rekonsiliasi bank.
- E-learning, tugas, ujian online.
- Integrasi WhatsApp.
- Aset & penyusutan otomatis; perpustakaan.
- Kenaikan kelas & kelulusan batch.
- Dasbor analitik & laporan arus kas + catatan atas laporan keuangan.

### Could Have (Bisa Ada — Fase 3)
- Konsolidasi multi-sekolah lanjutan & penyajian PSAK 118 (operating/investing/financing + MPM).
- Bank management lanjutan (multi-VA, auto-reconcile via API bank).
- Modul PPDB online publik & pembayaran pendaftaran.
- AI insight (prediksi tunggakan, deteksi anomali keuangan).

### Won't Have (Belum, di luar lingkup saat ini)
- Modul transportasi/bus tracking, katering, dan poin disiplin lanjutan (dievaluasi pasca-Fase 3).
- Integrasi langsung dengan Dapodik/EMIS (disediakan via ekspor sampai API resmi stabil).

---

## 10. Perjalanan Pengguna

**Orang Tua (contoh end-to-end):**
1. Menerima undangan akun via email/WA → aktivasi → set kata sandi.
2. Login mobile → melihat dasbor anak (presensi hari ini, nilai terbaru, tagihan jatuh tempo).
3. Menerima notifikasi push "Tagihan SPP Juni telah terbit".
4. Membuka tagihan → memilih bayar online → memilih metode (VA/e-wallet/QRIS).
5. Menyelesaikan pembayaran → menerima struk digital → status tagihan = LUNAS (real-time).
6. Sistem otomatis: jurnal penerimaan kas terbentuk, piutang berkurang.
7. Melihat riwayat pembayaran & rapor saat dirilis.

**Bendahara (Keuangan):**
1. Login web → dasbor keuangan (kolektibilitas, kas masuk hari ini, tunggakan).
2. Generate tagihan SPP massal untuk bulan berjalan → review → terbitkan.
3. Catat pembayaran offline (transfer manual) → unggah bukti → alokasi ke tagihan.
4. Akhir hari: rekonsiliasi kas; akhir bulan: rekonsiliasi bank.
5. Semua langkah otomatis menulis jurnal; akuntansi tinggal mereview.

**Guru/Wali Kelas:**
1. Login → jadwal mengajar hari ini.
2. Buka sesi kelas → input presensi → simpan (real-time ke orang tua).
3. Input nilai komponen → sistem hitung nilai akhir.
4. Akhir semester: finalisasi nilai → wali kelas isi deskripsi & cetak rapor.

---

## 11. Alur Pengguna

### 11.1 Alur Pembayaran Online (ringkas)
`Login → Dashboard → Daftar Tagihan → Pilih Tagihan → Pilih Metode → Buat Transaksi GW → Bayar di Channel → Webhook Konfirmasi → Update Status + Jurnal Otomatis → Notifikasi + Struk`

### 11.2 Alur Penerbitan Tagihan Massal
`Pilih Periode + Tingkat/Kelas → Tarik Struktur Biaya → Pratinjau (jumlah siswa, nominal) → Terapkan Diskon/Beasiswa → Terbitkan → Generate Invoice + Piutang + Jurnal Pengakuan Pendapatan/Piutang → Notifikasi Wali`

### 11.3 Alur Input Nilai → Rapor
`Guru Input Komponen → Hitung Nilai Akhir → Validasi KKM → Wali Kelas Review → Kepala Sekolah Setujui → Rilis ke Portal → Cetak PDF`

### 11.4 Alur Penggajian
`HR Buat Payroll Run → Tarik Komponen Gaji per Pegawai → Hitung (gaji+tunjangan-potongan-pajak) → Review → Approve → Posting (Jurnal Beban Gaji & Utang Gaji) → Bayar (Jurnal Pelunasan) → Terbit Slip → Notifikasi`

### 11.5 Alur Otorisasi (RBAC + RLS)
`Request → Verifikasi JWT (Supabase Auth) → Ambil Klaim (roles, foundation_id, school_ids) → Cek Permission (action) → RLS Filter (row scope) → Eksekusi/Tolak → Audit Log`

---

## 12. Arsitektur Informasi

```
SIMAT
├── Dashboard (per peran)
├── Akademik
│   ├── Siswa  ├── Guru & Pegawai  ├── Kelas  ├── Mata Pelajaran
│   ├── Jadwal ├── Presensi  ├── Gradebook  ├── Rapor
│   ├── Kalender Akademik  ├── Kenaikan/Kelulusan
│   └── E-learning (Materi, Tugas, Ujian)
├── Keuangan
│   ├── Jenis & Struktur Biaya  ├── Tagihan  ├── Pembayaran
│   ├── Piutang  ├── Kas & Bank  ├── Anggaran  └── Rekonsiliasi
├── Akuntansi
│   ├── COA  ├── Jurnal (Umum/Otomatis)  ├── Buku Besar
│   ├── Neraca Saldo  ├── Laporan Keuangan  └── Tutup Buku
├── SDM
│   ├── Pegawai  ├── Penggajian  ├── Cuti  ├── Presensi  └── Slip Gaji
├── Aset & Inventaris
│   ├── Aset  ├── Inventaris  ├── Pemeliharaan  └── Penyusutan
├── Perpustakaan
│   ├── Katalog  ├── Peminjaman/Pengembalian  └── Denda
├── Komunikasi
│   ├── Pengumuman  ├── Notifikasi  ├── Pesan  └── Broadcast WA/Email
├── Portal Orang Tua  (mobile-first)
├── Portal Siswa      (mobile-first)
└── Pengaturan & Administrasi
    ├── Yayasan & Sekolah  ├── Pengguna & Peran  ├── Tahun Ajaran
    ├── Pengaturan Sistem  ├── Integrasi  └── Audit Log
```

---

## 13. Arsitektur Sistem

**Pola:** *Multi-tenant single-database* dengan isolasi baris (RLS), *Backend-as-a-Service* (Supabase), dan *thin clients* (web + mobile) yang berbicara langsung ke Supabase melalui API yang aman, ditambah **Edge Functions** untuk logika bisnis sensitif (jurnal otomatis, webhook pembayaran, generator dokumen).

```
┌──────────────────────────────────────────────────────────────────────┐
│                            KLIEN (Clients)                             │
│   Web App (React+TS+Tailwind @ Vercel)   Mobile App (React Native/Expo)│
└───────────────┬───────────────────────────────────┬───────────────────┘
                │ HTTPS / WSS (Realtime)             │
                ▼                                     ▼
┌──────────────────────────────────────────────────────────────────────┐
│                          SUPABASE PLATFORM                             │
│  ┌──────────┐ ┌───────────┐ ┌──────────┐ ┌──────────┐ ┌─────────────┐ │
│  │  Auth    │ │ PostgREST │ │ Realtime │ │ Storage  │ │Edge Functions│ │
│  │ (JWT)    │ │  (REST)   │ │ (WSS)    │ │ (S3-like)│ │ (Deno/TS)    │ │
│  └────┬─────┘ └─────┬─────┘ └────┬─────┘ └────┬─────┘ └──────┬──────┘ │
│       └─────────────┴────────────┴────────────┴──────────────┘        │
│                                │                                       │
│                     ┌──────────▼───────────┐                           │
│                     │   PostgreSQL 15+      │                           │
│                     │  - RLS Policies        │                          │
│                     │  - Triggers (Audit,    │                          │
│                     │    Jurnal Otomatis)    │                          │
│                     │  - Views/Mat. Views    │                          │
│                     │    (Laporan Keuangan)  │                          │
│                     └────────────────────────┘                         │
└───────────────┬───────────────────────────────────┬───────────────────┘
                │ Webhook                              │ Outbound
                ▼                                      ▼
   ┌────────────────────────┐          ┌────────────────────────────────┐
   │  Payment Gateway        │          │  VPS / Docker (layanan pendukung)│
   │  (Midtrans/Xendit/etc.) │          │  - Worker antrian (BullMQ)      │
   └────────────────────────┘          │  - WhatsApp Gateway             │
                                        │  - PDF Render (rapor, invoice)  │
                                        │  - Cron (penagihan, penyusutan) │
                                        │  - Observability (Prom/Grafana) │
                                        └────────────────────────────────┘
```

**Catatan arsitektur:**
- **Logika kritikal** (jurnal otomatis, validasi double-entry, posting) berada di **database (trigger + fungsi PL/pgSQL)** agar konsisten apa pun jalur masuknya, didukung Edge Functions untuk orkestrasi & integrasi eksternal.
- **VPS/Docker** menjalankan pekerjaan berdurasi panjang & terjadwal (cron penagihan SPP, penyusutan bulanan, broadcast) serta integrasi yang butuh kredensial rahasia.
- **Vercel** menyajikan frontend web (SSR/ISR) dan API edge ringan.

---

## 14. Diagram Alir (Mermaid Flowchart)

Alur "Transaksi Keuangan → Jurnal Otomatis" (jantung sistem):

```mermaid
flowchart TD
    A([Mulai: Aksi Keuangan]) --> B{Jenis Transaksi?}
    B -->|Penerbitan Tagihan| C[Buat Invoice + Item]
    B -->|Pembayaran| D[Catat Payment + Alokasi]
    B -->|Penggajian| E[Posting Payroll Run]
    B -->|Penyusutan| F[Hitung Depresiasi]
    B -->|Denda Perpustakaan| G[Buat Tagihan Denda]

    C --> H[Trigger DB: after_insert_invoice]
    D --> H
    E --> H
    F --> H
    G --> H

    H --> I{Cari Journal Template<br/>sesuai event}
    I -->|Ditemukan| J[Render baris jurnal<br/>dari template + nominal]
    I -->|Tidak ada| K[[Catat Error + Notifikasi Akuntansi]]

    J --> L{Validasi:<br/>Total Debit = Total Kredit?}
    L -->|Tidak Seimbang| M[[ROLLBACK + Audit Error]]
    L -->|Seimbang| N[Insert Journal + Journal Lines<br/>status: POSTED]
    N --> O[Update Saldo Akun<br/>account_balances]
    O --> P[Tulis Audit Log]
    P --> Q[Realtime Push ke Dashboard]
    Q --> R([Selesai])
    K --> R
    M --> R
```

---

## 15. Diagram Urutan (Mermaid Sequence Diagram)

Alur "Pembayaran Online via Payment Gateway":

```mermaid
sequenceDiagram
    autonumber
    actor P as Orang Tua (Mobile)
    participant FE as App (Expo)
    participant EF as Edge Function (create-payment)
    participant DB as PostgreSQL (Supabase)
    participant GW as Payment Gateway
    participant WH as Edge Function (webhook)

    P->>FE: Pilih tagihan & metode bayar
    FE->>EF: POST /create-payment {invoice_id, method}
    EF->>DB: Validasi invoice & saldo (RLS by parent)
    DB-->>EF: Invoice valid (amount, va kosong)
    EF->>GW: Create transaction (amount, ref=invoice_no)
    GW-->>EF: {payment_url / VA number, gw_txn_id}
    EF->>DB: Insert payment_gateway_transactions (PENDING)
    EF-->>FE: Tampilkan instruksi bayar (VA/QRIS)
    P->>GW: Lakukan pembayaran di channel bank/e-wallet
    GW-->>WH: Webhook callback (status=SETTLEMENT, signature)
    WH->>WH: Verifikasi signature & idempotency key
    WH->>DB: Update payment_gateway_transactions=PAID
    DB->>DB: Trigger: buat payment + alokasi + JURNAL OTOMATIS
    DB->>DB: Update invoice=LUNAS, receivable berkurang, saldo kas naik
    DB-->>FE: Realtime: invoice status LUNAS
    WH-->>GW: 200 OK (ack)
    DB->>P: Notifikasi push + email struk
```

---

## 16. Desain Basis Data

**Prinsip Desain:**
- **PostgreSQL 15+** pada Supabase, satu basis data multi-tenant.
- **Primary Key UUID** (`uuid` v4/v7) pada **semua** tabel (`id uuid primary key default gen_random_uuid()`).
- **Kolom audit wajib** pada setiap tabel bisnis: `created_at timestamptz not null default now()`, `updated_at timestamptz not null default now()`, `created_by uuid references profiles(id)`, `updated_by uuid references profiles(id)`.
- **Soft delete** via `deleted_at timestamptz null` + `deleted_by uuid null`; baris aktif difilter `deleted_at is null` (lihat §16.2).
- **Kolom tenant** wajib pada tabel scoped: `foundation_id uuid not null` dan, bila relevan, `school_id uuid not null` serta `academic_year_id uuid` — menjadi dasar RLS.
- **Trigger global**: `set_updated_at()` (BEFORE UPDATE), `audit_row()` (AFTER INSERT/UPDATE/DELETE) menulis ke `audit_logs`.
- **Penomoran dokumen** via tabel `document_sequences` + fungsi `next_document_number()`.
- **Uang** disimpan sebagai `numeric(18,2)` (IDR), tidak pernah `float`.
- **Enum** diimplementasikan sebagai PostgreSQL `enum` atau tabel referensi + `check`.

### 16.1 Konvensi Penamaan
- Tabel: `snake_case`, jamak (`students`, `journal_lines`).
- Kolom FK: `<entitas>_id` (`school_id`, `student_id`).
- Indeks: `idx_<tabel>_<kolom>`; unik: `uq_<tabel>_<kolom>`.
- Fungsi: `fn_<aksi>`; trigger: `trg_<tabel>_<event>`.

### 16.2 Strategi Soft Delete
- Setiap tabel bisnis memiliki `deleted_at`/`deleted_by`.
- **View aktif** `*_active` (atau filter standar di query layer) hanya menampilkan `deleted_at is null`.
- **RLS** menyertakan klausa `deleted_at is null` untuk peran non-admin; peran berwenang (`*_ADMIN`, `AUDITOR`) dapat melihat data terhapus.
- **Restore** mengatur `deleted_at = null` dan menulis audit `RESTORE`.
- **Hard delete** hanya melalui job retensi terkontrol (mis. >7 tahun, sesuai kebijakan arsip & pajak), tidak dari UI.

### 16.3 Kelompok Tabel (Skema Logis)
Total **> 100 tabel** terbagi dalam 13 domain: Tenancy & Identity, People, Academic Structure, Attendance & Assessment, E-Learning, Finance (Billing & Cash), Payment Gateway, Accounting, HR & Payroll, Asset & Inventory, Library, Communication, System & Audit. Rincian pada §18.

---

## 17. Diagram ER (Mermaid ER Diagram)

Diagram berikut menyajikan **inti** model data (tenancy, people, academic, finance, accounting). Tabel pendukung lain dijelaskan di §18.

```mermaid
erDiagram
    FOUNDATIONS ||--o{ SCHOOLS : memiliki
    FOUNDATIONS ||--o{ ACADEMIC_YEARS : menetapkan
    FOUNDATIONS ||--o{ CHART_OF_ACCOUNTS : memiliki
    SCHOOLS ||--o{ CLASSES : menyelenggarakan
    ACADEMIC_YEARS ||--o{ SEMESTERS : terdiri
    ACADEMIC_YEARS ||--o{ CLASSES : berlaku_pada

    PROFILES ||--o{ USER_ROLES : memiliki
    ROLES ||--o{ USER_ROLES : ditetapkan
    ROLES ||--o{ ROLE_PERMISSIONS : punya
    PERMISSIONS ||--o{ ROLE_PERMISSIONS : tergabung
    PROFILES ||--o{ USER_SCHOOL_ACCESS : diberi_akses
    SCHOOLS ||--o{ USER_SCHOOL_ACCESS : mencakup

    STUDENTS ||--o{ STUDENT_GUARDIANS : terhubung
    GUARDIANS ||--o{ STUDENT_GUARDIANS : merupakan
    STUDENTS ||--o{ CLASS_MEMBERS : terdaftar
    CLASSES ||--o{ CLASS_MEMBERS : berisi
    CLASSES ||--o{ CLASS_SUBJECTS : mengajarkan
    SUBJECTS ||--o{ CLASS_SUBJECTS : dipetakan
    TEACHERS ||--o{ CLASS_SUBJECTS : mengampu
    CLASS_SUBJECTS ||--o{ SCHEDULES : dijadwalkan

    CLASS_SUBJECTS ||--o{ ATTENDANCE_SESSIONS : memicu
    ATTENDANCE_SESSIONS ||--o{ STUDENT_ATTENDANCES : merekam
    STUDENTS ||--o{ STUDENT_ATTENDANCES : hadir
    CLASS_SUBJECTS ||--o{ ASSESSMENTS : menilai
    ASSESSMENTS ||--o{ GRADES : menghasilkan
    STUDENTS ||--o{ GRADES : memperoleh
    STUDENTS ||--o{ REPORT_CARDS : menerima

    FEE_CATEGORIES ||--o{ FEE_STRUCTURE_ITEMS : dikategorikan
    FEE_STRUCTURES ||--o{ FEE_STRUCTURE_ITEMS : merinci
    FEE_STRUCTURES ||--o{ INVOICES : mendasari
    STUDENTS ||--o{ INVOICES : ditagih
    INVOICES ||--o{ INVOICE_ITEMS : terdiri
    INVOICES ||--o{ PAYMENT_ALLOCATIONS : dialokasi
    PAYMENTS ||--o{ PAYMENT_ALLOCATIONS : membayar
    INVOICES ||--o{ RECEIVABLES : menimbulkan
    PAYMENTS }o--|| CASH_BANK_ACCOUNTS : masuk_ke

    PAYMENTS ||--o{ JOURNALS : memicu
    INVOICES ||--o{ JOURNALS : memicu
    JOURNAL_TEMPLATES ||--o{ JOURNALS : mendasari
    JOURNALS ||--o{ JOURNAL_LINES : terdiri
    CHART_OF_ACCOUNTS ||--o{ JOURNAL_LINES : didebit_kredit
    CHART_OF_ACCOUNTS ||--o{ ACCOUNT_BALANCES : menyimpan
    ACCOUNTING_PERIODS ||--o{ JOURNALS : mencatat

    FOUNDATIONS {
        uuid id PK
        text name
        text npwp
        timestamptz created_at
        timestamptz deleted_at
    }
    SCHOOLS {
        uuid id PK
        uuid foundation_id FK
        text name
        text level
        timestamptz deleted_at
    }
    STUDENTS {
        uuid id PK
        uuid foundation_id FK
        uuid school_id FK
        text nis
        text full_name
        timestamptz deleted_at
    }
    INVOICES {
        uuid id PK
        uuid school_id FK
        uuid student_id FK
        text invoice_no
        numeric total_amount
        text status
    }
    PAYMENTS {
        uuid id PK
        uuid invoice_id FK
        numeric amount
        text method
        text status
    }
    JOURNALS {
        uuid id PK
        uuid school_id FK
        uuid period_id FK
        text journal_no
        text source_type
        uuid source_id
        text status
    }
    JOURNAL_LINES {
        uuid id PK
        uuid journal_id FK
        uuid account_id FK
        numeric debit
        numeric credit
    }
    CHART_OF_ACCOUNTS {
        uuid id PK
        uuid foundation_id FK
        text code
        text name
        text type
        uuid parent_id FK
    }
```

---

## 18. Tabel Basis Data Terperinci

> Konvensi berlaku untuk **semua** tabel kecuali tabel teknis murni: kolom `id uuid PK`, `created_at`, `updated_at`, `created_by`, `updated_by`, `deleted_at`, `deleted_by`. Tabel ber-tenant menyertakan `foundation_id` dan (bila relevan) `school_id`, `academic_year_id`. Demi keringkasan, kolom konvensi tidak diulang di setiap baris di bawah, tetapi **wajib ada**.

### A. Tenancy & Identity
| # | Tabel | Kolom Kunci (selain konvensi) | Relasi |
|---|-------|-------------------------------|--------|
| 1 | `foundations` | `name`, `legal_name`, `npwp`, `address`, `logo_path`, `settings jsonb` | induk semua tenant |
| 2 | `schools` | `foundation_id`, `name`, `npsn`, `level (TK/SD/SMP/SMA/SMK)`, `address`, `principal_id` | `foundation_id→foundations` |
| 3 | `academic_years` | `foundation_id`, `name (2026/2027)`, `start_date`, `end_date`, `is_active` | `→foundations` |
| 4 | `semesters` | `academic_year_id`, `name (Ganjil/Genap)`, `start_date`, `end_date`, `is_active` | `→academic_years` |
| 5 | `profiles` | `id (=auth.users.id)`, `full_name`, `email`, `phone`, `avatar_path`, `status`, `foundation_id` | 1-1 `auth.users` |
| 6 | `roles` | `code (unik)`, `name`, `description`, `is_system` | M-N `permissions` |
| 7 | `permissions` | `code (unik, mis. invoice.create)`, `module`, `action`, `description` | — |
| 8 | `role_permissions` | `role_id`, `permission_id` | join `roles`×`permissions` |
| 9 | `user_roles` | `profile_id`, `role_id`, `scope (foundation/school)` | join `profiles`×`roles` |
| 10 | `user_school_access` | `profile_id`, `school_id`, `is_default` | join `profiles`×`schools` |

### B. People (Master Data)
| # | Tabel | Kolom Kunci | Relasi |
|---|-------|-------------|--------|
| 11 | `students` | `school_id`, `nis`, `nisn`, `full_name`, `gender`, `birth_date`, `birth_place`, `address`, `status (active/graduated/transferred)`, `photo_path`, `entry_year` | `→schools` |
| 12 | `guardians` | `full_name`, `relationship (ayah/ibu/wali)`, `phone`, `email`, `occupation`, `nik`, `linked_profile_id` | opsional `→profiles` |
| 13 | `student_guardians` | `student_id`, `guardian_id`, `is_primary`, `is_payer` | join siswa×wali |
| 14 | `teachers` | `school_id`, `employee_id`, `nip`, `specialization`, `is_homeroom` | `→employees`, `→schools` |
| 15 | `employees` | `foundation_id`, `school_id`, `nik`, `full_name`, `position_id`, `department_id`, `join_date`, `employment_status`, `bank_account_no` | `→positions`,`→departments` |
| 16 | `departments` | `foundation_id`, `name`, `code` | `→foundations` |
| 17 | `job_positions` | `foundation_id`, `name`, `level`, `base_salary_ref` | `→foundations` |

### C. Academic Structure
| # | Tabel | Kolom Kunci | Relasi |
|---|-------|-------------|--------|
| 18 | `grade_levels` | `school_id`, `name (Kelas 1..12)`, `sequence` | `→schools` |
| 19 | `classes` | `school_id`, `academic_year_id`, `grade_level_id`, `name (6A)`, `homeroom_teacher_id`, `capacity` | `→grade_levels`,`→teachers` |
| 20 | `class_members` | `class_id`, `student_id`, `roll_number`, `status` | join kelas×siswa |
| 21 | `subjects` | `school_id`, `code`, `name`, `kkm`, `curriculum` | `→schools` |
| 22 | `class_subjects` | `class_id`, `subject_id`, `teacher_id`, `semester_id`, `hours_per_week` | join kelas×mapel×guru |
| 23 | `rooms` | `school_id`, `name`, `capacity`, `type` | `→schools` |
| 24 | `schedules` | `class_subject_id`, `room_id`, `day_of_week`, `start_time`, `end_time` | `→class_subjects`,`→rooms` |
| 25 | `academic_calendars` | `school_id`, `academic_year_id`, `name` | `→academic_years` |
| 26 | `calendar_events` | `calendar_id`, `title`, `type (libur/ujian/event)`, `start_date`, `end_date` | `→academic_calendars` |

### D. Attendance & Assessment
| # | Tabel | Kolom Kunci | Relasi |
|---|-------|-------------|--------|
| 27 | `attendance_sessions` | `class_subject_id`, `schedule_id`, `session_date`, `topic`, `opened_by` | `→class_subjects` |
| 28 | `student_attendances` | `session_id`, `student_id`, `status (H/S/I/A/T)`, `note` | `→attendance_sessions`,`→students` |
| 29 | `assessment_types` | `school_id`, `name (Tugas/UH/UTS/UAS)`, `default_weight` | `→schools` |
| 30 | `assessments` | `class_subject_id`, `assessment_type_id`, `title`, `max_score`, `weight`, `date` | `→class_subjects` |
| 31 | `grades` | `assessment_id`, `student_id`, `score`, `is_remedial` | `→assessments`,`→students` |
| 32 | `gradebook_settings` | `class_subject_id`, `weighting jsonb`, `rounding_rule` | `→class_subjects` |
| 33 | `report_cards` | `student_id`, `semester_id`, `class_id`, `rank`, `total_score`, `homeroom_note`, `status`, `pdf_path`, `released_at` | `→students`,`→semesters` |
| 34 | `report_card_lines` | `report_card_id`, `subject_id`, `final_score`, `predicate`, `description` | `→report_cards` |
| 35 | `promotions` | `student_id`, `from_class_id`, `to_class_id`, `academic_year_id`, `decision (naik/tinggal)` | `→students` |
| 36 | `graduations` | `student_id`, `academic_year_id`, `status`, `certificate_no`, `gpa` | `→students` |

### E. E-Learning
| # | Tabel | Kolom Kunci | Relasi |
|---|-------|-------------|--------|
| 37 | `courses` | `class_subject_id`, `title`, `description`, `is_published` | `→class_subjects` |
| 38 | `course_modules` | `course_id`, `title`, `sequence` | `→courses` |
| 39 | `course_materials` | `module_id`, `type (file/video/link)`, `title`, `file_path`, `url` | `→course_modules` |
| 40 | `assignments` | `course_id`, `title`, `instructions`, `due_at`, `max_score`, `attachment_path` | `→courses` |
| 41 | `assignment_submissions` | `assignment_id`, `student_id`, `submitted_at`, `file_path`, `score`, `feedback` | `→assignments`,`→students` |
| 42 | `exams` | `class_subject_id`, `title`, `type`, `start_at`, `end_at`, `duration_min`, `is_published` | `→class_subjects` |
| 43 | `exam_questions` | `exam_id`, `type (mc/essay)`, `question`, `options jsonb`, `answer_key`, `score` | `→exams` |
| 44 | `exam_attempts` | `exam_id`, `student_id`, `started_at`, `submitted_at`, `total_score`, `status` | `→exams`,`→students` |
| 45 | `exam_answers` | `attempt_id`, `question_id`, `answer`, `score`, `is_correct` | `→exam_attempts` |

### F. Finance — Billing & Cash
| # | Tabel | Kolom Kunci | Relasi |
|---|-------|-------------|--------|
| 46 | `fee_categories` | `foundation_id`, `code`, `name (SPP/Gedung/Kegiatan/Seragam/Custom)`, `is_recurring`, `revenue_account_id` | `→chart_of_accounts` |
| 47 | `fee_structures` | `school_id`, `academic_year_id`, `grade_level_id`, `name`, `is_active` | `→academic_years` |
| 48 | `fee_structure_items` | `fee_structure_id`, `fee_category_id`, `amount`, `billing_cycle (bulanan/sekali)`, `due_day` | `→fee_categories` |
| 49 | `invoices` | `school_id`, `student_id`, `invoice_no`, `period (YYYY-MM)`, `issue_date`, `due_date`, `total_amount`, `paid_amount`, `status (DRAFT/ISSUED/PARTIAL/PAID/VOID/OVERDUE)`, `discount_amount` | `→students` |
| 50 | `invoice_items` | `invoice_id`, `fee_category_id`, `description`, `amount`, `discount` | `→invoices`,`→fee_categories` |
| 51 | `payments` | `school_id`, `payment_no`, `student_id`, `amount`, `method (cash/transfer/gateway)`, `paid_at`, `cash_bank_account_id`, `status`, `proof_path` | `→cash_bank_accounts` |
| 52 | `payment_allocations` | `payment_id`, `invoice_id`, `allocated_amount` | join payment×invoice |
| 53 | `receivables` | `student_id`, `invoice_id`, `outstanding_amount`, `aging_bucket`, `status` | `→invoices` |
| 54 | `cash_bank_accounts` | `school_id`, `type (cash/bank)`, `name`, `bank_name`, `account_no`, `coa_account_id`, `opening_balance`, `current_balance` | `→chart_of_accounts` |
| 55 | `cash_bank_transactions` | `account_id`, `txn_no`, `direction (in/out)`, `amount`, `txn_date`, `category`, `reference`, `journal_id` | `→cash_bank_accounts`,`→journals` |
| 56 | `budgets` | `school_id`, `academic_year_id`, `name`, `status` | `→academic_years` |
| 57 | `budget_lines` | `budget_id`, `coa_account_id`, `planned_amount`, `period` | `→chart_of_accounts` |
| 58 | `bank_reconciliations` | `cash_bank_account_id`, `statement_date`, `statement_balance`, `book_balance`, `status` | `→cash_bank_accounts` |
| 59 | `bank_reconciliation_lines` | `reconciliation_id`, `cash_bank_transaction_id`, `is_matched`, `note` | `→bank_reconciliations` |

### G. Payment Gateway
| # | Tabel | Kolom Kunci | Relasi |
|---|-------|-------------|--------|
| 60 | `payment_gateway_configs` | `foundation_id`, `provider (midtrans/xendit)`, `mode (sandbox/prod)`, `credentials jsonb (terenkripsi)`, `is_active` | `→foundations` |
| 61 | `payment_gateway_transactions` | `payment_id`, `provider`, `gw_txn_id`, `channel (VA/QRIS/ewallet)`, `amount`, `status (PENDING/PAID/EXPIRED/FAILED)`, `va_number`, `expires_at`, `raw_response jsonb` | `→payments` |
| 62 | `payment_callbacks` | `gw_transaction_id`, `event`, `signature`, `idempotency_key (unik)`, `payload jsonb`, `processed_at` | `→payment_gateway_transactions` |

### H. Accounting
| # | Tabel | Kolom Kunci | Relasi |
|---|-------|-------------|--------|
| 63 | `fiscal_years` | `foundation_id`, `year`, `start_date`, `end_date`, `status (open/closed)` | `→foundations` |
| 64 | `accounting_periods` | `fiscal_year_id`, `period_no (1..12)`, `start_date`, `end_date`, `status (open/closed/locked)` | `→fiscal_years` |
| 65 | `chart_of_accounts` | `foundation_id`, `code`, `name`, `type (ASSET/LIABILITY/NET_ASSET/REVENUE/EXPENSE)`, `normal_balance (D/C)`, `parent_id`, `level`, `is_postable`, `net_asset_restriction (with/without/null)` | self-FK `parent_id` |
| 66 | `journal_templates` | `foundation_id`, `event_code (invoice.issued, payment.received, payroll.posted, ...)`, `name`, `description`, `is_active` | `→foundations` |
| 67 | `journal_template_lines` | `template_id`, `sequence`, `account_id (atau placeholder dinamis)`, `dc (debit/credit)`, `amount_source (param key)` | `→journal_templates`,`→chart_of_accounts` |
| 68 | `journals` | `school_id`, `period_id`, `journal_no`, `journal_date`, `source_type (invoice/payment/payroll/manual/depreciation)`, `source_id`, `description`, `status (DRAFT/POSTED/REVERSED)`, `reversed_by_journal_id`, `posted_at`, `posted_by` | `→accounting_periods` |
| 69 | `journal_lines` | `journal_id`, `account_id`, `debit numeric(18,2)`, `credit numeric(18,2)`, `description`, `cost_center (school_id)` | `→journals`,`→chart_of_accounts` |
| 70 | `account_balances` | `account_id`, `period_id`, `school_id`, `opening_debit`, `opening_credit`, `period_debit`, `period_credit`, `closing_balance` | `→chart_of_accounts`,`→accounting_periods` |
| 71 | `closing_entries` | `period_id`, `journal_id`, `type (closing/opening)`, `executed_at` | `→accounting_periods`,`→journals` |

### I. HR & Payroll
| # | Tabel | Kolom Kunci | Relasi |
|---|-------|-------------|--------|
| 72 | `salary_components` | `foundation_id`, `code`, `name`, `type (earning/deduction)`, `is_taxable`, `coa_account_id` | `→chart_of_accounts` |
| 73 | `employee_salary_structures` | `employee_id`, `salary_component_id`, `amount`, `effective_date` | join pegawai×komponen |
| 74 | `payroll_runs` | `foundation_id`, `school_id`, `period (YYYY-MM)`, `status (DRAFT/APPROVED/POSTED/PAID)`, `total_amount`, `journal_id` | `→journals` |
| 75 | `payroll_items` | `payroll_run_id`, `employee_id`, `gross`, `total_deduction`, `net`, `slip_path` | `→payroll_runs`,`→employees` |
| 76 | `payroll_item_details` | `payroll_item_id`, `salary_component_id`, `amount` | `→salary_components` |
| 77 | `salary_slips` | `payroll_item_id`, `slip_no`, `issued_at`, `pdf_path` | 1-1 `payroll_items` |
| 78 | `leave_types` | `foundation_id`, `name`, `max_days_per_year`, `is_paid` | `→foundations` |
| 79 | `leave_requests` | `employee_id`, `leave_type_id`, `start_date`, `end_date`, `days`, `reason`, `status (pending/approved/rejected)`, `approved_by` | `→leave_types`,`→employees` |
| 80 | `employee_attendances` | `employee_id`, `att_date`, `clock_in`, `clock_out`, `status`, `source (manual/device)` | `→employees` |

### J. Asset & Inventory
| # | Tabel | Kolom Kunci | Relasi |
|---|-------|-------------|--------|
| 81 | `asset_categories` | `foundation_id`, `name`, `useful_life_months`, `depreciation_method`, `asset_account_id`, `accum_depr_account_id`, `expense_account_id` | `→chart_of_accounts` |
| 82 | `assets` | `school_id`, `asset_categories_id`, `asset_tag`, `name`, `acquisition_date`, `acquisition_cost`, `salvage_value`, `location`, `status`, `book_value` | `→asset_categories` |
| 83 | `asset_maintenances` | `asset_id`, `scheduled_date`, `done_date`, `cost`, `vendor`, `notes` | `→assets` |
| 84 | `asset_depreciations` | `asset_id`, `period_id`, `depreciation_amount`, `accumulated`, `book_value`, `journal_id` | `→assets`,`→journals` |
| 85 | `inventory_locations` | `school_id`, `name`, `code` | `→schools` |
| 86 | `inventory_items` | `school_id`, `sku`, `name`, `unit`, `quantity`, `reorder_level`, `unit_cost`, `location_id` | `→inventory_locations` |
| 87 | `inventory_transactions` | `inventory_item_id`, `direction (in/out)`, `quantity`, `unit_cost`, `reference`, `txn_date` | `→inventory_items` |

### K. Library
| # | Tabel | Kolom Kunci | Relasi |
|---|-------|-------------|--------|
| 88 | `book_categories` | `school_id`, `name`, `ddc_code` | `→schools` |
| 89 | `books` | `school_id`, `book_categories_id`, `isbn`, `title`, `author`, `publisher`, `year`, `cover_path` | `→book_categories` |
| 90 | `book_copies` | `book_id`, `barcode`, `status (available/borrowed/lost)`, `shelf` | `→books` |
| 91 | `library_members` | `school_id`, `member_type (student/employee)`, `member_ref_id`, `card_no`, `status` | polymorphic ke students/employees |
| 92 | `book_loans` | `book_copy_id`, `member_id`, `borrowed_at`, `due_at`, `returned_at`, `status` | `→book_copies`,`→library_members` |
| 93 | `library_fines` | `book_loan_id`, `amount`, `paid`, `invoice_id` | `→book_loans`,`→invoices` |

### L. Communication
| # | Tabel | Kolom Kunci | Relasi |
|---|-------|-------------|--------|
| 94 | `announcements` | `school_id`, `title`, `body`, `audience jsonb (roles/classes)`, `publish_at`, `expire_at`, `is_published` | `→schools` |
| 95 | `notifications` | `recipient_profile_id`, `type`, `title`, `body`, `data jsonb`, `read_at`, `channel` | `→profiles` |
| 96 | `notification_templates` | `foundation_id`, `code`, `channel (push/email/wa)`, `subject`, `body_template`, `variables jsonb` | `→foundations` |
| 97 | `message_threads` | `school_id`, `subject`, `participants jsonb` | `→schools` |
| 98 | `messages` | `thread_id`, `sender_profile_id`, `body`, `attachment_path`, `read_by jsonb` | `→message_threads` |
| 99 | `device_tokens` | `profile_id`, `platform (ios/android/web)`, `token`, `is_active` | `→profiles` |
| 100 | `whatsapp_logs` | `recipient`, `template_code`, `payload jsonb`, `status`, `provider_msg_id`, `sent_at` | — |
| 101 | `email_logs` | `recipient`, `subject`, `template_code`, `status`, `provider_msg_id`, `sent_at` | — |

### M. System & Audit
| # | Tabel | Kolom Kunci | Relasi |
|---|-------|-------------|--------|
| 102 | `audit_logs` | `actor_profile_id`, `action (INSERT/UPDATE/DELETE/RESTORE/LOGIN)`, `table_name`, `record_id`, `old_data jsonb`, `new_data jsonb`, `ip_address`, `user_agent`, `occurred_at`, `foundation_id`, `school_id` | `→profiles` |
| 103 | `activity_logs` | `actor_profile_id`, `event`, `context jsonb`, `occurred_at` | `→profiles` |
| 104 | `settings` | `foundation_id`, `scope (foundation/school)`, `school_id`, `key`, `value jsonb` | `→foundations` |
| 105 | `attachments` | `owner_table`, `owner_id`, `file_path`, `mime_type`, `size_bytes`, `uploaded_by` | polymorphic |
| 106 | `document_sequences` | `foundation_id`, `school_id`, `doc_type (invoice/journal/payment/slip)`, `period`, `prefix`, `last_number` | `→schools` |
| 107 | `integration_configs` | `foundation_id`, `provider (whatsapp/email/gateway)`, `config jsonb (terenkripsi)`, `is_active` | `→foundations` |

> **Total: 107 tabel bisnis** (memenuhi syarat minimum 50). Tabel sistem Supabase (`auth.users`, `storage.objects`) berada di skema terpisah dan direferensikan, bukan dimodifikasi.

### 18.1 Penjelasan Relasi Utama
- **Tenancy berjenjang:** `foundations (1) → schools (N) → classes (N) → class_members (N) → students`. Setiap tabel transaksional membawa `foundation_id` (dan `school_id`) untuk RLS.
- **Identitas & akses:** `profiles` 1-1 dengan `auth.users`. Akses ditentukan oleh `user_roles` (peran) + `role_permissions` (aksi) + `user_school_access` (cakupan sekolah).
- **Akademik:** `class_subjects` adalah tabel pivot inti yang menyatukan kelas, mapel, guru, dan semester; menjadi sumber bagi `schedules`, `attendance_sessions`, `assessments`, dan `courses`.
- **Keuangan → Akuntansi:** `invoices`/`payments`/`payroll_runs`/`asset_depreciations`/`library_fines` semuanya menyimpan `journal_id` atau memicu trigger yang membuat `journals` + `journal_lines`. Inilah yang menjamin **setiap transaksi keuangan memiliki jurnal**.
- **COA self-referencing:** `chart_of_accounts.parent_id` membentuk hierarki; `account_balances` meng-agregasi per periode untuk mempercepat pelaporan.
- **Polymorphism terkontrol:** `attachments`, `library_members`, dan `audit_logs` menggunakan pasangan `(owner_table, owner_id)` / `(table_name, record_id)` agar fleksibel namun tetap dapat di-index.

---

## 19. Desain API

### 19.1 Pendekatan
- **Auto-generated REST** via **PostgREST** (Supabase) untuk operasi CRUD dasar — keamanan ditegakkan oleh **RLS**, bukan oleh layer API.
- **Edge Functions (Deno/TypeScript)** untuk operasi yang memerlukan logika/secret: pembuatan transaksi gateway, verifikasi webhook, generator PDF, broadcast, posting payroll, tutup buku.
- **RPC (PostgreSQL functions via `rpc()`)** untuk operasi transaksional kompleks atomik (mis. `fn_issue_invoices_batch`, `fn_post_journal`, `fn_allocate_payment`).
- **Realtime channels** untuk perubahan status (tagihan, presensi, notifikasi).

### 19.2 Konvensi
- Base: `https://<project>.supabase.co/rest/v1/` dan `/functions/v1/`.
- Auth: header `Authorization: Bearer <JWT>` + `apikey`.
- Versi Edge Functions: prefix `/v1/`.
- Format error seragam: `{ "error": { "code", "message", "details" } }`.
- Idempotency: header `Idempotency-Key` untuk operasi pembayaran.
- Pagination: `?limit=&offset=` + `Range` header (PostgREST) atau keyset.

### 19.3 Endpoint Inti (Contoh)
| Method | Path | Deskripsi | Auth |
|--------|------|-----------|------|
| GET | `/rest/v1/students?school_id=eq.<id>` | List siswa (terfilter RLS) | RBAC |
| POST | `/rest/v1/students` | Tambah siswa | `student.create` |
| PATCH | `/rest/v1/students?id=eq.<id>` | Ubah siswa | `student.update` |
| POST | `/functions/v1/issue-invoices` | Generate tagihan massal | `invoice.create` |
| POST | `/functions/v1/create-payment` | Mulai pembayaran gateway | `payment.create` |
| POST | `/functions/v1/payment-webhook` | Callback gateway (publik, signed) | Signature |
| POST | `/rpc/fn_post_journal` | Posting jurnal manual | `journal.post` |
| GET | `/functions/v1/reports/trial-balance?period=<id>` | Neraca saldo | `report.read` |
| GET | `/functions/v1/reports/financial-position` | Laporan posisi keuangan (ISAK 35) | `report.read` |
| POST | `/functions/v1/payroll/post` | Posting payroll run | `payroll.post` |
| POST | `/functions/v1/notifications/broadcast` | Broadcast WA/email/push | `announcement.create` |

### 19.4 Kontrak Contoh — Create Payment
```http
POST /functions/v1/create-payment
Authorization: Bearer <JWT>
Idempotency-Key: 7e2a...-uuid

{
  "invoice_id": "uuid",
  "method": "VA_BCA",
  "channel": "virtual_account"
}
```
```jsonc
// 200 OK
{
  "payment_id": "uuid",
  "gateway": "midtrans",
  "va_number": "8808xxxxxxxx",
  "amount": 750000.00,
  "expires_at": "2026-06-12T23:59:59+07:00",
  "status": "PENDING"
}
```

---

## 20. Strategi Autentikasi

- **Supabase Auth** sebagai *identity provider* (email+password, magic link, OTP WA/SMS opsional, OAuth Google untuk staf).
- **JWT** berisi klaim standar + **custom claims** via *Auth Hook*: `foundation_id`, `roles[]`, `school_ids[]`, `default_school_id`. Klaim ini dipakai RLS & otorisasi tanpa query tambahan.
- **MFA/2FA** (TOTP) wajib untuk peran sensitif: `SUPERADMIN`, `FOUNDATION_ADMIN`, `FINANCE`, `ACCOUNTING`, `HR`.
- **Session**: access token JWT pendek (≤ 1 jam) + refresh token rotatif; revoke saat logout/role berubah.
- **Provisioning akun**: admin mengundang pengguna → email aktivasi → set password → profil dibuat di `profiles` via trigger `handle_new_user`.
- **Orang tua & siswa**: akun dibuat oleh sekolah, ditautkan ke `guardians`/`students`; login mobile dengan email/no. HP.
- **Password policy**: min 10 karakter, cek breach (HaveIBeenPwned k-anon opsional), rate-limit login, lockout sementara.

---

## 21. Strategi Otorisasi

Dua lapis: **Action scope (RBAC)** dan **Row scope (RLS)**.

1. **RBAC (aksi):** Setiap operasi dipetakan ke `permission.code` (mis. `invoice.create`). Peran memiliki himpunan permission via `role_permissions`. Pemeriksaan dilakukan di Edge Functions/RPC (`has_permission(uid, 'invoice.create')`) dan di UI (untuk menyembunyikan kontrol).
2. **RLS (baris):** Kebijakan PostgreSQL menyaring baris berdasar klaim JWT (`foundation_id`, `school_ids`). Bahkan jika permission lolos, pengguna hanya melihat baris dalam cakupannya.
3. **Prinsip:** *deny-by-default*. Tanpa kebijakan yang mengizinkan, akses ditolak.
4. **Scope dinamis:** `user_school_access` menentukan sekolah yang boleh diakses; `FOUNDATION_ADMIN` mendapat semua sekolah dalam yayasan.
5. **Pemisahan tugas (SoD):** Pembuat tagihan ≠ penyetuju; pembuat jurnal manual ≠ poster; ditegakkan via permission + status workflow.

Helper SQL kunci:
```sql
create or replace function auth.foundation_id() returns uuid
  language sql stable as $$ select (auth.jwt() ->> 'foundation_id')::uuid $$;

create or replace function auth.has_school(p_school uuid) returns boolean
  language sql stable as $$
  select (auth.jwt() -> 'school_ids') ? p_school::text
      or (auth.jwt() ->> 'is_foundation_admin')::boolean $$;

create or replace function auth.has_permission(p_code text) returns boolean
  language sql stable as $$
  select exists (
    select 1 from user_roles ur
    join role_permissions rp on rp.role_id = ur.role_id
    join permissions pm on pm.id = rp.permission_id
    where ur.profile_id = auth.uid() and pm.code = p_code
  ) $$;
```

---

## 22. Strategi Supabase Row Level Security

- **RLS `ENABLE` + `FORCE`** pada **semua** tabel bisnis. Tidak ada tabel ber-data tenant tanpa policy.
- **Pola kebijakan baku** per tabel scoped:
```sql
alter table invoices enable row level security;
alter table invoices force row level security;

-- SELECT: dalam yayasan & sekolah yang diizinkan, dan belum terhapus
create policy invoices_select on invoices for select using (
  foundation_id = auth.foundation_id()
  and auth.has_school(school_id)
  and (deleted_at is null or auth.has_permission('audit.read'))
);

-- INSERT: punya izin & sekolah valid
create policy invoices_insert on invoices for insert with check (
  foundation_id = auth.foundation_id()
  and auth.has_school(school_id)
  and auth.has_permission('invoice.create')
);

-- UPDATE: izin update & masih dalam scope
create policy invoices_update on invoices for update using (
  foundation_id = auth.foundation_id() and auth.has_school(school_id)
  and auth.has_permission('invoice.update')
) with check ( foundation_id = auth.foundation_id() );
```
- **Portal Orang Tua/Siswa:** kebijakan khusus berbasis relasi, mis. orang tua hanya melihat data anaknya:
```sql
create policy invoices_parent_select on invoices for select using (
  exists (
    select 1 from student_guardians sg
    join guardians g on g.id = sg.guardian_id
    where sg.student_id = invoices.student_id
      and g.linked_profile_id = auth.uid()
  )
);
```
- **Service role** (Edge Functions tepercaya) memakai `service_role` key yang **bypass RLS** — hanya untuk operasi sistem (webhook, posting jurnal) dengan validasi eksplisit di kode.
- **Pengujian RLS otomatis:** suite test menyamar sebagai berbagai peran/tenant dan memastikan **0 kebocoran** lintas tenant (NFR-08).
- **Storage RLS:** policy pada `storage.objects` membatasi akses berkas (rapor, bukti bayar) berdasar path ber-tenant `foundation/<id>/school/<id>/...`.

---

## 23. Desain Jejak Audit

- **Cakupan:** semua INSERT/UPDATE/DELETE/RESTORE pada tabel sensitif (keuangan, akuntansi, nilai, pengguna/peran), serta event auth (LOGIN/LOGOUT/MFA).
- **Mekanisme:** trigger `trg_<table>_audit` memanggil fungsi generik `fn_audit_row()` yang menulis ke `audit_logs` dengan `old_data`/`new_data` (jsonb), aktor (`auth.uid()`), `ip_address`, `user_agent` (dari header yang diteruskan), dan konteks tenant.
- **Immutability:** `audit_logs` **append-only** — tanpa policy UPDATE/DELETE; hanya SELECT bagi peran berwenang. Retensi minimal 7 tahun.
- **Integritas:** opsi *hash chaining* (`prev_hash`, `row_hash`) untuk mendeteksi gangguan pada log audit keuangan.
- **Korelasi:** setiap permintaan membawa `request_id`; disimpan di `activity_logs` & log aplikasi untuk penelusuran lintas layer.
- **Tampilan:** halaman "Audit Trail" dengan filter (aktor, tabel, rentang waktu, record), ekspor terkontrol, dan diff visual old→new.

```sql
create or replace function fn_audit_row() returns trigger
language plpgsql security definer as $$
begin
  insert into audit_logs(actor_profile_id, action, table_name, record_id,
    old_data, new_data, foundation_id, occurred_at)
  values (auth.uid(), tg_op, tg_table_name,
    coalesce(new.id, old.id),
    case when tg_op in ('UPDATE','DELETE') then to_jsonb(old) end,
    case when tg_op in ('INSERT','UPDATE') then to_jsonb(new) end,
    coalesce(new.foundation_id, old.foundation_id), now());
  return coalesce(new, old);
end $$;
```

---

## 24. Desain Mesin Akuntansi

Mesin akuntansi adalah komponen paling kritikal. Prinsipnya: **setiap peristiwa keuangan (financial event) menghasilkan jurnal double-entry yang seimbang, otomatis, atomik, dan tidak dapat diubah setelah POSTED.**

### 24.1 Komponen
1. **Event Sources** — tabel transaksional (`invoices`, `payments`, `payroll_runs`, `asset_depreciations`, `library_fines`, `cash_bank_transactions`) menerbitkan *event* (mis. `invoice.issued`, `payment.received`).
2. **Journal Templates** — `journal_templates` + `journal_template_lines` mendefinisikan baris debit/kredit untuk setiap `event_code`, dengan akun bisa statis (mapping COA) atau dinamis (mis. akun pendapatan dari `fee_categories.revenue_account_id`).
3. **Posting Engine** — fungsi `fn_post_journal_from_event(event_code, source_type, source_id, params jsonb)`:
   - Mengambil template aktif untuk `event_code`.
   - Mengisi nominal dari `params` (amount, tax, discount).
   - Menyusun `journal_lines`.
   - **Memvalidasi `sum(debit) = sum(credit)`** (jika tidak seimbang → exception → ROLLBACK).
   - Menulis `journals` (status POSTED) + `journal_lines`, lalu memutakhirkan `account_balances`.
4. **Triggers** — `AFTER INSERT/UPDATE` pada tabel sumber memanggil posting engine dalam transaksi yang sama → konsistensi terjamin.
5. **Reversal** — koreksi tidak menghapus jurnal; membuat **jurnal pembalik** (`status REVERSED`, `reversed_by_journal_id`).

### 24.2 Aturan Integritas (dipaksa di DB)
- `CHECK (debit >= 0 AND credit >= 0 AND NOT (debit > 0 AND credit > 0))` pada `journal_lines`.
- Constraint level jurnal (deferred trigger): total debit = total kredit.
- Jurnal pada periode `closed/locked` ditolak (`accounting_periods.status`).
- Hanya akun `is_postable = true` boleh menerima posting.
- `journal_no` unik per sekolah/periode via `document_sequences`.

### 24.3 Contoh Pemetaan Jurnal Otomatis
| Event | Debit | Kredit |
|-------|-------|--------|
| `invoice.issued` (pengakuan tagihan SPP) | Piutang Siswa (ASSET) | Pendapatan SPP / *Pendapatan diterima di muka* (REVENUE/LIABILITY) |
| `payment.received` (tunai/VA) | Kas/Bank (ASSET) | Piutang Siswa (ASSET) |
| `payment.gateway_fee` | Beban Administrasi Bank (EXPENSE) | Kas/Bank (ASSET) |
| `payroll.posted` | Beban Gaji (EXPENSE) | Utang Gaji (LIABILITY) |
| `payroll.paid` | Utang Gaji (LIABILITY) | Kas/Bank (ASSET) |
| `asset.depreciation` | Beban Penyusutan (EXPENSE) | Akumulasi Penyusutan (CONTRA-ASSET) |
| `library.fine_issued` | Piutang Denda (ASSET) | Pendapatan Denda (REVENUE) |

```sql
-- Inti posting engine (disederhanakan)
create or replace function fn_post_journal_from_event(
  p_event text, p_source_type text, p_source_id uuid,
  p_school uuid, p_period uuid, p_params jsonb)
returns uuid language plpgsql security definer as $$
declare v_journal uuid; v_debit numeric; v_credit numeric;
begin
  insert into journals(school_id, period_id, journal_no, journal_date,
      source_type, source_id, description, status, posted_at, posted_by)
  values (p_school, p_period, next_document_number(p_school,'journal'),
      now(), p_source_type, p_source_id, p_event, 'POSTED', now(), auth.uid())
  returning id into v_journal;

  insert into journal_lines(journal_id, account_id, debit, credit, description)
  select v_journal, l.account_id,
         case when l.dc='debit'  then (p_params->>l.amount_source)::numeric else 0 end,
         case when l.dc='credit' then (p_params->>l.amount_source)::numeric else 0 end,
         p_event
  from journal_template_lines l
  join journal_templates t on t.id = l.template_id
  where t.event_code = p_event and t.is_active;

  select sum(debit), sum(credit) into v_debit, v_credit
  from journal_lines where journal_id = v_journal;

  if coalesce(v_debit,0) <> coalesce(v_credit,0) then
    raise exception 'Jurnal tidak seimbang: D=% C=%', v_debit, v_credit;
  end if;

  perform fn_refresh_account_balances(p_period, p_school);
  return v_journal;
end $$;
```

---

## 25. Desain Pelaporan Keuangan

### 25.1 Laporan yang Dihasilkan
1. **Jurnal Umum** (General Journal) — daftar semua jurnal per periode.
2. **Buku Besar** (General Ledger) — mutasi per akun, saldo berjalan.
3. **Neraca Saldo** (Trial Balance) — saldo debit/kredit semua akun.
4. **Laporan Posisi Keuangan** (Statement of Financial Position / Neraca).
5. **Laporan Penghasilan Komprehensif** (Statement of Comprehensive Income).
6. **Laporan Perubahan Aset Neto** (Statement of Changes in Net Assets) — khas ISAK 35.
7. **Laporan Arus Kas** (Cash Flow Statement) — metode langsung/tidak langsung.
8. **Catatan atas Laporan Keuangan** (Notes to Financial Statements).
9. **Anggaran vs Realisasi** dan **Aging Piutang**.

### 25.2 Mekanisme
- **Materialized views** & **fungsi agregasi** atas `journal_lines` + `chart_of_accounts` + `account_balances` untuk performa.
- **Mapping pos laporan** via atribut COA: `type`, `report_section`, `net_asset_restriction`.
- **Multi-dimensi:** filter per sekolah, per periode/tahun ajaran; **konsolidasi** menjumlahkan lintas sekolah dalam yayasan (eliminasi transaksi antar-unit bila ada).
- **Komparatif:** dua periode berdampingan (tahun berjalan vs tahun lalu), wajib ISAK 35.
- **Ekspor:** PDF (resmi, berkop & tanda tangan), Excel (analisis), dengan jejak siapa/kapan mencetak.
- **Drill-down:** dari pos laporan → akun → jurnal → transaksi sumber (invoice/payment).

### 25.3 Pengendalian
- Laporan hanya final setelah periode `closed`. Sebelum itu ditandai "DRAFT (belum tutup buku)".
- Angka selalu rekonsiliasi: Trial Balance harus balance; total aset = liabilitas + aset neto.

---

## 26. Pemetaan ISAK 35

**ISAK 35 — "Penyajian Laporan Keuangan Entitas Berorientasi Nonlaba"** (DSAK IAI, efektif 1 Januari 2020). Sebagai **yayasan pendidikan nonlaba**, entitas menyajikan laporan keuangan sesuai ISAK 35.

### 26.1 Komponen Laporan Keuangan (ISAK 35) → Implementasi Sistem
| Komponen ISAK 35 | Implementasi di SIMAT |
|------------------|------------------------|
| Laporan Posisi Keuangan | Generator dari `account_balances` (Aset, Liabilitas, **Aset Neto**) |
| Laporan Penghasilan Komprehensif | Agregasi pendapatan & beban per klasifikasi |
| Laporan Perubahan Aset Neto | Mutasi aset neto **tanpa pembatasan** & **dengan pembatasan** |
| Laporan Arus Kas | Dari `cash_bank_transactions` + klasifikasi aktivitas |
| Catatan atas Laporan Keuangan | Modul `notes` + pengungkapan kebijakan akuntansi |

### 26.2 Klasifikasi Aset Neto
ISAK 35 mengganti istilah lama (terikat/tidak terikat) dengan:
- **Aset Neto Tanpa Pembatasan dari Pemberi Sumber Daya** (*without donor restrictions*).
- **Aset Neto Dengan Pembatasan dari Pemberi Sumber Daya** (*with donor restrictions*).

Diimplementasikan via kolom `chart_of_accounts.net_asset_restriction (with/without)` pada akun bertipe `NET_ASSET`, dan penandaan sumber dana pada pendapatan (mis. donasi/wakaf terikat). Laporan Perubahan Aset Neto menampilkan kedua kolom + total.

### 26.3 Penyesuaian Terminologi
ISAK 35 mengizinkan penyesuaian deskripsi pos. Sistem menyediakan **label laporan yang dapat dikonfigurasi** per yayasan (mis. "Penghasilan" vs "Pendapatan", "Aset Neto" vs "Ekuitas") tanpa mengubah struktur COA.

### 26.4 Struktur COA Selaras ISAK 35
```
1-0000 ASET
  1-1000 Aset Lancar (Kas, Bank, Piutang Siswa, Persediaan)
  1-2000 Aset Tidak Lancar (Aset Tetap, Akum. Penyusutan)
2-0000 LIABILITAS
  2-1000 Liabilitas Jangka Pendek (Utang Gaji, Pendapatan Diterima di Muka)
3-0000 ASET NETO
  3-1000 Aset Neto Tanpa Pembatasan
  3-2000 Aset Neto Dengan Pembatasan
4-0000 PENGHASILAN (SPP, Uang Gedung, Donasi, dll.)
5-0000 BEBAN (Gaji, Operasional, Penyusutan, dll.)
```

> **Catatan kepatuhan:** Penyajian akhir wajib direview oleh akuntan/konsultan bersertifikat dan diselaraskan dengan terbitan DSAK-IAI terkini sebelum digunakan untuk pelaporan resmi/audit.

---

## 27. Pemetaan PSAK 118

**PSAK 118 — "Penyajian dan Pengungkapan dalam Laporan Keuangan"** (disahkan DSAK IAI 28 Mei 2025, **efektif 1 Januari 2027**, menggantikan PSAK 201, mengadopsi **IFRS 18**). PSAK 118 berfokus pada **penyajian & pengungkapan** (bukan pengakuan/pengukuran) dan terutama relevan bagi entitas berorientasi laba; sistem menyiapkan strukturnya agar yayasan/unit usaha komersial (mis. koperasi/usaha sekolah) maupun penyajian internal dapat mematuhinya saat berlaku.

### 27.1 Perubahan Utama PSAK 118 → Implementasi
| Ketentuan PSAK 118 | Implementasi di SIMAT |
|--------------------|------------------------|
| Klasifikasi laba rugi ke **3 kategori**: Operasi, Investasi, Pendanaan | Atribut `chart_of_accounts.pnl_category (operating/investing/financing)`; laporan laba rugi dikelompokkan otomatis |
| Subtotal baku (mis. *operating profit*) | Subtotal terdefinisi pada generator laporan |
| **Management-defined Performance Measures (MPM)** | Modul "Ukuran Kinerja" + pengungkapan rekonsiliasi MPM ke subtotal PSAK |
| Prinsip **agregasi & disagregasi** (roles of primary statements vs notes) | Konfigurasi tingkat agregasi pos + pemecahan rincian di Catatan |
| Pengungkapan yang ditingkatkan | Template Catatan mengikuti struktur PSAK 118 |

### 27.2 Strategi Adopsi Bertahap
- **Sekarang–2026:** Yayasan nonlaba memakai **ISAK 35** sebagai kerangka utama (§26). Sistem sudah menyimpan atribut `pnl_category` agar siap.
- **Mulai 1 Jan 2027:** Untuk entitas/unit berorientasi laba di bawah yayasan, aktifkan penyajian PSAK 118 (kategori operasi/investasi/pendanaan + MPM). ISAK 35 tetap untuk entitas nonlaba.
- Sistem mendukung **dua mode penyajian** yang dapat dipilih per entitas pelapor.

### 27.3 Pemetaan Kategori (Contoh untuk Unit Usaha)
| Kategori PSAK 118 | Contoh Akun |
|-------------------|-------------|
| **Operasi** | Pendapatan jasa pendidikan, beban gaji, beban operasional |
| **Investasi** | Pendapatan bunga deposito, keuntungan pelepasan aset |
| **Pendanaan** | Beban bunga pinjaman, biaya pendanaan |

> **Catatan kepatuhan:** Karena PSAK 118 baru efektif 1 Januari 2027 dan ketentuannya bersifat otoritatif, peta jalan implementasi penyajian PSAK 118 harus diverifikasi dengan standar final DSAK-IAI dan auditor sebelum produksi.

---

## 28. Integrasi Payment Gateway

- **Provider:** abstraksi multi-provider (Midtrans/Xendit/Doku) via antarmuka `PaymentProvider` agar dapat berganti tanpa mengubah domain.
- **Channel:** Virtual Account (BCA/BNI/BRI/Mandiri/Permata), QRIS, e-wallet (GoPay/OVO/Dana/ShopeePay), kartu kredit, retail (Alfamart/Indomaret).
- **Alur (lihat §15):** `create-payment` Edge Function membuat transaksi → klien membayar → **webhook** mengonfirmasi.
- **Keamanan webhook:** verifikasi **signature** provider, **idempotency key** (`payment_callbacks.idempotency_key` unik) untuk mencegah double-processing, validasi nominal & status.
- **Konsistensi:** webhook → update `payment_gateway_transactions` → trigger membuat `payments` + alokasi + **jurnal otomatis** dalam satu transaksi.
- **Biaya gateway** dicatat sebagai beban administrasi (jurnal terpisah).
- **Rekonsiliasi gateway:** job harian menarik settlement report provider dan mencocokkan dengan transaksi internal.
- **Kedaluwarsa & retry:** VA/QRIS punya `expires_at`; status `EXPIRED` membatalkan transaksi pending; retry aman karena idempotent.
- **Kredensial** disimpan terenkripsi (`payment_gateway_configs.credentials`, KMS/secret manager), tidak pernah di klien.

---

## 29. Arsitektur Notifikasi

```mermaid
flowchart LR
    EV[Event Domain<br/>invoice.issued / grade.released / payment.paid] --> Q[(Notification Queue<br/>BullMQ @ VPS)]
    Q --> R{Router by<br/>template + preference}
    R -->|push| FCM[FCM/APNs]
    R -->|email| MAIL[Email Provider<br/>Resend/SES]
    R -->|wa| WA[WhatsApp Business API]
    R -->|in-app| RT[Supabase Realtime]
    FCM --> D[Device]
    MAIL --> D
    WA --> D
    RT --> D
    FCM -.status.-> LOG[(notifications / *_logs)]
    MAIL -.status.-> LOG
    WA -.status.-> LOG
```

- **Channel:** Push (FCM/APNs via `device_tokens`), Email, WhatsApp (template terdaftar), In-App/Realtime.
- **Template engine:** `notification_templates` dengan variabel (`{{student_name}}`, `{{amount}}`, `{{due_date}}`).
- **Preferensi pengguna:** opt-in/out per kategori & channel.
- **Pemicu:** event domain (tagihan terbit, jatuh tempo H-3, pembayaran sukses, nilai/rapor dirilis, pengumuman, persetujuan cuti).
- **Antrian & retry:** worker di VPS (Docker) memproses dengan *exponential backoff*; status & kegagalan dicatat di `whatsapp_logs`/`email_logs`/`notifications`.
- **Broadcast:** segmentasi audiens (sekolah/kelas/peran) dengan throttling agar tidak melanggar rate-limit provider.

---

## 30. Analitik Dasbor

Dasbor berbeda per peran (didukung RLS), dibangun dari views agregat & materialized views yang di-refresh terjadwal.

| Peran | Widget Utama |
|-------|--------------|
| **Pengurus Yayasan** | Konsolidasi keuangan multi-sekolah, posisi kas, kolektibilitas, tren pendapatan, jumlah siswa per unit |
| **Kepala Sekolah** | Kehadiran harian, rata-rata nilai, tunggakan unit, kegiatan akademik |
| **Keuangan** | Kas masuk hari ini, aging piutang, tagihan jatuh tempo, status rekonsiliasi |
| **Akuntansi** | Status tutup buku, jurnal belum seimbang (alert), ringkasan neraca, anggaran vs realisasi |
| **HR** | Headcount, biaya gaji, cuti pending, presensi pegawai |
| **Guru/Wali Kelas** | Kelas hari ini, presensi belum diisi, tugas menunggu penilaian |
| **Orang Tua** | Tagihan, kehadiran anak, nilai terbaru, pengumuman |
| **Siswa** | Jadwal, tugas mendekati tenggat, nilai |

- **Teknik:** materialized views (`mv_collectibility`, `mv_cashflow_daily`, `mv_attendance_summary`) di-refresh via cron; KPI realtime via Realtime channels.
- **Visualisasi:** grafik (Recharts), kartu KPI, tabel drill-down, ekspor.
- **Filter:** periode, sekolah, tahun ajaran, kelas.

---

## 31. Kebutuhan Keamanan

- **Enkripsi:** TLS 1.2+ (in-transit), AES-256 (at-rest, disediakan Supabase/disk VPS terenkripsi). Secret di secret manager, tidak di repo.
- **Isolasi tenant:** RLS `FORCE` + pengujian kebocoran otomatis (NFR-08).
- **AuthN/AuthZ:** Supabase Auth + JWT custom claims, MFA peran sensitif, RBAC granular, *deny-by-default*.
- **Pemisahan tugas (SoD)** & **approval workflow** pada keuangan/akuntansi/payroll.
- **Proteksi aplikasi:** validasi input (Zod), proteksi XSS/CSRF, rate-limiting, CORS ketat, CSP header, sanitasi unggahan (tipe/ukuran/AV scan).
- **Manajemen rahasia & rotasi kunci**; pemisahan key `anon` vs `service_role` (service hanya di server).
- **Audit & immutability** (§23); **hash chaining** untuk log keuangan.
- **Privasi:** kepatuhan **UU PDP**; minimisasi data; *data subject rights* (akses/koreksi/hapus sesuai retensi); masking data sensitif (NIK) di UI non-berwenang.
- **Hardening infrastruktur:** VPS dengan firewall, fail2ban, akses SSH key-only, patch rutin, container non-root, image scanning.
- **Pengujian keamanan:** SAST/dependency scanning di CI, *penetration test* berkala, review RLS tiap rilis skema.
- **Manajemen rentan & insiden:** prosedur disclosure, SLA patch, runbook insiden.

---

## 32. Strategi Pencadangan

- **Database (Supabase/Postgres):**
  - **PITR (Point-In-Time Recovery)** aktif → RPO ≤ 5 menit (NFR-06).
  - **Snapshot harian** + **dump logikal harian** (`pg_dump`) disimpan ke object storage terpisah (region berbeda).
  - **Retensi:** harian 30 hari, mingguan 12 minggu, bulanan 12 bulan, tahunan 7 tahun (kepatuhan arsip/pajak).
- **Storage (berkas):** replikasi & versioning bucket; backup berkala ke storage sekunder.
- **Konfigurasi & secret:** Infrastructure-as-Code (Terraform) + secret di vault dengan backup terenkripsi.
- **Enkripsi backup** AES-256; akses backup dibatasi & diaudit.
- **Uji restore terjadwal** (minimal triwulanan) untuk memvalidasi integritas backup — backup yang tak pernah diuji = tidak ada backup.
- **Pemisahan kredensial backup** dari kredensial produksi (mencegah ransomware menghapus backup).

---

## 33. Rencana Pemulihan Bencana

- **Tujuan:** **RTO ≤ 1 jam**, **RPO ≤ 5 menit**.
- **Skenario & respons:**
  | Skenario | Mitigasi/Pemulihan |
  |----------|--------------------|
  | Korupsi data / kesalahan operasional | PITR ke titik sebelum insiden |
  | Kegagalan region Supabase | Restore ke project/region cadangan dari dump + storage replika |
  | Kegagalan VPS | Re-deploy container dari image (IaC) ke host baru; worker stateless |
  | Kompromi keamanan | Rotasi semua kredensial, isolasi, restore bersih, audit forensik |
  | Kegagalan provider pembayaran | Failover ke provider alternatif (abstraksi `PaymentProvider`) |
- **Runbook DR** terdokumentasi: urutan pemulihan (DB → storage → backend → frontend), penanggung jawab, kontak vendor.
- **Komunikasi krisis:** status page & template notifikasi ke pemangku kepentingan.
- **Latihan DR (game day)** minimal 2x/tahun; hasil dicatat & runbook diperbarui.

---

## 34. Strategi Skalabilitas

- **Database:** indeks tepat (FK, kolom filter RLS `foundation_id`/`school_id`), **partisi** tabel besar (`audit_logs`, `journal_lines`, `notifications`) per waktu/tenant, connection pooling (PgBouncer/Supavisor), read replica untuk laporan berat.
- **Pelaporan:** materialized views + pra-agregasi `account_balances` agar laporan O(akun) bukan O(jurnal).
- **Aplikasi:** frontend stateless di Vercel (auto-scale, CDN, ISR); Edge Functions auto-scale; worker VPS dapat *scale-out* horizontal di belakang antrian.
- **Caching:** CDN aset, cache query non-sensitif, cache klaim auth.
- **Asinkron:** pekerjaan berat (PDF massal, broadcast, posting batch) lewat antrian, bukan request sinkron.
- **Multi-tenant scaling:** mulai single-DB shared; jalur upgrade ke **schema/DB terpisah** untuk tenant sangat besar bila diperlukan (arsitektur sudah memisahkan via `foundation_id`).
- **Pengujian beban** rutin terhadap NFR-03/04 sebelum peak (PPDB, awal semester, jatuh tempo SPP).

---

## 35. Pemantauan & Logging

- **Log terstruktur (JSON)** dengan `request_id`, `actor`, `tenant`, level; dikumpulkan terpusat (mis. Grafana Loki/ELK).
- **Metrik:** latensi API, error rate, throughput, kedalaman antrian, keberhasilan pembayaran, lag refresh MV, koneksi DB (Prometheus + Grafana).
- **Tracing** lintas Edge Function → DB → worker (OpenTelemetry).
- **Alerting** (PagerDuty/Telegram/Email) untuk: error rate naik, **jurnal tidak seimbang**, webhook gagal, kapasitas DB, sertifikat hampir kedaluwarsa, backup gagal, refresh MV gagal.
- **Health checks & uptime monitor** eksternal untuk endpoint kritikal.
- **Dashboard SRE:** SLO/uptime, anggaran error, kinerja query teratas.
- **Audit & security logging** (§23) terpisah dari log operasional, immutable.

---

## 36. Ruang Lingkup MVP

**Tujuan MVP:** satu yayasan dengan beberapa sekolah dapat menjalankan **akademik dasar + keuangan + akuntansi otomatis + portal orang tua** secara end-to-end.

**Termasuk (Must Have):**
- Multi-tenant, RBAC, RLS, manajemen yayasan/sekolah/tahun ajaran/pengguna.
- Master data: siswa, guru/pegawai, kelas, mapel, jadwal.
- Presensi siswa, gradebook, rapor dasar (PDF).
- Jenis & struktur biaya, tagihan (SPP), pembayaran online (1 provider) + offline, piutang.
- Kas & bank, **mesin jurnal otomatis**, COA, jurnal umum, buku besar, neraca saldo.
- Laporan posisi keuangan & penghasilan komprehensif dasar (ISAK 35).
- Portal orang tua (info, tagihan, bayar, riwayat) & portal siswa (jadwal, nilai, presensi).
- Notifikasi email + push; pengumuman.
- Audit trail & soft delete.

**Tidak termasuk MVP (fase berikutnya):** payroll penuh, e-learning/ujian online, perpustakaan, aset & penyusutan, rekonsiliasi bank lanjutan, WhatsApp, konsolidasi & PSAK 118 lanjutan, analitik lanjutan.

---

## 37. Peta Jalan Fase 1

**Tema: Fondasi & MVP (≈ Bulan 1–4)**

- **Sprint 0 — Fondasi:** repo, CI/CD, environment, skema inti (tenancy & identity), Auth + custom claims, kerangka RLS, design system (Tailwind), komponen dasar.
- **Sprint 1 — Master Akademik:** siswa, guru/pegawai, kelas, mapel, jadwal; impor data.
- **Sprint 2 — KBM Dasar:** presensi, gradebook, rapor PDF.
- **Sprint 3 — Keuangan Inti:** jenis & struktur biaya, tagihan massal SPP, piutang.
- **Sprint 4 — Akuntansi Otomatis:** COA, journal templates, posting engine, kas/bank, jurnal umum, buku besar, neraca saldo.
- **Sprint 5 — Pembayaran & Portal:** integrasi 1 payment gateway, pembayaran online/offline, portal orang tua & siswa, notifikasi email/push.
- **Sprint 6 — Pelaporan ISAK 35 & Hardening:** laporan posisi keuangan & penghasilan komprehensif, audit trail, RLS test, security review, UAT, go-live pilot 1 yayasan.

**Exit criteria Fase 1:** transaksi keuangan end-to-end menghasilkan jurnal benar & seimbang; laporan keuangan dasar tervalidasi akuntan; 0 kebocoran lintas tenant.

---

## 38. Peta Jalan Fase 2

**Tema: Modul Inti Lengkap & Operasional (≈ Bulan 5–8)**

- **HR & Payroll:** komponen gaji, payroll run, slip gaji, posting jurnal, cuti, presensi pegawai.
- **Keuangan Lanjutan:** anggaran (budget vs realisasi), rekonsiliasi bank, biaya custom & cicilan, beasiswa/diskon.
- **Akuntansi Lengkap:** laporan perubahan aset neto, arus kas, catatan atas laporan keuangan, tutup buku & jurnal penutup, konsolidasi multi-sekolah dasar.
- **E-learning:** materi, tugas + pengumpulan, ujian online (pilihan ganda auto-grade).
- **Komunikasi:** integrasi WhatsApp, broadcast tersegmentasi, template.
- **Aset & Perpustakaan:** registrasi aset, penyusutan otomatis + jurnal; katalog, peminjaman/pengembalian, denda → tagihan.
- **Kenaikan kelas & kelulusan** batch.
- **Dasbor analitik** per peran + materialized views.

**Exit criteria Fase 2:** seluruh modul "Should Have" operasional; laporan keuangan ISAK 35 lengkap (5 komponen); payroll posting akurat.

---

## 39. Peta Jalan Fase 3

**Tema: Enterprise, Kepatuhan Lanjutan & Skala (≈ Bulan 9–12)**

- **PSAK 118:** mode penyajian operasi/investasi/pendanaan + MPM + pengungkapan, dual-mode dengan ISAK 35; kesiapan efektif 1 Jan 2027.
- **Konsolidasi lanjutan:** eliminasi antar-unit, laporan konsolidasi yayasan penuh, multi-mata-uang (jika ada unit internasional).
- **Bank management lanjutan:** integrasi API bank, auto-reconcile, multi-VA, cash pooling.
- **PPDB online publik:** pendaftaran, seleksi, pembayaran pendaftaran.
- **Skalabilitas:** partisi tabel besar, read replica laporan, optimasi beban puncak.
- **Observability & SRE:** SLO, tracing penuh, game day DR.
- **Mobile lengkap:** paritas fitur portal di aplikasi Expo, offline-first untuk presensi guru.
- **Hardening & sertifikasi keamanan**, audit eksternal.

**Exit criteria Fase 3:** siap melayani puluhan sekolah, laporan konsolidasi & PSAK 118 tersedia, lulus pentest & uji DR.

---

## 40. Pengembangan Masa Depan

- **AI/ML:** prediksi risiko tunggakan (early warning), deteksi anomali transaksi keuangan, rekomendasi intervensi akademik, asisten chatbot orang tua, *auto-grading* esai.
- **Integrasi pemerintah:** sinkronisasi Dapodik/EMIS saat API resmi stabil; pelaporan pajak (e-Bupot/e-Faktur untuk unit usaha).
- **Modul tambahan:** transportasi & pelacakan bus, katering/kantin cashless (kartu siswa), poin disiplin & konseling (BK), manajemen ekstrakurikuler & prestasi, alumni & donasi/wakaf.
- **Pembayaran:** dompet sekolah (saldo siswa), *direct debit*, cicilan terintegrasi fintech.
- **Pelaporan lanjutan:** OLAP/data warehouse, *self-service BI*, benchmarking antar unit.
- **Platform:** marketplace plugin, API publik ber-dokumentasi (OpenAPI) untuk integrasi pihak ketiga, *white-label* multi-yayasan.
- **Aksesibilitas & inklusi:** multi-bahasa (Inggris/Arab), mode luring lebih luas, dukungan disabilitas.

---

> **Akhir Dokumen PRD.** Dokumen ini bersifat hidup (living document) dan akan diperbarui mengikuti keputusan produk, perubahan standar akuntansi (ISAK 35 / PSAK 118), dan umpan balik implementasi. Setiap perubahan dicatat dalam riwayat versi & disetujui pemilik dokumen.
