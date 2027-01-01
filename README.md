<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:082B4A,55:145A8D,100:147F79&height=225&section=header&text=JE-P3%20%7C%20PPP%20BISNIS&fontSize=43&fontColor=FFFFFF&fontAlignY=38&desc=Zonasi%20Komoditas%20%E2%80%A2%20Jaringan%20Usaha%20%E2%80%A2%20Ekspor%20Desa&descAlignY=61&descSize=16" width="100%" alt="Spanduk visual JE-P3 dengan warna biru dan hijau" />

<img src="https://readme-typing-svg.demolab.com?font=Inter&weight=700&size=19&duration=2800&pause=900&color=1CA58E&center=true&vCenter=true&width=900&lines=Setiap+desa+memiliki+potensi+ekonomi+yang+berbeda.;Satu+desa+bisa+memiliki+banyak+komoditas+unggulan.;Satu+komoditas+bisa+dikonsolidasikan+dari+banyak+desa.;Dari+data+pasokan+menuju+buyer+dan+pasar+dunia." alt="Animasi teks konsep JE-P3" />

<p>
  <a href="https://pppbisnis.com"><img src="https://img.shields.io/badge/PORTAL-pppbisnis.com-145A8D?style=for-the-badge" alt="Portal PPP Bisnis" /></a>
  <a href="https://github.com/gunaracorp/pppbisnis"><img src="https://img.shields.io/badge/REPOSITORY-JE--P3-173B58?style=for-the-badge&logo=github" alt="Repository JE-P3" /></a>
  <a href="https://pppdigital.id"><img src="https://img.shields.io/badge/CONNECTED-PPP%20Digital-0B6B53?style=for-the-badge" alt="PPP Digital" /></a>
</p>

**Dari Desa untuk Dunia.**

*Petakan potensi. Buktikan pasokan. Temukan pasar. Kirim dengan amanah.*

</div>

---

## Selamat datang di JE-P3

**JE-P3 — Jaringan Ekosistem Pengusaha Persatuan Pembangunan** adalah jaringan bisnis terbuka yang menghubungkan produsen desa, petani, koperasi, pengolah, pengusaha, eksportir, penyedia logistik, dan pembeli dalam negeri maupun internasional.

Keunggulan utama JE-P3 adalah **Export Opportunity Zoning (EOZ)**: metode untuk memetakan peluang usaha dan ekspor berdasarkan potensi nyata setiap wilayah, komoditas, musim, mutu, permintaan buyer, kesiapan regulasi, logistik, serta perhitungan ekonominya.

JE-P3 tidak berangkat dari asumsi bahwa semua desa harus menghasilkan produk yang sama. Justru sebaliknya:

> **Satu desa dapat mempunyai banyak komoditas unggulan. Satu komoditas dapat dihimpun dari banyak desa. Setiap peluang harus dibuktikan oleh data dan transaksi nyata.**

## Daftar isi

