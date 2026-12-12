# LAPORAN PRAKTIKUM BAB 2

## Konsep Container dan Instalasi Docker

**Nama**: Fitria Sari Ayuningtyas  
**NIM**: 3126640013  
**Kelas**: B D4 LJ Teknik Informatika  
**Mata Kuliah**: DevOps  
**Dosen Pengajar**: Dr. Ferry Astika Saputra, ST, M.Sc.  
**Tahun**: 2026

---

## 1. Tujuan Praktikum

Praktikum Bab 2 bertujuan untuk memahami konsep container dan arsitektur Docker, serta melakukan instalasi dan verifikasi Docker pada lingkungan praktikum. Praktikum juga mencakup penggunaan Docker CLI untuk menjalankan container, memeriksa image dan log, serta membangun image custom sederhana menggunakan Dockerfile.

Secara khusus, praktikum ini dilakukan untuk:

1. Memahami perbedaan virtual machine dan container.
2. Mengenali komponen utama Docker, seperti client, daemon, registry, image, container, network, dan volume.
3. Menjalankan container pertama menggunakan image `hello-world`.
4. Menjalankan dan menguji container Nginx serta Ubuntu.
5. Membuat image custom `pens-web:1.0` menggunakan Dockerfile.
6. Melakukan verifikasi terhadap container dan layanan yang dijalankan.

## 2. Dasar Teori Singkat

Containerization merupakan pendekatan untuk mengemas aplikasi beserta dependensi dan konfigurasi yang diperlukan agar aplikasi dapat dijalankan secara konsisten. Berbeda dengan virtual machine yang menjalankan guest operating system dan kernel sendiri, container berbagi kernel dengan sistem operasi host. Karena itu, container umumnya lebih ringan dan memiliki waktu startup lebih cepat, tetapi tingkat isolasinya tidak sama dengan virtual machine.

Docker merupakan platform yang digunakan untuk membangun, mengirimkan, dan menjalankan aplikasi dalam container. Docker menggunakan arsitektur client-server. Docker CLI bertindak sebagai client yang mengirimkan perintah kepada Docker daemon. Daemon bertugas mengelola image, container, network, dan volume.

Image merupakan template read-only untuk membuat container, sedangkan container adalah instance image yang sedang atau pernah dijalankan.

Image Docker tersusun atas beberapa layer. Setiap instruksi pada Dockerfile dapat menghasilkan layer yang digunakan kembali melalui mekanisme build cache. Ketika container dibuat, Docker menambahkan writable layer di atas image. Perubahan pada writable layer bersifat sementara dan tidak otomatis menjadi bagian dari image.

Dockerfile digunakan untuk mendefinisikan langkah-langkah pembuatan image secara deklaratif. Pada praktikum ini, image custom dibuat dengan menggunakan `nginx:1.26-alpine` sebagai base image dan menambahkan file `index.html` sebagai halaman web sederhana.

## 3. Alat dan Lingkungan

| Komponen | Keterangan |
|---|---|
| Sistem operasi | Ubuntu pada WSL 2 |
| Docker Engine | Digunakan untuk menjalankan dan mengelola container |
| Docker CLI | Digunakan untuk memberikan perintah kepada Docker daemon |
| Image Nginx | `nginx:1.26` |
| Image Ubuntu | `ubuntu:22.04` |
| Base image custom | `nginx:1.26-alpine` |
| Image custom | `pens-web:1.0` |
| Container Nginx | `web-public` |
| Container Ubuntu | `ubuntu-test` |
| Container custom web | `pens-app` |

## 4. Langkah Praktikum

### 4.1 Verifikasi Instalasi Docker

Tahap pertama dilakukan dengan memeriksa versi Docker untuk memastikan Docker CLI dan Docker Engine dapat digunakan.

Perintah yang digunakan:

```bash
docker version
docker info
```

