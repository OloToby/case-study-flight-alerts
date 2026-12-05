# Case study: flight booking alerts
n[Version française](ETUDE-DE-CAS.fr.md)

An event-driven, serverless service that detected the opening of charter flight bookings and alerted paying subscribers by email and SMS. **The service has ended.** This repository documents the design; the source code is private.

## The problem

Seats could sell out very quickly after bookings opened, and there was no notification from the booking site. The site was outside my control: no API contract, no webhook.

## Constraints

- Detect an opening within minutes, around the clock, with no server to maintain.
- Never alert on a false positive: one wrong message to everyone destroys trust.
- Never send the same alert twice to the same person.
- Take a one-off online payment, even if the buyer closes the tab.

## Architecture

```mermaid
flowchart LR
  C((Cron, every minute)) --> W[Worker: detection]
  S[Booking site] --> W
  W --> K[(KV: state machine)]
  W --> Q[[Queue]]
  Q --> F[Consumer: 50 subscribers per page]
  F --> D[(D1: subscribers, delivery log)]
  F --> M[Email and SMS providers]
  F -. repeated failure .-> X[[Dead-letter queue]]
  P[Payment webhook] --> D
```

## Design decisions and trade-offs

| Decision | What it gives | What it costs | Alternative |
|---|---|---|---|
| Serverless Workers with cron | No servers, built-in scheduling | Platform lock-in, one-minute granularity | A small VM running a loop |
| Two independent clues, confirmed on consecutive checks | Far fewer false alerts | One to two minutes of extra delay | Alert on the first change |
| Explicit state machine (closed, watching, pre-open, notified) | Predictable behaviour, safe re-arming | More states to test | A single "already sent" flag |
| Queue with paged fan-out | A failure affects one page, not the whole send | Asynchronous, harder to trace | One loop sending to everyone |
| Delivery log with a unique key per alert, subscriber and channel | Replays do not send duplicates | An extra write per message | Trusting the queue to deliver once |
| Payment fulfilled by both browser return and signed webhook, idempotently | Closing the tab does not lose the order | Two paths to keep consistent | Browser return only |

## Reliability and security

- Email retries with increasing delays; queue retries, then dead-letter queue with an operator alert.
- A failing email provider does not block SMS.
- Signed webhooks for payment and delivery status.
- Rate-limited admin sign-in; delivery records purged after 12 months.
- Automated tests on detection, deliveries, payment, admin authentication and rate limiting.

## At 100 times the volume, I would examine

- Provider rate limits and cost per alert, with a second provider.
- Parallel fan-out by partition instead of one page after another.
- Metrics and tracing across detection, queue and delivery.
- Load tests that replay a full alert without contacting anyone.
