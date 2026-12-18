# Dokumentasi Teknis & Manual Book — Relokasi Asset Gudang → Gudang (GDG-01)

> Dokumen ini disusun **dari source code lokal** (`API/` Lumen dan `MOBILE/` Flutter) per 15 Desember 2026. Seluruh klaim diverifikasi ke kode, DBML, SQL, dan test; tidak ada dokumen bisnis yang dijadikan sumber, sehingga istilah dan kode fase mengikuti komentar di kode.
> Cakupan: **konteks gudang → gudang** (satu transaksi = satu gudang asal, satu gudang tujuan, satu PIC Pendamping, banyak aset utuh). Tidak ada PIC lokasi pada fitur ini. Bagian yang tidak ditemukan ditandai **CATATAN: Belum ditemukan**, asumsi ditandai **CATATAN: Asumsi**.
> Dokumen menggambarkan **keadaan sekarang** (versi 1.1: v1.0 terbit 15 Des 2026; v1.1 memperbarui bagian mobile untuk halaman Relokasi gabungan, API dan DB tidak berubah). **Tidak ada klaim "sudah diuji di server"**: seluruh SQL belum dijalankan dan seluruh test API memakai SQLite (lihat §38 dan §41).
> Contoh ID/nama pada payload adalah **data sintetis**.

---

## 1. Informasi Dokumen

| Informasi | Nilai |
|---|---|
| Nama Fitur | Relokasi Asset Gudang → Gudang (UI: **"Relokasi Gudang"**; admin membukanya dari menu **Relokasi** (halaman gabungan, tab **Gudang**) pada grup Kelola Aset beranda Aset dan dari panel **Relokasi Gudang** pada beranda admin; PIC Pendamping dari kartu "Perlu tindakan" beranda Aset, daftar **Tugas Saya**, atau notifikasi) |
| Kode Fitur | **GDG-01** (nomor transaksi `GDG-01-YYYYMMNNN`) |
| Modul | Asset Management — Aset Gudang |
| Backend | Laravel **Lumen ^10.0**, PHP ^8.1, JWT, Query Builder |
| Database | `API/diagram-asset.dbml` (bagian `[NEW GDG-01]`, baris 920–991; enum `status_relokasi_gudang` baris 1969; nilai `relokasi_gudang` pada enum `log_type` baris 1920) + dua SQL manual di `Claude outputs/`: `sql-gdg01-relokasi-gudang.sql` (dua tabel baru) dan `sql-gdg01-jenis-log-relokasi-gudang.sql` (menambah `relokasi_gudang` pada enum `asset_trx_log.jenis_log`). **Keduanya belum dijalankan.** Tidak ada migration Lumen untuk tabel ini. Dependensi tambahan: `sql-id-cabang-asset.sql` (kolom `asset_data.id_cabang`; header file itu menyatakan belum dijalankan) |
| Mobile | Flutter (`professional_flutter_3_35`), `flutter_bloc`, `dio` |
| Web | CATATAN: Belum ditemukan: tidak ada source web di workspace |
| Test otomatis | API `tests/Asset/AssetRelokasiGudangTest.php` (**26 test**, 350 assertion, lulus; dijalankan 15 Des 2026, PHP 8.2.31, SQLite). Kunci lintas-flow: **5 test** di 5 file test flow ruangan lain (lulus), 1 test ringkasan admin di `AssetModelTest`; `tests/Routing` **15 test** lulus dan mengunci **602 route**. Mobile (dihitung ulang pada v1.1): `asset_relokasi_gudang_test.dart` (**59 deklarasi**), `asset_relokasi_gudang_pendamping_test.dart` (**11 deklarasi**), grup `Relokasi Gudang admin (GDG-01)` di `asset_beranda_test.dart` (**7 deklarasi**); bagian gabungan: `asset_admin_relokasi_gabungan_test.dart` (**9 deklarasi**) dan `asset_admin_add_relokasi_gabungan_test.dart` (**7 deklarasi**). Hasil suite `test/asset` dari sesi implementasi mobile (dilaporkan): 1589 lulus, 5 gagal lama yang bukan dari fitur ini. Semua angka mobile **tidak dijalankan ulang pada sesi dokumentasi ini** (§38) |
| Versi Dokumen | 1.1 |
| Tanggal Dokumentasi | 2026-12-15 |
| Dokumen terkait | Relokasi Asset Ruangan (ALK-RGN03), Master Pendamping & Tugas PIC (tabel `asset_pendamping_m`), Pemeliharaan Terjadwal Asset Gudang (PML01), Retur/Penarikan/Kerusakan/Upgrade/Pemeliharaan Asset Ruangan (kunci lintas-flow), Disposal Asset (PML04; aset hilang) |

---

## 2. Daftar Isi

1. Informasi Dokumen · 3. Quick Overview · 4. Ringkasan Fitur · 5. Tujuan · 6. Aktor · 7. Hak Akses · 8. Terminologi · 9. Business Rules · 10. Business Flow · 11. Flow per Role · 12. Flow Diagram · 13. Sequence Diagram · 14. Status Transaksi · 15. State Transition · 16. Struktur Database · 17. Relasi · 18. Data Dictionary · 19. Index · 20. Backend Architecture · 21. Backend Logic · 22. Dampak asset_data · 23. API · 24. Detail API · 25. Mobile Architecture · 26. Mobile Screen · 27. Mobile → API · 28. API → Mobile · 29. Mapping Mobile→API→DB · 30. Mapping DB→API→Mobile · 31. Validation · 32. Error Handling · 33. Audit Trail · 34. Notification · 35. Security · 36. Manual Book · 37. Kondisi Button · 38. Testing · 39. Temuan Ketidaksesuaian · 40. Edge Case · 41. Risk · 42. Dependency · 43. Source Reference · 44. Developer Notes · 45. Traceability · 46. DB Impact · 47. Checklist · 48. Changelog

---

## 3. Quick Overview

| Item | Informasi |
|---|---|
| Feature | Relokasi Asset Gudang → Gudang — memindahkan aset utuh dari **Gudang 1 (asal)** ke **Gudang 2 (tujuan)** yang dibawa satu **PIC Pendamping**, dengan dua checklist kondisi (ambil dan serah) lalu approve Admin/HR |
| Module | Asset Management |
| Actor | Admin Asset (membuat dan approve), **PIC Pendamping** (checklist ambil dan checklist serah), System |
| Main Transaction | `asset_trx_relokasi_gudang` |
| Detail Transaction | `asset_trx_relokasi_gudang_item` (satu baris = satu aset utuh) |
| Asset Master | `asset_data` |
| Master PIC | `asset_pendamping_m` (Pendamping dipilih saat dibuat; disimpan sebagai snapshot header) |
| Log | `asset_trx_log`, `jenis_log = relokasi_gudang` (posisi `gudang → gudang`; hanya untuk aset hilang dan aset yang diselesaikan saat approve) |
| Status | `menunggu_pengambilan → menunggu_serah_tujuan → menunggu_rekonsiliasi → selesai` (enum `RelokasiGudangStatus`, 4 nilai) |
| Pintu masuk admin (mobile) | Menu **Relokasi** (Kelola Aset) → halaman gabungan, tab **Ruangan** dan **Gudang**; satu tombol **+** → form dengan segmen **Untuk: Ruangan / Gudang** (v1.1) |
| Status aset | `tersedia → dalam_relokasi` (sejak relokasi **dibuat**) `→ tersedia` @gudang tujuan (normal), `rusak` @gudang tujuan (rusak), atau `hilang` tanpa lokasi (hilang) |
| Inisiator | **Admin/HR** |
| Penentu hasil akhir | **Checklist serah** (`status_item_serah`) untuk aset yang belum hilang saat ambil; perbedaan dengan checklist ambil hanya informasi |
| Tanpa | PIC lokasi gudang, aksi batal, tolak, ganti Pendamping, ubah jadwal, pilihan gudang per aset (seluruh aset menuju satu gudang tujuan), jenis item/`parent_id` |
| API | **10 endpoint** (6 admin + 4 Pendamping) + 3 kunci aditif (ringkasan admin, ringkasan PIC, Tugas Saya). Total route API: **602** |
| Mobile Screen | Admin: daftar, form buat, detail (approve). Pendamping: detail (checklist ambil, checklist serah). Beranda: kartu "Perlu tindakan" (Pendamping), panel dan badge menu (Admin), kategori **Relokasi** pada Tugas Saya |

```text
Admin/HR: Gudang Asal + aset TERSEDIA  ->  Gudang Tujuan  ->  PIC Pendamping  ->  Jadwal Pengambilan (tgl wajib, jam opsional)  ->  Simpan dan Jadwalkan
   │   GDG-01-YYYYMMNNN  ·  menunggu_pengambilan  ·  notif Pendamping   (SEMUA aset langsung dalam_relokasi)
   ▼
Pendamping (gudang asal): checklist AMBIL — Normal / Rusak (+ keterangan) / Hilang untuk SEMUA aset
   ├─ ada aset hilang ─ aset itu langsung dilepas (status hilang, tgl_ditarik terisi), tidak ikut checklist serah
   ├─ masih ada aset tersisa ─────────────── menunggu_serah_tujuan  ·  notif Admin
   └─ SEMUA aset hilang ──────────────────── selesai (tanpa serah, tanpa approve)  ·  notif Admin
   ▼
Pendamping (gudang tujuan): checklist SERAH — Normal / Rusak / Hilang untuk aset yang belum dilepas
                                         menunggu_rekonsiliasi  ·  notif Admin
   ▼
Admin/HR: tinjau checklist ambil vs serah (perbedaan = informasi)  ->  Setujui (tanpa body)
          normal -> tersedia @gudang tujuan  ·  rusak -> rusak @gudang tujuan  ·  hilang -> hilang
                                         selesai  ·  asset_trx_log  ·  notif Pendamping
```

---

## 4. Ringkasan Fitur

Relokasi Asset Gudang dipakai Admin/HR untuk **memindahkan aset yang tersedia di satu gudang ke gudang lain** (termasuk gudang di cabang lain), dengan satu **PIC Pendamping** sebagai pembawa fisik aset dan pencatat kondisi di kedua ujung. Admin/HR tidak membawa aset dan tidak mengisi checklist.

- **Dimulai Admin.** Admin memilih gudang asal, gudang tujuan (harus berbeda), PIC Pendamping dari master, aset yang dipindahkan, dan jadwal pengambilan. Tidak ada status draft: transaksi langsung `menunggu_pengambilan`.
- **Hanya aset `tersedia`.** Aset yang rusak, hilang, terpakai, atau sedang diproses flow lain tidak dapat dipilih.
- **Aset terkunci sejak dibuat.** Saat relokasi dibuat **seluruh** aset langsung berstatus `dalam_relokasi`; lokasi dan pemegang belum berubah sampai approve.
- **1 baris item = 1 aset utuh.** Tidak ada `jenis_item` atau `parent_id`, tidak ada penggantian aset.
- **Dua checklist oleh Pendamping.** `status_item_ambil` (di gudang asal) dan `status_item_serah` (di gudang tujuan). Nilai `normal`, `rusak`, atau `hilang`; hanya `rusak` yang wajib keterangan.
- **Aset hilang saat ambil langsung dilepas.** Status aset `hilang`, `ket_hilang` otomatis, `tgl_ditarik` item terisi; tidak ikut checklist serah dan tidak mengunci lagi. Bila **semua** aset hilang, relokasi langsung `selesai`.
- **Hasil akhir mengikuti checklist serah** saat Admin menyetujui. Approve tidak meminta pilihan gudang: seluruh aset menuju satu gudang tujuan di header.
- **Perbedaan checklist hanya informasi.** Tidak memblokir approve; tidak ada klarifikasi atau revisi.
- **Kunci lintas-flow dua arah.** Relokasi gudang aktif mengunci aset dari enam flow ruangan, dan flow ruangan menolak aset yang sedang direlokasi. Flow gudang lain terpisah lewat **status aset**.
- Nomor transaksi `GDG-01-YYYYMMNNN`. Posisi di seri dokumen: tahap **"Asset berpindah antar gudang"**.
- **Pintu masuk admin gabungan (v1.1).** Menu **Relokasi** pada grup Kelola Aset membuka satu halaman gabungan dengan tab **Ruangan** dan **Gudang**; satu tombol **+** membuka form dengan segmen **Untuk: Ruangan | Gudang**. Hanya tampilan mobile; API dan DB tidak berubah.

CATATAN: Belum ditemukan: aksi batal, tolak, ganti Pendamping, ubah jadwal (keputusan desain: lihat §44.1 dan RISK-009). CATATAN: Belum ditemukan: tindak lanjut aset hilang di dalam fitur ini (aset hilang ditampilkan pada daftar Aset Hilang gudang dengan sumber "Relokasi Gudang").

---

## 5. Tujuan Fitur

### 5.1 Tujuan Bisnis (diturunkan dari kode)
- Memindahkan aset antar gudang secara terdokumentasi, dengan satu penanggung jawab fisik (Pendamping) dan bukti kondisi di gudang asal dan gudang tujuan.
- Mendeteksi aset yang berubah kondisi selama perjalanan (perbedaan checklist ambil vs serah) sebagai informasi bagi Admin.
- Memastikan aset yang hilang atau rusak tercatat dengan status yang benar saat tiba, bukan masuk stok `tersedia`.
- Memberi Admin keputusan akhir (approve) atas pemindahan, termasuk perpindahan cabang aset.

### 5.2 Tujuan Sistem
- Membuat snapshot aset (nama, deskripsi, kategori), gudang (nama, cabang), dan Pendamping (nama, NIK) pada header dan item.
- Mengunci aset sejak relokasi dibuat (status `dalam_relokasi`) dan mencegah aset itu diproses di flow ruangan lain, sekaligus mencegah flow ruangan lain memakai aset yang sedang direlokasi.
- Memindahkan aset (`asset_data`) pada dua titik: saat dibuat (`dalam_relokasi`) dan saat penyelesaian (`tersedia`/`rusak` @gudang tujuan, atau `hilang`), serta mencatat `asset_trx_log`.
- Menjaga hak akses: hanya Pendamping yang tercatat pada header yang melihat dan bertindak di sisi Pendamping.

---

## 6. Aktor

| Aktor | Role | Fungsi |
|---|---|---|
| Admin Asset (Admin/HR) | `asset_role_admin` | Membuat relokasi (memilih gudang, Pendamping, aset, jadwal) dan menyetujui rekonsiliasi |
| PIC Pendamping | Karyawan **aktif** yang tercatat di `id_karyawan_pendamping` header (berasal dari master `asset_pendamping_m`) | Melihat relokasinya, checklist ambil, checklist serah |
| System | Backend + FCM | Validasi, lock company, penomoran, snapshot, cek lintas flow, update aset, log, notifikasi |

Tidak ada PIC lokasi gudang, tidak ada approver terpisah. Satu karyawan dapat berperan ganda (admin sekaligus Pendamping); namun kepemilikan sisi Pendamping hanya mengikuti `id_karyawan_pendamping` header. Endpoint `asset/relokasi-gudang/*` memeriksa `asset_role_admin`; endpoint `asset/karyawan/relokasi-gudang/*` memeriksa karyawan aktif lalu kepemilikan header.

---

## 7. Hak Akses

