# Decisions

Keputusan yang diganti tidak dihapus, tapi statusnya diubah jadi `Replaced`.

| Date | Topic | Decision | Reason | Status |
|---|---|---|---|---|
| 2027-01-01 | Nama game | Fields of Iron | Pilihan pemilik game | Active |
| 2027-01-01 | Dimensi | 2.5D: 3D sederhana, kamera miring | Senjata dan armor bisa diganti tanpa menggambar ulang semua animasi | Active |
| 2027-01-01 | Genre | RPG single-player | Cocok untuk cerita perang yang emosional, dan tidak butuh server game | Active |
| 2027-01-01 | Dunia | Mirip Perang Dunia I + sihir. Manusia vs Elf + Roh, Beast sebagai ras sampingan | Pilihan pemilik game | Active |
| 2027-01-01 | MC | Medis manusia di garis depan | Pilihan pemilik game | Active |
| 2027-01-01 | Skala dunia | Camp + 3 zona, bukan open world penuh | Open world terlalu besar untuk game pertama di browser | Active |
| 2027-01-01 | Porsi main | 70% menyelamatkan, bahan, dan upgrade; 30% pertempuran | Peran medis tetap jadi inti | Active |
| 2027-01-01 | Aturan gagal | Target mati permanen dan berganti, sampai percobaan keempat. Setelah itu cerita lanjut tanpa resources dan item khusus | Kegagalan punya akibat, tapi pemain tidak buntu | Active |
| 2027-01-01 | Item khusus | Hanya membuka quest atau dialog sampingan di zona lain. Tidak memengaruhi misi dan cerita utama | Pemain yang gagal mendapatkannya tetap bisa menamatkan cerita | Active |
| 2027-01-01 | Jenis misi | Misi utama wajib (ada yang berbatas waktu, ada yang tidak) dan misi sampingan opsional | Pemain punya waktu untuk leveling, grinding, explore, dan save | Active |
| 2027-01-01 | Jeda misi | Misi tertentu bisa ditunda di area aman. Misi berikutnya mulai saat pemain keluar dari area itu | Sama seperti di atas | Active |
| 2027-01-01 | Cerita | Satu alur + akibat kecil | Emosional tanpa harus menulis banyak versi cerita | Active |
| 2027-01-01 | Durasi | Cerita utama 5-10 jam | Pilihan pemilik game | Active |
| 2027-01-01 | Cara rilis | Per chapter, 1 zona tiap rilis | Bisa tahu lebih cepat apakah game-nya seru | Active |
| 2027-01-01 | Langkah pertama | Prototype 1 level kecil dengan bentuk sederhana | Membuktikan bagian inti seru sebelum membuat banyak aset | Active |
| 2027-01-01 | Audio | Musik + efek suara, tanpa voice di rilis pertama | Lebih murah, dan dialog tidak perlu direkam ulang | Active |
| 2027-01-01 | Device | Desktop saja | Pilihan pemilik game | Active |
| 2027-01-01 | Harga | Gratis selamanya, tanpa iklan | Pilihan pemilik game | Active |
| 2027-01-01 | Engine | Godot | Banyak level, animasi, quest, dan inventory | Active |
| 2027-01-01 | Save dan offline | Progress disimpan di browser, game bisa dimainkan offline | Tidak butuh server | Active |
| 2027-01-01 | Hosting | GitHub saja. Branch `preview` = test server, `main` = server utama. AI mengurus push sampai Pull Request, pemilik yang merge | Alur ini sudah dipakai pemilik di project lain | Active |
| 2027-01-01 | Repo | Repo sendiri: `athollahaa/Fields-of-Iron`, terpisah dari `monsoon-line` | Dua game berbeda, supaya tidak bertabrakan | Active |
| 2027-01-02 | Ras | Ciri tiap ras ditetapkan, termasuk tinggi Roh 30-50 cm dan contoh Beast. Detail di [GAME_CONCEPT.md](GAME_CONCEPT.md) | Pilihan pemilik game | Active |
| 2027-01-02 | Nama MC | Nervis Marker | Pilihan pemilik game | Active |
| 2027-01-02 | Sihir manusia | Bisa, tapi hanya sihir dasar, seperti Basic Healing dan Lesser Adrenaline | Batas Mana manusia kecil | Active |
| 2027-01-02 | Zona pertama | Garis depan yang buntu. Misi pertama: selamatkan 3 orang dan ambil 2 kotak peluru | Zona pembuka | Active |
| 2027-01-02 | Zona lain | Dibahas setelah zona pertama berhasil dites | Fokus ke satu zona dulu | Active |
| 2027-01-02 | Musuh yang mati | Digantikan prajurit lain setelah jeda waktu tertentu | Suasana perang tetap berlanjut | Active |
| 2027-01-02 | Musuh saat grinding | Elf dan Roh di medan perang dan area netral. Beast hanya di area netral. Semuanya memberi Exp dan resources | Beast adalah hewan buas yang menjaga teritorinya | Active |
| 2027-01-02 | Autosave | Langsung saat prajurit target misi mati. Hanya bisa diulang dengan memulai game dari awal | Pemain tidak bisa menghindari akibat kesalahannya | Active |
| 2027-01-02 | Gagal misi sampingan | Kembali ke checkpoint, lalu ambil ulang misinya. Di zona pertama tidak dibuat terlalu susah | Pilihan pemilik game | Active |
| 2027-01-02 | Backup save | Ada fitur Export Save | Save hilang kalau data browser dihapus | Active |
| 2027-01-02 | Armor | Gaya Perang Dunia I untuk semua pihak. Helm Elf tidak menutup telinga, perlengkapan Roh berukuran kecil | Pilihan pemilik game | Active |
| 2027-01-02 | Budget tools | Tidak ada. Pakai tools gratis, dan tanya dulu kalau mau memakai yang berlisensi | Pilihan pemilik game | Active |
| 2027-01-02 | Link di laporan update | Link main server dikirim sekali di awal. Update berikutnya hanya link test server dan Pull Request | Pilihan pemilik game | Active |

