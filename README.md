# QuestFirebase_0010

Aplikasi Android data siswa (tambah, lihat, edit, hapus) dengan Jetpack Compose dan Cloud Firestore.

## Menjalankan

1. Buka proyek di Android Studio, lalu tunggu Gradle sync selesai.
2. Jalankan di emulator atau HP (minimal Android 8.1 / API 27) dengan internet aktif.

Rules Firestore ada di `firestore.rules`. Koleksi `siswa` terbuka tanpa login, jadi gunakan data contoh saja.

## Hasil pengujian

Diuji pada 25 Desember 2026 di emulator Pixel 8a (Android 17) dengan build debug. Hasil tambah, edit, dan hapus dicocokkan langsung dengan isi Firestore.

| No | Kasus uji | Hasil |
|---|---|---|
| 1 | Home terbuka saat data kosong | Lulus |
| 2 | Entry: Simpan nonaktif saat form kosong, terisi sebagian, atau nama hanya spasi | Lulus |
| 3 | Entry: data lengkap tersimpan dan tampil di Home | Lulus |
| 4 | Home menampilkan lebih dari satu data | Lulus |
| 5 | Detail menampilkan data yang dipilih | Lulus |
| 6 | Edit: form terisi data lama | Lulus |
| 7 | Edit: Simpan nonaktif saat alamat dikosongkan | Lulus |
| 8 | Edit: perubahan tersimpan | Lulus |
| 9 | Hapus: dialog konfirmasi muncul | Lulus |
| 10 | Hapus: pilih Tidak, data tetap ada | Lulus |
| 11 | Hapus: pilih Ya, data terhapus | Lulus |
| 12 | Tombol kembali dari Entry, Detail, dan Edit | Lulus |
| 13 | Data tetap ada setelah aplikasi dibuka ulang | Lulus |
| 14 | Isian form bertahan saat layar diputar | Lulus |
| 15 | Simpan ditekan dua kali dengan cepat, hanya satu data dibuat | Lulus |
| 16 | Offline: Home menampilkan data dari cache | Lulus |
| 17 | Offline: data yang disimpan terkirim setelah online | Lulus, dengan catatan |
| 18 | Nama lebih dari 100 karakter (ditolak rules Firestore) | **Gagal: aplikasi crash** |
| 19 | Membuka data yang sudah dihapus dari perangkat lain | **Gagal: aplikasi crash** |

### Masalah yang diketahui

- **Kasus 18:** `EntryViewModel.addSiswa()` tidak menangani error saat Firestore menolak data.
- **Kasus 19:** `HalamanDetail` memakai `siswa!!`, padahal datanya bisa `null`.
- **Kasus 17:** selama offline, form tetap terbuka tanpa pesan apa pun sampai koneksi kembali.
- **Belum diuji:** tampilan loading, layar error, serta membuka Detail, edit, dan hapus saat offline.

## Screenshot

### Home dan tambah data

| Home kosong | Form kosong | Terisi sebagian | Terisi lengkap |
|---|---|---|---|
| <img src="docs/screenshots/01-home-kosong.png" width="200" alt="Home kosong"> | <img src="docs/screenshots/02-entry-kosong.png" width="200" alt="Form entry kosong"> | <img src="docs/screenshots/03-entry-sebagian.png" width="200" alt="Form entry terisi sebagian"> | <img src="docs/screenshots/04-entry-lengkap.png" width="200" alt="Form entry lengkap"> |

| Setelah tambah | Dua data | Simpan ditekan dua kali |
|---|---|---|
| <img src="docs/screenshots/05-home-setelah-tambah.png" width="200" alt="Home setelah tambah data"> | <img src="docs/screenshots/06-home-dua-data.png" width="200" alt="Home dengan dua data"> | <img src="docs/screenshots/21-tekan-dua-kali.png" width="200" alt="Hanya satu data Dobel dibuat"> |

### Detail dan edit

| Detail | Form edit | Alamat dikosongkan | Alamat diubah | Setelah edit |
|---|---|---|---|---|
| <img src="docs/screenshots/07-detail.png" width="180" alt="Detail siswa"> | <img src="docs/screenshots/08-edit-awal.png" width="180" alt="Form edit berisi data lama"> | <img src="docs/screenshots/09-edit-validasi.png" width="180" alt="Simpan nonaktif saat alamat kosong"> | <img src="docs/screenshots/10-edit-diubah.png" width="180" alt="Alamat diubah"> | <img src="docs/screenshots/11-home-setelah-edit.png" width="180" alt="Home setelah edit"> |

### Hapus

| Konfirmasi | Pilih Tidak | Pilih Ya |
|---|---|---|
| <img src="docs/screenshots/12-dialog-hapus.png" width="200" alt="Dialog konfirmasi hapus"> | <img src="docs/screenshots/13-batal-hapus.png" width="200" alt="Data tetap ada"> | <img src="docs/screenshots/14-home-setelah-hapus.png" width="200" alt="Data terhapus dari Home"> |

### Offline

| Home offline | Menyimpan saat offline | Setelah online |
|---|---|---|
| <img src="docs/screenshots/17-home-offline.png" width="200" alt="Home saat offline"> | <img src="docs/screenshots/18-simpan-offline.png" width="200" alt="Form tetap terbuka saat offline"> | <img src="docs/screenshots/19-kembali-online.png" width="200" alt="Data terkirim setelah online"> |

### Rotasi dan crash

| Rotasi layar (kasus 14) | Data sudah dihapus (kasus 19) |
|---|---|
| <img src="docs/screenshots/15-rotasi.png" width="400" alt="Form saat layar diputar"> | <img src="docs/screenshots/22-data-sudah-dihapus.png" width="200" alt="Aplikasi crash"> |
