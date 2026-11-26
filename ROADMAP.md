# Roadmap

Owner: Eshan Jain. Strategy, evidence and hypotheses are in [VISION.md](VISION.md). Dates are from the plan of 10 October 2026.

Three MVPs, each gated by a release metric. A phase starts only when the previous gate passes. A partial result means recalibrate once or extend four weeks. A fail changes what we build: if H1 fails, fall back to rate-card benchmarks and pilot the shared record on its own.

## MVP 1: the full loop on sample data (Phase 0 and 1, Oct to Dec 2026)

**Built and live** at https://nanoclub-three.vercel.app:

| Job | Feature | Event to log | What can go wrong |
| --- | --- | --- | --- |
| Match | Marketplace of 48 creators with filters and a match score for the chosen campaign | `marketplace_viewed`, `creator_shortlisted` | The score can't see content fit |
| Match | Compare up to 4 side by side; invite one or many at the suggested fee | `creators_compared`, `offer_sent` | Views are volatile; effort and usage aren't priced |
| Match | Applications pipeline: applied, shortlisted, invited, negotiating | `offer_countered`, `offer_accepted` | Offers expire after 7 days |
| Run | Campaigns with plan rate, budget and slots; agreement terms both sides confirm | `campaign_created`, `terms_confirmed` | An open term blocks the deal |
| Run | States from Agreed → Approved → Posted → Paid, a Late flag from day 1, Missed at day 7, board and tasks | `draft_approved`, `late_flagged` | A person sets the states |
| Measure | Post links, views delivered vs paid for, cost per 1,000 per post | `post_link_submitted`, `views_entered` | Reach, saves and shares are private to creators |
| Measure | Reports by campaign and creator size, CSV export, shareable link | `report_viewed` | Sample data until a consented connect |

**Phase 0 (Oct 2026):** fee backtest, and the match and fee-card test with 5 brands.

**Phase 1 (from Nov 2026):** concierge pilot with 5 brands who bring their own creators. The team enters views. Three acquisition channels tested with the same message, 10 brands each: D2C founder communities, creator referrals, and cold outreach to brands tagging nano creators. The channel with the best activation per hour of team time becomes the one to scale.

**Still needed before the pilot:**

- [ ] Two-device shared state, so a brand and a creator see the same deal. The app keeps data in one browser today, so this means real accounts and a shared database. (Was due 31 Oct; check status.)
- [ ] One more brand for the H1 test.
- [ ] Effort and usage lines on the fee card.
- [ ] Event tracking (PostHog events and Vercel Web Analytics) for the events listed above.

**Release gate to MVP 2:** H0 error ≤25%, H1 ≥4 of 5, H2 and H3 pass, at least 15 accepted deals and at least 10 completed or closed.

## MVP 2: real numbers (Phase 2, from Jan 2027)

- Creator-consented Instagram connect for real views, reach and saves
- Alerts and reminders
- Creator profile and invite link
- Match score tuned on real delivery history

**Release gate to MVP 3:** H4, at least 60% of pilot brands start a second campaign within 45 days, and team minutes per collaboration falling.

## MVP 3: money (Phase 3, from Apr 2027, only if H5 passes)

- Payments or escrow with GST invoices
- A verified two-sided track record
- The priced plan live

**Release gate:** H5, at least 3 of 5 brands commit. Track revenue per brand and cost per successful collaboration.

## Funnel

Qualified prospect → match and fee-card test → activated brand → accepted deal → successful collaboration → repeat brand. The pilot sets the baselines.

## Measurement

None of this is wired into the current codebase yet: there is no PostHog, Vercel Analytics or event code in the repo. Adding it is a pilot prerequisite.

- **Vercel Web Analytics:** page journeys, where each participant went and where they stopped.
- **PostHog:** product events named `object_action`, funnels, and session replays with consent.
- **Automated QA:** bots run the journeys and checks on every build (69 cases at the October review, 0 open; the test suite is not in this repo).
- **Check-ins after each task:** four questions, logged as `checkin_submitted`. Never "would you use this?" on its own.

## Upkeep

Keep about 80% of build time on the roadmap and 20% on upkeep. If upkeep goes above 40%, stop new features until it is back under.

Known upkeep today:

- `artifacts/api-server/` and `lib/` are unused template scaffolding. The two-device build either uses them or replaces them; delete whichever path loses.
- `artifacts/mockup-sandbox/` has 3 TypeScript errors and isn't deployed. Fix or remove it.
- The main JavaScript bundle is over 500 kB, slow on mobile data. Split it by page before the pilot.
