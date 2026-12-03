# Decision Log — Praktikum Minggu 4
## Konfigurasi Jaringan Linux dan Firewall Dasar

### 1. Masalah yang Dihadapi
Saya membutuhkan konfigurasi IP statis pada interface Host-only agar VM dapat diakses melalui jaringan lokal. Selain itu, saya perlu menguji pembatasan akses layanan web menggunakan firewall Linux dan VirtualBox.

### 2. Keputusan Teknis

**a. Menggunakan Netplan**

Saya menggunakan Netplan untuk mengatur IP statis karena konfigurasi dapat disimpan secara permanen dan tetap berlaku setelah VM melakukan reboot.

**b. Memisahkan interface NAT dan Host-only**

Interface enp0s3 digunakan untuk NAT dengan IP 10.0.2.15/24, sedangkan enp0s8 menggunakan Host-only dengan IP 192.168.56.10/24. Gateway default tetap melalui NAT agar koneksi internet tidak terganggu.

**c. Menggunakan netplan try**

Saya menggunakan netplan try untuk menguji konfigurasi sebelum menerapkannya secara permanen agar risiko kehilangan koneksi dapat dikurangi.

**d. Menggunakan DROP pada pengujian firewall**

Saya menggunakan DROP untuk menguji pemblokiran koneksi port 8080 dan ICMP. SSH port 22 tetap diizinkan agar akses administrasi VM tidak terganggu.

### 3. Pengujian Dua Lapisan Keamanan

Saya menguji dua lapisan pengamanan, yaitu Port Forwarding VirtualBox dan firewall Linux.

Ketika aturan port forwarding web dihapus, halaman web tidak dapat diakses meskipun firewall Linux mengizinkan koneksi. Setelah aturan dikembalikan, halaman web dapat diakses kembali.

Hal ini menunjukkan bahwa kedua lapisan harus dikonfigurasi dengan benar agar layanan dapat diakses.

### 4. Perbandingan nftables dan iptables

Saya membuat aturan firewall menggunakan nftables dan iptables.

Hasil pengujian menunjukkan aturan iptables terlihat pada ruleset nftables melalui tabel ip filter. Hal ini menunjukkan sistem menggunakan backend iptables-nft.

### 5. Evaluasi Penggunaan AI

AI dapat membantu memberikan contoh aturan firewall, tetapi setiap perintah harus diperiksa sebelum dijalankan.

Aturan firewall yang terlalu ketat, seperti mengubah kebijakan INPUT menjadi DROP tanpa mengizinkan koneksi penting, dapat menyebabkan koneksi administrasi terputus.

Karena itu, pengujian dilakukan secara bertahap dan SSH port 22 tetap diizinkan.

### 6. Kesimpulan

Praktikum Minggu 4 berhasil dilakukan. Saya memahami konfigurasi IP statis menggunakan Netplan, routing jaringan, pengujian firewall menggunakan nftables dan iptables, serta hubungan antara firewall VirtualBox dan firewall Linux.
