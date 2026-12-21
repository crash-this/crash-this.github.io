# crash-this.github.io

The page of CRASH, the Cultural Heritage Advanced Search Hackathon. Online at
https://crash-this.github.io/.

No build step. `index.html` is the front page of the series: the editions, what CRASH is
about, and the contact. Each edition has its own page in a folder named after its year, such
as `2026/index.html` for Graz, 30 November and 1 December 2026, with its motto, rules, venue,
organizers and projects. Its `edition.css` sets the colours of that edition. A link to a
section that is not on the front page (for example `#schedule`) opens the page of the latest
edition at that section. All pages share `style.css`, `fx.js`, the favicon, the share image
and the fonts.

The command line on the page treats the editions as folders: `ls`, `cd 2026`, `cd ..` and
`pwd`. An edition's page carries `data-edition="<year>"` on its `<html>` element, and its year
is listed in `EDITIONS` in `fx.js`.

To view the page locally, serve the folder and open http://localhost:8765:

```
python3 -m http.server 8765
```

The effects (scanlines, glow, the flicker of the wordmark) can be switched off on the
page; without JavaScript they stay off and the page reads the same.

The front-end style was coded with Claude Opus 5.

Fonts: Redaction (MCKL Inc.) and Departure Mono (Helena Zhang), both under the SIL Open
Font License 1.1; the licence texts are in `fonts/`.

Contact: crash.organizers@gmail.com
