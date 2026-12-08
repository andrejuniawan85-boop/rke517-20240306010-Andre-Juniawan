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

## Pembaruan pekerjaan lanjutan

- Menambahkan pemeriksaan tanggal kalender pada `app/index.html`: tanggal harus cocok dengan tahun, bulan, dan hari yang benar, bukan sekadar pola `YYYY-MM-DD`.
- Menambahkan laporan status pengujian di `docs/testing/v0.2-test-report.md`. Semua skenario browser, screenshot, navigasi keyboard, dan zoom 200% secara eksplisit dicatat **belum diuji** karena sesi ini tidak memiliki kendali browser untuk menjalankannya.
- Belum melakukan sinkronisasi/merge `main` ke `v0.2-form`. Perbandingan GitHub menunjukkan branch diverged (11 commit di depan, 5 di belakang); tanpa akses untuk membaca seluruh tree dan melakukan resolusi merge secara aman, tidak dibuat merge commit atau perubahan paksa pada branch.
- Tidak mengerjakan fitur v0.3 dan tidak melakukan merge PR.

- Pengguna mengirim screenshot halaman aplikasi yang memperlihatkan satu catatan tersimpan: Folder 111333, poli umum, tanggal 2026-08-12, peminjam budi, catatan kontrol, status Dipinjam. Laporan pengujian diperbarui untuk mencatat bukti tampilan daftar tersimpan tersebut. Screenshot belum diunggah sebagai file ke repositori; bukti proses simpan, pesan sukses, dan reload masih belum terlihat pada screenshot.


## Sinkronisasi branch dengan main

- Pada 8 Desember 2026, branch `v0.2-form` disinkronkan dengan commit terbaru `main` melalui merge commit `5b1158fd24c3d0abd896c5e40f8cba4604b788c5`.
- README.md dan docs/PRD.md kemudian disamakan kembali dengan versi terbaru `main`, agar perubahan v0.2 tidak mengembalikan dokumentasi proyek ke versi lama.
- Mempertahankan `app/index.html`, instruksi v0.2, laporan pengujian, dan catatan AI pada branch PR.
- Pemeriksaan GitHub setelah sinkronisasi menunjukkan branch `v0.2-form` ahead 18 dan behind 0 dari `main`; PR dilaporkan mergeable=true.
- Sinkronisasi ini tidak menggabungkan PR ke `main`. Pengujian browser lanjutan dan screenshot pesan sukses/reload/validasi/keyboard/zoom masih perlu dilengkapi secara nyata.

# AI Log — V0.3 Tracer Log Tebet

## Tujuan
Mencatat pemeriksaan dan perbaikan fitur daftar, pencarian, edit, dan pengembalian folder pada PR #3.

## Pemeriksaan awal
- Branch: `v0.3-list-return`.
- File aplikasi: `app/index.html`.
- Instruksi: `docs/agent/INSTRUCTION_v0.3.md`.
- Fitur yang diperiksa: daftar terbaru, pencarian parsial nomor folder/status, edit, batal, dan catat kembali.

## Perbaikan kode yang dilakukan
Pada 8 Desember 2026:
- Memperbaiki event delegation pada tombol Edit dan Catat kembali agar klik pada elemen di dalam tombol tetap ditangani.
- Meng-escape ID record ketika dirender ke atribut tombol.
- Memeriksa kolom wajib pada form edit setelah `trim()`, sehingga input kosong atau hanya spasi ditolak.
- Menambahkan penanganan kegagalan penyimpanan localStorage pada aksi edit dan catat kembali.
- Menghasilkan tanggal kembali dari komponen tanggal lokal, bukan UTC, untuk menghindari pergeseran tanggal akibat zona waktu.
- Menambahkan laporan pengujian pada `docs/testing/v0.3-test-report.md`.

## Sinkronisasi dengan main
- Branch `v0.3-list-return` disinkronkan dengan commit `main` yang diperiksa pada awal pekerjaan.
- Perubahan roadmap dari PR diselaraskan dengan roadmap terbaru dari `main`.
- Branch setelah sinkronisasi berada 5 commit di depan dan 0 commit di belakang `main` menurut perbandingan GitHub.

## Status pengujian
- Pemeriksaan source code dilakukan.
- Pengujian interaksi browser belum dilakukan dalam sesi ini.
- Belum ada screenshot browser yang dilampirkan.
- Skenario daftar, pencarian, no-match, edit/simpan, batal, catat kembali, persistensi setelah reload, dan catatan lain yang tetap Dipinjam masih harus diuji manual.
- Laporan pengujian tidak menyatakan skenario tersebut lulus.

## Batasan
Tidak dilakukan merge PR #3 ke `main`. Approval dan merge tetap menunggu review buddy dan hasil pengujian nyata.
