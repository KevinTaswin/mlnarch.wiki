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
14. Otomatis mulai OpenSSH saat mesin dinyalakan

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
25. Mulai ulang sepenuhnya ke Arch Linux yang baru saja dikonfigurasi

    - `exit`
    - `umount -a`
    - `reboot`