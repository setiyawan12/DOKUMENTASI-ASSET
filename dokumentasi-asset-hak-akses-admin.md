# Dokumentasi Teknis & Manual Book — Hak Akses Admin Aset (AKS)

> Dokumen ini disusun **dari source code lokal** (`API/` Lumen dan `MOBILE/` Flutter) per 18 Desember 2026: model, controller, middleware, route, DBML, SQL, halaman Flutter, dan test.
> Cakupan: **role admin aset, modul yang boleh dibuka tiap role, dan cakupan cabang per admin**, termasuk gerbang akses di setiap route admin, filter ringkasan dan notifikasi per modul, serta layar **Hak Akses** di mobile. Mockup web admin untuk fitur ini **belum dibangun di workspace ini** (lihat §44). Bagian yang tidak ditemukan ditandai **⚠️ Belum ditemukan**.
> Contoh ID, nama, dan path pada payload adalah **data sintetis**.

---

## 1. Informasi Dokumen

| Informasi | Nilai |
|---|---|
| Nama Fitur | Hak Akses Admin Aset (UI: **"Hak Akses"**, menu di beranda admin aset, hanya untuk role bawaan Admin Aset) |
| Kode Fitur | **AKS** (tanpa `no_trx`; bukan transaksi ber-approval) |
| Modul | Asset Management — Pengaturan / Hak Akses |
| Backend | Laravel **Lumen ^10.0**, PHP ^8.1, JWT, Query Builder |
| Database | `API/diagram-asset.dbml` (tanda `[NEW ROLE]`) dan SQL manual `Claude outputs/sql-asset-role-akses.sql` (ditulis ulang 18 Des 2026; dijalankan manual oleh user, **belum diuji di MariaDB oleh pengembang**). Tidak ada migration Lumen |
| Mobile | Flutter (`professional_flutter_3_35`), `flutter_bloc`, `dio` |
| Web (kelola hak akses) | ⚠️ Belum ditemukan: tidak ada source web atau mockup di workspace; mockup yang direncanakan memakai endpoint yang sama |
| Test otomatis | API: `AssetAksesMiddlewareTest` (14 test, 147 assertion), `AssetAksesAdminTest` (22 test, 170 assertion), dan 9 test summary di `AssetAdminBerjalanTest` (**45 test khusus akses**; menjalankan ketiga file utuh = 59 test/1021 assertion, 14 di antaranya tentang `berjalan`); lulus 18 Des 2026 (v1.2), PHP 8.2.31. Mobile: `asset_akses_model_test.dart` (19), `asset_akses_bloc_test.dart` (20), `asset_hak_akses_widget_test.dart` (24) = **63 test**, lulus 17 Des 2026. Suite terakhir (v1.2): `tests/Asset` 1000 lulus (10203 assertion); `tests/Routing` + `tests/Auth` + `ExampleTest` 33 lulus (119 assertion); `flutter test test/asset` 1682 lulus dan 5 gagal lama yang tidak terkait (dijalankan 17 Des 2026, Flutter 3.35.6) |
| Status rilis | Belum di-commit (`git status` API: file `M`/`??`), SQL skema baru dijalankan manual oleh user (hasilnya belum dikonfirmasi di dokumen ini), **belum dicoba di server maupun perangkat** |
| Versi Dokumen | 1.2 |
| Tanggal Dokumentasi | 2026-12-18 |

---

## 2. Daftar Isi

1. Informasi Dokumen · 3. Quick Overview · 4. Ringkasan Fitur · 5. Tujuan · 6. Aktor · 7. Hak Akses · 8. Terminologi · 9. Business Rules · 10. Business Flow · 11. Flow per Role · 12. Flow Diagram · 13. Sequence Diagram · 14. Status · 15. State Transition · 16. Struktur Database · 17. Relasi · 18. Data Dictionary · 19. Index · 20. Backend Architecture · 21. Backend Logic · 22. Dampak asset_data · 23. API · 24. Detail API · 25. Mobile Architecture · 26. Mobile Screen · 27. Mobile → API · 28. API → Mobile · 29. Mapping Mobile→API→DB · 30. Mapping DB→API→Mobile · 31. Validation · 32. Error Handling · 33. Audit Trail · 34. Notification · 35. Security · 36. Manual Book · 37. Kondisi Button · 38. Testing · 39. Temuan Ketidaksesuaian · 40. Edge Case · 41. Risk · 42. Dependency · 43. Source Reference · 44. Developer Notes · 45. Traceability · 46. DB Impact · 47. Checklist · 48. Changelog

---

## 3. Quick Overview

| Item | Informasi |
|---|---|
| Feature | Hak akses admin aset berbasis **role + modul + cakupan cabang**. Admin yang dulu hanya "terdaftar" tanpa role (data lama di `asset_admin`) dipindah ke `asset_role_admin` dan wajib punya role |
| Actor | Admin Aset (role bawaan) yang mengelola; admin dengan role lain yang dibatasi; karyawan biasa (hanya membaca `akses/saya`) |
| Main Table | `asset_role_modul_m` (master modul, memuat `kode_modul`), `asset_role_m` (master role), `asset_role_akses` (modul per role), `asset_role_admin` (role + cabang per admin) |
| Sumber hak akses | **Database setiap request**, bukan klaim JWT: perubahan berlaku langsung |
| Role bawaan | "Admin Aset" (`flag_default = 1`): semua modul + Pengaturan, cabang selalu `all`, modul **tidak** disimpan di `asset_role_akses` |
| Fail-closed | `id_asset_role_m` kosong, role tidak ditemukan, atau role company lain = **bukan admin** (403) |
| Modul | 10 kode di katalog; 6 dijaga di route (`daftar_aset`, `alokasi_ruangan`, `alokasi_karyawan`, `pemeliharaan`, `disposal`, `gudang`); 4 belum punya endpoint (`stock_opname`, `penyusutan`, `laporan`, `master_data`) |
| API | **12 endpoint** di `asset/akses/*` + middleware `asset.modul:<kode>` pada 164 route admin, `asset.admin` pada 1 route (`GET asset/summary`), dan `asset.pengaturan` pada 11 endpoint pengaturan |
| Mobile Screen | Hak Akses (tab Admin, tab Master Role), sheet Tambah/Ubah Admin dan Tambah/Ubah Role, serta penyembunyian menu per modul di beranda dan halaman admin gabungan |

```text
SQL manual (skema baru): asset_role_modul_m, asset_role_m, asset_role_akses, asset_role_admin
   ▼  seed role bawaan "Admin Aset" per company + backfill admin lama (id_cabang dipaksa 'all')
Admin Aset (bawaan) membuka Beranda Aset -> menu Hak Akses
   ▼
Tab Master Role: buat role + pilih modul          Tab Admin: pilih karyawan + role + cakupan cabang
   ▼
Setiap request admin: middleware asset.modul:<kode> (atau asset.admin untuk summary) membaca DB (role aktif, modul, company)
   ▼
Lolos -> controller accessError() -> filter cabang -> data. Ditolak -> 403 FORBIDDEN
```

---

## 4. Ringkasan Fitur

Sebelumnya siapa pun yang terdaftar di `asset_admin` (kini `asset_role_admin`) otomatis boleh membuka semua menu admin. Fitur ini menambahkan tiga hal: **role** (kumpulan modul), **penetapan role pada admin**, dan **cakupan cabang per admin**. Hak akses dibaca dari database pada setiap request lewat middleware `asset.modul:<kode_modul>` (modul) dan `asset.pengaturan` (hanya role bawaan), lalu `accessError()` di controller tetap dipanggil sebagai lapis kedua (admin valid + cakupan cabang aktif). Ringkasan `GET asset/summary` dan penerima notifikasi admin ikut disaring menurut modul. Di mobile, menu beranda admin dan tab di halaman gabungan hanya muncul untuk modul yang diizinkan, dan hak akses disimpan di cache global (`AssetAksesBloc`).

---

## 5. Tujuan Fitur

### 5.1 Tujuan Bisnis (diturunkan dari kode)

- Membatasi tiap admin aset hanya pada modul yang relevan (mis. petugas gudang tidak membuka Disposal).
- Membatasi admin pada cabang tertentu atau semua cabang.
- Memberi Admin Aset bawaan satu tempat untuk menambah, mengubah, dan mencabut admin serta mengelola master role.

### 5.2 Tujuan Sistem

- Perubahan hak akses berlaku **langsung** tanpa menunggu login ulang.
- Gagal aman: data tidak lengkap berarti tidak ada akses.
- Mencegah company kehilangan satu-satunya Admin Aset lewat jalur API.

---

## 6. Aktor

| Aktor | Peran |
|---|---|
| Admin Aset (role bawaan) | Mengelola role dan admin; satu-satunya yang lolos `asset.pengaturan` |
| Admin dengan role lain | Membuka modul yang dipegang role-nya, dibatasi cakupan cabang; tidak bisa membuka Hak Akses |
| Karyawan biasa | Memanggil `akses/saya` dan menerima `is_admin = false` (bukan 403); tidak melihat menu admin |
| Admin web | ⚠️ Belum ditemukan: web admin untuk Hak Akses belum dibangun di workspace ini |
| System | Membaca hak akses dari DB per request, menyaring summary dan penerima notifikasi, mengunci company saat menulis |

---

## 7. Hak Akses

### 7.1 Matriks siapa boleh apa

| Aksi | Admin Aset (bawaan) | Admin role lain | Karyawan biasa / admin tanpa role |
|---|---|---|---|
| `GET akses/saya` | Ya | Ya | Ya (200, `is_admin = false`) |
| Daftar modul, role, admin, opsi; tambah/ubah/hapus role dan admin | Ya | 403 | 403 |
| Modul sesuai role | Semua modul | Hanya modul pada `asset_role_akses` | 403 |
| Pengaturan / Hak Akses | Ya | 403 | 403 |
| Cakupan cabang | Selalu `all` | `all` atau daftar cabang | - |

### 7.2 Katalog 10 modul (`AssetAkses_m::KATALOG_MODUL`, satu sumber kebenaran)

| Urutan | Kode | Nama tampil | Dijaga di route? |
|---|---|---|---|
| 1 | `daftar_aset` | Daftar Aset | Ya |
| 2 | `alokasi_ruangan` | Alokasi Ruangan | Ya |
| 3 | `alokasi_karyawan` | Alokasi Karyawan | Ya |
| 4 | `pemeliharaan` | Pemeliharaan | Ya |
| 5 | `disposal` | Disposal | Ya |
| 6 | `stock_opname` | Stock Opname | Belum ada endpoint/menu |
| 7 | `gudang` | Gudang | Ya |
| 8 | `penyusutan` | Penyusutan | Belum ada endpoint/menu |
| 9 | `laporan` | Laporan | Belum ada endpoint/menu |
| 10 | `master_data` | Master Data | Belum ada endpoint/menu |

Kebijakan: **Dashboard/Beranda selalu boleh** (bagian karyawan tidak memakai middleware admin; `GET asset/summary` terbuka untuk semua admin valid lewat `asset.admin` dan isinya disaring per modul di server); **Pengaturan hanya role bawaan**; keempat modul yang belum punya endpoint ada di katalog dan bisa dipilih pada role, tetapi **belum membatasi apa pun** sampai fiturnya dibuat.

### 7.3 Pemetaan prefix route `/asset/...` ke modul (dari `RouteAsset.php`)

| Modul / gerbang | Prefix route | Jumlah route |
|---|---|---|
| `asset.admin` (admin valid mana pun, isi disaring per modul) | `summary` | 1 |
| `daftar_aset` | `data` (3), `label` (3) | 6 |
| `alokasi_karyawan` | `retur-karyawan` (5), `pengajuan-karyawan` (5), `penambahan-karyawan` (6), `peminjaman-karyawan` (3), `pengembalian-karyawan` (3), `penarikan-karyawan` (9), `rusak-karyawan` (7), `upgrade-karyawan` (7) | 45 |
| `alokasi_ruangan` | `retur-ruangan` (5), `request-ruangan` (9), `penarikan-ruangan` (10), `relokasi-ruangan` (7), `kerusakan-ruangan` (7), `upgrade-ruangan` (7) | 45 |
| `pemeliharaan` | `pemeliharaan-karyawan` (11), `pemeliharaan-ruangan` (9), `pemeliharaan-gudang` (10), `garansi` (11), `perbaikan` (12), `aset-rusak` (2), `servis-berkala` (1) | 56 |
| `gudang` | `relokasi-gudang` (6), `aset-hilang` (2) | 8 |
| `disposal` | `disposal` | 4 |
| (hanya admin valid, `accessError`) | `pendamping` (dipakai lintas modul) | 4 |
| `asset.pengaturan` | `akses/modul`, `akses/role` (4), `akses/admin*` (6) | 11 |
| (semua karyawan login) | `akses/saya` | 1 |
| (tidak dijaga admin) | `karyawan/*` | 102 |
| **Total `RouteAsset.php`** | | **283** |

