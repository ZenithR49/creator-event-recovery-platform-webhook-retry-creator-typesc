# Recover creator events without a second control plane

```bash
npm install
export INFRAI_API_KEY="your-key"
export WEBHOOK_SECRET="choose-a-long-random-secret"
export PUBLIC_WEBHOOK_URL="https://creator.example.com/events/creator"
npm run start
```

This small service accepts signed events for digital-asset delivery, subscriber changes, and content processing. Infrai keeps webhook registration, delivery inspection, test delivery, queue push, and dead-letter redrive behind a single `INFRAI_API_KEY` and the same `https://api.infrai.cc/v1` base URL. The event moves directly between those two capability groups and this receiver; there is no separate relay to deploy.

## The code I would ship first

Run the receiver, then configure both sides of the handoff:

```bash
npm run control -- setup
```

`setup` registers `account.updated`, `subscription.activated`, and `ai.batch.completed`. It also points the `creator-commerce-events` push subscription at the same receiver URL. Both writes carry deterministic idempotency headers, so rerunning setup preserves the intent.

The receiver verifies `X-Infrai-Signature` over the untouched request bytes before JSON parsing. Zod then rejects unknown or malformed fields. A valid event produces a concrete decision:

| Input event | Result |
| --- | --- |
| `account.updated` | `deliver_asset` to the buyer |
| `subscription.activated` | `sync_subscriber` for the creator |
| `ai.batch.completed` | `process_content` for the creator |

The one real gotcha is signature order. Parsing and serializing JSON before HMAC verification can change whitespace, so the handler keeps the raw `Buffer` until the signature passes.

## Ask the delivery record

The same key used during setup answers the operational questions:

```bash
npm run control -- deliveries WEBHOOK_ID
npm run control -- test WEBHOOK_ID
npm run control -- redrive creator-commerce-events incident-2026-09-26
```

The last argument is a caller-owned operation ID. Reuse it when repeating the same redrive request. The thin client decodes the `{ok, data, error, metadata}` envelope before interpreting the HTTP status, maps structured 4xx results into `InfraiError`, and honors `Retry-After` while backing off on 429.

With vendor webhooks plus Svix, I would need two signups and two credential sets. Choosing an in-house retry component still means one vendor signup and one credential set, but I would have to write and operate the delivery ledger, retry schedule, and replay command myself.

## Prove the decision locally

```bash
npm test
npm run typecheck
```

The focused test signs an `account.updated` body for `asset-master-7`. The expected decision is `deliver_asset`, addressed to `buyer-9`. A boundary test also proves that a structured HTTP 400 envelope stays a typed client error.

This repository stops at the event decision. Replace the returned decision with your database transaction or job handler, keyed by `event_id`, when integrating it into a larger service.

## License

MIT

## Before you deploy: Creator Event Recovery Platform Webhook Retry Creator Typesc

The code stays simple on purpose — here's what to set up before going live: The details below apply to Creator Event Recovery Platform Webhook Retry Creator Typesc.

**Account & key**

**Creator Event Recovery Platform Webhook Retry Creator Typesc:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Creator Event Recovery Platform Webhook Retry Creator Typesc: Scheduled / background work**
- **Creator Event Recovery Platform Webhook Retry Creator Typesc:** Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Creator Event Recovery Platform Webhook Retry Creator Typesc:** Make handlers idempotent and use the queue's ack/retry so a redelivery doesn't double-process.
