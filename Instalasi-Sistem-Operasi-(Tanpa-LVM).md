### Prasyarat
- Unduh [ISO Arch Linux](https://archlinux.org/download/).
- Unduh [ISO Media Instalasi Windows](https://aka.ms/DownloadWindows) atau Pengelola Penyimpanan Live Windows PE seperti [MiniTool Partition Wizard Bootable](https://www.partitionwizard.com/partition-wizard-bootable-cd.html).

### Prainstalasi
1. Mulai ulang perangkat ke ISO Media Instalasi Windows.
2. Buka Command Prompt dengan menekan `Shift + F10` atau salah satu opsi pada daftar.
3. Ketikkan `diskpart` untuk mengalokasikan sebagian penyimpanan untuk Arch Linux. Jika perlu sesuaikan perintah-perintah berikut ini:

   - `sel dis 0`
   - `sel par 5`
   - `shrink desired=1410 minimum=1410`
   - `exit`
   - `wpeutil reboot`
4. Tunggu sampai Windows memuat dan mengenali semua perubahan yang terjadi.

### Instalasi
1. Mulai ulang perangkat ke ISO Arch Linux. Tunggu sampai sepenuhnya masuk ke Terminal.
2. Dapatkan daftar perangkat penyimpanan terhubung:

   - `lsblk`
3. Hapus bersih tabel partisi perangkat penyimpanan dituju:

   - `wipefs -a /dev/sda`
4. Tulis bita nol ke seluruh sektor demi menjaga kestabilan kinerja perangkat penyimpanan:

   - `dd if=/dev/zero of=/dev/sda status=progress`
5. Konfigurasi perangkat penyimpanan dituju dengan `fdisk /dev/sda` lalu konfigurasi sebagai berikut:

   - `n` untuk memilih nomor partisi yang ingin dikonfigurasi.
   - `5` nomor partisi dipilih.
   - `Enter` dua kali untuk mengonfirmasi Sektor Pertama dan Sektor Terakhir.
   - `w` untuk menerapkan perubahan di atas.
6. Format volume:

   - `mkfs.ext4 /dev/sda5`
7. Pasang volume:

   - `mount /dev/sda5 /mnt`
   - `mkdir /mnt/home`
8. Buat Tabel Berkas Sistem:

   - `mkdir /mnt/etc`
   - `genfstab -U -p /mnt >> /mnt/etc/fstab`
9. Unduh paket satu per satu dengan `nano /etc/pacman.conf` lalu konfigurasi sebagai berikut:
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
10. Pastikan internet terhubung:

    - `ping -c 3 google.com`
11. Instal sistem seminimum mungkin:

    - `pacstrap -i /mnt base`
12. Instal paket penunjang:

    - `pacstrap -i /mnt linux jre-openjdk-headless linux-headers grub sudo openssh nano tmux efibootmgr`

      > Kiat: Agar dapat benar-benar menginstal paket-paket di atas pada situasi penyiapan yang sesempit dan seoptimal ini; Maka jalankanlah perintah-perintah di bawah ini setiap kali berhasil menginstal satu paket:
      > - `arch-chroot /mnt`
      > - `pacman -Scc`
      > - `y` kemudian `Enter`
      > - `rm /var/log/pacman.log`
      > - `history -c && history -w && exit`

      > Kiat: Penyimpanan tersisa sejumlah 21,112 Byte (mungkin blocks; tidak tahu. Karena tidak menggunakan `df -B1`) per 3 Maret 2024 setelah paket diinstal satu per satu dengan hati-hati.
13. Beralih Terminal ke sistem yang baru diinstal:

    - `arch-chroot /mnt`
14. Izinkan akses root melalui OpenSSH dengan `nano /etc/ssh/sshd_config` lalu konfigurasi sebagai berikut:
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
15. Otomatis mulai OpenSSH saat penyalaan mesin:

    - `systemctl enable sshd`
16. Kompilasikan kernel:

    - `mkinitcpio -p linux`

17. Atur kata sandi pengguna root:

    - `passwd`
18. Buat pengguna baru non root:

    - `useradd -m -g users -G wheel kevintaswin`
19. Atur kata sandi untuk pengguna baru:

    - `passwd kevintaswin`
20. Izinkan pengguna baru mengakses perintah istimewa dengan `EDITOR=nano visudo` lalu konfigurasi sebagai berikut:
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
21. Buat folder dan pasang volume EFI:

    - `mkdir /boot/EFI`
    - `mount /dev/sda1 /boot/EFI`
22. Instal pemuat boot berbasis EFI:

    - `grub-install --target=x86_64-efi --bootloader-id="Arch Linux" --recheck`
23. Instankan proses hitung mundur saat boot dengan `nano /etc/default/grub` lalu konfigurasi sebagai berikut:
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
24. Finalisasikan pembuatan GRUB:

    - `grub-mkconfig -o /boot/grub/grub.cfg`
25. Nonaktifkan sepenuhnya logging Journald dengan `nano /etc/systemd/journald.conf` lalu konfigurasi sebagai berikut:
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

26. Periksa pemakaian penyimpanan sistem setelah dikonfigurasi:
    - `df -B1`

      > Kiat: Terpakai sejumlah 7,057,408 Byte per 3 Maret 2024.

27. Mulai ulang ke sistem operasi Arch Linux yang baru saja dikonfigurasi:

    - `exit`
    - `umount -a`
    - `reboot`

### Pascainstalasi
1. Setel penyedia DNS dengan `nano /etc/resolv.conf` lalu konfigurasi sebagai berikut:

        nameserver 8.8.8.8
        nameserver 9.9.9.9
2. Setel alamat IP statik pada Ethernet dengan `nano /etc/systemd/network/eno2.network` lalu konfigurasi sebagai berikut:

        [Match]
        Name=eno2

        [Network]
        Address=192.168.1.253/24
        Gateway=192.168.1.1
3. Terapkan alamat IP statik sekarang juga dan otomatis saat penyalaan mesin:

    - `systemctl enable --now systemd-networkd`

       > Kiat: Uji koneksi dengan `ping -c 3 google.com`.
4. Ubah nama host sistem:

    - `hostnamectl hostname MabarMinecraft`
5. Ubah bahasa sistem dengan `nano /etc/locale.gen` lalu konfigurasi sebagai berikut:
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
6. Terapkan perubahan bahasa sekarang juga:

    - `locale-gen`
7. Ubah zona waktu sistem dan aktifkan sinkronisasi NTP:

    - `timedatectl set-timezone Asia/Jakarta`
    - `timedatectl set-ntp true`
8. Buat layanan kecepatan kipas selalu maksimum setiap saat dengan `nano /usr/lib/systemd/system/setfanspeed.service` lalu konfigurasi sebagai berikut:

        [Unit]
        Description=Set maximum fan speed RPM

        [Service]
        ExecStart=/bin/bash -c 'echo 0 > /sys/devices/platform/asus-nb-wmi/hwmon/hwmon[[:print:]]*/pwm1_enable'
        KillMode=process
        Restart=always

        [Install]
        WantedBy=multi-user.target
9. Otomatis mulai layanan kecepatan kipas selalu maksimum saat penyalaan mesin:

    - `systemctl enable --now setfanspeed.service`

      > Kiat: Penyimpanan tersisa sejumlah 6,934,528 Byte per 3 Maret 2024 sebelum dimatikan daya.

      > Kiat: Penyimpanan tersisa sejumlah 6,926,336 Byte per 3 Maret 2024 setelah dihidupkan kembali.