`aset-rusak` dan `servis-berkala` ikut `pemeliharaan` karena dipakai tab halaman Pemeliharaan; `aset-hilang` ikut `gudang`. Route admin dengan `asset.modul:<kode>` berjumlah 164, ditambah 1 route `asset.admin` (`GET asset/summary`) (diverifikasi dengan `php artisan routes:list`: 283 route `/asset/`, 164 `asset.modul`, 1 `asset.admin`, 11 `asset.pengaturan`, 5 tanpa middleware admin yaitu `akses/saya` dan `pendamping` (4), 102 `karyawan/*`). `asset.modul` tanpa kode modul ditolak (fail-closed); `asset.admin` adalah kelas terpisah (`AssetAdminAccess`).

---

## 8. Terminologi

| Istilah | Arti |
|---|---|
| Role | Kumpulan modul (`asset_role_m` + `asset_role_akses`), milik satu company |
| Role bawaan | Baris `asset_role_m` dengan `flag_default = 1`, bernama "Admin Aset" |
| Modul | Satu kode dari katalog 10 kode |
| Cakupan cabang | `asset_role_admin.id_cabang`: `all` atau daftar `id_cabang` dipisah koma |
| Admin valid | Karyawan aktif pada `asset_role_admin` yang `id_asset_role_m`-nya menunjuk role di company yang sama |
| Fail-closed | Data kosong/tidak lengkap dianggap tanpa akses |
| `asset_akses` | Hasil baca hak akses yang ditaruh middleware di `$request->attributes` |
| Gerbang | Middleware `asset.modul:<kode>`, `asset.admin` (hanya `summary`) atau `asset.pengaturan` |

---

## 9. Business Rules

### BR-001 — Hak akses dibaca dari database setiap request
Bukan dari token JWT. Mengubah modul role atau menghapus admin berlaku pada request berikutnya.

### BR-002 — Fail-closed
Admin dengan `id_asset_role_m` kosong, role tidak ditemukan, role milik company lain, atau karyawan tidak aktif dianggap **bukan admin** (403). `akses/saya` untuk mereka menjawab 200 dengan `is_admin = false`.

### BR-003 — Role bawaan
Semua modul + Pengaturan. Modulnya tidak disimpan di `asset_role_akses` (kode memakai seluruh katalog). Tidak bisa diubah (`422 BUSINESS_RULE_VIOLATION`: "Role bawaan tidak dapat diubah.") dan tidak bisa dihapus ("Role bawaan tidak dapat dihapus.").

### BR-004 — Role terpakai tidak bisa dihapus
Bila masih dipakai admin: `409 DATA_IN_USE`, pesan memuat jumlah admin.

### BR-005 — Nama role unik per company, tanpa membedakan huruf besar/kecil
Dicek dengan `LOWER(nama_role)`; nama role yang sedang diubah tidak dianggap duplikat dirinya. Nama sama di company lain boleh. Pelanggaran: `409 DUPLICATE_DATA`.

### BR-006 — Role non-bawaan wajib minimal 1 modul
Validasi `modul` required array min 1; tiap kode harus ada di katalog dan tidak boleh duplikat.

### BR-007 — Role bawaan wajib semua cabang
Bila role yang dipilih bawaan, API menyimpan `id_cabang = 'all'` apa pun isi `semua_cabang`/`id_cabang`.

### BR-008 — Cakupan cabang role non-bawaan
`semua_cabang = true` menyimpan `all`. Bila `false`: minimal satu cabang, semua cabang harus milik company, daftar disimpan terurut sebagai CSV maksimal 150 karakter (melebihi itu ditolak dan disarankan memakai semua cabang).

### BR-009 — Admin Aset terakhir dan akun sendiri
- Menghapus admin: **akun sendiri ditolak** ("Anda tidak dapat menghapus akses admin akun sendiri."); menghapus Admin Aset terakhir ditolak ("Admin Aset terakhir tidak dapat dihapus.").
- Mengubah admin: menurunkan Admin Aset dari role bawaan ditolak **bila tidak ada Admin Aset aktif lain** ("Admin Aset terakhir tidak dapat diturunkan dari role bawaan."). Bila ada Admin Aset aktif lain, menurunkan diri sendiri **diizinkan** (lihat INC-01 di §39).
- "Admin Aset lain" = baris `asset_role_admin` lain dengan role bawaan dan karyawan aktif.

### BR-010 — Syarat menambah admin
Karyawan harus aktif (`status` 1–4), satu company dengan pemanggil, dan belum terdaftar di `asset_role_admin` (jika sudah: `409 DUPLICATE_DATA`). Pemanggil juga harus admin aktif (jika tidak: `422 BUSINESS_RULE_VIOLATION`). Role harus milik company yang sama; role tidak ada: `422`.

### BR-011 — Hapus admin hanya mencabut baris `asset_role_admin`
Data karyawan dan riwayat transaksi tidak disentuh.

### BR-012 — Summary dan notifikasi tersaring per modul
`GET asset/summary` mengosongkan blok modul yang tidak dipegang (angka 0, daftar `[]`) tanpa menjalankan query-nya; `total_asset` dan hitungan status aset hanya terisi bila role memegang `daftar_aset` (pemetaan blok ke modul di §21.5). Penerima notifikasi admin hanya admin valid yang memegang modul tabel transaksinya (`MODUL_ADMIN`).

### BR-013 — Id urut dua digit
`id_asset_role_m` dan `id_asset_role_admin` = `id_company` + `YYYYMM` + 2 digit urut per company per bulan, maksimal 99 (lewat itu: `422` "Nomor transaksi untuk periode ini sudah mencapai batas.").

### BR-014 — Summary terbuka untuk semua admin valid (v1.1)
`GET asset/summary` memakai middleware `asset.admin` (`AssetAdminAccess`): lolos untuk admin valid mana pun tanpa syarat modul; bukan admin: `403 FORBIDDEN` "Pengguna tidak memiliki akses admin aset." Route `data`, `data/{id}`, `data/{id}/log`, dan `label` tetap `asset.modul:daftar_aset`. Bentuk key response tidak berubah; batas cabang tidak berubah.

### BR-015 — `asset.modul` tanpa kode modul ditolak (v1.1)
Middleware `asset.modul` yang dipasang tanpa argumen menjawab `403 FORBIDDEN` "Modul akses tidak dikonfigurasi." (berlaku juga untuk role bawaan), sehingga salah pasang route tidak diam-diam terbuka. Gerbang tanpa syarat modul hanya lewat `asset.admin`.

---

## 10. Business Flow

1. SQL dijalankan manual: tabel role dibuat, role bawaan di-seed per company, admin lama diberi role bawaan dan `id_cabang = 'all'`.
2. Admin Aset membuka Hak Akses di mobile, membuat role (nama, deskripsi, modul).
3. Admin Aset menambah admin: pilih karyawan, role, cakupan cabang.
4. Setiap request admin dicek middleware terhadap DB; karyawan yang bukan admin tidak melihat menu admin.
5. Admin Aset dapat mengubah role atau cakupan admin, atau mencabut admin; berlaku langsung.

---

## 11. Flow Berdasarkan Role

### 11.1 Admin Aset (bawaan)
Beranda Aset → **Hak Akses** → tab Master Role (tambah/ubah/hapus role) dan tab Admin (tambah/ubah akses/hapus admin).

### 11.2 Admin role lain
Beranda menampilkan hanya menu modulnya. Halaman gabungan menyembunyikan tab modul yang ditolak. Panggilan langsung ke modul yang tidak dipegang dijawab 403. Beranda tetap memuat `GET asset/summary` (200) untuk semua admin valid; isinya hanya blok modul yang dipegang, dan kartu Semua Aset hanya tampil bila memegang `daftar_aset`.

### 11.3 Karyawan biasa
Beranda memanggil `akses/saya` → `is_admin = false` → tidak ada menu admin dan `GET asset/summary` tidak dipanggil.

### 11.4 System
Membaca hak akses dari DB, mengisi `asset_akses`, memaksa cabang, menyaring summary dan penerima notifikasi.

---

## 12. Flow Diagram

### 12.1 Gerbang akses per request admin

```mermaid
flowchart TD
    A[Request admin asset dengan JWT] --> B{Route punya gerbang}
    B -->|asset.modul kode| C[Baca hak akses dari DB]
    B -->|asset.admin summary| C
    B -->|asset.pengaturan| C
    B -->|pendamping atau akses saya| P[Langsung ke controller]
    C --> D{Admin valid: karyawan aktif dan role company sama}
    D -->|Tidak| X[403 FORBIDDEN]
    D -->|Ya| E{Gerbang}
    E -->|asset.pengaturan| F{Role bawaan}
    F -->|Tidak| X2[403 FORBIDDEN pengaturan]
    F -->|Ya| G[Controller]
    E -->|asset.modul kode| H{Role memegang modul}
    H -->|Tidak| X3[403 FORBIDDEN modul]
    H -->|Ya| G
    E -->|asset.admin summary| G2[Controller: isi disaring per modul]
    G2 --> I
    P --> G
    G --> I[accessError: admin valid dan cabang aktif]
    I -->|Tidak admin| X
    I -->|Ya| J[Filter data menurut cabang]
```

### 12.2 Aturan kelola admin dan role

```mermaid
flowchart TD
    S[Kelola hak akses] --> T{Jenis aksi}
    T -->|Tambah admin| U{Karyawan aktif satu company belum admin}
    U -->|Tidak| U1[422 atau 409]
    U -->|Ya| V{Role valid milik company}
    V -->|Tidak| V1[422 role tidak ditemukan]
    V -->|Ya| W{Role bawaan}
    W -->|Ya| W1[Simpan cabang all]
    W -->|Tidak| W2{Semua cabang atau daftar valid}
    W2 -->|Tidak| W3[422 cabang]
    W2 -->|Ya| W4[Simpan all atau CSV]
    T -->|Hapus admin| Y{Akun sendiri atau Admin Aset terakhir}
    Y -->|Ya| Y1[422 ditolak]
    Y -->|Tidak| Y2[Hapus baris asset_role_admin]
    T -->|Hapus role| Z{Bawaan atau masih dipakai}
    Z -->|Bawaan| Z1[422]
    Z -->|Dipakai| Z2[409 DATA_IN_USE]
    Z -->|Bebas| Z3[Hapus role dan modulnya]
```

---

## 13. Sequence Diagram

### 13.1 Request admin biasa (login sampai data)

```mermaid
sequenceDiagram
    participant M as Mobile
    participant A as API
    participant D as Database
    M->>A: POST login lalu buka Beranda Aset
    M->>A: GET asset/akses/saya
    A->>D: baca asset_role_admin, asset_role_m, asset_role_akses, asset_role_modul_m
    A-->>M: is_admin, modul, cabang
    M->>A: GET asset/summary
    A->>D: middleware asset.admin hanya memeriksa admin valid
    A-->>M: 200 blok modul yang dipegang terisi, sisanya 0
    M->>A: GET asset/disposal
    A->>D: middleware asset.modul disposal membaca ulang hak akses
    A-->>M: 403 bila modul tidak dipegang
    A->>D: accessError lalu query data menurut cabang
    A-->>M: 200 data
```

### 13.2 Kelola admin

```mermaid
sequenceDiagram
    participant U as Admin Aset
    participant M as Mobile
    participant A as API
    participant D as Database
    U->>M: Tambah Admin, cari karyawan
    M->>A: GET asset/akses/admin/karyawan
    A->>D: karyawan aktif belum admin
    U->>M: pilih role dan cabang, Simpan
    M->>A: POST asset/akses/admin
    A->>D: transaksi, kunci company, cek karyawan dan role
    A->>D: INSERT asset_role_admin
    A-->>M: 201 CREATED
    M->>A: muat ulang daftar admin dan role
```

### 13.3 Kelola role

```mermaid
sequenceDiagram
    participant U as Admin Aset
    participant M as Mobile
    participant A as API
    participant D as Database
    U->>M: Tambah Role, pilih modul, Simpan
    M->>A: POST asset/akses/role
    A->>D: transaksi, kunci company, cek nama unik
    A->>D: INSERT asset_role_m dan asset_role_akses
    A-->>M: 201 CREATED
    U->>M: Hapus Role
    M->>A: DELETE asset/akses/role/id
    A->>D: cek bawaan dan jumlah admin pemakai
    A-->>M: 200 DELETED atau 409 DATA_IN_USE
```

---

## 14. Status Transaksi

Fitur ini tidak punya status transaksi. Yang ada adalah **keadaan hak akses** sebuah karyawan:

| Keadaan | Ciri di database | Hasil |
|---|---|---|
| Bukan admin | Tidak ada baris `asset_role_admin`, atau karyawan tidak aktif | `akses/saya`: `is_admin = false`; route admin: 403 |
| Admin tanpa akses | Baris ada, `id_asset_role_m` kosong / role tidak ada / role company lain | Sama seperti bukan admin (fail-closed); di daftar admin tampil chip "Tanpa akses" |
| Admin role biasa | `id_asset_role_m` menunjuk role non-bawaan | Hanya modul pada `asset_role_akses` |
| Admin Aset | `id_asset_role_m` menunjuk role `flag_default = 1` | Semua modul, Pengaturan, cabang `all` |

