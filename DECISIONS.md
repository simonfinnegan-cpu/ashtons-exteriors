# Decisions and assumptions

Recorded so the next thread doesn't re-litigate them, and so Simon can reverse any of them.

## Why not Wix

The supplied 36-page spec was written by an AI that **could** see the Wix account through
the Wix connector and still couldn't build anything — it produced click-by-click
instructions ending with "when you get stuck, send a screenshot and I'll tell you the
exact next click." That is the Wix route's real cost: hours of manual clicking.

Three further reasons:

1. **The spec is already a stylesheet.** Hex codes, px sizes, line-heights, radii,
   padding, column ratios. In CSS that's transcription — exact by construction. In the
   Wix editor it's dragging until it looks close.
2. **Wix's new Odeditor has no global palette** (spec p6: "set colours manually
   element-by-element"). Nine sections × every element × paste a hex code.
3. **Standalone gets the spec's first choice, not its fallback.** The spec hedges "if
   Poppins is unavailable use Montserrat" only because of Wix's font library. Poppins and
   DM Sans are freely available, so both are self-hosted here as woff2.

The brief ranked visual fidelity #1 and speed #2. Standalone wins both.

**Trade-off accepted:** his mate can't self-edit. In practice a tradie rings whoever built
the site rather than opening an editor, and a phone number or photo swap is a two-minute
change.

## Design deviations from the supplied spec

Each of these was forced by an asset gap or was a defect in the spec. All are reversible.

| # | Spec says | Built instead | Why |
|---|---|---|---|
| 1 | Service cards with photos on top | Icon cards, no photos | Real photos exist for 2 of 7 services. The alternative was AI-generated houses he's never touched — the fastest way to look fake to a local customer. |
| 2 | Gallery section | "Our Work" — 3 before/after pairs, full width | The before/afters are the strongest asset. First build had them three-up at 176px wide, which defeats the point of a before/after. Now one job per row, ~576px per image; stacked full-width on mobile. |
| 3 | 7 service cards (4 + 3) | 8 cards | An eighth "Not sure what you need?" card fills the 4×2 grid and adds a soft CTA. **Delete it if you'd rather match the spec exactly** — it's one `<article>` block. |
| 4 | Testimonials with placeholder reviews | Omitted | Won't fabricate reviews. See HANDOVER. |
| 5 | Stats strip (600+ homes, 5.0 rating) | Omitted | Unverifiable. Spec itself said only use numbers he can support. |
| 6 | Nav item "Gallery" | "Our Work" | Matches the section it points to. |
| 7 | §18: hide phone on mobile if crowded | Icon-only call button kept | §7 explicitly asks for a tappable `tel:` on mobile, and the header isn't crowded. Calling is the main conversion action for a trades business. |

## Photo processing

Nine phone photos, all 1536×2048 portrait. The design needs landscape (16:9 hero, 4:3
cards), so every image is a deliberate crop, not a squash.

- **Hero** — `photo-07` low band (0.44–0.88). Deliberately crops the open garage and bins
  out of frame; leaves pure wet herringbone brick, which takes the navy text overlay well.
- **CTA** — `photo-07` upper band (0.09–0.53). Shows the house, so it reads as "your home"
  under the "Give your home the care it deserves" heading. First attempt used the concrete
  path and was a flat grey mass.
- **About** — `photo-05`, the wide shot with the house and clean driveway.
- **Work pairs** — driveway 04/07, path 09/03, gutter 02/01.

**Known imperfection:** the driveway before/after don't align exactly — the garage door is
closed in the "before" and open in the "after", shot from slightly different positions.
Good enough side by side; not good enough for a drag slider, which is why it isn't one.
The concrete path and gutter pairs match well.

## Logo

