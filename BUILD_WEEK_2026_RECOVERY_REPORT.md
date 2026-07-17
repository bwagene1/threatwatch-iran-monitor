# Project Recovery & Build Week 2026 Strategy Report

**Prepared:** July 17, 2026
**Deadline context:** OpenAI Build Week submissions close **July 21, 2026, 5:00 PM PT — 4 days from now.**
**Scope note:** This analysis was performed from a cloud session with access to two GitHub repositories (`bwagene1/threatwatch-iran-monitor` and `bwagene1/threatwatch-ai`), not your full local machine. Anything that lives only on your laptop, Mac Mini, Notion, or Google Drive is outside what could be inspected, and gaps are flagged honestly below rather than guessed at.

---

## 1. Executive Summary

**You already have the winning project. It is ThreatWatch — but not the version you think.**

The recovered code base contains a complete, working, end-to-end AI intelligence pipeline (OSINT collection → LLM brief generation with a strict JSON schema → multi-format export → an automated QC audit agent that can block delivery). It also contains something most hackathon entrants never have: a professionally researched go-to-market blueprint, a skeptical third-party-style critical review, a trust-architecture framework grounded in NIST AI RMF, and a founder story (Army intel analyst → Boeing GSOC → Fortune 100 watch officer) that makes the "Potential Impact" judging criterion almost unfair.

What you do **not** have is a Build Week–eligible submission. The pipeline runs on the Anthropic API (Build Week requires GPT‑5.6 + Codex), it is hardcoded to a single event ("Operation Epic Fury" / Iran), it is a batch cron job rather than an interactive product, and its only UI is a static HTML dashboard.

**Recommendation: Option A — rebuild ThreatWatch as an event-agnostic, multi-agent "AI intelligence cell" on the OpenAI stack, submitted to the Work & Productivity track.** Port the brief schema to GPT‑5.6 structured outputs on day one (your safety net), then add the two things that make it demo like magic: an adversarial QC agent that catches and forces revision of unsupported claims live, and an interactive "task your own watch floor" onboarding. Post Service Success has no recoverable code in the accessible repos and should not be the Build Week entry.

---

## 2. Complete Inventory of Recovered Projects

### Repo 1: `bwagene1/threatwatch-iran-monitor` (public, published June 5, 2026)

The most complete and most recent artifact. A daily OSINT intelligence-brief pipeline:

| Component | File | State |
|---|---|---|
| Orchestrator (fetch → generate → export → QC → deliver) | `pipeline.py` | Working, clean |
| OSINT fetcher, 9+ RSS sources, tiered T1–T4, relevance filter, dedup | `fetch_osint.py` | Working |
| LLM brief generation with strict JSON schema + confidence normalization | `generate_brief.py` | Working (Anthropic API) |
| Source-tier / confidence-capping rules (T4-only → LOW cap; ≥2 T1/T2 → HIGH) | `common.py`, `generate_brief.py` | Working — **this is the crown-jewel IP** |
| QC audit agent — schema, content, source-rule, and file checks; blocks delivery on failure | `qc_agent.py` | Working |
| Exporters: HTML (self-contained), PDF (WeasyPrint), Markdown, DOCX (via Node renderer) | `html_renderer.py` etc. | Working |
| Static web dashboard with brief history | `dashboard/index.html` | Basic |
| Email delivery to client list, QC-failure operator alerts | `pipeline.py` | Working |
| Brief-writer system prompt (analytic tradecraft rules, evidence boxes, fact/judgment separation) | `prompts/brief_writer_system.md` | Strong |

Hardcoded to the Iran conflict (event title, start date Feb 28 2026, keyword lists, scorecard rows). Contains a heuristic no-API fallback that produces templated content.

### Repo 2: `bwagene1/threatwatch-ai` (private, last pushed March 5, 2026)

