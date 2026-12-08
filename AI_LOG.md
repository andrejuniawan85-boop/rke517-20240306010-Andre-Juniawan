# AI Log — V0.2 Tracer Log Tebet

## Tujuan
Mencatat bantuan AI dalam pemeriksaan dan perbaikan fitur form peminjaman folder V0.2.

## Pemeriksaan awal
File yang diperiksa: `app/index.html` pada branch `v0.2-form`.

Kondisi awal yang ditemukan:
- Form menggunakan dua kolom pada layar lebar.
- Validasi belum menampilkan pesan kesalahan khusus untuk setiap kolom.
- Pesan sukses hanya menampilkan nomor folder.
- File aplikasi yang sama ditemukan di `app/index.html` dan `docs/index.html`.

## Perbaikan kode
Pada 8 Desember 2026 dilakukan perubahan berikut:
- Mengubah form menjadi satu kolom.
- Menambahkan validasi per kolom wajib: nomor folder, tanggal dipinjam, unit/poli, dan nama peminjam.
- Memeriksa nilai teks setelah `trim()` agar isian yang hanya berisi spasi ditolak.
- Menampilkan pesan kesalahan pada kolom terkait dan mengarahkan fokus ke kolom pertama yang belum lengkap.
- Mengubah pesan sukses agar memuat nomor folder, unit/poli, dan tanggal dalam format tanggal Indonesia.
- Mempertahankan status otomatis `Dipinjam` dan penyimpanan melalui `localStorage`.
- Menetapkan `app/index.html` sebagai satu-satunya file sumber aplikasi dan menghapus salinan duplikat `docs/index.html`.
- Memperbarui instruksi v0.2 agar sesuai dengan kriteria review.

## Pengujian yang masih harus dilakukan
Pengujian browser berikut belum diklaim selesai dan perlu dilakukan secara manual:
- Simpan satu data fiktif dan pastikan pesan sukses serta status `Dipinjam` tampil.
- Muat ulang halaman dan pastikan data tetap tersimpan.
- Uji setiap kolom wajib dalam kondisi kosong dan hanya berisi spasi.
- Uji navigasi menggunakan keyboard (Tab dan Shift+Tab).
- Uji tampilan pada zoom 200%.
- Lampirkan bukti pengujian yang benar-benar dilakukan pada Pull Request.

## Batasan
Perubahan kode sudah dikirim ke branch `v0.2-form`. Catatan ini tidak menyatakan bahwa pengujian browser atau seluruh kriteria penerimaan telah lulus.