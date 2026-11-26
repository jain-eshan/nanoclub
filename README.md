# nano.club

Small creators. Real numbers.

nano.club is a creator marketplace and campaign tracker for D2C brands in India. Brands find nano and micro creators, run campaigns, and see per post what each creator delivered against the views the brand paid for. Creators get their own view to find brand work, agree a fee, submit posts and follow their payments.

**Live:** https://nanoclub-three.vercel.app

Designed and built by Eshan Jain.

## Status

This is a front-end prototype. Every number in it is sample data, saved in your browser's local storage. There is no real sign-in, and nothing is sent anywhere: the Instagram and Shopify connect dialogs, invoices and payments are mocks. The app says so on screen.

## Try it

Open the live link and pick one of the two demo logins on the landing page:

- **Meera Nair**, a brand marketing lead
- **Ananya Rao**, a creator

The account menu switches between the two views.

## What's in it

Brand view:

- Home: what needs attention this week
- Campaigns: programmes, their creators and timelines
- Marketplace: creator directory, profiles and side-by-side compare
- Collaborations: one creator on one campaign, with agreement, tasks and closeout
- Performance grid: paid views against delivered views, post by post, with the source of every number
- Reports: compare campaigns, delivery and cost per 1,000 views by creator size, and share a report by link

Creator view: open opportunities, current work and a profile.

## Docs

- [VISION.md](VISION.md): vision, research from 25 interviews, North Star, hypotheses and their status, pricing test
- [ROADMAP.md](ROADMAP.md): the three MVPs, what each needs and the gate before the next
- [PRODUCT.md](PRODUCT.md): users, brand voice and design principles
- [CLAUDE.md](CLAUDE.md): working notes for Claude Code, which maintains the code

## Run it locally

You need Node.js 24 and pnpm 10.

```bash
pnpm install
```

```bash
pnpm --filter @workspace/campaign-desk run dev
```

The app opens on http://localhost:5173. Set `PORT` to use another port.

To check types across the whole workspace:

```bash
pnpm run typecheck
```

## Deployment

The site is hosted on Vercel and deploys on every push to `main`.

- The Vercel project's Root Directory is `artifacts/campaign-desk`.
- Build settings live in [artifacts/campaign-desk/vercel.json](artifacts/campaign-desk/vercel.json): Vite builds into `dist/public`, and every path falls back to `index.html` so links like `/campaigns` work when opened directly.
- No environment variables are needed.

## Project layout

| Path | What it is |
| --- | --- |
| `artifacts/campaign-desk/` | The nano.club web app. The folder keeps an older working name because Vercel builds from this path. |
| `artifacts/campaign-desk/src/domain/` | Sample data and the single place every metric is calculated |
| `artifacts/mockup-sandbox/` | Design mockups used while exploring layouts. Not deployed. |
| `artifacts/api-server/`, `lib/` | API and database scaffolding from the project template. The app doesn't use them. |
| `PRODUCT.md` | Users, brand personality and design principles |

## Stack

React 19, Vite 7, Tailwind CSS 4, TypeScript 5.9, wouter for routing, Recharts for charts, Radix UI primitives, pnpm workspaces.

## License

Copyright © 2026 Eshan Jain. All rights reserved. See [LICENSE](LICENSE).
