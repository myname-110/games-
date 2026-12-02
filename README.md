# Pixel Realm

Game RPG open-world ringan (HTML + CSS + JS murni, satu file) untuk Chrome mobile. Tanpa asset, tanpa backend, tanpa build.

## Kontrol
**Touch (landscape):** geser area kiri = joystick analog · ⚔️ serang (tahan untuk auto-repeat, auto-aim) · ✨ skill AoE · 💨 dash · 🧪 potion · ⏸ pause

**Desktop:** WASD/panah = gerak · Spasi = serang · Q = skill · Shift = dash · E = potion · Esc = pause

## Fitur
- Dunia 120×120 tile: padang rumput, hutan, danau + minimap
- 3 musuh (Slime, Serigala, Golem), knockback, damage popup, hit spark, screen shake
- EXP/level, drop gold & potion (auto-pickup), quest berantai
- Optimasi: culling, object pooling partikel (max 100), DPR max 2 + turun otomatis saat FPS drop, pause saat tab tidak aktif

## Deploy ke GitHub Pages
1. Buat repo baru di GitHub, upload `index.html` dan `README.md` ke root.
2. Settings → Pages → Source: **Deploy from a branch** → Branch: `main` / `(root)` → Save.
3. Tunggu ±1 menit, buka `https://USERNAME.github.io/NAMA-REPO/`.