| Action | Admin Asset | PIC Pendamping | Keterangan |
|---|:---:|:---:|---|
| Melihat semua relokasi | Ya | Tidak | `GET asset/relokasi-gudang` (dibatasi cabang admin bila admin terbatas) |
| Melihat relokasi sendiri | – | Ya | Hanya header yang memuat `id_karyawan` mereka sebagai Pendamping |
| Membuat relokasi | Ya | Tidak | Gudang aktif, Pendamping aktif, aset tersedia |
| Checklist ambil | Tidak | Ya | `menunggu_pengambilan`, sekali |
| Checklist serah | Tidak | Ya | `menunggu_serah_tujuan`, sekali |
| Approve | Ya | Tidak | `menunggu_rekonsiliasi` |
| Membatalkan / menolak relokasi | Tidak | Tidak | CATATAN: Tidak ada fitur (RISK-009) |
| Mengganti Pendamping | Tidak | Tidak | CATATAN: Tidak ada fitur (RISK-009) |
| Mengubah jadwal | Tidak | Tidak | CATATAN: Tidak ada fitur |

---

## 8. Terminologi

| Istilah | Arti di sistem |
|---|---|
| Relokasi Gudang | Transaksi pemindahan aset gudang → gudang (GDG-01) |
| Gudang Asal / Tujuan | `id_asset_lokasi_m_asal` / `id_asset_lokasi_m_tujuan`: `asset_lokasi_m` bertipe `gudang`, `status_aktif = '1'`, dalam cabang admin pembuat |
| PIC Pendamping | Karyawan dari master `asset_pendamping_m` (`flag_aktif = '1'`, karyawan berstatus aktif 1–4) yang membawa aset; snapshot di header |
| Checklist Ambil | Checklist 1: Pendamping mengecek semua aset di gudang asal (`tgl_ambil`, `user_ambil`) |
| Checklist Serah | Checklist 2: Pendamping mengecek aset yang belum dilepas di gudang tujuan (`tgl_serah`, `user_serah`) |
| Rekonsiliasi | Admin meninjau kedua checklist lalu approve |
| Perbedaan (`beda_kondisi`) | Item belum dilepas, kedua checklist terisi `normal`/`rusak`/`hilang`, dan nilainya tidak sama (`isBeda`) |
| Item dilepas (`ditarik`) | Item dengan `tgl_ditarik` terisi: aset yang dinyatakan hilang saat ambil dan keluar dari relokasi (di fitur ini "ditarik" berarti dilepas karena hilang, bukan ditarik ke gudang) |
| Relokasi aktif | Status selain `selesai` (`RelokasiGudangStatus::isFinal`) |
| `dalam_relokasi` | Nilai `asset_data.status_asset` (sudah ada dari fitur Relokasi Ruangan): aset sedang dalam relokasi |
| Dapat diproses (`dapat_diproses`) | Flag payload admin: false bila transaksi berisi aset di luar cabang admin; aksi dimatikan di mobile |

---

## 9. Business Rules

### BR-001 — Hanya admin yang membuat dan approve; hanya Pendamping yang checklist
Aksi admin memanggil `requireAdmin` → "Pengguna tidak terdaftar sebagai admin aset." Controller admin memanggil `accessError` **lebih dulu** (403 "Pengguna tidak memiliki akses admin aset.") baru validasi request (422); test `test_controller_authorization_before_validation`. Aksi Pendamping memanggil `relokasiAccessError` (karyawan aktif, 403 "Karyawan tidak aktif atau tidak ditemukan."); kepemilikan dicek di model (`requirePendamping`): selain Pendamping header, termasuk Admin, mendapat 422 "Relokasi tidak ditemukan." (aksi) atau 404 (detail).

### BR-002 — Gudang asal dan tujuan
- Harus berbeda: "Gudang tujuan harus berbeda dari gudang asal." (validasi `different` di controller dan cek di model).
- `findGudang`: bertipe `gudang`, `status_aktif = '1'`, milik company, dan (untuk admin terbatas cabang) berada di cabang admin; kalau tidak → "Gudang asal tidak ditemukan atau tidak aktif." / "Gudang tujuan tidak ditemukan atau tidak aktif." Tipe `ruangan` ditolak dengan pesan yang sama.
- Daftar `options.gudang` memuat gudang aktif (urut nama) dengan `jumlah_asset_tersedia`; gudang tanpa aset tetap tercantum.

### BR-003 — PIC Pendamping wajib dan menjadi satu-satunya penerima hak akses
`id_asset_pendamping_m` wajib (controller: "PIC Pendamping wajib dipilih."); harus ada di master, `flag_aktif = '1'`, dan karyawannya aktif (`AssetPendamping_m::findAktif`), kalau tidak → "PIC Pendamping wajib dipilih dari daftar pendamping aktif." Nilai disimpan sebagai snapshot (`id_asset_pendamping_m`, `id_karyawan_pendamping`, `nama_pendamping`, `nik_pendamping`). **Hak akses dan notifikasi memakai `id_karyawan_pendamping` header saja.** Daftar `options.pendamping` hanya memuat Pendamping yang karyawannya aktif.

### BR-004 — Aset yang dapat direlokasi
`gudangAssets`: `asset_data` dengan `pemegang_asset = gudang`, **`status_asset = tersedia`**, `id_asset_lokasi_m` = gudang asal, `tgl_delete` kosong, dan (admin terbatas) `id_cabang` aset di cabang admin; dikunci `FOR UPDATE` saat buat. Pelanggaran → "Aset {id} tidak berstatus tersedia di gudang asal." Wajib minimal satu aset dan tanpa duplikat: "Pilih minimal satu aset yang akan direlokasi." / "Aset yang dipilih tidak boleh duplikat." Aset yang sudah ada di relokasi gudang aktif lain sudah berstatus `dalam_relokasi`, sehingga ditolak oleh pesan status di atas (pesan "…sudah ada pada relokasi gudang aktif lain." hanya tercapai pada data tidak konsisten; INC-06). Beberapa relokasi aktif dari gudang yang sama diperbolehkan selama asetnya berbeda.

### BR-005 — Aset terkunci sejak relokasi dibuat; item = satu aset utuh dengan snapshot
`store` mengubah **seluruh** aset terpilih menjadi `dalam_relokasi` (`tgl_update`, `user_update` = admin) dalam transaksi yang sama dengan insert header dan item; **tanpa baris `asset_trx_log`** (RISK-014). `insertItems`: tiap aset menjadi satu baris dengan `nama_asset`, `deskripsi_asset`, `kategori_asset`, `status_item_ambil = status_item_serah = belum_dicek`, `ket_rusak_ambil = ket_rusak_serah = ''`, `tgl_ditarik = NULL`.

### BR-006 — Jadwal pengambilan
`tgl_pengambilan` wajib (`Y-m-d`); `jam_pengambilan` **opsional** (`H:i`; kosong → disimpan `00:00:00` dan dibaca `null`); `keterangan_pengambilan` opsional ≤255. Pesan: "Tanggal pengambilan wajib diisi.", "Format tanggal pengambilan harus YYYY-MM-DD.", "Format jam pengambilan harus HH:mm.", "Keterangan pengambilan maksimal 255 karakter." API **tidak** membatasi tanggal lampau (RISK-007); picker mobile membatasi tanggal minimal hari ini. Tidak ada ubah jadwal.

### BR-007 — Checklist ambil (Pendamping)
- Hanya Pendamping header: selain itu "Relokasi tidak ditemukan."; status harus `menunggu_pengambilan` → "Pengambilan hanya dapat dilakukan saat menunggu pengambilan." (sekali saja).
- Checklist **semua** item wajib (`normalizeChecklist`): "Checklist kondisi aset wajib diisi." (kosong), "Kondisi setiap aset wajib diisi." (kurang), "Aset pada checklist tidak boleh duplikat.", "Aset pada checklist tidak termasuk relokasi ini atau sudah dilepas." (id asing), "Kondisi aset harus normal, rusak, atau hilang."; `rusak` wajib keterangan ≤255 ("Keterangan kerusakan wajib diisi." / "Keterangan kerusakan maksimal 255 karakter."); `normal` dan `hilang` menyimpan keterangan `''`.
- Aset harus masih `dalam_relokasi`, `pemegang_asset = gudang`, di gudang asal (`assertAssetsHeld`): "Status aset {nama} sudah berubah atau tidak lagi dalam relokasi."
- Efek: `status_item_ambil`/`ket_rusak_ambil` per item; item `hilang` langsung dilepas (BR-010); header `tgl_ambil`, `user_ambil`. Aset normal/rusak **tetap** `dalam_relokasi` di gudang asal.
- Status: ada item tersisa → `menunggu_serah_tujuan`; semua item hilang → `selesai` + `tgl_selesai` (tanpa `user_approval`). Tidak ada baris log untuk aset normal/rusak pada langkah ini.

### BR-008 — Checklist serah (Pendamping)
- Hanya Pendamping header; status `menunggu_serah_tujuan` → "Serah hanya dapat dilakukan saat menunggu serah di gudang tujuan." (sekali saja).
- Checklist wajib untuk **semua item yang belum dilepas** (`tgl_ditarik` kosong); item yang sudah dilepas ditolak sebagai id asing. Aturan nilai dan keterangan sama dengan BR-007. Nilai `hilang` pada serah **tidak** melepas aset saat itu; aset baru dicatat hilang saat approve.
- Efek: `status_item_serah`/`ket_rusak_serah`; header → `menunggu_rekonsiliasi`, `tgl_serah`, `user_serah`. Aset **tidak** berubah.

### BR-009 — Approve mengikuti checklist serah
- Admin; status `menunggu_rekonsiliasi` → "Approve hanya dapat dilakukan saat menunggu rekonsiliasi."; semua item belum dilepas wajib sudah dinilai serah → "Checklist serah belum lengkap."; aset harus masih `dalam_relokasi` di gudang asal (`assertAssetsHeld`).
- Tanpa body: tidak ada pilihan gudang. Per item belum dilepas: `normal` → `tersedia`, `rusak` → `rusak` dengan `ket_rusak = ket_rusak_serah`, `hilang` → dicatat hilang (BR-010). Aset normal/rusak diarahkan ke `id_asset_lokasi_m_tujuan` header.
- Seluruh approve dalam satu transaksi (`test_approve_rolls_back_fully_when_a_later_item_fails`). Header: `selesai`, `user_approval`, `tgl_approval`, `tgl_selesai`.
- CATATAN: Approve **tidak memvalidasi ulang** gudang tujuan (aktif/tipe/cabang admin): RISK-005.

### BR-010 — Aset hilang
`markHilang` (dipakai saat ambil dan saat approve) memakai `lostAssetFields`: `status_asset = hilang`, `pemegang_asset = gudang`, `id_pemegang_asset = ''`, `id_asset_lokasi_m = NULL`, `tgl_dialokasikan = '0000-00-00'`, `ket_hilang = "Hilang pada transaksi relokasi gudang no {no_trx}"`; item `tgl_ditarik` = sekarang; satu baris `asset_trx_log` (`kondisi_akhir = hilang`). **`id_cabang` aset tidak diubah** (RISK-008). Aset hilang bukan stok gudang (status `hilang`).

### BR-011 — Perbedaan checklist hanya informasi
`isBeda(item)`: item belum dilepas, kedua checklist `normal`/`rusak`/`hilang`, nilai tidak sama. `ada_perbedaan` pada detail = ada minimal satu item beda. Perbedaan **tidak** memblokir approve.

### BR-012 — Efek ke `asset_data` dan cabang
Lihat §22. Aset normal/rusak pada approve: `pemegang_asset = gudang`, `id_pemegang_asset = ''`, `id_asset_lokasi_m` = gudang tujuan, `tgl_dialokasikan = '0000-00-00'`, dan **`id_cabang` = `asset_lokasi_m.id_cabang` gudang tujuan bila tidak kosong** (tidak diubah bila kosong). Bila kedua gudang berada di cabang yang sama nilainya tetap sama (`test_approve_keeps_cabang_when_warehouses_share_the_branch`).

### BR-013 — Relokasi aktif mengunci aset di flow lain (dua arah)
- **Arah 1** (relokasi gudang menolak aset di flow lain, hanya saat **buat**): `assertNoCrossFlow` memeriksa relokasi ruangan, penarikan ruangan, retur ruangan, penambahan aset ruangan (request), upgrade ruangan, kerusakan ruangan, dan pemeliharaan ruangan aktif → "Satu atau beberapa aset sedang diproses pada relokasi ruangan." / "…penarikan ruangan." / "…retur ruangan." / "…penambahan aset ruangan." / "…upgrade ruangan." / "…laporan kerusakan ruangan." / "…pemeliharaan ruangan."
- **Arah 2** (flow ruangan menolak aset yang sedang direlokasi gudang): `AssetRelokasiGudang_m::hasActiveRelokasiGudangAsset` / `activeAssetIds` dipanggil oleh **enam** flow: Relokasi Ruangan, Penarikan, Retur ("Satu atau beberapa aset sedang diproses pada relokasi gudang."), Kerusakan, Upgrade, Pemeliharaan ("Aset sedang dalam proses relokasi gudang."), dan oleh daftar pilihan flow-flow itu agar aset tidak ditawarkan.
- Status aktif = semua selain `selesai`; `selesai` melepas kunci. Item yang sudah dilepas karena hilang (`tgl_ditarik` terisi) tidak lagi mengunci.
- Flow **gudang** lain (pemeliharaan gudang, perbaikan, klaim garansi, disposal) tidak memanggil kunci ini; keterpisahannya bergantung pada **status aset** (aset `dalam_relokasi` tidak `tersedia`, dan relokasi hanya menerima `tersedia`).

### BR-014 — Tanpa batal, tolak, ganti Pendamping, ubah jadwal; Pendamping aktif tidak dapat dinonaktifkan
`AssetPendamping_m::setAktif` menolak menonaktifkan Pendamping yang masih memegang relokasi gudang berstatus selain `selesai` ("Pendamping masih menjadi PIC pemeliharaan gudang yang berjalan. Ganti PIC terlebih dahulu."; INC-03). Route `batal`, `tolak`, `pendamping`, `konfirmasi-ambil` tidak ada (`test_routes_are_registered_with_expected_handlers`).

### BR-015 — Transaksi, lock, dan penomoran
Semua tulis di `DB::transaction` (retry 3) dengan `lockCompany`. Header dan item: `id_company + YYYYMM + 3 digit` (tabel terpisah); `no_trx = GDG-01-YYYYMMNNN` (unik per company, indeks `uq_relokasi_gdg_company_no_trx`); log dan notifikasi 5 digit. Kapasitas 3 digit/bulan/company (`ensureSequenceCapacity`); item memakan satu nomor per aset.

### BR-016 — Status tak dikenal dibaca `menunggu_pengambilan`
`statusOf` memakai `RelokasiGudangStatus::tryFrom(...) ?? MENUNGGU_PENGAMBILAN`.

### BR-017 — Aset terhapus dan cabang admin
Transaksi yang **seluruh** asetnya terhapus (`tgl_delete` terisi) disembunyikan dari list, detail, kunci, dan hitungan (`transaksiPunyaAsetAktif`); item yang asetnya terhapus tidak dimuat. Admin terbatas cabang hanya melihat transaksi yang seluruh asetnya berada di cabangnya; transaksi lain memberi `dapat_diproses = false` atau dianggap tidak ditemukan (`pastikanBolehMutasi`).

### BR-018 — Notifikasi best-effort
Dikirim sesudah commit oleh controller (`AssetNotification::send` menelan semua exception ke log). Penerima: Pendamping snapshot header dan semua admin. Lihat §34.

### BR-019 — Tabel belum ada tidak menjatuhkan ringkasan
Jalur ringkasan dan kunci (`getPendingForPic`, `getPendingForAdmin`, `countPendingForAdmin`, `countByTabForPic`, `sumberTugas`, `activeAssetIds`, `hasActivePic`) memeriksa `relokasiTablesExist()` (memo per koneksi) dan mengembalikan `[]`/`0`/`null`/`false` bila tabel belum ada (`test_lock_checks_are_safe_before_the_tables_exist`, `test_pendamping_task_sources_are_safe_before_the_tables_exist`).

