# PRD: Chapter 1

PRD = daftar fitur yang dibuat dan kapan tiap fitur dianggap selesai. Konsep lengkap ada di [GAME_CONCEPT.md](GAME_CONCEPT.md), dan urutan kerja ada di [ROADMAP.md](ROADMAP.md).

## Goal of this release

Pemain bisa menamatkan Chapter 1 (camp + zona pertama, termasuk hutan kecil) di browser desktop, dengan cerita utama sekitar 1,5-3 jam.

## Features

Kolom "Done when" masih draft dan boleh direvisi.

| ID | Feature | Priority | Done when |
|---|---|---|---|
| F01 | Gerak MC dan kamera miring | Must (prototype) | MC bisa berjalan di level, dan kamera mengikuti tanpa tertutup objek |
| F02 | Penyelamatan | Must (prototype) | Pemain bisa menemukan, menolong, dan menyeret target ke camp. Tiap korban punya waktu sendiri yang bisa diperlambat Basic Healing, dan ada peluang kecil ia tertembak |
| F03 | Kematian permanen dan ganti target | Must (prototype) | Target yang gagal tetap mati setelah restart dan jasadnya terlihat, target baru muncul, dan setelah percobaan keempat misi berakhir gagal |
| F04 | Pertempuran kecil | Must (prototype: 1 jenis musuh) | MC dan musuh bisa saling menembak, terluka, dan kalah. Musuh yang mati digantikan setelah jeda waktu tertentu, dengan Exp yang makin kecil |
| F05 | Camp dan area aman | Must | Pemain bisa explore, mencari bahan, save, dan memulai misi berikutnya dengan keluar dari area |
| F06 | Misi utama dan sampingan | Must | Misi utama membuka cerita berikutnya. Misi sampingan bisa dilewati |
| F07 | Misi eksplorasi tanpa batas waktu | Must | Ada misi utama yang bisa diselesaikan dengan santai |
| F08 | Infiltrasi | Must | Ada misi yang bisa diselesaikan tanpa diketahui musuh |
| F09 | Resources dan grinding | Must | Pemain bisa mengumpulkan bahan dan memakainya |
| F10 | Leveling | Must | MC mendapat Exp dari lawannya, naik level, dan terasa lebih kuat |
| F11 | Senjata dan armor | Must | Bisa didapat, dipakai, di-upgrade, dan terlihat di karakter |
| F12 | Teknik atau sihir | Must (prototype: Basic Healing) | Basic Healing dan Lesser Adrenaline bisa dipakai, dan memakai Mana yang terbatas |
| F13 | Dialog dan akibat kecil | Must | Siapa yang selamat mengubah dialog atau isi camp |
| F14 | Item khusus | Must | Item dari misi bisa membuka quest atau dialog sampingan, dan cerita utama tetap bisa tamat tanpanya |
| F15 | Save, load, dan autosave | Must | Progress dan daftar yang mati tetap ada setelah browser ditutup. Game langsung autosave saat prajurit target misi mati |
| F16 | Musik dan efek suara | Must | Ada di camp, zona, pertempuran, dan momen penting, dan volumenya bisa diatur |
| F17 | Bisa dipasang dan offline | Must | Setelah download pertama, game bisa dibuka tanpa internet |
| F18 | Zona 2 dan 3 | Later | Chapter 2 dan 3 |
| F19 | Perang besar | Later | Terasa ramai, dan performanya tetap lancar |
| F20 | Voice | Later | - |
| F21 | Cover dan kecepatan gerak | Must (prototype) | MC bisa berjalan cepat atau lambat, dan berlindung dari tembakan |
| F22 | Membawa kotak peluru | Must (prototype) | Kotak peluru bisa diseret sampai ke camp |
| F23 | Export Save | Must | Save bisa disimpan sebagai file dan dimuat lagi. Save yang lebih lama dari progress terakhir di browser itu ditolak |
| F24 | Hutan kecil dan Beast | Must | Serigala, ular, dan elang buas menjaga teritorinya, memberi Exp, dan menjatuhkan daging atau kulit |
| F25 | Misi di hutan | Must | Ada misi mengumpulkan kayu dan kulit untuk membenahi tenda camp, dan misi mencari herbal untuk meracik obat darurat |
| F26 | Batas level per chapter | Later | Dipertimbangkan setelah Chapter 1 |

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
| Korban yang mati tiba-tiba terasa tidak adil | Uji peluangnya di prototype |
| Grinding melemahkan suasana sedih | Nilai saat zona pertama dites |
| Batas fitur Godot web dan GitHub Pages belum dicek | Cek docs resmi sebelum tahap prototype |

Pertanyaan yang belum dijawab ada di bagian Open di [DECISIONS.md](DECISIONS.md).