1. **`_archive/v1_python_monitor/`** — the original ThreatWatch: 24/7 geofenced monitoring (Reddit + RSS), Claude-or-heuristic threat scoring 0–10, **hybrid alert rules engine** (category thresholds + distance gating + urgent override), email alerts/digests, Phoenix Metro demo config. Archived but intact.
2. **`brief-system/`** — Node.js DOCX renderer (954 lines, styled cover page/callouts/tables), the brief JSON schema, sample Iran Day-4 briefs, test scenarios (hurricane, cyberattack, unrest — proof the schema generalizes beyond Iran).
3. **Strategy corpus** — `THREATNAV GO-TO-MARKET BLUEPRINT.md` (~180KB: ICPs, pricing tiers $297–$9,997/mo, competitor map vs. Dataminr/Everbridge/Samdesk, outreach scripts, 7-day pilot playbook, compliance/ethics guardrails), `THREATNAV_CRITICAL_REVIEW.md` (brutal 6.2/10 self-audit with claim-by-claim fact-check), `MISCONCEPTIONS_LEARNED.md` (source-verification rigor).
4. **Academic presentation package** — "Trustworthy AI for OSINT Situational Awareness" (Jan 23, 2026, MS AI-in-Business): 15 slides + 18 min speaker notes; the five-principle trust architecture (source tiers, dedup/clustering, severity×confidence, full citation, human-in-the-loop) with verified NIST/National Academies/OASIS CAP citations.
5. **Context/side artifacts** — `iran_context_doc_DRAFT.md` (March 2026 plain-language Iran briefing), `MACMINI_HANDOFF.md` (confirms the two-venture structure: Post Service Success + ThreatWatch AI), `alzheimers-ai-brief/` (March 2026 research synthesis), `contractor-estimate-tool/` (Next.js lead-gen experiment), `mesa-rental-project/` (personal real estate). The last three are unrelated to Build Week.

### Important negative findings (honest gaps)

- **`vetnav research 01__24_26.docx` is mislabeled.** It contains a second copy of the ThreatNav go-to-market research, not veteran-transition content. **No Post Service Success code, PRD, or prototype exists in either accessible repo.**
- **No competition-submission artifacts were found.** Nothing in either repo documents a prior hackathon entry, what was submitted, or why it advanced. The only "submission" on record is the academic presentation (Canvas, MS program). If ThreatWatch advanced in a prior competition, the evidence lives outside these repos — worth grabbing the deck/feedback off your local machine if it exists, but the plan below does not depend on it.

---

## 3. Reconstructed Timeline

| When | What happened |
|---|---|
| **Jan 2026** | ThreatWatch v1 built (docs mislabel it "January 2025"): geofenced Reddit/RSS monitor with hybrid alert rules, Phoenix Metro demo config, $500 pilot / $1,200-mo pricing model. |
| **Jan 23, 2026** | Academic presentation package completed — the trust architecture is formalized. |
| **~Late Jan 2026** | ThreatNav rebrand exploration: deep-research GTM blueprint + skeptical critical review ("SELLABLE WITH FIXES", 6.2/10, cut scope, sell manual briefs first). |
| **Feb 28, 2026** | Iran conflict begins ("Operation Epic Fury"). Strategy pivots from *place-based monitoring* (Phoenix) to *event-based intelligence product* (daily conflict briefs). |
| **Mar 2–5, 2026** | Sprint: `brief-system` DOCX renderer, brief-writer system prompt, Day-4 Iran briefs, Iran context doc, Mac Mini ops handoff. v1 monitor moved to `_archive/`. Last push to private repo. |
| **Jun 5, 2026** | The Iran pipeline is extracted, cleaned (personal email removed), and published as the standalone public `threatwatch-iran-monitor` — the commercial "ThreatWatch AI" service under Wagener Framework LLC. |
| **Jul 13–21, 2026** | OpenAI Build Week window. **Today is Day 5 of 9.** |

**Evolution in one sentence:** place-based alerting (v1, abandoned) → event-based brief pipeline (v2, shipped) → the Build Week opportunity is the synthesis: an event-agnostic, interactive, multi-agent intelligence platform.

---

## 4. ThreatWatch Assessment (Phase 3)

**Problem it solves:** security teams drown in 8–15 manual sources daily; 80% of flagged items are irrelevant; enterprise tools (Dataminr, Everbridge, Samdesk) cost $15K–$150K/yr. The gap between "free DIY chaos" and enterprise platforms is real and documented in your own GTM research.

**Customer:** mid-market corporate security directors and campus safety leaders — buyers you have personally been (Boeing GSOC, F100 watch floor).

