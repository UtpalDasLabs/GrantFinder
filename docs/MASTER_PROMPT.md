# GrantFinder — Master Build Prompt

*Paste everything below the line into your vibe-coding tool (Claude Code, Cursor,
v0, Lovable, etc.). It is self-contained. It tells the coding agent WHAT to build,
the decisions already made, and — importantly — to build in **testable layers** so you
always have something runnable to look at. You do not need to read or write any code;
just paste, then follow the "check after each phase" notes.*

---

You are my senior full-stack engineer. Build a real, production-quality web application
called **GrantFinder**. Work in the numbered phases below; after each phase, make sure the
app **runs and is visibly usable** before moving on, and give me a one-paragraph plain-
English summary of what I can now click. Do not wait until the end to produce something
runnable. Prefer boring, reliable, well-documented technology. Write clean, commented code
and a short README I can follow.

## What GrantFinder is
A 24/7 "funding analyst" web app (NOT a grant search box). A company enters its website;
the app builds a draft profile from public info, keeps a living company memory, and
produces an honest, ranked shortlist of real grants with the reason, risks, missing
pieces, official source, and a confidence level behind every verdict. A background agent
re-checks official sources daily, tracks deadlines, re-scores, and delivers a morning
briefing. It supports the whole workflow up to — but never including — final submission.

## Non-negotiable principles
1. **Rules decide eligibility; AI only explains and assists.** The AI must never invent an
   eligible/not-eligible verdict. Hard eligibility is computed by plain, testable code.
2. **Trust spine on every recommendation:** show official source, reason, what's missing,
   confidence level, and where a human should review.
3. **Never auto-submit.** The agent may prepare and provisionally fill anything, clearly
   marked as provisional (label + subtle tint + confirm/revert + audit entry), but a human
   always clicks final submit/export.
4. **A hard "Not eligible" may only fire on a human-confirmed decisive fact.** Otherwise
   show "likely not eligible — confirm X."
5. **Privacy by design:** EU data storage, encryption for secrets, data minimization, and
   "no training" settings on for all AI providers.

## Recommended stack (use unless you have a clearly better reason)
- Next.js (React) + TypeScript; Tailwind CSS + shadcn/ui for a calm, clean
  Notion/Linear/Airtable-simple look. Deploy target: Vercel.
- Supabase (Postgres + Auth + Storage), **EU region**, for the cloud/always-on tier.
- **Storage adapter pattern** so the same app runs in two modes: (a) **local/private** —
  data in the browser (IndexedDB) with export/import/delete; (b) **cloud/always-on** —
  encrypted data in Supabase. One codebase, one interface, two backends.
- Provider-agnostic **AI interface** over Anthropic, OpenAI, and Google, with **BYOK**
  (bring-your-own-key); keys encrypted at rest, no-train flags on.
- Page reading: fast fetch + readability; **Playwright/Chromium browser-control as a
  fallback** for stubborn/JS/PDF/login sources (read + assist-fill only; never submit).
- Daily agent: a scheduled job (Supabase scheduled function / cron) that runs the round,
  writes the morning briefing, and sends email via an EU-friendly delivery service.
- i18n: English + German from the start.

## Build in these phases (keep each runnable)

**Phase 0 — Skeleton.** App shell, calm design system (serious/modern/trustworthy), light
+ dark, EN/DE toggle, left nav (Home, Grants, Pipeline, Company Memory, Activity,
Settings). Email + Microsoft + Google SSO login. Multi-workspace/multi-company scaffolding.
*Check: I can log in, switch language, and see empty pages.*

**Phase 1 — Company profile from a website.** A setup wizard (feels 3–5 min; heavier work
in background with a progress view + a checklist of what's happening + an explorable live
workspace). Enter website + basics → agent fetches public info (browser-control fallback
for hard sites; company facts freely, individuals only if grant-relevant) → draft profile →
a "Confirm or fix your profile" screen → then asks only missing info via guided questions
AND a checklist. *Check: I enter a real website and get a draft profile I can confirm.*

**Phase 2 — Company memory (the engine).** Store every fact as {value, source, date,
confidence, affected-grants}. Reuse confident facts (mark "reused"); staleness per fact
type (financials ~1yr, headcount ~months, ownership rarely, deadlines/rules constantly) →
on expiry drop confidence, warn, ask to reconfirm with a full explanation. Source-conflict
rule: confirmed > uploaded docs > public web (show both, flag). Company Memory page
(balanced summary: key facts, missing info, proof points, risks) + a visual graph whose job
is **explaining verdicts**. Full audit trail/timeline (what changed, when, who, agent
actions, score impact; compare old vs new). Document upload + reading. *Check: I change a
fact and see what it affects; I upload a doc and facts appear with sources.*

