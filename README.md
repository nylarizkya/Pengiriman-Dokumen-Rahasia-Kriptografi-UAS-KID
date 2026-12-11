# UAS Keamanan dan Integritas Data: Mengirim Dokumen Rahasia

**Kelompok 9** | S-1 Sains Data, Universitas Negeri Surabaya | Semester Gasal 2026/2027

Anggota:
- Nadhila Alya Azzahra (25031554051)
- Laurensia Fernanda Putri M. (25031554055)
- Vania Felicia Gita W. (25031554058)
- Nayla Rizky Amalia (25031554184)

## Deskripsi

Sistem kecil untuk mengirim dokumen secara aman dengan kriptografi. Dokumen hanya bisa dibuka oleh penerima yang berhak, dan penerima dapat memastikan dokumen benar berasal dari pengirim serta tidak diubah. Studi kasus yang dipakai: pengiriman surat keterangan aktif kuliah dan daftar nilai.

## Algoritma yang dipakai

| Primitif | Jenis kunci | Properti yang dijaga | Peran dalam sistem |
|---|---|---|---|
| AES-GCM (256 bit) | Simetris | Kerahasiaan dan integritas | Mengenkripsi isi dokumen |
| SHA-256 | Tanpa kunci | Integritas | Sidik jari dokumen |
| Ed25519 | Asimetris | Autentikasi dan nirsangkal | Tanda tangan kelompok pada dokumen |
| OpenPGP (Kleopatra) | Asimetris dan simetris | Kerahasiaan dan autentikasi | Mengirim laporan akhir ke email dosen |

## Isi notebook

| Bagian | Isi |
|---|---|
| A | Hash SHA-256 untuk semua file uji |
| B | Enkripsi dan dekripsi AES-GCM, skenario serangan 1 dan 2 |
| C | Pembuatan kunci dan tanda tangan digital Ed25519 |
| D | Verifikator (hanya memakai kunci publik), skenario serangan 3, 4, dan 5 |
| E | Paket dokumen: enkripsi lalu tanda tangan (*encrypt-then-sign*) |
| F | Ringkasan hasil skenario serangan |
| G | Kunci publik untuk GitHub |
| H | Pengiriman laporan ke dosen lewat Kleopatra (dikerjakan di luar notebook) |
| I | Challenge 1 (blockchain versi dokumen) dan Challenge 3 (ML-DSA) |

## File uji

1. `surat.txt`: surat keterangan aktif kuliah (teks)
2. `nilai.csv`: daftar nilai mata kuliah (CSV)
3. Draf laporan kelompok (PDF), diunggah lewat sel di notebook

## Cara menjalankan

1. Buka `PROJECT_AKHIR_KEAMANAN_DATA.ipynb` di Google Colab (atau Jupyter dengan Python 3.10+).
2. Jalankan semua sel dari atas ke bawah (Runtime, Run all). Library `cryptography` dan `dilithium-py` dipasang otomatis di sel pertama.
3. Saat sel unggah file muncul di Colab, pilih satu file PDF apa saja sebagai file uji ketiga. Di luar Colab, notebook membuat PDF sederhana secara otomatis.

Catatan: kunci privat dan kunci AES dibuat baru setiap notebook dijalankan, sehingga kunci publik yang ada di repo ini hanya cocok dengan tanda tangan dari sesi yang sama. Jangan menjalankan ulang bagian C kalau ingin tetap memakai kunci publik yang sudah diunggah.

## Kunci publik

| File | Kegunaan |
|---|---|
| `kunci_publik_Kelompok_9.pem` | Kunci publik Ed25519 kelompok, untuk memverifikasi tanda tangan di notebook |
| `kunci_publik_openpgp_Kelompok_9.asc` | Kunci publik OpenPGP kelompok, untuk memverifikasi tanda tangan pada laporan yang dikirim lewat email |

Catatan : Fingerprint OpenPGP : 6BB2 064A 20F4 6F2C 61B9 F9AD E8E6 6F12 840E 6463

**Kunci privat tidak diunggah ke repositori ini.** File `.gitignore` memuat `kunci_privat.pem` dan `*.enc`.

## Hasil pengujian skenario serangan

| No | Serangan | Hasil |
|---|---|---|
| 1 | Membaca file terenkripsi tanpa kunci | Isi tidak terbaca, file `.enc` berupa byte acak |
| 2 | Mengubah satu byte file terenkripsi | Dekripsi gagal (`InvalidTag`), perubahan terdeteksi |
| 3 | Mengubah dokumen bertanda tangan | Verifikasi tanda tangan gagal |
| 4 | Mengirim dokumen atas nama kelompok lain | Verifikasi dengan kunci publik kelompok asli gagal |
| 5 | Mengubah dokumen lalu menghitung ulang hash | Cek hash saja berhasil dikelabui, verifikasi tanda tangan menolak dokumen |

Output lengkap tiap skenario ada di notebook.

## Format paket dokumen

Urutan: **enkripsi dulu, lalu tanda tangan**.

```
tanda tangan (64 byte) | nonce (12 byte) | ciphertext + tag GCM (16 byte)
```

Tanda tangan Ed25519 dibuat atas gabungan `nonce + ciphertext + tag`. Penerima memeriksa tanda tangan lebih dulu dengan kunci publik pengirim, dan baru mendekripsi jika tanda tangan sah. Alasan lengkap ada di jawaban Tugas E.2 di notebook.

## Challenge yang dikerjakan

- **Challenge 1**: blockchain sederhana untuk mencatat hash setiap versi laporan, termasuk simulasi tiga serangan dan perbaikan dengan menandatangani kepala rantai.
- **Challenge 3**: perbandingan Ed25519 dan ML-DSA-65 (ukuran kunci, ukuran tanda tangan, dan waktu).
- Challenge 2 (tukar pesan dengan kelompok pasangan): [ISI "dikerjakan" atau "tidak dikerjakan"]

