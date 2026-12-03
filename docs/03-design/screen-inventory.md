# Screen Inventory — AWALI (Milestone M03)
**Aplikasi:** AWALI (Absensi WAjah dan LokasI) — Presensi Pegawai  
**Milestone:** M03 — Prototipe UI & Desain Antarmuka (`m03-design`)  
**Sumber Desain Wireframe:** `docs/03-design/Wireframe AWALI.html` (14 Layar / 22 *State View* di Figma)  
**Acuan Spesifikasi:** `docs/02-requirements/srs.md`, `stories.md`, `traceability.md`, `R5 dark-pattern-audit.md`, `R6 privacy-policy.md`, `ADR-001`

---

## 1. Pembagian Ruang Lingkup Layar (14 Layar · 22 State)

### A. Autentikasi & Keamanan Lokal (01 – 03)

| No | Kode & Nama di Wireframe | Target Layar Kode (`M04`) | Peran | Requirement Terkait | Elemen Utama & State yang Tercakup |
|:--:|---|---|---|---|---|
| **01** | `1. Login` | `LoginScreen` | Pegawai & HRD | `FR-01`, `UC-01`, `PRV-05`, `ADR-001` | Input **Nomor Induk Pegawai (NIP)** tanpa dropdown pilih peran; tombol `Masuk`; tombol preset `Demo Pegawai` & `Demo HRD` khusus mode dev; tautan `Kebijakan Privasi & Data`. |
| **02** | `2. Buat PIN` | `SetupPinScreen` | Pengguna Baru | `FR-02`, `UC-01`, `US-01`, `SEC-02` | Pembuatan & konfirmasi **PIN 6 digit** (`PIN baru` → `Konfirmasi PIN` otomatis muncul setelah 6 digit), keypad angka `0–9` + `Hapus`, otomatis lanjut setelah PIN cocok. |
| **03** | `3a. Buka Kunci PIN`<br>`3b. PIN salah`<br>`3c. Terkunci 30 detik` | `PinLockScreen` | Pegawai & HRD | `FR-02`, `UC-01`, `US-01`, `ADR-001` | Verifikasi **PIN 6 digit** (`3a`); pesan gagal *"PIN Keamanan Salah. Percobaan tersisa 4"* dari maks. 5 percobaan (`3b`); penguncian 30 detik *"Terlalu banyak percobaan. Coba lagi dalam 30 detik"* (`3c`); tombol netral *"Keluar & Masuk Ulang dengan NIP"*. |

### B. Alur Inti Presensi & Riwayat Pegawai (04 – 10)

| No | Kode & Nama di Wireframe | Target Layar Kode (`M04`) | Peran | Requirement Terkait | Elemen Utama & State yang Tercakup |
|:--:|---|---|---|---|---|
| **04** | `4. Beranda` | `HomeScreen` | Pegawai | `FR-05`, `FR-06`, `US-04` | Sapaan `Halo, [Nama Pegawai]`, `NIP · [Hari, Tanggal]`, kartu `Status hari ini` (`Jam masuk`, `Jam pulang`, `Belum presensi`), CTA `Presensi Masuk` / `Presensi Pulang`, pintasan `Riwayat Kehadiran`, `Ajukan Koreksi Presensi`, dan `Privasi & Data`. |
| **05** | `5a. Lokasi valid`<br>`5b. Di luar area`<br>`5c. Fake GPS` | `AttendanceScreen` | Pegawai | `FR-03`, `UC-03`, `US-02`, `PRV-01` | `Langkah 1 dari 2: Lokasi`; peta radius kantor **50 m**; catatan privasi *on-demand*; valid (`5a`: `Lanjut Verifikasi Wajah`); di luar radius (`5b`: jarak `[X]` meter, tombol verifikasi nonaktif + `Periksa Lokasi Lagi`); terdeteksi mock GPS (`5c`: *"Lokasi palsu terdeteksi. Harap matikan aplikasi Fake GPS"*). |
| **06** | `6a. Kamera wajah`<br>`6b. Wajah gagal` | `CameraPreviewModal` | Pegawai | `FR-04`, `UC-04`, `US-03`, `PRV-01` | `Langkah 2 dari 2: Wajah`; pratinjau kamera depan dengan bingkai wajah, catatan *"Foto wajah tidak disimpan"*, tombol `Ambil & Verifikasi` (`6a`); state gagal deteksi + tombol `Coba Lagi` dan `Gunakan PIN` (`6b`). |
| **07** | `7. Fallback PIN` | `PinFallbackDialog` | Pegawai | `UC-05`, `SEC-02`, `UX-02`, `ADR-001` | Dialog/layar `Verifikasi dengan PIN` 6 digit saat kamera wajah gagal; batas maksimal **5 percobaan** & jeda **30 detik** selaras layar `3b–3c`; tombol netral `Batal`. |
| **08** | `8. Presensi berhasil` | `AttendanceSuccessScreen` | Pegawai | `FR-05`, `UC-02`, `US-04` | Konfirmasi *"Presensi Masuk Berhasil Dicatat"*, rincian `Tanggal`, `Jam ([JJ:MM] WIB)`, `Status` (`Hadir / Terlambat` jika lewat pukul 08.00 WIB), `Metode` (`Wajah / PIN`), `Lokasi`, tombol `Kembali ke Beranda` & `Lihat Riwayat`. |
| **09** | `9a. Riwayat`<br>`9b. Riwayat kosong` | `HistoryScreen` | Pegawai | `FR-06`, `UC-06`, `US-05`, `PRV-04` | Filter rentang tanggal, daftar kronologis terbaru di atas (`Masuk`, `Pulang`, `Status`, `Verifikasi`), tombol `Ekspor Riwayat (CSV / PDF)` (`9a`); empty state ramah *"Belum ada riwayat kehadiran tercatat"* (`9b`). |
| **10** | `10a. Ajukan koreksi`<br>`10b. Koreksi terkirim` | `CorrectionScreen` | Pegawai | `PRV-06`, `UC-07`, `US-08` | Form `Tanggal presensi`, `Deskripsi kendala`, `Bukti pendukung (opsional)` (`+ Tambah lampiran`), tombol `Kirim Pengajuan` (`10a`); layar konfirmasi *"Pengajuan tercatat"* dengan `[NOMOR LAPORAN]` dan `Status: Diajukan` (`10b`). |

