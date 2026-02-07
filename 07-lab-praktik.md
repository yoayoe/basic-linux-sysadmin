# Lab Praktik dan Mini Incident

## Lab 1: Service Web Tidak Bisa Diakses

## Skenario

Aplikasi web down. User dapat timeout saat akses port 80.

## Tugas Peserta

1. Verifikasi service berjalan.
2. Cek port listening.
3. Cek firewall.
4. Cek log service.
5. Recovery service dan validasi.

## Hint Perintah

```bash
systemctl status nginx
ss -tulpen | grep :80
journalctl -u nginx -n 50 --no-pager
sudo ufw status
curl -I http://localhost
```

## Lab 2: Disk `/var` Penuh

## Skenario

Server melambat, service gagal write log.

## Tugas Peserta

1. Identifikasi partisi penuh.
2. Cari direktori paling besar.
3. Putuskan tindakan cleanup aman.
4. Verifikasi service normal kembali.

## Hint Perintah

```bash
df -h
du -sh /var/* | sort -h
journalctl --vacuum-time=7d
```

## Lab 3: User Salah Permission

## Skenario

User aplikasi tidak bisa baca file konfigurasi.

## Tugas Peserta

1. Identifikasi owner/group file.
2. Koreksi permission minimal yang diperlukan.
3. Uji ulang akses user aplikasi.

## Hint Perintah

```bash
ls -l /etc/myapp/config.yml
sudo chown myapp:myapp /etc/myapp/config.yml
sudo chmod 640 /etc/myapp/config.yml
```

## Rubrik Penilaian

- Akurasi diagnosis
- Urutan troubleshooting
- Keamanan tindakan perbaikan
- Kemampuan validasi setelah fix
