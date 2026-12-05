# TUGAS UJIAN AKHIR SEMESTER (UAS)

**Mata Kuliah:** Desain Web

**Program Studi:** Sains Data

**Bentuk Luaran:** Dashboard Web Interaktif + Video Presentasi/Demo (YouTube) + Laporan Hasil (PDF)

---

## 1. Deskripsi & Tujuan Tugas

Mahasiswa merancang dan membangun **dashboard web visualisasi data** berbasis data riil menggunakan struktur berkas web standar (`index.html`, `style.css`, `script.js`, dan `dataset.json`). Tugas ini melatih mahasiswa mengolah dataset menjadi format terstruktur, menyusun tata letak antarmuka yang informatif dan proporsional, membangun alur cerita data (*data storytelling*) dari metrik ringkas hingga *insight* dan kesimpulan, serta memaparkannya secara runtut dan konsisten di video maupun laporan hasil.

---

## 2. Pilihan Topik Proyek Dashboard

Setiap kelompok memilih **satu** topik berikut:

1. **Dashboard Penjualan E-commerce**
2. **Sistem Informasi Rumah Sakit**
3. **Analisis Data Penduduk**
4. **Dashboard Harga Saham**
5. **Sistem Manajemen Inventaris**
6. **Dashboard Analisis Cuaca**
7. **Dashboard Pemantauan Penyakit** (dapat memilih COVID-19 atau penyakit lain seperti penyakit jantung, penyakit paru-paru, TBC, diabetes, ISPA, dll. sesuai ketersediaan dataset)

---

## 3. Ketentuan Kelompok & Sumber Dataset Riil

### A. Pembagian Kelompok

* Dikerjakan secara **berkelompok (2 orang per kelompok)**.
* Kedua anggota wajib berkontribusi dalam pengolahan data, pengembangan dashboard, pembuatan video, dan penyusunan laporan.

### B. Sumber Data Riil

Dataset yang digunakan wajib bersumber dari data riil melalui portal berikut:

* **Open Data Jawa Tengah:** `[https://data.jatengprov.go.id/](https://data.jatengprov.go.id/)`
* **Portal Satu Data Indonesia:** `[https://data.go.id/](https://data.go.id/)`
* **OpenWeatherMap (Cuaca):** `[https://openweathermap.org/](https://openweathermap.org/)`
* **Kaggle Datasets:** `[https://www.kaggle.com/datasets](https://www.kaggle.com/datasets)`

Dataset awal (CSV, XLSX, atau respons API) dapat dikonversi dan disesuaikan ke dalam format `dataset.json` agar dapat dimuat dan diolah oleh dashboard.

> **Catatan Teknis Menjalankan `dataset.json`:** Saat mendemonstrasikan dashboard atau mengambil *screenshot*, jalankan proyek melalui *local server* (misalnya *Live Server* di VS Code) agar pemuatan `dataset.json` berjalan normal dan tidak terhambat pembatasan protokol `file://` pada peramban.

---

## 4. Konten & Alur *Data Storytelling* Dashboard

Dashboard tidak sekadar menampilkan komponen visual terpisah, tetapi harus disusun sebagai satu cerita data yang runtut:

* **Ringkasan KPI (*Key Performance Indicators*):** Kartu indikator utama di bagian atas untuk memberi gambaran cepat kondisi data (misalnya total kasus/transaksi/populasi, rata-rata, nilai tertinggi/terendah, atau perubahan periode sesuai topik).
* **Konteks & Perbandingan Data:** Visualisasi (grafik/tabel/filter) yang memperlihatkan pola, tren waktu, komposisi kategori, atau perbandingan antarwilayah/kelompok agar pembaca memahami *mengapa* angka pada KPI bisa muncul.
* **Penyorotan Pola & Anomali:** Bagian atau interaksi yang membantu pengguna melihat puncak lonjakan, penurunan tajam, kategori dominan, atau perbedaan signifikan pada data.
* ***Insight* & Kesimpulan:** Ringkasan temuan utama dari visualisasi data serta kesimpulan/implikasi praktis yang dapat ditarik dari data tersebut (baik langsung di bagian kesimpulan/ringkasan dashboard maupun diperjelas pada pemaparan video dan laporan PDF).

