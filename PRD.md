# PRD: Sistem Absensi Karyawan

| | |
|---|---|
| **Versi** | 0.1 (draf) |
| **Tanggal** | Desember 2026 |
| **Status** | Prototipe demo berjalan, backend belum dibangun |
| **Pemilik produk** | _(isi nama)_ |

## 1. Ringkasan

Sistem absensi berbasis web/HP untuk perusahaan distributor dengan **1 Head Office dan 11 gudang** (sekitar **700 karyawan**). Karyawan absen masuk dan pulang dengan validasi lokasi (GPS) dan selfie. HR memantau kehadiran, mengelola data karyawan, dan menyetujui cuti. Sistem dirancang modular agar dapat berkembang menjadi HRIS (lembur, payroll, pajak, BPJS).

Dokumen ini menjelaskan kebutuhan produk, apa yang sudah ada di prototipe, dan apa yang masih harus dibangun.

## 2. Latar belakang dan tujuan

**Masalah**
- Pencatatan kehadiran di 12 lokasi belum terpusat dan sulit direkap.
- Sulit memastikan karyawan benar-benar absen di lokasi kerja.
- Rekap bulanan untuk kebutuhan payroll memakan waktu.

**Tujuan**
1. Absensi terpusat untuk semua lokasi dengan data yang sama dan real-time.
2. Validasi lokasi dan waktu dilakukan server agar sulit dicurangi.
3. Rekap kehadiran bulanan siap pakai untuk payroll.
4. Fondasi yang bisa ditambah modul HRIS tanpa dibangun ulang.

**Indikator keberhasilan (usulan, perlu disepakati)**
- Seluruh karyawan aktif terdaftar dan dapat login.
- Proses absen selesai dalam hitungan detik dalam kondisi sinyal normal.
- Rekap bulanan dapat dibuat HR tanpa input manual ulang.
- Jumlah koreksi absen manual oleh HR menurun dibanding proses sebelumnya.

## 3. Pengguna dan peran

| Peran | Kebutuhan utama |
|---|---|
| **Karyawan** | Absen masuk/pulang, melihat riwayat, mengajukan cuti/izin/sakit, membaca pengumuman |
| **Atasan / kepala gudang** | Melihat kehadiran anak buah, menyetujui cuti _(belum ada di prototipe)_ |
| **Admin cabang** | Mengelola karyawan dan laporan cabangnya _(belum ada di prototipe)_ |
| **HR pusat** | Semua cabang: data karyawan, pengaturan lokasi dan jam kerja, rekap, persetujuan, pengumuman |
| **Finance** _(kelak)_ | Data gaji dan payroll |
| **Super admin / IT** _(kelak)_ | Konfigurasi sistem, tanpa akses data gaji |

## 4. Ruang lingkup

**Termasuk (Fase 1 dan 2):** absensi, data karyawan, cuti/izin/sakit, pengumuman, rekap, shift dan lembur.

**Tidak termasuk untuk saat ini:** payroll, PPh 21, BPJS, reimbursement, penilaian kinerja (masuk Fase 3).

## 5. Kebutuhan fungsional

Kolom **Prototipe** menunjukkan status di versi demo: ✅ sudah ada, 🔶 sebagian, ⬜ belum.

### 5.1 Autentikasi

| ID | Kebutuhan | Prototipe |
|---|---|---|
| FR-1 | Login dengan NIK dan PIN | ✅ (demo, belum aman) |
| FR-2 | Akun nonaktif tidak dapat login, riwayatnya tetap tersimpan | ✅ |
| FR-3 | PIN disimpan sebagai hash; pembatasan percobaan login | ⬜ |
| FR-4 | Satu akun terikat satu perangkat; ganti perangkat butuh persetujuan HR | ⬜ |
| FR-5 | Karyawan dapat mengganti PIN sendiri; HR dapat mereset | ⬜ |

### 5.2 Absensi

