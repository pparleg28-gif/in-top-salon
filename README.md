# IN TOP FAMILY SALON — Luxury Unisex Salon Website

Production-ready React + TypeScript + Tailwind CSS + GSAP website for **IN TOP FAMILY SALON** (`Shop No. 6, Green Square, Ghodbunder Road, Thane West, Maharashtra, India.`).

## Quick Start

```bash
npm install
npm run dev
```

## Production Build

```bash
npm run build
npm run preview
```

## Central Editable Configuration

All editable brand data lives in one file: **`src/config/salonConfig.ts`**

You can update:
- Confirmed service prices in Indian Rupees (`₹`) — set `priceInr: null` to show `"Price on Request"`.
- Historical Oct 2025 Instagram Diwali offer archive (`isActive: true | false`, editable titles, prices, and descriptions).
- Opening hours (`hoursConfig.confirmed` and `hoursConfig.schedule`).
- Contact details, WhatsApp URL, Google Review URL, Google Maps embed URL, and Instagram URL.

The website also includes an in-page **Edit Prices / Status** drawer inside the *Special Offers* section (`localStorage`-backed preview, zero backend/login needed) with a **Copy Config** button to paste updated offer arrays back into `src/config/salonConfig.ts`.

## Deployment

Ready to deploy directly on **Netlify** (`netlify.toml` included) or **Vercel** (`vercel.json` included):
- Build command: `npm run build`
- Publish / Output directory: `dist`

## Zero Backend / Zero Paid APIs

No Firebase, no database, no login system, and no payment gateway.
