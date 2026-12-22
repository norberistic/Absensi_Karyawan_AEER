# Cara pasang absensi AEER

## 1. Pasang kode di Apps Script

1. Buka spreadsheet [Sistem Absensi Karyawan](https://docs.google.com/spreadsheets/d/1e9APhDOsyQxmTFyPWGkdgqwkWy_0Y0TAN_JTKkm5ygg/edit), lalu klik **Extensions > Apps Script**. Kalau kode lama tersimpan di project lain, buka project itu dari https://script.google.com.
2. Ganti seluruh isi `Code.gs` dengan isi file `apps-script/Code.gs`, lalu simpan. Kalau kode lamanya masih dipakai, simpan salinannya dulu.
3. Pilih fungsi `setup` di toolbar, klik **Run**, lalu izinkan akses yang diminta.
4. Buka **Execution log**. Harus muncul link spreadsheet dan link folder foto tanpa error.

Pakai akun Google yang punya akses edit ke folder [ABSENSI](https://drive.google.com/drive/folders/18QMexT6J9CHAuq-ltMA4pN6bBdwI4VUw). Data masuk ke tab `Data_absensi`, foto masuk ke folder `Foto Absensi Karyawan`. `setup` menambah tiga kolom di kanan: Alamat, Akurasi_GPS_m, dan Waktu_Foto_HP.

## 2. Deploy

**Project lama (URL tetap sama):** Deploy > Manage deployments > pilih deployment yang URL-nya sama dengan `SCRIPT_URL` > ikon pensil > Version: **New version** > Deploy.

**Project baru, atau deployment lama tidak muncul di akun ini:** Deploy > New deployment > Web app > Deploy. Salin URL `/exec`, lalu ganti `SCRIPT_URL` di `index.html`. URL harus tetap satu baris.

Untuk keduanya, pengaturannya:
- Execute as: **Me**
- Who has access: **Anyone**

Cek: buka URL `/exec` di browser. Harus muncul `Server absensi AEER aktif`.

Setiap kali `Code.gs` diubah, ulangi langkah "New version".

## 3. Tes di laptop

Buka `index.html`, izinkan kamera dan lokasi, lalu kirim satu absen. Cek barisnya di spreadsheet dan fotonya lewat kolom Link_Foto.

## 4. Bagikan ke karyawan

Supaya bisa dibuka dari HP, `index.html` harus online lewat **https**, karena browser memblokir kamera dan GPS di http biasa. Salah satu cara gratis adalah GitHub Pages: buat repository public, upload `index.html` saja, lalu aktifkan di Settings > Pages.

## Yang perlu diketahui

- Cap waktu di foto memakai jam HP, yang bisa diubah pemiliknya. Patokan resminya kolom **Timestamp**. Kalau beda jauh dari **Waktu_Foto_HP**, patut dicek.
- Semua jam ditulis dalam WIB.
- GPS bisa dipalsukan dengan aplikasi fake GPS, dan form ini tidak mendeteksinya.
- Siapa pun yang punya link form bisa mengirim absen atas nama siapa saja, karena belum ada login.
- Yang bisa melihat data dan foto adalah orang yang punya akses ke folder ABSENSI. Untuk memberi akses ke HRD, bagikan folder itu.
- Tab `Rekap_bulanan` menghitung semua karyawan otomatis untuk bulan di sel B1. Jangan isi apa pun di bawah baris 4 kolom A-G, karena rumusnya akan error. Karyawan harus menulis nama dengan ejaan yang sama setiap kali absen supaya tidak terhitung sebagai orang berbeda.
