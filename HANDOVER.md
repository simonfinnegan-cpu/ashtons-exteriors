# Ashton's Exteriors — single-page site

**Status: built, browser-verified, payload-optimised. Not deployed.**
Built 13 Aug 2026; image optimisation pass 14 Aug 2026.

Paste this file into a fresh Claude thread to resume.

---

## What this is

A one-page marketing site for **Ashton's Exterior Cleaning** (Melbourne — pressure
washing, gutters, roofs, solar, decks, house washing, windows). Built for Simon's mate.

Built as plain HTML/CSS, **not** in Wix. Reasoning is in `DECISIONS.md`.

## Where things are

```
~/Desktop/Claude Drops/ashtons-exteriors/
├── index.html          the whole site
├── assets/styles.css   all styling, design tokens at :root
├── assets/img/         9 photos + 2 logos (WebP), favicon (PNG), og.jpg (link previews)
├── fonts/              Poppins 600/700/800, DM Sans 400/500 (woff2, self-hosted)
├── _work/              source photos, processing scripts, venv, screenshots
│                       └── img-pre-opt/  the pre-optimisation JPEGs/PNGs (revert here)
├── HANDOVER.md         this file
└── DECISIONS.md        what was assumed, changed, and deliberately left out
```

## To resume

```bash
cd ~/Desktop/"Claude Drops"/ashtons-exteriors
python3 -m http.server 8765
# open http://localhost:8765/
```

Photo processing scripts live in `_work/` with their own venv (`_work/.venv`,
Pillow 12.3). Re-run any of them from inside `_work/`.

## Deployed (preview only)

**https://simonfinnegan-cpu.github.io/ashtons-exteriors/**

Repo: `simonfinnegan-cpu/ashtons-exteriors`, public, GitHub Pages off `main` at root.
Push to `main` and Pages rebuilds in a minute or two — no build step, it's static files.

**This is a preview, not a launch.** It carries `noindex,nofollow` and a `robots.txt`
that disallows everything, because the phone number is fake and the form goes nowhere.
Do not hand this URL to anyone who might link to it publicly until the launch checklist
below is done.

`_work/` is deliberately **not** in the repo — it holds the original phone photos, and
the repo is public. The shipped hero crop cuts an open garage and bins out of frame;
publishing the untouched originals would undo that on purpose. Everything in `_work/` is
reproducible via `_work/optimise.py`. Keep it backed up locally — it exists nowhere else.

### Launch checklist

Everything to flip is greppable: `grep -rn "TODO:LAUNCH\|TODO:" index.html robots.txt`

1. Real phone number in 3 places (`TODO:REAL-DETAILS`)
2. Form endpoint in, **and a test enquiry sent and confirmed received** (`TODO:FORM-ENDPOINT`)
3. The three claims confirmed or cut (`TODO:VERIFY`)
4. Delete the `noindex` meta tag (`TODO:LAUNCH`)
5. Replace `robots.txt` with the allow-all version commented at the bottom of it
6. Repoint canonical + `og:url` + `og:image` at the real domain (`TODO:LAUNCH`)
7. Submit to Google Search Console, then set up the Google Business Profile

## Verified working

- Renders correctly at 1440px and 390px
- No horizontal scroll at either width
- Zero console errors
- All 9 images + 2 logos load, no failed requests
- Mobile menu opens/closes; icon-only call button shows on phones
- H1 58px desktop / 38px mobile, hero 820px / 640px — matches spec §5 and A11
- FAQ accordion is native `<details>` — works with JS disabled
- **Page weight 1.6MB fully scrolled** (was 2.9MB), measured in-browser
- Services: 7 cards in the supplied order, each expanding to its full copy; toggles align
  across each row, grid collapses 4 → 2 → 1 column; all 7 expanders open and close

One console *warning* on warm-cache reloads: "hero was preloaded but not used". It is a
Chrome heuristic quirk for a preloaded image consumed as a pseudo-element CSS background
— the image is still fetched exactly once and the preload still helps LCP. Verified
pre-existing: the pre-optimisation build throws the identical warning under the same
conditions. Ignore it.