**What genuinely differentiates it (worth keeping at all costs):**
1. **Tiered-source confidence discipline** — claims sourced only from T4 (e.g., IRGC-linked Telegram) are hard-capped at LOW confidence; HIGH requires ≥2 T1/T2 sources. This is real analytic tradecraft encoded in software. No hackathon "news summarizer" will have it.
2. **The QC agent that blocks delivery** — an automated audit (schema, placeholder text, source rules, ≥3 HIGH-confidence claims, file sanity) standing between the model and the customer. This is the "trustworthy AI" story judges are primed for.
3. **Delivery-grade output** — a styled DOCX/PDF an actual CSO would forward to a board, not a chat transcript.
4. **Fact vs. judgment separation, evidence boxes, explicit uncertainty items** — the brief schema itself teaches good tradecraft.

**What never got built:** a real web product (the dashboard is static), interactivity of any kind, multi-event/multi-client generalization (event title, start date, and keywords are constants in `common.py`), the geofenced alerting from v1 (dropped in the pivot), historical memory/trend analysis, and every Layer-2 platform feature in the GTM blueprint.

**Weaknesses that would sink it as-is at Build Week:**
- Built on the **Anthropic API** — ineligible/unaligned; Build Week judges specifically evaluate how you used GPT‑5.6 and Codex.
- **Single hardcoded event**, and a geopolitically raw one. Demoing a live-war brief invites judge discomfort and misinformation scrutiny; a fixed "DAY N since Feb 28" also makes the product look stale by design.
- **Batch cron pipeline, zero interactivity** — reads as automation script, not product ("Design: complete, coherent product experience" is an explicit criterion).
- The **heuristic fallback** generates templated filler ("templated" reads as "fake" in a demo).
- README/positioning still says "calls Claude AI" throughout.

---

## 5. Post Service Success Assessment (Phase 4)

Within the accessible repos: **nothing to reuse, because nothing exists.** It is referenced in `MACMINI_HANDOFF.md` as venture #1 ("veteran transition nav service, free resources") and your email domain confirms it's real, but there is no architecture, no AI workflow, no retrieval system, no document generation, and no interface to recover here. The one file named for it (vetnav docx) is a mislabeled ThreatNav document.

If a PSS codebase exists locally, evaluating it before Sunday costs time you don't have, and its shape (free-resource navigator for a consumer audience) is a worse fit for a 4-day, judged, B2B-friendly build than a working pipeline you can port. **Do not build Build Week around PSS, and do not merge it in** — a veteran-transition + threat-intel hybrid has no coherent user and would dilute both stories. One honorable mention: PSS is *your* origin story; one sentence of it belongs in the demo video's intro, not in the product.

---

## 6. Build Week Fit & Scoring (Phase 5)

Ground truth on the event (verified July 17): submissions due **July 21, 5:00 PM PT**; four tracks with per-track $25K prize pools (including Apps for Your Life, **Work & Productivity**, Developer Tools); must demonstrably use **GPT‑5.6 and Codex**; submission = repo (public or shared with `testing@devpost.com` / `build-week-event@openai.com`), README with setup + sample data + where Codex accelerated the work, **Codex Session ID**, and a **<3-minute public YouTube demo video** with audio explaining GPT‑5.6 and Codex usage. Two-stage judging: pass/fail viability, then equally weighted **Technological Implementation / Design / Potential Impact / Quality of the Idea**.

Scores, 1–10, with the reasoning that produced them:

