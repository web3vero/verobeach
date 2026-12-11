# Anti-vibe check

Run after coding a page, site, or project. Tools from the Nov 13, 2026 research in `~/workspace/research_notes/anti-vibe-coded-github-tools-20261113-2043/report.md`.

## Run

From the project folder, with a local server running for URL checks:

```
python3 -m http.server 8137
npx impeccable detect .
npx slopscore scan . --fail-on minor
npx vibecop scan .
```

Impeccable URL scan (`npx impeccable detect http://127.0.0.1:8137/`) needs Chrome, Chromium, Edge, or Brave. It is not installed on the Muse VM as of Dec 10, 2026, so source scan is the gate here, URL scan runs where Chrome exists.

## Fix, do not ignore

- Em dashes in copy and titles, remove them.
- Eyebrow chip above the hero headline, drop it, integrate the kicker into the headline or lede.
- Cream/beige default background, use a deliberate palette from the project, not the safe warm off-white.
- Thin or placeholder README, write what it is, how to run it, files, and architecture.
- Colored border stripes on cards or footers, separate with spacing and background, not a stripe.
- Purple gradients, glassmorphism, Inter everywhere, filler copy, placeholder content, inconsistent spacing.

## Record

Keep the tool output with the change. If a finding is a deliberate brand choice, record the reason in the commit, do not silently suppress it.
