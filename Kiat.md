### 2.1 Menghapus Entri Boot dari Pengaturan Firmware EFI (Melalui EFI Shell)

- `bcfg boot dump -b`
- `bcfg boot rm XX`
- `reset -c`

  > Ubah **XX** menjadi nomor entri yang ingin dihapus.

### 2.2 Pencadangan Keseluruhan Server Minecraft

- `sudo tar -cvf mlnarc-serv_YYYYMMDD_HHMMSS.tar papermc/`

  > Gunakan utilitas `stat` untuk mendapatkan detik spesifik kapan pencadangan selesai diarsipkan menjadi tar.

### 2.3 Penarikan Keseluruhan Berkas Pencadangan

- `scp kevintaswin@192.168.1.253:/home/user/mlnarc-serv_YYYYMMDD_HHMMSS.tar C:\Users\User\Downloads`

### 2.4 Pendorongan Keseluruhan Berkas Server Minecraft

- `scp C:\Users\User\Downloads\mlnarc-serv_YYYYMMDD_HHMMSS.tar kevintaswin@192.168.1.253:/home/user/`

### 2.5 Pemulihan Keseluruhan Server Minecraft

- `tar -xvf mlnarc-serv_YYYYMMDD_HHMMSS.tar`

### 2.6 Beralih ke Sesi Terminal Lain

- `tmux`
- `tmux attach -t 0`
- `tmux list-sessions`

### 2.7 Hapus Alamat IP Dinamis

- `ip addr del ALAMAT-IP-SAAT-INI KARTU-ANTARMUKA-JARINGAN`

### 2.8 Tampilkan Sisa Penyimpanan Dalam Mebibita

- `df -BM`

### 2.9 Setelan Utilitas **top**

- `top -d 1` Ubah kecepatan pembaruan menjadi satu detik.

    - `f` Mengelola lapangan

       ```
       S      =   Process Status
       SWAP   =   Swapped Size (KiB)
       USED   =   Res+Swap
       ioR    =   I/O Bytes Read
       ioW    =   I/O Bytes Write
       %CUC   =   Utilization
       ```

### 2.10 Mendiagnosis Kurangnya Kernel Modul

- `dmesg`

### 2.11 Periksa Jumlah Total Ukutran Direktori Saat Ini

- `du -sh --block-size=M`