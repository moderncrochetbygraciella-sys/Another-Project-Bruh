# Modern Crochet by Graciella

A complete handmade crochet shop for the Philippines: storefront, cart, checkout, order tracking,
reviews, owner email alerts and an admin dashboard.

- **Currency:** PHP (₱) · **Language:** English · **Timezone:** Asia/Manila
- **Design:** white and pink boutique look (Fraunces + Inter), mobile-first
- **Ordering UX:** inspired by Amazon, Lazada, Shopee and Temu — see `docs/WIREFRAME.html`

Quick links: [Wireframe](docs/WIREFRAME.html) · [Brand & copy guide](docs/BRAND-COPY.md)

---

## 1. WHAT IS INCLUDED

**Customers**
- Home, shop with search / category filter / sort / pagination, product page
- Product ratings and reviews (5 stars, one per customer, verified-purchase badge, average + breakdown)
- Bag with quantity stepper, free-delivery progress and delivery-fee preview
- Favorites (heart button, header counter, `/wishlist` page)
- Recently viewed products on the product page
- Sticky mobile "Add to bag" bar on the product page
- Sign up, sign in, forgot password (admin-generated reset link), change password
- Account: profile, saved addresses (default address), password
- Checkout: saved or new address, cash on delivery (GCash and bank transfer are off for now; turn them back on in Admin → Settings → Payment methods)
- Order confirmation page, order history, order status timeline, public order tracking by order number + email
- "Buy again" from any past order

**Owner (admin dashboard at `/admin`)**
- Dashboard: sales, orders by stage, 7-day chart, low stock, email failures, password reset requests
- Orders: filter and search, order detail with status update + history, payment status, internal notes
- Email log per order with Retry, and a "Send test email" button
- Products: add / edit / delete, photos up to 5 MB (stored in the database), categories, variations
- Categories, customers (with order history and addresses), reviews (hide / publish / delete)
- Settings: delivery fee, free-delivery threshold, low-stock level, announcement bar, contact info, payment methods on/off, GCash and bank details

**Ordering rules enforced by the server**
- Checkout needs a signed-in account. The guest bag moves into the account after sign-in.
- Prices, delivery fee and total are recalculated on the server. Client-sent prices are ignored.
- Stock is checked and lowered in the same transaction. Overselling is refused.
- A unique checkout key stops duplicate orders from double taps or retries.
- Cancelling an order puts the stock back.
- Status flow: `placed → confirmed → preparing → ready_for_shipment → shipped → delivered`, plus `cancelled`.
- **Owner email on every new order:** subject `NEW ORDER RECEIVED - #<ORDER> | MODERN CROCHET BY GRACIELLA`,
  with the customer's name, email address, phone, delivery address, items and payment details.
- Each email is recorded once per order (no duplicates). Failures are logged with the provider error and can be retried.

---

## 2. TECH STACK

| Part | Choice |
|---|---|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, React Router, TanStack Query |
| Backend | Node + Express (TypeScript, run with `tsx`) |
| Database | PostgreSQL-compatible. Local default: embedded PGlite (`@electric-sql/pglite`) in `.data/pglite`. Production: any PostgreSQL via `DATABASE_URL` |
| Email | Resend (free plan, HTTPS API) |
| Tests | Vitest + Supertest (40 API tests) |

No Supabase or Cloudflare account is needed to run the shop on your computer.

---

## 3. RUN IT ON YOUR COMPUTER

Needs Node.js 20 or newer.

```bash
npm install
npm run dev
```

- Shop: http://localhost:5173
- API: http://localhost:8787 (the web server forwards `/api` to it)

On first start the app creates the local database, applies the migrations, and seeds 9 categories,
the Multi-Colored Crochet Tote Bag (₱450.00, stock 10) and default store settings.

### Owner account

Create the admin account (or promote an existing one):

```bash
npm run create-admin -- --email moderncrochetbygraciella@gmail.com --name Graciella --password "YourPassword1"
```

Then sign in at http://localhost:5173/login and open **Admin** in the header.

