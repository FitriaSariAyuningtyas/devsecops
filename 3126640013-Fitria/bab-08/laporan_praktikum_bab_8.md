# BAB 8 — DOCKER SECURITY: HARDENING, SECRETS, TRIVY, DAN PRIVATE REGISTRY

**Disusun untuk Memenuhi Tugas Praktikum Mata Kuliah DevOps**

- **Nama:** Fitria Sari Ayuningtyas
- **NIM:** 3126640013
- **Kelas:** STr LJ Teknik Informatika B
- **Judul Praktikum:** Docker Security: Hardening, Secrets, Trivy, dan Private Registry

## 1. Tujuan Praktikum

Praktikum Bab 8 bertujuan memahami penerapan keamanan pada lingkungan Docker melalui pendekatan *defense in depth*. Praktikum ini mencakup penerapan container hardening, pengelolaan secret, penggunaan TLS dan autentikasi pada private registry, serta pemindaian keamanan image menggunakan Trivy.

Praktikum ini juga bertujuan menerapkan prinsip *least privilege* dengan menjalankan container menggunakan user non-root, membatasi Linux capabilities, menerapkan filesystem read-only, mengaktifkan `no-new-privileges` dan seccomp, serta membatasi penggunaan resource container.

Selain itu, praktikum bertujuan melatih proses validasi konfigurasi, pengujian negatif (*negative testing*), pemeriksaan agar secret tidak tertanam pada image, distribusi image melalui private registry, serta verifikasi keamanan berdasarkan hasil pengujian.

## 2. Dasar Teori Singkat

Docker merupakan platform yang digunakan untuk menjalankan aplikasi di dalam container. Container membantu aplikasi berjalan dengan lingkungan yang lebih terpisah, tetapi tetap memiliki risiko keamanan karena container berbagi kernel dengan sistem operasi host. Oleh karena itu, konfigurasi Docker perlu diperhatikan agar tidak memberikan hak akses yang berlebihan.

### 2.1 Docker Security

Docker Security merupakan penerapan langkah-langkah keamanan untuk melindungi image, container, registry, dan host. Keamanan Docker tidak cukup hanya dengan membuat image yang aman, tetapi juga perlu memperhatikan konfigurasi ketika container dijalankan.

Salah satu prinsip yang digunakan adalah *defense in depth*, yaitu menerapkan beberapa lapisan keamanan agar ketika satu lapisan memiliki kelemahan, masih terdapat lapisan lain yang dapat membantu mengurangi risiko.

### 2.2 Container Hardening

Container hardening adalah proses mengatur container agar berjalan dengan hak akses dan sumber daya yang sesuai kebutuhan aplikasi. Beberapa pengaturan yang dapat diterapkan antara lain:

- **Non-root user:** Menjalankan aplikasi menggunakan user biasa, bukan root, untuk mengurangi dampak jika aplikasi berhasil dieksploitasi.
- **Read-only filesystem:** Membuat filesystem container hanya dapat dibaca sehingga perubahan yang tidak diperlukan dapat dibatasi.
- **Drop capabilities:** Menghapus kemampuan Linux yang tidak dibutuhkan oleh aplikasi.
- **No-new-privileges:** Mencegah proses memperoleh hak akses tambahan selama container berjalan.
- **Seccomp:** Membatasi system call yang dapat digunakan oleh proses di dalam container.
- **Resource limits:** Membatasi penggunaan CPU, memori, dan jumlah proses agar container tidak menggunakan sumber daya secara berlebihan.

### 2.3 Docker Secrets

Secret merupakan informasi penting seperti password, token, dan private key yang harus dijaga agar tidak diketahui oleh pihak lain. Informasi tersebut sebaiknya tidak ditulis langsung di Dockerfile, dimasukkan ke dalam image, atau disimpan di repository.

Pada praktikum ini, Docker Compose Secrets digunakan untuk menyediakan secret dalam bentuk file yang dapat diakses oleh aplikasi ketika container berjalan. Cara ini membantu memisahkan informasi rahasia dari konfigurasi aplikasi.

### 2.4 TLS dan Private Registry

Private registry merupakan tempat penyimpanan image Docker yang digunakan secara internal. Registry memungkinkan pengguna melakukan proses *push* untuk mengirim image dan *pull* untuk mengambil image.

Untuk melindungi komunikasi dengan registry, dapat digunakan TLS (*Transport Layer Security*). TLS membantu mengenkripsi komunikasi dan memverifikasi identitas server menggunakan sertifikat. Selain itu, autentikasi diperlukan agar hanya pengguna yang memiliki kredensial yang dapat mengakses registry.

