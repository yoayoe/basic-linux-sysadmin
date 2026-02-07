# Networking Dasar untuk Sysadmin

Materi ini membantu peserta mendiagnosis masalah konektivitas secara sistematis dari layer host sampai service.

## 1) Konsep Inti yang Wajib Dipahami

- Interface: adapter jaringan pada host (`eth0`, `ens18`, `lo`)
- IP address: identitas host di jaringan
- Subnet: batas jaringan (contoh `/24`)
- Gateway: pintu keluar ke jaringan lain
- Port: endpoint service (`22`, `80`, `443`)
- DNS: menerjemahkan nama domain ke IP

## 2) Cek Interface, IP, dan Route

```bash
ip -br a
ip route
hostname -I
```

Interpretasi cepat:

- Interface harus `UP` jika dipakai.
- Pastikan IP sesuai subnet yang benar.
- Harus ada default route untuk akses keluar jaringan.

Contoh cek default route:

```bash
ip route | grep default
```

## 3) Uji Konektivitas Bertahap

Gunakan urutan ini agar diagnosis cepat dan rapi.

1. Uji loopback lokal.
2. Uji IP sendiri.
3. Uji gateway.
4. Uji host lain dalam subnet.
5. Uji internet IP publik.
6. Uji nama domain (DNS).

```bash
ping -c 2 127.0.0.1
ping -c 2 <ip-host-sendiri>
ping -c 2 <ip-gateway>
ping -c 2 8.8.8.8
ping -c 2 example.com
```

Jika `8.8.8.8` bisa tetapi `example.com` gagal, masalah kemungkinan di DNS.

## 4) Cek Port dan Socket Service

```bash
ss -tulpen
ss -tulpen | grep ':80\|:443\|:22'
curl -I http://localhost
nc -zv 127.0.0.1 22
```

Fokus pengecekan:

- Service benar-benar listening di port target.
- Listening address benar (`0.0.0.0`, `127.0.0.1`, atau IP spesifik).
- Process owner dan PID service sesuai ekspektasi.

Kesalahan umum:

- Service hanya listen di `127.0.0.1` sehingga tidak bisa diakses dari host lain.

## 5) DNS dan Name Resolution

```bash
cat /etc/hosts
cat /etc/resolv.conf
getent hosts example.com
```

Checklist DNS:

1. Nameserver di `resolv.conf` valid.
2. Entri `hosts` tidak menimpa domain penting dengan IP salah.
3. Resolusi `getent` mengembalikan IP yang benar.

## 6) Firewall Dasar

## UFW (Debian/Ubuntu)

```bash
sudo ufw status verbose
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw delete allow 80/tcp
```

## firewalld (RHEL/Fedora)

```bash
sudo firewall-cmd --state
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --list-all
sudo firewall-cmd --add-service=http --permanent
sudo firewall-cmd --add-service=https --permanent
sudo firewall-cmd --reload
```

Prinsip:

- Terapkan rule minimum yang diperlukan.
- Dokumentasikan setiap perubahan rule.

## 7) Workflow Troubleshooting Network (L1-L2 Ops)

1. Verifikasi gejala: timeout, connection refused, atau DNS failure.
2. Cek interface/IP/route.
3. Cek service listening di port target.
4. Cek firewall host.
5. Uji koneksi dari host lain.
6. Korelasikan hasil dengan log service.

## 8) Bedakan Jenis Error Koneksi

- `Connection refused`: host reachable, tapi port tidak listen/ditolak.
- `Connection timed out`: paket tidak sampai balik (routing/firewall/network path).
- `Name or service not known`: masalah resolusi DNS.

## 9) Lab Praktik (30-45 Menit)

## Lab A: Service tidak reachable dari host lain

Tujuan: temukan apakah masalah di bind address, firewall, atau service mati.

Command kunci:

```bash
ip -br a
ss -tulpen | grep :80
systemctl status nginx
sudo ufw status verbose
curl -I http://localhost
```

## Lab B: DNS salah konfigurasi

Tujuan: bedakan masalah DNS vs konektivitas IP.

Command kunci:

```bash
ping -c 2 8.8.8.8
getent hosts example.com
cat /etc/resolv.conf
```

## Lab C: Port bentrok

Tujuan: identifikasi proses yang memakai port yang sama.

Command kunci:

```bash
ss -tulpen | grep :8080
ps -fp <pid>
```

## 10) Kesalahan Umum Pemula

- Melompat langsung ke restart service tanpa cek route/firewall.
- Tidak membedakan timeout vs refused.
- Hanya tes dari localhost, tidak tes dari host lain.
- Mengubah banyak variabel sekaligus sehingga root cause tidak jelas.
- Tidak mencatat output penting saat investigasi.
