# Mifjpn Acoustic Steps (Bedrock)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Platform: Bedrock 1.26+](https://img.shields.io/badge/Minecraft_Bedrock-1.26%2B-green.svg)](https://github.com/mifjpn/Mifjpn-Acoustic-Steps-Bedrock/releases)
[![Audio: 1ch Mono OGG](https://img.shields.io/badge/Audio-1ch_Mono_OGG-teal.svg)](#technical-specifications)

Standalone acoustic block-surface footsteps (`step.*`) resource pack for **Minecraft Bedrock Edition 1.26+**.

Designed as a clean, conflict-free audio layer, this pack replaces block walking sounds with `497` 1-channel mono `.ogg` recordings organized across `31` distinct surface material classes—without touching textures, models, entities, shaders, UI, or non-walking sound events.

---

## Features

- **Single-Material `step.*` Mapping (`93` Events / `31` Surface Folders)**
  Maps `497` mono `.ogg` waveforms across `31` acoustic surface folders to `93` Bedrock `step.*` block events, keeping each event bound to a single matching material folder with no cross-material mixing.
- **3D Spatial Audio Ready (1-Channel Mono OGG)**
  All audio files are encoded in 1-channel mono OGG Vorbis (`44.1 kHz` / `48 kHz`) under the `player` sound category, preserving directional positioning and distance attenuation in Bedrock's 3D sound engine.
- **Weighted Walking Cadence**
  Multi-cadence folders use weighted random selection (`walk`: weight `4`, `wander`: weight `2` at `0.62` volume, `run`: weight `1` at `0.76` volume) so ordinary movement sounds natural and reduces repetitive loops.
- **Walking Footsteps Only**
  Excludes water/swimming splashes, jump/landing thuds, armor/equipment foley, mob sounds, and ambient/weather overrides.
- **Standalone & Stack-Friendly**
  Pure `resources` module with no `dependencies` and no Behavior Pack or experimental toggles required. Stacks cleanly alongside shaders, high-resolution texture packs, 3D item/block models, and GeyserMC servers while keeping survival achievements intact.

---

## Surface Material Coverage

The `31` acoustic folders are mapped 1-to-1 to `93` Bedrock `step.*` block events across seven material groups:

| Material Group | Acoustic Folders (`31`) | Representative `step.*` Events |
| :--- | :--- | :--- |
| **Stone & Masonry** | `stone`, `concrete`, `marble`, `gravel` | `step.stone`, `step.deepslate`, `step.tuff`, `step.basalt`, `step.calcite`, `step.bone_block`, `step.gravel`, `step.netherrack` |
| **Wood & Bamboo** | `wood`, `bluntwood`, `deckwood`, `squeakywood`, `bamboo`, `ladder` | `step.wood`, `step.stem`, `step.nether_wood`, `step.cherry_wood`, `step.chiseled_bookshelf`, `step.bamboo`, `step.bamboo_wood`, `step.ladder`, `step.scaffolding` |
| **Foliage & Flora** | `grass`, `moss`, `leaves`, `petals`, `brush` | `step.grass`, `step.moss`, `step.nyllium`, `step.azalea_leaves`, `step.cherry_leaves`, `step.pink_petals`, `step.roots`, `step.vines`, `step.leaf_litter` |
| **Earth, Sand & Viscous** | `dirt`, `sand`, `quicksand`, `mud`, `slime`, `lino` | `step.dirt_with_roots`, `step.packed_mud`, `step.sand`, `step.soul_sand`, `step.mud`, `step.sculk`, `step.slime`, `step.honey_block`, `step.resin` |
| **Metal & Chain** | `metal`, `metalbox`, `metalbar`, `chain` | `step.iron`, `step.copper`, `step.anvil`, `step.netherite`, `step.heavy_core`, `step.copper_grate`, `step.chain` |
| **Crystal, Glass & Snow/Ice** | `crystal`, `glass`, `snow`, `weakice`, `muffledice` | `step.amethyst_block`, `step.pointed_dripstone`, `step.sculk_sensor`, `step.froglight`, `step.copper_bulb`, `step.snow`, `step.ice`, `step.powder_snow` |
| **Fabric & Soft Blocks** | `rug` | `step.cloth`, `step.sponge`, `step.cobweb` |

---

## Installation

1. Download **`Mifjpn-Acoustic-Steps-Bedrock.mcpack`** from [Releases](https://github.com/mifjpn/Mifjpn-Acoustic-Steps-Bedrock/releases).
2. Open the `.mcpack` file to import it directly into Minecraft Bedrock Edition.
3. Activate **Mifjpn Acoustic Steps (Bedrock)** under **Settings → Global Resources** (or inside individual World Resource Packs).

For Bedrock Dedicated Server or **GeyserMC**, place the unpacked `Mifjpn-Acoustic-Steps-Bedrock` directory (or `.mcpack`) into your server's `resource_packs` / Geyser `packs` folder.

---

## Pack Structure

```text
Mifjpn-Acoustic-Steps-Bedrock/
├── manifest.json
├── pack_icon.png
└── sounds/
    ├── sound_definitions.json
    └── presencefootsteps/
        └── blocks/
            └── step/
                ├── bamboo/
                ├── bluntwood/
                ├── brush/
                ├── ... (31 surface folders / 497 mono .ogg files)
                └── wood/
```

## Technical Specifications

- **Pack Format**: `manifest.json` format `2` / `sound_definitions.json` format `1.20.20`
- **Minimum Engine Version**: `1.26.0`
- **Module Type**: `resources` (standalone, zero dependencies)
- **Sound Events**: `93` `step.*` events (`category: "player"`)
- **Audio Assets**: `497` files (`1ch` mono OGG Vorbis, `44.1 kHz` / `48 kHz`)

---

## 日本語概要

**Mifjpn Acoustic Steps (Bedrock)** は、Minecraft 統合版（Bedrock Edition 1.26以降）向けの**ブロック歩行音（`step.*`）専用リソースパック**です。

- **純粋な歩行音のみを収録**: `31`種類の材質フォルダ・計`497`個のモノラル（1ch）`.ogg` 音源を、`93`個の `step.*` イベントへ1イベント1材質でマッピングしています。水音・着地衝撃音・防具音・環境音・Mob音などの非歩行サウンドは含みません。
- **3D定位と自然なランダム抽選**: 統合版の3D空間オーディオで距離減衰・方向定位が正しく機能する1chモノラル音源に統一し、`walk` / `wander` / `run` の抽選ウェイトを調整しています。
- **他パックと競合しない単体構成**: テクスチャ・モデル・エンティティ・UI・シェーダーを一切変更しない純粋な `resources` パックのため、他のシェーダーや3Dリソースパック、GeyserMC サーバーともそのまま併用でき、サバイバルの実績も維持されます。

**導入方法**: [Releases](https://github.com/mifjpn/Mifjpn-Acoustic-Steps-Bedrock/releases) から `Mifjpn-Acoustic-Steps-Bedrock.mcpack` をダウンロードして開くだけでインポートされます。「設定 → グローバルリソース」から有効化してください。

---

## License

[MIT License](LICENSE) — Copyright (c) 2026 Alpha (mifjpn)
