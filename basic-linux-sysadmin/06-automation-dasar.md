# Automation Dasar: Bash dan Cron

Tujuan materi ini adalah membangun otomasi kecil yang aman, dapat diprediksi, dan mudah di-debug.

## 1) Kapan Perlu Otomasi

Gunakan otomasi untuk tugas berulang yang jelas aturannya:

- Health check periodik
- Rotasi/cleanup data tertentu
- Backup sederhana
- Validasi service setelah deploy kecil

Jangan otomatisasi proses yang belum stabil SOP-nya.

## 2) Fondasi Script Bash yang Aman

Template minimal:

```bash
#!/usr/bin/env bash
set -euo pipefail

# shellcheck disable=SC2034
SCRIPT_NAME="$(basename "$0")"

log() {
  printf '%s %s\n' "$(date '+%Y-%m-%d %H:%M:%S')" "$*"
}
```

Arti guardrail:

- `-e`: stop saat command gagal
- `-u`: error jika variabel belum didefinisikan
- `pipefail`: pipeline gagal jika salah satu command gagal

## 3) Input, Exit Code, dan Error Handling

Contoh script cek disk dengan exit code jelas:

```bash
#!/usr/bin/env bash
set -euo pipefail

THRESHOLD="${1:-80}"
usage="$(df / | awk 'NR==2 {gsub("%", "", $5); print $5}')"

if ! [[ "$THRESHOLD" =~ ^[0-9]+$ ]]; then
  echo "ERROR: threshold harus angka" >&2
  exit 2
fi

if [ "$usage" -ge "$THRESHOLD" ]; then
  echo "WARNING: disk usage ${usage}% >= ${THRESHOLD}%"
  exit 1
fi

echo "OK: disk usage ${usage}% < ${THRESHOLD}%"
exit 0
```

Konvensi sederhana:

- `0`: sukses
- `1`: warning/threshold terlampaui
- `2+`: error input/eksekusi

## 4) Logging Script

Praktik baik:

- Log dengan timestamp
- Pisahkan stdout dan stderr jika perlu
- Simpan log di lokasi konsisten

Contoh eksekusi dengan redirect:

```bash
/usr/local/bin/check_disk.sh 80 >> /var/log/check_disk.log 2>> /var/log/check_disk.err
```

## 5) Cron Job Dasar

Lihat dan edit cron:

```bash
crontab -l
crontab -e
```

Contoh schedule:

```cron
# tiap jam
0 * * * * /usr/local/bin/check_disk.sh 80 >> /var/log/check_disk.log 2>&1

# tiap hari jam 02:15
15 2 * * * /usr/local/bin/daily_report.sh >> /var/log/daily_report.log 2>&1
```

Tips cron:

- Gunakan absolute path untuk command dan file.
- Set environment penting di script (misal `PATH`) jika dibutuhkan.
- Pastikan script executable (`chmod +x`).

## 6) Debugging Cron dan Script

Checklist saat job tidak jalan:

1. Script bisa jalan manual atau tidak.
2. Permission file script benar atau tidak.
3. Path command di script valid atau tidak.
4. Log output menunjukkan error apa.

Command bantu:

```bash
ls -l /usr/local/bin/check_disk.sh
bash -x /usr/local/bin/check_disk.sh 80
journalctl -u cron -S today --no-pager
journalctl -u crond -S today --no-pager
```

## 7) Idempotensi dan Keamanan Otomasi

Prinsip idempotensi:

- Dijalankan berulang tetap hasilnya konsisten.
- Tidak menimbulkan efek samping tak terduga.

Contoh aman:

- `mkdir -p /path`
- Cek dulu sebelum hapus file
- Hindari wildcard destruktif tanpa validasi

## 8) Struktur Mini Project Otomasi

```text
ops-scripts/
- check_disk.sh
- check_service.sh
- rotate_tmp.sh
- README.md
- logs/
```

Isi `README.md` minimal:

- Tujuan script
- Parameter
- Contoh run
- Exit code
- Schedule cron

## 9) Lab Praktik (45 Menit)

## Lab A: Script check service

Buat script untuk cek apakah service aktif.

Ekspektasi:

- Input: nama service
- Output: status `OK` atau `CRITICAL`
- Exit code: `0` jika aktif, `2` jika tidak aktif

## Lab B: Integrasi cron

- Schedule script jalan tiap 5 menit.
- Simpan log output.
- Verifikasi minimal 2 kali eksekusi.

## Lab C: Failure simulation

- Sengaja hentikan service target.
- Validasi script mendeteksi status gagal.
- Restore service dan cek status kembali normal.

## 10) Kesalahan Umum Pemula

- Tidak pakai `set -euo pipefail`.
- Tidak memberi exit code yang bermakna.
- Bergantung pada relative path di cron.
- Tidak logging output sehingga sulit debug.
- Menjalankan otomasi destruktif tanpa dry-run/check.