### BR-020 — Log aset
`asset_trx_log` ditulis hanya untuk aset hilang (ambil atau approve) dan untuk aset normal/rusak saat approve: `jenis_log = relokasi_gudang`, `posisi_awal = posisi_akhir = gudang`, `id_pemegang`/`nama_pemegang` kosong. Pembuatan relokasi dan checklist ambil/serah untuk aset normal/rusak tidak menulis log.

---

## 10. Business Flow

```text
1. Admin: menu Relokasi (Kelola Aset) -> tab Gudang -> (+) -> segmen Gudang (Untuk: Ruangan | Gudang)
   -> Pilih Gudang Asal -> centang Aset (tersedia) -> Pilih Gudang Tujuan -> Pilih PIC Pendamping
   -> Jadwal Pengambilan (tanggal wajib, jam opsional, keterangan opsional) -> Catatan -> Simpan dan Jadwalkan
                                          [menunggu_pengambilan · semua aset dalam_relokasi · notif Pendamping]
2. Pendamping: kartu "Ambil Aset" / Tugas Saya / notifikasi -> Detail
   -> tiap aset Normal / Rusak (+ keterangan) / Hilang -> Kirim Hasil Ambil
        aset Hilang dilepas saat itu juga (status hilang)
                                          [menunggu_serah_tujuan · notif Admin]   atau  [selesai bila semua hilang]
3. Pendamping (di gudang tujuan): kartu "Serah ke Tujuan" -> Detail
   -> tiap aset yang belum dilepas Normal / Rusak (+ keterangan) / Hilang -> Kirim Hasil Serah
                                          [menunggu_rekonsiliasi · notif Admin]
4. Admin: Detail (perbedaan ditandai "Kondisi berbeda", hanya informasi)
   -> Setujui (dialog konfirmasi, tanpa pilihan gudang)
        normal -> tersedia @gudang tujuan;  rusak -> rusak @gudang tujuan;  hilang -> hilang
                                          [selesai · asset_trx_log · notif Pendamping]
```

---

## 11. Flow Berdasarkan Role

### 11.1 Admin Asset
1. Beranda Aset → grup **Kelola Aset** → menu **Relokasi** (badge = `ruangan_relokasi_perlu_proses` + `gudang_relokasi_perlu_proses`) → halaman gabungan, tab **Gudang** (badge tab = `gudang_relokasi_perlu_proses`); atau panel **Relokasi Gudang** pada beranda admin (3 teratas yang menunggu rekonsiliasi; **Lihat semua** membuka halaman gabungan tab **Gudang**).
2. **+** (satu tombol di halaman gabungan) → form dengan segmen **Untuk: Ruangan | Gudang**; pilih **Gudang** (segmen awal mengikuti tab aktif): gudang asal, aset, gudang tujuan, PIC Pendamping, jadwal pengambilan, catatan → **Simpan dan Jadwalkan**. Setelah sukses kembali ke halaman gabungan; kedua daftar dan badge dimuat ulang.
3. Detail: **Setujui** saat `menunggu_rekonsiliasi`. Pada status lain admin hanya melihat.

### 11.2 PIC Pendamping
1. Kartu **Ambil Aset** atau **Serah ke Tujuan** pada "Perlu tindakan" beranda Aset (maks 20), tab **Jadwal** pada **Tugas Saya** (kategori **Relokasi**), atau notifikasi.
2. Detail → tiap aset **Normal/Rusak/Hilang** → **Kirim Hasil Ambil** (di gudang asal), lalu **Kirim Hasil Serah** (di gudang tujuan).

### 11.3 Approver
Tidak ada approver terpisah: **Admin** melakukan approve.

### 11.4 System
Snapshot aset, gudang, dan Pendamping, cek lintas flow, kunci aset, update aset dan log, notifikasi, ringkasan beranda.

---

## 12. Flow Diagram

```mermaid
flowchart TD
    A[Admin pilih gudang asal, aset tersedia, gudang tujuan, Pendamping, jadwal] --> B{Validasi}
    B -->|Gagal| X[Pesan error 422]
    B -->|OK| C[menunggu_pengambilan, semua aset dalam_relokasi, notif Pendamping]
    C --> D[Pendamping checklist ambil: semua aset]
    D --> E{Ada aset hilang}
    E -->|Ya| H[Aset hilang dilepas: status hilang, tgl_ditarik]
    E -->|Tidak| F
    H --> F{Masih ada aset tersisa}
    F -->|Tidak, semua hilang| Z[selesai tanpa serah dan approve, notif Admin]
    F -->|Ya| G[menunggu_serah_tujuan, notif Admin]
    G --> I[Pendamping checklist serah: aset yang belum dilepas]
    I --> J[menunggu_rekonsiliasi, notif Admin]
    J --> K[Admin setujui]
    K --> L{Kondisi serah per aset}
    L -->|normal| M[tersedia di gudang tujuan]
    L -->|rusak| N[rusak di gudang tujuan, ket_rusak serah]
    L -->|hilang| O[hilang tanpa lokasi]
    M --> S[selesai, notif Pendamping]
    N --> S
    O --> S
```

---

## 13. Sequence Diagram

```mermaid
sequenceDiagram
    actor A as Admin
    actor P as PIC Pendamping
    participant M as Mobile
    participant CA as AssetAdminRelokasiGudang_c
    participant CP as AssetKaryawanRelokasiGudang_c
    participant R as AssetRelokasiGudang_m
    participant DB
    participant N as AssetNotification

    A->>M: Pilih gudang asal, aset, gudang tujuan, Pendamping, jadwal, Simpan dan Jadwalkan
    M->>CA: POST /asset/relokasi-gudang
    CA->>R: store()
    R->>DB: lock company, admin, gudang aktif, Pendamping aktif, aset tersedia FOR UPDATE, cek relokasi aktif dan flow ruangan
    R->>DB: INSERT header menunggu_pengambilan + item belum_dicek, UPDATE aset dalam_relokasi
    CA->>N: relokasi_gudang.diajukan (Pendamping)
    P->>M: Checklist ambil semua aset, Kirim Hasil Ambil
    M->>CP: POST /asset/karyawan/relokasi-gudang/{id}/ambil
    CP->>R: ambil()
    R->>DB: UPDATE item status_item_ambil, aset hilang dilepas + log, header menunggu_serah_tujuan (atau selesai)
    CP->>N: relokasi_gudang.diambil (Admin) / selesai_hilang (Admin)
    P->>M: Checklist serah aset tersisa, Kirim Hasil Serah
    M->>CP: POST /asset/karyawan/relokasi-gudang/{id}/serah
    CP->>R: serah()
    R->>DB: UPDATE item status_item_serah, header menunggu_rekonsiliasi
    CP->>N: relokasi_gudang.diserahkan (Admin)
    A->>M: Setujui
    M->>CA: POST /asset/relokasi-gudang/{id}/approve
    CA->>R: approve()
    R->>DB: UPDATE asset_data (tersedia / rusak @tujuan, atau hilang), INSERT asset_trx_log, header selesai
    CA->>N: relokasi_gudang.selesai (Pendamping)
```

---

## 14. Status Transaksi

Enum PHP `App\Models\Asset\RelokasiGudangStatus` (kolom `status_approval`; enum DB `status_relokasi_gudang`, **4 nilai**). Tidak ada `draft`, `ditolak`, `dibatalkan`, maupun status legacy.

| Status | Label API | Tab | Arti | Aksi berikutnya |
|---|---|---|---|---|
| `menunggu_pengambilan` | Menunggu Pengambilan | berjalan | Transaksi dibuat; aset sudah `dalam_relokasi`; Pendamping belum mengisi checklist ambil | Pendamping: ambil |
| `menunggu_serah_tujuan` | Menunggu Serah di Gudang Tujuan | berjalan | Checklist ambil masuk; aset di tangan Pendamping | Pendamping: serah |
| `menunggu_rekonsiliasi` | Menunggu Rekonsiliasi | berjalan | Checklist serah masuk; Admin meninjau | Admin: approve |
| `selesai` | Selesai | selesai | Approve, atau semua aset hilang saat ambil | – |

Label mobile (kunci `status_*` di `asset.json`) berbeda untuk `menunggu_serah_tujuan`: "Menunggu Serah ke Tujuan" (INC-05).

Status item: `status_item_ambil`, `status_item_serah` ∈ `belum_dicek` → `normal`/`rusak`/`hilang`. Status aset: lihat §22.

---

## 15. State Transition

```mermaid
stateDiagram-v2
    [*] --> menunggu_pengambilan: Buat relokasi (Admin), aset dalam_relokasi
    menunggu_pengambilan --> menunggu_serah_tujuan: Checklist ambil (Pendamping), masih ada aset tersisa
    menunggu_pengambilan --> selesai: Checklist ambil, semua aset hilang
    menunggu_serah_tujuan --> menunggu_rekonsiliasi: Checklist serah (Pendamping)
    menunggu_rekonsiliasi --> selesai: Approve (Admin)
    selesai --> [*]
```

| Status Awal | Action | Status Akhir | Actor |
|---|---|---|---|
| – | Buat relokasi | menunggu_pengambilan | Admin |
| menunggu_pengambilan | Checklist ambil (ada item tersisa) | menunggu_serah_tujuan | Pendamping |
| menunggu_pengambilan | Checklist ambil (semua item hilang) | selesai | Pendamping |
| menunggu_serah_tujuan | Checklist serah | menunggu_rekonsiliasi | Pendamping |
| menunggu_rekonsiliasi | Approve | selesai | Admin |

Status `asset_data`:

| Aset | Dari | Ke | Trigger |
|---|---|---|---|
| Semua aset terpilih | `tersedia` @gudang asal | `dalam_relokasi` (lokasi dan pemegang tidak berubah) | Buat relokasi |
| Aset hilang menurut checklist ambil | `dalam_relokasi` | `hilang` (pemegang `gudang`, tanpa lokasi) | Checklist ambil |
| Aset normal (checklist serah) | `dalam_relokasi` | `tersedia` @gudang tujuan | Approve |
| Aset rusak (checklist serah) | `dalam_relokasi` | `rusak` @gudang tujuan | Approve |
| Aset hilang (checklist serah) | `dalam_relokasi` | `hilang` (pemegang `gudang`, tanpa lokasi) | Approve |

---

## 16. Struktur Database

Dua tabel baru (DBML `[NEW GDG-01]`, SQL manual), satu nilai enum baru pada tabel log, dan satu kolom dari fitur lain.

| Tabel | Fungsi | Status |
|---|---|---|
| `asset_trx_relokasi_gudang` | Header relokasi (gudang asal/tujuan, Pendamping, jadwal, status, jejak waktu) | Baru; SQL belum dijalankan |
| `asset_trx_relokasi_gudang_item` | Satu baris = satu aset utuh (snapshot, checklist ambil/serah, `tgl_ditarik`) | Baru; SQL belum dijalankan |
| `asset_trx_log` | Kolom `jenis_log` mendapat nilai `relokasi_gudang` | Diubah lewat SQL kedua; belum dijalankan |
| `asset_data` | Status, lokasi, pemegang, `id_cabang` aset berubah (§22) | Ada; `id_cabang` berasal dari `sql-id-cabang-asset.sql` |
| `asset_lokasi_m`, `asset_pendamping_m`, `asset_trx_relokasi_ruangan` | Dirujuk (FK atau guard SQL) | Ada |

### 16.1 Prasyarat dan urutan SQL (belum dijalankan)

| Urutan | File | Isi | Catatan |
|---|---|---|---|
| 0 | `sql-id-cabang-asset.sql` | Kolom `asset_data.id_cabang` dan backfill | Dependensi fitur lain; header file menyatakan belum dijalankan |
| 1 | `sql-gdg01-relokasi-gudang.sql` | Guard, `CREATE TABLE IF NOT EXISTS` header dan item, verifikasi `SHOW CREATE TABLE`, rollback (DROP item lalu header) terkomentar | Guard: tabel baru harus belum ada (0), tabel referensi harus 4 (`asset_lokasi_m`, `asset_pendamping_m`, `asset_data`, `asset_trx_relokasi_ruangan`), nilai `dalam_relokasi` pada `status_asset` harus ada |
| 2 | `sql-gdg01-jenis-log-relokasi-gudang.sql` | `ALTER TABLE asset_trx_log MODIFY COLUMN jenis_log` lewat `PREPARE` dinamis dari `information_schema`, menambah `relokasi_gudang` | Guard: kolom bertipe enum NOT NULL, nilai belum ada. ALTER bersifat auto-commit dan membangun ulang tabel log: jalankan di luar jam sibuk. Versi statis dan rollback dinamis terkomentar |
| 3 | Deploy API | Kode memakai tabel dan nilai enum baru | Bila API lebih dulu dari SQL kedua: approve dan checklist ambil dengan aset hilang gagal (nilai enum tak dikenal; pada mode strict menjadi 500). Bila tabel belum ada, jalur ringkasan dan kunci tetap aman (BR-019), tetapi fitur utama tidak berfungsi |

Guard SQL berhenti bila kondisi tidak terpenuhi. Pernyataan `MODIFY COLUMN` pada SQL kedua hanya menegaskan `NOT NULL`; atribut kolom lain (DEFAULT, COMMENT, charset) tidak ikut dibawa (RISK-006).

---

## 17. Relasi Database

```mermaid
erDiagram
    asset_lokasi_m ||--o{ asset_trx_relokasi_gudang : "asal"
    asset_lokasi_m ||--o{ asset_trx_relokasi_gudang : "tujuan"
    asset_pendamping_m ||--o{ asset_trx_relokasi_gudang : "dipilih"
    asset_trx_relokasi_gudang ||--|{ asset_trx_relokasi_gudang_item : "memiliki"
    asset_data ||--o{ asset_trx_relokasi_gudang_item : "direlokasi"
    asset_data ||--o{ asset_trx_log : "dicatat"
    asset_trx_relokasi_gudang {
        varchar id_asset_trx_relokasi_gudang PK
        varchar no_trx
        varchar id_asset_lokasi_m_asal FK
        varchar id_asset_lokasi_m_tujuan FK
        varchar id_asset_pendamping_m FK
        varchar id_karyawan_pendamping
        enum status_approval
    }
    asset_trx_relokasi_gudang_item {
        varchar id_asset_trx_relokasi_gudang_item PK
        varchar id_asset_trx_relokasi_gudang FK
        varchar id_asset_data FK
        enum status_item_ambil
        enum status_item_serah
        datetime tgl_ditarik
    }
```

FK di SQL: `fk_atrg_lokasi_asal`, `fk_atrg_lokasi_tujuan`, `fk_atrg_pendamping_m`, `fk_atrgi_relokasi_gudang`, `fk_atrgi_asset_data`. Header dan item dihubungkan lewat `id_asset_trx_relokasi_gudang`; item ke aset lewat `id_asset_data`. Log aset merujuk transaksi lewat `nama_tabel_transaksi = asset_trx_relokasi_gudang`.

---

## 18. Data Dictionary

