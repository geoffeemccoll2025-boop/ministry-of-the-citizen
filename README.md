# ministryofthecitizen.ca — deploy-ready static package (PREP ONLY)

Prepared December 15, 2026 for later deployment to Cloudflare Pages. Not deployed; no DNS changed; the live Muse artifact was not edited or republished.

## Contents
- `index.html` — self-contained static version of the current Ministry of the Citizen Public Record page. Renders standalone with no Muse host and no local asset files.

## Source provenance
- Built from the live artifact source: `~/workspace/ts-spaces/ministry-of-the-citizen/index.html` (85,830 bytes, as republished December 15, 2026), the same file today's restamp passes worked from.
- Fidelity check: after normalizing the one build change (below), the package is byte-identical to the source. Content, wording, design, and dated historical entries are untouched.

## Counts carried (as republished Dec 15, 2026)
- 237 policy letters
- 384 sends
- 31 substantive replies (No. 30 Alberta Environment and Protected Areas, Dec 14, 2026; No. 31 Canada Energy Regulator, Dec 15, 2026 — named on the page)
- 41 filings ("41 Filed" badge verified present)

## Portability handling
- `assets/emblem.jpg` (Ministry emblem, referenced 3 times in the source) is inlined as a base64 `data:image/jpeg` URI in all 3 places, so no asset folder is needed. Package size: 793,884 bytes.
- CSS is already inline in the source (`<style>` block); the page's one `<script>` block (subject chips + copy-template button) is vanilla JS with no Muse-host dependencies and was carried over unchanged.
- Google Fonts (Newsreader + Public Sans) is loaded from `fonts.googleapis.com` by the source and left as an external link: it is a public CDN, not a Muse asset, and the page falls back to system serif/sans if it is unreachable. If a fully offline file is ever wanted, the fonts are the only remaining external fetch besides the two social links below.
- Outbound links to Instagram (`instagram.com/canadiancountryboi`) and Threads (`threads.net/@canadiancountryboi`) are the page's own content and were left unchanged.

## References to the old address (muse.ai)
- **None.** The page contains zero occurrences of `muse.ai` and no links to the old published address (https://muse.ai/s/ministry-of-the-citizen-x0xw6zk2xmmxtxzxf/…) anywhere in its text or links. Nothing needed rewriting, and no self-referential links were changed.

## Verification performed
- HTML parsed with a tag-balance parser: no errors, no unclosed elements.
- Extracted rendered text confirms: headline ledger 237 letters / 384 sends, "41 Filed" badge, and the substantive-replies row reading 31 with the December 15, 2026 update note.
- No relative `src`/`href` references remain in the file.
- No headless browser was available on this machine, so the render check is structural + text-extraction, not a screenshot.

## Correction — December 15, 2026 (packet-ready figure)
The ledger row "Letters ready for the next Monday packet" in this package carried the same stale figure as the live page: "72 — Drafted, gate-cleared, and premise-swept — 72 of 72 holding — awaiting the Minister's tap." That predated the current bench. Corrected in this package's `index.html` to match the live page's correction, under the ruling that a public figure must count what its label says: the row now reads 0 ready (gate-cleared pool empty), with the 12 queued letters (eight date-triggered, three in route resolution, one in premise repair) named separately as queued, not ready; the "How we count" filing definition no longer cites "the 72 letters in the next packet." Pre-correction backup: `index.html.bak-20261215-1708`. Note: this package's headline totals still stand at 237 letters / 384 sends / 31 replies / 41 filings from its build earlier on December 15; the live page has since moved to 238 / 386 / 31 / 42, so the counts refresh remains a deploy-time step.
