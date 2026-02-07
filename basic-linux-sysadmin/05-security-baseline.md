# Security Baseline Linux Server

Materi ini berisi standar minimum keamanan yang realistis untuk server Linux level operasional dasar.

## 1) Prinsip Keamanan Operasional

- Least privilege
- Defense in depth
- Secure by default
- Patch cepat dan terukur
- Auditability (semua perubahan bisa ditelusuri)

## 2) Hardening Akses SSH

File utama: `/etc/ssh/sshd_config`

Konfigurasi baseline:

```text
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
ClientAliveInterval 300
ClientAliveCountMax 2
```

Langkah aman setelah perubahan:

```bash
sudo sshd -t
sudo systemctl reload sshd
```

Checklist implementasi:

1. Pastikan minimal satu key admin valid sebelum menonaktifkan password login.
2. Simpan sesi SSH cadangan saat uji perubahan.
3. Reload service, lalu uji login dari terminal baru.

## 3) User dan Privilege Management

Prinsip:

- Satu akun per orang, hindari shared account.
- Akses admin via `sudo`, bukan login root langsung.
- Review anggota `sudo`/`wheel` berkala.

Command audit cepat:

```bash
getent group sudo
getent group wheel
sudo -l -U <username>
lastlog | head
```

## 4) File Permission Hygiene

Target:

- File sensitif hanya bisa dibaca owner/service owner.
- Secret/key file tidak world-readable.

Command audit:

```bash
find /etc -xdev -type f -perm -o+r | head
find /home -xdev -type f -name "*.pem" -perm -o+r
ls -l /etc/ssh
```

Catatan: gunakan hasil audit sebagai indikasi awal, lalu verifikasi manual sebelum perubahan massal.

## 5) Patch dan Vulnerability Exposure

## Debian/Ubuntu

```bash
sudo apt update
apt list --upgradable
sudo apt upgrade -y
```

## RHEL/Fedora

```bash
sudo dnf check-update
sudo dnf upgrade -y
```

Praktik patch aman:

1. Catat scope paket yang di-upgrade.
2. Jalankan di maintenance window bila service kritikal.
3. Validasi service utama setelah patch.
4. Simpan changelog singkat tindakan patch.

## 6) Firewall Minimum Policy

- Default deny incoming jika policy memungkinkan.
- Allow hanya port yang dibutuhkan bisnis.
- Jangan membuka port debug/admin ke publik.

Contoh UFW:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw allow 443/tcp
sudo ufw status verbose
```

## 7) Logging dan Audit Dasar

Tujuan:

- Mengetahui siapa melakukan apa dan kapan.
- Mempermudah investigasi insiden.

Command penting:

```bash
sudo journalctl -p warning -S today --no-pager
sudo journalctl -u ssh -S today --no-pager
sudo last -n 20
```

## 8) Service Exposure Review

Cek service yang terbuka ke jaringan:

```bash
ss -tulpen
```

Tindakan:

1. Identifikasi service yang tidak seharusnya exposed.
2. Nonaktifkan service tidak perlu.
3. Batasi bind address atau tutup port via firewall.

## 9) Incident Response Basic untuk Admin Junior

1. Triage cepat: dampak, scope host, timeline awal.
2. Containment ringan: batasi akses/isolasi service bila perlu.
3. Kumpulkan bukti minimal: log, process list, koneksi aktif.
4. Eskalasi ke senior/security jika indikator kompromi kuat.
5. Dokumentasikan semua command yang dijalankan.

## 10) Lab Praktik (30-45 Menit)

## Lab A: Hardening SSH aman

- Ubah parameter SSH baseline.
- Validasi konfigurasi dan uji login key-based.

## Lab B: Audit akses admin

- List user di grup admin.
- Verifikasi hak `sudo` user tertentu.

## Lab C: Kurangi attack surface

- Temukan port terbuka tidak perlu.
- Nonaktifkan service dan verifikasi dampaknya.

## 11) Kesalahan Umum Pemula

- Menonaktifkan password login SSH tanpa verifikasi key terlebih dulu.
- Membuka terlalu banyak port "sementara" lalu lupa ditutup.
- Menjalankan service sebagai root tanpa alasan kuat.
- Tidak melakukan review berkala user admin.
- Tidak menulis log perubahan keamanan.
