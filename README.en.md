# Propagplast · Product catalog and estimator

[Español](README.md) · **English** · [简体中文](README.zh-Hans.md)

A promotional products catalog built with Next.js and TypeScript. Explore keychain models, preview a logo on compatible products, calculate a quantity-based estimate, and share the request through WhatsApp.

## Customer journey

Browse `/catalogo` and open a product line or reference. Choose available techniques and extras, then enter the quantity. The estimator previews a breakdown in COP. Quote-only items prompt the customer to request a price from an adviser. The WhatsApp message includes the selections and an estimate when available.

## Run and verify

Install Node.js 20 or later and npm. Copy the environment template, then set `NEXT_PUBLIC_WHATSAPP_NUMBER` to the business number with its country code and digits only.

```sh
npm ci
cp .env.example .env.local
npm run dev
```

Open [localhost:3000](http://localhost:3000/). Before deploying, run the checks and build:

```sh
npm run lint
npm run typecheck
npm test
npm run build
```

Set the same public environment variable on the host. Use `npm start` to serve the production build locally.

## Catalog and pricing model

- `src/data/products.ts` contains references, quantities, imagery, and price tiers. `src/data/product-lines.ts` defines the five product lines, and `src/data/techniques.ts` and `src/data/additionals.ts` hold option data.
- `src/lib/quotation/` validates selections, chooses a price tier, and calculates line items, VAT, and the estimated total. `src/lib/format.ts` formats the values as COP.
- `src/lib/whatsapp/` normalizes the destination and assembles the request. See the Spanish README for the full catalog editing and deployment checklist.
