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
