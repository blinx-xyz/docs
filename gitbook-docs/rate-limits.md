# Rate limits

Every authenticated request to `/api/merchant/*` counts against a limit of **100 requests a minute per tenant**. The limit belongs to your tenant, not to an API key: all your keys and all your requests share it.

Every response tells you where you stand, so your integration can slow down before it is refused.

## The headers

Each response to an authenticated request carries four headers:

| Header                | Value                                                                      | Example  |
| --------------------- | -------------------------------------------------------------------------- | -------- |
| `RateLimit-Policy`    | the limit and the length of its window in seconds, as `<limit>;w=<window>` | `100;w=60` |
| `RateLimit-Limit`     | how many requests the window allows                                        | `100`    |
| `RateLimit-Remaining` | how many requests are left in the current window                           | `57`     |
| `RateLimit-Reset`     | seconds until the current window resets and `RateLimit-Remaining` is back to the full limit | `23` |

The header names follow the IETF draft for `RateLimit` header fields (version 6). There are no `X-RateLimit-*` headers.

A normal response:

```http
HTTP/1.1 200 OK
Content-Type: application/json
RateLimit-Policy: 100;w=60
RateLimit-Limit: 100
RateLimit-Remaining: 57
RateLimit-Reset: 23
```

Read the headers on every response, successful or not. They are case-insensitive, like every HTTP header.

### Responses without the headers

* `GET /api/merchant/payments/limits/{country}` is public and is not counted.
* A request that fails authentication (`401` or `403`, for example a wrong signature or a stale `x-timestamp`) is not counted against your tenant and carries no rate-limit headers.

## Over the limit: `429`

The request that goes over the limit is answered with `429 Too Many Requests`, a `Retry-After` header and the usual error body:

```http
HTTP/1.1 429 Too Many Requests
Content-Type: application/json
Retry-After: 23
RateLimit-Policy: 100;w=60
RateLimit-Limit: 100
RateLimit-Remaining: 0
RateLimit-Reset: 23
```

```json
{
  "error": {
    "code": "SYS_429_RATE_LIMITED",
    "message": "Rate limited",
    "status": 429
  }
}
```

* **`Retry-After`** is the number of seconds to wait before sending again.
* **Nothing was processed.** The request is refused before Blinx does anything with it, so no payment, receive or send is created. A refused create is not a failed payment.
* **It is safe to send again.** After `Retry-After`, send the same request with the same body and the same `reference`, signed again with a fresh `x-timestamp`.

## Webhook resend calls

The webhook resend calls (`POST /api/merchant/webhooks/events/{id}/resend` and `POST /api/merchant/webhooks/events/resend-failed`) keep a limit of their own: **60 calls a minute** per tenant, shared between the two. Each resend call also counts against the 100.

Either limit can answer the `429`. On a resend call that is allowed, the `RateLimit-*` headers describe the resend limit (`60;w=60`), not the 100. See [Webhooks](webhooks.md).

## The per-IP limit

Independently of your tenant's limit, Blinx refuses more than **100 requests a minute from one source IP address**. That refusal is also a `429`, but it may carry neither the JSON body nor the `RateLimit-*` and `Retry-After` headers. If all your requests come from one IP address, this limit is reached at the same point as your tenant's limit, so the request over the limit may get this bare `429` instead of the JSON one. If several of your services call Blinx from the same outbound IP address, they share this limit.

## Handling the limit in your integration

1. **Pace yourself.** Watch `RateLimit-Remaining`. When it gets low, spread the remaining requests over `RateLimit-Reset` seconds instead of sending them at once.
2. **On a `429` with `Retry-After`**, wait that many seconds, then retry.
3. **On a `429` without `Retry-After`** (the per-IP limit), retry with exponential backoff and jitter, for example 1 s, 2 s, 4 s, up to about a minute.
4. **Re-sign every retry.** A retried request needs a fresh `x-timestamp` and a new `x-signature`; the old signature goes stale after five minutes.
5. **Poll gently.** Prefer [Webhooks](webhooks.md) over polling `GET` endpoints for status changes; polling every payment every few seconds uses up the limit quickly.

A minimal retry loop in Node.js (18 or later, with the built-in `fetch`):

```js
async function callBlinx(sendSigned, maxAttempts = 5) {
  for (let attempt = 1; ; attempt++) {
    const res = await sendSigned(); // builds a fresh x-timestamp and x-signature on every call
    if (res.status !== 429 || attempt === maxAttempts) return res;

    const retryAfter = Number(res.headers.get('retry-after'));
    const waitMs = Number.isFinite(retryAfter) && retryAfter > 0
      ? retryAfter * 1000
      : Math.min(60_000, 1000 * 2 ** (attempt - 1)) * (0.8 + Math.random() * 0.4);
    await new Promise(resolve => setTimeout(resolve, waitMs));
  }
}
```

`sendSigned` stands for your own function that signs and sends the request (see [Signing a request from the CLI](signing-a-request-from-the-cli.md)).
