### Login Sebagai Admin
Gunakan kredinsial admin berikut ini:
- Username: `admin`
- Password: `Telkomdso123`

> Kiat: Jika tidak dapat login sebagai admin, silahkan tekan tombol `Reset` selama 10 detik untuk mengembalikan pengaturan ke setelan pabrik.

### Jamin Akses Admin Selalu Tersedia
Agar menghindari tidak dapatnya login sebagai admin, silahkan masuk ke menu `Administration` > `User Management` > `WEB User Management`. Ubah kedua penggunakan seperti tabel berikut ini:
|User Privilege|Administrator|User|
|:-:|:-:|:-:|
|Username|ketan|kevintaswin|
|Old Password|Telkomdso123|-|
|New Password|katasandibaru|katasandibaru|
|Confirmed Password|katasandibaru|katasandibaru|
> Kiat: Agar dapat mengganti Username `admin` bawaan, tekan `Ctrl + Shift + C` kemudian arahkan di kolom tersebut pada `User Privilege` > `Administrator`. Ubah atribut `disabled` menjadi `enabled` pada jendela Inspeksi Elemen yang muncul.

### Sinkronikasi Waktu
Guna router dapat berfungsi dengan baik dan tersinkronisasi dengan waktu nyata saat ini, silahkan masuuk ke menu `Application` > `SNTP` kemudian ubah seperti berikut:
- Time Zone: `(GMT+07:00) Bangkok, Hanoi, Jakarta`
- Primary NTP Server Address: `0.debian.pool.ntp.org`
- Secondary NTP Server Address: `1.debian.pool.ntp.org`

### Otomatis Perbarui Alamat Tujuan IPv4 Domain
Agar admin dan pemain Server Minecraft dapat tersambung dari jaringan publik (WAN), ubah pengaturan berikut ini pada menu:
1. `Application` > `DDNS`:
    - Enable: `☑`
    - Service Type: `No-IP`
    - Server: `http://www.no-ip.com`
    - Username: `akunvalidnoip@mail.com`
    - Password: `katasandiakunnoip`
    - WAN Connection: `omci_ipv4_pppoe_1`
    - Hostname: `namahostdimiliki.ddns.net`

2. `Application` > `DMZ Host`:
    - Enable: `☑`
    - WAN Connection: `omci_ipv4_pppoe_1`
    - Enable MAC Mapping: `☑`
    - DMZ Host MAC Address: `ketik:kanal:alamat:mac:server:minecraft`

### Jaringan Nirkabel
Agar teknologi jaringan nirkabel menggunakan teknologi teraman dan terbaru, ubah pengaturan berikut ini pada menu:
1. `WLAN` > `Basic`:
    - : ``
    - : ``
    - : ``
    - : ``
    - : ``