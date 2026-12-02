# Ringkasan Proyek: Sistem Absensi Karyawan

Dokumen serah-terima untuk melanjutkan proyek di chat atau akun Claude yang baru. Per Desember 2026.

> **Cara pakai:** unggah file ini ke Project di akun baru bersama `index.html` dan `PRD.md`, lalu minta Claude membaca ketiganya sebelum melanjutkan.

## 1. Konteks

- **Perusahaan:** distributor dengan **1 Head Office dan 11 gudang**, sekitar **700 karyawan**.
- **Tujuan:** sistem absensi seperti Talenta (Mekari), dibangun bertahap. Absensi dulu, modul HRIS (payroll, PPh 21, BPJS, lembur, reimbursement) menyusul.
- **Catatan hukum:** sistem Talenta bersifat milik Mekari, jadi yang dibuat adalah sistem sendiri dengan fitur inti yang setara, bukan salinan persis. Tata letak beranda karyawan terinspirasi dari aplikasi Talenta, tetapi ikon, warna, dan merek berbeda.
- **Bahasa:** pengguna berbahasa Indonesia; antarmuka aplikasi dan dokumen memakai bahasa Indonesia.

## 2. Status saat ini

Yang sudah ada adalah **prototipe demo**, bukan sistem produksi. Seluruh data tersimpan di browser HP masing-masing (`localStorage`), jadi **tidak terhubung antar perangkat**. Backend dengan database server belum dibangun.

### File proyek

| File | Isi |
|---|---|
| `index.html` (asalnya `absensi-demo.html`) | Aplikasi demo mandiri, satu file HTML |
| `PRD.md` | Kebutuhan produk, status tiap fitur (✅ / 🔶 / ⬜), fase, risiko, keputusan terbuka |
| Dokumen "Rancangan Backend Sistem Absensi" | Arsitektur, model data, validasi absen, hak akses, keamanan, kapasitas (ada di akun lama; perlu diunduh) |

### Pemasangan

- Repository GitHub bernama `absensi-demo`, publik, dipasang lewat GitHub Pages (Deploy from a branch, `main`, `/ (root)`).
- Pengguna memindahkan repository ke organisasi GitHub `absensi-demo`, dengan alamat yang direncanakan `https://absensi-demo.github.io/absensi-demo/`. Cek apakah transfer dan pengaturan Pages sudah selesai.
- Setiap pembaruan: ganti nama file menjadi `index.html`, lalu **Add file → Upload files → Commit changes**. Tunggu 1 sampai 3 menit, lalu muat ulang di HP.
- Ada juga versi yang berjalan di akun Claude lama (`claude.ai/artifact/...`) memakai database bawaan Claude dan login akun Claude. Versi itu tidak dilanjutkan dan terikat ke akun lama.

## 3. Fitur di prototipe

**Karyawan**
- Login dengan NIK dan PIN.
- Beranda bergaya Talenta: sapaan, kartu jadwal kerja, tombol Clock in / Clock out dengan status hari ini, menu ikon, pengumuman, menu bawah.
- Absen dengan **validasi GPS** terhadap 12 lokasi (radius per lokasi) dan **selfie** dari kamera HP.
- Layar sukses setelah absen: jam, lokasi, status Tepat waktu atau Terlambat.
- Riwayat kehadiran, pengajuan cuti/izin/sakit.
- Menu Lembur, Reimbursement, Slip Gaji, Kalender, Shift hanya placeholder.

**Admin HR**
- Dashboard hari ini: hadir, terlambat, cuti/izin, sudah pulang, ringkasan per cabang, filter cabang.
- Data karyawan: tambah, ubah, nonaktifkan, cari, **impor CSV** (kolom `nik, nama, jabatan, departemen, cabang, hp, pin, peran`; format koma atau titik koma), unduh template.
- Rekap bulanan per cabang dengan ekspor CSV.
- Pengaturan: nama, koordinat, dan radius tiap lokasi (Head Office, Gudang 1 sampai 11, bisa ditambah atau dihapus), jam masuk, jam pulang, toleransi terlambat, wajib selfie.
- Persetujuan cuti, pembuatan dan penghapusan pengumuman.

**Khusus demo:** simulasi lokasi (tanpa GPS), tombol Keluar, dan Reset data ada di menu Akun.

**Akun contoh:** admin = NIK `admin`, PIN `admin123`; karyawan = NIK `1001`, `1002`, `1003`, PIN `1234`.

## 4. Catatan teknis prototipe

- **Satu file HTML** tanpa library eksternal. Bagian `<script>` pertama adalah *shim* yang meniru database: data disimpan di `localStorage` kunci `dm_db`, sesi login di `dm_u`, pilihan simulasi lokasi di `dm_s` dan `dm_b`. Untuk backend sungguhan, shim ini diganti pemanggilan API (`fetch`); logika layar tidak perlu ditulis ulang.
- **Koleksi data:**
  - `employees` (id = NIK): `nik, nama, jabatan, dept, cabang, hp, pin, role, aktif`
  - `attendance` (id = `NIK_YYYY-MM-DD`): `uid, date, month, in, out, late, br, brOut, dIn, dOut, phIn, phOut`
  - `leaves`: `uid, type, from, to, reason, status, at`
  - `announcements`: `t, x, at`
  - `settings/office`: `br[] (n, lat, lng, r), start, end, grace, selfie, set`