| Dimension | A: ThreatWatch reborn | B: Post Service Success | C: Merge both | D: Brand-new idea |
|---|---|---|---|---|
| Technical feasibility in remaining time | **9** — schema, prompt, sources, QC logic, renderer all exist; the work is porting + wrapping, not inventing | 4 — nothing recovered; 100% greenfield in 4 days | 3 — two products in the time for one | 6 — feasible only if trivially scoped |
| Originality | **7** — confidence-capped tradecraft + adversarial QC agent is genuinely uncommon; OSINT summarizers per se are not | 4 — veteran-services chatbots are a crowded, wrapper-prone category | 5 — novelty by collision, not design | 5 — unknowable; no evidence a better idea is available |
| Real-world usefulness | **9** — validated pain, priced market, you are the user persona | 7 — real need, but free-resource model | 5 | 4 |
| AI-native workflow quality (as redesigned) | **8** — autonomous collect→draft→audit→revise loop + structured outputs + agentic tasking; not a chat wrapper | 6 — would likely land as RAG-chat wrapper under time pressure | 4 | 5 |
| Demo value | **8** — QC agent catching a bad citation on camera is a *moment*; polished DOCX artifact is a tangible payoff | 5 — form-filling and advice chat demo poorly | 4 | 5 |
| Likelihood of impressing judges | **8** — hits all four criteria; founder-market fit closes "Impact" | 5 | 4 | 4 |
| Future-startup potential | **8** — GTM blueprint, pricing, ICPs, pilot playbook already written | 5 — mission-driven, monetization unclear | 3 | 4 |
| Commercial viability | **7** — critical review's own verdict: "sellable with fixes"; crowded but priced gap is real | 4 | 3 | 4 |
| Engineering scope (fits the window) | **8** — cut list below keeps it inside 4 days | 4 | 2 — scope is the merge's fatal flaw | 5 |
| **Overall chance of winning** | **8** | 4 | 3 | 4 |

## 7. Recommendation (Phase 6)

**Option A. Continue ThreatWatch — as a rebuild, not a resume.** Justification in three lines:

1. **Only A converts existing assets into judged criteria:** working tradecraft code → Technological Implementation; GTM corpus + your bio → Potential Impact; trust architecture → Quality of Idea. B, C, and D all start those from zero with 4 days left.
2. **The critical review already told you the winning shape** — cut scope ruthlessly, lead with the artifact (the brief), prove trust. Build Week judges and skeptical CSOs want the same demo.
3. **The deadline is the decider.** Every hour spent evaluating alternatives is an hour taken from Design polish, which is currently your weakest criterion.

Willingness-to-discard check (per your instruction): this recommendation **does** discard most of the old work's surface — the Anthropic integration, the Iran hardcoding, the cron/email delivery model, the heuristic fallback, the static dashboard, and v1's geofencing. What survives is the schema, the tradecraft rules, the QC concept, the renderer, and the story. That is the right ratio.

---

## 8. Product Redesign (Phase 7) — "ThreatWatch: the AI intelligence cell"

**One-liner:** *ThreatWatch is an autonomous intelligence cell for corporate security teams: tell it what you protect, and a team of AI agents runs the watch floor — collecting open sources, drafting analyst-grade briefs with confidence-capped citations, red-teaming its own work, and refusing to publish anything it can't support.*

**Elevator pitch:** Enterprise threat-intel platforms cost $30K–$150K a year, so most security teams run on browser tabs and gut feel. ThreatWatch gives a 3-person security office what a Fortune 100 GSOC has: a 24/7 intelligence cell. The difference from every AI news summarizer: it's built by an Army intelligence analyst on real tradecraft — sources are tiered T1–T4, confidence is mathematically capped by corroboration, every claim carries citations, and an adversarial QC agent audits each brief and bounces it back for revision before a human ever sees it.

**Why it's not a wrapper:** the user's primary interaction is *tasking*, not chatting. GPT‑5.6 runs a multi-step autonomous workflow (collection plan → fetch → tiering → structured drafting → adversarial audit → revision loop → document generation) with structured outputs at every stage; the chat surface is just the tasking/Q&A layer on top of a real pipeline.

**Core workflows:**
1. **Onboard/task** — user describes what they protect ("3 sites in Phoenix; watch severe weather, civil unrest, cyber") → planner agent proposes a collection plan (sources + tiers + keywords) as editable structured output. *(Replaces `common.py` constants — this is the generalization step.)*
2. **Watch cycle** — collector fetches RSS/web sources; analyst agent drafts the brief against the existing JSON schema via structured outputs.
3. **Adversarial QC** — a second agent audits: unsupported confidence, uncited claims, placeholder text, T4-only claims above LOW. Failures return to the analyst with findings; the revision loop is visible in the UI. *(This is `qc_agent.py` promoted from validator to agent — the demo centerpiece.)*
4. **Deliver** — dashboard brief view + one-click board-ready DOCX/PDF (existing renderer) .
5. **Ask the analyst** — grounded Q&A over the brief + source package; answers inherit the same citation/confidence discipline ("I can't say that at HIGH confidence — only one Tier-2 source supports it").

