# Rencana Detail 5 Hari (Per Jam)

## Format Kelas

- Durasi per hari: 8 jam (termasuk istirahat)
- Fokus: pembentukan kebiasaan operasional yang rapi
- Deliverable: runbook tim mini + evaluasi praktik harian

## Hari 1 - Fondasi Linux

### 09:00 - 09:30 | Kickoff dan Orientasi

- Tujuan, alur, standar kelas
- Setup lab dan validasi environment

### 09:30 - 10:30 | Struktur Sistem Linux

- Filesystem hierarchy dan fungsi direktori penting
- Navigasi efektif command line

### 10:30 - 10:45 | Istirahat

### 10:45 - 12:00 | User, Group, Permission

- Model akses Linux dan praktik least privilege
- Lab: kasus akses file gagal karena permission

### 12:00 - 13:00 | Istirahat Siang

### 13:00 - 14:30 | Manajemen File dan Text Processing

- `find`, `xargs`, `sort`, `uniq`, `awk`, `sed` dasar
- Lab: audit file besar dan file sensitif

### 14:30 - 14:45 | Istirahat

### 14:45 - 16:15 | Package Management dan Environment Hygiene

- `apt`/`dnf` lifecycle dasar
- Verifikasi versi paket dan update aman

### 16:15 - 17:00 | Quiz dan Review

- Command drill
- Debrief kesalahan umum hari 1

## Hari 2 - Operasi Service dan Monitoring

### 09:00 - 09:30 | Recap + Warm Up

- Review command prioritas hari 1

### 09:30 - 10:45 | Systemd Deep Basic

- Unit service, start order, restart policy
- Lab: service gagal start

### 10:45 - 11:00 | Istirahat

### 11:00 - 12:00 | Logging dan Observability Dasar

- `journalctl`, log app di `/var/log`
- Teknik baca log berbasis hipotesis

### 12:00 - 13:00 | Istirahat Siang

### 13:00 - 14:30 | Process dan Resource Troubleshooting

- CPU, memory, IO symptom
- Lab: proses runaway dan memory pressure

### 14:30 - 14:45 | Istirahat

### 14:45 - 16:15 | Storage Ops

- Partisi, mount, kapasitas, cleanup aman
- Lab incident: disk penuh, service write gagal

### 16:15 - 17:00 | Incident Review

- Presentasi langkah troubleshooting peserta

## Hari 3 - Networking untuk Sysadmin

### 09:00 - 09:30 | Recap + Command Challenge

### 09:30 - 10:45 | Network Basics in Linux

- `ip`, route table, gateway, DNS
- Bedakan layer masalah: host/network/service

### 10:45 - 11:00 | Istirahat

### 11:00 - 12:00 | Port, Socket, Connectivity

- `ss`, `nc`, `curl`, `ping`, `traceroute` (opsional)
- Lab: service listen tapi tidak reachable

### 12:00 - 13:00 | Istirahat Siang

### 13:00 - 14:30 | Firewall Dasar

- `ufw` atau `firewalld` rule minimum
- Lab: salah rule firewall dan recovery

### 14:30 - 14:45 | Istirahat

### 14:45 - 16:15 | End-to-End Network Troubleshooting

- Skenario multi-penyebab (DNS + port + firewall)
- Dokumentasi kronologi investigasi

### 16:15 - 17:00 | Review Harian

## Hari 4 - Security Baseline dan Automation

### 09:00 - 09:30 | Recap Hari 3

### 09:30 - 10:45 | Security Baseline

- SSH hardening, akun admin, patching discipline
- Audit sederhana konfigurasi server

### 10:45 - 11:00 | Istirahat

### 11:00 - 12:00 | Incident Response Basic

- Triage cepat, containment ringan, eskalasi
- Simulasi: login mencurigakan

### 12:00 - 13:00 | Istirahat Siang

### 13:00 - 14:30 | Bash Scripting Fundamental

- Struktur script, guardrail, error handling
- Lab: script cek service + disk + alert sederhana

### 14:30 - 14:45 | Istirahat

### 14:45 - 16:15 | Scheduling dan Operasional Otomasi

- `cron`, logging output, validasi eksekusi
- Lab: job harian dan verifikasi hasil

### 16:15 - 17:00 | Review Script Peserta

## Hari 5 - Capstone Operasional

### 09:00 - 09:30 | Briefing Capstone

- Rules, rubrik, pembagian peran

### 09:30 - 10:45 | Capstone Round 1

- Incident awal: service down
- Target: restore service + root cause awal

### 10:45 - 11:00 | Istirahat

### 11:00 - 12:00 | Capstone Round 2

- Incident lanjutan: disk pressure + log growth

### 12:00 - 13:00 | Istirahat Siang

### 13:00 - 14:30 | Capstone Round 3

- Incident lanjutan: network dan firewall regression

### 14:30 - 14:45 | Istirahat

### 14:45 - 16:00 | Dokumentasi dan Presentasi

- Tiap tim presentasi timeline incident
- Action item prevention dan hardening

### 16:00 - 17:00 | Post-Test + Penutupan

- Evaluasi individu
- Rencana belajar 30 hari setelah kelas

## Output yang Diharapkan Setelah 5 Hari

- Mampu menangani incident dasar-menengah secara sistematis
- Mampu menulis script operasional kecil yang aman
- Memiliki runbook awal untuk aktivitas on-call junior