### 18.1 `asset_trx_relokasi_gudang` (header)

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id_asset_trx_relokasi_gudang` | varchar PK | `id_company + YYYYMM + 3 digit` |
| `no_trx` | varchar | `GDG-01-YYYYMMNNN`; unik per company |
| `id_asset_lokasi_m_asal`, `nama_gudang_asal`, `nama_cabang_asal` | varchar | Gudang asal dan snapshot nama |
| `id_asset_lokasi_m_tujuan`, `nama_gudang_tujuan`, `nama_cabang_tujuan` | varchar | Gudang tujuan dan snapshot nama |
| `id_asset_pendamping_m` | varchar | Master Pendamping yang dipilih |
| `id_karyawan_pendamping` | varchar(150) NOT NULL default `''` | **Kunci hak akses sisi Pendamping** |
| `nama_pendamping`, `nik_pendamping` | varchar | Snapshot |
| `keterangan` | text | Catatan Admin (opsional) |
| `id_karyawan`, `nik_karyawan`, `nama_karyawan` | varchar | Admin/HR pembuat |
| `tgl_pengajuan` | datetime | Waktu dibuat |
| `tgl_pengambilan`, `jam_pengambilan`, `keterangan_pengambilan` | date, time, varchar(255) | Jadwal; jam kosong disimpan `00:00:00` |
| `status_approval` | enum `status_relokasi_gudang` | 4 nilai (§14) |
| `tgl_ambil`, `user_ambil` | datetime, varchar | Checklist ambil (`user_ambil` = "NIK - Nama") |
| `tgl_serah`, `user_serah` | datetime, varchar | Checklist serah |
| `user_approval`, `tgl_approval` | varchar, datetime | Approve Admin; kosong bila selesai karena semua hilang |
| `tgl_selesai` | datetime | Waktu selesai |
| `id_company`, `tgl_input`, `user_input`, `tgl_update`, `user_update` | | Audit baris |

### 18.2 `asset_trx_relokasi_gudang_item`

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id_asset_trx_relokasi_gudang_item` | varchar PK | `id_company + YYYYMM + 3 digit` |
| `id_asset_trx_relokasi_gudang` | varchar FK | Header |
| `id_asset_data` | varchar FK | Aset utuh |
| `nama_asset`, `deskripsi_asset`, `kategori_asset` | varchar | Snapshot |
| `status_item_ambil`, `status_item_serah` | enum `kondisi_item_relokasi` (nilai `normal`, `rusak`, `belum_dicek`, `hilang`) | Default kolom NULL; API mengisi `belum_dicek` saat membuat item |
| `ket_rusak_ambil`, `ket_rusak_serah` | varchar | Keterangan bila rusak, selain itu `''` |
| `tgl_ditarik` | datetime NULL | Terisi bila aset dilepas karena hilang saat ambil |
| `id_company`, `tgl_input`, `user_input` | | Audit baris |

Tidak ada kolom lokasi gudang per item (berbeda dengan relokasi ruangan): seluruh aset menuju gudang tujuan header.

### 18.3 Enum

| Enum | Nilai |
|---|---|
| `status_relokasi_gudang` | `menunggu_pengambilan`, `menunggu_serah_tujuan`, `menunggu_rekonsiliasi`, `selesai` |
| `kondisi_item_relokasi` (dipakai bersama relokasi ruangan) | `normal`, `rusak`, `belum_dicek`, `hilang` |
| `asset_trx_log.jenis_log` | ditambah `relokasi_gudang` |

---

## 19. Index dan Constraint

| Tabel | Index | Kolom | Fungsi |
|---|---|---|---|
| header | `uq_relokasi_gdg_company_no_trx` UNIQUE | `id_company, no_trx` | Mencegah nomor ganda |
| header | `atrg_admin_list_idx` | `id_company, status_approval, tgl_input` | Daftar admin |
| header | `atrg_pendamping_idx` | `id_company, id_karyawan_pendamping, status_approval` | Daftar dan ringkasan Pendamping |
| header | `atrg_lokasi_asal_idx`, `atrg_lokasi_tujuan_idx`, `atrg_pendamping_m_idx` | kolom FK | Pendukung FK |
| item | `atrgi_trx_asset_uq` UNIQUE | `id_asset_trx_relokasi_gudang, id_asset_data` | Satu aset satu kali per transaksi |
| item | `atrgi_asset_idx` | `id_asset_data, id_company` | Cek kunci lintas flow |

Tidak ada UNIQUE yang mencegah satu aset muncul di dua relokasi aktif; pencegahannya adalah status `dalam_relokasi` pada `asset_data` di dalam transaksi dengan `FOR UPDATE` (§21).

---

## 20. Backend Architecture

| Lapisan | File | Peran |
|---|---|---|
| Route | `API/routes/modules/asset/RouteAsset.php` | Grup admin `relokasi-gudang` (baris 96–102) dan grup Pendamping di bawah `karyawan` (baris 341–346); middleware `localization`, `jwt.api`, `jwt.ctx` |
| Controller admin | `API/app/Http/Controllers/Asset/Admin/AssetAdminRelokasiGudang_c.php` | `accessError` dulu, lalu validasi, panggil model, kirim notifikasi sesudah commit |
| Controller Pendamping | `API/app/Http/Controllers/Asset/Karyawan/AssetKaryawanRelokasiGudang_c.php` | `relokasiAccessError` (karyawan aktif), validasi checklist, notifikasi |
| Model | `API/app/Models/Asset/AssetRelokasiGudang_m.php` (1326 baris) | Seluruh logika: opsi, daftar, detail, store, ambil, serah, approve, kunci, ringkasan |
| Enum status | `API/app/Models/Asset/RelokasiGudangStatus.php` | 4 status, label, tab, `isFinal` |
| Notifikasi | `API/app/Support/Asset/AssetNotification.php` | 5 event, penerima, penggantian placeholder |
| Pihak lain | `AssetRelokasiRuangan_m`, `AssetReturRuangan_m`, `AssetKerusakanRuangan_m`, `AssetPemeliharaanRuangan_m`, `AssetUpgradeRuangan_m`, `AssetPenarikanRuangan_m`, `AssetPendamping_m`, `AssetAdmin_m`, `AssetTugasPic_m`, `AssetKaryawanPic_c`, `AssetHilangGudang_m`, `AssetRusakGudang_m` | Kunci lintas flow, ringkasan, daftar aset hilang/rusak |
| Test | `API/tests/Asset/AssetRelokasiGudangTest.php` + `RelokasiGudangLockSchema.php` | 26 test |

---

## 21. Backend Logic

### 21.1 `store` (buat relokasi)
1. `requireAdmin`; validasi gudang berbeda; `lockCompany`.
2. `findGudang` asal dan tujuan (aktif, bertipe gudang, dalam cabang admin); `findAktif` Pendamping.
3. `resolveAssets`: aset `tersedia` pemegang gudang di gudang asal, `FOR UPDATE`, tanpa duplikat; `assertNoCrossFlow` ke tujuh flow ruangan.
4. Cek kapasitas nomor (`ensureSequenceCapacity`); buat `no_trx`.
5. Insert header (`menunggu_pengambilan`), `insertItems` (snapshot), update seluruh aset ke `dalam_relokasi`. Semua dalam `DB::transaction` (retry 3).
6. Controller mengirim notifikasi `diajukan` sesudah commit.

### 21.2 `ambil`
`lockHeader` → `requirePendamping` → status `menunggu_pengambilan` → `normalizeChecklist` (semua item) → `assertAssetsHeld` → simpan checklist per item → item hilang: `markHilang` + `tgl_ditarik` + log → bila item tersisa, header `menunggu_serah_tujuan` (`tgl_ambil`, `user_ambil`), bila tidak, `selesai` + `tgl_selesai`.

### 21.3 `serah`
`lockHeader` → `requirePendamping` → status `menunggu_serah_tujuan` → `normalizeChecklist` hanya untuk item belum dilepas → simpan → header `menunggu_rekonsiliasi` (`tgl_serah`, `user_serah`). Aset tidak berubah.

### 21.4 `approve`
`lockHeader` (cek status), `lockItems` (item belum dilepas), pastikan semua `status_item_serah` terisi, `lockAssets` + `assertAssetsHeld`, cari `id_cabang` gudang tujuan, lalu per item: `normal` → `tersedia`, `rusak` → `rusak`, `hilang` → `markHilang`; tulis log; header `selesai`. Satu transaksi; kegagalan satu item membatalkan semuanya.

### 21.5 Membaca
- `getOptions`: gudang aktif (`jumlah_asset_tersedia`) dan Pendamping aktif.
- `getGudangAssets`: aset tersedia di satu gudang asal.
- `getPage`: filter status, `q` (no trx, nama gudang, nama Pendamping, nama aset), `limit` ≤ 50, `offset`; urut terbaru; untuk Pendamping hanya transaksinya sendiri.
- `getDetail`: header + `items` + `aksi` + `jejak` + `ada_perbedaan` + `dapat_diproses`; Pendamping non-pemilik mendapat null (404).
- Ringkasan: `getPendingForAdmin` (3 teratas, tertua dahulu), `countPendingForAdmin`, `getPendingForPic` (maks 20), `countByTabForPic`, `sumberTugas`.

### 21.6 Aksi yang tersedia (`buildAksi`)
| Aksi | Syarat |
|---|---|
| `approve` | Status `menunggu_rekonsiliasi` (admin) |
| `ambil` | Status `menunggu_pengambilan` dan pemanggil Pendamping header |
| `serah` | Status `menunggu_serah_tujuan` dan pemanggil Pendamping header |

---

## 22. Dampak ke `asset_data`

| Momen | Kolom berubah |
|---|---|
| Buat relokasi | `status_asset = dalam_relokasi`, `tgl_update`, `user_update` |
| Aset hilang (ambil atau approve) | `status_asset = hilang`, `pemegang_asset = gudang`, `id_pemegang_asset = ''`, `id_asset_lokasi_m = NULL`, `tgl_dialokasikan = '0000-00-00'`, `ket_hilang = "Hilang pada transaksi relokasi gudang no GDG-01-..."` ; `id_cabang` tetap |
| Approve, normal | `status_asset = tersedia`, `pemegang_asset = gudang`, `id_pemegang_asset = ''`, `id_asset_lokasi_m = tujuan`, `tgl_dialokasikan = '0000-00-00'`, `id_cabang = cabang gudang tujuan` (bila tidak kosong) |
| Approve, rusak | Sama dengan normal, tetapi `status_asset = rusak` dan `ket_rusak = ket_rusak_serah` |

Catatan: `tgl_dialokasikan = '0000-00-00'` memakai pola yang sama dengan pengembalian aset ke gudang di flow lain; pada MariaDB dengan `sql_mode` yang memuat `NO_ZERO_DATE` strict, nilai ini dapat ditolak (belum diuji di server; RISK-004). Aset yang dilepas karena hilang muncul pada daftar Aset Hilang gudang dengan sumber `relokasi_gudang`.

---

## 23. API Documentation

Base path admin `/asset/relokasi-gudang`, Pendamping `/asset/karyawan/relokasi-gudang`. Total **10 endpoint**.

| ID | Method | Path | Role | Fungsi |
|---|---|---|---|---|
| API-001 | GET | `/asset/relokasi-gudang/options` | Admin | Gudang aktif dan Pendamping aktif |
| API-002 | GET | `/asset/relokasi-gudang/aset-gudang?id_asset_lokasi_m=` | Admin | Aset tersedia di gudang asal |
| API-003 | GET | `/asset/relokasi-gudang?status=&q=&limit=&offset=` | Admin | Daftar relokasi |
| API-004 | POST | `/asset/relokasi-gudang` | Admin | Buat relokasi (201) |
| API-005 | GET | `/asset/relokasi-gudang/{id}` | Admin | Detail |
| API-006 | POST | `/asset/relokasi-gudang/{id}/approve` | Admin | Approve (tanpa body) |
| API-007 | GET | `/asset/karyawan/relokasi-gudang?status=&q=&limit=&offset=` | Pendamping | Daftar relokasi milik Pendamping |
| API-008 | GET | `/asset/karyawan/relokasi-gudang/{id}` | Pendamping | Detail |
| API-009 | POST | `/asset/karyawan/relokasi-gudang/{id}/ambil` | Pendamping | Checklist ambil |
| API-010 | POST | `/asset/karyawan/relokasi-gudang/{id}/serah` | Pendamping | Checklist serah |

Kunci aditif pada endpoint yang sudah ada:

| Endpoint | Kunci | Isi |
|---|---|---|
| `GET /asset/summary` (`AssetAdmin_m::getSummary`) | `gudang_relokasi_perlu_proses`, `gudang_relokasi_pending` | Jumlah `menunggu_rekonsiliasi` dan 3 teratas (`aksi = approve`, `dapat_diproses`) |
| `GET /asset/karyawan/pic/ringkasan` | `relokasi_gudang` | `jumlah` {`jadwal`, `proses`, `selesai`}, `perlu_tindakan` (maks 20, `aksi` ambil atau serah); ikut dihitung di `gabungan` |
| `GET /asset/karyawan/pic/tugas` | jenis `relokasi_gudang` | Kategori `relokasi` (relokasi ruangan + gudang); judul "Gudang Satu → Gudang Dua" |

Pemetaan tab Pendamping: ambil dan serah → `jadwal`; rekonsiliasi → `proses`; selesai → `selesai`. Urutan kunci pada respons Tugas Saya dikunci test: `pemeliharaan_gudang`, `pemeliharaan_ruangan`, `garansi`, `perbaikan`, `relokasi_gudang`, `gabungan`.

---

## 24. Detail API

### API-001 — Opsi
Respons: `gudang[]` {`id_asset_lokasi_m`, `nama_gudang`, `nama_cabang`, `jumlah_asset_tersedia`} (urut nama), `pendamping[]` {`id_asset_pendamping_m`, `id_karyawan`, `nik`, `nama_karyawan`}. Pesan sukses: "Opsi relokasi aset gudang berhasil ditemukan."

### API-002 — Aset gudang
Query `id_asset_lokasi_m` wajib ("Gudang asal wajib dipilih."; parameter tak valid: "Parameter aset gudang tidak valid."). Respons: array {`id_asset_data`, `nama_asset`, `deskripsi_asset`, `kategori_asset`}. Sukses: "Aset gudang berhasil ditemukan."

### API-003 / API-007 — Daftar
Query `status` (salah satu 4 status atau kosong; selain itu "Filter status relokasi tidak valid."), `q`, `limit` (maks 50: "Limit maksimal adalah 50 data."), `offset` ("Parameter daftar relokasi tidak valid."). Respons: `relokasis[]`, `filters[]` (4 status), `pagination` {`offset`, `next_offset`, `has_more`}. Setiap elemen memuat `id`, `no_trx`, `status`, `status_label`, `tab`, gudang asal/tujuan, Pendamping, jadwal, `jumlah_asset`, `peran` (`['pendamping']` atau `[]`), `aksi`, `dapat_diproses`. Sukses: "Data relokasi aset gudang berhasil ditemukan."

### API-004 — Buat
```http
POST /asset/relokasi-gudang
Content-Type: application/json
```
```json
{
  "id_asset_lokasi_m_asal": "GDG-1",
  "id_asset_lokasi_m_tujuan": "GDG-2",
  "id_asset_pendamping_m": "PND-1",
  "id_asset_data": ["AST-001", "AST-002"],
  "tgl_pengambilan": "2026-12-20",
  "jam_pengambilan": "09:30",
  "keterangan_pengambilan": "Ambil di gerbang.",
  "keterangan": "Pindah stok akhir tahun"
}
```
Aturan validasi: lihat §31. Respons 201 "Relokasi aset gudang berhasil diajukan." dengan `id`, `no_trx`, `status = menunggu_pengambilan`. Kegagalan sistem: 500 "Terjadi kesalahan saat menyimpan relokasi aset gudang."

### API-005 / API-008 — Detail
Memuat header, `items[]` {`id_asset_trx_relokasi_gudang_item`, `id_asset_data`, nama/deskripsi/kategori, `status_item_ambil`, `status_item_serah`, `ket_rusak_ambil`, `ket_rusak_serah`, `beda_kondisi`, `ditarik`, `tgl_ditarik`}, `ada_perbedaan`, `aksi` {`approve`, `ambil`, `serah`}, `jejak` {`pengajuan`, `ambil`, `serah`, `approval`}, `dapat_diproses`, `jumlah_asset`. Tidak ditemukan atau bukan milik Pendamping: 404 "Relokasi aset gudang tidak ditemukan." Sukses: "Detail relokasi aset gudang berhasil ditemukan."