- The local development database already has this owner account with the temporary password
  `Graciella2026`. Change it in **Account → Change password**.
- To create the admin automatically the first time the server starts, set `BOOTSTRAP_ADMIN_EMAIL`,
  `BOOTSTRAP_ADMIN_PASSWORD` and `BOOTSTRAP_ADMIN_NAME` in `.env.local` (optional).

---

## 4. EMAIL SETUP (owner order alerts + customer emails)

Email is **off** until a free Resend key is added. Without it, orders still work and the app records
each email as `not_configured`, so nothing is hidden.

1. Sign up at https://resend.com **with `moderncrochetbygraciella@gmail.com`**.
   On the free plan without a domain, Resend can only send to the inbox that owns the Resend account.
2. Go to **API Keys → Create API Key**. Name it `modern-crochet-server`. Permission: **Sending access** only.
3. Create `.env.local` in the project folder (copy `.env.example`) and fill in:

```env
RESEND_API_KEY=re_your_key_here
EMAIL_FROM=Modern Crochet by Graciella <onboarding@resend.dev>
OWNER_EMAIL=moderncrochetbygraciella@gmail.com
```

4. Restart `npm run dev`, then test in either way:
   - **Admin → Emails → Send test email**, or
   - `npm run test-email`

5. Place a test order. The owner inbox receives the order email with the customer's name, email, phone,
   address, items and totals.

### Customer emails (order progress updates) with Gmail

Resend's free plan only sends to the Resend account owner. To email customers when you change an order's
progress (and for confirmation and password-reset emails), connect the shop's Gmail with an App Password:

1. Open your Google Account → **Security**. Turn on **2-Step Verification** if it is off.
2. In **Security**, open **App passwords** (use the search box). Create one named `Modern Crochet Shop`.
3. Copy the 16-letter password and put it in `.env.local` (never in chat):

```env
GMAIL_USER=moderncrochetbygraciella@gmail.com
GMAIL_APP_PASSWORD=your_16_letter_app_password
```

4. Restart `npm run dev`. Now every time you change an order stage in **Admin → Orders** (or on the
   dashboard progress panel), the customer gets an email with the old stage, the new stage and your note.
   Failed sends are logged on the order page with a **Retry** button.

### Admin dashboard PIN

Set `ADMIN_PIN` in `.env.local` (for example `ADMIN_PIN=031326`). After the owner signs in, the
admin dashboard asks for this PIN. The PIN is checked on the server and is needed again after
each sign-out. Leave `ADMIN_PIN` empty to turn the lock off.

Order in which the shop tries services:
- Owner order alerts: Resend → Gmail.
- Customer emails (progress updates, confirmations, password resets): Gmail → Resend.

If every service fails, the email is logged as `failed` with the error, and the Retry button tries
again.

**Honest limits of the free plan**
- Resend free plan: 3,000 emails/month, 100/day per account. A Gmail account can send about 500 emails/day.
- Without Gmail connected, customer emails fall back to Resend, which refuses outside addresses on the
  free plan without a domain (logged as `failed` with the provider message, retryable from Admin → Emails).
- The customer still sees the confirmation page and the order in **My Orders**.
- After buying a domain and verifying it in Resend, change `EMAIL_FROM` to an address on that domain
  and press Retry for failed customer emails. No code change is needed.

---

## 5. SCRIPTS

| Command | What it does |
|---|---|
| `npm run dev` | Start API (8787) and web (5173) together |
| `npm run build` | Build the web app and compile the server |
| `npm start` | Run the production build (serves the website + API from one process, port `PORT`) |
| `npm run typecheck` | Type check frontend and server |
| `npm test` | Run the API test suite |
| `npm run db:migrate` | Apply database migrations only |
| `npm run create-admin -- --email ... --name ... --password ...` | Create or promote the owner account |
| `npm run test-email` | Send a test email to `OWNER_EMAIL` through Resend |

---

## 6. ENVIRONMENT VARIABLES

See `.env.example`. Create `.env.local` for your values. `.env*` is ignored by Git.

