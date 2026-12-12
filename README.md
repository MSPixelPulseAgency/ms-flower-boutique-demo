# Bloom by Maryam

Premium React + Vite demo website for a girl-owned Canadian flower boutique, created for MSPixelPulse Agency.

## Business Concept

Bloom by Maryam is a polished demo brand for a Toronto/GTA flower boutique offering online flower delivery, same-day delivery, wedding flowers, event florals, subscriptions, gift boxes, preserved flowers, plants, and floral consultations.

## Demo Admin

- Email: `admin@example.com`
- Password: `demo123`

## Features

- Responsive premium storefront with soft floral branding, pastel gradients, elegant typography, and tasteful animation.
- Shop page with search, filters, sorting, product cards, wishlist buttons, quick view links, and cart actions.
- Product detail pages with size options, delivery date/time, gift message, add-ons, quantity, care notes, guarantee, and delivery info. No reviews, testimonials or ratings are shown: this is a fictional business.
- No-login cart and "Order (demo)" flow with totals, delivery fee, estimated HST calculation and an on-screen order preview. Nothing is sent; the confirmation states that no order was placed.
- Luxury-style navigation with primary Shop, Occasions, Events, and Contact dropdowns plus mobile accordion menus.
- Dedicated landing routes for every major occasion and event service.
- Wedding flowers page with packages, services, gallery-style visuals, and a detailed consultation form.
- Hidden customer/admin demo routes remain available for internal presentation, but the public navigation focuses on ordering, services, delivery, gallery, blog, and contact.
- SEO-ready pages for local GTA flower delivery, wedding florals, subscriptions, occasions, delivery areas, and blog topics.

## Pages

Public pages: Home, Shop, Product Details, Occasions, individual Occasion landing pages, Events & Corporate Flowers, individual Event landing pages, Flower Subscription, Delivery Areas, About, Gallery, Blog, Contact, Privacy Policy, Terms, Cart, Order Inquiry.

Hidden demo routes: Login, Register, Customer Dashboard, Admin Dashboard.

## Order Flow

Bloom by Maryam is a fictional concept website, not a real business.

- Visitors can browse and add products to the cart without an account.
- Every order button leads to the "Order (demo)" form at `/order-inquiry`. It validates in the browser and shows "This is a concept website — no order was placed". It sends nothing anywhere.
- The wedding consultation form is the same kind of local demonstration.
- There are no WhatsApp, phone or email ordering actions. Do not add any.
- Only the Contact page form sends a message. It is labelled as a "website like this" inquiry and goes to the central MSPixelPulse inquiry pipeline (`src/lib/mspInquiry.js`), not to a florist.

## Concept labelling and indexing

- `index.html` shows a slim "Concept website by MSPixelPulse — not a real business" bar on every page. The footer carries one credit link to the case study and one "Request a free website demo" link.
- The site is public but not indexed: `vercel.json` sends `X-Robots-Tag: noindex, follow` on every route and `index.html` has the matching robots meta tag. `public/robots.txt` allows crawling so the noindex can be seen. There is no sitemap.

## Tech Stack

- React
- Vite
- React Router
- Framer Motion
- Lucide React
- CSS

## Run Locally

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

## Deployment

Production deployment is intended for Vercel with:

- Framework: Vite
- Install command: `npm install`
- Build command: `npm run build`
- Output directory: `dist`
- Root directory: `./`

## Demo Safety

All contact details, dashboard data, products, orders, prices, and business details are demo/static placeholders. Do not add real client details unless explicitly provided and authorized.

## Credit

Built as a premium flower business sales demo for MSPixelPulse Agency.

## Website and demo management

- **Live Website:** [https://flower.mspixelpulse.com](https://flower.mspixelpulse.com)
- **Original Vercel URL:** `https://ms-flower-boutique-demo.vercel.app` (redirects to the live website)
- **MSPixelPulse Projects:** [MSPixelPulse Projects](https://mspixelpulse.com/projects)
- **Aurelion Demo Library:** [Private Demo Management — Owner Access Required](https://mahakpatel.com/play/ai?view=demo-library)

The category subdomain is the primary public demo link; the original Vercel address redirects to it (`vercel.json`). The Aurelion link is an owner-only management interface and does not grant access.
