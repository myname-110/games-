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
Buka dari **Menu Pause → 🎁 Gacha & Senjata**. Harga: 100 koin (x1) atau 950 koin (x10). Animasi kotak bergetar lalu terbuka.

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

## Optimasi
Culling tile/entitas, object pooling partikel (max 100), sprite pre-render, DPR max 2 dengan penurunan otomatis saat FPS drop, pause saat tab tidak aktif, SFX di-throttle.

## Deploy ke GitHub Pages
1. Buat repo baru, upload `index.html` dan `README.md` ke root.
2. Settings → Pages → Source: **Deploy from a branch** → `main` / `(root)` → Save.
3. Buka `https://USERNAME.github.io/NAMA-REPO/` setelah ±1 menit.