## BLOCKED — needs real information before this can go live

Everything below is a placeholder. All are greppable: `grep -n "TODO:" index.html`

| What | Current placeholder | Needed |
|---|---|---|
| Phone | `0400 000 000` (3 places) | his real mobile |
| ~~Email~~ | **DONE 14 Aug** — `ashtons-exteriors@outlook.com` live in both places | — |
| Form endpoint | `https://formspree.io/f/REPLACE_ME` | Formspree or Web3Forms key |
| Domain | `ashtonsexteriors.com.au` in canonical + OG tags | confirm it's registered |

**The domain now looks doubtful.** The real enquiry address came back as an Outlook
one, which is what you'd expect if `ashtonsexteriors.com.au` was never registered. The
canonical link and both OG tags currently point at it. If there's no domain, those tags
are pointing at nothing and need to change to whatever the site actually gets deployed to.

**The form does not currently send anything.** It needs a free Formspree/Web3Forms
account (5 min) and the endpoint pasted into the `action` attribute.

## FLAGGED — claims that need confirming

The supplied spec asserts these. They're in the page now but must be confirmed or cut —
publishing them unverified is misleading conduct under Australian Consumer Law, and it's
his ABN on the line:

- **"Fully insured"** — trust bar + FAQ answer. Supplied a second time in the 14 Aug copy
  ("Yes. We are fully insured for your peace of mind"), so it's twice-asserted, but that's
  still the copywriting repeating itself rather than anyone confirming a policy exists.
  Worth one direct question to him.
- **"100% satisfaction"** — trust bar
- **"Coburg to Mornington"** service area — is that real? **Note:** the 14 Aug copy drop
  included a full FAQ set and it did *not* contain the suburbs question that carries this
  claim. The claim is still live on the page in the trust bar, the contact block, the
  footer and one FAQ. Either it gets confirmed or all four come out.

Marked in the HTML with `TODO:VERIFY`.

## Deliberately NOT built

- **Testimonials / reviews section.** The spec said to use "placeholder reviews until
  you connect real Google reviews". Fabricated reviews are deceptive and placeholders
  have a habit of going live, so the section was left out entirely. Add it when he has
  real Google reviews.
- **Stats strip** (600+ homes cleaned, 5.0 rating, 100% satisfaction, 7 services) — same
  reason. The spec itself said "only use numbers you can honestly support."
- **Photo upload field** on the quote form. The design asks for it; most free form
  services put file uploads behind a paid tier (~AU$15/mo). Decide later.

## Next actions, in order

1. Get the real phone, email and confirm the three claims above
2. Create a Formspree (or Web3Forms) account, paste the endpoint, **send a test enquiry
   and confirm it arrives**
3. Deploy to Cloudflare Pages for a preview URL to show his mate
4. Register/connect the domain
5. Set up his Google Business Profile — for a local trades business this will out-earn
   the website, and the site's main job is to be the link on that profile

## Photo gap

Real before/after photos exist for **pressure cleaning** and **gutter cleaning** only.
The other five services (roof, solar, deck, house wash, windows) have icon cards, no
imagery — deliberately, rather than faking it with AI-generated houses. If he has photos
of those jobs, they'd strengthen the page a lot.

## Known cosmetic defect (pre-existing, found 14 Aug)

The footer logo badge sits on navy. Its circle is transparent, not white-filled as
`DECISIONS.md` previously claimed, so the ring and "ASHTON'S" read in white but the small
"EXTERIOR CLEANING" tagline underneath is close to invisible. Not caused by the
optimisation pass — verified identical in the original asset. Fixing it means a
white-filled or all-white badge variant, which is worth doing at the same time as settling
the Ashton's Exteriors / Exterior Cleaning naming question, since both touch the logo.

## Unrelated loose end from this session

`AIOS/.mcp.json` has a **Wix MCP** entry added (`https://mcp.wix.com/mcp`). It is
**uncommitted and unauthorized** — inert, does nothing. Simon was uneasy about the
permission prompts and we went standalone instead. Either remove it or leave it; it has
no effect either way. Noted on the AIOS lock row in `simon-brain/STATE.md`.
