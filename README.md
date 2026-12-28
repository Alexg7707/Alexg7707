# Aleksandr Gvindiaev

**Software engineer · Backend and full-stack development · Las Vegas, NV**

I build Node.js and TypeScript services, connect them to React interfaces and support deployments on AWS. At Anunnak, I work part-time on an AI automation platform, reviewing pull requests, supporting CI/CD and troubleshooting production issues.

## Selected projects

### [Shipment Events API](https://github.com/Alexg7707/shipment-events-api) · TypeScript, Node.js

A scanner can lose its connection after a shipment event reaches the server. I built an API that accepts a retry without adding a second event. Even after a later scan, replaying the first event returns its original sequence number. Reusing the same ID for a different status returns `409 Conflict`.

[Try the retry example](https://github.com/Alexg7707/shipment-events-api#try-a-retry) · [Event model](https://github.com/Alexg7707/shipment-events-api/blob/main/src/shipments.ts) · [HTTP tests](https://github.com/Alexg7707/shipment-events-api/blob/main/test/api.test.js) · [CI](https://github.com/Alexg7707/shipment-events-api/actions/workflows/ci.yml)

### [Vector Trans](https://github.com/Alexg7707/vector-trans) · JavaScript, Node.js, Vercel

This logistics demo routes a shipping request from a browser form to Telegram. The form keeps the customer's input until Telegram confirms delivery. The tests simulate network failures, rejected messages and rate limits without sending real requests.

[Live demo in Russian](https://vector-trans.vercel.app/) · [Request handler](https://github.com/Alexg7707/vector-trans/blob/main/request.js) · [Delivery tests](https://github.com/Alexg7707/vector-trans/blob/main/request.test.js) · [CI](https://github.com/Alexg7707/vector-trans/actions/workflows/ci.yml)

### [Health Factory](https://github.com/Alexg7707/health-factory) · TypeScript, Playwright, Docker

I designed and built an English-language magazine with a meal planner and a weekly habit journal. Entries stay in the reader's browser. Playwright tests cover saving and clearing entries and check all seven pages at five screen widths.

[Read the magazine](https://alexg7707.github.io/health-factory/) · [Try the journal](https://alexg7707.github.io/health-factory/journal.html) · [Browser tests](https://github.com/Alexg7707/health-factory/blob/main/tests-browser/magazine.spec.mjs) · [CI](https://github.com/Alexg7707/health-factory/actions)

## Other engineering work

- **Anunak** — A private Node.js service with health and readiness endpoints, Prometheus metrics, bounded request history and graceful shutdown.
- **Patient Call Lab** — A Python and LiveKit prototype that pairs audio with timestamped transcripts so a reviewer can replay a specific moment in a call.

[Connect on LinkedIn](https://www.linkedin.com/in/aleksandr-gvindiaev-021341420/)
