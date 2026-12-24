# OneLineClips (`tickuploader`)

Workspace combining:
- **`mycliper/`** (`BulkClipper`) — Offline macOS clipper UI (`studio_app.py`), queue (`yt_queue.py`), headless runner (`headless_queue.py`), and downloader (`yt_downloader.py`).
- **`costome thumbnial/yt-studio-bot/`** (`ideasPoster`) — AutoHub dashboard (`ui_server.py`), end-to-end channel pipeline (`pipeline_runner.py`), AI timestamp generator, and YouTube/Instagram uploaders.

---

## ☁️ GitHub Actions Download & Auto-Unzip Route

Every **YouTube video, audio/MP3, and subtitle/transcript download** across the entire `onelineclips` workspace — whether triggered from **`Launch MyCliper.command`**, **`yt_queue.py`**, **`headless_queue.py`**, **`download_videos.py`**, or **`Launch AutoHub UI.command` / `pipeline_runner.py` (Auto Bot / Auto Pilot)** — automatically routes through **GitHub Actions** when `mycliper/.github_cloud_config.json` has `"use_cloud_backend": true`:

1. **Zero UI changes:** Front-end apps stay unchanged.
2. **Auto cookie sync:** Local `mycliper/cookies.txt` is automatically encrypted (`PyNaCl`) and synced to the GitHub secret `YT_COOKIES_TXT` whenever it changes (SHA-256 cached).
3. **Fast GitHub download:** `mycliper/.github/workflows/cloud_download.yml` runs on GitHub's `ubuntu-latest` internet (`mode`: `video`, `audio`, or `subtitles`).
4. **Auto-download & auto-unzip:** `mycliper/cloud_runner.py` fetches the `mycliper-download` ZIP artifact and extracts it directly into `mycliper/downloaded_videos/` (or `downloaded_videos/audio/`), so clipping and uploading continue seamlessly as usual.
5. **Full cloud clipping option:** `mycliper/.github/workflows/cloud_clipper.yml` + `Run Cloud Clipper (Fast GitHub).command` run the entire clipping job on GitHub and auto-unzip finished clips straight into your output folder.
6. **Automatic local fallback:** Falls back to local `yt-dlp` if disabled (`"use_cloud_backend": false`), offline, or already running inside `GITHUB_ACTIONS=true`.

> **Note:** Lightweight metadata/search calls (`-J` with `--skip-download`) in `idea_scraper.py` remain local to avoid 30s GitHub VM cold-start overhead per search result.

---

## 📝 Applied Commit Ranges (Download via GitHub Actions → Auto-Unzip)

| Repo | Directory | Start (Before) | End (Applied) | Summary |
| --- | --- | --- | --- | --- |
| `BulkClipper` | `mycliper/` | `c2caa3f` | `c519a38` | `d98d670` (cloud workflows, `cloud_runner.py`, auto cookie sync, video hook) → `dbbb9eb` (SSL `certifi` fix + `audio` & `subtitles` cloud modes) → `c519a38` (`README.md`) |
| `ideasPoster` | `costome thumbnial/` | `fb8b393` | `e63a930` | `ensure_github_cloud_route()` hooked into `launch_mycliper_ui()` and `headless_queue.py` runs + `yt-studio-bot/README.md` |
| `tickuploader` | `./` (root) | `cc3d094` | *(commit updating submodule pointers + this README)* | Root documentation & submodule pointers updated to the GitHub Actions route |
