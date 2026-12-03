# ADR-001: Penetapan Peran HRD, Panjang PIN 6 Digit, dan Batas Percobaan PIN

- **Status:** Disetujui (Baseline Persiapan M03 & M04)
- **Tanggal:** 2026-12-03
- **Konteks:** Persiapan perancangan wireframe UI (Milestone M03) dan implementasi frontend Flutter (Milestone M04) berdasarkan dokumen spesifikasi M02 (`srs.md`, `stories.md`, `classdiagram.md`, `skenario-2.md`, dan `R4owasp-assessment.md`).

---

## 1. Masalah yang Perlu Diputuskan

Sebelum pembuatan wireframe M03, ditemukan tiga celah spesifikasi pada dokumen M02:
1. **Peran Admin/HRD (`US-06`, `FR-07`):** Belum didefinisikan cara membedakan akun Pegawai dan HRD saat login serta sumber data Dashboard HRD pada fase *offline-first* (M03–M04).
2. **Panjang PIN (`FR-02`, `US-01`, `skenario-2.md`):** `srs.md` menulis 4–6 digit, sedangkan skenario menerimaan di `stories.md` dan `skenario-2.md` menulis 6 digit.
3. **Batas Percobaan PIN (`R4owasp-assessment.md`, `skenario-2.md`):** Disebutkan pesan `"Percobaan Tersisa X"` dan proteksi *brute force*, tetapi angka batas percobaan dan mekanisme penguncian (*lockout*) belum ditetapkan.

---

## 2. Keputusan

### Keputusan 1: Penentuan Peran HRD via Data Akun (`UserRole`) & Mode Simulasi Lokal
- Entitas `Employee` ditambahkan atribut `role` bertipe enum `UserRole` (`PEGAWAI`, `HRD`).
- Pada layar `LoginScreen`, pengguna tetap hanya memasukkan NIP (tanpa dropdown pemilihan peran bebas di produksi agar selaras dengan OWASP M3 — *Insecure Authentication/Authorization*). Peran ditentukan oleh sistem berdasarkan profil akun yang terdaftar.
- Khusus mode pengembangan/demo lokal (M03–M04 dengan `USE_REMOTE=false`), tersedia preset/NIP contoh untuk akun Pegawai dan akun HRD, serta **Dashboard HRD (`DashboardScreen` & `ReportScreen`) menggunakan data contoh (*seed data*) lokal** dengan label penanda eksplisit *"Mode Simulasi Lokal (Data Contoh)"* sesuai prinsip transparansi `ACM 1.3`.

### Keputusan 2: Panjang PIN Keamanan Ditetapkan 6 Digit Tetap
- Panjang PIN keamanan (`SetupPinScreen`, `PinLockScreen`, dan *Fallback PIN*) ditetapkan **6 digit angka tetap** (menggantikan rentang 4–6 digit).
- Pertimbangan: konsistensi UI (6 indikator titik dengan *auto-submit*), keamanan lebih baik terhadap tebakan *brute force* ($10^6$ vs $10^4$), serta keselarasan langsung dengan Skenario 1.1 di `stories.md` dan `skenario-2.md`.

### Keputusan 3: Batas Percobaan PIN Maksimal 5 Kali dengan Cooldown 30 Detik
- Pengguna diberi batas maksimal **5 kali percobaan** verifikasi PIN yang salah (`MAX_PIN_ATTEMPTS = 5`).
- Pada kegagalan ke-1 sampai ke-4, sistem menampilkan pesan kesalahan dengan sisa percobaan (`"PIN Keamanan Salah. Percobaan tersisa X"`, dari `4` hingga `1`).
- Setelah 5 kali salah berturut-turut (`X = 0`), input PIN dikunci sementara selama **30 detik** (*cooldown* dengan hitung mundur) dan disediakan opsi netral **"Keluar & Masuk Ulang dengan NIP"** tanpa menghapus riwayat presensi secara sepihak.

---

## 3. Konsekuensi
- Dokumen `srs.md`, `stories.md`, `classdiagram.md`, dan `skenario-2.md` diperbarui agar konsisten dengan ketiga keputusan di atas.
- Pada Milestone M04, `PinService` (yang sebelumnya di demo M01 menggunakan contoh 4 digit) akan dilengkapi konfigurasi validasi 6 digit dan pelacakan batas percobaan, serta model `Employee` akan menyertakan `UserRole`.
- Pada Milestone M05 (`USE_REMOTE=true`), penentuan peran `UserRole` dan data dashboard HRD beralih ke backend/Firestore tanpa mengubah alur UI M03–M04.
