# Nuvio Custom Collection Assets

Custom artwork for the **✨ New Releases** collection, matching the style of [luckynumb3rs/stremio-perfect-setup](https://github.com/luckynumb3rs/stremio-perfect-setup).

## How this works

Images are served via jsDelivr CDN:
```
https://cdn.jsdelivr.net/gh/SpengeSec/nuvio-collections@main/collections/new-releases/{type}/{slug}.webp
```

Types: `cover` (1536×864) · `backdrop` (1920×1080) · `focused` (558×314, animated) · `title` (820×200)

## Regenerating artwork

Artwork is generated from TMDB + FanArt.tv data. To refresh with current content:

```bash
python3 generate_assets.py
```

After regenerating, commit and push — jsDelivr cache will clear automatically within ~24h.
Purge manually: `https://purge.jsdelivr.net/gh/SpengeSec/nuvio-collections@main/collections/new-releases/`

## Folder contents

```
collections/new-releases/
├── cover/           ← folder thumbnail (1536×864)
├── backdrop/        ← hero background (1920×1080)
├── focused/         ← animated hover effect (558×314, 5 frames)
└── title/           ← white text logo (820×200, transparent bg)
```

## Regenerating (local only)

The generation script (`generate_assets.py`) is kept local and never committed — it contains API keys.
To regenerate on a new machine, recreate it with your TMDB and FanArt.tv API keys.