### 2.5 Trivy

Trivy merupakan alat yang digunakan untuk memeriksa keamanan image container. Trivy dapat membantu menemukan kerentanan pada paket sistem operasi, dependency aplikasi, secret, dan konfigurasi tertentu.

Hasil pemindaian dapat digunakan untuk mengetahui masalah keamanan yang perlu diperbaiki. Pada praktikum ini, Trivy juga digunakan untuk menjalankan security gate agar image dapat dinyatakan lolos berdasarkan aturan pemeriksaan yang telah ditentukan.

### 2.6 Pengujian Keamanan

Pengujian keamanan dilakukan untuk memastikan bahwa konfigurasi yang diterapkan benar-benar berjalan sesuai tujuan. Pengujian tidak hanya dilakukan pada kondisi normal, tetapi juga pada kondisi yang seharusnya ditolak (*negative testing*).

Contohnya adalah memeriksa apakah registry menolak akses tanpa autentikasi, apakah sertifikat yang tidak dipercaya ditolak, dan apakah secret tidak ditemukan pada Docker image history maupun filesystem image.

## 3. Alat dan Lingkungan Praktikum

Praktikum Bab 8 dilakukan menggunakan lingkungan WSL Ubuntu dengan Docker sebagai platform untuk membangun, menjalankan, dan menguji keamanan container.

### 3.1 Perangkat Keras

- Laptop atau komputer.
- Memori RAM yang mencukupi untuk menjalankan Docker dan container.
- Ruang penyimpanan untuk image, container, dan file hasil praktikum.

### 3.2 Perangkat Lunak

Perangkat lunak yang digunakan dalam praktikum ini meliputi:

| No. | Perangkat Lunak | Kegunaan |
|---|---|---|
| 1. | WSL Ubuntu | Lingkungan Linux untuk menjalankan praktikum. |
| 2. | Docker Engine | Membangun dan menjalankan container. |
| 3. | Docker Compose | Mengatur beberapa service dalam satu konfigurasi. |
| 4. | OpenSSL | Membuat sertifikat TLS untuk private registry. |
| 5. | Trivy | Memeriksa kerentanan dan keamanan image. |
| 6. | Python | Mendukung aplikasi berbasis Flask. |
| 7. | Private Registry | Menyimpan dan mendistribusikan image Docker secara internal. |

### 3.3 Versi Perangkat Lunak

Berdasarkan hasil pemeriksaan lingkungan praktikum, versi perangkat lunak yang digunakan adalah:

| No. | Perangkat Lunak | Versi |
|---|---|---|
| 1. | Docker Engine | 29.7.2 |
| 2. | Docker Compose | 5.5.0 |
| 3. | OpenSSL | 3.5.5 |
| 4. | Python | 3.14.4 |

### 3.4 Direktori Praktikum

Seluruh kegiatan praktikum dilakukan pada direktori berikut:

`~/docker-lab/bab-8`

Direktori tersebut digunakan untuk menyimpan file konfigurasi Docker, source code aplikasi, secret, sertifikat TLS, script pengujian, serta laporan hasil pemindaian keamanan.

## 4. Langkah Praktikum

### 4.1 Persiapan Direktori Praktikum (Langkah A)

Langkah pertama adalah menyiapkan direktori khusus untuk menyimpan seluruh kebutuhan praktikum Bab 8. Praktikum dilakukan pada lingkungan WSL Ubuntu dengan lokasi `~/docker-lab/bab-8`.

Direktori yang dibuat meliputi `app`, `secrets`, `registry`, `scripts`, dan `reports`. Direktori `secrets/` dan `registry/` beserta subdirektorinya diberikan permission `700` untuk membatasi akses hanya kepada pemilik direktori.

![Struktur direktori praktikum](assets/bab8-02-directory-structure.png)

**Gambar 4.1.** Struktur direktori praktikum Bab 8 dan permission direktori.

### 4.2 Menulis 12 Berkas Praktikum (Langkah S)

Setelah direktori disiapkan, langkah berikutnya adalah menulis 12 berkas sesuai Kotak Script pada cheatsheet Bab 8. Berkas tersebut dikelompokkan menjadi empat bagian, yaitu konfigurasi, aplikasi, runtime, dan otomasi.

Bagian konfigurasi terdiri dari `.env.example`, `.gitignore`, dan `.dockerignore`. Bagian aplikasi terdiri dari `requirements.txt`, `app.py`, dan `Dockerfile` yang menggunakan multi-stage build serta user non-root dengan UID 10001. Bagian runtime terdiri dari contoh secret dan `compose.yaml` yang memuat konfigurasi hardening container. Sementara itu, bagian otomasi terdiri dari empat script untuk membuat aset registry, melakukan pemindaian image, push image, dan verifikasi hardening.

