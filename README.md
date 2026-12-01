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