### API-006 — Approve
Tanpa body. Sukses: "Relokasi aset gudang berhasil disetujui." Kegagalan bisnis 422 (lihat BR-009); sistem 500 "Terjadi kesalahan saat menyetujui relokasi aset gudang."

### API-009 / API-010 — Checklist
```json
{
  "items": [
    {"id_asset_trx_relokasi_gudang_item": "COMP202612001", "status_item": "normal"},
    {"id_asset_trx_relokasi_gudang_item": "COMP202612002", "status_item": "rusak", "ket_rusak": "Layar retak"},
    {"id_asset_trx_relokasi_gudang_item": "COMP202612003", "status_item": "hilang"}
  ]
}
```
Sukses: "Pengambilan aset berhasil dicatat." / "Penyerahan aset berhasil dicatat." Sistem 500: "Terjadi kesalahan saat mencatat pengambilan aset." / "…penyerahan aset." Pada ambil, aset hilang langsung dilepas; bila semua hilang, respons menunjukkan status `selesai`.

Urutan pemeriksaan: autentikasi → akses (admin atau karyawan aktif) → validasi bentuk request (422 "Data relokasi belum lengkap." / "Data checklist relokasi belum lengkap.") → aturan bisnis di model (422).

---

## 25. Mobile Architecture

| Lapisan | File | Peran |
|---|---|---|
| API service | `MOBILE/lib/Repository/Service/assetRelokasiGudangApi.dart` (`AssetRelokasiGudangApi`) | `getOptions`, `getWarehouseAssets`, `getAdminList`, `getPendampingList`, `store`, `getAdminDetail`, `getPendampingDetail`, `approve`, `pickup` (`/ambil`), `handover` (`/serah`); id di-encode dengan `Uri.encodeComponent` |
| Model | `MOBILE/lib/Repository/Model/Asset/mAssetRelokasiGudang.dart` | Status, opsi gudang dan Pendamping, item, aksi, record, halaman, request buat, request checklist, tugas ringkasan admin |
| BLoC | `MOBILE/lib/Bloc/Asset/AssetRelokasiGudangBloc.dart` | Mode `admin`/`pendamping`; 9 event: muat daftar, muat lagi, muat opsi, muat aset gudang, muat detail, simpan, approve, pickup, handover |
| UI | `MOBILE/lib/UI/Modul/Asset/Relokasi/Gudang/` | `HalamanAssetRelokasiGudang.dart` (daftar), `HalamanAssetRelokasiGudangDetail.dart` (detail dan checklist), `HalamanAssetRelokasiGudangForm.dart` (buat), `AssetRelokasiGudangWidgets.dart` |
| UI gabungan (v1.1) | `MOBILE/lib/UI/Modul/Asset/Relokasi/HalamanAssetAdminRelokasiGabungan.dart`, `MOBILE/lib/UI/Modul/Asset/Relokasi/HalamanAssetAdminAddRelokasiGabungan.dart`, `MOBILE/lib/UI/Modul/Asset/Shared/Widgets/AssetUntukSegmen.dart` | Halaman Relokasi dengan tab Ruangan dan Gudang serta satu tombol tambah; form tambah dengan segmen Untuk. `HalamanAssetRelokasiGudang` dan `HalamanAssetRelokasiGudangForm` (juga form ruangan) menerima parameter `tertanam` (tanpa AppBar sendiri) agar dapat ditanam di kedua halaman ini |
| Router dan navigasi | `MOBILE/lib/Setting/router.dart`, `MOBILE/lib/Bloc/NavigatorBloc.dart` | 5 konstanta rute; aksi navigasi yang menyegarkan beranda sesuai asal; v1.1: `NavigateToAssetAdminRelokasiGabungan(context, {tab})` dan `NavigateToAssetAdminAddRelokasi(context, {tab, dariGabungan})` menggantikan event `NavigateToAssetAdminRelokasiRuangan`/`…Gudang` dan `NavigateToAssetAdminAddRelokasiRuangan`/`…Gudang` (dihapus) |
| Beranda | `Beranda/AssetBerandaData.dart`, `Beranda/AssetAdminRuanganSections.dart`, `Beranda/AssetAdminBeranda.dart`, `HalamanTugasSaya.dart` | Kartu Pendamping, panel dan badge admin, Tugas Saya |
| Stepper alur | `AssetAlurWidgets.dart` | `AssetAlurStepper.relokasiGudang` |
| Bahasa | `assets/id/asset.json`, `assets/en/asset.json` | Grup `menu_asset.relokasi_gudang` (86 kunci, sama di ID dan EN) |

Rute (`router.dart` baris 690–697): `/asset_admin_relokasi_gudang`, `/asset_admin_add_relokasi_gudang`, `/asset_admin_detail_relokasi_gudang`, `/asset_pendamping_relokasi_gudang`, `/asset_detail_relokasi_gudang`. Rute notifikasi (`assetNotifRoutes`) mencakup detail Pendamping dan detail admin. Sejak v1.1: `/asset_admin_relokasi_gudang` dan `/asset_admin_add_relokasi_gudang` dipertahankan sebagai alias ke halaman gabungan tab/segmen **Gudang** (`case` pada `router.dart` baris 5096–5109); `/asset_admin_relokasi_ruangan` dan `/asset_admin_add_relokasi_ruangan` (konstanta baris 678–680; `case` baris 5024–5039) membuka halaman gabungan dan menerima argumen `int` tab awal (0 = Ruangan, 1 = Gudang; argumen lain dianggap 0).

---

## 26. Mobile Screen

### 26.1 Daftar (`HalamanAssetRelokasiGudang`)
Filter status (Semua + 4 status dari API), pencarian, tarik untuk segarkan, muat lagi saat sisa gulir kurang dari 240 piksel, tombol **+** (hanya admin, tanpa `tertanam`) membuka form. Pada v1.1 daftar admin tampil sebagai tab **Gudang** halaman gabungan dengan `tertanam = true` (tanpa AppBar dan tanpa tombol **+** sendiri; tombol tunggal milik halaman gabungan, §26.5). Kartu membuka detail sesuai mode.

### 26.2 Form buat (`HalamanAssetRelokasiGudangForm`)
Urutan bidang: **Gudang Asal** (pilihan dengan pencarian) → daftar **Aset** gudang asal (centang; pesan "Pilih gudang asal dulu" bila belum dipilih) → **Gudang Tujuan** (tanpa gudang asal; validasi "gudang sama") → **PIC Pendamping** → **Jadwal pengambilan di gudang asal** (tanggal wajib, jam opsional, keterangan) → **Catatan** → kotak info "setelah disimpan" → tombol **Simpan dan Jadwalkan**. Galat server per bidang (`tgl_pengambilan`, `jam_pengambilan`, `keterangan_pengambilan`, dan lainnya) ditampilkan di bidangnya. Picker tanggal membatasi mulai hari ini sampai 5 tahun ke depan (widget bersama `AssetRelokasiJadwalFields`); batas ini hanya di mobile (RISK-007). Pada v1.1 form ini dibuka sebagai segmen **Gudang** dari `HalamanAssetAdminAddRelokasiGabungan` dengan `tertanam = true` (tanpa AppBar sendiri); bidang dan perilakunya tidak berubah.

### 26.3 Detail (`HalamanAssetRelokasiGudangDetail`)
Urutan: banner lintas cabang (admin, `dapat_diproses = false`), kartu header, **stepper alur** (4 langkah: Pengambilan, Serah di Tujuan, Rekonsiliasi, Selesai), kartu **Data Relokasi** (gudang asal, gudang tujuan, jadwal, Pendamping), judul **Aset** dengan teks info sesuai fase, **kartu per aset**, pesan galat checklist, kartu **Jejak** (pengajuan, ambil, serah, approval). Daftar memakai `cacheExtent: 100000` agar isian checklist tidak hilang saat kartu keluar layar. Pada kartu aset: pilihan **Normal / Rusak / Hilang** dan kolom keterangan (muncul bila Rusak) di fase yang sesuai; di fase lain tampil **Kondisi saat diambil** dan **Kondisi saat diserahkan**, chip **Kondisi berbeda**, dan teks "Aset dicatat hilang saat pengambilan" untuk item yang dilepas. Item yang sudah dilepas tidak ikut checklist serah.

### 26.4 Beranda dan Tugas Saya
- Pendamping: kartu **Perlu tindakan** (ikon gudang) dengan subjudul "Relokasi Gudang · asal → tujuan · tanggal jam · N aset"; tombol **Ambil Aset** atau **Serah ke Tujuan**; Tugas Saya mencantumkan jenis `relokasi_gudang` di kategori **Relokasi**.
- Admin: panel **Relokasi Gudang** (3 teratas yang menunggu rekonsiliasi, aksi **Setujui**, **Lihat semua** yang kini membuka halaman gabungan tab **Gudang**), menu **Relokasi** pada grid Kelola Aset (gabungan ruangan dan gudang; warna `0xFF7C4DDB`; menu **Relokasi Gudang** terpisah sudah dihapus sehingga grid admin kembali 5 menu: Alokasi, Penarikan, Pemeliharaan, Relokasi, Tinjauan) dengan badge `ruangan_relokasi_perlu_proses` + `gudang_relokasi_perlu_proses`. Untuk transaksi lintas cabang (`dapat_diproses = false`) panel menampilkan status, bukan aksi.

CATATAN: Rute `/asset_pendamping_relokasi_gudang` (daftar Pendamping) terdaftar dan teruji, tetapi tidak ada pemanggil UI (RISK-011): Pendamping masuk lewat kartu beranda, Tugas Saya, atau notifikasi.

### 26.5 Halaman gabungan Relokasi (v1.1)

- `HalamanAssetAdminRelokasiGabungan` (`MOBILE/lib/UI/Modul/Asset/Relokasi/`): AppBar dengan satu tombol **+** dan dua tab **Ruangan** dan **Gudang** (`IndexedStack`: state dan posisi gulir tiap tab terjaga). Tab awal dari argumen rute `int` (0 = Ruangan, 1 = Gudang). Tab Gudang memuat `HalamanAssetRelokasiGudang` dengan `tertanam = true`.
- Badge: menu **Relokasi** = `ruangan_relokasi_perlu_proses` + `gudang_relokasi_perlu_proses`; tab **Ruangan** dan tab **Gudang** masing-masing memakai hitungan sendiri. Hitungan dimuat ulang saat halaman lain di atasnya (detail atau form) ditutup.
- Tombol **+** membuka `HalamanAssetAdminAddRelokasiGabungan` dengan segmen **Untuk: Ruangan | Gudang** (`AssetUntukSegmen`); segmen awal = tab aktif. Isi segmen: `HalamanAssetRelokasiForm` (ruangan) dan `HalamanAssetRelokasiGudangForm` (gudang), keduanya `tertanam = true`; isian tiap form terjaga saat ganti segmen (`IndexedStack`).
- Kunci saat mengirim: selama salah satu form mengirim, segmen tidak dapat diganti, tombol kembali AppBar nonaktif, dan kembali sistem ditahan (`PopScope`, `canPop = false`).
- Setelah sukses kembali ke halaman gabungan; kedua daftar (ruangan dan gudang) dan badge dimuat ulang (`NavigatorBloc`, `dariGabungan = true`).

---

## 27. Mobile → API

| Aksi mobile | Event BLoC | Method service | API |
|---|---|---|---|
| Buka form | `LoadAssetRelokasiGudangOptions` | `getOptions` | API-001 |
| Pilih gudang asal | `LoadAssetRelokasiGudangAssets` | `getWarehouseAssets` | API-002 |
| Muat daftar (admin) | `LoadAssetRelokasiGudangList` / `LoadMore…` | `getAdminList` | API-003 |
| Muat daftar (Pendamping) | sama | `getPendampingList` | API-007 |
| Simpan dan Jadwalkan | `SaveAssetRelokasiGudang` | `store` | API-004 |
| Buka detail | `LoadAssetRelokasiGudangDetail` | `getAdminDetail` / `getPendampingDetail` | API-005 / API-008 |
| Setujui | `ApproveAssetRelokasiGudang` | `approve` | API-006 |
| Kirim Hasil Ambil | `PickupAssetRelokasiGudang` | `pickup` | API-009 |
| Kirim Hasil Serah | `HandoverAssetRelokasiGudang` | `handover` | API-010 |

`AssetRelokasiGudangRequest.toJson` mengirim `id_asset_lokasi_m_asal`, `id_asset_lokasi_m_tujuan`, `id_asset_pendamping_m`, `id_asset_data`, `tgl_pengambilan`, dan (bila tidak kosong) `jam_pengambilan`, `keterangan_pengambilan`, `keterangan`. `AssetRelokasiGudangChecklistItem` mengirim `ket_rusak` hanya bila `rusak` (selain itu `''`).

---

## 28. API → Mobile

- Status tak dikenal pada kondisi item dibaca `belum_dicek`; kunci `aksi` yang hilang dibaca `false`.
- `dapat_diproses` dibaca dengan default `true` (respons lama aman). Bila `false`, seluruh `aksi` pada record dimatikan di sisi model mobile.
- `tab` kosong dihitung dari status (selesai → `selesai`, selain itu `berjalan`).
- `jam_pengambilan` dan `tgl_pengambilan` kosong dibaca null; jam `00:00:00` dari API dikirim sebagai null (jam tidak diisi).
- Ringkasan: `AssetSummary.gudangRelokasiPerluProses` (int) dan `gudangRelokasiPending`; `AssetPic.relokasiGudang`; respons lama tanpa kunci dibaca kosong.
- Galat API dipetakan lewat `resolveAssetRelokasiGudangMessage` (pesan server dipakai langsung bila ada).

---

## 29. Mapping Mobile → API → DB

| Bidang UI | Request | Kolom |
|---|---|---|
| Gudang Asal | `id_asset_lokasi_m_asal` | `asset_trx_relokasi_gudang.id_asset_lokasi_m_asal` (+ snapshot nama gudang dan cabang) |
| Gudang Tujuan | `id_asset_lokasi_m_tujuan` | `…_tujuan` (+ snapshot) |
| PIC Pendamping | `id_asset_pendamping_m` | `id_asset_pendamping_m`, `id_karyawan_pendamping`, `nama_pendamping`, `nik_pendamping` |
| Aset (centang) | `id_asset_data[]` | `asset_trx_relokasi_gudang_item.id_asset_data` (+ snapshot) dan `asset_data.status_asset` |
| Tanggal / Jam / Keterangan pengambilan | `tgl_pengambilan`, `jam_pengambilan`, `keterangan_pengambilan` | kolom sama di header |
| Catatan | `keterangan` | `keterangan` |
| Checklist ambil | `items[].status_item`, `ket_rusak` | `status_item_ambil`, `ket_rusak_ambil` |
| Checklist serah | sama | `status_item_serah`, `ket_rusak_serah` |

---

## 30. Mapping DB → API → Mobile

| Kolom | Kunci API | Tampil |
|---|---|---|
| `no_trx` | `no_trx` | Judul kartu dan detail |
| `status_approval` | `status`, `status_label`, `tab` | Chip status, filter, stepper |
| `nama_gudang_asal`, `nama_cabang_asal` | sama | Kartu Data Relokasi (blok asal) |
| `nama_gudang_tujuan`, `nama_cabang_tujuan` | sama | Blok tujuan |
| `nik_pendamping`, `nama_pendamping` | sama | "NIK - Nama" |
| `tgl_pengambilan`, `jam_pengambilan` | sama | Jadwal pengambilan |
| `status_item_ambil/serah`, `ket_rusak_*` | sama | Kondisi saat diambil / diserahkan |
| `tgl_ditarik` | `ditarik`, `tgl_ditarik` | Teks aset hilang saat pengambilan |
| (hitung) | `beda_kondisi`, `ada_perbedaan` | Chip **Kondisi berbeda** |
| `tgl_pengajuan`, `tgl_ambil`, `tgl_serah`, `tgl_approval` + user | `jejak` | Kartu Jejak dan stepper |
| (hitung) | `aksi`, `dapat_diproses` | Tombol dan banner lintas cabang |

