### Tambah Pemain Java Baru ke Daftar Putih
Mengingat pemain Java terkait setidaknya sudah mencoba bergabung satu kali dan mendapatkan pesan "You are not whitelisted on this server!"
- `whitelist add KevinTaswin`

   > Ubah KevinTaswin menjadi nama pemain Java yang ingin ditambahkan.
### Tambah Pemain Bedrock Baru ke Daftar Putih
Mengingat pemain Bedrock terkait setidaknya sudah mencoba bergabung satu kali dan mendapatkan pesan "You are not whitelisted on this server!"
- Langkah pertama. Proses ini diakibatkan oleh konversi informasi pemain Bedrock (XUID) terkait menjadi informasi pemain Java (UUID).

   - `whitelist add KevinTaswin`

      > Ubah **KevinTaswin** menjadi nama pemain (hasil konversi Bedrock ke Java) yang ingin ditambahkan.
- Langkah kedua. Menambahkan nama pemain Bedrock supaya diperbolehkan bergabung.
   - `whitelist add .KevinTaswin`

      > Ubah **.KevinTaswin** menjadi nama pemain Bedrock yang ingin ditambahkan.
- Langkah ketiga. Sunting UUID yang otomatis salah dibuat.

   - `nano whitelist.json`
      
      ```json
     {
       "uuid": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
       "name": ".KevinTaswin"
     }
      ```

      > Ubah **XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX** menjadi UUID yang dioutputkan Geyser pada Konsol Server.
### Mulai Ulang Plug In Satu Per Satu
- Plugin Hide Pro: `pl-hide-pro:plhide reload`
- MyCommand: `mycommand:mycmd-reload commands`
- CMI: `cmi reload`
### Perintah-Perintah Yang Diperizinkan & Diperbolehkan
- Beralih status AFK pribadi: `/afk`
- Periksa status AFK pemain lain:  `/afkecheck [NamaPemainLain]`
- Manipulasi Dudukan Baju Zirah: `/armorstand`
- Teleportasi ke tempat terakhir disimpan: `/back`
- Periksa saldo uang pribadi/pemain lain: `/balance`, `/balance [NamaPemainLain]`
- Periksa saldo uang teratas: `/baltop`, `/baltop [NamaPemainLain]`
- Siarkan pesan ke semua pemain: `/bbroadcast (!) [Pesan]`
- Dapatkan informasi alamat IP pemain pribadi/pemain lain: `/checkaccount`, `/checkaccount [NamaPemainLain]`
- : `/checkexp`
- : `/cplaytime`
- : `/dback`
- : `/dispose`
- : `/donate`
- : `/editwarp`
- : `/findbiome`
- : `/fixchunk`
- : `/gm`
- : `/groundclean`
- : `/head`
- : `/home`
- : `/homes`
- : `/info`
- : `/inv`
- : `/lastonline`
- : `/mail`
- : `/mailall`
- : `/mobhead`
- : `/money`
- : `/msg`
- : `/near`
- : `/note`
- : `/pay`
- : `/ping`
- : `/playtime`
- : `/playtimetop`
- : `/removehome`
- : `/removewarp`
- : `/reply`
- : `/resetback`
- : `/ride`
- : `/rt`
- : `/sameip`
- : `/seen`
- : `/sell`
- : `/servertime`
- : `/sethome`
- : `/setwarp`
- : `/setworth`
- : `/sit`
- : `/solve`
- : `/stats`
- : `/status`
- : `/suicide`
- : `/toast`
- : `/top`
- : `/tpa`
- : `/tpaccept`
- : `/tpahere`
- : `/tpdeny`
- : `/tps`
- : `/warp`
- : `/worth`
- : `/worthlist`
- : `/chestsort:chestsort`
- : `/chestsort:inventorysort`
- : `/chestsort:invsort`
- : `/chestsort:isort`
- : `/chestsort:sort`
- : `/linkaccount`
- : `/unlinkaccount`
- : `/login`
- : `/changepassword`
- : `/register`
- : `/worldedit:/ex`
- : `/worldedit:/expand`
- : `/worldedit:/wand`
- : `/worldguard:region`
- : `/worldguard:regions`
- : `/worldguard:rg`
- : `/rg`
- : `/worldguard:wg`
- : `/wg`
- : `/worldguard:worldguard`