---
name: kualitas-video-ai-hd
description: Memandu agar video yang dibuat dengan AI terlihat nyata dan tajam dalam HD atau lebih tinggi, meliputi pemilihan model, gambar referensi, prompt sinematik, negative prompt, upscaling, interpolasi frame, perbaikan wajah, color grading, audio, dan pengaturan ekspor. Gunakan skill ini setiap kali pengguna ingin video AI terlihat realistis, tajam, jernih, sinematik, berkualitas tinggi, 1080p, 4K, atau bebas dari cacat seperti wajah aneh, tangan rusak, blur, dan gerakan patah-patah, bahkan jika pengguna tidak menyebut kata "kualitas".
---

# Kualitas Video AI: Nyata dan HD

Skill ini membantu video AI terlihat nyata dan tajam. Claude tidak merender video secara langsung, jadi skill ini memandu pemilihan alat, pengaturan, dan langkah pascaproduksi yang dilakukan pengguna.

## Prinsip utama

1. **Kualitas dimulai dari input.** Model, gambar referensi, dan prompt menentukan sebagian besar hasil akhir.
2. **Pascaproduksi menentukan ketajaman.** Upscaling, interpolasi, dan grading sering membuat perbedaan besar.
3. **Seleksi lebih efektif daripada perbaikan.** Buat beberapa versi per shot dan pilih yang terbaik.
4. **Realisme bukan berarti berlebihan.** Hindari efek yang membuat wajah terlihat plastik atau warna terlalu jenuh.

## Alur kerja

### Tahap 1: Pilih model dan resolusi

- Pilih model video terbaru yang mendukung output 1080p atau lebih
- Cek resolusi native model. Beberapa model hanya menghasilkan 720p, dan itu perlu di-upscale
- Cek durasi maksimum per klip dan jumlah frame per detik yang didukung

Jika pengguna belum memilih alat, tanyakan kebutuhan utama: apakah lebih penting realisme wajah, gerakan kamera, atau ketajaman gambar.

### Tahap 2: Siapkan gambar referensi

Jika memakai image-to-video:

- Gunakan gambar beresolusi tinggi, minimal 1024 piksel di sisi terpendek
- Pastikan gambar tajam, tidak buram, dan pencahayaannya jelas
- Hindari gambar yang sudah di-upscale berlebihan karena artefaknya akan ikut terbawa
- Gunakan satu gambar referensi karakter yang sama untuk semua shot karakter tersebut

### Tahap 3: Tulis prompt sinematik

Tambahkan istilah yang membantu model memahami kualitas visual. Gunakan urutan ini:

```
[Jenis shot] + [subjek dengan ciri tetap] + [aksi] + [latar] + [lensa dan kedalaman] + [cahaya] + [gaya] + [gerakan kamera]
```

Contoh:

```
Medium close-up, wanita 25 tahun dengan rambut pendek cokelat dan jaket denim,
tersenyum tipis di kafe pagi, lensa 85mm dengan kedalaman bidang dangkal,
cahaya golden hour dari jendela kiri, gaya sinematik realistis dengan tekstur
kulit alami, kamera bergerak perlahan dolly in
```

Contoh istilah yang berguna:

- **Lensa**: 35mm (natural), 50mm (mirip mata manusia), 85mm (potret)
- **Cahaya**: golden hour, softbox, cahaya jendela, rim light
- **Gaya**: photorealistic, cinematic, natural skin texture, film grain ringan
- **Gerakan kamera**: static, dolly in, pan perlahan, handheld ringan

Hindari kata yang terlalu umum seperti "bagus" atau "keren" karena tidak membantu model.

### Tahap 4: Negative prompt

Jika alat mendukung negative prompt, tambahkan hal yang harus dihindari:

```
blur, low resolution, artefak, tangan cacat, jari berlebih, wajah berubah,
flicker, distorsi, watermark, teks, gerakan patah-patah, kulit terlalu halus
```

### Tahap 5: Seleksi hasil

