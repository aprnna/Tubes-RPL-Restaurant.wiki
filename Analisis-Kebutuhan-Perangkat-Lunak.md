# **ANALISIS KEBUTUHAN PERANGKAT LUNAK**

1. Identifikasi Data

| Nomor Data | Nama Data | Atribut | Keterangan |
| :---: | ----- | ----- | ----- |
| Data 1 | Data Menu | id\_menu nama harga tersedia foto Kategori createAt | Data menu adalah data yang digunakan untuk menyimpan informasi terkait menu restoran. |
| Data 2 | Data Pesanan | Id\_pesanan Id\_user No\_meja createdAt updatedAt total\_harga status | Data pesanan adalah data yang digunakan untuk menyimpan informasi terkait pesanan dari pelanggan. |
| Data 3 | Data Reservasi | id\_reservasi Id\_user No\_meja atas\_nama banyak\_orang no\_telp status tanggal | Data reservasi adalah data yang digunakan untuk menyimpan informasi terkait orang orang yang yang melakukan reservasi di restoran |
| Data 4 | Data Meja | No\_meja Kapasitas status | Data meja adalah data yang digunakan untuk menyimpan informasi tentang meja yang tersedia di restoran |
| Data 5 | Data users | Id Nama Umur Role no\_telp | Data users adalah data yang digunakan untuk menyimpan informasi tentang karyawan yang ada di restoran yang menggunakan sistem |
| Data 6 | Data Bahan Baku | Id Nama Jumlah Satuan Status createdAt | Data bahan baku adalah data yang digunakan untuk menyimpan informasi tentang bahan baku yang ada di restoran   |

   

2.  Pemodelan Data

