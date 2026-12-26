# Inventory HUD Next

WebAssembly HUD mod for Minecraft Horizon (`0342a42` / Minecraft `26.4.1`).

## Features
- **Armor & Equipment HUD**: shows durability of armor and held items around the hotbar or in screen corners (percent, remaining durability, damage taken, or fraction), plus empty inventory slots counter, bow/crossbow arrow counter, and held item total count.
- **Inventory HUD**: 3×9 main inventory preview with horizontal/vertical layout, mini mode, background opacity, and position offsets.
- **Potions / Status Effects HUD**: active effects with vanilla icons, localized names, Roman numerals, and timers (`0:01` last-second rounding and `1h05` compact format for long effects).
- **Native Horizon Settings & Keybinds**: full English and Russian translations, configurable in **Options → Mods → Inventory HUD Next** and rebindable toggle keys (`O` — Inventory HUD, `I` — Armor HUD, `U` — Potions HUD).
<img width="2412" height="1368" alt="image" src="https://github.com/user-attachments/assets/57ce3874-fca9-4650-8a01-1b90c84e8b79" />

## Build & Check
```bash
cargo horizon-mod build --wasm
cargo horizon-mod check target/horizon-mod/inventory_hud_next.hmod
```

## Notice
Inspired by Inventory HUD+; an independent clean-room implementation for Horizon sharing no code or assets with it, and not affiliated with or endorsed by its author.

## License
MIT — see [LICENSE](LICENSE).