Pemeriksaan `docker version` digunakan untuk melihat informasi versi client dan server Docker. Sementara itu, `docker info` digunakan untuk memperoleh informasi konfigurasi dan kondisi Docker Engine.

### 4.2 Menjalankan Container Hello World

Container pertama dijalankan menggunakan image `hello-world`. Perintah ini digunakan untuk memverifikasi bahwa Docker dapat mengambil image dari registry dan menjalankan container.

```bash
docker run hello-world
```

Apabila image belum tersedia secara lokal, Docker akan mengambil image tersebut dari Docker Hub. Setelah proses berhasil, Docker menampilkan pesan bahwa instalasi dan konfigurasi Docker dapat menjalankan container.

### 4.3 Menjalankan Container Nginx

Image Nginx diambil dari registry menggunakan perintah berikut:

```bash
docker pull nginx:1.26
```

Selanjutnya, container Nginx dijalankan dengan pemetaan port host `8080` ke port container `80`.

```bash
docker run -d --name web-public -p 8080:80 nginx:1.26
```

Status container diperiksa menggunakan:

```bash
docker ps
docker logs --tail 20 web-public
```

Pengujian akses layanan dilakukan melalui:

```bash
curl http://localhost:8080
```

Hasil pengujian menunjukkan bahwa layanan Nginx dapat diakses melalui port host yang telah dipublikasikan.

### 4.4 Menjalankan Container Ubuntu secara Interaktif

Container Ubuntu dijalankan dalam mode interaktif menggunakan perintah:

```bash
docker run -it --name ubuntu-test ubuntu:22.04 /bin/bash
```

Di dalam container, versi sistem operasi diperiksa menggunakan:

```bash
cat /etc/os-release
```

Setelah pemeriksaan selesai, sesi interaktif ditutup menggunakan:

```bash
exit
```

Pesan `Unable to find image 'ubuntu:22.04' locally` yang muncul ketika image belum tersedia secara lokal bukan merupakan kegagalan. Docker akan mencoba mengambil image dari registry sebelum menjalankan container.

### 4.5 Membuat Custom Image Menggunakan Dockerfile

Direktori kerja untuk aplikasi web custom dibuat terlebih dahulu. File `index.html` berisi halaman sederhana yang akan ditampilkan oleh Nginx.

```bash
mkdir -p ~/docker-lab/custom-web
cd ~/docker-lab/custom-web

cat > index.html << 'EOF'
<h1>Docker Lab PENS</h1>
<p>Container berhasil berjalan.</p>
EOF
```

Selanjutnya dibuat Dockerfile:

