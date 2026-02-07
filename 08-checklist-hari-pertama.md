# Checklist Hari Pertama Jadi Linux Sysadmin

## Akses dan Identitas

- [ ] Punya akun personal + akses `sudo` sesuai peran
- [ ] SSH key terpasang, login password dinonaktifkan (jika policy mendukung)
- [ ] Hostname dan timezone server terverifikasi

## Kesehatan Sistem

- [ ] Cek uptime, load average, memory, disk
- [ ] Cek service kritikal (`systemctl --failed`)
- [ ] Cek log error 24 jam terakhir

## Keamanan Dasar

- [ ] Pastikan patch terakhir terpasang
- [ ] Review user/group admin
- [ ] Verifikasi firewall aktif dan aturan minimum benar

## Operasional

- [ ] Tahu lokasi config dan log aplikasi utama
- [ ] Tahu prosedur restart service yang aman
- [ ] Tahu jalur eskalasi saat incident

## Otomasi

- [ ] Verifikasi job scheduler (cron/systemd timer)
- [ ] Pastikan script operasional punya logging
- [ ] Simpan command rutin dalam runbook tim

## Penutup

Checklist ini harus diulang berkala, bukan hanya sekali saat onboarding.