File .env dibuat dengan menyalin konfigurasi dari .env.example. File tersebut digunakan untuk menyimpan konfigurasi lokal. Aturan pengecualian file .env telah dicantumkan dalam .gitignore agar tidak dimasukkan ke repository Git.

![Daftar berkas praktikum](assets/bab8-03-file-structure.png)

**Gambar 4.2.** Daftar berkas konfigurasi, aplikasi, runtime, dan otomasi praktikum Bab 8.

### 4.3 Memberikan Izin Eksekusi dan Validasi Statis (Langkah B)

Sebelum menjalankan container, dilakukan pemberian izin eksekusi pada seluruh script shell dan pemeriksaan sintaks terhadap berkas yang telah dibuat. Pemeriksaan dilakukan menggunakan `bash -n` untuk script shell, `py_compile` untuk aplikasi Python, serta `docker compose config --quiet` untuk memvalidasi konfigurasi Docker Compose.

Tahap ini bertujuan untuk memastikan tidak terdapat kesalahan sintaks pada script, aplikasi, maupun konfigurasi sebelum praktikum dilanjutkan.

![Hasil validasi statis](assets/bab8-03-static-validation.png)

**Gambar 4.3.** Hasil validasi sintaks script shell, aplikasi Python, dan konfigurasi Docker Compose.

### 4.4 Membuat Secret, Sertifikat TLS, dan Akun Registry (Langkah C)

Pada tahap ini dibuat secret aplikasi menggunakan OpenSSL, sertifikat TLS untuk private registry, serta file autentikasi registry menggunakan metode bcrypt. Secret aplikasi disimpan dalam bentuk file dan nantinya dipasang ke container melalui mekanisme Docker Compose secrets.

Direktori penyimpanan aset rahasia diberikan permission `700`, sedangkan file secret dan aset registry diberikan permission sesuai kebutuhan agar dapat dibaca oleh proses container yang berjalan tanpa hak akses root.

![Secret dan aset registry](assets/bab8-04-secret-registry-assets.png)

**Gambar 4.4.** Pembuatan secret aplikasi dan aset autentikasi private registry.

![Sertifikat TLS](assets/bab8-05-tls-certificate.png)

**Gambar 4.5.** Pemeriksaan masa berlaku dan Subject Alternative Name pada sertifikat TLS registry.

### 4.5 Memeriksa Konfigurasi TLS Docker Engine (Langkah D)

Selanjutnya dilakukan pemeriksaan konfigurasi Docker Engine menggunakan perintah `docker info` untuk mengetahui daftar alamat registry yang diperlakukan sebagai insecure registry.

Hasil pemeriksaan menunjukkan bahwa alamat loopback `127.0.0.0/8` termasuk dalam daftar tersebut. Oleh karena itu, keberhasilan proses push image ke registry lokal `localhost:5000` tidak dapat dijadikan bukti bahwa Docker Engine telah melakukan validasi sertifikat TLS.

Pengujian validasi sertifikat TLS dilakukan secara terpisah menggunakan `curl` dengan dan tanpa sertifikat CA pada tahap pengujian hardening. Hasil pemeriksaan konfigurasi Docker Engine ini digunakan sebagai bahan analisis dalam laporan.

![Pemeriksaan konfigurasi TLS Docker Engine](assets/bab8-05-tls-engine.png)

**Gambar 4.6.** Hasil pemeriksaan konfigurasi insecure registry pada Docker Engine.

### 4.6 Build Image dan Menjalankan Runtime (Langkah E)

Pada tahap ini dilakukan proses build image aplikasi dengan nama `pens-web:1.0` menggunakan Dockerfile multi-stage. Setelah proses build selesai, aplikasi dan private registry dijalankan menggunakan Docker Compose.

Konfigurasi runtime menerapkan beberapa kontrol keamanan, seperti penggunaan user non-root, read-only filesystem, penghapusan seluruh Linux capabilities, `no-new-privileges`, serta pembatasan penggunaan CPU, memori, dan jumlah proses.

![Proses build image](assets/bab8-06-container-build.png)

**Gambar 4.7.** Proses build image aplikasi `pens-web:1.0`.

Selanjutnya dilakukan pemeriksaan health aplikasi untuk memastikan aplikasi dapat berjalan dan membaca secret yang dipasang melalui Docker Compose.

![Health aplikasi](assets/bab8-07-application-health.png)

**Gambar 4.8.** Hasil pemeriksaan health aplikasi dan ketersediaan secret.