---

## 15. State Transition

| Dari | Aksi | Ke |
|---|---|---|
| Bukan admin | Tambah admin | Admin role biasa atau Admin Aset |
| Admin role biasa | Ubah akses (role bawaan) | Admin Aset (cabang dipaksa `all`) |
| Admin Aset | Ubah akses (role lain) | Admin role biasa (ditolak bila Admin Aset terakhir) |
| Admin role biasa / Admin Aset | Ubah role atau cakupan | Keadaan yang sama dengan modul/cabang baru |
| Admin (mana pun) | Hapus admin | Bukan admin (baris dihapus; ditolak bila akun sendiri atau Admin Aset terakhir) |
| Admin role biasa | Role dihapus | Tidak mungkin: role yang masih dipakai tidak bisa dihapus |

Tidak ada pembatalan atau approval.

---

## 16. Struktur Database

Skema 18 Des 2026 menggantikan rancangan 17 Des 2026 (`asset_admin` + kolom `id_role`, `asset_role`, `asset_role_modul`). Empat tabel, semua `InnoDB`, charset `latin1`:

- `asset_role_modul_m` — master modul (global, tanpa `id_company`): `id_asset_role_modul_m`, `nama_modul`, `no_urut`, dan `kode_modul`.
- `asset_role_m` — master role per company.
- `asset_role_akses` — modul yang boleh dibuka tiap role non-bawaan (per company).
- `asset_role_admin` — penetapan role dan cakupan cabang pada admin; menggantikan `asset_admin`.

Kolom `kode_modul` di `asset_role_modul_m` ditambahkan atas keputusan user, karena skema baru hanya punya id angka dan nama. Tanpa kode itu, route `asset.modul:<kode>` dan kode modul di mobile harus ikut berubah.

### 16.1 Pemetaan skema lama ke baru

| Lama | Baru | Perubahan |
|---|---|---|
| `asset_admin` | `asset_role_admin` | `id_admin` menjadi `id_asset_role_admin`; `id_role` menjadi `id_asset_role_m`; kolom lain sama |
| `asset_role` | `asset_role_m` | `id_role` menjadi `id_asset_role_m`; `is_bawaan` menjadi `flag_default` |
| `asset_role_modul` (`id_role`, `kode_modul`) | `asset_role_akses` | Modul disimpan sebagai `id_asset_role_modul_m` (angka) dan `id_company`; kode teks dibaca lewat master |
| Konstanta `KATALOG_MODUL` di PHP | `asset_role_modul_m` | Master modul di database; `KATALOG_MODUL` tetap dipakai untuk validasi dan urutan, kesamaannya dijaga tes |

Kontrak JSON ke mobile **tidak berubah**: key tetap `id_admin`, `id_role`, `is_bawaan`, `kode_modul`, `modul`. Pemetaan nama hanya ada di `AssetAkses_m` lewat alias SQL (mis. `id_asset_role_m as id_role`, `flag_default as is_bawaan`).

### 16.2 Prasyarat, urutan jalan, dan rollback

1. **Jalankan SQL sebelum deploy API.** Tanpa keempat tabel baru dan seed master modul, middleware gagal membaca hak akses dan semua endpoint admin asset menjawab 500.
2. `sql-asset-role-akses.sql` (komentar ASCII saja, aman dijalankan ulang). Bagian 0: query pra-migrasi baca-saja (dikomentari, dijalankan satu per satu). Bagian 1–4: `CREATE TABLE IF NOT EXISTS` untuk empat tabel, `ADD COLUMN IF NOT EXISTS kode_modul`, dan index. Tabel baru mungkin sudah dibuat manual: `IF NOT EXISTS` melewati tabel yang ada, jadi cocokkan bentuknya dengan `DESCRIBE` (bagian 0e).
3. Bagian 5: seed 10 modul dengan `ON DUPLICATE KEY UPDATE` (baris ber-id 1 sampai 10 yang sudah ada **ditimpa** `nama_modul`, `no_urut`, `kode_modul`), lalu unique index `kode_modul`.
4. Bagian 6: seed role bawaan "Admin Aset" (`flag_default = 1`), satu per `id_company` yang punya admin lama di `asset_admin` atau sudah punya baris `asset_role_admin`, dan belum punya role bawaan. Id = `id_company` + bulan berjalan + 2 digit (nomor terbesar untuk company dan bulan itu ditambah 1).
5. Bagian 7: salin `asset_admin` lama ke `asset_role_admin`, satu baris per `id_company` + `id_karyawan` (`MIN(id_admin)` menjadi `id_asset_role_admin`), diberi role bawaan, dan **`id_cabang` dipaksa `'all'`** (keputusan user 17 Des 2026; admin lama yang tadinya dibatasi cabang menjadi semua cabang). Idempoten: karyawan yang sudah ada di `asset_role_admin` dilewati.
6. Bagian 8, verifikasi: karyawan ganda, company dengan admin lama tetapi tanpa role bawaan, dan role bernama "Admin Aset" yang bukan bawaan. Semuanya harus kosong.
7. Bagian 9, rollback (komentar): drop keempat tabel baru. Tabel lama `asset_admin` tidak disentuh; DROP-nya adalah bagian 10, terpisah dan opsional.
8. Tidak ada foreign key (validasi di API).

SQL ditulis ulang 18 Des 2026 dan dijalankan manual oleh user; sintaksnya belum diuji di MariaDB oleh pengembang (tes API memakai SQLite). Company yang tidak punya admin lama tidak mendapat role bawaan (lihat RISK-005).

---

## 17. Relasi Database

| Dari | Ke | Jenis |
|---|---|---|
| `asset_role_admin.id_asset_role_m` | `asset_role_m.id_asset_role_m` | Banyak ke satu. Di DBML ditulis `ref`, tetapi **tidak ada FK di SQL** (validasi di API) |
| `asset_role_akses.id_asset_role_m` | `asset_role_m.id_asset_role_m` | Banyak ke satu. Di DBML `ref`; tidak ada FK di SQL |
| `asset_role_akses.id_asset_role_modul_m` | `asset_role_modul_m.id_asset_role_modul_m` | Banyak ke satu. Kode modul dibaca lewat master ini. Di DBML `ref`; tidak ada FK di SQL |
| `asset_role_admin.id_karyawan` | `data_karyawan.id_karyawan` | Dipakai join (id_company sama), bukan FK |
| `asset_role_admin.id_cabang` | `master_cabang.id_cabang` | CSV atau `all`, divalidasi di API |

`id_company` disaring pada setiap join dan query, kecuali pada master modul yang global.

---

## 18. Data Dictionary

### 18.1 asset_role_modul_m

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id_asset_role_modul_m` | tinyint, PK | 1 sampai 10; sama dengan `no_urut` |
| `nama_modul` | varchar(50) | Nama tampilan |
| `no_urut` | tinyint, default 1 | Urutan katalog |
| `kode_modul` | varchar(50), default `''`, unik | Kode tetap yang dipakai route `asset.modul:<kode>` dan mobile; **tidak boleh diubah**. Harus sama dengan `AssetAkses_m::KATALOG_MODUL` |

### 18.2 asset_role_m

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id_asset_role_m` | varchar(50), PK | `id_company` + `YYYYMM` + 2 digit urut |
| `nama_role` | varchar(100) | Unik per company |
| `deskripsi` | varchar(255) | Opsional |
| `flag_default` | tinyint(1), default 0 | 1 = Admin Aset (tidak bisa diubah/dihapus) |
| `id_company` | varchar(50) | Tenant |
| `tgl_input`, `user_input` | timestamp, varchar(255) | `nik - nama` pembuat; role bawaan seed: `sistem` |
| `tgl_update`, `user_update` | timestamp NULL, varchar(255) | Diisi saat ubah role |

### 18.3 asset_role_akses

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id_asset_role_akses` | bigint, PK auto increment | |
| `id_asset_role_m` | varchar(50) | Role pemilik |
| `id_asset_role_modul_m` | tinyint | Modul yang boleh dibuka (id master). Role bawaan **tidak** punya baris di sini |
| `id_company` | varchar(50) | Wajib diisi dan wajib difilter pada setiap query |
| `tgl_input`, `user_input` | timestamp, varchar(255) | Pembuat. Tidak ada `tgl_update`: ubah role = hapus lalu isi ulang |

### 18.4 asset_role_admin

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id_asset_role_admin` | varchar(50), PK | `id_company` + `YYYYMM` + 2 digit urut (JSON: `id_admin`) |
| `id_karyawan` | varchar(150) | Karyawan admin |
| `id_asset_role_m` | varchar(50), default `''` | Kosong = tanpa akses (JSON: `id_role`) |
| `id_cabang` | varchar(150), default `''` | `all` atau CSV `id_cabang`; role bawaan selalu `all` |
| `id_company` | varchar(50) | Tenant |
| `tgl_input`, `user_input`, `tgl_update`, `user_update` | | Jejak pembuat/pengubah |

---

## 19. Database Index

| Index | Kolom | Fungsi |
|---|---|---|
| PRIMARY `asset_role_modul_m` | `id_asset_role_modul_m` | Akses baris |
| `asset_role_modul_m_kode_uq` (unik) | `kode_modul` | Kode modul tidak kembar; dibuat setelah seed |
| PRIMARY `asset_role_m` | `id_asset_role_m` | Akses baris |
| `asset_role_m_company_nama_uq` (unik) | `id_company`, `nama_role` | Nama role unik per company (collation latin1 bawaan tidak membedakan huruf besar/kecil; API tetap mengecek dengan `LOWER`) |
| PRIMARY `asset_role_akses` | `id_asset_role_akses` | Akses baris |
| `asset_role_akses_uq` (unik) | `id_company`, `id_asset_role_m`, `id_asset_role_modul_m` | Cegah modul ganda pada satu role |
| PRIMARY `asset_role_admin` | `id_asset_role_admin` | Akses baris |
| `asset_role_admin_company_karyawan_idx` | `id_company`, `id_karyawan` | Mempercepat baca hak akses per karyawan; **tidak unik**, jadi keunikan admin per karyawan hanya dijaga API |

---

## 20. Backend Architecture

| Lapisan | File |
|---|---|
| Route | `API/routes/modules/asset/RouteAsset.php` (middleware per group; group `akses`) dan alias di `API/config/route_middleware.php` (`asset.admin`, `asset.modul`, `asset.pengaturan`) |
| Middleware | `API/app/Http/Middleware/AssetModulAccess.php`, `AssetPengaturanAccess.php` |
| Controller | `API/app/Http/Controllers/Asset/Admin/AssetAdminAkses_c.php` (turunan `Asset_c`) |
| Model | `API/app/Models/Asset/AssetAkses_m.php` (turunan `Asset_m`) |
| Pengecualian | `API/app/Support/Asset/AssetAksesException.php` (membawa kode ApiResponse) |
| Pemakai hak akses | `Asset_m::isAdmin()` / `cabangAdmin()`, `Asset_c::accessError()`, `AssetAdmin_c::getSummary` + `AssetAdmin_m::getSummary`, `AssetNotification::adminRecipients` |
| Urutan middleware (route admin) | `localization`, `jwt.api`, `jwt.ctx`, lalu `asset.modul:<kode>`, `asset.admin` (hanya summary) atau `asset.pengaturan` (diuji di `AssetAksesMiddlewareTest`) |

---

## 21. Backend Business Logic

### 21.1 Baca hak akses — `AssetAkses_m::aksesAdmin`
Satu query: `asset_role_admin` join `data_karyawan` (aktif, company sama) join `asset_role_m` (company sama, `id_asset_role_m <> ''`) left join `asset_role_akses` lalu `asset_role_modul_m` (sumber `kode_modul`), dengan alias ke key JSON lama (`id_asset_role_m as id_role`, `flag_default as is_bawaan`). Tanpa baris: `null`. Role bawaan: modul = seluruh katalog. Role lain: modul tersimpan diurut menurut katalog. Cakupan cabang: `all` bila ada nilai `all`; selain itu daftar unik. Bila ada beberapa baris admin untuk satu karyawan (data lama), cabang dan modul **digabung** dan role bawaan didahulukan.

### 21.2 Middleware
- `AssetModulAccess::handle`: tanpa `ctx` → `UNAUTHORIZED` (401). Admin tidak valid → `FORBIDDEN` "Pengguna tidak memiliki akses admin aset."; role tanpa modul → `FORBIDDEN` "Role Anda tidak memiliki akses ke modul ini." Lolos → `asset_akses` diisi.
- `AssetPengaturanAccess::handle`: admin tidak valid atau bukan role bawaan → `FORBIDDEN` "Pengaturan hanya dapat diakses role bawaan Admin Aset."
- Pesan mengikuti `locale` konteks (id/en).

