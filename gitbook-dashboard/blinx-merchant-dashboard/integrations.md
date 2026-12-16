# Integrations

**Route:** `/tenant/webhooks`

<figure><img src="../.gitbook/assets/new-design/settings-webhooks.png" alt=""><figcaption></figcaption></figure>

Integrations is where you subscribe your application to Blinx events — *configure event subscriptions and diagnose whether your application receives updates.* The page head carries **Add endpoint** and **Refresh**.

### Webhook endpoints

Each endpoint is a card:

| Element | Meaning |
|---|---|
| **Status** | **Active** or **Paused**. An endpoint that Blinx disabled after repeated failures also shows **Paused**; switch **Endpoint active** back on to re-enable it (it saves right away) |
| **Endpoint URL** | Where Blinx POSTs events. The URL cannot be changed — to move to a new URL, add an endpoint and pause this one |
| **Event topics** | Which events this endpoint receives: **`PAYMENT_UPDATE`** (incoming payment and outgoing payout lifecycle updates) and **`TRANSFER_UPDATE`** (vault-transfer lifecycle updates) |
| **Endpoint active** | Toggles whether the endpoint receives updates. Paused endpoints receive nothing |
| **Save endpoint** / **Cancel changes** | Topic changes are saved only when you select **Save endpoint**; **Endpoint active** saves right away |

**Add endpoint** opens a dialog for a new URL and its topics.

### Delivery health

A side card summarises delivery:

* The number of **active endpoints**, and how many subscribe to each topic (`PAYMENT_UPDATE`, `TRANSFER_UPDATE`).
* **Data freshness** — when the view was loaded.
* A note that Blinx counts **any 2xx answer within 10 seconds** as delivered and retries failed deliveries on a schedule. Response codes describe endpoint delivery, not payment settlement. See [How webhook delivery works](https://blinx-merchant.gitbook.io/docs/webhooks#how-webhook-delivery-works).

### Verify each delivery

Every request carries an **`X-Blinx-Signature`** header of the form `t=<timestamp>,v1=<signature>`. The signature is the hex **HMAC-SHA256** of `<timestamp>.<raw body>`, keyed with your API secret. The timestamp is in milliseconds — reject old ones to block replays. Rotating the API secret (in [Settings — General](settings-general.md)) changes the key your endpoint verifies with. The timestamp and signature are fresh on every attempt, and the body carries an `eventId` to dedupe on: see [How webhook delivery works](https://blinx-merchant.gitbook.io/docs/webhooks#how-webhook-delivery-works).
