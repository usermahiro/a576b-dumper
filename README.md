# a576b-dumper

Pure firmware dumper: paste a firmware link, dump it with
[DumprX](https://github.com/ramabondanp/DumprX), push the result to
GitLab (default) or GitHub. Nothing device-specific — any firmware
DumprX supports works.

## Usage

1. Go to **Actions → Dump Firmware (DumprX) → Run workflow**.
2. `firmware_url`: paste the firmware link. Default is the current
   A576B firmware (`https://drive.google.com/file/d/1lIPWCII97dKk2g4o0W2hc2qyrLIKxQPz/view?usp=sharing`),
   so you can just run it as-is.
3. `target`: `gitlab` (default) or `github`; `visibility`: `private`
   (default) or `public`.
4. `cache_mode`: `dirty` (default) reuses the firmware download cached
   from the previous run for the same link (skips re-download);
   `clean` downloads fresh and refreshes the cache. Only the firmware
   file is cached — it is ~9GB for A576B, near GitHub's 10GB cache
   limit, so the extracted dump is not cached.

Supported links: direct download URL, Google Drive, Mega.nz,
MediaFire, OneDrive, AndroidFileHost. Supported files include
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
| `GDRIVE_COOKIES`    | optional     | Netscape-format cookies exported from a browser logged in to Google Drive. Downloads then run as your own account instead of anonymously (shared runner IPs often hit Drive's per-file download quota). Treat like a password; it can expire |

## How it works

The workflow ([`.github/workflows/dump.yml`](.github/workflows/dump.yml))
checks out DumprX at a pinned commit, runs `./dumper.sh -l <link>`
(userspace extract, no mounting), prunes Google apps, then pushes with
`./dumper.sh -g -p` (GitLab) or `-b -p` (GitHub): repo creation via
API, staged per-partition commits over SSH with retries, Git LFS for
files >100MB (GitLab) / >50MB (GitHub), `all_files.txt` already-dumped
check, and Telegram notification if configured.

To run a newer DumprX, bump the pinned `ref` in the checkout step.