Status container juga diperiksa menggunakan Docker Compose untuk memastikan service aplikasi dan registry berjalan sesuai konfigurasi.

![Status container](assets/bab8-07-container-status.png.png)

**Gambar 4.9.** Status container aplikasi dan private registry.

### 4.7 Pengujian Hardening Container (Langkah F)

Pengujian hardening dilakukan menggunakan script `verify-hardening.sh`. Pengujian ini bertujuan untuk memastikan bahwa kontrol keamanan yang diterapkan pada container benar-benar berjalan.

Pemeriksaan meliputi penggunaan UID non-root, read-only filesystem, tmpfs, penghapusan Linux capabilities, `no-new-privileges`, seccomp, akses terhadap secret, ketiadaan Docker socket, serta pembatasan resource container.

Selain itu, dilakukan pengujian negatif terhadap registry untuk memastikan akses tanpa autentikasi ditolak dan koneksi tanpa sertifikat CA yang dipercaya tidak berhasil memvalidasi sertifikat TLS.

![Hasil pengujian hardening](assets/bab8-08-hardening-verification.png)

**Gambar 4.10.** Hasil pengujian dan verifikasi konfigurasi hardening container.

### 4.8 Pemindaian Image dan Security Gate Menggunakan Trivy (Langkah G)

Image `pens-web:1.0` selanjutnya dipindai menggunakan Trivy untuk memeriksa kerentanan, konfigurasi, dan secret pada image maupun source aplikasi. Proses pemindaian juga menghasilkan laporan dalam format JSON serta Software Bill of Materials (SBOM) dengan format CycloneDX.

Security gate digunakan untuk menentukan apakah image dapat melanjutkan proses distribusi ke private registry. Berdasarkan hasil pengujian, security gate menghasilkan status `PASS`.

Versi Trivy yang digunakan adalah 0.74.0. Pemeriksaan checksum juga dilakukan menggunakan `sha256sum --check` untuk memastikan tujuh file laporan yang tercantum dalam `SHA256SUMS` sesuai dengan checksum yang telah dibuat.

![Hasil pemindaian Trivy](assets/bab8-11-trivy-security-gate.png)

**Gambar 4.11.** Hasil pemindaian Trivy, status security gate, dan verifikasi checksum.

### 4.9 Menguji Private Registry dan Distribusi Image (Langkah H)

Setelah security gate menghasilkan status `PASS`, image aplikasi dikirim ke private registry melalui proses push. Sebelum melakukan distribusi, script `push-registry.sh` memeriksa kesesuaian identitas image dengan image yang sebelumnya telah dipindai.

Selanjutnya dilakukan proses pull untuk memastikan image dapat diambil kembali dari registry. Pemeriksaan juga dilakukan terhadap katalog repository, tag, dan digest untuk memastikan identitas image hasil distribusi tetap sesuai dengan image yang telah dipindai.

Hasil pemeriksaan menunjukkan bahwa registry berhasil menyimpan image `pens-web:1.0`, proses pull berhasil dilakukan, serta digest image sesuai dengan identitas image yang telah dipindai.

![Verifikasi private registry](assets/bab8-12-private-registry.png)

**Gambar 4.12.** Hasil verifikasi katalog, tag, dan digest image pada private registry.

### 4.10 Memastikan Secret Tidak Tertanam pada Image (Langkah I)

Tahap berikutnya adalah memeriksa apakah nilai secret aktif tertanam pada Docker image. Pemeriksaan dilakukan terhadap Docker image history dan filesystem image pada direktori yang ditentukan dalam script pengujian.

Nilai secret dikirim melalui standard input (stdin) agar tidak ditampilkan secara langsung pada argumen perintah. Container pengujian juga dijalankan tanpa akses jaringan. Hasil pemeriksaan menunjukkan bahwa kedua pengujian menghasilkan status `PASS`.

![Pemeriksaan secret pada image](assets/bab8-09-secret-image-verification.png)

**Gambar 4.13.** Hasil pemeriksaan nilai secret pada Docker image history dan filesystem image.

### 4.11 Cleanup Lingkungan Praktikum (Langkah J)

Tahap terakhir adalah melakukan cleanup terhadap lingkungan praktikum menggunakan perintah `docker compose --profile tools down --remove-orphans`. Perintah tersebut digunakan untuk menghentikan dan menghapus container serta network yang dibuat melalui Docker Compose.

Setelah proses cleanup selesai, dilakukan pemeriksaan menggunakan `docker compose ps -a` untuk memastikan tidak terdapat container yang masih berjalan atau tersisa pada project Compose tersebut.