| ID | Kebutuhan | Prototipe |
|---|---|---|
| FR-10 | Clock in dan Clock out dari HP | ✅ |
| FR-11 | Validasi lokasi: absen hanya diterima dalam radius salah satu lokasi (HO atau gudang) | ✅ (dihitung di HP) |
| FR-12 | Lokasi dan jarak dicatat; cabang tempat absen tersimpan otomatis | ✅ |
| FR-13 | Selfie wajib saat absen (dapat diatur) | ✅ |
| FR-14 | Perhitungan keterlambatan berdasarkan jam masuk dan toleransi | ✅ |
| FR-15 | Layar konfirmasi setelah absen (jam, lokasi, status terlambat/tepat waktu) | ✅ |
| FR-16 | Waktu dan validasi lokasi dilakukan di server, bukan di HP | ⬜ |
| FR-17 | Satu clock in per jadwal; clock out hanya setelah clock in | 🔶 |
| FR-18 | Koreksi absen oleh HR dengan alasan dan jejak audit | ⬜ |
| FR-19 | Penandaan otomatis untuk pola mencurigakan (lokasi identik berulang, akurasi GPS buruk) | ⬜ |

### 5.3 Riwayat dan beranda karyawan

| ID | Kebutuhan | Prototipe |
|---|---|---|
| FR-20 | Beranda: sapaan, kartu jadwal, tombol Clock in/out, status hari ini | ✅ |
| FR-21 | Menu cepat (Cuti, Daftar Kehadiran, Lembur, Slip Gaji, dll.) | 🔶 (sebagian placeholder) |
| FR-22 | Riwayat kehadiran 31 hari terakhir | ✅ |
| FR-23 | Pengumuman di beranda | ✅ |

### 5.4 Cuti, izin, sakit

| ID | Kebutuhan | Prototipe |
|---|---|---|
| FR-30 | Karyawan mengajukan cuti/izin/sakit (jenis, tanggal, alasan) | ✅ |
| FR-31 | HR menyetujui atau menolak | ✅ |
| FR-32 | Persetujuan oleh atasan langsung | ⬜ |
| FR-33 | Lampiran (misalnya surat dokter) | ⬜ |
| FR-34 | Saldo cuti tahunan | ⬜ |
| FR-35 | Notifikasi status pengajuan | ⬜ |

### 5.5 Data karyawan

| ID | Kebutuhan | Prototipe |
|---|---|---|
| FR-40 | Tambah, ubah, nonaktifkan karyawan (NIK, nama, jabatan, departemen, cabang, HP, PIN, peran) | ✅ |
| FR-41 | Impor massal dari CSV, dengan laporan baris yang dilewati | ✅ |
| FR-42 | Pencarian karyawan | ✅ |
| FR-43 | Atasan langsung per karyawan | ⬜ |
| FR-44 | Kolom data HRIS (NPWP, PTKP, BPJS, rekening, gaji) di tabel terpisah dan terkunci | ⬜ |

### 5.6 Admin dan laporan

| ID | Kebutuhan | Prototipe |
|---|---|---|
| FR-50 | Dashboard harian: hadir, terlambat, cuti/izin, sudah pulang, ringkasan per cabang | ✅ |
| FR-51 | Filter per cabang | ✅ |
| FR-52 | Rekap bulanan (hadir, terlambat, menit terlambat, cuti) dan ekspor CSV | ✅ |
| FR-53 | Pengaturan lokasi (nama, koordinat, radius) untuk HO dan 11 gudang | ✅ |
| FR-54 | Pengaturan jam masuk, jam pulang, toleransi, wajib selfie | ✅ |
| FR-55 | Pembuatan dan penghapusan pengumuman | ✅ |
| FR-56 | Admin dan atasan hanya melihat cabang atau anak buahnya | ⬜ |
| FR-57 | Daftar karyawan yang belum absen hari ini | ⬜ |

### 5.7 Fase berikutnya

| ID | Kebutuhan | Fase |
|---|---|---|
| FR-60 | Shift dan jadwal per karyawan atau gudang, termasuk shift malam | 2 |
| FR-61 | Pengajuan dan persetujuan lembur | 2 |
| FR-62 | Notifikasi (persetujuan, pengingat absen) | 2 |
| FR-63 | Payroll: komponen gaji, potongan, slip gaji | 3 |
| FR-64 | PPh 21 dan BPJS Kesehatan/Ketenagakerjaan | 3 |
| FR-65 | Reimbursement dan pinjaman karyawan | 3 |
| FR-66 | Pengenalan wajah dan liveness (opsional) | Ditentukan kemudian |

