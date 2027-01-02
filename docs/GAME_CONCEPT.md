# Game concept: Fields of Iron

## Pitch

Seorang medis manusia di garis depan perang melawan Elf dan Roh berusaha menyelamatkan sebanyak mungkin orang, dan dunia tidak melupakan mereka yang gagal ia selamatkan.

## Identitas

- **Dimensi:** 2.5D. Model 3D sederhana (low-poly = detail sedikit), kamera miring dari atas-samping.
- **Genre:** RPG single-player dengan zona yang terbuka bertahap.
- **Device:** desktop, dimainkan di browser (PWA = website yang bisa dipasang seperti aplikasi).
- **Harga:** gratis selamanya.
- **Bahasa di dalam game:** English.

## Dunia

Teknologi mirip Perang Dunia I (parit, senapan mesin, gas), ditambah sihir. Dunia, negara, dan tokohnya original.

| Ras | Peran | Ciri |
|---|---|---|
| Manusia | Pihak MC. Berperang melawan Elf dan Roh | Manusia pada umumnya, dengan penampilan beragam dari negara yang berbeda |
| Elf | Musuh manusia, beraliansi dengan Roh | Telinga agak lebih panjang dari manusia. Wajah tetap muda meski berusia puluhan tahun |
| Roh | Sekutu Elf, sering jadi recon (pengintai) | Seperti fairy kecil, tinggi hanya 30-50 cm |
| Beast | Hewan buas tidak berakal. Menyerang siapa pun yang masuk ke teritorinya | Seperti hewan buas biasa, tapi sedikit berbeda |

**Contoh Beast:**

- **Singa api:** mata menyala dan rambut di ujung ekornya terbakar. Cakarannya bisa meninggalkan luka bakar.
- **Beruang hitam bertulang:** mutasi membuat tulang tumbuh di bahu dan kening, dan berfungsi sebagai armor.
- Beast lain menyusul, dengan dasar hewan buas pada umumnya.

**MC: Nervis Marker**, mantan dokter desa berusia 30 tahun yang menjadi medis di garis depan. Latar belakangnya ada di [PLOT.md](PLOT.md).

### Sihir dan Mana

Mana adalah bahan bakar untuk memakai sihir. Batas Mana manusia kecil, jadi manusia hanya bisa memakai sihir dasar yang tidak boros Mana. Contoh:

- **Basic Healing:** seperti kotak P3K. Membantu menahan infeksi, tapi tidak menutup luka berat.
- **Lesser Adrenaline:** membuat seseorang bisa memaksa dirinya berlari untuk kabur, meski terluka parah.

### Armor dan perlengkapan

- **Manusia:** seperti tentara Perang Dunia I. Helm baja, masker gas, dan sesekali pelindung dada seperti baju zirah.
- **Elf:** model yang sama, tapi helmnya dimodifikasi supaya tidak menutup telinga panjang mereka.
- **Roh:** model yang sama, misalnya helm, dalam ukuran kecil.

## Feeling

Sedih dan gelap. Perang terasa menyakitkan bagi semua pihak, bukan hanya pihak MC.

Referensi, hanya untuk rasa dan mekanik (bukan karakter, nama, atau art):

- **Dragon Nest:** senjata, armor, spell, leveling, dan grinding (misalnya menambang dan melawan monster).
- **Valiant Hearts:** suasana sedih dan gelapnya perang dari berbagai pihak.

## Core loop

1. Berangkat dari camp atau tenda medis.
2. Masuk zona, cari dan selamatkan orang, hadapi ancaman.
3. Kumpulkan bahan.
4. Pulang, rawat, upgrade, save.
5. Keluar dari area aman untuk memulai misi berikutnya.

**Porsi main:** 70% menyelamatkan, mengumpulkan bahan, pulang, dan upgrade. 30% pertempuran dalam berbagai bentuk, termasuk perang besar dan infiltrasi dari belakang.

## Misi

- **Misi utama:** wajib diselesaikan supaya cerita berlanjut. Jenisnya beragam, misalnya eksplorasi ringan tanpa batas waktu dan penyelamatan dengan batas waktu.
- **Misi sampingan:** tidak wajib. Hadiahnya resources atau item khusus. Di zona pertama dibuat tidak terlalu susah.
- **Jeda:** beberapa misi utama memang bisa ditunda. Contoh: setelah membawa pasien ke tenda medis, MC diminta beristirahat dan explore di area itu. Pemain bisa melihat sekitar, mencari resources, dan save. Misi berikutnya baru mulai saat pemain keluar dari area tenda.

