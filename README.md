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

## Deploying — GitHub Pages (free)

The domain stays registered at Porkbun. Only its DNS records change. **No Porkbun hosting plan
is needed.**

### 1. Push this folder

Create an empty repo on GitHub (no README, no .gitignore — this folder already has both), then:

```bash
cd "C:/Users/kyled/Desktop/GumbiGames-Website"
git remote add origin https://github.com/<your-username>/<repo>.git
git push -u origin main
```

### 2. Turn Pages on

Repo → **Settings** → **Pages** → Source: **Deploy from a branch** → Branch: **`main`**,
folder **`/ (root)`** → **Save**.

The `CNAME` file in this folder already contains `gumbigames.net`, so Pages picks the custom
domain up on its own.

### 3. Point the domain at it (Porkbun → DNS)

Porkbun → Domain Management → `gumbigames.net` → **DNS**. Delete Porkbun's default parking
records, then add:

| Type | Host | Answer |
|---|---|---|
| A | *(blank / `@`)* | `185.199.108.153` |
| A | *(blank / `@`)* | `185.199.109.153` |
| A | *(blank / `@`)* | `185.199.110.153` |
| A | *(blank / `@`)* | `185.199.111.153` |
| CNAME | `www` | `<your-username>.github.io` |

Optionally add the IPv6 AAAA records too: `2606:50c0:8000::153`, `2606:50c0:8001::153`,
`2606:50c0:8002::153`, `2606:50c0:8003::153`.

### 4. HTTPS

Back in repo → Settings → Pages, tick **Enforce HTTPS**. The certificate can take up to 24
hours to become available — the checkbox stays greyed out until it does. That is normal.

### Caveat: the repo has to be public

On a free GitHub account, Pages only serves from **public** repositories. Everything in here is
art and copy that will be on the public web anyway, so nothing is actually exposed — but if you
want the repo private without paying for GitHub Pro, use **Cloudflare Pages** instead: it is
also free, serves private repos, and is faster. That route swaps Porkbun's *Authoritative
Nameservers* for Cloudflare's two rather than editing DNS records.

### The update loop

Once the remote exists, any change is one command from being live:

```bash
git add -A && git commit -m "what changed" && git push
```

Pages rebuilds in about a minute.

> **Never paste your Porkbun password, GitHub token, or API key into a chat or a file.** Every
> step above is either a click while already logged in, or handled by the Git Credential Manager
> already installed on this machine.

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
