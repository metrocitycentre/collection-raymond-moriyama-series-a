# Global Television Network — v1.5 final production handoff

**Build date:** 2026-12-28 (Toronto). **Status:** Unpacked RC5 v1.5 approved in game by Donald; packed final ZIPs passed automated QA. Packed-game smoke test and asset upload pending. Do not publish yet.

## Verified assets

| Edition | ZIP filename | ZIP bytes | SHA-256 |
|---|---|---:|---|
| MaxisNite | MCC-Global-Television-Network-v1.5-MaxisNite.zip | 4,009,786 | `42211da0df53c5425dc98e5406a0fa3c29c1d4eca9ef4c408324c243b230eb0e` |
| DarkNite | MCC-Global-Television-Network-v1.5-DarkNite.zip | 3,868,432 | `664ab1164f11bd73efaacf207e4285531a84e8b20133a1e3712e7723d5f86d8a` |

Each ZIP has exactly one installable DAT of the matching name (replace .zip with .dat), 14,063,119 bytes. No other files. Both contain 2,918 distinct TGIs, 37 model groups and 2,706 rechecked references (2,081 internal, 624 exact native, one stock optional Close sound group mismatch identical to native commercial query). Zero external required asset dependencies, zero unresolved required resources, zero internal/native collisions. Resource equivalence: 2,917 payloads byte-identical, one approved metadata-only query footer PNG change; no TGI changes. Across editions 698 nighttime texture payloads differ; all other resources identical. No copies of native game data. No rerendering, architectural or gameplay changes. Query GUID B8D66F00, existing double simoleon indicator and approved UI controls unchanged.

## Building statistics

11×11 (176×176 m), occupant size 176×26.85×176 m, ploppable CO$$ landmark, 240 jobs, plop §68,000, bulldoze §4,200, monthly §0, power 95, water 32, flammability 35, Landmarks item order 0. Pollution at center (air/water/garbage/radiation): 2/1/9/0; radii (cells): 2/2/0/0. No explicit crime property. Native cohort retained. No functional custom transit paths; decorative south/east driveway access. Standard camera views only; arbitrary 3D Camera DLL angles unsupported.

## Draft release

[Unpublished release draft](https://github.com/metrocitycentre/collection-raymond-moriyama-series-a/releases/edit/untagged-8e409c89d20aa5eb5a39), configured tag `global-television-v1.5`, targeting this release-prep branch. Tag is created when published. Local upload blocked by browser file-access setting and CLI expired authentication; attach the two verified local ZIPs before publication. Intended URLs (not live yet):

- https://github.com/metrocitycentre/collection-raymond-moriyama-series-a/releases/download/global-television-v1.5/MCC-Global-Television-Network-v1.5-MaxisNite.zip
- https://github.com/metrocitycentre/collection-raymond-moriyama-series-a/releases/download/global-television-v1.5/MCC-Global-Television-Network-v1.5-DarkNite.zip

Keep the original release-prep documents in this PR; use these confirmed stats, checksums and provisional URLs in the website/STEX/sc4pac handoff. Do not activate downloads until actual public URLs and file hashes have been verified. Test one packed edition at a time in isolation: menu, plop and orientation, day/night, query, jobs and save/reload; then test the other edition. Do not install both simultaneously.
