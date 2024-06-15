* [Update Versi Ebilling](https://github.com/GMDP-Developers/Billing-ISP/wiki/Update-Versi-Ebilling)


***


* Tutorial Penggunaan Ebilling
> * [Pendaftaran Akun Ebilling](https://github.com/GMDP-Developers/Billing-ISP/wiki/Pendaftaran-Akun-Ebilling)

* First Time Setup / Langkah Awal Ebilling
> * [Site / Wilayah](https://github.com/GMDP-Developers/Billing-ISP/wiki/Site-atau-Wilayah) (Opsional) 
> * [Menambah Teknisi](https://github.com/GMDP-Developers/Billing-ISP/wiki/Menambahkan-Teknisi) (WAJIB)
> * [Menambah Layanan Paket Internet](https://github.com/GMDP-Developers/Billing-ISP/wiki/Menambahkan-Layanan-Paket-Internet) (Sekarang Opsional)

* Setelah First Time Setup terisi, Langkah Selanjutnya :
> * [Input Pelanggan Manual](https://github.com/GMDP-Developers/Billing-ISP/wiki/Input-Pelanggan-Manual)
> * [Input Pelanggan Otomatis](https://github.com/GMDP-Developers/Billing-ISP/wiki/Input-Pelanggan-Otomatis)

* Tutorial Konfigurasi Mikrotik dengan Ebilling (PPPoE):
> * [Menambah Mikrotik](https://github.com/GMDP-Developers/Billing-ISP/wiki/Input-Pelanggan-Manual)
> * [Mengatur Profile Isolir](https://github.com/GMDP-Developers/Billing-ISP/wiki/Input-Pelanggan-Otomatis)
> * [Mengatur Paket dengan Profile](https://github.com/GMDP-Developers/Billing-ISP/wiki/Input-Pelanggan-Otomatis)
> * [Mengatur User Pelanggan](https://github.com/GMDP-Developers/Billing-ISP/wiki/Input-Pelanggan-Otomatis)


***


* Penjelasan Menu Master
> * [Pelanggan](https://github.com/GMDP-Developers/Billing-ISP/wiki/Pelanggan)
> * [Paket](https://github.com/GMDP-Developers/Billing-ISP/wiki/Paket)
> * [Site / Wilayah](https://github.com/GMDP-Developers/Billing-ISP/wiki/Site)
> * [Karyawan](https://github.com/GMDP-Developers/Billing-ISP/wiki/Karyawan)
> * [Penghasilan](https://github.com/GMDP-Developers/Billing-ISP/wiki/Penghasilan)
> * [BHP,USO,KSO](https://github.com/GMDP-Developers/Billing-ISP/wiki/BHP-USO-KSO)
> * [Dokumen / Legalitas](https://github.com/GMDP-Developers/Billing-ISP/wiki/Dokumen-atau-Legalitas)

* Penjelasan Menu Tagihan
> * [Belum Dibayar](https://github.com/GMDP-Developers/Billing-ISP/wiki/Belum-Dibayar)
> * [Menunggu Konfirmasi](https://github.com/GMDP-Developers/Billing-ISP/wiki/Menunggu-Konfirmasi)
> * [Riwayat](https://github.com/GMDP-Developers/Billing-ISP/wiki/Riwayat)

* Penjelasan Menu Payment Gateway
> * [Status](https://github.com/GMDP-Developers/Billing-ISP/wiki/Status-Flip)
> * [Riwayat Pemasukan](https://github.com/GMDP-Developers/Billing-ISP/wiki/Riwayat-Pemasukan)
> * [Pengaturan](https://github.com/GMDP-Developers/Billing-ISP/wiki/Pengaturan-Flip)

* Penjelasan Menu Mikrotik
> * [Pengaturan](https://github.com/GMDP-Developers/Billing-ISP/wiki/Pengaturan-Mikrotik)

* Penjelasan Menu Whatsapp
> * [API](https://github.com/GMDP-Developers/Billing-ISP/wiki/API-Whatsapp) (Beta)


***


* Tagihan akan tergenerate otomatis
  - **Prabayar** : Tagihan / Invoice akan di generate di awal bulan. Maka jika pelanggan sudah dirasa membayar diluar ebilling, silahkan pilih tombol **CASH** supaya tidak ada tagihan Outstanding pada pelanggan tersebut
  - **Pascabayar** : Tagihan / Invoice akan di generate pada bulan berikutnya setelah pemakaian layanan internet. Jika pelanggan meminta perpanjangan waktu atau **DOUBLE** pembayaran, silahkan **UBAH STATUS KONEKSI** manual pelanggan tersebut menjadi aktif, namun pelanggat tersebut masih mempunyai tagihan / invoice yang belum dibayarkan pada menu **TAGIHAN BELUM DIBAYAR**



# Informasi Penting Saat Upload Pelanggan
1. Anda tidak dapat upload pelanggan yang sama 2x, pastikan data yang ada saat ini anda upload 1x saja, dan data pelanggan terbaru berikutnya memilih opsi **Tambah Pelanggan** secara manual. Karena akan terjadi data Double jika anda Upload data yang sama 2x.
2. Setelah anda upload pelanggan, Alamat dan Paket akan kosong. Anda perlu Edit satu persatu pelanggan anda untuk mengisi alamat dan paket layanan, karena Alamat pada sistem memiliki ID dan tidak dapat membaca teks alamat pada file format Excel. Namun Alamat pada format Excel akan kami arahkan kedalam Alamat Jalan/Gedung untuk mempermudah dalam mengedit alamat utama.