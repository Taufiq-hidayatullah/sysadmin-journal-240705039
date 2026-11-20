Permasalahan: Memisahkan direktori /var dari partisi root agar pertumbuhan log/cache tidak memenuhi sistem utama, serta menambah kapasitas penyimpanan secara dinamis tanpa downtime.
Keputusan Teknis:

Memilih ukuran LV var sebesar 5 GB (atau sesuaikan dengan pilihan Anda) berdasarkan sisa ruang VFree pada ubuntu-vg agar cukup menampung log sekaligus menyisakan ruang untuk eksperimen.
Menggunakan rsync -aHAX --numeric-ids daripada cp -r karena rsync dengan flag tersebut mempertahankan permissions, ownership (UID/GID numerik), timestamps, hard links, ACL, dan extended attributes yang sangat krusial bagi file sistem di /var.
Melakukan validasi sudo findmnt --verify dan sudo mount -a sebelum reboot untuk memastikan sintaks /etc/fstab benar dan mencegah VM masuk ke emergency mode saat booting.
Pada server produksi nyata, LVM jauh lebih unggul dibanding partisi konvensional karena memungkinkan penambahan kapasitas lintas disk fisik dan online resizing tanpa mematikan layanan.
Evaluasi AI:AI menyarankan rm -rf /var langsung setelah menyalin data, padahal hal itu berbahaya karena proses sistem masih menulis ke /var lama; prosedur aman adalah me-rename menjadi /old_var dan menghapusnya hanya setelah reboot berhasil