### 21.3 Lapis kedua di controller — `Asset_c::accessError`
Mereset state cabang statis, memanggil `Asset_m::isAdmin` (memakai `aksesAdmin`), lalu `cabangAdmin` (query ke `asset_role_admin`) dan mengaturnya sebagai cabang aktif. Setiap request admin jadi menjalankan `aksesAdmin` dua kali (middleware + `isAdmin`) dan satu query cabang (RISK-010).

### 21.4 Kelola role dan admin (semua dalam `DB::transaction`, 3 percobaan)
Setiap aksi tulis: kunci baris `master_company` (`lockCompany`), pastikan pemanggil admin aktif (`actorAdmin`, ambil `nik - nama` untuk jejak), baru menjalankan aturan §9. `updateRole` mengganti seluruh baris `asset_role_akses` (hapus lalu isi). `deleteRole` menghapus modul lalu role. `simpanModulRole` mencari `id_asset_role_modul_m` dari kode lewat master `asset_role_modul_m`, mengisi `id_company` dan `user_input`, dan menolak kode yang tidak ada di master (`422 BUSINESS_RULE_VIOLATION`, transaksi dibatalkan).

### 21.5 Summary tersaring modul
`AssetAdmin_c::modulAdmin` memberi `null` (semua) untuk role bawaan, atau daftar modul role. `AssetAdmin_m::getSummary` mengisi blok per modul; blok yang tidak dipegang bernilai 0 atau `[]` tanpa menjalankan query-nya (bentuk key tetap sama). `total_asset` dan hitungan status aset hanya dihitung bila role memegang `daftar_aset`; selain itu bernilai 0 dan query `asset_data` tidak dijalankan. Blok `perlu_proses_tab` tetap dihitung lalu jenis modul yang tidak dipegang dinolkan (RISK-007). `berjalan` memakai `$izin` per jenis. Modul `disposal` tidak punya blok summary.

| Blok summary (key) | Modul | Bila tidak dipegang |
|---|---|---|
| `total_asset`, `asset_tersedia`, `asset_digunakan`, `asset_dipinjam`, `asset_rusak`, `asset_dalam_proses`, `asset_hilang` | `daftar_aset` | 0 (query tidak dijalankan) |
| `pengajuan_*`, `penambahan_*`, `retur_*`, `upgrade_*`, `kerusakan_*`, `peminjaman_*`, `jatuh_tempo`, `jatuh_tempo_jumlah`, `penarikan_*` | `alokasi_karyawan` | 0 atau `[]` |
| `ruangan_pengajuan_*`, `ruangan_penambahan_*`, `ruangan_retur_*`, `ruangan_upgrade_*`, `ruangan_kerusakan_*`, `ruangan_penarikan_*`, `ruangan_relokasi_*` | `alokasi_ruangan` | 0 atau `[]` |
| `pemeliharaan_*`, `pemeliharaan_gudang_*`, `pemeliharaan_ruangan_*`, `garansi_*`, `perbaikan_*` | `pemeliharaan` | 0 atau `[]` |
| `gudang_relokasi_*` | `gudang` | 0 atau `[]` |
| `perlu_proses_tab` | jenis berawalan `ruangan_` = `alokasi_ruangan`, jenis lain = `alokasi_karyawan` | dihitung lalu dinolkan |
| `berjalan` | per sumber: `alokasi_karyawan` (6), `alokasi_ruangan` (5), `pemeliharaan` (5) | sumber dilewati |
| (tidak ada blok) | `disposal` | tidak berlaku |

### 21.6 Notifikasi admin
`AssetNotification::adminRecipients($idCompany, $kodeModul)` memanggil `AssetAkses_m::idKaryawanAdminValid`: admin valid (aktif, role company sama) dan, bila modul diketahui dari `MODUL_ADMIN`, role bawaan atau role yang memegang modul itu. Tabel transaksi yang tidak ada di `MODUL_ADMIN` hanya disaring role valid + aktif.

---

## 22. Dampak terhadap asset_data

Tidak ada kolom `asset_data` yang diubah. Fitur ini memengaruhi **apa yang boleh dilihat dan diubah** admin: cakupan `asset_role_admin.id_cabang` memfilter `asset_data.id_cabang` pada query admin (`batasiCabangAdmin`) dan angka `GET asset/summary`. Cabang kosong berarti tidak ada data (`1 = 0`).

---

## 23. API Documentation

Semua di bawah prefix `/asset/akses`, di balik `jwt.api` dan `jwt.ctx`. Kecuali `saya`, seluruhnya di balik `asset.pengaturan`.

| Kode | Method | Path | Fungsi |
|---|---|---|---|
| API-001 | GET | `asset/akses/saya` | Hak akses karyawan login (semua karyawan) |
| API-002 | GET | `asset/akses/modul` | Katalog 10 modul |
| API-003 | GET | `asset/akses/role` | Daftar role company |
| API-004 | POST | `asset/akses/role` | Tambah role |
| API-005 | PUT | `asset/akses/role/{id}` | Ubah role |
| API-006 | DELETE | `asset/akses/role/{id}` | Hapus role |
| API-007 | GET | `asset/akses/admin` | Daftar admin (cari + paginasi) |
| API-008 | GET | `asset/akses/admin/karyawan` | Cari karyawan aktif yang belum admin |
| API-009 | GET | `asset/akses/admin/options` | Role dan cabang untuk form admin |
| API-010 | POST | `asset/akses/admin` | Tambah admin |
| API-011 | PUT | `asset/akses/admin/{id}` | Ubah role dan cakupan admin |
| API-012 | DELETE | `asset/akses/admin/{id}` | Cabut admin |

Total **12 endpoint**.

---

## 24. Detail Setiap API

Bentuk respons umum: `{ "code": "...", "message": "...", "data": ... }`. Respons hapus tidak punya `data`. Status HTTP: `SUCCESS`/`UPDATED`/`DELETED` 200, `CREATED` 201.

### API-001 — Hak akses saya

Tanpa parameter. Karyawan biasa menerima 200 dengan `is_admin = false`.

```json
{
  "code": "SUCCESS",
  "message": "Hak akses berhasil ditemukan.",
  "data": {
    "is_admin": true,
    "is_bawaan": false,
    "role": { "id_role": "C00120261202", "nama_role": "Staf Gudang" },
    "modul": ["pemeliharaan", "gudang"],
    "semua_cabang": false,
    "id_cabang": ["CB01"]
  }
}
```

Non-admin: `is_admin: false, is_bawaan: false, role: null, modul: [], semua_cabang: false, id_cabang: []`.

### API-002 — Katalog modul

```json
{ "code": "SUCCESS", "message": "Daftar modul berhasil ditemukan.",
  "data": [ { "kode_modul": "daftar_aset", "nama": "Daftar Aset" }, { "kode_modul": "alokasi_ruangan", "nama": "Alokasi Ruangan" } ] }
```

(10 elemen sesuai §7.2.)

### API-003 — Daftar role

Role bawaan paling atas, lalu menurut nama. `modul` role bawaan = seluruh katalog; `jumlah_admin` = admin pemakai.

```json
{
  "code": "SUCCESS",
  "message": "Daftar role berhasil ditemukan.",
  "data": [
    { "id_role": "C00120261201", "nama_role": "Admin Aset", "deskripsi": "Akses penuh ke semua modul dan Pengaturan. Role bawaan, tidak bisa diubah atau dihapus.",
      "is_bawaan": true, "modul": ["daftar_aset", "alokasi_ruangan", "..."], "jumlah_admin": 1 },
    { "id_role": "C00120261202", "nama_role": "Staf Gudang", "deskripsi": "Mengelola gudang dan pemeliharaan",
      "is_bawaan": false, "modul": ["pemeliharaan", "gudang"], "jumlah_admin": 1 }
  ]
}
```

### API-004 — Tambah role

| Field | Wajib | Keterangan |
|---|---|---|
| `nama_role` | Ya | maks 100, unik per company (tanpa membedakan huruf besar/kecil) |
| `deskripsi` | Tidak | maks 255 |
| `modul` | Ya | array minimal 1, kode dari katalog, tanpa duplikat |

```json
{ "nama_role": "Staf Gudang", "deskripsi": "Mengelola gudang dan pemeliharaan", "modul": ["gudang", "pemeliharaan"] }
```

Respons 201 `CREATED` ("Role berhasil ditambahkan.") dengan `data` berisi satu role seperti API-003 (`modul` diurut menurut katalog, `jumlah_admin` 0).

### API-005 — Ubah role

Body sama dengan API-004. Mengganti nama, deskripsi, dan seluruh modul. 200 `UPDATED` ("Role berhasil diperbarui."). Role bawaan: 422; nama sudah dipakai role lain: 409; id tidak ada atau milik company lain: 404.

### API-006 — Hapus role

200 `DELETED` ("Role berhasil dihapus."). Role bawaan: 422 `BUSINESS_RULE_VIOLATION`; masih dipakai admin: 409 `DATA_IN_USE`; tidak ada/company lain: 404.

### API-007 — Daftar admin

Query: `limit` (1–50, default 20), `offset` (≥ 0), `search` (maks 100; mencari `nama_lengkap` atau `nik`, karakter `%` dan `_` di-escape). Urut nama lalu `id_admin` (kolom `id_asset_role_admin`).

```json
{
  "code": "SUCCESS",
  "message": "Daftar admin berhasil ditemukan.",
  "data": {
    "records": [
      { "id_admin": "C00120261201", "id_karyawan": "K045", "nik": "199045", "nama": "Budi Santoso",
        "jabatan": "Staf Logistik", "cabang_karyawan": "Jakarta Pusat", "departemen": "Logistik",
        "role": { "id_role": "C00120261202", "nama_role": "Staf Gudang" }, "jumlah_modul": 2,
        "semua_cabang": false, "cabang": [ { "id_cabang": "CB01", "nama_cabang": "Jakarta Pusat" } ],
        "tgl_input": "2026-12-17 09:15:00", "user_input": "199001 - Dewi Lestari" }
    ],
    "pagination": { "limit": 20, "offset": 0, "next_offset": 1, "has_more": false, "total": 2 }
  }
}
```

`role` bernilai `null` untuk admin tanpa role valid. Untuk `semua_cabang = true`, `cabang` berisi `[]`.

### API-008 — Cari karyawan

Query: `search` (wajib, 2–100 karakter), `limit` (1–50, default 20). Hanya karyawan aktif satu company yang belum ada di `asset_role_admin`.

```json
{ "code": "SUCCESS", "message": "Karyawan berhasil ditemukan.",
  "data": [ { "id_karyawan": "K045", "nik": "199045", "nama": "Budi Santoso", "jabatan": "Staf Logistik", "cabang": "Jakarta Pusat", "departemen": "Logistik" } ] }
```

### API-009 — Opsi admin

```json
{ "code": "SUCCESS", "message": "Opsi admin berhasil ditemukan.",
  "data": { "roles": [ { "id_role": "C00120261201", "nama_role": "Admin Aset", "is_bawaan": true, "modul": ["daftar_aset", "..."] } ],
            "cabang": [ { "id_cabang": "CB01", "nama_cabang": "Jakarta Pusat" } ] } }
```

### API-010 — Tambah admin

| Field | Wajib | Keterangan |
|---|---|---|
| `id_karyawan` | Ya | maks 150 |
| `id_role` | Ya | maks 50, role milik company |
| `semua_cabang` | Ya | boolean |
| `id_cabang` | Tidak | array `id_cabang` (maks 50 per elemen); wajib berisi bila `semua_cabang = false` dan role bukan bawaan |

```json
{ "id_karyawan": "K045", "id_role": "C00120261202", "semua_cabang": false, "id_cabang": ["CB01"] }
```

201 `CREATED` ("Admin berhasil ditambahkan.") dengan `data` satu record seperti API-007.

### API-011 — Ubah admin

Body seperti API-010 tanpa `id_karyawan` (karyawan tidak bisa diganti). 200 `UPDATED` ("Admin berhasil diperbarui."). Admin tidak ditemukan atau milik company lain: 404.

### API-012 — Cabut admin

200 `DELETED` ("Akses admin berhasil dicabut."). Akun sendiri atau Admin Aset terakhir: 422; tidak ada/company lain: 404. Pesan Inggris tersedia untuk semua pesan di atas lewat `locale = en`.

### API-013 — Summary admin (terdampak v1.1, bukan endpoint `akses/*`)

`GET asset/summary` dijaga `asset.admin`: semua admin valid lolos (role bawaan maupun role non-bawaan tanpa `daftar_aset`); bukan admin: `403 FORBIDDEN` "Pengguna tidak memiliki akses admin aset." Isi response disaring per modul menurut tabel di §21.5; key tetap ada dengan nilai 0 atau `[]`, dan batas cabang `asset_role_admin.id_cabang` tetap berlaku. Contoh: role "Staf Gudang" (`pemeliharaan` + `gudang`) menerima 200 dengan `total_asset` 0, `asset_tersedia` 0 dan `gudang_relokasi_perlu_proses`/`pemeliharaan_perlu_proses` terisi, sedangkan blok `alokasi_*` bernilai 0.

