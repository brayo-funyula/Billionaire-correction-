# The Billionaire Apartments

Next.js 14 starter for the apartment booking website.

## Included in this updated project
- Eight supplied apartment/hotel listings and room rates.
- Individual property cards and booking selection.
- Automatic nightly/room total calculation.
- Manual M-Pesa Paybill payment instructions: **222111**, account **3137718**.
- M-Pesa transaction-code submission, duplicate-code prevention, and pending-verification status.
- WhatsApp customer support: **+254140545807**.
- Verified-location map search links only for locations marked verified; other locations are clearly flagged for administrator confirmation.
- Supabase schema with RLS enabled and server-side service-role writes.

## Setup
1. Install dependencies with `npm install`.
2. Create a Supabase project.
3. Run `supabase/schema.sql` in the Supabase SQL Editor. It is additive and does not drop existing tables.
4. Copy `.env.example` to `.env.local` and fill in Supabase URL and service-role key. Keep the service-role key server-side only.
5. Run `npm run dev` and test a booking.
6. Add the same environment variables in Vercel and deploy.

## Manual payment verification
Customer booking submissions are saved as `pending_verification`. Submitted M-Pesa codes are stored on the booking record and are unique. An administrator must compare the code and amount against the actual M-Pesa statement/transaction records before changing `payment_status` to `paid` and `booking_status` to `confirmed` in the trusted Supabase dashboard. Never confirm based only on a customer-entered code or screenshot.

## Important configuration still required
- Supabase project and environment variables must be supplied by the site owner.
- Exact addresses for Sunlink Hotel, Jupiter Guest, The Hotel and Park Inn By need owner verification. The full Park Inn property name also needs confirmation.
- Property photographs should be replaced with actual approved property images before advertising.
- IntaSend is not activated; keep manual Paybill active until approval and successful end-to-end testing.
- Configure Cloudflare Turnstile/WAF and production rate limiting at the hosting/edge layer before accepting public traffic. This starter does not claim complete bot or hacker protection by itself.
- No public admin dashboard is exposed. Use Supabase's authenticated dashboard for payment review until a separately authenticated admin portal is implemented.

## Security
RLS is enabled; public database policies are intentionally absent. All database operations in these API routes use the server-only service-role key. Add production CAPTCHA, edge rate limiting, monitoring and backups before launch.
