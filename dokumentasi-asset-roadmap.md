# Roadmap Modul Asset — Absenku (API + MOBILE)

Versi 1.0 · 4 Desember 2026

<a id="s1"></a>
## 1. Cara membaca dokumen ini

Dokumen ini adalah peta seluruh modul Asset: **27 modul**, **257 endpoint**, API Lumen (`API/`) dan aplikasi Flutter (`MOBILE/`). Gunanya menjawab: *kalau satu fitur dijalankan, file apa saja yang dilewati?*

- Tiap modul berisi: tujuan, alur proses, jalur file MOBILE dan API, nama route halaman, daftar endpoint sampai method model, tabel database, test, dan tautan dokumen detail.
- Daftar file, endpoint, dan tabel diekstrak otomatis dari source pada 4 Desember 2026. Diagram alur disusun ringkas dari dokumen detail dan source; untuk aturan bisnis lengkap, rujuk dokumen detail dan kodenya.
- Path MOBILE ditulis relatif terhadap `MOBILE/lib/`, path API relatif terhadap `API/`.
- Kolom tabel database berasal dari analisis statis (pemanggilan diikuti dari controller ke model). Perlakukan sebagai petunjuk; query dinamis bisa terlewat.
- Alur Onboarding (KRY01 dan RGN01) sudah dihapus dari route API; aset masuk lewat modul Penambahan. Dokumen onboarding lama hanya arsip.

<a id="s2"></a>
## 2. Arsitektur dan jalur satu request

```mermaid
flowchart LR
  A[Halaman UI] --> B[BLoC]
  B --> C[Service *Api]
  C --> D[ApiClient + JWT]
  D --> E[RouteAsset.php]
  E --> F[Middleware jwt.api, jwt.ctx]
  F --> G[Controller *_c]
  G --> H[Model *_m]
  H --> I[(MariaDB)]
  G --> J[AssetNotification]
  G --> K[AssetImageStorage / MinIO]
  J --> L[Push: RouteNavFCM.dart]
```

| Lapisan | File utama | Peran |
|---|---|---|
| Navigasi | `MOBILE/lib/Setting/router.dart` | Nama route → halaman + penyediaan BLoC |
| Halaman | `MOBILE/lib/UI/Modul/Asset/` | Tampilan dan aksi pengguna |
| State | `MOBILE/lib/Bloc/Asset/` | Event, state, validasi sisi mobile |
| Service | `MOBILE/lib/Repository/Service/asset*Api.dart` | Path endpoint dan parameter |
| HTTP | `MOBILE/lib/Repository/Service/apiClient.dart` | Dio, interceptor JWT, parsing `ApiResult` |
| Model data | `MOBILE/lib/Repository/Model/Asset/` | Parsing JSON |
| Teks | `MOBILE/lib/Repository/Model/PageModel/mAssetPage.dart` | Label Indonesia/Inggris (`AssetPesan` dan grup lain) |
| Route API | `API/routes/modules/asset/RouteAsset.php`, `_config.php` | Prefix `asset`, namespace, middleware |
| Controller | `API/app/Http/Controllers/Asset/` | Validasi, cek akses; base `Asset_c.php` |
| Model | `API/app/Models/Asset/` | Query, transaksi DB, perubahan status; base `Asset_m.php` |
| Pendukung | `API/app/Support/Asset/` | `AssetNotification`, `AssetImageStorage`, `AssetJejak` |
| Skema | `API/diagram-asset.dbml`, `Claude outputs/sql-*.sql` | Struktur tabel dan SQL manual |

Folder controller: `Admin/` melayani `asset/...`, `Karyawan/` melayani `asset/karyawan/...` (termasuk sisi PIC ruangan).

<a id="s3"></a>
## 3. Roadmap siklus hidup aset

```mermaid
flowchart TD
  G[(Gudang: tersedia)]
  G -->|Penambahan / Pengajuan| K[Karyawan: terpakai]
  G -->|Peminjaman| P[Karyawan: dipinjam]
  G -->|Request ruangan| R[Ruangan: terpakai]
  P -->|Pengembalian| G
  K -->|Retur / Penarikan| G
  R -->|Retur / Penarikan| G
  R -->|Relokasi| R
  K -->|Kerusakan, Upgrade, Pemeliharaan| K
  R -->|Kerusakan, Upgrade, Pemeliharaan| R
  G -->|Pemeliharaan gudang| G
  K -->|unit rusak| X[Gudang: rusak]
  R -->|unit rusak| X
  X -->|Perbaikan PML02| G
  X -->|Klaim Garansi PML03| G
  X -->|Disposal PML04| Z[disposed]
  P -->|ditandai hilang| H[hilang]
  K -->|ditarik, hilang| H
  R -->|ditarik / relokasi, hilang| H
  H -->|Disposal PML04| Z
```

Urutan baca yang disarankan untuk orang baru: Fondasi (Beranda, Data Asset) → aset masuk (Penambahan, Pengajuan, Request Ruangan) → selama dipakai (Kerusakan, Upgrade, Pemeliharaan, Peminjaman, Relokasi) → aset kembali (Retur, Penarikan) → tindak lanjut gudang (Aset Rusak, Perbaikan, Garansi, Disposal, Aset Hilang).

<a id="s4"></a>
## 4. Peta modul

