# MINUTES OF MEETING (MoM)

**Topik:** Review Feedback LIA, Pemetaan & Prioritas Phase 2, Penyesuaian Web SO, serta Perbaikan BaliFiber App & Web  
**Produk / Sistem:** LIA (BaliFiber AI Chatbot), Web SO (*Service Order*), & BaliFiber App / Web  
**Tanggal:** 27 November 2026  

---

## 1. Ringkasan Konteks & Status Saat Ini

### A. Fitur yang Sudah Tercover oleh LIA (*Existing*)
- **Billing & Pembayaran:** Cek Tagihan (*Billing*), *Dunning Done Payment* (sudah bayar namun internet masih lambat), Kode Pembayaran, *Double Payment*.
- **Kualitas & Gangguan Jaringan:** *Internet Down*, *Internet Performance*, Gangguan Massal.
- **Area & Infrastruktur Fisik:** Pengecekan Area, Perapihan Kabel/Tiang.

---

## 2. *Feedback* & Penguatan Fondasi LIA

- **Dashboard & *Channel*:** Menyediakan *dashboard* AI yang terhubung untuk pengguna dari BaliFiber Apps, Web, dan WhatsApp.
- **Konteks Pelanggan & *History* Chat:** Menambahkan data nama pelanggan dan kontak, serta memastikan *history* chat keseluruhan LIA dapat dilihat dan terbawa lintas sesi/kanal.
- ***Live Chat Handover*:** Meneruskan percakapan ke agen *live chat* dengan konteks identitas dan riwayat chat pelanggan agar agen tidak perlu mengulang pertanyaan.
- **Upload Foto (*Use Case* Tertentu):** Mengizinkan pelanggan mengunggah foto untuk kebutuhan spesifik (misalnya bukti lampu indikator perangkat, kondisi kabel/lokasi, atau kendala lapangan) dengan validasi format/ukuran file.

---

## 3. Pemetaan & Prioritas Phase 2 (LIA)

Cakupan Phase 2 mencakup fitur rencana awal serta item tambahan dari daftar *call type* tim CC (*Complain* & *Inquiry*) yang dikelompokkan berdasarkan ketergantungan sistem:

