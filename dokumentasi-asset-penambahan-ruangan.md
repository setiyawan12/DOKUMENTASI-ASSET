# Dokumentasi Teknis & Manual Book — Penambahan Asset ke Ruangan Aktif (ALK-RGN04)

> Dokumen ini disusun **dari source code lokal** (`API/` Lumen dan `MOBILE/` Flutter) per 14 Oktober 2026, dibandingkan dengan dokumen bisnis **"2.4 Ruangan - Penambahan Aset ke Ruangan Aktif (ALK-RGN04)" v1.0**.
> Cakupan implementasi: penambahan aset gudang ke **ruangan yang sudah aktif**, lewat pengajuan **PIC Ruangan** (Jalur A) atau inisiasi langsung **Admin/HR** (Jalur B). Bagian yang tidak ditemukan ditandai **⚠️ Belum ditemukan**, asumsi ditandai **⚠️ Asumsi**.
> Contoh ID/nama pada payload adalah **data sintetis**.

---

## 1. Informasi Dokumen

| Informasi | Nilai |
|---|---|
| Nama Fitur | Penambahan Asset ke Ruangan Aktif (UI Admin: item **"Penambahan"** di dashboard Ruangan; UI PIC: tombol **"Ajukan Penambahan Asset"** dan banner di halaman **"PIC Ruangan"**) |
| Kode Fitur | **ALK-RGN04** (nomor transaksi `RGN04-YYYYMMNNN`) |
| Modul | Asset Management — Ruangan |
| Backend | Laravel **Lumen ^10.0**, PHP ^8.1, JWT, Query Builder |
| Database | `API/diagram-asset.dbml` (tanda `[REVISI ALK-RGN04]`) + SQL manual `Claude outputs/sql-alk-rgn04-request-penambahan-ruangan.sql` |
| Mobile | Flutter (`professional_flutter_3_35`), `flutter_bloc`, `dio` |
| Web | ⚠️ Belum ditemukan: tidak ada source web di workspace |
| Test otomatis | API `tests/Asset/AssetRequestRuanganTest.php` (40 test) · Mobile `test/asset/asset_request_ruangan_test.dart` (18 test) + `test/asset/asset_admin_ruangan_pending_test.dart` (17 test) |
| Versi dokumen | 1.6 — 16 Desember 2026 |
| Dokumen terkait | Onboarding Ruangan (ALK-RGN01), Request & Penambahan Karyawan (KRY-03), Master Lokasi & PIC Ruangan |

## 2. Daftar Isi

Lihat panel navigasi di samping.

## 3. Quick Overview

Ruangan yang sudah beroperasi bisa **ditambah aset** lewat dua jalur dalam **satu tabel** (`asset_trx_request_ruangan`), dibedakan kolom `sumber_pengajuan` seperti request karyawan KRY-03. Pada **Jalur A** PIC Ruangan mengajukan (jenis aset berupa teks bebas, alasan); Admin/HR menyetujui dengan memilih aset gudang dan jadwal, atau menolak dengan alasan. Pada **Jalur B** Admin/HR langsung memilih aset dan jadwal tanpa persetujuan. Setelah dijadwalkan, alurnya sama dengan RGN01: aset gudang `tersedia` → `proses`, PIC menilai **setiap aset Normal atau Rusak**, Admin/HR mereview lalu **mengonfirmasi** (aset menjadi `terpakai` di ruangan) atau **menjadwalkan pengganti** untuk aset rusak (ronde berikutnya) sampai semua normal.

| Aspek | Ringkasan |
|---|---|
| Aktor | Admin/HR (Admin Asset), PIC Ruangan, Sistem |
| Jalur | A = `sumber_pengajuan='karyawan'` (PIC mengajukan) · B = `sumber_pengajuan='admin'` (Admin langsung) |
| Fase (diturunkan dari data) | `menunggu_persetujuan` → `menunggu_serah_terima` → `menunggu_review` → `selesai`; cabang `ditolak` (Jalur A) |
| Status header | `status_approval`: `proses` → `dikonfirmasi` atau `ditolak` (enum `status_request_karyawan`, sama dengan KRY-03) |
| Status asset | `tersedia` → `proses` → `terpakai` (pemegang `ruangan`); aset rusak → `rusak` (kembali ke gudang) |
| Endpoint | 9 admin + 5 PIC |
| Notifikasi | 8 event (`request_ruangan.*`) |

## 4. Ringkasan Fitur

| Fitur | Aktor | Keterangan |
|---|---|---|
| Ajukan penambahan aset | PIC Ruangan | Pilih ruangan miliknya, ketik jenis aset (teks bebas), isi alasan. Status `proses`, belum ada jadwal. |
| Setujui pengajuan | Admin/HR | Memilih aset gudang `tersedia` + jadwal. Aset menjadi `proses`, PIC dinotifikasi. |
| Tolak pengajuan | Admin/HR | Alasan penolakan wajib. Status `ditolak`, tidak ada aset yang dikunci. |
| Inisiasi langsung | Admin/HR | Memilih ruangan aktif, aset, jadwal. PIC otomatis dari master PIC ruangan. |
| Ubah jadwal | Admin/HR | Selama PIC belum menerima. Riwayat jadwal bertambah satu baris. |
| Serah terima | PIC Ruangan | Checklist Normal/Rusak per aset; keterangan wajib bila rusak. |
| Jadwalkan pengganti | Admin/HR | Wajib mengganti semua aset rusak ronde ini; ronde bertambah. |
| Konfirmasi selesai | Admin/HR | Semua aset aktif menjadi `terpakai` di ruangan + log aset. |

## 5. Tujuan Fitur

- Menambah aset ke ruangan yang sudah aktif tanpa mengulang onboarding ruangan (RGN01).
- Memberi PIC Ruangan jalur resmi untuk meminta aset tambahan, lengkap dengan jenis aset dan alasan.
- Memberi Admin/HR keputusan terdokumentasi: setujui (dengan aset dan jadwal) atau tolak (dengan alasan).
- Memastikan serah terima fisik tercatat (waktu dan identitas PIC) dan aset rusak diganti sebelum selesai.

## 6. Aktor

| Aktor | Peran |
|---|---|
| Admin/HR | Terdaftar di `asset_role_admin`. Menginisiasi (Jalur B), menyetujui/menolak (Jalur A), memilih aset, menetapkan dan mengubah jadwal, mereview checklist, menjadwalkan pengganti, mengonfirmasi. |
| PIC Ruangan | Karyawan di `asset_lokasi_pic_m` untuk ruangan tersebut. Mengajukan (Jalur A), menerima aset, mengisi checklist. |
| Sistem | Mengunci aset (`proses`), menurunkan fase dari data, mencatat log aset, mengirim notifikasi. |

## 7. Hak Akses

| Aksi | Admin/HR | PIC Ruangan | Keterangan |
|---|---|---|---|
| Lihat opsi/daftar/detail (admin) | ✔ | ✘ | `accessError` memeriksa `asset_role_admin`. |
| Inisiasi, setujui, tolak, ubah jadwal, pengganti, konfirmasi | ✔ | ✘ | Model memeriksa `findAssetAdmin`; pesan `Pengguna tidak terdaftar sebagai admin asset.` |
| Ajukan penambahan | ✘ | ✔ | Hanya untuk ruangan yang PIC-nya pengaju. |
| Lihat detail/daftar milik sendiri | ✘ | ✔ | Filter `id_karyawan_pic` = pengguna. PIC lain mendapat `NOT_FOUND`. |
| Terima & kirim checklist | ✘ | ✔ | Hanya PIC transaksi tersebut. |

## 8. Terminologi

| Istilah | Arti |
|---|---|
| Jalur A / Jalur B | Pengajuan PIC (`sumber_pengajuan='karyawan'`) / inisiasi Admin (`'admin'`). |
| Ronde | Putaran serah terima. Ronde 1 = aset awal; ronde berikutnya = unit pengganti. |
| Fase | Posisi alur yang **diturunkan dari data**, bukan kolom: lihat §14. |
| `parent_id` | Pada baris pengganti berisi id baris aset rusak yang digantikan. |
| DIALOKASIKAN | Istilah dokumen bisnis; di sistem = `asset_data.status_asset='proses'`. |
| Ruangan aktif | `asset_lokasi_m.tipe='ruangan'`, `status_aktif='1'`, punya PIC, dan sudah beroperasi (lihat §9). |

## 9. Business Rules

| No | Aturan | Implementasi |
|---|---|---|
| BR-01 | Hanya ruangan aktif yang bisa ditambah aset | `ruanganAktif()`: tipe `ruangan`, `status_aktif='1'`, ada baris `asset_lokasi_pic_m`. |
| BR-02 | Ruangan harus sudah beroperasi | Ada onboarding `dikonfirmasi` untuk ruangan itu **atau** ada `asset_data` dengan `pemegang_asset='ruangan'` di ruangan itu. |
| BR-03 | PIC pengaju harus PIC ruangan tersebut | `ajukanPic` memakai `ruanganAktif($idCompany, $idKaryawan)`; ruangan lain ditolak. |
| BR-04 | Pengajuan wajib berisi jenis aset dan alasan | Jenis aset berupa teks bebas (wajib, maksimal 150 karakter, di-trim), seperti request karyawan; alasan tidak kosong. Urgensi tidak lagi dipakai pada pengajuan PIC. |
| BR-05 | Jalur B tidak perlu persetujuan | `storeAdmin` langsung membuat item + jadwal + mengunci aset. |
| BR-06 | Penolakan wajib beralasan | `tolak` menolak alasan kosong (`Alasan penolakan wajib diisi.`). |
| BR-07 | Hanya aset `tersedia` di gudang yang dipilih | `getLockedAssets`: `status_asset='tersedia'` dan `pemegang_asset='gudang'`, dikunci `FOR UPDATE`. |
| BR-08 | Aset dipilih → langsung `proses` | `alokasikan()` mengubah status saat disetujui / diinisiasi. |
| BR-09 | PIC Jalur B = PIC master ruangan | `storeAdmin` mengambil PIC dari `asset_lokasi_pic_m`; Admin tidak dapat memilih PIC lain. |
| BR-10 | Jadwal tidak boleh sebelum tanggal pengajuan | `parseJadwalValue`: `Tanggal serah terima tidak boleh sebelum tanggal pengajuan.` |
| BR-11 | Jadwal hanya bisa diubah sebelum PIC menerima | Fase harus `menunggu_serah_terima`. |
| BR-12 | PIC wajib mengecek seluruh aset ronde berjalan | Jumlah dan id item harus lengkap; rusak wajib keterangan. |
| BR-13 | Tidak boleh selesai selama ada aset rusak | `konfirmasi` menolak bila `asetRusakRondeIni` tidak kosong. |
| BR-14 | Semua aset rusak wajib diputuskan sekaligus | `jadwalkanPengganti` mensyaratkan setiap item rusak diputuskan (diganti atau tidak diganti, §45.5); pengganti tidak boleh ganda. |
| BR-15 | Setiap tindakan mencatat waktu dan pelaku | `user_input`, `user_approval`, `tgl_approval`, `tgl_terima_pic`, `asset_trx_log`. |
| BR-16 | Alasan alokasi wajib pada Jalur B (v1.5) | `storeRequestRuangan`: `Alasan alokasi wajib diisi.` / `Alasan alokasi maksimal 255 karakter.` |

## 10. Business Flow

1. **Jalur A.** PIC mengisi form (ruangan, jenis aset sebagai teks bebas, alasan) dan mengirim. Admin/HR dinotifikasi (`request_ruangan.diajukan`).
2. Admin/HR membuka **Asset → Ruangan → Pengajuan** (atau kartu **Pengajuan Aset Ruangan Perlu Diproses** di beranda), tab **Pengajuan**, mereview.
   - **Tolak:** isi alasan → status `ditolak`, PIC dinotifikasi. Selesai.
   - **Setujui:** pilih aset gudang dan jadwal → aset `proses`, item ronde 1 dan jadwal dibuat, PIC dinotifikasi (`disetujui`).
3. **Jalur B.** Admin/HR memilih ruangan aktif, aset, jadwal → langsung seperti langkah setujui; PIC dinotifikasi (`dikirim`).
4. Pada jadwal, HR menyerahkan aset di ruangan. PIC menilai tiap aset Normal/Rusak lalu **Terima & Kirim Checklist**. Admin dinotifikasi (`diterima`).
5. Admin/HR mereview:
   - Semua normal → **Konfirmasi Selesai**: aset `terpakai` di ruangan, log aset dicatat, PIC dinotifikasi (`selesai`).
   - Ada rusak → **Jadwalkan Pengganti**: aset rusak → `rusak` (gudang), pengganti → `proses`, item ronde + 1, jadwal baru; PIC dinotifikasi (`pengganti`). Kembali ke langkah 4.

