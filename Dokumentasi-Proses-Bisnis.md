# **DOKUMENTASI PROSES BISNIS**

**DESKRIPSI PROSES BISNIS**

| Nomor Proses | Nama Proses | Ruang Lingkup | Batasan | Input | Output |
| :---: | ----- | ----- | ----- | ----- | ----- |
| Proses-1 | Reservasi | Pelayan mengecek ketersediaan meja kosong yang dapat ditempati oleh pelanggan | Satu pelanggan hanya dapat mereservasi satu kali datang. Reservasi akan dibatalkan jika pelanggan tidak bisa dihubungi | Nama pelanggan, Nomor telepon, Jumlah orang  | Nomor meja |
| Proses-2 | Pesanan | Pelayan memasukan pesanan Pelanggan lalu Pelanggan langsung bayar sesuai nominal ke Pelayan | Pelanggan minimal memesan satu menu. | Data Menu | Data Pesanan |
| Proses-3 | Mengelola Menu | Koki. Mengelola menu baik itu menambah menu baru, atau menu yang sudah tersedia | Menu yang tersedia atau yang baru harus ada sesuai jumlah bahan baku yang ada | Data Menu | Menu Minuman/ Makanan |
| Proses-4 | Pembuatan Laporan pendapatan  | Manajer membuat laporan pendapatan yang didapatkan untuk harian, mingguan, bulanan, dan tahunan | Laporan yang ingin dibuat harus sesuai sama  | Data Pesanan | Laporan Pendapatan |
| Proses-5 | Pemberitahuan makanan/minuman telah dibuat/gagal | Koki memberitahukan makanan sudah jadi/tidak jadi ke pelayan | Pesanan harus diberitahukan baik itu selesai maupun tidak | Pesanan | Pesanan |
| Proses-6 | Penataan Bahan Baku | Karyawan Gudang mengelola bahan baku | Data bahan baku harus tercatat karena Data menu tergantung oleh data Bahan baku | Data Bahan Baku | Daftar Bahan Baku |
| Proses-7 | Manajemen Karyawan | Manajer mengelola karyawan | Manajer harus mencatat semua karyawan agar data karyawan bisa dipakai di data lain | Data Karyawan | Daftar Karyawan/Users |

# **STAKEHOLDER**

| Kode Stakeholder | Nama Stakeholder | Tanggung Jawab |
| ----- | ----- | ----- |
| KWG | Karyawan Gudang | Mencatat semua bahan baku yang tersedia  |
| PLYN | Pelayan | Melayani pelanggan dari proses pencarian meja dan kursi, memastikan ketersediaan pesanan, menyajikan pesanan, proses pembayaran, menghitung total harga pesanan, memvalidasi pembayaran pesanan. |
| KKI | Koki | Membuat katalog menu, memasak pesanan sesuai dengan pesanan, memberitahu jika pesanan telah dibuat, dan memberitahu jika pesanan tidak dapat dibuat. |
| MGR | Manager | Mencatat data karyawan yang ada di restoran, menghitung total pendapatan |

# **ALUR PROSES BISNIS**

| Nomor Proses | : | Proses-1 |
| :---- | :---: | :---- |
| **Nama Proses** | : | Reservasi |
| **Stakeholder Terkait** | : | PLYN |
| **Alur Proses** | : | Pelanggan masuk ke restoran lalu pelayan menanyakan berapa meja yang dibutuhkan. Pelayan mencari ketersediaan meja kosong. Apabila meja belum ada yang kosong maka pelanggan harus menunggu. Apabila ada meja yang kosong dan memenuhi kebutuhan pelanggan maka meja tersebut disediakan untuknya. |
| **Visualisasi** | : | Visualisasi Proses \- 1 \- Reservasi |

# 

| Nomor Proses | : | Proses-2 |
| :---- | :---: | :---- |
| **Nama Proses** | : | Pesanan |
| **Stakeholder Terkait** | : | PLYN |
| **Alur Proses** | : | Pelanggan memilih makanan atau minuman dalam katalog menu Pelanggan memanggil pelayan Pelayan mencatat pilihan menu pelanggan Pelayan memberikan catatan pesanan kepada koki |
| **Visualisasi** | : | Visualisasi Proses \- 2 \- Pesanan |