---

## 5. Struktur Berkas Proyek

Seluruh berkas diletakkan langsung di dalam satu folder proyek:

```bash
dashboard-covid19
|_ index.html
|_ style.css
|_ script.js
|_ dataset.json

```

---

## 6. Ketentuan Pengumpulan

### A. Video Presentasi & Demo (YouTube)

* Diunggah ke **YouTube** dengan durasi **minimal 10 menit**.
* Harus menampilkan **slide presentasi** dan **orang yang mempresentasikan**.
* Kedua anggota kelompok sebaiknya ikut memaparkan materi maupun demo secara proporsional agar kontribusi masing-masing terlihat jelas.
* Poin-poin yang wajib disampaikan pada video:
1. **Perkenalan langsung (*fullface*):** Memperkenalkan diri (Nama & NIM kedua anggota) serta judul dan topik dashboard.
2. **Latar belakang, tujuan & sumber data:** Menjelaskan latar belakang masalah, tujuan pembuatan dashboard, asal data (diambil dari mana), serta proses penyiapan `dataset.json`.
3. **Presentasi & demo per bagian dashboard:** Menampilkan slide serta mendemonstrasikan bagian-bagian dashboard (`index.html`, `style.css`, `script.js`) mulai dari KPI, visualisasi/perbandingan/interaksi, hingga *insight* data yang membentuk alur cerita (*storytelling*).
4. **Kesimpulan:** Menyampaikan kesimpulan/penutup dari hasil proyek, *insight* utama, dan visualisasi data.



### B. Laporan Hasil (PDF)

* Dikumpulkan dalam bentuk **PDF** per kelompok.
* **Halaman Cover / Depan:** Memuat nama lengkap dan NIM kedua anggota, judul proyek, tautan video YouTube, serta *screenshot* halaman utama yang **proporsional**.
* Isi laporan memuat poin-poin yang sejalan dengan yang disampaikan di video (meskipun gaya penyampaian video dan laporan berbeda, poin informasinya sama):
1. **Latar belakang, tujuan & sumber data:** Menjelaskan latar belakang masalah, tujuan pembuatan dashboard, asal data (diambil dari mana), serta proses penyiapan `dataset.json`.
2. **Penjelasan per bagian:** Uraian tiap bagian dashboard (`index.html`, `style.css`, `script.js`, kartu KPI, visualisasi/fitur, alur cerita data, dan *insight* datanya). Dapat dilengkapi *screenshot* bagian/komponen tertentu agar penjelasan lebih jelas, dengan menjaga proporsi gambar agar tidak gepeng atau terpotong.
3. **Kesimpulan:** Ringkasan kesimpulan hasil pengembangan dashboard, *insight* utama, dan visualisasi data.



---

## 7. Kriteria Penilaian

| Aspek Penilaian | Bobot | Fokus Evaluasi |
| --- | --- | --- |
| **Data & Implementasi Dashboard** | 35% | Dataset riil di `dataset.json`, struktur berkas flat (`index.html`, `style.css`, `script.js`, `dataset.json`), KPI, & fungsi visualisasi/interaksi. |
| **Desain & *Data Storytelling*** | 25% | Tata letak proporsional (`style.css`), keterbacaan, alur cerita data yang runtut, serta *insight* hingga kesimpulan. |
| **Video Presentasi & Demo (YouTube)** | 25% | Durasi min. 10 menit, perkenalan *fullface*, slide + orang tampil, porsi bicara proporsional, poin selaras, & kesimpulan runtut. |
| **Laporan Hasil (PDF)** | 15% | Poin informasi selaras dengan video, cover memuat nama + NIM & *screenshot* proporsional, & kejelasan uraian/visual per bagian. |
