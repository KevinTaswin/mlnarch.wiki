## Tambah Pemain Java Baru ke Daftar Putih
Mengingat pemain Java terkait setidaknya sudah mencoba bergabung satu kali dan mendapatkan pesan "You are not whitelisted on this server!"
- `whitelist add KevinTaswin`

   > Ubah KevinTaswin menjadi nama pemain Java yang ingin ditambahkan.
## Tambah Pemain Bedrock Baru ke Daftar Putih
Mengingat pemain Bedrock terkait setidaknya sudah mencoba bergabung satu kali dan mendapatkan pesan "You are not whitelisted on this server!"
1. Langkah pertama. Proses ini diakibatkan oleh konversi informasi pemain Bedrock (XUID) terkait menjadi informasi pemain Java (UUID).

   - `whitelist add KevinTaswin`

      > Ubah **KevinTaswin** menjadi nama pemain (hasil konversi Bedrock ke Java) yang ingin ditambahkan.
2. Langkah kedua. Menambahkan nama pemain Bedrock agar diperbolehkan bergabung.
   - `whitelist add .KevinTaswin`

      > Ubah **.KevinTaswin** menjadi nama pemain Bedrock yang ingin ditambahkan.
3. Langkah ketiga. Sunting UUID yang dibuat otomatis oleh Server menjadi XUID yang dioutputkan pada Konsol.

   - `nano whitelist.json`
      
      ```json
     {
       "uuid": "00000000-0000-0000-0009-01FDD79C1F0E",
       "name": ".KevinTaswin"
     },
      ```
### Mulai Ulang Plug In Satu Per Satu
1. Plugin Hide Pro: `pl-hide-pro:plhide reload`
2. MyCommand: `mycommand:mycmd-reload commands`
3. CMI: `cmi reload`