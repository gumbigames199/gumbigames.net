# gumbigames.net

A static site. No build step, no framework, no dependencies — just `index.html`, `styles.css`
and `assets/`. Open `index.html` in a browser to view it locally.

## What to fill in before it goes live

Search the HTML for `SWAP` — there are three, plus the social list.

| Where | What it is now | What it should be |
|---|---|---|
| Hero, second button | `#follow` (jumps to the signup) | Your Steam / itch page when it exists |
| Signup form `action` | `mailto:hello@gumbigames.net` | A real form endpoint — see below |
| `.social` list | `#` placeholders | Discord / YouTube / Bluesky / X links |
| Footer + signup | `hello@gumbigames.net` | Whatever address you actually want public |

The `mailto:` form works today but opens the visitor's mail client, which most people abandon.
For a real list, sign up for one of these and paste their form action in:

- **Buttondown** — free to 100 subscribers, no ads on the form
- **Formspree** — free tier, posts straight to your inbox
- **ConvertKit** — free to 1,000, heavier but proper marketing tooling

## Deploying on Porkbun (where the domain already lives)

Porkbun's own **Static Hosting** is the shortest route, and it has a GitHub mode that makes
updates automatic.

### One-time setup

1. Porkbun → **ACCOUNT** (top right) → **Domain Management**.
2. Find `gumbigames.net`, click the **house icon** in the **WEBSITE** column.
   (If another hosting plan is active on the domain, cancel that first.)
3. Under **Static Hosting**, click **Select A Plan** — monthly or annual, with a 15-day free trial.
4. You now have a control panel with three ways to get files up. Pick one:

**A — GitHub (recommended: updates deploy themselves)**
   - Push this folder to a GitHub repo (see "The update loop" below).
   - In the Static Hosting panel, scroll to **GitHub Connect** → connect.
   - On GitHub choose **Only select repositories** → pick the repo → **Install** → confirm with
     your password/2FA.
   - Back on Porkbun, select the repo and the **`main`** branch.
   - From then on, every commit pushed to `main` updates the live site on its own.

**B — Built-in editor** — upload files straight through the panel. Fine for a one-off, tedious
for changes.

**C — FTP** — Porkbun gives you FTP credentials; connect with FileZilla and drop the folder in.

### Limits worth knowing

- **40 MB upload cap.** This site is 8.8 MB, so there is plenty of headroom.
- `index.html` must sit at the **root** of what you upload — not inside a subfolder. If you
  upload a zip of the folder itself, make sure the files land at top level.
- **Do not upload `server.cjs`** (it is already in `.gitignore`, so the GitHub route excludes it
  automatically).

### The update loop

This folder is a git repo with the initial commit already made. Nothing has been pushed anywhere.
To wire it up once:

```bash
cd "C:/Users/kyled/Desktop/GumbiGames-Website"
git remote add origin https://github.com/<your-username>/gumbigames-site.git
git push -u origin main
```

After that, any edit is one command away from being live:

```bash
git add -A && git commit -m "what changed" && git push
```

### If you ever outgrow it

Cloudflare Pages and Netlify are free, faster on a global CDN, and take the same GitHub repo.
Cloudflare wants Porkbun's **Authoritative Nameservers** swapped for its two; Netlify wants an
`ALIAS`/`ANAME` on `@` and a `CNAME` on `www`. No rush — Porkbun's own hosting is fine to start.

> **Never paste your Porkbun password or API key into a chat, a file, or anything but Porkbun's
> own site.** Nothing above needs it; every step is something you click while already logged in.

## Notes

- **Total weight ~8.8 MB**, but only ~400 KB loads before the visitor scrolls. Everything below
  the fold is `loading="lazy"`.
- **Fonts** are Almendra (SIL Open Font License), the same face the game uses. The licence text
  is at `assets/fonts/OFL.txt` — keep it in place, that is the whole obligation.
- **Art** is from the game. The KayKit and EBunny credits in the footer are the courtesy
  attributions we agreed on; the portraits and UI art are first-party.
- `server.cjs` is a local preview helper only — **do not upload it.** Run `node server.cjs` and
  open <http://localhost:4173> if you want to preview with proper paths.
- The favicon is an inline SVG d20 in the studio's green. Swap `assets/favicon.svg` if you'd
  rather use the slime logo mark.