```dockerfile
FROM nginx:1.26-alpine
LABEL maintainer="admin@pens.ac.id"
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

Image custom dibangun dengan nama `pens-web:1.0`:

```bash
docker build -t pens-web:1.0 .
```

Setelah proses build berhasil, container custom dijalankan dengan pemetaan port host `9090` ke port container `80`.

```bash
docker run -d --name pens-app -p 9090:80 pens-web:1.0
```

Pengujian dilakukan menggunakan:

```bash
curl -v http://localhost:9090
```

Hasil pengujian menunjukkan halaman `Docker Lab PENS` dengan pesan `Container berhasil berjalan.` dan respons HTTP `200 OK`.

## 5. Hasil Pengujian

### 5.1 Hasil Verifikasi Docker dan Container

Berdasarkan praktikum yang dilakukan, Docker berhasil digunakan untuk menjalankan beberapa container. Container Nginx dapat berjalan dan diakses melalui `localhost:8080`. Container Ubuntu juga berhasil dijalankan secara interaktif dan menampilkan informasi sistem operasi Ubuntu 22.04.

| Pengujian | Hasil |
|---|---|
| Pemeriksaan versi Docker | Informasi versi Docker berhasil ditampilkan |
| Pemeriksaan informasi Docker | Informasi Docker Engine berhasil ditampilkan |
| Menjalankan `hello-world` | Container berhasil dijalankan |
| Menjalankan Nginx | Container Nginx berhasil berjalan |
| Akses `localhost:8080` | Nginx dapat diakses |
| Menjalankan Ubuntu 22.04 | Container berhasil dijalankan secara interaktif |
| Pemeriksaan `/etc/os-release` | Menampilkan Ubuntu 22.04.5 LTS |
| Build `pens-web:1.0` | Image custom berhasil dibangun |
| Menjalankan `pens-app` | Container custom web berhasil berjalan |
| Akses `localhost:9090` | Halaman custom berhasil ditampilkan dengan HTTP 200 OK |

### 5.2 Bukti Output Praktikum

Berikut merupakan bukti hasil pemeriksaan dan pengujian yang dilakukan selama praktikum. Seluruh screenshot disimpan pada direktori `assets` dalam repository GitHub.

**Gambar 1. Hasil Pemeriksaan Versi Docker**

![Hasil pemeriksaan versi Docker](assets/2%20-%20docker%20version.jpg)

Screenshot menunjukkan informasi versi Docker yang digunakan pada lingkungan praktikum.

**Gambar 2. Hasil Pemeriksaan Informasi Docker**

![Hasil pemeriksaan informasi Docker](assets/3%20-%20docker%20info.jpg)

Screenshot menunjukkan informasi konfigurasi Docker Engine.

**Gambar 3. Hasil Pemeriksaan Direktori Kerja**

![Hasil pwd](assets/hasil%20pwd.jpg)

Screenshot menunjukkan direktori kerja yang digunakan selama praktikum.

**Gambar 4. Menjalankan Container Hello World**

![Docker Hello World](assets/docker%20hello%20word%20.jpg)

Screenshot menunjukkan proses menjalankan container `hello-world` sebagai pengujian awal Docker.

**Gambar 5. Image Nginx Berhasil Di-pull**

![Image Nginx berhasil di-pull](assets/image%20Nginx%20berhasil%20di-pull.jpg)

Screenshot menunjukkan proses pengambilan image Nginx dari Docker Hub.

**Gambar 6. Container Nginx Berhasil Dijalankan**

![Container Nginx berhasil dijalankan](assets/container%20Nginx%20berhasil%20dijalankan.jpg)

Screenshot menunjukkan container Nginx berhasil dijalankan menggunakan Docker.

**Gambar 7. Verifikasi Container Menggunakan Docker PS**

![Docker PS](assets/docker%20ps%20.jpg)

Screenshot menunjukkan daftar container yang berjalan pada Docker.

**Gambar 8. Pengujian Akses Nginx melalui Localhost**

![Pengujian akses Nginx melalui localhost](assets/Pengujian%20akses%20Nginx%20melalui%20localhost.jpg)

Screenshot menunjukkan hasil pengujian akses layanan Nginx melalui `localhost:8080`.

**Gambar 9. Hasil Log Service**

![Log service berjalan](assets/log%20service%20berjalan.jpg)

Screenshot menunjukkan hasil pemeriksaan log service untuk mengetahui aktivitas container.

**Gambar 10. Menjalankan Container Ubuntu 22.04 secara Interaktif**

![Menjalankan container Ubuntu 22.04 secara interaktif](assets/Menjalankan%20container%20Ubuntu%2022.04%20secara%20interaktif.jpg)

Screenshot menunjukkan container Ubuntu dijalankan dalam mode interaktif.

**Gambar 11. Verifikasi Sistem Operasi Ubuntu di dalam Container**

![Verifikasi sistem operasi Ubuntu 22.04](assets/Verifikasi%20sistem%20operasi%20Ubuntu%2022.04%20di%20dalam%20container.jpg)

Screenshot menunjukkan informasi sistem operasi Ubuntu yang diperiksa dari dalam container.

**Gambar 12. Proses Build Custom Docker Image**

![Proses build custom Docker image pens-web](assets/Proses%20build%20custom%20Docker%20image%20pens-web.jpg)

Screenshot menunjukkan proses pembuatan image custom `pens-web:1.0` menggunakan Dockerfile.

**Gambar 13. Menjalankan Container Custom Web**

![Menjalankan container custom web pens-app](assets/Menjalankan%20container%20custom%20web%20pens-app.jpg)

Screenshot menunjukkan container `pens-app` berhasil dijalankan.

**Gambar 14. Verifikasi Container Custom Web Menggunakan Docker PS**

![Verifikasi container custom web menggunakan docker ps](assets/Verifikasi%20container%20custom%20web%20menggunakan%20docker%20ps.jpg)

Screenshot menunjukkan status container custom web setelah dijalankan.

**Gambar 15. Pengujian Custom Web melalui Localhost**

![Pengujian custom web melalui localhost](assets/Pengujian%20custom%20web%20melalui%20.jpg)

Screenshot menunjukkan halaman web custom yang dapat diakses melalui `localhost:9090`.

## 6. Troubleshooting dan Analisis Hasil

Selama praktikum terdapat pesan `Unable to find image 'ubuntu:22.04' locally` ketika menjalankan container Ubuntu. Pesan tersebut tidak menunjukkan kegagalan, tetapi menandakan bahwa image `ubuntu:22.04` belum tersedia secara lokal. Docker kemudian secara otomatis mengambil image dari Docker Hub dan melanjutkan proses pembuatan container.

Diagnosis dilakukan dengan memperhatikan output proses pull image dan perubahan prompt menjadi `root@...:/#`, yang menunjukkan bahwa container berhasil dijalankan secara interaktif. Verifikasi lebih lanjut dilakukan menggunakan perintah `cat /etc/os-release` dan diperoleh informasi Ubuntu 22.04.5 LTS.