![image](https://github.com/user-attachments/assets/740097fe-4e94-42ce-8f42-c5754c8029ec) \
![image](https://github.com/user-attachments/assets/c0bcb2c5-39d0-4e37-8aca-51c2f0b23a79) 


# **ANALISIS KEBUTUHAN FUNGSIONAL**

1. Identifikasi kebutuhan Fungsional

| Kode Kebutuhan | Deskripsi Kebutuhan |
| ----- | ----- |
| KK1 | Perangkat lunak dapat melakukan pencarian meja yang mana saja yang statusnya kosong dan mana yang statusnya sudah terisi |
| KK2 | Perangkat lunak dapat melakukan reservasi meja dengan otomatis mengubah status meja menjadi terisi ketika reservasi dibuat |
| KK3 | Perangkat lunak dapat membuat pesanan dari meja yang sudah di reservasi |
| KK4 | Perangkat lunak dapat mengelola data menu |
| KK5 | Perangkat lunak dapat melakukan pencarian data menu untuk kebutuhan pelanggan mencari makanan atau minuman |
| KK6 | Perangkat lunak dapat mengelola data karyawan  |
| KK7 | Perangkat lunak dapat mengelola data bahan baku |
| KK8 | Perangkat lunak dapat mengkonfirmasi bahwa pesanan sudah selesai dibuat dan siap diantarkan kepada pelanggan |
| KK9 | Perangkat lunak dapat memberi tahu informasi tentang pendapatan selama beberapa hari dan lain lainnya |

2. **Diagram Konteks**
![image](https://github.com/user-attachments/assets/e501866f-b9ac-4c7e-a42d-876c905b7ad4)



3. DFD  
* DFD Level 1  
  ![image](https://github.com/user-attachments/assets/11891849-3e40-4daf-9037-f12dfbd46377)

* DFD Level 2 Proses 2  
  ![image](https://github.com/user-attachments/assets/59334e9f-39e3-4e56-b7cb-e65ec1e58f2f) 
    
    
    
  


* DFD Level 2 Proses 4  
  ![image](https://github.com/user-attachments/assets/c1c5f609-fe9f-4d2c-8000-993e1b460637)

* DFD Level 2 Proses 5  
  ![image](https://github.com/user-attachments/assets/f6348036-9ff8-4304-9a35-c2a867abbdd4)
    
    
    
  




* DFD Level 2 Proses 6  
 ![image](https://github.com/user-attachments/assets/e66c51c1-4090-49d9-979d-c05ba7faf2da)

* DFD Level 2 Proses 7  
  ![image](https://github.com/user-attachments/assets/60def11c-7ae8-427b-90c5-9775b18249b9)

* DFD Level 2 Proses 8  
  ![image](https://github.com/user-attachments/assets/964f7775-bfdf-46b3-96d3-04802c0ebf5a)

4. Spesifikasi Proses

| No Urut | Proses | Keterangan |
| ----- | ----- | ----- |
| 1 | No. Proses | 1.0 |
|  | Nama Proses | Login |
|  | Source (sumber) | Pelayan Karyawan Gudang Manager Koki |
|  | Input | Data Login |
|  | Output | Data Login |
|  | Destination (tujuan) | Data users |
|  | Logika Proses | Karyawan memasukan email dan Password Apabila salah maka laporkan ke manager untuk perbaikan Setelah berhasil masuk maka user bisa mengakses sistem  |

| No Urut | Proses | Keterangan |
| ----- | ----- | ----- |
| 2 | No. Proses | 2.0 |
|  | Nama Proses | Pengelolaan Pesanan |
|  | Source (sumber) | Pelayan Koki Data Menu Data Reservasi Data Meja Data Pesanan |
|  | Input | Data Pesanan |
|  | Output | Nota Pesanan, Daftar Pesanan |
|  | Destination (tujuan) | Pelayan Koki Data Pesanan |
|  | Logika Proses | Pelanggan memilih menu lalu bilang ke pelayan pelayan menginput pesanan pelanggan dan nomor meja yang sudah di reservasi. Pelanggan membayar pesanan. pelayan mencetak nota di sistem Sistem akan membuat nota pesanan pelanggan dan menyimpan data pesanan ke dalam data pesanan Pelayan memberikan nota ke pelanggan |

| No Urut | Proses | Keterangan |
| ----- | ----- | ----- |
| 3 | No. Proses | 3.0 |
|  | Nama Proses | Pencarian Pesanan |
|  | Source (sumber) | Pelayan Data Pesanan |
|  | Input | Data Pesanan |
|  | Output | Daftar Pesanan |
|  | Destination (tujuan) | Pelayan |
|  | Logika Proses | pelayan input data Pesanan untuk mencari Pesanan pada sistem. Sistem mencari Pesanan yang dicari. Sistem menampilkan hasil pencarian |

| No Urut | Proses | Keterangan |
| ----- | ----- | ----- |
| 4 | No. Proses | 4.0 |
|  | Nama Proses | Pengelolaan Bahan Baku |
|  | Source (sumber) | Karyawan Gudang Data Users Data Bahan Baku |
|  | Input | Data Bahan Baku, Data users |
|  | Output | Daftar Bahan Baku |
|  | Destination (tujuan) | Data bahan baku, karyawan gudang |
|  | Logika Proses | Karyawan Gudang melakukan pengelolaan Bahan Baku. Sistem memeriksa data yang di kasih oleh karyawan gudang apakah valid atau tidak. Jika valid maka sistem akan menyimpan data Bahan Baku terbaru ke dalam database Bahan Baku. Dan sistem akan memberikan data yang baru kepada karyawan gudang |

| No Urut | Proses | Keterangan |
| ----- | ----- | ----- |
| 5 | No. Proses | 5.0 |
|  | Nama Proses | Pengelolaan Laporan |
|  | Source (sumber) | Manager Data Pesanan |
|  | Input | Data Pesanan |
|  | Output | Laporan Rata-rata pesanan selesai, Laporan Jumlah Pelanggan, Laporan Pemasukan  |
|  | Destination (tujuan) | Manager |
|  | Logika Proses | Manager membuka bagian laporan Sistem menampilkan data laporan dalam rentang waktu tertentu Manager mengubah rentang waktu untuk laporan Sistem menampilkan data laporan yang baru |

| No Urut | Proses | Keterangan |
| ----- | ----- | ----- |
| 6 | No. Proses | 6.0 |
|  | Nama Proses | Pengelolaan Menu |
|  | Source (sumber) | Koki Data Menu |
|  | Input | Data Menu |
|  | Output | Daftar Menu |
|  | Destination (tujuan) | Data Menu, koki |
|  | Logika Proses | Koki menginputkan data menu pada sistem Sistem mengecek apakah data tersebut valid atau tidak Jika valid maka sistem akan menyimpan data menu terbaru ke dalam database Bahan Baku. Dan sistem akan memberikan data yang baru kepada Koki |

| No Urut | Proses | Keterangan |
| ----- | ----- | ----- |
| 7 | No. Proses | 7.0 |
|  | Nama Proses | Pengelolaan Reservasi |
|  | Source (sumber) | Pelayan Data reservasi Data Meja |
|  | Input | Data reservasi Data Meja |
|  | Output | Daftar reservasi Daftar Meja |
|  | Destination (tujuan) | Pelayan Data reservasi Data Meja |
|  | Logika Proses | pelayan melakukan pengelolaan reservasi pada sistem Sistem mengecek apakah data tersebut valid atau tidak Jika valid maka sistem akan menyimpan data reservasi dan meja terbaru ke dalam database. Dan sistem akan memberikan data yang baru kepada pelayan |

| No Urut | Proses | Keterangan |
| ----- | ----- | ----- |
| 8 | No. Proses | 8.0 |
|  | Nama Proses | Pengelolaan Karyawan |
|  | Source (sumber) | Manager Data Users |
|  | Input | Data users |
|  | Output | Daftar users |
|  | Destination (tujuan) | Data users, manager |
|  | Logika Proses | manager menginputkan data user pada sistem Sistem mengecek apakah data tersebut valid atau tidak Jika valid maka sistem akan menyimpan data user terbaru ke dalam database users. Dan sistem akan memberikan data yang baru kepada manager |

| No Urut | Proses | Keterangan |
| ----- | ----- | ----- |
| 9 | No. Proses | 2.1 |
|  | Nama Proses | Filter Menu |
|  | Source (sumber) | Pelayan,  Data Menu |
|  | Input | Data Menu |
|  | Output | Daftar Menu |
|  | Destination (tujuan) | Pelayan |
|  | Logika Proses | pelayan menginput filter menu. System akan menampilkan menu yang terfilter |

| No Urut | Proses | Keterangan |
| ----- | ----- | ----- |
| 10 | No. Proses | 2.2 |
|  | Nama Proses | Tambah Pesanan |
|  | Source (sumber) | Pelayan, Data reservasi  Data Meja Data users |
|  | Input | Data Pesanan |
|  | Output | Daftar Pesanan |
|  | Destination (tujuan) | Pembayaran pesanan |
|  | Logika Proses | pelayan menginput data pesanan dan data meja pelanggan Pesanan yang sudah diinputkan masuk lalu sudah dibayar maka masuk ke dalam proses pembuatan nota |

| No Urut | Proses | Keterangan |
| ----- | ----- | ----- |
| 11 | No. Proses | 2.3 |
|  | Nama Proses | Pembuatan Nota |
|  | Source (sumber) | Data Pesanan |
|  | Input | Data pesanan |
|  | Output | Nota pesanan |
|  | Destination (tujuan) | Pelayan, data pesanan |
|  | Logika Proses | System membuat nota dari pesanan yang sudah dibayar Dan system akan menyimpan data pesanan ke dalam database |

| No Urut | Proses | Keterangan |
| ----- | ----- | ----- |
| 12 | No. Proses | 2.5 |
|  | Nama Proses | Pencarian Menu |
|  | Source (sumber) | Pelayan Data Menu |
|  | Input | Data Menu |
|  | Output | Daftar Menu |
|  | Destination (tujuan) | Pelayan |
|  | Logika Proses | Pelayan input data menu untuk mencari menu pada sistem. Sistem mencari menu yang dicari. Sistem menampilkan menu yang dicari ke Pelayan. |

| No Urut | Proses | Keterangan |
| ----- | ----- | ----- |
| 13 | No. Proses | 2.6 |
|  | Nama Proses | Perubahan status pesanan |
|  | Source (sumber) | Data pesanan Koki |
|  | Input | Data pesanan |
|  | Output | Daftar pesanan |
|  | Destination (tujuan) | Koki, data pesanan |
|  | Logika Proses | Koki update data pesanan yang belum selesai menjadi sudah selesai dibuat System akan menyimpan pesanan yang di update |

| No Urut | Proses | Keterangan |
| ----- | ----- | ----- |
| 14 | No. Proses | 4.1 |
|  | Nama Proses | Penambahan Bahan Baku |
|  | Source (sumber) | Data users,  Karyawan gudang |
|  | Input | Data Bahan Baku Data user Data Bahan Baku |
|  | Output | Daftar Bahan Baku |
|  | Destination (tujuan) | Data Bahan Baku |
|  | Logika Proses | Karyawan Gudang menginput data bahan baku Sistem akan menyimpan Data Bahan Baku ke dalam database bahan baku. |

| No Urut | Proses | Keterangan |
| ----- | ----- | ----- |
| 15 | No. Proses | 4.2 |
|  | Nama Proses | Mengubah Bahan Baku |
|  | Source (sumber) | Karyawan gudang Data Bahan Baku |
|  | Input | Data Bahan Baku Informasi users |
|  | Output | Informasi Bahan Baku |
|  | Destination (tujuan) | Data Bahan Baku,  karyawan gudang |
|  | Logika Proses | System mengambil data bahan baku yang akan diubah Karyawan Gudang menginputkan data bahan baku baru Sistem akan menyimpan Data Bahan Baku yang baru ke dalam database bahan baku. Sistem memberikan notifikasi bahwa data bahan baku berhasil diperbaharui. |

| No Urut | Proses | Keterangan |
| ----- | ----- | ----- |
| 16 | No. Proses | 4.3 |
|  | Nama Proses | Pencarian Bahan Baku |
|  | Source (sumber) | Karyawan gudang Data bahan baku |
|  | Input | Data Bahan Baku |
|  | Output | Daftar Bahan Baku |
|  | Destination (tujuan) | Karyawan Gudang |
|  | Logika Proses | Karyawan Gudang menginputkan data bahan baku Sistem memberikan data bahan baku yang dicari ke Karyawan Gudang |

| No Urut | Proses | Keterangan |
| ----- | ----- | ----- |
| 17 | No. Proses | 4.4 |
|  | Nama Proses | Riwayat Bahan Baku |
|  | Source (sumber) | Karyawan Gudang Data Bahan Baku,  Data users |
|  | Input | Data Bahan Baku, Informasi users |
|  | Output | Daftar Riwayat Bahan Baku |
|  | Destination (tujuan) | Karyawan Gudang |
|  | Logika Proses | Manajer membuka bagian riwayat bahan baku Sistem menampilkan riwayat bahan baku |

| No Urut | Proses | Keterangan |
| ----- | ----- | ----- |
| 18 | No. Proses | 4.5 |
|  | Nama Proses | Hapus Bahan Baku |
|  | Source (sumber) | Karyawan Gudang Data Bahan Baku |
|  | Input | Data Bahan Baku |
|  | Output | Daftar Bahan Baku |
|  | Destination (tujuan) | Data Bahan Baku |
|  | Logika Proses | Karyawan gudang membuka bagian bahan baku Karyawan gudang menghapus bahan baku System akan memperbarui daftar bahan baku yang baru Sistem menampilkan daftar bahan baku yang baru |

| No Urut | Proses | Keterangan |
| ----- | ----- | ----- |
| 19 | No. Proses | 5.1 |
|  | Nama Proses | Melihat Laporan Pemasukan |
|  | Source (sumber) | Manager Data Pesanan |
|  | Input | Data Pesanan |
|  | Output | Laporan Jumlah Pemasukan |
|  | Destination (tujuan) | Manager |
|  | Logika Proses | Manajer membuka bagian laporan Sistem Mengumpulkan Data Pesanan selama 1 minggu terakhir. Sistem menghitung Jumlah Pemasukan selama 1 minggu terakhir. Sistem menampilkan laporan Jumlah Pemasukan kepada manager. |

| No Urut | Proses | Keterangan |
| ----- | ----- | ----- |
| 20 | No. Proses | 5.2 |
|  | Nama Proses | Melihat Laporan Jumlah Pelanggan |
|  | Source (sumber) | Data Pesanan Manager |
|  | Input | Data Pesanan |
|  | Output | Laporan Jumlah Pelanggan |
|  | Destination (tujuan) | Manager |
|  | Logika Proses | Manajer membuka bagian laporan Sistem Mengumpulkan Data Pesanan selama 1 minggu terakhir. Sistem menghitung Jumlah pelanggan selama 1 minggu terakhir. Sistem menampilkan laporan Jumlah pelanggan kepada manager. |

| No Urut | Proses | Keterangan |
| ----- | ----- | ----- |
| 21 | No. Proses | 5.3 |
|  | Nama Proses | Melihat laporan rata-rata pesanan selesai |
|  | Source (sumber) | Data pesanan Manager |
|  | Input | Data Pesanan |
|  | Output | Laporan Rata-rata pesanan selesai |
|  | Destination (tujuan) | Manager |
|  | Logika Proses | Manajer membuka bagian laporan  Sistem Mengumpulkan Data Pesanan selama 1 minggu terakhir. Sistem menghitung Rata-rata pesanan selesai selama 1 minggu terakhir. Sistem menampilkan laporan Rata-rata pesanan selesai kepada manager. |

| No Urut | Proses | Keterangan |
| ----- | ----- | ----- |
| 22 | No. Proses | 6.1 |
|  | Nama Proses | Tambah Menu |
|  | Source (sumber) | Koki |
|  | Input | DataMenu |
|  | Output | Data Menu |
|  | Destination (tujuan) | Data Menu |
|  | Logika Proses | Koki menginput data menu System akan menyimpan data menu tersebut ke dalam database  |

| No Urut | Proses | Keterangan |
| ----- | ----- | ----- |
| 23 | No. Proses | 6.2 |
|  | Nama Proses | Mengubah Menu |
|  | Source (sumber) | Data Menu Koki |
|  | Input | Data Menu |
|  | Output | Daftar Menu |
|  | Destination (tujuan) | Data Menu |
|  | Logika Proses | Sistem menampilkan data yang ingin diubah oleh koki Koki menginput data menu baru Sistem akan memperbaharui data menu |

| No Urut | Proses | Keterangan |
| ----- | ----- | ----- |
| 24 | No. Proses | 6.3 |
|  | Nama Proses | Hapus Menu |
|  | Source (sumber) | Data Menu Koki |
|  | Input | Data Menu |
|  | Output | Daftar Menu |
|  | Destination (tujuan) | Data Menu |
|  | Logika Proses | Sistem menampilkan data yang ingin dihapus oleh koki Koki menghapus data menu Sistem akan memperbaharui data menu |

| No Urut | Proses | Keterangan |
| ----- | ----- | ----- |
| 25 | No. Proses | 6.4 |
|  | Nama Proses | Mengubah status ketersediaan menu |
|  | Source (sumber) | Data Menu Koki |
|  | Input | Data Menu |
|  | Output | Daftar Menu |
|  | Destination (tujuan) | Data Menu |
|  | Logika Proses | Sistem menampilkan data yang ingin diubah oleh koki Koki mengubah status ketersediaan menu Sistem akan memperbaharui data menu |

| No Urut | Proses | Keterangan |
| ----- | ----- | ----- |
| 26 | No. Proses | 6.5 |
|  | Nama Proses | Pencarian Menu |
|  | Source (sumber) | Data Menu Koki |
|  | Input | Data Menu |
|  | Output | Daftar Menu |
|  | Destination (tujuan) | Data Menu |
|  | Logika Proses | Koki menginputkan data menu Sistem memberikan data Menu yang dicari ke Koki |

| No Urut | Proses | Keterangan |
| ----- | ----- | ----- |
| 27 | No. Proses | 7.1 |
|  | Nama Proses | Membuat Reservasi |
|  | Source (sumber) | Pelayan Data Meja |
|  | Input | Data Reservasi |
|  | Output | Data Reservasi, data meja |
|  | Destination (tujuan) | Data reservasi Mengubah status ketersediaan meja |
|  | Logika Proses | Pelayan menginput data reservasi System akan menyimpan data tersebut ke dalam database System juga akan mengubah status meja di dalam database |

| No Urut | Proses | Keterangan |
| ----- | ----- | ----- |
| 28 | No. Proses | 7.2 |
|  | Nama Proses | Mengubah Reservasi |
|  | Source (sumber) | Pelayan Data Meja Data Reservasi |
|  | Input | Data Reservasi |
|  | Output | Data Reservasi, data meja |
|  | Destination (tujuan) | Data reservasi Mengubah status ketersediaan meja |
|  | Logika Proses | Pelayan menginput data reservasi yang baru System akan menyimpan data baru tersebut ke dalam database System juga akan mengubah status meja di dalam database |

| No Urut | Proses | Keterangan |
| ----- | ----- | ----- |
| 29 | No. Proses | 7.3 |
|  | Nama Proses | Pencarian Meja |
|  | Source (sumber) | Pelayan Data Meja |
|  | Input | Data Meja |
|  | Output | Daftar Meja |
|  | Destination (tujuan) | Pelayan |
|  | Logika Proses | Pelayan menginput data meja yang dicari System akan mencari data meja tersebut di dalam database System akan menampilkan data meja yang dicari ke pelayan |

| No Urut | Proses | Keterangan |
| ----- | ----- | ----- |
| 30 | No. Proses | 7.4 |
|  | Nama Proses | Mengubah Status Ketersediaan Meja |
|  | Source (sumber) | Pelayan Data Meja Membuat Reservasi Mengubah Reservasi |
|  | Input | Data Meja |
|  | Output | Data meja |
|  | Destination (tujuan) | Pelayan |
|  | Logika Proses | Pelayan menginput data meja yang yang ingin ubah statusnya System akan mengubah status meja yang ada ke dalam database Status data meja juga akan diubah ketika membuat reservasi dan mengubah reservasi |

| No Urut | Proses | Keterangan |
| ----- | ----- | ----- |
| 31 | No. Proses | 7.5 |
|  | Nama Proses | Menghapus Reservasi |
|  | Source (sumber) | Data Reservasi Pelayan |
|  | Input | Data reservasi |
|  | Output | Informasi reservasi |
|  | Destination (tujuan) | pelayan |
|  | Logika Proses | Sistem menampilkan data yang ingin dihapus oleh pelayan pelayan menghapus data reservasi Sistem akan memperbaharui data reservasi di database |

| No Urut | Proses | Keterangan |
| ----- | ----- | ----- |
| 32 | No. Proses | 8.1 |
|  | Nama Proses | Tambah Karyawan |
|  | Source (sumber) | Manager |
|  | Input | Data karyawan |
|  | Output | Data karyawan |
|  | Destination (tujuan) | Data users |
|  | Logika Proses | manager menginput data user System akan menyimpan data users tersebut ke dalam database  |

| No Urut | Proses | Keterangan |
| ----- | ----- | ----- |
| 33 | No. Proses | 8.2 |
|  | Nama Proses | Mengubah karyawan |
|  | Source (sumber) | Data users Manager |
|  | Input | Data users |
|  | Output | Daftar users |
|  | Destination (tujuan) | Data users |
|  | Logika Proses | Sistem menampilkan data yang ingin diubah oleh manager Koki menginput data users baru Sistem akan memperbaharui data users  |

| No Urut | Proses | Keterangan |
| ----- | ----- | ----- |
| 34 | No. Proses | 8.3 |
|  | Nama Proses | Hapus karyawan |
|  | Source (sumber) | Data Users Manager |
|  | Input | Data users |
|  | Output | Daftar users |
|  | Destination (tujuan) | Data users |
|  | Logika Proses | Sistem menampilkan data yang ingin dihapus oleh manager Manager menghapus data manager Sistem akan memperbaharui data users |

| No Urut | Proses | Keterangan |
| ----- | ----- | ----- |
| 35 | No. Proses | 8.4 |
|  | Nama Proses | Pencarian Karyawan |
|  | Source (sumber) | Data users Manager |
|  | Input | Data Users |
|  | Output | Daftar users |
|  | Destination (tujuan) | Manager |
|  | Logika Proses | Manager input data user untuk mencari user pada sistem. Sistem mencari user yang dicari. Sistem menampilkan hasil pencarian |

5. Kamus Data

| Nama | Data Menu |
| :---- | :---- |
| **Where used / how used** | Proses 2.0, 2.1, 2.5, 6.0, 6.1, 6.2, 6.3, 6.4, 6.5 |
| **Deskripsi** | Data menu digunakan untuk menyimpan seluruh atribut terkait menu. |
| **Struktur Data** | Id\_menu \+ nama \+ harga \+ tersedia \+ foto \+ createdAt \+ kategori |
| **\[Penjelasan per struktur data\]** | id\_menu \=  \[0..9\],  \[A – Z\] nama \=  \[a – z\], \[A – Z\] harga \= \[0..9\]+ tersedia \= \[a – z\], \[A – Z\] foto \= \[A-Za-z0-9\\s\] CreatedAt \= \[YYYY-MM-DD\] Kategori \= \[a – z\], \[A – Z\] |

| Nama | Data Pesanan |
| :---- | :---- |
| **Where used / how used** | Proses 2.0, 3.0, 5.0, 2.6, 5.1, 5.2, 5.3 |
| **Deskripsi** | Data pesanan digunakan untuk menyimpan seluruh atribut terkait pesanan. |
| **Struktur Data** |  Id\_pesanan \+ id\_users \+ no\_meja \+ createdAt \+ updatedAt \+ total\_harga \+ status |
| **\[Penjelasan per struktur data\]** | id\_pesanan \= \[0..9\],  \[A – Z\] id\_users \= \[a – z\], \[A – Z\] no\_meja \= \[0..9\],  \[A – Z\] createdAt \= \[YYYY-MM-DD\] updatedAt \= \[YYYY-MM-DD\] total\_harga \= \[0..9\] status \= \[0..9\],  \[A – Z\] |

| Nama | Data Karyawan |
| :---- | :---- |
| **Where used / how used** | Proses 1.0, 2.0, 2.2, 4.0, 4.1, 4.2, 4.4, 8.0, 8.1, 8.2, 8.3, 8.4 |
| **Deskripsi** | Data Users digunakan untuk menyimpan seluruh atribut mengenai Users. |
| **Struktur Data** | id\_karyawan \+ nama \+ umur \+ role \+ no\_hp |
| **\[Penjelasan per struktur data\]** | Id\_karyawan \= \[0..9\],  \[A – Z\] Nama \= \[a – z\], \[A – Z\] Umur  \= \[0..9\]+ Role \= \[a – z\], \[A – Z\] No\_hp  \= \[0..9\] |

| Nama | Data Reservasi |
| :---- | :---- |
| **Where used / how used** | Proses 7.0, 7.1, 7.2, 7.3, 7.4, 7.5 |
| **Deskripsi** | Data reservasi digunakan untuk menyimpan seluruh atribut terkait reservasi. |
| **Struktur Data** | Id\_reservasi \+ id\_user \+ no\_meja \+ atas\_nama \+ banyak\_orang \+ no\_telp \+ status \+ tanggal |
| **\[Penjelasan per struktur data\]** | id\_reservasi \= \[0..9\],  \[A – Z\] Id\_user  \= \[a – z\], \[A – Z\] no\_meja \= \[0..9\],  \[A – Z\] Atas\_nama  \= \[a – z\], \[A – Z\] banyak\_orang \= \[0..9\]+ No\_telp \= \[0..9\] Status \= \[a – z\], \[A – Z\] Tanggal \= \[YYYY-MM-DD\] |

| Nama | Data Bahan Baku |
| :---- | :---- |
| **Where used / how used** | Proses 4.0, 4.1, 4.2, 4.3, 4.4, 4.5 |
| **Deskripsi** | Data Bahan Baku digunakan untuk menyimpan seluruh atribut terkait bahan baku. |
| **Struktur Data** | id\_bahanBaku \+ Nama \+ jumlah \+ satuan \+ status \+ createdAt |
| **\[Penjelasan per struktur data\]** | id\_bahanBaku \= \[0..9\],  \[A – Z\] Nama \= \[a – z\], \[A – Z\] Jumlah \= \[0..9\]+ satuan= \[a – z\], \[A – Z\] status \= \[a – z\], \[A – Z\] createdAt \= \[YYYY-MM-DD\] |

| Nama | Data Login |
| :---- | :---- |
| **Where used / how used** | Proses 1.0 |
| **Deskripsi** | Data Login digunakan untuk menyimpan seluruh atribut terkait Login. |
| **Struktur Data** | Id\_user \+ email \+  password |
| **\[Penjelasan per struktur data\]** | id\_user \= \[0..9\],  \[A – Z\] email password \= \[a – z\], \[A – Z\], \[0..9\] |

| Nama | Data Meja |
| :---- | :---- |
| **Where used / how used** | Proses 2.0, 2.2, 7.0, 7.1, 7.3, 7.4 |
| **Deskripsi** | Data Meja digunakan untuk menyimpan seluruh atribut terkait Meja. |
| **Struktur Data** | No\_meja \+ kapasitas \+ status |
| **\[Penjelasan per struktur data\]** | No\_meja  \= \[0..9\],  \[A – Z\] Kapsitas \= \[0..9\]+ Status \=  \[a – z\], \[A – Z\] |

**ANALISIS KEBUTUHAN NON FUNGSIONAL**

1. Analisis Kebutuhan Perangkat Lunak  
   1. Perangkat lunak yang ada di system berjalan

| No | Nama Perangkat Lunak | Spesifikasi yang ada |
| ----- | ----- | ----- |
| 1 | Sistem Operasi | Windows 10 Pro |
| 2 | Microsoft excel | Microsoft Office 2016 |
| 3 | Web Browser | Google Chrome |

2. Kebutuhan minimum perangkat lunak untuk Development

| No | Nama Perangkat Lunak | Spesifikasi minimum |
| ----- | ----- | ----- |
| 1\. | Sistem Operasi | Windows 8 atau lebih baru |
| 2 | Web Server | Apache 2.4 atau Nginx |
| 3 | Database Server | MySQL 5.7 atau PostgreSQL 9.6 |
| 4 | Code Editor | Visual Studio Code |
| 5 | Runtime Environment | Node Js Versi 18.17.0 atau lebih baru  |

3. Kebutuhan minimum perangkat lunak untuk client

| No | Nama Perangkat Lunak | Spesifikasi minimum |
| ----- | ----- | ----- |
| 1\. | Sistem Operasi | Windows 7 atau lebih baru |
| 2 | Web Browser | Browser modern seperti Google Chrome, Mozilla Firefox, atau Edge. |

4. Kesimpulan (Hasil perbandingan fakta dengan kebutuhan):  
* Client  
  Dilihat dari fakta dengan kebutuhan minimum perangkat lunak sudah lebih dari cukup, karena perangkat lunak dari sistem yang berjalan sudah melebihi kebutuhan minimum perangkat lunak  
* Developer  
  Dilihat dari kebutuhan sistem restoran web yang dinamis maka developer harus menyiapkan beberapa perangkat lunak seperti web server, database server, code editor, dll sesuai atau melebihi kebutuhan minimum development.

2. Analisis Kebutuhan Perangkat Keras  
   1. Perangkat keras yang ada di system berjalan

| No | Nama Perangkat keras | Spesifikasi yang ada |
| ----- | ----- | ----- |
| 1 | Monitor LCD | 1366 x 768p |
| 2 | Komputer Pelayan | CPU: Intel Core i3 gen 11; RAM: 8 GB; Storage: 512 GB SSD; OS: Windows 10; VGA: NVDIA GT 610\. |
| 3 | Printer Struk | Model: Epson TM-T20II; Tipe: Thermal; Kecepatan: 200 mm/s. |
| 4 | Router Wifi | Model: TP-Link TL-WR841N; Standar: IEEE 802.11n/g/b; Kecepatan: 300 Mbps. |

2. Kebutuhan minimum perangkat keras untuk client

| No | Nama Perangkat Keras | Spesifikasi minimum |
| ----- | ----- | ----- |
| 1 | Monitor LCD | 1366 x 768p |
| 2 | Komputer Client | CPU: Intel Core i3; RAM: 4 GB; Storage: 128 GB SSD; OS: Windows 7  |
| 3 | Printer Struk | Model: Epson TM-T20II; Tipe: Thermal; Kecepatan: 200 mm/s. |
| 4 | Koneksi Internet | Kecepatan: Minimal 5 Mbps. |

3. Kebutuhan minimum perangkat keras untuk development

| No | Nama Perangkat Keras | Spesifikasi minimum |
| ----- | ----- | ----- |
| 1 | Komputer Developer | CPU: Intel Core i5 atau AMD Ryzen 5; RAM: 8 GB; Storage: 256 GB SSD; OS: Windows 10, macOS, atau Linux. |
| 2 | Monitor | Resolusi: 1920x1080; Ukuran: 24 inch. |
| 3 | Koneksi Internet | Kecepatan: Minimal 10 Mbps. |
| 4 | Backup Storage | Kapasitas: 1 TB; Tipe: External HDD atau SSD. |

4. Kesimpulan (Hasil perbandingan fakta dengan kebutuhan):  
* Client  
  Dilihat dari fakta dengan kebutuhan minimum perangkat keras sudah lebih dari cukup, karena perangkat keras dari sistem yang berjalan sudah melebihi kebutuhan minimum perangkat.  
* Developer  
  Dilihat dari kebutuhan sistem restoran web yang dinamis maka developer harus menyiapkan atau menyesuaikan perangkat keras baik sesuai atau melebihi spesifikasi minimum pada tabel kebutuhan minimum perangkat keras untuk development.

3. Analisis Kebutuhan Perangkat Pikir  
   1. Perangkat Pikir yang ada di system berjalan

| Stakeholder | Tanggung Jawab | Tingkat Pendidikan | Tingkat Keterampilan yang Dimiliki | Pengalaman Menggunakan Komputer |
| ----- | ----- | ----- | ----- | ----- |
| Pelayan | Mencatat reservasi, mencatat pesanan pelanggan, melayani pelanggan, cek ketersedian meja | SMA \- S1 | Typing Skills (High) Reading Level   (Good \- Expert) Computer Literacy (Moderate \- Highly) Task Experience (Expert) | Application  Experience (Average-Good) System Experience (Average-Good) |
| Koki | mengelola katalog menu, mengubah status pesanan | SMK | Typing Skills (Low-Average) Reading Level (Average \- Good) Computer Literacy (Low \- Moderate) Task Experience (Expert) | Application  Experience (Low-Good) System Experience (Low-Average) |
| Karyawan Gudang | Mencatat bahan baku yang masuk dan keluar dari gudang  | SMA | Typing Skills (Average \- Good) Reading Level (Average \- Good) Computer Literacy (Moderate \- Highly) Task Experience (Good \- Expert) | Application  Experience (Average-Good) System Experience (Average-Good) |
| Manager | Mencatat data karyawan yang ada di restoran, menghitung pendapatan restoran. | SMA \- S1 (Most) | Typing Skills (Low-Expert) Reading Level (Average \- Expert) Computer Literacy (Low \- Highly) | Application  Experience          (Low \- Expert) System Experience (Low \- Expert) |

2. Kebutuhan perangkat pikir

| Pengguna Sistem | Hak Akses | Tingkat Keterampilan yang Harus Dimiliki | Pengalaman yang Harus Dimiliki | Jenis Pelatihan yang Akan Diberikan |
| ----- | ----- | ----- | ----- | ----- |
| Pelayan | Mengelola pesanan, mengelola reservasi | Typing Skills (High) Reading Level   (Good) Computer Literacy (Highly) Task Experience (Good) | Application  Experience (Good) System Experience (Good) | Step by step user interface information, User Manual |
| Karyawan Gudang | Mengambil, membuat, mengupdate, menghapus data menu, update data bahan baku | Typing Skills (Average) Reading Level   (Good ) Computer Literacy (Moderate) Task Experience (Good) | Application  Experience (Good) System Experience (Good) | Step by step user interface information, User Manual |
| Koki | Mengambil, membuat, mengupdate, menghapus data menu, update data pesanan | Typing Skills (Low) Reading Level   (Good) Computer Literacy (Moderate) Task Experience (Good) | Application  Experience (Good) System Experience (Good) | Step by step user interface information, User Manual |
| Manajer | Melihat laporan pendapatan. Mengambil, membuat, mengupdate, menghapus data karyawan | Typing Skills (Low) Reading Level   (Average) Computer Literacy (Moderate) | Application  Experience (Good) System Experience (Low) | Step by step user interface information, User Manual |

   

3. Kesimpulan (Hasil perbandingan fakta dengan kebutuhan):

Dilihat dari perangkat pikir dari system berjalan dengan kebutuhan perangkat pikir, ada beberapa bagian user yang harus dilatih terutama dalam pengalaman komputernya. User dapat dibiasakan menggunakan application dan system dengan cara memberikan informasi dari setiap user interfacenya agar user tahu kegunaan tersebut untuk apa dan bagaimana cara menggunakannya atau bisa disebut juga user manual, jadi ada sebuah menu yang memberikan user manualnya agar ketika user tidak tahu atau lupa dapat melihatnya kembali. 

[Dokumen Analisis Kebutuhan Perangkat Lunak.pdf](https://github.com/user-attachments/files/17907274/Dokumen.Analisis.Kebutuhan.Perangkat.Lunak.pdf)
