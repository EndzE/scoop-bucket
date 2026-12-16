# scoop-bucket

Personal Scoop bucket for apps not available in official buckets.

## Usage

```powershell
scoop bucket add scoop-bucket https://github.com/EndzE/scoop-bucket
scoop install scoop-bucket/blur-autoclicker
```

## Apps

| Manifest | Repo | Notes |
|----------|------|-------|
| `blur-autoclicker` | [Blur009/Blur-AutoClicker](https://github.com/Blur009/Blur-AutoClicker) | Portable build (`portable.txt` preserved), `Data` folder persisted across updates, auto-update |
| `samrewritten` | [PaulCombal/SamRewritten](https://github.com/PaulCombal/SamRewritten) | Steam achievements manager, GitHub releases, auto-update |
| `depotdownloadermod` | [SteamAutoCracks/DepotDownloaderMod](https://github.com/SteamAutoCracks/DepotDownloaderMod) | Needs .NET 9 Desktop Runtime, auto-update via workflow (no upstream checksums) |
| `server-picker-x` | [FN-FAL113/server-picker-x](https://github.com/FN-FAL113/server-picker-x) | CS2 server picker GUI, `settings.json` persisted across updates |
| `f95checker` | [WillyJL/F95Checker](https://github.com/WillyJL/F95Checker) | F95zone game updates checker, x64 only, data stored in `%APPDATA%\f95checker` |
| `sandboxie-plus` | [sandboxie-plus/Sandboxie](https://github.com/sandboxie-plus/Sandboxie) | Portable-mode install of the official Inno Setup installer (/portable=1): no admin, no pre-registered driver, unlike official Nonportable `sandboxie-plus-np`; UI config persisted via `PlusData` dir (junction), driver config via in-place `Sandboxie.ini`; upstream sha256-checksums for auto-update |
| `heronite` | [RafaelGoulartB/Heronite](https://github.com/RafaelGoulartB/Heronite) | Portable-mode install (keeps `portable.txt`, unlike upstream `scoop-heronite`); `data`, `config`, `cache`, and `Screenshots` persisted via Scoop `persist` instead of `%APPDATA%`/`%LOCALAPPDATA%`; marks `package-format` as `scoop` so updates stay Scoop-managed; upstream `SHA256SUMS` for auto-update |
| `unsloth-studio` | [unslothai/unsloth](https://github.com/unslothai/unsloth) | Local desktop app (Tauri) to run and train LLMs and diffusion models; arch-specific NSIS installers (x64 & ARM64) extracted via 7zip, runtime environment stored in `%USERPROFILE%\.unsloth\studio`, auto-update via Excavator |
| `rusty-files` | [gelenmedya/rustyfiles](https://github.com/gelenmedya/rustyfiles) | Portable Velopack build (x64 & ARM64, keeps `.portable` beside `current\`); all settings, history, layouts, tags, jobs, and search index stored in `data\` and persisted via Scoop `persist`; auto-update via Excavator |
| `videometricslab` | [4KVCD/VideoMetricsLab](https://github.com/4KVCD/VideoMetricsLab) | Video quality metrics GUI & CLI (`VideoMetricsLab-cli`), x64 only; sets `VML_HOME` to `$persist_dir\data` so `settings.json`, `results_cache\`, `logs\`, `gpu_checks.json`, and in-app downloaded `ffmpeg\` are persisted via Scoop `persist` instead of `%USERPROFILE%\.videometricslab`; requires FFmpeg 9+; upstream `.sha256` for auto-update |
| `flac-verifier` | [FraysKosher/flac-verifier](https://github.com/FraysKosher/flac-verifier) | Pure-Rust fake FLAC detector & audio forensics desktop studio (Tauri v2), x64 portable build (`portable.flag` preserved so in-app updater stays manual and `library.db`, `settings.json`, `covers\`, `specs\` live in `data\` persisted via Scoop `persist`); upstream `SHA256SUMS.txt` for auto-update |
| `anything` | [prash-p/anything](https://github.com/prash-p/anything) | Rust desktop search for file names and contents (text, PDF, Office, OCR), GUI & CLI (`anything-cli`), x64 portable build (`anything-data\` persisted via Scoop `persist` so settings and index stay portable instead of `%APPDATA%`/`%LOCALAPPDATA%`); upstream `SHA256SUMS.txt` for auto-update |