- **Selfie:** memakai input file dengan atribut `capture="user"`, diperkecil menjadi 160 px dengan canvas, lalu disimpan sebagai data URL. Pada iPhone, input harus dipasang ke DOM agar hasil foto diterima. Itu sudah diperbaiki.
- **Lokasi:** jarak dihitung dengan rumus haversine; lokasi dinyatakan valid bila dalam radius salah satu cabang. Hanya berjalan di HTTPS (GitHub Pages memenuhi ini). Pada file lokal, GPS sering diblokir, sehingga mode simulasi aktif secara default.
- **Struktur kode:** objek state `S`, lalu fungsi tampilan `vHome`, `vRiwayat`, `vCuti`, `vAdmin` (`vDash`, `vEmp`, `vRekap`, `vSet`, `vInfo`), `vAkun`, `vDone`, dan fungsi `render()`.
- **Perhatian:** `render()` sengaja tidak menggambar ulang saat kursor berada di dalam form (`#sf`, `#lf`, `#inf`, `#ef`) supaya ketikan tidak hilang.

## 5. Batasan prototipe yang perlu diatasi

- Data tidak dibagi antar HP (hanya `localStorage`).
- PIN tersimpan apa adanya, belum di-hash.
- Waktu dan validasi lokasi dihitung di HP, jadi masih bisa dicurangi.
- Karyawan belum terikat ke satu cabang dan bisa absen di lokasi mana pun yang radiusnya cocok.
- Belum ada admin per cabang, persetujuan oleh atasan, notifikasi, shift per karyawan, lembur, saldo cuti, dan koreksi absen oleh HR.
- Belum ada pengenalan wajah atau liveness. Layar sukses hanya menulis "Selfie: tersimpan".

## 6. Keputusan yang sudah diambil

- Prototipe dibuat dulu sebagai satu file HTML supaya bisa dites di HP.
- Absensi menjadi fondasi, dan modul HRIS ditambahkan sesudahnya dengan struktur data modular.
- Karyawan masuk dengan NIK dan PIN (bukan akun Claude) pada versi yang akan dipakai.
- Absen dicatat ke lokasi terdekat yang memenuhi radius.
- Hosting prototipe memakai GitHub Pages.

## 7. Keputusan yang masih terbuka

- Siapa yang membangun dan merawat sistem: tim IT internal atau vendor?
- Karyawan memakai HP sendiri atau ada perangkat bersama di gudang?
- Apakah karyawan terikat ke satu cabang, atau boleh berpindah gudang?
- Apakah ada shift malam?
- Perlu terhubung ke mesin fingerprint yang ada?
- Pengenalan wajah dibutuhkan sejak awal atau selfie dulu?
- Hosting di server sendiri atau cloud?
- Siapa yang menyetujui cuti: atasan langsung, kepala gudang, atau HR?
- Teknologi backend: Node.js atau Laravel, dengan PostgreSQL (rekomendasi awal).

## 8. Langkah berikutnya yang disarankan

1. Pengguna mencoba prototipe di beberapa HP dan mengirim masukan tampilan dan alur.
2. Jawab daftar keputusan terbuka di atas.
3. Tentukan teknologi backend dan lokasi hosting.
4. Bangun **Fase 1**: backend, database, login aman (PIN ter-hash), validasi waktu dan lokasi di server, data karyawan dengan impor CSV, cuti, pengumuman, rekap. Uji di 1 gudang sebelum 12 lokasi.
5. **Fase 2**: shift dan jadwal, lembur, admin dan atasan per cabang, notifikasi, koreksi absen.
6. **Fase 3**: payroll, PPh 21, BPJS, reimbursement. Aturan pajak dan BPJS harus mudah diperbarui, dan hasil hitungannya divalidasi konsultan pajak atau akuntan.

## 9. Catatan privasi dan keamanan

- Selfie dan data lokasi adalah data pribadi. Diperlukan pemberitahuan dan persetujuan karyawan, aturan retensi, dan pembatasan akses, sesuai UU Pelindungan Data Pribadi (UU No. 27 Tahun 2022). Konsultasikan dengan penasihat hukum perusahaan.
- Repository GitHub saat ini **publik**. Jangan menaruh data karyawan atau data gaji asli di sana.

## 10. Pesan pembuka untuk chat baru

> Saya melanjutkan proyek aplikasi absensi untuk perusahaan distributor (1 Head Office + 11 gudang, sekitar 700 karyawan). Tolong baca `RINGKASAN-PROYEK.md`, `PRD.md`, dan `index.html` di project knowledge. Setelah itu bantu saya melanjutkan ke langkah berikutnya: memilih teknologi backend dan membangun Fase 1.