## 11. Flow Berdasarkan Role

| Role | Langkah |
|---|---|
| PIC Ruangan | Ajukan → (tunggu keputusan) → terima notifikasi jadwal → periksa fisik → isi checklist → kirim → (bila ada pengganti, ulangi) → selesai. |
| Admin/HR | Menu **Pengajuan**, tab Pengajuan → setujui/tolak → (tab Proses) ubah jadwal bila perlu → review checklist → konfirmasi atau jadwalkan pengganti → selesai. Untuk Jalur B: menu **Penambahan** → tombol **Tambah Asset**, lalu review di tab Proses. |
| Sistem | Mengunci/melepas aset, menurunkan fase, mencatat log, mengirim notifikasi. |

## 12. Flow Diagram

```mermaid
flowchart TD
    A([Mulai]) --> J{Jalur}
    J -->|A: PIC mengajukan| P[Pengajuan: ruangan, jenis aset (teks bebas), alasan]
    J -->|B: Admin langsung| B[Pilih ruangan, aset gudang, jadwal]
    P --> R{Admin/HR review}
    R -->|Tolak + alasan| T([Ditolak - selesai])
    R -->|Setujui| S[Pilih aset gudang + jadwal]
    S --> L[Aset tersedia → proses, PIC dinotifikasi]
    B --> L
    L --> H[Serah terima: PIC cek tiap aset]
    H --> V{Ada aset rusak?}
    V -->|Tidak| K[Admin konfirmasi: aset terpakai di ruangan]
    V -->|Ya| G[Admin jadwalkan pengganti, ronde + 1]
    G --> H
    K --> Z([Selesai])
```

## 13. Sequence Diagram

```mermaid
sequenceDiagram
    participant PIC as PIC Ruangan (Mobile)
    participant API as API Lumen
    participant DB as Database
    participant ADM as Admin/HR (Mobile)
    PIC->>API: POST pic-ruangan/request
    API->>DB: insert header (proses, tanpa jadwal)
    API-->>ADM: notifikasi request_ruangan.diajukan
    ADM->>API: POST request-ruangan/{id}/setujui
    API->>DB: aset → proses, insert item ronde 1 + jadwal
    API-->>PIC: notifikasi request_ruangan.disetujui
    PIC->>API: POST pic-ruangan/request/{id}/terima
    API->>DB: item.status_item, jadwal.tgl_terima_pic
    API-->>ADM: notifikasi request_ruangan.diterima
    ADM->>API: POST request-ruangan/{id}/konfirmasi
    API->>DB: aset → terpakai/ruangan, asset_trx_log, header dikonfirmasi
    API-->>PIC: notifikasi request_ruangan.selesai
```

## 14. Status Transaksi

Hanya `status_approval` yang disimpan. Fase diturunkan dari status header dan jadwal ronde terakhir.

| Fase | Kondisi data | Label |
|---|---|---|
| `menunggu_persetujuan` | `proses` dan **belum ada** baris jadwal (hanya Jalur A) | Menunggu Persetujuan |
| `menunggu_serah_terima` | `proses`, jadwal ronde terakhir `tgl_terima_pic` kosong | Menunggu Serah Terima |
| `menunggu_review` | `proses`, jadwal ronde terakhir `tgl_terima_pic` terisi | Menunggu Review Admin |
| `ditolak` | `status_approval='ditolak'` | Ditolak |
| `selesai` | `status_approval='dikonfirmasi'` | Selesai |

`draft` ada di enum tetapi tidak dipakai alur ini. Status aset: lihat §22.

## 15. State Transition

```mermaid
stateDiagram-v2
    [*] --> menunggu_persetujuan: PIC ajukan (Jalur A)
    [*] --> menunggu_serah_terima: Admin inisiasi (Jalur B)
    menunggu_persetujuan --> ditolak: Admin tolak
    menunggu_persetujuan --> menunggu_serah_terima: Admin setujui
    menunggu_serah_terima --> menunggu_serah_terima: Admin ubah jadwal
    menunggu_serah_terima --> menunggu_review: PIC kirim checklist
    menunggu_review --> menunggu_serah_terima: Jadwalkan pengganti (ronde + 1)
    menunggu_review --> selesai: Admin konfirmasi
    ditolak --> [*]
    selesai --> [*]
```

## 16. Struktur Database

| Tabel | Fungsi |
|---|---|
| `asset_trx_request_ruangan` | Header transaksi (kedua jalur). |
| `asset_trx_request_ruangan_jadwal` | Riwayat jadwal serah terima per ronde (append-only). |
| `asset_trx_request_ruangan_item` | Satu baris per aset utama; rantai penggantian lewat `parent_id`. |

Tabel lama `asset_trx_penambahan_ruangan` (+ `_item`) digantikan; perintah `DROP`-nya tersedia di SQL tetapi **dikomentari** dan datanya tidak dimigrasi.

## 17. Relasi Database

```mermaid
erDiagram
    asset_lokasi_m ||--o{ asset_trx_request_ruangan : "id_asset_lokasi_m"
    asset_trx_request_ruangan ||--o{ asset_trx_request_ruangan_jadwal : "id_asset_trx_request_ruangan"
    asset_trx_request_ruangan ||--o{ asset_trx_request_ruangan_item : "id_asset_trx_request"
    asset_data ||--o{ asset_trx_request_ruangan_item : "id_asset_data"
    asset_lokasi_m ||--o| asset_lokasi_pic_m : "PIC ruangan"
```

PIC pada header disimpan sebagai `id_karyawan_pic` (snapshot `nama_pic`, `nik_pic`); master PIC dibaca dari `asset_lokasi_pic_m`.

## 18. Data Dictionary

