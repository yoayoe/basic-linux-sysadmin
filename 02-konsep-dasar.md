# Konsep Dasar Linux untuk Sysadmin

Materi ini membahas fondasi yang paling sering dipakai saat mengelola server Linux.

## 1) Filesystem dan Path

## Direktori inti yang wajib dipahami

- `/etc`: file konfigurasi sistem dan service
- `/var`: data dinamis (log, spool, lock, cache)
- `/home`: home directory user non-root
- `/root`: home directory user `root`
- `/tmp`: file sementara (biasanya dibersihkan berkala)
- `/usr`: binary, library, documentation aplikasi sistem
- `/opt`: instalasi aplikasi tambahan
- `/srv`: data untuk service (web/content/app data tertentu)
- `/dev`: representasi device
- `/proc`: informasi kernel/proses (virtual filesystem)

## Absolute vs relative path

- Absolute path: dimulai dari `/`, contoh `/var/log/syslog`
- Relative path: relatif terhadap direktori saat ini, contoh `./scripts/check.sh`
- Shortcut penting:
- `.` direktori saat ini
- `..` direktori parent
- `~` home user aktif

## Perintah navigasi dasar

```bash
pwd
ls -lah
cd /etc
cd ..
cd ~
```

## 2) Tipe File dan Metadata

Linux melihat hampir semua objek sebagai file.

## Tipe file umum dari output `ls -l`

- `-`: regular file
- `d`: directory
- `l`: symbolic link
- `c`: character device
- `b`: block device
- `s`: socket
- `p`: named pipe

Contoh cek metadata:

```bash
ls -l /etc/hosts
stat /etc/hosts
file /bin/ls
```

## 3) User, Group, Permission

## Model permission

Ada 3 scope permission:

- `u` (user/owner)
- `g` (group)
- `o` (others)

Ada 3 bit permission:

- `r` (read = 4)
- `w` (write = 2)
- `x` (execute = 1)

## Arti permission pada file vs direktori

- File:
- `r`: bisa baca isi file
- `w`: bisa ubah isi file
- `x`: bisa eksekusi file
- Direktori:
- `r`: bisa lihat daftar nama file di dalam direktori
- `w`: bisa create/delete/rename entry di direktori
- `x`: bisa masuk (`cd`) dan akses inode berdasarkan nama

## Notasi numerik cepat

- `644` = `rw-r--r--` (umum untuk file konfigurasi/data)
- `755` = `rwxr-xr-x` (umum untuk direktori dan script executable)
- `600` = `rw-------` (file sensitif)
- `700` = `rwx------` (direktori private)

## Perintah inti permission

```bash
ls -l
chmod 640 file.txt
chmod u+x script.sh
chown appuser:appgroup app.conf
chgrp appgroup app.conf
```

## Special permission bits (pengantar)

- `setuid` (4xxx): program jalan dengan effective UID owner file
- `setgid` (2xxx): pada direktori, file baru mewarisi group parent
- `sticky bit` (1xxx): pada direktori, hanya owner file/root yang bisa hapus

Contoh umum:

```bash
ls -ld /tmp
chmod 1777 /shared
chmod 2750 /srv/app/shared
```

## 4) Umask dan Permission Default

`umask` menentukan bit yang dihilangkan saat file/dir dibuat.

- Default dasar:
- File baru dari base `666`
- Direktori baru dari base `777`

Contoh:

- `umask 022` -> file `644`, direktori `755`
- `umask 027` -> file `640`, direktori `750`

Command:

```bash
umask
umask -S
```

## 5) Identitas User dan Database Akun

## Informasi akun

```bash
whoami
id
groups
getent passwd | head
getent group | head
```

## File penting akun

- `/etc/passwd`: data user (username, UID, home, shell)
- `/etc/shadow`: hash password dan policy aging (akses root)
- `/etc/group`: data group
- `/etc/sudoers` dan `/etc/sudoers.d/*`: policy sudo

## 6) User Management Dasar (Aman)

```bash
sudo useradd -m -s /bin/bash trainee01
sudo passwd trainee01
sudo usermod -aG sudo trainee01
sudo chage -l trainee01
sudo getent passwd trainee01
sudo deluser --remove-home trainee01
```

Catatan:

- Selalu pakai `-aG` saat menambah secondary group agar group lama tidak tertimpa.
- Hindari login harian langsung sebagai `root`.

## 7) Sudo dan Prinsip Least Privilege

- Gunakan akun personal + `sudo`, bukan akun bersama.
- Jalankan command administratif seperlunya:
- `sudo systemctl restart nginx`
- Bukan membuka shell root panjang tanpa kebutuhan.
- Simpan jejak audit command dengan logging shell/journal bila policy tim mendukung.

## 8) Ownership Process dan Shell Session

Setiap process berjalan dengan UID/GID tertentu. Ini menentukan akses file dan port.

```bash
ps -eo user,pid,ppid,cmd --sort=user | head
echo "$SHELL"
echo "$PATH"
```

Pemahaman ini penting saat service gagal baca file config atau gagal bind port.

## 9) Latihan Praktik (20-30 Menit)

## Task A: Permission file

1. Buat file `secret.txt` di home.
2. Set permission agar hanya owner bisa baca/tulis.
3. Verifikasi dengan `ls -l`.

Target command:

```bash
touch secret.txt
chmod 600 secret.txt
ls -l secret.txt
```

## Task B: Shared directory tim

1. Buat direktori `/tmp/devops-share`.
2. Set group ownership ke group tim.
3. Aktifkan `setgid` agar file baru mewarisi group.

Target command:

```bash
sudo mkdir -p /tmp/devops-share
sudo chown root:devops /tmp/devops-share
sudo chmod 2770 /tmp/devops-share
ls -ld /tmp/devops-share
```

## Task C: Validasi identitas user

1. Cek UID, GID, dan group aktif user sekarang.
2. Jelaskan kenapa command tertentu butuh `sudo`.

## 10) Kesalahan Umum Pemula

- Memberi permission `777` ke file sensitif.
- Salah memakai `usermod -G` (tanpa `-a`) sehingga group lama hilang.
- Menjalankan semua command sebagai `root`.
- Mengubah permission direktori tanpa memahami efek bit `x`.
- Tidak mengecek ulang hasil perubahan dengan `ls -l` atau `namei -l`.
