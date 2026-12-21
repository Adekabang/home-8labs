---
title: "Tagihan, paket, dan faktur"
description: "Gunakan Client Panel sebagai acuan harga dan pembayaran layanan 8Labs."
contentId: "customer-billing-plans-overview"
owner: "8Labs support"
reviewedVersion: "LabsPanel 6.0.43"
reviewedDate: "2026-12-21"
translationStatus: "translated"
---

**Pembaca:** pemegang akun layanan atau kontak penagihan yang diberi izin.
Untuk layanan 8Labs, [Client Panel](https://my.8labs.id) menjadi acuan stok, harga, pembayaran, dan faktur saat ini.
[Cloud Panel](https://cloud.8labs.id) mengontrol pengoperasian server, bukan pengganti pembayaran layanan bertagihan eksternal.

## Periksa ketentuan produk yang dibeli

Setiap keluarga produk dapat memakai satuan tagihan dan hak jaringan yang berbeda.
Sebagian penawaran memakai LAB Coin; jangan menganggap semua layanan memakai koin atau model perpanjangan yang sama.
Periksa ringkasan pembayaran saat ini, bukan tabel harga lama.
Periksa vCPU, memori, penyimpanan, kuota transfer, jenis IP, masa layanan, pajak, dan ketentuan perpanjangan.
Jangan menyimpulkan kebijakan pengembalian dana, jaminan uptime, atau hak cadangan dari panduan perangkat lunak ini.

Bagikan tautan produk awal. Tautan pemesanan dapat menyimpan pilihan paket dan opsi produk. Saat membuka kembali tautan, pilih ulang sistem operasi dan masukkan nama host (hostname). Formulir saat ini tidak mencantumkan kata sandi VM atau nama host di URL.

Tautan lama masih bisa memuat data pribadi. Jika Anda pernah membagikan tautan berisi kata sandi VM, segera ganti kata sandi tersebut di dalam VM. Jangan kirim tautan lama dalam tiket bantuan.

## Bayar dan periksa konfirmasinya

1. Masuk ke Client Panel dengan akun layanan.
2. Buka pesanan atau faktur yang dituju.
3. Pastikan jumlah, mata uang atau satuan tagihan, dan referensinya.
4. Pilih metode pembayaran yang tersedia.
5. Ikuti petunjuk pembayarannya.
6. Kembali ke faktur dan periksa status konfirmasi.

Pembayaran yang dikirim ke bank atau gateway belum tentu sudah dikonfirmasi di Client Panel.
Jangan membayar ulang hanya karena penyediaan server masih mengantre.
Jika status tetap tertunda, kirim referensi faktur dan waktu pembayaran melalui dukungan privat.
Jangan memublikasikan bukti transfer, rincian rekening, atau tautan pembayaran.

## Pantau pesanan sampai VM siap

Buka **Services** di Client Panel. Pilih ID layanan yang tertera pada pesanan. Dua layanan bisa memakai hostname yang sama. Biarkan halaman layanan terbuka agar Anda dapat melihat perubahan status.

| Status | Tindakan |
| --- | --- |
| **Awaiting activation** atau **Waiting for a provisioning worker** | Periksa faktur sekali. Pesanan yang sudah dibayar masih bisa menunggu giliran. |
| **Creating your VM and installing the OS** | Tunggu hingga instalasi selesai. Tautan ke server belum tersedia. |
| **VM ready** | Pilih **Go to Server**. Selesaikan autentikasi dua faktor jika diminta. Periksa server, status daya, dan alamat IP. |
| **Provisioning needs attention** | Kirim ID layanan dan referensi faktur ke dukungan melalui kanal privat. Jangan memesan atau membayar lagi. |

Jika tautan masuk kedaluwarsa, buka kembali layanan yang sama. Pilih **Go to Server** lagi. Jangan bagikan tautan masuk. Jika VM lain terbuka, jangan ubah apa pun. Hubungi dukungan.

## Temukan faktur dan data penagihan

Buka bagian layanan atau faktur di Client Panel.
Gunakan tampilan atau unduhan faktur yang tersedia, lalu periksa data yang tercatat.
Minta koreksi kepada dukungan melalui proses resmi jika faktur tidak akurat.
Jangan mengubah faktur unduhan untuk menyesatkan asal dokumen.
Pajak dan persyaratan faktur mengikuti layanan serta kebijakan penyedia yang berlaku.

## Ubah sumber daya atau perpanjang layanan

Periksa pilihan perubahan atau perpanjangan yang ditawarkan di Client Panel.
Pastikan tanggal berlaku, selisih harga, batas disk, tambahan jaringan, dan dampak waktu henti sebelum menyetujui.
Paket yang lebih besar tidak membuktikan seluruh partisi tamu tumbuh otomatis.
Perubahan IP utama atau folder di Cloud Panel bukan persetujuan perubahan paket penyedia.

Bedakan tahap faktur lunas, paket tujuan tercatat, operasi sumber daya diterima, dan sumber daya VM efektif terkonfirmasi. Faktur lunas atau paket tersimpan tidak membuktikan perubahan CPU, RAM, atau disk selesai.

Tunggu operasi sumber daya yang disetujui. Lakukan shutdown terkendali lalu startup hanya jika operasi saat ini atau dukungan mengizinkannya. **Restart** tidak setara. Verifikasi sumber daya VM efektif setelah selesai, lalu periksa ukuran partisi tamu secara terpisah.

Jika operasi tertunda atau hasilnya belum diketahui, hubungi dukungan sebelum perubahan lain. Jangan mengirim ulang perubahan yang mengalami timeout, membayar ulang, atau menerapkan target sumber daya lama. Muat ulang dan minta peninjauan jika paket tujuan berubah.

## Hentikan, batalkan, atau minta peninjauan pengembalian dana

**Pembatalan langsung menghapus VM beserta datanya.** Simpan salinan data di luar VM terlebih dahulu. Periksa ID layanan dan waktu pembatalan sebelum mengonfirmasi.

**Cancellation received. Removing your VM.** berarti penghapusan masih berlangsung. Tunggu hingga muncul **Cancelled. VM removed.** Jika halaman meminta Anda memeriksa penghapusan, kirim ID layanan ke dukungan. Penghapusan VM tidak menjamin pengembalian dana.

Server yang mati tetap menyimpan sumber daya dan belum tentu berhenti ditagih.
Menghapus server dapat menghancurkan data tanpa membatalkan layanan penyedia.
Gunakan proses pembatalan Client Panel atau minta dukungan menjelaskan tindakan yang mengakhiri kewajiban layanan.
Simpan cadangan independen sebelum penghentian layanan.
Penghapusan tidak otomatis mengembalikan sisa pembayaran; kegagalan instalasi juga tidak otomatis memicu pengembalian dana.
Dukungan perlu memeriksa pesanan asli dan kebijakan yang berlaku.

## Pesan dan penawaran opsional

Periksa alamat kontak serta preferensi notifikasi layanan.
Email yang tidak diterima bukan bukti bahwa faktur atau perpanjangan tidak ada.
Kredit referral, saldo promosi, dan kredit layanan hanya berlaku jika penawaran saat ini menyatakannya.
Jangan menganggap kredit dapat dipindahtangankan atau ditarik tunai.

## Tagihan bawaan LabsPanel yang opsional

Perangkat lunak LabsPanel dapat menyediakan dompet, penetapan paket, pengukuran penggunaan, dan periode prabayar jika diaktifkan.
Kemampuan itu tidak berarti dompet tersebut menjadi jalur pembayaran layanan 8Labs Anda.
**Jangan membayar dua kali:** tanyakan kepada dukungan sebelum memakai dompet Cloud Panel untuk layanan bertagihan eksternal.
Server yang dikelola eksternal dapat sengaja tidak memiliki paket tagihan bawaan atau kontrol hapus mandiri.
Menonaktifkan tagihan bawaan tidak menghapus faktur, riwayat, atau kewajiban pembayaran yang sudah ada.
Akses organisasi ke server tidak otomatis memindahkan kepemilikan faktur penyedia.

[Pesanan dan akses pertama](/id/docs/getting-started/intro/) · [Dukungan](/id/docs/help/contact/)