**`asset_trx_request_ruangan`**

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id_asset_trx_request_ruangan` | varchar(50) PK | `id_company` + `YYYYMM` + 3 digit urut |
| `no_trx` | varchar(50) unik | `RGN04-YYYYMMNNN` |
| `sumber_pengajuan` | enum(`admin`,`karyawan`) | Jalur B / Jalur A |
| `id_asset_lokasi_m` + snapshot `nama_asset_ruangan`, `nama_cabang`, `nama_departemen` | varchar | Ruangan tujuan |
| `id_karyawan_pic`, `nama_pic`, `nik_pic` | varchar | PIC penerima/pengaju; dasar notifikasi dan hak akses |
| `id_asset_kategori_m`, `nama_kategori` | varchar | Jenis aset yang diminta (Jalur A): `nama_kategori` berisi teks bebas dari PIC, `id_asset_kategori_m` selalu `''`; kosong pada Jalur B |
| `keterangan` | text | Jalur A: alasan (wajib). Jalur B: catatan opsional |
| `urgensi` | varchar(50) | NULL pada pengajuan PIC (urgensi tidak dipakai lagi); data lama berisi `normal` / `secepatnya` / `mendesak` |
| `ket_tolak` | varchar(255) | Alasan penolakan |
| `id_karyawan`, `nik_karyawan`, `nama_karyawan` | varchar | Pembuat transaksi (PIC pada Jalur A, Admin pada Jalur B) |
| `tgl_pengajuan` | date | Default tanggal hari ini |
| `tgl_serah_terima`, `jam_serah_terima` | date / time, NULL | Jadwal **terkini** (salinan baris jadwal terakhir) |
| `alasan_alokasi` | varchar(255) | Alasan alokasi dari form Admin (Jalur B); `''` pada Jalur A dan data lama |
| `keterangan_serah_terima` | varchar(255) | Catatan untuk PIC |
| `status_approval` | enum(`draft`,`proses`,`ditolak`,`dikonfirmasi`) | Default `proses` |
| `user_approval`, `tgl_approval` | varchar / timestamp NULL | Diisi saat disetujui, ditolak, dan dikonfirmasi |
| `id_company`, `tgl_input`, `user_input`, `tgl_update`, `user_update` | | Audit standar |

**`asset_trx_request_ruangan_jadwal`**: `id_..._jadwal` (PK), `id_asset_trx_request_ruangan`, `ronde`, `tanggal`, `jam`, `tgl_terima_pic` (NULL = belum diterima), `keterangan`, audit.

**`asset_trx_request_ruangan_item`**: `id_asset_trx_request_item` (PK), `id_asset_trx_request`, `parent_id` (default `''`), `id_asset_data`, snapshot `nama_asset`, `deskripsi_asset`, `kategori_asset`, `ronde`, `status_item` (`normal`/`rusak`/`belum_dicek`), `ket_rusak`, audit.

## 19. Database Index

| Tabel | Index | Kegunaan |
|---|---|---|
| `asset_trx_request_ruangan` | unik `uq_req_rgn_no_trx (no_trx)` | Nomor transaksi unik |
| | `idx_req_rgn_status (id_company, sumber_pengajuan, status_approval, tgl_approval, tgl_input, id)` | Daftar admin per tab |
| | `idx_req_rgn_pic (id_company, id_karyawan_pic, status_approval)` | Daftar dan beranda PIC |
| | `idx_req_rgn_lokasi (id_company, id_asset_lokasi_m, status_approval)` | Pencarian per ruangan |
| `..._jadwal` | `idx_req_rgn_jadwal_trx (id_asset_trx_request_ruangan, ronde, id_company)` | Jadwal ronde terakhir |
| `..._item` | `idx_req_rgn_item_trx (id_asset_trx_request, id_company, status_item, parent_id)` | Checklist dan rantai pengganti |
| | `idx_req_rgn_item_asset (id_asset_data, id_company)` | Pencarian per aset |

## 20. Backend Architecture

| Lapisan | File |
|---|---|
| Route | `API/routes/modules/asset/RouteAsset.php` (`request-ruangan/*`, `karyawan/pic-ruangan/request*`) |
| Controller Admin | `app/Http/Controllers/Asset/Admin/AssetAdminRequestRuangan_c.php` |
| Controller PIC | `app/Http/Controllers/Asset/Karyawan/AssetKaryawanRequestRuangan_c.php` |
| Model | `app/Models/Asset/AssetRequestRuangan_m.php` (admin + PIC; mewarisi `Asset_m`) |
| Notifikasi | `app/Support/Asset/AssetNotification.php` (event `request_ruangan.*`) |
| Pendukung | `AssetAdminRuangan_m::getOptions` (aset gudang + kategori), `AssetLokasiPic_m::getAssetRuanganSaya` (beranda PIC memuat `request_ruangan`) |

Controller memvalidasi input, memanggil model dalam `DB::transaction`, lalu mengirim notifikasi **setelah** transaksi sukses. Aksi admin memakai `mutateAssetTrx`.

## 21. Backend Business Logic

- **`ajukanPic`**: kunci company; validasi karyawan aktif, ruangan milik PIC (BR-03), jenis aset (teks bebas, maksimal 150 karakter), alasan; buat header `proses` tanpa jadwal.
- **`storeAdmin`**: validasi admin dan ruangan; PIC dari master ruangan; buat header lalu `alokasikan()`.
- **`setujui`**: header harus fase `menunggu_persetujuan`; `alokasikan()`; isi `user_approval` dan `tgl_approval`.
- **`alokasikan`**: kunci aset `tersedia` (`FOR UPDATE`), pastikan jumlah sama dengan yang diminta, buat item ronde 1 (`belum_dicek`) + jadwal ronde 1, isi jadwal terkini di header, set aset `proses`.
- **`tolak`**: fase harus `menunggu_persetujuan`; alasan wajib; status `ditolak`. Tidak ada aset yang berubah.
- **`updateJadwal`**: fase `menunggu_serah_terima`; tambah baris jadwal; perbarui jadwal terkini header.
- **`terima`** (PIC): fase `menunggu_serah_terima`; semua item ronde harus dicek; isi `status_item`/`ket_rusak`; isi `tgl_terima_pic` pada jadwal terakhir. Status aset **tidak berubah** di sini.
- **`jadwalkanPengganti`**: fase `menunggu_review`; semua aset rusak ronde ini wajib punya pengganti unik; aset rusak → `rusak`, `id_pemegang_asset=''`; pengganti → `proses`; item ronde + 1 dengan `parent_id`; jadwal baru.
- **`konfirmasi`**: fase `menunggu_review` dan tidak ada aset rusak aktif; aset aktif (belum digantikan) → `terpakai`, `pemegang_asset='ruangan'`, `id_pemegang_asset` dan `id_asset_lokasi_m` = ruangan, `tgl_dialokasikan` = tanggal konfirmasi; `asset_trx_log` jenis `penambahan_ruangan`; header `dikonfirmasi`.

## 22. Dampak terhadap asset_data

| Tahap | `status_asset` | `pemegang_asset` | Catatan |
|---|---|---|---|
| Dipilih (setujui / Jalur B) | `tersedia` → `proses` | `gudang` | Tidak bisa dialokasikan ganda |
| PIC kirim checklist | tetap `proses` | `gudang` | Menunggu review |
| Aset rusak diganti | `proses` → `rusak` | `gudang` (`id_pemegang_asset` dikosongkan) | `ket_rusak` diisi dari checklist |
| Unit pengganti dipilih | `tersedia` → `proses` | `gudang` | Item ronde + 1 |
| Konfirmasi | `proses` → `terpakai` | `ruangan` | `id_pemegang_asset` = `id_asset_lokasi_m` = ruangan; log `penambahan_ruangan` |
| Pengajuan ditolak | tidak berubah | | Belum ada aset terkunci |
| Konfirmasi (kolom `tgl_dialokasikan`) | – | `gudang` → `ruangan` | `tgl_dialokasikan` = tanggal konfirmasi Admin (Y-m-d) |

> `tgl_dialokasikan` (date, NULL) ditulis API setiap `pemegang_asset` berubah: masuk dari gudang ke ruangan = tanggal konfirmasi (Y-m-d); kembali ke gudang = `'0000-00-00'` (sengaja bukan NULL). Aset yang belum pernah dialokasikan, atau dipegang sebelum fitur ini dan belum di-backfill, bernilai NULL. Tidak ada endpoint, payload, atau layar mobile yang membaca kolom ini. Detail operasional dan backfill: lihat dokumen Onboarding Karyawan (KRY01), RISK-012.

## 23. API Documentation

Base `asset/`. Semua memakai JWT dan envelope `ApiResponse`.

| ID | Method | Path | Peran | Fungsi |
|---|---|---|---|---|
| API-01 | GET | `request-ruangan/options` | Admin | Aset gudang, kategori, ruangan aktif |
| API-02 | GET | `request-ruangan?tab&sumber&limit&offset` | Admin | Daftar (`pengajuan`/`proses`/`selesai`). `sumber=karyawan` = Jalur A (halaman Pengajuan); `sumber=admin` = Jalur B (halaman Penambahan, tab `proses`/`selesai`; tab `pengajuan` kosong). Tanpa `sumber` = semua (perilaku lama). Nilai lain: 422 key `sumber`. |
| API-03 | GET | `request-ruangan/{id}` | Admin | Detail + flag aksi |
| API-04 | POST | `request-ruangan` | Admin | Jalur B: kirim aset langsung |
| API-05 | POST | `request-ruangan/{id}/setujui` | Admin | Jalur A: setujui + aset + jadwal |
| API-06 | POST | `request-ruangan/{id}/tolak` | Admin | Jalur A: tolak + alasan |
| API-07 | PUT | `request-ruangan/{id}/jadwal` | Admin | Ubah jadwal |
| API-08 | POST | `request-ruangan/{id}/pengganti` | Admin | Jadwalkan pengganti |
| API-09 | POST | `request-ruangan/{id}/konfirmasi` | Admin | Konfirmasi selesai |
| API-10 | GET | `karyawan/pic-ruangan/request/options` | PIC | Ruangan miliknya |
| API-11 | GET | `karyawan/pic-ruangan/request?tab` | PIC | Daftar milik PIC (`proses`/`selesai`) |
| API-12 | POST | `karyawan/pic-ruangan/request` | PIC | Ajukan penambahan |
| API-13 | GET | `karyawan/pic-ruangan/request/{id}` | PIC | Detail |
| API-14 | POST | `karyawan/pic-ruangan/request/{id}/terima` | PIC | Kirim checklist |

Tambahan: `GET karyawan/pic-ruangan` (beranda PIC) kini menyertakan key `request_ruangan`.

## 24. Detail Setiap API

**API-04 · POST `asset/request-ruangan`** (Jalur B)

```json
{ "id_asset_lokasi_m": "RGN-1", "asset_ids": ["AST-1", "AST-2"],
  "tanggal": "2026-10-20", "jam": "09:00", "catatan": "Bawa kunci", "keterangan": "",
  "alasan_alokasi": "Ruang rapat baru" }
```
Respons `CREATED`: `{ "id": "COMP202610001", "no_trx": "RGN04-202610001", "fase": "menunggu_serah_terima" }`. Validasi: `asset_ids` wajib, minimal 1, tidak boleh ganda; `tanggal` `Y-m-d`; `jam` `H:i`.

**API-12 · POST `asset/karyawan/pic-ruangan/request`** (Jalur A)

```json
{ "id_asset_lokasi_m": "RGN-1", "jenis_asset": "Komputer",
  "keterangan": "Tim bertambah dua orang" }
```
Respons `CREATED`: `{ "id": "...", "no_trx": "RGN04-...", "fase": "menunggu_persetujuan" }`. `jenis_asset` teks bebas (wajib, maksimal 150 karakter, di-trim). `id_asset_kategori_m` dan `urgensi` tidak lagi diterima: bila klien lama masih mengirimnya nilainya diabaikan tanpa error, tetapi permintaan tanpa `jenis_asset` ditolak 422.

**API-05 · POST `.../{id}/setujui`**

```json
{ "asset_ids": ["AST-1"], "tanggal": "2026-10-20", "jam": "09:00", "catatan": "Bawa kunci" }
```
Respons `UPDATED`: `{ "id", "no_trx", "fase": "menunggu_serah_terima" }`.

**API-06 · POST `.../{id}/tolak`**: `{ "ket_tolak": "Stok kosong" }` → `{ "status_approval": "ditolak", "fase": "ditolak" }`.

**API-07 · PUT `.../{id}/jadwal`**: `{ "tanggal", "jam", "keterangan" }`.

**API-08 · POST `.../{id}/pengganti`**

```json
{ "items": [{ "id_item": "<id baris rusak>", "id_asset_data": "AST-3" }],
  "tanggal": "2026-10-22", "jam": "10:00", "keterangan": "Unit pengganti" }
```
Respons: `{ "ronde": 2, "jumlah_pengganti": 1 }`.

**API-14 · POST `.../request/{id}/terima`**

```json
{ "items": [
  { "id_item": "ITM-1", "status_item": "normal" },
  { "id_item": "ITM-2", "status_item": "rusak", "ket_rusak": "Layar retak" } ] }
```
Respons: `{ "ada_rusak": true, "fase": "menunggu_review" }`.

**API-03 / API-13 · Detail** mengembalikan: `id`, `no_trx`, `sumber_pengajuan`, ruangan + cabang + departemen, PIC, `nama_kategori`, `alasan`, `urgensi` (kosong pada pengajuan baru), `ket_tolak`, `tgl_pengajuan`, jadwal terkini, `ronde`, `fase`, `fase_label`, `jadwal[]` (riwayat), `items[]` (`id_item`, `parent_id`, `nama_asset`, `ronde`, `status_item`, `ket_rusak`, `diganti`, `perlu_dicek`). Khusus admin ditambah `bisa_setujui`, `bisa_ubah_jadwal`, `bisa_konfirmasi`, `perlu_pengganti[]`; khusus PIC `bisa_diterima`.

**Alasan alokasi (v1.5).** `alasan_alokasi` (maks 255, di-trim) wajib saat dikirim. Kolom dibuat lewat SQL manual `Claude outputs/sql-alk-alasan-alokasi.sql` (dikonfirmasi sudah dijalankan 4 Des 2026; jalankan juga di server tujuan sebelum deploy API). Aplikasi versi lama yang tidak mengirim field ini ditolak 422, jadi API dan mobile dirilis bersamaan. Berlaku untuk API-04. Jalur A, setujui (API-05), pengganti, dan unit pengganti pemeliharaan tidak mewajibkannya. Detail Admin dan PIC memuat `alasan_alokasi`; daftar tidak.

## 25. Mobile Architecture

Flutter + `flutter_bloc` + `dio`. Halaman RGN01 **dipakai ulang lewat parameter** agar tidak menggandakan kode.

| Komponen | Cara pakai ulang |
|---|---|
| `AssetAdminRuanganApi(base:)` | `requestBase = 'asset/request-ruangan'`; metode baru `setujui`, `tolak` |
| `HalamanAssetAdminOnboardingRuangan(untukRequest:, sumber:)` | Daftar request ruangan. `sumber: 'karyawan'` = halaman Pengajuan (tab Pengajuan/Proses/Selesai, tanpa tombol Tambah); `sumber: 'admin'` = halaman Penambahan (tab Proses/Selesai, dengan tombol Tambah) |
| `HalamanAssetAdminAddOnboardingRuangan(untukRequest:)` | Form Jalur B tanpa pemilih PIC |
| `HalamanAssetAdminDetailOnboardingRuangan` | Mendeteksi `isRequest`; panel Setujui + dialog Tolak |
| `AssetPicRuanganDetailBloc(jenis:)` | `AssetPicRuanganJenis.request` memanggil endpoint request |

File baru: `Bloc/Asset/AssetPicRuanganRequestFormBloc.dart`, `UI/Modul/Asset/PicRuangan/HalamanAjukanRequestPicRuangan.dart`.

## 26. Mobile Screen

| Layar | Rute | Pengguna |
|---|---|---|
| Dashboard Ruangan → item **Pengajuan** | `/asset_admin_pengajuan_ruangan` | Admin/HR |
| Dashboard Ruangan → item **Penambahan** | `/asset_admin_request_ruangan` | Admin/HR |
| Daftar pengajuan PIC (3 tab: Pengajuan/Proses/Selesai, tanpa Tambah; argumen tab awal opsional) | `/asset_admin_pengajuan_ruangan` | Admin/HR |
| Daftar penambahan Admin (2 tab: Proses/Selesai, dengan tombol Tambah) | `/asset_admin_request_ruangan` | Admin/HR |
| Form Tambah Asset (Jalur B) | `/asset_admin_add_request_ruangan` | Admin/HR |
| Detail penambahan | `/asset_admin_detail_request_ruangan` | Admin/HR |
| PIC Ruangan + banner + tombol Ajukan | `/asset_pic_ruangan` | PIC |
| Form Ajukan Penambahan | `/asset_pic_ruangan_ajukan` | PIC |
| Detail / serah terima | `/asset_pic_ruangan_request` | PIC |

Detail Admin menampilkan kartu info pengajuan (jenis aset, alasan, penolakan; urgensi hanya tampil bila terisi, yaitu data lama), stepper, dan timeline per aset. Saat `bisa_setujui`, muncul panel pilih aset gudang + jadwal serta tombol **Tolak** dan **Setujui & Jadwalkan**.

Form Tambah Asset (Jalur B) punya textarea wajib **Alasan Alokasi** (maks 255) setelah pilihan asset. Detail Admin dan PIC menampilkannya bila terisi, terpisah dari "Alasan" pengajuan PIC.

## 27. Mobile → API

| Aksi di layar | Pemanggilan |
|---|---|
| Buka daftar / pindah tab | `getPage(tab, sumber)` → API-02 |
| Buka form Jalur B | `getOptions()` → API-01; kirim → `store` → API-04 |
| Buka detail Admin | `getDetail` → API-03 |
| Setujui | `setujui` → API-05 |
| Tolak | `tolak` → API-06 |
| Ubah jadwal / pengganti / konfirmasi | API-07 / API-08 / API-09 |
| Buka form Ajukan (PIC) | `getRequestOptions` → API-10; kirim → `ajukanRequest` → API-12 |
| Buka detail PIC | `getDetailRequest` → API-13; kirim checklist → `terimaPenambahan` → API-14 |
| Beranda PIC | `getHome` (`request_ruangan`) |

## 28. API → Mobile

Model: `mAssetPicRuangan.dart` (`AssetPicRuanganRequest`, `AssetPicRuanganRequestOptions` (hanya daftar ruangan), `AssetPicRuanganAjukanRequest` (payload `id_asset_lokasi_m`, `jenis_asset`, `keterangan`), detail diperluas dengan `sumberPengajuan`, `namaKategori`, `alasan`, `urgensi`, `ketTolak`) dan `mAssetAdminRuangan.dart` (`AssetAdminRuanganSetujuiRequest`, `bisaSetujui`, daftar membaca key `requests` selain `onboardings`). Fase baru: `menunggu_persetujuan` dan `ditolak`.

Ringkasan beranda admin (`GET asset/summary`): `ruangan_pengajuan_perlu_proses` / `ruangan_pengajuan_pending` kini hanya sumber `karyawan` (fase `menunggu_persetujuan` atau `menunggu_review`); kunci baru `ruangan_penambahan_perlu_proses` / `ruangan_penambahan_pending` hanya sumber `admin` dengan fase `menunggu_review`. Masing-masing maksimal 3 item (`id`, `no_trx`, `nama_asset`, `nama_karyawan`, `urgensi` kosong, `status_approval`, `tahap`), terlama dulu, scope `id_company`, dihitung sekali per request lewat `AssetRequestRuangan_m::pendingSummaryForAdmin($idCompany, $sumber, $limit)`. Di mobile: `mAssetSummary.ruanganPengajuan*` dan `ruanganPenambahan*` menjadi dua kartu `AssetPendingTrxSection` di `HalamanAssetAdminRuangan`, dan badge tab Asset Ruangan = jumlah keduanya. "Lihat semua" kartu Pengajuan membuka halaman Pengajuan (tab `pengajuan` bila ada item `menunggu_persetujuan`, selain itu `proses`); kartu Penambahan membuka halaman Penambahan.

## 29. Mapping Mobile → API → Database

| Mobile | API | Tabel yang ditulis |
|---|---|---|
| Kirim Pengajuan | API-12 | `asset_trx_request_ruangan` |
| Setujui & Jadwalkan | API-05 | `..._item`, `..._jadwal`, `asset_data`, header |
| Tolak | API-06 | header (`ket_tolak`, `status_approval`) |
| Tambah Asset (Jalur B) | API-04 | header, `..._item`, `..._jadwal`, `asset_data` |
| Ubah Jadwal | API-07 | `..._jadwal`, header |
| Terima & Kirim Checklist | API-14 | `..._item`, `..._jadwal.tgl_terima_pic` |
| Jadwalkan Pengganti | API-08 | `..._item`, `..._jadwal`, `asset_data` |
| Konfirmasi Selesai | API-09 | `asset_data`, `asset_trx_log`, header |

## 30. Mapping Database → API → Mobile

| Kolom | API | Tampilan |
|---|---|---|
| `sumber_pengajuan` | `sumber_pengajuan` | "Diajukan Oleh": PIC Ruangan / Admin/HR |
| `nama_kategori`, `urgensi`, `keterangan` | `nama_kategori`, `urgensi`, `alasan` | Kartu info pengajuan (urgensi hanya bila terisi) |
| `ket_tolak` | `ket_tolak` | Kotak merah "Alasan Penolakan" |
| jadwal terakhir + `tgl_terima_pic` | `fase` | Chip fase, stepper, banner beranda |
| `status_item`, `ket_rusak`, `parent_id`, `ronde` | `items[]` | Timeline per aset |

## 31. Validation

| Field | Aturan | Pesan |
|---|---|---|
| `id_asset_lokasi_m` | wajib | Ruangan wajib dipilih. |
| `jenis_asset` | wajib, teks bebas, ≤ 150, di-trim (Jalur A) | Jenis asset wajib diisi. / Jenis asset maksimal 150 karakter. |
| `keterangan` | wajib, ≤ 1000 (Jalur A) | Alasan wajib diisi. |
| `id_asset_kategori_m`, `urgensi` | tidak lagi diterima (Jalur A) | Diabaikan bila dikirim klien lama |
| `asset_ids` | wajib, ≥ 1, tidak ganda | Minimal satu asset wajib dipilih. |
| `alasan_alokasi` | wajib, ≤ 255, di-trim (Jalur B) | Alasan alokasi wajib diisi. |
| `tanggal` / `jam` | wajib, `Y-m-d` / `H:i` | Tanggal/Jam serah terima wajib diisi. |
| `ket_tolak` | wajib, ≤ 255 | Alasan penolakan wajib diisi. |
| `items.*.status_item` | `normal` atau `rusak` | Kondisi item harus normal atau rusak. |
| `items.*.ket_rusak` | wajib bila rusak | Keterangan kerusakan wajib diisi. |

Mobile menampilkan error wajib pada form pengajuan (ruangan, jenis asset, alasan; error validasi dari server tampil di field jenis dan alasan) dan menonaktifkan tombol **Setujui** sampai aset dan jadwal dipilih serta tombol **Tolak** pada dialog sampai alasan diisi.

## 32. Error Handling

| Kondisi | Kode | Pesan |
|---|---|---|
| Pengguna bukan admin | `BUSINESS_RULE_VIOLATION` | Pengguna tidak terdaftar sebagai admin asset. |
| Ruangan tidak sah | `BUSINESS_RULE_VIOLATION` | Ruangan tujuan tidak ditemukan, tidak aktif, atau belum memiliki aset. |
| Aset tidak tersedia | `BUSINESS_RULE_VIOLATION` | Satu atau beberapa asset tidak tersedia untuk dialokasikan. |
| Disetujui/ditolak dua kali | `BUSINESS_RULE_VIOLATION` | Pengajuan sudah tidak menunggu persetujuan. |
| Transaksi sudah ditutup | `BUSINESS_RULE_VIOLATION` | Penambahan aset sudah selesai. |
| Ubah jadwal terlambat | `BUSINESS_RULE_VIOLATION` | Jadwal hanya dapat diubah sebelum PIC Ruangan menerima asset. |
| Konfirmasi dengan aset rusak | `BUSINESS_RULE_VIOLATION` | Masih ada asset rusak. Jadwalkan penggantian sebelum menyelesaikan penambahan. |
| Pengganti tidak lengkap | `BUSINESS_RULE_VIOLATION` | Seluruh aset rusak wajib diputuskan: diganti atau tidak diganti. |
| Transaksi/PIC lain | `NOT_FOUND` / `BUSINESS_RULE_VIOLATION` | Penambahan asset ruangan tidak ditemukan. |
| Kesalahan sistem | `SYSTEM_ERROR` | Terjadi kesalahan saat ... (detail di log). |

## 33. Audit Trail

- Header: `user_input`, `tgl_input`, `user_update`, `tgl_update`; `user_approval` + `tgl_approval` (setujui, tolak, konfirmasi).
- Jadwal: satu baris per penetapan/perubahan; `tgl_terima_pic` = waktu PIC menerima.
- Item: `user_input` per baris; rantai pengganti lewat `parent_id`.
- `asset_trx_log` jenis `penambahan_ruangan` saat konfirmasi (posisi `gudang` → `ruangan`).

## 34. Notification

| Event | Penerima | Isi |
|---|---|---|
| `request_ruangan.diajukan` | Admin/HR | PIC mengajukan penambahan |
| `request_ruangan.disetujui` | PIC | Pengajuan disetujui, cek jadwal |
| `request_ruangan.ditolak` | PIC | Pengajuan ditolak, lihat alasan |
| `request_ruangan.dikirim` | PIC | Admin mengirim aset (Jalur B), cek jadwal |
| `request_ruangan.jadwal_diubah` | PIC | Jadwal diperbarui |
| `request_ruangan.pengganti` | PIC | Pengganti dijadwalkan |
| `request_ruangan.selesai` | PIC | Serah terima dikonfirmasi |
| `request_ruangan.diterima` | Admin/HR | PIC mengirim checklist |

Rute tujuan di aplikasi: `asset_pic_ruangan_request` (PIC) dan `asset_admin_detail_request_ruangan` (Admin). Notifikasi dibuat setelah transaksi database sukses; kegagalan kirim tidak membatalkan transaksi.

## 35. Security

- JWT wajib; `ctx` memuat `id_company` dan `id_karyawan`. Seluruh query dibatasi `id_company`.
- Aksi admin memeriksa keanggotaan `asset_role_admin`; sisi PIC dibatasi `id_karyawan_pic`.
- Aset dikunci `FOR UPDATE` dan company dikunci per transaksi untuk mencegah alokasi ganda dan nomor ganda.
- Input divalidasi di controller dan model; tidak ada query mentah dari input pengguna.
- Foto/berkas: tidak dipakai di alur ini.

## 36. Manual Book User/Admin

**PIC Ruangan: mengajukan penambahan**
1. Buka **Asset → PIC Ruangan**, ketuk **Ajukan Penambahan Asset**.
2. Pilih **Ruangan**, ketik **Jenis Asset** (teks bebas, maksimal 150 karakter), isi **Alasan**, ketuk **Kirim Pengajuan**.
3. Pantau status di banner beranda ("Menunggu persetujuan Admin/HR"). Bila ditolak, alasan terlihat di detail.

**PIC Ruangan: menerima aset**
1. Setelah disetujui/dikirim, banner berubah menjadi serah terima dengan jadwal.
2. Pada jadwal, periksa fisik tiap aset, pilih **Normal** atau **Rusak** (isi keterangan bila rusak).
3. Ketuk **Terima & Kirim Checklist**. Checklist tidak dapat diubah setelah dikirim.

**Admin/HR: memproses pengajuan**
1. Buka **Asset → Ruangan → Pengajuan** (atau ketuk **Lihat semua** pada kartu **Pengajuan Aset Ruangan Perlu Diproses** di beranda), tab **Pengajuan**, pilih transaksi.
2. Tinjau jenis aset, alasan. Pilih **Tolak** (isi alasan) atau pilih aset gudang + tanggal + jam lalu **Setujui & Jadwalkan**.

**Admin/HR: inisiasi langsung (Jalur B)**
1. Buka **Asset → Ruangan → Penambahan**, ketuk **Tambah Asset**.
2. Pilih ruangan (PIC tampil otomatis), tambah aset, tetapkan jadwal, **Kirim ke PIC Ruangan**.

**Admin/HR: review**
1. Di menu **Pengajuan** (Jalur A) atau **Penambahan** (Jalur B), tab **Proses**, buka transaksi; atau dari kartu **perlu diproses** di beranda. Bila PIC belum menerima, **Ubah Jadwal** tersedia.
2. Setelah checklist masuk: semua normal → **Konfirmasi Selesai**; ada rusak → pilih pengganti untuk setiap aset rusak, tetapkan jadwal, **Jadwalkan Pengganti**.

## 37. Kondisi Button

| Tombol | Tampil bila | Aktif bila |
|---|---|---|
| Ajukan Penambahan Asset (PIC) | PIC memegang minimal satu ruangan | selalu |
| Kirim Pengajuan | di form | tidak sedang mengirim; bila ada isian kosong menampilkan error |
| Tolak | `bisa_setujui` | tidak sedang bekerja; di dialog aktif setelah alasan diisi |
| Setujui & Jadwalkan | `bisa_setujui` | ≥ 1 aset + tanggal + jam dipilih |
| Ubah Jadwal | `bisa_ubah_jadwal` | tidak sedang bekerja |
| Konfirmasi Selesai | `bisa_konfirmasi` | tidak sedang bekerja |
| Jadwalkan Pengganti | `perlu_pengganti` tidak kosong | semua aset rusak berpengganti + jadwal |
| Terima & Kirim Checklist | `bisa_diterima` | semua aset dicek (rusak wajib keterangan) |

## 38. Testing Scenario

Hasil terakhir: API 207 test di `tests/Asset` lolos; mobile 29 test ruangan lolos.

| ID | Skenario | Hasil yang diharapkan | Otomatis |
|---|---|---|---|
| TC-01 | Opsi admin/PIC | Hanya ruangan aktif, punya PIC, sudah beraset | ✔ API |
| TC-02 | Jalur B | Aset `proses`, item + jadwal terbuat, fase serah terima | ✔ API |
| TC-03 | Jalur B ruangan/aset/jadwal tidak sah | Ditolak dengan pesan, aset tetap `tersedia` | ✔ API |
| TC-04 | Jalur A pengajuan | Fase menunggu persetujuan, tanpa item, masuk tab Pengajuan | ✔ API |
| TC-05 | Jalur A validasi | Ruangan milik PIC lain, jenis asset atau alasan kosong, atau jenis asset lebih dari 150 karakter ditolak (422 per field) | ✔ API |
| TC-06 | Setujui | Aset `proses`, `user_approval` terisi, pindah ke tab Proses, setujui ulang ditolak | ✔ API |
| TC-07 | Tolak | Alasan wajib; status `ditolak`; PIC melihat alasan | ✔ API |
| TC-08 | Ubah jadwal | Berhasil sebelum PIC menerima, ditolak sesudahnya | ✔ API |
| TC-09 | Konfirmasi | Aset `terpakai` di ruangan, 2 baris log | ✔ API |
| TC-10 | Aset rusak | Konfirmasi ditolak, pengganti ronde 2, rantai `parent_id`, selesai | ✔ API |
| TC-11 | Checklist PIC | Wajib lengkap, rusak wajib keterangan, PIC lain ditolak | ✔ API |
| TC-12 | Hak akses | Non-admin ditolak; PIC hanya melihat miliknya | ✔ API |
| TC-13 | Form PIC | Error wajib, kirim payload benar | ✔ Mobile |
| TC-14 | Daftar admin | Halaman Pengajuan (3 tab, tanpa Tambah, `sumber=karyawan`) dan Penambahan (2 tab, Tambah, `sumber=admin`), kartu fase, buka detail | ✔ Mobile |
| TC-15 | Detail admin | Tombol Tolak/Setujui, Setujui nonaktif sebelum pilih, tolak wajib alasan, tampil alasan penolakan | ✔ Mobile |
| TC-16 | Model | Parsing `request_ruangan`, `requests`, `bisa_setujui`, payload | ✔ Mobile |
| TC-17 | Push notifikasi end-to-end | Notif tiba dan membuka rute yang benar | ✘ manual |
| TC-18 | Alur penuh di server/emulator | Jalur A dan B sampai selesai | ✘ manual |
| TC-19 | API daftar per sumber | `sumber=karyawan`/`admin`/tanpa sumber pada tiap tab, 422 untuk nilai lain, paginasi dan isolasi company | ✔ API |
| TC-20 | API ringkasan beranda per sumber | `ruangan_pengajuan_*` hanya Jalur A (persetujuan/review); `ruangan_penambahan_*` hanya Jalur B menunggu review; maksimal 3 item, terlama dulu; baris admin tanpa jadwal tidak masuk | ✔ API |
| TC-21 | Mobile kartu beranda dan badge | Dua kartu terpisah, kartu kosong disembunyikan, Lihat semua ke halaman benar (tab awal `pengajuan`/`proses`), badge = jumlah keduanya (`9+`) | ✔ Mobile |
| TC-22 | Jalur B tanpa alasan atau hanya spasi | 422 `Alasan alokasi wajib diisi.` | ✔ API |
| TC-23 | Alasan 256 karakter | 422 | ✔ API |
| TC-24 | Pengajuan PIC (Jalur A) tanpa `alasan_alokasi` | Tetap diterima, tersimpan `''` | ✔ API |

## 39. Temuan Ketidaksesuaian

Perbandingan dengan dokumen bisnis RGN04 v1.0.

| ID | Dokumen bisnis | Implementasi | Dampak |
|---|---|---|---|
| INC-01 | Header menulis **ALK-RGN03**, judul file RGN04; ruang lingkup memakai RGN04 juga untuk "Pelaporan Kerusakan" | Kode **RGN04** (keputusan pengguna); `no_trx` `RGN04-` | Dokumen bisnis perlu dirapikan |
| INC-02 | Checklist per Daftar Atribut (Aset Utama + Kelengkapan) | Satu baris per **aset utama**, seperti RGN01 | Kelengkapan tidak dinilai terpisah |
| INC-03 | Pre-condition 3: "Aset **pengganti** berstatus TERSEDIA" | Dibaca sebagai aset yang dipilih Admin harus `tersedia` | Salah ketik di dokumen |
| INC-04 | Jenis aset "Teks / Dropdown" | Sejak v1.2 teks bebas maksimal 150 karakter, disimpan di `nama_kategori` (`id_asset_kategori_m` = `''`) | Seragam dengan request karyawan |
| INC-05 | Status "DIALOKASIKAN" | `asset_data.status_asset='proses'` | Tidak ada nilai enum baru |
| INC-06 | Tabel status: item rusak → RUSAK saat ditemukan | Aset rusak berubah `rusak` saat Admin menjadwalkan pengganti, bukan saat PIC mengirim | Aset tetap `proses` selama menunggu review |
| INC-07 | "Ruangan sudah memiliki aset" | Onboarding `dikonfirmasi` **atau** ada aset berpemegang ruangan itu | Mencakup ruangan yang diisi lewat jalur lain |
| INC-08 | Jalur B: Admin memilih ruangan | PIC tidak dapat dipilih; selalu PIC master ruangan | PIC wajib sudah ditetapkan |
| INC-09 | Skenario penolakan tidak ada di tabel status akhir | Status header `ditolak`, aset tidak berubah | Konsisten dengan alur |

## 40. Edge Case

| Kasus | Perilaku |
|---|---|
| Pengajuan lebih dari satu untuk ruangan yang sama | Diperbolehkan; tiap transaksi berdiri sendiri (RISK-004). |
| Dua admin menyetujui bersamaan | Header dikunci `FOR UPDATE`; yang kedua mendapat "sudah tidak menunggu persetujuan". |
| Dua admin memilih aset yang sama | Aset dikunci; yang kedua gagal "tidak tersedia". |
| Aset dipilih berbeda dari jenis yang diminta PIC (teks bebas) | Tidak dicegah (RISK-003). |
| Seluruh aset rusak pada satu ronde | Semua wajib diganti sekaligus; ronde bertambah satu. |
| Pengganti rusak lagi | Ronde berikutnya; rantai `parent_id` berlanjut. |
| PIC ruangan diganti saat transaksi berjalan | Transaksi tetap pada `id_karyawan_pic` saat dibuat. |
| Jadwal tanggal hari ini | Diizinkan; tanggal sebelum pengajuan ditolak. |
| Pengajuan ditolak | Tidak ada aset terkunci; tidak dapat dibuka kembali. |
| Daftar kosong | Teks "Belum ada penambahan asset ruangan." |

## 41. Potential Bug / Technical Risk

| ID | Tingkat | Risiko | Saran |
|---|---|---|---|
| RISK-001 | TINGGI | Bergantung pada SQL manual: `status_approval` harus enum (`proses`/`ditolak`/`dikonfirmasi`). Bila masih `tinyint`, penyimpanan gagal. | Jalankan blok 1b SQL dan verifikasi tipe kolom sebelum rilis. |
| RISK-002 | SEDANG | Belum ada pembatalan oleh Admin; transaksi tertahan menahan aset di `proses`. | Tambahkan aksi batal yang melepas aset. |
| RISK-003 | SEDANG | Aset yang disetujui tidak diperiksa sesuai jenis yang diminta (kini teks bebas, tidak bisa dicocokkan otomatis). | Admin mencocokkan manual dengan jenis yang tampil di kartu info pengajuan. |
| RISK-004 | RENDAH | Pengajuan ganda untuk satu ruangan dibolehkan. | Batasi satu pengajuan aktif per ruangan bila diperlukan. |
| RISK-005 | SEDANG | Belum diuji di server/emulator nyata, termasuk push notifikasi dan rute notifikasi. | Uji alur penuh dua jalur. |
| RISK-006 | RENDAH | `sumber_pengajuan='karyawan'` dipakai untuk PIC (enum dipakai bersama KRY-03). | Dokumentasikan; ubah bila enum dipisah. |
| RISK-007 | RENDAH | Data lama `asset_trx_penambahan_ruangan` tidak dimigrasi dan tabelnya hanya dihapus manual. | Periksa jumlah baris sebelum `DROP`. |
| RISK-008 | RENDAH | Aplikasi versi lama dengan API baru: kartu Pengajuan menyempit (tanpa penambahan Admin yang menunggu review) dan daftar tidak terpisah. | Rilis API dan mobile bersamaan. |
| RISK-009 | SEDANG | Nilai `'0000-00-00'` pada `asset_data.tgl_dialokasikan` (aset kembali ke gudang) ditolak MySQL/MariaDB bila `sql_mode` memuat `NO_ZERO_DATE` atau strict mode. Pada RGN04 sendiri hanya jalur masuk (tanggal konfirmasi) yang menulis tanggal, tetapi kolom dipakai bersama modul lain. | Cek `SELECT @@sql_mode` di tiap environment sebelum deploy API; server dev sudah dicek aman. | Terbuka |

## 42. Dependency

- **Data master**: `asset_lokasi_m` (tipe `ruangan`, `status_aktif`), `asset_lokasi_pic_m`, `asset_kategori_m`, `data_karyawan`, `asset_role_admin`.
- **Modul lain**: Onboarding Ruangan RGN01 (syarat ruangan beroperasi dan pola serah terima), `asset_data`, `asset_trx_log`, notifikasi (`notif_data`, FCM).
- **Berbagi komponen**: `AssetAdminRuangan_m::getOptions`, `showAssetOnboardingAssetPicker`, `showAssetPickerSheet`, timeline `AssetRuanganTimeline`.

## 43. Source Code Reference

| Area | File |
|---|---|
| Model API | `API/app/Models/Asset/AssetRequestRuangan_m.php` |
| Controller | `API/app/Http/Controllers/Asset/Admin/AssetAdminRequestRuangan_c.php`, `.../Karyawan/AssetKaryawanRequestRuangan_c.php` |
| Route | `API/routes/modules/asset/RouteAsset.php` |
| Notifikasi | `API/app/Support/Asset/AssetNotification.php` |
| Skema | `API/diagram-asset.dbml`, `Claude outputs/sql-alk-rgn04-request-penambahan-ruangan.sql` |
| Test API | `API/tests/Asset/AssetRequestRuanganTest.php` |
| Mobile model | `MOBILE/lib/Repository/Model/Asset/mAssetPicRuangan.dart`, `mAssetAdminRuangan.dart` |
| Mobile API | `MOBILE/lib/Repository/Service/assetPicRuanganApi.dart`, `assetAdminRuanganApi.dart` |
| Mobile bloc | `MOBILE/lib/Bloc/Asset/AssetPicRuanganDetailBloc.dart`, `AssetPicRuanganRequestFormBloc.dart`, `AssetAdminRuanganDetailBloc.dart` |
| Mobile UI | `MOBILE/lib/UI/Modul/Asset/PicRuangan/*`, `.../AssetAdmin/AssetAdminRuangan/*` |
| Navigasi | `MOBILE/lib/Bloc/NavigatorBloc.dart`, `MOBILE/lib/Setting/router.dart` |
| Teks | `MOBILE/assets/id/asset.json`, `assets/en/asset.json` (grup `menu_asset.pic_ruangan`) |
| Test mobile | `MOBILE/test/asset/asset_request_ruangan_test.dart` |

## 44. Developer Notes

- Skema mengikuti pola KRY-03: satu tabel dua jalur lewat `sumber_pengajuan`, enum status dipakai bersama.
- Fase tidak disimpan. Bila menambah fase, ubah `AssetRequestRuangan_m::fase()` dan stepper mobile (`langkahAktifRuangan`).
- Aset tidak berpindah pemegang sebelum konfirmasi; PIC mengirim checklist tanpa mengubah `asset_data`.
- `terimaPenambahan` (bukan `terimaRequest`) adalah nama metode API mobile agar tidak bentrok dengan field pada fake API di test.
- Hook GateGuard menolak pembuatan/edit pertama setiap file; ulangi percobaan.
- Master PIC ruangan adalah `asset_lokasi_pic_m` (komentar lama SQL RGN01 menyebut `asset_ruangan_pic_m`).

## 45. End-to-End Traceability

| Kebutuhan bisnis | Aturan | API | Mobile | Test |
|---|---|---|---|---|
| PIC mengajukan penambahan | BR-03, BR-04 | API-12 | Form Ajukan | TC-04, TC-05, TC-13 |
| Admin setujui + pilih aset + jadwal | BR-07, BR-08, BR-10 | API-05 | Panel Setujui | TC-06, TC-15 |
| Admin tolak dengan alasan | BR-06 | API-06 | Dialog Tolak | TC-07, TC-15 |
| Inisiasi langsung | BR-05, BR-09 | API-04 | Form Tambah Asset | TC-02, TC-03 |
| Serah terima + checklist | BR-12 | API-14 | Detail PIC | TC-11 |
| Aset rusak diganti | BR-13, BR-14 | API-08 | Panel Pengganti | TC-10 |
| Selesai: aset terpakai | BR-15 | API-09 | Konfirmasi | TC-09 |

### 45.4 Walkthrough Lengkap dengan Contoh Data

Walkthrough berikut mengikuti **Jalur A**: PIC Ruangan mengajukan penambahan aset, Admin/HR menyetujui, serah terima gagal sebagian sehingga ada satu ronde penggantian, lalu selesai. Sesudahnya dijelaskan variasi penolakan dan **Jalur B** (Admin/HR langsung). Setiap langkah menjelaskan apa yang dilakukan di mobile, apa yang dikirim, apa yang diproses API, apa yang tersimpan di database, dan apa yang diterima mobile. Data bersifat **sintetis**, tetapi nama kolom, urutan proses, dan pesan diambil dari kode (`AssetRequestRuangan_m`, `AssetAdminRequestRuangan_c`, `AssetKaryawanRequestRuangan_c`, `AssetNotification`).

| Langkah | Pelaku | Aksi | Endpoint |
|:---:|---|---|---|
| 0 | PIC Ruangan | Membuka form pengajuan, memuat opsi | API-10 `GET /asset/karyawan/pic-ruangan/request/options` |
| 1 | PIC Ruangan | **Ajukan** penambahan monitor | API-12 `POST /asset/karyawan/pic-ruangan/request` |
| 2 | Admin/HR | **Setujui** dengan memilih 2 aset dan jadwal | API-03 `GET …/{id}`, API-05 `POST /asset/request-ruangan/{id}/setujui` |
| 3 | Admin/HR | **Ubah Jadwal** sebelum PIC menerima | API-07 `PUT /asset/request-ruangan/{id}/jadwal` |
| 4 | PIC Ruangan | Mengirim checklist (1 normal, 1 rusak) | API-13, API-14 `POST …/request/{id}/terima` |
| 5 | Admin/HR | **Jadwalkan Pengganti** | API-08 `POST /asset/request-ruangan/{id}/pengganti` |
| 6 | PIC Ruangan | Mengirim checklist ronde 2 | API-14 |
| 7 | Admin/HR | **Konfirmasi Selesai** | API-09 `POST /asset/request-ruangan/{id}/konfirmasi` |

#### Data awal

Company `CMP001`. Tanggal 22 Oktober 2026, periode ID `202610`.

**`data_karyawan`** (semua aktif)

| id_karyawan | nik | nama_lengkap | Peran |
|---|---|---|---|
| KRY0099 | ADM-001 | Siti Admin | Admin Asset |
| KRY0030 | EMP-030 | Dewi PIC | PIC Ruang Meeting Lt.2 |

**`asset_lokasi_m`**: `LOK0007` "Ruang Meeting Lt.2" (`tipe = ruangan`, `status_aktif = 1`, cabang "Jakarta", departemen "Operasional"). **`asset_lokasi_pic_m`** menunjuk `LOK0007` → `KRY0030`. Ruangan sudah beroperasi: ada onboarding `dikonfirmasi` untuk `LOK0007` (syarat BR-02; tanpa itu ruangan tidak muncul di opsi).

**Jenis aset (teks bebas yang diketik PIC):** `Monitor`.

**`asset_data`** (semua `tersedia`, `pemegang_asset = gudang`, `id_asset_lokasi_m = LOK0001`)

| id_asset_data | nama_asset | Peran dalam skenario |
|---|---|---|
| AST0201 | Monitor LG 24" | Dipilih Admin, normal |
| AST0202 | Monitor Dell 24" | Dipilih Admin, ternyata rusak |
| AST0203 | Monitor Samsung 24" | Pengganti |

Penomoran: header, item, dan jadwal memakai `id_company + YYYYMM + 3 digit` (urut per tabel); `no_trx = RGN04-YYYYMMNNN`; `asset_trx_log` dan notifikasi memakai 5 digit. Satu tabel melayani dua jalur, dibedakan kolom `sumber_pengajuan` (`karyawan` = Jalur A, `admin` = Jalur B).

---

#### Langkah 0 — PIC membuka form pengajuan

**Mobile:** halaman **PIC Ruangan** → kartu Penambahan/Request → **Ajukan** (`AssetPicRuanganBloc`, `assetPicRuanganApi`).

**Dikirim**
```http
GET /asset/karyawan/pic-ruangan/request/options
Authorization: Bearer <access_token_dewi>
```

**Diproses API:** `getOptionsPic` hanya membaca: ruangan aktif yang **dimiliki PIC login** (join `asset_lokasi_pic_m`) dan sudah beroperasi (kategori dan urgensi tidak lagi dikirim). **Database:** hanya `SELECT`.

**Diterima mobile:** `LOK0007` sebagai satu-satunya ruangan pilihan.

#### Langkah 1 — PIC mengajukan penambahan monitor

**Mobile:** Dewi memilih ruangan, mengetik jenis asset **Monitor**, mengisi alasan, lalu **Kirim**.

**Dikirim**
```http
POST /asset/karyawan/pic-ruangan/request
Authorization: Bearer <access_token_dewi>
```
```json
{ "id_asset_lokasi_m": "LOK0007", "jenis_asset": "Monitor",
  "keterangan": "Tim bertambah dua orang" }
```

**Diproses API** (`AssetKaryawanRequestRuangan_c` → `AssetRequestRuangan_m::ajukanPic`, satu `DB::transaction(…, 3)`)
1. Validasi controller: `id_asset_lokasi_m` ("Ruangan wajib dipilih."), `jenis_asset` ("Jenis asset wajib diisi.", maksimal 150 karakter), `keterangan` ("Alasan wajib diisi.", maksimal 1000).
2. `lockCompany`; karyawan harus aktif ("Karyawan tidak ditemukan atau tidak aktif.").
3. `findRuanganTujuan` dengan filter PIC: ruangan harus aktif, punya PIC, **milik Dewi**, dan sudah beroperasi ("Ruangan tujuan tidak ditemukan, tidak aktif, atau belum memiliki aset.").
4. Jenis asset tidak kosong dan tidak lebih dari 150 karakter (dihitung per karakter, termasuk multibyte), alasan tidak kosong ("Alasan wajib diisi."); tanpa pengecekan ke `asset_kategori_m` dan tanpa urgensi.
5. Nomor header: `nextHeaderId` → `CMP001202610001`, `RGN04-202610001`.
6. INSERT header saja (belum ada item, jadwal, dan **belum ada aset yang dikunci**).
7. Controller mengirim `request_ruangan.diajukan` ke semua admin asset.

**Hasil database**

`asset_trx_request_ruangan` (1 baris)

| Kolom | Nilai |
|---|---|
| id_asset_trx_request_ruangan / no_trx | CMP001202610001 / RGN04-202610001 |
| sumber_pengajuan | **karyawan** |
| id_asset_lokasi_m / nama_asset_ruangan | LOK0007 / Ruang Meeting Lt.2 |
| nama_cabang / nama_departemen | Jakarta / Operasional |
| id_karyawan_pic / nama_pic / nik_pic | KRY0030 / Dewi PIC / EMP-030 |
| id_asset_kategori_m / nama_kategori | '' / Monitor (teks bebas dari PIC) |
| keterangan / urgensi | Tim bertambah dua orang / NULL |
| id_karyawan / nik_karyawan / nama_karyawan | KRY0030 / EMP-030 / Dewi PIC (pengaju) |
| tgl_pengajuan | 2026-10-22 |
| tgl_serah_terima / jam_serah_terima | NULL / NULL |
| status_approval | **proses** |
| user_approval / tgl_approval / ket_tolak | `''` / NULL / `''` |
| tgl_input / user_input | 2026-10-22 08:30:00 / EMP-030 - Dewi PIC |

Tabel item dan jadwal masih kosong; `asset_data` tidak berubah. Karena belum ada baris jadwal, fase turunan = **menunggu_persetujuan**.

`notif_data`: satu baris per admin asset (misalnya KRY0099), rute `asset_admin_detail_request_ruangan`, judul "Pengajuan Penambahan Asset Ruangan", isi "Dewi PIC mengajukan penambahan asset untuk Ruang Meeting Lt.2 (RGN04-202610001).". Push FCM dikirim; kegagalan push hanya dicatat di log.

**Diterima mobile** (HTTP 201)
```json
{ "code": "CREATED", "message": "Pengajuan penambahan asset berhasil dikirim ke Admin/HR.",
  "data": { "id": "CMP001202610001", "no_trx": "RGN04-202610001", "fase": "menunggu_persetujuan" } }
```

#### Langkah 2 — Admin menyetujui dan memilih aset

**Mobile:** menu **Pengajuan** (tab **Pengajuan**) menampilkan RGN04-202610001; Siti membuka detail (`GET /asset/request-ruangan/CMP001202610001` dan opsi aset), memilih Monitor LG dan Monitor Dell, jadwal 23 Okt 2026 pukul 09:00, lalu **Setujui**.

**Dikirim**
```http
POST /asset/request-ruangan/CMP001202610001/setujui
Authorization: Bearer <access_token_admin>
```
```json
{ "asset_ids": ["AST0201", "AST0202"], "tanggal": "2026-10-23", "jam": "09:00", "catatan": "Bawa kunci ruangan" }
```

**Diproses API** (`setujuiRequestRuangan` → `setujui`)
1. Validasi: `asset_ids` wajib, minimal satu, tidak kembar ("Minimal satu asset wajib dipilih." / "Asset yang sama tidak boleh dipilih lebih dari sekali."), `tanggal` `Y-m-d`, `jam` `H:i`.
2. `lockCompany`, admin ("Pengguna tidak terdaftar sebagai admin asset."), `lockHeader` (ada dan `status_approval = proses`: "Penambahan aset tidak ditemukan." / "Penambahan aset sudah selesai.").
3. Fase harus `menunggu_persetujuan` ("Pengajuan sudah tidak menunggu persetujuan.").
4. `alokasikan`: `getLockedAssets` (aset `tersedia` di gudang, `FOR UPDATE`; "Satu atau beberapa asset tidak tersedia untuk dialokasikan."), `parseJadwalValue` ("Tanggal serah terima tidak boleh sebelum tanggal pengajuan."), INSERT 2 item ronde 1, INSERT jadwal ronde 1, UPDATE header (jadwal + catatan), UPDATE `asset_data` → `proses`.
5. UPDATE header: `user_approval`, `tgl_approval`, `tgl_update`, `user_update`. **`status_approval` tetap `proses`**; yang berubah adalah fase turunan karena jadwal sudah ada.
6. Controller mengirim `request_ruangan.disetujui` ke PIC.

**Hasil database**

`asset_trx_request_ruangan_item` (2 baris)

| id_asset_trx_request_item | id_asset_trx_request | id_asset_data | nama_asset | ronde | parent_id | status_item |
|---|---|---|---|:---:|---|---|
| CMP001202610001 | CMP001202610001 | AST0201 | Monitor LG 24" | 1 | `''` | belum_dicek |
| CMP001202610002 | CMP001202610001 | AST0202 | Monitor Dell 24" | 1 | `''` | belum_dicek |

`asset_trx_request_ruangan_jadwal` (1 baris)

| id_…_jadwal | ronde | tanggal | jam | tgl_terima_pic | keterangan |
|---|:---:|---|---|---|---|
| CMP001202610001 | 1 | 2026-10-23 | 09:00:00 | NULL | `''` |

`asset_trx_request_ruangan` (header)

| Kolom | Sebelum | Sesudah |
|---|---|---|
| tgl_serah_terima / jam_serah_terima | NULL / NULL | 2026-10-23 / 09:00:00 |
| keterangan_serah_terima | `''` | Bawa kunci ruangan |
| user_approval | `''` | ADM-001 - Siti Admin |
| tgl_approval | NULL | 2026-10-22 09:00:00 |
| status_approval | proses | proses (tidak berubah) |

`asset_data` (AST0201 dan AST0202): `status_asset` tersedia → **proses**; pemegang dan lokasi tetap gudang `LOK0001`; `user_update = ADM-001 - Siti Admin`.

`notif_data`: baris untuk KRY0030, rute `asset_pic_ruangan_request`, judul "Pengajuan Disetujui", isi "Pengajuan penambahan asset RGN04-202610001 untuk Ruang Meeting Lt.2 disetujui. Cek jadwal serah terima.".

**Diterima mobile** (HTTP 200): `{ "code": "UPDATED", "message": "Pengajuan disetujui dan dijadwalkan ke PIC Ruangan.", "data": { "id": "CMP001202610001", "no_trx": "RGN04-202610001", "fase": "menunggu_serah_terima" } }`. Transaksi pindah dari tab **Pengajuan** ke **Proses**.

#### Langkah 3 — Admin mengubah jadwal

**Dikirim**
```http
PUT /asset/request-ruangan/CMP001202610001/jadwal
```
```json
{ "tanggal": "2026-10-24", "jam": "13:30", "keterangan": "Ruangan belum siap" }
```

**Diproses API** (`updateJadwal`): `lockCompany`, admin, `lockHeader`; fase harus `menunggu_serah_terima` ("Jadwal hanya dapat diubah sebelum PIC Ruangan menerima asset."); `rondeSaatIni` = 1; `parseJadwalValue`; INSERT jadwal baru (append-only, ronde 1); UPDATE jadwal terkini di header; controller mengirim `request_ruangan.jadwal_diubah` ke PIC.

**Hasil database**

`asset_trx_request_ruangan_jadwal` (riwayat bertambah)

| id_…_jadwal | ronde | tanggal | jam | tgl_terima_pic | keterangan |
|---|:---:|---|---|---|---|
| CMP001202610001 | 1 | 2026-10-23 | 09:00:00 | NULL | `''` |
| **CMP001202610002** | 1 | **2026-10-24** | **13:30:00** | NULL | Ruangan belum siap |

Header: `tgl_serah_terima = 2026-10-24`, `jam_serah_terima = 13:30:00`, `tgl_update`/`user_update` diperbarui. Item dan `asset_data` tidak berubah. `notif_data` untuk KRY0030: "Jadwal Serah Terima Diperbarui" / "Jadwal serah terima RGN04-202610001 telah diperbarui.".

**Diterima mobile** (HTTP 200): `message` "Jadwal serah terima berhasil diperbarui.", `data = { id, no_trx }`.

#### Langkah 4 — PIC mengirim checklist (satu rusak)

**Mobile:** Dewi membuka detail dari notifikasi, menilai **Normal** pada Monitor LG dan **Rusak** pada Monitor Dell dengan keterangan, lalu **Terima & Kirim Checklist**.

**Dikirim**
```http
POST /asset/karyawan/pic-ruangan/request/CMP001202610001/terima
Authorization: Bearer <access_token_dewi>
```
```json
{ "items": [
  { "id_item": "CMP001202610001", "status_item": "normal" },
  { "id_item": "CMP001202610002", "status_item": "rusak", "ket_rusak": "Layar bergaris vertikal" } ] }
```

**Diproses API** (`terimaRequestRuangan` → `AssetRequestRuangan_m::terima`)
1. Validasi controller: `items` wajib ("Kondisi item wajib diisi."), id tidak kembar ("Item yang sama tidak boleh dikirim lebih dari sekali."), `status_item` wajib dan hanya `normal`/`rusak` ("Kondisi setiap item wajib dipilih." / "Kondisi item harus normal atau rusak."), `ket_rusak` wajib bila rusak ("Keterangan kerusakan wajib diisi.").
2. `lockCompany`; header dicari dengan filter `id_karyawan_pic` = pengguna login (`FOR UPDATE`): milik PIC lain atau tidak ada → "Penambahan aset tidak ditemukan.".
3. Fase harus `menunggu_serah_terima` ("Penambahan aset sudah tidak menunggu serah terima."); karyawan aktif.
4. Semua item ronde berjalan wajib dicek, tidak kurang dan tidak berlebih ("Seluruh item pada serah terima wajib dicek."); rusak tanpa keterangan ditolak.
5. UPDATE `status_item`/`ket_rusak` per item, isi `tgl_terima_pic` pada jadwal terakhir, sentuh header. **`asset_data` tidak diubah** oleh PIC.
6. Controller mengirim `request_ruangan.diterima` ke admin.

**Hasil database**

| Tabel | Perubahan |
|---|---|
| `…_item` `CMP001202610001` (Monitor LG) | status_item belum_dicek → **normal** |
| `…_item` `CMP001202610002` (Monitor Dell) | status_item → **rusak**, `ket_rusak = Layar bergaris vertikal` |
| `…_jadwal` `CMP001202610002` | `tgl_terima_pic = 2026-10-24 13:40:00` (fase → **menunggu_review**) |
| Header | `tgl_update = 2026-10-24 13:40:00`, `user_update = EMP-030 - Dewi PIC` |
| `notif_data` (admin) | "Serah Terima Diterima PIC": "Dewi PIC telah menerima asset RGN04-202610001 dan mengirim checklist kondisi." |

**Diterima mobile** (HTTP 200)
```json
{ "code": "UPDATED", "message": "Serah terima dikirim. Kerusakan akan ditindaklanjuti admin.",
  "data": { "id": "CMP001202610001", "no_trx": "RGN04-202610001", "ada_rusak": true, "fase": "menunggu_review" } }
```

#### Langkah 5 — Admin menjadwalkan pengganti

**Dikirim**
```http
POST /asset/request-ruangan/CMP001202610001/pengganti
```
```json
{ "items": [ { "id_item": "CMP001202610002", "id_asset_data": "AST0203" } ],
  "tanggal": "2026-10-26", "jam": "10:00", "keterangan": "Unit pengganti monitor" }
```

**Diproses API** (`jadwalkanPengganti`)
1. Validasi: "Asset pengganti wajib dipilih.", pengganti tidak kembar.
2. `lockCompany`, admin, `lockHeader`; fase harus `menunggu_review` ("Pengganti hanya dapat dijadwalkan setelah PIC Ruangan mengirim checklist.").
3. `asetRusakRondeIni` kosong → "Tidak ada asset rusak yang perlu diganti."; pilihan admin harus cocok penuh dengan daftar rusak → "Seluruh aset rusak wajib diputuskan: diganti atau tidak diganti."; pengganti kembar → "Asset pengganti yang sama tidak boleh dipilih lebih dari sekali."; pengganti harus `tersedia` di gudang → "Satu atau beberapa asset pengganti tidak tersedia.".
4. UPDATE aset rusak → `rusak`; INSERT item ronde 2 (`parent_id` = item rusak); INSERT jadwal ronde 2; UPDATE header; UPDATE pengganti → `proses`.
5. Controller mengirim `request_ruangan.pengganti` ke PIC.

**Hasil database**

| Tabel | Perubahan |
|---|---|
| `asset_data` AST0202 | status_asset proses → **rusak**, `ket_rusak = Layar bergaris vertikal`, `id_pemegang_asset = ''`, tetap di gudang |
| `asset_data` AST0203 | tersedia → **proses** |
| `…_item` (baru) `CMP001202610003` | `id_asset_data = AST0203`, `ronde = 2`, `parent_id = CMP001202610002`, `belum_dicek` |
| `…_jadwal` (baru) `CMP001202610003` | ronde 2, 2026-10-26, 10:00:00, `tgl_terima_pic = NULL`, keterangan "Unit pengganti monitor" |
| Header | `tgl_serah_terima = 2026-10-26`, `jam_serah_terima = 10:00:00`; fase kembali **menunggu_serah_terima** |
| `notif_data` (PIC) | "Asset Pengganti": "Asset pengganti untuk RGN04-202610001 dijadwalkan. Cek jadwal serah terima baru." |

**Diterima mobile** (HTTP 200): `message` "Asset pengganti berhasil dijadwalkan ke PIC Ruangan.", `data = { id, no_trx, ronde: 2, jumlah_pengganti: 1 }`.

#### Langkah 6 — PIC mengirim checklist ronde 2

Checklist ronde 2 hanya berisi item pengganti.
```json
{ "items": [ { "id_item": "CMP001202610003", "status_item": "normal" } ] }
```
Proses sama dengan langkah 4 dengan `ronde = 2`. **Hasil database:** item `CMP001202610003` → `normal`; jadwal `CMP001202610003` → `tgl_terima_pic = 2026-10-26 10:20:00`; fase **menunggu_review**; notifikasi `request_ruangan.diterima` ke admin. **Diterima mobile:** "Serah terima berhasil dikirim.", `ada_rusak = false`.

#### Langkah 7 — Admin mengonfirmasi selesai

**Dikirim**
```http
POST /asset/request-ruangan/CMP001202610001/konfirmasi
```
(tanpa body)

**Diproses API** (`konfirmasi`)
1. `lockCompany`, admin, `lockHeader`; fase harus `menunggu_review` ("Penambahan aset belum menunggu review Admin/HR.").
2. Tidak boleh ada aset rusak pada ronde berjalan ("Masih ada asset rusak. Jadwalkan penggantian sebelum menyelesaikan penambahan.").
3. `asetAktif`: item yang belum digantikan → AST0201 dan AST0203 (AST0202 tidak ikut). Aset dikunci dan harus `proses`/`gudang` ("Satu atau beberapa asset tidak dapat diserahkan ke ruangan.").
4. UPDATE `asset_data`, INSERT `asset_trx_log` per aset (jenis `penambahan_ruangan`), UPDATE header → `dikonfirmasi`.
5. Controller mengirim `request_ruangan.selesai` ke PIC.

**Hasil database**

| Tabel | Perubahan |
|---|---|
| `asset_data` AST0201, AST0203 | status_asset **terpakai**, pemegang_asset **ruangan**, id_pemegang_asset dan id_asset_lokasi_m = **LOK0007**, tgl_dialokasikan = **2026-10-26** |
| `asset_data` AST0202 | tidak berubah (`rusak`, di gudang) |
| `asset_trx_log` (2 baris) | `CMP00120261000001` (AST0201) dan `CMP00120261000002` (AST0203): `jenis_log = penambahan_ruangan`, `id_transaksi = CMP001202610001`, `nama_tabel_transaksi = asset_trx_request_ruangan`, normal → normal, gudang → ruangan, pemegang `LOK0007` / Ruang Meeting Lt.2 (nomor contoh dengan asumsi log pertama periode 202610) |
| Header | `status_approval` proses → **dikonfirmasi**, `user_approval = ADM-001 - Siti Admin`, `tgl_approval = 2026-10-26 11:00:00` |
| `notif_data` (PIC) | "Serah Terima Selesai": "Penambahan asset RGN04-202610001 telah dikonfirmasi dan selesai." |

**Diterima mobile** (HTTP 200)
```json
{ "code": "UPDATED", "message": "Penambahan asset ke ruangan berhasil diselesaikan.",
  "data": { "id": "CMP001202610001", "no_trx": "RGN04-202610001", "status_approval": "dikonfirmasi", "jumlah_asset": 2 } }
```

#### Kondisi akhir

| Objek | Keadaan |
|---|---|
| Header `CMP001202610001` | `dikonfirmasi`, `sumber_pengajuan = karyawan`, 2 ronde, fase `selesai` |
| Item | 3 baris: AST0201 normal, AST0202 rusak (digantikan), AST0203 normal (ronde 2) |
| Jadwal | 3 baris: ronde 1 dua versi, ronde 2 |
| AST0201, AST0203 | `terpakai` di `LOK0007` |
| AST0202 | `rusak`, di gudang |
| `asset_trx_log` | 2 baris `penambahan_ruangan` |

#### Variasi

**Penolakan (Jalur A).** Setelah langkah 1, Admin menolak:
```http
POST /asset/request-ruangan/CMP001202610001/tolak
```
```json
{ "ket_tolak": "Stok monitor kosong" }
```
Proses `tolak`: admin, `lockHeader`, fase harus `menunggu_persetujuan` ("Pengajuan sudah tidak menunggu persetujuan."), alasan tidak kosong ("Alasan penolakan wajib diisi."). Header: `status_approval` → **ditolak**, `ket_tolak = Stok monitor kosong`, `user_approval`, `tgl_approval`, `tgl_update`, `user_update` terisi. **Tidak ada item, jadwal, atau perubahan `asset_data`.** PIC dinotifikasi `request_ruangan.ditolak` ("Pengajuan Ditolak": "Pengajuan penambahan asset RGN04-202610001 untuk Ruang Meeting Lt.2 ditolak. Lihat alasan penolakan."). Respons `UPDATED`, "Pengajuan penambahan asset ditolak.", `data = { id, no_trx, status_approval: "ditolak", fase: "ditolak" }`. Transaksi ditolak tidak dapat diproses lagi karena `lockHeader` menolak status selain `proses`.

**Jalur B (Admin langsung).** Admin memakai tombol **Tambah Asset** dan memanggil `POST /asset/request-ruangan` dengan `{ "alasan_alokasi": "Ruang rapat baru", "id_asset_lokasi_m": "LOK0007", "asset_ids": ["AST0201","AST0202"], "tanggal": "2026-10-23", "jam": "09:00", "catatan": "…", "keterangan": "" }`. `storeAdmin` memvalidasi ruangan aktif yang sudah beroperasi, mengambil PIC dari master ("PIC Ruangan tidak ditemukan atau tidak aktif." bila nonaktif; Admin tidak dapat memilih PIC lain), lalu dalam satu transaksi: INSERT header `sumber_pengajuan = admin` (tanpa kategori/urgensi; pembuat = admin), `alokasikan` (item, jadwal, `asset_data` → `proses`). Respons `CREATED`, "Penambahan asset ke ruangan berhasil dikirim ke PIC Ruangan.", `fase = menunggu_serah_terima`, notifikasi `request_ruangan.dikirim`. Langkah 3 dan seterusnya sama dengan Jalur A. `user_approval` dan `tgl_approval` baru terisi saat konfirmasi.

#### Kasus gagal

Semua kesalahan aturan bisnis dilempar sebagai `InvalidArgumentException` di dalam transaksi, sehingga seluruh perubahan di-rollback dan controller membalas `BUSINESS_RULE_VIOLATION` dengan pesan di bawah.

| Situasi | Langkah | Pesan |
|---|---|---|
| Ruangan bukan milik PIC, nonaktif, atau belum beroperasi | 1, Jalur B | Ruangan tujuan tidak ditemukan, tidak aktif, atau belum memiliki aset. |
| Jenis asset kosong / lebih dari 150 karakter | 1 | Jenis asset wajib diisi. / Jenis asset maksimal 150 karakter. |
| Alasan kosong | 1 | Alasan wajib diisi. |
| Pengguna bukan admin asset | 2–7 | Pengguna tidak terdaftar sebagai admin asset. |
| Setujui/tolak setelah diproses | 2 | Pengajuan sudah tidak menunggu persetujuan. |
| Alasan penolakan kosong | Variasi | Alasan penolakan wajib diisi. |
| Aset bukan `tersedia`/bukan di gudang | 2, Jalur B | Satu atau beberapa asset tidak tersedia untuk dialokasikan. |
| Tanggal sebelum hari ini | 2, 3, 5 | Tanggal serah terima tidak boleh sebelum tanggal pengajuan. |
| Ubah jadwal setelah PIC menerima | 3 | Jadwal hanya dapat diubah sebelum PIC Ruangan menerima asset. |
| ID salah atau milik PIC lain | 4, 6 | Penambahan aset tidak ditemukan. |
| Transaksi sudah selesai/ditolak | 3, 5, 7 | Penambahan aset sudah selesai. |
| PIC mengirim checklist dua kali | 4, 6 | Penambahan aset sudah tidak menunggu serah terima. |
| Item checklist kurang atau tidak cocok | 4, 6 | Seluruh item pada serah terima wajib dicek. |
| Rusak tanpa keterangan | 4, 6 | Keterangan kerusakan wajib diisi. |
| Pengganti sebelum checklist | 5 | Pengganti hanya dapat dijadwalkan setelah PIC Ruangan mengirim checklist. |
| Tidak ada aset rusak | 5 | Tidak ada asset rusak yang perlu diganti. |
| Pengganti tidak mencakup semua rusak | 5 | Seluruh aset rusak wajib diputuskan: diganti atau tidak diganti. |
| Pengganti tidak tersedia | 5 | Satu atau beberapa asset pengganti tidak tersedia. |
| Konfirmasi sebelum checklist | 7 | Penambahan aset belum menunggu review Admin/HR. |
| Konfirmasi saat masih ada rusak | 7 | Masih ada asset rusak. Jadwalkan penggantian sebelum menyelesaikan penambahan. |
| Status aset berubah sejak dialokasikan | 7 | Satu atau beberapa asset tidak dapat diserahkan ke ruangan. |

#### Ringkasan siapa mengerjakan apa

| Pihak | Tugas dalam alur ini |
|---|---|
| **Mobile PIC** | Memuat opsi, mengirim pengajuan, menampilkan jadwal, mengumpulkan penilaian Normal/Rusak, mengirim checklist |
| **Mobile Admin/HR** | Mereview menu Pengajuan, tab Pengajuan, memilih aset dan jadwal, menolak dengan alasan, mengubah jadwal, menjadwalkan pengganti, mengonfirmasi |
| **API** | Validasi, penguncian company dan aset, pembatasan ruangan milik PIC, penomoran, penurunan fase dari data (ada tidaknya jadwal dan `tgl_terima_pic`), perubahan `asset_data`, `asset_trx_log`, notifikasi bilingual |
| **Database** | Menyimpan satu header untuk dua jalur, item per ronde (rantai `parent_id`), riwayat jadwal append-only, status aset, log, dan notifikasi |

### 45.5 Aset Rusak: Tidak Diganti (v1.6)

Setelah PIC melaporkan aset rusak, admin memutuskan per item: diberi pengganti atau **Tidak Diganti**. Berlaku untuk Jalur A (pengajuan PIC) dan Jalur B (admin langsung).

#### Aturan

- Hanya item `rusak` yang belum punya pengganti. Sekali diputuskan tidak bisa diganti lagi.
- Keterangan dan gudang (`tipe = gudang`, company sama, cabang admin) wajib.
- Pengganti dan tidak diganti boleh dikirim sekaligus; disimpan atomik.
- Tanggal rusak di Aset Rusak tetap tanggal laporan, bukan tanggal keputusan. `id_cabang` aset tidak diubah.
- Semua aset rusak wajib diputuskan dalam satu request.
- `tanggal` dan `jam` wajib hanya bila ada pengganti; `keterangan` jadwal terpisah dari keterangan per item.
- Bila semua tidak diganti, transaksi **langsung selesai** tanpa Konfirmasi admin dan aset normal menjadi terpakai di ruangan.
- Tanggal rusak memakai tanggal checklist PIC, juga untuk item yang diganti.

#### Request

`POST /asset/request-ruangan/{id}/pengganti` (admin aset). Body lama yang hanya berisi pengganti tetap diterima. Data contoh sintetis:

```json
{
  "items": [
    {"id_item": "ITEM-1", "id_asset_data": "ASSET-9"},
    {"id_item": "ITEM-2", "tidak_diganti": true, "keterangan": "Stok habis", "id_asset_lokasi_m": "GUDANG-1"}
  ],
  "tanggal": "2026-12-20",
  "jam": "09:00"
}
```

Sukses `200 UPDATED`: `id`, `no_trx`, `ronde`, `jumlah_pengganti`, `jumlah_tidak_diganti`, `status_approval`, `fase`. Ada pengganti: `proses` / `menunggu_serah_terima`, ronde naik. Semua tidak diganti: `dikonfirmasi` / `selesai`.

#### Hasil di database

| Kolom | Isi |
|---|---|
| `asset_trx_request_ruangan_item.ket_tidak_diganti` | keterangan admin, maks. 255 |
| `asset_trx_request_ruangan_item.id_asset_lokasi_m_tujuan` | gudang tujuan |
| `asset_trx_request_ruangan_item.tgl_tidak_diganti` | waktu keputusan; **terisi = tidak diganti** |
| `asset_trx_request_ruangan_item.user_tidak_diganti` | `nik - nama` admin |
| `asset_data.id_asset_lokasi_m` | gudang tujuan; status tetap `rusak`, pemegang gudang |

Skema dibuat lewat SQL manual `Claude outputs/sql-alk-ruangan-tidak-diganti.sql`. **Jalankan sebelum memasang API baru**; tanpa kolom ini daftar dan detail akan gagal.

#### Response detail dan notifikasi

Detail menambah per item `tidak_diganti`, `ket_tidak_diganti`, `nama_lokasi_tujuan`; detail admin juga `lokasi_gudang`. Item yang tidak diganti tidak lagi dihitung menunggu pengganti.

| Isi keputusan | Event notifikasi |
|---|---|
| Hanya pengganti | `request_ruangan.pengganti` |
| Hanya tidak diganti | `request_ruangan.tidak_diganti` |
| Campuran | `request_ruangan.pengganti_sebagian` |

#### Mobile

Detail admin punya pilihan per aset rusak dengan bottom sheet yang sama dengan alokasi karyawan; jadwal hilang bila tidak ada pengganti. PIC melihat keterangan dan gudang di detail.

#### Pengujian dan sisa risiko

- Tes Asset API (SQLite) lulus; belum diuji di MariaDB, server, atau perangkat.
- Belum ada tes akses non-admin pada endpoint ini dan belum ada tes layar PIC.
- Pada keputusan campuran, aset yang tidak diganti tetap terkunci sampai penambahan selesai.

## 46. Ringkasan Database Impact

| Tabel | Operasi |
|---|---|
| `asset_trx_request_ruangan` | INSERT (ajukan/inisiasi), UPDATE (jadwal terkini, setujui, tolak, konfirmasi) |
| `asset_trx_request_ruangan_jadwal` | INSERT (jadwal awal, ubah, pengganti), UPDATE `tgl_terima_pic` |
| `asset_trx_request_ruangan_item` | INSERT (ronde 1 dan pengganti), UPDATE `status_item`/`ket_rusak` |
| `asset_data` | UPDATE `status_asset`, `pemegang_asset`, `id_pemegang_asset`, `id_asset_lokasi_m`, `ket_rusak`, `tgl_dialokasikan` |
| `asset_trx_log` | INSERT saat konfirmasi |
| `notif_data` | INSERT per notifikasi |
| `asset_trx_penambahan_ruangan` (+ `_item`) | Digantikan; `DROP` manual opsional |

## 47. Checklist Implementasi

- [x] DBML diperbarui (`[REVISI ALK-RGN04]`)
- [x] SQL manual dibuat (`sql-alk-rgn04-request-penambahan-ruangan.sql`)
- [ ] SQL manual dijalankan lengkap, `status_approval` bertipe enum (**periksa**)
- [ ] `DROP` tabel lama penambahan (hanya bila kosong)
- [x] Model, controller, route, notifikasi API
- [x] Test API (33) lolos; `tests/Asset` penuh (528 test) hanya gagal di 5 test lama `AssetRusakKaryawanTest` yang tidak terkait
- [x] Model, API client, bloc, halaman, route, teks mobile
- [x] Test mobile (18) dan file test ruangan terkait (admin 9, pending 17) lolos
- [ ] Uji di server/emulator, termasuk push notifikasi
- [ ] Pembatalan oleh Admin (belum ada)

## 48. Changelog

| Versi | Tanggal | Perubahan |
|---|---|---|
| 1.0 | 14 Oktober 2026 | Dokumen awal ALK-RGN04: skema satu tabel dua jalur, API admin dan PIC, mobile, notifikasi, test. |
| 1.1 | 22 Okt 2026 | Menambah §45.4 walkthrough lengkap Jalur A (mobile → payload → proses API → hasil database), variasi penolakan dan Jalur B, tabel kasus gagal; log aset ditulis ke `asset_trx_log`. |
| 1.2 | 3 Nov 2026 | Pengajuan PIC (Jalur A) disamakan dengan request karyawan: jenis asset teks bebas (maks 150 karakter) menggantikan pemilih kategori, urgensi dihapus; opsi PIC hanya mengirim ruangan; pengajuan baru menyimpan `id_asset_kategori_m` = `''` dan `urgensi` NULL; klien lama tanpa `jenis_asset` ditolak 422; tanpa perubahan skema. Memperbarui §3, §4, §5, BR-04, §10, §12, §18, §21, §23, §24, §26, §29, §31, §36, §38, §39, §41, §45.4, §47. |
| 1.3 | 3 Nov 2026 | Daftar admin request ruangan dipisah per sumber seperti karyawan: menu **Pengajuan** (pengajuan PIC, `sumber=karyawan`, 3 tab, tanpa Tambah) dan **Penambahan** (langsung Admin/HR, `sumber=admin`, 2 tab, dengan Tambah); parameter `sumber` pada API-02; kartu beranda dipecah menjadi Pengajuan dan Penambahan dengan kunci ringkasan `ruangan_penambahan_*` dan badge gabungan; skenario uji TC-19 sampai TC-21 dan RISK-008. Tanpa perubahan skema. Memperbarui §1, §3, §10, §11, §23, §24, §26, §28, §36, §38, §41, §45.4, §47. |
| 1.4 | 5 Nov 2026 | Kolom baru `asset_data.tgl_dialokasikan` (date, NULL): konfirmasi Admin (`AssetRequestRuangan_m::konfirmasi`, kedua jalur) mengisinya dengan tanggal konfirmasi saat aset masuk ke ruangan. Menambah penyebutan di §21, §22, walkthrough §45.4, dan RISK-009. Tidak ada perubahan endpoint, payload, response, atau mobile. |
| 1.5 | 4 Des 2026 | Field wajib **Alasan Alokasi** (`alasan_alokasi`, varchar(255)) pada form Tambah Alokasi Aset: kolom baru, validasi API, field mobile, tampil di detail bila tidak kosong. SQL manual `Claude outputs/sql-alk-alasan-alokasi.sql`. |
| 1.6 | 2026-12-16 | Admin dapat memutuskan aset rusak **tidak diganti** (keterangan + gudang) lewat endpoint pengganti; semua tidak diganti langsung selesai; 4 kolom baru, notifikasi baru, §45.5. |