Tidak dihitung dalam 12 endpoint `akses/*`; endpoint `data`, `data/{id}`, `data/{id}/log`, dan `label` tetap `403` untuk role tanpa `daftar_aset`.

---

## 25. Mobile Architecture

| Lapisan | File (`MOBILE/lib/`) |
|---|---|
| Service | `Repository/Service/assetAksesApi.dart` (`AssetAksesApi`, basis `asset/akses`) |
| Model | `Repository/Model/Asset/mAssetAkses.dart` (`AssetModul`, `AssetAkses`, `AssetAksesRole`, `AssetAksesAdmin`, `AssetAksesAdminPage`, `AssetAksesKaryawan`, `AssetAksesOpsi`, ekstensi `AssetSummaryAkses.dibatasi`) |
| BLoC global | `Bloc/Asset/AssetAksesBloc.dart` (`LoadAssetAkses`, `ResetAssetAkses`) |
| BLoC halaman | `Bloc/Asset/AssetHakAksesBloc.dart` (`LoadHakAksesAdmin`, `SearchHakAksesAdmin`, `LoadMoreHakAksesAdmin`, `LoadHakAksesRole`) |
| UI | `UI/Modul/Asset/HakAkses/HalamanAssetHakAkses.dart`, `AssetHakAksesSheets.dart`; gerbang `UI/Modul/Asset/Shared/Widgets/AssetAksesGate.dart` |
| Provider global | `Bloc/AppBlocProvider.dart` (`AssetAksesBloc` dibuat sekali di tingkat aplikasi); reset di `Bloc/AuthBloc.dart` |
| Route | `/asset_admin_hak_akses` (`halamanAssetAdminHakAkses` di `Setting/router.dart`), navigasi `NavigateToAssetHakAkses` |
| Teks | grup `hak_akses` di `assets/id/asset.json` dan `assets/en/asset.json` (77 kunci, sama di kedua bahasa) |

---

## 26. Mobile Screen

### 26.1 Hak Akses (hanya Admin Aset bawaan)
App bar "Hak Akses" dengan tombol **+** (Tambah Admin atau Tambah Role mengikuti tab) dan dua tab: **Admin** dan **Master Role**. Bila server sudah menjawab bahwa pengguna bukan Admin Aset bawaan, tab dan tombol disembunyikan dan tampil pesan "Hanya Admin Aset bawaan yang dapat mengelola hak akses."

- **Tab Admin:** kolom cari (nama/NIK, tunda 400 ms), kartu per admin (nama, NIK, jabatan, chip role atau "Tanpa akses", "n modul", "Semua Cabang" atau "n cabang"), menu titik tiga **Ubah Akses** dan **Hapus**, muat lanjut 20 per halaman saat menggulir mendekati akhir, keadaan kosong, galat dengan Coba Lagi.
- **Tab Master Role:** kartu per role (nama, deskripsi, lencana "Bawaan", "n admin", modul), tombol **Ubah Role** dan **Hapus**.

### 26.2 Sheet Tambah/Ubah Admin
Karyawan (cari minimal 2 huruf, pilih, kartu NIK/jabatan/cabang/departemen, tombol Ganti; pada Ubah Akses karyawan tidak dapat diganti), Role (pilihan, menampilkan modul pada role itu), Cakupan Cabang (**Semua Cabang** / **Cabang Tertentu** dengan daftar cabang; terkunci pada Semua Cabang bila role bawaan, disertai penjelasan), catatan "Perubahan hak akses berlaku langsung.", tombol Simpan.

### 26.3 Sheet Tambah/Ubah Role
Nama Role (maks 100, wajib), Deskripsi (maks 255, opsional), checklist "Modul yang boleh dibuka" (minimal satu), peringatan "Perubahan berlaku langsung untuk n admin." bila role sedang dipakai.

### 26.4 Penyembunyian menu per modul
Beranda admin, halaman gabungan, dan Tinjauan menampilkan hanya yang diizinkan (§37 dan §28). Beranda memuat ringkasan untuk semua admin valid; kartu **Semua Aset**, pencarian data aset hasil scan QR, dan Pasang Label tetap hanya untuk `daftar_aset`.

### 26.5 Mockup web admin
⚠️ Belum ditemukan: mockup web admin untuk Hak Akses (tab Admin dan Master Role, Tambah Admin, Ubah Akses, Hapus Admin, Tambah/Ubah Role) **belum dibangun di workspace ini**. Mockup tersebut direncanakan memakai endpoint `asset/akses/*` yang sama dengan mobile.

---

## 27. Mobile → API

| Aksi | Panggilan |
|---|---|
| Masuk Beranda Aset, tarik-segarkan, Coba Lagi | `GET asset/akses/saya` |
| Buka Hak Akses | `GET asset/akses/admin?limit=20&offset=0[&search=]` dan `GET asset/akses/role` + `GET asset/akses/modul` |
| Muat lanjut / cari admin | `GET asset/akses/admin?...` |
| Buka sheet admin | `GET asset/akses/admin/options` |
| Cari karyawan di sheet | `GET asset/akses/admin/karyawan?search=` (hanya bila ≥ 2 huruf) |
| Simpan admin | `POST asset/akses/admin` atau `PUT asset/akses/admin/{id}` |
| Hapus admin | `DELETE asset/akses/admin/{id}` |
| Simpan role | `POST asset/akses/role` atau `PUT asset/akses/role/{id}` |
| Hapus role | `DELETE asset/akses/role/{id}` |
| Setelah tulis sukses | Daftar admin dan daftar role dimuat ulang |

Id pada path di-encode (`Uri.encodeComponent`).

---

## 28. API → Mobile

| Respons | Tampilan |
|---|---|
| `akses/saya` sukses | `AssetAkses` dimuat; `isAdmin` menentukan **pengenal admin** (bukan lagi `summary`) |
| `akses/saya` `FORBIDDEN`/`UNAUTHORIZED` | Dianggap bukan admin yang sah (`AssetAkses.bukanAdmin`) |
| `akses/saya` gagal jaringan | Akses terverifikasi sebelumnya dipertahankan; bila belum pernah berhasil, tetap kosong (menu admin tersembunyi) |
| `akses/admin` 403 | Pesan "tidak berwenang" tanpa tombol coba lagi |
| Galat lain | Pesan dengan Coba Lagi |
| Tulis ditolak (422/409/404) | Pesan server tampil di snackbar atau di sheet; sheet tetap terbuka |
| `GET asset/summary` | Dimuat untuk semua admin valid (`ringkasanBolehDimuat`: tidak dipanggil bila `akses/saya` sudah menyatakan bukan admin); server menyaring per modul, mobile membatasi lagi lewat `AssetSummary.dibatasi(akses)` (lapis kedua) |

Peta modul di mobile: lihat §37. Pemetaan `perlu_proses_tab` memakai heuristik nama jenis (RISK-008).

---

## 29. Mapping Mobile → API → Database

| Mobile | Field API | Kolom |
|---|---|---|
| Karyawan | `id_karyawan` | `asset_role_admin.id_karyawan` |
| Role | `id_role` | `asset_role_admin.id_asset_role_m` |
| Semua Cabang / Cabang Tertentu | `semua_cabang` | `asset_role_admin.id_cabang` (`all` atau CSV) |
| Cabang dipilih | `id_cabang[]` | `asset_role_admin.id_cabang` (CSV terurut) |
| Nama Role | `nama_role` | `asset_role_m.nama_role` |
| Deskripsi | `deskripsi` | `asset_role_m.deskripsi` |
| Checklist modul | `modul[]` | baris `asset_role_akses`, kode lewat `asset_role_modul_m.kode_modul` |
| (JWT) | - | `user_input`/`user_update` (`nik - nama`), `id_company` diisi server |

---

## 30. Mapping Database → API → Mobile

| Kolom | Field API | Tampilan |
|---|---|---|
| `asset_role_m.nama_role` | `role.nama_role` / `nama_role` | Chip role, kartu role |
| `asset_role_m.flag_default` | `is_bawaan` | Lencana "Bawaan"; tombol Ubah/Hapus nonaktif; cakupan cabang terkunci |
| `asset_role_modul_m.kode_modul` | `modul[]` | Checklist; nama dari katalog API, cadangan teks lokal `modul_<kode>` |
| jumlah `asset_role_admin` per role | `jumlah_admin` | "n admin"; Hapus nonaktif bila > 0 |
| `asset_role_admin.id_asset_role_admin` | `id_admin` | Id admin pada daftar dan pada route ubah/hapus |
| `asset_role_m.id_asset_role_m` | `id_role` | Id role pada daftar role dan opsi |
| `asset_role_admin.id_cabang` | `semua_cabang`, `cabang[]` | "Semua Cabang" / "n cabang" |
| `data_karyawan.nik`, `nama_lengkap` | `nik`, `nama` | Kartu admin |
| `master_jabatan.nama`, `master_cabang.nama`, `master_departemen.nama` | `jabatan`, `cabang_karyawan`, `departemen` | Kartu admin |
| (tidak ada role valid) | `role: null` | Chip "Tanpa akses" |

---

## 31. Validation

### 31.1 Mobile
- Tambah admin: karyawan wajib dipilih, role wajib, cabang minimal satu bila "Cabang Tertentu" dan role bukan bawaan.
- Pencarian karyawan 1 huruf tidak mengirim request, tampil petunjuk "Ketik minimal 2 huruf untuk mencari."
- Role: nama wajib (maks 100), deskripsi maks 255, minimal satu modul.
- Tombol Simpan nonaktif selama opsi belum termuat atau sedang mengirim.

### 31.2 Backend
Lihat §9 dan §24. Ringkas: `nama_role` required maks 100; `deskripsi` maks 255; `modul` array min 1 dengan `modul.*` distinct dan `in` katalog; `id_role` required maks 50; `semua_cabang` required boolean; `id_cabang.*` maks 50; `id_karyawan` required maks 150 (tambah); daftar admin `limit` 1–50, `offset` ≥ 0, `search` maks 100; cari karyawan `search` 2–100. Pesan validasi tersedia id/en.

### 31.3 Database
Unik `(id_company, nama_role)` pada `asset_role_m`, `(id_company, id_asset_role_m, id_asset_role_modul_m)` pada `asset_role_akses`, dan `kode_modul` pada `asset_role_modul_m`. Tidak ada FK.

---

## 32. Error Handling

| Kondisi | HTTP | Kode |
|---|---|---|
| Tanpa konteks login | 401 | `UNAUTHORIZED` |
| Bukan admin valid, modul tidak dipegang, atau bukan role bawaan pada endpoint pengaturan | 403 | `FORBIDDEN` |
| Validasi input | 422 | `VALIDATION_ERROR` (per field di `errors`) |
| Role/admin tidak ditemukan atau milik company lain (ubah/hapus) | 404 | `NOT_FOUND` |
| Nama role sudah dipakai; karyawan sudah admin | 409 | `DUPLICATE_DATA` |
| Hapus role yang masih dipakai | 409 | `DATA_IN_USE` |
| Role bawaan diubah/dihapus; karyawan tidak aktif; role tidak ditemukan saat tambah/ubah admin; cabang tidak valid; hapus/turunkan akun sendiri atau Admin Aset terakhir; nomor urut penuh | 422 | `BUSINESS_RULE_VIOLATION` |
| Kegagalan sistem | 500 | `SYSTEM_ERROR` (dicatat di log; pesan "Terjadi kesalahan saat memproses hak akses admin.") |

Di mobile, pesan server ditampilkan apa adanya; gagal baca `akses/saya` karena jaringan tidak menghapus akses yang sudah terverifikasi.

---

## 33. Audit Trail

`asset_role_m` dan `asset_role_admin` menyimpan `user_input` dan `user_update` (`nik - nama` pemanggil) serta `tgl_input` dan `tgl_update`. Role bawaan hasil seed mencatat `user_input = 'sistem'`. Menghapus admin atau role adalah **hapus fisik** tanpa jejak: tidak ada entri `asset_trx_log` maupun arsip. Perubahan modul role menimpa baris `asset_role_akses` tanpa riwayat.

---

## 34. Notification

Fitur ini **tidak mengirim notifikasi** saat role atau admin berubah. Yang diubah adalah penerima notifikasi fitur lain: `AssetNotification::adminRecipients` hanya memilih admin valid (aktif, role company sama) yang memegang modul tabel transaksi terkait (`MODUL_ADMIN`: karyawan, ruangan, pemeliharaan, gudang, disposal). Tabel yang tidak terdaftar di `MODUL_ADMIN` hanya disaring role valid dan aktif (RISK-014).

---

## 35. Security

- JWT wajib; `id_company` dan `id_karyawan` berasal dari token, tidak dari input.
- Hak akses dibaca dari DB pada setiap request, jadi pencabutan berlaku tanpa menunggu token kedaluwarsa.
- Fail-closed pada role kosong, role company lain, dan karyawan nonaktif.
- Seluruh query role/admin dibatasi `id_company`; role atau admin company lain diperlakukan seperti tidak ada (404).
- Endpoint pengaturan hanya role bawaan; `akses/saya` sengaja terbuka untuk semua karyawan tetapi hanya mengembalikan data milik pemanggil.
- Penulisan memakai transaksi dan kunci company untuk mencegah balapan (mis. dua admin menghapus Admin Aset sekaligus).
- Mobile menyembunyikan menu sebagai kenyamanan; **penentu tetap server** (403).
- Grup route `pendamping` hanya memeriksa admin valid, bukan modul tertentu (RISK-004).

