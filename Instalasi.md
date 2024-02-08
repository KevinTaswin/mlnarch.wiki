## Prasyarat
- Unduh [ISO Arch Linux](https://archlinux.org/download/)

## Menyiutkan Partisi 
1. Mulai ulang perangkat ke [Unduh ISO Media Instalasi Windows](https://aka.ms/DownloadWindows) atau Pengelola Penyimpanan Live Windows PE
2. Buka Command Prompt dengan menekan Shift + F10 atau salah satu opsi pada daftar
3. Ketikkan `diskpart` untuk mengalokasikan sebagian penyimpanan untuk Arch Linux. Jika perlu sesuaikan perintah-perintah berikut ini

   - `sel dis 0`
   - `sel par 5`
   - `shrink desired=35840 minimum=35840`
   - `exit`
   - `wpeutil reboot`
4. Tunggu sampai Windows termuat agar dapat mengenali semua perubahan yang terjadi

## Instalasi Arch Linux
1. Mulai ulang perangkat ke ISO Arch Linux. Tunggu sampai sepenuhnya masuk ke Terminal
2. `lsblk` untuk mendapatkan daftar penyimpanan terhubung
3. `fdisk /dev/sda` untuk mengonfigurasi penyimpanan terpasang

   - `n` untuk memilih nomor partisi yang ingin dikonfigurasi
   - `5` nomor partisi dipilih
   - Tekan Enter dua kali untuk mengonfirmasi Sektor Pertama dan Sektor Terakhir
   - `t` untuk mengubah tipe berkas sistem
   - `5` untuk mengubah tipe berkas sistem untuk partisi nomor 5
   - `44` untuk memilih tipe berkas sistem LVM
   - `w` untuk menerapkan perubahan di atas
4. Menyiapkan penyimpanan volume LVM

   - `pvcreate --dataalignment 1m /dev/sda5`
   - `vgcreate volgroup0 /dev/sda5`
   - `lvcreate -L 28GB volgroup0 -n lv_root`
   - `lvcreate -l 100%FREE volgroup0 -n lv_home`
   - `modprobe dm_mod`
   - `vgscan`
   - `vgchange -ay`
5. Format volume logikal

   - `mkfs.ext4 /dev/volgroup0/lv_root`
   - `mkfs.ext4 /dev/volgroup0/lv_home`
6. Pasang volume logikal

   - `mount /dev/volgroup0/lv_root /mnt`
   - `mkdir /mnt/home`
   - `mount /dev/volgroup0/lv_home /mnt/home`
7. Buat Tabel Berkas Sistem

   - `mkdir /mnt/etc`
   - `genfstab -U -p /mnt >> /mnt/etc/fstab`
8. Hanya unduh paket satu per satu dengan `nano /etc/pacman.conf`
    <details open>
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
9. Pastikan internet terhubung

    - `ping -c 3 google.com`
10. Mulai mengunduh dan menginstal sistem seminimum mungkin

    - `pacstrap -i /mnt base`
11. Beralih Terminal ke sistem yang baru diinstal

    - `arch-chroot /mnt`
12. Instal paket penunjang

    - `pacman -S linux linux-headers nano sudo openssh lvm2 grub efibootmgr tmux jre-openjdk-headless`

      > Tips: Jika dirasa kecepatan unduh lambat, coba pisahkan instalasi dua paket terakhir di atas. Berikut ini daftar paket opsional:
      > - Deteksi sistem operasi lain di GRUB bootloader: `dosfstools`, `mtools`, `os-prober`
      > - Buat WLAN untuk bekerja: `linux-firmware`
      > - Lainnya: `intel-ucode`, `base-devel`, `git`

13. Izinkan mengakses root melalui OpenSSH dengan `nano /etc/ssh/sshd_config`
    <details open>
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
14. Otomatis mulai OpenSSH saat penyalaan mesin

    - `systemctl enable sshd`
15. Tambahkan modul LVM dengan `nano /etc/mkinitcpio.conf`
    <details open>
      <summary>Sebelum</summary>

      ```
      52:  HOOKS=(base udev autodetect modconf kms keyboard keymap consolefont block filesystems fsck
      ```
    </details>
    <details open>
      <summary>Sesudah</summary>

      ```
      52:  HOOKS=(base udev autodetect modconf kms keyboard keymap consolefont block lvm2 filesystems fsck
      ```
    </details>
16. Kompilasikan kernel

    - mkinitcpio -p linux
17. Atur kata sandi root

    - `passwd`
18. Buat pengguna baru non root

    - `useradd -m -g users -G wheel kevintaswin`
19. Atur kata sandi untuk pengguna baru

    - `passwd kevintaswin`
20. Izinkan pengguna baru untuk mengakses perintah istimewa dengan `EDITOR=nano visudo`
    <details open>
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
21. Buat folder dan pasang EFI

    - `mkdir /boot/EFI`
    - `mount /dev/sda1 /boot/EFI`
22. Instal pemuat boot berbasis EFI

    - `grub-install --target=x86_64-efi --bootloader-id="Arch Linux" --recheck`
23. Instankan proses hitung mundur dengan `nano /etc/default/grub`
    <details open>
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
24. Finalisasikan pembuatan GRUB

    - `grub-mkconfig -o /boot/grub/grub.cfg`
25. Mulai ulang sepenuhnya ke sistem operasi Arch Linux yang baru saja dikonfigurasi

    - `exit`
    - `umount -a`
    - `reboot`

## Pascainstalasi Arch Linux
1. Alamat IP statik Ethernet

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
2. Terapkan IP statik sekarang juga dan otomatis saat penyalaan mesin

    - `systemctl enable --now systemd-networkd`
3. Uji koneksi internet

    - `ping -c 3 google.com`
4. Ubah nama host sistem

    - `hostnamectl hostname MabarMinecraft`
5. Ubah bahasa sistem dengan `nano /etc/locale.gen`
    <details open>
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
7. Ubah zona waktu sistem

    - `timedatectl set-timezone Asia/Jakarta`
8. Hapus berkas penginstal paket

    - `pacman -Scc`
9. Buat virtual memori sebesar 26 GB

    - `dd if=/dev/zero of=/swapfile bs=1M count=25296 status=progress`
    - `chmod 600 /swapfile`
    - `mkswap /swapfile`
    - `echo '/swapfile none swap sw 0 0' | tee -a /etc/fstab`
    - `mount -a`
    - `swapon -a`
    - `free -m`
10. Sepenuhnya matikan logging Journald dengan `nano /etc/systemd/journald.conf`
    <details open>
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
11. Layanan kecepatan kipas selalu maksimum setiap saat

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
12. Otomatis mulai layanan kecepatan kipas selalu maksimum saat penyalaan mesin

    - `systemctl enable --now setfanspeed.service`

## Kiat & Trik
- Menghapus entri boot dari Pengaturan Firmware EFI

    - `bcfg boot dump -b`
    - `bcfg boot rm XX`
    - `reset -c`

      > Tips: Ubah **XX** dengan nomor entri yang ingin dihapus.
- Pencadangan folder server Minecraft
