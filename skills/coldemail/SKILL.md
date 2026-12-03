---
name: coldemail
description: >-
  Research a business from just its URL (a B2B SaaS company, a building-product manufacturer or a local
  business) and draft a warm, human cold email pitching GEO / AI-visibility and/or website services, plus
  a full pitch strategy. Use this whenever Josh drops a lead's website link
  and wants outreach — "draft a cold email for this lead", "here's the next link", "write outreach for
  this business", "reach out to this prospect" — even if he doesn't say the word "cold email". Also use it
  when he pastes a business URL with little other context during a prospecting session. This is Josh's
  Geongyn prospecting workflow: research → AI-visibility check → tailored email → pitch → likelihood →
  price points → fixes.
---

# Cold Email (Geongyn prospecting)

This skill turns a single business URL into a complete, ready-to-send outreach package for **Josh at Geongyn**, who sells **GEO / AI-visibility** and **website** services. Since 2026-11-03 Geongyn has three kinds of lead, and each gets its own path below:

- **B2B SaaS** (the main niche, about 2 of every 3 emails): Canada first (Toronto, Waterloo, Ottawa, Montreal, Vancouver, Calgary), then the US. Seed to Series C, roughly US$1M–50M ARR, 10–300 staff.
- **Building-product manufacturers and suppliers** (second, still highly important): Ontario first, then Canada.
- **Local businesses** (mostly small-town Ontario — Simcoe, Norfolk County, Tillsonburg and nearby).

Who Geongyn sells to is set by `C:\Users\joshr\geongyn-marketing\plan\saas-pivot-2026-11.md`. Where this file and that one disagree, that one wins.

**The email itself is locked for SaaS and manufacturer leads (2026-11-05).** Use Geongyn's locked cold email template, v3 (`outbound/email-template-v3.md` in the private marketing repo), word for word, Option 1 or Option 2, and change only the `{BLANKS}`. The blanks are the buyer search term and the two competitors, and both come from the scan. No signature: the sender adds the footer. No pricing and no stats. This skill still does everything around the email: the research, the AI check, the angle, the pitch, the likelihood and the internal price notes. The free-form voice, the "free audit" close and the approved examples below apply **only to local leads**. Where this file and v3 disagree on a SaaS or manufacturer email, v3 wins.

**Recommended, not named (2026-11-28).** Being recommended is the goal: the AI tells the buyer to pick them, with a reason. Being named anywhere (a list, "also consider", a citation) is only the floor. In the check, record recommended and mentioned separately, and build the angle on whether they're recommended.

The whole point is that the email must feel like it was written by a sharp human who *actually looked at their business* — not a mail-merge blast. Everything below serves that.

