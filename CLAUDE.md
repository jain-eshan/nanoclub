# nano.club

Notes for Claude Code working on this repo. README.md is the public project doc; PRODUCT.md holds users, brand and design principles; VISION.md holds strategy, the North Star and hypothesis status; ROADMAP.md holds the phased plan. Check ROADMAP.md before building a feature: if it isn't there, ask Eshan before building it.

nano.club is a creator marketplace and campaign tracker for D2C brands in India, owned and built by Eshan Jain. Code: https://github.com/jain-eshan/nanoclub. Live: https://nanoclub-three.vercel.app. All rights reserved (see LICENSE).

It is a front-end prototype today. All numbers are sample data.

## Run & operate

- `pnpm install`, then `pnpm --filter @workspace/campaign-desk run dev` (http://localhost:5173; set `PORT` to change it)
- `pnpm --filter @workspace/campaign-desk run typecheck`: check the app's TypeScript
- `pnpm --filter @workspace/campaign-desk run build`: production build into `artifacts/campaign-desk/dist/public`
- Production runs on Vercel and deploys on every push to `main`. The Vercel Root Directory is `artifacts/campaign-desk`; build settings are in `artifacts/campaign-desk/vercel.json`.
- `pnpm-workspace.yaml` blocks installing any package version published less than a day ago. Keep that setting.

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- App: React 19, Vite 7, Tailwind CSS 4, wouter, Recharts 2, Radix UI, Lucide icons
- Persistence: browser local storage; there is no backend yet

## Where things live

- `artifacts/campaign-desk/`: the web app (older folder name, kept because Vercel builds from this path)
- `artifacts/campaign-desk/src/domain/`: seed data, types and every metric calculation
- `artifacts/mockup-sandbox/`: design mockups, not deployed
- `artifacts/api-server/`, `lib/`: API and database scaffolding from the original template. The app does not use them.

## Architecture decisions

- Keep this prototype client-only with local seeded data and browser persistence.
  **Why:** The first prototype needs no authentication, database, API keys or third-party services.
- Publication, invoice, and payment fields are team-entered status tracking, not externally verified facts or payment processing.
  **Why:** The prototype tests end-to-end coordination, not financial infrastructure.
- Performance numbers are generated sample data (see `src/domain/performance.ts`). Metrics are always derived from posts and snapshots through that file, never computed in screens.
  **Why:** One definition of each number keeps every screen consistent, and the prototype must not imply live or externally measured results.

## Product

Brands find creators, run campaigns, and see per post what each creator delivered against the views the brand paid for. Creators have their own view (Brand / Creator switch in the sidebar).

Logged out, the app shows a landing page with two demo logins (Brand: Meera Nair, Creator: Ananya Rao). There is no real sign-in. The account menu has a demo-only switch between the two views, and Log out.

Core surfaces: Home, Campaigns (programmes), Marketplace (directory, profiles, compare), Collaborations (one creator on one campaign, with agreement, tasks and closeout), the campaign performance grid, Reports, and the Creator view (opportunities, my work, profile).

## Product rules

- Everything is sample data. The prototype ribbon says so and the UI must never imply live collection from Instagram or Shopify.
- Reach, saves and shares are private to creators: show them as locked until a creator screenshot, a creator-connected account, or the brand's connected account (Collab posts) supplies them. Always show the source of a number.
- Connect dialogs (Instagram, Shopify) are mocks.
- UI copy is plain, with no em dashes. Prices use Indian formats (₹, K, L).
- The performance grid is a dense table by design. Other screens stay card-based.

## Gotchas

- Local data is specific to a browser; this is not shared team storage.
- Never imply notifications, payments, invoices, or external verification actually occur.
- Recharts 2 with React 19: pass axes, grids, legends and tooltips as direct chart children or an array, never inside a React fragment. Recharts' bundled react-is 18 doesn't recognise React 19 fragments, so the chart draws its data but silently drops whatever is in the fragment. Check that axes and legends render whenever you build or extract a chart.