| Name | Needed | Notes |
|---|---|---|
| `DATABASE_URL` | Production only | PostgreSQL connection string. Empty = local embedded database |
| `PORT` | No | API port, default `8787` |
| `SITE_URL` | Yes in production | Public address of the shop, used in email links |
| `NODE_ENV` | Production | `production` turns on secure cookies and security headers |
| `RESEND_API_KEY` | For email | Server only. Never put it in frontend code |
| `EMAIL_FROM` | For email | `Modern Crochet by Graciella <onboarding@resend.dev>` until a domain is verified |
| `OWNER_EMAIL` | For email | Where owner order alerts go |
| `ADMIN_PIN` | Recommended | PIN the admin dashboard asks for after sign-in. Empty turns the lock off |
| `BOOTSTRAP_ADMIN_EMAIL` / `_PASSWORD` / `_NAME` | Optional | Create the owner on first start |

---

## 7. TESTS AND WHAT THEY COVER

`npm test` runs 40 API tests against a temporary database. They cover registration, sign-in,
profile, addresses, cart and merge, checkout, server price recalculation, stock decrease,
oversell refusal, duplicate checkout protection, cancellations, admin permissions, product and
image management, categories, customers, reviews and rating math, settings, newsletter, password
reset and order tracking.

The email tests use a mocked Resend endpoint and check that:
- the owner email goes to `OWNER_EMAIL` with subject
  `NEW ORDER RECEIVED - #<ORDER> | MODERN CROCHET BY GRACIELLA`,
  and the HTML includes the customer's name, email, phone, address, product and total;
- the customer copy is created once;
- a provider failure is logged (order is still saved) and Retry sends it exactly once;
- the "Send test email" admin action works and reports missing configuration honestly.

---

## 8. PROJECT MAP

```
src/                 Frontend
  pages/             Store pages (Home, Shop, Product, Cart, Checkout, Orders, Account, ...)
  pages/admin/       Admin dashboard pages
  components/        Header, Footer, ProductCard, AddressForm, OrderTimeline, ui.tsx
  context/           Auth, Cart, Wishlist, Settings, Toast
  lib/               api client, types, format helpers, recently viewed
server/              Express API
  routes/            auth, account, catalog, cart, orders, reviews, admin, misc
  lib/               mail, orders, catalog, security, validation, http helpers
  migrations/        SQL schema + seed data
  scripts/           migrate, create-admin, test-email
  tests/             api.test.ts
public/              Product photos, favicon
docs/                WIREFRAME.html, BRAND-COPY.md, PHASE-1-PLAN.md
```

---

## 9. GOING LIVE (not done yet)

The shop is not deployed. When you are ready:

1. Put the code in a private GitHub repository.
2. Create a free PostgreSQL database (for example Neon or Supabase) and copy its connection string.
3. Host the Node app on any Node host (for example Render, Railway or a small VPS):
   - Build command: `npm install && npm run build`
   - Start command: `npm start`
   - Environment: `DATABASE_URL`, `NODE_ENV=production`, `PORT` (if the host sets it, keep theirs),
     `SITE_URL=https://your-shop-url`, `RESEND_API_KEY`, `EMAIL_FROM`, `OWNER_EMAIL`
4. Run `npm run db:migrate` once with the production `DATABASE_URL`, then create the owner:
   `npm run create-admin -- --email moderncrochetbygraciella@gmail.com --name Graciella --password "..."`
5. Set `SITE_URL` to the real address and test a real order end to end.

The local database in `.data/pglite` is for development only. On a server without `DATABASE_URL`, data
would live on that server's disk and could be lost when the service restarts or redeploys.

---

## 10. DOCUMENTS

- `docs/WIREFRAME.html` — visual wireframe and page/feature plan (open in a browser)
- `docs/BRAND-COPY.md` — audience, brand voice, copy and spelling rules
- `docs/PHASE-1-PLAN.md` and `docs/PHASE-2-SETUP.md` — the first planning notes. They describe the
  original Supabase/Cloudflare idea; this README and the app now use the simpler Node + PostgreSQL setup.