- Buat 2 sampai 4 variasi untuk setiap shot penting
- Pilih berdasarkan kriteria: konsistensi wajah, kewajaran gerakan, dan kebersihan tepi objek
- Jika ada cacat kecil, coba perbaiki dengan prompt yang lebih spesifik sebelum mengganti seluruh shot

### Tahap 6: Upscaling

Upscaling sering menjadi kunci HD. Terapkan setelah shot dipilih:

- Naikkan dari 720p ke 1080p, atau dari 1080p ke 4K jika dibutuhkan
- Gunakan alat upscaling video yang mendukung pengurangan noise dan penajaman detail
- Terapkan penajaman secara bertahap. Penajaman berlebihan membuat tepi terlihat kasar

### Tahap 7: Interpolasi frame

- Naikkan frame rate ke 30 atau 60 fps untuk gerakan yang lebih halus
- Gunakan interpolasi untuk shot dengan gerakan kamera atau objek yang banyak
- Periksa hasilnya. Interpolasi kadang menimbulkan artefak pada objek yang bergerak cepat

### Tahap 8: Perbaikan wajah dan detail

- Gunakan alat restorasi wajah untuk memperbaiki mata, gigi, dan tekstur kulit
- Terapkan dengan kekuatan rendah agar wajah tetap natural
- Periksa juga tangan, teks di latar, dan tepi rambut karena area ini sering bermasalah

### Tahap 9: Color grading dan film grain

- Samakan warna dan kontras di seluruh shot agar video terlihat konsisten
- Tambahkan film grain ringan untuk menyamarkan artefak kecil dan memberi kesan sinematik
- Jika pengguna memakai DaVinci Resolve, versi gratisnya cukup untuk grading dasar
- Hindari saturasi berlebihan dan kontras yang terlalu tinggi

### Tahap 10: Audio yang mendukung realisme

- Pastikan dialog jernih dan volume seimbang dengan musik
- Tambahkan ruang suara (reverb) yang sesuai lokasi, misalnya ruang kecil atau kafe
- Sinkronkan efek suara dengan gerakan, misalnya langkah kaki atau pintu

Untuk pembuatan suara dan pengaturan karakter, gunakan skill suara-konsisten-video-ai.

### Tahap 11: Pengaturan ekspor

- Resolusi: 1920x1080 (1080p) atau 3840x2160 (4K)
- Frame rate: 24 fps untuk kesan sinematik, 30 fps untuk konten umum, 60 fps untuk gerakan sangat halus
- Codec: H.264 untuk kompatibilitas luas, H.265 untuk ukuran file lebih kecil
- Bitrate: sekitar 20 Mbps untuk 1080p dan 40 Mbps atau lebih untuk 4K
- Ekspor sebagai MP4 dengan audio AAC

### Tahap 12: Daftar periksa kualitas

Sebelum menyerahkan video, periksa:

- [ ] Wajah dan tangan tidak berubah atau cacat di seluruh shot
- [ ] Detail tepi, rambut, dan teks di latar tajam
- [ ] Gerakan halus tanpa flicker atau patah-patah
- [ ] Warna dan kontras konsisten antarshot
- [ ] Tidak ada artefak kompresi yang terlihat
- [ ] Audio jernih dan sinkron dengan gambar
- [ ] Resolusi dan bitrate sesuai tujuan platform

## Batasan

- Jangan membuat video yang meniru orang sungguhan tanpa izin, terutama untuk penipuan atau konten yang menyesatkan
- Jika pengguna ingin membuat konten deepfake tokoh publik, tolak dan tawarkan karakter fiktif sebagai gantinya
- Jika alat yang tersedia tidak mendukung fitur tertentu, beri tahu pengguna dan sarankan alternatif
- Nama alat dan fiturnya cepat berubah. Periksa dokumentasi terbaru sebelum mengandalkan detail teknis tertentu

## Ringkasan

Untuk video AI yang nyata dan HD, urutannya: model dan referensi yang baik, prompt sinematik, seleksi hasil, upscaling, interpolasi, perbaikan wajah, grading, audio, lalu ekspor dengan bitrate yang cukup.
