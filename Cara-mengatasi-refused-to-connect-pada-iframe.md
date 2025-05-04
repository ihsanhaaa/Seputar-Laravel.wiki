### Website secara eksplisit melarang tampil di dalam iframe di situs lain. Ini umum dilakukan untuk mencegah:

1. Clickjacking

2. Pencurian data atau sesi pengguna

3. Penyalahgunaan tampilan web pihak ketiga

Solusi untuk mengatasi refused to connect:

`X-Frame-Options: DENY` ubah menjadi `X-Frame-Options: SAMEORIGIN`


### Kalau anda menggunakan VPS Cloud Panel, settingan ini berada pada Vhost, lalu buka vhost editor, lalu tambahkan ini pada baris ke 64

`add_header Content-Security-Policy "frame-ancestors https://nama-domain.com";`

`add_header X-Frame-Options "";`

