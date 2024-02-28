### Prasyarat
- Perangkat Lunak Server Minecraft PaperMC: https://papermc.io/downloads/paper
- Unduh Plug In pada tabel berikut:

   ||Plug In|Deskripsi|Sumber|
   |:-:|:-:|:-:|:-:|
   |a|Geyser|Kompatibilitas Bedrock Untuk Server|[![GeyserMC Favicon](https://geysermc.org/favicon.ico)](https://geysermc.org/download#geyser)|
   |b|Floodgate|Kompatibilitas Bedrock Untuk Manajemen Akun|[![GeyserMC Favicon](https://geysermc.org/favicon.ico)](https://geysermc.org/download#floodgate)
   |c|GeyserSkinManager|Kompatibilitas Skin Antaredisi|[![SpigotMC Favicon](https://spigotmc.org/favicon.ico)](https://spigotmc.org/resources/88607)|
   |d|VeinMiner|Pemermudah Penambangan|[![SpigotMC Favicon](https://spigotmc.org/favicon.ico)](https://spigotmc.org/resources/12038)|
   |e|Cristichi's Tree Capitator|Pemermudah Perkayuan|[![Bukkit Favicon](https://bukkit.org/favicon.ico)](https://dev.bukkit.org/projects/cristichis-tree-capitator)|
   |f|AntiPopup|Sembunyikan Pesan "Chat messages can't be verified"|[![SpigotMC Favicon](https://spigotmc.org/favicon.ico)](https://spigotmc.org/resources/103782)|
   |g|ChestSort|Pemermudah Penyortiran Kontainer|[![SpigotMC Favicon](https://spigotmc.org/favicon.ico)](https://spigotmc.org/resources/59773)|
   |h|CMI|Banyak Dalam Satu|[![SpigotMC Favicon](https://spigotmc.org/favicon.ico)](https://spigotmc.org/resources/3742)|
   ||CMILib|Dependensi Untuk (h.)|[![SpigotMC Favicon](https://spigotmc.org/favicon.ico)](https://spigotmc.org/resources/87610)|
   ||CMIEInjector|Dependensi Untuk (h.)|[![ZRIPS' Favicon](https://www.zrips.net/favicon.ico)](https://zrips.net/wp-content/uploads/2020/07/CMIEInjector1.0.2.3.jar)|
   ||PlaceholderAPI|Dependensi Untuk (h.)|[![SpigotMC Favicon](https://spigotmc.org/favicon.ico)](https://spigotmc.org/resources/6245)|
   |i|WorldGuard|Proteksi Lahan|[![Bukkit Favicon](https://bukkit.org/favicon.ico)](https://dev.bukkit.org/projects/worldguard)|
   ||WorldEdit|Dependensi Untuk (i.)|[![Bukkit Favicon](https://bukkit.org/favicon.ico)](https://dev.bukkit.org/projects/worldedit)|
   |j|OpeNLogin|Memerlukan Kata Sandi Untuk Bermain|[![SpigotMC Favicon](https://spigotmc.org/favicon.ico)](https://spigotmc.org/resources/57272)|
   |k|LuckPerms|Membatasi Izin Pemain Mengakses Perintah|[![LuckPerms Favicon](https://luckperms.net/favicon.ico)](https://luckperms.net/download)|
   |l|Plugin Hide Pro|Sembunyikan Perintah Eksploitatif|[![SpigotMC Favicon](https://spigotmc.org/favicon.ico)](https://spigotmc.org/resources/77112)|
   ||ProtocolLib|Dependensi Untuk (l.)|[![Jenkins Favicon](https://ci.dmulloy2.net/favicon.ico)](https://ci.dmulloy2.net/job/ProtocolLib/lastBuild)|
   |m|Vault|Awalan Nama Pemain & Ekonomi|[![SpigotMC Favicon](https://spigotmc.org/favicon.ico)](https://spigotmc.org/resources/34315)|
   |n|Throwable Fireballs|Bola Api Dapat Dilempar|[![SpigotMC Favicon](https://spigotmc.org/favicon.ico)](https://spigotmc.org/resources/59566)|

### Instalasi Perangkat Lunak Server Minecraft

2. Pembuatan Direktori Server

    - `mkdir papermc/`
    - `cd papermc/`
3. Mendong Berkas Perangkat Lunak Server PaperMC

    - `scp C:\Users\KevinTaswin\Downloads\paper-1.XX.X-XXX.jar kevintaswin@192.168.1.253:/home/kevintaswin`
4. Memulai Server PaperMC

    - `java -Xmx2881M -Xms2881M -Dpaper.playerconnection.keepalive=31556952 -jar paper-1.XX.X-XXX.jar nogui`
5. Setujui Perjanjian Lisensi Pengguna Akhir

    - `nano eula.txt`
6. Dorong 19 Plug In ke Server

    - `scp "C:\Users\KevinTaswin\Downloads\PlugIn\*" kevintaswin@192.168.1.253:/home/kevintaswin/papermc/plugins`

<details>
   <summary>Alternatif</summary>

- `pip install gdown`

- `gdown https://drive.google.com/uc?id=<ID Berkas>`

- `sudo apt update -y`

- `sudo apt upgrade -y`

- `sudo apt install p7zip-full`

- `sudo apt install p7zip-full -y`

- `7z x serverbak.tar -omlnarch/`

- Unggah plug in playit.gg
   > Unduh via https://playit.gg/download/plugins

- `npm i ngrok --save-dev`

- `./node_modules/.bin/ngrok config add-authtoken <Token Auth ngrok>`

- `./node_modules/.bin/ngrok tcp 25565`

</details>