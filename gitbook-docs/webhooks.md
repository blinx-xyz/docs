# Webhooks

Register an https endpoint with `POST /api/merchant/webhooks` for `PAYMENT_UPDATE`, which covers your payments, receives and sends, and for `TRANSFER_UPDATE`, which covers your vault transfers. Blinx then POSTs every status change to it, as described below.

## How webhook delivery works

#### The body

Every delivery is a JSON object with these keys, in this order: `{ eventId, occurredAt, topic, tenantId, data }`.

* **`eventId`** — a UUID that identifies the event. It is the key you dedupe on.
* **`occurredAt`** — when the event was raised, ISO 8601 UTC with milliseconds.
* **`topic`** — `PAYMENT_UPDATE` or `TRANSFER_UPDATE`.
* **`tenantId`** — your tenant id.
* **`data`** — for `PAYMENT_UPDATE`, the payment, receive or send exactly as `GET /api/merchant/payments/{id}` renders it; for `TRANSFER_UPDATE`, the vault transfer.

A `PAYMENT_UPDATE` for a settled payment:

```json
{
  "eventId": "0b6c8d1e-3f2a-4c5b-9d7e-1a2b3c4d5e6f",
  "occurredAt": "2026-12-15T09:30:12.345Z",
  "topic": "PAYMENT_UPDATE",
  "tenantId": "3f1d2c4b-6a5e-4d7c-9b8a-0e1f2a3b4c5d",
  "data": {
    "id": "a0cf3e84-be3f-468c-84a8-45dd62ada6ee",
    "reference": "abc",
    "purpose": "seize global content",
    "status": "settled",
    "type": "payment",
    "failure": null,
    "amount": "5000.00",
    "currencyIn": "NGN",
    "amountUsd": "3.66",
    "currencyOut": "USDC",
    "amountOut": "3.66",
    "fees": "0.04",
    "country": "NG",
    "paymentType": "bank",
    "payerName": "Ken Adams",
    "tenant": "Acme",
    "seller": "seller@example.com",
    "createdAt": "2026-12-15T09:02:41.417Z",
    "updatedAt": "2026-12-15T09:30:12.340Z"
  }
}
```

The body is serialized once, when the event is raised: the bytes are identical on every attempt and every resend.

#### The headers

| Header | Meaning |
| --- | --- |
| `Content-Type` | `application/json` |
| `X-Blinx-Timestamp` | The send time in milliseconds since the epoch, fresh on every attempt |
| `X-Blinx-Signature` | `t=<timestamp>,v1=<signature>`: the signature is the hex HMAC-SHA256 of `<timestamp>.<raw body>`, keyed with your API secret; fresh on every attempt |
| `X-Blinx-Event-Id` | The body's `eventId` |
| `X-Blinx-Delivery-Attempt` | The attempt number, `1` on the first send; it is cumulative and keeps counting across resends |

#### Verify each delivery

* Compute the HMAC-SHA256 over the **raw request body bytes, as received, before any JSON parsing**: the string `<timestamp>.` (the `t` value and a dot) followed by those bytes, keyed with your API secret. A body that was parsed and re-serialized does not match.
* Compare your hex digest with `v1` using a **constant-time** compare (for example `crypto.timingSafeEqual` in Node), never `===`.
* **Reject a delivery whose `X-Blinx-Timestamp` is too old** (a few minutes, for example 5) to block replays. Every attempt and resend carries a fresh timestamp and signature, so a genuine retry always passes.

#### What counts as delivered

Any 2xx answer within 10 seconds. Anything else is a failed attempt: a 3xx (a redirect is not followed), a 4xx, a 5xx, a timeout or a connection error. Answer first and process after, so slow processing does not turn into a timeout.

#### Retries