---

## 36. Manual Book User/Admin

### A. Membuat role
1. Beranda Aset → **Hak Akses** → tab **Master Role**.
2. Ketuk **+**, isi nama role (mis. "Staf Gudang"), deskripsi bila perlu.
3. Centang modul yang boleh dibuka (minimal satu), ketuk **Simpan**.

### B. Menambah admin
1. Tab **Admin** → **+**.
2. Cari karyawan (nama atau NIK, minimal 2 huruf), pilih.
3. Pilih role. Pilih **Semua Cabang** atau **Cabang Tertentu** dan centang cabangnya (role Admin Aset selalu semua cabang).
4. Ketuk **Simpan**. Akses berlaku langsung.

### C. Mengubah atau mencabut akses
1. Di kartu admin, ketuk titik tiga → **Ubah Akses** (ganti role/cabang) atau **Hapus** (cabut akses; data karyawan dan riwayat tetap).
2. Role dapat diubah modulnya lewat **Ubah Role**; admin yang memakainya terdampak langsung.

### D. Bila muncul pesan
- "Role masih dipakai n admin": pindahkan admin ke role lain dulu.
- "Role bawaan tidak dapat diubah atau dihapus": gunakan role lain.
- "Nama role sudah dipakai": pakai nama berbeda.
- "Anda tidak dapat menghapus akses admin akun sendiri" / "Admin Aset terakhir ...": tambahkan Admin Aset lain lebih dulu.
- Admin yang menu atau datanya hilang: periksa role dan cakupan cabangnya di tab Admin.

---

## 37. Kondisi Button

| Layar | Tombol | Aktif bila |
|---|---|---|
| Hak Akses | + (app bar) | Tidak ditolak server (server belum menjawab "bukan bawaan") |
| Kartu admin | Ubah Akses, Hapus | Selalu tersedia; server menolak akun sendiri/Admin Aset terakhir |
| Kartu role | Ubah Role | Role bukan bawaan |
| Kartu role | Hapus | Role bukan bawaan **dan** `jumlah_admin` = 0 (alasan tampil di bawah tombol) |
| Sheet admin | Simpan | Opsi role/cabang sudah termuat dan tidak sedang mengirim |
| Sheet admin | Ganti (karyawan) | Pada Tambah Admin |
| Sheet admin | Toggle cakupan cabang | Terkunci "Semua Cabang" bila role bawaan |
| Sheet role | Simpan | Tidak sedang mengirim |

Menu beranda admin menurut modul (`AssetAkses.bisaSalahSatu`):

| Menu | Tampil bila memegang salah satu |
|---|---|
| Alokasi, Penarikan, Tinjauan | `alokasi_karyawan`, `alokasi_ruangan` |
| Pemeliharaan | `pemeliharaan`, `disposal`, `gudang` |
| Relokasi | `alokasi_ruangan`, `gudang` |
| Pasang Label | `daftar_aset` |
| Hak Akses | Role bawaan saja (`adalahAdminBawaan`) |
| Kartu Semua Aset, scan QR data aset | `daftar_aset` |

Halaman gabungan: Pemeliharaan (tab Servis Berkala, Aset Rusak, Perbaikan, Klaim = `pemeliharaan`; Aset Hilang = `gudang`; Disposal = `disposal`), Relokasi (tab Ruangan = `alokasi_ruangan`; tab Gudang = `gudang`), Alokasi/Add (tab Karyawan = `alokasi_karyawan`; tab Ruangan = `alokasi_ruangan`). Halaman yang seluruh modulnya ditolak menampilkan "Anda tidak memiliki akses ke menu ini."

---

## 38. Testing Scenario

| ID | Skenario | Diuji oleh |
|---|---|---|
| TC-01 | Admin tanpa role dan role company lain ditolak (fail-closed) | API middleware |
| TC-02 | Role tanpa modul ditolak dengan pesan id/en; role dengan modul lolos, modul lain ditolak | API middleware |
| TC-03 | Role bawaan lolos semua modul; Pengaturan hanya role bawaan | API middleware |
| TC-04 | Non-admin dan karyawan nonaktif ditolak; hak akses dibaca dari DB tiap request | API middleware |
| TC-05 | Cakupan cabang tetap berlaku dan `accessError` lapis kedua | API middleware |
| TC-06 | `akses/saya` untuk admin bawaan, role biasa, dan non-admin | API middleware |
| TC-07 | Pemetaan route admin ke modul dan route tanpa middleware admin (pendamping, saya, karyawan) | API middleware |
| TC-08 | Setiap route admin asset punya gerbang modul, pengaturan, atau `asset.admin` khusus summary (176 route diperiksa) | API admin |
| TC-09 | Daftar modul dan role (bawaan paling atas), endpoint pengaturan ditolak non-admin | API admin |
| TC-10 | Tambah/ubah/hapus role: validasi, nama unik per company, role bawaan, role terpakai | API admin |
| TC-11 | Daftar admin: paginasi, pencarian, batas company; opsi karyawan dan opsi admin | API admin |
| TC-12 | Tambah admin: simpan CSV cabang, bawaan memaksa `all`, aturan penolakan | API admin |
| TC-13 | Ubah admin: role/cabang; Admin Aset terakhir tidak boleh diturunkan; admin nonaktif tidak dihitung | API admin |
| TC-14 | Hapus admin: akun sendiri dan Admin Aset terakhir ditolak; hanya baris `asset_role_admin` | API admin |
| TC-15 | Penerima notifikasi: hanya role valid, aktif, pemegang modul | API admin |
| TC-16 | Summary dibatasi modul (daftar_aset saja; hanya modul dipegang terisi; role tanpa daftar_aset: `total_asset` dan hitungan status 0; role terbatas tidak menjalankan query tabel modul lain) | API `AssetAdminBerjalanTest` (9 test, termasuk kompatibilitas key lama) |
| TC-17 | Parsing model akses, `bisaModul`, `ditolakModul`, tombol hapus role, paginasi, ringkasan dibatasi | Mobile model (19) |
| TC-18 | Cache akses: muat, reset, hasil basi diabaikan, gagal jaringan, FORBIDDEN, hak akses dicabut | Mobile bloc (20) |
| TC-19 | Hak Akses: daftar, kosong, galat, 403, terkunci non-bawaan, form admin/role, hapus, menu beranda per role | Mobile widget (24) |
| TC-20 | `asset.admin` lolos untuk semua admin valid (bawaan, Staf Gudang, role tanpa modul) dan ditolak untuk non-admin, role company lain, tanpa role; `asset.modul` tanpa kode ditolak termasuk role bawaan | API `AssetAksesMiddlewareTest` |
| TC-21 | Role gudang: `summary` dijawab 200 lewat controller dengan hanya blok `gudang_relokasi_*` terisi (`total_asset` 0, key sama dengan role bawaan); `data`, `data/{id}`, `data/{id}/log`, `label` dijawab 403 lewat request nyata; admin tanpa role dan non-admin dijawab 403 di `summary` | API `AssetAksesMiddlewareTest` (request nyata) + `AssetAdminBerjalanTest` (controller) |
| TC-22 | Admin role gudang: hanya Pemeliharaan + Relokasi, ringkasan tetap dimuat; non-admin: ringkasan tidak dipanggil | Mobile widget (24) |
| TC-23 | Summary lewat controller membatasi cabang: admin `all` melihat 5 aset dan 2 peminjaman pending, admin CB1 hanya 2 aset dan `P-CB1`, admin CB2 hanya 3 aset dan `P-CB2`; role gudang terbatas CB1 tanpa `daftar_aset` mendapat `total_asset` 0 | API `AssetAdminBerjalanTest` (`test_controller_summary_membatasi_cabang_aset_dan_pending`) |
| TC-24 | Summary role `pemeliharaan` saja: hanya blok `pemeliharaan_*`, `garansi_*`, `perbaikan_*` yang terisi | API `AssetAdminBerjalanTest` (`test_controller_summary_role_pemeliharaan_saja_hanya_blok_pemeliharaan_terisi`) |

**Belum diuji:** respons 200 `GET asset/summary` untuk role gudang lewat request HTTP nyata penuh (middleware lewat request nyata, isi lewat pemanggilan controller), server nyata dan MariaDB (test memakai SQLite, termasuk `lockForUpdate`), perangkat fisik, SQL seed/backfill, layout sheet panjang di layar kecil, web admin.

---

## 39. Temuan Ketidaksesuaian

| ID | Temuan |
|---|---|
| INC-01 | Aturan yang dirumuskan "akun sendiri tidak bisa dihapus/diturunkan" hanya berlaku penuh untuk **hapus**. Untuk **turun role**, kode hanya menolak bila tidak ada Admin Aset aktif lain; bila ada, menurunkan diri sendiri diizinkan (test `test_update_admin_mengubah_role_dan_cabang` memang mengujinya). Cabang kode "Admin Aset terakhir tidak dapat dihapus" pada hapus praktis tidak tercapai lewat HTTP karena pemanggil sendiri adalah Admin Aset aktif lain; yang menolak lebih dulu adalah aturan akun sendiri |
| INC-02 | `diagram-asset.dbml` menulis `ref: > asset_role_m.id_asset_role_m` pada `asset_role_admin.id_asset_role_m` dan `asset_role_akses.id_asset_role_m` (serta `asset_role_akses.id_asset_role_modul_m` ke `asset_role_modul_m`), sedangkan SQL tidak membuat foreign key (komentar SQL: validasi di API) |
| INC-03 | Backfill SQL mengubah **cakupan cabang** admin lama menjadi `all` (bukan hanya menambah role). Ini keputusan user 17 Des 2026, tetapi mengubah perilaku admin lama yang tadinya dibatasi cabang |
| INC-04 | Katalog memuat empat modul (`stock_opname`, `penyusutan`, `laporan`, `master_data`) yang belum punya endpoint atau menu; role yang hanya berisi modul itu menghasilkan admin valid tanpa menu apa pun |
| INC-05 | Daftar admin menampilkan baris admin walau karyawannya sudah nonaktif; mobile tidak menandai bahwa akses mereka sebenarnya tidak berlaku (`aksesAdmin` mensyaratkan karyawan aktif) |

---

## 40. Edge Case

| Kasus | Perilaku |
|---|---|
| Admin tanpa role (`id_asset_role_m` kosong) | Dianggap bukan admin; tampil "Tanpa akses"; bisa diperbaiki lewat Ubah Akses |
| Role company lain pada `asset_role_admin` | Dianggap tanpa akses |
| Admin diubah role-nya saat sedang memakai aplikasi | Request berikutnya langsung memakai modul baru; menu di mobile baru menyesuaikan saat Beranda dimuat ulang (RISK-015) |
| Karyawan admin menjadi nonaktif | Akses hilang, baris tetap ada di daftar admin |
| Dua baris `asset_role_admin` untuk satu karyawan (data lama) | Modul dan cabang digabung; role bawaan didahulukan |
| Cabang CSV melebihi 150 karakter | Ditolak; gunakan Semua Cabang |
| Memilih cabang milik company lain atau tidak ada | 422 "Ada cabang yang tidak valid." |
| Role bawaan dipilih dengan `semua_cabang = false` | Disimpan `all` |
| Dua admin menulis bersamaan | Dikunci per company (`master_company` `lockForUpdate`) |
| Role yang hanya berisi modul belum aktif | Admin valid tetapi tidak ada menu |
| Nomor urut ke-100 dalam sebulan | 422 batas nomor |
| Admin tanpa `daftar_aset` | Beranda memanggil summary (200): blok modulnya terisi, `total_asset` dan hitungan status 0, kartu Semua Aset disembunyikan |
| `akses/saya` gagal sebelum pernah berhasil | Menu admin tersembunyi |

---

## 41. Potential Bug / Technical Risk

### RISK-001 — SQL skema baru dan urutan deploy (TINGGI)
Tanpa keempat tabel baru (`asset_role_modul_m`, `asset_role_m`, `asset_role_akses`, `asset_role_admin`) dan seed master modul, middleware gagal dan **semua endpoint admin asset menjawab 500**. Jalankan SQL **sebelum** deploy API.

### RISK-002 — Belum diuji di server dan perangkat, belum di-commit (TINGGI)
Test memakai SQLite; `lockForUpdate`, seed/backfill, dan perilaku di MariaDB belum terbukti. Perubahan API/mobile masih `M`/`??` di working tree.

### RISK-003 — Backfill mengubah cakupan cabang admin lama menjadi `all` (TINGGI)
Keputusan user 17 Des 2026. Admin lama yang dibatasi cabang akan melihat semua cabang sampai Admin Aset mengubahnya. Tinjau daftar admin setelah SQL dijalankan.

