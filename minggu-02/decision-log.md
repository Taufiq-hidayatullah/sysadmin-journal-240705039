Permasalahan: Kebutuhan direktori kolaborasi untuk 3 tim berbeda (Music, Research, dan SecureDocs) agar anggota tim bisa berbagi dan mengedit file bersama tanpa bisa diakses oleh pengguna luar (Others), serta khusus untuk SecureDocs perlu dicegah penghapusan file antar-anggota tim.
Keputusan Teknis:

Menggunakan group khusus (music, research, finance) dan izin 770 dibandingkan chmod 777 untuk menerapkan prinsip least-privilege (hanya pihak yang berwenang yang mendapat akses, Others diberi akses 0).

Menggunakan SetGID (2770) pada Music dan Research agar setiap file baru yang dibuat di dalam direktori otomatis mewarisi group direktori tersebut, bukan primary group pembuat file.

Menggunakan SetGID + Sticky Bit (3770) pada SecureDocs (drwxrws--T) agar selain mewarisi group, file di dalamnya hanya bisa dihapus atau diubah namanya oleh pemilik asli file tersebut atau root.

Evaluasi AI: (Tuliskan analisis singkat Anda mengenai perintah yang disusun di atas, misalnya: penggunaan umask 0002 sangat krusial saat pengujian via sudo -u karena default umask non-interaktif 0022 akan membuat file tidak memiliki izin tulis group (g+w), serta pentingnya menghindari chmod -R sembarangan pada direktori yang sudah berisi file agar tidak merusak izin file yang ada).