Selain itu, validasi service dilakukan menggunakan `docker ps`, `docker logs`, dan `curl`. Pemeriksaan tersebut menunjukkan bahwa container Nginx berada dalam status berjalan, log tidak menunjukkan kesalahan startup, dan request HTTP mendapatkan respons `200 OK`. Pemeriksaan `docker network ls` juga menunjukkan adanya network default Docker seperti `bridge`, `host`, dan `none`.

## 7. Analisis Keamanan dan Operasional

Penggunaan container mempermudah proses menjalankan aplikasi karena lingkungan aplikasi dapat dikemas dalam sebuah image yang konsisten. Namun, terdapat beberapa risiko keamanan dan operasional yang perlu diperhatikan.

Image yang digunakan sebaiknya berasal dari sumber yang terpercaya karena image dapat menjadi bagian dari rantai pasok perangkat lunak. Penggunaan tag `latest` kurang baik untuk deployment yang membutuhkan hasil reproducible karena versi image dapat berubah. Penggunaan versi image yang spesifik membantu menjaga konsistensi dan memudahkan penelusuran perubahan.

Publikasi port juga perlu diperhatikan. Port yang tidak diperlukan sebaiknya tidak dibuka ke host atau jaringan eksternal. Selain itu, akses terhadap Docker daemon harus dibatasi karena pengguna yang memiliki akses ke Docker dapat memperoleh hak istimewa yang sangat tinggi pada sistem host.

Dari sisi operasional, container perlu diperiksa melalui status, log, dan hasil pengujian akses layanan. Data yang harus bertahan setelah container dihapus sebaiknya disimpan menggunakan mekanisme penyimpanan persisten, bukan hanya mengandalkan writable layer container.

## 8. Rekomendasi Production-like Environment

Jika konfigurasi praktikum diterapkan pada lingkungan production-like, beberapa rekomendasi yang dapat dilakukan adalah:

