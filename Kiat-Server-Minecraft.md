### Tambah Pemain Java Baru ke Daftar Putih
Mengingat pemain Java terkait setidaknya sudah mencoba bergabung satu kali dan mendapatkan pesan "You are not whitelisted on this server!"
- `whitelist add KevinTaswin`

   > Kiat: Ubah KevinTaswin menjadi nama pemain Java yang ingin ditambahkan.
### Tambah Pemain Bedrock Baru ke Daftar Putih
Mengingat pemain Bedrock terkait setidaknya sudah mencoba bergabung satu kali dan mendapatkan pesan "You are not whitelisted on this server!"
- Langkah pertama. Proses ini diakibatkan oleh konversi informasi pemain Bedrock (XUID) terkait menjadi informasi pemain Java (UUID).

   - `whitelist add KevinTaswin`

      > Kiat: Ubah **KevinTaswin** menjadi nama pemain (hasil konversi Bedrock ke Java) yang ingin ditambahkan.
- Langkah kedua. Menambahkan nama pemain Bedrock supaya diperbolehkan bergabung.
   - `whitelist add .KevinTaswin`

      > Kiat: Ubah **.KevinTaswin** menjadi nama pemain Bedrock yang ingin ditambahkan.
- Langkah ketiga. Sunting UUID yang otomatis salah dibuat.

   - `nano whitelist.json`
      
      ```json
     {
       "uuid": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
       "name": ".KevinTaswin"
     }
      ```

      > Kiat: Ubah **XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX** menjadi UUID yang dioutputkan Geyser pada Konsol Server.
### Ubah Grup Pemain Baru
Mengingat pemain baru yang akan diubah grupnya dari **default** ke **member** bukanlah peretas atau pembuat onar.
- Pada Konsol Server ketikkan:
   ```
   /lp editor
- Buka tautan yang muncul dengan `Ctrl + Klik Kiri`.
- Buka menu `USERS` lalu klik pada nama pemain.
- Pada `Permission nodes` ubah izin dari `group.default` menjadi `group.member`.
- Simpan perubahan dengan klik `💾 Save` pada pojok kanan atas.
- Salin perintah `/lp applyedits XXXXXXXXXX` yang muncul pada dialog `💾 Save`.
- Tempel perintah tersebut pada Konsol Server. Tunggu sampai muncul output seperti ini.

   ```yml
   [LP] Web editor data was applied to user XXXX successfully.
   [LP] (1 addition and 1 deletion)
   +  group.member (true)
   -  group.default (true)
### Mulai Ulang Salah Satu Plug In
- CMI: `cmi reload`
- Plugin Hide Pro: `pl-hide-pro:plhide reload`
### Daftar Perintah Yang Diperbolehkan
- Beralih status AFK pribadi:

   ```
   /afk
- Periksa status AFK pemain lain:

   ```
   /afkcheck [NamaPemainLain]
- Manipulasi Dudukan Baju Zirah:

   ```
   /armorstand
- Teleportasi ke tempat terakhir disimpan:

   ```
   /back
- Periksa saldo uang pribadi/pemain lain:

   ```
   /balance
   ```
   atau
   ```
   /balance [NamaPemainLain]
- Periksa saldo uang teratas:

   ```
   /baltop
   ```
   atau
   ```
   /baltop [NamaPemainLain]
- Siarkan pesan ke semua pemain:

   ```
   /bbroadcast (!) [Pesan]
- Periksa alamat IP pribadi/pemain lain:

   ```
   /checkaccount
   ```
   atau
   ```
   /checkaccount [NamaPemainLain]
- Periksa EXP pribadi/pemain lain:

   ```
   /checkexp
   ```
   atau
   ```
   /checkexp [NamaPemainLain]
- Periksa rincian komprehensif lama waktu main pribadi:

   ```
   /cplaytime
- Teleportasi ke tempat terakhir mati pribadi:

   ```
   /dback
- Buang barang pribadi yang tidak diinginkan:

   ```
   /dispose
- Donasi barang yang sedang dipegang pribadi ke pemain lain:

   ```
   /donate [NamaPemainLain]
- Ubah nama lokasi Warp:

   ```
   /editwarp [NamaWarpSaatIni] [NamaWarpBaru]
