# iOS 18 Square App Icons

Square, full-bleed **1024×1024 RGB PNG** app icons based on iOS 18 artwork.

iOS adds the rounded-corner mask itself, so these masters are intentionally **not pre-rounded** and have **no transparency**.

## Contents

- `icons/` — 56 PNGs, named `<App Name>.png`
- `IconBundles/` — the same 56 PNGs, named `<BundleID>.png` (Cowabunga / GestaltMoon format)
- `iOS18-Square-Icons.zip` — flat archive of `<BundleID>.png` files (theme repo / GestaltMoon download)
- `iOS18-Square-Icons.theme` — Cowabunga Lite `.theme` archive (`IconBundles/<BundleID>.png`)
- `icon-themes.json` — Cowabunga/GestaltMoon online theme repo index
- `BUNDLE_IDS.md` — app name → bundle ID mapping
- `Preview.png` — contact sheet
- `MANIFEST.tsv` — source/hash status for every target

## GestaltMoon (iOS 26+)

1. Sideload [GestaltMoon](https://github.com/eliyaabouei-cloud/GestaltMoon) and grant file access (**Tools → Access → Set Up Access**).
2. Open **Custom App Icons → Import Theme** and use any of:
   - **Browse Theme Repo** → paste `https://raw.githubusercontent.com/HaloRage/ios18-square-app-icons/main/icon-themes.json`
   - **Import Theme Folder** → select `IconBundles`
   - **Select PNG files** → select `<BundleID>.png` files
3. Leave **Auto-hide original app & replace in place** on, tap **Apply**, then **Refresh SpringBoard** (or reboot).
4. Restore anytime via **Custom App Icons → Restore All & Original Layout**.

## Cowabunga / Cowabunga Lite

- **Cowabunga Lite** (macOS/Windows): **Icon Theming → Import `.theme`** and select `iOS18-Square-Icons.theme`, then **Apply Tweaks**.
- **Cowabunga (MDC)**: place `IconBundles/` in the app's Themes folder, or add the repo URL
  `https://raw.githubusercontent.com/HaloRage/ios18-square-app-icons/main/icon-themes.json` in Explore.
- Both expect `<BundleID>.png` (optional `-large`, `@2x`, `@3x` suffixes). See `BUNDLE_IDS.md`.

Only apps actually installed on the device are themed. Clock and Calendar live icons should be left untouched if you want their animation.

## Sources

- 40 icons extracted from the iOS 18.0 IPSW (`iPhone12,1_18.0_22A3354_Restore.ipsw`) asset catalogs.
- 16 icons sourced from official App Store/developer artwork or true-1024 iOS 18 masters.

## Skipped

10 unnamed `App NN` placeholders had no source artwork and were not included.

## Legal note

Apple and third-party app names/icons are trademarks or copyrighted works of their respective owners. These files are provided for personal theming/reference use. No license to those marks is granted.