Volume registry dan cache Trivy tetap dipertahankan karena proses cleanup tidak menggunakan opsi `--volumes`.

![Cleanup lingkungan praktikum](assets/bab8-10-cleanup.png)

**Gambar 4.14.** Hasil cleanup container dan network praktikum Bab 8.

## 5. Hasil Pengujian

### 5.1 Hasil Pemeriksaan Container

Setelah proses build dan menjalankan layanan menggunakan Docker Compose, dilakukan pemeriksaan terhadap container untuk memastikan aplikasi dan private registry dapat berjalan sesuai konfigurasi.

Hasil pemeriksaan menunjukkan bahwa:

1. Image aplikasi berhasil dibangun dengan nama `pens-web:1.0`.
2. Container aplikasi berhasil dijalankan dan dapat diakses melalui alamat `127.0.0.1:8088`.
3. Aplikasi berjalan menggunakan UID dan GID `10001`, sehingga proses aplikasi tidak dijalankan sebagai pengguna root.
4. Endpoint health aplikasi berhasil memberikan respons yang menunjukkan bahwa aplikasi berjalan dengan baik.
5. Secret berhasil dibaca oleh aplikasi, ditunjukkan dengan nilai `secret_ready: true`.
6. Layanan aplikasi dan private registry berhasil dijalankan menggunakan Docker Compose.

Berdasarkan hasil tersebut, proses build dan pemeriksaan awal container berhasil dilakukan. Konfigurasi aplikasi juga telah menerapkan penggunaan non-root user serta mekanisme pembacaan Docker Secret.

### 5.2 Hasil Pengujian Hardening

Pengujian hardening dilakukan menggunakan script `verify-hardening.sh` untuk memastikan konfigurasi keamanan pada container telah diterapkan dengan benar.

Hasil pengujian menunjukkan bahwa seluruh 13 pemeriksaan berhasil (`PASS`), dengan rincian sebagai berikut:

| No. | Aspek Pengujian | Hasil |
|---|---|---|
| 1 | Container berjalan menggunakan UID 10001 (non-root) | PASS |
| 2 | Root filesystem menggunakan mode read-only | PASS |
| 3 | Direktori `/tmp` tetap dapat digunakan melalui tmpfs | PASS |
| 4 | Seluruh Linux capabilities dihilangkan | PASS |
| 5 | NoNewPrivs aktif | PASS |
| 6 | Seccomp filter aktif | PASS |
| 7 | Secret dapat dibaca oleh UID aplikasi | PASS |
| 8 | Secret tidak diekspos melalui environment variable `APP_SECRET` | PASS |
| 9 | Docker socket tidak tersedia di dalam container | PASS |
| 10 | Batas penggunaan memori dan swap diterapkan | PASS |
| 11 | Batas penggunaan CPU dan jumlah proses (PID) diterapkan | PASS |
| 12 | Health endpoint aplikasi memberikan respons berhasil | PASS |
| 13 | Registry menolak akses anonim dan sertifikat ditolak oleh klien tanpa CA laboratorium | PASS |

Berdasarkan hasil tersebut, seluruh pemeriksaan hardening berhasil dilewati. Hal ini menunjukkan bahwa konfigurasi keamanan container telah diterapkan sesuai skenario praktikum, termasuk pembatasan hak akses, pembatasan sumber daya, penggunaan filesystem read-only, serta pengamanan akses private registry.

### 5.3 Hasil Pemindaian Trivy dan Security Gate

Pemindaian keamanan image aplikasi dilakukan menggunakan Trivy versi `0.74.0`. Proses ini bertujuan untuk memeriksa potensi kerentanan dan memastikan image telah melewati pemeriksaan keamanan (*security gate*).

Hasil pengujian menunjukkan bahwa:

1. Trivy berhasil melakukan pemindaian terhadap image `pens-web:1.0`.
2. Security gate memberikan hasil `PASS`, sehingga image berhasil melewati pemeriksaan keamanan sesuai aturan yang diterapkan pada praktikum.
3. Hasil pemindaian disimpan dalam direktori `reports`, termasuk laporan dalam format JSON dan Software Bill of Materials (SBOM) dalam format CycloneDX.
4. File checksum `SHA256SUMS` berhasil diverifikasi. Seluruh tujuh file laporan menunjukkan status `OK`.

Dengan demikian, proses pemindaian menggunakan Trivy dan verifikasi integritas file laporan berhasil dilakukan. Hasil ini menunjukkan bahwa image telah melewati security gate berdasarkan kebijakan pengujian yang digunakan dalam praktikum.

### 5.4 Hasil Pengujian Private Registry

