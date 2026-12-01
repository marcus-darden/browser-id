# Browser ID

Tiny pinned pages that let Claude in Chrome tell your connected browsers apart.

Claude in Chrome lists connected browsers as "Browser 1", "Browser 2" and so on, and it only sees tabs it opened itself. Each page here saves its `Machine:Profile` name in that profile's site storage. When Claude opens `whoami.html`, the page shows the saved name as its tab title, which Claude can read.

## Setup

1. Fork or clone this repo.
2. Rename the folders and pages for your machines and profiles. Set each page's `<title>` and `<h1>` to its `Machine:Profile` name, keep the script line, and update the index pages.
3. Turn on GitHub Pages from `main` at the root (Settings > Pages).
4. In each profile, open its page, pin the tab, and load it once after any update.
5. Have Claude open `https://OWNER.github.io/REPO/whoami.html` in each browser.

## Limits

- Private windows and cleared site data lose the saved name.
- All Pages sites under one `OWNER.github.io` share storage and could overwrite it.
- Pages can cache for about 10 minutes; hard reload if a profile shows "Unknown browser".
- Pages sites are public, even from a private repo.

## License

MIT. See [LICENSE](LICENSE).
