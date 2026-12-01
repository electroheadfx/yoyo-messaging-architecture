# Source prompts

The six prompt bodies below appear verbatim as in the source brief and are not rephrased anywhere in the exercise; each heading separator is a single ASCII hyphen where the source brief carries an em dash.

## Prompt 1 - Scoping

```
You are a system architect on a B2B corporate mobility platform: taxi, ride-hailing, car
sharing, public transport, scooters and bikes in a single application (iOS, Android, Web).
Travel managers and finance teams manage travel policies, budgets, reporting and carbon
footprint. Hundreds of enterprise customers, hundreds of thousands of trips a year.

The platform is roughly 45 micro-services: orders, pricing, policies and limits, payments,
mobility provider integrations, public B2B API. Stack: Node.js, TypeScript, NestJS, Nx
monorepo, PostgreSQL, MySQL, ClickHouse, Redis, Kafka, RabbitMQ, WebSocket via Centrifugo,
React + TypeScript + MobX, Kubernetes, Helm, Argo CD, GitHub Actions, multi-cloud AWS /
Azure / Selectel, Prometheus, Grafana, Loki, Sentry.

MISSION: produce the specification for a web messaging service, backend and frontend,
integrated into this platform. No implementation is expected: no code, no mockups.

First step only: SCOPING.
- Who writes and who reads, and what each of them expects.
- The five or six use cases that justify the service, each as one sentence of concrete
  situation (a traveller stranded at 11 pm, a budget overrun approval, an invoice dispute
  with a provider, an announcement to travellers).
- What the service does NOT do: the boundary with email, support, push notifications and
  booking comments.
- The platform constraints that weigh on the design: multi-tenancy per enterprise customer,
  data isolation between customers, GDPR, retention, languages.

Deliverable: one page in Markdown, numbered sections, full sentences, no bullet list longer
than five items, no superlatives, no marketing language.
End with the three questions you would ask in an interview before drawing anything.
```

## Prompt 2 - Domain and data model

```
Continue the specification. Second step: DOMAIN MODEL and DATA MODEL.

Domain: conversations, participants, messages, attachments, read receipts, presence.
Draw explicit distinctions:
- the trip conversation (ephemeral, bound to a booking, open for the duration of the trip)
  versus the enterprise conversation (persistent, with support or a provider);
- the user message, the system message (a platform event: booking confirmed, driver en
  route, rating left) and the internal service message.

Data model: PostgreSQL schema, tables, columns, types, primary and foreign keys, indexes
and the reason each one exists. Apply partitioning by enterprise customer and by date on the
messages table, and state how many rows per month that represents at your own estimate, with
the reasoning written down.

Address three points that decide whether the service is sound:
- MESSAGE ORDERING within a conversation, using a per-conversation sequence rather than a
  server timestamp alone, and explain what a timestamp alone breaks;
- SEND IDEMPOTENCE, with the client-supplied key and the behaviour on retry;
- READ RECEIPTS at conversation level rather than per message, with the write cost and how
  you bound it.

Deliverable: the schema as commented SQL and a decisions table, one row per decision, with a
"what we lose" column.
```

## Prompt 3 - API and contracts

```
Third step: the API.

- The main REST contract: resources, methods, status codes, cursor pagination rather than
  offset, with the justification.
- The realtime channel: WebSocket through Centrifugo, the channels, channel authentication,
  reconnection, and how not to lose messages sent during a disconnect.
- Errors: a single format, business codes, what is retryable and what is not.
- Versioning and compatibility with the existing public B2B API.

Deliverable: the OpenAPI contract, excerpted on the six routes that carry the essential
surface, and for each of them the most likely error case. No exhaustive description of
every route.
```

## Prompt 4 - Events and integration

```
Fourth step: EVENT PROCESSING and integration with the 45 services.

- Which events the service publishes and consumes, with their schema, partition key and the
  delivery guarantee chosen.
- What happens when an event arrives twice, when it arrives late, when it never arrives: a
  strategy per case, not a single answer.
- The difference between Kafka and RabbitMQ inside this service, and what justifies choosing
  one over the other for each flow.
- Degraded mode: the service runs without Kafka for an hour. What the user sees, what we
  lose, how we catch up.

Deliverable: the flows table (producer, consumer, key, guarantee, degraded mode) and one
paragraph that owns the choice.
```

## Prompt 5 - Scale, resilience, observability

```
Fifth step: quality of service.

- Orders of magnitude: trips per day, messages per trip, 8 am and 6 pm peaks, and what that
  means in writes per second on PostgreSQL. Write the arithmetic down.
- Scaling strategy: what scales first, what cannot scale, and the bottleneck you accept.
- Resilience: what fails and what the user sees, across three chosen scenarios (loss of a
  Redis node, Kafka saturation, Centrifugo unavailable).
- Observability: the four metrics that trigger an alert, the traces worth keeping, and the
  dashboard support opens first.

Deliverable: one page, with the order-of-magnitude arithmetic visible and alert thresholds
expressed as numbers.
```

## Prompt 6 - Decisions and open questions

```
Sixth and final step: DECISIONS and OPEN QUESTIONS.

- Six architecture decisions in short ADR format: context, decision, consequences,
  alternatives rejected and why.
- The three points on which you lack enough information to decide, phrased as questions for
  the team, with the assumption you are holding in the meantime.
- One page on "what I would do in the first 30 days": three workstreams, in order, with what
  makes each one urgent.

Deliverable: concatenate the six steps into a single SPECIFICATION.md with a table of
contents and numbered sections, then do a final pass checking that every technical claim is
either justified in the text or flagged as an assumption.
```
