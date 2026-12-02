# 10 Skill AI Berikutnya (Batch 3) — Prompt, Edit, QC & Iklan

Sepuluh skill AI berikutnya dari seri **Berbagi Skill AI** oleh eratestnet — batch ke-3. Semuanya soal bikin video yang lebih bagus: menulis prompt yang tepat, mengedit dengan FFmpeg, mengecek kualitas sebelum video dikirim, sampai bikin video penjelasan dan iklan. Semuanya bisa langsung kamu coba.

> Video pembahasannya: seri tutorial eratestnet "Berbagi Skill AI" (Episode 6 dan Episode 7).

## Daftar skill

| No | Skill | Isinya | Satu contoh konkret |
|----|-------|--------|---------------------|
| 1 | `video-prompting-guide` | Teknik menulis prompt video AI yang efektif: jenis shot, gerakan kamera, pencahayaan, pacing, kata kunci gaya, dan negative prompt — untuk Veo, Kling, Runway, Pika, Sora, dan lainnya. | Prompt "[Shot]+[Subjek]+[Aksi]+[Latar]+[Lensa]+[Cahaya]". |
| 2 | `kualitas-video-ai-hd` | Bikin video AI terlihat nyata dan tajam dalam HD: pilih model, gambar referensi, prompt sinematik, negative prompt, upscaling, interpolasi frame, perbaikan wajah, color grading, sampai ekspor. | Upscale 720p ke 1080p + grading biar tajam dan nyata. |
| 3 | `ffmpeg-video-editor` | Mengubah permintaan edit video berbahasa sehari-hari menjadi perintah FFmpeg: potong, trim, konversi, kompres, ubah rasio aspek, ekstrak audio, dan lainnya. | Potong, kompres, dan ubah rasio video dengan satu perintah. |
| 4 | `verify_rendered_video_before_delivery` | Memeriksa video hasil render sebelum dikirim: ukur file-nya dulu, lalu sampling frame dan suara — tahan pengiriman sampai semua cek blocking lolos. | Cek frame awal-tengah-akhir sebelum video dikirim. |
| 5 | `dry_run_video_plan_before_render` | Simulasi rencana video beat demi beat sebelum render: kunci input, audit gambar referensi, dan tahan render kalau ada pelanggaran kritis. | Simulasi rencana dulu; kalau ada yang bentrok, jangan render. |
| 6 | `explainer-video-guide` | Panduan produksi video penjelasan: rumus naskah, aturan pacing, perencanaan scene, dan pipeline multi-tool — untuk demo produk, tutorial, dan onboarding. | Rumus naskah explainer: masalah → cara kerja → ajakan. |
| 7 | `ai-marketing-videos` | Bikin video marketing AI untuk iklan, promo, peluncuran produk, dan konten brand: visual Veo/Seedance/Wan/FLUX, voice-over Kokoro. | Video iklan produk pakai Veo + voice-over Kokoro. |
| 8 | `video-ad-specs` | Bikin iklan video dengan spesifikasi tepat per platform (TikTok, Instagram, YouTube, Facebook, LinkedIn): dimensi, batas durasi, kerangka AIDA, dan syarat caption. | Iklan TikTok 9:16, 15 detik, pakai kerangka AIDA. |
| 9 | `reference-short-teardown` | Membedah video pendek referensi (TikTok, Reels, Shorts) menjadi angka gaya yang terukur: tempo, caption, kamera, struktur beat, audio — plus apa yang boleh ditiru dari formatnya. | Bedah video viral: tempo, caption, dan struktur beat-nya. |
| 10 | `video-understand` | Kemampuan memahami video dengan z-ai-web-dev-sdk: menganalisis isi video, gerakan dan urutan waktu, mengambil informasi dari frame, dan mendeskripsikan adegan. | Tanya ke AI: "apa yang terjadi di video ini?" dan dijawab. |

## Cara pakai

1. Unduh atau clone repo ini.
2. Salin folder skill yang kamu butuhkan ke direktori skill AI-agent kamu (misalnya `~/.claude/skills/` untuk Claude Code).
3. Ikuti instruksi di `SKILL.md` masing-masing skill.

## Catatan penting — baca dulu sebelum pakai

Beberapa skill di sini **tidak bisa langsung jalan begitu saja** — ada yang butuh CLI, akun, atau kredit vendor. Baca `SKILL.md`-nya dulu sebelum dipakai:

- `ai-marketing-videos`, `explainer-video-guide`, dan contoh-contoh di `video-prompting-guide` memakai inference.sh CLI (`belt`) — instal dulu lewat `npx skills add belt-sh/cli`, lalu `belt login`. Generate video lewat `belt` memakai model vendor (misalnya Veo) dan butuh kuota/penagihan vendor.
- `video-understand` memakai z-ai-web-dev-sdk / z-ai CLI dan butuh API key vendor (z-ai).
- `ffmpeg-video-editor` butuh FFmpeg terinstal di komputer kamu (gratis, open source).
- `reference-short-teardown` memakai tool `ref_teardown.py` dari kit skill `3d-engineering-video` — butuh ffmpeg, tesseract, dan paket Python numpy, pillow, scipy, pytesseract.
- `kualitas-video-ai-hd` adalah panduan 12 tahap; sebagian tahapnya (misalnya upscaling dan perbaikan wajah) memakai tool atau layanan vendor tersendiri.
- `verify_rendered_video_before_delivery` dan `dry_run_video_plan_before_render` adalah skill panduan QC/simulasi — tidak butuh akun atau kredit khusus, tinggal ikuti langkahnya.
- `video-ad-specs` adalah panduan spesifikasi platform — tidak butuh akun atau kredit khusus.

Harga dan syarat tiap vendor bisa berubah — yang tertulis di `SKILL.md` adalah acuan saat skill ini dikumpulkan.

## Seri Berbagi Skill AI

Repo ini bagian dari seri tutorial eratestnet yang membahas semua skill AI satu per satu.

- Batch sebelumnya (10 skill, Episode 4–5): [10-skill-berikutnya-v2](https://github.com/eratestnetweb3/10-skill-berikutnya-v2)
- Batch pertama (10 skill, Episode 1–3): [10-Skill-Ai-new](https://github.com/eratestnetweb3/10-Skill-Ai-new)
- Semua 57 skill bisa dicari di [Ruang Tool AI](https://muse.ai/s/ruang-tool-ai-zxd6xrth5xj637/hhDjW_1LWFsfHUH4QC_qal643KIGAbIbRTKQAAfKJ14)

## Catatan

Skill-skill di sini dikumpulkan dari berbagai sumber (termasuk inference.sh, z-ai, dan kontributor komunitas) untuk dipakai bersama AI-agent. Periksa lisensi masing-masing skill sebelum dipakai untuk keperluan komersial.