For the underlying mechanics of *how* AI assistants pick and recommend local businesses (review targets, GBP category as kill-switch, per-engine levers, entity/Knowledge-Graph signals, schema behaviour), **invoke the `geongyn-delivery:ai-business-recommendation-geo` skill** (in Geongyn's private delivery plugin) and lean on it. This skill is the outreach wrapper around that knowledge.

## Portable use — no install required

This skill lives at **https://github.com/josheywashey321/geongyn-skills**. If you're reading this file from GitHub instead of an installed skill, fetch two more files before you start:

- `https://raw.githubusercontent.com/josheywashey321/geongyn-skills/master/skills/coldemail/references/research-protocol.md` — the retrieval pass
- `https://raw.githubusercontent.com/josheywashey321/geongyn-skills/master/skills/coldemail/references/email-examples.md` — five approved emails to match the voice against

Those three files *are* the skill. Nothing else needs installing — the protocol names a plain `WebSearch` / `WebFetch` fallback for every retrieval step.

## The non-negotiable first move: check reality before you write

**Always run the AI-visibility check before deciding the angle.** Do not assume a business is invisible. Run the real query a customer would type — `best [service] in [city]` — and see whether the lead shows up, where it ranks, and what the answer says about it. Two halves, and you need both: **answer the query yourself as the assistant** (you're Claude — that's a real reference point), and **retrieve** what the cited sources say via the protocol's R2 search ladder, so the competitor you name in the email is one you confirmed exists. The entire email angle depends on this, and getting it wrong destroys credibility. (Josh once corrected an email that led with "you don't show up on AI" when the business actually ranked first. Never repeat that.)

The result puts every lead into one of three angle buckets — see "Pick the angle" below.

## Step zero: what kind of lead is this?

Decide before the visibility check, because the check, the email and the price all branch on it.

- **SaaS** — they sell software on a subscription. Tells: a pricing page with plans or per-seat prices, "Start free trial" / "Book a demo", an app login link, integrations or API docs, a G2 / Capterra profile, a security or SOC 2 page. → **SaaS path** below.
  - **Out of scope** (say so and stop, or flag it to Josh): consumer apps, games, crypto/web3, agencies dressed up as SaaS, pre-product startups, and SaaS over about US$100M ARR unless it's a subsidiary or one product line.
- **Building-product manufacturer or supplier** — they make or supply roofing, steel, lumber, windows/doors/siding, concrete/precast/masonry and the like, sold to contractors, builders and spec-writers. Tells: spec sheets, dealer / where-to-buy pages, product catalogues. → **Manufacturer path** below.
- **Local business** — they serve customers in a town or region (clinic, gym, trade, restaurant). → the default path this skill was built on: everything below that isn't marked SaaS or manufacturer.

## SaaS path

**The visibility check asks the five SaaS question types**, not `best [service] in [city]`. Write at least one of each, in the buyer's words, never with the lead's brand name in the question:

| Type | Shape |
|---|---|
| Category | "best [category] software for [team type / company size]" |
| Alternatives | "[the competitor they lose to] alternatives" |
| Head-to-head | "[competitor A] vs [competitor B]" (and the lead vs its closest rival) |
| Job-to-be-done | "what tool should I use to [the job their product does]" |
| Fit | "[category] software for [industry / size / region]", "does [category] tool integrate with [tool their buyers use]" |

**Scan hygiene:** ask ChatGPT in a Temporary Chat (`chatgpt.com/?temporary-chat=true`), one question per chat, because a normal chat carries the last question into the next answer. ChatGPT also localises to the scanner's IP, so phrase at least the category and job-to-be-done questions as the lead's real buyer, with a city and company size (a US buyer if they sell mainly into the US). The email names only the engines you actually asked.

**Run them in the real engines**, not just as yourself: ChatGPT, Gemini, Perplexity, Claude and Google AI Mode, through the browser where Josh is signed in. Your own answer as Claude counts as one engine. For each question record the named list, where the lead sits, how it's described, and which sources get cited. **Every competitor named in the email comes from this scan**, and every finding is from a scan actually run on this company that day. Never list Copilot as an engine.

**What to look at on their site and around it** (feeds the pain points):
- comparison, alternatives, category / use-case and integration pages: missing, thin, or behind a form
- pricing a machine can read, or "contact sales" only
- docs / help centre crawlable or not; AI crawlers blocked in robots.txt
- `SoftwareApplication` + `Organization` + FAQ schema; llms.txt
- review-site profiles (G2, Capterra, GetApp, TrustRadius, Product Hunt): review count, rating, recency, against the competitors that got named
- the listicles and roundups AI cites for the category, and whether they're in them
- entity consistency: the same product name, category and one-liner on the site, LinkedIn, Crunchbase and the review sites
- no Google Business Profile work for SaaS unless they have a real local office that sells locally

**Angle buckets, SaaS version:**
- **Not on the list** → the shortlist forms without them. Name the real question, who AI named, and that they weren't there.
- **Named, but under a competitor or described wrong** (the common case) → say exactly what AI credits the competitor for (more reviews, an alternatives page that frames the comparison, a clearer category line) and what it gets wrong or leaves out about them.
- **Clear #1 on the category question** → don't pitch visibility. Pitch the questions they lose (alternatives, vs, fit), or defending the spot.

**The SaaS email is v3, word for word,** with v3's SaaS wording swaps (for example "which competitors appear"). Who it goes to: the founder / CEO under about US$5M ARR, or the Head / VP of Marketing, Head of Growth, Demand Gen lead or CMO above that. Option 1's search term is the real buyer question from the scan. Option 2's two competitors are the two AI recommended ahead of them. If the scan didn't turn up two real competitors, use Option 1. The SaaS angle buckets above shape the pitch and the call, not the email's wording.

**What Geongyn can honestly claim to a SaaS lead** (other agencies and tracking tools already sell GEO to SaaS, so never say Geongyn is the only one or that the category is empty):
1. We do the work: we build the comparison, alternatives, category, integration and pricing pages and the site fixes ourselves, instead of handing advice to their content team.
2. They see a live scan of the real AI answers for their category before they buy.
3. We re-scan the same tracked questions every month and report share of voice openly.
4. We're Canadian (only where it's relevant and true for this lead).

