# jessemusgrove.com

Personal portfolio site. Plain HTML, no build step. Hosted on GitHub Pages.

## Edit
Open `index.html` and replace every `[placeholder]`. Add your résumé as `resume.pdf` next to it.

## Publish on GitHub Pages
1. Create a public repo on GitHub (e.g. `portfolio`) and upload `index.html`, `CNAME`, `.nojekyll` and `resume.pdf`.
2. Repo → Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
3. Custom domain: `www.jessemusgrove.com` (the CNAME file sets this).

## GoDaddy DNS (My Products → Domains → jessemusgrove.com → DNS)
Delete any existing `A` record for `@` (often "Parked") and any `CNAME` for `www`, then add:

| Type  | Name | Value                     |
|-------|------|---------------------------|
| A     | @    | 185.199.108.153           |
| A     | @    | 185.199.109.153           |
| A     | @    | 185.199.110.153           |
| A     | @    | 185.199.111.153           |
| CNAME | www  | YOUR-GITHUB-USERNAME.github.io |

Also remove GoDaddy domain forwarding if it's turned on.

DNS can take from a few minutes to a few hours. Once GitHub shows the domain check passing, tick **Enforce HTTPS** in Settings → Pages.

## Browser games (`play/`)
Web exports of three Retro Arcade games (Godot 4.6.1, single-threaded web template, so no special server headers are needed).
`play/engine/` holds the Godot engine files, shared by every game; each game folder has its own `game.pck` and an `index.html` whose `GODOT_CONFIG` points `executable` at `../engine/godot`.
In the web builds only, the games' QUIT buttons go back to `/#work` instead of calling `get_tree().quit()`, because quitting crashes Godot's web audio cleanup.
To add a game: export it with the "Web" preset (thread support off), copy its `.pck` to `play/<game>/game.pck`, and copy and adapt an existing `play/<game>/index.html`.
