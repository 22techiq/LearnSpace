# LearnSpace by McOwino

A deployable starter implementation for a global learning marketplace. Frontend: static HTML/CSS/JS. Secure API: Vercel Functions. Data service: Google Apps Script + Google Sheets. Payments: IntaSend hosted checkout. AI tutor: OpenAI Responses API.

## Implemented in this source package

- Responsive public landing page, course discovery and course detail.
- Student and instructor registration/login, password hashing (PBKDF2-SHA256), signed expiring API sessions.
- Instructor course draft creation and instructor sales/earnings summary.
- Course purchase orders and subscription orders.
- IntaSend hosted checkout creation. The customer chooses a payment method available on your IntaSend account (including M-Pesa/cards where enabled).
- Webhook challenge validation, server-side IntaSend payment status verification, order amount/currency matching and idempotent settlement.
- Automatic course enrollment only after verified successful payment.
- Developer revenue ledger: course commissions, student subscriptions, instructor subscriptions, processing fee expenses, instructor payable balance and admin revenue reporting.
- Configurable default course commission (0–50%) through protected admin endpoint.
- OpenAI-powered AI tutor endpoint.
- Admin bootstrap helper, audit log and basic payment return status check.
- SEO, canonical, Open Graph, Twitter Card, theme-color and favicon metadata placeholders.

## Revenue model included

Default course commission is **15%** to the platform and **85%** to the instructor, before taxes, refunds, chargebacks and processing fees. An active Instructor Pro subscription reduces the commission to **8%** (or the configured rate if lower). The default rate is configurable in Apps Script Script Properties (`DEFAULT_COMMISSION_RATE`) or through the authenticated admin API. An instructor Pro subscription is recorded as platform revenue; it is not a course commission. Student subscription payments are also recorded as platform revenue. Instructor course shares are recorded as payable liabilities and are **not automatically disbursed**.

This first working billing implementation prices courses and plans in KES; enablement of additional local currencies, FX display and country-specific pricing must be added before positioning it as a fully localized global checkout. IntaSend checkout supports multiple currencies subject to your account and country. The sample plans in this starter use configurable KES amounts in `createOrder()` in `apps-script/Code.gs`:

- `student_plus`: KES 1,200 / 30 days
- `student_pro`: KES 2,400 / 30 days
- `instructor_pro`: KES 2,500 / 30 days

Change these values and the public plan labels before launch. Subscription renewal is currently a manual new checkout cycle; this package does not yet implement automatic recurring billing.

## 1. Create the Google Sheet

1. Create a new Google Spreadsheet, e.g. `LearnSpace Database`.
2. Open **Extensions → Apps Script**.
3. Replace the editor contents with `apps-script/Code.gs`.
4. In **Project Settings → Script Properties**, add:
   - `LS_API_SECRET` = a long random secret (at least 32 random bytes).
   - `SPREADSHEET_ID` = the ID between `/d/` and `/edit` in the spreadsheet URL.
   - `ADMIN_EMAIL` = the email address you will use for the first administrator account.
   - `DEFAULT_COMMISSION_RATE` = `15` (optional; defaults to 15).
5. Run `setupSheets` once from the Apps Script editor and approve permissions.
6. Deploy → New deployment → type **Web app**.
   - Execute as: **Me**.
   - Who has access: **Anyone**.
7. Copy the `/exec` URL. This URL is called only by the Vercel API. The API secret is checked on every request.
8. After deployment, if you change Apps Script code, create a new version and update the deployment.

## 2. Configure IntaSend

1. Create/use an IntaSend account and start with sandbox API keys.
2. Enable the payment methods and currencies you intend to accept in your IntaSend account.
3. In Vercel environment variables set `INTASEND_SECRET_KEY` to your secret key. Keep it server-side only.
4. Set `INTASEND_WEBHOOK_SECRET` to a strong challenge string of your choice.
5. In the IntaSend dashboard, create a webhook with endpoint:
   `https://YOUR-VERCEL-DOMAIN/api/webhooks/intasend`
6. Configure the webhook challenge to exactly match `INTASEND_WEBHOOK_SECRET` and subscribe to `collection_event`.
7. Test successful, pending, failed, duplicate and out-of-order webhook deliveries in sandbox before switching to live keys.

The integration uses the current IntaSend hosted checkout endpoint and checks invoice status server-side before settling an order. A browser redirect is never treated as proof of payment. Consult the current official documentation when configuring account-specific webhook behavior: https://developers.intasend.com/guides/collections/checkout/ and https://developers.intasend.com/guides/webhooks/.

## 3. Configure Vercel

