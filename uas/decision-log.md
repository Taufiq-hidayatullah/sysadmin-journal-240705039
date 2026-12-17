# DECISION LOG UAS
## Server Arsip Departemen

**Nama:** Taufiq Hidayatullah  
**NIM:** 240705039  
**Kata identitas:** publikasi  
**IP Host-only:** 192.168.56.39  
**Port layanan web:** 8099

---

## 1. Permasalahan

Server Arsip Departemen membutuhkan penyimpanan khusus untuk menyimpan dokumen, pengaturan hak akses bagi dosen dan mahasiswa, serta layanan web untuk menampilkan dokumen publik. Sistem harus tetap berjalan setelah reboot dan hanya mengizinkan akses jaringan sesuai kebijakan keamanan.

## 2. Keputusan Teknis

### A. Storage

Saya menggunakan LVM karena kapasitas logical volume dapat diperbesar sesuai kebutuhan tanpa harus membuat ulang seluruh penyimpanan. Logical volume `lv_publikasi` awalnya dibuat sebesar 1 GB, kemudian diperbesar menjadi 1,5 GB karena kebutuhan kapasitas penyimpanan.

Filesystem menggunakan ext4 dan dipasang pada `/srv/publikasi`. Konfigurasi mount ditambahkan ke `/etc/fstab` agar otomatis aktif setelah reboot. Sebelum reboot, saya memeriksa konfigurasi menggunakan `findmnt --verify --verbose` dan `mount -a` untuk mengurangi risiko kesalahan mount.

### B. User, Group, dan Permission

Saya membuat dua group, yaitu `dosen` dan `mahasiswa`, serta empat user: `dosen1`, `dosen2`, `mhs1`, dan `mhs2`.

Tiga direktori menggunakan permission berikut:

- `dosen-only`: 2770 (`drwxrws---`), agar hanya anggota group dosen yang dapat mengakses dan mengubah isi direktori. SetGID membuat file baru mewarisi group direktori.
- `tugas`: 3770 (`drwxrws--T`), agar anggota group mahasiswa dapat bekerja bersama, sedangkan Sticky Bit membatasi penghapusan file milik pengguna lain.
- `publik`: 2775 (`drwxrwsr-x`), agar anggota group dosen dapat mengelola isi direktori dan pengguna lain dapat membaca serta mengaksesnya.

Saya menggunakan group dan permission khusus, bukan `chmod 777`, karena setiap pengguna harus memperoleh hak akses sesuai tugasnya. Penggunaan `umask 0002` mendukung kolaborasi group.

### C. Jaringan

Saya menggunakan Netplan karena konfigurasi jaringan dapat disimpan secara permanen dan diterapkan kembali setelah reboot. Saya membuat `/etc/netplan/70-uas.yaml` untuk mengatur IP Host-only `192.168.56.39/24` dan rute statis `172.16.9.0/24` melalui `192.168.56.1`.

Saya tidak menambahkan default route pada interface Host-only karena default route internet tetap menggunakan interface NAT `enp0s3` melalui gateway `10.0.2.2`.

Saya menggunakan `netplan try` agar konfigurasi dapat diuji dan dikembalikan otomatis jika tidak diterima sebelum waktu habis.

### D. Firewall

Saya menggunakan nftables dengan chain input dan policy `accept`. Urutan aturan adalah:

1. Mengizinkan TCP port 22 agar akses SSH tetap tersedia.
2. Mengizinkan TCP port 8099 dari alamat sumber `192.168.56.1`.
3. Menolak akses TCP port 8099 dari sumber lainnya menggunakan `drop`.

Aturan izin sumber tertentu harus berada sebelum aturan drop agar koneksi yang diizinkan tidak ikut terblokir.

Akses melalui Host-only berhasil karena sumber koneksi cocok dengan alamat yang diizinkan. Akses melalui Port Forwarding NAT tidak berhasil karena alamat sumber yang diterima VM tidak cocok dengan aturan izin tersebut. Akibatnya koneksi terkena aturan drop. Hal ini menunjukkan pentingnya memahami dua lapisan jaringan: Port Forwarding VirtualBox dan firewall di dalam VM.

## 3. Jawaban Bagian D — Kasus Diagnosis

