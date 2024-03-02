### Prasyarat
- Unduh [ISO Arch Linux](https://archlinux.org/download/)

### Partisi
1. Mulai ulang perangkat ke [Unduh ISO Media Instalasi Windows](https://aka.ms/DownloadWindows) atau Pengelola Penyimpanan Live Windows PE
2. Buka Command Prompt dengan menekan Shift + F10 atau salah satu opsi pada daftar
3. Ketikkan `diskpart` untuk mengalokasikan sebagian penyimpanan untuk Arch Linux. Jika perlu sesuaikan perintah-perintah berikut ini

   - `sel dis 0`
   - `sel par 5`
   - `shrink desired=1410 minimum=1410`
   - `exit`
   - `wpeutil reboot`
4. Tunggu sampai Windows termuat agar dapat mengenali semua perubahan yang terjadi

### Instalasi
1. Mulai ulang perangkat ke ISO Arch Linux. Tunggu sampai sepenuhnya masuk ke Terminal
2. `lsblk` untuk mendapatkan daftar penyimpanan terhubung
3. `fdisk /dev/sda` untuk mengonfigurasi penyimpanan terpasang

   - `n` untuk memilih nomor partisi yang ingin dikonfigurasi
   - `5` nomor partisi dipilih
   - Tekan `Enter` dua kali untuk mengonfirmasi Sektor Pertama dan Sektor Terakhir
   - `w` untuk menerapkan perubahan di atas
4. Format volume

   - `mkfs.ext4 /dev/sda5`
5. Pasang volume

   - `mount /dev/sda5 /mnt`
   - `mkdir /mnt/home`
6. Buat Tabel Berkas Sistem

   - `mkdir /mnt/etc`
   - `genfstab -U -p /mnt >> /mnt/etc/fstab`
7. Hanya unduh paket satu per satu dengan `nano /etc/pacman.conf`
    <details>
      <summary>Sebelum</summary>

      ```
      37:  #ParallelDownloads = 5
      ```
    </details>
    <details open>
      <summary>Sesudah</summary>

      ```
      37:  ParallelDownloads = 1
      ```
    </details>
8. Pastikan internet terhubung

    - `ping -c 3 google.com`
9. Mulai mengunduh dan menginstal sistem seminimum mungkin

    - `pacstrap -i /mnt base`
10. Instal paket penunjang secara satu per satu

    - `pacman -S git github-cli linux linux-headers grub sudo openssh nano tmux efibootmgr`

      > Kiat: Agar dapat benar-benar menginstal paket-paket di atas pada situasi penyimapan yang sesempit dan seoptimal ini; Maka jalankanlah perintah-perintah di bawah ini setiap kali berhasil menginstal satu paket:
      > - `arch-chroot /mnt`
      > - `pacman -Scc`
      > - `Enter` dua kali untuk mengonfirmasi penghapusan cache
      > - `exit`

      > Kiat: Penyimpanan tersisa sejumlah 21,112 Byte per 2 Maret 2024 setelah paket diinstal satu per satu dengan hati-hati.


11. Beralih Terminal ke sistem yang baru diinstal

    - `arch-chroot /mnt`
12. Izinkan mengakses root melalui OpenSSH dengan `nano /etc/ssh/sshd_config`
    <details>
      <summary>Sebelum</summary>

      ```
      33:  #PermitRootLogin prohibit-password
      ```
    </details>
    <details open>
      <summary>Sesudah</summary>

      ```
      33:  PermitRootLogin yes
      ```
    </details>
13. Otomatis mulai OpenSSH saat penyalaan mesin

    - `systemctl enable sshd`
14. Atur kata sandi root

    - `passwd`
15. Buat pengguna baru non root

    - `useradd -m -g users -G wheel kevintaswin`
16. Atur kata sandi untuk pengguna baru

    - `passwd kevintaswin`
17. Izinkan pengguna baru untuk mengakses perintah istimewa dengan `EDITOR=nano visudo`
    <details>
      <summary>Sebelum</summary>

      ```
      108:  #%wheel ALL=(ALL:ALL) ALL
      ```
    </details>
    <details open>
      <summary>Sesudah</summary>

      ```
      108:  %wheel ALL=(ALL:ALL) ALL
      ```
    </details>
18. Buat folder dan pasang volume EFI

    - `mkdir /boot/EFI`
    - `mount /dev/sda1 /boot/EFI`
19. Instal pemuat boot berbasis EFI

    - `grub-install --target=x86_64-efi --bootloader-id="Arch Linux" --recheck`
20. Instankan proses hitung mundur dengan `nano /etc/default/grub`
    <details>
      <summary>Sebelum</summary>

      ```
      4:  GRUB_TIMEOUT=5
      ```
    </details>
    <details open>
      <summary>Sesudah</summary>

      ```
      4:  GRUB_TIMEOUT=0
      ```
    </details>
21. Finalisasikan pembuatan GRUB

    - `grub-mkconfig -o /boot/grub/grub.cfg`
22. Sepenuhnya nonaktifkan logging Journald dengan `nano /etc/systemd/journald.conf`
    <details>
      <summary>Sebelum</summary>

      ```
      20:  Storage=auto
      ```
    </details>
    <details open>
      <summary>Sesudah</summary>

      ```
      20:  Storage=none
      ```
    </details>

23. Periksa pemakaian penyimpanan sistem setelah dikonfigurasi:
    - `df --output=source,size,used,avail,pcent | awk 'NR>1 {print $1, $2, $3, $4, $5}`

      > Kiat: Terpakai sejumlah 1,283,976 Byte per 2 Maret 2024.

23. Mulai ulang sepenuhnya ke sistem operasi Arch Linux yang baru saja dikonfigurasi

    - `exit`
    - `umount -a`
    - `reboot`

### Pascainstalasi
1. Harap login sebagai `root` terlebih dahulu kemudian setel alamat IP statik Ethernet

    - `nano /etc/resolv.conf`

        ```
        nameserver 8.8.8.8
        nameserver 9.9.9.9
        ```
    - `nano /etc/systemd/network/eno2.network`

        ```
        [Match]
        Name=eno2

        [Network]
        Address=192.168.1.253/24
        Gateway=192.168.1.1
        ```
2. Terapkan alamat IP statik sekarang juga dan otomatis saat penyalaan mesin

    - `systemctl enable --now systemd-networkd`

       > Kiat: Uji koneksi dengan `ping -c 3 google.com`.
4. Ubah nama host sistem

    - `hostnamectl hostname MabarMinecraft`
5. Ubah bahasa sistem dengan `nano /etc/locale.gen`
    <details>
      <summary>Sebelum</summary>

      ```
      171:  #en_US.UTF-8 UTF-8
      ```
    </details>
    <details open>
      <summary>Sesudah</summary>

      ```
      171:  en_US.UTF-8 UTF-8
      ```
    </details>
6. Terapkan perubahan bahasa sekarang juga

    - `locale-gen`
7. Ubah zona waktu sistem dan aktifkan sinkronisasi NTP

    - `timedatectl set-timezone Asia/Jakarta`
    - `timedatectl set-ntp true`
8. Atur layanan kecepatan kipas selalu maksimum setiap saat

    - `nano /usr/lib/systemd/system/setfanspeed.service`

        ```
        [Unit]
        Description=Set maximum fan speed RPM

        [Service]
        ExecStart=/bin/bash -c 'echo 0 > /sys/devices/platform/asus-nb-wmi/hwmon/hwmon[[:print:]]*/pwm1_enable'
        KillMode=process
        Restart=always

        [Install]
        WantedBy=multi-user.target
        ```
9. Otomatis mulai layanan kecepatan kipas selalu maksimum saat penyalaan mesin

    - `systemctl enable --now setfanspeed.service`

      > Kiat: Penyimpanan tersisa sejumlah 10,324 Byte per 2 Maret 2024 sebelum dimatikan daya.

      > Kiat: Penyimpanan tersisa sejumlah 10,316 Byte per 2 Maret 2024 setelah dihidupkan kembali.