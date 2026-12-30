# Alya Kuliah Universe

**Kreator: SYAHRONI WAHYU IRIANANDA** · Serial animasi fiksi Indonesia–Jawa Timuran di lingkungan FSTI Universitas Widya Gama Malang. Kisah keluarga, persahabatan, kerja, pilihan pendidikan dan masa depan Gen Z.

Dokumentasi produksi publik · diperbarui 30 Desember 2026.

[Urutan cerita](story/README.md) · [Shared universe](universe/README.md) · [Panduan agen](AGENTS.md) · [Status proyek](agent/state.json) · [Metadata YouTube](youtube/001_episode14_21_metadata_22122026.md)

## Episode dan aset siap disunting

| Seri | Aset | Status produksi |
|---|---|---|
| [Seri awal](awal/) | Animatik, subtitle, 42 potongan, naskah, paket edit | Arsip produksi |
| [Scene 13 — Lho, Kok Kowe?!](scene13/) | 15 klip, storyboard, PDF/HTML terpecah | Arsip produksi |
| [Scene 14 — Cilok Disik, Rek!](scene14/alya-landscape/README.md) | POV Alya, 97 shot, VO 05:42,28, 16:9; PDF/MP4/ZIP terpecah | Paket animatik tersedia |
| [Scene 14 — Cilok Widya Gama](scene14/alya-landscape/cilok-widya-gama/README.md) | Proyek Remotion, 97 JPG 1920×1080, VO, SRT dan timing | Source tersedia; Remotion belum diuji menurut README paket |
| [Scene 21 — Ayo ke PMB](scene21/README.md) | Versi 011, 156 JPG 1280×720, 25 fps, VO A–F 08:45,07, timeline | Storyboard sinkron tersedia; MP4 di luar repo |
| [Scene 22a–22c](story/README.md#pengembangan-sementara) | Konsep sementara | Belum menjadi keputusan rilis |

Ketersediaan aset bukan bukti persetujuan tayang. Scene 15–20 ditahan. Status publikasi belum terverifikasi.

### Akses langsung
- Scene 14: [dashboard 76 shot](scene14/dashboard/) · [storyboard V2](scene14/v2/004_scene14_v2_images_19122026.md) · [timeline 97 shot](scene14/alya-landscape/Alya14_Landscape.csv) · [Remotion](scene14/alya-landscape/cilok-widya-gama/remotion/).
- Scene 21: [galeri 156 JPG](scene21/landscape/011/README.md) · [timeline](scene21/landscape/011/Timeline.csv) · [VO asli](scene21/audio/) · [TTS](scene21/tts/) · [thumbnail terbaru 020](scene21/youtube/README.md).
- Scene 14/21: [metadata YouTube](youtube/001_episode14_21_metadata_22122026.md) · [arahan teknis edit panjang](youtube/021_arahan_teknis_editing_video_panjang_23122026.md).

## Dunia cerita dan identitas

Satu kronologi bersama FSTI UWG, bukan timeline paralel. Scene 14/H0 dan Scene 21 berurutan langsung. Cerita Laras, Bayu, Dimas dan tokoh terkait menggunakan event ID yang sama apabila menggambarkan kejadian yang sama dari POV berbeda. Alya dan Rima adalah calon maba 2026, Dimas kelas XII SMK RPL.

- [Indeks publik shared universe](universe/README.md)
- [Character Bible](karakter/CHARACTER_BIBLE.md) · [Style Bible](karakter/STYLE_BIBLE_2D_ROBLOX_LOW_SHADOW.md)
- [Referensi visual kampus UWG](referensi/uwg/) · [lembar karakter](karakter/) · [log aset](log/)

Riwayat keluarga, reveal dan flashback hanya dibuka atas arahan kreator. Dokumen induk privat untuk agen berizin dirujuk dari indeks universe; jangan menyalinnya ke repo publik.

## Struktur proyek

| Folder | Isi |
|---|---|
| [story/](story/) | Naskah seri, timeline tokoh, konsep dan arsip |
| [karakter/](karakter/) | Referensi karakter, Bible, varian/sumber |
| [referensi/](referensi/) | Foto dan ilustrasi kampus, lambang/sumber |
| [awal/](awal/) · [scene13/](scene13/) · [scene14/](scene14/) · [scene21/](scene21/) | Paket per episode, visual, TTS, VO, timeline dan publikasi |
| [audio/](audio/) · [naskah/](naskah/) · [thumbnail/](thumbnail/) | Aset dan naskah seri awal |
| [youtube/](youtube/) | Metadata serta arahan edit video panjang |
| [universe/](universe/) · [log/](log/) · [agent/](agent/) | Kontinuitas, catatan produksi, panduan AI |
| [skrip/](skrip/) · [kontrol/](kontrol/) | Otomatisasi produksi dan pratinjau QC |

## Penyimpanan master video dan voice-over

**Google Drive** adalah tujuan utama hasil video final dan VO besar: folder privat `Alya Kuliah Universe — Aset Produksi` dengan subfolder `01_VIDEO_FINAL` dan `02_VOICE_OVER`. [Panduan dan indeks backup](agent/DRIVE_ASSETS.md) memuat verifikasi nama, ukuran, dan checksum. Akses hanya melalui akun yang berizin; salinan GitHub lama tetap dipertahankan. GitHub tetap menjadi sumber utama naskah, source project, timeline, dokumentasi dan kontinuitas.

## Pemulihan dan penyuntingan

Klon repo lengkap atau tarik pembaruan:

```bash
git pull origin main
python gabung.py
```

`gabung.py` menggabungkan file .part berdasarkan [manifest.json](manifest.json) dan memeriksa SHA-256. Python 3.8+ (Windows: `py gabung.py`); file yang sudah ada dan berbeda tidak ditimpa. Untuk Scene 21, ekstrak ZIP 011 dan buka Storyboard.html sesuai [panduan](scene21/README.md). Untuk Scene 14 Remotion, ikuti README paket; render baru tidak diasumsikan ada.

[ASET.md](ASET.md) · [inventaris.csv](inventaris.csv) · `python pulihkan.py` (Python 3.9+) adalah mekanisme pemulihan workspace lama berdasarkan 432 jalur yang tercatat, bukan indeks lengkap aset yang ditambahkan sesudahnya. Untuk aset terbaru, gunakan folder episode dan README masing-masing. Siapkan ruang lebih untuk file yang digabung dan diekstrak.

## Handoff agentic AI

- [AGENTS.md](AGENTS.md): instruksi kerja dan batas persetujuan.
- [.AGENTS](.AGENTS): operating contract.
- [.SOUL](.SOUL): identitas dan prinsip kreatif.
- [.MEMORY](.MEMORY): memori publik dan referensi terbaru.
- [agent/START_HERE.md](agent/START_HERE.md): urutan baca; [state.json](agent/state.json): status terstruktur.

Verifikasi panduan dengan `sha256sum -c agent/SHA256SUMS`. Jangan mengubah status tayang, kanon, atau approval tanpa bukti/arahan kreator.
