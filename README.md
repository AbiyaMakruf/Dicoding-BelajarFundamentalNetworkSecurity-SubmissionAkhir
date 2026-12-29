# Dicoding - Belajar Fundamental Network Security (Submission Akhir)

## Penilaian Proyek

Repositori ini mendokumentasikan **Submission Akhir (Fase 2): Blueprint Pertahanan dan Pengujian Keamanan Jaringan** untuk kelas Dicoding **Belajar Fundamental Network Security** dengan hasil akhir **Bintang 4 / Skilled (3.50 Poin)** (`Kriteria 1: Advanced 4/4`, `Kriteria 2: Advanced 4/4`, `Kriteria 3: Advanced 4/4`, `Kriteria 4: Basic 2/4`).

[![Wireshark](https://img.shields.io/badge/Wireshark-4.6.x-1679A7?logo=wireshark&logoColor=white)](https://www.wireshark.org/)
[![Cisco Packet Tracer](https://img.shields.io/badge/Cisco%20Packet%20Tracer-8.2%2B-1BA0D7?logo=cisco&logoColor=white)](https://www.netacad.com/)
[![Ubuntu & Lynis](https://img.shields.io/badge/Hardening-Ubuntu%20%26%20Lynis-E95420?logo=ubuntu&logoColor=white)](https://cisofy.com/lynis/)
[![Nmap](https://img.shields.io/badge/Scanner-Nmap-4682B4)](https://nmap.org/)
[![Nikto](https://img.shields.io/badge/Web%20Scan-Nikto%202.6.1-8B0000)](https://cirt.net/Nikto2)
[![Status: Bintang 4](https://img.shields.io/badge/Rating-Bintang%204%20(3.50%20%2F%20Skilled)-blue)](#pemenuhan-kriteria-penilaian)

### Bukti Penilaian Submission Akhir

![Bukti Penilaian Submission Akhir](readme/nilai-submission-2.png)

---

## Deskripsi Project

Proyek **Blueprint Pertahanan dan Pengujian Keamanan Jaringan (Fase 2)** merupakan kelanjutan langsung dari Laporan Fase 1 pada skenario **PT Antarkita Logistik Nusantara (Antarkita)**. Seluruh pengujian aktif hanya dilakukan pada lingkungan lab lokal (`127.0.0.1` TCP `8080` di VM Ubuntu pribadi dan simulasi Cisco Packet Tracer).

> [!NOTE]
> Repositori ini memuat **hasil akhir pengerjaan submission** (`laporan-fase-2.pdf`, `worksheet-submission-2.xlsx`, `antarkita-fase2-abiyamf.pkt`, dan `bukti-vm/`) serta bukti kelulusan. Demi menjaga integritas akademik Dicoding dan privasi/keamanan data, **detail soal/instruksi, kunci privat, serta resource *evidence pack* asli** (`*.pcapng`, `log/`, `lynis-wms/`, `lab/`, `profil-antarkita-fase2.pdf`) **tidak** dipublikasikan di repositori ini.

### Cakupan 4 Kriteria
1. **Kriteria 1 — Analisis Insiden dengan Cyber Kill Chain & Baseline (Advanced, 4/4 pts):** Rekonstruksi insiden `INS-4` ke tahap *Cyber Kill Chain* dari rekaman lalu lintas dan log, identifikasi jenis serangan beserta mitigasi dan `ID Risiko` Fase 1 (`R-Axx`), serta analisis *baseline* tujuan unik TCP 445 untuk membuktikan host menyimpang pada `INS-5`.
2. **Kriteria 2 — Arsitektur Pertahanan Berlapis (Advanced, 4/4 pts):** Penempatan aset `A01`–`A12` ke zona keamanan, matriks komunikasi `F01`–`F13`, mode sensor IDS/IPS (`S1`–`S4`), penyusunan & implementasi ACL antarzona *first-match* di Cisco Packet Tracer, uji paket `P01`–`P10`, desain VPN & akses jarak jauh (`INS-6`), serta sumber data pemantauan (`Q1`–`Q5`).
3. **Kriteria 3 — Hardening Server & Perangkat Jaringan (Advanced, 4/4 pts):** Pemetaan *attack surface* server WMS dari port TCP *non-loopback*, prioritisasi temuan audit Lynis (tingkat 1–6), *hardening* Router (SSH-only via `access-class`) & Switch `SW-GUDANG` (VLAN 999, `shutdown`, *port-security*), serta remediasi temuan Lynis pada VM Ubuntu (`lynis-sebelum.txt` vs `lynis-sesudah.txt`).
4. **Kriteria 4 — Pengujian Keamanan Lab Portal Antarkita (Basic, 2/4 pts):** Penyusunan *Rules of Engagement* (10 elemen, ruang lingkup ketat `127.0.0.1` TCP `8080`), pemindaian Nmap & Nikto 2.6.1 (`nmap-awal.txt`, `nikto-awal.txt`), validasi aman menggunakan `curl` (`curl -I` untuk arsip sensitif tanpa mengunduh isinya), pelaporan format `FINDING`, perbaikan virtual host Apache, dan *retesting* (`nikto-ulang.txt`).

---

## Daftar Isi

- [Struktur Repositori](#struktur-repositori)
- [Alur Metodologi Pertahanan & Pengujian](#alur-metodologi-pertahanan--pengujian)
- [Pemenuhan Kriteria Penilaian](#pemenuhan-kriteria-penilaian)
- [Ringkasan Teknis & Perintah Pengujian](#ringkasan-teknis--perintah-pengujian)
- [Ketentuan Berkas Submission](#ketentuan-berkas-submission)

---

## Struktur Repositori

```text
Dicoding-BelajarFundamentalNetworkSecurity-SubmissionAkhir/
├── .gitignore                              # Mengabaikan instruksi, evidence pack, kunci privat, & berkas sementara
├── README.md                               # Dokumentasi lengkap Submission Akhir
├── readme/
│   └── nilai-submission-2.png              # Bukti penilaian Bintang 4 (3.50 / Skilled) Dicoding
└── submission-saya/
    └── submission/                         # Hasil akhir Submission Akhir
        ├── laporan-fase-2.pdf              # Laporan Fase 2 lengkap dengan screenshot bukti
        ├── worksheet-submission-2.xlsx     # Worksheet penilaian (15 lembar terisi)
        ├── antarkita-fase2-abiyamf.pkt     # Topologi Packet Tracer dengan hardening & ACL
        └── bukti-vm/                       # Keluaran bukti audit & pengujian VM Ubuntu
            ├── lynis-sebelum.txt           # Laporan Lynis sebelum hardening
            ├── lynis-sesudah.txt           # Laporan Lynis sesudah hardening
            ├── nmap-awal.txt               # Hasil pemindaian Nmap 127.0.0.1:8080
            ├── nikto-awal.txt              # Hasil pemindaian awal Nikto 2.6.1
            └── nikto-ulang.txt             # Hasil pemindaian ulang Nikto 2.6.1
```

### Daftar Berkas Submission Akhir

- [`laporan-fase-2.pdf`](submission-saya/submission/laporan-fase-2.pdf) — Laporan Fase 2 lengkap dengan screenshot Wireshark, log, dan Cisco Packet Tracer.
- [`worksheet-submission-2.xlsx`](submission-saya/submission/worksheet-submission-2.xlsx) — Worksheet berisi seluruh 15 lembar analisis & perancangan (Kriteria 1–4).
- [`antarkita-fase2-abiyamf.pkt`](submission-saya/submission/antarkita-fase2-abiyamf.pkt) — Berkas Cisco Packet Tracer dengan hardening Router/SW-GUDANG dan ACL antarzona.
- [`bukti-vm/lynis-sebelum.txt`](submission-saya/submission/bukti-vm/lynis-sebelum.txt) — Keluaran audit Lynis sebelum perbaikan hardening.
- [`bukti-vm/lynis-sesudah.txt`](submission-saya/submission/bukti-vm/lynis-sesudah.txt) — Keluaran audit Lynis sesudah perbaikan hardening.
- [`bukti-vm/nmap-awal.txt`](submission-saya/submission/bukti-vm/nmap-awal.txt) — Keluaran `nmap -sV -p 8080 127.0.0.1`.
- [`bukti-vm/nikto-awal.txt`](submission-saya/submission/bukti-vm/nikto-awal.txt) — Keluaran pemindaian awal Nikto 2.6.1 terhadap `http://127.0.0.1:8080`.
- [`bukti-vm/nikto-ulang.txt`](submission-saya/submission/bukti-vm/nikto-ulang.txt) — Keluaran pemindaian ulang Nikto 2.6.1 setelah perbaikan Apache.
- [`readme/nilai-submission-2.png`](readme/nilai-submission-2.png) — Bukti penilaian Bintang 4 (3.50 / Skilled) dari reviewer Dicoding.

---

## Alur Metodologi Pertahanan & Pengujian

```mermaid
flowchart TD
    EP["Evidence Pack Fase 2\n(Profil, PCAPNG, Log, Lynis, Starter PKT, Skrip Lab)"]

    EP --> K1["Kriteria 1: Kill Chain & Baseline\n- Rekonstruksi INS-4 & Titik Pemutus\n- Jenis Serangan + ID Risiko Fase 1\n- Baseline Tujuan Unik TCP 445 (INS-5)"]
    EP --> K2["Kriteria 2: Pertahanan Berlapis\n- Zona Aset (A01-A12) & Matriks (F01-F13)\n- ACL First-Match & Uji Paket (P01-P10)\n- Sensor IDS/IPS, VPN, & Sumber Data (Q1-Q5)"]
    EP --> K3["Kriteria 3: Hardening Server & Jaringan\n- Attack Surface & Prioritas Lynis (1-6)\n- Hardening Router & SW-GUDANG (PT)\n- Remediasi Temuan Lynis di VM Ubuntu"]
    EP --> K4["Kriteria 4: Pengujian Lab Portal\n- RoE (Scope: 127.0.0.1 TCP 8080)\n- Nmap, Nikto 2.6.1, & Validasi curl\n- Perbaikan Apache & Retesting"]

    K1 --> PKG["Deliverable Submission Akhir (ZIP <= 25 MB)\n- laporan-fase-2.pdf\n- worksheet-submission-2.xlsx\n- antarkita-fase2-abiyamf.pkt\n- bukti-vm/ (nmap, nikto, lynis)"]
    K2 --> PKG
    K3 --> PKG
    K4 --> PKG
```

---

## Pemenuhan Kriteria Penilaian

| Kriteria | Fokus Kompetensi | Ringkasan Hasil Review Dicoding | Skor |
| :--- | :--- | :--- | :---: |
| **Kriteria 1** | Cyber Kill Chain & Baseline | **Advanced** — Seluruh ketentuan terpenuhi (rekonstruksi INS-4, titik pemutus awal, jenis serangan + ID Risiko Fase 1, baseline unik TCP 445 + screenshot Wireshark & log). | **4 / 4 pts** |
| **Kriteria 2** | Arsitektur Pertahanan Berlapis | **Advanced** — Seluruh ketentuan terpenuhi (Zona A01–A12, Matriks F01–F13, Sensor S1–S4, ACL + Cisco IOS di Packet Tracer, Uji Paket P01–P10, VPN, Sumber Data Q1–Q5, screenshot `show access-lists` & P08/P09). | **4 / 4 pts** |
| **Kriteria 3** | Hardening Server & Jaringan | **Advanced** — Seluruh ketentuan terpenuhi (attack surface `ss-wms.txt`, prioritas Lynis, hardening Router & SW-GUDANG di `.pkt`, perbaikan 4 temuan Lynis non-terlarang di VM Ubuntu). | **4 / 4 pts** |
| **Kriteria 4** | Pengujian Keamanan Lab Portal | **Basic** — `nmap-awal.txt` dan `nikto-awal.txt` lengkap & sesuai. Catatan reviewer untuk level Skilled: pendekatan pengujian seharusnya *White box* (karena tersedia akses baca konfigurasi Apache) dan penyesuaian skala prioritas temuan (`FINDING-02` High, `FINDING-03` Low, `FINDING-04` Low, `FINDING-05` Informational). | **2 / 4 pts** |
| **Nilai Akhir** | — | **Skilled (Bintang 4)** | **3.50 / 4.00** |

---

## Ringkasan Teknis & Perintah Pengujian

### 1. Kebutuhan Tools
- **Wireshark 4.x** (`tshark` & GUI)
- **Cisco Packet Tracer 8.2+**
- **VM Ubuntu 26.04 LTS** (VirtualBox) lengkap dengan `lynis`, `nmap`, `nikto 2.6.1`, `curl`, dan `apache2`
- **Microsoft Excel / LibreOffice Calc** & **Microsoft Word / LibreOffice Writer**

### 2. Contoh Perintah Verifikasi Lokal (Lab Aman)

```bash
# Menampilkan baris log bernomor (1-based)
nl -ba log/auth-portal.log
nl -ba log/perimeter.log

# Pemindaian lab portal HANYA pada 127.0.0.1 TCP 8080
{ echo '$ nmap -sV -p 8080 127.0.0.1'; nmap -sV -p 8080 127.0.0.1; } | tee bukti-vm/nmap-awal.txt
perl ~/nikto-2.6.1/program/nikto.pl -h http://127.0.0.1:8080 | tee bukti-vm/nikto-awal.txt

# Verifikasi aman header arsip tanpa mengunduh isi berkas sensitif
curl -I http://127.0.0.1:8080/arsip/
```

---

## Ketentuan Berkas Submission

Berkas yang dikemas ke dalam **1 ZIP ≤ 25 MB** saat mengirim ke platform Dicoding:
- `laporan-fase-2.pdf`
- `worksheet-submission-2.xlsx`
- `antarkita-fase2-abiyamf.pkt`
- `bukti-vm/nmap-awal.txt`, `bukti-vm/nikto-awal.txt`, `bukti-vm/lynis-sebelum.txt`, `bukti-vm/lynis-sesudah.txt`, `bukti-vm/nikto-ulang.txt`

> [!CAUTION]
> Pengujian aktif hanya boleh diarahkan ke **`127.0.0.1` TCP `8080`** di VM pribadi. Isi berkas arsip sensitif tidak boleh diunduh, ditampilkan, atau dilampirkan.