1. Push this folder to a GitHub repository.
2. Import the repository into Vercel. Framework preset: **Other**. Root directory: project root.
3. Add every variable from `.env.example` in Vercel → Project → Settings → Environment Variables:
   - `APP_BASE_URL` = your deployed origin, e.g. `https://learnspace.vercel.app`.
   - `GAS_WEB_APP_URL` = Apps Script `/exec` URL.
   - `LS_API_SECRET` = same value as Apps Script Script Property.
   - `SESSION_SECRET` = a different long random secret.
   - `INTASEND_SECRET_KEY` = IntaSend secret key (server-side invoice status verification).
   - `INTASEND_PUBLISHABLE_KEY` = IntaSend publishable key (hosted checkout creation).
   - `INTASEND_WEBHOOK_SECRET` = webhook challenge string.
   - `OPENAI_API_KEY` = OpenAI API key.
   - `OPENAI_MODEL` = model available to your API account, e.g. `gpt-4.1-mini` (change as needed).
   - `ADMIN_EMAIL` = administrator email.
   - `CORS_ORIGINS` = comma-separated exact production origins.
4. Deploy. When environment variables change, redeploy for the new values to take effect.
5. The site is served from `/public`; Vercel serves the static frontend and `/api/*` serverless routes.

For local development, install the Vercel CLI, run `npm install`, copy `.env.example` to `.env.local`, fill the values, then run `npx vercel dev`.

## 4. Create the first administrator

1. Register through the site using the exact email in `ADMIN_EMAIL`.
2. In Apps Script, run `bootstrapAdmin` once. It promotes that matching account to `admin`.
3. Sign out and sign in again so the API token contains the admin role.
4. The admin revenue API is `GET /api/admin/revenue`.
5. Change commission with an authenticated `POST /api/admin/commission` JSON body, e.g. `{"rate":15}`.

Only run `bootstrapAdmin` yourself from the Apps Script editor. Never expose an unauthenticated public admin-creation endpoint.

## 5. Publish a course

An instructor creates a draft from their dashboard. This starter deliberately does not let instructors publish directly. After review, an administrator can publish it using an authenticated request:

`POST /api/admin/courses/publish`

JSON body: `{"courseId":"COURSE_ID","status":"published"}`.

For a quick test, inspect the `Courses` sheet and use the course `id` value. Admin UI for moderation is a next implementation step.

## 6. Important production notes

This is a functional starter foundation, **not yet a complete audited global LMS or a substitute for legal, tax, payment-provider or security review**. The following modules need to be completed before a public commercial launch:

- Password reset, email verification, MFA, login throttling and centralized rate limiting.
- Student course player, protected video/document delivery, object storage and signed media URLs.
- Quizzes, graded exams, assignments, instructor grading, discussions and certificate issuance/verification.
- Institutional tenant management, organization billing and reporting.
- Instructor KYC, payout profile verification, payout approvals, reconciliation and actual disbursement integration. Current ledger entries only record payable balances.
- Refund/chargeback webhook processing and compensating ledger entries. The schema includes ledger types, but automated refund workflow is not implemented yet.
- Subscription renewal, cancellation, proration and dunning. Current subscription periods are 30-day records and do not auto-renew.
- Instructor custom domains: domain ownership TXT verification, Vercel domain provisioning, tenant routing and abuse controls.
- Upload scanning, content moderation, privacy/terms, tax/VAT handling, localization, accessibility and independent security testing.
- Google Sheets/Apps Script are suitable for a controlled MVP, not a high-throughput global marketplace. Plan migration to PostgreSQL and managed object storage as usage grows.

### Operational security

- Never commit `.env.local`, API keys or secrets.
- Do not put secrets in `public/config.js` or browser JavaScript.
- Use separate sandbox and live IntaSend keys.
- Keep Apps Script web app access at Anyone only because Vercel calls it; the shared secret is mandatory on each request. Rotate the secret if exposed.
- The starter stores PBKDF2 password hashes and salts, not plaintext passwords. Protect spreadsheet access as carefully as account data.
- Set CORS to your exact deployed domains. Do not use `*` for a production deployment.
- Review provider status/settlement details and reconcile against IntaSend records.
- Do not promise a payout date or release instructor funds until KYC, tax, refund reserves and payment reconciliation are complete.

## API overview

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Register student/instructor |
| POST | `/api/auth/login` | Sign in |
| GET | `/api/auth/me` | Current user |
| GET | `/api/courses` | Published courses |
| GET | `/api/courses/:id` | Course details |
| POST | `/api/instructor/courses` | Create draft |
| GET | `/api/instructor/summary` | Instructor earnings summary |
| GET | `/api/enrollments` | Current user's enrollments |
| POST | `/api/payments/checkout` | Create hosted checkout |
| GET | `/api/payments/confirm?orderId=...` | Check payment status |
| POST | `/api/webhooks/intasend` | IntaSend webhook |
| POST | `/api/ai/tutor` | AI tutor |
| GET | `/api/admin/revenue` | Developer revenue report |
| POST | `/api/admin/commission` | Update commission rate |
| POST | `/api/admin/courses/publish` | Publish/unpublish course |

## Before you switch to live payments

Run end-to-end tests for account registration, role restrictions, course draft/review/publish, successful and failed payments, duplicate webhook, mismatched amount/currency, payment-status polling, refund accounting, and admin access. Have an independent developer review the deployment and security configuration.
