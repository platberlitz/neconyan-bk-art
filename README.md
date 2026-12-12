# Boxes & Kitties art pack

Downloadable art for Boxes & Kitties, the tabletop mode in [Neconyan](https://github.com/platberlitz/Neconyan). I keep it out of the main repo so a fresh install stays small: Neconyan ships 19 core images and fetches the rest from here when you ask for them.

Art version 1.0.3 has 268 assets. Every one was drawn to the same house style sheet (it's in `style/`), and I went through all 268 before tagging 1.0.0. 1.0.3 redraws all 14 of Beau's standing sprites to proper adult proportions; Bella's 14 sprites and the other 17 archives are unchanged from 1.0.2.

## What's in it

The images live as zip archives on the [v1.0.3 release](https://github.com/platberlitz/neconyan-bk-art/releases/tag/v1.0.3), one per chapter. Git only holds the metadata, so cloning the repo won't drag 24 MB of WebPs along with it.

| Chapter | Archive | Files |
| --- | --- | --- |
| GM expressions | `bk-art-gm-v1.0.3.zip` | 28 |
| Covers and key art | `bk-art-covers-v1.0.3.zip` | 45 |
| One per genre (16 of them) | `bk-art-genre-<id>-v1.0.3.zip` | 13 each |

- **GM expressions**: 24 expressions and 4 combat poses for Beau and Bella at 512x768, including full-size versions of the 8 expressions Neconyan bundles at 384x576.
- **Covers and key art**: 12 genre covers with 720x1280 phone versions, 12 pieces of emblem art (4 of them key art, all 4 with phone versions) and 8 ending plates.
- **Genre chapters**: backgrounds, archetype sprites, companion portraits and a boss for each genre. Eight of them also carry a 1280x720 copy of the genre's core background, which Neconyan bundles at 960x540, so installing the chapter sharpens it.

Each archive is flat: plain `name.webp` files, no folders, nothing outside what `manifest.json` lists for it.

## Files in this repo

- `manifest.json` - the pack in one file: base URL, every archive with its size and sha256, every file inside it, the 19 core files, and all 268 assets with alt text, tags, focus point, safe box and provenance.
- `SHA256SUMS.txt` - checksums for the 18 archives and `manifest.json`.
- `catalogue-public.json` - the asset list as I planned it: ids, kinds, sizes, framing and alt text.
- `style/house-style-sheet.md` and `.json` - the style rules every image was made to.

Provenance is kept short on purpose: the model, the stage, a hash of the prompt and the sha256 of each reference image. The prompts and reference images themselves stay with me.

## How Neconyan uses it

Neconyan reads `manifest.json`, downloads a chapter over HTTPS from this release, checks the archive's size and sha256 before opening it, then checks every file again on the way out, refusing any name the manifest doesn't list. If you'd like to check a download by hand:

```bash
gh release download v1.0.3 -R platberlitz/neconyan-bk-art
sha256sum -c SHA256SUMS.txt
```

The archives are built deterministically (sorted entries, stored rather than compressed, fixed timestamps), so rebuilding them from the same images gives the same checksums.

## What changed in 1.0.3

All 14 of Beau's standing sprites (`gm-beau-*`) have been redrawn from a new adult anchor so he reads as a tall, broad-shouldered adult butler rather than looking oddly boyish next to Bella. Every expression and both combat poses keep his face, swept-back hair, crooked bow tie and single white glove on his right hand (bare left hand), and his head centre stays locked across expression swaps. Both the 14 512x768 sprites in `bk-art-gm-v1.0.3.zip` and the 4 384x576 core file entries in `manifest.json` (`neutral`, `pleased`, `worried` and `grim`) were updated to match.

All 14 of Bella's sprites inside `bk-art-gm-v1.0.3.zip` and all 17 other chapter archives hold the exact same images as 1.0.2, byte for byte; only the filenames changed for the new version. If you already have 1.0.2, the GM expressions archive is the only one you need to fetch again.

## What changed in 1.0.2

Beau's neutral sprite (`gm-beau-neutral`) now uses a livelier conversational pose - his gloved right hand is raised in an open gesture while his left hand rests on his hip, instead of standing stiffly with both arms down at his sides. Both the 512x768 sprite in `bk-art-gm-v1.0.2.zip` and the 384x576 core file metadata in `manifest.json` were updated to match.

The other 17 archives hold the exact same images as 1.0.1, byte for byte; only the filenames changed for the new version. If you already have 1.0.1, the GM expressions archive is the only one you need to fetch again.

## What changed in 1.0.1

`keyart-table` and `keyart-tray` now have 720x1280 phone versions in the covers archive. In 1.0.0 they had none: both show Beau and Bella side by side, and every 9:16 crop I tried cut through a face, so phones got the landscape art cropped to fit. This time I recomposed both as new portrait scenes instead of cropping, and checked that the focus point and safe box hold on three phone sizes.

The other 17 archives hold exactly the same images as 1.0.0, byte for byte. Only the names changed to match the new version. If you already have 1.0.0, the covers archive is the only one worth downloading again.

## Known gaps

The smaller srcset sizes in the plan (960 wide backgrounds, 384 wide sprites, 256 wide medallions) aren't in the archives. I left them out to keep the download small, and a browser can scale the full-size images down on its own.

## Licence

AGPL-3.0, the same as Neconyan. See `LICENSE`.
