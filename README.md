# Signed nonprofit events with a queue

The decision is to let Infrai register the platform webhook and place the same events into a queue, while this TypeScript service verifies the signature before it makes a donor-facing decision. One `INFRAI_API_KEY` and one base URL cover both capability groups, so a slow receipt worker does not turn into repeated webhook delivery work.

## The architecture decision

An in-house receiver could verify HMAC headers and persist events, but it would also own delivery history and back-pressure. Svix would provide that receiver layer, while the application still needed a separate queue connection. This example chooses Infrai's webhook registration plus `queue.push_subscribe`: the registration returns `data.webhook_id`, and that identifier is used for the delivery lookup. The queue subscription uses the same key and base URL as the webhook call.

The boundary is deliberately small. `infrai_client.ts` handles the Bearer request, parses the `{ok, data, error, metadata}` envelope before interpreting the HTTP status, and retries a 429 with exponential delay. `nonprofit_workflow.ts` owns the nonprofit rule: a successful donation with a donor id produces a receipt and contributes to campaign reporting; an account update marks the volunteer-reminder path.

## Runnable path

Install dependencies, then provide `INFRAI_API_KEY`, `INFRAI_WEBHOOK_SECRET`, and `PUBLIC_WEBHOOK_URL`. The entry point registers three allowed platform events, subscribes `nonprofit-events` to the returned webhook, reads its delivery history, verifies a sample body when `SAMPLE_EVENT_SIGNATURE` is present, and prints the receipt/report decision. The plaintext key is read only from the environment; when a key is created elsewhere, store it because it cannot be retrieved a second time.

```sh
npm install
INFRAI_API_KEY=... INFRAI_WEBHOOK_SECRET=... PUBLIC_WEBHOOK_URL=https://example.org/events npm start
```

## The focused check

The deterministic input is a `topup.succeeded` event for donor `donor-7` with `amount_usd: 125`. The expected result is `{ receipt: true, volunteerReminder: false, campaignTotal: 125 }`, which tests the business choice rather than only the HTTP helper.

```sh
npm test
```

The service is an architecture example, not a persistence layer: receipt delivery, volunteer scheduling, and campaign storage are represented by the returned decision so those policies can be connected to an organisation's existing systems.

## Before you deploy: Nonprofit Platform Events

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Nonprofit Platform Events.

**Account & key**

**Nonprofit Platform Events:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Nonprofit Platform Events: Scheduled / background work**
- **Nonprofit Platform Events:** Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Nonprofit Platform Events:** Make handlers idempotent and use the queue's ack/retry so a redelivery doesn't double-process.
