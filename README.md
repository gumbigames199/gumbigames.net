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

## Deploying

You bought the domain at Porkbun. Porkbun sells hosting, but for a static site there are free
options that are faster and easier to update. My recommendation is **Cloudflare Pages**.

### Recommended — Cloudflare Pages (free, fast, free SSL)

1. Put this folder in a GitHub repo (or use Cloudflare's direct-upload option and skip Git).
2. At <https://dash.cloudflare.com> → Workers & Pages → Create → Pages.
3. Connect the repo. **Framework preset: None. Build command: leave blank. Output directory: `/`.**
4. Deploy. You get a `*.pages.dev` URL immediately.
5. Pages → your project → Custom domains → add `gumbigames.net` and `www.gumbigames.net`.
6. Cloudflare shows you two nameservers. In **Porkbun → Domain Management → gumbigames.net →
   Authoritative Nameservers**, replace Porkbun's with Cloudflare's two.
7. Wait for propagation (usually under an hour). SSL is automatic.

### Alternative — Netlify (no Git required)

1. <https://app.netlify.com/drop> — literally drag this folder onto the page.
2. Site settings → Domain management → Add custom domain → `gumbigames.net`.
3. Netlify gives you DNS records. In **Porkbun → DNS**, add:
   - `ALIAS` or `ANAME` on the root `@` → `<your-site>.netlify.app`
   - `CNAME` on `www` → `<your-site>.netlify.app`

### Alternative — Porkbun's own static hosting

Porkbun offers Static Hosting under the domain's management page. Upload the folder contents
via their file manager. Simplest if you want everything in one account; slower to update, and
you lose the drag-and-drop redeploy.

**Whichever you pick: do not paste your Porkbun password or API key anywhere except Porkbun's
own site.** None of the above needs it — they use nameserver or DNS-record changes you make
yourself while logged in.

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
