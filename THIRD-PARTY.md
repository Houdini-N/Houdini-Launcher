# Third-party components and licences

Houdini & Twitch itself is proprietary (`LICENSE`). It contains the components below, made by others under licences of their own. Those licences come before ours for the parts they cover, and nothing in our licence limits the rights they give. The full licence and copyright texts ship in `THIRD-PARTY-NOTICES.txt`, made by `scripts/third_party_notices.py` from the components' own files. Reviewed 23 December 2026: no component is under GPL, LGPL or AGPL.

Names of stores, platforms, games and hardware makers are their owners' trademarks, used only to say what the launcher works with. Houdini & Twitch is not affiliated with or endorsed by any of them. NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.

## Files beside the program

| File | Licence | Use |
| --- | --- | --- |
| AMD FidelityFX SDK 1.1.4 | MIT | `modules/fsr/amd_fidelityfx_dx12.dll`, AMD's own signed file, unchanged. |
| PresentMon 2.6.1 | MIT | `modules/presentmon`, Intel's own signed program, unchanged. Runs beside a benchmark as a second opinion. |
| Microsoft Visual C++ runtime | Microsoft Distributable Code terms | `msvcp140.dll`, `vcruntime140.dll` and `vcruntime140_1.dll` in `modules/fsr`, unchanged. For use with this program only. |
| NSIS 3.13 | zlib/libpng, bzip2, CPL-1.0 with its exception for installers | The installer and the uninstaller. |

## Parts inside the program

| Part | Licence | Use |
| --- | --- | --- |
| Microsoft WebView2 SDK loader | BSD-3-Clause | Starts Windows' own web view. |
| Discord's mark | Path from Simple Icons, CC0-1.0; the mark is Discord's trademark | The Discord button, unchanged as Discord's brand page asks. |
| RNNoise | BSD-3-Clause | The strong noise reduction in calls. |
| Playnite library plugins | MIT | Where some stores record installed games, and Battle.net's product codes. |
| GameLib.NET | MIT | Where Riot, EA and Rockstar record installed games. |

## Source code of the MPL-2.0 parts

Used unchanged. Their source is at crates.io, as `https://crates.io/crates/<name>/<version>`: cssparser 0.38.0, cssparser-macros 0.7.1, dtoa-short 0.3.5, option-ext 0.2.0 and selectors 0.41.0.

## Not included

OptiScaler (GPL-3.0) is a separate project. The player downloads it from its makers; the launcher places its files in a game's folder and removes them again. No code of it is in the launcher.

## Direct dependencies

Exact versions, including transitive ones, are pinned in `Cargo.lock` and `apps/launcher/package-lock.json`.

| Rust crate | Version | Licence |
| --- | --- | --- |
| ash | 0.38.0+1.3.281 | MIT OR Apache-2.0 |
| cc | 1.15.0 | MIT OR Apache-2.0 |
| libloading | 0.8.9 | ISC |
| serde | 1.0.230 | MIT OR Apache-2.0 |
| serde_json | 1.0.157 | MIT OR Apache-2.0 |
| sha2 | 0.10.9 | MIT OR Apache-2.0 |
| sysinfo | 0.35.2 | MIT |
| tauri | 2.13.1 | Apache-2.0 OR MIT |
| tauri-build | 2.8.1 | Apache-2.0 OR MIT |
| tauri-plugin-dialog | 2.9.0 | Apache-2.0 OR MIT |
| tauri-plugin-global-shortcut | 2.4.1 | Apache-2.0 OR MIT |
| tauri-plugin-opener | 2.7.3 | Apache-2.0 OR MIT |
| tauri-plugin-single-instance | 2.5.5 | Apache-2.0 OR MIT |
| tauri-plugin-updater | 2.14.1 | Apache-2.0 OR MIT |
| tempfile | 3.27.0 | MIT OR Apache-2.0 |
| thiserror | 2.0.21 | MIT OR Apache-2.0 |
| walkdir | 2.5.1 | Unlicense/MIT |
| webview2-com | 0.39.1 | MIT |
| windows | 0.61.3 | MIT OR Apache-2.0 |
| winreg | 0.55.0 | MIT |
| zip | 9.10.1 | MIT |

| npm package | Version | Licence |
| --- | --- | --- |
| @fontsource-variable/archivo | 5.3.1 | OFL-1.1 |
| @fontsource-variable/alexandria | 5.3.1 | OFL-1.1 |
| @fontsource-variable/caveat | 5.3.1 | OFL-1.1 |
| @fontsource-variable/jetbrains-mono | 5.3.1 | OFL-1.1 |
| @fontsource-variable/playfair-display | 5.3.1 | OFL-1.1 |
| @fontsource/baloo-bhaijaan-2 | 5.3.1 | OFL-1.1 |
| @tauri-apps/api | 2.13.0 | Apache-2.0 OR MIT |
| @supabase/supabase-js (with auth-js, functions-js, phoenix, postgrest-js, realtime-js, storage-js) | 2.121.0 | MIT |
| @tauri-apps/cli | 2.13.1 | Apache-2.0 OR MIT |
| @tauri-apps/plugin-dialog | 2.9.0 | MIT OR Apache-2.0 |
| @tauri-apps/plugin-opener | 2.7.3 | MIT OR Apache-2.0 |
| @types/react | 19.3.4 | MIT |
| @types/react-dom | 19.3.0 | MIT |
| @vitejs/plugin-react | 6.3.1 | MIT |
| livekit-client | 2.26.3 | Apache-2.0 |
| @sapphi-red/web-noise-suppressor | 0.4.2 | MIT |
| lucide-react | 1.94.0 | ISC |
| react | 19.3.1 | MIT |
| react-dom | 19.3.1 | MIT |
| typescript | 7.1.2 | Apache-2.0 |
| vite | 8.4.4 | MIT |
| @electric-sql/pglite (tests only) | 0.6.4 | Apache-2.0 |
| ws (tests only) | 8.23.4 | MIT |
| vitest | 5.1.2 | MIT |

## Prototypes, not in the launcher

On the voice server, fetched unchanged from their makers: LiveKit server 1.14.1 (Apache-2.0) and Caddy 2.11.9 (Apache-2.0).