Pengujian private registry dilakukan untuk memastikan image aplikasi dapat dikirim (*push*) dan diunduh kembali (*pull*) melalui registry lokal dengan mekanisme autentikasi dan TLS.

Hasil pengujian menunjukkan bahwa:

1. Proses autentikasi ke private registry berhasil dilakukan, ditandai dengan pesan `Login Succeeded`.
2. Image `pens-web:1.0` berhasil dikirim ke registry lokal menggunakan proses *push*.
3. Image berhasil diunduh kembali melalui proses *pull*.
4. Registry berhasil menampilkan repository `pens-web` beserta tag `1.0`.
5. Digest image hasil proses *push* dan *pull* berhasil diverifikasi.

Digest image yang diperoleh adalah:

```text
sha256:ffc14949cf3f92ee498035c3182f9a7f192f4cc750dea2f1da666b44eecb60f3
```

Hasil pengujian menunjukkan bahwa proses autentikasi, pengiriman, pengunduhan, serta verifikasi identitas image pada private registry berhasil dilakukan. Dengan demikian, private registry dapat digunakan untuk menyimpan dan mendistribusikan image aplikasi sesuai skenario praktikum.

### 5.5 Hasil Verifikasi Secret

Verifikasi secret dilakukan untuk memastikan bahwa informasi rahasia yang digunakan aplikasi tidak tersimpan secara langsung di dalam Docker image.

Pengujian dilakukan melalui dua pemeriksaan, yaitu memeriksa Docker image history dan memeriksa beberapa direktori di dalam filesystem container.

Hasil pengujian menunjukkan bahwa:

1. Pemeriksaan Docker image history berhasil dan tidak menemukan secret yang tertanam dalam riwayat image.
2. Pemeriksaan filesystem pada direktori `/app`, `/opt`, `/etc`, dan `/usr/local` berhasil dan tidak menemukan secret pada lokasi yang diperiksa.
3. Kedua pemeriksaan memberikan hasil `PASS`.

Berdasarkan hasil tersebut, secret tidak ditemukan pada Docker image history maupun direktori filesystem yang diperiksa. Hal ini menunjukkan bahwa mekanisme penyimpanan secret telah diterapkan sesuai skenario pengujian praktikum.

### 5.6 Hasil Cleanup

Tahap cleanup dilakukan untuk menghentikan dan menghapus container serta network yang dibuat selama praktikum menggunakan perintah Docker Compose.

Perintah yang digunakan adalah:

```bash
docker compose --profile tools down --remove-orphans
docker compose ps -a
```

Hasil pengujian menunjukkan bahwa:

1. Perintah cleanup berhasil dijalankan tanpa menampilkan kesalahan.
2. Seluruh container pada project praktikum berhasil dihentikan dan dihapus.
3. Pemeriksaan menggunakan `docker compose ps -a` menunjukkan tidak ada container yang masih berjalan maupun tersisa pada project tersebut.
4. Volume dan cache tetap dipertahankan karena proses cleanup tidak menggunakan opsi `--volumes`.

Dengan demikian, tahap cleanup berhasil dilakukan. Lingkungan praktikum telah dibersihkan dari container dan network project, sedangkan volume dan cache tetap dipertahankan.

## 6. Threat Statement

Pada praktikum Bab 8, terdapat beberapa potensi ancaman keamanan yang dapat memengaruhi aplikasi, container, secret, dan private registry. Ancaman tersebut antara lain:

1. **Penyalahgunaan hak akses container**  
   Container yang berjalan menggunakan hak akses root atau memiliki Linux capabilities berlebihan berpotensi disalahgunakan apabila aplikasi mengalami kompromi.

2. **Perubahan filesystem container**  
   Filesystem yang dapat ditulis secara bebas berpotensi dimanfaatkan penyerang untuk mengubah file aplikasi atau menanamkan file berbahaya.

3. **Kebocoran informasi rahasia (secret)**  
   Secret yang disimpan langsung dalam Docker image, Dockerfile, atau environment variable berisiko diketahui oleh pihak yang tidak berwenang.

4. **Akses tidak sah ke private registry**  
   Private registry yang tidak menerapkan autentikasi dan perlindungan komunikasi dapat memungkinkan pihak lain mengakses atau mengambil image aplikasi.

5. **Penggunaan image yang memiliki kerentanan**  
   Image yang tidak diperiksa dapat mengandung komponen dengan kerentanan keamanan yang berpotensi dimanfaatkan oleh penyerang.

6. **Penyalahgunaan sumber daya container**  
   Container tanpa pembatasan CPU, memori, dan jumlah proses berpotensi menggunakan sumber daya host secara berlebihan.

