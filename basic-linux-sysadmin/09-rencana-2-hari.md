# Rencana Detail 2 Hari (Per Jam)

## Format Kelas

- Durasi per hari: 8 jam (termasuk istirahat)
- Komposisi: 30% teori, 70% praktik
- Metode: demo singkat, hands-on, mini incident

## Hari 1

### 09:00 - 09:30 | Kickoff dan Setup

- Perkenalan tujuan kelas, ekspektasi, aturan lab
- Cek environment: akses VM, user, koneksi jaringan
- Validasi tools: terminal, editor, akses sudo

### 09:30 - 10:30 | Linux Fundamentals

- Struktur filesystem: `/etc`, `/var`, `/home`, `/tmp`, `/usr`
- User, group, permission model
- Praktik: `ls -l`, `chmod`, `chown`, `id`, `umask`

### 10:30 - 10:45 | Istirahat

### 10:45 - 12:00 | User dan Access Management

- `useradd`, `passwd`, group membership
- Pengenalan `sudo` dan least privilege
- Lab: buat user baru dan berikan akses terbatas

### 12:00 - 13:00 | Istirahat Siang

### 13:00 - 14:30 | Operasi Harian Sysadmin

- `systemctl` dan `journalctl`
- Monitoring proses dan resource: `ps`, `top`, `free`, `uptime`
- Lab: start/stop/restart service dan analisis log

### 14:30 - 14:45 | Istirahat

### 14:45 - 16:15 | Storage dan Filesystem

- Cek kapasitas: `df`, `du`, `lsblk`
- Mount dasar dan hygiene log
- Lab incident: partisi penuh, identifikasi dan recovery

### 16:15 - 17:00 | Review Harian + Quiz Praktik

- Rekap problem yang ditemukan peserta
- Quiz command-based singkat
- Tugas: siapkan runbook troubleshooting versi pribadi

## Hari 2

### 09:00 - 09:30 | Recap Hari 1

- Bahas temuan dan kesalahan umum
- Pemanasan command challenge 10 menit

### 09:30 - 10:45 | Networking Dasar

- `ip`, `route`, `ss`, `ping`, `curl`, `getent`
- DNS dan firewall dasar (`ufw`/`firewalld`)
- Lab: diagnosa koneksi service antar host

### 10:45 - 11:00 | Istirahat

### 11:00 - 12:00 | Security Baseline

- SSH hardening dasar
- Patch management dan kontrol akses admin
- Checklist keamanan minimum server baru

### 12:00 - 13:00 | Istirahat Siang

### 13:00 - 14:15 | Automation Dasar

- Struktur script Bash aman (`set -euo pipefail`)
- Exit code, logging, validasi sederhana
- Lab: script health check disk/service

### 14:15 - 14:30 | Istirahat

### 14:30 - 16:00 | Final Incident Simulation

- Skenario gabungan: service down + port issue + disk pressure
- Peserta wajib dokumentasi langkah diagnosis
- Fokus pada urutan troubleshooting yang defensible

### 16:00 - 17:00 | Debrief, Post-Test, dan Next Step

- Post-test praktik individu
- Feedback berbasis rubrik
- Penugasan lanjutan: checklist operasional hari pertama

## Output yang Diharapkan Setelah 2 Hari

- Peserta bisa menjalankan operasi dasar server Linux secara aman
- Peserta bisa melakukan troubleshooting incident umum level junior
- Peserta punya runbook dasar untuk operasional harian
