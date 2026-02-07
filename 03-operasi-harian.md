# Operasi Harian Sysadmin

Materi ini fokus ke kebiasaan operasional harian agar server stabil, aman, dan mudah ditroubleshoot.

## 1) Daily Health Check (15-20 Menit)

Lakukan pengecekan ringkas ini di awal shift.

```bash
hostnamectl
uptime
who -b
free -h
df -h
systemctl --failed
```

Interpretasi cepat:

- `uptime`: lihat load average, bandingkan dengan jumlah CPU core.
- `free -h`: cek tekanan memory (kolom available rendah terus-menerus).
- `df -h`: pastikan partisi kritikal (`/`, `/var`, `/home`) tidak mendekati penuh.
- `systemctl --failed`: daftar service gagal yang perlu ditindak.

## 2) Service Management dengan systemd

## Command dasar yang wajib hafal

```bash
sudo systemctl status nginx
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl reload nginx
sudo systemctl enable nginx
sudo systemctl disable nginx
```

`restart` vs `reload`:

- `restart`: stop lalu start ulang process (potensi interrupt singkat).
- `reload`: muat ulang konfigurasi tanpa full restart (jika didukung service).

## Investigasi service gagal start

```bash
sudo systemctl status nginx --no-pager
sudo journalctl -u nginx -n 100 --no-pager
sudo journalctl -u nginx --since "1 hour ago" --no-pager
sudo systemctl cat nginx
```

Checklist diagnosis:

1. Cek syntax config aplikasi (`nginx -t`, `sshd -t`, dll).
2. Cek file permission config/cert/key.
3. Cek port bentrok.
4. Cek dependency unit (service lain belum siap).

## 3) Monitoring Process dan Resource

## Command inti observasi

```bash
ps -eo user,pid,ppid,%cpu,%mem,cmd --sort=-%cpu | head
top
free -h
uptime
vmstat 1 5
```

## Kelola process dengan aman

```bash
kill -TERM <pid>
kill -KILL <pid>
pkill -f "nama-proses"
```

Prinsip:

- Mulai dari signal halus (`TERM`) sebelum `KILL`.
- Pastikan PID benar agar tidak mematikan proses yang salah.

## 4) Storage dan Filesystem Ops

## Cek kapasitas dan pertumbuhan data

```bash
df -h
df -i
du -sh /var/log/* | sort -h
lsblk
mount | head
```

Poin penting:

- `df -i` untuk cek inode exhaustion (sering terlewat walau disk space masih ada).
- Cleanup log harus aman dan terkontrol, jangan menghapus file sembarang di `/var/lib`.

## Mount dasar dan persistensi

```bash
sudo mount /dev/sdb1 /mnt/data
cat /etc/fstab
sudo mount -a
```

Gunakan UUID di `/etc/fstab` agar tidak tergantung nama device yang bisa berubah.

## 5) Package Management dan Patch Routine

## Debian/Ubuntu (`apt`)

```bash
sudo apt update
apt list --upgradable
sudo apt upgrade -y
sudo apt install nginx
sudo apt remove nginx
```

## RHEL/CentOS/Fedora (`dnf`)

```bash
sudo dnf check-update
sudo dnf upgrade -y
sudo dnf install nginx
sudo dnf remove nginx
```

Praktik aman saat patch:

1. Catat service kritikal sebelum upgrade.
2. Lakukan upgrade di jam maintenance.
3. Verifikasi health check setelah upgrade.

## 6) Log Reading Workflow

## Sumber log utama

- `journalctl` untuk unit systemd
- `/var/log/syslog` (Debian/Ubuntu)
- `/var/log/messages` (RHEL family)
- Log aplikasi di `/var/log/<app>/`

## Pattern pencarian cepat

```bash
sudo journalctl -p err -S today --no-pager
sudo journalctl -u nginx -S "30 min ago" --no-pager
sudo tail -n 100 /var/log/syslog
sudo grep -Ei "error|fail|critical" /var/log/syslog | tail -n 50
```

Tips:

- Gunakan window waktu sempit agar sinyal lebih jelas.
- Cocokkan timestamp log dengan waktu keluhan user.

## 7) SOP Troubleshooting Cepat (5 Langkah)

1. Definisikan gejala: apa yang rusak dan sejak kapan.
2. Cek service state dan log terkait.
3. Cek resource host (CPU, memory, disk, inode).
4. Cek port/listener dan dependency.
5. Lakukan perbaikan minimal, verifikasi, lalu dokumentasikan.

## 8) Runbook Harian (Template)

Gunakan template singkat ini untuk operasional shift:

```text
[Tanggal/Jam]
Host:
Pemeriksaan:
- Uptime/load:
- Memory:
- Disk/inode:
- Failed units:
- Alert penting:
Tindakan:
Verifikasi:
Next action:
```

## 9) Latihan Praktik Operasional (30-45 Menit)

## Task A: Service unhealthy

Tujuan: pulihkan service `nginx` yang gagal start.

Command kunci:

```bash
systemctl status nginx
journalctl -u nginx -n 100 --no-pager
nginx -t
systemctl restart nginx
curl -I http://localhost
```

## Task B: Resource pressure

Tujuan: identifikasi penyebab load tinggi atau memory rendah.

Command kunci:

```bash
uptime
ps -eo pid,user,%cpu,%mem,cmd --sort=-%mem | head
free -h
vmstat 1 5
```

## Task C: Disk growth

Tujuan: cari sumber pertumbuhan `/var` dan lakukan tindakan aman.

Command kunci:

```bash
df -h /var
du -sh /var/* | sort -h
journalctl --vacuum-time=7d
```

## 10) Kesalahan Umum Pemula

- Restart service tanpa cek config test terlebih dulu.
- Hanya melihat `df -h`, lupa cek inode dengan `df -i`.
- Langsung `kill -9` tanpa mencoba `TERM`.
- Upgrade package di jam sibuk tanpa rencana rollback.
- Tidak mencatat tindakan saat incident, sehingga sulit diaudit.
