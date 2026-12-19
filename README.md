# motionstoodio

**Records built to move rooms.** One man, one desk, Adelaide, South Australia.

motionstoodio is Moddy's music production house — techno, drum & bass, UK garage, dubstep and the
occasional pop cover rebuilt as metalcore. Everything is written, shaped, mixed and mastered
in-house. The site is [motionstoodio.com](https://motionstoodio.com/).

## The site

| Page | What's there |
| --- | --- |
| [motionstoodio.com/](https://motionstoodio.com/) | Front door — latest releases, the house, the method |
| [/music/](https://motionstoodio.com/music/) | The rack — the full catalogue, playable in the page |
| [/studio/](https://motionstoodio.com/studio/) | The house and the method — how a record gets made |
| [/press/](https://motionstoodio.com/press/) | Press kit — bio, facts, logos |
| [/licensing/](https://motionstoodio.com/licensing/) | Licensing — which tracks are originals, which are covers, and how to enquire |
| [/contact/](https://motionstoodio.com/contact/) | Bookings, sync, remixes — one email reaches the person who makes the records |

Every release has its own page at `/music/<slug>/` with the write-up, the cover and the audio.
The full list is in [sitemap.xml](https://motionstoodio.com/sitemap.xml).

Elsewhere: [SoundCloud](https://soundcloud.com/moddyproductions) ·
[moddys.net](https://moddys.net) · [GitHub](https://github.com/ModdySwag)

## What's in this repo

The site is hand-built static HTML — no framework, no build step, no third-party requests —
served from IONOS. This repository is not the site's source; it carries the operational bits:

- `ssl-check.py` — checks one domain live: DNS, the served page, the TLS certificate, the
  HTTP→HTTPS redirect and HSTS. Exits non-zero if any check fails.
- `ssl-watch.py` — runs `ssl-check.py` for motionstoodio.com and moddys.net, writes
  `ssl-status.txt` and `ssl-status.json` next to itself, and messages Discord only when
  something needs a human. Made for Windows Task Scheduler with `pythonw.exe`, so no console
  window appears.
- `index.html` — a redirect from the old GitHub Pages address to https://motionstoodio.com/.

The two SSL scripts have to live in the same directory: the watcher calls its sibling by path
and reads its output, so it looks for lines starting `VERDICT:`, `blocking:` and
`INFO  issuer:`. Miss the checker and every domain reports `VERDICT: no output`.

    python3 ssl-check.py motionstoodio.com
    python3 ssl-check.py moddys.net

## History

This repository once held a coming-soon page for a different project that used the
motionstoodio name. motionstoodio is now the music production house above, and the old GitHub
Pages address (`moddyswag.github.io/motionstoodio/`) only redirects to
[motionstoodio.com](https://motionstoodio.com/).

## Licence

MIT — see [LICENSE](LICENSE).
