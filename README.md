# TiresDash — Client

Next.js frontend for TiresDash — a tire and wheel services platform covering appointment booking, catalog browsing, fleet-oriented flows, deals, and content surfaces. Built to work with the TiresDash API.

| | |
| --- | --- |
| **Live demo** | [tiresdash-client.vercel.app](https://tiresdash-client.vercel.app) |
| **Case study** | [WordPress → Next.js migration](https://shafinsadnan.com/case-studies/tiresdash-wordpress-to-nextjs-migration) |
| **API repo** | [tiresdash-app-server](https://github.com/shshafin/tiresdash-app-server) |
| **Portfolio** | [shafinsadnan.com](https://shafinsadnan.com) |

---

## What this repo is

The custom client application for TiresDash after moving away from a WordPress-shaped delivery toward a Next.js product UI.

It supports consumer browsing and booking-oriented flows plus fleet-facing paths, with payments wired through Stripe/PayPal client libraries. For delivery narrative and scope, use the case study — this README describes the codebase, not invented revenue metrics.

## What’s in the product UI

- Appointment booking flows
- Product / tire catalog browsing with filtering
- Cart and checkout-oriented screens
- Fleet and vehicle-profile related experiences
- Deals and promotional surfaces
- Blog / content sections
- Theme-aware UI (HeroUI + Tailwind)

## Tech stack

- **Next.js** + **TypeScript**
- **Tailwind CSS** + HeroUI
- **TanStack Query** + Axios
- Stripe and PayPal client SDKs
- Framer Motion for interaction polish

## Run locally

```bash
git clone https://github.com/shshafin/tiresdash-client.git
cd tiresdash-client
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

Configure env against a running [tiresdash-app-server](https://github.com/shshafin/tiresdash-app-server). Keep secrets out of git.

```bash
npm run build
npm start
```

## Related proof

- Case study: https://shafinsadnan.com/case-studies/tiresdash-wordpress-to-nextjs-migration
- API server: https://github.com/shshafin/tiresdash-app-server
- Live demo: https://tiresdash-client.vercel.app
