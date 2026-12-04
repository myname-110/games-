# Pixel Realm

Game RPG open-world ringan (HTML + CSS + JS murni, satu file `index.html`) untuk Chrome mobile. Tanpa asset eksternal, tanpa backend, tanpa build — langsung bisa di-host di GitHub Pages.

## Kontrol
**Touch (landscape):** geser area kiri = joystick analog · ⚔️ serang (tahan = auto-repeat, auto-aim) · ✨ skill AoE · 💨 dash · 🧪 potion · ⏸ pause · 🔊 mute

**Desktop:** WASD/panah = gerak · Spasi = serang · Q = skill · Shift = dash · E = potion · Esc = pause

## Fitur
- Dunia 120×120 tile (padang, hutan, danau) + minimap, 3 jenis musuh, knockback, damage popup, screen shake
- EXP, level, drop gold & potion (auto-pickup), quest berantai

### Audio (Web Audio API)
Semua suara disintesis lewat kode (tanpa file mp3/wav): swing, whoosh (dash), zap (skill), hit, coin/potion pickup, level up, portal. Tombol 🔊/🔇 di bawah minimap untuk mute. Audio aktif setelah sentuhan/klik pertama (aturan browser).

### Gacha & Senjata
Buka dari **Menu Pause → 🎁 Gacha & Senjata**. Harga: 100 koin (x1) atau 950 koin (x10). Kotak bergetar makin kencang lalu meledak dengan kilatan warna rarity; hadiah muncul satu per satu dengan efek suara dan cahaya (ketuk hasil untuk melewati animasi).

| Rarity | Rate | Damage dasar | Catatan |
|---|---|---|---|
| Common | 55% | 9–14 | |
| Uncommon | 28% | 20–23 | |
| Rare | 12% | 32–36 | |
| Legendary | 4% | 52–58 | |
| Mythic | 0.9% | 85–90 | Skill khusus: **Gelombang Energi** (tebasan jarak jauh) atau **Lifesteal** |
| Impossible | 0.1% | 170 | Damage tertinggi, punya kedua skill |

Inventory bisa di-scroll; tekan **Pakai** untuk equip. Damage serangan dasar mengikuti senjata yang dipakai dan naik seiring level.

### Level, Portal & Map Baru
- Level maksimum **140**.
- Di level 20, 40, 60, 80, 100, 120, 140 muncul quest **Cari Portal** (portal berputar + panah penunjuk arah + jarak, juga tampil di minimap).
- Masuk portal = pindah ke map baru (8 map total: Padang Hijau, Gurun Senja, Tanah Salju, Rawa Gelap, Vulkanik, Hutan Kristal, Langit Emas, Void).
- Tiap map berikutnya: musuh lebih tebal HP-nya, lebih sakit damage-nya, dan EXP + gold lebih besar.

### Pengaturan Grafik
Menu Pause → **⚙ Grafik** (klik untuk ganti: Low → Medium → High → Ultra, tersimpan otomatis).

| Level | Resolusi | Partikel | Fitur |
|---|---|---|---|
| Low | 1x | sedikit | tanpa bayangan & bunga, pedang sederhana |
| Medium | maks 1.5x | sedang | + bayangan, bunga, aura bilah pedang |
| High | maks 2x | normal | + tekstur tanah, pohon ber-shading & bayangan, kilau air, percikan & slash berlapis sesuai rarity |
| Ultra | supersampling hingga 3x | banyak (240) | + cahaya di tanah (bercak sinar & cahaya sekitar pemain), pohon bergoyang, busa tepi danau, glow aditif (aura karakter, ujung pedang, portal), tuft rumput, vignette |

### Visual Pedang per Rarity
Ukuran, warna, dan efek bilah berbeda tiap rarity: Common polos, Uncommon hijau, Rare biru + aura, Legendary emas + percikan, Mythic magenta + gagang bergem + aura, Impossible bilah gelap dengan tepi pelangi. Slash dan ikon di inventory ikut bercahaya sesuai rarity.

## Major Update

