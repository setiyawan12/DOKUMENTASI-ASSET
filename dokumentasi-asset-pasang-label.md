# Dokumentasi Teknis & Manual Book — Pasang Label Asset (LBL)

> Dokumen ini disusun **dari source code lokal** (`API/` Lumen dan `MOBILE/` Flutter) per 16 Desember 2026: model, controller, route, DBML, SQL, halaman Flutter, dan test.
> Cakupan: **pemasangan label yang sudah dicetak** pada aset, beserta foto label dan foto aset. Pencetakan label dilakukan aplikasi web dan **tidak dibangun** di workspace ini. Bagian yang tidak ditemukan ditandai **⚠️ Belum ditemukan**.
> Contoh ID, nama, dan path pada payload adalah **data sintetis**.

---

## 1. Informasi Dokumen

| Informasi | Nilai |
|---|---|
| Nama Fitur | Pasang Label Asset (UI: **"Pasang Label"**, menu di beranda admin aset) |
| Kode Fitur | **LBL** (tanpa `no_trx`; bukan transaksi ber-approval) |
| Modul | Asset Management — Label Aset |
| Backend | Laravel **Lumen ^10.0**, PHP ^8.1, JWT, Query Builder |
| Database | `API/diagram-asset.dbml` (tanda `[NEW LBL]`) dan SQL manual `Claude outputs/sql-lbl-asset-label.sql` (**belum dijalankan**). Tidak ada migration Lumen |
| Mobile | Flutter (`professional_flutter_3_35`), `flutter_bloc`, `dio` |
| Web (cetak label) | ⚠️ Belum ditemukan: tidak ada source web di workspace |
| Test otomatis | API `tests/Asset/AssetLabelTest.php` (**13 test**, 139 assertion, lulus; dijalankan 16 Des 2026, PHP 8.2.31). Mobile `test/asset/asset_pasang_label_test.dart` (**16 test dieksekusi**, lulus; 16 Des 2026). Hasil suite terakhir yang dilaporkan: `tests/Asset` 956 lulus; `flutter test test/asset` 1617 lulus, 5 gagal lama |
| Status rilis | Belum di-commit, SQL belum dijalankan, **belum dicoba di server maupun perangkat** |
| Versi Dokumen | 1.0 |
| Tanggal Dokumentasi | 2026-12-16 |

---

## 2. Daftar Isi

1. Informasi Dokumen · 3. Quick Overview · 4. Ringkasan Fitur · 5. Tujuan · 6. Aktor · 7. Hak Akses · 8. Terminologi · 9. Business Rules · 10. Business Flow · 11. Flow per Role · 12. Flow Diagram · 13. Sequence Diagram · 14. Status · 15. State Transition · 16. Struktur Database · 17. Relasi · 18. Data Dictionary · 19. Index · 20. Backend Architecture · 21. Backend Logic · 22. Dampak asset_data · 23. API · 24. Detail API · 25. Mobile Architecture · 26. Mobile Screen · 27. Mobile → API · 28. API → Mobile · 29. Mapping Mobile→API→DB · 30. Mapping DB→API→Mobile · 31. Validation · 32. Error Handling · 33. Audit Trail · 34. Notification · 35. Security · 36. Manual Book · 37. Kondisi Button · 38. Testing · 39. Temuan Ketidaksesuaian · 40. Edge Case · 41. Risk · 42. Dependency · 43. Source Reference · 44. Developer Notes · 45. Traceability · 46. DB Impact · 47. Checklist · 48. Changelog

---

## 3. Quick Overview

| Item | Informasi |
|---|---|
| Feature | Pasang Label — petugas memindai QR label yang sudah ditempel, memotretnya, dan menandai cetakan itu `terpasang` |
| Actor | Admin Asset (petugas pemasang). Pencetak label memakai web |
| Main Table | `asset_label` (satu baris per cetakan) |
| Asset Master | `asset_data` (**hanya dibaca**) |
| Status | `tercetak → terpasang` |
| Isi QR | `kode_asset` polos. Label lama dan baru **tidak dapat dibedakan** dari QR-nya |
| Foto wajib | Foto label **setiap** pemasangan; foto depan pada pemasangan pertama atau saat memilih Foto ulang |
| Pasang ulang | Petugas memilih **"Pakai foto sebelumnya"** (path disalin) atau **"Foto ulang"** |
| Ditolak | Aset disposed atau terhapus (404), aset hilang (422) |
| API | **3 endpoint** di `asset/label` |
| Mobile Screen | Daftar label belum dipasang dan alur pemasangan (scan → konfirmasi → foto → simpan → hasil) |

```text
Web: cetak label  ->  INSERT asset_label (cetakan_ke = n, status tercetak)
   ▼
Petugas menempel label, buka Pasang Label, scan QR (kode_asset)
   ▼
Konfirmasi aset  ->  (bila sudah punya foto: pilih Pakai foto sebelumnya / Foto ulang)
   ▼
Foto label (wajib)  ->  Foto aset (bila perlu: depan wajib, samping dan belakang opsional)
   ▼
Simpan  ->  status terpasang, tgl_pasang, user_pasang
```

---

## 4. Ringkasan Fitur