**Architecture:** Next.js (or FastAPI+React) app → orchestration layer (OpenAI Agents SDK or a hand-rolled loop — hand-rolled is fine and more legible in a repo review) → GPT‑5.6 via Responses API with `json_schema` structured outputs (your `brief_starter.json` is ~90% of the schema already) → Python collectors (port of `fetch_osint.py`, source list config-driven) → SQLite for briefs/runs → existing Node DOCX renderer as a subprocess. All development driven through **Codex** with session IDs logged (a submission requirement, and 50% of the "Technological Implementation" story).

**MVP scope (must ship):** tasking → generalized collection → GPT‑5.6 structured brief → visible QC/revision loop → dashboard → DOCX/PDF export → sample-data demo mode.
**Stretch (only if green by Day 3):** ask-the-analyst Q&A; multi-scenario gallery (hurricane / cyber / unrest — the test fixtures already exist in `brief-system/sources/`); day-over-day change detection.
**Cut entirely:** email/SMTP delivery, clients.json multi-tenancy, cron scheduling, geofenced real-time alerts, heuristic fallback briefs, payments, auth beyond a demo login.

**Judging strategy:** Track = Work & Productivity. Impact = your bio + the priced market gap (30 seconds of the video). Implementation = structured outputs + agent loop + Codex sessions doing the port (narrate one concrete example: "Codex ported the Anthropic pipeline and the confidence-capping rules in one session"). Design = one polished dashboard flow, not five rough ones. Idea = "AI that refuses to publish what it can't cite."

**Demo script (<3 min):**
- 0:00–0:20 — Face on camera: 6 years Army intel, Boeing GSOC. "Security teams without a GSOC run on browser tabs. I gave them an AI intelligence cell." 
- 0:20–0:50 — Task it live: type facilities + concerns → collection plan appears → launch watch cycle.
- 0:50–1:40 — **The moment:** agents run; QC agent flags "HIGH-confidence claim supported only by a Tier-4 Telegram source" → brief goes back → revision appears with capped confidence and added corroboration. Say the line: *"It refuses to publish what it can't support."*
- 1:40–2:20 — Open the finished brief; scroll the evidence boxes; click export; show the board-ready DOCX. Ask the analyst one question, get a cited answer.
- 2:20–3:00 — How it was built: GPT‑5.6 structured outputs + agent loop; Codex screen-capture montage of the port; market slide (Dataminr $30K+ vs. this); close on the vision.

---

## 9. Development Roadmap (Phase 9) — July 17 → 21

| Day | Task | Priority | Complexity | Est. time | Depends on | Risk | Deliverable |
|---|---|---|---|---|---|---|---|
| **Today, Jul 17** | Register on Devpost; create new repo; set up Codex + start logging sessions | P0 | Low | 1h | — | Low | Eligible entry shell |
| Today | Port `generate_brief.py` to GPT‑5.6 Responses API + `json_schema` structured outputs; strip Anthropic refs | P0 | Med | 3–4h | API access | Low — schema exists | **Safety-net milestone: a GPT‑5.6 brief renders end-to-end** |
| Today | Generalize event config: `common.py` constants → per-watch config object (title, keywords, sources, start date) | P0 | Med | 2–3h | — | Low | Event-agnostic pipeline |
| **Jul 18** | QC agent → adversarial loop: audit findings feed a revision pass (max 2 iterations); emit machine-readable findings for the UI | P0 | Med | 3–4h | Day-1 port | Med — cap iterations to control latency/cost | The demo centerpiece |
| Jul 18 | Web app scaffold: tasking form → collection-plan review → run watch cycle → brief view with confidence badges + QC timeline | P0 | High | 5–6h | — | Med — biggest unknown; use Codex hard here | Working product UI |
| **Jul 19** | Wire DOCX/PDF export into UI (existing renderer subprocess); polish brief view | P1 | Low | 2h | UI | Low | Tangible artifact |
| Jul 19 | Demo mode: bundled sample source packages (reuse `brief-system/sources/` hurricane/cyber/unrest fixtures) so judges can run without live feeds; README sample-data requirement | P0 | Low | 2h | pipeline | Low | Judge-runnable repo |
| Jul 19 | Stretch: ask-the-analyst Q&A grounded in brief JSON + sources | P2 | Med | 3h | brief store | Med — cut without guilt | Wow-factor add-on |
| **Jul 20** | Full rehearsal on a **neutral scenario** (severe-weather or unrest fixture — not Iran); fix what breaks | P0 | Med | 3h | everything | Med | Stable demo path |
| Jul 20 | Record + edit <3-min video (script above); upload public YouTube | P0 | Med | 3–4h | rehearsal | Med — timebox edits | Video ✔ |
| Jul 20 | README: setup, sample data, architecture, explicit "how GPT‑5.6 was used / how Codex accelerated" section; collect Codex Session IDs | P0 | Low | 2h | — | Low | Submission compliance |
| **Jul 21 AM** | Submit by ~noon PT (5-hour buffer); verify repo access for the two judge emails if private | P0 | Low | 1h | all | Low | **Submitted** |