---

## 31. Validation

### 31.1 Request buat (controller)
| Bidang | Aturan | Pesan |
|---|---|---|
| `id_asset_lokasi_m_asal` | required, string, max 50 | "Gudang asal wajib dipilih." |
| `id_asset_lokasi_m_tujuan` | required, string, max 50, different | "Gudang tujuan wajib dipilih." / "Gudang tujuan harus berbeda dari gudang asal." |
| `id_asset_pendamping_m` | required | "PIC Pendamping wajib dipilih." |
| `id_asset_data` | required, array, min 1; elemen required, string, max 50, distinct | "Pilih minimal satu aset yang akan direlokasi." / "Aset yang dipilih tidak boleh duplikat." |
| `keterangan` | nullable | – |
| `tgl_pengambilan` | required, `Y-m-d` | "Tanggal pengambilan wajib diisi." / "Format tanggal pengambilan harus YYYY-MM-DD." |
| `jam_pengambilan` | nullable, `H:i` | "Format jam pengambilan harus HH:mm." |
| `keterangan_pengambilan` | nullable, max 255 | "Keterangan pengambilan maksimal 255 karakter." |
| (umum) | – | "Data relokasi belum lengkap." |

### 31.2 Checklist (controller Pendamping)
`items` required, array, min 1; tiap elemen array; `id_asset_trx_relokasi_gudang_item` required, string, max 50, distinct; `status_item` required, in `normal,rusak,hilang`; `ket_rusak` diabaikan bila hilang, nullable max 255, wajib bila rusak. Pesan: "Kondisi aset wajib diisi.", "Kondisi aset wajib dipilih.", "Kondisi aset harus normal, rusak, atau hilang.", "Keterangan kerusakan wajib diisi.", umum "Data checklist relokasi belum lengkap."

### 31.3 Model
Pesan bisnis lengkap ada di BR-002 sampai BR-009. Validasi sisi mobile: gudang asal/tujuan wajib, gudang berbeda, Pendamping wajib, minimal satu aset, kondisi setiap aset wajib dipilih, keterangan wajib saat rusak.

---

## 32. Error Handling

| Kondisi | HTTP | Pesan |
|---|---|---|
| Tanpa token | 401 | Bawaan middleware / `UNAUTHORIZED` |
| Bukan admin (endpoint admin) | 403 | "Pengguna tidak memiliki akses admin aset." |
| Karyawan tidak aktif (endpoint Pendamping) | 403 | "Karyawan tidak aktif atau tidak ditemukan." |
| Validasi request | 422 | Pesan bidang (§31) |
| Aturan bisnis | 422 | Pesan model (BR) |
| Detail tidak ditemukan atau bukan milik | 404 | "Relokasi aset gudang tidak ditemukan." |
| Aksi pada transaksi bukan milik / tidak ada | 422 | "Relokasi tidak ditemukan." |
| Kegagalan sistem | 500 | "Terjadi kesalahan saat …" (menyimpan, menyetujui, mencatat pengambilan, mencatat penyerahan) |

Notifikasi tidak pernah menggagalkan respons. Kegagalan sistem di dalam transaksi membatalkan seluruh perubahan.

---

## 33. Audit Trail

- Header: `user_input`, `tgl_pengajuan`, `user_ambil`/`tgl_ambil`, `user_serah`/`tgl_serah`, `user_approval`/`tgl_approval`, `tgl_selesai`. Format `user_*` = "NIK - Nama".
- Item: `status_item_ambil/serah`, `ket_rusak_*`, `tgl_ditarik`.
- `asset_trx_log`: `jenis_log = relokasi_gudang`, `nama_tabel_transaksi = asset_trx_relokasi_gudang`, posisi awal dan akhir `gudang`, `kondisi_akhir` (normal/rusak/hilang). Ditulis untuk aset hilang saat ambil dan untuk semua aset yang diselesaikan saat approve. Tidak ada log pada pembuatan (`dalam_relokasi`) dan checklist normal/rusak (RISK-014).
- `asset_data.ket_hilang` memuat nomor transaksi untuk aset hilang.
- `AssetAdmin_m::LOG_TRANSAKSI_TABLES`, `AssetHilangGudang_m::SUMBER`, dan `AssetRusakGudang_m::SUMBER_PENCATAT` memuat `asset_trx_relokasi_gudang` agar riwayat aset menautkan ke transaksi ini.

---

## 34. Notification

Kirim sesudah commit, best-effort (kegagalan hanya dicatat di log).

| Event | Penerima | Rute mobile | Judul | Isi |
|---|---|---|---|---|
| `relokasi_gudang.diajukan` | Pendamping header (`pendamping_relokasi_gudang`) | `asset_detail_relokasi_gudang` | Relokasi Aset Gudang | "Relokasi {no_trx} dari {asal} ke {tujuan}: {daftar_aset}. Silakan ambil aset dan lakukan checklist pengambilan." |
| `relokasi_gudang.diambil` | Semua admin | `asset_admin_detail_relokasi_gudang` | Aset Relokasi Gudang Diambil | "{pendamping} telah mengambil aset relokasi {no_trx} dari {asal}." |
| `relokasi_gudang.selesai_hilang` | Semua admin | sama | Relokasi Gudang Selesai | "Semua aset relokasi {no_trx} dinyatakan hilang saat pengambilan sehingga tidak ada yang dipindahkan. Relokasi dinyatakan selesai." |
| `relokasi_gudang.diserahkan` | Semua admin | sama | Rekonsiliasi Relokasi Gudang | "{pendamping} telah menyerahkan aset relokasi {no_trx} di {tujuan}. {ringkasan}" |
| `relokasi_gudang.selesai` | Pendamping header | `asset_detail_relokasi_gudang` | Relokasi Gudang Selesai | "Relokasi {no_trx} dari {asal} ke {tujuan} telah disetujui dan selesai." |

Placeholder: `{asal}`, `{tujuan}`, `{pendamping}`, `{daftar_aset}` (maksimal 3 nama, lalu "dan N aset lain"), `{ringkasan}` ("N dari M aset berbeda kondisi antara checklist ambil dan serah." atau "Tidak ada perbedaan kondisi antara checklist ambil dan serah."). Teks di atas adalah versi Indonesia; versi Inggris ada di kode yang sama.

---

## 35. Security

| Aspek | Penerapan |
|---|---|
| Autentikasi | JWT (`jwt.api`, `jwt.ctx`); semua endpoint wajib token (`test_endpoints_require_authentication`) |
| Otorisasi admin | `accessError` sebelum validasi; non-admin 403 |
| Otorisasi Pendamping | Karyawan aktif + kepemilikan header (`id_karyawan_pendamping`); admin pun tidak dapat bertindak sebagai Pendamping bila bukan Pendamping header |
| Isolasi company | Semua query memakai `id_company`; company lain tidak melihat dan tidak dapat memproses (`test_other_company_cannot_see_or_process_relokasi`) |
| Cabang admin | Gudang dan aset dibatasi cabang admin; transaksi lintas cabang `dapat_diproses = false` (§40) |
| Konkurensi | `lockCompany`, `FOR UPDATE` pada header, item, dan aset; `assertAssetsHeld` sebelum tiap langkah; transaksi atomik |
| Injeksi | Query Builder berparameter; id di mobile di-encode |
| Data sensitif | Tidak ada; snapshot NIK dan nama Pendamping tampil ke admin dan Pendamping terkait |

---

## 36. Manual Book

### 36.1 Admin: membuat relokasi
1. Beranda Aset → menu **Relokasi** → tab **Gudang** → tombol **+** (satu tombol untuk ruangan dan gudang).
2. Pada **Untuk:** pastikan segmen **Gudang** terpilih (segmen awal mengikuti tab yang aktif). Pilih **Gudang Asal**, lalu centang aset yang akan dipindah (hanya aset tersedia yang muncul).
3. Pilih **Gudang Tujuan** (harus berbeda), **PIC Pendamping**, tanggal pengambilan (jam dan keterangan opsional), dan catatan.
4. Ketuk **Simpan dan Jadwalkan**. Aset langsung berstatus dalam relokasi dan tidak dapat dipakai di proses lain; Pendamping menerima notifikasi. Selama proses simpan berjalan, segmen **Untuk** dan tombol kembali terkunci; setelah berhasil Anda kembali ke halaman Relokasi dan kedua daftar diperbarui.

### 36.2 Pendamping: ambil dan serah
1. Buka kartu **Ambil Aset** (atau notifikasi) → pada tiap aset pilih **Normal**, **Rusak** (isi keterangan), atau **Hilang** → **Kirim Hasil Ambil** → konfirmasi.
2. Setelah tiba di gudang tujuan, buka kartu **Serah ke Tujuan** → nilai ulang aset yang masih dibawa → **Kirim Hasil Serah** → konfirmasi. Checklist hanya dapat dikirim sekali per tahap.
3. Aset yang dinyatakan hilang saat ambil tidak muncul lagi di checklist serah.

### 36.3 Admin: menyetujui
1. Buka relokasi berstatus **Menunggu Rekonsiliasi** (dari panel beranda atau daftar).
2. Periksa kondisi saat diambil dan diserahkan; aset ber-chip **Kondisi berbeda** perlu perhatian, tetapi tidak memblokir.
3. Ketuk **Setujui** dan konfirmasi. Aset normal menjadi tersedia di gudang tujuan, aset rusak menjadi rusak di gudang tujuan, aset hilang tercatat hilang.

### 36.4 Hal yang tidak dapat dilakukan
Membatalkan, menolak, mengganti Pendamping, atau mengubah jadwal tidak tersedia. Bila Pendamping tidak dapat melanjutkan, minta pengembang/DBA menindaklanjuti (RISK-009).

---

## 37. Kondisi Button

| Layar | Tombol | Tampil bila | Aksi |
|---|---|---|---|
| Daftar (tanpa `tertanam`) | **+** | Mode admin; tidak ada saat daftar tertanam di tab Gudang | Form buat |
| Halaman gabungan Relokasi | **+** (satu tombol di AppBar) | Mode admin | `NavigateToAssetAdminAddRelokasi` (segmen awal = tab aktif, `dariGabungan = true`) |
| Form tambah gabungan | Segmen **Untuk: Ruangan / Gudang** | Selalu; tidak dapat diganti saat salah satu form mengirim | Ganti form; isian tiap form terjaga |
| Form tambah gabungan | Tombol kembali (AppBar dan kembali sistem `PopScope`) | Aktif; terkunci saat mengirim | `NavigatePop` |
| Form | **Simpan dan Jadwalkan** | Selalu; nonaktif saat menyimpan | `SaveAssetRelokasiGudang` |
| Detail (admin) | **Setujui** | `aksi.approve` (status `menunggu_rekonsiliasi`, `dapat_diproses`) | Dialog konfirmasi → approve |
| Detail (Pendamping) | **Kirim Hasil Ambil** | `aksi.ambil` | Validasi lokal → dialog → `pickup` |
| Detail (Pendamping) | **Kirim Hasil Serah** | `aksi.serah` | Validasi lokal → dialog → `handover` |
| Detail | (tanpa tombol) | Tidak ada aksi bagi pemanggil | Teks info menunggu atau keputusan |
| Beranda Pendamping | **Ambil Aset** / **Serah ke Tujuan** | Item `perlu_tindakan` | Buka detail |
| Beranda admin | **Setujui** (aksi panel) | `dapat_diproses` true | Buka detail |

Tombol disembunyikan sepenuhnya bila `adaAksi` false; tombol diganti indikator selama pengiriman.

---

## 38. Testing Scenario

### 38.1 Test otomatis (hasil nyata)

| Cakupan | Perintah (dari `API/`) | Hasil 15 Des 2026 |
|---|---|---|
| File relokasi gudang | `php -d memory_limit=1G vendor/bin/phpunit tests/Asset/AssetRelokasiGudangTest.php` | OK, **26 test, 350 assertion** |
| Semua test relokasi gudang di `tests/Asset` (26 + 5 kunci lintas flow di Penarikan, Kerusakan, Retur, Upgrade, Pemeliharaan Ruangan) | `phpunit --filter 'relokasi_gudang\|RelokasiGudang\|relokasi gudang' tests/Asset` | OK, 31 test, 370 assertion |
| Ringkasan admin | `phpunit --filter test_summary_lists_gudang_relokasi_waiting_for_reconciliation tests/Asset` | OK, 1 test, 2 assertion |
| Seluruh `tests/Asset` | `php -d memory_limit=2G vendor/bin/phpunit tests/Asset` | OK, **931 test, 9165 assertion** |
| Kontrak rute | `phpunit tests/Routing` | OK, 15 test, 37 assertion (mengunci 602 route) |

Seluruh test API memakai **SQLite**, bukan MariaDB. Test Flutter **tidak dijalankan** pada penyusunan dokumen ini; angka berikut adalah jumlah deklarasi hasil hitung langsung dari file:

| File mobile | Deklarasi `test(` / `testWidgets(` |
|---|---|
| `MOBILE/test/asset/asset_relokasi_gudang_test.dart` | 59 (grup: model, api, bloc, navigasi dan lokalisasi, list, detail admin, detail pendamping, form, rute GDG-01, reset form checklist, jam opsional, load more, ambil semua hilang, locale EN 320px, kunci lokalisasi) |
| `MOBILE/test/asset/asset_relokasi_gudang_pendamping_test.dart` | 11 (model ringkasan PIC, kartu Perlu tindakan, Tugas Saya) |
| `MOBILE/test/asset/asset_beranda_test.dart`, grup "Relokasi Gudang admin (GDG-01)" | 7 |
| `MOBILE/test/asset/asset_admin_relokasi_gabungan_test.dart` (gabungan) | 9 (dua tab, tab awal, badge per tab, pindah tab, satu tombol tambah, muat ulang saat kembali dari detail, layar 320px ID dan EN dalam perulangan, simetri label ID dan EN) |
| `MOBILE/test/asset/asset_admin_add_relokasi_gabungan_test.dart` (gabungan) | 7 (segmen Untuk, segmen awal, ganti segmen menjaga isian, mode tertanam kedua form, layar 320px dalam perulangan, kunci segmen dan kembali saat mengirim: dua deklarasi) |

Beberapa deklarasi berada di dalam perulangan bahasa atau ukuran layar sehingga jumlah eksekusi lebih besar. Lima test lama di `test/asset` gagal sebelum fitur ini dan tidak terkait (`asset_data_test`, dua di `asset_beranda_test` untuk menu PM Ruangan PIC, `asset_retur_ruangan_test`, `asset_peminjaman_test`); status itu berasal dari catatan sebelumnya, **tidak dijalankan ulang di sesi ini**. Pada v1.1 angka dihitung ulang dari file (deklarasi `test(` dan `testWidgets(`): bagian GDG-01 sebelumnya 59 + 11 + 7 = 77 (v1.0 mencatat 58 dan 6 untuk dua berkas pertama dan ketiga) dan bagian gabungan 9 + 7 = 16, disebut terpisah. Hasil suite dari sesi implementasi mobile: `test/asset` 1589 lulus dan 5 gagal lama yang bukan dari fitur ini; angka itu **dilaporkan**, bukan hasil eksekusi sesi dokumentasi ini.

