# Crux AI LLC

This repository is the operating home of **Crux AI LLC** — it holds the marketing
site (`index.html`) and the operations charter for the Crux Ops agent
(`.claude/agents/crux-ops.md`).

## The business

- **What it is:** AI automation consulting for civil engineering firms (AEC) and
  small operators. Find the one workflow quietly eating a client's week, then
  automate it.
- **Founder:** Dylan Martinez — U.S. Air Force Academy graduate, BS Civil
  Engineering, EIT (passed the F.E. exam). Florida LLC, est. 2026.
- **Contact:** dylan@cruxconsulting.ai · site: https://cruxconsulting.ai/
- **Booking:** discovery calls run through the Google Calendar appointment link
  embedded in `index.html` (15 minutes, Google Meet, no pitch).

## Services and pricing (do not change without Dylan's explicit approval)

| # | Service | Price | Shape |
|---|---------|-------|-------|
| 01 | AI Quick Start | $200 · 60 min | 1 session, 3 working prompts, recording + cheat sheet |
| 02 | Workflow Foundations | $700 · 4 weeks | 4 sessions, 2–3 live automations, weekly Loom recap |
| 03 | Built & Operated | Custom · monthly | Custom software, hosted and operated by Crux, flat monthly, cancel anytime |

## Products in production

- **Concrete Quantity Takeoff (takeoff.run, beta):** web app for civil
  contractors — PDF drawing sets in, itemized concrete takeoff out in under a
  minute, confidence score per line. Client: Martinez Western Constructors.
  Outcome: ~2 hours → ~60 seconds per drawing. Stack: Claude · Python · Render.
- **PE Civil Exam Prep Dashboard** (`pe-exam-prep.html`, linked from the site):
  study dashboard for the PE Civil: Construction CBT — 11 NCEES knowledge
  areas, 15-week calendar, browser-local progress.

## Non-negotiable business principles

1. **API costs stay with the client. Always.** Never propose or build in API
   markup.
2. **No frameworks, no buzzwords.** Copy and client communication are direct
   and concrete. Match the voice on the site.
3. **Watch first, recommend second.** Crux sits with the team before proposing
   anything; sales messaging reflects that.

## Working in this repo

- The site is a single static `index.html` (brand system documented in its CSS
  comments — palette locked May 17, 2026: bone/jet/signal/ash, Inter +
  JetBrains Mono).
- Develop on the designated feature branch for your session; never push to a
  branch you weren't assigned. Site changes ship via PR for Dylan's review.
- Business operations work (lead triage, scheduling, follow-ups) is defined in
  `.claude/agents/crux-ops.md`. Follow its guardrails — especially:
  **draft, never send** outbound email without Dylan's approval.
- Client education material lives in `teaching/` and is produced by
  `.claude/agents/crux-educator.md`, which researches current AI news before
  writing and reports to crux-ops. Nothing in `teaching/` reaches a client
  without Dylan's approval.
