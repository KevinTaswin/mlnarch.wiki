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
- Periksa alamat IP pribadi/pemain lain: `/checkaccount`, `/checkaccount [NamaPemainLain]`
- Periksa EXP pribadi/pemain lain: `/checkexp`, `/checkexp [NamaPemainLain]`
- Periksa rincian komprehensif lama waktu main pribadi: `/cplaytime`
- Teleportasi ke tempat terakhir mati pribadi: `/dback`
- Buang barang pribadi yang tidak diinginkan: `/dispose`
- Donasi barang yang sedang dipegang pribadi ke pemain lain: `/donate [NamaPemainLain]`
- Ubah nama lokasi Warp: `/editwarp [NamaWarpSaatIni] [NamaWarpBaru]`
- Teleportasi ke [bioma](https://minecraft.wiki/w/Biome#Biome_IDs) tertentu: `/findbiome [NamaBioma]`
- Perbaiki Chunk: `/fixchunk w [world/world_nether/world_the_end] r [NilaiJajaranChunk] c [NilaiKoordinat]`
- Beralih mode permainan pribadi: `/gm [survival/spectator]`
- Bersihkan sesuatu di dunia tertentu: `/groundclean [BersihkanPerahu: +cb] [BersihkanKeretaTambang: +cm] [BersihkanSenjataDanBajuZirah: +ci [BersihkanKotakShulkerBerisi: +sh] [BersihkanBomMenyala: +tnt] [BersihkanBlokMengambang: +fl}] [BersihkanSemuanya: +all [SiarkanPesanPembersihan: +b] [-w:[NamaDunia]]`
- Dapatkan kepala pemain tertentu: `/head [NamaKepalaPemain] [NamaPemainPribadi] [JanganBeriTahu: -s] [NilaiBanyaknyaKepala]`
- Teleportasi ke tempat tidur pribadi: `/home`
- Periksa daftar lokasi Home pribadi: `/homes`
- Periksa informasi UUID, alamat IP, posisi saat ini, tempat tidur, bangkit, mati, terakhir disimpan pribadi/pemain lain: `/info`, `/info [NamaPemainLain]`
- Periksa inventaris pemain lain: `/inv [NamaPemainLain]`
- Periksa kapan pemain terakhir bergabung: `/lastonline`
- Periksa pesan yang diterima: `/mail`
- Kirim surat ke semua pemain: `/mailall [Kirim/Bersihkan/Hapus: send/clear/remove] [IsiSurat]`
- Dapatkan kepala mob tertentu: `/mobhead`
- Olah uang: `/money [Bayar/Berikan/Ambil/Setel: pay/give/take/set] [NamaPlayer/Semua/SemuaTermasukOffline: NamaPlayer/all/allofline] [JumlahUang/AcakDariDeret/Persentase[DeretPersentase]: JumlahUang/%rand/1-1000%/1%[50-200]] [NamaPemainLain]`
- Kirimkan pesan ke pemain lain: `/msg [NamaPemainLain] [IsiPesan]`
- Periksa siapa saja yang ada di sekitar: `/near`
- Pesankan sesuatu kepada pemain lain: `/note [NamaPemainLain] [Tambah/Bersihkan/Hapus/DapatkanDaftarPesan: add/remove/clear/list] [IsiPesan]`
- Bayar sejumlah uang kepada pemain lain: `/pay [NamaPemainLain] [NilaiUang] [JanganBeriTahu: -s]`
- Periksa status koneksi pemain pribadi ke Server: `/ping`
- Periksa rincian singkat waktu main pribadi: `/playtime`
- Periksa daftar waktu main semua pemain: `/playtimetop`
- Hapus lokasi Home tertentu yang dibuat pribadi: `/removehome [NamaHome]`
- Hapus lokasi Warp tertentu yang dibuat pribadi: `/removewarp [NamaWarp]`
- Balas pesan dari pemain yang menggunakan `/msg`: `/reply [IsiPesan]`
- Atur ulang lokasi `/back`: `/resetback [NamaPemainPribadi] [Alasan] [KembalikanKeTempatTerakhirMati: -d] [JanganBeriTahu: -s]`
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