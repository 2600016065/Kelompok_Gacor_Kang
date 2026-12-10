# D2 — System & Solution Design

**Project**: Digital Problem Framing Mini Project — CleanWave Laundry
**Tim**: Gacor Kang | **Tanggal**: [10/12/2026] | **Versi**: [v1.0]
**Template**: TPL-02

> Worksheet terkait: WS05, WS06, WS07

---

## 1. Daftar Kebutuhan (User Story)

| # | User Story | Prioritas |
|---|---|---|
| 1 | Sebagai pemilik/kasir CleanWave Laundry, saya ingin mencatat penerimaan cucian (memilih jenis layanan kiloan/satuan, memasukkan berat/jumlah, memilih pembayaran DP/lunas, tunai/QRIS) dan mencetak nota atau mengirim bukti transaksi via WhatsApp sehingga penerimaan pesanan lebih cepat, terstruktur, bebas salah hitung, dan tidak ada risiko nota fisik hilang. | sedang |
| 2 | sebagai Pemilik / Staf Operasional Laundry, saya ingin menambah dan memperbarui status pencatatan stok harian, sehingga Staf dapat memantau jumlah stok harian dengan jelas sehingga masalah kehabisan stok secara mendadak bisa teratasi  | tinggi | 
| 3 | sebagai pemilik usaha, saya ingin melihat ringkasan pendapatan harian, sehingga omzet dapat dipantau tanpa menghitung dan mencocokkan nota kertas secara manual setiap malam. | sedang |

## 2. Kriteria Penerimaan

| # | Kriteria Penerimaan (terukur & dapat diuji) |
|---|---|
| 1 | Given kasir di layar transaksi penerimaan; When kasir memasukkan nama pelanggan, memilih "Cuci Komplit Kiloan", memasukkan berat 4 kg, dan menekan "Simpan Transaksi"; Then sistem menyimpan transaksi, menghitung total otomatis (4 kg × Rp7.000 = Rp28.000), menerbitkan nomor resi unik, dan siap mencetak nota. |
| 2 | Given kasir mengisi form; When berat yang dimasukkan ≤ 0 kg; Then sistem menolak penyimpanan dan menampilkan pesan "Berat cucian tidak valid". |
| 3 | Given cucian berstatus Antrean; When staf mengubah status; Then status berubah mengikuti urutan Antrean → Diproses → Selesai → Diambil dan tercatat di data transaksi. |

## 3. Success Metrics

| Metrik | Baseline (Sekarang) | Target | Cara Mengukur |
|---|---|---|---|
| Durasi pelayanan transaksi per pelanggan | 2 menit | ≤ 2 menit (dipertahankan; dinilai sudah efisien) | Rata-rata dari 3–5 sampel transaksi |
| Pembaruan pencatatan stok barang | Stok akhir tidak diketahui | Stok akhir diketahui | pencatatan stok harian |

## 4. Desain Solusi

### 4.1 Konsep Solusi (ringkasan)

_[Satu paragraf bagaimana prototipe menjawab masalah dari D1]_

### 4.2 Peta Komponen (IPO)

```
Input  ──▶  Proses  ──▶  Output
  │                           │
  └───── Data/Penyimpanan ────┘
```

- **Input**: Data pelanggan (nama, no. WA); jenis layanan (cuci komplit / kering / setrika / prioritas pelanggan); berat (kg) atau jumlah satuan; cara bayar (DP/lunas) dan metode (tunai/QRIS); pembaruan status cucian; tanggal laporan; data pengambilan cucian.
- **Proses**: Validasi input; hitung total = berat × tarif per kg (contoh Rp7.000/kg); hitung sisa pembayaran jika DP; buat nomor resi dan nota; ubah status cucian; verifikasi pelunasan saat pengambilan; rekap pemasukan (tunai + QRIS) dan total kg terproses.
- **Output**: Nota penerimaan (cetak/WhatsApp); notifikasi error/penguncian serah-terima; struk pelayanan selesai; dashboard laporan keuangan harian/mingguan/bulanan dan ringkasan transaksi per kasir.
- **Data/Penyimpanan**: simpan data transaksi baru ke tabel transaksi dan tabel data cucian pada data aplikasi

### 4.3 Flowchart & Pseudocode

_[Tempel flowchart di `assets/` dan tulis pseudocode di bawah]_

```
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

## 5. Hasil Validasi Pemilik Usaha

- **Tanggal validasi**: 11/11/2026
- **Feedback pemilik**: Pemilik menyetujui rumusan kebutuhan fungsional
- **Perubahan setelah validasi**: [...]

---

**Status**: ⬜ Draf → ⬜ Review Tim → ⬜ Validasi Pemilik → ⬜ Final (GATE 1)
