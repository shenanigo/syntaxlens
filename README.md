# SyntaxLens

Syntax highlighting that survives the paste. Code in, formatted code out — into Word, into a report, into a slide — with the sanitising and captioning a security report actually needs.

**Live:** https://shenanigo.github.io/syntaxlens/

## Why

Pasting highlighted code into Word normally loses the colours, mangles the indentation, or arrives as an unstyled blob. SyntaxLens renders the code, then hands it to the clipboard as `text/html` so it lands in Word with formatting intact. It runs entirely in the browser — nothing is uploaded — so it's safe to use on code from restricted material. The repo *is* the deployed artifact: read `index.html` and confirm there's no `fetch` in it.

## What it does

- **Highlights** via highlight.js, with language auto-detection or manual selection
- **Three themes** tuned for documents: Paper (light), Slate (dark), Print (grayscale)
- **Report controls**: point size, line numbers, a framed box, and per-line highlighting (`3-5, 9`) for calling out the interesting rows
- **Trim & dedent** strips trailing whitespace, blank edges, and common indentation in one click
- **Sanitise on the way out** — off, defang (`hxxp`, `1[.]2`), or mask (`[IP]`, `[DOMAIN]`) — across IPs, domains, emails, hashes, and GUIDs, so a snippet is safe to circulate
- **Captions** with an auto-numbered listing label (`Listing 1: …`)

## Exports

| Target | Notes |
|---|---|
| Copy for Word | Rich `text/html` clipboard — paste into Word or a report with `Ctrl+V`, formatting preserved |
| Copy / Save PNG | Rasterised via an inline SVG `foreignObject`, no libraries — good for slides |
| Save SVG | Vector output |
| Copy HTML | The raw markup, for wherever else it needs to go |

## Tech

A single self-contained `index.html`. The only external asset is highlight.js from a CDN; there's no build step, no framework, and no backend. Hosted on GitHub Pages (deploy from `main` / root), which auto-redeploys on every push.

## Credit

Built on the idea of [Syntax Highlighter for Word](https://syntax-highlighter.k26.ch/) by Nicolas Caluori (k26.ch) — rebuilt from scratch, with sanitising, line highlighting, captions, and image export added for security reporting.

## Part of the Lens toolset

A set of client-side security tools — [ThreatLens](https://threatlens-pied.vercel.app/) (CTI feed aggregator), [IOCLens](https://shenanigo.github.io/ioclens/) (IOC extraction), [LogLens](https://shenanigo.github.io/loglens/) (log triage), and SyntaxLens. More at [shenanigo.github.io](https://shenanigo.github.io/).