**Proof:** Geongyn has no SaaS client result yet. Never imply one. Local results are only ever "we've moved AI answers before", never SaaS proof.

## Manufacturer path

The buyer is a contractor, builder, architect or spec-writer, so the visibility check uses their questions: product and spec questions, "who makes [product] in [region]", dealer and regional supply questions. The pain points that usually bite: spec data trapped in PDFs, catalogues behind "call for pricing", no product structured data, dealer networks AI can't see. The value frame is **account value, not order value**: one contractor who starts specifying them is an account worth years of orders. Prices use the locked tiers (see "Price points by lead type"). **The email is v3, word for word** (Option 1 with the buyer's spec or supply question, or Option 2 with the two suppliers AI recommended instead).

## Research sequence

**Run [references/research-protocol.md](references/research-protocol.md) first** ([raw](https://raw.githubusercontent.com/josheywashey321/geongyn-skills/master/skills/coldemail/references/research-protocol.md)) — the shared retrieval pass used by all three Geongyn skills, run through the **agent-reach** skill where it's available (Jina Reader on their site, Exa for the category, Reddit for community signal, LinkedIn for size). Not installed? Its `WebSearch` / `WebFetch` fallback covers every step, which is what the list below already assumes.

The one step worth adding to your habits: **fetch their site through Jina Reader (protocol R1), not just WebFetch.** Jina shows you what an assistant can actually extract — if it comes back thin while the site looks fine in a browser, you've found a concrete, quotable gap for the email instead of a generic "your site could be more visible."

Then gather, in parallel where you can (batch the tool calls). For a SaaS lead, item 2 is the five-question scan from the SaaS path, item 3 is the review sites (G2, Capterra and the rest) instead of Google reviews, and item 4 is the founder or marketing lead, from the team page and LinkedIn:

1. **The website** (WebFetch): exact business name, services, city/address, phone, email, owner/staff names + credentials, hours, booking method, pricing, socials, and a critical read of the site itself — platform (WordPress/GoDaddy/Wix/custom?), modern or dated, mobile, content structure, CTA quality, conversion/SEO gaps, schema/FAQ presence.
2. **The AI-visibility check** (WebSearch): `best [service] in [city]` — who shows up, in what order, what the AI says about them, and which competitor (if any) it favours and why (awards? "largest"? more reviews?).
3. **Reviews** (WebSearch): Google star rating + count, plus TripAdvisor/Yelp/Birdeye/etc. Note whether a rating even surfaces — if it doesn't, that itself is a finding (thin/under-optimized GBP).
4. **The owner** (WebSearch + WebFetch of about/team/bio pages): real name and, ideally, the best email to reach them. **Never fabricate an email** — a guessed address that bounces hurts deliverability. If only a generic `info@`/gmail exists, say so and suggest the best human to address.
5. **The story / credibility signals**: awards, "best of" wins, years in business, founding story, family legacy, differentiators. These are gold for a genuine opener and are usually under-surfaced on their own site.
6. **Socials**: which platforms are active, and whether they're linked from the site (walled-garden socials that AI can't read are a recurring gap).

## Pick the angle (the tailoring logic — this is the heart)

The email angle is dictated by what the AI-visibility check found. Match it honestly (SaaS leads use the SaaS buckets above; these are the local and manufacturer buckets):

- **Not showing up at all →** "get found / become the name AI recommends." Lead with GBP + reviews + schema.
- **Showing up but ranked below or tied with a competitor →** "you show up, but you're getting undersold — you're a coin-flip, not the clear #1." Name what the AI credits the competitor for (an award, being "the biggest") and what of theirs is missing from the answer (reviews, differentiators, story). This is the most common case.
- **Already the clear #1 →** do NOT pitch visibility. Pitch **conversion + modernization / defending the crown**: their reputation hands them the customer, but a dated/order-less/thin site then leaks them. Frame it as "stop wasting the customers you've already won" and "hold the spot as newer players modernize."

Two more tailoring rules that override the defaults:

- **Only pitch a full website redesign when the site genuinely warrants it.** Dated GoDaddy/2016-era build with info trapped in PDFs → redesign is honest and strong. Already-modern site → do NOT pitch a rebuild (it reads as a canned upsell and kills trust); lead with GEO / entity optimization + light on-site enhancements instead.
- **Match pain points to the actual gaps you found.** Draw from: no/weak Google reviews vs. walled-garden Facebook reviews, mis-/under-categorized GBP, no schema, reviews not surfaced on-site, entity/name confusion (a brand name that doesn't say what they are), info locked in PDFs/flip-books, no online ordering/reservations, incomplete NAP, socials not linked, no pricing/hours. Pick the two or three that bite hardest — don't list all of them.

## Voice: how the email must read (local leads only)

SaaS and manufacturer emails are v3, word for word; see the top of this file. This section is for local businesses.

This is what Josh cares about most. The email is warm, human, and specific — like a knowledgeable person who noticed something, not a marketer running a sequence.

- **Open with a genuine, specific observation that proves you looked** — usually the AI-query finding, backed by a real fact (their exact review count, an award, their founding year, their #1 ranking). The compliment must be earned and concrete, never generic ("I love your business").
- **Make the status quo / competitor the quiet villain** — name the rival or the gap plainly, but never trash-talk. Reframe their own strength as the reason to act (loss-aversion beats gain: "you're not the name it lands on" hits harder than "you could get more customers").
- **Match the brand's register.** A barbershop gets a looser, punchier voice ("your website's doing you dirty", "what your chair already knows"). A medical clinic gets professional-but-human. A 38-year family restaurant gets warm and legacy-respecting. A gym gets energetic. Read the business and write to it.
- **Keep it ~150–220 words.** Short enough to read in one breath, long enough to land two or three pain points subtly. No jargon dumps, no feature lists, no "I hope this email finds you well."
- **Close with a low-commitment CTA — the free audit.** Josh's preferred close, roughly: *"Want me to run a quick free audit through my system and show you exactly where the gaps are? No pressure — just the rundown."* Adapt the wording to the email's voice.
- **Signature, always:**
  ```
  Josh
  Geongyn — geongyn.com
  ```
  (No phone number.)
- Give a subject line (plus 1–2 alternates) that reads like a human wrote it, not a campaign. Curiosity or a specific observation beats hype.

When in doubt about voice, read `references/email-examples.md` — five real, approved emails across a gym, a rehab clinic, a barbershop, an Italian restaurant, and a 24/7 gym. Mirror their rhythm, not their exact words.

## The deliverable (what to output every time)

Produce all of this, in this order. Josh likes the research rendered as compact tables/snapshots.

1. **Research snapshot** — a two-column table: business, location, contact, owner, socials, reviews, website. Flag standout facts, and mark anything you could not verify as unverified rather than filling the cell with a guess — a wrong review count or a competitor that doesn't exist is the fastest way to lose a lead in the reply.
2. **AI-visibility check** — a plain-language mini-audit table with columns **Item · Finding · Health · Next action**, using 🟢/🟡/🔴 for health. Always cover: are they recommended (picked with a reason) or only mentioned, where they rank, review strength, the key gap, and schema. Finish with a one-line "honest read" that states the angle.
3. **The email.**
   - **SaaS or manufacturer:** the v3 option you picked, with the blanks filled from the scan, plus one line on why that option. No alternate subjects and no signature: the subjects are fixed in v3, and the sender adds the footer.
   - **Local:** a subject and 1–2 alternates, then the full body ready to send, then a short *italic* note on why it works (the hook, the villain, the close).
4. **What to pitch** — the tailored offer stack, ordered, matched to the angle and the site's real state.
5. **Likelihood of success** — a score out of 10 with honest reasoning (competitive set size, their sophistication, budget sensitivity, the strength of the hook, main risk).
6. **Price points** — by lead type (see below). Local: a CAD table with a low-friction entry offer, optional retainer, and any rebuild. SaaS and manufacturer: the value frame first, then the locked tiers with the one you'd lead with marked.
7. **Fixes / logistics notes** — the concrete things they could fix (doubles as proof for the audit) and any contact caveats (e.g. no public email → suggest FB message or a name to address).

## Price points by lead type

### SaaS and manufacturer leads: the locked tiers

**Say the value frame out loud before naming any price.**
- **SaaS:** a won customer is **ACV × lifetime**, never a one-off sale. A US$12k ACV customer kept three years is US$36k. Use the lead's real or published pricing to estimate ACV, and mark it as an estimate.
- **Manufacturer:** one contractor account is worth years of orders. Price on account value, never on unit margin.

**Locked tiers:** Found / Recommended (anchor) / Dominant, each a setup fee plus a monthly fee, USD (CAD + HST for Canadian clients), 6-month minimum, all three shown every time. The numbers live in Geongyn's private pricing sheet (`C:\Users\joshr\geongyn-marketing\runbook\fixed-pricing-2026-10.md`), not in this public repo.

Prices never move to close. A cheaper ask drops a tier. The only discounts are prepayment terms, never a price cut. Very large or multi-entity buyers get a custom quote above Dominant. Full web design is a half-off add-on with any tier.

### Local leads: pricing bands (CAD)

Price so the entry offer never scares a small operator but never gives away value. Always offer the **free audit** as the foot-in-the-door, and tie prices to outcomes the owner feels (enrolments, bookings, orders, memberships) rather than "rankings" or "SEO".

- **Free AI-visibility audit** — $0, the wedge, every time.
- **Small owner-operator** (barbershop, small gym, single-practitioner, small café): entry GEO/visibility build **$1,200–$2,200**; optional monthly **$150–$500/mo**. Keep retainers light — don't oversell.
- **Higher-revenue / multi-staff** (medical/rehab clinic, multi-practitioner, established restaurant): entry GEO build **$1,500–$2,500**; monthly **$500–$900/mo**.
- **Website rebuild (only when warranted)**: **$1,200–$2,200** simple; **$2,500–$4,000** when it includes online ordering/reservations/e-commerce. Anchor on concrete ROI (e.g. direct online ordering that dodges 20–30% third-party app commissions; a rebuilt site that converts the traffic AI already sends).
- Bundling a prepaid entry + few months of retainer into a single "special" is a fair closing lever.

Adjust within these bands based on the business's evident size and budget sensitivity. When Josh says "go leaner" or "go premium", shift accordingly.

## Notes that carry across leads

- Local leads are mostly small-town Ontario (Simcoe / Norfolk County / Tillsonburg). Expect crowded-but-tiny competitive sets, which makes winning the AI recommendation very achievable and worth saying so in the likelihood score.
- SaaS shortlists are national or global, so the competitive set is bigger and better funded. Score likelihood on how winnable the alternatives, vs and fit questions are, not just the head category question.
- Offer a casual LinkedIn DM or Facebook-message variant when the owner is more reachable there than by email (common for owner-operators and businesses with no public email).
- If Josh gives feedback on tone or approach mid-session, apply it to every subsequent lead — and if it's a durable preference, note it in memory.