Berdasarkan ancaman tersebut, praktikum menerapkan beberapa mekanisme pengamanan, seperti penggunaan non-root user, read-only root filesystem, Docker Secret, pembatasan sumber daya, autentikasi private registry, TLS, dan pemindaian image menggunakan Trivy.

## 7. Analisis

Berdasarkan seluruh tahapan praktikum, penerapan keamanan pada container berhasil dilakukan melalui beberapa mekanisme hardening dan pengujian.

Penggunaan UID 10001 menunjukkan bahwa aplikasi tidak dijalankan sebagai pengguna root. Selain itu, penerapan read-only root filesystem, penghapusan Linux capabilities, NoNewPrivs, dan seccomp filter membantu membatasi hak akses serta aktivitas yang dapat dilakukan oleh container.

Penggunaan Docker Secret juga membantu memisahkan informasi rahasia dari konfigurasi environment variable aplikasi. Hasil pemeriksaan Docker image history dan beberapa direktori filesystem tidak menemukan secret pada lokasi yang diuji.

Pada sisi private registry, penerapan autentikasi dan TLS membantu membatasi akses serta melindungi komunikasi dengan registry. Pengujian menunjukkan bahwa akses anonim ditolak dengan HTTP 401 dan klien tanpa CA laboratorium tidak dapat memvalidasi sertifikat registry.

Pemindaian menggunakan Trivy menghasilkan status security gate `PASS`. Selain itu, verifikasi checksum menunjukkan bahwa seluruh tujuh file laporan memiliki integritas yang sesuai dengan checksum yang dihasilkan.

Meskipun demikian, masih terdapat hal yang perlu diperhatikan. Pada proses autentikasi Docker, muncul peringatan bahwa kredensial disimpan tanpa enkripsi pada file `/home/asus/.docker/config.json`. Kondisi ini menjadi risiko apabila file tersebut dapat diakses oleh pihak yang tidak berwenang. Pada lingkungan produksi, penyimpanan kredensial sebaiknya menggunakan credential helper atau mekanisme pengelolaan secret yang lebih aman.

Dengan demikian, penerapan hardening berhasil mengurangi beberapa risiko keamanan pada container. Namun, konfigurasi keamanan tetap perlu dievaluasi dan disesuaikan dengan kebutuhan lingkungan penerapan sebenarnya.

## 8. Evaluasi dan Latihan Mandiri

### 1. Mengapa root di container tetap berbahaya meskipun bukan selalu root host?

Pengguna root di dalam container tetap berbahaya karena memiliki hak akses administratif di lingkungan container. Meskipun mekanisme isolasi Docker membatasi akses terhadap host, kerentanan kernel, konfigurasi container yang tidak tepat, atau pemberian hak akses berlebihan dapat membuka peluang bagi proses di dalam container untuk memengaruhi host. Oleh karena itu, aplikasi sebaiknya dijalankan menggunakan pengguna non-root, seperti UID 10001 pada praktikum ini.

### 2. Apa kelemahan menyimpan secret pada environment variable?

Penyimpanan secret melalui environment variable memiliki risiko karena nilainya dapat terlihat melalui pemeriksaan konfigurasi container, seperti `docker inspect`, atau melalui proses dan mekanisme logging tertentu. Secret juga berpotensi ikut terbawa ke lingkungan proses lain. Oleh karena itu, Docker Secret dapat digunakan untuk memisahkan informasi rahasia dari konfigurasi environment variable dan memberikan akses melalui file khusus.

### 3. Bagaimana menentukan apakah CVE harus segera diperbaiki atau dapat ditoleransi sementara?

Penentuan prioritas perbaikan CVE perlu mempertimbangkan tingkat keparahan, kemungkinan eksploitasi, dampak terhadap aplikasi, serta apakah komponen yang rentan dapat diakses dari luar. CVE dengan tingkat keparahan tinggi, telah memiliki eksploitasi aktif, atau berdampak langsung pada layanan penting harus diprioritaskan untuk segera diperbaiki. Sementara itu, CVE dengan risiko lebih rendah dapat ditoleransi sementara apabila terdapat alasan teknis yang jelas dan mekanisme mitigasi yang memadai. Keputusan tersebut tetap perlu didokumentasikan dan dievaluasi secara berkala.

### 4. Apa perbedaan registry private biasa dan registry dengan policy scanning gate?

Private registry biasa berfungsi sebagai tempat penyimpanan dan distribusi image yang aksesnya dibatasi menggunakan mekanisme autentikasi. Namun, registry private tidak secara otomatis menjamin bahwa image yang disimpan bebas dari kerentanan keamanan.

