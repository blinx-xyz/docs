# Blinx Merchant Dashboard

The merchant dashboard is the merchant-facing area of the Blinx admin dashboard. It lets a seller collect payments, send payouts, follow money movement, manage their vault, and configure integrations — all scoped to the seller's own tenant.

### Who this is for

A **seller** is a merchant-tier user tied to a single **tenant** (your organisation). After signing in, every page you see and every request the dashboard makes is limited to your tenant's data. You do not see other tenants or platform-wide administration.

### Signing in

Access is passwordless, via a one-time code sent to your email:

1. Enter your email address.
2. Blinx emails you a one-time verification code (OTP).
3. Enter the code to sign in.

Your session stays active across page reloads and refreshes automatically. Use **Sign out** from the account menu (top-right) to end the session.

### Signing up (sandbox)

In the sandbox you can open a tenant of your own. Sign-up is a backend call for now; the dashboard has no sign-up page yet.

* `POST /auth/signup`, made with your wallet (Thirdweb) token and a body `{"tenantName": "..."}` (1 to 100 characters), creates a new tenant **in preview**, makes you its **tenant admin** and signs you in: the `201` answer carries the same tokens as a sign-in, plus `access` (see below).
* At most 5 sign-up attempts an hour are accepted from one IP address; past that the answer is `429`.
* No vault, Bridge customer or API key is created. The first time you click **Rotate secret**, it issues your API key and secret together.
* A wallet that already has an account gets `409 AUTH_409_ALREADY_REGISTERED` and signs in instead.
* A wallet whose preview tenant was removed after 30 days without activity (see below) can sign up again.
* Production has no sign-up: the call answers `404`.

### Preview and live tenants (sandbox)

A tenant created in the sandbox, by sign-up or by Blinx, starts in **preview**. Tenants that come from production are **live**.

* **`access`.** The sign-in answer and `GET /api/dashboard/tenant` carry `access: {mode, verificationRequired}` in the sandbox: `mode` is `preview` or `live`, and `verificationRequired` says whether KYB, KYC and ToS apply (`false` on the sandbox service). Production omits `access`.
* **Preview transfers.** Reads, quotes and contacts work as for a live tenant, but payment links, sends and receives are stored as **preview transfers** and never executed: a payment link's payer link leads nowhere (the payer page finds no payment), a receive has no bank details, a send stays `created`, and no webhook is sent. In the sandbox every transfer read carries `preview` (`true` for a preview transfer, `false` otherwise) as its last field, and the payments CSV has a last `preview` column. Production omits `preview`.
* **Contact verification** is limited to 30 an hour per preview tenant; past that the answer is `429 SYS_429_RATE_LIMITED`.
* **No vault yet.** A preview tenant has no vault, so the vault pages answer empty states (no assets, no deposit instructions, no deposits, no vault transfers), never an error. A vault transfer, or emailing a payment link to the payer, is refused `409 TEN_409_PREVIEW`.
* **Going live.** Blinx promotes the tenant with `POST /api/dashboard/tenants/:id/live`, a Blinx platform-admin action that tenant users cannot call. It deletes the preview transfers, then provisions the vault, the sandbox vault and the Bridge customer; from then on everything runs.
* **Cleanup.** A preview tenant with no activity for 30 days (no transfer, and no sign-in or session refresh by any of its users) is removed together with its users.

### The workspace

Every page sits inside the same frame:

* **Sidebar** (left) — the main navigation, with a utility group pinned at the bottom.
* **Header** (top) — a menu toggle, your **tenant name**, a **SANDBOX** badge when you're in the sandbox environment, and your account menu (with **Sign out**) on the right.

The sidebar groups the pages like this:

| Section | Page | Route | What it's for |
|---|---|---|---|
| Main | **Overview** | `/tenant/overview` | Available funds, 7-day money movement, and the items that need attention |
| Main | **Payments** | `/tenant/payments` | One list of every incoming payment and outgoing payout |
| Main | **Vault** | `/tenant/vault` | Vault assets, balances, and vault-transfer history |
| Main | **Contacts** | `/tenant/payers` | Reusable payer and recipient accounts |
| Main | **Integrations** | `/tenant/webhooks` | Webhook endpoints and delivery health |
| Settings | **General** | `/tenant/settings` | Business name, settlement destination, readiness, API secret |
| Settings | **Users** | `/tenant/settings/users` | The people who use this tenant and their verification state |
| Utility | **Service status** | `/tenant/healthcheck` | Service connectivity and version |

The money-moving flows are reached from buttons on those pages rather than from the sidebar:

| Flow | Route | Reached from |
|---|---|---|
| **Create payment link** | `/tenant/payments/new` | Overview, Payments |
| **Receive by bank transfer** | `/tenant/receive` | Overview, Payments |
| **Send payout** | `/tenant/send` | Overview, Payments, a contact's **Send payout** action |

> **Gating.** In production, collecting and paying out require an **approved KYB** and at least one **KYC-approved user**. Until both are in place, the money-moving buttons are disabled and a banner explains what's missing (see **Settings — General › Business readiness**). The sandbox service does not require KYB, KYC or ToS.

When you sign in, the dashboard opens on your **Overview**.