- Teleportasi ke [bioma](https://minecraft.wiki/w/Biome#Biome_IDs) tertentu:

   ```
   /findbiome [NamaBioma]
- Perbaiki Chunk:

   ```
   /fixchunk w [world/world_nether/world_the_end] r [NilaiJajaranChunk] c [NilaiKoordinat]
- Beralih mode permainan pribadi:


   ```
   /gm [survival/spectator]
   ```
   atau
   ```
   /gm [s/sp]
- Bersihkan sesuatu di dunia tertentu:

   ```
   /groundclean [BersihkanPerahu: +cb] [BersihkanKeretaTambang: +cm] [BersihkanSenjataDanBajuZirah: +ci [BersihkanKotakShulkerBerisi: +sh] [BersihkanBomMenyala: +tnt] [BersihkanBlokMengambang: +fl}] [BersihkanSemuanya: +all [SiarkanPesanPembersihan: +b] [-w:[NamaDunia]]
- Dapatkan kepala pemain tertentu:

   ```
   /head [NamaKepalaPemain] [NamaPemainPribadi] [JanganBeriTahu: -s] [NilaiBanyaknyaKepala]
- Teleportasi ke tempat tidur/lokasi tertentu pribadi:

   ```
   /home
   ```
   atau
   ```
   /home [Contoh: rumah/base/goa/laut]
- Periksa daftar lokasi Home pribadi:

   ```
   /homes
- Periksa informasi UUID, alamat IP, posisi saat ini, tempat tidur, bangkit, mati, terakhir disimpan pribadi/pemain lain:

   ```
   /info
   ```
   atau
   ```
   /info [NamaPemainLain]
- Periksa inventaris pemain lain:

   ```
   /inv [NamaPemainLain]
- Periksa kapan pemain lain terakhir bergabung:

   ```
   /lastonline
   ```
   atau
   ```
   /seen [NamaPemainLain]
- Periksa pesan yang diterima:

   ```
   /mail
- Kirim surat ke semua pemain:

   ```
   /mailall [Kirim/Bersihkan/Hapus: send/clear/remove] [IsiSurat]
- Dapatkan kepala mob tertentu:

   ```
   /mobhead
- Olah uang:

   ```
   /money [Bayar/Berikan/Ambil/Setel: pay/give/take/set] [NamaPlayer/Semua/SemuaTermasukOffline: NamaPlayer/all/allofline] [JumlahUang/AcakDariDeret/Persentase[DeretPersentase]: JumlahUang/%rand/1-1000%/1%[50-200]] [NamaPemainLain]
- Kirimkan pesan ke pemain lain:

   ```
   /msg [NamaPemainLain] [IsiPesan]
- Periksa pemain lain yang ada di sekitar:

   ```
   /near
- Pesankan sesuatu kepada pemain lain:

   ```
   /note [NamaPemainLain] [Tambah/Bersihkan/Hapus/DapatkanDaftarPesan: add/remove/clear/list] [IsiPesan]
- Bayar sejumlah uang kepada pemain lain:

   ```
   /pay [NamaPemainLain] [NilaiUang] [JanganBeriTahu: -s]
- Periksa status koneksi pemain pribadi ke Server:

   ```
   /ping
- Periksa rincian singkat waktu main pribadi:

   ```
   /playtime
- Periksa daftar waktu main semua pemain:

   ```
   /playtimetop
- Hapus lokasi Home tertentu yang dibuat pribadi:

   ```
   /removehome [NamaHome]
- Hapus lokasi Warp tertentu yang dibuat pribadi:

   ```
   /removewarp [NamaWarp]
- Balas pesan dari pemain yang menggunakan `/msg`:

   ```
   /reply [IsiPesan]
- Atur ulang lokasi `/back`:

   ```
   /resetback [NamaPemainPribadi] [Alasan] [KembalikanKeTempatTerakhirMati: -d] [JanganBeriTahu: -s]
- Tunggangi pemain lain:

   ```
   /ride [NamaPemainLain]
- Teleportasi acak pribadi di dunia tertentu:

   ```
   /rt [NamaPemainPribadi] [world/world_nether/world_the_end]
- Periksa pemain yang bergabung dari alamat IP yang sama:

   ```
   /sameip
- Jual barang pemain pribadi:

   ```
   /sell [SemuaJenis/SemuaBlok/Dipegang/SemuaYangSamaDalamInventaris/GUI: all/blocks/hand/same/gui]
- Periksa rincian komprehensif waktu Server:

   ```
   /servertime
- Buat lokasi Home pribadi:

   ```
   /sethome [NamaLokasiHome]
- Buat lokasi Warp:

   ```
   /setwarp [NamaLokasiWarp]
- Atur harga jual [barang](https://minecraft.wiki/w/Item#List_of_items):

   ```
   /setworth [NamaBarang] -s:[NilaiJual]`
- Atur pemain pribadi untuk duduk:

   ```
   /sit
- Jawab soal matematika mulai dari tambah, kurang, kali, bagi sampai dengan trigonometri dan aritmetika:

   ```
   /solve [SoalMatematika]
- Periksa statistik pribadi/pemain lain:

   ```
   /stats
- Periksa rincian komprehensif Server:

   ```
   /status
- Bunuh diri sendiri:

   ```
   /suicide
- Tampilkan pesan di pojok kanan atas pada pemain lain:

   ```
   /toast [NamaPemainLain] -t:[challenge/goal/task] -icon:[NamaBarang] "[PesanToast]"
- Teleportasi ke tempat tertinggi dari posisi pemain saat ini:

   ```
   /top
- Tanyakan teleportasi ke pemain lain:

   ```
   /tpa [NamaPemainLain]
- Setujui pemain yang menggunakan `/tpa` untuk teleportasi kepadanya:

   ```
   /tpaccept
- Tanyakan pemain lain untuk diteleportasi:

   ```
   /tpahere [NamaPemainLain]
- Tolak pemain yang menggunakan `/tpa` untuk teleportasi kepadanya:

   ```
   /tpdeny
- Periksa kelancaran logika Server:

   ```
   /tps
- Periksa daftar lokasi Warp/teleportasi ke lokasi Warp tertentu:

   ```
   /warp
   ```
   atau
   ```
   /warp [NamaLokasiWarp]
- Periksa harga jual barang dipegang:

   ```
   /worth
- Periksa daftar harga jual barang:

   ```
   /worthlist
- Atur Hotkey untuk menyortir barang:

   ```
   /chestsort:chestsort
   ```
   atau
   ```
   /chestsort:sort
- Sortir barang pada inventaris pemain:

   ```
   /chestsort:inventorysort
   ```
   atau
   ```
   /chestsort:invsort
   ```
   atau
   ```
   /chestsort:isort
- Masukkan kata sandi untuk dapat lanjut bermain:

   ```
   /login [KataSandi]
- Ubah kata sandi `/login` pribadi:

   ```
   /changepassword [KataSandiSaatIni] [KataSandiBaru]
- Registrasi kata sandi untuk dapat mulai bermain saat pertama kali bergabung:

   ```
   /register [KataSandi] [KonfirmasiKataSandi]
- Cegah pemain lain berinteraksi di area tertentu (rumah, base, tempat berharga):
   - Dapatkan **Kapak Penyeleksi** untuk mulai menyeleksi wilayah pribadi:

      ```
      /worldedit:/wand
   - Pilih wilayah yang akan dilindungi dengan menyetel titik ujung awal dan titik ujung akhir. Berikut cara menyetel kedua titik tersebut:
      - Perangkat nonsentuh: Klik Kiri untuk menyetel First Position. Klik Kanan untuk menyetel Second Position.
      - Perangkat sentuh: Sentuh sekali untuk menyetel First Position. Sentuh dan Tahan untuk menyetel Second Position.
   - Namai wilayah pribadi yang sudah diseleksi:

      ```
      /worldguard:region define [Contoh: rumah]
      ```
      atau
      ```
      /worldguard:rg define [Contoh: rumah]
      ```
      atau
      ```
      /rg define [Contoh: rumah]
   - Perluas wilayah pribadi secara vertikal dari bawah bedrock (-64) sampai langit teratas (320):

      ```
      /worldedit:/ex vert
      ```
      atau
      ```
      /worldedit:/expand vert
- Periksa wilayah yang diproteksi:

   ```
   /worldguard:region list
   ```
   atau
   ```
   /worldguard:rg list
   ```
   atau
   ```
   /rg list