### RISK-004 — Grup route `pendamping` hanya memeriksa admin valid (SEDANG)
Admin dengan modul apa pun (mis. hanya `gudang`) dapat menulis master PIC Pendamping (`POST pendamping`, `POST pendamping/{id}/status`). Keputusan modul untuk Pendamping belum diambil.

### RISK-005 — Company tanpa admin saat migrasi tidak mendapat role bawaan (SEDANG)
Seed hanya untuk `id_company` yang punya admin lama di `asset_admin` atau sudah punya baris `asset_role_admin`. Tidak ada endpoint yang membuat role bawaan atau admin pertama (menambah admin membutuhkan pemanggil admin aktif), jadi company seperti itu butuh bootstrap manual.

### RISK-006 — Nomor urut dua digit per company per bulan, maksimal 99 (RENDAH)
`id_asset_role_m` dan `id_asset_role_admin` penuh pada urutan ke-99 dalam satu bulan (422).

### RISK-007 — `perlu_proses_tab` tetap dihitung lalu dinolkan (SEDANG)
Biaya query tetap ada untuk admin yang tidak memegang modul terkait; hanya blok modul lain yang dilewati query-nya. Sejak v1.1 summary dibuka untuk semua admin valid, jadi biaya ini kini juga dibayar oleh admin tanpa `daftar_aset` (mis. Staf Gudang) pada setiap muat beranda.

### RISK-008 — Heuristik pemetaan `perlu_proses_tab` di mobile (SEDANG)
`_tabDiizinkan` menebak modul dari nama jenis (`pemeliharaan`, `garansi`, `perbaikan`, `gudang`, awalan `ruangan_`). Jenis baru dengan nama lain jatuh ke `alokasi_karyawan`.

### RISK-009 — Admin tanpa `daftar_aset` tidak mendapat badge dan ringkasan (DITUTUP di v1.1)
Temuan v1.0: `GET asset/summary` dijaga `daftar_aset`, sehingga admin gudang murni tidak menerima badge Pemeliharaan/Relokasi di beranda. Sejak v1.1 summary memakai `asset.admin` dan disaring per modul, sehingga badge modul yang dipegang tampil. Risiko yang tersisa ada di RISK-007 dan RISK-018.

### RISK-010 — Query hak akses berulang per request admin (RENDAH–SEDANG)
`isAdmin` kini memakai satu join, tetapi middleware dan `accessError` masing-masing membaca hak akses, ditambah satu query cabang: tiga query per request admin.

### RISK-011 — Layout sheet panjang belum dicoba di layar kecil nyata (RENDAH)
Sheet admin dengan banyak cabang dan sheet role dengan 10 modul diuji di widget test, bukan perangkat.

### RISK-012 — Lima tes mobile lama gagal, tidak terkait fitur ini (RENDAH)
`asset_data` "retries language load", `asset_peminjaman` "receive action confirms handover", `asset_retur_ruangan` "admin approved handover receives into the chosen warehouse", dan dua tes "menu Pemeliharaan Ruangan PIC" di `asset_beranda_test`. Dijalankan 17 Des 2026: `flutter test test/asset` = 1682 lulus, 5 gagal (hanya kelima tes itu).

### RISK-013 — Hash kontrak route diperbarui (SEDANG)
`tests/Routing/RouteContractTest` kini 617 route dan hash `f827544546c7...`. Karena middleware setiap route admin berubah, hash lama tidak lagi membuktikan route lain tidak bergeser; hash baru mencakup seluruh perubahan di working tree (bukan hanya fitur ini).

### RISK-014 — Tabel transaksi baru yang lupa didaftarkan di `MODUL_ADMIN` (SEDANG)
Notifikasi untuk tabel itu hanya disaring role valid + aktif, jadi admin tanpa modul terkait tetap menerimanya.

### RISK-015 — Cache akses mobile tidak dimuat ulang setelah perubahan (RENDAH)
`AssetAksesBloc` dimuat saat Beranda dibuka atau tarik-segarkan/Coba Lagi. Admin yang aksesnya diubah melihat menu lama sampai itu; server tetap menolak dengan 403.

### RISK-016 — Hapus fisik tanpa jejak (RENDAH–SEDANG)
Admin atau role yang dihapus tidak meninggalkan riwayat.

### RISK-017 — Charset latin1 (RENDAH)
`nama_role` atau `deskripsi` dengan emoji kemungkinan ditolak database (belum diuji).

### RISK-018 — Urutan rilis API dan MOBILE v1.1 (SEDANG)
Mobile v1.1 memuat summary untuk semua admin valid. Dengan API lama (summary masih `asset.modul:daftar_aset`) admin tanpa `daftar_aset` menerima 403 dan beranda gagal memuat ringkasan tanpa pesan yang jelas. Rilis API lebih dulu, baru MOBILE. Admin yang memegang `daftar_aset` tidak terpengaruh.

### RISK-019 — Cakupan cabang di summary hanya dibuktikan sebagian (RENDAH)
Pembatasan cabang pada `GET asset/summary` terbukti oleh tes controller untuk `total_asset`, hitungan status aset, dan blok peminjaman karyawan (admin `all` lawan CB1/CB2, role gudang terbatas tanpa `daftar_aset`). Blok transaksi lain memakai mekanisme cabang yang sama (`batasiCabangAdmin`) tetapi tidak dites per blok.


### RISK-020 — Skema baru belum diuji di MariaDB (SEDANG)
Tes API memakai SQLite, jadi sintaks SQL (subquery `MAX`/`LPAD` pada `INSERT ... SELECT`, `GROUP BY` pada salin admin lama), collation latin1, dan idempotensi dua kali jalan belum terbukti. Seed modul memakai `ON DUPLICATE KEY UPDATE`: baris ber-id 1 sampai 10 yang sudah ada ditimpa. Jalankan bagian 0 (pra-migrasi) lebih dulu dan cocokkan bentuk tabel dengan `DESCRIBE`.

### RISK-021 — Dua sumber katalog modul (RENDAH)
Kode modul ada di `AssetAkses_m::KATALOG_MODUL` (validasi dan urutan) dan di `asset_role_modul_m.kode_modul` (master). Nilainya harus sama dan tidak boleh diubah karena dipakai route `asset.modul:<kode>` dan mobile. Tes `AssetAksesAdminTest` membandingkan master tes dan seed SQL dengan katalog, tetapi tidak membandingkan database sungguhan.

### RISK-022 — Tabel `asset_admin` lama masih ada (RENDAH)
API tidak lagi membaca `asset_admin`; tabel lama hanya sisa data dan baru dihapus lewat bagian 10 SQL (opsional, terpisah). Admin yang ditambahkan ke tabel lama oleh sistem lain tidak otomatis menjadi admin di skema baru. ⚠️ Belum diperiksa apakah ada sistem lain yang masih membaca atau menulis `asset_admin`.

---

## 42. Dependency

| Komponen | Dipakai untuk |
|---|---|
| `Asset_c` / `Asset_m` | `accessError`, `isAdmin`, `cabangAdmin`, `lockCompany`, `nextSequence`, `findActiveKaryawan`, `findAssetAdmin` |
| `ApiResponse` | Kode respons dan pemetaan HTTP |
| `Localization`, `jwt.api`, `jwt.ctx` | Locale dan konteks login |
| `data_karyawan`, `master_cabang`, `master_departemen`, `master_jabatan`, `master_company` | Info karyawan, cabang, kunci company |
| `AssetAdmin_m::getSummary`, `AssetNotification` | Pemakai hak akses (filter per modul) |
| `AssetAksesGate`, `showAssetFormSheet`, `showAssetConfirmDialog` | Gerbang dan sheet/dialog bersama di mobile |
| Aplikasi web | ⚠️ Belum ditemukan (belum dibangun) |

---

## 43. Source Code Reference

| File | Isi |
|---|---|
| `API/app/Models/Asset/AssetAkses_m.php` | Katalog, baca hak akses, kelola role/admin |
| `API/app/Http/Controllers/Asset/Admin/AssetAdminAkses_c.php` | 12 endpoint, validasi, penanganan error |
| `API/app/Http/Middleware/AssetModulAccess.php`, `AssetPengaturanAccess.php` | Gerbang |
| `API/app/Support/Asset/AssetAksesException.php` | Penolakan dengan kode response |
| `API/app/Http/Middleware/AssetAdminAccess.php` | Gerbang `asset.admin` (admin valid tanpa syarat modul) |
| `API/app/Models/Asset/Asset_m.php`, `API/app/Http/Controllers/Asset/Asset_c.php` | `isAdmin`, `cabangAdmin`, `accessError` |
| `API/app/Http/Controllers/Asset/AssetAdmin_c.php`, `API/app/Models/Asset/AssetAdmin_m.php` | Summary tersaring modul |
| `API/app/Support/Asset/AssetNotification.php` | `adminRecipients`, `MODUL_ADMIN` |
| `API/config/route_middleware.php` | Alias `asset.admin`, `asset.modul`, `asset.pengaturan` |
| `API/routes/modules/asset/RouteAsset.php`, `API/routes/modules/asset/README.md` | Middleware per group, pemetaan prefix |
| `API/tests/Asset/AssetAksesMiddlewareTest.php`, `AssetAksesAdminTest.php`, `AksesSchema.php` | 14 + 19 test, skema SQLite |
| `API/tests/Asset/AssetAdminBerjalanTest.php` | 9 test summary tersaring (dari 23) |
| `API/tests/TestCase.php`, `API/tests/Routing/*` | Hook role bawaan fixture, kontrak route |
| `API/diagram-asset.dbml` | `asset_role_modul_m`, `asset_role_m`, `asset_role_akses`, `asset_role_admin` |
| `Claude outputs/sql-asset-role-akses.sql` | DDL, seed, backfill, rollback |
| `MOBILE/lib/Repository/Model/Asset/mAssetAkses.dart` | Model akses dan pembatasan summary |
| `MOBILE/lib/Repository/Service/assetAksesApi.dart` | Panggilan API |
| `MOBILE/lib/Bloc/Asset/AssetAksesBloc.dart`, `AssetHakAksesBloc.dart` | Cache akses global dan state halaman |
| `MOBILE/lib/UI/Modul/Asset/HakAkses/` | Halaman dan sheet |
| `MOBILE/lib/UI/Modul/Asset/Shared/Widgets/AssetAksesGate.dart` | Pembaca akses dan tampilan ditolak |
| `MOBILE/lib/Bloc/AuthBloc.dart`, `AppBlocProvider.dart`, `lib/Setting/router.dart` | Reset saat login/logout, provider global, route |
| `MOBILE/lib/UI/Modul/Asset/Beranda/AssetAdminBeranda.dart`, `HalamanBerandaAsset.dart` | Menu per modul, pengenal admin |
| `MOBILE/lib/UI/Modul/Asset/AssetAdmin/*`, `Relokasi/*`, `Pemeliharaan/*` | Halaman gabungan yang menyembunyikan tab |
| `MOBILE/assets/id/asset.json`, `assets/en/asset.json` | Grup `hak_akses` |
| `MOBILE/test/asset/asset_akses_model_test.dart`, `asset_akses_bloc_test.dart`, `asset_hak_akses_widget_test.dart`, `support/asset_akses_fake.dart` | 19 + 20 + 24 test |

---

## 44. Developer Notes

### 44.1 Keputusan desain

- Hak akses dibaca dari DB tiap request (bukan klaim JWT) agar pencabutan langsung berlaku.
- Role bawaan tidak menyimpan modul; kode memakai seluruh katalog sehingga modul baru otomatis masuk role bawaan.
- Fail-closed: role kosong/tidak valid = bukan admin.
- `asset.modul` adalah gerbang kasar per prefix route; `accessError` tetap dipanggil controller sebagai lapis kedua (cabang).
- `asset.admin` (`AssetAdminAccess`) hanya untuk route yang isinya disaring sendiri per modul; saat ini hanya `GET asset/summary`. `asset.modul` tanpa kode ditolak.
- Backfill: admin lama diberi role bawaan **dan** `id_cabang = 'all'` (keputusan user 17 Des 2026).
- Satu sumber katalog: `AssetAkses_m::KATALOG_MODUL`. Mobile memuat katalog dari `akses/modul` dan punya cadangan `AssetModul.semua`.
- Pengenal admin di mobile berasal dari `akses/saya`, bukan dari `summary`.

### 44.2 Menambah modul atau route admin baru

1. Tambah kode di `KATALOG_MODUL` (mobile: `AssetModul` dan teks `modul_<kode>` di kedua `asset.json`).
2. Pasang `asset.modul:<kode>` pada group route baru (test `test_setiap_route_admin_asset_punya_gerbang_modul_atau_pengaturan` akan gagal bila lupa). `asset.admin` hanya diterima test untuk `/asset/summary`.
3. Daftarkan tabel transaksi baru di `AssetNotification::MODUL_ADMIN`.
4. Perbarui pemetaan menu/tab di mobile dan `RouteContractTest`.

