# **WORKBOOK: LEMBAR KERJA MAHASISWA (WS07)**

## **Simple Solution Design — IPO, Flowchart & Pseudocode**

---

### **INFORMASI UTAMA**

* **Mata Kuliah**: Konsep Sistem Informasi (KSI)  
* **Kerangka Kerja**: Project-Based Learning (PBL) Level 1  
* **Learning Moment**: *Fase 4: Design (Minggu 5–6)*  
* **Sub-CPMK / SFIA**: S-03.1 (Intermediate) \| SFIA ARCH L2, DESN L2  
* **Keterkaitan Deliverable**: Sumber utama pembuatan **Deliverable D2 (System & Solution Design \- TPL-02)**  
* **Phase Lead**: **Mahasiswa D** (*Phase Lead 4 — Design*)

---

### **RUANG KERJA TIM (WORKSPACE)**

#### **1\. IDENTIFIKASI KELOMPOK & SOLUSI**

* **Nama Tim**: Gacor\_Kang  
* **Nama UMKM Mitra**: CleanWave Laundry  
* **Judul Solusi SI**: manajemen operational & transaksi kasir laundry   
* **Phase Lead 4 (Design)**: Muhammad Ilham

---

#### **2\. PEMETAAN ARSITEKTUR 4 LAPISAN SI (M05)**

Petakan solusi Anda ke dalam 4 lapisan arsitektur terintegrasi:

| Lapisan Arsitektur | Komponen Solusi Tim | Keterangan & Batasan |
| :---- | :---- | :---- |
| **1\. Process Layer** *(Alur Kerja To-Be)* | penerimaan cucian, ditimbang, dihitung, transaksi bayar, cetak nota, pencucian, hingga pengambilan barang.  | Alur transaksi kasir To-Be yang lebih efisien dibanding *As-Is*. |
| **2\. Data Layer** *(Struktur Data Logis)* | data: Tabel Pelanggan, Tabel Layanan kiloan/satuan, tabel transaksi laundry, harga prioritas pelanggan  | Entitas data: Tabel Menu/Produk, Tabel Transaksi, & Tabel Stok. |
| **3\. Application Layer** *(Modul Program)* | Modul utama: login karyawan/pemilik, input pesanan & timbangan, hitung harga pakaian, lacak status cucian, & hitung pendapatan | Modul Utama: Login, Input Transaksi, Hitung Total/Diskon, & Rekap. |
| **4\. Infrastructure Layer** *(Perangkat Fisik)* | Hardware: berbentuk aplikasi tetapi hanya bisa diakses smartphone android & web untuk ios, timbangan digital Network: wifi,jaringan data OS: android/windows/ios  | Hardware: Laptop/Tablet POS; Net: Wi-Fi/4G; OS: Windows/Android. |

---

#### **3\. SPESIFIKASI IPO (INPUT \- PROCESSING \- OUTPUT \- STORAGE \- CONTROL)**

##### **Fitur Fungsional Utama 1: transaksi penerimaan cucian baru & penerbitan nota** 

* **Input**: data pelanggan (nama, no wa), jenis layanan (cuci komplit/kering/setrika/prioritas pelanggan), berat cucian (kg) atau jumlah satuan, cara bayar (dp/lunas), metode pembayaran (tunai/qris).   
* **Processing**: hitung total bayar \= berat (kg) × harga per (kg), hitung total bayar/kurang berapa (jika dp), buat nota.   
* **Output**: nota penerimaan cucian, nama pelanggan  
* **Storage**: simpan data transaksi baru ke tabel transaksi dan tabel data cucian pada data aplikasi   
* **Control (Error Handling)**: jika berat input kurang dari 0kg, tampilkan "berat cucian tidak valid". jika nomor wa tidak sesuai, minta input ulang

##### **Fitur Fungsional Utama 2: rekapitulasi laporan laba & pengambilan cucian harian** 

* **Input**: tanggal laporan (harian/mingguan), nota / input data saat pengambilan cucian.   
* **Processing**: verifikasi status sisa pembayaran, ubah status cucian menjadi “selesai”. rekap: hitung total transaksi (tunai \+ qris), hitung total pemasukan dan total kg terproses.   
* **Output**: tampilan laporan keuangan harian di menu dashboard owner, ringkasan transaksi per kasir, struk pelayanan selesai   
* **Storage**: perbarui total transaksi (status bayar \= lunas, status barang \= diambil, tanggal ambil) dan rekapitulasi ke tabel laporan harian   
* **Control (Error Handling)**: jika pelanggan mencoba mengambil cucian tetapi status belum lunas (ada sisa dp), sistem mengunci proses serah-terima dan memunculkan notifikasi ‘’pelanggan belum melunasi sisa pembayaran’’

