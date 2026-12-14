# a576b-dumper

Pure firmware dumper: paste a firmware link, dump it with
[DumprX](https://github.com/ramabondanp/DumprX), push the result to
GitLab (default) or GitHub. Nothing device-specific — any firmware
DumprX supports works.

## Usage

1. Go to **Actions → Dump Firmware (DumprX) → Run workflow**.
2. `firmware_url`: paste the firmware link. Default is the current
   firmware (`https://pixeldrain.com/u/suNxG631` — X6886 Infinix
   `X6886-16.3.0.165SP05(OP006PF001AZ)-recovery-ab.zip`, ~9.3GB),
   so you can just run it as-is.
3. `target`: `gitlab` (default) or `github`; `visibility`: `private`
   (default) or `public`.
4. `cache_mode`: `dirty` (default) reuses the firmware download cached
   from the previous run for the same link (skips re-download);
   `clean` downloads fresh and refreshes the cache. Only the firmware
   file is cached, and only if it fits GitHub's ~10GB cache limit —
   the default 9.3GB firmware does fit, so `dirty` really skips the
   download; the 22GB SM-S948B one does not.

Supported links: direct download URL, Google Drive, pixeldrain,
Mega.nz, MediaFire, OneDrive, AndroidFileHost. GoFile is **not**
supported (its API now requires a rotating website-token and blocks
datacenter IPs). Supported files include
`*.zip *.rar *.7z *.tar* *.tar.md5 *.ozip *.ofp *.ops *.kdz`,
`payload.bin`, `super.img`, `system.new.dat*`, `*.pac`, etc. (full
list in the DumprX README).

The dumped repo lands at:

- GitLab: `<GITLAB_GROUP>/<manufacturer>/<codename>` (e.g.
  `mygroup/samsung/a576b`) on branch = firmware branch
- GitHub: `<owner-or-org>/<Codename>_dump`

## Secrets (Settings → Secrets and variables → Actions)

| Secret            | Required for | Notes |
|-------------------|--------------|-------|
| `GITLAB_TOKEN`    | gitlab       | Personal access token with `api` scope |
| `GITLAB_SSH_KEY`  | gitlab       | Private SSH key; register its public key on your GitLab account (push is over SSH) |
| `GITLAB_GROUP`    | gitlab (recommended) | Your GitLab **group** name. Without it, DumprX falls back to your personal namespace, which has no subgroups — dumping usually still works but into `<you>/<codename>` |
| `GITLAB_INSTANCE` | optional     | Default `gitlab.com` |
| `GH_TOKEN`        | github       | PAT that can create repos. Name it `GH_TOKEN`, **not** `GITHUB_TOKEN` (that name is reserved for the built-in Actions token, which cannot create repos) |
| `GITHUB_SSH_KEY`  | github       | Private SSH key registered on GitHub |
| `GITHUB_ORG`      | optional     | Org to create repos under; empty = token owner |
| `TG_TOKEN`, `TG_CHAT` | optional | Telegram notification on success |
| `GDRIVE_COOKIES`    | optional     | Netscape `cookies.txt` exported from a browser logged in to Google Drive (raw file, base64 of it, or `Cookie:` header — all auto-detected). Downloads then run as your own account instead of anonymously (shared runner IPs hit Drive's per-file download quota). Treat like a password; it can expire. See "Cara isi GDRIVE_COOKIES" below |
| `GDRIVE_COOKIES_B64` | optional    | Alias of `GDRIVE_COOKIES` for a base64-encoded `cookies.txt` (single line) |

## Cara isi `GDRIVE_COOKIES` (biar download Drive nggak kena quota)

Di browser download-nya bisa karena kamu login + klik **"Tetap
download"** (bypass virus-scan). Di GitHub Actions tidak ada klik itu,
dan IP runner yang dibagi-bagi kena error *"Too many users have
viewed or downloaded this file recently"*. Cookies login kamu yang
membuat `gdown` download sebagai akunmu sendiri.

Jangan copy-paste manual ke web UI (tab/newline-nya gampang rusak).
Cara yang benar, **tanpa copy-paste sama sekali**:

1. Login ke <https://drive.google.com> di browser.
2. Install extension **"Get cookies.txt LOCALLY"** (Chrome/Edge),
   atau yang setara di Firefox.
3. Di halaman `drive.google.com`, klik extension itu → export.
   Browser mengunduh `cookies.txt`.
4. Di terminal lokalmu (sekali saja, perlu `gh auth login`):

   ```bash
   gh -R usermahiro/a576b-dumper secret set GDRIVE_COOKIES < cookies.txt
   ```

   File dibaca langsung oleh `gh` — tidak ada teks yang di-copy.
5. Jalankan workflow seperti biasa (`cache_mode: clean` untuk run
   pertama). Log akan menampilkan `Cookies OK: ... names: SID, PSID
   ...` (isi cookie tidak pernah dicetak).

Alternatif lewat web UI (tetap aman dari korupsi tab): jalankan
`base64 -w0 cookies.txt` di terminal, copy **satu baris** hasilnya,
lalu paste ke secret `GDRIVE_COOKIES` di Settings → Secrets and
variables → Actions. Workflow otomatis mendeteksi dan men-decode-nya.

> ⚠️ `cookies.txt` isinya sesi login Google penuh (SID/PSID) —
> perlakukan seperti password: jangan di-commit, jangan di-push ke
> repo mana pun, jangan dipaste ke chat/logissue. Cookie yang sudah
> terlanjur tersebar sebaiknya di-revoke: Google Account → Security
> → Your devices → sign out semua sesi, lalu export ulang.

## How it works

The workflow ([`.github/workflows/dump.yml`](.github/workflows/dump.yml))
checks out DumprX at a pinned commit, runs `./dumper.sh -l <link>`
(userspace extract, no mounting), prunes Google apps, then pushes with
`./dumper.sh -g -p` (GitLab) or `-b -p` (GitHub): repo creation via
API, staged per-partition commits over SSH with retries, Git LFS for
files >100MB (GitLab) / >50MB (GitHub), `all_files.txt` already-dumped
check, and Telegram notification if configured.

To run a newer DumprX, bump the pinned `ref` in the checkout step.
