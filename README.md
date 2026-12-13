# Dineza

QR-code ordering and payment for Swiss restaurants: guests scan the code on their table, order and pay from their phone; the restaurant runs its service from a web dashboard.

Solo project · Mar–Nov 2026 · source code private

1,020 commits by one developer, about half of them co-authored with Claude. The full flow works end to end on the deployed stack, tested with real payments from my own card and TWINT: payments, realtime orders reaching the kitchen, staff accounts and reports. This repository contains no code, only this write-up, a diagram and a few screenshots.

## What it does

**Customer flow**

- Scan the table's QR code, land on the restaurant's menu (French, German, Italian or English), no app or account required.
- Build an order with variants and options, add notes, call a waiter from the table.
- Choose when to pay: up front, at the end of the meal, or settle the whole table's bill at once.
- Pick a tip (preset percentages or a free amount), pay by card or TWINT through Stripe, or ask to pay cash at the table.
- See the table's bill update live, get a receipt by email. Optional customer account for order history, favourites, loyalty points and reservations.

**Restaurant flow**

- Live orders board (new, in preparation, ready, served, paid) and a separate kitchen screen.
- Tables and QR codes, grouped by room or floor, plus a drag-and-drop floor plan showing which tables are occupied.
- Menu editor: categories, items, variants, option groups, images, availability toggles.
- Team: invite servers and managers by link, approve join requests, revoke access. Roles are enforced on the server and in the database.
- Point-of-sale screen to record cash, card-terminal or TWINT payments taken outside the app, and to confirm cash requests from guests.
- Reservations (with an optional card guarantee for no-shows), takeout orders, loyalty offers.
- Reports with period comparison, exportable as CSV, XLSX and PDF.
- Stripe Connect onboarding so each restaurant is paid directly into its own account.

## Try it

