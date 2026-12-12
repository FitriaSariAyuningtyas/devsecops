# BAB 9 — IMPLEMENTASI IAM, OIDC, PKCE, DAN RBAC DENGAN KEYCLOAK

**Disusun untuk Memenuhi Tugas Praktikum Mata Kuliah DevOps**

- **Nama:** Fitria Sari Ayuningtyas
- **NIM:** 3126640013
- **Kelas:** STr LJ Teknik Informatika B
- **Judul Praktikum:** Implementasi IAM, OIDC, PKCE, dan RBAC dengan Keycloak

## 1. Tujuan Praktikum

Praktikum Bab 9 bertujuan untuk memahami dan menerapkan konsep Identity and Access Management (IAM), OpenID Connect (OIDC), Proof Key for Code Exchange (PKCE), dan Role-Based Access Control (RBAC) menggunakan Keycloak yang terintegrasi dengan aplikasi Flask.

Adapun tujuan khusus dari praktikum ini adalah:

1. Menjelaskan perbedaan autentikasi, otorisasi, OAuth 2.0, dan OpenID Connect.
2. Menjalankan Keycloak versi 26.7.2 dengan PostgreSQL versi 17.11 menggunakan Docker Compose.
3. Mengelola realm, confidential client, pengguna, realm role, dan scope mapping sebagai kode.
4. Menerapkan Authorization Code Flow dengan PKCE S256 pada aplikasi Flask.
5. Membuktikan penerapan Role-Based Access Control (RBAC) melalui pengujian positif dan negatif.
6. Mengumpulkan bukti praktikum (evidence) tanpa membocorkan password, client secret, maupun token secara utuh.

## 2. Lingkungan dan Perangkat Praktikum

Praktikum Bab 9 dilaksanakan menggunakan lingkungan Linux berbasis WSL2 pada sistem operasi Windows. Seluruh layanan dijalankan menggunakan Docker Compose agar setiap komponen dapat berjalan dalam container yang terisolasi.

### 2.1 Perangkat Keras

- Laptop/komputer sebagai perangkat utama praktikum.
- Koneksi internet untuk mengunduh image Docker dan kebutuhan instalasi.

### 2.2 Perangkat Lunak dan Teknologi

| No. | Perangkat Lunak/Teknologi | Versi/Keterangan |
|---|---|---|
| 1. | Sistem Operasi | Windows dengan WSL2 Ubuntu |
| 2. | Docker Engine | 29.7.2 |
| 3. | Docker Compose | 5.5.0 |
| 4. | Keycloak | 26.7.2 |
| 5. | PostgreSQL | 17.11-alpine3.24 |
| 6. | Python | 3.11.16-slim |
| 7. | Flask | 3.1.3 |
| 8. | Authlib | 1.7.2 |
| 9. | Gunicorn | 26.1.0 |
| 10. | Browser | Google Chrome |

### 2.3 Komponen yang Digunakan

1. **Keycloak:** Berfungsi sebagai Identity Provider (IdP) untuk mengelola identitas pengguna, autentikasi, sesi login, dan role.
2. **PostgreSQL:** Digunakan sebagai database untuk menyimpan data dan konfigurasi Keycloak.
3. **Flask:** Berfungsi sebagai aplikasi yang terintegrasi dengan Keycloak menggunakan protokol OpenID Connect.
4. **Docker Compose:** Digunakan untuk mengelola dan menjalankan container aplikasi Flask, Keycloak, dan PostgreSQL secara bersamaan.

### 2.4 Arsitektur Praktikum

Arsitektur praktikum terdiri dari browser pengguna, aplikasi Flask sebagai Relying Party, Keycloak sebagai Identity Provider, dan PostgreSQL sebagai penyimpanan data Keycloak.

## 3. Landasan Teori

### 3.1 Identity and Access Management (IAM)

Identity and Access Management (IAM) merupakan sistem pengelolaan identitas dan hak akses pengguna terhadap suatu aplikasi atau layanan. IAM berfungsi untuk mengatur proses identifikasi, autentikasi, otorisasi, dan akuntabilitas.

Dalam praktikum ini, Keycloak digunakan sebagai layanan IAM terpusat untuk mengelola identitas pengguna, kebijakan autentikasi, sesi login, dan hak akses. Dengan adanya IAM terpusat, pengelolaan pengguna dan kontrol akses dapat dilakukan secara lebih terstruktur.

### 3.2 Autentikasi dan Otorisasi

Autentikasi merupakan proses untuk memastikan identitas pengguna, yaitu memverifikasi apakah pengguna benar-benar merupakan pihak yang diklaimnya.

Sementara itu, otorisasi merupakan proses menentukan hak akses pengguna terhadap suatu sumber daya atau fitur aplikasi.

Dalam praktikum ini, autentikasi dilakukan melalui Keycloak, sedangkan otorisasi diterapkan pada aplikasi Flask berdasarkan role pengguna.

### 3.3 OAuth 2.0 dan OpenID Connect (OIDC)

OAuth 2.0 merupakan kerangka kerja yang memungkinkan aplikasi memperoleh akses terhadap sumber daya atas nama pengguna tanpa harus menerima password pengguna secara langsung.

OpenID Connect (OIDC) merupakan lapisan identitas yang dibangun di atas OAuth 2.0. OIDC memungkinkan aplikasi memperoleh informasi identitas pengguna melalui ID Token, sedangkan Access Token digunakan untuk mengakses resource atau API.

Pada praktikum ini, aplikasi Flask menggunakan OpenID Connect untuk melakukan proses login dan memperoleh informasi identitas pengguna dari Keycloak.

### 3.4 Proof Key for Code Exchange (PKCE)

Proof Key for Code Exchange (PKCE) merupakan mekanisme keamanan tambahan pada Authorization Code Flow yang bertujuan melindungi proses pertukaran Authorization Code agar tidak dapat disalahgunakan oleh pihak lain.

PKCE menggunakan dua komponen utama, yaitu:

1. **Code Verifier:** Nilai acak yang dibuat dan disimpan oleh aplikasi ketika proses autentikasi dimulai.
2. **Code Challenge:** Nilai hasil transformasi dari Code Verifier yang dikirimkan kepada server autentikasi.

Dalam praktikum ini, PKCE menggunakan metode S256 pada aplikasi Flask. Dengan demikian, Authorization Code hanya dapat ditukarkan menggunakan Code Verifier yang sesuai.

### 3.5 Role-Based Access Control (RBAC)

Role-Based Access Control (RBAC) merupakan metode pengaturan hak akses berdasarkan peran atau role yang dimiliki pengguna.

Pada praktikum ini, Keycloak mengelola dua role utama, yaitu:

- **viewer:** Memiliki hak untuk mengakses halaman `/viewer`.
- **admin:** Memiliki hak untuk mengakses halaman `/viewer` dan `/admin`.

Aplikasi Flask memeriksa role pengguna pada setiap permintaan ke endpoint yang dilindungi. Pengguna yang tidak memiliki role sesuai kebijakan akan ditolak aksesnya.

### 3.6 JSON Web Token (JWT)

JSON Web Token (JWT) merupakan format token yang digunakan untuk membawa informasi atau klaim (claims) antara pihak-pihak yang berkomunikasi.

JWT dapat memuat informasi seperti identitas pengguna, penerbit token (issuer), penerima token (audience), masa berlaku (expiration), dan role pengguna.

Dalam praktikum ini, token digunakan dalam proses komunikasi OIDC antara Keycloak dan aplikasi Flask. Validasi token harus memperhatikan signature, issuer, audience, expiration, dan algoritma yang digunakan.

### 3.7 Keycloak

Keycloak merupakan layanan Identity and Access Management yang menyediakan fitur autentikasi, otorisasi, Single Sign-On (SSO), pengelolaan pengguna, client, realm, dan role.

Beberapa komponen Keycloak yang digunakan dalam praktikum ini adalah:

| Komponen | Fungsi |
|---|---|
| Realm | Batas pengelolaan identitas, pengguna, client, dan role. |
| Client | Representasi aplikasi yang menggunakan layanan autentikasi Keycloak. |
| User | Identitas pengguna yang melakukan autentikasi. |
| Role | Hak akses yang diberikan kepada pengguna. |
| Session | Informasi sesi login pengguna. |

Realm yang digunakan adalah `devsecops-lab`, dengan client `flask-app` dan dua akun pengguna, yaitu `mahasiswa1` serta `adminlab`.

## 4. Langkah-Langkah Praktikum

### 4.1 Persiapan Direktori Praktikum

Tahap pertama dalam praktikum Bab 9 adalah mempersiapkan direktori kerja untuk menyimpan seluruh file konfigurasi, kode aplikasi, konfigurasi realm Keycloak, script pengujian, dan hasil dokumentasi praktikum.

Direktori praktikum dibuat menggunakan perintah berikut melalui terminal Ubuntu WSL2:

```bash
mkdir -p ~/docker-lab/bab-09/{app,realm,scripts,reports}
```

Perintah tersebut digunakan untuk membuat direktori utama `bab-09` beserta empat subdirektori, yaitu `app`, `realm`, `scripts`, dan `reports`.

Struktur direktori praktikum yang digunakan adalah sebagai berikut:

```text
bab-09/
├── app/
├── realm/
├── scripts/
└── reports/
```

Adapun fungsi dari masing-masing direktori adalah:

