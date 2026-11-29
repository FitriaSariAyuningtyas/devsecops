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