The app is still online at [dineza.ch](https://www.dineza.ch). I have abandoned the project as a business; I keep it running to show what I can build.

## Architecture

```mermaid
graph LR
  subgraph Clients
    SPA["React + Vite SPA<br/>customer app + dashboard"]
    MOB["Expo apps<br/>client + staff (early)"]
  end
  SHARED["packages/shared<br/>types, i18n, constants"] -.-> MOB

  subgraph Vercel
    API["Next.js API<br/>116 route handlers<br/>+ scheduled jobs"]
  end

  subgraph Supabase
    PG[("Postgres<br/>RLS on tenant data")]
    AUTH["Auth"]
    RT["Realtime"]
    ST["Storage<br/>menu images"]
  end

  STRIPE["Stripe<br/>Connect, TWINT, Billing"]
  RESEND["Resend<br/>email"]
  SENTRY["Sentry"]
  OPS["Telegram bot<br/>operator alerts"]

  SPA -- "reads under RLS" --> PG
  SPA -- "subscribe" --> RT
  SPA -- "JWT" --> AUTH
  SPA -- "Bearer JWT<br/>money, roles, writes" --> API
  MOB --> PG
  MOB --> API
  API -- "service role" --> PG
  API --> ST
  API -- "PaymentIntents,<br/>Connect accounts" --> STRIPE
  STRIPE -- "signed webhooks" --> API
  API --> RESEND
  API --> SENTRY
  API --> OPS
  RT -. "row changes" .- PG
```

The web app is a single React/Vite SPA that serves both the guest pages and the restaurant dashboard; it is deployed as one Vercel project, and the Next.js API is a second one. The browser talks to Supabase directly with the public key for reads, realtime subscriptions and low-risk edits on the restaurant's own data, and every one of those requests is filtered by row-level security. Anything that involves money, roles, another account or an external provider goes through the API: the route verifies the Supabase JWT, resolves who the caller is and which restaurant they belong to from the database (never from the request body), and only then uses the service-role key. That key bypasses RLS, so the API is the main trust boundary and each route is responsible for its own authorization check. Stripe and scheduled jobs reach the API through signed webhooks and secret-protected cron routes. The Expo apps are early prototypes (about 3.3k and 1.2k lines) that reuse the shared types package; the web app is the product.

## Data model and access control

The 135 migrations create 62 tables. The main groups:

| Domain | Tables (examples) |
|---|---|
| Restaurants | `restaurants`, `restaurant_closures`, `restaurant_order_sequences` |
| Menu | `categories`, `items`, `item_variants`, `option_groups`, `options`, `upsells` |
| Service floor | `tables`, `table_groups`, `table_sessions`, `floor_plan_elements`, `waiter_calls`, `reservations` |
| Orders and money | `orders`, `order_items`, `manual_payments`, `manual_charges`, `stripe_fee_settlements`, `processed_webhook_events` |
| Staff | `restaurant_staff`, `staff_invites` |
| Customers and loyalty | `customers`, `loyalty_points`, `loyalty_rewards`, `offers`, `offer_redemptions`, `favorites`, reviews |
| Operations (server-only) | `audit_logs`, `auth_rate_limits`, `watchdog_incidents`, platform state tables |

How access is split:

- RLS covers all tenant data. A restaurant owner only sees rows of their own restaurant; staff see their restaurant's orders and tables through a membership check; a customer only sees their own profile, orders and points.
- Server-only tables (debts, fee settlements, monitoring, rate limits, platform state) have RLS enabled and no policy at all, so neither the public key nor a stolen user token can read or write them. Only the API, with the service role, touches them.
- Membership checks are `SECURITY DEFINER` SQL functions with a fixed, empty `search_path`, so policies can look up `restaurant_staff` without recursive RLS and without search-path injection.
- Role escalation is server-side only. Clients cannot insert into `restaurant_staff` (the insert policy is `WITH CHECK (false)`); joining a team, approving a member or changing a role goes through API routes that check the caller is the owner or a manager.
- Money columns are protected by triggers. For requests running as `anon` or `authenticated`, a trigger rejects any change to an order's total, tip, payment intent, payout status, loyalty fields or owner. The restaurant's billing and approval columns are guarded the same way, on insert and on update.
- Privileged functions are not callable from the browser. Order creation, loyalty redemption and kitchen claiming have `EXECUTE` revoked from `anon` and `authenticated` and granted to the service role only.

A simplified version of the reservation booking function. Two guests booking the last seats of the same slot at the same moment are serialized by a transaction-scoped advisory lock keyed on (restaurant, date, slot), and capacity is read from the database instead of trusting the caller:

```sql
create or replace function public.book_slot(
  p_restaurant_id uuid, p_date date, p_slot time, p_guests int
) returns json
language plpgsql
security definer
set search_path = ''
as $$
declare
  v_capacity int;
  v_taken    int;
  v_id       uuid;
begin
  -- one lock per (restaurant, date, slot), released at commit
  perform pg_advisory_xact_lock(hashtextextended(
    p_restaurant_id::text || p_date::text || p_slot::text, 0));

  select coalesce((config->>'max_capacity')::int, 9999) into v_capacity
  from public.restaurants where id = p_restaurant_id and active;
  if not found then return json_build_object('error', 'not_found'); end if;

  if p_guests is null or p_guests < 1 then
    return json_build_object('error', 'invalid_guests');
  end if;

  select coalesce(sum(guests), 0) into v_taken
  from public.reservations
  where restaurant_id = p_restaurant_id and date = p_date
    and time_slot = p_slot and status <> 'cancelled';

  if v_taken + p_guests > v_capacity then
    return json_build_object('error', 'slot_full');
  end if;

  insert into public.reservations (restaurant_id, date, time_slot, guests)
  values (p_restaurant_id, p_date, p_slot, p_guests)
  returning id into v_id;
  return json_build_object('id', v_id);
end $$;
```

## Payments

- Prices are recomputed on the server. The client sends item IDs, variant IDs, option IDs and quantities. The API loads prices from the database, checks that each variant and option belongs to its item and that the item belongs to the restaurant and is available, applies offers and loyalty discounts, and ignores any price in the request. Cash orders and "pay the bill" requests go through the same recomputation.
- One PaymentIntent per order, created after the tip is chosen. The order and its items are written in one database function call, so an order never exists without its lines.
- Stripe Connect destination charges. The money goes to the restaurant's connected account; the platform fee is collected as an application fee. The fee is computed server-side from the order subtotal and the tip with separate rules, and includes an estimate of Stripe's processing fee. A settlement step compares the estimate with the real fee once Stripe reports it and returns any over-collection to the restaurant (TWINT is cheaper than cards, so this matters).
- Payment methods per restaurant. Card and TWINT through the Stripe Payment Element, cash handled by staff confirmation. Restaurants pay their own plan through Stripe Billing.
- Idempotency in both directions. The client sends an idempotency key, so a retried checkout returns the existing PaymentIntent instead of creating a second order. Webhooks are verified against the platform and Connect signing secrets, and each event ID is claimed in `processed_webhook_events` before it is handled; if handling fails, the claim is released so Stripe's retry runs again.
- Double payment handling. If two people at a table pay the same bill at the same time, the webhook detects the duplicate and refunds the extra payment. A creation request is refused while another payment on the same orders is still in progress (for example during 3-D Secure).
- Webhooks cover payment success and failure, refunds, disputes (funds withdrawn and reinstated), subscriptions and Connect account changes.

## Realtime, concurrency, reliability

- Realtime. The orders board, kitchen screen, floor plan, tables page and waiter-call alerts subscribe to Postgres changes through Supabase Realtime, filtered by restaurant. On the guest side, the table's bill refreshes the same way when its orders change.
- Concurrency in the database. Reservations use the advisory lock above. Kitchen staff "claim" an order through a function that returns `claimed`, `already_mine` or `taken`, so two cooks never start the same ticket. Per-restaurant ticket numbers come from a sequence table.
- Reconciliation job. Every 5 minutes an external scheduler calls a protected API route that compares what Stripe actually collected with what the database recorded. A payment that succeeded but whose order never reached the kitchen (lost webhook, crash) is repaired; duplicate same-amount payments are refunded; anything ambiguous sends me a Telegram alert instead of acting. Each incident is first claimed in a table with a unique key, so overlapping runs act once.
- Other scheduled jobs. Expiring stale unpaid orders, processing scheduled account deletions, trial expiry, Stripe health checks, a weekly digest.
- Cold starts. Serverless functions and the database connection pool go cold when traffic is low, which made the first QR scan of a service slow. A keep-warm route hit by an external scheduler warms both. A GitHub Actions workflow (`keep-warm.yml`) used to do this every 10 minutes; it consumed more than the free Actions minutes of a private repo and blocked CI, so it is now manual-only and the schedule lives elsewhere.
- Monitoring. Sentry on the API and a Telegram bot that sends me an alert on my phone as soon as a service fails. The bot also takes commands, each protected by a PIN (3 wrong codes lock it for an hour): system status, an emergency switch that pauses online ordering in every restaurant, IP blocking. Also a public status route that reports whether the database answers, and a degraded-service screen in the app when it does not.

## Security

The security work starts from "assume the attacker is already in": for each kind of stolen credential, what can they do and how far can it spread.

- Stolen customer token: sees only that customer's orders and points, cannot grant points or touch money columns.
- Stolen restaurant or staff token: limited to one restaurant by RLS; cannot promote itself, change billing state or approve its own account. Restaurant login adds an emailed one-time code (an app-level check; moving it into Supabase Auth as real 2FA was still open).
- Stolen service-role key: the worst case. The key exists only in the hosting provider's encrypted environment and locally, never in the client bundle or logs. There is a written rotation and incident plan, a global "log everyone out" switch based on a session epoch, and an emergency stop.
- API layer: identity always comes from the verified JWT, never from the body. A token that Supabase rejects is refused immediately, so revocation takes effect at once. Webhooks and cron routes require signatures or secrets. Rate limits on auth, card verification and public notification endpoints, keyed on hashed IP and email.
- Admin panel: separate login with emailed one-time code, httpOnly session cookie, CSRF token on mutating requests, credentialed CORS only for an exact allowlist of origins, and an audit log.
- HTTP headers: HSTS, `X-Frame-Options: DENY`, `nosniff`, strict referrer policy, restrictive permissions policy.
- Review: in October 2026 I audited every API route against this model. The audit found no cross-restaurant data access or amount tampering on the routes I reviewed; a handful of medium and low issues (a status transition that could skip platform approval of a new restaurant, manager-only data readable by a server role, an unverified cash total, missing rate limit on card checks, double charge on concurrent bill payment) were fixed with tests. A few low-risk items were documented and left as product decisions.

## Testing and CI

- 112 test files, over 1,100 test cases (Vitest). 96 files in the API, 16 in the React app.
- API tests cover the payment intent route, webhook idempotency and event handling, fee and settlement calculations, refunds and reversals, the reconciliation job, rate limiting, restaurant and admin authorization, order limits, receipt VAT, loyalty, subscriptions and account deletion. Stripe and Supabase are mocked.
- There is no database in the unit tests, so a few tests read the migration files and check that guards stay consistent (for example, that the insert trigger resets every column the update trigger protects).
- React tests cover the cart, order status logic, payment error mapping, post-login routing, the orders page and the dashboard layout.
- CI (GitHub Actions) runs two jobs on every push to `main` and every pull request: `test-web` (pnpm workspace, Turborepo `test`) and `test-server` (the API, which is its own npm project because it deploys as a separate Vercel project).

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | React 18, Vite, TypeScript, Tailwind, Radix UI, TanStack Query, React Router |
| API | Next.js 16 route handlers on Vercel, `jose` for JWT verification |
| Database | Supabase Postgres (RLS, SQL functions, triggers, pg_cron), Auth, Realtime, Storage |
| Payments | Stripe Payment Element, Connect, TWINT, Billing, webhooks |
| Email, monitoring | Resend, Sentry, Telegram bot for alerts |
| Other services | Google Cloud Translation (menu translation, cached in Postgres), Pexels (stock images) |
| Mobile | Expo / React Native (early prototypes) |
| Tooling | pnpm workspaces, Turborepo, Vitest, GitHub Actions |
| Exports | pdf-lib, ExcelJS, CSV |

## What I learned

- The service-role key moves the security boundary into my own code. RLS protects the browser path, but every API route has to re-check who the caller is. Auditing all routes against one written rule found real issues that RLS alone could not catch.
- Money logic needs a second opinion from reality. Webhooks get lost and users double-click. Idempotency keys, a webhook event table and a reconciliation job that compares Stripe with my database were the fixes that made the numbers trustworthy.
- Concurrency is easier to solve in Postgres than in application code. Advisory locks and claim functions with explicit outcomes were shorter and safer than anything I tried at the API level.
- Free tiers have sharp edges. A 10-minute keep-warm workflow ate the Actions quota and blocked CI. A database job that ran every 5 minutes kept the database from ever idling and filled its disk with write-ahead log files, which caused outages, so I moved the trigger outside the database to an external scheduler. Both taught me to look at what a scheduled job costs, not only what it does.
- Working with AI coding assistants. I used them heavily for implementation. The design decisions (data model, trust boundaries, payment flow) and the review of every change stayed with me; I decided what the tests had to cover and checked that they failed when they should. The audit and the migration-consistency tests exist partly because generated code needs a reviewer who knows where it can go wrong.
- Scope. I built more features than one restaurant needs on day one. The mobile apps in particular were started too early and stayed prototypes.

## Status

The business never launched. The only real payments were my own tests; no customer ever paid through it. I tried to get it running for restaurants, but it was too much for the time I had. I kept building it because it was the best exercise I could find: designing, deploying, securing and updating a real application on my own. The project is now abandoned. I keep the site online and this write-up public to show what I can do.
