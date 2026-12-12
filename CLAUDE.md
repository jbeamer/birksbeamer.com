# birksbeamer.com

Static site for BirksBeamer LLC (California). Public repo `jbeamer/birksbeamer.com`.

## Hosting and deploy
- Cloudflare Workers static assets (`wrangler.jsonc`, assets directory `.`); Cloudflare DNS
- **Pushing to `main` deploys automatically** in about a minute. Pushing publishes, so get the user's OK first
- Not GitHub Pages (the repo has no Pages site)
- `.assetsignore` keeps repo files off the site (`.git`, `wrangler.jsonc`, dotfiles, `CLAUDE.md`). Add any new non-public file to it. Before 2026-12-12, `/.git/config` was being served
- URLs without `.html` work (`/privacy` serves `privacy.html`; `/privacy.html` redirects)
- Check a deploy with a cache-buster: `curl -s -o /dev/null -w '%{http_code}' "https://birksbeamer.com/sms-terms?$(date +%s)"`

## Pages
- `index.html`: landing page linking clients., bank. and ha.birksbeamer.com, with footer links to Privacy and SMS Terms
- `privacy.html`, `sms-terms.html`, `sms-opt-in.html`: SMS compliance pages, added 2026-12-12 for Twilio toll-free verification of the "BirksBeamer Alerts" program (automated equipment alerts from Home Assistant, verbal opt-in, LLC and household members only). Contact hello@birksbeamer.com
  - The privacy page must keep the exact sentence "No mobile information will be shared with third parties or affiliates for marketing or promotional purposes."
  - The privacy page's scope is the website plus the SMS program only; the clients./bank. subdomains are not covered
  - The opt-in page commits to: a record per opt-in (kept in `~/Projects/smart-home/twilio/opt-in-records.md`) and a confirmation message as the first text
  - If the SMS program changes (more recipients, a new use, marketing), update these pages first. If the LLC ever texts clients, get the pages properly reviewed
- `404.html`, `health-callback/` (OAuth redirect page)

## Style
Dark theme: `#0f1117` background, `#1e2433` cards, `#4a90d9` links, system font. Pages are self-contained HTML with inline CSS, no build step.
