# Maheshwari Direct — The Taste of Kaziranga

**A hyperlocal ordering experience and store-staff delivery dashboard for Maheshwari Sweets.**

<p align="center">
  <a href="https://maheshwarisweets.vercel.app/"><strong>🌐 Live Demo</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Sheetal-cell/Maheshwari_Sweets"><strong>Source Code</strong></a>
</p>

Maheshwari Direct is a single-page web prototype that explores how a traditional mithai business can build stronger everyday customer relationships through direct digital ordering and store-managed neighbourhood delivery. It brings a customer storefront and an internal staff dispatch portal into one lightweight experience.

The concept focuses on **everyday consumption, smaller affordable portions, local discovery and direct hyperlocal fulfilment**—while respecting the brand's traditional recipes and freshness practices.

## 🌐 Live Website

**[https://maheshwarisweets.vercel.app/](https://maheshwarisweets.vercel.app/)**

- **[Open Packaging Studio](https://maheshwarisweets.vercel.app/packaging.html)** — explore and customise Maheshwari Sweets packaging concepts, box formats, materials, finishes, motifs and inserts. Export a design preview as PNG or its configuration as JSON.

Open the deployed prototype to explore the storefront, build a custom mithai box, place a demo order and process it through the staff dashboard.

## ✨ Key Features

### 1. Customer Storefront
- Editorial, heritage-inspired interface with a warm ivory, forest green, saffron and terracotta palette.
- Store selector for Guwahati – Paltan Bazar, Tezpur – Main Road and Kaziranga – Kohora.
- Golden Hour fresh-drop section with a live countdown, discounted same-day milk sweets and interactive remaining tray counts.
- Filterable product catalog:
  - All
  - Everyday Mini-Packs
  - 4 PM Chai & Office
  - Discover Kaziranga
- Product cards with custom inline SVG sweet illustrations, prices, descriptions and add-to-bag actions.
- QR Story / Stamp previews with product origin and craft notes.

### 2. Build-your-box Configurator
- Choose a 4-piece, 8-piece or 12-piece assortment.
- Select a sleeve: Everyday Desk-Drop, Celebration or Kaziranga Heritage.
- Add and remove individual sweets from visual box slots.
- Create a personalised QR video-greeting note with sender, recipient and a 15-second message prompt.
- Add the completed custom box directly to the shopping bag.

### 3. Cart & Demo Checkout
- Slide-out shopping bag with item quantities and live subtotal calculations.
- Hyperlocal delivery options: Express 45-min Staff Run, Scheduled Evening Slot and Sunday Neighbourhood Slot.
- Customer name, phone number and delivery-address validation.
- Place an order and immediately pass it into the staff portal's live in-browser order state.

### 4. Store Staff Delivery Portal
- Shift KPIs for active orders, batch clearance, dispatch readiness and OTP-verified deliveries.
- Pre-seeded sample orders so the dashboard is populated on first visit.
- Packing queue with customer details, item breakdown, delivery zone, delivery slot and batch freshness information.
- Order status flow: **Packing → Ready → Out for Delivery → Delivered**.
- Neighbourhood route grouping for nearby stops within an indicative 3–5 km delivery radius.
- Four-digit delivery OTP verification to complete an order and update shift metrics.

## 🧭 Experience & Operating Principles

- **Heritage first:** the concept does not depend on changing traditional recipes.
- **Freshness awareness:** milk-based sweets are presented with a 3–5 day freshness-window reminder; actual shelf life and handling must follow the store's product-specific food-safety procedures.
- **Hyperlocal fulfilment:** staff-managed delivery is designed around a neighbourhood-scale 3–5 km radius.
- **Everyday occasions:** micro-portions, chai-time packs and office-sharing assortments make mithai easier to enjoy beyond festivals.
- **Kaziranga discovery:** story cards and heritage sleeves provide space to communicate regional connections and craft notes without making unverified sourcing claims.
- **Direct customer relationship:** the concept explores an owned ordering channel rather than relying exclusively on third-party food-delivery platforms.

## 🛠️ Technology

- **HTML5** — page structure
- **CSS3** — responsive layouts, styling, transitions and mobile experience
- **Vanilla JavaScript** — catalog filters, cart calculations, countdown, box configurator, checkout validation and staff workflow
- **Inline SVG** — custom sweet illustrations
- **Google Fonts** — Cormorant Garamond and Plus Jakarta Sans
- **Vercel** — live prototype deployment

## 🚀 Run Locally

This is a self-contained single-file prototype. No framework, package installation, build command or backend is required.

1. Clone the repository:

   ```bash
   git clone https://github.com/Sheetal-cell/Maheshwari_Sweets.git
   cd Maheshwari_Sweets
   ```

2. Open `index.html` directly in a browser.

   Alternatively, start a simple local server:

   ```bash
   python -m http.server 8000
   ```

   Then visit [http://localhost:8000](http://localhost:8000).

## 🧪 Demo Notes & Current Scope

This repository currently contains a **front-end prototype**, intended to demonstrate the customer journey and store operations workflow.

- Cart, inventory counts, sample orders, OTPs and status changes run in browser memory.
- Newly placed orders are visible in the staff portal during the same browser session.
- The QR greeting and story visuals are illustrative previews, not production-generated QR destinations.
- Checkout does not process payments or send SMS/WhatsApp notifications.
- There is no production database, customer authentication, persistent inventory synchronisation, live GPS tracking or multi-device staff sync.
- Product names, prices, availability and sample orders are illustrative and should be verified with the business before a real launch.

A production implementation would require secure APIs, persistent order and inventory storage, staff authentication and role-based access, payment integration, notification services, real QR destinations and operational delivery controls.

## 📁 Project Structure

```text
Maheshwari_Sweets/
├── index.html     # Complete single-file application
└── README.md      # Project overview and documentation
```

## 🔮 Potential Next Steps

1. Connect the storefront and staff portal to a shared backend and database.
2. Add store-wise live inventory and batch-level freshness tracking.
3. Introduce customer accounts, order history and a persistent loyalty passport.
4. Integrate secure payment and order confirmation notifications.
5. Add staff login, rider assignment, route optimisation and delivery tracking.
6. Generate unique QR links for product stories and customer video greetings.
7. Add operational analytics for repeat purchases, everyday order frequency, delivery performance and batch wastage.

---

<p align="center">
  <strong>Maheshwari Sweets · The Taste of Kaziranga</strong><br>
  <sub>Tradition for every day. Delivered around the neighbourhood.</sub>
</p>
