# Dicoding - Belajar Fundamental Network Security (Submission Akhir)

## Penilaian Proyek

Repositori ini mendokumentasikan **Submission Akhir (Fase 2): Blueprint Pertahanan dan Pengujian Keamanan Jaringan** untuk kelas Dicoding **Belajar Fundamental Network Security** dengan target pencapaian predikat tertinggi **Bintang 5 / Advanced (4.0 Poin)**.

[![Wireshark](https://img.shields.io/badge/Wireshark-4.6.x-1679A7?logo=wireshark&logoColor=white)](https://www.wireshark.org/)
[![Cisco Packet Tracer](https://img.shields.io/badge/Cisco%20Packet%20Tracer-8.2%2B-1BA0D7?logo=cisco&logoColor=white)](https://www.netacad.com/)
[![Ubuntu & Lynis](https://img.shields.io/badge/Hardening-Ubuntu%20%26%20Lynis-E95420?logo=ubuntu&logoColor=white)](https://cisofy.com/lynis/)
[![Nmap](https://img.shields.io/badge/Scanner-Nmap-4682B4)](https://nmap.org/)
[![Nikto](https://img.shields.io/badge/Web%20Scan-Nikto%202.6.1-8B0000)](https://cirt.net/Nikto2)
[![Status: In Progress](https://img.shields.io/badge/Rating-Menunggu%20Penilaian%20(Target%20Bintang%205)-yellow)](#pemenuhan-kriteria-penilaian-bintang-5--advanced)

### Bukti Penilaian Submission Akhir

*(Screenshot bukti penilaian akan ditambahkan di `readme/nilai-submission-2.png` setelah review Dicoding selesai.)*

<!-- ![Bukti Penilaian Submission Akhir](readme/nilai-submission-2.png) -->

---

## Deskripsi Project

Proyek **Blueprint Pertahanan dan Pengujian Keamanan Jaringan (Fase 2)** merupakan kelanjutan langsung dari Laporan Fase 1 pada skenario **PT Antarkita Logistik Nusantara (Antarkita)**. Seluruh pengujian aktif hanya dilakukan pada lingkungan lab lokal (`127.0.0.1` TCP `8080` di VM Ubuntu pribadi dan simulasi Cisco Packet Tracer).

> [!NOTE]
> Demi menjaga integritas akademik Dicoding dan privasi/keamanan data, repositori ini **tidak** memuat detail soal/instruksi, berkas *evidence pack* asli (`*.pcapng`, `log/`, `lynis-wms/`, `lab/`, starter `.pkt`), kunci privat, maupun keluaran mentah yang mengandung data sensitif.

### Cakupan 4 Kriteria (Target Advanced / 4 Pts per Kriteria)
1. **Kriteria 1 — Analisis Insiden dengan Cyber Kill Chain & Baseline:** Rekonstruksi insiden `INS-4` ke tahap *Cyber Kill Chain* dari rekaman lalu lintas dan log, identifikasi jenis serangan beserta mitigasi dan `ID Risiko` Fase 1 (`R-Axx`), serta analisis *baseline* tujuan unik TCP 445 untuk membuktikan host menyimpang pada `INS-5`.
2. **Kriteria 2 — Arsitektur Pertahanan Berlapis:** Penempatan aset `A01`–`A12` ke zona keamanan, matriks komunikasi `F01`–`F13`, mode sensor IDS/IPS (`S1`–`S4`), penyusunan & implementasi ACL antarzona *first-match* di Cisco Packet Tracer, uji paket `P01`–`P10`, desain VPN & akses jarak jauh (`INS-6`), serta sumber data pemantauan (`Q1`–`Q5`).
3. **Kriteria 3 — Hardening Server & Perangkat Jaringan:** Pemetaan *attack surface* server WMS dari port TCP *non-loopback*, prioritisasi temuan audit Lynis (tingkat 1–6), *hardening* Router (SSH-only via `access-class`) & Switch `SW-GUDANG` (VLAN 999, `shutdown`, *port-security*), serta remediasi temuan Lynis pada VM Ubuntu (`lynis-sebelum.txt` vs `lynis-sesudah.txt`).
4. **Kriteria 4 — Pengujian Keamanan Lab Portal Antarkita:** Penyusunan *Rules of Engagement* (10 elemen, ruang lingkup ketat `127.0.0.1` TCP `8080`), pemindaian Nmap & Nikto 2.6.1, validasi aman menggunakan `curl` (`curl -I` untuk arsip sensitif tanpa mengunduh isinya), pelaporan format `FINDING` berprioritas, perbaikan virtual host Apache, dan *retesting* hingga berstatus `Resolved`.

---

## Daftar Isi

- [Struktur Repositori](#struktur-repositori)
- [Alur Metodologi Pertahanan & Pengujian](#alur-metodologi-pertahanan--pengujian)
- [Pemenuhan Kriteria Penilaian (Bintang 5 / Advanced)](#pemenuhan-kriteria-penilaian-bintang-5--advanced)
- [Ringkasan Teknis & Perintah Pengujian](#ringkasan-teknis--perintah-pengujian)
- [Ketentuan Berkas Submission](#ketentuan-berkas-submission)

---

## Struktur Repositori

```text
Dicoding-BelajarFundamentalNetworkSecurity-SubmissionAkhir/
├── .gitignore                      # Mengabaikan instruksi, evidence pack, kunci privat, & berkas sementara
├── README.md                       # Dokumentasi lengkap Submission Akhir
└── readme/
    └── .gitkeep                    # Tempat menyimpan screenshot bukti nilai (nilai-submission-2.png)
```

---

## Alur Metodologi Pertahanan & Pengujian

```mermaid
flowchart TD
    EP["Evidence Pack Fase 2\n(Profil, PCAPNG, Log, Lynis, Starter PKT, Skrip Lab)"]

    EP --> K1["Kriteria 1: Kill Chain & Baseline\n- Rekonstruksi INS-4 & Titik Pemutus\n- Jenis Serangan + ID Risiko Fase 1\n- Baseline Tujuan Unik TCP 445 (INS-5)"]
    EP --> K2["Kriteria 2: Pertahanan Berlapis\n- Zona Aset (A01-A12) & Matriks (F01-F13)\n- ACL First-Match & Uji Paket (P01-P10)\n- Sensor IDS/IPS, VPN, & Sumber Data (Q1-Q5)"]
    EP --> K3["Kriteria 3: Hardening Server & Jaringan\n- Attack Surface & Prioritas Lynis (1-6)\n- Hardening Router & SW-GUDANG (PT)\n- Remediasi Temuan Lynis di VM Ubuntu"]
    EP --> K4["Kriteria 4: Pengujian Lab Portal\n- RoE (Scope: 127.0.0.1 TCP 8080)\n- Nmap, Nikto 2.6.1, & Validasi curl\n- Perbaikan Apache & Retesting (Resolved)"]

    K1 --> PKG["Deliverable Submission Akhir (ZIP <= 25 MB)\n- laporan-fase-2.pdf\n- worksheet-submission-2.xlsx\n- antarkita-fase2-abiyamf.pkt\n- bukti-vm/ (nmap, nikto, lynis)"]
    K2 --> PKG
    K3 --> PKG
    K4 --> PKG
```

---

## Pemenuhan Kriteria Penilaian (Bintang 5 / Advanced)

| Kriteria | Fokus Kompetensi | Target Implementasi (Level Advanced) | Status |
| :--- | :--- | :--- | :---: |
| **Kriteria 1** | Cyber Kill Chain & Baseline | Rekonstruksi INS-4, titik pemutus awal, jenis serangan + ID Risiko Fase 1 (`R-Axx`), baseline unik TCP 445 (tanpa ICMP) + screenshot Wireshark & log. | **Target 4 / 4 pts** |
| **Kriteria 2** | Arsitektur Pertahanan Berlapis | Zona A01–A12, Matriks F01–F13, Sensor S1–S4, ACL + perintah Cisco IOS diterapkan di Packet Tracer, Uji Paket P01–P10, VPN, Sumber Data Q1–Q5, screenshot `show access-lists` & P08/P09. | **Target 4 / 4 pts** |
| **Kriteria 3** | Hardening Server & Jaringan | Attack surface `ss-wms.txt`, prioritas Lynis 1–6, hardening Router (SSH-only) & SW-GUDANG (VLAN 999 + port-security), perbaikan >= 2 temuan Lynis non-terlarang (`lynis-sebelum.txt` vs `lynis-sesudah.txt`). | **Target 4 / 4 pts** |
| **Kriteria 4** | Pengujian Keamanan Lab Portal | 10 elemen RoE (`127.0.0.1:8080`), Nmap & Nikto 2.6.1, validasi `curl` aman, format `FINDING` & prioritas, perbaikan Apache (`/arsip/`, `/admin/`, `TRACE`), `Retesting` (`Resolved`) + `nikto-ulang.txt`. | **Target 4 / 4 pts** |

---

## Ringkasan Teknis & Perintah Pengujian

### 1. Kebutuhan Tools
- **Wireshark 4.x** (`tshark` & GUI)
- **Cisco Packet Tracer 8.2+**
- **VM Ubuntu 24.04 / 26.04 LTS** (WSL2 atau VirtualBox) lengkap dengan `lynis`, `nmap`, `nikto 2.6.1`, `curl`, dan `apache2`
- **Microsoft Excel / LibreOffice Calc** & **Microsoft Word / LibreOffice Writer**

### 2. Contoh Perintah Verifikasi Lokal (Lab Aman)

```bash
# Menampilkan baris log bernomor (1-based)
nl -ba log/auth-portal.log
nl -ba log/perimeter.log

# Pemindaian lab portal HANYA pada 127.0.0.1 TCP 8080
nmap -sV -p 8080 127.0.0.1 -oN bukti-vm/nmap-awal.txt
nikto -h http://127.0.0.1:8080 -o bukti-vm/nikto-awal.txt

# Verifikasi aman header arsip tanpa mengunduh isi berkas sensitif
curl -I http://127.0.0.1:8080/arsip/
```

---

## Ketentuan Berkas Submission

Berkas yang dikemas ke dalam **1 ZIP ≤ 25 MB** saat mengirim ke platform Dicoding (level **Advanced**):
- `laporan-fase-2.pdf`
- `worksheet-submission-2.xlsx`
- `antarkita-fase2-<username>.pkt`
- `bukti-vm/nmap-awal.txt`, `bukti-vm/nikto-awal.txt`, `bukti-vm/lynis-sebelum.txt`, `bukti-vm/lynis-sesudah.txt`, `bukti-vm/nikto-ulang.txt`

> [!CAUTION]
> Pengujian aktif hanya boleh diarahkan ke **`127.0.0.1` TCP `8080`** di VM pribadi. Isi berkas arsip sensitif tidak boleh diunduh, ditampilkan, atau dilampirkan.