### 44.3 Mockup web admin
⚠️ Belum ditemukan: mockup web (Hak Akses: tab Admin dan Master Role, Tambah Admin, Ubah Akses, Hapus Admin, Tambah/Ubah Role) **belum dibangun di workspace ini**. Mockup memakai endpoint `asset/akses/*` yang sama dengan mobile; kontrak ada di §24.

---

## 45. End-to-End Traceability

### 45.1 Jejak ujung ke ujung

| Langkah | Mobile | API | Database |
|---|---|---|---|
| Baca akses sendiri | `AssetAksesBloc` / `LoadAssetAkses` | `AssetAdminAkses_c::getAksesSaya` → `AssetAkses_m::aksesSaya` | baca |
| Daftar admin / role | `AssetHakAksesBloc` | `getAdmin`, `getRole` | baca |
| Tambah/ubah role | `AssetRoleAksesSheet` → `simpanRole` | `storeRole`, `updateRole` | `asset_role_m`, `asset_role_akses` (id modul dibaca dari `asset_role_modul_m`) |
| Tambah/ubah admin | `AssetAdminAksesSheet` → `tambahAdmin`/`ubahAdmin` | `storeAdmin`, `updateAdmin` | `asset_role_admin` |
| Cabut admin / hapus role | `hapusAdmin`, `hapusRole` | `deleteAdmin`, `deleteRole` | hapus baris |
| Gerbang per request | - | `AssetModulAccess`, `AssetPengaturanAccess` | baca |

### 45.2 Penentu hasil

Hak akses sebuah request ditentukan oleh `aksesAdmin` pada saat request itu. Cakupan cabang ditentukan `asset_role_admin.id_cabang` (`all` menang atas daftar).

### 45.3 Kunci lintas flow

Tidak berlaku: fitur ini tidak mengunci aset. Penulisan role/admin hanya mengunci baris `master_company` selama transaksi.

### 45.4 Walkthrough Lengkap dengan Contoh Data

Skenario: company `C001`. **Dewi Lestari** (`K001`, NIK `199001`) adalah Admin Aset (role bawaan). **Budi Santoso** (`K045`, NIK `199045`, Jakarta Pusat) adalah karyawan aktif biasa. Cabang `CB01` Jakarta Pusat dan `CB02` Bandung. Seluruh data sintetis dan diasumsikan SQL sudah dijalankan pada Desember 2026. Tabel di bawah memakai nama kolom database (skema baru); payload JSON tetap memakai `id_role` dan `id_admin`.

#### Data awal

`asset_role_m`:

| id_asset_role_m | nama_role | flag_default | user_input |
|---|---|---|---|
| C00120261201 | Admin Aset | 1 | sistem |

`asset_role_akses`: kosong (role bawaan tidak menyimpan modul).

`asset_role_admin`:

| id_asset_role_admin | id_karyawan | id_asset_role_m | id_cabang |
|---|---|---|---|
| C00120260901 | K001 | C00120261201 | all |

#### Skenario A — Admin Aset menambah Staf Gudang untuk cabang Jakarta Pusat

**Langkah A1 — Buat role**

- **Mobile:** Hak Akses → tab Master Role → **+** → nama "Staf Gudang", modul Pemeliharaan dan Gudang → Simpan.
- **Dikirim:** `POST asset/akses/role` dengan `{"nama_role": "Staf Gudang", "deskripsi": "Mengelola gudang dan pemeliharaan", "modul": ["gudang", "pemeliharaan"]}`.
- **Diproses:** middleware `asset.pengaturan` lolos (Dewi role bawaan); transaksi, kunci `C001`, nama belum dipakai, urut berikutnya `02`; kode `gudang` dan `pemeliharaan` dicari di master `asset_role_modul_m` (id 7 dan 4), kode yang tidak ada di master ditolak (422).
- **Hasil DB:**

`asset_role_m` bertambah `C00120261202 | Staf Gudang | flag_default 0 | user_input "199001 - Dewi Lestari"`.

`asset_role_akses`:

| id_asset_role_m | id_asset_role_modul_m | id_company |
|---|---|---|
| C00120261202 | 7 (gudang) | C001 |
| C00120261202 | 4 (pemeliharaan) | C001 |

- **Diterima:** 201 `CREATED`; `modul` diurut menurut katalog: `["pemeliharaan", "gudang"]`, `jumlah_admin` 0.

**Langkah A2 — Pilih karyawan dan opsi**

- **Dikirim:** `GET asset/akses/admin/karyawan?search=Budi` dan `GET asset/akses/admin/options`.
- **Diterima:** Budi muncul (`K045`, aktif, belum admin); opsi memuat 2 role dan 2 cabang.

**Langkah A3 — Tambah admin**

- **Dikirim:** `POST asset/akses/admin` dengan `{"id_karyawan": "K045", "id_role": "C00120261202", "semua_cabang": false, "id_cabang": ["CB01"]}`.
- **Diproses:** karyawan aktif, satu company, belum admin; role milik company; cabang valid; nomor urut `asset_role_admin` Desember = `01` (urutan per tabel).
- **Hasil DB:** `asset_role_admin` bertambah:

| id_asset_role_admin | id_karyawan | id_asset_role_m | id_cabang | user_input |
|---|---|---|---|---|
| C00120261201 | K045 | C00120261202 | CB01 | 199001 - Dewi Lestari |

- **Diterima:** 201 `CREATED`; record dengan `jumlah_modul` 2, `semua_cabang` false, `cabang` `[CB01 Jakarta Pusat]`.

**Langkah A4 — Budi membuka aplikasi**

- **Dikirim:** `GET asset/akses/saya`.
- **Diterima:** `is_admin` true, `is_bawaan` false, `modul` `["pemeliharaan", "gudang"]`, `id_cabang` `["CB01"]`.
- **Tampilan:** beranda hanya menampilkan **Pemeliharaan** dan **Relokasi**; Alokasi, Penarikan, Tinjauan, Pasang Label, dan Hak Akses tidak tampil; `asset/summary` tetap dipanggil dan dijawab 200 (admin valid), tetapi hanya blok `gudang_relokasi_*` dan `pemeliharaan_*` yang terisi; kartu Semua Aset tidak tampil karena `daftar_aset` tidak dipegang.

#### Skenario B — Staf Gudang mencoba membuka Disposal

- **Dikirim:** `GET asset/disposal` oleh Budi (mis. dari klien lama atau panggilan langsung).
- **Diproses:** middleware `asset.modul:disposal` membaca DB: Budi admin valid, modul `pemeliharaan` dan `gudang`, tidak ada `disposal`.
- **Diterima:** HTTP 403, `{"code": "FORBIDDEN", "message": "Role Anda tidak memiliki akses ke modul ini."}`.
- **Hasil DB:** tidak ada perubahan. Pada layar Pemeliharaan, tab Disposal memang tidak ditampilkan untuk Budi. `GET asset/garansi` oleh Budi lolos gerbang (`pemeliharaan`) dan datanya dibatasi cabang `CB01`; `GET asset/akses/role` dijawab 403 "Pengaturan hanya dapat diakses role bawaan Admin Aset."

#### Skenario C — Dewi mencoba menghapus atau menurunkan dirinya sebagai Admin Aset terakhir

- **C1 — Hapus akun sendiri.** Dikirim: `DELETE asset/akses/admin/C00120260901`. Diterima: 422 `BUSINESS_RULE_VIOLATION`, "Anda tidak dapat menghapus akses admin akun sendiri." Aturan akun sendiri menolak lebih dulu daripada aturan Admin Aset terakhir.
- **C2 — Turunkan diri.** Dikirim: `PUT asset/akses/admin/C00120260901` dengan `{"id_role": "C00120261202", "semua_cabang": true}`. Diproses: Dewi satu-satunya Admin Aset aktif, role tujuan bukan bawaan. Diterima: 422 `BUSINESS_RULE_VIOLATION`, "Admin Aset terakhir tidak dapat diturunkan dari role bawaan."
- **Hasil DB:** tidak ada perubahan; baris `C00120260901` tetap `id_asset_role_m = C00120261201`, `id_cabang = all`.
- **Variasi:** bila Budi kemudian dijadikan Admin Aset kedua (role bawaan, cabang dipaksa `all`), Dewi boleh menurunkan dirinya (200), sesuai INC-01; menghapus diri sendiri tetap ditolak.

#### Ringkasan

Satu perubahan hak akses = satu transaksi pada `asset_role_m`/`asset_role_akses`/`asset_role_admin`, berlaku pada request berikutnya tanpa login ulang, dan setiap request admin diperiksa ulang terhadap database.

---

## 46. Ringkasan Database Impact

| Tabel | Operasi |
|---|---|
| `asset_role_m` | INSERT, UPDATE, DELETE, SELECT |
| `asset_role_akses` | INSERT, DELETE, SELECT |
| `asset_role_modul_m` | SELECT saja (master modul; diisi oleh seed SQL) |
| `asset_role_admin` | INSERT, UPDATE, DELETE, SELECT; tabel baru pengganti `asset_admin` (tabel lama tidak dibaca lagi oleh API) |
| `data_karyawan`, `master_cabang`, `master_departemen`, `master_jabatan`, `master_company`, `users` | SELECT (`master_company` juga `lockForUpdate`) |
| `asset_data` | SELECT saja (filter cabang pada fitur lain) |

---

## 47. Checklist Implementasi

### Database
- [x] DBML `asset_role_modul_m`, `asset_role_m`, `asset_role_akses`, `asset_role_admin`
- [x] File SQL ditulis ulang untuk skema baru (DDL, seed modul, seed role bawaan, salin admin lama, verifikasi, rollback)
- [ ] SQL dijalankan dan diverifikasi (bagian 8)

### Backend
- [x] 12 endpoint `asset/akses/*`, model, controller, exception
- [x] Middleware terpasang pada seluruh route admin (164 `asset.modul` + 1 `asset.admin` + 11 `asset.pengaturan`)
- [x] Summary dan penerima notifikasi tersaring per modul
- [x] Test API lulus (14 + 22 + 9 summary; `tests/Asset` 1000 lulus, suite penuh 1033 lulus)
- [ ] Diuji di server MariaDB
- [ ] Keputusan modul untuk grup `pendamping`
- [ ] Bootstrap company tanpa admin

### Mobile
- [x] Layar Hak Akses, sheet admin/role, gerbang menu per modul, cache akses, reset login/logout, teks id/en
- [x] 63 test akses lulus
- [ ] Diuji di perangkat

### Fitur lanjutan
- [ ] Web admin (mockup Hak Akses)
- [ ] Modul `stock_opname`, `penyusutan`, `laporan`, `master_data`

### Rilis
- [ ] Commit
- [ ] Jalankan SQL sebelum deploy API
- [ ] Tinjau hasil query pra-migrasi (bagian 0), terutama admin yang cakupan cabangnya melebar menjadi `all`
- [ ] Deploy API v1.1 sebelum MOBILE v1.1 (RISK-018)

### Documentation
- [x] MD dan HTML v1.2

---

## 48. Changelog

| Versi | Tanggal | Perubahan |
|---|---|---|
| 1.0 | 2026-12-17 | Dokumen pertama Hak Akses Admin Aset (AKS) |
| 1.1 | 2026-12-17 | Sinkron dengan perubahan API: `GET asset/summary` terbuka untuk semua admin valid (`asset.admin`, kelas `AssetAdminAccess`) dan disaring per modul termasuk `total_asset`; `asset.modul` tanpa kode ditolak (fail-closed); hitungan route 164 + 1 + 11; tabel pemetaan blok summary ke modul (§21.5), API-013, BR-014/015, TC-20 s.d. TC-22, RISK-009 ditutup, RISK-018 baru; jumlah tes diperbarui; ditambah tes controller untuk cakupan cabang dan role pemeliharaan di summary (TC-23, TC-24, RISK-019) |
| 1.2 | 2026-12-18 | Skema database diganti: `asset_admin` menjadi `asset_role_admin`, `asset_role` menjadi `asset_role_m` (`is_bawaan` menjadi `flag_default`), `asset_role_modul` menjadi `asset_role_akses` (modul disimpan sebagai `id_asset_role_modul_m`), ditambah master baru `asset_role_modul_m` dengan kolom `kode_modul`. Kontrak JSON ke mobile dan route `asset.modul:<kode>` tidak berubah (pemetaan alias di `AssetAkses_m`). SQL ditulis ulang (bagian 0 pra-migrasi, salin admin lama per karyawan, seed modul). §16 s.d. §19, §21.1, §29-§30, §45.4, §46, §47 diperbarui; RISK-001 dan RISK-005 disesuaikan; RISK-020 s.d. RISK-022 baru. Test API: `AssetAksesAdminTest` 22 test (3 baru: kode modul tak dikenal ditolak, akses per company, kesamaan master dengan katalog); suite penuh API 1033 lulus. Review independen APPROVE WITH CHANGES (ditutup di SQL). Mobile tidak berubah dan tidak dijalankan ulang. |