| Modul | Kode | Kelompok | Endpoint | Aktor |
|---|---|---|---|---|
| [Beranda Asset & halaman gabungan](#s5) | HOME | Fondasi & lintas modul | 1 | Karyawan, PIC, Admin/HR |
| [Data Asset & riwayat log](#s6) | DATA | Fondasi & lintas modul | 6 | Admin/HR, Karyawan |
| [Master PIC Pendamping](#s7) | MASTER | Fondasi & lintas modul | 4 | Admin |
| [Tugas Saya (gabungan PIC)](#s8) | TUGAS | Fondasi & lintas modul | 2 | PIC |
| [Pengajuan Asset Karyawan](#s9) | KRY-03 | Karyawan | 10 | Karyawan, Admin |
| [Penambahan Asset Karyawan](#s10) | KRY-03 | Karyawan | 8 | Admin, Karyawan |
| [Peminjaman & Pengembalian Karyawan](#s11) | KRY05 | Karyawan | 15 | Karyawan, Admin |
| [Pelaporan Kerusakan Karyawan](#s12) | KRY06 | Karyawan | 13 | Karyawan, Admin |
| [Upgrade Asset Karyawan](#s13) | KRY-07 | Karyawan | 13 | Karyawan, Admin |
| [Pemeliharaan Terjadwal Karyawan](#s14) | PML01 | Karyawan | 17 | Admin, Karyawan, PIC Pendamping |
| [Retur Asset Karyawan](#s15) | KRY04 | Karyawan | 9 | Karyawan, Admin |
| [Penarikan Asset Karyawan](#s16) | KRY02 | Karyawan | 12 | Admin, Karyawan |
| [Beranda PIC Ruangan](#s17) | PIC | Ruangan | 1 | PIC Ruangan |
| [Pengajuan & Penambahan Asset Ruangan](#s18) | ALK-RGN04 | Ruangan | 14 | PIC Ruangan, Admin/HR |
| [Kerusakan Asset Ruangan](#s19) | ALK-RGN05 | Ruangan | 13 | PIC Ruangan, Admin |
| [Upgrade Asset Ruangan](#s20) | ALK-RGN07 | Ruangan | 13 | PIC Ruangan, Admin |
| [Pemeliharaan Terjadwal Ruangan](#s21) | PML01 Ruangan | Ruangan | 15 | Admin, PIC Ruangan, PIC Pendamping |
| [Retur Asset Ruangan](#s22) | ALK-RGN06 | Ruangan | 9 | PIC Ruangan, Admin |
| [Penarikan Asset Ruangan](#s23) | ALK-RGN02 | Ruangan | 13 | Admin, PIC Ruangan |
| [Relokasi Asset Ruangan](#s24) | ALK-RGN03 | Ruangan | 11 | Admin, PIC Asal, PIC Tujuan |
| [Pemeliharaan Terjadwal Gudang](#s25) | PML01 Gudang | Gudang & tindak lanjut | 13 | Admin, PIC Pendamping |
| [Servis Berkala (daftar gabungan)](#s26) | SERVIS | Gudang & tindak lanjut | 1 | Admin |
| [Aset Rusak Gudang (menunggu keputusan)](#s27) | RUSAK | Gudang & tindak lanjut | 2 | Admin |
| [Perbaikan Aset Rusak Gudang](#s28) | PML02 | Gudang & tindak lanjut | 19 | Admin, PIC |
| [Klaim Garansi](#s29) | PML03 | Gudang & tindak lanjut | 17 | Admin, PIC Claim |
| [Aset Hilang](#s30) | HILANG | Gudang & tindak lanjut | 2 | Admin |
| [Disposal Aset](#s31) | PML04 | Gudang & tindak lanjut | 4 | Admin |

Satu file bisa dipakai beberapa modul (misalnya service Retur melayani karyawan dan ruangan). Jumlah endpoint tidak tumpang tindih.

<a id="s5"></a>
## 5. Beranda Asset & halaman gabungan

Pintu masuk seluruh modul: ringkasan admin, aset saya, tugas perlu diproses, dan halaman gabungan karyawan/ruangan.

**Kode:** HOME · **Aktor:** Karyawan, PIC, Admin/HR · **Endpoint:** 1

### Alur proses

```mermaid
flowchart TD
  A[Menu Aset] --> B[halamanHomeAsset: HalamanBerandaAsset]
  B --> C[AssetSayaBloc: GET asset/karyawan/data]
  B --> D[AssetPicRuanganBloc: GET asset/karyawan/pic-ruangan]
  B --> E[AssetPicBloc: GET asset/karyawan/pic/ringkasan]
  B --> F[AssetSummaryBloc: GET asset/summary]
  F --> G{Akun admin aset?}
  G -- ya --> H[Seksi admin karyawan dan ruangan]
  G -- ditolak 403 --> I[Seksi admin disembunyikan]
  H --> J[Halaman modul]
  C --> J
  D --> J
  E --> K[Tugas Saya]
```

### Jalur file

| Urutan | Lapisan | File |
|---|---|---|
| 1 | Halaman / widget | `UI/Modul/Asset/Beranda/AssetAdminBeranda.dart`<br>`UI/Modul/Asset/Beranda/AssetAdminKaryawanSections.dart`<br>`UI/Modul/Asset/Beranda/AssetAdminRuanganSections.dart`<br>`UI/Modul/Asset/Beranda/AssetBerandaData.dart`<br>`UI/Modul/Asset/Beranda/AssetBerandaWidgets.dart`<br>`UI/Modul/Asset/Beranda/AssetDashboardMotion.dart`<br>`UI/Modul/Asset/Beranda/AssetPendingTrxSection.dart`<br>`UI/Modul/Asset/Beranda/HalamanBerandaAsset.dart`<br>`UI/Modul/Asset/Beranda/HalamanTugasSaya.dart`<br>`UI/Modul/Asset/Beranda/PerluTindakanKaryawan.dart`<br>`UI/Modul/Asset/AssetAdmin/HalamanAssetAdminAddGabungan.dart`<br>`UI/Modul/Asset/AssetAdmin/HalamanAssetAdminGabungan.dart`<br>`UI/Modul/Asset/AssetAdmin/HalamanAssetAdminTinjauan.dart`<br>`UI/Modul/Asset/AssetAdmin/AssetAdminTabKaryawanRuangan.dart`<br>`UI/Modul/Asset/AssetSaya/Gabungan/HalamanAssetUserGabungan.dart`<br>`UI/Modul/Asset/AssetSaya/Gabungan/HalamanTambahAssetUserGabungan.dart`<br>`UI/Modul/Asset/AssetSaya/Pengajuan/HalamanAssetRequestGabungan.dart`<br>`UI/Modul/Asset/AssetSaya/Pengajuan/HalamanTambahAssetRequest.dart` |
| 2 | BLoC | `Bloc/Asset/AssetSummaryBloc.dart`<br>`Bloc/Asset/AssetSayaBloc.dart`<br>`Bloc/Asset/AssetPicBloc.dart`<br>`Bloc/Asset/AssetPicRuanganBloc.dart`<br>`Bloc/Asset/AssetPenarikanBloc.dart` |
| 3 | Service | `Repository/Service/assetSummaryApi.dart`<br>`Repository/Service/assetSayaApi.dart`<br>`Repository/Service/assetPicApi.dart`<br>`Repository/Service/assetPicRuanganApi.dart`<br>`Repository/Service/assetPenarikanApi.dart` |
| 4 | Model data mobile | `Repository/Model/Asset/mAssetPenarikan.dart`<br>`Repository/Model/Asset/mAssetPic.dart`<br>`Repository/Model/Asset/mAssetPicRuangan.dart`<br>`Repository/Model/Asset/mAssetRequestKaryawan.dart`<br>`Repository/Model/Asset/mAssetSaya.dart`<br>`Repository/Model/Asset/mAssetSummary.dart` |
| 5 | Route API | `routes/modules/asset/RouteAsset.php` |
| 6 | Controller | `app/Http/Controllers/Asset/AssetAdmin_c.php` |
| 7 | Model API | `app/Models/Asset/AssetAdmin_m.php` |

### Route halaman (router.dart)

| Nama route | Halaman |
|---|---|
| `halamanHomeAsset` | `HalamanBerandaAsset` |
| `halamanAssetUserTambahGabungan` | `HalamanTambahAssetUserGabungan` |
| `halamanAssetAdminUpgradeGabungan` | `HalamanAssetAdminGabungan` |
| `halamanAssetAdminAddUpgrade` | `HalamanAssetAdminAddGabungan` |
| `halamanAssetAdminKerusakanGabungan` | `HalamanAssetAdminGabungan` |
| `halamanAssetAdminReturGabungan` | `HalamanAssetAdminGabungan` |
| `halamanAssetAdminTinjauan` | `HalamanAssetAdminTinjauan` |
| `halamanAssetAdminPengajuan` | `HalamanAssetAdminGabungan` |
| `halamanAssetAdminPenambahan` | `HalamanAssetAdminGabungan` |
| `halamanAssetAdminAddPenambahan` | `HalamanAssetAdminAddGabungan` |
| `halamanAssetAdminPenarikanGabungan` | `HalamanAssetAdminGabungan` |

### Endpoint → controller → model

| Method | Path | Controller@method | Model::method | Notif |
|---|---|---|---|---|
| GET | `/asset/summary` | `AssetAdmin_c@getSummary` | `AssetAdmin_m::getSummary`<br>`Asset_m::isAdmin` |  |

### Tabel database

| Akses | Tabel |
|---|---|
| Ditulis (POST/PUT/DELETE) | tidak ada |
| Hanya dibaca | `asset_role_admin`, `asset_data`, `asset_kategori_m`, `asset_lokasi_m`, `asset_lokasi_pic_m`, `asset_trx_garansi`, `asset_trx_kerusakan_ruangan`, `asset_trx_kerusakan_ruangan_item`, `asset_trx_pemeliharaan_gudang`, `asset_trx_pemeliharaan_gudang_item`, `asset_trx_pemeliharaan_karyawan`, `asset_trx_pemeliharaan_karyawan_item`, `asset_trx_pemeliharaan_karyawan_jadwal`, `asset_trx_pemeliharaan_ruangan`, `asset_trx_pemeliharaan_ruangan_item`, `asset_trx_pemeliharaan_ruangan_jadwal`, `asset_trx_peminjaman_karyawan`, `asset_trx_peminjaman_karyawan_item`, `asset_trx_penarikan_karyawan`, `asset_trx_penarikan_karyawan_item`, `asset_trx_penarikan_relasi`, `asset_trx_penarikan_ruangan`, `asset_trx_penarikan_ruangan_item`, `asset_trx_perbaikan`, `asset_trx_relokasi_ruangan`, `asset_trx_relokasi_ruangan_item`, `asset_trx_request_karyawan`, `asset_trx_request_karyawan_item`, `asset_trx_request_ruangan`, `asset_trx_request_ruangan_item`, `asset_trx_request_ruangan_jadwal`, `asset_trx_retur_karyawan`, `asset_trx_retur_karyawan_item`, `asset_trx_retur_ruangan`, `asset_trx_retur_ruangan_item`, `asset_trx_rusak_karyawan`, `asset_trx_rusak_karyawan_item`, `asset_trx_upgrade_karyawan`, `asset_trx_upgrade_karyawan_item`, `asset_trx_upgrade_ruangan`, `asset_trx_upgrade_ruangan_item`, `data_karyawan` |

### Test

| Sisi | File |
|---|---|
| API (`tests/Asset/`) | `AssetAdminBerjalanTest.php`, `AssetKaryawanBerjalanTest.php` |
| MOBILE (`test/asset/`) | `asset_admin_gabungan_test.dart`, `asset_admin_tab_badge_test.dart`, `asset_admin_tinjauan_test.dart`, `asset_beranda_test.dart`, `asset_dashboard_motion_test.dart`, `asset_karyawan_tab_badge_test.dart`, `asset_perlu_proses_tab_test.dart`, `asset_summary_test.dart`, `asset_tambah_request_gabungan_test.dart`, `asset_user_gabungan_test.dart` |

### Catatan

- Beranda ini satu-satunya halaman aset; akses admin ditentukan dari berhasil tidaknya `GET asset/summary`.

<a id="s6"></a>
## 6. Data Asset & riwayat log

Daftar, detail, dan riwayat perpindahan setiap aset (admin), serta aset yang sedang dipegang karyawan.

**Kode:** DATA · **Aktor:** Admin/HR, Karyawan · **Endpoint:** 6

### Alur proses

```mermaid
flowchart TD
  A[Admin: HalamanAssetAdminData] --> B[AssetDataBloc]
  B --> C[GET asset/data]
  C --> D[Detail: GET asset/data/id]
  D --> E[Riwayat: GET asset/data/id/log]
  F[Karyawan: Aset Saya] --> G[GET asset/karyawan/data]
  G --> H[GET asset/karyawan/data/id]
```

### Jalur file

| Urutan | Lapisan | File |
|---|---|---|
| 1 | Halaman / widget | `UI/Modul/Asset/AssetAdmin/AssetAdminKaryawan/HalamanAssetAdminData.dart`<br>`UI/Modul/Asset/Shared/Widgets/AssetPilihanPicker.dart` |
| 2 | BLoC | `Bloc/Asset/AssetDataBloc.dart`<br>`Bloc/Asset/AssetSayaBloc.dart` |
| 3 | Service | `Repository/Service/assetDataApi.dart`<br>`Repository/Service/assetSayaApi.dart` |
| 4 | Model data mobile | `Repository/Model/Asset/mAssetData.dart`<br>`Repository/Model/Asset/mAssetRequestKaryawan.dart`<br>`Repository/Model/Asset/mAssetSaya.dart` |
| 5 | Route API | `routes/modules/asset/RouteAsset.php` |
| 6 | Controller | `app/Http/Controllers/Asset/AssetAdmin_c.php`<br>`app/Http/Controllers/Asset/Karyawan/AssetKaryawanData_c.php` |
| 7 | Model API | `app/Models/Asset/AssetAdmin_m.php`<br>`app/Models/Asset/AssetKaryawan_m.php` |

### Route halaman (router.dart)

| Nama route | Halaman |
|---|---|
| `halamanAssetAdminData` | `HalamanAssetAdminData` |

### Endpoint → controller → model

| Method | Path | Controller@method | Model::method | Notif |
|---|---|---|---|---|
| GET | `/asset/data` | `AssetAdmin_c@getAssetData` | `AssetAdmin_m::getAssetDataPage`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/data/{id}/log` | `AssetAdmin_c@getAssetLog` | `AssetAdmin_m::getAssetLogPage`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/data/{id}` | `AssetAdmin_c@getAssetDetail` | `AssetAdmin_m::getAssetDataPage`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/karyawan/data` | `AssetKaryawanData_c@getAssetSaya` | `AssetKaryawan_m::getAssetSaya` |  |
| GET | `/asset/karyawan/data/{id}/pilihan` | `AssetKaryawanData_c@getDetailAssetPilihan` | `AssetAdmin_m::getAssetDetailPilihan` |  |
| GET | `/asset/karyawan/data/{id}` | `AssetKaryawanData_c@getDetailAssetSaya` | `AssetAdmin_m::getAssetDetailPemegang` |  |

### Tabel database

| Akses | Tabel |
|---|---|
| Ditulis (POST/PUT/DELETE) | tidak ada |
| Hanya dibaca | `asset_role_admin`, `asset_data`, `asset_data_item`, `asset_kategori_m`, `asset_lokasi_m`, `asset_lokasi_pic_m`, `asset_trx_garansi`, `asset_trx_garansi_item`, `asset_trx_log`, `asset_trx_onboarding_karyawan`, `asset_trx_onboarding_karyawan_item`, `asset_trx_pemeliharaan_gudang`, `asset_trx_pemeliharaan_gudang_item`, `asset_trx_pemeliharaan_karyawan`, `asset_trx_pemeliharaan_karyawan_item`, `asset_trx_pemeliharaan_karyawan_jadwal`, `asset_trx_pemeliharaan_ruangan`, `asset_trx_pemeliharaan_ruangan_item`, `asset_trx_peminjaman_karyawan`, `asset_trx_peminjaman_karyawan_item`, `asset_trx_penarikan_relasi`, `asset_trx_perbaikan`, `asset_trx_perbaikan_item`, `asset_trx_request_karyawan`, `asset_trx_request_karyawan_item`, `asset_trx_retur_karyawan`, `asset_trx_retur_karyawan_item`, `asset_trx_rusak_karyawan`, `asset_trx_rusak_karyawan_item`, `asset_trx_upgrade_karyawan`, `asset_trx_upgrade_karyawan_item`, `asset_vendor_m`, `data_karyawan` |

### Test

| Sisi | File |
|---|---|
| API (`tests/Asset/`) | `AssetDetailAssetByAssetTest.php`, `AssetJejakTest.php` |
| MOBILE (`test/asset/`) | `asset_data_test.dart`, `asset_ruangan_saya_detail_test.dart` |

<a id="s7"></a>
## 7. Master PIC Pendamping

Mengelola karyawan yang boleh menjadi PIC pendamping.

**Kode:** MASTER · **Aktor:** Admin · **Endpoint:** 4

**Dokumen detail:** [dokumentasi-asset-pendamping-pic.html](https://claude.ai/artifact/4kjHNZDxgZwPnEk164EfCY)

### Alur proses

```mermaid
flowchart TD
  A[HalamanPendampingAsset] --> B[GET asset/pendamping]
  A --> C[POST asset/pendamping: tambah]
  A --> D[POST asset/pendamping/id/status: aktif / nonaktif]
  C --> E[asset_pendamping_m]
  D --> E
```

### Jalur file

| Urutan | Lapisan | File |
|---|---|---|
| 1 | Halaman / widget | `UI/Modul/Asset/Pemeliharaan/Pic/HalamanPendampingAsset.dart` |
| 2 | BLoC | `Bloc/Asset/AssetPendampingBloc.dart` |
| 3 | Service | `Repository/Service/assetPemeliharaanGudangApi.dart` |
| 4 | Model data mobile | `Repository/Model/Asset/mAssetKerusakan.dart`<br>`Repository/Model/Asset/mAssetPemeliharaanGudang.dart` |
| 5 | Route API | `routes/modules/asset/RouteAsset.php` |
| 6 | Controller | `app/Http/Controllers/Asset/Admin/AssetAdminPendamping_c.php` |
| 7 | Model API | `app/Models/Asset/AssetPendamping_m.php` |

### Route halaman (router.dart)

| Nama route | Halaman |
|---|---|
| `halamanAssetAdminPendamping` | `HalamanPendampingAsset` |

### Endpoint → controller → model

| Method | Path | Controller@method | Model::method | Notif |
|---|---|---|---|---|
| GET | `/asset/pendamping/options` | `AssetAdminPendamping_c@getPendampingOptions` | `AssetPendamping_m::getOptions`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/pendamping` | `AssetAdminPendamping_c@getPendamping` | `AssetPendamping_m::getList`<br>`Asset_m::isAdmin` |  |
| POST | `/asset/pendamping` | `AssetAdminPendamping_c@storePendamping` | `AssetPendamping_m::store`<br>`Asset_m::isAdmin` |  |
| POST | `/asset/pendamping/{id}/status` | `AssetAdminPendamping_c@setAktifPendamping` | `AssetPendamping_m::setAktif`<br>`Asset_m::isAdmin` |  |

### Tabel database

| Akses | Tabel |
|---|---|
| Ditulis (POST/PUT/DELETE) | `asset_pendamping_m` |
| Hanya dibaca | `asset_role_admin`, `asset_trx_garansi`, `asset_trx_pemeliharaan_gudang`, `asset_trx_perbaikan`, `data_karyawan` |

### Test

| Sisi | File |
|---|---|
| API (`tests/Asset/`) | tidak ada file khusus yang teridentifikasi |
| MOBILE (`test/asset/`) | `asset_pic_dashboard_test.dart` |

<a id="s8"></a>
## 8. Tugas Saya (gabungan PIC)

Satu daftar tugas dari 6 jenis: PM karyawan, PM gudang, PM ruangan, garansi, perbaikan, relokasi ruangan.

**Kode:** TUGAS · **Aktor:** PIC · **Endpoint:** 2

**Dokumen detail:** [dokumentasi-asset-pendamping-pic.html](https://claude.ai/artifact/4kjHNZDxgZwPnEk164EfCY)

### Alur proses

```mermaid
flowchart TD
  A[Beranda: kartu Tugas Saya] --> B[GET asset/karyawan/pic/ringkasan]
  A --> C[HalamanTugasSaya]
  C --> D[GET asset/karyawan/pic/tugas]
  D --> E[AssetTugasPic_m]
  E --> F[Model tiap jenis transaksi]
  F --> G[Buka detail di modul asal]
```

### Jalur file

| Urutan | Lapisan | File |
|---|---|---|
| 1 | Halaman / widget | `UI/Modul/Asset/Beranda/HalamanTugasSaya.dart` |
| 2 | BLoC | `Bloc/Asset/AssetPicBloc.dart`<br>`Bloc/Asset/AssetPicTugasBloc.dart` |
| 3 | Service | `Repository/Service/assetPicApi.dart` |
| 4 | Model data mobile | `Repository/Model/Asset/mAssetPic.dart` |
| 5 | Route API | `routes/modules/asset/RouteAsset.php` |
| 6 | Controller | `app/Http/Controllers/Asset/Karyawan/AssetKaryawanPic_c.php` |
| 7 | Model API | `app/Models/Asset/AssetGaransi_m.php`<br>`app/Models/Asset/AssetPemeliharaanGudang_m.php`<br>`app/Models/Asset/AssetPemeliharaanRuangan_m.php`<br>`app/Models/Asset/AssetPerbaikan_m.php`<br>`app/Models/Asset/AssetTugasPic_m.php` |

### Route halaman (router.dart)

| Nama route | Halaman |
|---|---|
| `halamanAssetTugasSaya` | `HalamanTugasSaya` |

### Endpoint → controller → model

| Method | Path | Controller@method | Model::method | Notif |
|---|---|---|---|---|
| GET | `/asset/karyawan/pic/ringkasan` | `AssetKaryawanPic_c@getRingkasanPic` | `AssetPemeliharaanGudang_m::countByTabForPic`<br>`AssetPemeliharaanGudang_m::getPendingForPic`<br>`AssetPemeliharaanRuangan_m::countByTab`<br>`AssetPemeliharaanRuangan_m::getPendingForPendamping`<br>`AssetGaransi_m::countByTabForPic`<br>`AssetGaransi_m::getPendingForPic`<br>`AssetPerbaikan_m::countByTabForPic`<br>`AssetPerbaikan_m::getPendingForPic`<br>`AssetTugasPic_m::jumlah` |  |
| GET | `/asset/karyawan/pic/tugas` | `AssetKaryawanPic_c@getTugasPic` | `AssetTugasPic_m::getPage` |  |

### Tabel database

| Akses | Tabel |
|---|---|
| Ditulis (POST/PUT/DELETE) | tidak ada |
| Hanya dibaca | `asset_lokasi_pic_m`, `asset_trx_garansi`, `asset_trx_garansi_item`, `asset_trx_pemeliharaan_gudang`, `asset_trx_pemeliharaan_gudang_item`, `asset_trx_pemeliharaan_ruangan`, `asset_trx_pemeliharaan_ruangan_item`, `asset_trx_perbaikan`, `asset_trx_perbaikan_item` |

### Test

| Sisi | File |
|---|---|
| API (`tests/Asset/`) | `AssetTugasPicTest.php` |
| MOBILE (`test/asset/`) | `asset_pic_dashboard_test.dart`, `asset_tugas_saya_test.dart` |

<a id="s9"></a>
## 9. Pengajuan Asset Karyawan

Karyawan meminta aset (jenis aset teks bebas); admin menolak atau mengalokasikan aset gudang.

**Kode:** KRY-03 · **Aktor:** Karyawan, Admin · **Endpoint:** 10

**Dokumen detail:** [dokumentasi-asset-request-penambahan-karyawan.html](https://claude.ai/artifact/4HSwVW1YM2BGAmTFmjKrVs)

### Alur proses

```mermaid
flowchart TD
  A[Karyawan isi jenis aset dan alasan] --> B{Aksi}
  B -- draft --> C[status draft, bisa PUT]
  B -- submit --> D[status proses, notif admin]
  C --> D
  D --> E{Admin}
  E -- tolak + alasan --> F[ditolak, notif karyawan]
  E -- alokasi + jadwal --> G[aset proses, notif karyawan]
  G --> H[Lanjut: konfirmasi di modul Penambahan]
```

### Jalur file

| Urutan | Lapisan | File |
|---|---|---|
| 1 | Halaman / widget | `UI/Modul/Asset/AssetSaya/Pengajuan/AssetPengajuanKaryawanWidgets.dart`<br>`UI/Modul/Asset/AssetSaya/Pengajuan/HalamanAssetPengajuan.dart`<br>`UI/Modul/Asset/AssetSaya/Pengajuan/HalamanAssetRequestGabungan.dart`<br>`UI/Modul/Asset/AssetSaya/Pengajuan/HalamanDetailAssetPengajuan.dart`<br>`UI/Modul/Asset/AssetSaya/Pengajuan/HalamanTambahAssetPengajuan.dart`<br>`UI/Modul/Asset/AssetSaya/Pengajuan/HalamanTambahAssetRequest.dart`<br>`UI/Modul/Asset/AssetAdmin/AssetAdminKaryawan/Pengajuan/AssetPengajuanAdminWidgets.dart`<br>`UI/Modul/Asset/AssetAdmin/AssetAdminKaryawan/Pengajuan/HalamanAssetAdminDetailPengajuanKaryawan.dart`<br>`UI/Modul/Asset/AssetAdmin/AssetAdminKaryawan/Pengajuan/HalamanAssetAdminPengajuanKaryawan.dart`<br>`UI/Modul/Asset/AssetAdmin/AssetAdminKaryawan/Pengajuan/HalamanAssetAdminSetujuiPengajuanKaryawan.dart`<br>`UI/Modul/Asset/Shared/Widgets/AssetPengajuanTimeline.dart` |
| 2 | BLoC | `Bloc/Asset/AssetPengajuanKaryawanBloc.dart`<br>`Bloc/Asset/AssetPengajuanAdminBloc.dart` |
| 3 | Service | `Repository/Service/assetPengajuanKaryawanApi.dart`<br>`Repository/Service/assetPengajuanAdminApi.dart` |
| 4 | Model data mobile | `Repository/Model/Asset/mAssetPengajuanAdmin.dart`<br>`Repository/Model/Asset/mAssetPengajuanKaryawan.dart`<br>`Repository/Model/Asset/mAssetPilihan.dart`<br>`Repository/Model/Asset/mAssetRequestKaryawan.dart` |
| 5 | Route API | `routes/modules/asset/RouteAsset.php` |
| 6 | Controller | `app/Http/Controllers/Asset/Admin/AssetAdminPengajuan_c.php`<br>`app/Http/Controllers/Asset/Karyawan/AssetKaryawanPengajuan_c.php` |
| 7 | Model API | `app/Models/Asset/AssetRequestKaryawan_m.php` |

### Route halaman (router.dart)

| Nama route | Halaman |
|---|---|
| `halamanAssetPengajuan` | `HalamanAssetPengajuan`, `HalamanAssetRequestGabungan` |
| `halamanAssetTambahPengajuan` | `HalamanTambahAssetPengajuan`, `HalamanTambahAssetRequest` |
| `halamanAssetDetailPengajuan` | `HalamanDetailAssetPengajuan` |
| `halamanAssetAdminPengajuanKaryawan` | `HalamanAssetAdminPengajuanKaryawan` |
| `halamanAssetAdminDetailPengajuanKaryawan` | `HalamanAssetAdminDetailPengajuanKaryawan` |
| `halamanAssetAdminSetujuiPengajuanKaryawan` | `HalamanAssetAdminSetujuiPengajuanKaryawan` |

### Endpoint → controller → model

| Method | Path | Controller@method | Model::method | Notif |
|---|---|---|---|---|
| GET | `/asset/pengajuan-karyawan` | `AssetAdminPengajuan_c@getPengajuanKaryawan` | `AssetRequestKaryawan_m::getPengajuanAdminPage`<br>`AssetRequestKaryawan_m::getPengajuanAdmin`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/pengajuan-karyawan/{id}/options` | `AssetAdminPengajuan_c@pengajuanKaryawanOptions` | `AssetRequestKaryawan_m::getPengajuanAdminOptions`<br>`Asset_m::isAdmin` |  |
| POST | `/asset/pengajuan-karyawan/{id}/tolak` | `AssetAdminPengajuan_c@tolakPengajuanKaryawan` | `AssetRequestKaryawan_m::tolakPengajuanAdmin`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/pengajuan-karyawan/{id}/alokasi` | `AssetAdminPengajuan_c@alokasikanPengajuanKaryawan` | `AssetRequestKaryawan_m::alokasikanPengajuanAdmin`<br>`Asset_m::isAdmin` | ya |
| GET | `/asset/pengajuan-karyawan/{id}` | `AssetAdminPengajuan_c@getDetailPengajuanKaryawan` | `AssetRequestKaryawan_m::getDetailPengajuanAdmin`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/karyawan/pengajuan/options` | `AssetKaryawanPengajuan_c@getPengajuanOptionsSaya` | `AssetRequestKaryawan_m::getPengajuanOptions` |  |
| GET | `/asset/karyawan/pengajuan` | `AssetKaryawanPengajuan_c@getPengajuanSaya` | `AssetRequestKaryawan_m::getPengajuanKaryawanPage`<br>`AssetRequestKaryawan_m::getPengajuanKaryawan` |  |
| POST | `/asset/karyawan/pengajuan` | `AssetKaryawanPengajuan_c@storePengajuanSaya` | `AssetRequestKaryawan_m::storePengajuanKaryawan` | ya |
| PUT | `/asset/karyawan/pengajuan/{id}` | `AssetKaryawanPengajuan_c@updatePengajuanSaya` | `AssetRequestKaryawan_m::updatePengajuanKaryawan` | ya |
| GET | `/asset/karyawan/pengajuan/{id}` | `AssetKaryawanPengajuan_c@getDetailPengajuanSaya` | `AssetRequestKaryawan_m::getDetailPengajuanKaryawan` |  |

### Tabel database

| Akses | Tabel |
|---|---|
| Ditulis (POST/PUT/DELETE) | `asset_data`, `asset_trx_request_karyawan`, `asset_trx_request_karyawan_item` |
| Hanya dibaca | `asset_role_admin`, `asset_kategori_m`, `data_karyawan`, `master_cabang`, `master_departemen`, `master_jabatan` |

### Test

| Sisi | File |
|---|---|
| API (`tests/Asset/`) | `AssetPengajuanLocaleTest.php`, `AssetRequestMessagesLocaleTest.php`, `RequestKaryawanStatusMigrationTest.php` |
| MOBILE (`test/asset/`) | `asset_pengajuan_admin_message_test.dart`, `asset_pengajuan_admin_test.dart`, `asset_pengajuan_karyawan_test.dart` |

<a id="s10"></a>
## 10. Penambahan Asset Karyawan

Admin menyerahkan aset gudang ke karyawan; karyawan mengonfirmasi tiap aset.

**Kode:** KRY-03 · **Aktor:** Admin, Karyawan · **Endpoint:** 8

**Dokumen detail:** [dokumentasi-asset-request-penambahan-karyawan.html](https://claude.ai/artifact/4HSwVW1YM2BGAmTFmjKrVs)

### Alur proses

```mermaid
flowchart TD
  A[Admin isi form penambahan] --> B{Aksi}
  B -- draft --> C[status draft, bisa PUT]
  B -- submit --> D[status proses, aset proses, notif karyawan]
  C --> D
  D --> E[Karyawan: Konfirmasi tiap aset]
  E --> F{Semua normal?}
  F -- ya --> G[dikonfirmasi, aset terpakai, asset_trx_log]
  F -- ada rusak --> H[Tetap proses, aset rusak, notif admin]
  H --> I[Admin: POST ganti-asset]
  I --> E
```

### Jalur file

| Urutan | Lapisan | File |
|---|---|---|
| 1 | Halaman / widget | `UI/Modul/Asset/AssetAdmin/AssetAdminKaryawan/Penambahan/AssetRequestKaryawanWidgets.dart`<br>`UI/Modul/Asset/AssetAdmin/AssetAdminKaryawan/Penambahan/HalamanAssetAdminAddPenambahanKaryawan.dart`<br>`UI/Modul/Asset/AssetAdmin/AssetAdminKaryawan/Penambahan/HalamanAssetAdminDetailPenambahanKaryawan.dart`<br>`UI/Modul/Asset/AssetAdmin/AssetAdminKaryawan/Penambahan/HalamanAssetAdminGantiRusakRequest.dart`<br>`UI/Modul/Asset/AssetAdmin/AssetAdminKaryawan/Penambahan/HalamanAssetAdminPenambahanKaryawan.dart`<br>`UI/Modul/Asset/AssetSaya/Penambahan/HalamanKonfirmasiPenambahanAsset.dart` |
| 2 | BLoC | `Bloc/Asset/AssetRequestKaryawanBloc.dart`<br>`Bloc/Asset/AssetKonfirmasiPenambahanBloc.dart`<br>`Bloc/Asset/AssetGantiRusakBloc.dart` |
| 3 | Service | `Repository/Service/assetRequestKaryawanApi.dart`<br>`Repository/Service/assetSayaApi.dart` |
| 4 | Model data mobile | `Repository/Model/Asset/mAssetPilihan.dart`<br>`Repository/Model/Asset/mAssetRequestKaryawan.dart` |
| 5 | Route API | `routes/modules/asset/RouteAsset.php` |
| 6 | Controller | `app/Http/Controllers/Asset/Admin/AssetAdminPenambahan_c.php`<br>`app/Http/Controllers/Asset/Karyawan/AssetKaryawanPenambahan_c.php` |
| 7 | Model API | `app/Models/Asset/AssetRequestKaryawan_m.php` |

### Route halaman (router.dart)

| Nama route | Halaman |
|---|---|
| `halamanAssetKonfirmasiPengajuan` | `HalamanKonfirmasiPenambahanAsset` |
| `halamanAssetAdminPenambahanKaryawan` | `HalamanAssetAdminPenambahanKaryawan` |
| `halamanAssetAdminAddPenambahanKaryawan` | `HalamanAssetAdminAddPenambahanKaryawan` |
| `halamanAssetAdminDetailPenambahanKaryawan` | `HalamanAssetAdminDetailPenambahanKaryawan` |
| `halamanAssetKonfirmasiPenambahan` | `HalamanKonfirmasiPenambahanAsset` |

### Endpoint → controller → model

| Method | Path | Controller@method | Model::method | Notif |
|---|---|---|---|---|
| GET | `/asset/penambahan-karyawan/options` | `AssetAdminPenambahan_c@penambahanOptions` | `AssetRequestKaryawan_m::getOptions`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/penambahan-karyawan` | `AssetAdminPenambahan_c@getPenambahanKaryawan` | `AssetRequestKaryawan_m::getRequestPage`<br>`AssetRequestKaryawan_m::getRequests`<br>`Asset_m::isAdmin` |  |
| POST | `/asset/penambahan-karyawan` | `AssetAdminPenambahan_c@storePenambahanKaryawan` | `AssetRequestKaryawan_m::store`<br>`Asset_m::isAdmin` | ya |
| PUT | `/asset/penambahan-karyawan/{id}` | `AssetAdminPenambahan_c@updatePenambahanKaryawan` | `AssetRequestKaryawan_m::store`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/penambahan-karyawan/{id}/ganti-asset` | `AssetAdminPenambahan_c@gantiAssetRusakPenambahan` | `AssetRequestKaryawan_m::gantiAssetRusak`<br>`Asset_m::isAdmin` | ya |
| GET | `/asset/penambahan-karyawan/{id}` | `AssetAdminPenambahan_c@getDetailPenambahanKaryawan` | `AssetRequestKaryawan_m::getDetail`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/karyawan/penambahan/{id}` | `AssetKaryawanPenambahan_c@getDetailPenambahanSaya` | `AssetRequestKaryawan_m::getDetail` |  |
| POST | `/asset/karyawan/penambahan/{id}/konfirmasi` | `AssetKaryawanPenambahan_c@konfirmasiPenambahanSaya` | `AssetRequestKaryawan_m::konfirmasiKaryawan` | ya |

### Tabel database

| Akses | Tabel |
|---|---|
| Ditulis (POST/PUT/DELETE) | `asset_data`, `asset_trx_log`, `asset_trx_request_karyawan`, `asset_trx_request_karyawan_item` |
| Hanya dibaca | `asset_role_admin`, `asset_kategori_m`, `data_karyawan`, `master_cabang`, `master_departemen`, `master_jabatan` |

### Test

| Sisi | File |
|---|---|
| API (`tests/Asset/`) | `AssetAdminPenambahanLocaleTest.php`, `AssetRequestMessagesLocaleTest.php` |
| MOBILE (`test/asset/`) | `asset_ganti_rusak_message_test.dart`, `asset_ganti_rusak_request_test.dart`, `asset_penambahan_employee_test.dart`, `asset_penambahan_perlu_ganti_test.dart`, `asset_request_karyawan_test.dart` |

<a id="s11"></a>
## 11. Peminjaman & Pengembalian Karyawan

Pinjam sementara aset gudang dan kembalikan.

**Kode:** KRY05 · **Aktor:** Karyawan, Admin · **Endpoint:** 15

**Dokumen detail:** [dokumentasi-asset-peminjaman-karyawan.html](https://claude.ai/artifact/JV4AEk58cSvwbXcRno7fF1)

### Alur proses

```mermaid
flowchart TD
  A[Karyawan ajukan peminjaman] --> B[pengajuan, aset proses, notif admin]
  B -- batalkan --> X[dibatalkan, aset tersedia]
  B --> C{Admin per aset}
  C -- semua ditolak --> D[ditolak, aset tersedia]
  C -- disetujui + jadwal --> E[dikonfirmasi]
  E -- batalkan --> X
  E --> F[Karyawan terima: aktif, aset dipinjam]
  F --> G[Karyawan ajukan pengembalian]
  G --> H[Admin: kondisi normal, rusak, atau hilang per aset]
  H --> I[Pengembalian dan peminjaman selesai, asset_trx_log]
```

### Jalur file

| Urutan | Lapisan | File |
|---|---|---|
| 1 | Halaman / widget | `UI/Modul/Asset/AssetSaya/Peminjaman/AssetPeminjamanPicker.dart`<br>`UI/Modul/Asset/AssetSaya/Peminjaman/AssetPeminjamanWidgets.dart`<br>`UI/Modul/Asset/AssetSaya/Peminjaman/HalamanAssetPeminjaman.dart`<br>`UI/Modul/Asset/AssetSaya/Peminjaman/HalamanDetailAssetPeminjaman.dart`<br>`UI/Modul/Asset/AssetSaya/Peminjaman/HalamanTambahAssetPeminjaman.dart`<br>`UI/Modul/Asset/AssetAdmin/AssetAdminKaryawan/Peminjaman/AssetPeminjamanAdminConfirmationSheet.dart`<br>`UI/Modul/Asset/AssetAdmin/AssetAdminKaryawan/Peminjaman/AssetPeminjamanAdminWidgets.dart`<br>`UI/Modul/Asset/AssetAdmin/AssetAdminKaryawan/Peminjaman/HalamanAssetAdminDetailPeminjaman.dart`<br>`UI/Modul/Asset/AssetAdmin/AssetAdminKaryawan/Peminjaman/HalamanAssetAdminPeminjaman.dart`<br>`UI/Modul/Asset/Shared/Widgets/AssetPeminjamanTimeline.dart` |
| 2 | BLoC | `Bloc/Asset/AssetPeminjamanBloc.dart`<br>`Bloc/Asset/AssetPeminjamanAdminBloc.dart` |
| 3 | Service | `Repository/Service/assetPeminjamanApi.dart`<br>`Repository/Service/assetPeminjamanAdminApi.dart` |
| 4 | Model data mobile | `Repository/Model/Asset/mAssetPeminjaman.dart`<br>`Repository/Model/Asset/mAssetPeminjamanAdmin.dart` |
| 5 | Route API | `routes/modules/asset/RouteAsset.php` |
| 6 | Controller | `app/Http/Controllers/Asset/Admin/AssetAdminPeminjaman_c.php`<br>`app/Http/Controllers/Asset/Admin/AssetAdminPengembalian_c.php`<br>`app/Http/Controllers/Asset/Karyawan/AssetKaryawanPeminjaman_c.php` |
| 7 | Model API | `app/Models/Asset/AssetPeminjamanKaryawan_m.php` |

### Route halaman (router.dart)

| Nama route | Halaman |
|---|---|
| `halamanAssetPeminjaman` | `HalamanAssetPeminjaman` |
| `halamanAssetTambahPeminjaman` | `HalamanTambahAssetPeminjaman` |
| `halamanAssetDetailPeminjaman` | `HalamanDetailAssetPeminjaman` |
| `halamanAssetDetailPengembalian` | `HalamanDetailAssetPeminjaman` |
| `halamanAssetAdminPeminjaman` | `HalamanAssetAdminPeminjaman` |
| `halamanAssetAdminDetailPeminjaman` | `HalamanAssetAdminDetailPeminjaman` |
| `halamanAssetAdminDetailPengembalian` | `HalamanAssetAdminDetailPeminjaman` |

### Endpoint → controller → model

| Method | Path | Controller@method | Model::method | Notif |
|---|---|---|---|---|
| GET | `/asset/peminjaman-karyawan` | `AssetAdminPeminjaman_c@getPeminjamanKaryawan` | `AssetPeminjamanKaryawan_m::getPeminjamanPage`<br>`AssetPeminjamanKaryawan_m::getPeminjamanAdmin`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/peminjaman-karyawan/{id}` | `AssetAdminPeminjaman_c@getDetailPeminjamanKaryawan` | `AssetPeminjamanKaryawan_m::getDetailAdmin`<br>`Asset_m::isAdmin` |  |
| POST | `/asset/peminjaman-karyawan/{id}/konfirmasi` | `AssetAdminPeminjaman_c@konfirmasiPeminjamanKaryawan` | `AssetPeminjamanKaryawan_m::konfirmasiAdmin`<br>`Asset_m::isAdmin` | ya |
| GET | `/asset/pengembalian-karyawan` | `AssetAdminPengembalian_c@getPengembalianKaryawan` | `AssetPeminjamanKaryawan_m::getPeminjamanPage`<br>`AssetPeminjamanKaryawan_m::getPengembalianAdmin`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/pengembalian-karyawan/{id}` | `AssetAdminPengembalian_c@getDetailPengembalianKaryawan` | `AssetPeminjamanKaryawan_m::getDetailPengembalianAdmin`<br>`Asset_m::isAdmin` |  |
| POST | `/asset/pengembalian-karyawan/{id}/konfirmasi` | `AssetAdminPengembalian_c@konfirmasiPengembalianKaryawan` | `AssetPeminjamanKaryawan_m::konfirmasiPengembalianAdmin`<br>`Asset_m::isAdmin` | ya |
| GET | `/asset/karyawan/peminjaman/options` | `AssetKaryawanPeminjaman_c@getPeminjamanOptions` | `AssetPeminjamanKaryawan_m::getOptions` |  |
| GET | `/asset/karyawan/peminjaman` | `AssetKaryawanPeminjaman_c@getPeminjamanSaya` | `AssetPeminjamanKaryawan_m::getPeminjamanPage`<br>`AssetPeminjamanKaryawan_m::getPeminjaman` |  |
| POST | `/asset/karyawan/peminjaman` | `AssetKaryawanPeminjaman_c@storePeminjamanSaya` | `AssetPeminjamanKaryawan_m::store` | ya |
| POST | `/asset/karyawan/peminjaman/{id}/terima` | `AssetKaryawanPeminjaman_c@terimaPeminjamanSaya` | `AssetPeminjamanKaryawan_m::terimaKaryawan` | ya |
| POST | `/asset/karyawan/peminjaman/{id}/batalkan` | `AssetKaryawanPeminjaman_c@batalkanPeminjamanSaya` | `AssetPeminjamanKaryawan_m::batalkanKaryawan` | ya |
| POST | `/asset/karyawan/peminjaman/{id}/pengembalian` | `AssetKaryawanPeminjaman_c@ajukanPengembalianSaya` | `AssetPeminjamanKaryawan_m::ajukanPengembalianKaryawan` | ya |
| GET | `/asset/karyawan/peminjaman/{id}` | `AssetKaryawanPeminjaman_c@getDetailPeminjamanSaya` | `AssetPeminjamanKaryawan_m::getDetail` |  |
| GET | `/asset/karyawan/pengembalian` | `AssetKaryawanPeminjaman_c@getPengembalianSaya` | `AssetPeminjamanKaryawan_m::getPeminjamanPage`<br>`AssetPeminjamanKaryawan_m::getPengembalian` |  |
| GET | `/asset/karyawan/pengembalian/{id}` | `AssetKaryawanPeminjaman_c@getDetailPengembalianSaya` | `AssetPeminjamanKaryawan_m::getDetailPengembalian` |  |

### Tabel database

| Akses | Tabel |
|---|---|
| Ditulis (POST/PUT/DELETE) | `asset_data`, `asset_trx_log`, `asset_trx_peminjaman_karyawan`, `asset_trx_peminjaman_karyawan_item` |
| Hanya dibaca | `asset_role_admin`, `asset_kategori_m`, `asset_lokasi_m`, `asset_trx_penarikan_karyawan`, `asset_trx_penarikan_karyawan_item`, `asset_trx_penarikan_relasi`, `data_karyawan`, `master_cabang`, `master_departemen`, `master_jabatan` |

### Test

| Sisi | File |
|---|---|
| API (`tests/Asset/`) | `AssetPeminjamanLocaleTest.php`, `PeminjamanStatusMigrationTest.php` |
| MOBILE (`test/asset/`) | `asset_peminjaman_admin_test.dart`, `asset_peminjaman_badge_test.dart`, `asset_peminjaman_message_test.dart`, `asset_peminjaman_test.dart` |

<a id="s12"></a>
## 12. Pelaporan Kerusakan Karyawan

Karyawan melaporkan item rusak; admin mereview, bisa memberi unit pengganti.

**Kode:** KRY06 · **Aktor:** Karyawan, Admin · **Endpoint:** 13

**Dokumen detail:** [dokumentasi-asset-kerusakan-karyawan.html](https://claude.ai/artifact/41QvPgr7mFSge5gi7SQCjQ)

### Alur proses

```mermaid
flowchart TD
  A[Karyawan pilih aset + item rusak] --> B[Menunggu Review, notif admin]
  B --> C{Admin review per item}
  C -- semua ditolak --> D[Ditolak]
  C -- ada disetujui + jadwal --> E[Menunggu Serah Terima]
  E --> F[Karyawan: pelepasan]
  F --> G{Ada unit pengganti?}
  G -- tidak --> Z[Selesai]
  G -- ya --> H[Karyawan: checklist pengganti]
  H -- normal --> Z
  H -- rusak --> I[Admin: ganti-pengganti + jadwal]
  I --> E
```

### Jalur file

| Urutan | Lapisan | File |
|---|---|---|
| 1 | Halaman / widget | `UI/Modul/Asset/AssetSaya/Kerusakan/HalamanAssetKerusakan.dart`<br>`UI/Modul/Asset/AssetSaya/Kerusakan/HalamanDetailAssetKerusakan.dart`<br>`UI/Modul/Asset/AssetSaya/Kerusakan/HalamanTambahAssetKerusakan.dart`<br>`UI/Modul/Asset/AssetAdmin/AssetAdminKaryawan/Kerusakan/HalamanAssetAdminDetailKerusakan.dart`<br>`UI/Modul/Asset/AssetAdmin/AssetAdminKaryawan/Kerusakan/HalamanAssetAdminKerusakan.dart`<br>`UI/Modul/Asset/Shared/Widgets/AssetKerusakanTimeline.dart`<br>`UI/Modul/Asset/Shared/Widgets/AssetKerusakanWidgets.dart` |
| 2 | BLoC | `Bloc/Asset/AssetKerusakanBloc.dart`<br>`Bloc/Asset/AssetKerusakanAdminBloc.dart` |
| 3 | Service | `Repository/Service/assetKerusakanApi.dart` |
| 4 | Model data mobile | `Repository/Model/Asset/mAssetKerusakan.dart` |
| 5 | Route API | `routes/modules/asset/RouteAsset.php` |
| 6 | Controller | `app/Http/Controllers/Asset/Admin/AssetAdminRusak_c.php`<br>`app/Http/Controllers/Asset/Karyawan/AssetKaryawanRusak_c.php` |
| 7 | Model API | `app/Models/Asset/AssetRusakKaryawan_m.php` |

### Route halaman (router.dart)

| Nama route | Halaman |
|---|---|
| `halamanAssetKerusakan` | `HalamanAssetKerusakan`, `HalamanAssetUserGabungan` |
| `halamanAssetTambahKerusakan` | `HalamanTambahAssetKerusakan` |
| `halamanAssetDetailKerusakan` | `HalamanDetailAssetKerusakan` |
| `halamanAssetAdminKerusakan` | `HalamanAssetAdminKerusakan` |
| `halamanAssetAdminDetailKerusakan` | `HalamanAssetAdminDetailKerusakan` |

### Endpoint → controller → model

| Method | Path | Controller@method | Model::method | Notif |
|---|---|---|---|---|
| GET | `/asset/rusak-karyawan` | `AssetAdminRusak_c@getRusakKaryawan` | `AssetRusakKaryawan_m::getPage`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/rusak-karyawan/{id}/options` | `AssetAdminRusak_c@getRusakPenggantiOptions` | `AssetRusakKaryawan_m::getPenggantiOptions`<br>`Asset_m::isAdmin` |  |
| POST | `/asset/rusak-karyawan/{id}/review` | `AssetAdminRusak_c@reviewRusakKaryawan` | `AssetRusakKaryawan_m::review`<br>`Asset_m::isAdmin` | ya |
| PUT | `/asset/rusak-karyawan/{id}/jadwal` | `AssetAdminRusak_c@updateJadwalRusakKaryawan` | `AssetRusakKaryawan_m::updateJadwal`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/rusak-karyawan/{id}/selesai` | `AssetAdminRusak_c@selesaiRusakKaryawan` | `AssetRusakKaryawan_m::selesai`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/rusak-karyawan/{id}/ganti-pengganti` | `AssetAdminRusak_c@gantiPenggantiRusakKaryawan` | `AssetRusakKaryawan_m::gantiPengganti`<br>`Asset_m::isAdmin` | ya |
| GET | `/asset/rusak-karyawan/{id}` | `AssetAdminRusak_c@getDetailRusakKaryawan` | `AssetRusakKaryawan_m::getDetail`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/karyawan/rusak/options` | `AssetKaryawanRusak_c@getRusakOptions` | `AssetRusakKaryawan_m::getOptions` |  |
| GET | `/asset/karyawan/rusak` | `AssetKaryawanRusak_c@getRusakSaya` | `AssetRusakKaryawan_m::getPage` |  |
| POST | `/asset/karyawan/rusak` | `AssetKaryawanRusak_c@storeRusakSaya` | `AssetRusakKaryawan_m::store` | ya |
| POST | `/asset/karyawan/rusak/{id}/pelepasan` | `AssetKaryawanRusak_c@pelepasanRusakSaya` | `AssetRusakKaryawan_m::pelepasan` | ya |
| POST | `/asset/karyawan/rusak/{id}/checklist` | `AssetKaryawanRusak_c@checklistRusakSaya` | `AssetRusakKaryawan_m::submitChecklist` | ya |
| GET | `/asset/karyawan/rusak/{id}` | `AssetKaryawanRusak_c@getDetailRusakSaya` | `AssetRusakKaryawan_m::getDetail` |  |

### Tabel database

| Akses | Tabel |
|---|---|
| Ditulis (POST/PUT/DELETE) | `asset_data`, `asset_trx_rusak_karyawan`, `asset_trx_rusak_karyawan_item` |
| Hanya dibaca | `asset_role_admin`, `asset_kategori_m`, `asset_trx_pemeliharaan_karyawan`, `asset_trx_pemeliharaan_karyawan_item`, `asset_trx_penarikan_karyawan`, `asset_trx_penarikan_karyawan_item`, `asset_trx_retur_karyawan`, `asset_trx_retur_karyawan_item`, `asset_trx_upgrade_karyawan`, `asset_trx_upgrade_karyawan_item`, `data_karyawan`, `master_cabang`, `master_departemen`, `master_jabatan` |

### Test

| Sisi | File |
|---|---|
| API (`tests/Asset/`) | `AssetRusakKaryawanTest.php`, `AssetRusakLocaleTest.php` |
| MOBILE (`test/asset/`) | `asset_kerusakan_test.dart` |

### Catatan

- Endpoint `POST asset/rusak-karyawan/{id}/selesai` masih terdaftar di route (jalur lama); checklist normal sudah menyelesaikan transaksi otomatis.

<a id="s13"></a>
## 13. Upgrade Asset Karyawan

Upgrade komponen aset yang dipegang karyawan.

**Kode:** KRY-07 · **Aktor:** Karyawan, Admin · **Endpoint:** 13

**Dokumen detail:** [dokumentasi-asset-upgrade-karyawan.html](https://claude.ai/artifact/K1Wo3GuU9sn3VjMtFjsNPz)

### Alur proses

```mermaid
flowchart TD
  A[Jalur A: karyawan ajukan] --> R{Admin review}
  R -- tolak --> T[Ditolak]
  R -- setujui + jadwal --> P[Menunggu Pengambilan]
  B[Jalur B: admin buat + jadwal] --> P
  P --> S[Karyawan: pelepasan]
  S --> D[Dalam Service, aset dalam_perbaikan]
  D --> H[Admin: hasil upgrade + jadwal kembali]
  H --> G[Karyawan: terima]
  G --> F[Selesai, aset terpakai]
```

### Jalur file

| Urutan | Lapisan | File |
|---|---|---|
| 1 | Halaman / widget | `UI/Modul/Asset/Upgrade/AssetUpgradeWidgets.dart`<br>`UI/Modul/Asset/Upgrade/HalamanAssetUpgrade.dart`<br>`UI/Modul/Asset/Upgrade/HalamanDetailAssetUpgrade.dart`<br>`UI/Modul/Asset/Upgrade/HalamanTambahAssetUpgrade.dart` |
| 2 | BLoC | `Bloc/Asset/AssetUpgradeBloc.dart` |
| 3 | Service | `Repository/Service/assetUpgradeApi.dart` |
| 4 | Model data mobile | `Repository/Model/Asset/mAssetKerusakan.dart`<br>`Repository/Model/Asset/mAssetUpgrade.dart` |
| 5 | Route API | `routes/modules/asset/RouteAsset.php` |
| 6 | Controller | `app/Http/Controllers/Asset/Admin/AssetAdminUpgrade_c.php`<br>`app/Http/Controllers/Asset/Karyawan/AssetKaryawanUpgrade_c.php` |
| 7 | Model API | `app/Models/Asset/AssetUpgradeKaryawan_m.php` |

### Route halaman (router.dart)

| Nama route | Halaman |
|---|---|
| `halamanAssetAdminUpgrade` | `HalamanAssetUpgrade`, `HalamanAssetUserGabungan` |
| `halamanAssetAdminTambahUpgrade` | `HalamanTambahAssetUpgrade` |
| `halamanAssetAdminDetailUpgrade` | `HalamanDetailAssetUpgrade` |

### Endpoint → controller → model

| Method | Path | Controller@method | Model::method | Notif |
|---|---|---|---|---|
| GET | `/asset/upgrade-karyawan/options` | `AssetAdminUpgrade_c@getUpgradeOptions` | `AssetUpgradeKaryawan_m::getAdminOptions`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/upgrade-karyawan` | `AssetAdminUpgrade_c@getUpgradeKaryawan` | `AssetUpgradeKaryawan_m::getPage`<br>`Asset_m::isAdmin` |  |
| POST | `/asset/upgrade-karyawan` | `AssetAdminUpgrade_c@storeUpgradeKaryawan` | `AssetUpgradeKaryawan_m::storeAdmin`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/upgrade-karyawan/{id}/review` | `AssetAdminUpgrade_c@reviewUpgradeKaryawan` | `AssetUpgradeKaryawan_m::review`<br>`Asset_m::isAdmin` | ya |
| PUT | `/asset/upgrade-karyawan/{id}/jadwal` | `AssetAdminUpgrade_c@updateJadwalUpgradeKaryawan` | `AssetUpgradeKaryawan_m::updateJadwal`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/upgrade-karyawan/{id}/hasil` | `AssetAdminUpgrade_c@hasilUpgradeKaryawan` | `AssetUpgradeKaryawan_m::hasil`<br>`Asset_m::isAdmin` | ya |
| GET | `/asset/upgrade-karyawan/{id}` | `AssetAdminUpgrade_c@getDetailUpgradeKaryawan` | `AssetUpgradeKaryawan_m::getDetail`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/karyawan/upgrade/options` | `AssetKaryawanUpgrade_c@getUpgradeOptionsSaya` | `AssetUpgradeKaryawan_m::getOptions` |  |
| GET | `/asset/karyawan/upgrade` | `AssetKaryawanUpgrade_c@getUpgradeSaya` | `AssetUpgradeKaryawan_m::getPage` |  |
| POST | `/asset/karyawan/upgrade` | `AssetKaryawanUpgrade_c@storeUpgradeSaya` | `AssetUpgradeKaryawan_m::storeKaryawan` | ya |
| POST | `/asset/karyawan/upgrade/{id}/pelepasan` | `AssetKaryawanUpgrade_c@pelepasanUpgradeSaya` | `AssetUpgradeKaryawan_m::pelepasan` | ya |
| POST | `/asset/karyawan/upgrade/{id}/terima` | `AssetKaryawanUpgrade_c@terimaUpgradeSaya` | `AssetUpgradeKaryawan_m::terima` | ya |
| GET | `/asset/karyawan/upgrade/{id}` | `AssetKaryawanUpgrade_c@getDetailUpgradeSaya` | `AssetUpgradeKaryawan_m::getDetail` |  |

### Tabel database

| Akses | Tabel |
|---|---|
| Ditulis (POST/PUT/DELETE) | `asset_data`, `asset_data_item`, `asset_trx_upgrade_karyawan`, `asset_trx_upgrade_karyawan_item` |
| Hanya dibaca | `asset_role_admin`, `asset_kategori_m`, `asset_trx_pemeliharaan_karyawan`, `asset_trx_pemeliharaan_karyawan_item`, `asset_trx_penarikan_karyawan`, `asset_trx_penarikan_karyawan_item`, `asset_trx_retur_karyawan`, `asset_trx_retur_karyawan_item`, `asset_trx_rusak_karyawan`, `asset_trx_rusak_karyawan_item`, `data_karyawan`, `master_cabang`, `master_departemen` |

### Test

| Sisi | File |
|---|---|
| API (`tests/Asset/`) | `AssetUpgradeKaryawanTest.php`, `AssetUpgradeLocaleTest.php` |
| MOBILE (`test/asset/`) | `asset_upgrade_test.dart` |

<a id="s14"></a>
## 14. Pemeliharaan Terjadwal Karyawan

Servis berkala aset yang dipegang karyawan.

**Kode:** PML01 · **Aktor:** Admin, Karyawan, PIC Pendamping · **Endpoint:** 17

**Dokumen detail:** [dokumentasi-asset-pemeliharaan-karyawan.html](https://claude.ai/artifact/JVsQrBXAggymxCDz1tT2St)

### Alur proses

```mermaid
flowchart TD
  A[Admin buat PM + usulan jadwal] --> B[konfirmasi_jadwal]
  B -- karyawan usul lain --> C[Admin ubah / setujui jadwal]
  C --> B
  B -- setuju --> D[penjadwalan]
  D --> E{Mekanisme}
  E -- hadir langsung --> G[pelaksanaan]
  E -- diserahkan --> F[menunggu_pengambilan: checklist admin + pelepasan karyawan]
  F --> G
  G --> H[Hasil checklist]
  H --> I[menunggu_review]
  I -- hasil baik, diserahkan --> J[menunggu_pengembalian]
  J --> K[Karyawan terima]
  I -- hadir langsung / aset ditarik --> Z[selesai]
  K --> Z
```

### Jalur file

| Urutan | Lapisan | File |
|---|---|---|
| 1 | Halaman / widget | `UI/Modul/Asset/Pemeliharaan/HalamanDetailAssetPemeliharaan.dart`<br>`UI/Modul/Asset/Pemeliharaan/HalamanMonitoringPemeliharaan.dart`<br>`UI/Modul/Asset/Pemeliharaan/AssetPemeliharaanWidgets.dart`<br>`UI/Modul/Asset/Pemeliharaan/AssetFotoPreview.dart` |
| 2 | BLoC | `Bloc/Asset/AssetPemeliharaanBloc.dart` |
| 3 | Service | `Repository/Service/assetPemeliharaanApi.dart` |
| 4 | Model data mobile | `Repository/Model/Asset/mAssetKerusakan.dart`<br>`Repository/Model/Asset/mAssetPemeliharaan.dart` |
| 5 | Route API | `routes/modules/asset/RouteAsset.php` |
| 6 | Controller | `app/Http/Controllers/Asset/Admin/AssetAdminPemeliharaan_c.php`<br>`app/Http/Controllers/Asset/Karyawan/AssetKaryawanPemeliharaan_c.php` |
| 7 | Model API | `app/Models/Asset/AssetPemeliharaanKaryawan_m.php` |

### Route halaman (router.dart)

| Nama route | Halaman |
|---|---|
| `halamanAssetAdminPemeliharaan` | `HalamanAssetAdminPemeliharaanGabungan` |
| `halamanAssetAdminMonitoringPemeliharaan` | `HalamanMonitoringPemeliharaan` |
| `halamanAssetAdminDetailPemeliharaan` | `HalamanDetailAssetPemeliharaan` |

### Endpoint → controller → model

| Method | Path | Controller@method | Model::method | Notif |
|---|---|---|---|---|
| GET | `/asset/pemeliharaan-karyawan/monitoring` | `AssetAdminPemeliharaan_c@getMonitoringPemeliharaan` | `AssetPemeliharaanKaryawan_m::getMonitoring`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/pemeliharaan-karyawan/options` | `AssetAdminPemeliharaan_c@getPemeliharaanOptions` | `AssetPemeliharaanKaryawan_m::getAdminOptions`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/pemeliharaan-karyawan` | `AssetAdminPemeliharaan_c@getPemeliharaanKaryawan` | `AssetPemeliharaanKaryawan_m::getPage`<br>`Asset_m::isAdmin` |  |
| POST | `/asset/pemeliharaan-karyawan` | `AssetAdminPemeliharaan_c@storePemeliharaanKaryawan` | `AssetPemeliharaanKaryawan_m::store`<br>`Asset_m::isAdmin` | ya |
| PUT | `/asset/pemeliharaan-karyawan/{id}/jadwal` | `AssetAdminPemeliharaan_c@updateJadwalPemeliharaan` | `AssetPemeliharaanKaryawan_m::updateJadwal`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/pemeliharaan-karyawan/{id}/jadwal/setujui` | `AssetAdminPemeliharaan_c@setujuiRevisiJadwalPemeliharaan` | `AssetPemeliharaanKaryawan_m::setujuiRevisiJadwal`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/pemeliharaan-karyawan/{id}/pelaksanaan` | `AssetAdminPemeliharaan_c@aturPelaksanaanPemeliharaan` | `AssetPemeliharaanKaryawan_m::aturPelaksanaan`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/pemeliharaan-karyawan/{id}/checklist-pengambilan` | `AssetAdminPemeliharaan_c@checklistPengambilanPemeliharaan` | `AssetPemeliharaanKaryawan_m::checklistPengambilan`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/pemeliharaan-karyawan/{id}/hasil` | `AssetAdminPemeliharaan_c@hasilPemeliharaanKaryawan` | `AssetPemeliharaanKaryawan_m::hasil`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/pemeliharaan-karyawan/{id}/review` | `AssetAdminPemeliharaan_c@reviewPemeliharaanKaryawan` | `AssetPemeliharaanKaryawan_m::review`<br>`Asset_m::isAdmin` | ya |
| GET | `/asset/pemeliharaan-karyawan/{id}` | `AssetAdminPemeliharaan_c@getDetailPemeliharaanKaryawan` | `AssetPemeliharaanKaryawan_m::getDetail`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/karyawan/pemeliharaan` | `AssetKaryawanPemeliharaan_c@getPemeliharaanSaya` | `AssetPemeliharaanKaryawan_m::getPage` |  |
| POST | `/asset/karyawan/pemeliharaan/{id}/jadwal` | `AssetKaryawanPemeliharaan_c@konfirmasiJadwalPemeliharaanSaya` | `AssetPemeliharaanKaryawan_m::konfirmasiJadwal` | ya |
| POST | `/asset/karyawan/pemeliharaan/{id}/pelepasan` | `AssetKaryawanPemeliharaan_c@pelepasanPemeliharaanSaya` | `AssetPemeliharaanKaryawan_m::pelepasan` | ya |
| POST | `/asset/karyawan/pemeliharaan/{id}/hasil` | `AssetKaryawanPemeliharaan_c@hasilPemeliharaanSaya` | `AssetPemeliharaanKaryawan_m::hasil` | ya |
| POST | `/asset/karyawan/pemeliharaan/{id}/terima` | `AssetKaryawanPemeliharaan_c@terimaPemeliharaanSaya` | `AssetPemeliharaanKaryawan_m::terima` | ya |
| GET | `/asset/karyawan/pemeliharaan/{id}` | `AssetKaryawanPemeliharaan_c@getDetailPemeliharaanSaya` | `AssetPemeliharaanKaryawan_m::getDetail` |  |

### Tabel database

| Akses | Tabel |
|---|---|
| Ditulis (POST/PUT/DELETE) | `asset_data`, `asset_pendamping_m`, `asset_trx_pemeliharaan_karyawan`, `asset_trx_pemeliharaan_karyawan_item`, `asset_trx_pemeliharaan_karyawan_jadwal`, `asset_trx_request_karyawan`, `asset_trx_request_karyawan_item` |
| Hanya dibaca | `asset_role_admin`, `asset_kategori_m`, `asset_trx_penarikan_karyawan`, `asset_trx_penarikan_karyawan_item`, `asset_trx_retur_karyawan`, `asset_trx_retur_karyawan_item`, `asset_trx_rusak_karyawan`, `asset_trx_rusak_karyawan_item`, `asset_trx_upgrade_karyawan`, `asset_trx_upgrade_karyawan_item`, `asset_vendor_m`, `data_karyawan`, `master_cabang`, `master_departemen`, `master_jabatan` |

### Test

| Sisi | File |
|---|---|
| API (`tests/Asset/`) | `AssetPemeliharaanKaryawanTest.php`, `AssetPemeliharaanLocaleTest.php` |
| MOBILE (`test/asset/`) | `asset_pemeliharaan_test.dart` |

### Catatan

- Hasil review 4-5 menarik aset ke gudang sebagai rusak; unit pengganti dibuat lewat transaksi penambahan.

<a id="s15"></a>
## 15. Retur Asset Karyawan

Karyawan mengembalikan aset (tidak digunakan atau tukar unit).

**Kode:** KRY04 · **Aktor:** Karyawan, Admin · **Endpoint:** 9

**Dokumen detail:** [dokumentasi-asset-retur-karyawan.html](https://claude.ai/artifact/22ALBb1va2HSoVNsP8NNih)

### Alur proses

```mermaid
flowchart TD
  A[Karyawan pilih aset + alasan] --> B[pengajuan, notif admin]
  B --> C{Admin: konfirmasi per aset}
  C -- semua ditolak --> D[ditolak]
  C -- disetujui, opsional unit pengganti --> E[disetujui / proses]
  E --> F[Admin: terima aset + lokasi gudang]
  F --> G[Aset lama ke gudang, pengganti ke karyawan, asset_trx_log]
```

### Jalur file

| Urutan | Lapisan | File |
|---|---|---|
| 1 | Halaman / widget | `UI/Modul/Asset/AssetSaya/Retur/AssetReturPicker.dart`<br>`UI/Modul/Asset/AssetSaya/Retur/HalamanAssetRetur.dart`<br>`UI/Modul/Asset/AssetSaya/Retur/HalamanDetailAssetRetur.dart`<br>`UI/Modul/Asset/AssetSaya/Retur/HalamanTambahAssetRetur.dart`<br>`UI/Modul/Asset/AssetAdmin/AssetAdminKaryawan/Retur/AssetReturAdminConfirmationSheet.dart`<br>`UI/Modul/Asset/AssetAdmin/AssetAdminKaryawan/Retur/HalamanAssetAdminDetailRetur.dart`<br>`UI/Modul/Asset/AssetAdmin/AssetAdminKaryawan/Retur/HalamanAssetAdminRetur.dart`<br>`UI/Modul/Asset/Shared/Widgets/AssetReturTimeline.dart` |
| 2 | BLoC | `Bloc/Asset/AssetReturBloc.dart`<br>`Bloc/Asset/AssetReturAdminBloc.dart` |
| 3 | Service | `Repository/Service/assetReturApi.dart`<br>`Repository/Service/assetReturAdminApi.dart` |
| 4 | Model data mobile | `Repository/Model/Asset/mAssetRetur.dart` |
| 5 | Route API | `routes/modules/asset/RouteAsset.php` |
| 6 | Controller | `app/Http/Controllers/Asset/Admin/AssetAdminRetur_c.php`<br>`app/Http/Controllers/Asset/Karyawan/AssetKaryawanRetur_c.php` |
| 7 | Model API | `app/Models/Asset/AssetReturKaryawan_m.php` |

### Route halaman (router.dart)

| Nama route | Halaman |
|---|---|
| `halamanAssetRetur` | `HalamanAssetRetur`, `HalamanAssetUserGabungan` |
| `halamanAssetTambahRetur` | `HalamanTambahAssetRetur` |
| `halamanAssetDetailRetur` | `HalamanDetailAssetRetur` |
| `halamanAssetAdminRetur` | `HalamanAssetAdminRetur` |
| `halamanAssetAdminDetailRetur` | `HalamanAssetAdminDetailRetur` |

### Endpoint → controller → model

| Method | Path | Controller@method | Model::method | Notif |
|---|---|---|---|---|
| GET | `/asset/retur-karyawan/options` | `AssetAdminRetur_c@getReturOptions` | `AssetReturKaryawan_m::getAdminOptions`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/retur-karyawan` | `AssetAdminRetur_c@getReturKaryawan` | `AssetReturKaryawan_m::getReturAdminPage`<br>`AssetReturKaryawan_m::getReturAdmin`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/retur-karyawan/{id}` | `AssetAdminRetur_c@getDetailReturKaryawan` | `AssetReturKaryawan_m::getDetailAdmin`<br>`Asset_m::isAdmin` |  |
| POST | `/asset/retur-karyawan/{id}/konfirmasi` | `AssetAdminRetur_c@konfirmasiReturKaryawan` | `AssetReturKaryawan_m::konfirmasiAdmin`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/retur-karyawan/{id}/terima` | `AssetAdminRetur_c@terimaReturKaryawan` | `AssetReturKaryawan_m::terimaAdmin`<br>`Asset_m::isAdmin` | ya |
| GET | `/asset/karyawan/retur/options` | `AssetKaryawanRetur_c@getReturOptions` | `AssetReturKaryawan_m::getOptions` |  |
| GET | `/asset/karyawan/retur` | `AssetKaryawanRetur_c@getReturSaya` | `AssetReturKaryawan_m::getReturPage`<br>`AssetReturKaryawan_m::getRetur` |  |
| POST | `/asset/karyawan/retur` | `AssetKaryawanRetur_c@storeReturSaya` | `AssetReturKaryawan_m::store` | ya |
| GET | `/asset/karyawan/retur/{id}` | `AssetKaryawanRetur_c@getDetailReturSaya` | `AssetReturKaryawan_m::getDetail` |  |

### Tabel database

| Akses | Tabel |
|---|---|
| Ditulis (POST/PUT/DELETE) | `asset_data`, `asset_trx_log`, `asset_trx_retur_karyawan`, `asset_trx_retur_karyawan_item` |
| Hanya dibaca | `asset_role_admin`, `asset_kategori_m`, `asset_lokasi_m`, `asset_trx_pemeliharaan_karyawan`, `asset_trx_pemeliharaan_karyawan_item`, `asset_trx_penarikan_karyawan`, `asset_trx_penarikan_karyawan_item`, `asset_trx_rusak_karyawan`, `asset_trx_rusak_karyawan_item`, `asset_trx_upgrade_karyawan`, `asset_trx_upgrade_karyawan_item`, `data_karyawan`, `master_cabang`, `master_departemen`, `master_jabatan` |

### Test

| Sisi | File |
|---|---|
| API (`tests/Asset/`) | tidak ada file khusus yang teridentifikasi |
| MOBILE (`test/asset/`) | `asset_retur_admin_confirmation_test.dart`, `asset_retur_widget_test.dart` |

<a id="s16"></a>
## 16. Penarikan Asset Karyawan

Admin menarik semua atau sebagian aset karyawan kembali ke gudang.

**Kode:** KRY02 · **Aktor:** Admin, Karyawan · **Endpoint:** 12

**Dokumen detail:** [dokumentasi-asset-penarikan-karyawan.html](https://claude.ai/artifact/XttebPezKBzVWngbzMyvZ5)

### Alur proses

```mermaid
flowchart TD
  A[Admin pilih karyawan, aset, jadwal] --> B{Simpan}
  B -- draft --> C[draft: ubah atau hapus]
  C --> D[pengajuan, notif karyawan]
  B -- submit --> D
  D --> E[Karyawan konfirmasi: normal, rusak, hilang]
  E --> F[dikonfirmasi, notif admin]
  F --> G[Admin terima penyerahan]
  G --> H[selesai, asset_trx_log]
```

### Jalur file

| Urutan | Lapisan | File |
|---|---|---|
| 1 | Halaman / widget | `UI/Modul/Asset/Penarikan/AssetPenarikanWidgets.dart`<br>`UI/Modul/Asset/Penarikan/HalamanAssetPenarikan.dart`<br>`UI/Modul/Asset/Penarikan/HalamanAssetPenarikanDetail.dart`<br>`UI/Modul/Asset/Penarikan/HalamanAssetPenarikanForm.dart`<br>`UI/Modul/Asset/Shared/Widgets/AssetPenarikanTimeline.dart` |
| 2 | BLoC | `Bloc/Asset/AssetPenarikanBloc.dart` |
| 3 | Service | `Repository/Service/assetPenarikanApi.dart` |
| 4 | Model data mobile | `Repository/Model/Asset/mAssetPenarikan.dart` |
| 5 | Route API | `routes/modules/asset/RouteAsset.php` |
| 6 | Controller | `app/Http/Controllers/Asset/Admin/AssetAdminPenarikan_c.php`<br>`app/Http/Controllers/Asset/Karyawan/AssetKaryawanPenarikan_c.php` |
| 7 | Model API | `app/Models/Asset/AssetPenarikanKaryawan_m.php` |

### Route halaman (router.dart)

| Nama route | Halaman |
|---|---|
| `halamanAssetAdminAddPenarikan` | `HalamanAssetPenarikanForm` |
| `halamanAssetAdminDetailPenarikan` | `HalamanAssetPenarikanDetail` |
| `halamanAssetEmployeePenarikan` | `HalamanAssetPenarikan`, `HalamanAssetUserGabungan` |
| `halamanAssetEmployeeDetailPenarikan` | `HalamanAssetPenarikanDetail` |

### Endpoint → controller → model

| Method | Path | Controller@method | Model::method | Notif |
|---|---|---|---|---|
| GET | `/asset/penarikan-karyawan/options` | `AssetAdminPenarikan_c@penarikanOptions` | `AssetPenarikanKaryawan_m::getOptions`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/penarikan-karyawan/aset-dibawa` | `AssetAdminPenarikan_c@penarikanAsetDibawa` | `AssetPenarikanKaryawan_m::getCarriedAssets`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/penarikan-karyawan` | `AssetAdminPenarikan_c@getPenarikanKaryawan` | `AssetPenarikanKaryawan_m::getPage`<br>`Asset_m::isAdmin` |  |
| POST | `/asset/penarikan-karyawan` | `AssetAdminPenarikan_c@storePenarikanKaryawan` | `AssetPenarikanKaryawan_m::store`<br>`Asset_m::isAdmin` | ya |
| GET | `/asset/penarikan-karyawan/{id}` | `AssetAdminPenarikan_c@getDetailPenarikanKaryawan` | `AssetPenarikanKaryawan_m::getDetail`<br>`Asset_m::isAdmin` |  |
| PUT | `/asset/penarikan-karyawan/{id}` | `AssetAdminPenarikan_c@updatePenarikanDraft` | `AssetPenarikanKaryawan_m::updateDraft`<br>`Asset_m::isAdmin` | ya |
| DELETE | `/asset/penarikan-karyawan/{id}` | `AssetAdminPenarikan_c@deletePenarikanDraft` | `AssetPenarikanKaryawan_m::deleteDraft`<br>`Asset_m::isAdmin` |  |
| PUT | `/asset/penarikan-karyawan/{id}/jadwal` | `AssetAdminPenarikan_c@updateJadwalPenarikan` | `AssetPenarikanKaryawan_m::schedule`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/penarikan-karyawan/{id}/terima` | `AssetAdminPenarikan_c@terimaPenarikanKaryawan` | `AssetPenarikanKaryawan_m::receive`<br>`Asset_m::isAdmin` | ya |
| GET | `/asset/karyawan/penarikan` | `AssetKaryawanPenarikan_c@getPenarikanSaya` | `AssetPenarikanKaryawan_m::getPage`<br>`Asset_m::findActiveKaryawan` |  |
| GET | `/asset/karyawan/penarikan/{id}` | `AssetKaryawanPenarikan_c@getDetailPenarikanSaya` | `AssetPenarikanKaryawan_m::getDetail`<br>`Asset_m::findActiveKaryawan` |  |
| POST | `/asset/karyawan/penarikan/{id}/konfirmasi` | `AssetKaryawanPenarikan_c@konfirmasiPenarikanSaya` | `AssetPenarikanKaryawan_m::confirm`<br>`Asset_m::findActiveKaryawan` | ya |

### Tabel database

| Akses | Tabel |
|---|---|
| Ditulis (POST/PUT/DELETE) | `asset_data`, `asset_trx_log`, `asset_trx_peminjaman_karyawan`, `asset_trx_peminjaman_karyawan_item`, `asset_trx_penarikan_karyawan`, `asset_trx_penarikan_karyawan_item`, `asset_trx_penarikan_relasi` |
| Hanya dibaca | `asset_role_admin`, `asset_kategori_m`, `asset_lokasi_m`, `asset_trx_onboarding_karyawan`, `asset_trx_onboarding_karyawan_item`, `asset_trx_pemeliharaan_karyawan`, `asset_trx_pemeliharaan_karyawan_item`, `asset_trx_request_karyawan`, `asset_trx_request_karyawan_item`, `asset_trx_retur_karyawan`, `asset_trx_retur_karyawan_item`, `asset_trx_rusak_karyawan`, `asset_trx_rusak_karyawan_item`, `asset_trx_upgrade_karyawan`, `asset_trx_upgrade_karyawan_item`, `data_karyawan`, `master_cabang`, `master_departemen`, `master_jabatan` |

### Test

| Sisi | File |
|---|---|
| API (`tests/Asset/`) | `AssetPenarikanModelTest.php`, `AssetPenarikanRouteTest.php`, `OffboardingLegacyStatusMigrationTest.php`, `OffboardingStatusMigrationTest.php`, `PenarikanRenameMigrationTest.php` |
| MOBILE (`test/asset/`) | `asset_admin_penarikan_gabungan_test.dart`, `asset_penarikan_bloc_test.dart`, `asset_penarikan_model_test.dart`, `asset_penarikan_route_test.dart`, `asset_penarikan_widget_test.dart`, `asset_user_penarikan_gabungan_test.dart` |

### Catatan

- Aset pinjaman ikut ditarik lewat transaksi anak pengembalian (tabel `asset_trx_penarikan_relasi`).

<a id="s17"></a>
## 17. Beranda PIC Ruangan

Daftar ruangan dan aset yang menjadi tanggung jawab PIC.

**Kode:** PIC · **Aktor:** PIC Ruangan · **Endpoint:** 1

**Dokumen detail:** [dokumentasi-asset-pendamping-pic.html](https://claude.ai/artifact/4kjHNZDxgZwPnEk164EfCY)

### Alur proses

```mermaid
flowchart TD
  A[Beranda Asset] --> B[PicRuanganSection]
  B --> C[GET asset/karyawan/pic-ruangan]
  C --> D[HalamanDetailRuanganSaya]
  D --> E[Request, Retur, Kerusakan, Upgrade ruangan]
  C --> F[Penarikan, Relokasi, Pemeliharaan ruangan]
```

### Jalur file

| Urutan | Lapisan | File |
|---|---|---|
| 1 | Halaman / widget | `UI/Modul/Asset/PicRuangan/PicRuanganSection.dart`<br>`UI/Modul/Asset/PicRuangan/HalamanDetailRuanganSaya.dart`<br>`UI/Modul/Asset/PicRuangan/PicRuanganFormat.dart`<br>`UI/Modul/Asset/PicRuangan/AssetRuanganTimeline.dart` |
| 2 | BLoC | `Bloc/Asset/AssetPicRuanganBloc.dart`<br>`Bloc/Asset/AssetPicRuanganDetailBloc.dart` |
| 3 | Service | `Repository/Service/assetPicRuanganApi.dart` |
| 4 | Model data mobile | `Repository/Model/Asset/mAssetPicRuangan.dart` |
| 5 | Route API | `routes/modules/asset/RouteAsset.php` |
| 6 | Controller | `app/Http/Controllers/Asset/Karyawan/AssetKaryawanPicRuangan_c.php` |
| 7 | Model API | `app/Models/Asset/AssetLokasiPic_m.php` |

### Endpoint → controller → model

| Method | Path | Controller@method | Model::method | Notif |
|---|---|---|---|---|
| GET | `/asset/karyawan/pic-ruangan` | `AssetKaryawanPicRuangan_c@getAssetRuanganSaya` | `AssetLokasiPic_m::getAssetRuanganSaya` |  |

### Tabel database

| Akses | Tabel |
|---|---|
| Ditulis (POST/PUT/DELETE) | tidak ada |
| Hanya dibaca | `asset_data`, `asset_kategori_m`, `asset_lokasi_m`, `asset_lokasi_pic_m`, `asset_trx_kerusakan_ruangan`, `asset_trx_kerusakan_ruangan_item`, `asset_trx_pemeliharaan_ruangan`, `asset_trx_pemeliharaan_ruangan_jadwal`, `asset_trx_penarikan_ruangan`, `asset_trx_penarikan_ruangan_item`, `asset_trx_relokasi_ruangan`, `asset_trx_relokasi_ruangan_item`, `asset_trx_request_ruangan`, `asset_trx_request_ruangan_item`, `asset_trx_request_ruangan_jadwal`, `asset_trx_retur_ruangan`, `asset_trx_retur_ruangan_item`, `asset_trx_upgrade_ruangan`, `asset_trx_upgrade_ruangan_item`, `data_karyawan`, `master_cabang`, `master_departemen` |

### Test

| Sisi | File |
|---|---|
| API (`tests/Asset/`) | `AssetLokasiPicTest.php` |
| MOBILE (`test/asset/`) | `asset_pic_ruangan_test.dart`, `asset_ruangan_saya_detail_test.dart` |

### Catatan

- Master PIC ruangan ada di tabel `asset_lokasi_pic_m`.

<a id="s18"></a>
## 18. Pengajuan & Penambahan Asset Ruangan

Menambah aset ke ruangan: diajukan PIC (Jalur A) atau dibuat langsung admin (Jalur B).

**Kode:** ALK-RGN04 · **Aktor:** PIC Ruangan, Admin/HR · **Endpoint:** 14

**Dokumen detail:** [dokumentasi-asset-penambahan-ruangan.html](https://claude.ai/artifact/Q13Gc2WguNBMrqv2EgGpZ8)

### Alur proses

```mermaid
flowchart TD
  A[Jalur A: PIC mengajukan] --> R{Admin review}
  R -- tolak --> T[ditolak]
  R -- setujui + aset + jadwal --> H[menunggu_serah_terima]
  B[Jalur B: admin buat] --> H
  H --> C[PIC terima + cek tiap aset]
  C --> V[menunggu_review]
  V -- ada rusak: pengganti --> H
  V -- semua baik: konfirmasi --> Z[selesai, aset terpakai di ruangan]
```

### Jalur file

| Urutan | Lapisan | File |
|---|---|---|
| 1 | Halaman / widget | `UI/Modul/Asset/AssetAdmin/AssetAdminRuangan/HalamanAssetAdminAddPenambahanRuangan.dart`<br>`UI/Modul/Asset/AssetAdmin/AssetAdminRuangan/HalamanAssetAdminDetailPenambahanRuangan.dart`<br>`UI/Modul/Asset/AssetAdmin/AssetAdminRuangan/HalamanAssetAdminPenambahanRuangan.dart`<br>`UI/Modul/Asset/PicRuangan/HalamanAjukanRequestPicRuangan.dart`<br>`UI/Modul/Asset/PicRuangan/HalamanDetailPenambahanPicRuangan.dart` |
| 2 | BLoC | `Bloc/Asset/AssetAdminRuanganListBloc.dart`<br>`Bloc/Asset/AssetAdminRuanganFormBloc.dart`<br>`Bloc/Asset/AssetAdminRuanganDetailBloc.dart`<br>`Bloc/Asset/AssetPicRuanganRequestFormBloc.dart`<br>`Bloc/Asset/AssetPicRuanganDetailBloc.dart` |
| 3 | Service | `Repository/Service/assetAdminRuanganApi.dart`<br>`Repository/Service/assetPicRuanganApi.dart` |
| 4 | Model data mobile | `Repository/Model/Asset/mAssetAdminRuangan.dart`<br>`Repository/Model/Asset/mAssetPicRuangan.dart` |
| 5 | Route API | `routes/modules/asset/RouteAsset.php` |
| 6 | Controller | `app/Http/Controllers/Asset/Admin/AssetAdminRequestRuangan_c.php`<br>`app/Http/Controllers/Asset/Karyawan/AssetKaryawanRequestRuangan_c.php` |
| 7 | Model API | `app/Models/Asset/AssetRequestRuangan_m.php` |

### Route halaman (router.dart)

| Nama route | Halaman |
|---|---|
| `halamanAssetPicRuanganRequest` | `HalamanDetailPenambahanPicRuangan` |
| `halamanAssetAdminRequestRuangan` | `HalamanAssetAdminPenambahanRuangan` |
| `halamanAssetAdminPengajuanRuangan` | `HalamanAssetAdminPenambahanRuangan` |
| `halamanAssetAdminAddRequestRuangan` | `HalamanAssetAdminAddPenambahanRuangan` |
| `halamanAssetAdminDetailRequestRuangan` | `HalamanAssetAdminDetailPenambahanRuangan` |

### Endpoint → controller → model

| Method | Path | Controller@method | Model::method | Notif |
|---|---|---|---|---|
| GET | `/asset/request-ruangan/options` | `AssetAdminRequestRuangan_c@getRequestRuanganOptions` | `AssetRequestRuangan_m::getOptionsAdmin`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/request-ruangan` | `AssetAdminRequestRuangan_c@getRequestRuangan` | `AssetRequestRuangan_m::getPageAdmin`<br>`Asset_m::isAdmin` |  |
| POST | `/asset/request-ruangan` | `AssetAdminRequestRuangan_c@storeRequestRuangan` | `AssetRequestRuangan_m::storeAdmin`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/request-ruangan/{id}/setujui` | `AssetAdminRequestRuangan_c@setujuiRequestRuangan` | `AssetRequestRuangan_m::setujui`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/request-ruangan/{id}/tolak` | `AssetAdminRequestRuangan_c@tolakRequestRuangan` | `AssetRequestRuangan_m::tolak`<br>`Asset_m::isAdmin` | ya |
| PUT | `/asset/request-ruangan/{id}/jadwal` | `AssetAdminRequestRuangan_c@updateJadwalRequestRuangan` | `AssetRequestRuangan_m::updateJadwal`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/request-ruangan/{id}/pengganti` | `AssetAdminRequestRuangan_c@jadwalkanPenggantiRequestRuangan` | `AssetRequestRuangan_m::jadwalkanPengganti`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/request-ruangan/{id}/konfirmasi` | `AssetAdminRequestRuangan_c@konfirmasiRequestRuangan` | `AssetRequestRuangan_m::konfirmasi`<br>`Asset_m::isAdmin` | ya |
| GET | `/asset/request-ruangan/{id}` | `AssetAdminRequestRuangan_c@getDetailRequestRuangan` | `AssetRequestRuangan_m::getDetailAdmin`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/karyawan/pic-ruangan/request/options` | `AssetKaryawanRequestRuangan_c@getRequestRuanganOptions` | `AssetRequestRuangan_m::getOptionsPic` |  |
| GET | `/asset/karyawan/pic-ruangan/request` | `AssetKaryawanRequestRuangan_c@getRequestRuanganSaya` | `AssetRequestRuangan_m::getPagePic` |  |
| POST | `/asset/karyawan/pic-ruangan/request` | `AssetKaryawanRequestRuangan_c@ajukanRequestRuangan` | `AssetRequestRuangan_m::ajukanPic` | ya |
| GET | `/asset/karyawan/pic-ruangan/request/{id}` | `AssetKaryawanRequestRuangan_c@getDetailRequestRuangan` | `AssetRequestRuangan_m::getDetailPic` |  |
| POST | `/asset/karyawan/pic-ruangan/request/{id}/terima` | `AssetKaryawanRequestRuangan_c@terimaRequestRuangan` | `AssetRequestRuangan_m::terima` | ya |

### Tabel database

| Akses | Tabel |
|---|---|
| Ditulis (POST/PUT/DELETE) | `asset_data`, `asset_trx_request_ruangan`, `asset_trx_request_ruangan_item`, `asset_trx_request_ruangan_jadwal` |
| Hanya dibaca | `asset_role_admin`, `asset_kategori_m`, `asset_lokasi_m`, `asset_lokasi_pic_m`, `data_karyawan`, `master_cabang`, `master_departemen` |

### Test

| Sisi | File |
|---|---|
| API (`tests/Asset/`) | `AssetRequestRuanganTest.php` |
| MOBILE (`test/asset/`) | `asset_admin_ruangan_pending_test.dart`, `asset_admin_ruangan_test.dart`, `asset_request_ruangan_test.dart` |

<a id="s19"></a>
## 19. Kerusakan Asset Ruangan

Meniru kerusakan karyawan, diajukan PIC ruangan.

**Kode:** ALK-RGN05 · **Aktor:** PIC Ruangan, Admin · **Endpoint:** 13

**Dokumen detail:** [dokumentasi-asset-kerusakan-ruangan.html](https://claude.ai/artifact/Q9LCeu885HGWxhzHkSKQCn)

### Alur proses

```mermaid
flowchart TD
  A[PIC pilih ruangan, aset, item rusak] --> B[Menunggu Review]
  B --> C{Admin review}
  C -- semua ditolak --> D[Ditolak]
  C -- disetujui + jadwal --> E[Menunggu Serah Terima]
  E --> F[PIC: pelepasan]
  F --> G{Ada pengganti?}
  G -- tidak --> Z[Selesai]
  G -- ya --> H[PIC: checklist]
  H -- normal --> Z
  H -- rusak --> I[Admin: ganti-pengganti]
  I --> E
```

### Jalur file

| Urutan | Lapisan | File |
|---|---|---|
| 1 | Halaman / widget | `UI/Modul/Asset/AssetSaya/Kerusakan/HalamanAssetKerusakan.dart`<br>`UI/Modul/Asset/AssetSaya/Kerusakan/HalamanDetailAssetKerusakan.dart`<br>`UI/Modul/Asset/AssetSaya/Kerusakan/HalamanTambahAssetKerusakan.dart`<br>`UI/Modul/Asset/AssetAdmin/AssetAdminKaryawan/Kerusakan/HalamanAssetAdminDetailKerusakan.dart`<br>`UI/Modul/Asset/AssetAdmin/AssetAdminKaryawan/Kerusakan/HalamanAssetAdminKerusakan.dart` |
| 2 | BLoC | `Bloc/Asset/AssetKerusakanBloc.dart`<br>`Bloc/Asset/AssetKerusakanAdminBloc.dart` |
| 3 | Service | `Repository/Service/assetKerusakanApi.dart` |
| 4 | Model data mobile | `Repository/Model/Asset/mAssetKerusakan.dart` |
| 5 | Route API | `routes/modules/asset/RouteAsset.php` |
| 6 | Controller | `app/Http/Controllers/Asset/Admin/AssetAdminKerusakanRuangan_c.php`<br>`app/Http/Controllers/Asset/Karyawan/AssetKaryawanKerusakanRuangan_c.php` |
| 7 | Model API | `app/Models/Asset/AssetKerusakanRuangan_m.php` |

### Route halaman (router.dart)

| Nama route | Halaman |
|---|---|
| `halamanAssetPicRuanganKerusakan` | `HalamanAssetKerusakan`, `HalamanDetailAssetKerusakan` |
| `halamanAssetPicRuanganTambahKerusakan` | `HalamanTambahAssetKerusakan` |
| `halamanAssetPicRuanganDetailKerusakan` | `HalamanAssetKerusakan`, `HalamanDetailAssetKerusakan` |
| `halamanAssetAdminKerusakanRuangan` | `HalamanAssetAdminKerusakan` |
| `halamanAssetAdminDetailKerusakanRuangan` | `HalamanAssetAdminDetailKerusakan`, `HalamanAssetAdminKerusakan` |

### Endpoint → controller → model

| Method | Path | Controller@method | Model::method | Notif |
|---|---|---|---|---|
| GET | `/asset/kerusakan-ruangan` | `AssetAdminKerusakanRuangan_c@getKerusakanRuangan` | `AssetKerusakanRuangan_m::getPage`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/kerusakan-ruangan/{id}/options` | `AssetAdminKerusakanRuangan_c@getKerusakanPenggantiOptions` | `AssetKerusakanRuangan_m::getPenggantiOptions`<br>`Asset_m::isAdmin` |  |
| POST | `/asset/kerusakan-ruangan/{id}/review` | `AssetAdminKerusakanRuangan_c@reviewKerusakanRuangan` | `AssetKerusakanRuangan_m::review`<br>`Asset_m::isAdmin` | ya |
| PUT | `/asset/kerusakan-ruangan/{id}/jadwal` | `AssetAdminKerusakanRuangan_c@updateJadwalKerusakanRuangan` | `AssetKerusakanRuangan_m::updateJadwal`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/kerusakan-ruangan/{id}/selesai` | `AssetAdminKerusakanRuangan_c@selesaiKerusakanRuangan` | `AssetKerusakanRuangan_m::selesai`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/kerusakan-ruangan/{id}/ganti-pengganti` | `AssetAdminKerusakanRuangan_c@gantiPenggantiKerusakanRuangan` | `AssetKerusakanRuangan_m::gantiPengganti`<br>`Asset_m::isAdmin` | ya |
| GET | `/asset/kerusakan-ruangan/{id}` | `AssetAdminKerusakanRuangan_c@getDetailKerusakanRuangan` | `AssetKerusakanRuangan_m::getDetail`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/karyawan/pic-ruangan/kerusakan/options` | `AssetKaryawanKerusakanRuangan_c@getKerusakanRuanganOptions` | `AssetKerusakanRuangan_m::getOptions` |  |
| GET | `/asset/karyawan/pic-ruangan/kerusakan` | `AssetKaryawanKerusakanRuangan_c@getKerusakanRuanganSaya` | `AssetKerusakanRuangan_m::getPage` |  |
| POST | `/asset/karyawan/pic-ruangan/kerusakan` | `AssetKaryawanKerusakanRuangan_c@storeKerusakanRuangan` | `AssetKerusakanRuangan_m::store` | ya |
| POST | `/asset/karyawan/pic-ruangan/kerusakan/{id}/pelepasan` | `AssetKaryawanKerusakanRuangan_c@pelepasanKerusakanRuangan` | `AssetKerusakanRuangan_m::pelepasan` | ya |
| POST | `/asset/karyawan/pic-ruangan/kerusakan/{id}/checklist` | `AssetKaryawanKerusakanRuangan_c@checklistKerusakanRuangan` | `AssetKerusakanRuangan_m::submitChecklist` | ya |
| GET | `/asset/karyawan/pic-ruangan/kerusakan/{id}` | `AssetKaryawanKerusakanRuangan_c@getDetailKerusakanRuanganSaya` | `AssetKerusakanRuangan_m::getDetail` |  |

### Tabel database

| Akses | Tabel |
|---|---|
| Ditulis (POST/PUT/DELETE) | `asset_data`, `asset_trx_kerusakan_ruangan`, `asset_trx_kerusakan_ruangan_item` |
| Hanya dibaca | `asset_role_admin`, `asset_kategori_m`, `asset_lokasi_m`, `asset_lokasi_pic_m`, `asset_trx_pemeliharaan_ruangan`, `asset_trx_pemeliharaan_ruangan_item`, `asset_trx_penarikan_ruangan`, `asset_trx_penarikan_ruangan_item`, `asset_trx_relokasi_ruangan`, `asset_trx_relokasi_ruangan_item`, `asset_trx_request_ruangan`, `asset_trx_request_ruangan_item`, `asset_trx_retur_ruangan`, `asset_trx_retur_ruangan_item`, `asset_trx_upgrade_ruangan`, `asset_trx_upgrade_ruangan_item`, `data_karyawan`, `master_cabang`, `master_departemen` |

### Test

| Sisi | File |
|---|---|
| API (`tests/Asset/`) | `AssetKerusakanRuanganTest.php` |
| MOBILE (`test/asset/`) | `asset_kerusakan_ruangan_test.dart` |

<a id="s20"></a>
## 20. Upgrade Asset Ruangan

Upgrade komponen aset ruangan.

**Kode:** ALK-RGN07 · **Aktor:** PIC Ruangan, Admin · **Endpoint:** 13

**Dokumen detail:** [dokumentasi-asset-upgrade-ruangan.html](https://claude.ai/artifact/1hB6TXQDgD5UGcLRgAYni2)

### Alur proses

```mermaid
flowchart TD
  A[Jalur A: PIC ajukan] --> R{Admin review}
  R -- tolak --> T[Ditolak]
  R -- setujui + jadwal --> W[Menunggu pengambilan]
  B[Jalur B: admin buat] --> W
  W --> L[PIC: pelepasan, aset dalam_perbaikan]
  L --> S[Admin: hasil + jadwal kembali]
  S --> N[PIC: terima]
  N --> Z[selesai, atribut diperbarui bila berhasil]
```

### Jalur file

| Urutan | Lapisan | File |
|---|---|---|
| 1 | Halaman / widget | `UI/Modul/Asset/Upgrade/AssetUpgradeWidgets.dart`<br>`UI/Modul/Asset/Upgrade/HalamanAssetUpgrade.dart`<br>`UI/Modul/Asset/Upgrade/HalamanDetailAssetUpgrade.dart`<br>`UI/Modul/Asset/Upgrade/HalamanTambahAssetUpgrade.dart` |
| 2 | BLoC | `Bloc/Asset/AssetUpgradeBloc.dart` |
| 3 | Service | `Repository/Service/assetUpgradeApi.dart` |
| 4 | Model data mobile | `Repository/Model/Asset/mAssetKerusakan.dart`<br>`Repository/Model/Asset/mAssetUpgrade.dart` |
| 5 | Route API | `routes/modules/asset/RouteAsset.php` |
| 6 | Controller | `app/Http/Controllers/Asset/Admin/AssetAdminUpgradeRuangan_c.php`<br>`app/Http/Controllers/Asset/Karyawan/AssetKaryawanUpgradeRuangan_c.php` |
| 7 | Model API | `app/Models/Asset/AssetUpgradeRuangan_m.php` |

### Route halaman (router.dart)

| Nama route | Halaman |
|---|---|
| `halamanAssetPicRuanganUpgrade` | `HalamanAssetUpgrade`, `HalamanDetailAssetUpgrade` |
| `halamanAssetAdminUpgradeRuangan` | `HalamanAssetUpgrade` |
| `halamanAssetAdminTambahUpgradeRuangan` | `HalamanTambahAssetUpgrade` |
| `halamanAssetAdminDetailUpgradeRuangan` | `HalamanDetailAssetUpgrade` |

### Endpoint → controller → model

| Method | Path | Controller@method | Model::method | Notif |
|---|---|---|---|---|
| GET | `/asset/upgrade-ruangan/options` | `AssetAdminUpgradeRuangan_c@getUpgradeRuanganOptions` | `AssetUpgradeRuangan_m::getAdminOptions`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/upgrade-ruangan` | `AssetAdminUpgradeRuangan_c@getUpgradeRuangan` | `AssetUpgradeRuangan_m::getPage`<br>`Asset_m::isAdmin` |  |
| POST | `/asset/upgrade-ruangan` | `AssetAdminUpgradeRuangan_c@storeUpgradeRuangan` | `AssetUpgradeRuangan_m::storeAdmin`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/upgrade-ruangan/{id}/review` | `AssetAdminUpgradeRuangan_c@reviewUpgradeRuangan` | `AssetUpgradeRuangan_m::review`<br>`Asset_m::isAdmin` | ya |
| PUT | `/asset/upgrade-ruangan/{id}/jadwal` | `AssetAdminUpgradeRuangan_c@updateJadwalUpgradeRuangan` | `AssetUpgradeRuangan_m::updateJadwal`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/upgrade-ruangan/{id}/hasil` | `AssetAdminUpgradeRuangan_c@hasilUpgradeRuangan` | `AssetUpgradeRuangan_m::hasil`<br>`Asset_m::isAdmin` | ya |
| GET | `/asset/upgrade-ruangan/{id}` | `AssetAdminUpgradeRuangan_c@getDetailUpgradeRuangan` | `AssetUpgradeRuangan_m::getDetail`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/karyawan/pic-ruangan/upgrade/options` | `AssetKaryawanUpgradeRuangan_c@getUpgradeRuanganOptions` | `AssetUpgradeRuangan_m::getOptions` |  |
| GET | `/asset/karyawan/pic-ruangan/upgrade` | `AssetKaryawanUpgradeRuangan_c@getUpgradeRuanganSaya` | `AssetUpgradeRuangan_m::getPage` |  |
| POST | `/asset/karyawan/pic-ruangan/upgrade` | `AssetKaryawanUpgradeRuangan_c@storeUpgradeRuangan` | `AssetUpgradeRuangan_m::storePic` | ya |
| POST | `/asset/karyawan/pic-ruangan/upgrade/{id}/pelepasan` | `AssetKaryawanUpgradeRuangan_c@pelepasanUpgradeRuangan` | `AssetUpgradeRuangan_m::pelepasan` | ya |
| POST | `/asset/karyawan/pic-ruangan/upgrade/{id}/terima` | `AssetKaryawanUpgradeRuangan_c@terimaUpgradeRuangan` | `AssetUpgradeRuangan_m::terima` | ya |
| GET | `/asset/karyawan/pic-ruangan/upgrade/{id}` | `AssetKaryawanUpgradeRuangan_c@getDetailUpgradeRuanganSaya` | `AssetUpgradeRuangan_m::getDetail` |  |

### Tabel database

| Akses | Tabel |
|---|---|
| Ditulis (POST/PUT/DELETE) | `asset_data`, `asset_data_item`, `asset_trx_upgrade_ruangan`, `asset_trx_upgrade_ruangan_item` |
| Hanya dibaca | `asset_role_admin`, `asset_kategori_m`, `asset_lokasi_m`, `asset_lokasi_pic_m`, `asset_trx_kerusakan_ruangan`, `asset_trx_kerusakan_ruangan_item`, `asset_trx_pemeliharaan_ruangan`, `asset_trx_pemeliharaan_ruangan_item`, `asset_trx_penarikan_ruangan`, `asset_trx_penarikan_ruangan_item`, `asset_trx_relokasi_ruangan`, `asset_trx_relokasi_ruangan_item`, `asset_trx_request_ruangan`, `asset_trx_request_ruangan_item`, `asset_trx_retur_ruangan`, `asset_trx_retur_ruangan_item`, `data_karyawan`, `master_cabang`, `master_departemen` |

### Test

| Sisi | File |
|---|---|
| API (`tests/Asset/`) | `AssetUpgradeRuanganLocaleTest.php`, `AssetUpgradeRuanganTest.php` |
| MOBILE (`test/asset/`) | `asset_upgrade_ruangan_test.dart` |

<a id="s21"></a>
## 21. Pemeliharaan Terjadwal Ruangan

Servis berkala aset ruangan.

**Kode:** PML01 Ruangan · **Aktor:** Admin, PIC Ruangan, PIC Pendamping · **Endpoint:** 15

**Dokumen detail:** [dokumentasi-asset-pemeliharaan-ruangan.html](https://claude.ai/artifact/2F3WpQ1QkC3pVb5CH2MJ82)

### Alur proses

```mermaid
flowchart TD
  A[Admin pilih ruangan, aset, usulan jadwal] --> B[konfirmasi_jadwal]
  B -- PIC usul lain --> C[Admin ubah / setujui]
  C --> B
  B -- setuju --> D[penjadwalan]
  D --> E[Admin: PIC Pendamping, vendor, checklist]
  E --> F[pelaksanaan]
  F --> G[PIC Pendamping isi hasil]
  G --> H[menunggu_review]
  H --> I[Admin review per aset]
  I --> Z[selesai: aset tetap di ruangan atau ditarik rusak ke gudang]
```

### Jalur file

| Urutan | Lapisan | File |
|---|---|---|
| 1 | Halaman / widget | `UI/Modul/Asset/Pemeliharaan/Ruangan/AssetPemeliharaanRuanganWidgets.dart`<br>`UI/Modul/Asset/Pemeliharaan/Ruangan/HalamanAssetPemeliharaanRuangan.dart`<br>`UI/Modul/Asset/Pemeliharaan/Ruangan/HalamanBuatPemeliharaanRuangan.dart`<br>`UI/Modul/Asset/Pemeliharaan/Ruangan/HalamanDetailAssetPemeliharaanRuangan.dart`<br>`UI/Modul/Asset/Pemeliharaan/Ruangan/HalamanMonitoringPemeliharaanRuangan.dart` |
| 2 | BLoC | `Bloc/Asset/AssetPemeliharaanRuanganBloc.dart` |
| 3 | Service | `Repository/Service/assetPemeliharaanRuanganApi.dart` |
| 4 | Model data mobile | `Repository/Model/Asset/mAssetKerusakan.dart`<br>`Repository/Model/Asset/mAssetPemeliharaanRuangan.dart` |
| 5 | Route API | `routes/modules/asset/RouteAsset.php` |
| 6 | Controller | `app/Http/Controllers/Asset/Admin/AssetAdminPemeliharaanRuangan_c.php`<br>`app/Http/Controllers/Asset/Karyawan/AssetKaryawanPemeliharaanRuangan_c.php` |
| 7 | Model API | `app/Models/Asset/AssetPemeliharaanRuangan_m.php` |

### Route halaman (router.dart)

| Nama route | Halaman |
|---|---|
| `halamanAssetPemeliharaanRuangan` | `HalamanAssetPemeliharaanRuangan` |
| `halamanAssetPicRuanganPemeliharaan` | `HalamanAssetPemeliharaanRuangan`, `HalamanDetailAssetPemeliharaanRuangan` |
| `halamanAssetAdminDetailPemeliharaanRuangan` | `HalamanDetailAssetPemeliharaanRuangan` |
| `halamanAssetAdminMonitoringPemeliharaanRuangan` | `HalamanMonitoringPemeliharaanRuangan` |
| `halamanAssetAdminBuatPemeliharaanRuangan` | `HalamanBuatPemeliharaanRuangan` |

### Endpoint → controller → model

| Method | Path | Controller@method | Model::method | Notif |
|---|---|---|---|---|
| GET | `/asset/pemeliharaan-ruangan/monitoring` | `AssetAdminPemeliharaanRuangan_c@getMonitoringPemeliharaanRuangan` | `AssetPemeliharaanRuangan_m::getMonitoring`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/pemeliharaan-ruangan/options` | `AssetAdminPemeliharaanRuangan_c@getPemeliharaanRuanganOptions` | `AssetPemeliharaanRuangan_m::getAdminOptions`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/pemeliharaan-ruangan` | `AssetAdminPemeliharaanRuangan_c@getPemeliharaanRuangan` | `AssetPemeliharaanRuangan_m::getPage`<br>`Asset_m::isAdmin` |  |
| POST | `/asset/pemeliharaan-ruangan` | `AssetAdminPemeliharaanRuangan_c@storePemeliharaanRuangan` | `AssetPemeliharaanRuangan_m::store`<br>`Asset_m::isAdmin` | ya |
| PUT | `/asset/pemeliharaan-ruangan/{id}/jadwal` | `AssetAdminPemeliharaanRuangan_c@updateJadwalPemeliharaanRuangan` | `AssetPemeliharaanRuangan_m::updateJadwal`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/pemeliharaan-ruangan/{id}/jadwal/setujui` | `AssetAdminPemeliharaanRuangan_c@setujuiRevisiJadwalPemeliharaanRuangan` | `AssetPemeliharaanRuangan_m::setujuiRevisiJadwal`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/pemeliharaan-ruangan/{id}/penjadwalan` | `AssetAdminPemeliharaanRuangan_c@aturPenjadwalanPemeliharaanRuangan` | `AssetPemeliharaanRuangan_m::aturPenjadwalan`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/pemeliharaan-ruangan/{id}/review` | `AssetAdminPemeliharaanRuangan_c@reviewPemeliharaanRuangan` | `AssetPemeliharaanRuangan_m::review`<br>`Asset_m::isAdmin` | ya |
| GET | `/asset/pemeliharaan-ruangan/{id}` | `AssetAdminPemeliharaanRuangan_c@getDetailPemeliharaanRuangan` | `AssetPemeliharaanRuangan_m::getDetail`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/karyawan/pic-ruangan/pemeliharaan` | `AssetKaryawanPemeliharaanRuangan_c@getPemeliharaanRuanganPic` | `AssetPemeliharaanRuangan_m::getPage` |  |
| POST | `/asset/karyawan/pic-ruangan/pemeliharaan/{id}/jadwal` | `AssetKaryawanPemeliharaanRuangan_c@konfirmasiJadwalPemeliharaanRuanganPic` | `AssetPemeliharaanRuangan_m::konfirmasiJadwal` | ya |
| GET | `/asset/karyawan/pic-ruangan/pemeliharaan/{id}` | `AssetKaryawanPemeliharaanRuangan_c@getDetailPemeliharaanRuanganPic` | `AssetPemeliharaanRuangan_m::getDetail` |  |
| GET | `/asset/karyawan/pemeliharaan-ruangan` | `AssetKaryawanPemeliharaanRuangan_c@getPemeliharaanRuanganPendamping` | `AssetPemeliharaanRuangan_m::getPage` |  |
| POST | `/asset/karyawan/pemeliharaan-ruangan/{id}/hasil` | `AssetKaryawanPemeliharaanRuangan_c@hasilPemeliharaanRuanganPendamping` | `AssetPemeliharaanRuangan_m::hasil` | ya |
| GET | `/asset/karyawan/pemeliharaan-ruangan/{id}` | `AssetKaryawanPemeliharaanRuangan_c@getDetailPemeliharaanRuanganPendamping` | `AssetPemeliharaanRuangan_m::getDetail` |  |

### Tabel database

| Akses | Tabel |
|---|---|
| Ditulis (POST/PUT/DELETE) | `asset_data`, `asset_trx_pemeliharaan_ruangan`, `asset_trx_pemeliharaan_ruangan_item`, `asset_trx_pemeliharaan_ruangan_jadwal`, `asset_trx_request_ruangan`, `asset_trx_request_ruangan_item`, `asset_trx_request_ruangan_jadwal` |
| Hanya dibaca | `asset_role_admin`, `asset_kategori_m`, `asset_lokasi_m`, `asset_lokasi_pic_m`, `asset_pendamping_m`, `asset_trx_kerusakan_ruangan`, `asset_trx_kerusakan_ruangan_item`, `asset_trx_penarikan_ruangan`, `asset_trx_penarikan_ruangan_item`, `asset_trx_relokasi_ruangan`, `asset_trx_relokasi_ruangan_item`, `asset_trx_retur_ruangan`, `asset_trx_retur_ruangan_item`, `asset_trx_upgrade_ruangan`, `asset_trx_upgrade_ruangan_item`, `asset_vendor_m`, `data_karyawan`, `master_cabang`, `master_departemen` |

### Test

| Sisi | File |
|---|---|
| API (`tests/Asset/`) | `AssetPemeliharaanRuanganTest.php` |
| MOBILE (`test/asset/`) | `asset_pemeliharaan_ruangan_test.dart` |

<a id="s22"></a>
## 22. Retur Asset Ruangan

PIC mengembalikan aset ruangan ke gudang, bisa dengan pengganti.

**Kode:** ALK-RGN06 · **Aktor:** PIC Ruangan, Admin · **Endpoint:** 9

**Dokumen detail:** [dokumentasi-asset-retur-ruangan.html](https://claude.ai/artifact/Xn76iWZKQjWToT53cf6UbJ)

### Alur proses

```mermaid
flowchart TD
  A[PIC pilih ruangan, aset, alasan] --> B[pengajuan, notif admin]
  B --> C{Admin per aset}
  C -- semua ditolak --> D[ditolak]
  C -- disetujui, opsional pengganti --> E[disetujui / proses]
  E --> F[Admin terima + pilih gudang]
  F --> G[selesai, asset_trx_log]
```

### Jalur file

| Urutan | Lapisan | File |
|---|---|---|
| 1 | Halaman / widget | `UI/Modul/Asset/AssetSaya/Retur/AssetReturPicker.dart`<br>`UI/Modul/Asset/AssetSaya/Retur/HalamanAssetRetur.dart`<br>`UI/Modul/Asset/AssetSaya/Retur/HalamanDetailAssetRetur.dart`<br>`UI/Modul/Asset/AssetSaya/Retur/HalamanTambahAssetRetur.dart`<br>`UI/Modul/Asset/AssetAdmin/AssetAdminKaryawan/Retur/AssetReturAdminConfirmationSheet.dart`<br>`UI/Modul/Asset/AssetAdmin/AssetAdminKaryawan/Retur/HalamanAssetAdminDetailRetur.dart`<br>`UI/Modul/Asset/AssetAdmin/AssetAdminKaryawan/Retur/HalamanAssetAdminRetur.dart`<br>`UI/Modul/Asset/Shared/Widgets/AssetReturRuanganCard.dart` |
| 2 | BLoC | `Bloc/Asset/AssetReturBloc.dart`<br>`Bloc/Asset/AssetReturAdminBloc.dart` |
| 3 | Service | `Repository/Service/assetReturApi.dart`<br>`Repository/Service/assetReturAdminApi.dart` |
| 4 | Model data mobile | `Repository/Model/Asset/mAssetRetur.dart` |
| 5 | Route API | `routes/modules/asset/RouteAsset.php` |
| 6 | Controller | `app/Http/Controllers/Asset/Admin/AssetAdminReturRuangan_c.php`<br>`app/Http/Controllers/Asset/Karyawan/AssetKaryawanReturRuangan_c.php` |
| 7 | Model API | `app/Models/Asset/AssetReturRuangan_m.php` |

### Route halaman (router.dart)

| Nama route | Halaman |
|---|---|
| `halamanAssetPicRuanganRetur` | `HalamanAssetRetur`, `HalamanDetailAssetRetur` |
| `halamanAssetPicRuanganTambahRetur` | `HalamanTambahAssetRetur` |
| `halamanAssetPicRuanganDetailRetur` | `HalamanDetailAssetRetur` |
| `halamanAssetAdminReturRuangan` | `HalamanAssetAdminRetur` |
| `halamanAssetAdminDetailReturRuangan` | `HalamanAssetAdminDetailRetur` |

### Endpoint → controller → model

| Method | Path | Controller@method | Model::method | Notif |
|---|---|---|---|---|
| GET | `/asset/retur-ruangan/options` | `AssetAdminReturRuangan_c@getReturRuanganOptions` | `AssetReturRuangan_m::getAdminOptions`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/retur-ruangan` | `AssetAdminReturRuangan_c@getReturRuangan` | `AssetReturRuangan_m::getPageAdmin`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/retur-ruangan/{id}` | `AssetAdminReturRuangan_c@getDetailReturRuangan` | `AssetReturRuangan_m::getDetailAdmin`<br>`Asset_m::isAdmin` |  |
| POST | `/asset/retur-ruangan/{id}/konfirmasi` | `AssetAdminReturRuangan_c@konfirmasiReturRuangan` | `AssetReturRuangan_m::konfirmasiAdmin`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/retur-ruangan/{id}/terima` | `AssetAdminReturRuangan_c@terimaReturRuangan` | `AssetReturRuangan_m::terimaAdmin`<br>`Asset_m::isAdmin` | ya |
| GET | `/asset/karyawan/pic-ruangan/retur/options` | `AssetKaryawanReturRuangan_c@getReturRuanganOptions` | `AssetReturRuangan_m::getOptionsPic` |  |
| GET | `/asset/karyawan/pic-ruangan/retur` | `AssetKaryawanReturRuangan_c@getReturRuanganSaya` | `AssetReturRuangan_m::getPagePic` |  |
| POST | `/asset/karyawan/pic-ruangan/retur` | `AssetKaryawanReturRuangan_c@storeReturRuangan` | `AssetReturRuangan_m::store` | ya |
| GET | `/asset/karyawan/pic-ruangan/retur/{id}` | `AssetKaryawanReturRuangan_c@getDetailReturRuanganSaya` | `AssetReturRuangan_m::getDetail` |  |

### Tabel database

| Akses | Tabel |
|---|---|
| Ditulis (POST/PUT/DELETE) | `asset_data`, `asset_trx_log`, `asset_trx_retur_ruangan`, `asset_trx_retur_ruangan_item` |
| Hanya dibaca | `asset_role_admin`, `asset_kategori_m`, `asset_lokasi_m`, `asset_lokasi_pic_m`, `asset_trx_kerusakan_ruangan`, `asset_trx_kerusakan_ruangan_item`, `asset_trx_pemeliharaan_ruangan`, `asset_trx_pemeliharaan_ruangan_item`, `asset_trx_penarikan_ruangan`, `asset_trx_penarikan_ruangan_item`, `asset_trx_relokasi_ruangan`, `asset_trx_relokasi_ruangan_item`, `asset_trx_request_ruangan`, `asset_trx_request_ruangan_item`, `asset_trx_rusak_karyawan`, `asset_trx_rusak_karyawan_item`, `asset_trx_upgrade_karyawan`, `asset_trx_upgrade_karyawan_item`, `asset_trx_upgrade_ruangan`, `asset_trx_upgrade_ruangan_item`, `data_karyawan`, `master_cabang`, `master_departemen` |

### Test

| Sisi | File |
|---|---|
| API (`tests/Asset/`) | `AssetReturRuanganTest.php` |
| MOBILE (`test/asset/`) | `asset_retur_ruangan_test.dart` |

<a id="s23"></a>
## 23. Penarikan Asset Ruangan

Admin menarik aset dari ruangan ke gudang.

**Kode:** ALK-RGN02 · **Aktor:** Admin, PIC Ruangan · **Endpoint:** 13

**Dokumen detail:** [dokumentasi-asset-penarikan-ruangan.html](https://claude.ai/artifact/XNEDcczr2oJ3o9FyvR5BaV)

### Alur proses

```mermaid
flowchart TD
  A[Admin pilih ruangan, aset, jadwal] --> B{Simpan}
  B -- draft --> C[draft: ubah atau hapus]
  C --> D[pengajuan, notif PIC]
  B -- kirim --> D
  D --> E[PIC konfirmasi: normal, rusak, hilang]
  E --> F[dikonfirmasi]
  D -- batal --> X[dibatalkan]
  F -- batal --> X
  F --> G[Admin cek ulang tiap aset + gudang, terima]
  G --> H[selesai, asset_trx_log]
```

### Jalur file

| Urutan | Lapisan | File |
|---|---|---|
| 1 | Halaman / widget | `UI/Modul/Asset/Penarikan/Ruangan/AssetPenarikanRuanganWidgets.dart`<br>`UI/Modul/Asset/Penarikan/Ruangan/HalamanAssetPenarikanRuangan.dart`<br>`UI/Modul/Asset/Penarikan/Ruangan/HalamanAssetPenarikanRuanganDetail.dart`<br>`UI/Modul/Asset/Penarikan/Ruangan/HalamanAssetPenarikanRuanganForm.dart` |
| 2 | BLoC | `Bloc/Asset/AssetPenarikanRuanganBloc.dart` |
| 3 | Service | `Repository/Service/assetPenarikanRuanganApi.dart` |
| 4 | Model data mobile | `Repository/Model/Asset/mAssetPenarikan.dart`<br>`Repository/Model/Asset/mAssetPenarikanRuangan.dart` |
| 5 | Route API | `routes/modules/asset/RouteAsset.php` |
| 6 | Controller | `app/Http/Controllers/Asset/Admin/AssetAdminPenarikanRuangan_c.php`<br>`app/Http/Controllers/Asset/Karyawan/AssetKaryawanPenarikanRuangan_c.php` |
| 7 | Model API | `app/Models/Asset/AssetPenarikanRuangan_m.php` |

### Route halaman (router.dart)

| Nama route | Halaman |
|---|---|
| `halamanAssetAdminAddPenarikanRuangan` | `HalamanAssetPenarikanRuanganForm` |
| `halamanAssetAdminDetailPenarikanRuangan` | `HalamanAssetPenarikanRuanganDetail` |
| `halamanAssetPicRuanganPenarikan` | `HalamanAssetPenarikanRuangan`, `HalamanAssetPenarikanRuanganDetail` |
| `halamanAssetPicRuanganDetailPenarikan` | `HalamanAssetPenarikanRuanganDetail` |

### Endpoint → controller → model

| Method | Path | Controller@method | Model::method | Notif |
|---|---|---|---|---|
| GET | `/asset/penarikan-ruangan/options` | `AssetAdminPenarikanRuangan_c@penarikanRuanganOptions` | `AssetPenarikanRuangan_m::getOptions`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/penarikan-ruangan/aset-ruangan` | `AssetAdminPenarikanRuangan_c@penarikanAsetRuangan` | `AssetPenarikanRuangan_m::getRoomAssets`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/penarikan-ruangan` | `AssetAdminPenarikanRuangan_c@getPenarikanRuangan` | `AssetPenarikanRuangan_m::getPage`<br>`Asset_m::isAdmin` |  |
| POST | `/asset/penarikan-ruangan` | `AssetAdminPenarikanRuangan_c@storePenarikanRuangan` | `AssetPenarikanRuangan_m::store`<br>`Asset_m::isAdmin` | ya |
| GET | `/asset/penarikan-ruangan/{id}` | `AssetAdminPenarikanRuangan_c@getDetailPenarikanRuangan` | `AssetPenarikanRuangan_m::getDetail`<br>`Asset_m::isAdmin` |  |
| PUT | `/asset/penarikan-ruangan/{id}` | `AssetAdminPenarikanRuangan_c@updatePenarikanRuanganDraft` | `AssetPenarikanRuangan_m::updateDraft`<br>`Asset_m::isAdmin` | ya |
| DELETE | `/asset/penarikan-ruangan/{id}` | `AssetAdminPenarikanRuangan_c@deletePenarikanRuanganDraft` | `AssetPenarikanRuangan_m::deleteDraft`<br>`Asset_m::isAdmin` |  |
| PUT | `/asset/penarikan-ruangan/{id}/jadwal` | `AssetAdminPenarikanRuangan_c@updateJadwalPenarikanRuangan` | `AssetPenarikanRuangan_m::schedule`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/penarikan-ruangan/{id}/batal` | `AssetAdminPenarikanRuangan_c@batalPenarikanRuangan` | `AssetPenarikanRuangan_m::cancel`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/penarikan-ruangan/{id}/terima` | `AssetAdminPenarikanRuangan_c@terimaPenarikanRuangan` | `AssetPenarikanRuangan_m::receive`<br>`Asset_m::isAdmin` | ya |
| GET | `/asset/karyawan/pic-ruangan/penarikan` | `AssetKaryawanPenarikanRuangan_c@getPenarikanRuanganPic` | `AssetPenarikanRuangan_m::getPage`<br>`Asset_m::findActiveKaryawan` |  |
| GET | `/asset/karyawan/pic-ruangan/penarikan/{id}` | `AssetKaryawanPenarikanRuangan_c@getDetailPenarikanRuanganPic` | `AssetPenarikanRuangan_m::getDetail`<br>`Asset_m::findActiveKaryawan` |  |
| POST | `/asset/karyawan/pic-ruangan/penarikan/{id}/konfirmasi` | `AssetKaryawanPenarikanRuangan_c@konfirmasiPenarikanRuanganPic` | `AssetPenarikanRuangan_m::confirm`<br>`Asset_m::findActiveKaryawan` | ya |

### Tabel database

| Akses | Tabel |
|---|---|
| Ditulis (POST/PUT/DELETE) | `asset_data`, `asset_trx_log`, `asset_trx_penarikan_ruangan`, `asset_trx_penarikan_ruangan_item` |
| Hanya dibaca | `asset_role_admin`, `asset_kategori_m`, `asset_lokasi_m`, `asset_lokasi_pic_m`, `asset_trx_kerusakan_ruangan`, `asset_trx_kerusakan_ruangan_item`, `asset_trx_pemeliharaan_ruangan`, `asset_trx_pemeliharaan_ruangan_item`, `asset_trx_relokasi_ruangan`, `asset_trx_relokasi_ruangan_item`, `asset_trx_request_ruangan`, `asset_trx_request_ruangan_item`, `asset_trx_retur_ruangan`, `asset_trx_retur_ruangan_item`, `asset_trx_upgrade_ruangan`, `asset_trx_upgrade_ruangan_item`, `data_karyawan`, `master_cabang`, `master_departemen` |

### Test

| Sisi | File |
|---|---|
| API (`tests/Asset/`) | `AssetPenarikanRuanganTest.php` |
| MOBILE (`test/asset/`) | `asset_penarikan_ruangan_api_test.dart`, `asset_penarikan_ruangan_bloc_test.dart`, `asset_penarikan_ruangan_model_test.dart`, `asset_penarikan_ruangan_widget_test.dart`, `asset_pic_penarikan_pending_test.dart` |

<a id="s24"></a>
## 24. Relokasi Asset Ruangan

Memindahkan aset utuh antar ruangan lewat dua serah terima.

**Kode:** ALK-RGN03 · **Aktor:** Admin, PIC Asal, PIC Tujuan · **Endpoint:** 11

**Dokumen detail:** [dokumentasi-asset-relokasi-ruangan.html](https://claude.ai/artifact/1Cj7HpCWCWg14kZsobgCJj)

### Alur proses

```mermaid
flowchart TD
  A[Admin: ruangan asal, tujuan, aset, jadwal] --> B[menunggu_pengambilan]
  B --> C[PIC Asal: pelepasan + checklist, aset dalam_relokasi]
  C --> D[Admin: konfirmasi-ambil + jadwal tujuan]
  D --> E{Masih ada aset?}
  E -- tidak --> Z[selesai]
  E -- ya --> F[menunggu_terima_tujuan]
  F --> G[PIC Tujuan: terima + checklist]
  G --> H[menunggu_rekonsiliasi]
  H --> I[Admin: approve]
  I --> Z
```

### Jalur file

| Urutan | Lapisan | File |
|---|---|---|
| 1 | Halaman / widget | `UI/Modul/Asset/Relokasi/AssetRelokasiWidgets.dart`<br>`UI/Modul/Asset/Relokasi/HalamanAssetRelokasi.dart`<br>`UI/Modul/Asset/Relokasi/HalamanAssetRelokasiDetail.dart`<br>`UI/Modul/Asset/Relokasi/HalamanAssetRelokasiForm.dart` |
| 2 | BLoC | `Bloc/Asset/AssetRelokasiRuanganBloc.dart` |
| 3 | Service | `Repository/Service/assetRelokasiRuanganApi.dart` |
| 4 | Model data mobile | `Repository/Model/Asset/mAssetPenarikan.dart`<br>`Repository/Model/Asset/mAssetRelokasiRuangan.dart` |
| 5 | Route API | `routes/modules/asset/RouteAsset.php` |
| 6 | Controller | `app/Http/Controllers/Asset/Admin/AssetAdminRelokasiRuangan_c.php`<br>`app/Http/Controllers/Asset/Karyawan/AssetKaryawanRelokasiRuangan_c.php` |
| 7 | Model API | `app/Models/Asset/AssetRelokasiRuangan_m.php` |

### Route halaman (router.dart)

| Nama route | Halaman |
|---|---|
| `halamanAssetAdminRelokasiRuangan` | `HalamanAssetRelokasi` |
| `halamanAssetAdminAddRelokasiRuangan` | `HalamanAssetRelokasiForm` |
| `halamanAssetAdminDetailRelokasiRuangan` | `HalamanAssetRelokasiDetail` |
| `halamanAssetPicRuanganRelokasi` | `HalamanAssetRelokasi`, `HalamanAssetRelokasiDetail` |
| `halamanAssetPicRuanganDetailRelokasi` | `HalamanAssetRelokasiDetail` |

### Endpoint → controller → model

| Method | Path | Controller@method | Model::method | Notif |
|---|---|---|---|---|
| GET | `/asset/relokasi-ruangan/options` | `AssetAdminRelokasiRuangan_c@relokasiRuanganOptions` | `AssetRelokasiRuangan_m::getOptions`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/relokasi-ruangan/aset-ruangan` | `AssetAdminRelokasiRuangan_c@relokasiAsetRuangan` | `AssetRelokasiRuangan_m::getRoomAssets`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/relokasi-ruangan` | `AssetAdminRelokasiRuangan_c@getRelokasiRuangan` | `AssetRelokasiRuangan_m::getPage`<br>`Asset_m::isAdmin` |  |
| POST | `/asset/relokasi-ruangan` | `AssetAdminRelokasiRuangan_c@storeRelokasiRuangan` | `AssetRelokasiRuangan_m::store`<br>`Asset_m::isAdmin` | ya |
| GET | `/asset/relokasi-ruangan/{id}` | `AssetAdminRelokasiRuangan_c@getDetailRelokasiRuangan` | `AssetRelokasiRuangan_m::getDetail`<br>`Asset_m::isAdmin` |  |
| POST | `/asset/relokasi-ruangan/{id}/konfirmasi-ambil` | `AssetAdminRelokasiRuangan_c@konfirmasiAmbilRelokasiRuangan` | `AssetRelokasiRuangan_m::konfirmasiAmbil`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/relokasi-ruangan/{id}/approve` | `AssetAdminRelokasiRuangan_c@approveRelokasiRuangan` | `AssetRelokasiRuangan_m::approve`<br>`Asset_m::isAdmin` | ya |
| GET | `/asset/karyawan/pic-ruangan/relokasi` | `AssetKaryawanRelokasiRuangan_c@getRelokasiRuanganPic` | `AssetRelokasiRuangan_m::getPage`<br>`Asset_m::findActiveKaryawan` |  |
| GET | `/asset/karyawan/pic-ruangan/relokasi/{id}` | `AssetKaryawanRelokasiRuangan_c@getDetailRelokasiRuanganPic` | `AssetRelokasiRuangan_m::getDetail`<br>`Asset_m::findActiveKaryawan` |  |
| POST | `/asset/karyawan/pic-ruangan/relokasi/{id}/pelepasan` | `AssetKaryawanRelokasiRuangan_c@pelepasanRelokasiRuanganPic` | `AssetRelokasiRuangan_m::pelepasan` | ya |
| POST | `/asset/karyawan/pic-ruangan/relokasi/{id}/terima` | `AssetKaryawanRelokasiRuangan_c@terimaRelokasiRuanganPic` | `AssetRelokasiRuangan_m::terima` | ya |

### Tabel database

| Akses | Tabel |
|---|---|
| Ditulis (POST/PUT/DELETE) | `asset_data`, `asset_trx_relokasi_ruangan`, `asset_trx_relokasi_ruangan_item` |
| Hanya dibaca | `asset_role_admin`, `asset_kategori_m`, `asset_lokasi_m`, `asset_lokasi_pic_m`, `asset_trx_kerusakan_ruangan`, `asset_trx_kerusakan_ruangan_item`, `asset_trx_pemeliharaan_ruangan`, `asset_trx_pemeliharaan_ruangan_item`, `asset_trx_penarikan_ruangan`, `asset_trx_penarikan_ruangan_item`, `asset_trx_request_ruangan`, `asset_trx_request_ruangan_item`, `asset_trx_retur_ruangan`, `asset_trx_retur_ruangan_item`, `asset_trx_upgrade_ruangan`, `asset_trx_upgrade_ruangan_item`, `data_karyawan`, `master_cabang`, `master_departemen` |

### Test

| Sisi | File |
|---|---|
| API (`tests/Asset/`) | `AssetRelokasiRuanganTest.php` |
| MOBILE (`test/asset/`) | `asset_relokasi_ruangan_test.dart` |

<a id="s25"></a>
## 25. Pemeliharaan Terjadwal Gudang

Servis berkala aset gudang.

**Kode:** PML01 Gudang · **Aktor:** Admin, PIC Pendamping · **Endpoint:** 13

**Dokumen detail:** [dokumentasi-asset-pemeliharaan-gudang.html](https://claude.ai/artifact/8sUsWedPNGp2WmsMtz2o6p)

### Alur proses

```mermaid
flowchart TD
  A[Admin buat PM, banyak aset] --> B[penjadwalan, aset dalam_perbaikan]
  B -- ubah / ganti PIC --> B
  B -- batal --> X[dibatalkan, aset tersedia]
  B --> C[Isi hasil: admin atau PIC]
  C --> D[menunggu_review]
  D --> E[Admin review]
  E --> Z[selesai: aset tersedia atau rusak]
```

### Jalur file

| Urutan | Lapisan | File |
|---|---|---|
| 1 | Halaman / widget | `UI/Modul/Asset/Pemeliharaan/Gudang/AssetPemeliharaanGudangWidgets.dart`<br>`UI/Modul/Asset/Pemeliharaan/Gudang/HalamanBuatPemeliharaanGudang.dart`<br>`UI/Modul/Asset/Pemeliharaan/Gudang/HalamanDetailAssetPemeliharaanGudang.dart`<br>`UI/Modul/Asset/Pemeliharaan/Gudang/HalamanFormPemeliharaanGudang.dart`<br>`UI/Modul/Asset/Pemeliharaan/HalamanAssetAdminPemeliharaanGabungan.dart` |
| 2 | BLoC | `Bloc/Asset/AssetPemeliharaanGudangBloc.dart` |
| 3 | Service | `Repository/Service/assetPemeliharaanGudangApi.dart` |
| 4 | Model data mobile | `Repository/Model/Asset/mAssetPemeliharaanGudang.dart` |
| 5 | Route API | `routes/modules/asset/RouteAsset.php` |
| 6 | Controller | `app/Http/Controllers/Asset/Admin/AssetAdminPemeliharaanGudang_c.php`<br>`app/Http/Controllers/Asset/Karyawan/AssetKaryawanPemeliharaanGudang_c.php` |
| 7 | Model API | `app/Models/Asset/AssetPemeliharaanGudang_m.php` |

### Route halaman (router.dart)

| Nama route | Halaman |
|---|---|
| `halamanAssetAdminPemeliharaan` | `HalamanAssetAdminPemeliharaanGabungan` |
| `halamanAssetAdminDetailPemeliharaanGudang` | `HalamanDetailAssetPemeliharaanGudang` |
| `halamanAssetAdminBuatPemeliharaanGudang` | `HalamanBuatPemeliharaanGudang` |
| `halamanAssetAdminFormPemeliharaanGudang` | `HalamanFormPemeliharaanGudang` |

### Endpoint → controller → model

| Method | Path | Controller@method | Model::method | Notif |
|---|---|---|---|---|
| GET | `/asset/pemeliharaan-gudang/monitoring` | `AssetAdminPemeliharaanGudang_c@getMonitoringPemeliharaanGudang` | `AssetPemeliharaanGudang_m::getMonitoring`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/pemeliharaan-gudang/options` | `AssetAdminPemeliharaanGudang_c@getPemeliharaanGudangOptions` | `AssetPemeliharaanGudang_m::getAdminOptions`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/pemeliharaan-gudang` | `AssetAdminPemeliharaanGudang_c@getPemeliharaanGudang` | `AssetPemeliharaanGudang_m::getPage`<br>`Asset_m::isAdmin` |  |
| POST | `/asset/pemeliharaan-gudang` | `AssetAdminPemeliharaanGudang_c@storePemeliharaanGudang` | `AssetPemeliharaanGudang_m::store`<br>`Asset_m::isAdmin` | ya |
| PUT | `/asset/pemeliharaan-gudang/{id}` | `AssetAdminPemeliharaanGudang_c@updatePemeliharaanGudang` | `AssetPemeliharaanGudang_m::ubah`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/pemeliharaan-gudang/{id}/pic` | `AssetAdminPemeliharaanGudang_c@gantiPicPemeliharaanGudang` | `AssetPemeliharaanGudang_m::gantiPic`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/pemeliharaan-gudang/{id}/batal` | `AssetAdminPemeliharaanGudang_c@batalPemeliharaanGudang` | `AssetPemeliharaanGudang_m::batal`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/pemeliharaan-gudang/{id}/hasil` | `AssetAdminPemeliharaanGudang_c@hasilPemeliharaanGudang` | `AssetPemeliharaanGudang_m::hasil`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/pemeliharaan-gudang/{id}/review` | `AssetAdminPemeliharaanGudang_c@reviewPemeliharaanGudang` | `AssetPemeliharaanGudang_m::review`<br>`Asset_m::isAdmin` | ya |
| GET | `/asset/pemeliharaan-gudang/{id}` | `AssetAdminPemeliharaanGudang_c@getDetailPemeliharaanGudang` | `AssetPemeliharaanGudang_m::getDetail`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/karyawan/pemeliharaan-gudang` | `AssetKaryawanPemeliharaanGudang_c@getPemeliharaanGudangSaya` | `AssetPemeliharaanGudang_m::getPage` |  |
| POST | `/asset/karyawan/pemeliharaan-gudang/{id}/hasil` | `AssetKaryawanPemeliharaanGudang_c@hasilPemeliharaanGudangSaya` | `AssetPemeliharaanGudang_m::hasil` | ya |
| GET | `/asset/karyawan/pemeliharaan-gudang/{id}` | `AssetKaryawanPemeliharaanGudang_c@getDetailPemeliharaanGudangSaya` | `AssetPemeliharaanGudang_m::getDetail` |  |

### Tabel database

| Akses | Tabel |
|---|---|
| Ditulis (POST/PUT/DELETE) | `asset_data`, `asset_trx_pemeliharaan_gudang`, `asset_trx_pemeliharaan_gudang_item` |
| Hanya dibaca | `asset_role_admin`, `asset_kategori_m`, `asset_pendamping_m`, `asset_vendor_m`, `data_karyawan` |

### Test

| Sisi | File |
|---|---|
| API (`tests/Asset/`) | `AssetPemeliharaanGudangTest.php` |
| MOBILE (`test/asset/`) | `asset_pemeliharaan_gabungan_test.dart`, `asset_pemeliharaan_gudang_dashboard_test.dart`, `asset_pemeliharaan_gudang_test.dart` |

<a id="s26"></a>
## 26. Servis Berkala (daftar gabungan)

Daftar read-only gabungan pemeliharaan karyawan, gudang, dan ruangan: tab perlu_tindakan, berjalan, perlu_cek_ulang.

**Kode:** SERVIS · **Aktor:** Admin · **Endpoint:** 1

### Alur proses

```mermaid
flowchart TD
  A[HalamanAssetAdminPemeliharaanGabungan] --> B[GET asset/servis-berkala]
  B --> C[AssetServisBerkala_m]
  C --> D[PM Karyawan]
  C --> E[PM Gudang]
  C --> F[PM Ruangan]
  D --> G[Buka detail di modul asal]
  E --> G
  F --> G
```

### Jalur file

| Urutan | Lapisan | File |
|---|---|---|
| 1 | Halaman / widget | `UI/Modul/Asset/Pemeliharaan/ServisBerkala/AssetServisBerkalaWidgets.dart`<br>`UI/Modul/Asset/Pemeliharaan/HalamanAssetAdminPemeliharaanGabungan.dart` |
| 2 | BLoC | `Bloc/Asset/AssetServisBerkalaBloc.dart` |
| 3 | Service | `Repository/Service/assetServisBerkalaApi.dart` |
| 4 | Model data mobile | `Repository/Model/Asset/mAssetServisBerkala.dart` |
| 5 | Route API | `routes/modules/asset/RouteAsset.php` |
| 6 | Controller | `app/Http/Controllers/Asset/Admin/AssetAdminServisBerkala_c.php` |
| 7 | Model API | `app/Models/Asset/AssetServisBerkala_m.php` |

### Route halaman (router.dart)

| Nama route | Halaman |
|---|---|
| `halamanAssetAdminPemeliharaan` | `HalamanAssetAdminPemeliharaanGabungan` |

### Endpoint → controller → model

| Method | Path | Controller@method | Model::method | Notif |
|---|---|---|---|---|
| GET | `/asset/servis-berkala` | `AssetAdminServisBerkala_c@getServisBerkala` | `AssetServisBerkala_m::getPage`<br>`Asset_m::isAdmin` |  |

### Tabel database

| Akses | Tabel |
|---|---|
| Ditulis (POST/PUT/DELETE) | tidak ada |
| Hanya dibaca | `asset_role_admin`, `asset_data`, `asset_kategori_m`, `asset_lokasi_m`, `asset_lokasi_pic_m`, `asset_trx_kerusakan_ruangan`, `asset_trx_kerusakan_ruangan_item`, `asset_trx_pemeliharaan_gudang`, `asset_trx_pemeliharaan_gudang_item`, `asset_trx_pemeliharaan_karyawan`, `asset_trx_pemeliharaan_karyawan_item`, `asset_trx_pemeliharaan_ruangan`, `asset_trx_pemeliharaan_ruangan_item`, `asset_trx_penarikan_ruangan`, `asset_trx_penarikan_ruangan_item`, `asset_trx_relokasi_ruangan`, `asset_trx_relokasi_ruangan_item`, `asset_trx_request_ruangan`, `asset_trx_request_ruangan_item`, `asset_trx_retur_ruangan`, `asset_trx_retur_ruangan_item`, `asset_trx_upgrade_ruangan`, `asset_trx_upgrade_ruangan_item`, `data_karyawan` |

### Test

| Sisi | File |
|---|---|
| API (`tests/Asset/`) | `AssetServisBerkalaTest.php` |
| MOBILE (`test/asset/`) | `asset_pemeliharaan_gabungan_test.dart` |

<a id="s27"></a>
## 27. Aset Rusak Gudang (menunggu keputusan)

Daftar read-only aset gudang rusak yang belum diputuskan; titik masuk ke perbaikan, garansi, atau disposal.

**Kode:** RUSAK · **Aktor:** Admin · **Endpoint:** 2

### Alur proses

```mermaid
flowchart TD
  A[Aset gudang berstatus rusak] --> B[GET asset/aset-rusak]
  B --> C[HalamanDetailAssetAsetRusak]
  C --> D{Keputusan admin}
  D --> E[Perbaikan PML02]
  D --> F[Klaim Garansi PML03]
  D --> G[Disposal PML04]
```

### Jalur file

| Urutan | Lapisan | File |
|---|---|---|
| 1 | Halaman / widget | `UI/Modul/Asset/Pemeliharaan/AsetRusak/AssetAsetRusakWidgets.dart`<br>`UI/Modul/Asset/Pemeliharaan/AsetRusak/HalamanDetailAssetAsetRusak.dart` |
| 2 | BLoC | `Bloc/Asset/AssetAsetRusakBloc.dart`<br>`Bloc/Asset/AssetAsetRusakDetailBloc.dart` |
| 3 | Service | `Repository/Service/assetAsetRusakApi.dart` |
| 4 | Model data mobile | `Repository/Model/Asset/mAssetAsetRusak.dart` |
| 5 | Route API | `routes/modules/asset/RouteAsset.php` |
| 6 | Controller | `app/Http/Controllers/Asset/Admin/AssetAdminRusakGudang_c.php` |
| 7 | Model API | `app/Models/Asset/AssetRusakGudang_m.php` |

### Route halaman (router.dart)

| Nama route | Halaman |
|---|---|
| `halamanAssetAdminDetailAsetRusak` | `HalamanDetailAssetAsetRusak` |

### Endpoint → controller → model

| Method | Path | Controller@method | Model::method | Notif |
|---|---|---|---|---|
| GET | `/asset/aset-rusak` | `AssetAdminRusakGudang_c@getAsetRusak` | `AssetRusakGudang_m::getPage`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/aset-rusak/{id}` | `AssetAdminRusakGudang_c@getDetailAsetRusak` | `AssetRusakGudang_m::getDetail`<br>`Asset_m::isAdmin` |  |

### Tabel database

| Akses | Tabel |
|---|---|
| Ditulis (POST/PUT/DELETE) | tidak ada |
| Hanya dibaca | `asset_role_admin`, `asset_data`, `asset_kategori_m`, `asset_lokasi_m`, `asset_trx_log`, `asset_vendor_m`, `data_karyawan` |

### Test

| Sisi | File |
|---|---|
| API (`tests/Asset/`) | `AssetRusakGudangTest.php` |
| MOBILE (`test/asset/`) | `asset_aset_rusak_detail_test.dart` |

### Catatan

- Bug yang tercatat dan belum diperbaiki menurut catatan sesi sebelumnya: reset umur rusak setelah klaim atau perbaikan.

<a id="s28"></a>
## 28. Perbaikan Aset Rusak Gudang

Mengirim aset rusak gudang ke tempat service.

**Kode:** PML02 · **Aktor:** Admin, PIC · **Endpoint:** 19

**Dokumen detail:** [dokumentasi-asset-perbaikan.html](https://claude.ai/artifact/6QBg6YAHq1NUM6fBAiXSB4)

### Alur proses

```mermaid
flowchart TD
  A[Admin buat perbaikan + PIC] --> B[menunggu_serah_terima]
  B --> C[Terima + checklist]
  C --> D[dalam_service, aset dalam_perbaikan]
  D --> E[Kirim, progres, hasil, jadwal kembali]
  E --> F[menunggu_pengembalian]
  F --> G[Terima kembali]
  G --> H[menunggu_review]
  H --> I[Review]
  I --> Z[selesai: tersedia atau rusak]
```

### Jalur file

| Urutan | Lapisan | File |
|---|---|---|
| 1 | Halaman / widget | `UI/Modul/Asset/Pemeliharaan/Perbaikan/AssetPerbaikanActionSheets.dart`<br>`UI/Modul/Asset/Pemeliharaan/Perbaikan/AssetPerbaikanProsesWidgets.dart`<br>`UI/Modul/Asset/Pemeliharaan/Perbaikan/AssetPerbaikanWidgets.dart`<br>`UI/Modul/Asset/Pemeliharaan/Perbaikan/HalamanAssetPerbaikan.dart`<br>`UI/Modul/Asset/Pemeliharaan/Perbaikan/HalamanBuatPerbaikan.dart`<br>`UI/Modul/Asset/Pemeliharaan/Perbaikan/HalamanDetailAssetPerbaikan.dart`<br>`UI/Modul/Asset/Pemeliharaan/Perbaikan/HalamanFormBuatPerbaikan.dart`<br>`UI/Modul/Asset/Pemeliharaan/HalamanAssetAdminPemeliharaanGabungan.dart` |
| 2 | BLoC | `Bloc/Asset/AssetPerbaikanBloc.dart` |
| 3 | Service | `Repository/Service/assetPerbaikanApi.dart` |
| 4 | Model data mobile | `Repository/Model/Asset/mAssetPerbaikan.dart` |
| 5 | Route API | `routes/modules/asset/RouteAsset.php` |
| 6 | Controller | `app/Http/Controllers/Asset/Admin/AssetAdminPerbaikan_c.php`<br>`app/Http/Controllers/Asset/Karyawan/AssetKaryawanPerbaikan_c.php` |
| 7 | Model API | `app/Models/Asset/AssetPerbaikan_m.php` |

### Route halaman (router.dart)

| Nama route | Halaman |
|---|---|
| `halamanAssetAdminPerbaikan` | `HalamanAssetAdminPemeliharaanGabungan` |
| `halamanAssetAdminDetailPerbaikan` | `HalamanDetailAssetPerbaikan` |
| `halamanAssetAdminBuatPerbaikan` | `HalamanBuatPerbaikan` |

### Endpoint → controller → model

| Method | Path | Controller@method | Model::method | Notif |
|---|---|---|---|---|
| GET | `/asset/perbaikan/options` | `AssetAdminPerbaikan_c@getPerbaikanOptions` | `AssetPerbaikan_m::getAdminOptions`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/perbaikan` | `AssetAdminPerbaikan_c@getPerbaikan` | `AssetPerbaikan_m::getPage`<br>`Asset_m::isAdmin` |  |
| POST | `/asset/perbaikan` | `AssetAdminPerbaikan_c@storePerbaikan` | `AssetPerbaikan_m::store`<br>`Asset_m::isAdmin` | ya |
| PUT | `/asset/perbaikan/{id}` | `AssetAdminPerbaikan_c@updatePerbaikan` | `AssetPerbaikan_m::ubah`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/perbaikan/{id}/terima` | `AssetAdminPerbaikan_c@terimaPerbaikan` | `AssetPerbaikan_m::terima`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/perbaikan/{id}/kirim` | `AssetAdminPerbaikan_c@kirimPerbaikan` | `AssetPerbaikan_m::kirim`<br>`Asset_m::isAdmin`<br>`AssetPerbaikan_m::prepareImageUpload` | ya |
| POST | `/asset/perbaikan/{id}/progres` | `AssetAdminPerbaikan_c@progresPerbaikan` | `AssetPerbaikan_m::progres`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/perbaikan/{id}/hasil` | `AssetAdminPerbaikan_c@hasilPerbaikan` | `AssetPerbaikan_m::hasil`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/perbaikan/{id}/jadwal-kembali` | `AssetAdminPerbaikan_c@jadwalKembaliPerbaikan` | `AssetPerbaikan_m::jadwalKembali`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/perbaikan/{id}/terima-kembali` | `AssetAdminPerbaikan_c@terimaKembaliPerbaikan` | `AssetPerbaikan_m::terimaKembali`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/perbaikan/{id}/review` | `AssetAdminPerbaikan_c@reviewPerbaikan` | `AssetPerbaikan_m::review`<br>`Asset_m::isAdmin` | ya |
| GET | `/asset/perbaikan/{id}` | `AssetAdminPerbaikan_c@getDetailPerbaikan` | `AssetPerbaikan_m::getDetail`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/karyawan/perbaikan/options` | `AssetKaryawanPerbaikan_c@getPerbaikanOptionsSaya` | `AssetPerbaikan_m::getVendorOptions` |  |
| GET | `/asset/karyawan/perbaikan` | `AssetKaryawanPerbaikan_c@getPerbaikanSaya` | `AssetPerbaikan_m::getPage` |  |
| POST | `/asset/karyawan/perbaikan/{id}/terima` | `AssetKaryawanPerbaikan_c@terimaPerbaikanSaya` | `AssetPerbaikan_m::terima` | ya |
| POST | `/asset/karyawan/perbaikan/{id}/kirim` | `AssetKaryawanPerbaikan_c@kirimPerbaikanSaya` | `AssetPerbaikan_m::kirim`<br>`AssetPerbaikan_m::prepareImageUpload` | ya |
| POST | `/asset/karyawan/perbaikan/{id}/progres` | `AssetKaryawanPerbaikan_c@progresPerbaikanSaya` | `AssetPerbaikan_m::progres` | ya |
| POST | `/asset/karyawan/perbaikan/{id}/hasil` | `AssetKaryawanPerbaikan_c@hasilPerbaikanSaya` | `AssetPerbaikan_m::hasil` | ya |
| GET | `/asset/karyawan/perbaikan/{id}` | `AssetKaryawanPerbaikan_c@getDetailPerbaikanSaya` | `AssetPerbaikan_m::getDetail` |  |

### Tabel database

| Akses | Tabel |
|---|---|
| Ditulis (POST/PUT/DELETE) | `asset_data`, `asset_trx_perbaikan`, `asset_trx_perbaikan_item`, `asset_trx_perbaikan_progres` |
| Hanya dibaca | `asset_role_admin`, `asset_kategori_m`, `asset_lokasi_m`, `asset_pendamping_m`, `asset_trx_garansi_item`, `asset_vendor_m`, `data_karyawan` |

### Test

| Sisi | File |
|---|---|
| API (`tests/Asset/`) | `AssetPerbaikanLocaleTest.php`, `AssetPerbaikanTest.php` |
| MOBILE (`test/asset/`) | `asset_perbaikan_test.dart` |

<a id="s29"></a>
## 29. Klaim Garansi

Klaim garansi aset gudang rusak.

**Kode:** PML03 · **Aktor:** Admin, PIC Claim · **Endpoint:** 17

**Dokumen detail:** [dokumentasi-asset-garansi.html](https://claude.ai/artifact/SkHMiba5cKfYo3n4P78sAU)

### Alur proses

```mermaid
flowchart TD
  A[Admin buat klaim + PIC Claim] --> B[menunggu_serah_terima]
  B --> C[Terima + checklist]
  C --> D[proses_klaim]
  D --> E[Ajukan klaim: referensi + bukti]
  E --> F[Hasil klaim + jadwal kembali]
  F --> G[menunggu_pengembalian]
  G --> H[Terima kembali]
  H --> I[menunggu_review]
  I --> J[Review]
  J --> Z[selesai: tersedia, atau rusak untuk perbaikan / disposal]
```

### Jalur file

| Urutan | Lapisan | File |
|---|---|---|
| 1 | Halaman / widget | `UI/Modul/Asset/Pemeliharaan/Garansi/AssetGaransiActionSheets.dart`<br>`UI/Modul/Asset/Pemeliharaan/Garansi/AssetGaransiProsesWidgets.dart`<br>`UI/Modul/Asset/Pemeliharaan/Garansi/AssetGaransiWidgets.dart`<br>`UI/Modul/Asset/Pemeliharaan/Garansi/HalamanAssetGaransi.dart`<br>`UI/Modul/Asset/Pemeliharaan/Garansi/HalamanBuatGaransi.dart`<br>`UI/Modul/Asset/Pemeliharaan/Garansi/HalamanDetailAssetGaransi.dart`<br>`UI/Modul/Asset/Pemeliharaan/Garansi/HalamanFormBuatGaransi.dart`<br>`UI/Modul/Asset/Pemeliharaan/HalamanAssetAdminPemeliharaanGabungan.dart` |
| 2 | BLoC | `Bloc/Asset/AssetGaransiBloc.dart` |
| 3 | Service | `Repository/Service/assetGaransiApi.dart` |
| 4 | Model data mobile | `Repository/Model/Asset/mAssetGaransi.dart` |
| 5 | Route API | `routes/modules/asset/RouteAsset.php` |
| 6 | Controller | `app/Http/Controllers/Asset/Admin/AssetAdminGaransi_c.php`<br>`app/Http/Controllers/Asset/Karyawan/AssetKaryawanGaransi_c.php` |
| 7 | Model API | `app/Models/Asset/AssetGaransi_m.php` |

### Route halaman (router.dart)

| Nama route | Halaman |
|---|---|
| `halamanAssetAdminGaransi` | `HalamanAssetAdminPemeliharaanGabungan` |
| `halamanAssetAdminDetailGaransi` | `HalamanDetailAssetGaransi` |
| `halamanAssetAdminBuatGaransi` | `HalamanBuatGaransi` |

### Endpoint → controller → model

| Method | Path | Controller@method | Model::method | Notif |
|---|---|---|---|---|
| GET | `/asset/garansi/options` | `AssetAdminGaransi_c@getGaransiOptions` | `AssetGaransi_m::getAdminOptions`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/garansi` | `AssetAdminGaransi_c@getGaransi` | `AssetGaransi_m::getPage`<br>`Asset_m::isAdmin` |  |
| POST | `/asset/garansi` | `AssetAdminGaransi_c@storeGaransi` | `AssetGaransi_m::store`<br>`Asset_m::isAdmin` | ya |
| PUT | `/asset/garansi/{id}` | `AssetAdminGaransi_c@updateGaransi` | `AssetGaransi_m::ubah`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/garansi/{id}/terima` | `AssetAdminGaransi_c@terimaGaransi` | `AssetGaransi_m::terima`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/garansi/{id}/ajukan` | `AssetAdminGaransi_c@ajukanGaransi` | `AssetGaransi_m::ajukan`<br>`Asset_m::isAdmin`<br>`AssetGaransi_m::prepareImageUpload` | ya |
| POST | `/asset/garansi/{id}/hasil` | `AssetAdminGaransi_c@hasilGaransi` | `AssetGaransi_m::hasil`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/garansi/{id}/jadwal-kembali` | `AssetAdminGaransi_c@jadwalKembaliGaransi` | `AssetGaransi_m::jadwalKembali`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/garansi/{id}/terima-kembali` | `AssetAdminGaransi_c@terimaKembaliGaransi` | `AssetGaransi_m::terimaKembali`<br>`Asset_m::isAdmin` | ya |
| POST | `/asset/garansi/{id}/review` | `AssetAdminGaransi_c@reviewGaransi` | `AssetGaransi_m::review`<br>`Asset_m::isAdmin` | ya |
| GET | `/asset/garansi/{id}` | `AssetAdminGaransi_c@getDetailGaransi` | `AssetGaransi_m::getDetail`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/karyawan/garansi/options` | `AssetKaryawanGaransi_c@getGaransiOptionsSaya` | `AssetGaransi_m::getVendorOptions` |  |
| GET | `/asset/karyawan/garansi` | `AssetKaryawanGaransi_c@getGaransiSaya` | `AssetGaransi_m::getPage` |  |
| POST | `/asset/karyawan/garansi/{id}/terima` | `AssetKaryawanGaransi_c@terimaGaransiSaya` | `AssetGaransi_m::terima` | ya |
| POST | `/asset/karyawan/garansi/{id}/ajukan` | `AssetKaryawanGaransi_c@ajukanGaransiSaya` | `AssetGaransi_m::ajukan`<br>`AssetGaransi_m::prepareImageUpload` | ya |
| POST | `/asset/karyawan/garansi/{id}/hasil` | `AssetKaryawanGaransi_c@hasilGaransiSaya` | `AssetGaransi_m::hasil` | ya |
| GET | `/asset/karyawan/garansi/{id}` | `AssetKaryawanGaransi_c@getDetailGaransiSaya` | `AssetGaransi_m::getDetail` |  |

### Tabel database

| Akses | Tabel |
|---|---|
| Ditulis (POST/PUT/DELETE) | `asset_data`, `asset_trx_garansi`, `asset_trx_garansi_item` |
| Hanya dibaca | `asset_role_admin`, `asset_kategori_m`, `asset_lokasi_m`, `asset_pendamping_m`, `asset_vendor_m`, `data_karyawan` |

### Test

| Sisi | File |
|---|---|
| API (`tests/Asset/`) | `AssetGaransiDisposalLocaleTest.php`, `AssetGaransiTest.php` |
| MOBILE (`test/asset/`) | `asset_garansi_test.dart` |

<a id="s30"></a>
## 30. Aset Hilang

Daftar dan detail read-only aset berstatus hilang.

**Kode:** HILANG · **Aktor:** Admin · **Endpoint:** 2

### Alur proses

```mermaid
flowchart TD
  A[Pengembalian / penarikan / relokasi menandai hilang] --> B[asset_data.status_asset = hilang]
  B --> C[GET asset/aset-hilang]
  C --> D[HalamanDetailAssetAsetHilang]
  D --> E[Bisa di-disposal PML04]
```

### Jalur file

| Urutan | Lapisan | File |
|---|---|---|
| 1 | Halaman / widget | `UI/Modul/Asset/Pemeliharaan/AsetHilang/AssetAsetHilangWidgets.dart`<br>`UI/Modul/Asset/Pemeliharaan/AsetHilang/HalamanDetailAssetAsetHilang.dart` |
| 2 | BLoC | `Bloc/Asset/AssetAsetHilangBloc.dart`<br>`Bloc/Asset/AssetAsetHilangDetailBloc.dart` |
| 3 | Service | `Repository/Service/assetAsetHilangApi.dart` |
| 4 | Model data mobile | `Repository/Model/Asset/mAssetAsetHilang.dart` |
| 5 | Route API | `routes/modules/asset/RouteAsset.php` |
| 6 | Controller | `app/Http/Controllers/Asset/Admin/AssetAdminHilangGudang_c.php` |
| 7 | Model API | `app/Models/Asset/AssetHilangGudang_m.php` |

### Route halaman (router.dart)

| Nama route | Halaman |
|---|---|
| `halamanAssetAdminDetailAsetHilang` | `HalamanDetailAssetAsetHilang` |

### Endpoint → controller → model

| Method | Path | Controller@method | Model::method | Notif |
|---|---|---|---|---|
| GET | `/asset/aset-hilang` | `AssetAdminHilangGudang_c@getAsetHilang` | `AssetHilangGudang_m::getPage`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/aset-hilang/{id}` | `AssetAdminHilangGudang_c@getDetailAsetHilang` | `AssetHilangGudang_m::getDetail`<br>`Asset_m::isAdmin` |  |

### Tabel database

| Akses | Tabel |
|---|---|
| Ditulis (POST/PUT/DELETE) | tidak ada |
| Hanya dibaca | `asset_role_admin`, `asset_data`, `asset_kategori_m`, `asset_trx_log`, `asset_trx_penarikan_relasi`, `data_karyawan` |

### Test

| Sisi | File |
|---|---|
| API (`tests/Asset/`) | `AssetHilangGudangTest.php` |
| MOBILE (`test/asset/`) | `asset_aset_hilang_test.dart` |

<a id="s31"></a>
## 31. Disposal Aset

Penghapusan aset rusak di gudang atau aset hilang; sekali input, satu transaksi satu aset.

**Kode:** PML04 · **Aktor:** Admin · **Endpoint:** 4

**Dokumen detail:** [dokumentasi-asset-disposal.html](https://claude.ai/artifact/2gFoBwzrsYeytv5ZmDo8fT)

### Alur proses

```mermaid
flowchart TD
  A[Aset rusak di gudang atau hilang] --> B[Admin: alasan, metode, bukti]
  B --> C[POST asset/disposal]
  C --> D[selesai, aset disposed, asset_trx_log]
```

### Jalur file

| Urutan | Lapisan | File |
|---|---|---|
| 1 | Halaman / widget | `UI/Modul/Asset/Pemeliharaan/Disposal/AssetDisposalProsesWidgets.dart`<br>`UI/Modul/Asset/Pemeliharaan/Disposal/AssetDisposalWidgets.dart`<br>`UI/Modul/Asset/Pemeliharaan/Disposal/HalamanAssetDisposal.dart`<br>`UI/Modul/Asset/Pemeliharaan/Disposal/HalamanBuatDisposal.dart`<br>`UI/Modul/Asset/Pemeliharaan/Disposal/HalamanDetailAssetDisposal.dart`<br>`UI/Modul/Asset/Pemeliharaan/HalamanAssetAdminPemeliharaanGabungan.dart` |
| 2 | BLoC | `Bloc/Asset/AssetDisposalBloc.dart` |
| 3 | Service | `Repository/Service/assetDisposalApi.dart` |
| 4 | Model data mobile | `Repository/Model/Asset/mAssetDisposal.dart` |
| 5 | Route API | `routes/modules/asset/RouteAsset.php` |
| 6 | Controller | `app/Http/Controllers/Asset/Admin/AssetAdminDisposal_c.php` |
| 7 | Model API | `app/Models/Asset/AssetDisposal_m.php` |

### Route halaman (router.dart)

| Nama route | Halaman |
|---|---|
| `halamanAssetAdminDetailDisposal` | `HalamanDetailAssetDisposal` |
| `halamanAssetAdminBuatDisposal` | `HalamanBuatDisposal` |

### Endpoint → controller → model

| Method | Path | Controller@method | Model::method | Notif |
|---|---|---|---|---|
| GET | `/asset/disposal/options` | `AssetAdminDisposal_c@getDisposalOptions` | `AssetDisposal_m::getAdminOptions`<br>`Asset_m::isAdmin` |  |
| GET | `/asset/disposal` | `AssetAdminDisposal_c@getDisposal` | `AssetDisposal_m::getPage`<br>`Asset_m::isAdmin` |  |
| POST | `/asset/disposal` | `AssetAdminDisposal_c@storeDisposal` | `AssetDisposal_m::assertDisposable`<br>`AssetDisposal_m::store`<br>`Asset_m::isAdmin` | ya |
| GET | `/asset/disposal/{id}` | `AssetAdminDisposal_c@getDetailDisposal` | `AssetDisposal_m::getDetail`<br>`Asset_m::isAdmin` |  |

### Tabel database

| Akses | Tabel |
|---|---|
| Ditulis (POST/PUT/DELETE) | `asset_data`, `asset_trx_disposal` |
| Hanya dibaca | `asset_role_admin`, `asset_kategori_m`, `asset_lokasi_m`, `data_karyawan` |

### Test

| Sisi | File |
|---|---|
| API (`tests/Asset/`) | `AssetDisposalTest.php`, `AssetGaransiDisposalLocaleTest.php` |
| MOBILE (`test/asset/`) | `asset_disposal_test.dart` |

<a id="s32"></a>
## 32. File bersama

File MOBILE yang tidak dimiliki satu modul tertentu:

- `Repository/Model/Asset/mAssetJejak.dart`
- `Repository/Model/Asset/mAssetWarehouseLocation.dart`
- `Repository/Service/assetDateRange.dart`
- `UI/Modul/Asset/Shared/Dialogs/AssetDialogs.dart`
- `UI/Modul/Asset/Shared/Dialogs/AssetWarehouseLocationDialog.dart`
- `UI/Modul/Asset/Shared/Widgets/AssetAlurDokumen.dart`
- `UI/Modul/Asset/Shared/Widgets/AssetAlurWidgets.dart`
- `UI/Modul/Asset/Shared/Widgets/AssetCommonWidgets.dart`
- `UI/Modul/Asset/Shared/Widgets/AssetDateFilter.dart`
- `UI/Modul/Asset/Shared/Widgets/AssetFormSheet.dart`
- `UI/Modul/Asset/Shared/Widgets/AssetFormStyle.dart`
- `UI/Modul/Asset/Shared/Widgets/AssetFormWidgets.dart`
- `UI/Modul/Asset/Shared/Widgets/AssetHomeWidgets.dart`
- `UI/Modul/Asset/Shared/Widgets/AssetListCard.dart`
- `UI/Modul/Asset/Shared/Widgets/AssetMotion.dart`
- `UI/Modul/Asset/Shared/Widgets/AssetSelectedTile.dart`
- `UI/Modul/Asset/Shared/Widgets/AssetUntukSegmen.dart`

API bersama: `app/Http/Controllers/Asset/Asset_c.php`, `app/Models/Asset/Asset_m.php`, `app/Support/Asset/AssetNotification.php`, `AssetImageStorage.php`, `AssetJejak.php`, enum status di `app/Models/Asset/*Status.php`.

Test lintas modul (tanggal, dialog, stepper, bahasa, model):

| Sisi | File |
|---|---|
| API | `AssetDateRangeFilterGroupARequestTest.php`, `AssetDateRangeFilterGroupATest.php`, `AssetDateRangeFilterGroupBRequestTest.php`, `AssetDateRangeFilterGroupBTest.php`, `AssetImageStorageTest.php`, `AssetModelTest.php`, `AssetSharedMessagesLocaleTest.php` |
| MOBILE | `asset_alur_stepper_test.dart`, `asset_bloc_message_test.dart`, `asset_date_filter_group_a_test.dart`, `asset_date_filter_group_b_test.dart`, `asset_date_filter_test.dart`, `asset_dialogs_test.dart`, `asset_form_date_time_row_test.dart`, `asset_karyawan_jabatan_test.dart`, `asset_motion_test.dart`, `asset_tahap_hint_jejak_test.dart` |

<a id="s33"></a>
## 33. Hal yang masih perlu dicek

Berasal dari catatan kerja sesi-sesi sebelumnya, **bukan** hasil pemeriksaan database hari ini. SQL berikut terakhir tercatat belum dijalankan; konfirmasi dulu ke database sebelum menjalankan apa pun.

- `Claude outputs/sql-rename-offboarding-ke-penarikan-karyawan.sql`
- `Claude outputs/sql-pml01-pemeliharaan-ruangan.sql`
- `Claude outputs/sql-alk-rgn05-kerusakan-ruangan.sql`
- `Claude outputs/sql-peminjaman-status-dibatalkan.sql`
- `Claude outputs/sql-backfill-tgl-dialokasikan.sql`
- `Claude outputs/sql-upgrade-hapus-checklist-review-lama.sql`
- `Claude outputs/sql-alk-kry05-pengembalian-item-hilang.sql`
- `Claude outputs/sql-alk-penarikan-item-hilang.sql`
- Relokasi ruangan: beberapa SQL revisi `sql-alk-rgn03-*.sql` juga tercatat menunggu; urutan dan statusnya ada di dokumen Relokasi.

Modul tanpa dokumen detail mandiri: Beranda, Data Asset, Servis Berkala, Aset Rusak, Aset Hilang. Tugas Saya dan Master Pendamping berbagi satu dokumen.