### 38.2 Skenario uji manual (TC)

| ID | Skenario | Hasil yang diharapkan | Test otomatis |
|---|---|---|---|
| TC-01 | Rute terdaftar, rute batal/tolak/ganti tidak ada | 10 rute; rute lain tidak ada | `test_routes_are_registered_with_expected_handlers` |
| TC-02 | Semua endpoint tanpa token | 401 | `test_endpoints_require_authentication` |
| TC-03 | Opsi: hanya gudang aktif dan Pendamping aktif | Daftar sesuai, gudang urut nama | `test_options_list_active_warehouses_and_active_pendamping_only` |
| TC-04 | Buat relokasi valid | Header, item `belum_dicek`, aset `dalam_relokasi` | `test_store_creates_header_items_and_locks_assets` |
| TC-05 | Buat dengan input salah atau aset tidak tersedia | 422 dengan pesan tepat | `test_store_rejects_invalid_input_and_unavailable_assets` |
| TC-06 | Siklus penuh normal, rusak, hilang | Normal tersedia @tujuan, rusak rusak @tujuan, hilang hilang | `test_full_lifecycle_normal_rusak_and_hilang_follow_serah_checklist` |
| TC-07 | Approve, gudang sama cabang | `id_cabang` tetap | `test_approve_keeps_cabang_when_warehouses_share_the_branch` |
| TC-08 | Checklist serah berbeda dari ambil | Hasil mengikuti serah | `test_approve_follows_serah_checklist_even_when_it_differs_from_ambil` |
| TC-09 | Aset hilang saat ambil | Dilepas, dilewati di serah | `test_item_lost_at_ambil_is_released_and_skipped_in_serah` |
| TC-10 | Semua aset hilang saat ambil | `selesai` langsung | `test_all_items_lost_at_ambil_complete_relokasi_immediately` |
| TC-11 | Bukan Pendamping, status salah, checklist salah | 422 sesuai pesan | `test_pendamping_actions_reject_wrong_user_wrong_state_and_bad_checklist` |
| TC-12 | Aset berubah di luar flow | Langkah ditolak tanpa efek samping | `test_asset_changed_outside_the_flow_blocks_the_step_without_side_effects` |
| TC-13 | Item kedua gagal saat approve | Rollback penuh | `test_approve_rolls_back_fully_when_a_later_item_fails` |
| TC-14 | Daftar: filter, cari, paginasi, visibilitas Pendamping | Sesuai | `test_list_filters_search_pagination_and_pendamping_visibility` |
| TC-15 | Kunci lintas flow dua arah | Saling menolak; selesai melepas | `test_cross_flow_lock_in_both_directions` + 5 test di flow ruangan |
| TC-16 | Tabel belum ada | Pemeriksaan kunci aman | `test_lock_checks_are_safe_before_the_tables_exist` |
| TC-17 | Nonaktifkan Pendamping yang punya relokasi aktif | Ditolak | `test_active_relokasi_blocks_deactivating_the_pendamping` |
| TC-18 | Admin terbatas cabang | Hanya gudang dan aset cabangnya | `test_branch_restricted_admin_only_uses_warehouses_in_own_branches` |
| TC-19 | Company lain | Tidak terlihat, tidak bisa diproses | `test_other_company_cannot_see_or_process_relokasi` |
| TC-20 | Hitungan, feed, Tugas Saya Pendamping | Sesuai fase | `test_pendamping_task_counts_pending_feed_and_tugas_saya_follow_phases` |
| TC-21 | Ringkasan admin hanya rekonsiliasi; batas, cabang, tabel hilang | Sesuai | `test_admin_pending_lists_only_rekonsiliasi`, `test_admin_pending_respects_limit_branch_scope_and_missing_tables`, `AssetModelTest::test_summary_lists_gudang_relokasi_waiting_for_reconciliation` |
| TC-22 | Sumber tugas aman sebelum tabel ada | Aman | `test_pendamping_task_sources_are_safe_before_the_tables_exist` |
| TC-23 | Otorisasi sebelum validasi | 403 sebelum 422 | `test_controller_authorization_before_validation` |
| TC-24 | Alur controller, payload, pesan bisnis, notifikasi | Sesuai | `test_controller_flow_returns_payloads_business_errors_and_notifications` |
| TC-25 | Semua hilang saat ambil: notifikasi | `selesai_hilang` ke admin | `test_all_items_lost_at_ambil_sends_completion_notification_to_admin` |
| TC-26 | Di perangkat: jalankan SQL, lalu alur A di §45.4 pada MariaDB dan aplikasi nyata | Sama dengan test API | **Belum dilakukan** |
| TC-27 | Menu **Relokasi** membuka halaman gabungan; tab Ruangan dan Gudang; tab awal dari argumen rute (0 = Ruangan, 1 = Gudang); badge per tab | Dua tab; tab awal sesuai argumen; badge tab memakai hitungan ringkasan masing-masing; pindah tab menjaga state daftar | `asset_admin_relokasi_gabungan_test.dart` (dua tab, tab awal 1, badge per tab, pindah tab) |
| TC-28 | Satu tombol **+** membuka form dengan segmen **Untuk: Ruangan / Gudang**; segmen awal = tab aktif; ganti segmen | Form ruangan atau gudang sesuai segmen; isian tiap form terjaga saat ganti segmen | `asset_admin_relokasi_gabungan_test.dart` (satu tombol tambah), `asset_admin_add_relokasi_gabungan_test.dart` (segmen Untuk, segmen awal 1, ganti segmen, mode tertanam) |
| TC-29 | Kirim form ruangan atau gudang dari halaman gabungan | Segmen dan tombol kembali (AppBar dan `PopScope`) terkunci selama mengirim dan terbuka lagi bila gagal; setelah sukses kembali ke halaman gabungan, kedua daftar dan badge dimuat ulang | `asset_admin_add_relokasi_gabungan_test.dart` (grup kunci segmen dan kembali saat mengirim). Muat ulang setelah sukses: dari kode `NavigatorBloc`, test khusus belum ditemukan |
| TC-30 | Rute lama dan rute relokasi ruangan | `/asset_admin_relokasi_gudang` dan `/asset_admin_add_relokasi_gudang` membuka halaman gabungan tab/segmen Gudang; `/asset_admin_relokasi_ruangan` menerima argumen `int` tab awal (selain `int` = 0) | `asset_relokasi_gudang_test.dart` ("lima rute membuka halaman yang benar") |

---

## 39. Temuan Ketidaksesuaian

| ID | Temuan | Dampak | Saran |
|---|---|---|---|
| INC-01 | Komentar di atas konstanta `LOG_TYPE` pada `AssetRelokasiGudang_m.php` menyatakan enum belum memuat `relokasi_gudang` dan menyuruh memakai nilai yang ada, padahal kode memakai `'relokasi_gudang'` dan SQL kedua menambahkannya | Menyesatkan pembaca; urutan deploy SQL jadi tidak jelas | Sudah diperbaiki 15 Des 2026: komentar kini menyebut bahwa deploy API harus setelah SQL jenis_log |
| INC-02 | Istilah `ditarik`/`tgl_ditarik` dipakai untuk aset yang dilepas karena hilang saat ambil, padahal di flow lain "ditarik" berarti penarikan ke gudang | Salah paham saat membaca kolom | Pahami sebagai "dilepas dari relokasi" |
| INC-03 | Pesan saat menonaktifkan Pendamping yang memegang relokasi aktif adalah pesan generik "…PIC pemeliharaan gudang yang berjalan…" (satu pesan untuk PM gudang, garansi, perbaikan, dan relokasi gudang) | Pesan tidak menyebut relokasi | Pesan terpisah bila diperlukan |
| INC-04 | Kolom `status_item_ambil/serah` pada DBML dan SQL berstandar NULL, sedangkan API mengisi `belum_dicek` saat membuat item; pembacaan memetakan NULL ke `belum_dicek` | Aman, tetapi dua representasi | Tidak ada tindakan |
| INC-05 | Label status `menunggu_serah_tujuan`: API "Menunggu Serah di Gudang Tujuan", mobile "Menunggu Serah ke Tujuan" | Beda kata untuk status yang sama | Seragamkan bila perlu |
| INC-06 | Pesan "…sudah ada pada relokasi gudang aktif lain." praktis tidak tercapai karena aset aktif sudah `dalam_relokasi` dan ditolak lebih dulu dengan pesan status | Kode pelindung kedua | Tidak ada tindakan |

---

## 40. Edge Case

| # | Kasus | Perilaku |
|---|---|---|
| 1 | Semua aset hilang saat ambil | `selesai` tanpa serah dan approve; `user_approval` kosong; notifikasi ke admin |
| 2 | Sebagian aset hilang saat ambil | Dilepas langsung; checklist serah hanya untuk sisa |
| 3 | Aset dinyatakan hilang saat serah | Baru berstatus hilang saat approve |
| 4 | Checklist serah berbeda dari ambil | Hasil mengikuti serah; perbedaan hanya informasi |
| 5 | Gudang tujuan di cabang lain | `id_cabang` aset ikut cabang tujuan saat approve (normal/rusak) |
| 6 | Aset hilang | `id_cabang` tidak berubah |
| 7 | Admin terbatas cabang | Hanya gudang dan aset di cabangnya; relokasi lintas cabang tidak dapat dibuat oleh admin ini |
| 8 | Transaksi berisi aset cabang lain (data lain) | Detail dapat dilihat bila terlihat, tetapi `dapat_diproses = false` dan aksi dimatikan |
| 9 | Dua admin approve bersamaan | Lock header; yang kedua gagal status |
| 10 | Pendamping mengirim checklist dua kali | Kedua ditolak status |
| 11 | Aset berubah di luar flow | "Status aset {nama} sudah berubah atau tidak lagi dalam relokasi." |
| 12 | Semua aset di transaksi terhapus (soft delete) | Transaksi disembunyikan |
| 13 | Kapasitas nomor 3 digit habis dalam sebulan | Ditolak oleh `ensureSequenceCapacity` |
| 14 | Pendamping berhenti kerja atau dinonaktifkan | Relokasi macet (RISK-009) |
| 15 | Jam pengambilan tidak diisi | Dibaca null |
| 16 | Gudang tujuan dinonaktifkan sesudah dibuat | Approve tetap berjalan (RISK-005) |

---

## 41. Risk

| ID | Risiko | Dampak | Saran |
|---|---|---|---|
| RISK-001 | SQL belum dijalankan; belum diuji di MariaDB maupun perangkat nyata (test API di SQLite, test mobile tidak dijalankan di sesi ini) | Tinggi | Jalankan di staging, lakukan TC-26 |
| RISK-002 | Urutan deploy: SQL 1, SQL 2, baru API | Tinggi | API lebih dulu membuat approve dan hilang gagal (500 pada mode strict); ikuti §16.1 |
| RISK-003 | `FOR UPDATE`, penomoran, dan query gabungan hanya diuji di SQLite | Sedang | Uji konkurensi di MariaDB |
| RISK-004 | `tgl_dialokasikan = '0000-00-00'` dapat ditolak `sql_mode` strict tanpa `NO_ZERO_DATE` longgar | Sedang | Cek `sql_mode` server; pola sama dengan flow lain |
| RISK-005 | Approve tidak memvalidasi ulang gudang tujuan (aktif atau tidak); gudang yang dinonaktifkan sesudah dibuat tetap menerima aset | Sedang | Tambahkan cek saat approve bila diperlukan |
| RISK-006 | SQL jenis_log dinamis belum diuji di MariaDB; ALTER hanya menegaskan `NOT NULL` sehingga DEFAULT/COMMENT/charset kolom tidak dibawa; ALTER auto-commit dan membangun ulang tabel log | Sedang | Periksa `SHOW CREATE TABLE` sebelum dan sesudah; jalankan di luar jam sibuk |
| RISK-007 | `tgl_pengambilan` boleh tanggal lampau di API (hanya picker mobile yang membatasi); jam 00:00 terbaca null | Rendah | Tambahkan batas di API bila perlu |
| RISK-008 | Aset hilang tidak mengubah `id_cabang` (tetap cabang asal) | Rendah | Keputusan desain; terdokumentasi di test |
| RISK-009 | Tidak ada batal, tolak, ganti Pendamping, atau ubah jadwal; Pendamping berhenti atau tidak aktif membuat relokasi macet dan admin tidak punya aksi darurat; aset tetap `dalam_relokasi` | Tinggi | Tambah aksi batal/ganti pada rilis berikut atau prosedur DBA |
| RISK-010 | Admin terbatas cabang tidak dapat merelokasi lintas cabang (kedua gudang dibatasi cabang admin) | Sedang | Keputusan desain; admin tanpa batas cabang diperlukan untuk lintas cabang |
| RISK-011 | Rute daftar Pendamping `/asset_pendamping_relokasi_gudang` tanpa pemanggil UI | Rendah | Hapus atau tambahkan pintu masuk |
| RISK-012 | Beranda admin hanya menampilkan 3 teratas yang menunggu rekonsiliasi (badge menghitung semua); relokasi `menunggu_pengambilan` dan `menunggu_serah_tujuan` tidak muncul di panel admin; feed Pendamping maksimal 20 | Rendah | Pakai daftar penuh untuk pemantauan |
| RISK-013 | Subjudul panel admin "asal → tujuan" tanpa fallback bila nama gudang kosong | Rendah | Tambahkan fallback |
| RISK-014 | Pembuatan (`dalam_relokasi`) dan checklist normal/rusak tidak menulis `asset_trx_log`; log hanya saat hilang dan approve | Rendah | Riwayat aset selama transit hanya lewat transaksi |
| RISK-015 | Arah kunci dari Relokasi Ruangan ke gudang tidak punya test khusus di `AssetRelokasiRuanganTest` (arah gudang menolak relokasi ruangan teruji) | Rendah | Tambahkan test |
| RISK-016 | Admin tidak dapat mengoreksi checklist serah; hasil akhir sepenuhnya bergantung pada Pendamping | Sedang | Tinjau perbedaan sebelum menyetujui |
| RISK-017 | Lima test mobile lama gagal (tidak terkait) | Rendah | Perbaiki terpisah |

---

## 42. Dependency

| Dependensi | Alasan |
|---|---|
| `asset_lokasi_m` (gudang aktif, `id_cabang`) | Gudang asal dan tujuan, cabang aset |
| `asset_pendamping_m` + `data_karyawan` | PIC Pendamping dan statusnya |
| `asset_data` (+ `id_cabang`, `tgl_delete`, `tgl_dialokasikan`) | Aset dan dampaknya |
| `asset_trx_relokasi_ruangan` | Guard SQL dan kunci lintas flow |
| `asset_trx_log` | Log; enum `jenis_log` |
| Status `dalam_relokasi` pada `asset_data.status_asset` | Dari SQL ALK-RGN03 |
| `AssetAdmin_m`, `AssetAdminRuangan_m` | Admin, cabang admin |
| `AssetNotification`, FCM | Notifikasi |
| `AssetPendamping_m::setAktif` | Pencegahan nonaktif |
| `AssetTugasPic_m`, `AssetKaryawanPic_c` | Ringkasan Pendamping |
| `AssetHilangGudang_m`, `AssetRusakGudang_m` | Daftar aset hilang dan rusak gudang |
| Enam flow ruangan | Kunci lintas flow |
| Mobile: `AssetAlurWidgets`, `AssetRelokasiJadwalFields`, `AssetLintasCabangBanner`, `showAssetConfirmDialog` | Komponen bersama |

---

## 43. Source Code Reference