### Kasus 1: Halaman tidak terbuka dari laptop

**Penyebab:** Guest Port pada Port Forwarding salah, yaitu 8049, sedangkan layanan berjalan pada port 8094.

**Urutan pemeriksaan:**
1. Memeriksa layanan menggunakan `ss -tulpn`.
2. Memeriksa aturan firewall menggunakan `nft list ruleset`.
3. Memeriksa Host Port dan Guest Port pada VirtualBox.

**Perbaikan:** Mengubah Guest Port menjadi 8094 agar sama dengan port layanan.

### Kasus 2: Direktori kosong setelah reboot

**Penyebab:** Salah penulisan nama logical volume pada `/etc/fstab`. Nama perangkat yang benar adalah `/dev/mapper/vg_data-lv_riset`, bukan `/dev/mapper/vg_data-lv-riset`.

**Urutan pemeriksaan:**
1. Memeriksa mount menggunakan `df -h`.
2. Memeriksa konfigurasi dengan `findmnt --verify --verbose`.
3. Memeriksa logical volume menggunakan `sudo lvs`.
4. Mencocokkan nama perangkat dengan isi `/etc/fstab`.

**Perbaikan:** Membetulkan nama perangkat pada `/etc/fstab`, menjalankan `systemctl daemon-reload`, lalu `mount -a` dan melakukan verifikasi.

### Kasus 3: Dosen kedua tidak dapat mengedit file dosen pertama

**Penyebab:**
1. Direktori kolaborasi belum menggunakan SetGID sehingga file baru tidak otomatis mewarisi group direktori.
2. File dibuat ketika pembuatnya menggunakan group utama `dosen1`, sehingga file memiliki group `dosen1`, bukan group bersama `dosen`.

**Perbaikan file yang sudah dibuat:**
- Mengubah group file menjadi `dosen` dengan `chgrp`.
- Memberikan izin group menulis dengan `chmod 664`.

**Pencegahan:**
- Mengatur direktori dengan permission `2770`.
- Memastikan pembuat file menggunakan group bersama `dosen`.
- Menggunakan `umask 0002`.

## 4. Penggunaan dan Evaluasi AI

Saya menggunakan AI selama praktikum untuk membantu memahami instruksi modul, memeriksa konfigurasi Netplan, menjelaskan perintah LVM, memeriksa permission, serta menganalisis aturan nftables dan hasil pengujian jaringan.

Contoh prompt evaluasi:

"Buatkan solusi konfigurasi permission dan firewall untuk Server Arsip Departemen yang memiliki group dosen dan mahasiswa, direktori kolaborasi, serta layanan web yang hanya dapat diakses melalui Host-only."

**Evaluasi kritis:**

Saya memeriksa solusi AI berdasarkan kebutuhan modul dan hasil pengujian langsung. Penggunaan `chmod 777` tidak tepat karena memberikan hak akses terlalu luas. Penggunaan `chmod -R` tanpa pemeriksaan juga berisiko mengubah permission file secara tidak sengaja.

Firewall dengan policy `drop` dapat menyebabkan akses SSH terputus jika aturan izin tidak lengkap. Karena itu, policy tetap `accept` dan SSH port 22 diizinkan. Pengaturan default route pada Host-only juga tidak diperlukan karena gateway internet tetap menggunakan NAT.

Konfigurasi `/etc/fstab` harus diperiksa sebelum reboot agar kesalahan nama perangkat tidak menyebabkan mount gagal. Konfigurasi jaringan diuji menggunakan `netplan try` sebelum diterapkan secara permanen.

Kesimpulannya, AI membantu memahami dan memeriksa pekerjaan, tetapi setiap perintah tetap harus dibandingkan dengan modul dan diuji langsung pada VM.

---

## 5. Kesimpulan

Praktikum ini berhasil menerapkan pengelolaan storage menggunakan LVM, pengaturan user dan group, permission direktori, konfigurasi jaringan permanen dengan Netplan, serta pembatasan akses layanan web menggunakan nftables. Pengujian reboot membuktikan bahwa storage, permission, dan jaringan tetap tersimpan. Layanan web dan aturan firewall perlu dijalankan kembali karena tidak dibuat persisten.