Source was a JPEG on a light-grey background (#F0F1F3) — no transparency, so it would sit
in a visible box on any coloured surface.

Background removed by flood-filling **from the edges inward**, so white *inside* the logo
mark is preserved. Then trimmed to the largest contiguous content block, which discarded a
stray UI artefact at the bottom of the original screenshot. Result is 600×624, near-square,
as a circular logo should be.

Three variants: `logo.png` (transparent, white header), `logo-small.png` (favicon),
`logo-badge.png` (footer).

**Correction, 14 Aug:** this file previously described `logo-badge` as having its circle
filled white so the navy wordmark would read on the navy footer. It does not — the centre
is fully transparent (verified: alpha 0 at the centre pixel). On the navy footer the ring
and "ASHTON'S" read fine in white, but the smaller "EXTERIOR CLEANING" tagline under it is
close to invisible. Pre-existing, present in the original asset, unchanged by the
optimisation pass — the fix is a white-filled or all-white badge variant, which needs the
naming question below settled first.

## Service copy (14 Aug) — cards that expand

Simon supplied ~60 words per service, seven services. The cards held one line each.

Chosen: keep the scannable 4-column grid, with each card showing icon + name + the
opening sentence, and the rest folded into a native `<details>`. Reasons: a trades
customer scans for their own problem rather than reading seven paragraphs, but the full
text still needs to be in the HTML for Google. `<details>` also means it works with JS
disabled, matching how the FAQ already behaves. Rejected: all copy visible in a 2-column
grid (a wall of text), and a full-width band per service (very long page, and five of the
seven have no photo to carry a band).

Details worth knowing:

- **The teaser is the opening sentence of the supplied copy and the expanded body is the
  remainder.** Nothing is duplicated between the two, and not a word was invented.
- **Order follows Simon's list**, which leads with House Washing rather than Gutter
  Cleaning as before. The quote form's dropdown was reordered and renamed to match, so
  what someone picks in the form matches what they read on the card.
- Icons were carried across the reorder untouched — the artwork is keyed to the old
  headings and re-emitted, not redrawn.
- `margin-top:auto` pins every "Read more" to the same baseline across a row. The
  consequence: when one card is open, its closed neighbours show a gap above their
  toggle. Accepted deliberately — all-collapsed is the state everyone sees first, and it
  looks tidier this way.
- The eighth "Not sure what you need?" card has no expander because it isn't a service.
  It keeps the 4×2 grid full and now carries an "Ask us →" link to the contact form.
- **Roof Cleaning** is the one card whose teaser is the whole first paragraph rather than
  the first sentence. Its opening sentence alone is 12 words and left an obvious hole
  next to its row-mates.

## Payload pass (14 Aug) — 2.9MB → 1.6MB

Script: `_work/optimise.py`. Originals preserved in `_work/img-pre-opt/`.

Photos are **WebP**, re-derived from the original phone shots rather than re-encoded from
the shipped JPEGs. That distinction matters: the first attempt re-encoded the JPEGs and
four of the nine files came out *bigger*, because the JPEGs were already q78–82 and WebP
was spending bitrate preserving their artefacts. Going back to source and encoding once
cut 45% instead.

- Photos q76, chosen off a q70–q84 sweep — the knee of the size curve. Verified at display
  size: the moss in the driveway joints, which is the whole point of that before/after,
  still reads clearly.
- Widths cut to what the layout actually uses: work pairs 1000→900px (they display at
  564 CSS px), about 1200→1000, cta 1900→1500, hero 1900→1600.
- Logos are **lossless** WebP, not lossy. Flat line art is the worst case for lossy
  encoding and the header logo is on screen for every visitor. Costs ~36KB more than q88
  and is pixel-identical to the source (verified: max channel diff 0).
- `logo.png` was 640px wide and 340KB for a slot that displays at 64px — the single
  biggest waste on the page. Now 256px, 60KB.
- `og.jpg` is new: a dedicated 1200×630 JPEG for the `og:image` tag. WebP is safe in
  browsers but still not safe with link-preview crawlers, and this file is never
  downloaded by an actual visitor.

**WebP support:** universal in browsers since Safari 14 (2020). Safe as the only format.

The `width`/`height` attributes in the HTML were updated to match the new intrinsic sizes.
They reserve the aspect-ratio box before the image loads, so leaving them stale would have
reintroduced layout shift.

## Naming inconsistency — unresolved

The logo says "Ashton's Exterior **Cleaning**", the spec says "Ashton's **Exteriors**",
the SEO title says "Ashton's Exteriors", the domain suggestion is `ashtonsexteriors.com.au`.

Built using **"Ashton's Exteriors"** for text and the existing logo artwork as-is.
Needs one canonical name before launch.