**Phase 3 — Grant data + the eligibility engine.** Seed with a real German/EU grant set
(import from a provided list; structure it as monitored records with official URLs).
Implement the **rule layer** (plain code): SME test (EU: <250 staff AND (≤€50m turnover OR
≤€43m balance) with the **linked/partner-enterprise rule** — a >50% owner's size counts, so
a company 100% owned by a large group is NOT an SME), region/country check, call-open +
deadline check. Hard killers → "Not eligible" with reason + source; **consortium required →
"Eligible with partners" + next action "find partners"**; soft factors (TRL, topic fit,
co-financing, aid ceilings) adjust score + confidence only. Balanced score (chance to win,
amount, speed, strategic fit) + the distinct label sets. **Only human-confirmed decisive
facts may hard-kill.** *Check: run it on the seed list; verdicts match an expert's, with
reasons and sources.*

**Phase 4 — Grants UI.** Split view (list left, full detail right) with re-sort/filter/
group. Detail page order: (1) summary bar — name, amount, deadline, status, best-fit
score; (2) why it matters — match reasons, risks, chance, effort; (3) what's needed —
required docs, missing info, partners?, next action; (4) official route — source link,
apply route, notes. Pipeline board (New, Recommended, Need info, Under review, Ready to
apply, Applying, Applied, Won, Lost, Archived) with sort/filter/hide. On a strong match:
highlight → move to Recommended → build prep checklist (no auto-drafting yet). *Check: I
browse, sort, and move grants through the pipeline.*

**Phase 5 — The visible daily agent.** Scheduled daily round: re-check tracked grants vs
official pages (open? deadline moved? rules changed?), find new grants, re-score, find
gaps, prepare strong matches, write the **morning briefing**. Calm signals by default,
expandable **live work log** (tone adapts: teammate / PM / technical). Quick commands
(Retry, Explain, Skip, Approve, Show source, Continue) + full chat. When unsure: check
sources first, then ask the smallest precise question. Provisional actions clearly marked;
never submit. *Check: trigger a round manually; I get a briefing and can watch the log.*

**Phase 6 — Notifications, tiers, BYOK, home, multi-company.**
- **Home** = "what needs my attention right now" (urgent deadlines, strong new matches,
  missing docs, blocked applications, partner gaps, my tasks) + action bar + agent signal.
- **Two tiers via the storage adapter:** free/local (browser storage, agent runs only when
  app is open, **in-app notifications only**, "we never store your data"); paid/always-on
  (EU cloud, overnight agent, **email alerts + weekly digest**). All email is paid.
- **Instant email** on: new strong match, deadline turned urgent, a grant's rules changed,
  your eligibility flipped. Weekly digest otherwise.
- **BYOK settings:** add Anthropic/OpenAI/Google keys (encrypted); no key → managed/paid.
- **Multi-company:** separate workspaces + a cross-company overview (best opportunities,
  readiness by company, missing info, urgent deadlines, total funding opportunity); a grant
  fitting several companies → compare then recommend best fit (overridable).
- **Collaboration:** tasks, comments, document requests, owners, approvals (role-based
  defaults; each company chooses what needs approval); calendar "add deadline to
  Outlook/Google". *Check: end-to-end — profile → shortlist → pipeline → briefing → alert.*

## Acceptance test (the definition of done)
Using a real company (Cubonic) and the seeded German/EU grants, GrantFinder must:
1. sort grants the company already knows into eligible/not the way an expert would, with
   reasons + sources;
2. surface real grants the user didn't already have; and
3. produce one shortlist a user would genuinely act on — without redoing the analysis.
Demonstrate the SME/ownership case explicitly: show a popular SME-only grant correctly
marked "likely not eligible — confirm ownership," then hard "Not eligible (SME rule:
100% owned by a large group)" once ownership is confirmed.

## Deferred (do NOT build in this pass)
Full application drafting to submission; full partner/consortium building; automatic
discovery of brand-new grants at scale; cloud-drive document connectors; Slack/Teams/
WhatsApp. Design the code so these slot in later without a rewrite.

## Legal/UX guardrails to bake in
"Decision support, not a guarantee" language; sensitive fields (bank/IBAN, internal
financials) optional + encrypted; browser control reads and assists filling but never
submits; every AI provider set to not train on user data.

*End of master prompt.*
