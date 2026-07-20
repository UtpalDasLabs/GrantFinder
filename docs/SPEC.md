# GrantFinder — Product Spec (v1)

*A plain-English record of everything we decided. Written to be readable by a
non-technical founder, and complete enough to brief a lawyer, a teammate, or a
coding agent. This is the source of truth; the master prompt is generated from it.*

Working title: **GrantFinder** (we know it's "not a grant finder" — real name TBD).
Owner: Utpal's separate venture. First user: Cubonic (internal dogfood).

---

## 1. What it is (in one paragraph)

GrantFinder is a real, always-on web app — a **24/7 funding analyst**, not a grant
search box. A company enters its website; the app builds a draft profile from public
info, keeps a living company memory, and produces an **honest, ranked shortlist of real
grants** with the reasons, risks, missing pieces, and confidence behind every verdict.
A background agent keeps working overnight — re-checking official sources, tracking
deadlines, re-scoring — and hands the user a morning briefing. It supports the work all
the way to (but never including) final submission, which always stays a human click.

## 2. Who it's for

- **Positioning / market:** B2B, all businesses looking for grants (broad).
- **First real users:** Cubonic (dogfood), then Utpal's network.
- **Honest note on the wedge:** real grant-data coverage begins with the **German + EU**
  seed set and grows outward. The product is broad by design; coverage is progressive.
- **Multiple roles inside a company** are supported (CEO, CFO, strategy, grant manager,
  BD, R&D, legal, external consultant) — same truth, role-focused views. (Team
  collaboration UI is in scope for "lean core" per the CEO's call.)

## 3. The core flow (what the user experiences)

1. Enter company website + basic details.
2. Agent pulls public info and builds a **draft company profile**.
3. User sees a **"Confirm or fix your profile"** screen (never grants first).
4. Agent asks only for **missing** info — guided questions **and** a checklist (any order).
5. Agent shows a **ranked shortlist of real grants** in a **split view** (list left,
   full detail right).
6. User works grants on a **pipeline board**.
7. The agent keeps learning; company memory compounds over time.

## 4. Ranking & scoring

- Default rank = **balanced score** across: chance to win, funding amount, speed to
  apply, strategic fit. Users can re-sort (amount, deadline, effort, country, solo vs
  partner, status, etc.).
- Show a **score for scanning + plain status labels for trust**, e.g. "Overall readiness
  72/100 · Good, missing finance docs."
- **Different label sets for different things:**
  - Grant fit: Strong / Medium / Weak / Not suitable
  - Company readiness: Ready / Needs info / At risk
  - Documents: Complete / Partial / Missing
  - Eligibility confidence: High / Medium / Low
  - Deadline: On track / Urgent / Missed
  - Application: New / In review / Ready / Applied / Won / Lost

## 5. The eligibility engine — "honest and a little brutal"

**Two layers, deliberately separate:**
- **Rule layer (plain logic, no AI, must never be wrong):** SME size math, ownership /
  linked-enterprise rule, dates, region/country checks.
- **AI layer (fuzzy human work):** reading messy websites, summarizing call manuals,
  explaining verdicts, (later) drafting. **The rules decide eligibility; the AI explains
  and assists. The AI never invents a yes/no.**

**Hard killers → "Not eligible" (with reason + official source):**
- Fails the **SME test** on an SME-only grant. *The Cubonic case:* a company 100% owned by
  a large group (Miltenyi) is usually **not an SME** (the parent's size counts), which
  disqualifies KMU-innovativ, Eurostars' SME track, most of EIC, etc.
- **Wrong country / region.**
- **Call closed / deadline passed.**

**"Eligible with partners":** a required consortium is **not** a dead end — loud call-out,
and the **next action = find partners** (routes into the partner flow, later phase).

**Soft factors (move score + confidence, never kill):** TRL, topic fit, co-financing
capacity, aid ceilings (de minimis).

**Critical safety rule:** a hard "Not eligible" may **only** fire on a **human-confirmed**
decisive fact. Until confirmed it shows *"likely not eligible — confirm X."* This stops a
wrong scraped number from killing a winnable grant.

## 6. The daily agent (a visible teammate)

- Runs a daily round: re-checks tracked grants against official pages (open? deadline
  moved? rules changed?), looks for new grants, re-scores, hunts gaps, prepares strong
  matches, writes the briefing.
- **Rhythm:** works overnight → **one morning briefing**. Calm signals by default
  ("2 deadlines changed · 1 new strong match · waiting on you for 1 thing"), expandable
  into a **live work log** that reads like a teammate. Tone adapts to user level
  (teammate / project-manager / technical).
- **Interaction:** quick commands (Retry, Explain, Skip, Approve, Show source, …) by
  default; full chat when needed.
- **When unsure:** check official sources first, then ask the **smallest possible
  question** ("employee count is 48 or 61?"), not a vague "please review."
- **Autonomy boundary:** acts **provisionally** on most things (drafts, obvious fields,
  re-scoring, moving strong matches to Recommended), clearly marked as provisional
  (label + tint + confirm/revert + audit entry). **Never final-submits.**
- On a **strong match** (lean core): highlight → move to **Recommended** → build the prep
  checklist. (Auto-drafting is deferred.)

## 7. Company memory (the change-propagation engine)

- Every **fact** carries: value, **source**, date, **confidence**, and **which grants it
  affects.** Change one fact → affected verdicts re-score, with a visible trail.
- **Reuse:** known confident facts are reused (marked "reused"), not re-asked — unless
  stale.
- **Staleness:** each fact type has a shelf life (financials ~1yr, headcount ~months,
  ownership rarely, deadlines/rules constantly). On expiry: confidence drops, warning
  shows, reconfirm requested **with full explanation of what changed and what to do**.
- **Source conflict rule:** trust order = **your confirmed facts > official uploaded
  documents > public web**; show both, flag the conflict.
- **Two views:** a plain **Company Memory** page (balanced summary: key facts, missing
  info, proof points, risks) for everyone; a **visual graph** for power users whose job is
  **explaining verdicts** (trace the facts/documents behind a recommendation).
- **Full audit trail / timeline:** what changed, when, who, what the agent did
  automatically, and how it moved scores. Compare old vs new profile / score / draft.
- **Approvals:** routine changes auto-apply; important changes need approval; each company
  picks which, with **role-based defaults** (finance→finance owner, submission→grant
  owner, profile→admin).

## 8. Trust spine (non-negotiable)

Every recommendation shows: **official source · reason for the match · what's missing ·
confidence level · where a human should review.** Never auto-submits. "Decision support,
not a guarantee" stated in the terms.

## 9. Feel & language

- Serious, modern, trustworthy. **Notion-clear, Linear-focused, Airtable-structured —
  simpler than all three.** Clean screens, plain wording, sources/reasons/status
  everywhere, calm visual style.
- **English + German** from the start.
- **Home = "what needs my attention right now"**: urgent deadlines, strong new matches,
  missing docs, blocked applications, partner gaps, my tasks. Plus a visible action bar
  (Find grants, Review recommendations, Update profile, Upload documents, Resolve missing
  items, Continue application, Review partner needs) and the agent-activity signal.

## 10. Multi-company

- **Multi-company from day one:** one user across many companies, one company many users,
  one consultant many client workspaces.
- **Separate workspaces + a cross-company overview** (executive control center: best
  opportunities, readiness by company, missing info, urgent deadlines, total funding
  opportunity).
- If one grant fits several companies: **compare side by side, then recommend the best-fit
  company** (user can override).

## 11. Data, privacy & storage (GDPR posture)

- **Two tiers, driven by the local-vs-always-on reality:**
  - **Free / private tier:** data lives **on the user's device** (browser / a file they
    control) — export, import, delete anytime. *"We never store your data; it's only ever
    sent to the AI provider you chose."* Agent runs **only while the app is open**;
    **in-app notifications only** (no overnight briefing, no email).
  - **Paid / always-on tier:** encrypted data hosted in **our EU cloud** → unlocks the
    **24/7 overnight agent, morning briefing, and email alerts.**
- **Pricing levers (emergent, clean):** pay for **always-on** (EU hosting + overnight
  agent) and/or for **AI** (if you don't bring your own key). See §12.
- **Firm promise:** *your data is never used to train AI, and we keep processing in the EU
  where possible* (no-train settings on with every provider; EU regions where offered).
- **Personal data:** collect public **company** info freely; collect public info on
  **individuals only when directly relevant to a grant** (e.g. an application contact).
- **All email is a paid/always-on feature** (free/local = in-app only).
- **Data location:** EU-only for hosted data.
- **Compliance timing:** **privacy-by-design now** (EU storage, encryption, minimization,
  no-train), formal privacy policy + customer data-processing agreements + sub-processor
  list **added just before the first outside customer.**
- **Sensitive fields** (bank/IBAN, internal financials): optional + encrypted; safe to
  leave blank until ownership/permission is settled.

## 12. Business model

- **BYOK (bring your own key):** company plugs in its own AI key → uses GrantFinder's
  intelligence for free (they pay their AI provider directly, no markup). No key → we
  provide the AI and charge for it.
- **Providers (BYOK) from day one:** Claude (Anthropic), OpenAI, Google.
- **Paid = always-on hosting** and/or **managed AI.** Free = local + BYOK + in-app only.

## 13. Integrations

- **Outbound email** (alerts, summaries, weekly digest) via an EU-friendly delivery
  service. User sets up nothing.
- **Login:** email + **Microsoft** and **Google** SSO (Cubonic is on Microsoft/Outlook).
- **Documents:** **upload only** in v1 (cloud-drive connections later).
- **Calendar:** one-click **add grant deadline to Outlook/Google**.
- **Notifications v1:** email + in-app only. No Slack/Teams/WhatsApp yet.

## 14. First-run experience

- Short **setup wizard**, **3–5 minutes** visible, deeper work continues in background:
  create workspace → website + basics → draft profile → confirm/fix → invite people → land
  in a useful dashboard with urgent items + first recommendations.
- While background work runs: progress view **+** checklist of what's happening **+** a
  live workspace to explore. Provisional results appear and firm up.

## 15. Definition of done (how we know v1 worked)

The Cubonic dogfood succeeds when GrantFinder:
1. **Judges the grants Utpal already knows** the way he would (eligible / not),
2. **Surfaces real grants** he didn't already have, and
3. Hands him **one shortlist he'd genuinely act on** without redoing the analysis.

## 16. Scope

**In v1 (CEO's call — full lean core, both storage modes, broad):** profiling, company
memory + graph, honest eligibility engine, ranked shortlist (split view), pipeline,
visible daily agent + briefing + email/in-app notifications, both storage tiers
(local + EU cloud), BYOK multi-provider, email + MS/Google SSO, calendar add, multi-company
+ cross-company overview, team collaboration, audit trail + approvals, EN/DE.

**Deliberately deferred to later passes:** full application **drafting** to submission,
full **partner/consortium** building tools, **auto-discovery** of brand-new grants at
scale (start with curated German/EU seed + reliable daily monitoring), cloud-drive
document connectors, Slack/Teams/WhatsApp.

## 17. Premortem — the risks we're building against

1. **Data accuracy at scale** (most likely killer) → stay impeccable on a monitored list,
   cite sources, human-confirm decisive facts.
2. **Vitamin not painkiller / low frequency** → retention hook = always-on monitoring +
   deadline tracking + compounding memory.
3. **Build too big to ship / owner can't debug** → master prompt builds in **testable
   layers**; each layer runnable.
4. **Two architectures at once (local + cloud)** → CEO chose both; prompt defines the split
   explicitly, shared core with a storage adapter so it's one codebase, not two.
5. **"Why not just ChatGPT?"** → moat = honest eligibility engine + always-on monitoring +
   memory that compounds, not one-off search.
6. **Founder / ownership trap** → settle in writing (in parallel, CEO's call); sensitive
   fields optional meanwhile.
7. **Legal bite (GDPR / portal ToS / liability)** → privacy-by-design, read-don't-submit
   via browser, "decision support, not a guarantee" terms.

## 18. Technical approach (decided by CTO; founder need not read)

- **Web app:** Next.js (React) + TypeScript, Tailwind + shadcn/ui for the calm
  Notion/Linear/Airtable feel. Deploy on Vercel.
- **Backend / cloud tier:** Supabase (Postgres + Auth + Storage), **EU region**. Auth =
  email magic-link + Microsoft (Azure AD) + Google SSO. Sensitive values encrypted;
  customer API keys encrypted at rest, treated like passwords.
- **Local tier:** browser storage (IndexedDB) with export / import / delete; a **storage
  adapter** lets the same app run local-first or cloud-backed.
- **AI layer:** provider-agnostic interface over Anthropic / OpenAI / Google; BYOK;
  no-train settings on; rules engine is plain code, separate from AI.
- **Reach:** fast fetch + readability for normal pages; **Playwright/Chromium browser
  control as a fallback** for stubborn sources (read + assist-fill only; human submits).
- **Daily agent:** scheduled cloud job (Supabase scheduled function / cron) runs the
  round, writes the briefing, sends email via an EU delivery service.
- **Graph:** relational links in Postgres, visualized with a lightweight graph library,
  purpose = explaining verdicts.
- **Data seed:** load the German/EU grant set (Yusuf's 100-list) as the starting real,
  monitored data.