| Area | Path |
|---|---|
| Route | `API/routes/modules/asset/RouteAsset.php` (96–102, 341–346) |
| Controller | `API/app/Http/Controllers/Asset/Admin/AssetAdminRelokasiGudang_c.php`, `API/app/Http/Controllers/Asset/Karyawan/AssetKaryawanRelokasiGudang_c.php` |
| Model dan enum | `API/app/Models/Asset/AssetRelokasiGudang_m.php`, `API/app/Models/Asset/RelokasiGudangStatus.php` |
| Notifikasi | `API/app/Support/Asset/AssetNotification.php` |
| Test API | `API/tests/Asset/AssetRelokasiGudangTest.php`, `API/tests/Asset/RelokasiGudangLockSchema.php` |
| DBML | `API/diagram-asset.dbml` |
| SQL | `Claude outputs/sql-gdg01-relokasi-gudang.sql`, `Claude outputs/sql-gdg01-jenis-log-relokasi-gudang.sql`, `Claude outputs/sql-id-cabang-asset.sql` |
| Mobile service dan model | `MOBILE/lib/Repository/Service/assetRelokasiGudangApi.dart`, `MOBILE/lib/Repository/Model/Asset/mAssetRelokasiGudang.dart` |
| Mobile BLoC | `MOBILE/lib/Bloc/Asset/AssetRelokasiGudangBloc.dart` |
| Mobile UI | `MOBILE/lib/UI/Modul/Asset/Relokasi/Gudang/*.dart`, `MOBILE/lib/UI/Modul/Asset/Relokasi/HalamanAssetAdminRelokasiGabungan.dart`, `MOBILE/lib/UI/Modul/Asset/Relokasi/HalamanAssetAdminAddRelokasiGabungan.dart`, `Beranda/AssetBerandaData.dart`, `Beranda/AssetAdminRuanganSections.dart`, `Beranda/AssetAdminBeranda.dart`, `HalamanTugasSaya.dart`, `AssetAlurWidgets.dart` |
| Router | `MOBILE/lib/Setting/router.dart`, `MOBILE/lib/Bloc/NavigatorBloc.dart` |
| Bahasa | `MOBILE/assets/id/asset.json`, `MOBILE/assets/en/asset.json` |
| Test mobile | `MOBILE/test/asset/asset_relokasi_gudang_test.dart`, `asset_relokasi_gudang_pendamping_test.dart`, `asset_beranda_test.dart`, `asset_admin_relokasi_gabungan_test.dart`, `asset_admin_add_relokasi_gabungan_test.dart` |

---

## 44. Developer Notes

### 44.1 Keputusan desain (dari pemilik produk)
- Tanpa batal, tolak, ganti Pendamping, ubah jadwal (rute-rute itu sengaja tidak ada dan test memastikannya).
- Hasil akhir mengikuti checklist serah; perbedaan hanya informasi.
- Aset hilang saat ambil langsung dilepas; semua hilang menyelesaikan relokasi tanpa approve.
- Tidak ada PIC lokasi gudang; Pendamping adalah satu-satunya pelaksana.

### 44.2 Catatan teknis
- Seluruh logika di satu model besar (1326 baris); perubahan status wajib lewat `lockHeader` agar aman dari balapan.
- Jangan memeriksa status relokasi memakai `asset_data` saja: kunci lintas flow memakai tabel relokasi (`activeAssetIds`) dan status aset sekaligus.
- Saat menambah flow baru yang memakai aset gudang atau ruangan, panggil `AssetRelokasiGudang_m::hasActiveRelokasiGudangAsset`, dan daftarkan flow itu di `assertNoCrossFlow`.
- Pastikan SQL dijalankan sebelum API; jalur ringkasan tahan terhadap tabel yang belum ada, jalur utama tidak.
- Menambah nilai pada `RelokasiGudangStatus` memerlukan perubahan enum DB, filter daftar, label mobile, stepper, dan ringkasan.
- (v1.1) Form ruangan dan form gudang dipakai dua kali: mandiri dan tertanam (`tertanam = true`, tanpa AppBar) di `HalamanAssetAdminAddRelokasiGabungan`; daftar ruangan dan gudang juga tertanam di `HalamanAssetAdminRelokasiGabungan`. Perubahan bidang atau perilaku form cukup dilakukan di satu tempat.
- (v1.1) Event navigasi relokasi ruangan/gudang terpisah sudah dihapus; pakai `NavigateToAssetAdminRelokasiGabungan` dan `NavigateToAssetAdminAddRelokasi`. Rute `/asset_admin_relokasi_gudang` dan `/asset_admin_add_relokasi_gudang` sengaja dipertahankan sebagai alias; jangan dihapus tanpa memeriksa semua pemanggilnya.

---

## 45. Traceability

### 45.1 Jejak keputusan ke kode

| Keputusan | Kode | Test |
|---|---|---|
| Tanpa batal/tolak/ganti | `RouteAsset.php` tidak memuat rute itu | `test_routes_are_registered_with_expected_handlers` |
| Aset terkunci sejak dibuat | `AssetRelokasiGudang_m::store` | `test_store_creates_header_items_and_locks_assets` |
| Hasil mengikuti serah | `approve` | `test_approve_follows_serah_checklist_even_when_it_differs_from_ambil` |
| Hilang saat ambil dilepas | `ambil`, `markHilang` | `test_item_lost_at_ambil_is_released_and_skipped_in_serah` |
| Semua hilang selesai langsung | `ambil` | `test_all_items_lost_at_ambil_complete_relokasi_immediately` |
| Kunci dua arah | `assertNoCrossFlow`, `hasActiveRelokasiGudangAsset` | `test_cross_flow_lock_in_both_directions` |
| Pendamping tak dapat dinonaktifkan | `AssetPendamping_m::setAktif` | `test_active_relokasi_blocks_deactivating_the_pendamping` |
| Cabang ikut tujuan | `approve` | `test_full_lifecycle_normal_rusak_and_hilang_follow_serah_checklist` |
| Pintu masuk admin gabungan (v1.1) | `HalamanAssetAdminRelokasiGabungan`, `HalamanAssetAdminAddRelokasiGabungan` (parameter `tertanam` pada form ruangan dan gudang) | `asset_admin_relokasi_gabungan_test.dart`, `asset_admin_add_relokasi_gabungan_test.dart` |
| Rute lama gudang jadi alias (v1.1) | `router.dart` (`halamanAssetAdminRelokasiGudang`, `halamanAssetAdminAddRelokasiGudang`) | `asset_relokasi_gudang_test.dart` ("lima rute membuka halaman yang benar") |

### 45.2 Penentu hasil per aset
Hasil akhir aset ditentukan oleh `status_item_ambil` hanya untuk satu keputusan: `hilang` melepas aset saat itu juga. Untuk aset yang masih dibawa, hasil ditentukan **sepenuhnya** oleh `status_item_serah`.

| Ambil | Serah | Hasil akhir |
|---|---|---|
| hilang | (tidak dinilai) | hilang (saat ambil) |
| normal / rusak | normal | tersedia @tujuan |
| normal / rusak | rusak | rusak @tujuan |
| normal / rusak | hilang | hilang (saat approve) |

### 45.3 Kunci lintas flow
| Flow | Menolak aset relokasi gudang aktif | Ditolak oleh relokasi gudang |
|---|---|---|
| Relokasi Ruangan | Ya | Ya |
| Penarikan Ruangan | Ya | Ya |
| Retur Ruangan | Ya | Ya |
| Penambahan Aset Ruangan | – (tidak memanggil kunci ini) | Ya |
| Upgrade Ruangan | Ya | Ya |
| Kerusakan Ruangan | Ya | Ya |
| Pemeliharaan Ruangan | Ya | Ya |
| Flow gudang (PM, garansi, perbaikan, disposal) | Terpisah lewat status aset | Terpisah lewat status aset |

### 45.4 Walkthrough (data sintetis)

Data: Gudang Satu (`GDG-1`, cabang `CAB-1`) ke Gudang Tiga (`GDG-3`, cabang `CAB-2`); aset `G-1` Laptop, `G-2` Printer, `G-3` Monitor (semua `tersedia` di `GDG-1`); Pendamping `PEND-1` ("111 - Pendamping Satu"); admin "900 - Admin Aset". Nomor contoh: header `COMP202612001`, `no_trx` `GDG-01-202612001`.

#### Skenario A: semua normal
1. Admin membuat relokasi (jadwal 2026-12-20 09:30, "Ambil di gerbang."): header `menunggu_pengambilan`, tiga item `belum_dicek`, ketiga aset `dalam_relokasi` (lokasi masih `GDG-1`).
2. Pendamping checklist ambil: ketiganya normal → `menunggu_serah_tujuan`, `tgl_ambil`, `user_ambil = "111 - Pendamping Satu"`.
3. Pendamping checklist serah: ketiganya normal → `menunggu_rekonsiliasi`.
4. Admin menyetujui: ketiga aset `tersedia`, lokasi `GDG-3`, `id_cabang = CAB-2`, 3 baris log (`relokasi_gudang`, `kondisi_akhir = normal`), header `selesai`, `user_approval = "900 - Admin Aset"`.

#### Skenario B: sebagian rusak
Langkah 1–2 sama. Saat serah: `G-1` normal, `G-2` rusak ("Layar retak"), `G-3` normal. Approve: `G-1`, `G-3` tersedia @`GDG-3`; `G-2` berstatus `rusak` @`GDG-3` dengan `ket_rusak = "Layar retak"`; log `kondisi_akhir` normal, rusak, normal.

#### Skenario C: satu hilang saat ambil
Saat ambil: `G-3` hilang. Seketika: `G-3` berstatus `hilang`, pemegang `gudang`, tanpa lokasi, `ket_hilang = "Hilang pada transaksi relokasi gudang no GDG-01-202612001"`, `id_cabang` tetap `CAB-1`, item `G-3` memiliki `tgl_ditarik`, satu baris log hilang. Header `menunggu_serah_tujuan`. Checklist serah hanya memuat `G-1` dan `G-2`; mengirim id item `G-3` ditolak ("Aset pada checklist tidak termasuk relokasi ini atau sudah dilepas."). Approve hanya memproses `G-1` dan `G-2`.

#### Skenario D: semua hilang saat ambil
Saat ambil: ketiganya hilang. Ketiga aset hilang dan dilepas, header langsung `selesai` dengan `tgl_selesai`, tanpa serah dan approve (`user_approval` kosong); notifikasi `selesai_hilang` hanya ke admin.

#### Kasus gagal (pesan nyata)
| Langkah | Kondisi | Pesan |
|---|---|---|
| Buat | Tujuan sama dengan asal | "Gudang tujuan harus berbeda dari gudang asal." |
| Buat | Aset tidak tersedia di gudang asal | "Aset {id} tidak berstatus tersedia di gudang asal." |
| Buat | Aset sedang direlokasi ruangan | "Satu atau beberapa aset sedang diproses pada relokasi ruangan." |
| Ambil | Status bukan menunggu pengambilan | "Pengambilan hanya dapat dilakukan saat menunggu pengambilan." |
| Ambil | Aset rusak tanpa keterangan | "Keterangan kerusakan wajib diisi." |
| Ambil/serah | Bukan Pendamping | "Relokasi tidak ditemukan." |
| Serah | Status salah | "Serah hanya dapat dilakukan saat menunggu serah di gudang tujuan." |
| Approve | Status bukan rekonsiliasi | "Approve hanya dapat dilakukan saat menunggu rekonsiliasi." |
| Approve | Checklist serah kosong | "Checklist serah belum lengkap." |
| Semua | Aset diubah di luar flow | "Status aset {nama} sudah berubah atau tidak lagi dalam relokasi." |

### 45.5 Variasi
- Admin terbatas cabang: hanya gudang dan aset di cabangnya.
- Satu aset: sama dengan skenario A atau D dengan satu item.
- Gudang tujuan di cabang sama: `id_cabang` tidak berubah.

---

## 46. DB Impact

| Operasi | Tabel | Dampak |
|---|---|---|
| Buat | header +1, item +N, `asset_data` N baris diubah | Tulis |
| Ambil | item N baris diubah, header 1 baris, aset hilang + log | Tulis |
| Serah | item N baris diubah, header 1 baris | Tulis |
| Approve | `asset_data` N baris, `asset_trx_log` +N, header 1 baris | Tulis |
| Daftar dan detail | header, item | Baca (indeks §19) |
| Ringkasan | header | Baca; aman bila tabel belum ada |
| SQL deploy | 2 tabel baru, 1 `ALTER` pada `asset_trx_log` | Tidak ada migrasi data; `ALTER` membangun ulang tabel log |

Tidak ada backfill. Rollback: DROP item lalu header (terkomentar di SQL pertama) dan `MODIFY COLUMN` kebalikan (terkomentar di SQL kedua); rollback hanya aman bila belum ada data yang memakai nilai `relokasi_gudang`.

---

## 47. Checklist

- [x] Kode API (route, controller, model, enum, notifikasi) selesai
- [x] Kode mobile (service, model, BLoC, UI, rute, beranda, bahasa ID dan EN) selesai
- [x] DBML diperbarui
- [x] SQL ditulis (dua file) dengan guard dan rollback
- [x] Test API relokasi gudang lulus (26 test, 350 assertion) dan seluruh `tests/Asset` lulus (931 test)
- [x] Test routing lulus (602 route)
- [x] Dokumentasi v1.1 (MD dan HTML)
- [x] Mobile v1.1: menu Relokasi gabungan (tab Ruangan dan Gudang) dan form tambah dengan segmen Untuk; suite `test/asset` 1589 lulus, 5 gagal lama (dilaporkan sesi implementasi)
- [ ] SQL `sql-id-cabang-asset.sql` dijalankan (dependensi)
- [ ] SQL `sql-gdg01-relokasi-gudang.sql` dijalankan
- [ ] SQL `sql-gdg01-jenis-log-relokasi-gudang.sql` dijalankan (setelah SQL pertama, sebelum deploy API)
- [ ] Deploy API
- [ ] Alur A (§45.4) diuji di MariaDB dan perangkat nyata
- [ ] Test mobile relokasi gudang dijalankan ulang
- [ ] Alur admin gabungan (tab, segmen, kunci saat kirim) diuji di perangkat nyata
- [ ] Keputusan RISK-005, RISK-009, RISK-010 ditinjau
- [ ] Artifact diterbitkan (belum; `data-online` di indeks masih PENDING)

---

## 48. Changelog

| Versi | Tanggal | Perubahan |
|---|---|---|
| 1.0 | 2026-12-15 | Dokumen pertama: Relokasi Asset Gudang → Gudang (GDG-01). 10 endpoint, 4 status, dua checklist oleh PIC Pendamping, hasil mengikuti checklist serah, aset hilang dilepas saat ambil, kunci lintas flow dua arah, 17 risiko, 6 temuan, 26 skenario uji. Seluruh SQL belum dijalankan dan belum diuji di server |
| 1.1 | 2026-12-15 | Mengikuti perubahan mobile: menu **Relokasi Gudang** terpisah di grid Kelola Aset dihapus; menu **Relokasi** (grid admin kembali 5 menu) membuka halaman gabungan tab **Ruangan** dan **Gudang** (`HalamanAssetAdminRelokasiGabungan`); satu tombol **+** membuka form dengan segmen **Untuk: Ruangan / Gudang** (`HalamanAssetAdminAddRelokasiGabungan`, parameter `tertanam` pada kedua form), terkunci saat mengirim; event navigasi relokasi ruangan/gudang terpisah diganti `NavigateToAssetAdminRelokasiGabungan` dan `NavigateToAssetAdminAddRelokasi`; rute lama gudang menjadi alias; **Lihat semua** panel beranda membuka tab Gudang; test mobile dihitung ulang (59, 11, 7; gabungan 9 dan 7); skenario TC-27 sampai TC-30 ditambah. API dan DB tidak berubah |