Total P0 ≈ 27–31 hours across 4 days — tight but honest, and the Day-1 milestone guarantees you always have *something* submittable.

---

## 10. Brutal Critique (Phase 10)

- **Your incumbent product is ineligible as-is.** The pipeline's entire LLM layer is Anthropic. If any part of the submission looks like a re-badged Claude project (stray `anthropic` imports, `claude-sonnet` env defaults, "calls Claude AI" README lines), judges will notice — this repo is public. Port completely; scrub thoroughly.
- **Do not demo Iran.** A live-war brief invites geopolitical discomfort, misinformation scrutiny, and "is this data real?" doubts you can't resolve in 3 minutes. The hurricane/unrest fixtures make the identical technical point with zero baggage. Keep the Iran deployment as one *sentence* of credibility ("this pipeline shipped daily briefs through a real conflict"), not the demo.
- **Kill the heuristic fallback from the demo path.** Templated filler text ("keeps a cautious posture and emphasizes uncertainty") is indistinguishable from fake AI in a judge's eyes. If the API fails during recording, re-record; don't fall back.
- **The static dashboard is your weakest criterion (Design) and your biggest time sink.** One coherent flow, done well, beats five half-features. If you must choose on Day 3, cut ask-the-analyst before you cut UI polish.
- **Over-engineering risk is the QC loop, ironically.** Cap it at 2 revisions and show the findings; an unbounded agent loop will eat your latency, your API budget, and your recording session.
- **The "DAY N" framing, email delivery, cron, multi-client config, geofenced v1 revival, and DOCX-renderer rewrite are all cut.** Every one of them is real product work and zero of them move a judging criterion this week.
- **Market risk stays real** — your own critical review scored commercial viability honestly (crowded space, Factal/Samdesk funded, solo-operator ceiling). For Build Week this doesn't matter — "credible case for solving a real problem" is the bar and you clear it — but don't over-claim revenue in the video; claim the gap and your fit.
- **Compliance trap:** the video must have audio narration explaining GPT‑5.6 *and* Codex use, the README must say where Codex accelerated work, and you must supply a Codex Session ID. Treat these as P0 features, not paperwork — miss one and Stage-1 pass/fail can end the run before a judge sees the QC agent.
- **What I could not verify:** any prior competition submission/advancement, and anything on your local machines. If prior-competition judge feedback exists locally, skim it for 30 minutes tonight — then close the laptop and build.

---

## 11. Immediate Next Actions (today, in order)

1. Register the entry on Devpost; pick **Work & Productivity**.
2. Create the new repo (suggest: `threatwatch` — drop "iran-monitor" from the product identity), seed it with the ported schema/prompt/source-tier rules.
3. Open Codex and do the Anthropic→GPT‑5.6 port as your first logged session — it's simultaneously the fastest task, the safety-net milestone, and submission evidence.
4. Generalize the event config before you touch UI.
5. Book 2 hours on July 20 for the video and defend that block against all scope creep.

*Report generated from full source review of both repositories, the extracted VetNav/ThreatNav documents, and current Build Week rules as of July 17, 2026.*
