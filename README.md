# Remindly Backend

The backend for Remindly, an Android app on Google Play that turns shared content into reminders. It runs as a TypeScript Cloudflare Worker and handles AI extraction with the Gemini API, Firebase authentication, per-tier usage quotas in Firestore, and Google Play subscription billing, with server-side purchase verification and real-time renewal and cancellation webhooks.

**Stack:** TypeScript · Cloudflare Workers · Firebase Auth · Firestore · Gemini API · Google Play Developer API

## Run Locally

**Prerequisites:** Node.js


1. Install dependencies:
   `npm install`
2. For Cloudflare Worker local dev, create `.dev.vars` with your local secrets:
   `GEMINI_API_KEY=...`
   `FIREBASE_SERVICE_ACCOUNT_JSON=...`
   `FIREBASE_PROJECT_ID=...`
   (You can start from `.dev.vars.example`.)
   Note: `.env` is not used by `wrangler dev` for Worker bindings.
3. Run the Worker locally:
   `npm run dev`

Optional UI-only mode:
- Run Worker API in one terminal: `npm run dev`
- Run Vite UI in another terminal: `npx vite`
- The Vite dev server proxies `/v1/*` and `/api/*` to `http://127.0.0.1:8787` by default.

## Cloudflare Workers Deployment

This project is configured to deploy as a Cloudflare Worker with static SPA assets.

1. Install dependencies:
   `npm install`
2. Build the frontend assets:
   `npm run build`
3. Add Worker secrets using Wrangler:
   `npx wrangler secret put GEMINI_API_KEY`
   `npx wrangler secret put FIREBASE_SERVICE_ACCOUNT_JSON`
   `npx wrangler secret put FIREBASE_PROJECT_ID`
   `npx wrangler secret put GOOGLE_PLAY_PACKAGE_NAME`
   `npx wrangler secret put GOOGLE_PLAY_SERVICE_ACCOUNT_JSON` (optional; falls back to `FIREBASE_SERVICE_ACCOUNT_JSON`)
   `npx wrangler secret put RTDN_WEBHOOK_TOKEN`
4. Generate Worker binding types after config changes:
   `npm run types:worker`
5. Start local Worker dev:
   `npm run dev`
6. Deploy:
   `npm run deploy`

Notes:
- Use `.dev.vars` for local Worker-only secrets. It is gitignored.
- `.env` files remain local-only and are gitignored.

Extraction quotas are tracked per authenticated Firebase user in Firestore under `rateLimits/{uid}`. Free allows 10 AI extractions per UTC calendar month and resets at the next month boundary. Pro allows 250 AI extractions per verified Google Play billing period; its quota resets only when a newly verified subscription expiry period is observed, not merely because a renewal notification is retried. During Google Play grace period, Pro access continues but the quota does not refill until renewal is verified. Free image captures have a separate 10-per-calendar-month limit; Pro image captures use the normal 250 extraction allowance. Free text is limited to 10,000 characters and Pro text to 100,000 characters. Uploads are limited to 10 MB for Free and 25 MB for Pro. PDF page selection/extraction is performed by the client in the current Worker architecture; the Worker receives the resulting text and enforces the tier text limit.

Authenticated clients can use `GET /v1/me` (or `/v1/user/profile`) to receive the verified user identity, subscription state, and quota in one response. After purchase verification or an RTDN update, the Worker also attempts to set the Firebase Auth custom claim `{ "tier": "premium" }` or `{ "tier": "free" }`. Firebase custom claims appear only in a newly issued or refreshed ID token, so the client should call `getIdToken(true)` after purchase verification; the backend still uses the Firestore entitlement as its authoritative source.

## Google Play Subscription Verification

The Worker verifies Google Play subscriptions server-to-server and stores the resulting entitlement in Firestore under `users/{uid}/billing/current`. Client-supplied `X-User-Tier` headers are ignored for real (non-playground) tokens; the stored entitlement is the source of truth.