### C. Privasi & Hak Subjek Data UU PDP (11 – 12)

| No | Kode & Nama di Wireframe | Target Layar Kode (`M04`) | Peran | Requirement Terkait | Elemen Utama & State yang Tercakup |
|:--:|---|---|---|---|---|
| **11** | `11a. Privasi & Data`<br>`11b. Konfirmasi hapus` | `PrivacySettingsScreen` | Pegawai & HRD | `FR-08`, `PRV-03`, `PRV-04`, `UX-01`, `UX-02`, `R5` | Pusat **Privasi & Data**: sakelar izin **default MATI** (`Kamera` & `Lokasi`), tautan `Kebijakan Privasi` & `Ekspor Riwayat Presensi`, tombol `Hapus Seluruh Data` (`11a` — ketukan 1); dialog konfirmasi permanen dengan tombol netral `Batal` dan `Ya, Hapus Permanen` (`11b` — ketukan 2, **≤ 2 ketukan**). |
| **12** | `12. Kebijakan Privasi` | `PrivacyPolicyScreen` | Semua | `PRV-05`, `UC-11`, `R6` | Teks Kebijakan Privasi **tersedia offline** (sebelum & sesudah login) memuat 7 bagian sesuai dokumen `R6`: data dikelola, penyimpanan lokal, pihak pengakses, hak UU PDP, perlindungan teknis, perubahan kebijakan, dan kontak Bagian Kepegawaian UAD. |

### D. Monitoring & Rekapitulasi Admin / HRD (13 – 14)

| No | Kode & Nama di Wireframe | Target Layar Kode (`M04`) | Peran | Requirement Terkait | Elemen Utama & State yang Tercakup |
|:--:|---|---|---|---|---|
| **13** | `13. Dashboard HRD` | `DashboardScreen` | Admin / HRD | `FR-07`, `UC-08`, `US-06`, `ADR-001` | Banner **"Mode Simulasi Lokal (Data Contoh)"**; ringkasan harian (`Hadir`, `Terlambat`, `Izin`, `Persentase Kehadiran`), grafik kehadiran, tombol `Buka Laporan` dan `Keluar`. |
| **14** | `14. Laporan HRD` | `ReportScreen` | Admin / HRD | `FR-07`, `UC-09`, `US-06`, `ADR-001` | Banner **"Mode Simulasi Lokal (Data Contoh)"**; filter `Periode ([Bulan, Tahun])`, tabel rekap pegawai (`Hadir`, `Terlambat`, `Izin`), tombol `Ekspor Laporan` format `CSV` / `PDF`. |

---

## 2. Catatan Kepatuhan & Ketertelusuran Desain
1. **Aksesibilitas (`UX-03`):** Ukuran teks minimal `14sp`, kontras warna memenuhi **WCAG AA**, dan target sentuh tombol minimal `48x48 dp`.
2. **Bebas *Dark Pattern* (`UX-01`, `R5`):**
   - Sakelar izin kamera dan lokasi berstatus **default MATI** di `11a. Privasi & Data`.
   - Dialog konfirmasi hapus data (`11b`) dan fallback PIN (`7`) menggunakan label tombol netral (`Batal`).
   - Penghapusan seluruh data pribadi lokal tuntas dalam **2 ketukan** (`11a` → `11b`).
3. **Kepatuhan Ekspor Data Pegawai (`PRV-04`):** Di desain ini, hak akses & salinan data pribadi pegawai terintegrasi di layar `9a. Riwayat` (`Ekspor Riwayat (CSV / PDF)`) dan tautan `Ekspor Riwayat Presensi` di `11a. Privasi & Data`.
4. **Token Warna Hi-Fi (`lib/core/app_theme.dart`):**
   - Primary: `#1B5E20` · Secondary: `#0D47A1` · Success: `#2E7D32` · Warning: `#F57C00` · Danger: `#C62828`