## 6. Aturan bisnis

- Absen diterima bila koordinat berada dalam radius salah satu lokasi aktif.
- Terlambat bila jam clock in melewati jam masuk ditambah toleransi (menit).
- Cabang absensi dicatat berdasarkan lokasi terdekat yang memenuhi radius.
- Karyawan nonaktif tidak dapat login; data historisnya tidak dihapus.
- Cuti yang disetujui dihitung pada rekap bulan tanggal mulai cuti.
- Aturan pajak dan BPJS disimpan sebagai pengaturan yang mudah diperbarui, tidak ditulis permanen di kode.

## 7. Kebutuhan non-fungsional

- **Kapasitas:** sekitar 700 pengguna; lonjakan absen saat jam masuk. Satu server menengah dianggap cukup, dikonfirmasi lewat uji beban.
- **Penyimpanan selfie:** perkiraan 2 foto/orang/hari, sekitar 150 KB per foto, jadi kira-kira 77 GB per tahun. Perlu kebijakan retensi.
- **Keamanan:** HTTPS, PIN ter-hash, pembatasan login, hak akses per peran, audit log untuk perubahan penting, backup harian.
- **Privasi:** selfie dan lokasi adalah data pribadi. Perlu pemberitahuan dan persetujuan karyawan, aturan retensi, dan pembatasan akses sesuai UU Pelindungan Data Pribadi (UU No. 27 Tahun 2022). Konsultasikan dengan penasihat hukum.
- **Perangkat:** berjalan di browser HP (Android dan iPhone), dapat dipasang di layar utama.
- **Ketersediaan:** tidak boleh ada kehilangan data absen; ada mekanisme pemulihan dari backup.

## 8. Model data ringkas

`branches`, `employees`, `users`, `shifts`, `employee_shifts`, `attendance`, `leave_requests`, `announcements`, `audit_logs`. Modul HRIS menambah tabel baru yang merujuk ke `employees` dan `attendance`. Rincian ada di dokumen Rancangan Backend.

## 9. Tahapan

| Fase | Isi | Hasil |
|---|---|---|
| **1** | Backend, login, data karyawan, absen dengan validasi server, cuti, pengumuman, rekap | Dipakai di 1 gudang percontohan, lalu 12 lokasi |
| **2** | Shift dan jadwal, lembur, atasan dan admin per cabang, notifikasi, koreksi absen | Mendukung operasional gudang |
| **3** | Payroll, PPh 21, BPJS, reimbursement | HRIS lengkap |

## 10. Risiko

| Risiko | Penanganan |
|---|---|
| Kecurangan lokasi (GPS palsu) | Validasi server, pengikatan perangkat, penandaan pola, selfie untuk ditinjau HR; aplikasi native bila perlu |
| Sinyal buruk di gudang | Kebijakan absen ulang atau koreksi HR; pertimbangkan mode antrean offline |
| Kesalahan perhitungan payroll/pajak | Validasi konsultan pajak atau akuntan, pengujian paralel dengan proses lama |
| Data pribadi bocor | Enkripsi, akses terbatas, audit log, retensi data, pelatihan admin |
| Resistensi karyawan terhadap selfie dan pelacakan lokasi | Sosialisasi tujuan dan batas penggunaan data |

## 11. Keputusan terbuka

- Siapa yang membangun dan merawat sistem: tim IT internal atau vendor?
- Karyawan memakai HP sendiri atau ada perangkat bersama di gudang?
- Apakah karyawan terikat ke satu cabang, atau boleh berpindah antar gudang?
- Apakah ada shift malam dan pergantian shift?
- Apakah perlu terhubung ke mesin fingerprint yang sudah ada?
- Apakah pengenalan wajah dibutuhkan sejak awal?
- Hosting di server sendiri atau cloud?
- Siapa yang menyetujui cuti: atasan langsung, kepala gudang, atau HR?

## 12. Dokumen terkait

- Prototipe: `index.html` (versi demo yang dapat dicoba di HP)
- Rancangan Backend Sistem Absensi (arsitektur, model data, keamanan, kapasitas)
