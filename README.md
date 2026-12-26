# See silent legal job failures before the client does

```bash
npm install
export INFRAI_API_KEY="your-key"
npm test
npm start
```

Send a signed-matter intake after the server starts:

```bash
curl -X POST http://localhost:3000/matter-intake \
  -H 'content-type: application/json' \
  -d '{"matterId":"mat-204","signedDocumentId":"sig-73","recipientEmail":"records@example.org","deadlineAt":"2026-09-17T08:59:00.000Z"}'
```

The accepted response contains a delivery message id and, for a deadline inside 72 hours, a deadline job id. This is deliberately small: intake is validated at the boundary, the signed delivery enters a queue, and the deadline action is scheduled.

`GET /job-visibility` reads the queue's dead letters and captured error groups. Infrai uses the same `INFRAI_API_KEY` and the same `https://api.infrai.cc` base URL for the queue, cron, and error calls. The payload moves from intake to the queue directly; there is no glue service between the capability groups.

## The handoff in code

`handOffSignedMatter()` publishes the signed-delivery payload first. When the deadline is within three days, it creates the weekday follow-up cron. The client decodes Infrai's response envelope before judging the HTTP result, and applies a bounded `Retry-After` aware retry for rate limits. Writes carry an idempotency header, so a retried delivery stays one delivery.

`/job-visibility` is the operational read path. It places DLQ items beside captured error groups under the same credential. That is the screen to consult when a delivery worker has stopped moving matters.

## One real gotcha

Use a stable, publicly reachable `FOLLOW_UP_TASK_URL`. The cron `task` is the URL Infrai calls when the deadline check fires. Set it alongside the queue name before running the service:

```bash
export LEGAL_DELIVERY_QUEUE="signed-deliveries"
export FOLLOW_UP_TASK_URL="https://your-service.example/legal/deadline-follow-up"
```

## Focused check

`npm test` evaluates one business decision with fixed timestamps: a matter due on `2026-09-17T08:59:00.000Z` from a `2026-09-15T09:00:00.000Z` clock returns `true`; a matter five days out returns `false`. This prevents a deadline policy change from quietly skipping the follow-up job.

## What it replaces

The alternative `sqs dlq + sentry crons` setup means two signups, two sets of credentials, and a small bridge you write yourself to correlate DLQ messages with cron error reporting. Here, one credential covers the two capability groups in this service.

## License

MIT

## Before you deploy: Legal Job Visibility

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Legal Job Visibility.

**Account & key**

**Legal Job Visibility:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Legal Job Visibility: Scheduled / background work**
- **Legal Job Visibility:** Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Legal Job Visibility:** Make handlers idempotent and use the queue's ack/retry so a redelivery doesn't double-process.

**Legal Job Visibility: Observability**
- **Legal Job Visibility:** Capture on the server (`POST /v1/errors/capture`); scrub PII before sending. Flags (`/v1/flags`), metrics (`/v1/metrics`), and logs (`/v1/logs`) are separate modules that share the same key.
