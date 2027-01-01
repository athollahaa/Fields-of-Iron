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

## Open

Belum diputuskan. AI tidak boleh memutuskan ini sendiri.

| Topic | Pertanyaan | Saran |
|---|---|---|
| Logo | Seperti apa logonya? | - |
| MC | Siapa nama dan latar belakangnya? | Bahas di PLOT.md |
| Sihir manusia | Apakah manusia, termasuk MC, bisa memakai sihir? | Bahas sebelum mendesain skill |
| Zona | Apa tema 3 zona, dan mana yang pertama? | Contoh yang pernah dibahas: hutan, tambang, garis depan |
| Musuh saat grinding | Siapa yang dilawan saat grinding? | Beast. Elf dan Roh dibuat jarang dan bermakna, supaya suasana tragisnya terjaga |
| Autosave | Apakah game langsung autosave saat prajurit mati? | Ya, supaya kematian tidak bisa dibatalkan dengan menutup game |
| Gagal misi sampingan | Apakah aturan 4 percobaan berlaku juga di sini? | - |
| Backup save | Perlu tombol Export Save? | Ya, karena save hilang kalau data browser dihapus |
| Armor | Bentuk armor di era ini? | Helm baja, mantel parit, masker gas, pelat dada |
| Budget tools | Apakah ada budget untuk tool berbayar? | Mulai dari yang gratis, dan tanya dulu sebelum membayar |
| Link test dan utama | Bagaimana GitHub menampilkan keduanya secara terpisah? | Cek docs resmi GitHub Pages sebelum setup |