Label aset dicetak di web lalu ditempel di barang. Fitur mobile ini mencatat bahwa label benar-benar sudah menempel, lengkap dengan bukti foto. Setiap cetakan adalah satu baris `asset_label`; label yang berlaku untuk sebuah aset adalah baris dengan `cetakan_ke` terbesar. Tidak ada kolom apa pun yang ditambahkan atau diubah di `asset_data`.

---

## 5. Tujuan Fitur

### 5.1 Tujuan Bisnis (diturunkan dari kode)

- Memastikan label yang sudah dicetak benar-benar terpasang pada aset yang tepat.
- Menyimpan bukti foto label dan foto aset beserta waktu dan petugasnya.
- Menampilkan sisa label yang belum dipasang.

### 5.2 Tujuan Sistem

- Menyimpan riwayat per cetakan tanpa menimpa baris atau file lama.
- Mencegah satu cetakan dipasang dua kali.

---

## 6. Aktor

| Aktor | Peran |
|---|---|
| Admin Asset | Melihat daftar, memindai, memotret, dan menyimpan pemasangan |
| Pencetak label (web) | Membuat baris `asset_label` berstatus `tercetak`. ⚠️ Modul web belum ditemukan |
| System | Validasi, simpan file, kunci baris, hitung sisa |

---

## 7. Hak Akses

| Aksi | Admin Asset | Selain admin |
|---|---|---|
| Daftar belum dipasang | Ya | 403 |
| Scan label | Ya | 403 |
| Pasang label | Ya | 403 |

Cakupan data dibatasi company dari JWT dan cabang admin (`asset_data.id_cabang`). Aset di luar cakupan diperlakukan seperti tidak ada (404). Menu **Pasang Label** hanya ada di beranda admin.

---

## 8. Terminologi

| Istilah | Arti |
|---|---|
| Cetakan | Satu kali pencetakan label sebuah aset, satu baris `asset_label` |
| `cetakan_ke` | Nomor urut cetakan per aset (1, 2, 3, ...) |
| Label berlaku | Baris dengan `cetakan_ke` terbesar |
| Foto label | Foto label yang sudah menempel pada barang |
| Foto aset | Foto depan, samping, belakang barang |
| Foto lama | Set foto aset dari cetakan terbaru yang punya `foto_depan` |

---

## 9. Business Rules

### BR-001 — Satu baris per cetakan
Belum ada baris berarti belum pernah dicetak. Status label sebuah aset mengikuti cetakan terbesar.

### BR-002 — Hanya cetakan terbaru yang bisa dipasang
Id cetakan lama ditolak: "Label ini sudah diganti cetakan yang lebih baru."

### BR-003 — Satu cetakan dipasang sekali
Status harus `tercetak`. Update bersyarat `WHERE status_label = 'tercetak'` menolak permintaan kedua.

### BR-004 — Foto label wajib setiap pemasangan

### BR-005 — Foto aset
Bila aset belum punya `foto_depan` di cetakan mana pun, foto depan wajib. Bila sudah punya, default-nya memakai foto lama (`pakai_foto_lama` = true); `false` mewajibkan foto depan baru. Samping dan belakang selalu opsional.

### BR-006 — Pakai foto lama menyalin path
Tiga kolom foto aset disalin dari sumber; file tidak diduplikasi dan unggahan foto aset yang ikut terkirim diabaikan.

### BR-007 — Aset yang dikecualikan
Aset terhapus (`tgl_delete` terisi) dan `disposed` dianggap tidak ada (404). Aset `hilang` ditolak 422: "Aset tercatat hilang, label tidak dapat dipasang." `status_asset` NULL tetap boleh.

### BR-008 — Tidak menyentuh `asset_data`
Pemasangan hanya mengubah satu baris `asset_label`.

### BR-009 — QR berisi kode polos
QR = `kode_asset`. Karena itu label lama dan label cetak ulang tidak dapat dibedakan lewat scan; server selalu memakai cetakan terbaru.

---

## 10. Business Flow

1. Web mencetak label (menambah baris `tercetak`).
2. Admin menempel label pada barang.
3. Mobile: scan QR → server menentukan `belum_dicetak`, `siap`, atau `terpasang`.
4. Bila `siap`: konfirmasi aset, foto, simpan.
5. Baris menjadi `terpasang`; daftar belum dipasang berkurang.

---

## 11. Flow Berdasarkan Role

### 11.1 Admin Asset
Daftar belum dipasang → Scan Label → konfirmasi → foto → simpan → pasang label berikutnya.

### 11.2 Pencetak (web)
Di luar cakupan. Kontrak yang diharapkan ada di §44.

### 11.3 System
Menolak aset di luar cakupan, mengunci baris aset dan label, menyimpan file, membersihkan file baru bila gagal.

---

## 12. Flow Diagram

```mermaid
flowchart TD
    A[Scan QR kode_asset] --> B{Aset ditemukan dan dalam cakupan}
    B -->|Tidak, terhapus, disposed| X[404 QR Tidak Dikenali]
    B -->|Hilang| H[422 pesan aset hilang]
    B -->|Ya| C{Label berlaku}
    C -->|Belum ada| D[belum_dicetak]
    C -->|terpasang| E[Label Sudah Terpasang]
    C -->|tercetak| F[Konfirmasi aset]
    F --> G{Aset sudah punya foto}
    G -->|Ya, pakai lama| I[Foto label]
    G -->|Belum atau foto ulang| J[Foto label lalu foto aset]
    I --> K[Simpan]
    J --> K
    K --> L[status terpasang]
```