1. **app/**: Menyimpan kode sumber aplikasi Flask, Dockerfile, dan file dependensi aplikasi.
2. **realm/**: Menyimpan konfigurasi realm Keycloak dalam format JSON.
3. **scripts/**: Menyimpan script untuk pembuatan environment, validasi konfigurasi, pengujian negatif, dan pengumpulan evidence.
4. **reports/**: Menyimpan hasil validasi dan dokumentasi praktikum.

Selain direktori tersebut, dibuat beberapa file konfigurasi utama, yaitu `.env`, `.env.example`, `.gitignore`, `.dockerignore`, dan `compose.yaml`.

Persiapan direktori ini bertujuan agar seluruh komponen praktikum tersusun secara terstruktur sehingga memudahkan proses konfigurasi, pengujian, dan pengelolaan aplikasi.

**Dokumentasi Persiapan Direktori**

![Struktur Direktori Praktikum Bab 9](assets/SS_01_Persiapan_Direktori.png)

_Gambar 4.1 Struktur Direktori Praktikum Bab 9_

### 4.2 Konfigurasi Environment dan Secrets

Setelah direktori praktikum berhasil dibuat, tahap berikutnya adalah menyiapkan konfigurasi environment dan secrets yang dibutuhkan oleh aplikasi Flask, Keycloak, dan PostgreSQL.

Konfigurasi environment digunakan untuk menyimpan variabel yang diperlukan oleh setiap layanan, sedangkan secrets digunakan untuk menyimpan informasi sensitif seperti password dan client secret.

**1. Membuat File Environment**

File `.env.example` dibuat sebagai template konfigurasi yang berisi nama variabel dan nilai placeholder. Variabel yang disiapkan meliputi:

- `POSTGRES_DB`: Nama database PostgreSQL.
- `POSTGRES_USER`: Pengguna database PostgreSQL.
- `POSTGRES_PASSWORD`: Password database.
- `KC_BOOTSTRAP_ADMIN_USERNAME`: Username administrator awal Keycloak.
- `KC_BOOTSTRAP_ADMIN_PASSWORD`: Password administrator awal Keycloak.
- `FLASK_CLIENT_ID`: Identitas client aplikasi Flask.
- `FLASK_CLIENT_SECRET`: Secret untuk autentikasi client Flask.
- `FLASK_SESSION_SECRET`: Secret untuk mengamankan sesi Flask.
- `MAHASISWA_PASSWORD`: Password akun mahasiswa.
- `ADMINLAB_PASSWORD`: Password akun administrator aplikasi.

File `.env` kemudian dibuat berdasarkan template tersebut dan diisi menggunakan nilai rahasia yang dihasilkan secara acak.

**2. Mengamankan File Environment**

Untuk melindungi informasi sensitif, file `.env` diberikan izin akses terbatas menggunakan perintah:

```bash
chmod 600 .env
```

Perintah tersebut memberikan hak baca dan tulis hanya kepada pemilik file. Dengan demikian, pengguna lain tidak dapat membaca isi file melalui izin filesystem biasa.

**3. Mengatur File .gitignore**

File `.gitignore` digunakan untuk mencegah file yang berisi informasi sensitif masuk ke repository GitHub. File `.env` dimasukkan ke dalam daftar pengecualian agar password dan client secret tidak ikut terunggah.

Selain itu, file `.dockerignore` digunakan untuk mencegah file yang tidak diperlukan, termasuk konfigurasi rahasia, ikut masuk ke dalam Docker build context.

**4. Verifikasi Keamanan File Environment**

Izin akses file `.env` diperiksa menggunakan perintah:

```bash
ls -l .env
```

Hasil pemeriksaan menunjukkan bahwa file `.env` memiliki permission `600`. Hal ini menandakan bahwa konfigurasi environment telah diberikan pembatasan akses sesuai kebutuhan praktikum.

**Dokumentasi Konfigurasi Environment dan Secrets**

![Verifikasi Permission File Environment](assets/SS_02_Konfigurasi_ENV_Example.png)

_Gambar 4.2 Verifikasi Permission File .env pada Praktikum Bab 9_

### 4.3 Konfigurasi Docker Compose dan Layanan Keycloak

Setelah konfigurasi environment selesai dibuat, tahap berikutnya adalah menyiapkan file `compose.yaml` untuk mendefinisikan layanan yang digunakan dalam praktikum Bab 9.

Docker Compose digunakan untuk mengelola beberapa container dalam satu konfigurasi sehingga layanan aplikasi dapat dijalankan dan dihubungkan secara terintegrasi.

**1. Konfigurasi Layanan PostgreSQL**

PostgreSQL digunakan sebagai database backend untuk menyimpan data dan konfigurasi Keycloak. Pada praktikum ini digunakan image `postgres:17.11-alpine3.24`.

Konfigurasi database mencakup nama database, username, password, penyimpanan data, jaringan internal, dan healthcheck untuk memeriksa kesiapan layanan.

**2. Konfigurasi Layanan Keycloak**

Keycloak digunakan sebagai Identity Provider (IdP) yang menangani autentikasi pengguna, pengelolaan identitas, sesi login, serta penerbitan token.

Pada praktikum ini digunakan Keycloak versi `26.7.2` dengan image `quay.io/keycloak/keycloak:26.7.2`.

Keycloak dihubungkan dengan PostgreSQL sebagai database backend. Konfigurasi realm dan client digunakan untuk mengatur integrasi autentikasi dengan aplikasi Flask.

**3. Konfigurasi Layanan Flask**

Flask berfungsi sebagai aplikasi yang menggunakan Keycloak untuk proses autentikasi melalui OpenID Connect.

Aplikasi menggunakan library Flask, Authlib, dan Gunicorn. Flask bertindak sebagai Relying Party yang menerima hasil autentikasi dari Keycloak dan menerapkan pembatasan akses berdasarkan role pengguna.

**4. Konfigurasi Keamanan Container**

Selain mendefinisikan layanan, konfigurasi Docker Compose juga menerapkan beberapa pembatasan keamanan, antara lain:

- Penggunaan user non-root pada container aplikasi.
- Pembatasan hak akses container melalui `cap_drop`.
- Penggunaan `no-new-privileges`.
- Pembatasan penggunaan CPU dan memori.
- Pengaturan healthcheck untuk memantau kondisi layanan.
- Penggunaan jaringan internal untuk komunikasi antarlayanan.

Konfigurasi tersebut bertujuan mengurangi hak akses container yang tidak diperlukan dan membantu menjaga isolasi layanan.

**5. Menjalankan dan Memeriksa Layanan**

Setelah konfigurasi selesai dibuat, layanan dijalankan menggunakan perintah:

```bash
docker compose up -d
```

Selanjutnya, status container diperiksa menggunakan perintah:

```bash
docker compose ps
```

Pemeriksaan dilakukan untuk memastikan layanan PostgreSQL, Keycloak, dan Flask berhasil dijalankan sesuai konfigurasi.

**Dokumentasi Status Container Docker Compose**

![Status Container Docker Compose Bab 9](assets/SS_03_Docker_Compose_Status_Container_Bab09.png)

_Gambar 4.3 Status Container PostgreSQL, Keycloak, dan Flask pada Praktikum Bab 9_

### 4.4 Konfigurasi Realm, Client, User, dan Role pada Keycloak

Setelah layanan Docker Compose disiapkan, tahap berikutnya adalah mengonfigurasi Keycloak sebagai layanan Identity and Access Management (IAM). Konfigurasi dilakukan melalui file JSON agar pengaturan identitas dan hak akses dapat dikelola secara terstruktur.

**1. Membuat Realm**

Realm merupakan ruang pengelolaan identitas yang memuat konfigurasi pengguna, client, role, dan kebijakan autentikasi.

Pada praktikum ini dibuat realm dengan nama `devsecops-lab` sebagai lingkungan khusus untuk aplikasi laboratorium DevSecOps.

**2. Mengonfigurasi Client**

Client digunakan untuk merepresentasikan aplikasi Flask yang terhubung dengan Keycloak. Client yang digunakan bernama `flask-app` dan menggunakan tipe confidential client.

Konfigurasi client menerapkan beberapa pengaturan keamanan berikut:

- Mengaktifkan Standard Flow untuk Authorization Code Flow.
- Menonaktifkan Implicit Flow.
- Menonaktifkan Direct Access Grant.
- Mewajibkan PKCE dengan metode S256.
- Menggunakan Redirect URI secara spesifik, yaitu `http://localhost:5000/callback`.
- Menonaktifkan full scope agar hak akses yang diberikan dapat dibatasi melalui scope mapping.

**3. Membuat User**

Pada realm `devsecops-lab` dibuat dua akun pengguna untuk menguji perbedaan hak akses, yaitu:

| Username | Fungsi |
|---|---|
| `mahasiswa1` | Pengguna dengan hak akses viewer. |
| `adminlab` | Pengguna dengan hak akses viewer dan admin. |

Kedua akun digunakan untuk membuktikan bahwa setiap pengguna memperoleh akses sesuai role yang diberikan.

**4. Membuat Realm Role**

Role digunakan untuk menentukan hak akses pengguna terhadap endpoint aplikasi.

Dalam praktikum ini dibuat dua realm role:

- `viewer`: Memberikan hak akses untuk melihat resource yang telah diautentikasi.
- `admin`: Memberikan hak akses untuk mengakses endpoint administrasi aplikasi laboratorium.

Role tersebut kemudian diberikan kepada masing-masing pengguna sesuai kebutuhan pengujian.

**5. Mengatur Scope Mapping**

Scope mapping digunakan untuk mengatur role yang dapat disertakan dalam konteks client. Pada praktikum ini role `viewer` dan `admin` dipetakan untuk client aplikasi Flask.

Pengaturan ini mendukung penerapan prinsip least privilege sehingga informasi hak akses yang diberikan kepada aplikasi dapat dikendalikan.

**6. Mengimpor Konfigurasi Realm**

Konfigurasi realm disimpan dalam file:

```text
realm/devsecops-lab-realm.json
```

File tersebut digunakan sebagai konfigurasi realm berbasis kode yang diimpor oleh Keycloak ketika layanan dijalankan.

Dengan pendekatan ini, konfigurasi realm, client, pengguna, dan role dapat dikelola secara konsisten tanpa harus membuat setiap komponen secara manual melalui antarmuka administrator.

**Dokumentasi Konfigurasi Realm**

![Konfigurasi Realm Keycloak](assets/SS_07_Konfigurasi_Realm_Keycloak.png)

_Gambar 4.4 Konfigurasi Realm devsecops-lab pada Keycloak_

**Dokumentasi Daftar Pengguna**

![Daftar Pengguna Keycloak](assets/SS_39_Daftar_Pengguna_Keycloak.png)

_Gambar 4.5 Daftar Pengguna pada Realm devsecops-lab_

**Dokumentasi Pemetaan Role Pengguna**

![Role Mapping Mahasiswa1](assets/SS_40_Role_Mapping_Mahasiswa1.png)

_Gambar 4.6 Pemetaan Role untuk Pengguna mahasiswa1_

![Role Mapping Adminlab](assets/SS_41_Role_Mapping_Adminlab.png)

_Gambar 4.7 Pemetaan Role untuk Pengguna adminlab_

### 4.5 Integrasi Aplikasi Flask dengan OpenID Connect dan PKCE S256

Setelah konfigurasi realm, client, user, dan role selesai dibuat, tahap berikutnya adalah mengintegrasikan aplikasi Flask dengan Keycloak menggunakan protokol OpenID Connect (OIDC).

Aplikasi Flask berperan sebagai Relying Party (RP), sedangkan Keycloak berperan sebagai Identity Provider (IdP) yang menangani autentikasi pengguna dan penerbitan token.

**1. Menyiapkan Dependensi Aplikasi**

Aplikasi Flask menggunakan beberapa library yang didefinisikan dalam file `app/requirements.txt`, yaitu:

```text
Flask==3.1.3
Authlib==1.7.2
gunicorn==26.1.0
```

Flask digunakan sebagai framework aplikasi web, Authlib digunakan untuk integrasi OAuth 2.0 dan OpenID Connect, sedangkan Gunicorn digunakan sebagai server aplikasi.

**2. Mengintegrasikan Flask dengan Keycloak**

Konfigurasi aplikasi menggunakan informasi OIDC yang diperlukan untuk berkomunikasi dengan Keycloak, antara lain:

- OIDC issuer yang mengarah ke realm `devsecops-lab`.
- Client ID untuk mengidentifikasi aplikasi Flask.
- Client secret untuk autentikasi confidential client.
- Redirect URI untuk menerima hasil autentikasi dari Keycloak.
- Session secret untuk mengamankan sesi aplikasi Flask.

Informasi sensitif disimpan melalui environment variable dan tidak dituliskan secara langsung pada kode sumber aplikasi.

**3. Menerapkan Authorization Code Flow**

Proses autentikasi menggunakan Authorization Code Flow dengan tahapan berikut:

1. Pengguna membuka aplikasi Flask melalui browser.
2. Pengguna memilih menu Login.
3. Flask mengarahkan pengguna ke halaman autentikasi Keycloak.
4. Pengguna memasukkan kredensial pada halaman Keycloak.
5. Setelah autentikasi berhasil, Keycloak mengarahkan browser kembali ke callback aplikasi Flask dengan authorization code dan state.
6. Flask menukarkan authorization code dengan token melalui komunikasi ke Keycloak.
7. Keycloak mengembalikan ID Token dan Access Token.
8. Authlib melakukan validasi terhadap informasi autentikasi, termasuk signature, issuer, audience, expiration, state, dan nonce.
9. Setelah proses validasi berhasil, aplikasi menyimpan informasi profil minimum dan role pengguna ke dalam sesi.

Dengan mekanisme tersebut, aplikasi Flask tidak menerima password pengguna secara langsung karena proses login dilakukan oleh Keycloak.

**4. Menerapkan PKCE S256**

PKCE digunakan sebagai perlindungan tambahan dalam proses pertukaran authorization code.

Mekanisme ini menggunakan `code_verifier` dan `code_challenge` dengan metode S256. Ketika proses login dimulai, aplikasi membuat code verifier dan mengirimkan code challenge kepada Keycloak.

Saat authorization code ditukarkan, aplikasi mengirimkan code verifier yang sesuai. Keycloak akan memeriksa kesesuaian nilai tersebut sebelum memberikan token.

Penerapan PKCE membantu mencegah penyalahgunaan authorization code apabila kode tersebut berhasil dicegat oleh pihak lain.

**5. Mengamankan Sesi Aplikasi**

Setelah autentikasi berhasil, aplikasi Flask hanya menyimpan informasi profil minimum dan role pengguna dalam sesi.

Token tidak ditampilkan pada halaman aplikasi maupun ditulis secara utuh ke dalam log. Hal ini dilakukan untuk mengurangi risiko kebocoran informasi autentikasi.

**Dokumentasi Integrasi Client Flask dengan Keycloak**

![Integrasi Aplikasi Flask dengan Keycloak](assets/SS_34_Detail_Konfigurasi_Client_Flask.png)

_Gambar 4.8 Detail Konfigurasi Client Aplikasi Flask dengan Keycloak_

**Dokumentasi Proses Login OIDC**

![Proses Login OIDC](assets/SS_43_Login_OIDC_Mahasiswa1.png)

_Gambar 4.9 Proses Login Pengguna melalui OpenID Connect_

### 4.6 Pengujian Login dan Penerapan Role-Based Access Control (RBAC)

Setelah integrasi aplikasi Flask dengan Keycloak berhasil dilakukan, tahap berikutnya adalah menguji proses login dan penerapan Role-Based Access Control (RBAC).

Pengujian dilakukan menggunakan dua akun, yaitu `mahasiswa1` dengan role `viewer` dan `adminlab` dengan role `viewer` serta `admin`.

**1. Pengujian Login Pengguna**

Pengujian login dilakukan melalui browser dengan membuka alamat aplikasi Flask:

```text
http://localhost:5000
```

Pengguna memilih menu Login sehingga diarahkan ke halaman autentikasi Keycloak. Setelah memasukkan kredensial yang sesuai, pengguna akan diarahkan kembali ke aplikasi Flask apabila proses autentikasi berhasil.

**2. Pengujian Hak Akses Pengguna Mahasiswa**

Pengujian pertama dilakukan menggunakan akun `mahasiswa1` yang memiliki role `viewer`.

Hasil pengujian berdasarkan kebijakan akses yang diterapkan adalah:

- Endpoint `/viewer` dapat diakses dengan status HTTP 200 karena pengguna memiliki role `viewer`.
- Endpoint `/admin` ditolak dengan status HTTP 403 karena pengguna tidak memiliki role `admin`.

Hasil tersebut menunjukkan bahwa pengguna yang berhasil melakukan autentikasi belum tentu memiliki izin untuk mengakses seluruh fitur aplikasi.

**3. Pengujian Hak Akses Pengguna Administrator**

Pengujian berikutnya dilakukan menggunakan akun `adminlab` yang memiliki role `viewer` dan `admin`.

Hasil pengujian berdasarkan kebijakan akses yang diterapkan adalah:

- Endpoint `/viewer` dapat diakses dengan status HTTP 200.
- Endpoint `/admin` dapat diakses dengan status HTTP 200 karena pengguna memiliki role `admin`.

**4. Matriks Hasil Pengujian RBAC**

Berikut merupakan matriks hasil pengujian hak akses berdasarkan role pengguna:

| Pengguna | Role | Endpoint `/viewer` | Endpoint `/admin` |
|---|---|---|---|
| Tanpa sesi login | - | HTTP 302 | HTTP 302 |
| `mahasiswa1` | viewer | HTTP 200 | HTTP 403 |
| `adminlab` | viewer, admin | HTTP 200 | HTTP 200 |

Keterangan:

- HTTP 200 menunjukkan bahwa permintaan berhasil diproses.
- HTTP 302 menunjukkan pengguna diarahkan menuju proses login karena belum memiliki sesi autentikasi.
- HTTP 403 menunjukkan pengguna telah terautentikasi, tetapi tidak memiliki hak akses yang diperlukan.

Berdasarkan matriks tersebut, penerapan RBAC membatasi akses pengguna sesuai dengan role yang dimiliki. Aplikasi Flask melakukan pemeriksaan hak akses pada endpoint yang dilindungi sehingga pengguna tidak dapat memperoleh akses administratif hanya dengan berhasil melakukan login.

**Dokumentasi Pengujian Login Mahasiswa**

![Login Pengguna Mahasiswa1](assets/SS_78_Login_Mahasiswa1_Sebelum_Uji_Logout_SSO.png)

_Gambar 4.10 Proses Login Pengguna Mahasiswa1_

**Dokumentasi Pengujian Hak Akses RBAC**

![Login Berhasil sebagai Viewer](assets/SS_47_Login_Berhasil_Role_Viewer.png)

_Gambar 4.11 Login Berhasil Menggunakan Akun dengan Role Viewer_

![Pengujian Akses Viewer](assets/SS_48_Uji_Akses_Viewer_Berhasil.png)

_Gambar 4.12 Pengujian Akses Halaman Viewer oleh Pengguna dengan Role Viewer_

![Pembatasan Akses Admin untuk Mahasiswa](assets/SS_49_Uji_Pembatasan_Akses_Admin_Mahasiswa.png)

_Gambar 4.13 Penolakan Akses Halaman Admin untuk Pengguna dengan Role Viewer_

![Login Berhasil sebagai Adminlab](assets/SS_50_Login_Berhasil_Adminlab_Dua_Role.png)

_Gambar 4.14 Login Berhasil Menggunakan Akun Adminlab_

![Pengujian Akses Viewer oleh Adminlab](assets/SS_51_Uji_Akses_Viewer_Adminlab.png)

_Gambar 4.15 Pengujian Akses Halaman Viewer oleh Adminlab_

![Pengujian Akses Admin oleh Adminlab](assets/SS_52_Uji_Akses_Admin_Adminlab.png)

_Gambar 4.16 Pengujian Akses Halaman Admin oleh Adminlab_

![Pengujian Akses Tanpa Login](assets/SS_74_Uji_Akses_Tanpa_Login_Viewer_Admin.png)

_Gambar 4.17 Pengujian Pembatasan Akses bagi Pengguna Tanpa Login_

### 4.7 Pengujian Keamanan (Negative Testing)

Setelah pengujian login dan RBAC dilakukan, tahap berikutnya adalah melaksanakan pengujian keamanan atau negative testing. Pengujian ini bertujuan memastikan bahwa sistem mampu menolak permintaan yang tidak memenuhi persyaratan autentikasi dan keamanan.

Pengujian dilakukan menggunakan script `negative-tests.sh` yang terdapat pada direktori `scripts/`.

**1. Menjalankan Pengujian Negatif**

Pengujian otomatis dijalankan menggunakan perintah berikut:

```bash
./scripts/negative-tests.sh
```

Script tersebut digunakan untuk menguji beberapa skenario keamanan, yaitu:

1. **Viewer tanpa sesi login:** Permintaan menuju endpoint `/viewer` tanpa sesi autentikasi harus diarahkan ke halaman login dengan status HTTP 302.
2. **Admin tanpa sesi login:** Permintaan menuju endpoint `/admin` tanpa sesi autentikasi harus diarahkan ke halaman login dengan status HTTP 302.
3. **Redirect URI tidak valid:** Permintaan autentikasi menggunakan alamat redirect milik pihak lain harus ditolak oleh Keycloak dengan status HTTP 400.
4. **Permintaan tanpa PKCE:** Permintaan autentikasi tanpa parameter PKCE harus ditolak karena client mewajibkan metode PKCE S256.

**2. Pengujian State Palsu**

Selain pengujian negatif otomatis, dilakukan pengujian tambahan terhadap mekanisme `state` pada callback aplikasi Flask.

Pengujian dilakukan dengan mengirimkan callback menggunakan nilai authorization code dan state palsu. Permintaan tersebut menghasilkan status HTTP 400 dengan respons:

```json
{
  "error": "oidc_request_rejected"
}
```

Hasil tersebut menunjukkan bahwa callback dengan state yang tidak sesuai ditolak oleh aplikasi.

**3. Hasil Pengujian Negative Testing**

Berdasarkan hasil eksekusi script `negative-tests.sh`, diperoleh hasil sebagai berikut:

| No. | Skenario Pengujian | Hasil | Status |
|---|---|---|---|
| 1. | Viewer tanpa sesi login | HTTP 302 | PASS |
| 2. | Admin tanpa sesi login | HTTP 302 | PASS |
| 3. | Redirect URI tidak valid | HTTP 400 | PASS |
| 4. | Permintaan tanpa PKCE | Ditolak | PASS |

Hasil pengujian otomatis menunjukkan bahwa terdapat **4 pengujian berhasil (PASS) dan 0 pengujian gagal (FAIL)**.

Pengujian state palsu juga berhasil ditolak dengan status HTTP 400.

**4. Analisis Hasil Pengujian**

Hasil pengujian menunjukkan bahwa mekanisme keamanan telah bekerja sesuai skenario yang diuji. Pengguna tanpa sesi autentikasi tidak dapat langsung mengakses endpoint yang dilindungi, redirect URI yang tidak valid ditolak, dan permintaan tanpa PKCE tidak diterima oleh Keycloak.

Pengujian state palsu juga menunjukkan bahwa aplikasi tidak menerima callback dengan parameter state yang tidak sesuai.

Dengan demikian, negative testing membuktikan bahwa sistem tidak hanya menerima permintaan yang sah, tetapi juga menolak beberapa bentuk permintaan yang tidak memenuhi kebijakan keamanan.

**Dokumentasi Hasil Negative Testing Otomatis**

![Hasil Negative Testing Otomatis](assets/SS_76_Negative_Test_Otomatis_Bab09.png)

_Gambar 4.18 Hasil Pengujian Negative Testing Otomatis_

**Dokumentasi Pengujian State Palsu**

![Pengujian State Palsu](assets/SS_77_Uji_Negatif_State_Palsu_Ditolak.png)

_Gambar 4.19 Hasil Pengujian Callback dengan State Palsu_

### 4.8 Pengujian Logout SSO dan Persistensi Layanan

Setelah pengujian autentikasi dan otorisasi selesai dilakukan, tahap berikutnya adalah menguji mekanisme logout Single Sign-On (SSO). Pengujian ini bertujuan memastikan bahwa pengguna dapat mengakhiri sesi aplikasi dan sesi autentikasi pada Keycloak.

Pada praktikum ini, aplikasi Flask menyediakan dua mekanisme logout, yaitu logout aplikasi dan logout SSO.

**1. Pengujian Login Sebelum Logout SSO**

Sebelum melakukan logout, pengguna melakukan login ke aplikasi menggunakan akun `mahasiswa1`. Setelah proses autentikasi berhasil, aplikasi menampilkan halaman yang menunjukkan bahwa pengguna telah memiliki sesi login.

Pengujian ini dilakukan untuk memastikan bahwa pengguna berada dalam kondisi terautentikasi sebelum proses logout SSO dijalankan.

![Login Mahasiswa Sebelum Logout SSO](assets/SS_78_Login_Mahasiswa1_Sebelum_Uji_Logout_SSO.png)

_Gambar 4.20 Kondisi Login Pengguna Sebelum Pengujian Logout SSO_

**2. Pengujian Logout SSO**

Pengujian logout SSO dilakukan dengan memilih fitur **Logout SSO** pada aplikasi Flask.

Berbeda dengan logout aplikasi biasa yang hanya menghapus sesi lokal Flask, logout SSO juga mengarahkan pengguna ke endpoint logout Keycloak untuk mengakhiri sesi Single Sign-On.

Setelah proses tersebut dijalankan, browser diarahkan kembali ke aplikasi Flask melalui alamat callback logout yang telah dikonfigurasi.

![Pengujian Logout SSO](assets/SS_79_Uji_Logout_SSO_Berhasil.png)

_Gambar 4.21 Proses Pengujian Logout SSO_

**3. Verifikasi Sesi Keycloak Setelah Logout**

Setelah logout SSO dilakukan, dilakukan pemeriksaan terhadap kondisi sesi autentikasi Keycloak.

Berdasarkan pengujian, pengguna diarahkan kembali ke halaman login Keycloak ketika mencoba melakukan login kembali. Kondisi tersebut menunjukkan bahwa sesi SSO sebelumnya telah diakhiri sehingga pengguna perlu melakukan autentikasi kembali.

![Verifikasi Sesi Keycloak](assets/SS_80_Verifikasi_Sesi_SSO_Keycloak_Setelah_Logout.png)

_Gambar 4.22 Verifikasi Sesi SSO Keycloak Setelah Logout_

**4. Analisis Hasil Pengujian**

Berdasarkan hasil pengujian, mekanisme logout SSO berhasil dijalankan. Aplikasi menghapus sesi lokal dan mengarahkan pengguna ke proses logout Keycloak.

Ketika pengguna mencoba melakukan login kembali, Keycloak menampilkan halaman autentikasi. Hal ini menjadi indikasi bahwa sesi SSO sebelumnya telah berakhir.

Pengujian ini menunjukkan bahwa aplikasi telah mengintegrasikan mekanisme logout dengan penyedia identitas Keycloak, bukan hanya menghapus sesi pada sisi aplikasi Flask.

Perlu diperhatikan bahwa pengujian ini berfokus pada pengakhiran sesi aplikasi dan sesi SSO. Pengujian tersebut tidak secara langsung membuktikan bahwa seluruh access token yang pernah diterbitkan telah dicabut.

**5. Pemeriksaan Kondisi Layanan**

Selain pengujian logout, kondisi layanan Docker Compose juga perlu diperiksa untuk memastikan layanan pendukung praktikum tetap berjalan.

Pemeriksaan dapat dilakukan menggunakan perintah berikut:

```bash
docker compose ps
```

Perintah tersebut digunakan untuk melihat status container aplikasi Flask, PostgreSQL, dan Keycloak.

Pemeriksaan ini membantu memastikan bahwa proses pengujian autentikasi dan logout tidak menyebabkan layanan utama berhenti secara tidak terduga.

### 4.9 Validasi Akhir dan Pengumpulan Evidence

Tahap validasi akhir dilakukan untuk memastikan bahwa seluruh komponen praktikum DevSecOps Bab 9 telah dikonfigurasi dan berjalan sesuai dengan tujuan praktikum.

Validasi dilakukan menggunakan script yang tersedia pada direktori `scripts/`, serta pemeriksaan kondisi container dan konfigurasi keamanan aplikasi.

**1. Menjalankan Validasi Akhir**

Validasi akhir dilakukan menggunakan perintah berikut:

```bash
./scripts/validate-lab.sh
```

Script tersebut digunakan untuk memeriksa beberapa aspek, antara lain:

1. Keberadaan file dan direktori yang dibutuhkan.
2. Permission file `.env`.
3. Validitas konfigurasi Docker Compose.
4. Validitas sintaks program Python.
5. Penggunaan user non-root pada container aplikasi.
6. Ketersediaan dependensi Flask, Authlib, Gunicorn, dan Requests.

Berdasarkan hasil validasi yang telah dilakukan, seluruh pemeriksaan statis dinyatakan berhasil atau **PASS**.

**2. Pemeriksaan Status Container**

Pemeriksaan status layanan dilakukan menggunakan perintah:

```bash
docker compose ps
```

Hasil pemeriksaan menunjukkan bahwa layanan PostgreSQL dan aplikasi Flask berada dalam kondisi sehat (*healthy*), sedangkan Keycloak berada dalam kondisi berjalan (*running*).

Pemeriksaan ini bertujuan memastikan bahwa komponen utama sistem dapat dijalankan secara bersamaan.

**3. Pemeriksaan Endpoint Kesehatan Aplikasi**

Pemeriksaan endpoint kesehatan aplikasi Flask dilakukan menggunakan perintah:

```bash
curl -i http://127.0.0.1:5000/health
```

Aplikasi memberikan respons:

```json
{
  "status": "UP"
}
```

Respons tersebut menunjukkan bahwa endpoint kesehatan aplikasi dapat diakses dan memberikan status layanan aktif.

**4. Pemeriksaan Keamanan Container**

Pemeriksaan konfigurasi keamanan container dilakukan menggunakan perintah:

```bash
docker inspect devsecops-bab09-app-1
```

Berdasarkan hasil pemeriksaan, aplikasi dijalankan menggunakan user non-root dengan UID dan GID `10001:10001`.

Selain itu, konfigurasi container menunjukkan penerapan beberapa pembatasan keamanan, yaitu:

- `ReadonlyRootfs=true`, untuk membatasi penulisan pada root filesystem.
- `Memory=268435456`, untuk membatasi penggunaan memori sebesar 256 MiB.
- `NanoCPUs=500000000`, untuk membatasi penggunaan CPU sebesar 0,5 core.
- `PidsLimit=100`, untuk membatasi jumlah proses container.

Permission file `.env` juga telah diperiksa dan menunjukkan nilai `600`, sehingga akses file konfigurasi rahasia dibatasi kepada pemilik file.

**5. Hasil Validasi Akhir**

Berdasarkan pemeriksaan yang telah dilakukan, diperoleh hasil bahwa konfigurasi praktikum telah memenuhi pemeriksaan statis dan layanan utama dapat berjalan sesuai dengan konfigurasi yang diterapkan.

Hasil pengujian negative testing juga menunjukkan empat skenario pengujian otomatis berhasil dengan status PASS dan tidak ditemukan pengujian yang gagal.

Dokumentasi hasil validasi akhir ditampilkan pada gambar berikut.

![Validasi Akhir Statis](assets/SS_81_Validasi_Akhir_Statis_Bab09.png)

_Gambar 4.23 Hasil Validasi Akhir Statis Praktikum Bab 9_

![Negative Test Akhir](assets/SS_82_Negative_Test_Akhir_Bab09.png)

_Gambar 4.24 Hasil Negative Testing Akhir Praktikum Bab 9_

**6. Pengumpulan Evidence**

Seluruh bukti praktikum dikumpulkan dalam bentuk screenshot dan disimpan pada direktori `assets` di repository GitHub.

Evidence digunakan untuk menunjukkan proses konfigurasi, implementasi, serta hasil pengujian yang telah dilakukan selama praktikum.

Dalam pengumpulan evidence, informasi sensitif seperti password, client secret, access token, refresh token, dan session cookie tidak boleh ditampilkan atau disertakan dalam laporan.

Dengan adanya dokumentasi tersebut, proses pelaksanaan praktikum dapat ditelusuri dan hasil pengujian dapat diperiksa kembali.

### 4.10 Analisis Keamanan dan Threat Mitigation

Pada praktikum ini dilakukan analisis terhadap beberapa potensi ancaman keamanan yang berkaitan dengan proses autentikasi, otorisasi, dan pengelolaan sesi pengguna. Analisis dilakukan untuk memahami bagaimana mekanisme keamanan yang diterapkan dapat mengurangi risiko serangan terhadap aplikasi.

Beberapa ancaman dan mekanisme mitigasi yang diterapkan adalah sebagai berikut.

**1. Interception Authorization Code**

Authorization code yang digunakan dalam Authorization Code Flow berpotensi disadap ketika proses autentikasi berlangsung.

Mitigasi yang diterapkan adalah menggunakan **Proof Key for Code Exchange (PKCE)** dengan metode `S256`. Mekanisme ini mengharuskan aplikasi mengirimkan `code_verifier` yang sesuai ketika menukarkan authorization code dengan token.

Dengan demikian, pihak yang hanya memperoleh authorization code tidak dapat langsung menggunakannya tanpa memiliki `code_verifier` yang sesuai.

**2. Redirect URI Manipulation**

Penyerang dapat mencoba mengarahkan hasil autentikasi ke alamat yang tidak sah untuk memperoleh informasi autentikasi.

Mitigasi dilakukan dengan mengonfigurasi redirect URI secara spesifik pada client Keycloak. Aplikasi hanya menggunakan alamat callback yang telah ditentukan, yaitu:

```text
http://localhost:5000/callback
```

Konfigurasi ini membatasi pengalihan hasil autentikasi ke alamat yang telah diizinkan.

**3. Cross-Site Request Forgery (CSRF) pada Callback**

Permintaan callback autentikasi yang tidak valid dapat dimanfaatkan untuk mencoba mengganggu alur autentikasi pengguna.

Mitigasi dilakukan dengan menggunakan parameter `state`. Aplikasi memeriksa kesesuaian nilai state yang dikirimkan pada proses autentikasi dengan nilai yang diterima ketika callback diproses.

Pengujian menggunakan state palsu menunjukkan bahwa callback yang tidak sesuai ditolak oleh aplikasi.

**4. ID Token Injection dan Replay**

ID token yang tidak valid atau tidak ditujukan untuk sesi autentikasi yang sedang berlangsung dapat menimbulkan risiko penyalahgunaan identitas pengguna.

Mitigasi dilakukan dengan menggunakan mekanisme `nonce` pada OpenID Connect. Nilai nonce digunakan untuk menghubungkan ID token dengan permintaan autentikasi yang sebelumnya dibuat oleh aplikasi.

Authlib juga digunakan untuk melakukan validasi terhadap ID token, termasuk pemeriksaan signature, issuer, audience, dan masa berlaku token.

**5. Token Leakage**

Token autentikasi yang terekspos melalui URL berpotensi disalahgunakan oleh pihak lain.

Mitigasi dilakukan dengan menggunakan Authorization Code Flow dan menonaktifkan Implicit Flow pada konfigurasi client Keycloak. Dengan demikian, token tidak dikirimkan langsung melalui URL sebagai bagian dari alur autentikasi.

**6. Password Exposure melalui Direct Access Grant**

Penggunaan password pengguna secara langsung oleh aplikasi untuk memperoleh token dapat meningkatkan risiko paparan kredensial.

Mitigasi dilakukan dengan menonaktifkan fitur Direct Access Grants pada konfigurasi client Keycloak. Proses autentikasi pengguna dilakukan melalui halaman login Keycloak menggunakan Authorization Code Flow.

**7. Brute Force Attack**

Penyerang dapat mencoba melakukan autentikasi secara berulang menggunakan kombinasi username dan password yang berbeda.

Mitigasi dilakukan dengan mengaktifkan fitur Brute Force Detection pada Keycloak. Fitur ini membantu membatasi percobaan login yang mencurigakan.

**8. Penyalahgunaan Hak Akses**

Pengguna dapat mencoba mengakses halaman yang tidak sesuai dengan hak akses yang dimilikinya.

Mitigasi dilakukan dengan menerapkan Role-Based Access Control (RBAC). Pengguna dengan role `viewer` hanya memperoleh akses ke halaman viewer, sedangkan pengguna dengan role `admin` memperoleh akses tambahan ke halaman admin.

### Tabel Analisis Ancaman dan Mitigasi

| No. | Ancaman Keamanan | Mekanisme Mitigasi |
|---|---|---|
| 1. | Interception Authorization Code | PKCE S256 |
| 2. | Redirect URI Manipulation | Exact Redirect URI |
| 3. | CSRF pada Callback | Parameter State |
| 4. | ID Token Injection dan Replay | Nonce dan Validasi ID Token |
| 5. | Token Leakage | Authorization Code Flow dan Implicit Flow dinonaktifkan |
| 6. | Password Exposure | Direct Access Grants dinonaktifkan |
| 7. | Brute Force Attack | Brute Force Detection |
| 8. | Penyalahgunaan Hak Akses | Role-Based Access Control (RBAC) |

**Analisis Keseluruhan**

Berdasarkan analisis tersebut, penerapan Keycloak sebagai Identity Provider dan integrasi OpenID Connect pada aplikasi Flask memberikan beberapa lapisan perlindungan terhadap ancaman keamanan.

PKCE, state, dan nonce memiliki fungsi yang berbeda dan saling melengkapi. PKCE melindungi pertukaran authorization code, state membantu melindungi callback dari permintaan yang tidak sesuai, sedangkan nonce menghubungkan ID token dengan permintaan autentikasi yang benar.

Selain itu, konfigurasi client Keycloak dan penerapan RBAC membantu membatasi alur autentikasi serta hak akses pengguna.

Mekanisme tersebut merupakan langkah mitigasi terhadap ancaman yang dibahas dalam praktikum. Namun, keberadaan konfigurasi keamanan tidak berarti seluruh kemungkinan serangan telah diuji atau sistem sepenuhnya bebas dari kerentanan.

## 5. TROUBLESHOOTING DAN ANALISIS HASIL

Selama pelaksanaan praktikum Bab 9, terdapat beberapa kendala yang ditemukan pada proses pembangunan dan menjalankan aplikasi Flask di dalam Docker. Kendala tersebut diketahui melalui pemeriksaan status container dan analisis log aplikasi.

Proses troubleshooting dilakukan dengan mengidentifikasi pesan kesalahan, memeriksa konfigurasi yang berkaitan, melakukan perbaikan, kemudian menjalankan kembali aplikasi untuk memastikan bahwa masalah telah terselesaikan.

### 5.1 Kendala Dependency Requests Tidak Ditemukan

**Permasalahan**

Pada saat aplikasi Flask dijalankan menggunakan Docker Compose, container aplikasi mengalami kondisi restart berulang. Setelah dilakukan pemeriksaan log, ditemukan pesan kesalahan:

```text
ModuleNotFoundError: No module named 'requests'
```

Kesalahan tersebut terjadi karena aplikasi membutuhkan modul `requests`, tetapi dependency tersebut belum tersedia pada lingkungan Python di dalam container.

**Proses Diagnosis**

Pemeriksaan dilakukan menggunakan perintah berikut:

```bash
docker compose ps
docker compose logs --tail=80 app
```

Dari hasil pemeriksaan log diketahui bahwa proses Gunicorn gagal menjalankan aplikasi karena modul `requests` tidak ditemukan.

**Bukti Pengujian**

![Status Container Saat Terjadi Kendala](assets/SS_15_Status_Container_Bab09.png)

_Gambar 5.1 Status Container Aplikasi Saat Mengalami Kendala_

**Tindakan Perbaikan**

Dilakukan pemeriksaan terhadap file `requirements.txt` dan konfigurasi pembangunan image aplikasi. Dependency yang dibutuhkan kemudian disesuaikan agar modul `requests` tersedia pada lingkungan aplikasi.

Setelah perbaikan dilakukan, image aplikasi dibangun kembali agar perubahan dependency diterapkan pada image yang digunakan.

**Bukti Perbaikan**

![Perbaikan Dependency Requests](assets/SS_16_Perbaikan_Dependensi_Requests.png)

_Gambar 5.2 Perbaikan Dependency Requests pada Aplikasi Flask_

### 5.2 Kendala Read-Only Filesystem pada Direktori Home Gunicorn

**Permasalahan**

Selain masalah dependency, ditemukan kesalahan lain pada log aplikasi, yaitu:

```text
Read-only file system: '/home/appuser'
```

Kesalahan tersebut muncul ketika Gunicorn mencoba melakukan operasi yang membutuhkan akses tulis pada direktori home pengguna aplikasi, sedangkan container dikonfigurasi menggunakan read-only root filesystem.

Konfigurasi read-only tersebut merupakan bagian dari penerapan hardening container untuk membatasi perubahan file di dalam lingkungan aplikasi.

**Proses Diagnosis**

Pemeriksaan dilakukan melalui log container menggunakan perintah:

```bash
docker compose logs --tail=80 app
```

Dari hasil pemeriksaan diketahui bahwa proses Gunicorn mengalami kegagalan ketika mencoba mengakses direktori `/home/appuser` yang tidak dapat ditulisi.

**Tindakan Perbaikan**

Dilakukan penyesuaian terhadap konfigurasi Dockerfile agar kebutuhan direktori dan proses Gunicorn sesuai dengan pembatasan filesystem yang diterapkan.

Perbaikan dilakukan tanpa menghilangkan prinsip keamanan penggunaan read-only root filesystem. Direktori sementara yang diperlukan aplikasi disediakan menggunakan mekanisme filesystem sementara (`tmpfs`).

**Bukti Perbaikan**

![Perbaikan Dockerfile ReadOnly](assets/SS_17_Perbaikan_Dockerfile_ReadOnly.png)

_Gambar 5.3 Perbaikan Konfigurasi Dockerfile untuk Read-Only Filesystem_

### 5.3 Build Ulang dan Restart Container Setelah Perbaikan

Setelah kedua permasalahan diperbaiki, dilakukan pembangunan ulang image Docker agar perubahan konfigurasi dan dependency dapat diterapkan.

Proses pembangunan ulang dilakukan menggunakan perintah:

```bash
docker compose build app
```

Selanjutnya, container aplikasi dijalankan kembali menggunakan perintah:

```bash
docker compose up -d app
```

Pemeriksaan status container dilakukan menggunakan:

```bash
docker compose ps
```

Tahap ini bertujuan memastikan bahwa image hasil perbaikan dapat digunakan dan aplikasi dapat berjalan kembali tanpa mengalami kesalahan sebelumnya.

**Bukti Pengujian**

![Build Ulang Docker Image](assets/SS_18_Build_Ulang_Docker_Image.png)

_Gambar 5.4 Proses Build Ulang Docker Image Setelah Perbaikan_

![Restart Container Flask](assets/SS_19_Restart_Container_Flask.png)

_Gambar 5.5 Proses Restart Container Aplikasi Flask_

### 5.4 Verifikasi Healthcheck Aplikasi Flask

Setelah container dijalankan kembali, dilakukan pemeriksaan healthcheck untuk memastikan aplikasi Flask dapat memberikan respons sesuai konfigurasi.

Pemeriksaan dilakukan menggunakan perintah:

```bash
docker compose ps
```

Selain itu, endpoint kesehatan aplikasi diperiksa menggunakan perintah:

```bash
curl -i http://127.0.0.1:5000/health
```

Aplikasi memberikan respons:

```json
{
  "status": "UP"
}
```

Hasil tersebut menunjukkan bahwa aplikasi Flask berhasil berjalan dan endpoint kesehatan dapat memberikan respons yang sesuai.

**Bukti Pengujian**

![Verifikasi Healthcheck Flask](assets/SS_20_Verifikasi_Healthcheck_Flask.png)

_Gambar 5.6 Hasil Verifikasi Healthcheck Aplikasi Flask_

### 5.5 Verifikasi Keamanan Read-Only Filesystem dan tmpfs

Setelah aplikasi berhasil berjalan, dilakukan pemeriksaan kembali terhadap konfigurasi hardening container.

Pemeriksaan bertujuan memastikan bahwa perbaikan yang dilakukan tidak menghilangkan pembatasan keamanan pada filesystem container.

Root filesystem tetap dikonfigurasi dalam kondisi read-only, sedangkan direktori sementara yang dibutuhkan aplikasi menggunakan `tmpfs` agar tetap dapat ditulisi.

**Bukti Pengujian**

![Verifikasi ReadOnly RootFilesystem](assets/SS_69_Verifikasi_ReadOnly_RootFilesystem.png)

_Gambar 5.7 Hasil Verifikasi Read-Only Root Filesystem_

![Verifikasi tmpfs Writable](assets/SS_70_Verifikasi_Tmpfs_Writable.png)

_Gambar 5.8 Hasil Verifikasi Direktori tmpfs Writable_

### 5.6 Ringkasan Troubleshooting

Berdasarkan proses troubleshooting yang telah dilakukan, diperoleh ringkasan sebagai berikut.

| No. | Permasalahan | Penyebab | Tindakan Perbaikan | Hasil |
|---|---|---|---|---|
| 1. | Modul `requests` tidak ditemukan | Dependency belum tersedia pada image aplikasi | Menyesuaikan dependency dan membangun ulang image | Aplikasi dapat berjalan |
| 2. | Read-only filesystem pada `/home/appuser` | Konfigurasi direktori tidak sesuai dengan pembatasan filesystem | Menyesuaikan Dockerfile dan konfigurasi direktori sementara | Aplikasi dapat berjalan dengan hardening tetap diterapkan |

### 5.7 Analisis Risiko Keamanan dan Operasional

Berdasarkan kendala yang ditemukan, terdapat beberapa hal yang perlu diperhatikan dalam penerapan aplikasi berbasis container.

1. **Pengelolaan Dependency**

   Dependency aplikasi harus didefinisikan secara lengkap pada `requirements.txt`. Dependency yang tidak tersedia dapat menyebabkan aplikasi gagal dijalankan meskipun proses pembangunan image berhasil.

2. **Konfigurasi Read-Only Filesystem**

   Penggunaan read-only root filesystem dapat meningkatkan keamanan container karena membatasi perubahan file. Namun, aplikasi dan proses server harus dikonfigurasi agar tidak bergantung pada direktori yang tidak dapat ditulisi.

3. **Pemeriksaan Log Container**

   Pemeriksaan log merupakan langkah penting untuk mengetahui penyebab kegagalan layanan. Dengan membaca log, perbaikan dapat dilakukan berdasarkan pesan kesalahan yang ditemukan.

4. **Validasi Setelah Perbaikan**

   Setelah melakukan perubahan konfigurasi, perlu dilakukan pembangunan ulang image, pemeriksaan status container, serta pengujian endpoint kesehatan untuk memastikan aplikasi kembali berjalan dengan baik.

### 5.8 Rekomendasi Perbaikan untuk Lingkungan Produksi

Apabila implementasi praktikum dikembangkan menuju lingkungan produksi, beberapa rekomendasi yang dapat diterapkan adalah:

1. Mengelola dependency aplikasi secara konsisten dan melakukan pemeriksaan terhadap versi paket yang digunakan.
2. Menggunakan secret manager untuk menyimpan credential dan secret aplikasi.
3. Menerapkan HTTPS melalui reverse proxy dengan sertifikat TLS yang valid.
4. Menggunakan backup database secara berkala serta melakukan pengujian pemulihan data.
5. Menerapkan monitoring dan centralized logging untuk membantu mendeteksi gangguan layanan.
6. Menggunakan konfigurasi Keycloak production mode, bukan mode development yang digunakan pada praktikum lokal.

Berdasarkan hasil troubleshooting, dapat disimpulkan bahwa pemeriksaan log, validasi konfigurasi, dan pengujian ulang merupakan tahapan penting dalam menjaga keandalan serta keamanan aplikasi berbasis container.

## 6. EVALUASI DAN LATIHAN MANDIRI

Bagian evaluasi dan latihan mandiri bertujuan untuk mengukur pemahaman terhadap konsep Identity and Access Management (IAM), autentikasi, otorisasi, OpenID Connect, JSON Web Token, Single Sign-On, serta pengelolaan sesi pengguna.

### 6.1 Evaluasi

**1. Apa perbedaan autentikasi dan otorisasi?**

Autentikasi merupakan proses untuk memastikan identitas pengguna yang sedang mengakses aplikasi, misalnya melalui username dan password. Sementara itu, otorisasi merupakan proses menentukan hak akses pengguna terhadap fitur atau resource tertentu berdasarkan identitas dan role yang dimiliki.

Pada praktikum Bab 9, Keycloak digunakan untuk melakukan autentikasi pengguna, sedangkan aplikasi Flask menerapkan otorisasi melalui Role-Based Access Control (RBAC).

**2. Mengapa Authorization Code Flow lebih aman daripada meminta password langsung ke aplikasi?**

Authorization Code Flow lebih aman karena pengguna memasukkan password melalui halaman login Identity Provider, yaitu Keycloak, bukan langsung melalui aplikasi Flask.

Aplikasi hanya menerima authorization code yang kemudian ditukarkan dengan token melalui komunikasi dengan Keycloak. Dengan demikian, aplikasi tidak perlu menerima atau menyimpan password pengguna secara langsung.

Penggunaan PKCE S256 juga memberikan perlindungan tambahan terhadap penyalahgunaan authorization code.

**3. Apa yang harus dicek ketika memvalidasi JWT?**

Beberapa hal yang harus diperiksa ketika melakukan validasi JWT adalah:

- **Signature:** memastikan token benar-benar ditandatangani oleh pihak penerbit yang sah.
- **Issuer (`iss`):** memastikan token diterbitkan oleh Identity Provider yang benar.
- **Audience (`aud`):** memastikan token ditujukan kepada aplikasi yang sesuai.
- **Expiration (`exp`):** memastikan token belum melewati masa berlakunya.
- **Not Before (`nbf`):** memastikan token sudah dapat digunakan.
- **Algorithm:** memastikan algoritma tanda tangan sesuai dengan kebijakan keamanan aplikasi.
- **Nonce:** memastikan nonce pada ID token sesuai dengan permintaan autentikasi yang sedang berlangsung.

Validasi tersebut diperlukan agar aplikasi tidak hanya membaca isi token, tetapi juga memastikan keaslian dan kesesuaiannya sebelum memberikan akses.

**4. Bagaimana SSO mengurangi beban pengguna tetapi juga menambah risiko konsentrasi identitas?**

Single Sign-On (SSO) memungkinkan pengguna melakukan autentikasi melalui satu Identity Provider untuk mengakses beberapa aplikasi yang terintegrasi. Hal ini mengurangi kebutuhan pengguna untuk melakukan login berulang kali dan mengelola banyak password.

Namun, SSO juga menimbulkan risiko konsentrasi identitas karena Identity Provider menjadi komponen utama dalam proses autentikasi. Apabila akun atau layanan Identity Provider berhasil disalahgunakan, beberapa aplikasi yang terhubung berpotensi ikut terdampak.

Oleh karena itu, diperlukan perlindungan tambahan seperti Multi-Factor Authentication (MFA), proteksi brute force, pengelolaan sesi, dan pembatasan hak akses.

**5. Apa strategi logout yang benar pada aplikasi berbasis token?**

Strategi logout pada aplikasi berbasis token harus memperhatikan beberapa lapisan, yaitu sesi aplikasi, sesi Single Sign-On, dan masa berlaku atau pencabutan token.

Pada praktikum Bab 9, mekanisme Logout SSO dilakukan dengan menghapus sesi lokal Flask dan mengarahkan pengguna ke endpoint logout Keycloak untuk mengakhiri sesi SSO.

Perlu diperhatikan bahwa menghapus sesi aplikasi atau mengakhiri sesi SSO tidak secara otomatis mencabut seluruh access token yang telah diterbitkan. Token yang masih berlaku dapat tetap digunakan sampai kedaluwarsa, kecuali terdapat mekanisme pencabutan atau validasi tambahan yang diterapkan.

### 6.2 Kesimpulan Evaluasi

Berdasarkan hasil evaluasi, dapat dipahami bahwa autentikasi dan otorisasi merupakan dua proses yang berbeda tetapi saling berkaitan dalam sistem keamanan aplikasi.

Authorization Code Flow dengan PKCE membantu melindungi proses autentikasi, sedangkan validasi JWT memastikan identitas dan informasi token dapat dipercaya. Penerapan SSO mempermudah pengguna dalam mengakses aplikasi, tetapi tetap membutuhkan perlindungan terhadap Identity Provider dan pengelolaan sesi.

Selain itu, mekanisme logout harus mempertimbangkan sesi lokal, sesi SSO, serta masa berlaku token agar pengakhiran akses dapat dilakukan dengan tepat.

## 7. THREAT STATEMENT

Pada praktikum Bab 9, sistem yang dibangun terdiri atas aplikasi Flask sebagai Relying Party (RP), Keycloak sebagai Identity Provider (IdP), serta PostgreSQL sebagai penyimpanan data Keycloak.

Sistem tersebut memiliki beberapa aset penting yang perlu dilindungi, yaitu identitas pengguna, password, authorization code, ID token, access token, sesi autentikasi, konfigurasi client, serta informasi hak akses pengguna.

Apabila mekanisme autentikasi dan otorisasi tidak diterapkan dengan benar, sistem berpotensi mengalami penyalahgunaan identitas, pencurian token, pemalsuan permintaan autentikasi, maupun akses terhadap resource yang tidak sesuai dengan hak pengguna.

### 7.1 Identifikasi Aset yang Dilindungi

Aset yang perlu dilindungi dalam implementasi praktikum meliputi:

1. **Identitas Pengguna:** Informasi username dan identitas pengguna yang dikelola oleh Keycloak.
2. **Credential Pengguna:** Password yang digunakan untuk melakukan autentikasi.
3. **Authorization Code:** Kode sementara yang digunakan dalam Authorization Code Flow.
4. **Token OIDC:** ID token, access token, dan refresh token yang berkaitan dengan proses autentikasi dan akses resource.
5. **Sesi Aplikasi:** Informasi sesi login yang dikelola oleh aplikasi Flask.
6. **Konfigurasi Client:** Client ID, client secret, redirect URI, dan konfigurasi PKCE.
7. **Hak Akses Pengguna:** Role `viewer` dan `admin` yang menentukan akses terhadap endpoint aplikasi.

### 7.2 Identifikasi Ancaman dan Mitigasi

| No. | Ancaman | Dampak Potensial | Mekanisme Mitigasi |
|---|---|---|---|
| 1. | Pencurian Authorization Code | Pihak lain mencoba menggunakan kode autentikasi yang diperoleh | PKCE S256 |
| 2. | Manipulasi Redirect URI | Authorization code dialihkan ke alamat tidak sah | Exact Redirect URI tanpa wildcard |
| 3. | CSRF pada Callback | Permintaan callback palsu atau tidak sesuai | Validasi parameter `state` |
| 4. | ID Token Injection atau Replay | Penggunaan ID token yang tidak sesuai dengan proses login | Validasi `nonce` dan ID token |
| 5. | Kebocoran Token melalui URL | Token berpotensi terekspos melalui URL | Menonaktifkan Implicit Flow |
| 6. | Penyalahgunaan Password Grant | Aplikasi menerima dan memproses password pengguna secara langsung | Menonaktifkan Direct Access Grants |
| 7. | Brute Force Attack | Percobaan login menggunakan password secara berulang | Brute Force Detection pada Keycloak |
| 8. | Penyalahgunaan Hak Akses | Pengguna mengakses endpoint di luar kewenangannya | Role-Based Access Control (RBAC) |

### 7.3 Analisis Dampak Ancaman

Berdasarkan identifikasi tersebut, ancaman terhadap sistem dapat memengaruhi kerahasiaan identitas pengguna, integritas proses autentikasi, serta pembatasan hak akses aplikasi.

Pencurian authorization code dan manipulasi redirect URI dapat mengganggu keamanan alur autentikasi. Sementara itu, callback palsu dan penyalahgunaan ID token dapat mengancam keabsahan identitas yang diterima aplikasi.

Di sisi lain, kebocoran token dan serangan brute force dapat meningkatkan risiko penyalahgunaan akun. Kesalahan penerapan RBAC juga dapat menyebabkan pengguna memperoleh akses terhadap endpoint yang seharusnya dibatasi.

Oleh karena itu, setiap ancaman memerlukan mekanisme mitigasi yang sesuai dan tidak dapat hanya mengandalkan satu kontrol keamanan.

### 7.4 Batasan Keamanan Lingkungan Praktikum

Implementasi Bab 9 menggunakan konfigurasi Keycloak dalam mode development dengan HTTP pada lingkungan lokal. Konfigurasi tersebut ditujukan untuk kebutuhan pembelajaran dan pengujian pada satu komputer, sehingga tidak dapat langsung digunakan sebagai konfigurasi produksi.

Apabila sistem dikembangkan menuju lingkungan produksi, diperlukan penerapan HTTPS menggunakan TLS, konfigurasi hostname yang tervalidasi, pengelolaan secret menggunakan secret manager, backup database, monitoring, serta pengaturan ketersediaan layanan.

Dengan demikian, threat statement ini menjadi dasar untuk memahami risiko keamanan yang mungkin terjadi serta kontrol yang diterapkan selama pelaksanaan praktikum.

## 8. Analisis

Berdasarkan praktikum yang telah dilakukan, implementasi Identity and Access Management (IAM) menggunakan Keycloak berhasil mengintegrasikan autentikasi OpenID Connect (OIDC), mekanisme Proof Key for Code Exchange (PKCE), serta Role-Based Access Control (RBAC) pada aplikasi Flask. Implementasi ini menunjukkan bahwa pengelolaan identitas pengguna dan pembatasan akses dapat dilakukan secara terpusat melalui Keycloak.

### 8.1 Analisis Implementasi IAM dan OIDC

Keycloak digunakan sebagai Identity Provider (IdP) yang bertanggung jawab dalam mengelola identitas pengguna, proses autentikasi, client, serta role. Aplikasi Flask berperan sebagai layanan yang memanfaatkan protokol OpenID Connect untuk melakukan proses login dan memperoleh informasi identitas pengguna.

Dengan pendekatan tersebut, aplikasi tidak perlu mengelola proses autentikasi secara mandiri. Pengguna diarahkan ke Keycloak untuk melakukan login, kemudian dikembalikan ke aplikasi melalui redirect URI yang telah dikonfigurasi.

Konfigurasi ini membantu memusatkan pengelolaan identitas dan mengurangi kebutuhan aplikasi untuk menangani kredensial pengguna secara langsung.

### 8.2 Analisis Keamanan OIDC dan PKCE

Implementasi OIDC menggunakan Authorization Code Flow dengan mekanisme PKCE metode S256. PKCE berfungsi melindungi proses pertukaran authorization code agar tidak mudah disalahgunakan apabila kode tersebut berhasil diperoleh pihak yang tidak berwenang.

Selain itu, parameter state digunakan untuk membantu memvalidasi kesesuaian permintaan autentikasi dan callback. Pengujian menggunakan state palsu menghasilkan respons HTTP 400 dengan pesan `oidc_request_rejected`. Hasil tersebut menunjukkan bahwa callback dengan state yang tidak sesuai ditolak oleh aplikasi.

![Pengujian penolakan state palsu](assets/SS_77_Uji_Negatif_State_Palsu_Ditolak.png)

_Gambar 8.1 Pengujian penolakan callback menggunakan state palsu._

### 8.3 Analisis Penerapan Role-Based Access Control (RBAC)

RBAC diterapkan dengan membedakan hak akses pengguna berdasarkan role yang dimiliki. Dalam praktikum ini terdapat role `viewer` dan `admin`.

Role `viewer` digunakan untuk mengakses halaman yang diperuntukkan bagi pengguna biasa, sedangkan role `admin` digunakan untuk mengakses halaman administratif. Dengan pembagian tersebut, pengguna hanya dapat mengakses sumber daya sesuai dengan kewenangannya.

Secara konseptual, hasil akses yang diharapkan adalah sebagai berikut:

| Kondisi Pengguna | Akses `/viewer` | Akses `/admin` |
|---|---|---|
| Belum login | HTTP 302 | HTTP 302 |
| `mahasiswa1` (viewer) | HTTP 200 | HTTP 403 |
| `adminlab` (viewer dan admin) | HTTP 200 | HTTP 200 |

Pengguna yang belum login diarahkan ke proses autentikasi. Pengguna dengan role `viewer` tidak memperoleh izin untuk mengakses halaman administrator. Sementara itu, pengguna yang memiliki role `admin` dapat mengakses halaman yang membutuhkan hak administratif.

Matriks tersebut merupakan acuan perilaku akses RBAC. Hasil pengujian positif untuk setiap pengguna perlu didukung oleh screenshot pengujian masing-masing agar seluruh skenario dapat dinyatakan telah terverifikasi.

### 8.4 Analisis Negative Testing

Pengujian negatif dilakukan untuk memastikan aplikasi menolak permintaan yang tidak memenuhi persyaratan autentikasi dan keamanan. Pengujian otomatis melalui `scripts/negative-tests.sh` memperoleh hasil **4 PASS dan 0 FAIL**.

Skenario yang diuji meliputi:

1. Pengguna tanpa sesi mencoba mengakses halaman `/viewer` dan memperoleh HTTP 302.
2. Pengguna tanpa sesi mencoba mengakses halaman `/admin` dan memperoleh HTTP 302.
3. Penggunaan redirect URI yang tidak valid ditolak dengan HTTP 400.
4. Permintaan autentikasi tanpa mekanisme PKCE ditolak.

Hasil tersebut menunjukkan bahwa aplikasi telah menerapkan pemeriksaan awal terhadap sesi pengguna, redirect URI, dan persyaratan PKCE. Dengan demikian, permintaan yang tidak memenuhi ketentuan tidak langsung diberikan akses ke halaman aplikasi.

![Hasil negative testing otomatis](assets/SS_76_Negative_Test_Otomatis_Bab09.png)

_Gambar 8.2 Hasil pengujian negatif otomatis pada aplikasi._

Pengujian tambahan menggunakan state palsu juga menghasilkan penolakan dengan HTTP 400. Hal ini memperkuat hasil pengujian bahwa callback autentikasi tidak menerima parameter state yang tidak sesuai.

![Pengujian state palsu](assets/SS_77_Uji_Negatif_State_Palsu_Ditolak.png)

_Gambar 8.3 Hasil pengujian callback dengan state palsu._

### 8.5 Analisis Logout SSO

Pengujian logout dilakukan untuk memastikan bahwa proses keluar dari aplikasi juga melibatkan sesi Single Sign-On (SSO) pada Keycloak.

Pengujian diawali dengan login menggunakan akun `mahasiswa1`. Setelah berhasil masuk ke aplikasi, pengguna menjalankan proses Logout SSO. Aplikasi kemudian mengakhiri sesi lokal dan mengarahkan pengguna kembali ke halaman aplikasi dalam kondisi belum login.

Selanjutnya, dilakukan pemeriksaan terhadap sesi SSO Keycloak. Ketika pengguna mencoba melakukan login kembali, aplikasi mengarahkan pengguna ke halaman login Keycloak. Hasil ini menunjukkan bahwa sesi SSO sebelumnya telah berakhir berdasarkan alur pengujian yang dilakukan.

![Kondisi sebelum logout SSO](assets/SS_78_Login_Mahasiswa1_Sebelum_Uji_Logout_SSO.png)

_Gambar 8.4 Kondisi pengguna setelah berhasil login sebelum pengujian logout SSO._

![Proses logout SSO](assets/SS_79_Uji_Logout_SSO_Berhasil.png)

_Gambar 8.5 Hasil pengujian proses logout SSO._

![Verifikasi sesi SSO](assets/SS_80_Verifikasi_Sesi_SSO_Keycloak_Setelah_Logout.png)

_Gambar 8.6 Verifikasi kondisi sesi SSO Keycloak setelah logout._

Pengujian ini membuktikan alur pengakhiran sesi yang diamati selama praktikum. Namun, pengujian tersebut tidak secara langsung membuktikan bahwa seluruh access token telah dicabut atau tidak dapat digunakan kembali.

### 8.6 Analisis Container Hardening

Selain pengamanan autentikasi dan otorisasi, praktikum juga menerapkan container hardening untuk mengurangi risiko keamanan pada lingkungan aplikasi.

Konfigurasi keamanan yang diterapkan meliputi:

1. Aplikasi dijalankan menggunakan user non-root dengan UID dan GID `10001:10001`.
2. Root filesystem container dibuat dalam kondisi read-only.
3. Direktori sementara menggunakan mekanisme `tmpfs` agar kebutuhan penulisan sementara tetap dapat dipenuhi.
4. Seluruh Linux capabilities dihapus menggunakan `cap_drop: ALL`.
5. Opsi `no-new-privileges` diterapkan untuk mencegah proses memperoleh hak istimewa tambahan.
6. Batas penggunaan sumber daya container ditentukan melalui konfigurasi CPU, memori, dan jumlah proses.

Hasil validasi menunjukkan bahwa aplikasi berjalan menggunakan user `10001:10001`, konfigurasi `ReadonlyRootfs` bernilai `true`, batas memori sebesar 268435456 byte, batas CPU sebesar 500000000 NanoCPUs, serta `PidsLimit` sebesar 100.

Pengujian juga menunjukkan bahwa root filesystem tidak dapat ditulisi, sedangkan direktori sementara yang menggunakan `tmpfs` tetap dapat digunakan untuk kebutuhan penulisan sementara.

![Verifikasi read-only root filesystem](assets/SS_69_Verifikasi_ReadOnly_RootFilesystem.png)

_Gambar 8.7 Verifikasi konfigurasi read-only root filesystem._

![Verifikasi tmpfs writable](assets/SS_70_Verifikasi_Tmpfs_Writable.png)

_Gambar 8.8 Verifikasi direktori tmpfs yang tetap dapat ditulisi._

### 8.7 Analisis Validasi Akhir

Validasi akhir dilakukan untuk memastikan konfigurasi dan layanan praktikum telah berjalan sesuai dengan kebutuhan. Pemeriksaan mencakup validasi statis, status container, endpoint kesehatan aplikasi, permission file environment, serta konfigurasi keamanan container.

Hasil validasi menunjukkan bahwa pemeriksaan statis berhasil dijalankan. Aplikasi Flask dan PostgreSQL berada dalam kondisi sehat, sedangkan Keycloak berada dalam kondisi berjalan.

Pengujian negative testing juga memperoleh hasil empat skenario PASS dan tidak ditemukan pengujian yang gagal.

![Validasi akhir Bab 9](assets/SS_81_Validasi_Akhir_Statis_Bab09.png)

_Gambar 8.9 Hasil validasi akhir konfigurasi dan layanan Bab 9._

![Negative testing akhir](assets/SS_82_Negative_Test_Akhir_Bab09.png)

_Gambar 8.10 Hasil pengujian negatif akhir Bab 9._

### 8.8 Analisis Troubleshooting

Selama proses implementasi, ditemukan kendala pada dependensi aplikasi dan konfigurasi filesystem container.

Kendala pertama adalah modul `requests` yang belum tersedia pada lingkungan Python di dalam container. Kendala kedua adalah proses Gunicorn yang mencoba mengakses direktori home pada root filesystem yang dikonfigurasi read-only.

Perbaikan dilakukan dengan melengkapi dependensi aplikasi dan menyesuaikan konfigurasi Dockerfile agar kebutuhan direktori sementara dapat ditangani tanpa mengubah prinsip penggunaan root filesystem read-only.

Setelah perbaikan dilakukan, image dibangun ulang dan container Flask dijalankan kembali. Pemeriksaan berikutnya menunjukkan bahwa aplikasi telah berhasil berjalan dan healthcheck memberikan status sehat.

![Perbaikan dependensi requests](assets/SS_16_Perbaikan_Dependensi_Requests.png)

_Gambar 8.11 Perbaikan dependensi requests pada aplikasi Flask._

![Perbaikan Dockerfile read-only](assets/SS_17_Perbaikan_Dockerfile_ReadOnly.png)

_Gambar 8.12 Penyesuaian Dockerfile untuk mengatasi kendala read-only filesystem._

![Build ulang Docker image](assets/SS_18_Build_Ulang_Docker_Image.png)

_Gambar 8.13 Proses build ulang Docker image setelah perbaikan._

![Restart container Flask](assets/SS_19_Restart_Container_Flask.png)

_Gambar 8.14 Proses menjalankan kembali container Flask._

![Verifikasi healthcheck Flask](assets/SS_20_Verifikasi_Healthcheck_Flask.png)

_Gambar 8.15 Verifikasi kondisi healthcheck aplikasi Flask setelah perbaikan._

Berdasarkan hasil troubleshooting, kendala yang ditemukan berhasil ditangani tanpa menghilangkan konfigurasi keamanan container yang telah diterapkan.

### 8.9 Kesimpulan Analisis

Berdasarkan keseluruhan hasil praktikum, implementasi IAM menggunakan Keycloak berhasil mengintegrasikan autentikasi OIDC, PKCE S256, dan pengaturan hak akses berbasis RBAC pada aplikasi Flask. Pengujian negatif otomatis memperoleh hasil 4 PASS dan 0 FAIL, pengujian state palsu ditolak, serta proses logout SSO berhasil diamati sesuai alur pengujian.

Dari sisi infrastruktur, container aplikasi telah menerapkan penggunaan user non-root, read-only root filesystem, tmpfs, pembatasan resource, serta pengaturan keamanan lainnya. Kendala dependensi dan direktori runtime juga berhasil diperbaiki sehingga aplikasi dapat berjalan dengan kondisi sehat.

Dengan demikian, praktikum menunjukkan bahwa keamanan aplikasi tidak hanya bergantung pada proses autentikasi, tetapi juga memerlukan pengaturan otorisasi, validasi permintaan, pengelolaan sesi, dan pengamanan lingkungan container.

## 9. Tindak Lanjut

Berdasarkan hasil implementasi dan pengujian pada praktikum Bab 9, terdapat beberapa hal yang dapat dikembangkan untuk meningkatkan keamanan dan keandalan sistem. Tindak lanjut ini berfokus pada penguatan autentikasi, otorisasi, pengelolaan sesi, serta keamanan infrastruktur container.

1. **Penguatan Pengujian OIDC dan PKCE**

   Pengujian dapat dikembangkan dengan menambahkan skenario pengujian terhadap ketidaksesuaian parameter nonce, state, dan authorization code. Hal ini bertujuan memastikan setiap tahapan autentikasi hanya menerima respons yang sesuai dengan permintaan login yang dibuat oleh aplikasi.

2. **Pengujian RBAC Secara Menyeluruh**

   Pengujian hak akses perlu dilakukan terhadap seluruh akun dan role yang telah dikonfigurasi, termasuk akun `mahasiswa1` dan `adminlab`. Setiap akun perlu diuji pada halaman `/viewer` dan `/admin` untuk memastikan pembatasan akses berjalan sesuai dengan hak masing-masing pengguna.

3. **Penguatan Pengelolaan Sesi dan Logout**

   Pengujian logout dapat dikembangkan dengan memeriksa masa berlaku sesi aplikasi, perilaku sesi setelah logout, serta mekanisme pencabutan token apabila diterapkan. Hal ini penting untuk mengurangi risiko penyalahgunaan sesi yang masih aktif.

4. **Peningkatan Keamanan Konfigurasi Keycloak**

   Konfigurasi Keycloak yang digunakan pada praktikum masih ditujukan untuk lingkungan lokal. Untuk penerapan lebih lanjut, diperlukan penggunaan HTTPS, pengelolaan secret yang lebih aman, serta penyesuaian konfigurasi realm dan client sesuai kebutuhan lingkungan produksi.

5. **Peningkatan Keamanan Container**

   Konfigurasi container hardening dapat dikembangkan dengan melakukan pemindaian kerentanan image secara berkala, memperbarui base image dan dependensi, serta mengevaluasi konfigurasi keamanan container agar tetap sesuai dengan kebutuhan aplikasi.

6. **Otomatisasi Validasi Keamanan**

   Script validasi dan negative testing dapat diintegrasikan ke dalam proses CI/CD sehingga pemeriksaan konfigurasi, healthcheck, dan skenario keamanan dapat dijalankan secara otomatis setiap kali terdapat perubahan aplikasi.

Melalui tindak lanjut tersebut, implementasi yang telah dilakukan dapat dikembangkan menjadi sistem autentikasi dan otorisasi yang lebih kuat, terukur, dan siap untuk diterapkan pada lingkungan dengan kebutuhan keamanan yang lebih tinggi.

## 10. Kesimpulan

Berdasarkan praktikum Bab 9 mengenai implementasi Identity and Access Management (IAM), OpenID Connect (OIDC), PKCE, dan Role-Based Access Control (RBAC) menggunakan Keycloak, dapat disimpulkan bahwa:

1. Keycloak berhasil digunakan sebagai Identity Provider untuk mengelola identitas pengguna, autentikasi, client, dan role secara terpusat serta diintegrasikan dengan aplikasi Flask menggunakan protokol OpenID Connect.

2. Mekanisme Authorization Code Flow dengan PKCE metode S256 diterapkan untuk meningkatkan keamanan proses autentikasi. Validasi state juga diterapkan untuk memastikan callback autentikasi sesuai dengan permintaan login yang dibuat.

3. Penerapan Role-Based Access Control memungkinkan pembatasan akses berdasarkan role pengguna, yaitu `viewer` dan `admin`, sehingga hak akses terhadap halaman aplikasi dapat dibedakan sesuai kewenangan masing-masing pengguna.

4. Pengujian keamanan negatif otomatis memperoleh hasil 4 PASS dan 0 FAIL. Pengujian tambahan terhadap state palsu juga menunjukkan bahwa callback yang tidak valid ditolak oleh aplikasi.

5. Pengujian logout SSO menunjukkan bahwa proses pengakhiran sesi dapat dilakukan melalui integrasi aplikasi Flask dan Keycloak sesuai alur yang diterapkan pada praktikum.

6. Pengamanan container diterapkan melalui penggunaan user non-root, read-only root filesystem, tmpfs, penghapusan Linux capabilities, pembatasan resource, dan pengaturan keamanan lainnya.

7. Kendala implementasi berupa dependensi `requests` yang belum tersedia dan penggunaan direktori runtime pada filesystem read-only berhasil diperbaiki sehingga aplikasi Flask dapat berjalan dengan kondisi sehat.

Secara keseluruhan, praktikum ini memberikan pemahaman mengenai pentingnya pengelolaan identitas, autentikasi, otorisasi, validasi keamanan, dan container hardening dalam membangun aplikasi yang lebih aman. Implementasi yang dilakukan menunjukkan bahwa keamanan aplikasi perlu diterapkan secara menyeluruh, baik pada lapisan aplikasi maupun infrastruktur yang menjalankannya.

## 11. Penggunaan AI

Dalam pelaksanaan praktikum dan penyusunan laporan Bab 9, Artificial Intelligence (AI) digunakan sebagai alat bantu untuk mendukung proses pembelajaran dan penyelesaian kendala teknis.

Penggunaan AI meliputi beberapa hal berikut:

1. **Pemahaman Materi**

   AI digunakan untuk membantu memahami konsep Identity and Access Management (IAM), OpenID Connect (OIDC), PKCE, Role-Based Access Control (RBAC), serta penerapan keamanan pada Keycloak dan Docker.

2. **Panduan Implementasi**

   AI digunakan sebagai pendamping dalam memahami tahapan konfigurasi layanan PostgreSQL, Keycloak, dan aplikasi Flask menggunakan Docker Compose.

3. **Troubleshooting**

   AI membantu menganalisis pesan kesalahan selama praktikum, seperti dependensi `requests` yang belum tersedia dan kendala penggunaan direktori pada container dengan root filesystem read-only.

4. **Pengujian dan Validasi**

   AI digunakan untuk membantu memahami hasil pengujian, membaca respons aplikasi, serta menjelaskan hasil validasi autentikasi, otorisasi, negative testing, dan container hardening.

5. **Penyusunan Dokumentasi**

   AI digunakan untuk membantu menyusun narasi laporan, menjelaskan hasil praktikum, dan merapikan dokumentasi agar lebih sistematis dan mudah dipahami.

Seluruh proses implementasi, eksekusi perintah, pemeriksaan hasil, dan pengumpulan bukti praktikum tetap dilakukan secara langsung oleh praktikan. Hasil bantuan AI diperiksa dan disesuaikan kembali dengan kondisi aktual selama praktikum.

Dengan demikian, AI digunakan sebagai alat bantu pembelajaran dan dokumentasi, bukan sebagai pengganti pelaksanaan praktikum maupun verifikasi hasil pengujian.

## 12. Referensi

1. Keycloak. (n.d.). *Running Keycloak in a Container*. https://www.keycloak.org/server/containers
2. Keycloak. (n.d.). *Downloads*. https://www.keycloak.org/downloads
3. Keycloak. (n.d.). *Importing and Exporting Realms*. https://www.keycloak.org/server/importExport
4. Keycloak. (n.d.). *Tracking Instance Status with Health Checks*. https://www.keycloak.org/observability/health
5. Keycloak. (n.d.). *Securing Applications and Services with OpenID Connect*. https://www.keycloak.org/securing-apps/oidc-layers
6. Keycloak. (n.d.). *Server Administration Guide*. https://www.keycloak.org/docs/latest/server_admin/
7. OpenID Foundation. (n.d.). *OpenID Connect Core 1.0 incorporating errata set 2*. https://openid.net/specs/openid-connect-core-1_0.html
8. Internet Engineering Task Force (IETF). (2025). *RFC 9700: Best Current Practice for OAuth 2.0 Security*. https://www.rfc-editor.org/rfc/rfc9700
9. Internet Engineering Task Force (IETF). (2015). *RFC 7636: Proof Key for Code Exchange by OAuth Public Clients*. https://www.rfc-editor.org/rfc/rfc7636
10. Internet Engineering Task Force (IETF). (2013). *RFC 6761: Special-Use Domain Names*. https://www.rfc-editor.org/rfc/rfc6761
11. Authlib. (n.d.). *Web OAuth Clients*. https://docs.authlib.org/en/stable/oauth2/client/web/index.html
12. Docker. (n.d.). *PostgreSQL Official Image*. https://hub.docker.com/_/postgres
13. Python Software Foundation. (n.d.). *Flask*. Python Package Index. https://pypi.org/project/Flask/
14. Authlib. (n.d.). *Authlib*. Python Package Index. https://pypi.org/project/Authlib/
15. Gunicorn. (n.d.). *Gunicorn*. Python Package Index. https://pypi.org/project/gunicorn/
