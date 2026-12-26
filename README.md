# scoop-bucket

Personal Scoop bucket for apps not available in official buckets.

## Usage

```powershell
scoop bucket add scoop-bucket https://github.com/EndzE/scoop-bucket
scoop install scoop-bucket/blur-autoclicker
```

## Apps

All manifests are updated automatically via Excavator.

| Manifest | Repo | Notes |
|----------|------|-------|
| `blur-autoclicker` | [Blur009/Blur-AutoClicker](https://github.com/Blur009/Blur-AutoClicker) | Autoclicker with hotkeys, presets, and sequences. Portable build (`portable.txt`); persists `Data\`. |
| `samrewritten` | [PaulCombal/SamRewritten](https://github.com/PaulCombal/SamRewritten) | Steam achievements manager. x64 build. |
| `depotdownloadermod` | [SteamAutoCracks/DepotDownloaderMod](https://github.com/SteamAutoCracks/DepotDownloaderMod) | SteamRE DepotDownloader fork for the SteamAutoCracks pipeline. Depends on .NET 9 Desktop Runtime. |
| `server-picker-x` | [FN-FAL113/server-picker-x](https://github.com/FN-FAL113/server-picker-x) | CS2 server picker GUI using Windows Firewall rules. Persists `settings.json`. |
| `f95checker` | [WillyJL/F95Checker](https://github.com/WillyJL/F95Checker) | F95zone game update checker and launcher. x64; data stays in `%APPDATA%\f95checker` (not persisted by Scoop). |
| `sandboxie-plus` | [sandboxie-plus/Sandboxie](https://github.com/sandboxie-plus/Sandboxie) | Sandbox-based app isolation. Portable x64/ARM64 install (`/portable=1`, no admin install or pre-registered driver, unlike `nonportable/sandboxie-plus-np`); persists `PlusData\` (UI config) and `.ini` files; CLI shimmed as `sandboxie-start`. |
| `heronite` | [RafaelGoulartB/Heronite](https://github.com/RafaelGoulartB/Heronite) | Multi-store and emulator game launcher. Portable x64 build (`portable.txt`, unlike upstream `scoop-heronite`); marks `package-format` as `scoop` and persists `data\`, `config\`, `cache\`, and `Screenshots\`. |
| `unsloth-studio` | [unslothai/unsloth](https://github.com/unslothai/unsloth) | Local desktop app to run and train LLMs and diffusion models. x64/ARM64; runtime environment stays in `%USERPROFILE%\.unsloth\studio` (not persisted by Scoop). |
| `rusty-files` | [gelenmedya/rustyfiles](https://github.com/gelenmedya/rustyfiles) | Windows file manager with tabs, dual panes, and Quick Look. Portable x64/ARM64 build (`.portable`); persists `data\`. |
| `videometricslab` | [4KVCD/VideoMetricsLab](https://github.com/4KVCD/VideoMetricsLab) | Video quality metrics (VMAF, SSIMULACRA2, etc.), GUI + `VideoMetricsLab-cli`. x64; sets `VML_HOME` to persist `data\` instead of `%USERPROFILE%\.videometricslab`; needs FFmpeg 9+ (or downloads its own). |
| `flac-verifier` | [FraysKosher/flac-verifier](https://github.com/FraysKosher/flac-verifier) | Fake FLAC detector and audio forensics desktop app. Portable x64 build (`portable.flag` keeps in-app updater manual); persists `data\`. |
| `anything` | [prash-p/anything](https://github.com/prash-p/anything) | Desktop file name and content search (text, PDF, Office, OCR), GUI + `anything-cli`. Portable x64 build; persists `anything-data\`. |
| `rox` | [zealsprince/rox](https://github.com/zealsprince/rox) | Desktop music player for large local libraries, GUI + `rox-mcp`. Portable x64 build (`portable` marker beside `rox.exe`); persists `rox-data\`. |
| `frame-rust` | [aliumutidiz/frame-rust](https://github.com/aliumutidiz/frame-rust) | Live wallpaper engine supporting Wallpaper Engine scenes, Live2D, video, web, and apps. Portable x64 zip (in-app updater opens GitHub Releases); data stays in `%APPDATA%\frame-rust` and `%LOCALAPPDATA%\frame-rust` (not persisted by Scoop). |