---

## 13. Sequence Diagram

```mermaid
sequenceDiagram
    participant P as Petugas
    participant M as Mobile
    participant A as API
    participant D as Database
    P->>M: Scan QR
    M->>A: GET asset/label/scan
    A->>D: baca asset_data dan asset_label
    A-->>M: hasil siap, aset, label, foto lama
    P->>M: foto dan Simpan
    M->>A: POST asset/label/{id}/pasang
    A->>D: lock aset dan label
    A->>A: simpan file foto
    A->>D: UPDATE asset_label
    A-->>M: ringkasan dan sisa label
```

---

## 14. Status Transaksi

| `status_label` | Arti | Diisi oleh |
|---|---|---|
| (tidak ada baris) | Belum pernah dicetak | - |
| `tercetak` | Sudah dicetak, belum dipasang | Web |
| `terpasang` | Sudah dipasang dan difoto | API pasang |

---

## 15. State Transition

| Dari | Aksi | Ke |
|---|---|---|
| (tidak ada) | Cetak (web) | `tercetak`, `cetakan_ke` = 1 |
| `tercetak` | Pasang | `terpasang` |
| `terpasang` atau `tercetak` | Cetak ulang (web) | baris **baru** `tercetak`, `cetakan_ke` + 1 |

Tidak ada transisi balik dari `terpasang`, tidak ada pembatalan, tidak ada approval.

---

## 16. Struktur Database

Satu tabel baru: `asset_label`, dengan enum `status_label ('tercetak','terpasang')`, engine InnoDB, charset `latin1`.

### 16.1 Prasyarat, urutan jalan, dan rollback

1. `sql-lbl-asset-label.sql` memuat guard `SELECT` (tabel baru belum ada, `asset_data` ada).
2. Jalankan `CREATE TABLE`, lalu `SHOW CREATE TABLE` untuk verifikasi. Bila gagal error 1215 (FK), samakan charset/collate dengan `asset_data`.
3. Deploy API, lalu rilis mobile.
4. Rollback: `DROP TABLE asset_label` hanya bila tabel masih kosong.

File SQL **belum dijalankan**.

---

## 17. Relasi Database

| Dari | Ke | Jenis |
|---|---|---|
| `asset_label.id_asset_data` | `asset_data.id_asset_data` | Banyak ke satu (FK) |

`id_company` disaring di setiap query join.

---

## 18. Data Dictionary