### Sistem Skill (Transformasi)
Tombol di kanan bawah: Skill 1, 2, 3 (keyboard 1–3, atau Shift/Q) dan Skill 4 🌑 (keyboard 4). Fungsi Skill 1–3 **berubah mengikuti Skill 4**:
| Tombol | Mode Normal | Mode Transformasi (Skill 4 aktif) |
|---|---|---|
| Skill 1 | 💨 Dash (cooldown 0,7 dtk, pakai stamina) | 🌪️ Badai Tornado — melaju ke musuh, warna mengikuti rarity senjata (cd 6 dtk) |
| Skill 2 | 🐗 Seruduk 3 detik — lari cepat, kebal, menabrak & mendorong musuh (cd 10 dtk) | ❄️ Stun Es Beku area — musuh sekitar beku 3 dtk, bos 1,2 dtk (cd 10 dtk) |
| Skill 3 | 🌀 Berputar 1× — tebasan 360° (cd 5 dtk) | ☄️ Hujan Meteor — 6 meteor, ledakan AoE saat mendarat (cd 12 dtk) |
| Skill 4 | 🌑 Transformasi: aura hitam pekat, damage ×1,8, speed ×1,35, aktif 60 dtk (cooldown 50 dtk) | — |

Ikon tombol berubah otomatis; saat durasi 60 detik habis, tombol kembali ke Mode Normal. Cooldown Mode Normal dan Transformasi dihitung terpisah. **Basic attack ke-3** selalu memicu ledakan kecil AoE.

### Toko
Bangunan toko 🏠 di dekat titik spawn setiap map. Dekati → muncul tombol 🛒 (keyboard: F). Bisa **jual senjata** (harga per rarity: 10 / 30 / 100 / 400 / 2000 / 8000 koin), jual semua duplikat sekaligus, dan beli potion. Senjata yang dipakai tidak bisa dijual.

### Musuh
Variasi baru: Kelelawar (cepat), Orc (tanky), Elite (sangat kuat). Hingga 40 musuh aktif, spawn lebih cepat, dan makin banyak varian kuat di map yang lebih tinggi.

### Bos Penjaga Portal
Di level 20, 40, 60, ... portal muncul **terkunci** dan dijaga bos (HP tebal, kebal knockback). Pola serangan: kejar → terjang (telegraf garis merah) → gelombang kejut (telegraf lingkaran merah); di bawah 50% HP lebih agresif. Setelah bos kalah, pilih 1 skill pasif (bisa menumpuk): 🩸 Lifesteal, ⚔️ Damage +20%, 👟 Speed +10%, ⏳ Cooldown −12%. Portal lalu terbuka.

### Side Quest Dungeon (Level 100, opsional)
Pintu dungeon tersembunyi muncul di map (tanpa petunjuk arah) — jelajahi untuk menemukannya, lalu tekan 🚪. Dungeon berisi **10 stage**, tiap stage 1 bos yang makin sulit. Setelah bos ke-10 kalah: cutscene sayap, title **"Tidak Terkalahkan"**, dan senjata spesial **Pedang Impossible** (damage tertinggi, otomatis dipakai).

### Visual & Audio
Efek skill memakai particle pool (maks 240 di Ultra) + sprite glow pre-render. SFX baru (Web Audio): ledakan, es, kegelapan, tornado.

## Sistem Render & Optimasi
- **Chunk cache:** terrain statis (tekstur tanah, bunga, rumput, bayangan pohon, busa danau) digambar sekali per blok 8×8 tile ke offscreen canvas (cache LRU 30 blok + prefetch). Tiap frame hanya ~10 `drawImage`, bukan ratusan tile — ini yang membuat grafik Ultra tetap lancar.
- Elemen dinamis (air berkilau, pohon, bercak cahaya) memakai daftar global dengan culling, tanpa scan semua tile.
- Sprite pre-render (pohon, musuh, glow), object pooling partikel, comparator sort di-hoist (minim alokasi/GC).
- Resolusi dinamis dua arah: turun otomatis saat FPS drop, naik lagi bila stabil.
- Pause saat tab tidak aktif, SFX di-throttle.

## Deploy ke GitHub Pages
1. Buat repo baru, upload `index.html` dan `README.md` ke root.
2. Settings → Pages → Source: **Deploy from a branch** → `main` / `(root)` → Save.
3. Buka `https://USERNAME.github.io/NAMA-REPO/` setelah ±1 menit.