- [01. Visi dan prinsip](#01-visi-dan-prinsip)
- [02. Export Opportunity Zoning](#02-export-opportunity-zoning)
- [03. Mesin penilaian peluang](#03-mesin-penilaian-peluang)
- [04. Alur operasional hulu–hilir](#04-alur-operasional-hulu--hilir)
- [05. Modul platform](#05-modul-platform)
- [06. Contoh implementasi](#06-contoh-implementasi)
- [07. Marketplace dan perdagangan B2B](#07-marketplace-dan-perdagangan-b2b)
- [08. Ekspor dan kepatuhan](#08-ekspor-dan-kepatuhan)
- [09. Model bisnis dan manfaat](#09-model-bisnis-dan-manfaat)
- [10. Integrasi PPP Digital](#10-integrasi-ppp-digital)
- [11. Arsitektur teknologi](#11-arsitektur-teknologi)
- [12. Tata kelola, keamanan, dan keberlanjutan](#12-tata-kelola-keamanan-dan-keberlanjutan)
- [13. Roadmap implementasi](#13-roadmap-implementasi)
- [14. Indikator keberhasilan](#14-indikator-keberhasilan)
- [15. Dokumentasi proyek](#15-dokumentasi-proyek)

<a id="01-visi-dan-prinsip"></a>
## 01. Visi dan prinsip

### Visi

Membangun jaringan perdagangan yang membuat potensi ekonomi lokal lebih mudah ditemukan, diverifikasi, ditingkatkan kualitasnya, dan dihubungkan dengan permintaan pasar yang tepat.

### Misi

1. Mengidentifikasi potensi komoditas desa dan daerah berbasis bukti.
2. Menghubungkan produsen dan koperasi dengan pembeli yang memenuhi kualifikasi.
3. Meningkatkan kualitas, pengolahan, pengemasan, dan ketertelusuran.
4. Mengagregasi pasokan lintas desa tanpa menghilangkan asal-usul lot.
5. Mempermudah pengelolaan transaksi, logistik, dokumen, dan penyelesaian pembayaran.
6. Mengukur peningkatan nilai bersih yang diterima produsen.

### Prinsip bisnis terbuka

JE-P3 terbuka bagi pelaku usaha PPP maupun non-PPP yang memenuhi kriteria komersial yang sama.

Status keanggotaan, jabatan, pencalonan, kegiatan kampanye, atau dukungan politik tidak boleh menentukan harga, urutan buyer, ranking pemasok, komisi, pembiayaan, kontrak, maupun prioritas transaksi.

**Aktivitas politik dan aktivitas bisnis dapat berjalan berdampingan, tetapi bukan sistem barter.** Tidak boleh ada komisi karena merekrut pemilih, memperoleh suara, atau memberikan dukungan politik. Dana usaha, dana partai, dan dana kampanye harus terpisah.

<a id="02-export-opportunity-zoning"></a>
## 02. Export Opportunity Zoning

### Apa itu EOZ?

EOZ adalah sistem penilaian peluang berdasarkan kombinasi:

**Wilayah × Komoditas × Bentuk Produk/Mutu × Negara Tujuan × Periode Musim.**

Dengan model ini, satu desa dapat memiliki profil kopi, kakao, madu, rempah, hasil perikanan, atau produk olahan yang berbeda. Komoditas yang sama dapat dihimpun dari beberapa desa jika standar mutu, musim panen, ketertelusuran, kapasitas, dan jadwal pengiriman kompatibel.

### Peta logika EOZ

```mermaid
flowchart TB
    A["Data wilayah dan desa"] --> B["Profil produsen dan koperasi"]
    B --> C["Profil komoditas dan musim"]
    C --> D["Validasi volume, mutu, dan bukti"]
    D --> E["Analisis permintaan buyer"]
    E --> F["Kesiapan regulasi dan logistik"]
    F --> G["Skor peluang dan tingkat kepercayaan data"]
    G --> H{"Layak diuji secara komersial?"}
    H -->|"Belum"| I["Perbaikan data, mutu, atau pasar domestik"]
    H -->|"Ya"| J["Pilot pasokan dan sampel"]
    J --> K["RFQ, negosiasi, dan kontrak"]
    K --> L["Ekspor atau perdagangan domestik"]
    L --> M["Hasil transaksi dan pendapatan bersih produsen"]
    M --> G
```

### Hasil yang wajib ditampilkan

- Peta potensi komoditas per desa/daerah.
- Kalender musim dan ketersediaan pasokan.
- Estimasi serta volume terverifikasi.
- Tingkat mutu dan kesiapan pengolahan.
- Kebutuhan buyer dan target pasar.
- Kesenjangan sertifikasi serta infrastruktur.
- Estimasi biaya sampai tujuan.
- Skor peluang dan bukti pendukung.
- Rekomendasi: riset lanjut, perbaikan, pasar domestik, pilot, siap transaksi, atau ditahan.

**Zona bukan janji ekspor.** Zona adalah hipotesis komersial yang memiliki bukti, tanggal penilaian, penanggung jawab, dan riwayat perubahan.

<a id="03-mesin-penilaian-peluang"></a>
## 03. Mesin penilaian peluang

Model awal berikut adalah hipotesis pembobotan yang harus dikalibrasi dengan data pilot.

| Dimensi | Bobot awal | Hal yang diperiksa |
|---|---:|---|
| Kapasitas dan konsistensi pasokan | 20% | Jumlah produsen, luas produktif, volume, musim, keberlanjutan |
| Permintaan buyer | 20% | RFQ, spesifikasi, MOQ, sampel, frekuensi pembelian |
| Mutu dan ketertelusuran | 15% | Grade, hasil inspeksi/lab, proses pascapanen, identitas lot |
| Kesiapan regulasi | 15% | HS code, izin, karantina, ketentuan negara tujuan |
| Logistik dan infrastruktur | 15% | Akses angkut, gudang, pengolahan, pelabuhan, waktu pengiriman |
| Ekonomi per unit | 10% | Harga produsen, agregasi, kemasan, angkutan, biaya ekspor |
| Keberlanjutan dan risiko | 5% | Musim, iklim, tenaga kerja, penggunaan lahan, konsentrasi risiko |

### Dua skor, bukan satu angka menyesatkan

1. **Skor peluang:** seberapa menarik kesempatan berdasarkan rubrik saat ini.
2. **Tingkat kepercayaan bukti:** seberapa lengkap, mutakhir, dan terverifikasi data yang digunakan.

Contoh status bukti:

- E0 — Belum ada bukti.
- E1 — Pernyataan mandiri.
- E2 — Didukung dokumen.
- E3 — Diperiksa lapangan atau sampel.
- E4 — Diverifikasi independen atau terbukti melalui transaksi.

Peluang tinggi dengan bukti rendah berarti perlu riset lebih lanjut, bukan klaim siap ekspor.

<a id="04-alur-operasional-hulu--hilir"></a>
## 04. Alur operasional hulu–hilir

| Tahap | Pekerjaan | Bukti hasil |
|---|---|---|
| 1. Penemuan potensi | Survei desa, produsen, koperasi dan aset ekonomi | Profil awal wilayah |
| 2. Pendataan | Komoditas, musim, volume, mutu dan harga | Profil komoditas |
| 3. Verifikasi | Pemeriksaan dokumen, sampel dan lapangan | Bukti terverifikasi |
| 4. Zonasi | Skor peluang dan kesenjangan kesiapan | Profil zona |
| 5. Pembinaan | Pascapanen, grading, pengolahan, kemasan | Peningkatan kesiapan |
| 6. Agregasi | Pengumpulan lot kompatibel lintas produsen/desa | Volume dan asal-usul lot |
| 7. Pencarian buyer | Kebutuhan, spesifikasi, MOQ, jadwal dan negara tujuan | RFQ yang terverifikasi |
| 8. Sampel dan negosiasi | Sampel, pengujian, penawaran, harga dan syarat | Kesepakatan komersial |
| 9. Kontrak | PO, kontrak, Incoterms, pembayaran dan klaim | Dokumen kontrak |
| 10. Ekspor | Kepatuhan, karantina, kepabeanan dan pengiriman | Bukti pengiriman |
| 11. Settlement | Penerimaan buyer, rekonsiliasi dan pembayaran produsen | Laporan penyelesaian |
| 12. Evaluasi | Pendapatan bersih, mutu, pengiriman dan pembelian ulang | Data perbaikan zona |

### Gerbang keputusan

Jika pasokan belum terbukti, jangan menjanjikan volume. Jika sampel belum memenuhi spesifikasi, jangan menandai produk siap ekspor. Jika biaya sampai tujuan membuat produsen merugi, negosiasikan ulang atau jangan lanjutkan transaksi.

<a id="05-modul-platform"></a>
## 05. Modul platform

### A. Village & Supply Intelligence

- Referensi provinsi, kabupaten, kecamatan, dan desa.
- Profil produsen, kelompok tani, koperasi, dan pengolah.
- Taksonomi komoditas dan satuan pengukuran.
- Kalender panen dan kapasitas produksi.
- Data stok tersedia yang dibedakan dari total produksi.
- Foto, dokumen, bukti lapangan dan status verifikasi.

### B. Export Opportunity Zoning Engine

- Pemetaan multi-komoditas per desa.
- Penggabungan komoditas lintas desa.
- Skor peluang dan kepercayaan bukti.
- Kesenjangan mutu, sertifikasi, logistik dan biaya.
- Riwayat versi penilaian dan pemeriksa.
- Peta interaktif yang hanya menampilkan data sesuai hak akses.

### C. Marketplace dan B2B Trade Desk

- Profil produk dan pemasok.
- Katalog spesifikasi.
- Pencarian buyer.
- Request for Quotation (RFQ).
- Penawaran, negosiasi, dan sampel.
- Purchase Order dan kontrak.
- Klaim, sengketa dan penilaian layanan.

### D. Producer & Cooperative Operations

- Registrasi dan verifikasi produsen.
- Inventori dan pencatatan lot.
- Timbang, grading dan pengelompokan.
- Agregasi stok.
- Rantai asal-usul lot.
- Rekap hak produsen dan settlement.

### E. Quality, Certification & Traceability

- Standar mutu menurut produk dan buyer.
- Inspeksi dan hasil laboratorium.
- Sertifikat dan masa berlaku.
- Ketertelusuran proses dan lot.
- Non-conformance serta tindakan korektif.
- Riwayat mutu pemasok yang dapat dikoreksi.

### F. Logistics & Export Desk

- Perencanaan pickup.
- Gudang dan konsolidasi.
- Permintaan penawaran freight.
- Dokumen ekspor.
- Karantina dan kepabeanan.
- Milestone pengiriman.
- Bukti serah terima dan klaim.

### G. JE-P3 Academy

- Literasi digital dan bisnis.
- Manajemen koperasi.
- Pascapanen dan standar mutu.
- Pengolahan dan pengemasan.
- Negosiasi dan kontrak.
- Dokumentasi dan kepatuhan ekspor.

### H. Governance & Analytics

- Manajemen pemasok dan vendor.
- Hak akses dan audit.
- Monitoring transaksi.
- Pengaduan dan penyelesaian sengketa.
- Analitik agregat.
- Pengukuran pendapatan bersih produsen.

<a id="06-contoh-implementasi"></a>
## 06. Contoh implementasi

### Ilustrasi: klaster kopi dari tiga desa

Contoh ini merupakan simulasi cara kerja sistem, bukan klaim atas desa, produsen, atau buyer nyata.

1. Tiga desa memiliki produsen kopi dan jadwal panen berbeda.
2. JE-P3 mendata volume, varietas, metode proses, mutu, dan bukti produksi masing-masing.
3. Sampel lot diuji sesuai spesifikasi yang dituju.
4. Lot dengan mutu berbeda dipisahkan; volume tidak boleh dicampur hanya untuk mengejar angka besar.
5. EOZ menilai peluang kopi dan memperlihatkan bahwa bukti pasokan masih perlu diperkuat.
6. Buyer menyampaikan spesifikasi melalui RFQ.
7. Sampel dan penawaran dikirim untuk dinilai.
8. Sistem menghitung harga produsen, pengolahan, pengemasan, angkutan, biaya ekspor, risiko, serta estimasi net proceeds.
9. Setelah kontrak dan checklist kepatuhan disetujui, eksportir dan penyedia jasa berwenang menjalankan proses ekspor.
10. Buyer menerima produk, pembayaran direkonsiliasi, dan hak produsen dibayarkan.
11. Data pengiriman, klaim, mutu, dan pendapatan bersih memperbarui penilaian zona.

Tujuannya bukan sekadar menampilkan pin kopi di peta. Tujuannya membuktikan bahwa klaster tersebut dapat memasok produk yang diterima buyer secara berulang dengan ekonomi yang adil.

<a id="07-marketplace-dan-perdagangan-b2b"></a>
## 07. Marketplace dan perdagangan B2B

### Siklus transaksi

```mermaid
sequenceDiagram
    participant P as Produsen/Koperasi
    participant J as JE-P3
    participant B as Buyer
    participant E as Eksportir/Logistik
    P->>J: Profil pasokan dan bukti lot
    B->>J: RFQ dan spesifikasi
    J->>P: Permintaan penawaran dan kecocokan pasokan
    P->>J: Penawaran dan informasi sampel
    J->>B: Penawaran dan sampel
    B->>J: Hasil evaluasi sampel
    J->>E: Rencana pemenuhan dan dokumen
    E->>B: Pengiriman sesuai kontrak
    B->>J: Penerimaan atau klaim
    J->>P: Rekonsiliasi dan laporan settlement
```

### Status komersial

Profil → Bukti diperiksa → Sampel siap → Buyer memvalidasi → Dikontrak → Siap ekspor → Dikirim → Diterima → Diselesaikan.

Listing tidak otomatis berarti produk siap ekspor. Setiap klaim harus sesuai bukti.

<a id="08-ekspor-dan-kepatuhan"></a>
## 08. Ekspor dan kepatuhan

Persyaratan ekspor berbeda menurut jenis produk, pengolahan, HS code, negara asal, negara tujuan, buyer, dan ketentuan saat transaksi.

JE-P3 perlu memiliki **matriks kepatuhan berdasarkan produk × HS code × negara tujuan × tanggal berlaku**.

Area pemeriksaan dapat meliputi:

- Identitas usaha dan kelayakan eksportir.
- Klasifikasi HS dan pembatasan perdagangan.
- Standar produk, keamanan pangan dan pengujian.
- Karantina tumbuhan/hewan/perikanan sesuai jenis produk.
- Dokumen asal barang.
- Label, kemasan dan persyaratan pasar tujuan.
- Deklarasi kepabeanan.
- Kontrak, Incoterms, asuransi dan ketentuan pembayaran.
- Persyaratan keberlanjutan yang diminta buyer atau pasar tujuan.

JE-P3 membantu menata data dan proses, bukan menggantikan otoritas bea cukai, karantina, laboratorium, atau lembaga sertifikasi.

### Pembayaran

Tahap awal tidak membangun dompet uang elektronik, jasa pinjaman, atau escrow sendiri. Gunakan mitra pembayaran/keuangan yang berizin dan telah melalui pemeriksaan hukum, operasional, dan keamanan.

<a id="09-model-bisnis-dan-manfaat"></a>
## 09. Model bisnis dan manfaat

### Nilai bagi setiap pelaku

| Pihak | Nilai yang ingin diciptakan |
|---|---|
| Petani/produsen | Akses pasar, spesifikasi jelas, transparansi harga dan pembayaran |
| Koperasi | Pengelolaan pasokan, anggota, mutu dan agregasi |
| Pengolah | Pasokan input dan kebutuhan produksi yang lebih terencana |
| Eksportir | Sumber pasokan yang lebih terverifikasi |
| Buyer | Spesifikasi, sampel, volume dan pengiriman yang lebih dapat diprediksi |
| Logistik | Perencanaan volume dan rute yang lebih baik |
| Pemerintah/mitra pembangunan | Data agregat dan dampak yang dapat diverifikasi |
| Pengusaha | Akses jaringan usaha dan rantai nilai yang terbuka |

### Sumber pendapatan yang dapat diuji

- Biaya layanan transaksi yang transparan.
- Layanan agregasi, mutu, dan pengolahan.
- Koordinasi logistik.
- Langganan alat kerja bisnis tingkat lanjut.
- Pelatihan dan layanan profesional.
- Analitik agregat yang sah dan tidak mengungkap data pribadi.

Biaya tidak boleh ditentukan sebelum biaya aktual, willingness-to-pay, kontrak, legalitas dan dampaknya terhadap harga bersih produsen diketahui.

### Ukuran ekonomi yang benar

Ukur harga dan pendapatan bersih produsen setelah biaya yang relevan. GMV bukan pendapatan platform dan bukan pendapatan bersih produsen.

<a id="10-integrasi-ppp-digital"></a>
## 10. Integrasi PPP Digital

Kedua platform memiliki hubungan strategis, tetapi bukan satu basis data.

| PPP Digital | JE-P3 |
|---|---|
| Anggota, KTA, struktur partai | Produsen, koperasi, merchant |
| Pendidikan organisasi dan kaderisasi | Akademi usaha dan ekspor |
| Administrasi pencalonan | Buyer, RFQ, kontrak dan ekspor |
| Keputusan organ berwenang | Keputusan bisnis berdasarkan kontrak |

Akun JE-P3 dapat ditautkan secara opsional dengan akun PPP Digital jika pengguna menghendaki dan dasar pemrosesannya jelas. Pertukaran hanya menggunakan identitas minimum. Atribut politik tidak boleh digunakan untuk ranking, harga, buyer matching, komisi atau pembiayaan.

<a id="11-arsitektur-teknologi"></a>
## 11. Arsitektur teknologi

### Prinsip teknologi

- Aplikasi responsif, mobile-first dan toleran terhadap koneksi lemah.
- Model data relasional untuk transaksi inti.
- API dengan autentikasi, scope, versioning dan audit.
- Penyimpanan dokumen privat.
- Pencatatan sumber dan tingkat verifikasi data.
- Monolit modular untuk MVP; pemisahan layanan setelah kebutuhan terbukti.
- AI sebagai alat bantu analisis, bukan otoritas sertifikasi atau keputusan hukum.

### Tahapan adopsi

| Tahap | Teknologi | Alasan |
|---|---|---|
| MVP | Web responsif, database, API, storage, peta dasar | Memvalidasi alur nyata |
| Setelah pilot | Integrasi buyer, logistik, pembayaran mitra, data pasar | Mengurangi kerja manual |
| Skala | Forecasting, analisis gambar, IoT, optimasi rute | Hanya jika ada manfaat terukur |
| Lanjutan | Ledger/teknologi ketertelusuran khusus | Jika masalah kepercayaan dan audit membenarkannya |

Blockchain tidak membuktikan bahwa data awal benar. Kebenaran tetap memerlukan sumber, pemeriksaan, dan pertanggungjawaban.

<a id="12-tata-kelola-keamanan-dan-keberlanjutan"></a>
## 12. Tata kelola, keamanan, dan keberlanjutan

- Verifikasi identitas usaha dan pihak yang berwenang.
- Proses persetujuan dengan prinsip maker-checker.
- Konflik kepentingan wajib diungkapkan.
- Audit pembayaran dan rekonsiliasi independen.
- Perlindungan data pribadi sesuai hukum.
- Peringkat pemasok menggunakan kriteria komersial yang diumumkan.
- Mekanisme koreksi data dan sengketa.
- Pemisahan dana bisnis, partai, dan kampanye.
- Perlindungan data buyer, kontrak, harga, dan informasi pasokan.
- Pengukuran lingkungan dan sosial berdasarkan metodologi yang dapat diperiksa.

### KPI utama

**Nilai bersih terverifikasi yang diterima produsen**, dibandingkan dengan baseline yang transparan dan disesuaikan dengan mutu, musim, serta biaya.

KPI pendukung:
- Persentase volume dengan bukti mutakhir.
- Tingkat kepercayaan data EOZ.
- Konversi RFQ menjadi sampel dan pesanan.
- Volume kontrak yang benar-benar terpenuhi.
- Tingkat penolakan dan klaim.
- Ketepatan waktu pengiriman.
- Waktu dari buyer membayar sampai produsen menerima pembayaran.
- Tingkat pembelian ulang.
- Margin kontribusi setelah biaya langsung.

<a id="13-roadmap-implementasi"></a>
## 13. Roadmap implementasi

| Tahap | Fokus | Hasil |
|---|---|---|
| 1. Discovery | Audit repo, badan hukum, pasar dan data | Peta kondisi awal |
| 2. Fondasi data | Desa, produsen, koperasi, komoditas, musim | Profil pasokan |
| 3. EOZ MVP | Skor peluang, bukti, peta dan readiness gap | Zona yang dapat diperiksa |
| 4. Trade Desk | Buyer, RFQ, penawaran dan sampel | Kecocokan pasokan-permintaan |
| 5. Export Operations | Lot, mutu, kontrak, compliance, logistik | Transaksi ujung-ke-ujung |
| 6. Settlement | Pembayaran dan rekonsiliasi | Laporan hak produsen |
| 7. Replikasi | Perluasan berdasarkan hasil pilot | Ekspansi terkendali |

Target 16 minggu dalam [roadmap](docs/ROADMAP_16_WEEKS.md) adalah rencana awal untuk tim terfokus. Peluncuran hanya dilakukan bila seluruh gerbang legal, komersial, keamanan dan operasional lulus.

<a id="14-indikator-keberhasilan"></a>
## 14. Indikator keberhasilan

Jangan mengejar jumlah pin di peta atau listing yang tidak memiliki pasokan.

Keberhasilan JE-P3 diukur melalui:

- Profil komoditas yang bukti dan sumbernya jelas.
- Volume yang tersedia dan benar-benar dapat dipenuhi.
- Buyer yang terverifikasi dan kebutuhan tertulis.
- Sampel yang memenuhi spesifikasi.
- Kontrak yang terealisasi.
- Pengiriman tepat waktu.
- Penurunan penolakan produk.
- Settlement yang akurat dan cepat.
- Kenaikan nilai bersih produsen.
- Buyer dan pemasok yang bertransaksi kembali.

<a id="15-dokumentasi-proyek"></a>
## 15. Dokumentasi proyek

| Dokumen | Isi |
|---|---|
| [Dokumentasi utama](docs/README.md) | Indeks dan urutan membaca |
| [Dokumen 04 — Concept Paper PPP Universe](docs/04_WHITEPAPER_CONCEPT_PAPER_PPP_UNIVERSE.md) | Alasan, visi, arsitektur, regulasi dan roadmap ekosistem |
| [Export Opportunity Zoning](docs/EXPORT_OPPORTUNITY_ZONING.md) | Metode pemetaan dan penilaian |
| [SOP ekspor hulu–hilir](docs/EXPORT_HULU_HILIR_SOP.md) | Proses operasional |
| [Data Dictionary](docs/DATA_DICTIONARY.md) | Entitas dan data utama |
| [MVP Backlog](docs/MVP_BACKLOG.md) | Pekerjaan prioritas dan kriteria selesai |
| [Kontrak integrasi](docs/INTEGRATION_CONTRACT.md) | Batas integrasi dengan PPP Digital |
| [Roadmap 16 minggu](docs/ROADMAP_16_WEEKS.md) | Jadwal dan hasil tiap fase |
| [Source Review & Decisions](docs/SOURCE_REVIEW_AND_DECISIONS.md) | Keputusan arsitektur dan revisi asumsi lama |
| [Register 39 dokumen](docs/DOCUMENT_REGISTER_39.md) | Seluruh katalog dokumen strategis JE-P3 |

### Status proyek

| Area | Status |
|---|---|
| Konsep dan mandat | Sudah didefinisikan |
| Export Opportunity Zoning | Spesifikasi awal tersedia |
| SOP hulu–hilir | Draft operasional tersedia |
| Data dan buyer lapangan | Harus dikumpulkan dan diverifikasi |
| Implementasi aplikasi | Perlu audit source code |
| Pilot transaksi | Belum dibuktikan oleh dokumen ini |
| Kesiapan produksi | Belum disertifikasi |

Proyeksi dari dokumen lama harus diperlakukan sebagai aspirasi atau hipotesis sampai memiliki sumber, metode, tanggal dan pemeriksa yang dapat dipercaya.

### Cara berkontribusi

1. Baca concept paper, zoning specification dan MVP backlog.
2. Utamakan validasi data dan kebutuhan pengguna.
3. Jangan membuat klaim buyer, ekspor, sertifikasi, pendapatan atau dampak tanpa bukti.
4. Jangan memasukkan token, password, .env, data rekening, paspor atau data pribadi nyata ke Git.
5. Perubahan alur transaksi, pembayaran dan kepatuhan harus ditinjau pemilik yang berwenang.
6. Gunakan perubahan kecil, pengujian, dokumentasi dan Pull Request yang dapat ditinjau.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:147F79,55:145A8D,100:082B4A&height=135&section=footer" width="100%" alt="Ornamen penutup JE-P3" />

**JE-P3 — Jaringan Ekosistem Pengusaha Persatuan Pembangunan**

*Temukan potensi. Buktikan pasokan. Hubungkan pasar. Berbagi nilai dengan adil.*

[pppbisnis.com](https://pppbisnis.com) · [GitHub JE-P3](https://github.com/gunaracorp/pppbisnis) · [PPP Digital](https://pppdigital.id)

</div>
