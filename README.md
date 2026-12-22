# Mifjpn Acoustic Steps (Bedrock)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Platform: Bedrock 1.26+](https://img.shields.io/badge/Minecraft_Bedrock-1.26%2B-green.svg)](https://github.com/mifjpn/Mifjpn-Acoustic-Steps-Bedrock/releases)
[![Audio: 1ch Mono OGG](https://img.shields.io/badge/Audio-1ch_Mono_OGG-teal.svg)](#technical-specifications)

Expanded 31-surface 1ch mono acoustic footsteps resource pack with 3-tier phase-dispersed randomness for Minecraft Bedrock 1.26+ & GeyserMC.

Replaces block walking sounds with `558` 1-channel mono `.ogg` files organized across `31` surface material classes (`18` phase-dispersed takes per surface), mapped to `93` Bedrock `step.*` events without modifying textures, models, entities, shaders, or UI.

---

## Features

- **3-Tier Phase-Dispersed Randomness (`18` Takes per Surface / `558` Mono OGGs)**
  Each surface pool combines 3 low-dispersion firm impacts (`weight: 1`), 10 mid-dispersion standard steps (`weight: 4`), and 5 deep-dispersion light steps (`weight: 2`), paired with per-event `min_pitch` / `max_pitch` modulation.
- **Single-Material `step.*` Mapping (`93` Events / `31` Surfaces)**
  Each `step.*` event binds to a single dedicated surface folder—including muffled cushion acoustics for `moss`, crisp compacted-snow friction for `snow`, and hard non-shattering taps (`solidice`) for `step.ice`.
- **3D Spatial Audio Ready (1-Channel Mono OGG)**
  Encoded in 1-channel mono OGG Vorbis under `category: "player"` for directional positioning and distance attenuation in Bedrock.
- **Walking Footsteps Only & Stack-Friendly**
  Excludes water splashes, jump/landing thuds, armor foley, mob audio, and ambient overrides. Standalone `resources` pack with no dependencies; works alongside shaders, 3D packs, and GeyserMC.

---

## Surface Material Coverage

| Material Group | Surface Folders | Mapped `step.*` Events |
| :--- | :--- | :--- |
| **Stone & Masonry** | `concrete`, `gravel`, `marble`, `stone` | `step.basalt`, `step.bone_block`, `step.calcite`, `step.decorated_pot`, `step.deepslate`, `step.deepslate_bricks`, `step.deepslate_tiles` (+9) |
| **Wood & Bamboo** | `bamboo`, `bluntwood`, `deckwood`, `ladder`, `squeakywood`, `wood` | `step.bamboo`, `step.bamboo_wood`, `step.bamboo_wood_hanging_sign`, `step.cherry_wood`, `step.cherry_wood_hanging_sign`, `step.chiseled_bookshelf`, `step.creaking_heart` (+7) |
| **Foliage & Moss** | `brush`, `grass`, `leaves`, `moss`, `petals` | `step.azalea`, `step.azalea_leaves`, `step.big_dripleaf`, `step.cave_vines`, `step.cherry_leaves`, `step.grass`, `step.hanging_roots` (+11) |
| **Earth, Sand & Viscous** | `dirt`, `lino`, `mud`, `quicksand`, `sand`, `slime` | `step.candle`, `step.dirt_with_roots`, `step.frog_spawn`, `step.honey_block`, `step.mud`, `step.mud_bricks`, `step.muddy_mangrove_roots` (+15) |
| **Metal & Chain** | `chain`, `metal`, `metalbar`, `metalbox` | `step.ancient_debris`, `step.anvil`, `step.chain`, `step.copper`, `step.copper_grate`, `step.heavy_core`, `step.iron` (+2) |
| **Crystal & Glass** | `crystal`, `glass` | `step.amethyst_block`, `step.amethyst_cluster`, `step.copper_bulb`, `step.coral`, `step.froglight`, `step.pointed_dripstone`, `step.sculk_sensor` |
| **Snow & Solid Ice** | `muffledice`, `snow`, `solidice` | `step.ice`, `step.powder_snow`, `step.snow` |
| **Fabric & Soft Blocks** | `rug` | `step.cloth`, `step.cobweb`, `step.sponge`, `step.web` |

---

## Installation

1. Download **`Mifjpn-Acoustic-Steps-Bedrock.mcpack`** from [Releases](https://github.com/mifjpn/Mifjpn-Acoustic-Steps-Bedrock/releases).
2. Open the `.mcpack` file to import it into Minecraft Bedrock Edition.
3. Enable **Mifjpn Acoustic Steps (Bedrock)** under **Settings → Global Resources** (or World Resource Packs).

For **GeyserMC** or Bedrock Dedicated Server, place `Mifjpn-Acoustic-Steps-Bedrock.mcpack` (or the unpacked `Mifjpn-Acoustic-Steps-Bedrock` folder) into your Geyser `packs/` or server `resource_packs/` directory.

---

## Pack Structure

```text
Mifjpn-Acoustic-Steps-Bedrock/
├── manifest.json
├── pack_icon.png
└── sounds/
    ├── sound_definitions.json
    └── mifjpn_acstep/
        ├── mineral/  (concrete, gravel, marble, stone)
        ├── timber/  (bamboo, bluntwood, deckwood, ladder, squeakywood, wood)
        ├── flora/  (brush, grass, leaves, moss, petals)
        ├── earth/  (dirt, lino, mud, quicksand, sand, slime)
        ├── alloy/  (chain, metal, metalbar, metalbox)
        ├── vitreous/  (crystal, glass)
        ├── cryo/  (muffledice, snow, solidice)
        └── textile/  (rug)
```

## Technical Specifications

- **Pack Format**: `manifest.json` format `2` / `sound_definitions.json` format `1.20.20`
- **Minimum Engine Version**: `1.26.0`
- **Module Type**: `resources` (standalone)
- **Sound Events**: `93` `step.*` events (`category: "player"`)
- **Audio Assets**: `558` files (`31` surfaces × `18` variations, `1ch` mono OGG Vorbis)

---

## 日本語概要

**Mifjpn Acoustic Steps (Bedrock)** は、Minecraft 統合版（Bedrock Edition 1.26以降）および **GeyserMC** 向けのブロック歩行音（`step.*`）専用リソースパックです。

- **位相差3階層ランダムネス（`31`材質 × 各`18`音 ＝ 計`558`音）**: 踏み込みの強弱に応じた3段階のオールパス位相分散（Firm 3音 / Walk 10音 / Wander 5音）とイベント別のランダムピッチ揺らしを組み合わせ、連続歩行時の機械的なループ感を抑えています。
- **材質別の音響チューニング**: 苔（`moss`）の吸音クッション感、締まった雪（`snow`）のキュッキュッとした圧雪摩擦音、氷塊（`solidice` / `step.ice`）の硬質なタップ音など、`93`個の `step.*` イベントを単一材質ごとに分離して割り当てています。
- **純粋な歩行音のみ・他パックと併用可能**: 1chモノラル `.ogg` のみを収録し、水音・着地音・防具音・テクスチャ・UIの変更を含まないため、シェーダーや3Dリソースパックとも競合しません。

---

## License & Attribution

Pack architecture, definitions, and phase-dispersed remaster under the [MIT License](LICENSE) — Copyright (c) 2026 Alpha (mifjpn). See [`LICENSE`](LICENSE) for third-party open audio attributions (CC0 1.0 / CC BY 4.0 / pre-1.15 MIT).
