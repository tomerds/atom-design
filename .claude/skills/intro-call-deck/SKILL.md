---
name: intro-call-deck
description: Create and personalize the Atom Grants intro / first-call sales deck for a specific prospect institution. Trigger when the user asks to "make an intro deck", "first call deck", "demo deck for [institution]", "customize the intro call deck", "spin up a deck for [University]", or render that deck to PDF. The finalized 14-slide template lives at Intro_Call_Deck/Intro_Call_Deck.html.
---

# Intro Call Deck

The finalized template for Atom Grants' **first-call** deck. This is the deck used live on the initial ~30-minute call (discovery + intro), **not** the full demo — the in-depth, customized product demo happens on call 2.

## Where it lives

- **Template (source of truth):** `Intro_Call_Deck/Intro_Call_Deck.html`
- **Personalizer:** `.claude/skills/intro-call-deck/personalize.py`

Single self-contained HTML file. Full-viewport slides, presented in-browser (fills whatever window) or exported to a **3:2 (12×8 in) PDF** — a laptop-friendly, less-wide frame. Navigate with arrow keys / Space / click; `f` fullscreen; `#N` deep-links to slide N.

## The 14 slides

1. **Cover** — hero line + co-brand lockup (Atom **x** partner logo) + presenter / date / institution
2. **Partners** — "Trusted by 80+ research institutions," full-color logo strip + customer quote cards + "and 75+ more"
3. **The challenge** — "Partner institutions described the same four challenges": low faculty adoption, administrative burden, low-precision search, proposal workload (four numbered soft cards)
4. **A different category** — "a teammate, not a search tool," with a partner quote
5. **Our approach** — "How Atom addresses each challenge": six-row table (setup, search, weekly alerts, eligibility, proposals, adoption), previous approach vs a highlighted "With Atom" column. Pairs with slide 3
6. **How it works** — "One platform, three modules": one tinted panel holding three white columns (Find funding / Build the team / Write the proposal → Grant Discovery / Collaborators / Proposal Development) under a subtle gray 1-2-3 journey track (white circles, hairline border, gray dashed line). Visuals: the Tuesday-digest mock (same as slide 7), a collaborator network, an "R01 Application Checklist" (Specific Aims, Research Strategy passed; Budget Justification to revise). No chips, no footer strip. Sold as one platform; this title is the one place "modules" appears (user's choice), keep it out of other slide copy
7. **Grant Discovery**: eyebrow "Grant discovery", title "The right grants reach every researcher, without a search". Left: lede + three bold-label bullets (Automated profiles, Semantic search and eligibility, Weekly emails). Right: the real recommendation card from the weekly email (PCORI, 84% match, "Why it's a fit", View Grant) in the gray glass frame
8. **Collaborators**: eyebrow "Collaborators", title "Build the team the grant calls for". Left: lede + bullets (AI researcher search, Team matching, Suggested teams). Right: the team-builder screen (NIH logo tile, deadline/roles/people strip, "Who the grant needs" roles) in the gray glass frame. Demo people only, never real researchers from screenshots
9. **Proposal Development**: eyebrow "Proposal development", title "Keep every proposal on track". Left: lede + bullets (Guides and checklists, Shared workspace, AI review). Right: the proposal Overview screen (In Review status, tabs, Needs attention flags, Coming up deadlines, Submission at a glance) in the gray glass frame. Monograms of demo people only
10. **The admin backend** — a recreated "Atom University" home dashboard: six KPI tiles, Set Up Your Team, Researchers 30d chart, Grants 30d sparklines (show when leadership is on the call)
11. **Across the institution** — "Built for **every level** of your institution": a grid of the three audiences (University leadership, Research office, PIs and faculty; icon + one short line each) against the four parts of Atom (Grant Discovery, Collaborators, Proposal Development, Admin backend), accent check where a group uses that part, small gray dot where it does not. Message from Igor: one platform for all three levels, each using different parts. Keep text minimal
12. **Compliance and security** — "Ready for your **IT and compliance review**": admin-backend layout (copy left: lede + three bullets) with three mid-gray (#737373) seals (inline SVG, not accent orange) side by side in a soft gray panel on the right: "HECVAT Compliant" (shield + check), "Funder AI Policy Compliant" (AI sparkle) and "Secure Enterprise Environment" (shield + lock). Three matching bullets on the left
13. **Case studies** — title "More engagement means **more funding**" (accent on "more funding"); three dark cards on blurred grayscale campus photos (`img/cs/`, from Wikimedia Commons) with the partner logo in white, a big white headline figure, description, and two smaller stats: Nova Southeastern (430× expected ROI, from the NSU 2026 Impact Report), MTSU (+45%), Denver Health (800%)
14. **Next steps & Q&A** — steer to the full demo, focused on what they care about most

Slides 7 to 10 share one layout: copy left (`.lead-layout.ad-layout` → `.lead-copy` with headline, lede, `ul.lead-list`) and the product UI right inside the gray glass frame `.ad` (UI cards sit directly inside `.ad.ad-ui`). Keep any new product slide in that format.

> Slide order is set in the deck (Partners is slide 2, the admin backend is slide 10). The numbered eyebrows in the HTML count the content slides after the cover.

## Personalizing for a prospect

**Only two slides change per prospect: the cover and the close slide.** Five placeholder tokens, plus the partner logo (required — see below):

| Token | Where | Example |
|---|---|---|
| `[Your name]` | cover "Presented by" + contact | `Tomer du Sautoy` |
| `[Title]` | cover, after the name | `Atom Grants` |
| `[Month YYYY]` | cover "Date" | `June 2026` |
| `[Institution name]` | cover "For" | `University of Iowa` |
| `[your.email@atomgrants.com]` | contact line | `tomer@atomgrants.com` |
| partner logo | cover co-brand lockup | `--logo iowa-logo.png` |

Run the personalizer (copies the template, swaps the tokens, inlines the partner logo, renders the PDF):

```bash
python3 .claude/skills/intro-call-deck/personalize.py \
    --institution "University of Iowa" \
    --name "Tomer du Sautoy" \
    --email "tomer@atomgrants.com" \
    --date "June 2026" \
    --logo ~/Downloads/iowa-logo.png
```

Output lands next to the template as `Intro_Call_Deck_<Slug>.html` + `.pdf`. Flags: `--logo` (**required** — partner logo for the cover lockup, see below), `--title` (cover org/title, default "Atom Grants"), `--out`, `--no-pdf`.

> Keep personalized copies **inside `Intro_Call_Deck/`** so the relative `img/` and `../assets` paths resolve. The script defaults there.

## Partner logo (cover co-brand lockup) — required

The cover shows a co-brand lockup: the Atom Grants wordmark, a thin gray **×**, then the partner's logo. In the clean template that partner slot is a dashed placeholder:

```html
<span class="partner-logo">[Partner logo]</span>
```

`--logo` is **required**. The script copies the file into `Intro_Call_Deck/tempimg/` and points the cover lockup at `tempimg/<institution-slug>.<ext>`. It does **not** put the logo in `img/`. The `.gitignore` tracks only `Intro_Call_Deck.html` and `img/` inside `Intro_Call_Deck/`, so `tempimg/` (and the per-prospect HTML/PDF) are git-ignored — the partner logo never gets committed. PNG (transparent), SVG, JPG, WebP, or GIF all work.

So: just download the prospect's logo anywhere (e.g. `~/Downloads/`) and point `--logo` at it. The copy in `tempimg/` is local-only.

Logo sourcing & prep:
- Prefer a **full-color** logo on a transparent or white background (PNG or SVG). The lockup sits on white, so it drops in cleanly. Avoid logos baked onto a colored tile.
- The `.partner-logo-img` CSS height-matches it to the Atom wordmark (`height: clamp(40px, 3.6vw, 54px)`, `max-width: 240px`, `object-fit: contain`) — sizing is automatic.
- A wordmark-style logo (mark + institution name) or a bare icon mark both read well next to the Atom wordmark.

> Hand-editing (rare): if you skip the script, drop the logo in `Intro_Call_Deck/tempimg/` and swap the placeholder span for `<img class="partner-logo-img" src="tempimg/<partner>.png" alt="<Partner>">`. **Do not** add the logo under `img/`, since that folder is committed.

## Rendering the PDF — always screenshot-and-stitch, never html-to-pdf

**Do not use `html-to-pdf` for this deck.** Its print renderer mis-paginates the full-viewport 16:9 slides and the formatting comes out wrong. Always render by capturing each slide as a 2× PNG and stitching the PNGs into the PDF.

`personalize.py` does this for you (it's the only render path the script supports). To render an existing HTML manually, capture each slide then merge:

```bash
# 1) Step the deck through its slides, capturing each at 2×.
#    Navigate via the deck's hash deep-link (#N) so its show() runs — this
#    updates BOTH the .active slide and the page-number counter. (Toggling the
#    .active class directly leaves every slide stuck on 1/N.)
python3 - "Intro_Call_Deck/<file>.html" << 'PY'
import sys
from pathlib import Path
from playwright.sync_api import sync_playwright
html = Path(sys.argv[1]).resolve()
with sync_playwright() as p:
    # 3:2 capture viewport (1620x1080) so the full-viewport slides reflow into
    # a laptop-friendly, less-wide frame rather than the wide 16:9 default.
    page = p.chromium.launch().new_context(
        viewport={"width":1620,"height":1080}, device_scale_factor=2.0).new_page()
    page.goto(f"file://{html}"); page.wait_for_load_state("networkidle")
    page.evaluate("document.fonts.ready"); page.wait_for_timeout(1000)
    for i in range(page.evaluate("document.querySelectorAll('.slide').length")):
        page.evaluate("(n)=>{location.hash='#'+n;}", i+1)
        page.wait_for_timeout(350)
        page.locator(".slide.active").screenshot(
            path=str(html.with_name(f"{html.stem}_slide_{i+1:02d}@2x.png")), type="png")
PY

# 2) Stitch into a 12×8 (3:2) PDF.
python3 .claude/skills/png-to-pdf/merge.py \
    Intro_Call_Deck/<file>_slide_*@2x.png \
    -o Intro_Call_Deck/<file>.pdf --size 12x8 --title "<Title>"
```

The PDF is raster: pixel-perfect to the HTML, but text isn't selectable and links aren't clickable. That tradeoff is intentional and accepted for this deck.

## When editing the deck itself (not just personalizing)

- Edit the **template** (`Intro_Call_Deck/Intro_Call_Deck.html`), then regenerate any prospect copies from it — don't hand-edit per-prospect files.
- Keep the five placeholder tokens intact in the template.
- Slide titles (`h1`/`h2` headlines) carry **no trailing full stop**. Internal punctuation (commas, a mid-title period between two sentences) is fine.
- Brand: single accent `#ff4227`, white bg, black text; Cal Sans titles, DM Sans body; headshots grayscale + square-rounded; no em dashes; no "modules" language (sell as one package). Always set `font-weight: 400` on Cal Sans heading elements — browsers default `<h1>`/`<h2>`/`<h3>` to bold, which synthetic-bolds Cal Sans. **Flat — no shadows:** this deck exports to PDF, so no `box-shadow` with blur or offset, no `filter: drop-shadow`, no glow; cards read from their border, radius, and fill (see "Banned: shadows on documents" in `CLAUDE.md`). Zero-blur rings (`0 0 0 1px`) used as hairline borders are fine.
- The module slides (7 Grant Discovery, 8 Collaborators, 9 Proposal Development) and slide 5 (Our approach) have plain black titles with no accent-colored words. The other slides keep their one accent word or phrase (teammate, One platform, every level, more funding).
- **Never** put a colored left rule (vertical accent bar, e.g. `border-left: 3px solid var(--accent)`) on a panel or text block — that left-bar callout reads as AI "admonition box" boilerplate and is off-brand. Soft panels/tinted fills are fine; the colored edge rule is the problem. Emphasize with the deck's own tools: an accent eyebrow/label, a single accent word or phrase inside plain body text, or a chip.
- Content-heavy slides must fit the 3:2 frame (rendered at a 1620×1080 viewport, stitched to a 12×8in page) — preview the PDF after layout changes (the case-study stats and the admin-backend dashboard are the tight ones).
- To screenshot a single slide for review, temporarily set the bootstrap call `show(0)` to `show(N-1)` (or load with `#N` in a real browser), capture `[data-slide="N"]`, then revert.