| Kategori | Fitur / *Use Case* Phase 2 | Catatan Teknis & Operasional |
| :--- | :--- | :--- |
| **A. Integrasi Perangkat & Jaringan (NOC / ACS / OLT)** | - *Restart* perangkat<br>- Cek gamas per OLT<br>- Pengecekan SSID atau Password (`52`)<br>- *Network - Down* (`21`) & *Network - Performance* (`22`)<br>- *Coax Cable issue* (`51`) & *After Instalation issue* (`50`)<br>- Perubahan Password/SSID (`46`, `47`, `48`) *(tertunda integrasi)*<br>- Kendala TV Premium (`19`, `20`) *(tertunda integrasi)* | - *Restart* perangkat & cek gamas per OLT diprioritaskan jika API/integrasi jaringan siap.<br>- Fitur yang masih terkendala integrasi perangkat (Password/SSID, TV Premium) disiapkan *fallback* ke *live chat* agen/SO.<br>- Manfaatkan *upload foto* untuk kendala instalasi/kabel/perangkat. |
| **B. *Billing*, Promo & Retensi** | - Kompensasi<br>- *Promo Retention*<br>- Penghapusan sisa tagihan *promo retention*<br>- Pengecekan promo berlangganan<br>- Tidak merasa berlangganan<br>- *Marketing - Dismantle* (`28`) & *Dismantle Dunning* (`43`) | - Wajib memiliki aturan *eligibility* yang jelas, validasi data tagihan, serta *audit trail* untuk kompensasi maupun penghapusan sisa tagihan.<br>- Alur *dismantle* dihubungkan dengan *promo retention* atau eskalasi agen retensi.<br>- Kasus *tidak merasa berlangganan* didukung data profil/kontak dan eskalasi cepat ke agen. |
| **C. Perubahan Layanan, *Add-On* & Akun** | - Perubahan paket: *Downgrade Internet* (`29`), *Upgrade* (`30`)<br>- TV Premium & *Bundle*: *Downgrade TV Premium* (`35`), *Downgrade TV Premium & Internet* (`36`), *Upgrade TV Premium* (`49`)<br>- *Add-On* STB & Perangkat: *Add On STB* (`34`), *Change Add On STB* (`37`), *Upgrade Beacon 2* (`54`)<br>- OTT & *Unicast*: *OTT Add On Package* (`55`), *Upgrade/Add On/Downgrade/Downgrade Add On OTT* (`39–42`), *Unicast* (`60`), *Upgrade/Add On/Downgrade/Unsubscribe Unicast* (`58–59`, `61–62`)<br>- *Molecol*: *Molecol - Akses* (`23`), *Molecol - Register* (`24`)<br>- Nonaktif sementara (`56`)<br>- Perubahan data pelanggan (`32` *Membership Update*) | - Selaraskan dengan perbaikan proses *package* di Web SO dan *upgrade/downgrade* di BaliFiber App.<br>- Gunakan pendekatan *intent* modular (misalnya pengelolaan *add-on* OTT/*Unicast*) dan pisahkan alur *inquiry*/simulasi dengan eksekusi perubahan.<br>- Validasi kelayakan paket dasar sebelum memproses *add-on* atau perubahan layanan. |
| **D. *Sales*, *Survey* & Penanganan Lapangan (SO)** | - *Relocation* (`45`) & *Relocation - Different address* (`44`)<br>- Permintaan berlangganan (`27` *Marketing - Registration*)<br>- *Site Survey* (`33`)<br>- *Marketing - Information Inquiry* (`26`) & *Referral* (`38`) | - Hubungkan dengan pengecekan *coverage* area dan penjadwalan kunjungan teknisi di Web SO.<br>- Bedakan aturan teknis/biaya antara relokasi dalam area/alamat yang sama vs. beda alamat. |

---

## 4. Perbaikan Web SO untuk Menunjang LIA

1. **Penugasan Waktu Teknisi (*Time Slot* & Area):** Menambahkan pengaturan slot waktu kunjungan teknisi berdasarkan zona/area dan kapasitas agar LIA dapat menampilkan slot tersedia dan membuat jadwal SO secara sinkron.
2. **Penyederhanaan Proses Menu CC:** Merapikan dan menyederhanakan alur kerja setiap menu CC di Web SO serta menyeragamkan status tiket/SO agar mendukung otomatisasi dan transparansi status di LIA.
3. **Perbaikan Proses *Package*:** Mempermudah alur pengecekan promo serta proses *upgrade* dan *downgrade* paket (termasuk aturan kelayakan, promo, dan efek tagihan) agar dapat diakses dan diproses secara konsisten melalui LIA.

---

## 5. Perbaikan di BaliFiber App & Web

1. **Fitur Notifikasi:** Menyediakan notifikasi di aplikasi agar pelanggan menerima informasi penting secara tepat waktu (misalnya status tiket/SO, jadwal kunjungan teknisi, tagihan/pembayaran, atau info gangguan/perubahan layanan).
2. ***Login* BaliFiber Web *by Role*:** Mengatur akses *login* di BaliFiber Web berdasarkan peran (*role*) pengguna untuk memastikan hak akses, tampilan menu, dan keamanan data sesuai kewenangan masing-masing *role*.
3. **Reset *User*, *Password* & SSID *by Apps*:** Memungkinkan pelanggan melakukan pengaturan/reset *username*, *password* Wi-Fi, dan SSID secara mandiri melalui aplikasi, sekaligus membantu mengurangi beban permintaan serupa di LIA/CC.
4. ***Upgrade* & *Downgrade by Apps*:** Memfasilitasi proses *upgrade* maupun *downgrade* paket langsung melalui aplikasi dengan alur yang selaras dengan logika paket dan promo di Web SO/LIA.

---

## 6. *Action Items* & Tindak Lanjut

- [ ] **Tim Produk & CC:** Finalisasi prioritas *sprint* Phase 2, aturan bisnis (*eligibility* kompensasi/retensi, aturan *upgrade/downgrade* lintas *channel* App/LIA/Web SO, serta *use case* wajib *upload foto*).
- [ ] **Tim *Engineering* (LIA & Integrasi):** Melengkapi *dashboard* lintas *channel*, profil nama/kontak, *history* chat, *handover* agen, serta memetakan kesiapan API/integrasi (NOC/OLT/ACS/billing/SO).
- [ ] **Tim *Engineering* (Web SO):** Mengimplementasikan *assign time slot* teknisi per area, penyederhanaan menu CC, dan perbaikan alur *package* (promo, *upgrade*, *downgrade*).
- [ ] **Tim *Engineering* (BaliFiber App & Web):** Mengembangkan fitur notifikasi di App, *login* BaliFiber Web *by role*, reset *user/password/SSID by Apps*, serta *upgrade/downgrade by Apps* yang tersinkronisasi dengan sistem *backend*/*Web SO*.
