### Menghapus Entri Boot dari Pengaturan Firmware EFI
- `bcfg boot dump -b`
- `bcfg boot rm XX`
- `reset -c`
> Kiat: Ubah **XX** menjadi nomor entri yang ingin dihapus.

### Pencadangan Keseluruhan Server Minecraft
```
sudo tar -cvf mlnarc-serv_YYYYMMDD_HHMMSS.tar papermc/
```
> Kiat: Gunakan utilitas `stat` untuk mendapatkan detik spesifik kapan pencadangan selesai diarsipkan menjadi tar.

### Penarikan Keseluruhan Berkas Pencadangan
```
scp kevintaswin@192.168.1.253:/home/user/mlnarc-serv_YYYYMMDD_HHMMSS.tar C:\Users\User\Downloads
```

### Pendorongan Keseluruhan Berkas Server Minecraft
```
scp C:\Users\User\Downloads\mlnarc-serv_YYYYMMDD_HHMMSS.tar kevintaswin@192.168.1.253:/home/user/
```

### Pemulihan Keseluruhan Server Minecraft
```
tar -xvf mlnarc-serv_YYYYMMDD_HHMMSS.tar
```