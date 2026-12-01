# Delivery plan

plan.md is the build sequence for the messaging service the specification describes. Section 6.3 is milestone zero: its three workstreams, external contracts, the legal opinion and staging validation, are assumed done when milestone one starts, and the plan cites them rather than repeating them. Each milestone names the section of SPECIFICATION.md that owns its capabilities, so the technology choices are forwarded to that document and not repeated here.

## Milestone 1: Walking skeleton

**Delivers:** The walking skeleton of one trip conversation end to end, with capabilities owned by Sections 2 and 3: a REST send that persists in the partitioned schema under the per-conversation sequence, an outbox publish to the conv: channel, keyset pagination and recovery across a reconnect.

**Sequence:** Build the schema and the send path first, then the outbox relay and the Centrifugo channel, then the read path with keyset paging and reconnect recovery, keeping every step demonstrable against the same conversation.

**Exit criteria:** One trip conversation completes the round trip in staging: send, persist, publish, page and recover, with the per-conversation sequence and the keyset cursor proven across a reconnect.

**Depends on:** Milestone zero, Section 6.3, whose external contracts, legal opinion and staging validation are done before this milestone starts.

## Milestone 2: Full message surface

**Delivers:** The full message surface owned by Sections 2 and 3: enterprise conversations and announcements, attachments with presigned upload and scan state, the conversation-level read cursor and presence.

**Sequence:** Extend the conversation model first, then attachments and the scan state machine, then the read cursor and unread derivation, then presence on the existing channel namespace, with each step exercised through the REST surface and the channel.

**Exit criteria:** Every conversation type works end to end in staging, an attachment uploads, scans and downloads through presigned URLs, the read cursor is proven across a reconnect, and unread counts follow the cursor across devices.

**Depends on:** Milestone one, whose schema, send path and channel delivery every surface here reuses.

## Milestone 3: Integrations

**Delivers:** The integrations owned by Section 4: Kafka publication through the relay, the four consumed events, the RabbitMQ scan, notification and webhook flows, and the degraded-mode behaviour for a Kafka outage.

**Sequence:** Bind the relay to the event log first, then consume the four platform events, then the RabbitMQ work queues, then rehearse the degraded mode before enabling the flows in production.

**Exit criteria:** Each message yields exactly one event under the composite key, delivered at least once and ordered per conversation, the four consumed events apply idempotently, and a one-hour Kafka outage follows the documented degraded mode.

**Depends on:** Milestone two, and on the contract answers workstream one of Section 6.3 collects, because A8 and the event contracts can change the integration surface.

## Milestone 4: Hardening and rollout

**Delivers:** Hardening and rollout under Section 5: the arithmetic run as a load test, the four alerts wired, the three failure scenarios rehearsed, tenant onboarding and production rollout.

**Sequence:** Run the load test first, then wire the four alerts, then rehearse the three failure scenarios, then onboard the first tenants and roll out the service.

**Exit criteria:** The load test lands inside the stated margins, each alert fires in staging, and every failure scenario leaves the user-visible state the section describes.

**Depends on:** Milestone three, whose integrations the failure scenarios exercise, and the staging validation workstream three of Section 6.3 records.