# 

| Nomor Proses | : | Proses-3 |
| :---- | :---: | :---- |
| **Nama Proses** | : | Mengelola Menu |
| **Stakeholder Terkait** | : | KKI |
| **Alur Proses** | : | Koki membuat menu-menu yang bisa dibuat sesuai ketersediaan bahan baku. Koki tidak perlu membuat menu-menu yang tidak bisa dibuat dikarenakan bahan baku yang habis |
| **Visualisasi** | : | Visualisasi Proses \- 3 \- Pembuatan Menu |

| Nomor Proses | : | Proses-4 |
| :---- | :---: | :---- |
| **Nama Proses** | : | Pembuatan Laporan Pendapatan |
| **Stakeholder Terkait** | : | MGR |
| **Alur Proses** | : | Kasir mengumpulkan dokumen pesanan Kasir membuat laporan pendapatan menggunakan excel mulai dari perhari, perminggu, perbulan, dan pertahun |
| **Visualisasi** | : | Visualisasi Proses \- 4 \- Pembuatan Laporan Pendapatan |

# 

| Nomor Proses | : | Proses-5 |
| :---- | :---: | :---- |
| **Nama Proses** | : | Pemberitahuan makanan/minuman telah dibuat/gagal |
| **Stakeholder Terkait** | : | KKI, PLYN |
| **Alur Proses** | : | Setelah Koki selesai membuat makanan atau minuman maka beritahu kepada pelayan bahwa makanan/minuman sudah siap atau tidak bisa dibuat. |
| **Visualisasi** | : | Visualisasi Proses \- 5 \- Pembuatan Laporan Pendapatan |

# 

| Nomor Proses | : | Proses-6 |
| :---- | :---: | :---- |
| **Nama Proses** | : | Penataan Bahan Baku |
| **Stakeholder Terkait** | : | KWG |
| **Alur Proses** | : | Karyawan Gudang mencatat bahan baku yang masuk. Karyawan Gudang mencatat bahan baku yang telah dipakai. |
| **Visualisasi** | : | Visualisasi Proses \- 6 \- Pembuatan Laporan Pendapatan |

# 

| Nomor Proses | : | Proses-7 |
| :---- | :---: | :---- |
| **Nama Proses** | : | Manajemen Karyawan |
| **Stakeholder Terkait** | : | MGR |
| **Alur Proses** | : | Manajer mencatat semua karyawan. Manajer menghapus catatan karyawan yang sudah tidak kerja |
| **Visualisasi** | : | Visualisasi Proses \- 7 \- Pembuatan Laporan Pendapatan |

# **VISUALISASI PROSES BISNIS**

1. Visualisasi Proses \- 1 \- Reservasi  
   ![image](https://github.com/user-attachments/assets/13005d45-cd11-49c6-bf72-8749a8ad0951)

2. Visualisasi Proses \- 2 \- Pesanan  
   ![image](https://github.com/user-attachments/assets/ac924b63-2136-4a12-bfe2-8ed5c6654262)

3. Visualisasi Proses \- 3 \- Mengelola Menu

![image](https://github.com/user-attachments/assets/e107b0eb-b0ed-4fee-8a29-b5ba634ea472)

4. Visualisasi Proses \- 4 \- Pembuatan Laporan Pendapatan

![image](https://github.com/user-attachments/assets/d1f4ff2d-0044-4211-bac1-531bf1aea0d5)

5. Visualisasi Proses \- 5 \- Pemberitahuan makanan/minuman telah dibuat/gagal  
 ![image](https://github.com/user-attachments/assets/a64bdcce-3c70-4fea-97ea-197dcaae3b69)
6. Visualisasi Proses \- 6 \- Penataan Bahan Baku  
   ![image](https://github.com/user-attachments/assets/e05a226d-033b-4721-b5fe-3c06822f5d8f) 
7. Visualisasi Proses \- 7 \- Manajemen Karyawan
![image](https://github.com/user-attachments/assets/3a252766-7489-4b00-83d5-97262fdcca02)
