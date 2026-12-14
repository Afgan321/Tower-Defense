# Game Design Document: Konsep Game Tower Defense

> **Status:** Tahap perancangan konsep (draft konseptual)
> **Genre dasar:** Tower Defense (TDS)
> **Tujuan dokumen:** Menjadi konteks utama untuk memahami konsep, mekanik, sistem, dan arah pengembangan game.

**Legenda status**

| Tanda | Arti |
|---|---|
| ✅ | Sudah dipilih / diputuskan |
| ❓ | Belum ditentukan, bukan fitur final |
| ❌ | Sengaja tidak dipilih / tidak bisa |

---

## Daftar Isi

1. [Gambaran Umum Game](#1-gambaran-umum-game)
2. [Kategori Unit](#2-kategori-unit)
3. [Sistem Tactical](#3-sistem-tactical)
4. [Sistem Musuh](#4-sistem-musuh)
5. [Sistem Counter dan Spesialisasi](#5-sistem-counter-dan-spesialisasi)
6. [Roster Character](#6-roster-character)
7. [Roster Tower](#7-roster-tower)
8. [Sistem Wave](#8-sistem-wave)
9. [Sistem Ekonomi](#9-sistem-ekonomi)
10. [Arah Desain dan Prinsip Pengembangan](#10-arah-desain-dan-prinsip-pengembangan)
11. [Hal yang Belum Diputuskan](#11-hal-yang-belum-diputuskan)
12. [Ringkasan Konsep Saat Ini](#12-ringkasan-konsep-saat-ini)
13. [Instruksi untuk AI atau Developer](#13-instruksi-untuk-ai-atau-developer)

---

## 1. Gambaran Umum Game

Game ini merupakan game Tower Defense yang mengambil fondasi dari genre TDS, tetapi ingin menghadirkan mekanik dan pengalaman bermain yang berbeda dari Tower Defense konvensional.

Pemain harus mempertahankan area dari serangan musuh yang datang secara bergelombang (wave).

### Pembeda utama

1. Dua kategori unit, yaitu **Character** dan **Tower**.
2. Sistem **Tactical** yang mengubah pendekatan permainan.
3. Musuh dengan kemampuan khusus yang memaksa pemain menyiapkan counter.
4. Setiap Character dan Tower memiliki spesialisasi tersendiri.
5. Ultimate dengan animasi sinematik melalui **Tactical DIY**.
6. Sistem ekonomi yang menggunakan **uang sebagai satu-satunya sumber daya utama**.

### Inspirasi

- Inspirasi visual Ultimate berasal dari game seperti **Punishing: Gray Raven** dan **Wuthering Waves**.

### Filosofi

Game ini tidak ingin hanya mengandalkan perbedaan damage, HP, dan kecepatan unit. Identitas mekanik setiap unit menjadi bagian penting dari desainnya.

---

## 2. Kategori Unit

Ada dua kategori unit utama.

| Kategori | Cara penempatan | Contoh yang sudah dipilih |
|---|---|---|
| **Character** | Ditempatkan bebas pada area yang diperbolehkan | Police, Medic, Detective, Sonic |
| **Tower** | Ditempatkan pada titik penempatan khusus (*fixed placement points*) | Containment |

### 2.1 Character

- Unit karakter yang dapat ditempatkan secara bebas pada area yang diperbolehkan.
- Memiliki identitas, kemampuan, dan spesialisasi masing-masing.
- Dapat memiliki fungsi **ofensif**, **pendukung**, atau **kemampuan khusus** untuk menghadapi jenis musuh tertentu.

### 2.2 Tower

- Unit pertahanan yang ditempatkan pada titik penempatan khusus.
- Tower tidak hanya berfungsi sebagai penyerang otomatis.
- Tower juga dapat memiliki pasif khusus, termasuk kemampuan untuk menghadapi mekanik musuh tertentu.

> ❓ Detail jumlah Tower, variasi Tower, dan sistem penempatannya masih dalam perancangan.

---

## 3. Sistem Tactical

Tactical adalah salah satu fitur utama yang membedakan game ini dari Tower Defense biasa.

> **Aturan utama:** Setiap pertandingan hanya boleh menggunakan **satu** Tactical.

Saat ini terdapat lima konsep Tactical.

### 3.1 MERGE

Memungkinkan pemain menggabungkan Tower atau unit untuk menghasilkan kombinasi yang lebih kuat.

- ❓ Aturan penggabungan
- ❓ Kompatibilitas unit
- ❓ Hasil kombinasi

### 3.2 EVO

Memungkinkan pemain mengevolusikan unit menjadi bentuk atau tingkat yang lebih kuat.

- ❓ Tahapan evolusi
- ❓ Perubahan kemampuan

### 3.3 DIY

Tactical yang memungkinkan pemain mengambil **kendali langsung** atas unit, bukan hanya mengandalkan sistem serangan otomatis.

DIY juga menjadi Tactical khusus untuk **Ultimate sinematik**:

- Ultimate yang diinginkan bukan sekadar efek serangan biasa.
- Memiliki animasi khusus dan presentasi sinematik seperti Ultimate dalam PGR atau Wuthering Waves.
- Ultimate sinematik ini direncanakan **eksklusif untuk DIY**.

### 3.4 GAMBLE

Tactical yang menggunakan sistem **kartu acak**. Kartu yang diperoleh memberikan skill baru kepada Tower atau unit.

- ❓ Jenis kartu
- ❓ Probabilitas
- ❓ Jumlah kartu
- ❓ Aturan pemberian skill

### 3.5 SUMMONED

Tactical yang berfokus pada pemanggilan entitas atau makhluk bantuan.

> SUMMONED adalah nama pengganti dari konsep sebelumnya yang bernama **MAGIC**.

- ❓ Mekanik pemanggilan
- ❓ Jenis entitas
- ❓ Durasi
- ❓ Batas pemanggilan

### Catatan Tactical

- Pemain hanya dapat memilih satu Tactical dalam satu pertandingan.
- Setiap Tactical harus memiliki identitas gameplay yang berbeda.
- Tactical tidak boleh hanya menjadi variasi buff statistik biasa.
- ❌ **CLONE** pernah dipertimbangkan, tetapi tidak dipilih karena terlalu menyerupai mekanik spam Tower.

### Ringkasan Tactical

| Tactical | Inti konsep | Status detail |
|---|---|---|
| MERGE | Menggabungkan Tower/unit | ❓ |
| EVO | Mengevolusikan unit | ❓ |
| DIY | Kontrol langsung + Ultimate sinematik | ❓ |
| GAMBLE | Kartu acak yang memberi skill baru | ❓ |
| SUMMONED | Memanggil entitas/makhluk bantuan | ❓ |

---

## 4. Sistem Musuh

Musuh muncul berdasarkan wave. Game ini memiliki konsep musuh khusus yang mempunyai kemampuan untuk mengganggu sistem pertahanan pemain.

### 4.1 PARASITE

**Mekanik utama:** Menempel pada Tower.

- Dapat menempel pada Tower.
- Tower yang terkena PARASITE akan mengalami **stun secara berkala** jika tidak dibersihkan.
- Sebagian Tower memiliki kemampuan untuk membersihkan PARASITE.
- Sebagian Tower lainnya tidak mampu membersihkannya.

**Tujuan desain:** Pemain perlu mempertimbangkan Tower yang memiliki kemampuan pembersihan atau penanganan khusus.

### 4.2 THIEF

**Mekanik utama:** Kamuflase dan pencurian uang.

- Dapat melakukan kamuflase.
- Dapat mencuri uang atau sumber daya pemain.
- Sebagian Tower tidak dapat menyerang THIEF ketika sedang berkamuflase.
- Pemain membutuhkan unit tertentu yang mampu mendeteksi atau mengatasi kamuflase tersebut.

**Tujuan desain:** Memberikan tekanan terhadap ekonomi sekaligus sistem pertahanan pemain.

### 4.3 DISRUPTOR

**Mekanik utama:** Ketakutan dan gangguan formasi Tower.

- Dapat menyebabkan sebagian Tower berpindah-pindah karena ketakutan.
- Sebagian Tower tetap bertahan pada posisi awal.
- Sebagian Tower memiliki kemampuan untuk mendukung Tower lain agar tidak berpindah.

**Tujuan desain:** Membuat stabilitas posisi pertahanan menjadi bagian dari strategi.

### Ringkasan Musuh

| Musuh | Mekanik utama | Yang diuji | Counter (prinsip) |
|---|---|---|---|
| PARASITE | Menempel pada Tower, stun berkala | Kemampuan pembersihan gangguan | Unit/Tower yang bisa membersihkan |
| THIEF | Kamuflase, mencuri uang | Deteksi dan perlindungan ekonomi | Unit yang bisa mendeteksi/mengatasi kamuflase |
| DISRUPTOR | Membuat Tower berpindah karena takut | Kestabilan formasi pertahanan | Unit/Tower yang menjaga posisi Tower |

---

## 5. Sistem Counter dan Spesialisasi

Setiap Character dan Tower dapat memiliki pasif atau kemampuan khusus untuk menghadapi jenis musuh tertentu.

### Prinsip desain

- Tidak semua unit mampu menghadapi semua jenis musuh.
- Satu unit boleh memiliki kemampuan counter terhadap lebih dari satu jenis musuh.
- Setiap jenis musuh idealnya memiliki **minimal dua pilihan counter** dari keseluruhan roster.
- Counter tidak harus memiliki mekanik atau efektivitas yang sama.
- Pemain harus mempertimbangkan komposisi unit ketika menghadapi kombinasi musuh yang berbeda.

**Contoh:** Police dapat menghadapi THIEF dan DISRUPTOR, tetapi tidak dapat menangani PARASITE.

Sistem ini bertujuan membuat komposisi pertahanan menjadi bagian penting dari gameplay.

### Matriks counter saat ini

| Unit | PARASITE | THIEF | DISRUPTOR |
|---|:---:|:---:|:---:|
| Police (Character) | ❌ | ✅ | ✅ |
| Medic (Character) | ✅ | ❓ | ❓ |
| Detective (Character) | ❓ | ✅ | ❓ |
| Sonic (Character) | ❓ | ❓ | ❓ |
| Containment (Tower) | ❓ | ❓ | ❓ |

> ❓ = belum ditentukan, bukan berarti tidak bisa.

### Cakupan counter vs target "minimal dua pilihan"

Hasil pembacaan dari matriks di atas, bukan keputusan desain baru:

| Musuh | Counter yang sudah ada | Target |
|---|---|---|
| PARASITE | Medic | ❓ Masih perlu counter kedua |
| THIEF | Police, Detective | ✅ Sudah terpenuhi |
| DISRUPTOR | Police | ❓ Masih perlu counter kedua |

---

## 6. Roster Character

### 6.1 Police

**Status:** ✅ Dipilih

**Spesialisasi**

- Counter THIEF.
- Counter DISRUPTOR.
- Tidak dapat mengatasi PARASITE.

**Identitas kemampuan**

- Dapat menangani THIEF yang menggunakan kamuflase.
- Dapat membantu menjaga Tower agar tidak berpindah akibat gangguan DISRUPTOR.

❓ Detail senjata, statistik, animasi, dan kemampuan aktif belum ditentukan.

### 6.2 Medic

**Status:** ✅ Dipilih

**Spesialisasi**

- Counter PARASITE.

**Konsep kemampuan**

- Mampu membersihkan PARASITE dari Tower.
- Berpotensi memiliki kemampuan pemulihan atau penanganan gangguan pada Tower.

> ❓ Kemampuan pemulihan masih berupa kemungkinan, bukan keputusan final.

### 6.3 Detective

**Status:** ✅ Dipilih

**Spesialisasi**

- Counter THIEF.

**Konsep kemampuan**

- Mampu mendeteksi THIEF yang menggunakan kamuflase.
- Berpotensi menandai THIEF agar dapat diserang oleh Tower lainnya.

❓ Detail cara deteksi dan mekanisme penandaan belum ditentukan.

### 6.4 Sonic

**Status:** ✅ Dipilih

**Identitas serangan**

- Menggunakan gelombang suara.
- Serangan memiliki jangkauan area atau **Area of Effect (AoE)**.
- Tidak hanya menyerang satu target.

Sonic merupakan Character biasa, bukan Tower.

❓ Spesialisasi counter terhadap PARASITE, THIEF, atau DISRUPTOR belum ditentukan.

### Ringkasan Roster Character

| Character | Status | Peran / identitas | Counter |
|---|---|---|---|
| Police | ✅ | Menangani kamuflase, menjaga posisi Tower | THIEF, DISRUPTOR |
| Medic | ✅ | Membersihkan PARASITE, berpotensi pemulihan | PARASITE |
| Detective | ✅ | Mendeteksi dan berpotensi menandai THIEF | THIEF |
| Sonic | ✅ | Serangan gelombang suara AoE | ❓ |

---

## 7. Roster Tower

### 7.1 Containment

**Status:** ✅ Dipilih

Containment merupakan Tower dengan **mekanik ekonomi**.

**Konsep kemampuan**

- Secara berkala menangkap musuh.
- Musuh yang tertangkap akan dikonversi menjadi uang.
- Berfungsi sebagai Tower yang menghasilkan pemasukan melalui mekanik penangkapan musuh.

Containment tidak hanya berfokus pada damage, tetapi memberikan keuntungan ekonomi kepada pemain.

**Detail yang masih perlu dirancang**

- [ ] Jenis musuh yang dapat ditangkap
- [ ] Batas jumlah tangkapan
- [ ] Interval penangkapan
- [ ] Nilai uang dari setiap tangkapan
- [ ] Apakah musuh yang tertangkap langsung dihilangkan dari wave
- [ ] Apakah ada musuh yang kebal terhadap penangkapan

---

## 8. Sistem Wave

Musuh muncul berdasarkan wave. Setiap wave mempunyai susunan musuh tersendiri.

### Prinsip sistem

- Pemain menghadapi musuh secara bertahap.
- Jenis dan kombinasi musuh dapat berubah pada wave berikutnya.
- Musuh khusus seperti PARASITE, THIEF, dan DISRUPTOR menjadi tantangan yang perlu diantisipasi.
- Pemain harus menyesuaikan komposisi Character dan Tower dengan musuh yang muncul.

### Belum ditentukan

- [ ] Jumlah musuh
- [ ] Interval spawn
- [ ] Tingkat kesulitan
- [ ] Jumlah wave
- [ ] Sistem boss

---

## 9. Sistem Ekonomi

Game menggunakan **uang sebagai satu-satunya sumber daya utama**.

Tidak ada resource terpisah seperti mana, energi, atau material khusus untuk melakukan upgrade dalam konsep saat ini.

### 9.1 Sumber Pendapatan

| Sumber | Penjelasan |
|---|---|
| Wave Reward | Uang diperoleh setelah menyelesaikan wave |
| Kill Reward | Uang diperoleh ketika berhasil membunuh musuh |
| Containment | Menghasilkan uang lewat penangkapan musuh (mekanik khusus) |

### 9.2 Penggunaan Uang

Uang digunakan untuk:

- Membeli Character.
- Membeli Tower.
- Melakukan upgrade Character.
- Melakukan upgrade Tower.
- Membayar kebutuhan Tactical yang membutuhkan biaya.
- Keperluan pengembangan unit lainnya.

### Belum ditentukan

- [ ] Besaran reward
- [ ] Harga pembelian
- [ ] Biaya upgrade
- [ ] Sistem ekonomi secara keseluruhan

---

## 10. Arah Desain dan Prinsip Pengembangan

### 10.1 Hindari mekanik generik

Character dan Tower harus mempunyai identitas yang jelas. Hindari membuat unit yang hanya berbeda nama, statistik, atau jenis senjata tetapi memiliki gameplay yang sama.

### 10.2 Musuh harus memengaruhi strategi

Musuh khusus harus memberikan tantangan yang membutuhkan respons tertentu.

- PARASITE menguji kemampuan pembersihan gangguan.
- THIEF menguji kemampuan deteksi dan perlindungan ekonomi.
- DISRUPTOR menguji kestabilan formasi pertahanan.

### 10.3 Tactical harus mengubah gaya bermain

Tactical bukan sekadar pilihan buff. Setiap Tactical harus memberikan pendekatan bermain yang berbeda.

### 10.4 Komposisi unit harus berarti

Pemain tidak seharusnya selalu memilih unit dengan damage tertinggi. Kemampuan counter dan sinergi antarunit harus menjadi pertimbangan.

### 10.5 Jangan memaksakan jumlah konten

Roster tidak harus langsung besar. Lebih baik memiliki sedikit unit dengan mekanik yang kuat dan berbeda daripada banyak unit yang hanya menjadi variasi statistik.

---

## 11. Hal yang Belum Diputuskan

Daftar berikut masih terbuka dan **tidak boleh dianggap sebagai fitur final**.

### Character dan Tower

- [ ] Jumlah akhir Character
- [ ] Jumlah akhir Tower
- [ ] Detail kemampuan aktif dan pasif
- [ ] Statistik dan jenis serangan
- [ ] Sistem upgrade
- [ ] Sinergi antarunit

### Musuh

- [ ] Jenis musuh tambahan
- [ ] Musuh elite dan boss
- [ ] Variasi mekanik setiap wave
- [ ] Sistem ketahanan terhadap efek tertentu

### Tactical

- [ ] Aturan detail MERGE
- [ ] Tahapan EVO
- [ ] Mekanik kontrol langsung DIY
- [ ] Sistem Ultimate
- [ ] Sistem kartu GAMBLE
- [ ] Sistem pemanggilan SUMMONED

### Gameplay

- [ ] Sistem map
- [ ] Jalur musuh
- [ ] Sistem placement
- [ ] Durasi pertandingan
- [ ] Kondisi menang dan kalah
- [ ] Sistem multiplayer atau single-player

### Ekonomi

- [ ] Harga unit
- [ ] Reward setiap wave
- [ ] Kill Reward berdasarkan jenis musuh
- [ ] Harga upgrade
- [ ] Biaya Tactical
- [ ] Balancing ekonomi Containment

### Presentasi

- [ ] Tema dunia dan latar cerita
- [ ] Gaya visual
- [ ] Desain UI
- [ ] Animasi serangan
- [ ] Animasi Ultimate
- [ ] Efek suara dan musik

---

## 12. Ringkasan Konsep Saat Ini

| Elemen | Keputusan saat ini |
|---|---|
| Genre | Tower Defense |
| Kategori unit | Character dan Tower |
| Tactical | MERGE, EVO, DIY, GAMBLE, SUMMONED |
| Tactical per pertandingan | Satu |
| Musuh khusus | PARASITE, THIEF, DISRUPTOR |
| Character | Police, Medic, Detective, Sonic |
| Tower | Containment |
| Sistem wave | Musuh muncul per wave |
| Sumber daya | Uang |
| Sumber pendapatan | Wave Reward dan Kill Reward |
| Tower ekonomi khusus | Containment |
| Ultimate sinematik | Khusus DIY |

---

## 13. Instruksi untuk AI atau Developer

Gunakan dokumen ini sebagai konteks dasar ketika membantu mengembangkan game.

1. Jangan menganggap ide yang belum diputuskan sebagai fitur final.
2. Jangan mengubah mekanik yang sudah dipilih tanpa membicarakannya terlebih dahulu.
3. Jangan membuat Character atau Tower yang hanya memiliki mekanik generik.
4. Ketika mengusulkan ide baru, jelaskan identitas mekanik dan dampaknya terhadap gameplay.
5. Pertahankan sistem counter dan spesialisasi sebagai bagian penting dari desain.
6. Jangan menambahkan sistem resource baru tanpa alasan desain yang kuat.
7. Hindari memperluas scope secara berlebihan sebelum prototipe dasar berhasil dibuat.
8. Jika ada informasi yang belum tersedia, tanyakan atau nyatakan bahwa informasi tersebut belum ditentukan. Jangan mengarang keputusan atas nama pembuat game.

---

> **Status akhir:** Ini adalah dokumen konsep awal, bukan spesifikasi teknis final. Pengembangan selanjutnya harus mengikuti keputusan pembuat game.
