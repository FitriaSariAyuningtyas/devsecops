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

Praktikum Bab 8 dilakukan secara bertahap mulai dari menyiapkan direktori kerja, membuat file konfigurasi, menerapkan pengamanan container, melakukan pemindaian image, hingga membersihkan lingkungan praktikum. Setiap langkah dilakukan dan diperiksa terlebih dahulu sebelum melanjutkan ke tahap berikutnya.

### 4.1 Persiapan Direktori Praktikum (Langkah A)

Langkah pertama adalah membuat direktori khusus untuk menyimpan seluruh kebutuhan praktikum Bab 8. Direktori dibuat di lingkungan WSL Ubuntu dengan lokasi `~/docker-lab/bab-8`.

Beberapa direktori yang dibuat meliputi:

- `app/` untuk menyimpan source code dan Dockerfile aplikasi.
- `secrets/` untuk menyimpan file rahasia aplikasi.
- `registry/` untuk menyimpan sertifikat TLS dan file autentikasi registry.
- `scripts/` untuk menyimpan script pengujian dan otomasi.
- `reports/` untuk menyimpan hasil pemindaian dan bukti praktikum.

Direktori `secrets/` dan `registry/` diberikan permission `700` agar hanya pemilik direktori yang dapat mengakses isinya. Hal ini dilakukan untuk membatasi akses terhadap file yang berisi informasi penting.

### 4.2 Membuat File Konfigurasi (Langkah S)

Setelah direktori selesai dibuat, langkah selanjutnya adalah menyiapkan 12 file yang dibutuhkan dalam praktikum. File tersebut dikelompokkan berdasarkan fungsinya, yaitu konfigurasi, aplikasi, runtime, dan otomasi.

Beberapa file yang dibuat antara lain:

- `.env.example` sebagai contoh konfigurasi variabel lingkungan.
- `.gitignore` untuk mencegah file sensitif ikut masuk ke repository.
- `.dockerignore` untuk membatasi file yang dikirim ke proses build Docker.
- `requirements.txt` untuk mencatat dependency aplikasi Python.
- `app.py` sebagai source code aplikasi.
- `Dockerfile` untuk membangun image aplikasi.
- `compose.yaml` untuk mengatur service dan konfigurasi container.
- Script pada direktori `scripts/` untuk membantu proses pembuatan aset registry, pemindaian image, pengujian hardening, dan push image.

File `.env` dibuat berdasarkan `.env.example`. File tersebut tidak dimasukkan ke dalam repository karena dapat berisi konfigurasi yang tidak boleh dibagikan.

### 4.3 Validasi File dan Konfigurasi (Langkah B)

Sebelum menjalankan container, dilakukan pemeriksaan terhadap file script, source code Python, dan konfigurasi Docker Compose. Tujuannya untuk mengetahui apakah terdapat kesalahan penulisan atau konfigurasi.

Validasi dilakukan menggunakan perintah berikut:

```bash
chmod +x scripts/*.sh

for f in scripts/*.sh; do
    bash -n "$f"
done

python3 -m py_compile app/app.py
docker compose config --quiet