---

#### **4\. DIAGRAM ALIR (FLOWCHART) LOGIKA PROGRAM**

*Petunjuk: Gambarkan diagram alir terstruktur menggunakan simbol standar (Persegi Panjang \= Proses, Belah Ketupat \= Keputusan IF-ELSE, Jajar Genjang \= Input/Output, Oval \= Start/End). Lampirkan hasil gambaran digital/foto kertas A3 di bawah ini.*

```
https://drive.google.com/file/d/11sLjBKasP4D9FbWf16qdoTbTJMQJ_WaZ/view?usp=drive_link
```

---

#### **5\. PSEUDOCODE TERSTRUKTUR (INDEPENDEN TEKNOLOGI)**

Tuliskan kode semu terstruktur (*pseudocode*) untuk modul logika utama solusi Anda:

```py
# ALGORITMA Transaksi_Sistem_Laundry

# --- Kamus Data & Inisialisasi ---
tarif_per_kg = 7000.0  # Contoh tarif per kg

# --- Tahap Input Data Pesanan ---
nama_pelanggan = input("Nama Pelanggan: ")
nomor_wa = input("Nomor WA: ")
berat_kg = float(input("Berat Cucian (kg): "))
jenis_layanan = input("Jenis Layanan (Cuci/Kering/Setrika): ")

# --- Tahap Perhitungan Biaya & Pembayaran Awal ---
total_biaya = berat_kg * tarif_per_kg
print(f"\nTotal Biaya: Rp {total_biaya:,.2f}")

jumlah_bayar = float(input("Jumlah Bayar / DP: "))
if jumlah_bayar >= total_biaya:
    status_pembayaran = "Lunas"
    sisa_pembayaran = 0.0
else:
    status_pembayaran = "Belum Lunas"
    sisa_pembayaran = total_biaya - jumlah_bayar

print(f"\nNota Pembayaran (DP / Lunas) - Status: {status_pembayaran}")
print(f"Sisa Pembayaran: Rp {sisa_pembayaran:,.2f}")

# --- Tahap Pemrosesan Cucian ---
print(f"\n[PROSES] Memproses cucian ({jenis_layanan}) untuk {nama_pelanggan}...")
status_pesanan = "Selesai Diproses"
print(f"Status Pesanan saat ini: {status_pesanan}")

# --- Tahap Verifikasi & Pengambilan Cucian ---
print(f"\nVerifikasi pengambilan untuk status pembayaran: {status_pembayaran}")
if status_pembayaran == "Lunas":
    print("Serahkan Cucian ke Pelanggan")
else:
    print(f"Tagih Sisa Pembayaran dari Pelanggan: Rp {sisa_pembayaran:,.2f}")
    pembayaran_pelunasan = float(input("Masukkan Nominal Pembayaran Pelunasan: "))
    if pembayaran_pelunasan >= sisa_pembayaran:
        status_pembayaran = "Lunas"
        sisa_pembayaran = 0.0
        print("Pembayaran Lunas! Serahkan Cucian ke Pelanggan")
    else:
        print("Pembayaran kurang! Cucian belum dapat diserahkan.")

# --- Tahap Pembaruan Sistem ---
if status_pembayaran == "Lunas":
    status_transaksi = "Diambil/Selesai"
    print(f"Status Transaksi: {status_transaksi}")
    print("Tunjukkan Nota & Terima Cucian")


```

---

### **CHECKLIST REFLEKSI & PENGESAHAN WS07**

- [ ] Arsitektur 4 lapisan SI telah terdefinisi konsisten.  
- [ ] Tabel IPO mencakup kriteria *Storage* dan *Control* (penanganan eror).  
- [ ] Flowchart menggambarkan logika percabangan (*IF-ELSE*) dan perulangan (*Loops*) tanpa *infinite loop*.  
- [ ] Pseudocode terstruktur dengan rapi dan independen terhadap bahasa pemrograman.  
- [ ] Form **TPL-07 (AI Usage Disclosure & Verification Note)** telah dilampirkan.

**Tanggal Pengesahan**: 11 November 2026  
**Tanda Tangan Phase Lead 4 (Design)**: Muhammad ilham  
**Tanda Tangan Dosen Pembimbing / Coach**: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_