### 18.1 asset_label

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id_asset_label` | varchar(50), PK | id_company + YYYYMM + 5 digit |
| `id_asset_data` | varchar(50) | Aset |
| `cetakan_ke` | int, default 1 | Urutan cetakan per aset |
| `status_label` | enum, default `tercetak` | Status cetakan |
| `foto_label` | varchar(255) | Wajib setiap pemasangan |
| `foto_depan` | varchar(255) | Wajib pada pemasangan pertama; disalin atau foto baru saat pasang ulang |
| `foto_samping`, `foto_belakang` | varchar(255) | Opsional |
| `keterangan` | varchar(255) | Catatan pemasangan |
| `id_company` | varchar(50) | Tenant |
| `tgl_input` | timestamp | Tanggal cetak (web) |
| `user_input` | varchar(255) | nik - nama pencetak |
| `tgl_pasang` | timestamp NULL | NULL = belum dipasang |
| `user_pasang` | varchar(255) | nik - nama petugas |

---

## 19. Database Index

| Index | Kolom | Fungsi |
|---|---|---|
| PRIMARY | `id_asset_label` | Akses baris |
| `uq_asset_label_cetakan` (unik) | `id_asset_data`, `cetakan_ke` | Cegah nomor cetakan ganda; dipakai mencari cetakan terbaru |

Tidak ada index pada `status_label` atau `id_company`.

---

## 20. Backend Architecture

| Lapisan | File |
|---|---|
| Route | `API/routes/modules/asset/RouteAsset.php` (group `label`) |
| Controller | `API/app/Http/Controllers/Asset/Admin/AssetAdminLabel_c.php` (turunan `Asset_c`) |
| Model | `API/app/Models/Asset/AssetLabel_m.php` (turunan `Asset_m`) |
| Penyimpanan foto | `API/app/Support/Asset/AssetImageStorage.php`, submodul `label` |

---

## 21. Backend Business Logic

### 21.1 Daftar — `getBelumDipasang`
Aset aktif dalam cakupan, bukan hilang, yang cetakan terbarunya masih `tercetak`. Urut `tgl_input` terbaru. Lokasi memakai nama lokasi; bila kosong, nama karyawan pemegang.

### 21.2 Scan — `scan`
Cari aset menurut `kode_asset` (baris pertama menurut `id_asset_data`), tolak bila hilang, lalu kembalikan hasil (`belum_dicetak` / `siap` / `terpasang`), `perlu_foto_aset`, `foto_aset_lama`, data aset, dan data label.

**Foto lama:** sumbernya cetakan terbaru yang punya `foto_depan`. Tanggal dan petugas diambil dari **cetakan terawal yang memakai path foto depan yang sama**, yaitu saat foto itu benar-benar diambil.

### 21.3 Pasang — `getKonteksPasang` lalu `pasang`
1. Controller: cek admin, ambil konteks (404 / 422 hilang), validasi input.
2. Model: petugas harus terdaftar admin aset.
3. Dalam satu transaksi DB: kunci baris aset, cek hilang, kunci label terbaru, cocokkan id, cek status `tercetak`, cek foto depan.
4. Unggah foto label. Salin path foto lama, atau unggah foto aset baru.
5. Update bersyarat; harus tepat satu baris.
6. Hitung sisa **di dalam** transaksi: tidak boleh ada query setelah commit, karena kegagalannya akan membuat controller menghapus foto yang sudah dipakai.

Bila gagal, hanya file yang diunggah pada permintaan itu yang dihapus. Path salinan tidak pernah ikut dibersihkan.

---

## 22. Dampak terhadap asset_data

Tidak berlaku: fitur hanya membaca `asset_data` (cakupan, status, nama, lokasi) dan tidak mengubah kolom apa pun.

---

## 23. API Documentation

| Kode | Method | Path | Fungsi |
|---|---|---|---|
| API-001 | GET | `asset/label/belum-dipasang` | Daftar label belum dipasang |
| API-002 | GET | `asset/label/scan` | Cek label dari kode aset |
| API-003 | POST | `asset/label/{id}/pasang` | Pasang label |

---

## 24. Detail Setiap API

### API-001 — Daftar belum dipasang

Query: `limit` (1–50, default 20), `offset` (≥ 0).

```json
{
  "code": "SUCCESS",
  "message": "Data label berhasil ditemukan.",
  "data": {
    "total": 1,
    "items": [
      {
        "id_asset_label": "C00120261200001",
        "id_asset_data": "C00120261100007",
        "kode_asset": "LPT2026110007",
        "nama_asset": "Laptop Dell Latitude 5440",
        "lokasi": "Gudang Utama",
        "tgl_cetak": "2026-12-16 08:10:00",
        "cetakan_ke": 1
      }
    ]
  }
}
```

### API-002 — Scan

Query: `kode_asset` (wajib, maks 64).

```json
{
  "code": "SUCCESS",
  "message": "Label aset berhasil ditemukan.",
  "data": {
    "hasil": "siap",
    "perlu_foto_aset": true,
    "foto_aset_lama": null,
    "asset": {
      "id_asset_data": "C00120261100007",
      "kode_asset": "LPT2026110007",
      "nama_asset": "Laptop Dell Latitude 5440",
      "kategori": "Laptop",
      "lokasi": "Gudang Utama"
    },
    "label": {
      "id_asset_label": "C00120261200001",
      "cetakan_ke": 1,
      "tgl_cetak": "2026-12-16 08:10:00",
      "tgl_pasang": "",
      "user_pasang": ""
    }
  }
}
```

`label` bernilai `null` bila `hasil` = `belum_dicetak`. Bila ada foto lama, `foto_aset_lama` berisi `foto_depan`, `foto_samping`, `foto_belakang` (URL, kosong bila tidak ada atau file tidak ditemukan), `tgl_foto`, dan `petugas`.

### API-003 — Pasang

| Field | Wajib | Keterangan |
|---|---|---|
| `foto_label` | Ya | base64, data-URI, atau file |
| `foto_depan` | Bersyarat | Wajib bila `perlu_foto_aset` atau `pakai_foto_lama` = false |
| `foto_samping`, `foto_belakang` | Tidak | |
| `pakai_foto_lama` | Tidak | boolean, default true; diabaikan pada pemasangan pertama |
| `keterangan` | Tidak | maks 255 |

```json
{ "foto_label": "<base64>", "foto_depan": "<base64>", "foto_samping": "<base64>", "keterangan": "Ditempel di tutup belakang" }
```

```json
{
  "code": "SUCCESS",
  "message": "Label berhasil dipasang.",
  "data": {
    "kode_asset": "LPT2026110007",
    "nama_asset": "Laptop Dell Latitude 5440",
    "tgl_pasang": "2026-12-16 09:02:11",
    "user_pasang": "199001 - Dewi Lestari",
    "jumlah_foto_aset": 2,
    "foto_aset_sudah_ada": false,
    "sisa_belum_dipasang": 0
  }
}
```

---

## 25. Mobile Architecture

| Lapisan | File (`MOBILE/lib/`) |
|---|---|
| Service | `Repository/Service/assetLabelApi.dart` |
| Model | `Repository/Model/Asset/mAssetLabel.dart` |
| BLoC | `Bloc/Asset/AssetLabelBloc.dart` (`AssetLabelListBloc`, `PasangLabelBloc`) |
| UI | `UI/Modul/Asset/Label/HalamanAssetLabel.dart`, `HalamanPasangLabel.dart`, `PasangLabelWidgets.dart` |
| Route | `/asset_admin_pasang_label` (daftar), `/asset_admin_pasang_label_proses` (alur) |
| Teks | grup `pasang_label` di `assets/{id,en}/asset.json` |

---

## 26. Mobile Screen

### 26.1 Daftar label belum dipasang
Angka total, kartu per label (kode, nama, lokasi, badge "Belum Dipasang"), muat lanjut 20 per halaman, tarik untuk muat ulang, tombol **Scan Label**. Daftar dimuat ulang setelah kembali dari alur.

### 26.2 Alur pemasangan

| Langkah | Isi |
|---|---|
| Scan | Scanner langsung terbuka; bisa ketik kode manual |
| Konfirmasi Aset | Nama, kode, kategori, lokasi, tanggal cetak; kartu foto lama dan pilihan bila ada |
| Foto Label | Satu foto wajib |
| Foto Aset | Depan wajib, samping dan belakang opsional (dilewati bila pakai foto lama) |
| Simpan | Ringkasan foto (ketuk untuk mengubah), keterangan opsional |
| Berhasil | Rincian dan sisa label |
| Label Sudah Terpasang | Tanggal dan petugas |
| QR Tidak Dikenali | QR tidak valid, beda perusahaan, tidak ditemukan, atau belum dicetak |

Indikator menampilkan 5 langkah, atau 4 bila memakai foto lama.

### 26.3 Beranda
Menu **Pasang Label** (ikon QR) di beranda admin, tanpa badge.

### 26.4 Kamera
`AssetKameraFoto` mengikuti setting kamera pengguna (`dataLogin.kamera`): `'2'` memakai kamera native, selain itu `ImagePicker` (kualitas 70, lebar maks 1280).

---

## 27. Mobile → API

| Aksi | Panggilan |
|---|---|
| Buka daftar / muat lanjut | `GET asset/label/belum-dipasang?limit=20&offset=n` |
| Scan atau ketik kode | `GET asset/label/scan?kode_asset=...` |
| Simpan | `POST asset/label/{id}/pasang` |
| Simpan gagal | Scan ulang otomatis; bila sudah `terpasang`, tampilkan halaman Label Sudah Terpasang |

Isi QR dibaca dengan `AssetScanResolver`: kode polos diterima; JSON lama `{kode_asset, id_company}` juga masih diterima dan ditolak bila company berbeda.

---

## 28. API → Mobile

| Respons | Tampilan |
|---|---|
| `hasil = siap` | Konfirmasi Aset |
| `hasil = terpasang` | Label Sudah Terpasang |
| `hasil = belum_dicetak` | QR Tidak Dikenali (minta cetak di web) |
| `NOT_FOUND` | QR Tidak Dikenali (aset tidak ditemukan) |
| Error lain (termasuk aset hilang) | Pesan di halaman Scan dan tombol Coba Lagi |
| `perlu_foto_aset` tidak dikirim | Dianggap true |

---

## 29. Mapping Mobile → API → Database

| Mobile | Field API | Kolom |
|---|---|---|
| Foto label | `foto_label` | `asset_label.foto_label` |
| Tampak depan | `foto_depan` | `foto_depan` |
| Samping | `foto_samping` | `foto_samping` |
| Belakang | `foto_belakang` | `foto_belakang` |
| Pilihan foto | `pakai_foto_lama` | tidak disimpan |
| Keterangan | `keterangan` | `keterangan` |
| (JWT) | - | `user_pasang`, `tgl_pasang` diisi server |

---

## 30. Mapping Database → API → Mobile

| Kolom | Field API | Tampilan |
|---|---|---|
| `cetakan_ke` | `label.cetakan_ke` | "cetakan ke n" |
| `tgl_input` | `tgl_cetak` | Dicetak |
| `tgl_pasang` | `label.tgl_pasang` | Tanggal dipasang |
| `user_pasang` | `label.user_pasang` | Petugas |
| `foto_depan` dkk. | `foto_aset_lama.*` | Pratinjau foto lama |
| `asset_kategori_m.nama_kategori` | `asset.kategori` | Kategori |
| `asset_lokasi_m.nama_lokasi` atau nama pemegang | `lokasi` | Lokasi |

---

## 31. Validation

### 31.1 Mobile
- Kode dari QR/ketikan: tidak kosong, tidak melebihi batas panjang, tanpa karakter kontrol.
- Lanjut dari Konfirmasi terkunci sampai memilih foto lama atau foto ulang.
- Foto label wajib; foto depan wajib bila foto aset diambil.
- Keterangan maks 255.

### 31.2 Backend — lihat §9 dan §24
File foto: JPEG/PNG/WebP, maks 5 MB, maks 25 juta piksel, MIME diperiksa dari isi.

### 31.3 Database
Enum `status_label`, unik `(id_asset_data, cetakan_ke)`, FK ke `asset_data`.

---

## 32. Error Handling

| Kondisi | HTTP | Kode / pesan |
|---|---|---|
| Bukan admin aset | 403 | `FORBIDDEN` |
| Kode/label tidak ada, di luar cakupan, terhapus, disposed | 404 | `NOT_FOUND` |
| Aset hilang | 422 | "Aset tercatat hilang, label tidak dapat dipasang." |
| Cetakan lama | 422 | "Label ini sudah diganti cetakan yang lebih baru." |
| Sudah dipasang | 422 | "Label ini sudah dipasang." |
| Input kurang | 422 | `VALIDATION_ERROR` per field |
| Foto tidak valid | 422 | `BUSINESS_RULE_VIOLATION` |
| Kegagalan sistem | 500 | `SYSTEM_ERROR`, dicatat di log, file baru dihapus |

Di mobile, foto tetap tersimpan di layar saat simpan gagal sehingga bisa dicoba lagi.

---

## 33. Audit Trail

Jejak ada di baris `asset_label`: `user_input`/`tgl_input` (cetak) dan `user_pasang`/`tgl_pasang` (pasang). Cetakan lama tidak diubah. Tidak ada entri `asset_trx_log`.

---

## 34. Notification

Tidak berlaku: kode tidak mengirim notifikasi; pemasangan dikerjakan langsung oleh admin tanpa pihak yang menunggu.

---

## 35. Security

- JWT dan cek admin aset di ketiga endpoint; company dan petugas diambil dari token, bukan input.
- Pembatasan cabang admin pada semua query aset.
- Nama file acak (32 hex) di `<id_company>/asset/label/` di bawah `UPLOAD_DIR`; tipe file diverifikasi dari isi.
- Kode aset dapat diketik manual, jadi pemasangan tidak membuktikan QR dipindai. Bukti fisiknya hanya foto label.

---

## 36. Manual Book User/Admin

### A. Melihat yang belum dipasang
1. Beranda Aset (admin) → **Pasang Label**.
2. Lihat jumlah dan daftar label yang belum dipasang.

### B. Memasang label
1. Tempel label pada barang, lalu ketuk **Scan Label**.
2. Pindai QR. Pastikan nama aset sesuai dengan barang di depan Anda.
3. Bila aset sudah punya foto, pilih **Pakai foto sebelumnya** atau **Foto ulang**.
4. Ambil foto label.
5. Ambil foto aset bila diminta (tampak depan wajib).
6. Tulis keterangan bila perlu, ketuk **Simpan Pemasangan**.
7. Ketuk **Pasang Label Berikutnya** atau **Selesai**.

### C. Bila muncul pesan
- "Label aset ini belum dicetak": cetak dulu di web.
- "Label Sudah Terpasang": tidak perlu dipasang lagi; cetak ulang dilakukan di web.
- "Aset tercatat hilang": selesaikan status aset lebih dulu.

---

## 37. Kondisi Button

| Layar | Tombol | Aktif bila |
|---|---|---|
| Daftar | Scan Label | Selalu |
| Scan | Buka Kamera | Tidak sedang mencari |
| Konfirmasi | Ya, Lanjut ke Foto | Tidak perlu memilih, atau sudah memilih |
| Foto Label | Lanjut | Foto label ada |
| Foto Aset | Lanjut | Foto label dan depan ada |
| Simpan | Simpan Pemasangan | Foto wajib lengkap dan tidak sedang menyimpan |
| Berhasil | Pasang Label Berikutnya, Selesai | Selalu |

Saat menyimpan, tombol kembali dan ketukan kedua diabaikan.

---

## 38. Testing Scenario

| ID | Skenario | Diuji oleh |
|---|---|---|
| TC-01 | Daftar memakai cetakan terbaru dan cakupan cabang/company | API |
| TC-02 | Scan: belum_dicetak, siap, terpasang, 404 | API |
| TC-03 | Pemasangan pertama mewajibkan foto; tidak bisa diulang | API |
| TC-04 | Pasang ulang menyalin foto lama dan mengabaikan unggahan | API |
| TC-05 | Pasang ulang gagal tidak menghapus file lama | API |
| TC-06 | Cetakan lama dan label di luar cakupan ditolak | API |
| TC-07 | Update bersyarat menolak label yang keburu terpasang | API |
| TC-08 | Gagal hitung sisa membatalkan pemasangan | API |
| TC-09 | Aset disposed dikecualikan, status NULL lolos | API |
| TC-10 | Aset hilang ditolak tanpa meninggalkan foto | API |
| TC-11 | Foto lama memakai tanggal dan petugas asli | API |
| TC-12 | Foto ulang mewajibkan depan dan menyimpan set lama | API |
| TC-13 | Penanda pakai foto lama diabaikan pada pemasangan pertama | API |
| TC-14 | Isi QR: JSON lama, rusak, beda company | Mobile |
| TC-15 | NOT_FOUND, belum dicetak, terpasang, gagal jaringan | Mobile |
| TC-16 | Foto wajib menahan langkah; pilihan foto lama / ulang | Mobile |
| TC-17 | Simpan ganda hanya sekali; simpan gagal lalu cek ulang | Mobile |
| TC-18 | Layar 320px, teks besar, keyboard; kunci teks id dan en | Mobile |

**Belum diuji:** server nyata, MariaDB (termasuk `lockForUpdate`), perangkat fisik, kamera dan scanner asli, label hasil cetak web.

---

## 39. Temuan Ketidaksesuaian

| ID | Temuan |
|---|---|
| INC-01 | Teks mobile halaman Label Sudah Terpasang menyebut cetak ulang di web "dengan mengisi alasan", tetapi `asset_label` tidak punya kolom alasan cetak ulang. `keterangan` diisi (ditimpa) saat pemasangan |

---

## 40. Edge Case

| Kasus | Perilaku |
|---|---|
| Cetak ulang saat petugas sedang mengisi | Simpan ditolak (cetakan lama) |
| Dua petugas memasang label sama | Yang kedua ditolak; mobile menampilkan Label Sudah Terpasang |
| Respons simpan putus | Mobile scan ulang dan menampilkan status sebenarnya |
| File foto lama hilang di server | Pratinjau kosong, tetapi **"Pakai foto sebelumnya" tetap bisa dipilih** dan path disalin |
| Label lama masih menempel di barang lain atau belum dilepas | Tidak terdeteksi; QR sama |
| Dua aset dengan `kode_asset` sama dalam satu company | Diambil `id_asset_data` terkecil |

---

## 41. Potential Bug / Technical Risk

### RISK-001 — SQL belum dijalankan (TINGGI)
Tanpa tabel `asset_label`, ketiga endpoint gagal. Jalankan SQL sebelum deploy API.

### RISK-002 — Belum dicoba di server dan perangkat, belum di-commit (TINGGI)

### RISK-003 — Penguncian belum teruji di MariaDB (SEDANG)
Test memakai SQLite, yang tidak menguji `lockForUpdate`. Unggah file terjadi selama baris terkunci.

### RISK-004 — Foto lama hilang tetap bisa disalin (SEDANG)

### RISK-005 — Keunikan `kode_asset` per company belum diverifikasi (SEDANG)
Bila ganda, scan dapat mengarah ke aset yang salah. Petugas harus mencocokkan nama di halaman Konfirmasi.

### RISK-006 — Charset latin1 (RENDAH–SEDANG)
`keterangan` yang berisi emoji kemungkinan ditolak database (belum diuji).

### RISK-007 — Web belum ada dan harus mengikuti kontrak (SEDANG)
File foto dipakai bersama antar cetakan; menghapus file milik satu cetakan dapat merusak cetakan lain.

### RISK-008 — Resolusi foto kamera native (RENDAH)
Pada Android dengan setting kamera native, foto sudah dikecilkan (sisi pendek sekitar 500px); keterbacaan label belum diuji.

---

## 42. Dependency

| Komponen | Dipakai untuk |
|---|---|
| `Asset_c` / `Asset_m` | Cek admin, cabang, unggah dan pembersihan file |
| `Uploads_c` + `UPLOAD_DIR` | Simpan, cek, URL, hapus file |
| `AssetScanner`, `AssetScanResolver`, `showAssetKodeManualSheet` | Scan dan baca kode |
| `AssetKameraFoto` | Ambil foto |
| Aplikasi web | Membuat baris cetakan |

---

## 43. Source Code Reference

| File | Isi |
|---|---|
| `API/app/Models/Asset/AssetLabel_m.php` | Daftar, scan, pasang |
| `API/app/Http/Controllers/Asset/Admin/AssetAdminLabel_c.php` | Validasi dan respons |
| `API/routes/modules/asset/RouteAsset.php` | Group `label` |
| `API/app/Support/Asset/AssetImageStorage.php` | Submodul `label` |
| `API/tests/Asset/AssetLabelTest.php` | 13 test |
| `API/diagram-asset.dbml` | `asset_label`, enum `status_label` |
| `Claude outputs/sql-lbl-asset-label.sql` | DDL |
| `MOBILE/lib/Bloc/Asset/AssetLabelBloc.dart` | State daftar dan alur |
| `MOBILE/lib/Repository/Model/Asset/mAssetLabel.dart` | Model |
| `MOBILE/lib/Repository/Service/assetLabelApi.dart` | Panggilan API |
| `MOBILE/lib/UI/Modul/Asset/Label/` | Tiga file UI |
| `MOBILE/test/asset/asset_pasang_label_test.dart` | 16 test |

---

## 44. Developer Notes

### 44.1 Keputusan desain

- Satu baris `asset_label` per cetakan (`cetakan_ke`); tidak ada data label di `asset_data`.
- QR = `kode_asset` polos, sehingga label lama dan baru tidak dapat dibedakan.
- Foto label wajib pada setiap cetakan.
- Saat pasang ulang petugas memilih **Pakai foto sebelumnya** (path disalin) atau **Foto ulang**.
- Disposed dikecualikan (404), hilang ditolak (422).

### 44.2 Kontrak untuk aplikasi web (belum dibangun)

- Cetak = tambah baris: `cetakan_ke` terbesar milik aset + 1, `status_label` = `tercetak`, isi `id_company`, `tgl_input`, `user_input`.
- QR hanya berisi `kode_asset`.
- Saat menampilkan foto, ambil tanggal dan petugas foto dari **baris terawal yang memegang foto tersebut**, bukan dari baris terbaru.
- **Jangan menghapus file foto** yang masih dipakai baris lain (path dibagi antar cetakan).

---

## 45. End-to-End Traceability

### 45.1 Jejak ujung ke ujung

| Langkah | Mobile | API | Database |
|---|---|---|---|
| Daftar | `AssetLabelListBloc` | `getBelumDipasang` | baca |
| Scan | `PasangLabelDipindai` | `scan` | baca |
| Simpan | `PasangLabelSimpan` | `pasang` | update `asset_label` |

### 45.2 Penentu hasil

Status ditentukan cetakan terbaru; foto aset yang berlaku ditentukan cetakan terbaru yang punya `foto_depan`.

### 45.3 Kunci lintas flow

Tidak berlaku: pemasangan label tidak mengunci aset dari flow lain karena tidak mengubah status atau posisi aset.

### 45.4 Walkthrough Lengkap dengan Contoh Data

Skenario: company `C001`, petugas `199001 - Dewi Lestari` (admin aset), aset **Laptop Dell Latitude 5440** kode `LPT2026110007` di Gudang Utama. Seluruh data sintetis.

#### Data awal

`asset_data`: `C00120261100007`, status `tersedia`. Web baru saja mencetak label:

| id_asset_label | cetakan_ke | status_label | foto_label | foto_depan | tgl_pasang |
|---|---|---|---|---|---|
| C00120261200001 | 1 | tercetak | (kosong) | (kosong) | NULL |

#### Langkah 1 — Buka daftar

- **Mobile:** menu Pasang Label.
- **Dikirim:** `GET asset/label/belum-dipasang?limit=20&offset=0`.
- **Diterima:** `total` 1, satu kartu "Belum Dipasang".

#### Langkah 2 — Scan

- **Mobile:** Scan Label, QR terbaca `LPT2026110007`.
- **Dikirim:** `GET asset/label/scan?kode_asset=LPT2026110007`.
- **Diproses:** aset dalam cakupan, bukan hilang; label terbaru cetakan 1 `tercetak`; belum ada foto.
- **Diterima:** `hasil: siap`, `perlu_foto_aset: true`, `foto_aset_lama: null`. Indikator "Langkah 2 dari 5".

#### Langkah 3 — Foto

- **Mobile:** Ya, Lanjut ke Foto → foto label → foto depan dan samping (belakang dilewati).
- **Dikirim:** belum ada panggilan.

#### Langkah 4 — Simpan

- **Dikirim:** `POST asset/label/C00120261200001/pasang` dengan `foto_label`, `foto_depan`, `foto_samping`, `keterangan`.
- **Diproses:** kunci aset dan label, unggah tiga file, update bersyarat, hitung sisa.
- **Hasil DB:**

| Kolom | Nilai |
|---|---|
| `status_label` | `terpasang` |
| `foto_label` | `C001/asset/label/a1f0...c9.jpg` |
| `foto_depan` | `C001/asset/label/7be2...14.jpg` |
| `foto_samping` | `C001/asset/label/03dd...8a.jpg` |
| `foto_belakang` | (kosong) |
| `tgl_pasang` | `2026-12-16 09:02:11` |
| `user_pasang` | `199001 - Dewi Lestari` |

`asset_data` tidak berubah.

- **Diterima:** `jumlah_foto_aset` 2, `foto_aset_sudah_ada` false, `sisa_belum_dipasang` 0.

#### Variasi A — Cetak ulang, Pakai foto sebelumnya

Label rusak; web mencetak baris kedua:

| id_asset_label | cetakan_ke | status_label |
|---|---|---|
| C00120261200001 | 1 | terpasang |
| C00120261200042 | 2 | tercetak |

1. Scan mengembalikan `siap`, `perlu_foto_aset: false`, dan `foto_aset_lama` (tanggal 2026-12-16 09:02, petugas Dewi Lestari).
2. Petugas memilih **Pakai foto sebelumnya**; indikator menjadi 4 langkah; hanya foto label diambil.
3. Dikirim: `{"foto_label": "<base64>", "pakai_foto_lama": true}`.
4. Baris cetakan 2: `foto_label` baru, `foto_depan` dan `foto_samping` = **path yang sama** dengan cetakan 1. Baris cetakan 1 tidak berubah.
5. Diterima: `jumlah_foto_aset` 0, `foto_aset_sudah_ada` true.

#### Variasi B — Cetak ulang, Foto ulang

1. Petugas memilih **Foto ulang**; 5 langkah; foto depan wajib.
2. Dikirim: `{"foto_label": "<base64>", "foto_depan": "<base64>", "pakai_foto_lama": false}`.
3. Baris cetakan 2 menyimpan foto baru; samping dan belakang kosong (tidak diambil, tidak disalin). File cetakan 1 tetap ada.
4. Cetakan berikutnya menawarkan set baru ini sebagai foto lama.

#### Kasus gagal

| Situasi | Respons | Tampilan |
|---|---|---|
| Aset `disposed` | 404 | QR Tidak Dikenali |
| Aset `hilang` | 422 | Pesan di halaman Scan |
| Belum pernah dicetak | 200 `belum_dicetak` | QR Tidak Dikenali |
| Simpan id cetakan 1 setelah cetakan 2 ada | 422 | Pesan error; scan ulang untuk cetakan baru |
| Foto depan bukan gambar | 422 | Pesan error; file yang sempat tersimpan dihapus |

#### Ringkasan

Satu pemasangan = satu update pada satu baris `asset_label` ditambah file foto baru. Foto lama disalin sebagai path, tidak pernah digandakan atau dihapus oleh fitur ini.

---

## 46. Ringkasan Database Impact

| Tabel | Operasi |
|---|---|
| `asset_label` | SELECT, UPDATE (INSERT oleh web) |
| `asset_data`, `asset_kategori_m`, `asset_lokasi_m`, `data_karyawan` | SELECT |

---

## 47. Checklist Implementasi

### Database
- [x] DBML `asset_label` dan enum `status_label`
- [x] File SQL ditulis
- [ ] SQL dijalankan

### Backend
- [x] Tiga endpoint, model, controller, submodul foto `label`
- [x] 13 test lulus
- [ ] Diuji di server MariaDB

### Mobile
- [x] Daftar, alur pemasangan, menu beranda, teks id/en
- [x] 16 test lulus
- [ ] Diuji di perangkat

### Rilis
- [ ] Commit
- [ ] Modul cetak web
- [ ] Verifikasi keunikan `kode_asset` per company

### Documentation
- [x] MD dan HTML v1.0

---

## 48. Changelog

| Versi | Tanggal | Perubahan |
|---|---|---|
| 1.0 | 2026-12-16 | Dokumen pertama Pasang Label (LBL) |