## Zona 1: garis depan

Zona pembuka. Elf dan manusia sama-sama tertahan, dan tidak ada yang bisa menyerang maju. Di beberapa titik, tentara masih saling bertukar tembakan.

**Misi pertama:**

1. Nervis bergerak ke tengah area perang.
2. Ia menyelamatkan 3 orang di titik yang berbeda, dan mengambil 2 kotak peluru di tempat yang berbeda juga.
3. Ia menyeret semuanya kembali ke camp teman di belakang parit.

**Cara mainnya:**

- Berjalan cepat atau lambat, berpindah dari cover ke cover (tempat berlindung).
- Sesekali menembak musuh, supaya risiko tertembak tiba-tiba berkurang.
- Prajurit musuh yang mati akan digantikan prajurit lain setelah jeda waktu tertentu, supaya suasana perangnya tetap berlanjut. Musuh pengganti memberi Exp yang makin kecil.

**Kondisi korban:** tiap korban punya waktunya sendiri, dan bisa mati karena dua hal:

- Kondisinya makin kritis. Basic Healing bisa memperlambatnya.
- Ia tiba-tiba tertembak lawan dan langsung tewas. Peluangnya kecil, tapi bisa terjadi.

**Kalau gagal di misi ini:**

- **Satu korban mati:** kembali ke checkpoint. Yang mati diganti target lain, dan korban yang sudah sampai di camp tetap aman. Jasad target yang gagal diselamatkan tetap terlihat di medan perang.
- **Nervis tertembak dan kalah:** misi diulang dari awal. Ketiga target mati dan digantikan target lain.
- Totalnya tetap 4 percobaan, sesuai aturan misi utama.

**Hutan kecil (area netral):** ada di zona 1 untuk misi lain yang berhubungan, misalnya:

- Mengumpulkan kayu dan kulit Beast untuk membenahi tenda camp.
- Mencari tanaman herbal untuk meracik obat darurat.

Beast di sini tidak terlalu sulit, misalnya hanya serigala, ular, dan elang buas.

Zona lain dibahas setelah zona pertama berhasil dites.

## Musuh, Exp, dan resources

Nervis mendapat Exp dan resources dari lawannya.

| Lawan | Tempat | Yang didapat |
|---|---|---|
| Elf dan Roh | Medan perang, dan sebagian di area netral seperti hutan dan tambang | Exp, peluru, senjata, barang berharga, dan lain-lain |
| Beast | Hanya di area netral seperti hutan dan tambang | Exp, daging untuk dimasak, kulit untuk armor, dan lain-lain |

## Gagal dan akibatnya

Aturan misi utama:

1. Kalau prajurit A gagal diselamatkan, ia mati permanen.
2. MC kembali ke checkpoint terakhir, dan targetnya pindah ke prajurit B.
3. Ini berlaku sampai percobaan keempat.
4. Kalau percobaan keempat gagal, misi gagal dan MC dipaksa maju ke misi berikutnya tanpa resources dan tanpa item khusus dari misi itu.

**Autosave:** game langsung menyimpan saat prajurit yang menjadi target misi mati. Kesalahan itu tidak bisa dibatalkan dalam satu career. Untuk menyelamatkan karakter yang sudah mati, pemain harus memulai game dari awal.

**Save hasil export:** game menolak save yang lebih lama dari progress terakhir career itu di browser yang sama.

**Misi sampingan:** kalau gagal, MC kembali ke checkpoint dan harus mengambil ulang misinya untuk mulai lagi.

Item khusus berfungsi untuk membuka quest atau dialog dengan NPC di zona lain. Efeknya hanya sampingan, dan tidak memengaruhi keberhasilan MC dalam menyelesaikan misi maupun cerita utama. Contoh: tanpa Kalung Silver, pemain kehilangan interaksi dengan NPC Medis di zona terakhir.

## Progress

Leveling, senjata, armor, teknik atau sihir, resources, dan item khusus.

## Cerita

Satu alur utama dengan akibat kecil: ending utama sama, tapi siapa yang selamat mengubah dialog dan isi camp. Total cerita utama 5-10 jam, dirilis per chapter.

## Audio

Musik dan efek suara. Dialog lewat teks.

## Yang membuatnya beda

- MC adalah penyelamat di tengah perang, bukan mesin pembunuh.
- Mengulang misi tidak menghapus kesalahan. Yang mati tetap mati.

## Not in this game

Online atau multiplayer, open world penuh, versi HP, iklan.