Registry dengan policy scanning gate memiliki mekanisme pemeriksaan keamanan tambahan. Image akan dipindai untuk mengidentifikasi kerentanan, kemudian hasilnya dibandingkan dengan kebijakan keamanan yang telah ditentukan. Image yang tidak memenuhi kebijakan dapat ditolak atau diblokir dari proses distribusi. Dengan demikian, scanning gate membantu mencegah image yang tidak memenuhi persyaratan keamanan masuk ke lingkungan penerapan.

### 5. Mengapa Docker socket setara dengan akses administratif ke Docker host?

Docker socket merupakan jalur komunikasi antara pengguna atau aplikasi dengan Docker Engine. Pihak yang memiliki akses ke socket tersebut dapat mengirimkan perintah administratif kepada Docker Engine, seperti membuat, menjalankan, dan mengelola container. Jika akses ini disalahgunakan, penyerang dapat menjalankan container dengan hak istimewa atau memasang direktori host ke dalam container sehingga berpotensi memperoleh kendali terhadap sistem host. Oleh karena itu, Docker socket harus dilindungi dan tidak boleh diberikan kepada container tanpa kebutuhan yang jelas.

## 9. Tindak Lanjut

Berdasarkan hasil praktikum dan analisis yang telah dilakukan, beberapa tindak lanjut yang dapat diterapkan adalah:

1. Menggunakan credential helper atau mekanisme penyimpanan kredensial yang lebih aman agar informasi autentikasi Docker tidak disimpan tanpa enkripsi.
2. Melakukan pemindaian image secara berkala menggunakan Trivy untuk mengetahui kerentanan baru.
3. Memperbarui base image dan dependency aplikasi secara berkala.
4. Menjaga kerahasiaan Docker Secret serta memastikan hak akses file dan direktori secret tetap terbatas.
5. Mempertahankan konfigurasi hardening container, seperti non-root user, read-only root filesystem, NoNewPrivs, seccomp, dan pembatasan sumber daya.
6. Melakukan pemeriksaan autentikasi dan sertifikat TLS secara berkala pada private registry.
7. Menyimpan laporan hasil pemindaian dan checksum sebagai dokumentasi serta bukti pemeriksaan keamanan.

## 10. Kesimpulan

Berdasarkan pelaksanaan praktikum Bab 8, dapat disimpulkan bahwa proses pembangunan dan pengamanan Docker image serta private registry berhasil dilakukan sesuai tahapan praktikum.

Aplikasi berhasil dibangun menggunakan Docker dan dijalankan dengan UID 10001. Penerapan hardening container berhasil melewati 13 pemeriksaan dengan hasil `PASS`. Penggunaan Docker Secret juga berhasil diverifikasi melalui pemeriksaan image history dan direktori filesystem yang diuji.

Selain itu, pemindaian menggunakan Trivy berhasil melewati security gate. Proses autentikasi, push, pull, serta verifikasi repository, tag, dan digest pada private registry juga berhasil dilakukan.

Tahap cleanup berhasil menghapus container dan network project, sedangkan volume dan cache tetap dipertahankan. Walaupun sebagian besar pengujian berhasil, masih terdapat risiko penyimpanan kredensial Docker tanpa enkripsi yang perlu diperhatikan dan diperbaiki pada penerapan berikutnya.

Secara keseluruhan, praktikum ini memberikan pemahaman mengenai pentingnya penerapan keamanan container melalui hardening, pengelolaan secret, pemindaian kerentanan, serta penggunaan private registry yang dilengkapi autentikasi dan TLS.

## 11. Penggunaan AI

Dalam penyusunan laporan praktikum Bab 8, AI digunakan sebagai alat bantu untuk:

1. Membantu menyusun dan merapikan penjelasan hasil praktikum.
2. Membantu memahami fungsi beberapa konfigurasi keamanan Docker.
3. Membantu menyusun analisis berdasarkan hasil pengujian yang diperoleh.
4. Membantu memperbaiki struktur dan tata bahasa laporan.

Seluruh proses praktikum, pelaksanaan perintah, pengujian, serta pengumpulan bukti dilakukan secara langsung oleh praktikan. Hasil dan keluaran pengujian yang dicantumkan dalam laporan mengacu pada pelaksanaan praktikum.

## 12. Referensi

1. Materi Praktikum DevSecOps Bab 8. Dokumen modul yang diberikan oleh dosen pengampu.
2. Alur Praktikum Bab 8. Dokumen panduan pelaksanaan praktikum yang diberikan oleh dosen pengampu.
3. Cheatsheet Bab 8. Dokumen ringkasan perintah dan konfigurasi praktikum yang diberikan oleh dosen pengampu.