## Open

Belum diputuskan. AI tidak boleh memutuskan ini sendiri.

| Topic | Pertanyaan | Saran |
|---|---|---|
| Logo | Mana yang dipilih dari 3 konsep? | Logo 3 untuk judul game |
| Target mati di misi 3 orang | Apa yang terjadi kalau salah satu dari 3 orang mati? | Kembali ke checkpoint, yang mati diganti target baru di titik lain, dan yang sudah sampai di camp tetap aman. Total tetap 4 percobaan |
| Batas waktu misi pertama | Apakah penyelamatannya berbatas waktu? | Ya, tiap korban punya waktu sendiri, dan Basic Healing memperlambatnya |
| Import save | Save lama yang di-import bisa menghidupkan lagi prajurit yang mati. Dibolehkan? | Tolak save yang lebih lama dari progress career yang sama di browser itu |
| MC tertembak | Apa yang terjadi kalau Nervis sendiri yang kalah? | Dihitung sebagai satu percobaan gagal |
| Exp dari musuh pengganti | Musuh yang terus diganti bisa ditembaki tanpa henti untuk Exp. Dibatasi? | Ya, musuh pengganti memberi Exp yang makin kecil |
| Beast di Chapter 1 | Zona pertama adalah medan perang, jadi belum ada Beast. Perlu area netral kecil? | Belum. Tunggu zona pertama dites |
| Isi prototype | Apakah prototype memakai misi pertama? | Ya, dengan bentuk kotak sederhana |
| Zona 2 dan 3 | Apa temanya? | Dibahas setelah zona pertama dites |
| Latar belakang Nervis | Siapa dia sebelum perang, dan apa tujuannya? | Bahas di PLOT.md |
