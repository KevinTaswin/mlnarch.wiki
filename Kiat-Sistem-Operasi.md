### Menghapus Entri Boot dari Pengaturan Firmware EFI (Melalui EFI Shell)

- `bcfg boot dump -b`
- `bcfg boot rm XX`

  > Ubah **XX** menjadi nomor entri yang ingin dihapus.
- `reset -c`

### Pencadangan Keseluruhan Server Minecraft
- `sudo tar -cvf mlnarc_serv_YYYYMMDD_HHMMSS.tar papermc/`

  > Gunakan utilitas `stat` untuk mendapatkan detik spesifik kapan pencadangan selesai diarsipkan menjadi tar.
### Penarikan Keseluruhan Berkas Pencadangan

- `scp kevintaswin@192.168.1.253:/home/user/mlnarc_serv_YYYYMMDD-HHMMSS.tar C:\Users\User\Downloads`
### Pendorongan Keseluruhan Berkas Server Minecraft

- `scp C:\Users\User\Downloads\mlnarc_serv_YYYYMMDD-HHMMSS.tar kevintaswin@192.168.1.253:/home/user/`
### Pemulihan Keseluruhan Server Minecraft

- `tar -xvf mlnarc_serv_YYYYMMDD_HHMMSS.tar`
### Beralih Sesi Terminal

- `tmux`
- `tmux attach -t 0`

   > Gunakan `tmux list-sessions` untuk mendapatkan daftar sesi yang aktif.
### Hapus Alamat IP Dinamis

- `ip addr del ALAMAT-IP-SAAT-INI KARTU-ANTARMUKA-JARINGAN`
### Setelan Utilitas **top**

- `top -d 1` Ubah kecepatan pembaruan informasi sumber daya menjadi satu detik.

    - `f` Menyetel lapangan.
       - `space` Nonaktifkan lapangan berikut ini.

          ```
          S      =   Process Status
          ```
       - `space` Aktifkan lapangan berikut ini.

          ```
          SWAP   =   Swapped Size (KiB)
          USED   =   Res+Swap
          ioR    =   I/O Bytes Read
          ioW    =   I/O Bytes Write
          %CUC   =   Utilization
          ```
### Mendiagnosis Kurangnya Modul Kernel

- `dmesg`
### Tampilkan Sisa Penyimpanan Keseluruhan

- `df -BM`
### Tampilkan Ukuran Total Direktori Saat Ini

- `cd papermc/`
- `du -sh --block-size=M`
### Prioritaskan Proses Java

- `top`

   > Lihat dan ingat angka PID proses Java.
- `sudo renice -20 -p PID`

   > Ubah `PID` Java sesuai kondisi.