Setup:
1. In Play Console, grant your service account (Firebase's or a dedicated one) API access under **Users and permissions**, with **Financial data** view permission.
2. Set `GOOGLE_PLAY_PACKAGE_NAME` to your Android application ID.
3. Configure a Pub/Sub topic for Real-Time Developer Notifications in Play Console > **Monetization setup**, and create a push subscription pointing to:
   `https://<your-worker-domain>/v1/billing/rtdn`
4. Recommended: enable authenticated push on the subscription (assign an invoker service account and set the audience to your webhook URL), then set `RTDN_EXPECTED_AUDIENCE` to that same URL. The Worker verifies the push request's OIDC token against Google's public JWKS (issuer, audience, signature, expiry) instead of relying on a shared secret. Optionally set `RTDN_EXPECTED_SERVICE_ACCOUNT_EMAIL` to pin the exact invoker identity.
5. If you skip authenticated push, set `RTDN_WEBHOOK_TOKEN` and append `?token=<value>` to the subscription URL as a fallback (weaker: a shared secret, not a verified identity).

Endpoints:
- `POST /v1/billing/verify-purchase` — body `{ "purchaseToken": "...", "productId": "..." }`. Verifies with Google Play, persists the entitlement, and maps the purchase token to the authenticated `uid` (call this right after your app receives a purchase token from the Play Billing Library).
- `GET /v1/billing/entitlement` — returns the caller's stored entitlement (used for cross-device sync).
- `POST /v1/billing/rtdn` — Pub/Sub push endpoint. Looks up the `uid` from the purchase-token mapping, re-verifies with Google Play, and updates the stored entitlement automatically on renewal, cancellation, grace period, hold, or expiry.

## Google Play Referral Program

Remindly includes backend support for an install-referrer program that rewards new users with Google Play subscription promo codes for free trials.

### Data Models & Firestore Collections
- **`referrals`**: Stores unique referral codes (`userId`, `referralCode`, `createdAt`) for invite links (`https://remindly.app/invite?ref=...`).
- **`promoCodes`**: Pool of Google Play subscription promo codes (`code`, `status`: `"available"` | `"assigned"` | `"redeemed"`, `assignedTo`, `assignedAt`, `createdAt`).
- **`users/{uid}/referral/current`**: Per-user tracking document (`referredBy`, `referrerUid`, `promoCodeAssigned`, `status`: `"none"` | `"code_assigned"` | `"redeemed"`, `claimedAt`, `assignedAt`, `redeemedAt`, `updatedAt`).

### Client Endpoints
- `GET /invite?ref=<referralCode>` — Public browser redirect route. Logs the incoming referral code and redirects with HTTP 302 directly to the official Google Play Store listing with the install referrer parameter attached.
- `POST /v1/referral/claim` — Body: `{ "referralCode": "REMINDLY-JOHN12" }`. Associates the authenticated user with the referrer upon install detection. Rejects self-referrals and conflicting secondary claims; idempotent on retries.
- `GET /v1/referral/reward` — Assigns an unused Google Play promo code from the pool to the referred user. Returns `{ success: true, promoCode, redemptionUrl }`. Returns `404` if pool is empty or `400` if already claimed.
- `GET /v1/referral/code` — Fetches or creates the authenticated user's own referral code and invite link.
- `GET /v1/referral/status` — Checks referral tracking state, assigned promo code, and invite link.

### Bulk Promo Code Upload (Admin / Maintenance)
Whenever new subscription promo codes are exported from the Google Play Console each quarter, upload them to the pool using either the CLI script or the admin HTTP endpoint:

**CLI Script:**
```bash
# Upload default ./promo-codes file:
npm run upload-promo-codes

# Or specify a custom CSV/text file:
npm run upload-promo-codes -- ./exports/play_promo_codes_q1.csv
```

**Admin Endpoint:**
```bash
curl -X POST https://<your-worker-domain>/v1/admin/promo-codes/upload \
  -H "X-Analytics-Key: <ANALYTICS_ADMIN_KEY>" \
  -H "Content-Type: application/json" \
  -d '{"codes": ["PROMO1", "PROMO2"]}'
```

The uploader automatically deduplicates codes, skips already-existing codes in Firestore without overwriting assigned/redeemed states, and commits in batches.

## Analytics

Set `ANALYTICS_ADMIN_KEY` as a Worker secret, then query:

```text
GET /v1/analytics/summary?since=2026-09-01T00:00:00.000Z
X-Analytics-Key: <ANALYTICS_ADMIN_KEY>
```

The response includes active Pro users, tracked entitlements, churned and reactivated users, capture totals, unique capture users, common client sources, source types, categories, and daily capture counts. Analytics records contain identifiers and aggregate dimensions only; reminder text and purchase tokens are not copied into analytics collections.

## Production Security

- Normal `/v1/*` API routes require a cryptographically verified Firebase ID token. The token audience and issuer must match `FIREBASE_PROJECT_ID`; client `X-User-Id` and `X-User-Tier` values are not identity or entitlement sources.
- The development token minting route is disabled in deployed configuration through `ALLOW_DEV_AUTH=false` and should only be enabled in local `.dev.vars`.
- AI status, logs, quota reset-all, and analytics are protected by `ANALYTICS_ADMIN_KEY`; keep that key only in a private operator environment.
- RTDN is the only unauthenticated application route and must use Pub/Sub OIDC verification or `RTDN_WEBHOOK_TOKEN`; it fails closed when neither is configured.
- Keep Firebase service-account JSON, Google Play service-account JSON, API keys, webhook secrets, `.env`, `.dev.vars`, certificates, and Firebase CLI state out of Git. Rotate any credential that has been exposed.

