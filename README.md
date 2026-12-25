# motionstoodio — STUDIO-PC (fan-made)

[motionstoodio.com](https://motionstoodio.com/) is now **STUDIO-PC** — a fan-made Windows 11 desktop that runs in a single browser tab: boot screen, lock screen, desktop, taskbar, Start, quick settings, notifications, virtual desktops, a virtual file system and a desktop's worth of working apps.

> Fan-made, for fun, and not affiliated with Microsoft. It is a browser simulation, not a real PC, not a remote desktop, and there is nothing to sign into.

The site is static HTML, CSS and JavaScript — no framework, no build step, no CDN.

## What's in this repo

This repository is not the site's source. It holds the operational bits around the domain:

- `ssl-check.py` — checks a domain live: DNS, the served page, the TLS certificate, the HTTP→HTTPS redirect and HSTS. Exits non-zero if any check fails.
- `ssl-watch.py` — runs `ssl-check.py` for motionstoodio.com and moddys.net, writes `ssl-status.txt` and `ssl-status.json` next to itself, and messages Discord only when something needs a human. Made for Windows Task Scheduler with `pythonw.exe`, so no console window appears.
- `index.html` — a redirect from the old GitHub Pages address (`moddyswag.github.io/motionstoodio/`) to https://motionstoodio.com/.

The two SSL scripts have to live in the same directory: the watcher calls its sibling by path and reads its output, so it looks for lines starting `VERDICT:`, `blocking:` and `INFO  issuer:`. Miss the checker and every domain reports `VERDICT: no output`.

    python3 ssl-check.py motionstoodio.com
    python3 ssl-check.py moddys.net

## History

This repository first held a coming-soon page, then for a while described motionstoodio.com as a music production house. The domain is now the STUDIO-PC fan page; the GitHub Pages address above only redirects to it.

## Licence

MIT — see [LICENSE](LICENSE).

---

**More from Moddy:** [the whole portfolio — every project and page in one place →](https://moddys.net/portfolio/)