A failed first attempt is followed by an immediate retry, then by retries after 1 min, 5 min, 15 min, 1 h, 3 h, 6 h, 12 h and 24 h, each delay with ±20% jitter, and each possibly up to about a minute late. That is 10 attempts per round, about two days. After the tenth failed attempt the delivery is `failed` until you resend it (see [Resend one event](#resend-one-event) and [Resend every failed delivery](#resend-every-failed-delivery)).

#### At-least-once, no ordering guarantee

The same event can arrive more than once, also concurrently, always with the same `eventId`; and a later event can arrive before an earlier one. Your endpoint should:

* dedupe on `eventId` (or the `X-Blinx-Event-Id` header);
* keep the latest `data.updatedAt` per payment, and ignore an event older than what you already have;
* never move a terminal status (`settled`, `failed`, `rejected`, `expired`, `cancelled`) back.

#### Auto-disable

After 50 failed attempts in a row, over at least 72 hours, Blinx disables the webhook and stops sending to it. See [Auto-disable](#auto-disable) for how to spot it and re-enable the endpoint.

#### Example receiver (Node)

```js
const express = require('express');
const { createHmac, timingSafeEqual } = require('crypto');

const MAX_AGE_MS = 5 * 60 * 1000;
const seenEventIds = new Set();   // use your database in production

const app = express();
app.post('/blinx/webhooks', express.raw({ type: 'application/json' }), (req, res) => {
  const header = req.get('X-Blinx-Signature') ?? '';
  const { t, v1 } = Object.fromEntries(header.split(',').map((kv) => kv.split('=')));
  if (!t || Math.abs(Date.now() - Number(t)) > MAX_AGE_MS) {
    return res.sendStatus(401);   // missing or stale timestamp: a possible replay
  }
  const expected = createHmac('sha256', process.env.BLINX_API_SECRET)
    .update(`${t}.`)
    .update(req.body)              // the raw bytes, before JSON parsing
    .digest('hex');
  if (!v1 || v1.length !== expected.length || !timingSafeEqual(Buffer.from(v1), Buffer.from(expected))) {
    return res.sendStatus(401);
  }
  const event = JSON.parse(req.body.toString('utf8'));   // { eventId, occurredAt, topic, tenantId, data }
  if (seenEventIds.has(event.eventId)) {
    return res.sendStatus(200);   // a duplicate: already handled
  }
  seenEventIds.add(event.eventId);
  res.sendStatus(200);
  // then update your records from event.data (keep the latest data.updatedAt)
});
```

## List webhook events

`GET /api/merchant/webhooks/events`, signed like every merchant call, lists your events and the state of their deliveries, newest first:

```json
{
  "data": {
    "items": [
      {
        "id": "1042",
        "eventId": "0b6c8d1e-3f2a-4c5b-9d7e-1a2b3c4d5e6f",
        "topic": "PAYMENT_UPDATE",
        "occurredAt": "2026-12-15T09:30:12.345Z",
        "paymentId": "a0cf3e84-be3f-468c-84a8-45dd62ada6ee",
        "deliveries": [
          {
            "webhookId": "7e9a1c3d-5b2f-4e6a-8c0d-2f4b6d8e0a1c",
            "status": "failed",
            "tries": 10,
            "lastAttemptAt": "2026-12-17T07:51:40.118Z",
            "errorClass": "http_5xx"
          }
        ]
      }
    ],
    "nextCursor": "1042"
  }
}
```

* **`id`** — the event's list id, a decimal string; it is the paging cursor.
* **`eventId`**, **`topic`**, **`occurredAt`** — as in the delivered body. **`paymentId`** — the payment, receive or send the event is about, or `null`.
* **`deliveries`** — one per webhook the event was sent to: `webhookId`, `status` (`pending`, `delivered`, `failed` or `cancelled`), `tries` (the cumulative attempt count), `lastAttemptAt` (or `null`) and `errorClass` (or `null`). An event whose deliveries are gone has `[]`.
* An item never carries the event body.

**Paging.** The list is keyset-paged: pass `nextCursor` back as `cursor` until it is `null`. A page with no match is an answer, not an error:

```json
{ "data": { "items": [], "nextCursor": null } }
```

**Filters** (single values, combined with AND):

| Query | Rule |
| --- | --- |
| `status` | `pending`, `delivered`, `failed` or `cancelled`, exact case; matches an event with at least one delivery in that status |
| `paymentId` | A UUID; another tenant's id answers an empty page |
| `from`, `to` | ISO 8601 with an explicit zone, inclusive, on `occurredAt`; `from` must not be after `to` |
| `limit` | 1 to 200, default 50 |
| `cursor` | The `nextCursor` of the previous page |

A bad filter answers `400 WEBHOOK_400_INVALID_DATA` ("Invalid webhook data"), with every bad field listed in `errors`.

**`errorClass`** is `null` or one of: `timeout`, `dns`, `connect`, `tls`, `blocked_address`, `invalid_url`, `network` (the connection failed), `redirect`, `http_4xx`, `http_5xx`, `http_other` (your endpoint answered with a non-2xx status), `endpoint_inactive` (the webhook was deactivated). New values may be added: treat any other value as a generic failure.

## Resend one event

`POST /api/merchant/webhooks/events/{eventId}/resend`, with no body. `{eventId}` is the event's `eventId`.

The resend puts the event's `delivered`, `failed` or `cancelled` deliveries on your active webhooks back in the queue, for a fresh round of 10 attempts, and sends them at once. It sends the same bytes with the same `eventId` and `occurredAt`, and `X-Blinx-Delivery-Attempt` continues from the previous count. A delivery that is still `pending` is left to its retries.

| Status | Answer | When |
| --- | --- | --- |
| `202` | `{ "data": { "eventId": "…", "requeued": 1 } }` | The event was re-queued; `requeued` is the number of deliveries put back in the queue, and `0` when every delivery is still pending |
| `404` | `WEBHOOK_404_EVENT_NOT_FOUND`, "Webhook event not found" | The id is not a UUID, is unknown, belongs to another tenant, or the event was purged (see [Retention](#retention)) |
| `409` | `WEBHOOK_409_NO_ACTIVE_ENDPOINT`, "No active webhook endpoint for this event" | Nothing could be re-queued and no delivery is pending, for example because the event's webhooks are all inactive |
| `429` | `SYS_429_RATE_LIMITED`, "Rate limited" | More than 60 resends a minute for your tenant (shared with the bulk resend), or more than 100 merchant API requests a minute |

Resend calls also count against the merchant API limit of 100 requests a minute per tenant (see [Rate limits](rate-limits.md)), so either limit can answer the `429`; wait `Retry-After` seconds before retrying.

## Resend every failed delivery

`POST /api/merchant/webhooks/events/resend-failed`, with no body, puts every `failed` delivery of your tenant on an active webhook back in the queue, each for a fresh round of 10 attempts. `delivered`, `cancelled` and `pending` deliveries are left as they are.

* It answers `202` with `{ "data": { "requeued": 1500 } }`. **`requeued: 0` is an answer, not an error**: there was nothing to resend.
* One call re-queues up to 5000 deliveries. When it answers `5000`, call again until `requeued` is `0`.
* The re-queued deliveries are sent within about a minute, with the same bytes and `eventId`.
* It shares the limit of 60 calls a minute with the single resend (`429 SYS_429_RATE_LIMITED`), and also counts against the merchant API limit of 100 requests a minute.

## Auto-disable

Blinx disables a webhook once it has failed 50 attempts in a row (counted across all its deliveries) **and** that failure streak started at least 72 hours earlier. Both must hold; any 2xx answer resets the count.

* `GET /api/merchant/webhooks` then shows the webhook with `active: false`, `disabledReason: "repeated_failures"` and `disabledAt` (the ISO 8601 time of the disable). For any other webhook both fields are `null`.
* A disabled webhook receives no new events.
* Re-enable it with `PATCH /api/merchant/webhooks/{id}` and `{"active": true}`; this also clears `disabledReason` and `disabledAt`. Nothing is re-queued automatically.

After re-enabling:

* Call [Resend every failed delivery](#resend-every-failed-delivery) to recover the deliveries that ended `failed`.
* Deliveries that were still pending at the disable were cancelled: recover each with [Resend one event](#resend-one-event).
* Events raised while the webhook was disabled have no delivery to it and cannot be resent to it: re-read those payments with `GET /api/merchant/payments`.

## Retention

A delivered event is kept 30 days after its delivery; a failed or cancelled one 90 days after its final failure. After that the event can no longer be listed or resent.