1. Menggunakan image dari sumber terpercaya dengan versi yang spesifik dan melakukan vulnerability scanning sebelum image digunakan.
2. Membatasi port yang dipublikasikan sesuai kebutuhan aplikasi.
3. Membatasi akses ke Docker daemon dan tidak memberikan hak akses Docker kepada pengguna yang tidak membutuhkannya.
4. Menjalankan aplikasi menggunakan user non-root apabila memungkinkan.
5. Mengelola konfigurasi Docker secara konsisten agar lingkungan pengembangan dan deployment memiliki konfigurasi yang sama.
6. Memantau container menggunakan mekanisme monitoring dan logging.
7. Menggunakan volume untuk data yang harus persisten serta menyiapkan mekanisme backup dan pengujian restore.

## 9. Evaluasi dan Latihan Mandiri

### 9.1 Mengapa penggunaan tag `latest` tidak dianjurkan untuk deployment yang harus reproducible?

Tag `latest` dapat menunjuk ke versi image yang berbeda ketika image diperbarui. Hal ini dapat menyebabkan hasil deployment berubah meskipun konfigurasi yang digunakan sama. Penggunaan versi tertentu membuat deployment lebih konsisten dan mudah ditelusuri.

### 9.2 Jelaskan peran containerd dan runc dalam arsitektur Docker.

`containerd` berperan sebagai container runtime tingkat tinggi yang menangani lifecycle container, image, dan pengelolaan container. `runc` merupakan runtime tingkat rendah yang menjalankan container berdasarkan standar OCI dan berinteraksi dengan fitur isolasi Linux.

### 9.3 Apa konsekuensi keamanan dari memasukkan user ke group docker?

User yang memiliki akses ke Docker daemon dapat melakukan operasi dengan hak istimewa yang tinggi terhadap sistem host. Oleh karena itu, akses ke Docker perlu diberikan hanya kepada user yang memang membutuhkannya.

### 9.4 Bandingkan layer image `nginx:1.26-alpine` dan image custom yang dibuat.

Image `nginx:1.26-alpine` menjadi base image yang digunakan dalam Dockerfile. Image custom `pens-web:1.0` menggunakan base tersebut kemudian menambahkan layer untuk file `index.html` dan konfigurasi yang didefinisikan dalam Dockerfile. Dengan konsep layer, bagian yang sama dari base image dapat digunakan kembali.

### 9.5 Kapan sebaiknya memilih VM daripada container?

VM lebih sesuai ketika diperlukan isolasi sistem operasi yang lebih lengkap, kernel yang berbeda, atau kebutuhan lingkungan yang tidak cocok dijalankan dalam container. Container lebih sesuai untuk aplikasi yang membutuhkan deployment cepat dan lingkungan yang ringan.

## 10. Kesimpulan

Berdasarkan praktikum yang telah dilakukan, Docker berhasil digunakan untuk menjalankan beberapa container, mulai dari container `hello-world`, Nginx, hingga container Ubuntu. Pengujian Nginx menunjukkan bahwa container dapat berjalan dan diakses melalui port host. Selain itu, custom image `pens-web:1.0` berhasil dibuat menggunakan Dockerfile dan dapat menjalankan halaman web sederhana.

Praktikum ini menunjukkan bahwa container dapat digunakan untuk menyediakan lingkungan aplikasi yang lebih ringan dan konsisten. Namun, penerapan container pada lingkungan production-like tetap perlu memperhatikan keamanan image, pengelolaan akses, publikasi port, versioning image, monitoring, dan pengelolaan data.

## 11. Referensi

1. Ferry Astika Saputra. *Bab 2 – Konsep Container dan Instalasi Docker*. Materi praktikum DevOps PENS, 2026.
2. Ferry Astika Saputra. *Laporan Workshop DevOps Bab 2 – Konsep Container dan Instalasi Docker*. Laporan praktikum, 2026.
3. Docker Documentation. *Docker Engine, Containers, Images, Networking, and Storage*. https://docs.docker.com/
4. Open Container Initiative. *Open Container Initiative Specifications*. https://opencontainers.org/
5. Linux Kernel Documentation. *Namespaces* dan *Control Group v2*. https://docs.kernel.org/
