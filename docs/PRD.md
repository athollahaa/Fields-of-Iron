# PRD: Chapter 1

PRD = daftar fitur yang dibuat dan kapan tiap fitur dianggap selesai. Konsep lengkap ada di [GAME_CONCEPT.md](GAME_CONCEPT.md), dan urutan kerja ada di [ROADMAP.md](ROADMAP.md).

## Goal of this release

Pemain bisa menamatkan Chapter 1 (camp + 1 zona) di browser desktop, dengan cerita utama sekitar 1,5-3 jam.

## Features

Kolom "Done when" masih draft dan boleh direvisi.

| ID | Feature | Priority | Done when |
|---|---|---|---|
| F01 | Gerak MC dan kamera miring | Must (prototype) | MC bisa berjalan di level, dan kamera mengikuti tanpa tertutup objek |
| F02 | Penyelamatan berbatas waktu | Must (prototype) | Pemain bisa menemukan, menolong, dan membawa target ke tempat aman sebelum waktu habis |
| F03 | Kematian permanen dan ganti target | Must (prototype) | Target yang gagal tetap mati setelah restart, target baru muncul, dan setelah percobaan keempat misi berakhir gagal |
| F04 | Pertempuran kecil | Must (prototype: 1 jenis musuh) | MC dan musuh bisa saling menyerang, terluka, dan kalah |
| F05 | Camp dan area aman | Must | Pemain bisa explore, mencari bahan, save, dan memulai misi berikutnya dengan keluar dari area |
| F06 | Misi utama dan sampingan | Must | Misi utama membuka cerita berikutnya. Misi sampingan bisa dilewati |
| F07 | Misi eksplorasi tanpa batas waktu | Must | Ada misi utama yang bisa diselesaikan dengan santai |
| F08 | Infiltrasi | Must | Ada misi yang bisa diselesaikan tanpa diketahui musuh |
| F09 | Resources dan grinding | Must | Pemain bisa mengumpulkan bahan dan memakainya |
| F10 | Leveling | Must | MC mendapat pengalaman, naik level, dan terasa lebih kuat |
| F11 | Senjata dan armor | Must | Bisa didapat, dipakai, di-upgrade, dan terlihat di karakter |
| F12 | Teknik atau sihir | Must | MC punya skill yang bisa dipakai. Bentuknya menunggu keputusan soal sihir manusia |
| F13 | Dialog dan akibat kecil | Must | Siapa yang selamat mengubah dialog atau isi camp |
| F14 | Item khusus | Must | Item dari misi bisa membuka quest atau dialog sampingan, dan cerita utama tetap bisa tamat tanpanya |
| F15 | Save dan load | Must | Progress dan daftar yang mati tetap ada setelah browser ditutup |
| F16 | Musik dan efek suara | Must | Ada di camp, zona, pertempuran, dan momen penting, dan volumenya bisa diatur |
| F17 | Bisa dipasang dan offline | Must | Setelah download pertama, game bisa dibuka tanpa internet |
| F18 | Zona 2 dan 3 | Later | Chapter 2 dan 3 |
| F19 | Perang besar | Later | Terasa ramai, dan performanya tetap lancar |
| F20 | Voice | Later | - |

## Technical targets

| Target | Nilai |
|---|---|
| Device | Desktop |
| Browser | Open |
| FPS (kelancaran gambar) | Open, diukur saat prototype |
| Ukuran download | Open, diukur saat prototype |
| Save data | Disimpan di browser. Save test server dan server utama harus dipisah supaya tidak tercampur |

## Risks

| Risiko | Cara menguranginya |
|---|---|
| Scope terlalu besar untuk game pertama | Prototype dulu, lalu rilis per chapter |
| Banyak karakter aktif membuat game berat | Batasi karakter aktif di dekat MC, sisanya jadi latar. Jumlahnya dites dulu |
| Download Godot di web cukup besar | Ukur sejak prototype |
| Grinding melemahkan suasana sedih | Lihat "Musuh saat grinding" di [DECISIONS.md](DECISIONS.md) |
| Batas fitur Godot web dan GitHub Pages belum dicek | Cek docs resmi sebelum tahap prototype |

Pertanyaan yang belum dijawab ada di bagian Open di [DECISIONS.md](DECISIONS.md).
