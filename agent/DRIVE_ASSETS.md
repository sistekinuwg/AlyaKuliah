# Penyimpanan aset master — Google Drive

Kreator: SYAHRONI WAHYU IRIANANDA. Kebijakan 30 Desember 2026.

## Lokasi dan aturan

Folder privat Google Drive: **Alya Kuliah Universe — Aset Produksi**. Cari nama folder menggunakan konektor Drive akun yang berizin; akses tetap mengikuti izin pemilik. Tidak membuka folder ke publik atau mengasumsikan agen lain telah memiliki akses.

- `01_VIDEO_FINAL/`: hasil MP4 render/animatik.
- `02_VOICE_OVER/`: master WAV/MP3 rekaman atau hasil TTS.
- GitHub tetap menyimpan naskah, source project, timeline, dokumentasi, indeks dan checksum. Aset historis yang sudah ada di GitHub/Library tidak dihapus.
- Setelah render/VO selesai, verifikasi file dapat dibaca, hitung SHA-256 dan ukuran, unggah file utuh ke folder sesuai jenis, verifikasi hasil dari Google Drive, lalu catat nama/versi, ukuran, checksum dan status. Jangan mengklaim hasil disimpan jika unggahan belum terverifikasi.
- Untuk memulihkan dari Drive, cari nama folder dan file, pastikan akses berizin, unduh dan bandingkan SHA-256 dengan indeks. Jika Drive tidak dapat diakses, gunakan salinan GitHub yang tercatat (bila ada) atau minta kreator menyediakan akses. Jangan menggunakan VM sebagai penyimpanan tunggal.
- Tidak otomatis mengubah status tayang/approval, tidak merender ulang, dan tidak menghapus arsip sebelumnya. Jangan menambahkan link Drive privat atau mengubah sharing ke publik tanpa izin kreator.

## Inventaris backup awal

Tanggal upload: 30 Desember 2026. Nama, lokasi folder, dan byte count telah diverifikasi melalui pembacaan folder setelah upload. SHA-256 dihitung atas byte lokal sumber; checksum Drive tidak diperiksa dengan unduh ulang. Tiga file terpecah digabung dengan pemeriksaan manifest sebelum diunggah.

| Folder | Nama file | Byte | SHA-256 sumber |
|---|---|---:|---|
| 01_VIDEO_FINAL | `Alya.mp4` | 3193394 | `381162b895e5845766bd32a77d40e980bdcc45a538ce97866a02988df0f3ae70` |
| 01_VIDEO_FINAL | `Alya_Sinkron.mp4` | 22778075 | `33ae6298566df78f53f3425c59cd10beb003eb92976621892b8c476f19d1f81d` |
| 01_VIDEO_FINAL | `Alya14_Landscape.mp4` | 20332390 | `34c3503de24e426ef8595b071d5d17368cae334e0b0cc91969a29e599dca0a42` |
| 02_VOICE_OVER | `AlyaKuliah.mp3` | 2336277 | `48d9bd94e13fc51504e40f7ba7b10ce14801a11bf4c68e965af173b7071dca48` |
| 02_VOICE_OVER | `Alya14_Epic.mp3` | 3849093 | `0d377625f015a20c8be9f0c17d439975b35d7220ac351fed3ef8b3bab446d8d4` |
| 02_VOICE_OVER | `AlyaKuliah_21A.wav` | 8605484 | `e9063a38a99ba5542ac3ab4f30f0f33127fe42f44e7db9f7c5803e57f0ec00c4` |
| 02_VOICE_OVER | `AlyaKuliah_21B_dan_C.wav` | 6044204 | `52ee3cad230accc5cfbd949182b286a2476abe3f680c91f89d168f83b81d0961` |
| 02_VOICE_OVER | `AlyaKuliah_21DEF.wav` | 10553804 | `f1948ad714146cb85afd2d18df51935bd89b8ae05b1f8665020741c68184d2e4` |
| 01_VIDEO_FINAL | `Alya60.mp4` | 25946780 | `5fc5f384aa05c9be583c5392f1e3a4de3baf37d29b09cc7e2f47f602a59fba9c` |
| 01_VIDEO_FINAL | `Scene14_Alya_RobloxBoxy_16x9.mp4` | 38375273 | `3654dadd1d912f209c794673733c750d2b36765b5460544ff802db40df04af1d` |

Total: 10 file, 142014774 byte. Dua video dari Library: Alya60.mp4 dan Scene14_Alya_RobloxBoxy_16x9.mp4. VO Library `cilok_disik_rek_alya_scene14_epic (1).mp3` identik byte-for-byte dengan `Alya14_Epic.mp3`, jadi tidak diunggah dua kali. MP4 Scene 21 belum ditemukan dalam sumber yang diperiksa; VO 21A–F sudah dibackup. Tidak menyimpulkan status tayang dari daftar ini.
