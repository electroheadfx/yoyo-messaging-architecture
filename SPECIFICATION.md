This document is the architecture specification for a web messaging service on a B2B corporate mobility platform: six numbered sections, one per prompt, with Section 1 fixing the scope, Sections 2 to 5 carrying the design, Section 6 recording the decisions, the open questions and the claims audit, and an unnumbered References register closing the document with the sources consulted for the design and its stack, cited in the text where a claim depends on one.

## Table of contents

| Section | Subsections |
| --- | --- |
| [1. Scoping](#1-scoping) | [1.1 Writers and readers](#11-writers-and-readers); [1.2 Use cases that justify the service](#12-use-cases-that-justify-the-service); [1.3 What the service does not do](#13-what-the-service-does-not-do); [1.4 Platform constraints](#14-platform-constraints); [1.5 Questions for an interview](#15-questions-for-an-interview) |
| [2. Domain and Data Model](#2-domain-and-data-model) | [2.1 Domain distinctions](#21-domain-distinctions); [2.2 Tenant isolation in the schema](#22-tenant-isolation-in-the-schema); [2.3 The schema as commented SQL](#23-the-schema-as-commented-sql); [2.4 Attachments](#24-attachments); [2.5 Presence](#25-presence); [2.6 Partitioning and the monthly row estimate](#26-partitioning-and-the-monthly-row-estimate); [2.7 Message ordering](#27-message-ordering); [2.8 Send idempotence](#28-send-idempotence); [2.9 Conversation-level read receipts](#29-conversation-level-read-receipts); [2.10 Retention and deletion posture](#210-retention-and-deletion-posture); [2.11 Decisions table](#211-decisions-table) |
| [3. API and Contracts](#3-api-and-contracts) | [3.1 Contract conventions](#31-contract-conventions); [3.2 REST resources and routes](#32-rest-resources-and-routes); [3.3 Pagination](#33-pagination); [3.4 Errors and business codes](#34-errors-and-business-codes); [3.5 Rate limits](#35-rate-limits); [3.6 Realtime channels and authorization](#36-realtime-channels-and-authorization); [3.7 Disconnect recovery and presence](#37-disconnect-recovery-and-presence); [3.8 Versioning and B2B compatibility](#38-versioning-and-b2b-compatibility); [3.9 OpenAPI excerpt](#39-openapi-excerpt) |
| [4. Events and Integration](#4-events-and-integration) | [4.1 The event catalogue](#41-the-event-catalogue); [4.2 Envelope and schema versioning](#42-envelope-and-schema-versioning); [4.3 Topic, partition key and ordering](#43-topic-partition-key-and-ordering); [4.4 Consumed events and the system-message writer rule](#44-consumed-events-and-the-system-message-writer-rule); [4.5 The outbox relay](#45-the-outbox-relay); [4.6 Duplicate, late and never-arriving events](#46-duplicate-late-and-never-arriving-events); [4.7 Kafka versus RabbitMQ](#47-kafka-versus-rabbitmq); [4.8 RabbitMQ work flows](#48-rabbitmq-work-flows); [4.9 Degraded mode without Kafka](#49-degraded-mode-without-kafka); [4.10 Flows table](#410-flows-table) |
| [5. Scale, Resilience and Observability](#5-scale-resilience-and-observability) | [5.1 Traffic arithmetic](#51-traffic-arithmetic); [5.2 Scaling order and accepted bottleneck](#52-scaling-order-and-accepted-bottleneck); [5.3 Failure scenarios](#53-failure-scenarios); [5.4 Alerts, traces and the dashboard](#54-alerts-traces-and-the-dashboard) |
| [6. Decisions and Open Questions](#6-decisions-and-open-questions) | [6.1 Architecture decisions](#61-architecture-decisions); [6.2 Open questions](#62-open-questions); [6.3 First 30 days](#63-first-30-days); [6.4 Claims audit](#64-claims-audit) |

# 1. Scoping

This section fixes the scope of a web messaging service for the B2B corporate mobility platform: a conversation capability that ties messages to trips and to enterprise relationships inside a platform of roughly 45 micro-services. The service gives travellers, enterprise staff, platform support agents and provider staff one place to write to and read from each other about a trip or an enterprise account.

## 1.1 Writers and readers

Travellers write to get help during a disrupted trip. They expect an answer when stranded at 11 pm, the ability to send a photo, and the conversation kept alongside trip events.

Enterprise staff act in two capacities. Travel managers announce to their own travellers and read reporting on engagement, while budget owners are pulled into a conversation as reachable approvers for an overrun or an invoice, and their day-to-day relationship with the service is reporting rather than messaging.

Platform support agents are first-class writers and readers and the likely responder in the stranded-traveller case. They expect the trip context in the conversation, and who staffs them and to what service level stays an interview question.

Provider staff answer inside the conversation with the trip context visible, and they expect no exposure of another enterprise's data.

Conversation content is visible only to its participants. Enterprise administrators receive metadata and an audit trail, never the content of traveller-support or traveller-provider exchanges. The individual driver is not a participant: the driver is reached through the provider's own app or phone, outside this contract. Where a person holds two roles, this section describes the capacity in which that person acts.

## 1.2 Use cases that justify the service

| Case | Concrete situation |
|------|--------------------|
| Stranded traveller | A traveller stranded at 11 pm writes from the roadside to the support conversation, with the trip in view. |
| Budget overrun | A trip exceeds its budget, and a budget overrun approval is carried as a conversation between the traveller and the budget owner. |
| Invoice dispute | Finance raises an invoice dispute with a provider inside a durable conversation, with the invoice attached. |
| Announcement | A travel manager posts an announcement to the enterprise's travellers, who can find it again later. |
| Pickup coordination | During a trip, the traveller and the provider staff coordinate the pickup point in the trip conversation as the plan changes. |
| Lost item | A traveller reports a lost item and sends a photo attachment so the provider staff can identify it. |

## 1.3 What the service does not do

Email is outbound notification only: there is no inbound email bridging, and replies happen in the app.

Push notifications and email are delivered by the platform notification capability over RabbitMQ; the service decides a notification is due but never contacts APNs, FCM or SMTP itself.

The existing support and ticketing tool remains the system of record for cases, SLA clocks and escalation, so messaging does not become a helpdesk.

Booking comments stay structured remarks on the booking object in the order service, and this service neither stores nor renders them.

Budget-overrun and invoice approvals are carried as conversations, but the decision is executed and recorded in the policy and budget system; messaging stores no approval state or approval audit.

## 1.4 Platform constraints

The service is multi-tenant per enterprise customer: hundreds of enterprise customers share it, and every conversation belongs to exactly one of them.

Data isolation between customers is non-negotiable: there is no cross-tenant read path, and the enforcement mechanism is fixed in Section 2.

GDPR obligations apply: conversation content is personal data, the lawful basis rests on the enterprise contract, and access, export and erasure requests must be answerable, with the erasure mechanism deferred and flagged.

Retention is a per-enterprise policy parameter, and what legal deletion means for a retained message remains an open question.

Localisation covers the interface and the platform-authored system-message templates only: user and provider content is stored and displayed as written and is never machine-translated.

## 1.5 Questions for an interview

Who staffs support conversations, and to what service level?

Do travel managers converse directly with travellers, or do they only announce at them?

Does the individual driver ever participate directly?

# 2. Domain and Data Model

This section settles the domain objects the messaging service works with and the PostgreSQL data model that stores them. It fixes the distinctions between conversation kinds and message kinds, the tenancy rules the schema enforces, the tables and indexes, the attachment and presence posture, the partitioning scheme, the ordering, idempotence and read-state contracts, and the retention posture. Every later API, event and scale claim in this specification points at an object defined here.

## 2.1 Domain distinctions

The conversations table holds one row shape for three conversation types: the trip conversation, the enterprise conversation and the announcement. The first two are compared in the table below; the announcement is treated afterwards, followed by the three message kinds.

| Aspect | Trip conversation | Enterprise conversation |
|---|---|---|
| Raised and referenced | Raised around a booking and referenced by booking_ref, a text value copied from the order service. The value is a reference, not a foreign key, because the order service is a separate database and the conversation outlives any single order row. | Raised by enterprise staff inside the tenant and referenced by its own identifier only. It points at no external aggregate, so it carries no booking reference and no foreign key either. |
| When it closes | closed_at is set when a trip-completed event arrives, after a short grace window in which participants can add a final remark; after that window the conversation accepts no further messages. | An enterprise conversation never closes automatically. It remains open for the life of the enterprise relationship, and only the retention job removes it, under the enterprise policy. |
| Subject and external reference | subject is null and external_ref is null, because a trip conversation is classified by its booking_ref alone. | subject holds exactly one of two values, support or provider, with no third escape value. external_ref is a text value and never a foreign key: it holds provider_id for a provider conversation and, when the support case is known, support_case_id for a support conversation, so the CHECK constraint makes it mandatory only on a provider row. The ticketing tool remains the system of record for support cases. Section 3 uses external_ref to authorize provider staff against the provider id and to filter support conversations by case; this section states the handle and its purpose, and the authorization design itself stays with Section 3. |

The announcement is the third conversation type in the same table, not a separate table. An announcement is a broadcast: the tenant posts it to the travellers it concerns, and no participant row is created per traveller at send time. Read state is recorded lazily, when a traveller first opens the announcement, by inserting a participant row whose last_read_seq starts at zero. This produces one named authorization exception, stated here so that no later reader assumes a stored roster: announcement membership is a tenant rule, not a roster of participant rows, and Section 3 enforces it at subscribe time. Administrators reach announcement metadata through the same metadata views and hold no access to message content.

The reference columns follow the type: booking_ref appears only on a trip row, external_ref only on an enterprise row, and subject only on an enterprise row, and the type-conditional CHECK constraints in Section 2.3 enforce all three rules. One boundary the brief does not settle is what an announcement row may carry beyond its type. This section assumes announcement rows leave all three reference columns null, and flags that allocation as an assumption rather than treating it as a stated rule.

The three message kinds are distinguished in a second table. A user message carries its sender and its content. A system message is not stored as rendered text: it is stored as an event key, a JSONB parameter payload and a pinned template_version, and it is rendered per reader locale. An internal service note lives in its own table, has no client-facing path and carries no conversation sequence.

| Message kind | What the row stores | Client-facing path | Sequence and unread |
|---|---|---|---|
| user message | The sender's actor type and actor id, and the message body as written. | Read through the conversation timeline. | Takes the next per-conversation sequence number and counts toward unread. |
| system message | An event key, a JSONB parameter payload and a pinned template_version; the text is rendered at read time in the reader's locale. | Read through the same timeline as a user message. | Takes the same per-conversation sequence but is excluded from the unread derivation, so a badge counts human messages only. |
| internal service note | A payload written by staff for other staff, stored in the service_notes table. | No client-facing path at all. | Carries no conversation sequence and cannot create client-visible gaps. |

Three example system events are booking confirmed, driver en route and rating left. The full catalogue is shared with Section 4 and is not closed here.

Participants are stored with actor_type, which takes exactly four values: traveller, enterprise_staff, support_agent and provider_staff. Each participant row also carries the actor_id issued by the identity service and a display_name snapshot. The snapshot is refreshed by an identity-changed event, never on read, so rendering a conversation does not call the identity service once per reader. display_name is personal data held as a cache; an erasure request that reaches this table must rewrite or clear it.

## 2.2 Tenant isolation in the schema

Isolation between enterprise customers rests on two independent mechanisms. Every query carries tenant_id from the request context, and PostgreSQL row-level security policies enforce the same predicate inside the database. The two are deliberately redundant: if a query forgets its predicate, the policy returns zero rows instead of another enterprise's data, and if a policy is misconfigured, the application predicate still scopes the read.

The policies are enabled and forced on every table, so table owners obey them too, and the application connects as a non-owner role that holds no bypass. The tenant value is set with SET LOCAL inside each transaction and is cleared when the transaction ends. This matters under pgbouncer transaction pooling: a session-level variable set on a pooled connection would leak across tenants, whereas SET LOCAL cannot outlive its transaction.

One named exception exists. The outbox relay runs as a dedicated role granted BYPASSRLS, because it must read every tenant's unpublished rows, and that role holds access to the outbox table only and is never used on a request path. No other role bypasses the policies.

Every table carries tenant_id. The four child tables whose rows belong to one conversation (conversation_participants, conversation_sequence, messages and service_notes) reference their parent with composite foreign keys on (tenant_id, conversation_id), so the redundant tenant column is protected by the key rather than by convention. The other tables carry tenant_id without a parent edge, and Section 2.3 enumerates every declared foreign key and states why each undeclared edge is application-enforced. The same scoping is stated once as a PostgreSQL guarantee and carried beyond the database: every stored or published object is tenant-scoped, and the sentence names Redis keys, object-storage prefixes and Centrifugo channel names, whose enforcement details are stated in Section 3 and Section 5.

Administrators never read message content. They query metadata views that project conversation metadata without message bodies, and the admin role holds no SELECT on any content column. The audit trail is produced as metadata-level events recorded by the platform audit capability; this section defines no local audit table, and the event contracts are stated in Section 4.

## 2.3 The schema as commented SQL

The block below is the data model itself, written as commented SQL: ten tables in dependency order, with a two-hyphen comment on the line before every index stating why that index exists. The order is a drafting choice: the brief fixes neither the order of the tables nor the order of columns, keys and indexes within each table, and the block lists parents before children and indexes after the tables so the foreign-key edges read top to bottom. Identifiers are UUIDv7 values generated in the database through uuidv7() [16][17], which keeps them time-ordered without a round trip through the application; this relies on PostgreSQL 18.7 being available on all three managed clouds, which is assumption A1, so the version is stated as the target rather than as a fact. The schema is accessed through Kysely, with raw SQL permitted on the sequence and dedupe paths where the typed builder would obscure the locking and conflict semantics; that access-layer choice is assumption A6, and the messages and outbox repositories stay SQL-first if the platform mandates another ORM. Child partitions are not declared here: the maintenance job pre-creates them, as Section 2.6 describes.

```sql
-- Holds one row per conversation of any of the three types.
CREATE TABLE conversations (
    id           uuid        NOT NULL DEFAULT uuidv7(),
    tenant_id    uuid        NOT NULL,
    type         text        NOT NULL,
    booking_ref  text,
    subject      text,
    external_ref text,
    closed_at    timestamptz,
    created_at   timestamptz NOT NULL DEFAULT now(),
    PRIMARY KEY (tenant_id, id),
    CHECK (type IN ('trip', 'enterprise', 'announcement')),
    CHECK (subject IN ('support', 'provider')),
    CHECK ((type = 'enterprise' AND subject IS NOT NULL)
           OR (type <> 'enterprise' AND subject IS NULL)),
    CHECK (subject IS DISTINCT FROM 'provider' OR external_ref IS NOT NULL),
    CHECK (type = 'trip' OR booking_ref IS NULL),
    CHECK (type = 'enterprise' OR external_ref IS NULL)
);
-- booking_ref and external_ref are text references to the order service and
-- the ticketing tool and are never foreign keys. The CHECK constraints above
-- allow booking_ref only on trip rows and external_ref only on enterprise
-- rows, and announcement rows are identified by type alone with all three
-- reference columns null.

-- Holds one row per participant per conversation; announcement rows are
-- inserted lazily on first open with last_read_seq 0.
CREATE TABLE conversation_participants (
    tenant_id       uuid   NOT NULL,
    conversation_id uuid   NOT NULL,
    actor_type      text   NOT NULL,
    actor_id        uuid   NOT NULL,
    display_name    text   NOT NULL,
    last_read_seq   bigint NOT NULL DEFAULT 0,
    PRIMARY KEY (tenant_id, conversation_id, actor_id),
    FOREIGN KEY (tenant_id, conversation_id)
        REFERENCES conversations (tenant_id, id),
    CHECK (actor_type IN ('traveller', 'enterprise_staff', 'support_agent', 'provider_staff'))
);
-- display_name is a cache refreshed by an identity-changed event, never on
-- read. No separate role column is carried: actor_type discriminates the role
-- and a second column would duplicate it without a second use case.

-- Holds the per-conversation counter; the only row updated on every send.
CREATE TABLE conversation_sequence (
    tenant_id       uuid   NOT NULL,
    conversation_id uuid   NOT NULL,
    last_seq        bigint NOT NULL DEFAULT 0,
    PRIMARY KEY (tenant_id, conversation_id),
    FOREIGN KEY (tenant_id, conversation_id)
        REFERENCES conversations (tenant_id, id)
);
-- The counter is incremented with UPDATE ... RETURNING inside the send
-- transaction. It lives in this narrow table rather than on the wide
-- conversation row, so the hot update touches one short row and does not
-- rewrite conversation metadata.

-- Holds one row per message; partitions are pre-created by the maintenance job.
CREATE TABLE messages (
    id                uuid        NOT NULL DEFAULT uuidv7(),
    tenant_id         uuid        NOT NULL,
    conversation_id   uuid        NOT NULL,
    seq               bigint      NOT NULL,
    sender_actor_type text,
    sender_actor_id   uuid,
    kind              text        NOT NULL,
    body              text,
    event_key         text,
    params            jsonb,
    template_version  integer,
    created_at        timestamptz NOT NULL DEFAULT clock_timestamp(),
    PRIMARY KEY (tenant_id, conversation_id, id, created_at),
    FOREIGN KEY (tenant_id, conversation_id)
        REFERENCES conversations (tenant_id, id),
    UNIQUE (tenant_id, conversation_id, seq, created_at),
    CHECK (kind IN ('user', 'system')),
    CHECK (sender_actor_type IN ('traveller', 'enterprise_staff', 'support_agent', 'provider_staff')),
    CHECK ((kind = 'user' AND sender_actor_type IS NOT NULL
            AND sender_actor_id IS NOT NULL AND body IS NOT NULL
            AND event_key IS NULL AND params IS NULL AND template_version IS NULL)
        OR (kind = 'system' AND sender_actor_type IS NULL
            AND sender_actor_id IS NULL AND body IS NULL
            AND event_key IS NOT NULL AND template_version IS NOT NULL))
)
PARTITION BY RANGE (created_at);
-- On a partitioned table every unique constraint must include the partition
-- key [15], so the uniqueness constraint is written as (tenant_id,
-- conversation_id, seq, created_at). Within a month it is the backstop that
-- turns an allocator defect into a failed insert rather than two messages
-- sharing a sequence number. body is text with no database-side length limit:
-- the API contract carries the size cap, and text avoids a table rewrite when
-- that cap changes. The database encoding is assumed to be UTF-8; the brief
-- states no encoding, so the choice is an assumption. The client-supplied
-- idempotency key is not stored on this table; its guard lives in
-- message_idempotency (Section 2.8).

-- Holds internal service notes; there is no client-facing view and no API path.
CREATE TABLE service_notes (
    id              uuid        NOT NULL DEFAULT uuidv7(),
    tenant_id       uuid        NOT NULL,
    conversation_id uuid        NOT NULL,
    actor_type      text        NOT NULL,
    payload         jsonb       NOT NULL,
    created_at      timestamptz NOT NULL DEFAULT now(),
    PRIMARY KEY (tenant_id, id),
    FOREIGN KEY (tenant_id, conversation_id)
        REFERENCES conversations (tenant_id, id)
);
-- There is no seq column: a service note cannot consume the client-visible
-- sequence or create a gap in it.

-- Holds the send-idempotency guard; deliberately unpartitioned.
CREATE TABLE message_idempotency (
    tenant_id         uuid        NOT NULL,
    conversation_id   uuid        NOT NULL,
    sender_actor_type text        NOT NULL,
    sender_actor_id   uuid        NOT NULL,
    client_message_id text        NOT NULL,
    message_id        uuid        NOT NULL,
    seq               bigint      NOT NULL,
    created_at        timestamptz NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, conversation_id, sender_actor_id, client_message_id)
);
-- The guard cannot live on messages: every unique key on a partitioned table
-- must include the partition key [15], and the send scope is the conversation
-- and the sender, not the month. The row records the original message_id and
-- seq that a retry returns.

-- Holds one row per attachment, created at presign time and attached at send time.
CREATE TABLE attachments (
    id           uuid        NOT NULL DEFAULT uuidv7(),
    tenant_id    uuid        NOT NULL,
    message_id   uuid,
    object_key   text        NOT NULL,
    content_type text        NOT NULL,
    size_bytes   bigint      NOT NULL,
    status       text        NOT NULL DEFAULT 'pending_upload',
    scan_state   text        NOT NULL DEFAULT 'pending',
    created_at   timestamptz NOT NULL DEFAULT now(),
    PRIMARY KEY (tenant_id, id),
    CHECK (status IN ('pending_upload', 'uploaded', 'attached')),
    CHECK (scan_state IN ('pending', 'clean', 'infected', 'skipped'))
);
-- message_id is application-enforced inside the send transaction, not a
-- foreign key: a declarative key would drag created_at into every attachment
-- row because messages is partitioned by (tenant_id, created_at) [15].

-- Holds the transactional outbox; its semantics belong to Section 4.
CREATE TABLE outbox (
    id             uuid        NOT NULL DEFAULT uuidv7(),
    tenant_id      uuid        NOT NULL,
    aggregate_type text        NOT NULL,
    aggregate_id   uuid        NOT NULL,
    event_type     text        NOT NULL,
    payload        jsonb       NOT NULL,
    created_at     timestamptz NOT NULL DEFAULT clock_timestamp(),
    kafka_published_at timestamptz,
    centrifugo_published_at timestamptz
);
-- The relay runs as a dedicated role granted BYPASSRLS with access to this
-- table only; it is never used on a request path, and this is the one named
-- role exception to row-level security.

-- Holds one processed-event row per consumer; the primary key answers the duplicate lookup.
CREATE TABLE consumer_inbox (
    tenant_id     uuid        NOT NULL,
    consumer_name text        NOT NULL,
    event_id      uuid        NOT NULL,
    received_at   timestamptz NOT NULL DEFAULT clock_timestamp(),
    PRIMARY KEY (consumer_name, event_id)
);

-- Holds object keys whose rows are gone; the deletion job consumes the queue.
CREATE TABLE object_deletion_queue (
    id           uuid        NOT NULL DEFAULT uuidv7(),
    tenant_id    uuid        NOT NULL,
    object_key   text        NOT NULL,
    created_at   timestamptz NOT NULL DEFAULT now(),
    processed_at timestamptz
);
-- Keys are enqueued inside the same transaction that deletes the rows, so the
-- job never reconstructs keys from rows that no longer exist.

-- Row-level security is enabled and forced on every table, so owners obey it
-- too; the tenant comes from the per-transaction SET LOCAL setting.
ALTER TABLE conversations ENABLE ROW LEVEL SECURITY;
ALTER TABLE conversations FORCE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON conversations
    USING (tenant_id = current_setting('app.tenant_id')::uuid)
    WITH CHECK (tenant_id = current_setting('app.tenant_id')::uuid);
-- The same three statements are declared for the other nine tables.

-- Answers keyset reads forward and backward and the catch-up scan after a
-- reconnect, always inside one tenant.
CREATE INDEX messages_keyset ON messages (tenant_id, conversation_id, seq);
-- Serves retention range scans and lets the planner prune by month.
CREATE INDEX messages_retention ON messages (tenant_id, created_at);
-- Lists a tenant's conversations by kind without scanning the table.
CREATE INDEX conversations_by_type ON conversations (tenant_id, type);
-- Answers "the conversations this participant belongs to".
CREATE INDEX participants_by_actor ON conversation_participants (tenant_id, actor_id);
-- Answers "the attachments of this message" on the read path.
CREATE INDEX attachments_by_message ON attachments (tenant_id, message_id);
-- Gives the outbox relay one short work list per target: rows missing that target's stamp.
CREATE INDEX outbox_kafka_unpublished ON outbox (tenant_id, created_at) WHERE kafka_published_at IS NULL;
CREATE INDEX outbox_centrifugo_unpublished ON outbox (tenant_id, created_at) WHERE centrifugo_published_at IS NULL;
-- Gives the object-deletion job only the keys still pending.
CREATE INDEX deletion_queue_pending ON object_deletion_queue (tenant_id, created_at) WHERE processed_at IS NULL;
-- Answers internal inspection of one conversation's notes in order.
CREATE INDEX service_notes_by_conversation ON service_notes (tenant_id, conversation_id, created_at);
```

The unique constraint on message_idempotency already supplies the index that answers a send-retry lookup, so no separate index statement is declared for that table. Workers claim outbox and deletion-queue rows with FOR UPDATE SKIP LOCKED [33], so two workers never process the same row. Object by object, the invariants are enforced as follows: composite foreign keys and row-level security policies enforce tenancy, the uniqueness constraint on messages enforces the gapless sequence, the unique constraint on message_idempotency enforces one message per client key, and the attachment-to-message reference is application-enforced inside the send transaction.

The declared foreign-key edges are exactly four: conversation_participants, conversation_sequence, messages and service_notes each reference conversations on (tenant_id, conversation_id). Six references are left undeclared instead of being declared. message_idempotency.conversation_id carries no foreign key, because the guard is scoped to the sender and the client key and the table is deliberately unpartitioned rather than a child of the conversation store, and message_idempotency.message_id is a copy of the identifier a retry returns rather than a second parent edge: a declared key would have to target the partitioned messages key and would drag created_at into the side table. outbox.aggregate_id is polymorphic: aggregate_type decides whether it names a conversation or another aggregate, so no single parent key can receive it. attachments.message_id is application-enforced inside the send transaction, for the partition-key reason stated above. attachments.object_key names an object in storage, not a row, so it has no parent row to reference, and object_deletion_queue.object_key names an object in storage for the same reason. The outbox, the object-deletion queue and message_idempotency also declare no primary key: for the two queues the work item is the unit of identity and the partial indexes give the workers their access path, while message_idempotency's identity is its unique send key (tenant_id, conversation_id, sender_actor_id, client_message_id) rather than a surrogate id. The brief does not state which references must be declarative, so the six undeclared references are held as an assumption rather than presented as a requirement.

A newly onboarded tenant starts with zero rows in every table, and every constraint, index and policy above holds vacuously on that state. The brief does not state any seeding, backfill or bootstrap step for a new tenant, so this section assumes there is none and that the first conversation is created through the ordinary conversation creation path.

## 2.4 Attachments

Attachment bytes live in private object storage: no bucket is public, and the only access paths are the presigned URLs this service issues.

An attachment is recorded as one row per file, created when the presigned upload URL is issued: the row starts in status pending_upload, carries the tenant_id, the object key, the declared content type and size, and a null message_id. The status advances to uploaded only after the service confirms the object exists by issuing a HEAD request against the storage backend at send time, never on a client claim, because the claim is exactly what the service is verifying. The status advances to attached inside the send transaction that writes the message, which is the point where the attachment acquires its message_id. An orphan sweep deletes rows that never reached attached past a time-to-live and removes their objects, so an abandoned upload does not accumulate in the bucket.

The in-flight upload cannot live in a cache. Redis loss would strand objects in the bucket with no row that knows about them, so the intent row in PostgreSQL is the record that makes the two-phase upload recoverable.

A message carries zero to many attachments. The reference from the attachment row to its message is application-enforced inside the send transaction and is not a foreign key, because messages is partitioned by (tenant_id, created_at) and an enforced key would drag created_at into every attachment row (Section 2.3) [15]. What is lost is declarative integrity on that edge; the index on (tenant_id, message_id) still answers the attachments-for-message question.

scan_state takes four values: pending, clean, infected and skipped. A pending attachment is visible to the conversation but not downloadable, because the sender needs the confirmation that the upload arrived while the bytes remain unscanned; a clean attachment is downloadable; an infected attachment is never downloadable; and skipped marks content that a policy excludes from scanning. The gate sits where the presigned GET is issued, and Section 3 owns it: no download URL is issued unless scan_state is clean.

Retention deletes attachments in two phases. The retention transaction deletes the message and attachment rows and, in the same transaction, enqueues the object keys into object_deletion_queue, so the deletion job never has to reconstruct keys from rows that are gone. An object-deletion job consumes the queue with FOR UPDATE SKIP LOCKED, so two workers never process the same row [33]. A periodic reconciliation sweep compares bucket listings against live rows to find objects whose rows escaped the queue or rows whose objects never existed; Section 5 owns its metric and alert. Selectel has no bucket lifecycle rules, so the application owns object deletion on every cloud rather than delegating it to storage; that provider statement is held as an assumption rather than cited, since the brief settles it nowhere.

## 2.5 Presence

Presence has no PostgreSQL table and no persisted row. It maps to the Centrifugo presence API, which is backed by Redis and is ephemeral, best-effort and never a source of truth: a subscriber that disconnects is absent within the presence time-to-live, and the message record in PostgreSQL remains the only durable account of who said what. A last_seen-style column is rejected because it would duplicate Centrifugo's presence, add a write per heartbeat and contradict the Redis responsibility split stated elsewhere in this specification. Section 3 owns presence authorization and the channel permissions that accompany it.

## 2.6 Partitioning and the monthly row estimate

The messages table is partitioned by range on created_at, with one partition per month [15]. This is the primary scheme: a message's retention lifetime is bounded by its month, partition pruning follows the keyset read path's time bound, and retention can work a month at a time. The enterprise-customer dimension that the brief requires is served by tenant-leading indexes on every access path rather than by a second partition dimension: every index on messages begins with tenant_id, so a query always prunes within the tenant's slice and the enterprise dimension never becomes a partition-maintenance problem of its own.

Subpartitioning is rejected on leaf-count arithmetic, and the arithmetic is stated here so the rejection is auditable. Twelve months of live data plus a few pre-created months ahead gives about fifteen monthly leaves. Hashing each month by tenant into, say, sixteen buckets would multiply that to about two hundred and forty leaves, which approaches and crosses the practical cap of well under one hundred leaves per partitioned table, at which planning overhead grows and the maintenance job has an order of magnitude more objects to create [15]. No second dimension is worth that cost at this volume.

Partitions are pre-created by the maintenance job; no unbounded DEFAULT partition exists, so a write that falls outside the calendar fails loudly instead of silently landing in a catch-all that bypasses pruning and retention. Retention removes data by row deletion under the enterprise policy; it never depends on a partition drop alone, because the policy is per enterprise and the partitions are shared by every tenant.

Partition maintenance runs through pg_partman with pg_cron or an application scheduler behind one maintenance port: the same job creates children ahead of time and applies retention, and the mechanism differs by cloud [40][41][42][43]. Which scheduler executes it is assumption A2; the specification describes one job behind one port rather than a per-cloud decision. The version relied on is PostgreSQL 18.7, which is assumption A1, and the partitioning rules cited are PostgreSQL's documented unique-key and pruning rules [15].

The monthly row estimate is a rounded order-of-magnitude figure with its derivation visible. Trips per month are about 25,000, consistent with roughly 300,000 trips a year; about three messages are expected per trip conversation; and about one trip in two opens a conversation, giving about 37,500 trip messages per month. The enterprise-conversation term adds about 60,000 support and provider conversations per month across roughly 300 enterprise customers, at about two messages each, giving about 120,000. The total is 37,500 trip messages plus 120,000 enterprise messages, 157,500 in total, rounded to the A10 planning anchor of about 150,000 per month, or about 5,000 per day on average, which is consistent with the order of magnitude recorded in the research for this service. That figure is assumption A10: a rounded planning estimate, not a measurement, and Section 5 replaces it with peak-aware arithmetic. Section 2 derives no peaks and no throughput figures; the estimate exists only to justify monthly partitions and the leaf count above.

## 2.7 Message ordering

Ordering is a per-conversation counter held in the narrow conversation_sequence table. The send transaction takes the next value with a single UPDATE ... RETURNING statement, so the sequence is assigned under the same lock as the insert and two concurrent sends cannot receive the same number [50]:

```sql
UPDATE conversation_sequence
   SET last_seq = last_seq + 1
 WHERE tenant_id = $1
   AND conversation_id = $2
RETURNING last_seq;
```

The counter starts at zero for a new conversation, and the first message write creates the counter row inside the same transaction before it increments: the write inserts the conversation_sequence row with its declared default of zero when no row exists; an insert that finds a row already present leaves it untouched, and the UPDATE ... RETURNING above then yields sequence one for the first message. An empty conversation carries no message rows and no counter row until the first message write. Participant rows are separate and follow the conversation type: a trip conversation is created with its traveller row, an enterprise conversation with its creating member and any initial participants, and an announcement gains a reader's row only on first open, as Section 2.1 states. The brief states neither the starting value nor the width of the counter, nor how an empty conversation is represented, so three items are held as assumptions: the start is zero, the width is the bigint the column declares, and the initial state is the empty row with every default at zero rather than a seeded row.

The write order inside the send transaction is fixed. The message row and the outbox row both take created_at from clock_timestamp(), and both are written after the counter UPDATE ... RETURNING returns, so the counter row lock orders them across concurrent sends: within one conversation, created_at order equals seq order. Section 4.5 relies on that equality when it claims the outbox in created_at order.

Messages are then ordered by (conversation_id, seq), and a server timestamp is never the ordering key. A timestamp alone breaks ordering in three ways: clock skew between application instances can give a later write an earlier timestamp; equal timestamps provide no total order, so two readers can disagree about which message came first; and a client cursor built on timestamps can skip or replay rows when a clock moves backwards or a timestamp repeats.

The client-visible sequence is gapless except when retention or erasure has deleted rows. That exception is usable rather than inconvenient: a hole in the sequence is an integrity signal for Section 3's catch-up, which can distinguish messages missing from a page from a page that is simply short.

Pagination uses keyset on (conversation_id, seq); offset pagination is rejected because it skips or duplicates rows when new messages arrive between pages [54]. System messages consume the same per-conversation sequence and appear in the same keyset pages, but they are excluded from the unread derivation, as Section 2.1 states. The idempotency uniqueness guard does not live on this partitioned table; Section 2.8 explains where it lives and why.

## 2.8 Send idempotence

Every send carries a client-supplied idempotency key, scoped per sender and per conversation, and the uniqueness guard is kept in the unpartitioned message_idempotency side table rather than on the partitioned messages table. The key is treated as an opaque string with a stated maximum length, and that length is an assumption: the brief does not fix the shape of the key, so the API contract enforces the cap. The behaviour on retry is exact: a retry with the same key returns the original message, with the same message_id and the same seq, rather than an error or a duplicate.

The unique constraint on (tenant_id, conversation_id, sender_actor_id, client_message_id) resolves a concurrent duplicate: the second insert of the same key conflicts, the send path reads the stored row, and it returns the stored message_id and seq. The exact interleaving of two concurrent first sends under one key is not stated in the brief, so this specification assumes the losing insert reads the committed winner; that edge is flagged as an assumption. How long dedupe rows are kept is settled in Section 3 before it is cited here, so this section states no retention number.

## 2.9 Conversation-level read receipts

Read state is one last_read_seq cursor per participant per conversation. Per-message read receipts are rejected because they would multiply rows and writes by participants times messages, while a single cursor gives the same unread answer at constant cost [51][52].

Advancement uses a monotonic update with GREATEST, so an out-of-order or repeated advance never moves the cursor backwards:

```sql
UPDATE conversation_participants
   SET last_read_seq = GREATEST(last_read_seq, $3)
 WHERE tenant_id = $1
   AND conversation_id = $2
   AND actor_id = $4;
```

The write cost is one in-place update of one participant row per advance, not one row per message read: storage stays constant per participant per conversation, and write volume scales with read events rather than with messages. Advances are coalesced to a bounded cadence, for example when the conversation is opened and when the reader reaches the end of the list, so a fast scroll produces a few updates rather than one per message; the exact interval is owned by Section 3's API contract and stated there. The unread derivation counts messages whose seq is greater than last_read_seq and excludes system messages, so a badge counts human messages only. An announcement participant row is inserted lazily on first open with last_read_seq zero, so the same cursor answers unread for announcements without a second mechanism.

The cursor starts at zero for a participant who has never read, because the column defaults to zero on insert. The brief states neither the initial cursor nor the width of the cursor, so both are held as assumptions: a never-read participant starts at zero, and the bigint the column declares is wide enough for every sequence value the conversation can produce.

## 2.10 Retention and deletion posture

Retention physically deletes rows and enqueues the object keys of attachments in the same transaction; there are no deleted_at columns and no tombstone rows. Erasure semantics remain an open question carried to Section 6: the brief does not settle what a legal erasure request must remove, and crypto-shredding, if chosen, is a key-level change rather than a row-level one, so the schema commits to neither.

Soft delete and content tombstoning are rejected because they pre-commit to a mechanism the brief defers and invent product behaviour the brief does not specify. The only writer that deletes messages is the retention job, under the per-enterprise policy; the service itself closes conversations through closed_at but never deletes their content.

## 2.11 Decisions table

Every decision this section takes is recorded below with the cost it accepts.

| Decision | Choice | What we lose |
|---|---|---|
| Tenant isolation | An application predicate in every query plus forced row-level security policies that enforce the same predicate | Defence in depth costs a policy evaluation on every row access and requires the non-owner role and per-transaction tenant setting to be operated correctly on every pooled connection |
| Tenant keys | tenant_id on every table and composite (tenant_id, conversation_id) foreign keys | The tenant column is redundant in every child row, and a mis-set tenant value fails at the constraint rather than at review time |
| Cross-store tenancy | Every stored or published object is tenant-scoped, with Sections 3 and 5 covering Redis keys, object-storage prefixes and Centrifugo channel names | The invariant is stated once here and must be re-checked in three later sections and in every new store the service adopts |
| Administrator access | Metadata views projecting conversation metadata without message bodies, and no SELECT on content | Administrators cannot answer a content question without a separate audited break-glass path, which is a support cost |
| Audit trail | Metadata-level audit events recorded by the platform audit capability, with no local audit table | Audit lives in another capability, so a local investigation depends on the platform's event retention still holding the records |
| Conversation table shape | One conversations table with a type discriminator carrying trip, enterprise and announcement | Nullable columns and type-conditional CHECK constraints per type, and less freedom to diverge each type's storage later |
| Booking reference | booking_ref as text, never a foreign key | Nothing in the database stops a booking reference the order service never issued; that validation lives in the API |
| Enterprise subject | subject with exactly support and provider and no escape value | Adding a third subject later is a schema migration plus an authorization change in Section 3 |
| External reference | external_ref as text, never a foreign key, holding provider_id or support_case_id | No referential integrity against the provider registry or the ticketing tool, so a renamed id is handled by integration rather than by the key |
| Conversation closing | closed_at set by the trip-completed event plus a grace window, and enterprise conversations never closing automatically | A lost trip-completed event leaves a conversation open, so closure needs a reconciliation sweep rather than being transactionally certain |
| Announcements | Broadcast announcements with no per-traveller roster and lazy read rows | One named authorization exception, membership as a tenant rule, that Section 3 must implement and test on its own path |
| Participant identity | actor_type plus actor_id with a display_name snapshot refreshed by an identity-changed event | The snapshot can lag an identity change, and erasure must rewrite or clear a cache that is otherwise personal data |
| System messages | Event key plus JSONB parameters plus a pinned template_version, rendered per reader locale | Rendering depends on a template catalogue and its versions, so a template defect reaches every reader of that message at once |
| Internal notes | service_notes in its own table, with no sequence and no client path | Answers about a conversation span two tables, and internal notes cannot be searched with the same queries as messages |
| System-event catalogue | The catalogue is shared with Section 4 and not closed here | Neither section owns the list alone, so a change needs agreement between them and carries into Section 6's audit |
| Unread derivation | System messages consume the sequence but never count as unread | The unread query carries a second predicate, and every client must apply it consistently |
| Message ordering | Per-conversation counter in conversation_sequence, incremented with UPDATE ... RETURNING | Every send takes a row lock on the counter, serialising sends within a conversation and capping that conversation's write rate |
| Send idempotence | A client key scoped per sender and conversation, guarded by the unpartitioned side table | Dedupe rows live outside the partitioned store, so pruning them is a separate job with a retention period Section 3 must set |
| Attachment upload | An intent row created at presign time with status pending_upload and a null message_id | One HEAD request per attachment on the send path and a scheduled orphan sweep whose time-to-live must be tuned |
| Attachment reference | An application-enforced reference from attachments to messages, with a lookup index | No declarative foreign-key integrity on that edge, so a wrong message_id is possible if the send transaction has a defect |
| Attachment scanning | scan_state with pending, clean, infected and skipped, gating presigned GETs | An unscanned or policy-excluded attachment is visible but not downloadable, which becomes a support question each time it happens |
| Attachment deletion | Two-phase deletion through object_deletion_queue with a reconciliation sweep | The bucket can briefly hold objects whose rows are gone, and reconciliation is an extra job and alert to operate |
| Presence | Centrifugo presence over Redis, with no persisted row | Presence disappears when Redis restarts, and no query can ask who was online at a past moment |
| Outbox boundary | The outbox DDL in Section 2, with relay, ordering, key and retention in Section 4 | Two sections own one table's contract and must agree on the column list through every change |
| Deletion posture | Physical deletion with no tombstone, and erasure as an open question for Section 6 | The schema cannot answer a legal erasure request by itself, and choosing crypto-shredding later becomes a key-management project |
| Row estimate | About 150,000 messages per month, derived from stated terms and flagged as assumption A10 | The figure is a planning assumption that Section 5 replaces, and a wrong order of magnitude changes partition sizing but not the design |
| Partitioning | Monthly RANGE on created_at with tenant-leading indexes, pre-created partitions and no DEFAULT partition | Cross-tenant reporting scans every month's partitions, and a missed pre-creation fails writes rather than spilling into a catch-all |
| Identifiers | UUIDv7 generated by the database's uuidv7() function | Application code cannot sort on the raw id across generators, so every ordering path must use seq rather than id |
| Read cursor | last_read_seq per participant per conversation, advanced monotonically | No per-message read state exists, so a request for "who read this message" would need a new design |
| Pagination | Keyset on (conversation_id, seq), with offset pagination rejected | No page numbers and no random access to an arbitrary page, which some administrative interfaces would ask for |
| SQL access | Kysely with raw SQL on the sequence and dedupe paths, under assumption A6 | If the platform mandates another ORM, the two raw-SQL paths and every typed query must be rewritten or wrapped |
| Partition maintenance | pg_partman with pg_cron or an application scheduler, under assumption A2 | The scheduler differs per cloud, so the maintenance port is the only stable abstraction and each cloud needs its own wiring test |

# 3. API and Contracts

This section fixes the REST contract and the realtime contract that Sections 4 and 5 build on. It states the contract conventions, the route surface with the authorization rule each route applies, the pagination contract, the single error format with its business codes, the rate limits, the Centrifugo channel design with its authorization and recovery rules, the versioning stance against the public B2B API, and an OpenAPI excerpt of the six routes that carry the essential surface.

## 3.1 Contract conventions

The contract is JSON over the base path `/v1`. Actor identity is resolved by the gateway or by the backend, and the tenant comes from the request context rather than from a path segment or a header, so a caller cannot select another enterprise by naming it in a request. The participant-only visibility promise of Section 1 is the rule the authorization column of the route table applies: a conversation is readable only by its participants, and a denied read is indistinguishable from a resource that does not exist. Two client rules make additive evolution safe: clients ignore unknown fields, and cursors are opaque strings produced by the service and never constructed or interpreted by clients.

Outcomes are carried by HTTP status codes with one meaning each: 200 for a successful read, 201 for a successful creation or send, 204 for a successful read advance, 400 for every validation failure, 401 for an unauthenticated call, 403 for a role-denied action on a resource the caller can already see, 404 for every denied read, 409 for a conflict with the resource's state, 429 for throttling and 503 for a dependency outage. The full business-code catalogue and its retryable flags are stated in 3.4.

## 3.2 REST resources and routes

The route table below is the full contract: seven routes, the six excerpted in 3.9 plus conversation creation. The tenant always comes from the request context, and the path carries only the conversation and attachment identifiers, never the tenant and never a role; the authorization column names the rule each route applies, and every denied read returns the same 404 response so that a conversation's existence is never disclosed.

| Method | Path | Success | Authorization |
|--------|------|---------|---------------|
| GET | /v1/conversations | 200 | Any authenticated actor; the list is scoped by the tenant from the request context and returns the conversations the caller may read under the read rule: participation for trip and enterprise conversations, the tenant-membership rule for announcements, the external_ref scope for provider staff |
| POST | /v1/conversations | 201 | The enterprise_staff role only |
| GET | /v1/conversations/{conversationId}/messages | 200 | The read rule: a conversation_participants row for trip and enterprise conversations, the tenant-membership rule for announcements, the external_ref scope for provider staff |
| POST | /v1/conversations/{conversationId}/messages | 201 | The participant write rule; a closed trip conversation and an announcement are rejected |
| POST | /v1/conversations/{conversationId}/read | 204 | Any participant of the conversation; for an announcement the tenant-membership rule, and the first call inserts the caller's participant row |
| POST | /v1/attachments | 201 | Any authenticated member of the tenant; the intent is tenant-scoped |
| GET | /v1/conversations/{conversationId}/attachments/{attachmentId}/download | 200 | The read rule plus the attachment-to-conversation join and the scan gate |

Conversation creation, `POST /v1/conversations`, is restricted to the `enterprise_staff` role. Validation is per type: subject is mandatory when type is enterprise, external_ref is mandatory when subject is provider, and an announcement row carries no references; type=trip is rejected by the contract rather than silently ignored, because trip conversations are created by the trip-booked event from the order service (Section 4), one row per trip even when it never carries a message. Travellers cannot create conversations; they write into trip conversations during the trip and the grace window, and a problem outside an open trip conversation goes to the ticketing tool, which stays the system of record and is out of this API's scope. The creation route is part of the full contract and deliberately outside the six excerpted routes.

Creation provisions the initial membership in the same transaction. For an enterprise conversation the request accepts an optional initial participant list of enterprise_staff actor ids, each resolved within the tenant; the transaction inserts the creating enterprise_staff member as the first participant and then every listed participant, and it emits participant.added on the outbox per inserted row. Announcement creation inserts no participant: its membership is the tenant-membership rule, and a reader's row is materialised on the first open as the read route states.

An announcement's content ships with the conversation. A `POST /v1/conversations` with `type=announcement` carries the content and creates the conversation row, its first message and the counter row in one transaction, so an announcement exists fully formed or not at all and no empty announcement state exists. The conversation is never writable afterwards and no authorization path grants write on it; a send attempt returns 409 with `announcement_read_only`, kept distinct from `conversation_closed` because one is a permanent property of the type and the other is a state a trip reaches. A correction is a new announcement.

The send body carries the message text and the attachment ids. The `Idempotency-Key` header is required, an opaque string of at most 255 characters, and the cap is flagged as an assumption because the brief fixes no key shape. Dedupe rows are retained 24 hours after creation and are pruned by the same scheduled job family as the orphan sweep, so the route cites a 24-hour retention window; after pruning, the key is unknown and a retry creates a new message. Every successful outcome, including a same-key retry, returns 201 with the identical body, carrying the same `message_id`, the same `seq` and the same `created_at`, and no replay header. A request that reuses the key with different content returns 409 with `idempotency_conflict`, decided by comparing the stored message body or attachment-id set. Callers dedupe on `message_id` because the realtime channel can deliver the message before the HTTP response returns.

The send path never calls Centrifugo. The message row, the attachment transitions and the outbox row commit together in one transaction, and the outbox relay publishes to the realtime channel afterwards at least once, so a 201 means durable and realtime delivery is eventual. The request fails only when durable persistence fails: a database outage returns 503 with `service_unavailable`, and a storage HEAD failure on an attachment returns 503 with `storage_unavailable`, both retryable, with the message not created and the sequence unchanged because the transaction rolls back. Section 4 owns the relay cadence, and its flows table gains the realtime-publish consumer row this split requires.

Upload presign, `POST /v1/attachments`, is flat and tenant-scoped: it takes `content_type` and `size_bytes` and returns `attachment_id`, `upload_url`, `expires_at` and `required_headers`. The intent records no uploader because the schema has no uploader column, and the ownership limit is stated plainly: any same-tenant member who learns an intent id could attach the uploaded object to their own message, bounded by UUIDv7 unguessability and by the fact that attaching grants no read access. The send transaction validates that each attachment id is in the tenant, is uploaded after a HEAD of the object, and is not already attached, then sets the status to attached. The content-type allowlist is closed (`image/jpeg`, `image/png`, `image/webp` and `application/pdf`) because the scan pipeline and the in-app rendering depend on a fixed set; an attachment is capped at 25 MiB and a message at 10 attachments, and both caps, with the rest of the resource limits, are flagged together as assumption A9 and stated as configuration. An unsupported content type and an over-size attachment are 400 validation cases in the catalogue of 3.4.

Download is conversation-scoped: `GET /v1/conversations/{conversationId}/attachments/{attachmentId}/download` verifies the caller's read access by the same rule as the timeline, verifies that the attachment's message_id belongs to a message of that conversation through the messages primary-key prefix, and issues the URL only when status is attached and `scan_state` is clean. An attachment in an announcement is reachable by the same tenant rule that lets a traveller read the announcement. A download attempted before the scan is clean returns 409 with `attachment_not_ready`, and a caller without the read rule receives the same 404 as a conversation that does not exist. This route is where Section 2.4's scan gate is enforced.

Read state advances through `POST /v1/conversations/{conversationId}/read`. The body carries the read position and advances the caller's `last_read_seq` cursor; the update is monotonic through GREATEST, so an out-of-order or repeated call never regresses the cursor, and a position above the conversation's last sequence is clamped server-side to that sequence rather than rejected, which keeps the endpoint free of a new error code and is flagged as an assumption. The response is 204. For an announcement the first call also inserts the caller's participant row with `last_read_seq` zero, the lazy materialisation of Section 2.1, and emits no event. The coalescing cadence, at most one call per participant per conversation in any 10-second window plus one when the conversation is opened and one when the reader reaches the end of the list, is a client contract rather than a server-side rate limit: the server accepts any cadence and a client that violates the cadence costs writes but breaks nothing, and Section 2.9's write-cost bound becomes this concrete number.

## 3.3 Pagination

Both lists paginate by keyset and never by offset. The timeline pages by keyset on `(conversation_id, seq)`, answered by the messages index Section 2.7 declares on the same columns; the conversation list pages by a cursor on the conversation id in descending order, answered by the `(tenant_id, id)` primary key of the conversations table, which already clusters each tenant's rows, because the table carries no last-activity column to order by. The list relies on UUIDv7 identifiers being time-ordered, which makes a descending id order newest-first, and that ordering is flagged as an assumption because the brief does not state which key the list should use.

Offset pagination is rejected on two grounds. A read degrades as the offset grows, because the database walks and discards every skipped row before returning the page; and an insert or a delete that lands before the page shifts the window, so rows are skipped or repeated between consecutive pages [54]. Keyset reads stay stable under concurrent writes because the cursor names a position rather than a count, and both directions of travel answer on the same index.

The cursor contract is one contract for every list. A cursor is an opaque string produced by the service: clients never construct or interpret one, and a cursor never carries authority, because the conversation comes from the path and the tenant from the request context, so a cursor encodes a position only. An undecodable or foreign cursor returns 400 with `invalid_cursor`. Both lists accept two query parameters: `cursor`, optional, and `limit`, an integer from 1 to 100 with a default of 50. No page-number parameter and no total count exist on either list.

A successful page returns an `items` array and a `next_cursor`; the `next_cursor` is absent on the last page. An empty conversation or an exhausted page returns 200 with an empty `items` array and no `next_cursor`, and that empty-result shape is flagged as an assumption because the brief does not state it. The same cursor contract serves the timeline read and the REST catch-up that 3.7 describes after a failed realtime recovery.

## 3.4 Errors and business codes

Every REST error uses one format, the problem details media type `application/problem+json` defined by RFC 9457 [56]. The standard members carry the general shape: `type` is a stable documentation URI per problem kind, `title` a short summary, `status` the HTTP status code, `detail` an occurrence-specific sentence and `instance` a URI reference for the occurrence. Three extension members complete the envelope: `code`, the stable business code a client switches on; `retryable`, a boolean stating whether the request may be retried; and `request_id`, the identifier that ties the response to its trace.

One schema is reused by every route, and the OpenAPI excerpt in 3.9 attaches one example error to each of its six operations. The `detail` member never exposes internals such as stack traces, SQL or internal hostnames, and `request_id` is the only correlation handle a caller needs. Business codes stay independent of the wire shape, so an adapter that maps this envelope onto a different platform convention is mechanical. A bespoke envelope was rejected because it would invent a format next to an unverified platform convention and force bespoke client adapters if the platform already speaks problem details.

The example below is a denied read. The response line states the 404 status, and the header states the media type the body carries.

```http
HTTP/1.1 404 Not Found
Content-Type: application/problem+json
```

```json
{
  "type": "https://docs.example.com/problems/not-found",
  "title": "Not Found",
  "status": 404,
  "detail": "No conversation with this identifier is accessible to the caller.",
  "instance": "/v1/conversations/0193a6f2-7c4e-7b2a-9e51-2f4f0f7a1c31/messages",
  "code": "not_found",
  "retryable": false,
  "request_id": "0af7651916cd43dd8448eb211c80319c"
}
```

The documentation host in the `type` member is a placeholder, flagged as an assumption: the final documentation location is a platform decision, and once published the URI must stay stable per problem kind, so only the host is provisional.

The catalogue below is the complete set of business codes. Each row states the HTTP status the code travels with, whether the call may be retried, and the meaning the code carries.

| Code | Status | Retryable | Meaning |
|------|--------|-----------|---------|
| validation_failed | 400 | no | The request body, query or headers failed validation and the `details` extension lists the offending fields |
| invalid_cursor | 400 | no | The cursor cannot be decoded for this collection |
| idempotency_key_required | 400 | no | The send route received no `Idempotency-Key` header |
| message_too_long | 400 | no | The message body exceeds the 10,000-character cap |
| attachment_too_large | 400 | no | An attachment exceeds the 25 MiB cap |
| unsupported_content_type | 400 | no | The declared content type is outside the allowlist |
| unauthenticated | 401 | no | The request carries no valid credentials |
| forbidden | 403 | no | The caller's role does not permit the action on a resource the caller can already see |
| not_found | 404 | no | The resource does not exist or is not accessible to the caller; the single denied-read code |
| conversation_closed | 409 | no | The trip conversation has closed and new messages are not accepted |
| announcement_read_only | 409 | no | The announcement conversation is permanently read-only |
| idempotency_conflict | 409 | no | The `Idempotency-Key` was reused with different content |
| attachment_not_ready | 409 | no | The attachment is not downloadable because it is not attached or the scan is not clean |
| rate_limited | 429 | yes | A rate limit was exceeded and `Retry-After` states the wait in seconds |
| internal_error | 500 | yes | An unexpected failure occurred and the request may be retried |
| service_unavailable | 503 | yes | A required dependency, including the database, is unavailable |
| storage_unavailable | 503 | yes | Object storage could not be reached while validating an attachment |

The catalogue is closed and additive within `/v1`: a code may be added but never removed, retyped or repurposed, and 3.9 references the exact codes its examples use. The `retryable` flag governs retry behaviour. A client retries a call only when the flag is true, and a send is retried only with the original `Idempotency-Key`, because a fresh key would create a second message rather than replay the first. A client that receives a code it does not know renders a generic failure and logs the code together with `request_id`; it never interprets the code by string matching, so a code added after the client shipped is still renderable by it.

The status boundary is fixed. Every request-validation condition returns 400 with its per-condition code and a `details` extension member listing the offending fields: unparseable JSON, a missing or malformed required field, an undecodable cursor, a body over the 10,000-character cap, an unapproved content type and an attachment over the 25 MiB size limit each carry their own code from the catalogue. Request validation is expressed with class-validator DTOs on the NestJS handlers [47], so every validation condition in the contract maps to its per-condition business code rather than to a generic failure. A client therefore has one validation path and one place to read the offending fields.

Every denied read returns 404 with the single `not_found` code. Cross-tenant access, access by a non-participant and a provider `external_ref` mismatch are indistinguishable in status and body, so the response is not an existence side channel. The `forbidden` code is reserved for a role denial on a resource the caller can already see, and a non-staff caller on `POST /v1/conversations` is the example. The remaining families keep their decided meanings: 409 carries the four conflicts, 429 carries `rate_limited`, 401 carries `unauthenticated`, 503 carries `service_unavailable` and `storage_unavailable` for the durability failures of the send path with both retryable, and 500 carries `internal_error`, retryable.

The envelope is the platform's assumed convention, flagged here at the point of reliance as assumption A8: the existing public B2B API's error format is unverified, and compatibility with it is pending platform-team confirmation. One error surface sits outside this envelope. The subscribe proxy's deny is a small code-and-message object delivered by the Centrifugo SDK rather than by the REST layer, and 3.6 states its shape and its range of codes.

## 3.5 Rate limits

Per-user and per-tenant limits apply to exactly two writes: message send and upload presign. Both are enforced with the Redis-backed fixed-window limiter the stack names [48], with one window keyed by user and one keyed by tenant, so a single caller and a single enterprise each carry an independent budget. No other route carries a server-side limit.

A fixed window counts the calls made inside a fixed interval and resets the count when the interval ends. The contract states the window semantics because a client needs them to interpret a throttle, and it names the limiter implementation because the retry information is derived from that implementation's response rather than recomputed by the API.

A throttled call returns 429 with the `rate_limited` code and `retryable` true. The `Retry-After` header states the wait in integer seconds, derived from the limiter's remaining window time as `msBeforeNext / 1000`, so the caller learns when the next attempt can succeed instead of guessing a backoff. The 429 status and the `Retry-After` header are defined by RFC 6585 [59].

Reads and subscribes stay unthrottled on purpose. The timeline read is the correctness fallback after a failed realtime recovery, and a limiter that strangles a reconnect turns a recoverable gap into a visible failure; 3.7 states that recovery path. Throttling therefore guards the operations that create durable state, not the operations that repair a client's view.

When the limiter's Redis is unreachable, the limiter fails over to a per-process in-memory limiter. The global limits are then relaxed per process rather than suspended: each process enforces the same window locally, so a caller may exceed the global limit by the number of running processes during the outage, and no single process can block all legitimate traffic on its own. Section 5 owns the Redis-unavailable risk and states the operational response.

The limit values are configuration, and the proposed defaults are flagged with assumption A9: 30 sends per minute per user, 300 sends per minute per tenant and 30 upload presigns per minute per user. These are policy proposals the platform team must confirm rather than measured requirements. They move together with the caps stated in 3.2, so a change to one set is reviewed against the other.

Section 5 validates the defaults against the traffic arithmetic and may revise them without changing this contract, because the numbers are configuration rather than part of the wire shape.

Two alternatives were rejected. Throttling every route would put the limiter in front of the very path that recovers missed messages, so a reconnect during an incident would fail exactly when it matters. Send-only throttling would leave an unthrottled presign route able to mint intent rows and presigned uploads up to the tenant quota, so it would protect the message table while leaving the storage path open.

## 3.6 Realtime channels and authorization

Realtime runs in one namespace named `conv`, and every channel carries the tenant and the conversation inside its name: the namespace `conv`, then the tenant id, then the conversation id, colon-separated.

```text
conv:<tenantId>:<conversationId>
```

Centrifugo takes the namespace from the part before the first colon [10], and the subscribe proxy resolves the conversation type from the channel name, so one static namespace serves every tenant. Per-tenant namespaces are rejected because namespaces are static configuration [10]: onboarding a new enterprise would become a configuration change of the realtime server, and the tenant id already travels inside the channel name where the proxy reads it.

Clients connect over WebSocket through Centrifugo. The connection JWT is presented when the WebSocket connection opens, and every subscribe on that connection is authorized by the subscribe proxy, so identity is established once per connection and authorization is decided once per subscription.

The namespace options are configuration rather than guarantees. Presence is enabled with `presence` true. `force_recovery` is the namespace switch that makes every subscription on the namespace recoverable and automatically enables positioning. `history_size` is 100 publications per channel and `history_ttl` is 300 seconds; history exists only when both values are greater than zero, and setting one alone does nothing [6]. Section 3.7 owns the recovery semantics the history serves. The per-subscription override support described below is verified in the Centrifugo documentation [60] and cited, not assumed.

The connection JWT carries identity and nothing that could go stale [3]. `sub` carries the user id. The `meta` claim carries `tenant_id` for tenant-bound users and the `platform_staff` marker for support agents. Nothing else is in the token: no roles, no actor types and no channel list, because every authorization decision stays at the subscribe proxy where it cannot go stale. The expiry is a 15-minute `exp`, refreshed through the same issuance path when the client SDK requests a new token through its `getToken` callback. A failed refresh ends the connection, so a revoked identity cannot reconnect past the refresh window; pushed revocation disconnects an active user immediately, while the expiry only bounds how long a stale token could open a new connection. The `meta` claim is signed but not encrypted, is server-side only, is never shown to other participants and must carry no secret.

The tenant claim assumes one enterprise per user, which the brief does not settle, so it is flagged as an assumption: the user is bound to exactly one enterprise. If multi-tenant accounts exist, the token carries no tenant and the proxy resolves membership per subscribe. Connection-token issuance belongs to the existing platform authentication flow and is described here in prose because it is not one of the six excerpted REST routes. The proxy endpoint is internal, service-to-service and never a client route.

The subscribe proxy is configured under `channel.proxy.subscribe.endpoint` with a one-second timeout. It is activated per namespace with `subscribe_proxy_enabled` true, and `include_connection_meta` true is required so the proxy receives the connection `meta` [60]. The API key for the proxy call is placed in `http.static_headers` only. The documented header precedence ranks client-supplied and emulated transport headers above static headers, so a key listed in a dynamic allow-list could be replaced by a client and the proxy call would then carry the client's key rather than the service's [60].

The proxy receives the documented subscribe-request fields. `client`, `transport`, `protocol`, `encoding`, `user` and `channel` are required; `token`, `meta`, `data`, `b64data` and `labels` are optional. `meta` appears only because `include_connection_meta` is enabled, and no other field exists in the request.

The admission rule is the read path's rule applied at every subscribe. The proxy resolves the conversation type from the channel name and requires a `conversation_participants` row for trip and enterprise conversations. Membership of an announcement conversation is the tenant-membership rule for announcements: every active traveller of the tenant rather than a stored participant roster. For a provider conversation the `external_ref` handle scopes which provider's staff may be admitted. Support agents carrying the `platform_staff` marker are admitted across tenants by their own rule at the proxy, and the staff role model behind that marker is flagged as an assumption. Every other actor is denied, so channel authentication is the participant rule checked at subscribe time rather than the connection token alone.

The response contract has three outcomes. An empty result allows the subscription as sent. A `result.override` object carries `presence`, `join_leave`, `force_push_join_leave`, `force_positioning` and `force_recovery`, each a boolean-valued object with a required `value` member, for example `{"presence": {"value": true}}`; the proxy grants presence per subscription through that override, on for trip and enterprise subscriptions and off for announcements [60]. A deny is an error object carrying `code` and `message`, with the code in the 400 to 1999 range and the business code in `message`, for example `conversation_forbidden`. The realtime SDK delivers that error to the client, and it sits outside the REST `application/problem+json` envelope of Section 3.4: the proxy error schema has no extension members, which is why the business code travels as the message. The error object's `temporary` flag separates a subscription failure the SDK may retry from a terminal unsubscribe.

Revocation is pushed rather than waited for. When a participant is removed, the backend calls Centrifugo's server API `POST /api/unsubscribe` with the `channel` and `user` parameters under the `X-API-Key` header [9], and the proxy remains the backstop on the next subscribe, so a revocation that fails to reach the server API still cannot outlive the next subscription attempt plus the token expiry. The proxy runs only for subscriptions that carry no channel token and no user-limited channel name, so clients send no channel token [4] and the design uses no user-limited channel form: either would silently bypass the proxy and disable the admission rule.

Only the backend publishes. Publication goes through the server API from the outbox relay, client publish is denied by default [11], and the send path never calls Centrifugo, so a 201 means the message is durable and realtime delivery is eventual.

## 3.7 Disconnect recovery and presence

History is a bounded cache and never the record. PostgreSQL remains the source of truth; history only shortens the fallback path a reconnecting client takes before it reads authoritative state. The `history_size` 100-publication and `history_ttl` 300-second namespace values of Section 3.6 are configuration that Section 5 may retune without touching this contract [6]. A busy channel that exceeds 100 publications inside the window falls back by design, so a failed recovery is normal behaviour rather than a defect.

The client persistence contract is application-owned. The SDK does not persist stream positions across page reloads and provides no state setter. The application persists the position pair of publication `offset` and stream `epoch`, plus the last applied `seq` per conversation, in its own storage. On subscription it supplies the stored position through `since`, or returns the stored position from the `getState` callback; a subscription that asks for recovery uses the `recoverable` option together with `since` [8]. The `getState` callback runs on the first subscription when no position is stored and after a failed recovery, and it is skipped after a successful one. The client library is the package centrifuge 5.8.0 [13].

The recovery outcomes are two and only two. `recovered: true` means continuity was restored and the complete missed set was replayed in order, each publication carrying `message_id` and `seq`; it can be true with zero replayed publications. `recovered: false` means no complete recovery was possible and Centrifugo returns zero publications, because it never delivers a partial recovery [6]. The client then performs a total REST keyset catch-up of the timeline from its last applied `seq`, using the cursor contract of Section 3.3, and it never merges a partial replay with the catch-up, because there is no partial replay to merge. Clients dedupe on `message_id`, and because publication is ordered per conversation, a publication whose `seq` is not greater than the last applied `seq` is a retry or duplicate and is dropped, which makes the at-least-once publication path safe.

A gap in the replayed sequence is not loss by itself. The REST catch-up is the arbiter: if the catch-up returns no message inside the gap, the gap is a retention or erasure deletion rather than a missed publication, and this is the adjudication of Section 2.7's gap signal. The recovery path therefore never treats a gap as an error in its own right.

Presence is enabled at the namespace and granted per subscription by the proxy override of Section 3.6: on for trip and enterprise subscriptions, off for announcements, because a broadcast channel with a large subscriber count carries presence cost without a use case. The TTL is the engine's 60-second default [5] [7], so a disconnected user vanishes from presence within 60 seconds without any explicit departure event. Clients read presence on demand when a conversation is opened and never poll it. Presence is best-effort and never a source of truth, consistent with Section 2.5; support agents appear like any other participant, so staffing levels are not separately exposed. The cost posture is stated as it is documented: presence maintains an additional data structure on the engine, and its stats operation is heavier, which is a reason to read it judiciously rather than a published benchmark against publication throughput.

Subscribes carry no rate limit, per Section 3.5, so a reconnect is never strangled by the limiter that guards the two writes.

## 3.8 Versioning and B2B compatibility

This subsection fixes how the contract evolves and how the public B2B API consumes it.

There is one contract at `/v1`, and it is additive-only within v1: new optional fields, new business codes and new routes are allowed, while nothing is removed or retyped.

A change that would break a caller ships as `/v2` instead of mutating `/v1`. Because the version lives in the path, a caller selects it by choosing the URL, and no negotiation header exists.

The `/v1` URL and the additive-only promise are external compatibility surfaces once they are published to B2B integrations, so the promise is a commitment of the platform rather than an internal convention. The additive rule covers the business-code catalogue as well: a new code is an addition, and the unknown-code rule of 3.4 keeps it renderable by a client built before it existed.

Deprecation is announced before removal with the `Deprecation` header. `Deprecation` is defined by RFC 9745 [57], a Standards Track document: its value is a structured-field Date carrying `@`-prefixed Unix seconds, as in `Deprecation: @1688169599`.

The `Sunset` header states when the deprecated resource stops being served. `Sunset` is defined by RFC 8594 [58], an Informational document: its value is an HTTP-date, as in `Sunset: Thu, 01 Jan 2026 00:00:00 GMT`.

The ordering rule between the two headers is attributed to RFC 9745, not to RFC 8594: a `Sunset` timestamp must not be earlier than the `Deprecation` timestamp. A retirement date that precedes its own announcement would leave clients no transition window.

The same contract serves the web app and the public B2B API gateway. The gateway owns external authentication and maps each integration to an identity-service actor, so an integration arrives at the messaging service as an actor with a tenant.

The participant rules and the 404-for-denied-reads rule apply to that actor unchanged.

The section keeps no second contract and no mapping layer. Keeping messaging internal to the product and deferring B2B was rejected because the brief asks for compatibility with the existing public B2B API. A gateway mapping layer was rejected because a component with no owner in this specification becomes a second contract to keep in step.

Clients ignore unknown fields, so a new optional field or a new member in a response does not break a client built before it.

Cursors are opaque and produced by the service, never constructed by clients, so the pagination encoding can change without a version break.

The platform's B2B versioning, authentication and error conventions are unverified, which is assumption A8, and it is flagged here at the point of reliance: this section states the assumed convention, and compatibility with the existing public B2B API is pending platform-team confirmation.

Until that confirmation arrives, the route prefix, the gateway's authentication hand-off and the error envelope are stated assumptions rather than agreed facts, and a platform decision that contradicts one of them is a change to settle before the contract is published to partners.

While a deprecated version is being retired, both the deprecated version and its successor are served concurrently, and the gateway routes each caller to the version it calls. The mechanics and the duration of that overlap are flagged as an assumption: the exact retirement process belongs to the platform's gateway and is not settled here.

## 3.9 OpenAPI excerpt

The document below is generated from the NestJS handlers' decorators by `@nestjs/swagger` 12.1.3 [47]. The version is set explicitly with `DocumentBuilder.setOpenAPIVersion('3.1.0')`, because the library default is 3.0.0 and 3.1 output is not produced without the call. The YAML is the generated artifact and is never hand-authored; it demonstrates the essential surface rather than restating the full contract. The realtime surface stays out of this document: the client package centrifuge 5.8.0 connects over WebSocket as Section 3.6 describes, and no realtime route appears in the excerpt.

The excerpt defines one `components.schemas` object, `Problem`, referenced as `#/components/schemas/Problem` by every error response under the media type `application/problem+json`. Each operation carries one named example error, its most likely failure: `invalid_cursor` for the list, `not_found` for the timeline, `idempotency_conflict` for send, `not_found` for the read advance, `unsupported_content_type` for presign and `attachment_not_ready` for download. The send operation carries the required `Idempotency-Key` header with the 255-character cap described in Section 3.2; the list and timeline operations carry `cursor` and `limit`, an integer from 1 to 100 with a default of 50; the read operation carries the `seq` body; and the presign operation shows the closed content-type allowlist and the 25 MiB cap as schema constraints.

```yaml
openapi: 3.1.0
info:
  title: Messaging API
  version: 1.0.0
paths:
  /v1/conversations:
    get:
      operationId: listConversations
      parameters:
        - name: cursor
          in: query
          required: false
          description: Opaque cursor returned by the previous page.
          schema:
            type: string
        - name: limit
          in: query
          required: false
          schema:
            type: integer
            minimum: 1
            maximum: 100
            default: 50
      responses:
        "200":
          description: A page of conversations the caller may read.
          content:
            application/json:
              schema:
                type: object
                properties:
                  items:
                    type: array
                    items:
                      type: object
                  next_cursor:
                    type: string
        "400":
          description: The cursor could not be decoded.
          content:
            application/problem+json:
              schema:
                $ref: "#/components/schemas/Problem"
              example:
                type: https://docs.example.com/problems/invalid-cursor
                title: Bad Request
                status: 400
                detail: The cursor is not valid for this collection.
                instance: /v1/conversations
                code: invalid_cursor
                retryable: false
                request_id: 0af7651916cd43dd8448eb211c80319c
  /v1/conversations/{conversationId}/messages:
    get:
      operationId: listConversationMessages
      parameters:
        - name: conversationId
          in: path
          required: true
          schema:
            type: string
            format: uuid
        - name: cursor
          in: query
          required: false
          description: Opaque cursor returned by the previous page.
          schema:
            type: string
        - name: limit
          in: query
          required: false
          schema:
            type: integer
            minimum: 1
            maximum: 100
            default: 50
      responses:
        "200":
          description: A page of messages ordered by seq.
          content:
            application/json:
              schema:
                type: object
                properties:
                  items:
                    type: array
                    items:
                      type: object
                  next_cursor:
                    type: string
        "404":
          description: The conversation is not accessible to the caller.
          content:
            application/problem+json:
              schema:
                $ref: "#/components/schemas/Problem"
              example:
                type: https://docs.example.com/problems/not-found
                title: Not Found
                status: 404
                detail: No conversation with this identifier is accessible to the caller.
                instance: /v1/conversations/0193a6f2-7c4e-7b2a-9e51-2f4f0f7a1c31/messages
                code: not_found
                retryable: false
                request_id: 0af7651916cd43dd8448eb211c80319c
    post:
      operationId: sendMessage
      parameters:
        - name: conversationId
          in: path
          required: true
          schema:
            type: string
            format: uuid
        - name: Idempotency-Key
          in: header
          required: true
          description: Opaque client-generated key of at most 255 characters.
          schema:
            type: string
            maxLength: 255
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - body
              properties:
                body:
                  type: string
                  maxLength: 10000
                attachment_ids:
                  type: array
                  items:
                    type: string
                    format: uuid
      responses:
        "201":
          description: The message is durably stored; a same-key retry returns the identical body.
          content:
            application/json:
              schema:
                type: object
        "409":
          description: The Idempotency-Key was reused with different content.
          content:
            application/problem+json:
              schema:
                $ref: "#/components/schemas/Problem"
              example:
                type: https://docs.example.com/problems/idempotency-conflict
                title: Conflict
                status: 409
                detail: The Idempotency-Key was reused with different content.
                instance: /v1/conversations/0193a6f2-7c4e-7b2a-9e51-2f4f0f7a1c31/messages
                code: idempotency_conflict
                retryable: false
                request_id: 0af7651916cd43dd8448eb211c80319c
  /v1/conversations/{conversationId}/read:
    post:
      operationId: advanceReadCursor
      parameters:
        - name: conversationId
          in: path
          required: true
          schema:
            type: string
            format: uuid
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - seq
              properties:
                seq:
                  type: integer
                  format: int64
                  minimum: 1
      responses:
        "204":
          description: The read cursor advanced; the update is monotonic.
        "404":
          description: The conversation is not accessible to the caller.
          content:
            application/problem+json:
              schema:
                $ref: "#/components/schemas/Problem"
              example:
                type: https://docs.example.com/problems/not-found
                title: Not Found
                status: 404
                detail: No conversation with this identifier is accessible to the caller.
                instance: /v1/conversations/0193a6f2-7c4e-7b2a-9e51-2f4f0f7a1c31/read
                code: not_found
                retryable: false
                request_id: 0af7651916cd43dd8448eb211c80319c
  /v1/attachments:
    post:
      operationId: presignAttachment
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - content_type
                - size_bytes
              properties:
                content_type:
                  type: string
                  enum:
                    - image/jpeg
                    - image/png
                    - image/webp
                    - application/pdf
                size_bytes:
                  type: integer
                  format: int64
                  minimum: 1
                  maximum: 26214400
      responses:
        "201":
          description: The upload intent and its presigned URL.
          content:
            application/json:
              schema:
                type: object
                properties:
                  attachment_id:
                    type: string
                    format: uuid
                  upload_url:
                    type: string
                    format: uri
                  expires_at:
                    type: string
                    format: date-time
                  required_headers:
                    type: object
        "400":
          description: The content type is outside the allowlist.
          content:
            application/problem+json:
              schema:
                $ref: "#/components/schemas/Problem"
              example:
                type: https://docs.example.com/problems/unsupported-content-type
                title: Bad Request
                status: 400
                detail: The declared content type is outside the allowlist.
                instance: /v1/attachments
                code: unsupported_content_type
                retryable: false
                request_id: 0af7651916cd43dd8448eb211c80319c
  /v1/conversations/{conversationId}/attachments/{attachmentId}/download:
    get:
      operationId: downloadAttachment
      parameters:
        - name: conversationId
          in: path
          required: true
          schema:
            type: string
            format: uuid
        - name: attachmentId
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        "200":
          description: The short-lived download URL, issued only when the attachment is attached and the scan state is clean.
          content:
            application/json:
              schema:
                type: object
                properties:
                  download_url:
                    type: string
                    format: uri
                  expires_at:
                    type: string
                    format: date-time
        "409":
          description: The attachment is not downloadable because it is not attached or the scan is not clean.
          content:
            application/problem+json:
              schema:
                $ref: "#/components/schemas/Problem"
              example:
                type: https://docs.example.com/problems/attachment-not-ready
                title: Conflict
                status: 409
                detail: The attachment is not attached or its scan is not clean.
                instance: /v1/conversations/0193a6f2-7c4e-7b2a-9e51-2f4f0f7a1c31/attachments/0193a6f4-5b6c-7d8e-9f01-2a3b4c5d6e7f/download
                code: attachment_not_ready
                retryable: false
                request_id: 0af7651916cd43dd8448eb211c80319c
components:
  schemas:
    Problem:
      type: object
      description: RFC 9457 problem details with the code, retryable and request_id extensions.
      required:
        - type
        - title
        - status
        - code
        - retryable
        - request_id
      properties:
        type:
          type: string
          format: uri
        title:
          type: string
        status:
          type: integer
        detail:
          type: string
        instance:
          type: string
          format: uri-reference
        code:
          type: string
        retryable:
          type: boolean
        request_id:
          type: string
```

The excerpt demonstrates the essential surface: both cursor kinds, the replay rule and the scan gate. It is not exhaustive; the full contract is the route table of Section 3.2 and the catalogue of Section 3.4, growing additively within `/v1`.

# 4. Events and Integration

This section fixes the event layer of the messaging service: the events the service publishes and consumes, with their schema, partition key and delivery guarantee; the separate strategies for duplicates, late arrivals and events that never arrive; the division of work between Kafka and RabbitMQ; and the behaviour of the service during a one-hour Kafka outage. Section 5 builds its sizing arithmetic and alert thresholds on the statements made here, and Section 6 consolidates the assumptions this section carries.

## 4.1 The event catalogue

The catalogue is governed by one rule: an event is published only when this specification names its consumer, and a named consumer is the entry condition for every published row. The published list therefore grows with consumers rather than with state changes, and no event is added because a state change exists. A consumer added later starts from the point of its addition, because there is no historical backfill for events that were never published; a consumer that needs earlier history reads the service's stored state through the REST surface instead.

A domain-complete catalogue, in which every state change of every aggregate publishes an event, is rejected because most of those events would have no named consumer and each would still enter the compatibility surface the service must keep stable. A two-tier catalogue, with internal domain events translated into a second public set, is rejected because it doubles the type list and adds a translation layer whose only product is a second name for the same fact.

Realtime delivery does not appear in the published table. The outbox relay publishes the same committed events directly to Centrifugo's server API, so realtime is a second delivery from the relay and not a Kafka reader; no realtime consumer group exists.

The published catalogue holds five events. Each row names the consumers this specification commits to; the notification dispatcher and the webhook dispatcher are Kafka consumer groups inside this service, and the platform audit capability reads the same stream.

| Event | Named consumer | Notes |
| --- | --- | --- |
| `message.created` | Notification dispatcher and webhook dispatcher, both Kafka consumer groups inside this service | Emitted on every user and announcement message; both dispatchers read the same stream and fan out to RabbitMQ jobs |
| `conversation.created` | Platform audit capability and webhook dispatcher | Announcement creation emits this event and message.created in one transaction under one key |
| `conversation.closed` | Platform audit capability and webhook dispatcher | Emitted on the terminal trip event after the grace window, or immediately for a cancellation |
| `participant.added` | Platform audit capability and webhook dispatcher | Genuine additions only, emitted by trip provisioning and by conversation creation; the lazy participant row an announcement creates on first open emits nothing |
| `conversation.metadata_read` | Platform audit capability | The administrator metadata-read event the platform audit trail requires; carries metadata, never message content |

Announcement creation emits conversation.created and message.created in one transaction under one key, so a consumer never observes the new conversation without its first message. The participant row an announcement creates lazily on first open is a read-state materialisation, not a membership change, so it emits no participant.added event; only genuine additions publish participant.added, from the trip.booked handler and from conversation creation. Membership is otherwise immutable in this version: no route or handler adds or removes a participant after these creation paths. conversation.metadata_read carries metadata, never message content, and exists because the administrator metadata-read action is part of the platform audit trail.

read.advanced is not published. No named consumer exists for it: the read cursor is already durable in PostgreSQL and clients read it back through the REST surface, so an event would add a compatibility surface with no reader behind it. The flows table in 4.10 therefore carries no read-receipt row.

The consumed catalogue holds four events, all produced by platform services outside this service. All four contracts are flagged as assumption A11: the producer, the event name, the payload and the partition key are this specification's assumption about the order and identity services and must be confirmed before build.

| Event | Assumed producer | Handler effect |
| --- | --- | --- |
| `trip.booked` | Order service | Creates the trip conversation and its traveller participant, one conversation per trip even when it never carries a message |
| `trip.completed` | Order service | Closes the conversation after the grace window |
| `trip.cancelled` | Order service | Closes the conversation without a grace window |
| `identity.changed` | Identity service | Refreshes the display_name snapshot the conversation renders |

Cancellation earns its row: without a handler, a cancelled trip's conversation stays writable forever, contradicting the rule that a trip conversation is ephemeral. If the platform confirms that no cancellation signal exists, that becomes a flagged known open case rather than a silently missing row. Driver-en-route and rating-left earn no rows, because they illustrate system messages rather than a behaviour this section defines, and the contracts that would produce them stay flagged as assumptions.

Two catalogue alternatives are rejected. A separate audit topic is rejected because lifecycle events are consumed by both the platform audit capability and the webhook dispatcher, so the split either duplicates them across two topics or leaves audit filtering the domain topic anyway. A single trip-status stream is rejected because the four named events map one-to-one onto the four handler effects above, and a status value would move the choice of transition into payload parsing.

Consumers filter on event_type in the envelope, so one stream serves every consumer and no per-consumer topic exists. No analytics consumer is named by this specification; analytics, and any other platform consumer implied by the platform but not named here, is flagged as assumption A16 rather than invented as a catalogue row.

## 4.2 Envelope and schema versioning

Every event the service publishes or consumes travels in one shared JSON envelope. The envelope is the only structure common to all event types: it identifies the event, the tenant, the aggregate and the trace, and it carries the type-specific payload in one field, so a consumer can validate and route any event before it parses the payload.

The example below shows the envelope of a message.created event. The values are illustrative; the field names and their order are the contract.

```json
{
  "event_id": "0190a5c1-7d4e-7a1b-9c3d-2f8a6b4e1d05",
  "event_type": "message.created",
  "event_version": 1,
  "occurred_at": "2026-12-01T09:15:00.000Z",
  "tenant_id": "0190a5c1-7d4e-7a1b-9c3d-2f8a6b4e1d09",
  "aggregate_type": "conversation",
  "aggregate_id": "0190a5c1-7d4e-7a1b-9c3d-2f8a6b4e1d08",
  "trace_id": "4f3a9c2e7b1d5a8f6c0e2d4b9a7f1c35",
  "data": {}
}
```

The nine fields map onto the outbox row that produced the event and the request that created it. The table below fixes each field's source and meaning.

| Field | Source | Meaning |
| --- | --- | --- |
| `event_id` | The outbox row's id | The event's identity and the stable dedupe key every consumer uses under at-least-once delivery |
| `event_type` | The outbox row's event type | The event type in dot form, such as message.created, never a versioned type name |
| `event_version` | The schema version the producer validated against | An integer that selects the schema of the same version |
| `occurred_at` | The outbox row's created_at | The moment the producing transaction wrote the event |
| `tenant_id` | The producing row's tenant | The tenant context, carried as its own field and always agreeing with the partition key |
| `aggregate_type` | The aggregate family, for example conversation | The family the aggregate_id belongs to |
| `aggregate_id` | The aggregate's identifier | The aggregate the event concerns, for example a conversation id |
| `trace_id` | The trace context captured at write time | The request's trace, carried into the payload because the relay's own trace is a different one |
| `data` | The event handler | The type-specific payload shaped by the event type's schema |

Each event type carries a JSON Schema in Draft 2020-12 [61], shipped beside this contract: one file per event type and its version, for example under a contracts/events path in the service repository. The producer and the consumer test suites validate their fixtures against the same file in CI, so a payload that passes on one side passes on the other. The schema's version is the envelope's event_version, and the two move together.

Evolution follows one rule with two cases. An additive change, such as a new optional field inside data, does not bump event_version; consumers ignore unknown fields, the same tolerant-reader rule the /v1 REST surface uses, so an additive change never requires a consumer release. A breaking change, such as removing a field, changing its type or changing its meaning, bumps the integer and the schema together, and a consumer that needs the old shape keeps validating against the old version until it migrates.

No registry sits on the publish path. The schemas travel with the code and the relay validates against them locally, so a registry outage cannot block the relay or lose events. A platform-wide schema registry, if the platform later mandates one, would receive the same files unchanged; the possibility is flagged as assumption A15 rather than designed for now.

Two alternatives are rejected. Versioned type names, such as message.created.v2, turn event_type into a compatibility surface of its own and double the type list at every breaking change. CloudEvents 1.0 imposes an attribute model that maps unevenly onto the tenant, aggregate and trace fields, and it would stack a second assumption on the API-convention assumption the platform surface already carries.

## 4.3 Topic, partition key and ordering

All domain events travel on one topic named `messaging.events`. All events for one conversation land in one partition and keep one total order, and that order is what the notification dispatcher and the webhook dispatcher need in order to see a close after the last message of its conversation. Consumers filter on event_type in the envelope, so one stream serves every consumer, and a consumer added later replays that one stream from its addition instead of subscribing to a new topic. The order of messages inside a conversation remains the per-conversation sequence rather than a timestamp; the topic carries the events in the order the relay committed them. Kafka's key routing, partition ordering and replay behaviour are documented [25], and the broker version this section assumes is Kafka 4.4.0 [22].

The topic carries one retention window, stated once for every event type: seven days. Seven days is Kafka's own default, it covers a weekend-length consumer outage, and it gives a consumer added later a replay horizon from its addition while the long-term record stays with the platform audit capability. The partition count is configuration sized by Section 5 against the traffic arithmetic, so this section fixes the key and the ordering guarantee and not the number of partitions.

Per-type topics are rejected because they lose cross-type per-conversation order and force every consumer that spans types to merge streams itself. A two-aggregate split is rejected because scan work is already a RabbitMQ flow, so a second topic would carry almost nothing and split the ordering story without a named consumer. What is lost is stated plainly: one retention policy applies to every event type, and every consumer pays a filtering cost over the types it does not read.

The partition key is the composite `tenant_id:conversation_id`. The composite changes nothing about ordering, because a conversation belongs to exactly one tenant, so all its events still share one key and one partition; its benefits are that a tenant-scoped consumer filters on the key prefix without decoding the envelope and that tenancy is visible in the routing itself; its cost is a string built at the relay and split by every consumer that reads the key. A conversation-only key, the identifier without the tenant prefix, is rejected because it buys no ordering benefit and gives up the prefix filter, and a tenant header beside the envelope is rejected because a second place for a field to live invites drift: the key and the header can disagree after a bad relay write, and nothing would detect the disagreement.

This section fixes the composite key and the read-receipt rule. The Key / routing is `tenant_id:conversation_id` wherever a Kafka row appears. read.advanced stays internal and is not published, because it has no named consumer: the read cursor is durable in PostgreSQL and read back through the REST surface, so an event would add a compatibility surface with nothing on the other side. The envelope rule pairs with the key: the envelope keeps tenant_id as its own field, the key routes while the envelope is the truth, and the two must always agree.

## 4.4 Consumed events and the system-message writer rule

The service consumes four events, all produced by platform services outside it, and each one has exactly one handler. All four contracts are held as assumption A11: the producer, the event name, the payload and the partition key are this specification's assumption about the order and identity services, and they are confirmed with those services before build. The four are the whole inbound integration surface; no fifth event is consumed, and the illustration events the brief mentions stay unconsumed because they demonstrate system messages rather than a behaviour this section defines.

The `trip.booked` handler creates the trip conversation and its traveller participant. In the same transaction as the conversation insert it inserts the traveller participant, with actor_type traveller and the actor_id and display_name taken from the assumed booking payload, and it writes a participant.added event on the outbox. It creates one conversation row per trip even when the trip never carries a message, so the conversation exists before anyone may write to it.

The `trip.completed` handler closes the conversation after the grace window. The grace window is the short interval in which participants may add a final remark, and it follows the first terminal event rather than the trip's end at the platform.

The `trip.cancelled` handler closes the conversation without a grace window. Cancellation earns its own handler because without it a cancelled trip's conversation stays writable forever, contradicting the rule that a trip conversation is ephemeral.

The `identity.changed` handler refreshes the display_name snapshot the conversation renders. The snapshot is a cache, as Section 2 defines it, so this handler overwrites the stored name and no read path calls the identity service.

Handlers apply transitions only forward, and a late event is defined per handler as one that would move state backwards rather than as one verdict for the whole service. Closure is terminal: whichever of `trip.completed` and `trip.cancelled` arrives first closes the conversation, the second is a no-op, and the grace window follows the first terminal event. The identity refresh is last-write-wins by arrival, because the assumed contract carries no ordering version; a late stale name is bounded staleness on a cache that the next identity event corrects. A monotonic guard column is rejected because it would require the assumed identity contract to carry an update timestamp or version, a payload field the contract may not have.

The writer invariant fixes who may write each kind of row. The send API writes user messages, a consumed-event handler is the only path that may write a system message, and the service's own operational records go to service_notes, so every message row has exactly one kind of writer. In the current version no consumed event writes a system message: the four consumed events create, close and refresh, and the illustration events the brief names, driver en route and rating left, stay unconsumed. The system-message kind is defined for a future consumed event, and the writer rule keeps any system message traceable to one, with no other code path able to invent one. This service's own lifecycle transitions write no system message: a closed conversation simply stops accepting writes, and a participant addition appears in no message, so membership changes are never exposed as message content.

The system-message catalogue is open by rule rather than closed. A new key is a template addition keyed per the shared system-message catalogue, stored as the event key and its parameters with a pinned template version, and rendered per reader locale server-side, so clients never branch on system-message keys; this is the opposite of the error catalogue, which stays closed because clients do branch on it. A closed initial catalogue is rejected because it would assert that every producing contract is settled, and the four consumed contracts remain assumptions until confirmed.

Producer-side loss is accepted with its bounds written down per case, and Section 2's decisions table is reconciled rather than left disagreeing with this section. A trip whose `trip.booked` was never emitted has no conversation at all, and the ticketing tool remains the fallback for its traveller. A conversation whose terminal event was never emitted stays open and writable, an accepted outcome that this text states rather than a silent one. A user whose `identity.changed` never fired keeps the snapshotted display name, which the identity cache rule already covers. Section 2's closure row records that a lost trip-completed event leaves a conversation open and calls for a reconciliation sweep rather than transactional certainty; the sweep defined in 4.6 replays the topic's retention window through the same handlers and repairs consumer-side loss only, meaning events a consumer missed or applied out of order, and it cannot repair an event the producer never sent. Producer-side closure therefore stays an accepted open case. An idle-close rule is rejected because it invents a second closure path Section 2 tied to the terminal event and can close a conversation a legitimate late follow-up still needs, and a periodic query against the order service is rejected because it adds a synchronous dependency on an unverified interface and duplicates the system of record.

## 4.5 The outbox relay

The relay publishes each claimed outbox row directly to both targets: `messaging.events` on Kafka for durable integration, and Centrifugo's server API for realtime delivery. Both deliveries start from the same committed row, so live chat does not depend on Kafka at all: a one-hour Kafka outage leaves delivery instant while integrations lag. The relay is the only producer of both.

The outbox carries one publication stamp per target, kafka_published_at and centrifugo_published_at, and the retry consequence follows from that pair. A partial failure, where one target accepted the row and the other did not, leaves only the failed target's stamp null; the next pass publishes the row to the targets still missing a stamp, so the target that already succeeded is not republished by that failure, and each target is published once per row unless its own attempt fails. Duplicates are absorbed by event_id on Kafka consumers and by message_id on clients, which is why both keys exist: the event identity dedupes the stream reader, and the message identity dedupes what a connected client applies.

The relay publishes rows in created_at order. For every message, the outbox row's created_at is written from clock_timestamp() after the conversation counter update returns in the same transaction (Section 2.7), so within one conversation created_at order equals seq order, and the created_at-ordered claim preserves per-conversation order by construction. The head-of-line rule makes that order a publication rule: for each target, a row is not published while any earlier row of the same conversation lacks that target's stamp. A stuck row holds back only its own conversation and only that target, and every other conversation continues. The relay claims per target, and the claim below enforces the rule against the row's aggregate key, so a failed row stops that conversation's publication to that target for the batch and is retried ahead of later rows, while the Kafka fail-fast behaviour continues for every other conversation. The flows table's guarantee column reads at-least-once, ordered per conversation. One worker suffices at the projected volume under assumption A17, and Section 5 sizes any future parallelism by key. A Kafka broker between the relay and Centrifugo is rejected because it puts Kafka on the live-chat hot path and makes a Kafka outage visible to every connected user; a hybrid publication mechanism is rejected because it needs two publication paths for live delivery, and no consumer has named a second one.

The cadence is one worker polling the per-target partial indexes every 250 milliseconds. Each tick claims a per-target batch with FOR UPDATE SKIP LOCKED in (created_at, id) order, publishes to Centrifugo before it attempts Kafka, and stamps each target independently as its own delivery succeeds. Kafka delivery is bounded by producer timeouts and a small retry count, so a Kafka outage fails fast without holding the batch or delaying the Centrifugo publish. One second is rejected because the resulting delay is perceptible in live chat; LISTEN/NOTIFY with a poll backstop is rejected because its dedicated connection, notification coalescing and lost-notification failure mode are unjustified at this volume.

The fenced block below quotes the claim statements. The columns and the per-target partial indexes outbox_kafka_unpublished and outbox_centrifugo_unpublished are Section 2's definitions; they are shown here by reference and not re-specified.

```sql
-- Claim a Centrifugo batch in (created_at, id) order; skip locked rows, and hold back a row while an earlier row of the same aggregate is unstamped for Centrifugo.
SELECT id, tenant_id, aggregate_type, aggregate_id, event_type, payload, created_at, kafka_published_at, centrifugo_published_at
  FROM outbox o
 WHERE o.centrifugo_published_at IS NULL
   AND NOT EXISTS (SELECT 1 FROM outbox o2 WHERE o2.tenant_id = o.tenant_id AND o2.aggregate_type = o.aggregate_type AND o2.aggregate_id = o.aggregate_id AND o2.centrifugo_published_at IS NULL AND (o2.created_at, o2.id) < (o.created_at, o.id))
 ORDER BY o.created_at, o.id
 LIMIT $1
FOR UPDATE SKIP LOCKED;
-- The same claim for kafka_published_at; each target stamps independently:
SELECT id, tenant_id, aggregate_type, aggregate_id, event_type, payload, created_at, kafka_published_at, centrifugo_published_at
  FROM outbox o
 WHERE o.kafka_published_at IS NULL
   AND NOT EXISTS (SELECT 1 FROM outbox o2 WHERE o2.tenant_id = o.tenant_id AND o2.aggregate_type = o.aggregate_type AND o2.aggregate_id = o.aggregate_id AND o2.kafka_published_at IS NULL AND (o2.created_at, o2.id) < (o.created_at, o.id))
 ORDER BY o.created_at, o.id
 LIMIT $1
FOR UPDATE SKIP LOCKED;
UPDATE outbox SET centrifugo_published_at = now() WHERE id = ANY($2) AND centrifugo_published_at IS NULL;
UPDATE outbox SET kafka_published_at = now() WHERE id = ANY($3) AND kafka_published_at IS NULL;
```

The transactional outbox and its duplicate delivery guarantee are the pattern's documented behaviour [32], and the claim query's queue-table semantics come from the SELECT documentation [33].

Published outbox rows are pruned. The same scheduler family that runs the dedupe and orphan sweeps deletes a row only once both stamps are set, 24 hours after greatest(kafka_published_at, centrifugo_published_at), which is enough to diagnose a recent publish without keeping a week of events in PostgreSQL that Kafka already holds. A row missing either stamp is never pruned by age: a row whose publish to one target failed survives and retries that target indefinitely, and a row stuck missing a stamp past a threshold raises an alert Section 5 owns instead of being deleted. Seven-day alignment is rejected for the storage it costs without a reader, and keeping rows forever is rejected because audit is the platform audit capability's job, not the outbox's.

## 4.6 Duplicate, late and never-arriving events

A duplicate, a late arrival and an event that never arrives each get a separate strategy, because the three failures have different costs and different recoveries. A single retry policy cannot cover an event that was never delivered in the first place.

Duplicates are absorbed by one table rather than by four idempotence proofs. The service keeps a `consumer_inbox` table with a unique constraint on `(consumer_name, event_id)`; a handler inserts the inbox row and applies its database effects in the same transaction, so a redelivered event conflicts on the unique key, inserts nothing, and is skipped. One rule covers every current and future consumer: a new consumer joins by inserting under its own `consumer_name`, not by proving its handler idempotent on its own.

Natural idempotence alone cannot carry the catalogue, and `trip.booked` is the case that proves it. Three of the four consumed handlers converge under replay: closing an already-closed conversation is a no-op, a second terminal event is a no-op, and a repeated identity refresh rewrites the same snapshot. The `trip.booked` handler does not converge, because the service generates the conversation id, Section 2's conversation table carries no unique key on `booking_ref`, and an insert conflict therefore has nothing to conflict on, so a re-emitted `trip.booked` with a new event id would create a second conversation for the same trip. The inbox dedupes the same event_id only; it makes the creation handler safe against redelivery without inventing a new uniqueness rule on the conversation table.

The table is one of the ten tables in Section 2. It is pruned by the same scheduler family as the other sweeps, with a retention window at least as long as the seven days the topic retains an event, since no duplicate can arrive after the replay horizon closes. The inbox transaction covers database effects only. A handler with an external side effect would need an outbox of its own so the effect could be retried without repeating the database work, and none exists today: every consumed handler writes only to PostgreSQL.

The offset commit sits outside that transaction. The NestJS Kafka consumer runs with `run.autoCommit: false` and commits the offset only after the inbox transaction commits, which is the documented way to keep at-least-once processing [26][64]; a crash between the transaction and the commit replays the event, and the inbox skips it on the second pass. The fenced block below quotes the transaction shape. The duplicate path commits and returns when zero rows are inserted; only a first delivery proceeds to the handler's effects in the same transaction.

```sql
BEGIN;
INSERT INTO consumer_inbox (tenant_id, consumer_name, event_id, received_at)
VALUES (current_setting('app.tenant_id')::uuid, $1, $2, clock_timestamp())
ON CONFLICT (consumer_name, event_id) DO NOTHING;
-- zero rows inserted: duplicate already processed, COMMIT and return
-- otherwise apply the handler's database effects in this same transaction
COMMIT;
```

Two alternatives are rejected. Natural idempotence alone is rejected because it cannot cover `trip.booked` without a new uniqueness rule on the conversation table. Both mechanisms together are rejected because the inbox already covers every handler uniformly, so a second idempotence proof per handler adds maintenance without protection.

Late arrival is defined per handler, not as a verdict for the whole service: an event is late when it would move that handler's state backwards. Handlers apply transitions only forward, under the rules 4.4 fixes. Closure is terminal, so whichever of `trip.completed` and `trip.cancelled` arrives first closes the conversation, the second is a no-op, and the grace window follows the first terminal event. The identity refresh is last-write-wins by arrival, and a late stale name is bounded staleness on a cache the next identity event corrects.

A monotonic guard column is rejected because, beyond the schema amendment it costs, it would require the assumed identity contract to carry an update timestamp or version, a payload field the contract may not have. An age-based rejection window is rejected because any window shorter than the replay horizon discards an outage's backlog whole, converting delay into loss.

An event that never arrives gets two responses. The reconciliation sweep replays the topic's retention window through the same handlers, repairing events a consumer missed or applied out of order; it cannot repair an event the producer never sent, and that boundary is the consumed-contract assumption of 4.4. Producer-side loss therefore stays accepted per case, and Section 2's closure row is reconciled to say the sweep repairs consumer-side loss only.

The second response handles an event that arrives but cannot be processed. Retriable failures, such as a database outage or a lock timeout, retry with exponential backoff a bounded number of times; non-retriable failures, such as a schema validation error or an unknown `event_version`, skip retries and go straight to `messaging.events.dlq` carrying the failure reason, the consumer name, the attempt count and the original event. An alert fires on the dead letter, and a documented replay procedure re-injects events after the handler or the schema is fixed, so a poison message never blocks its partition; the RabbitMQ flows take the same dead-letter stance in 4.8.

Two replay-safety details hold. The failed handler's transaction rolls back, so no inbox row exists and a later replay of the same event is processed rather than deduped away. The forward-only rules make a late replay safe as well, because a replayed close that arrives after later events still converges on the same closed state.

The dead-letter topic name is assumption A14: if the platform already has a dead-letter naming convention, the topic takes that name instead. Retrying forever is rejected because one invalid event would become a partition-wide outage. Skipping and counting the failure is rejected because a logged-and-skipped event is indistinguishable from producer-side loss without an accepted-loss story.

## 4.7 Kafka versus RabbitMQ

Kafka carries facts and RabbitMQ carries work, and the split is justified flow by flow rather than by component preference. Kafka retains and replays what other services consume, while RabbitMQ tracks acknowledgement and dead-lettering for jobs.

The division is a test, not a component preference. A fact is a state change with more than one independent reader, where retention, partitioning and replay are what those readers need. Work is a task one consumer must complete and may fail, where manual acknowledgement, redelivery and a dead-letter exchange are the point. Stated as a sentence a reader can apply to any future flow: if more than one independent reader needs the same fact, the flow belongs on Kafka; if one worker must do a thing and may fail doing it, the flow belongs on RabbitMQ.

Applying the test settles every flow this section defines. `message.created` is a fact, read on Kafka by exactly the notification dispatcher and the webhook dispatcher, the two consumer groups named in 4.1. The relay's direct publish to Centrifugo is a fan-out of the same outbox row, not a third Kafka reader, so realtime delivery neither adds a reader nor changes the placement. The platform audit capability reads only the metadata events settled in 4.1, namely conversation.created, conversation.closed, participant.added and conversation.metadata_read, and never `message.created`. Attachment scanning, notification delivery and webhook delivery are work, each completed by one consumer that may fail, so each runs on RabbitMQ. This paragraph owns the broker choice for the section; the flows table in 4.10 applies it row by row.

The bridge between the two sits inside this service. Kafka consumer groups here read `message.created` and enqueue notification and webhook jobs onto RabbitMQ, which is the only place the two brokers meet. This placement is what makes the degraded-mode stance of 4.9 coherent: a Kafka outage stops the dispatchers, so notifications and webhooks lag and replay from the retained stream, while live chat keeps delivering because the relay publishes to Centrifugo directly and never depends on Kafka.

The transports and their settings come from the stack. The NestJS Kafka transport runs on kafkajs with the offset committed after the handler rather than automatically [26]; the NestJS RabbitMQ transport runs on amqplib with manual acknowledgement and a prefetch setting [31]. Kafka 4.4.0 is KRaft-only [22][55] and provides key routing, partition order, retention and replay [25]; RabbitMQ's quorum queues carry the work flows with a delivery limit and a dead-letter exchange [29]. Kafka 4.4.0 with kafkajs 2.2.4 is assumption A5: the client has had no release since 2023 [27], so the pairing is validated before deployment, and the Confluent Kafka client is the fallback if kafkajs support or throughput becomes a blocker [28].

Two alternatives are rejected. Kafka-only is rejected because retries and dead-lettering would be rebuilt on Kafka, reversing the stack's RabbitMQ stance without new evidence. Relay fan-out to RabbitMQ is rejected because it moves platform fan-out logic into the relay and contradicts the loss stance above: a RabbitMQ outage would then sit on the live-chat path, which is exactly what the direct Centrifugo publish exists to avoid.

## 4.8 RabbitMQ work flows

Attachment scan requests, notification jobs and webhook deliveries run on RabbitMQ quorum queues with manual acknowledgement and dead-letter handling. These are work items whose failure needs a retry-or-discard decision, not history to replay.

Notification jobs begin from due-ness. For each `message.created` the notification dispatcher computes the due set as every recipient except the sender who is not present on the conversation channel at dispatch time, and each member of the due set receives one notification job. Presence is best-effort and is read at dispatch rather than at send, so the race that notifies someone already reading is accepted and stated; a failed presence lookup notifies rather than suppresses, fail-open, because a duplicate notification costs less than a missed one. Jobs are coalesced to at most one per recipient per conversation per fifteen minutes, the same window as the staleness rule, so a burst of messages yields one push; the coalescing state is a Redis key with a TTL, and losing it degrades to one extra notification, never to a missed one. For an announcement the due set is the tenant-membership rule, coalesced the same way.

The dispatcher decides due-ness and nothing else. Delivery, templates and channels stay entirely with the platform notification capability, which Section 1 fixes as the owner of push and email and which this service never bypasses with a direct provider call. The capability's job interface and its tolerance for delayed jobs are assumption A12. The fifteen minutes is also the freshness window of 4.9: a notification the Kafka outage pushes past it is dropped rather than delivered as noise, and that drop is the one accepted loss, counted in a metric Section 5 owns. Notification jobs run on a quorum queue with manual acknowledgement and a dead-letter exchange, at-least-once.

Two alternatives are rejected. Notifying on every message is rejected because a fast conversation becomes a push storm, and suppressing notifications in the dispatcher would move delivery logic across the capability boundary. A digest-only policy is rejected because it delays exactly the stranded-traveller case Section 1 justifies the service with.

Webhook delivery fans out every subscription-covered domain event, covering messages, conversation lifecycle and participant changes, at-least-once to each subscribed endpoint. Each delivery carries an HMAC-SHA256 signature whose signed string is the timestamp, a dot and the raw body, sent beside a timestamp header [62], so a captured delivery cannot be replayed past the freshness window; it also carries a delivery id for support tracing. Receivers verify with the constant-time comparison their validation practice calls for [63].

Retries with backoff can reorder deliveries, so the receiver contract is explicit. Message events carry their per-conversation sequence and are ordered by `(conversation, seq)`; lifecycle events carry `occurred_at` and are terminal or idempotent, so a close applied before an earlier message event is still correct; every delivery dedupes on `event_id` from the envelope, never on the delivery id. Failures retry with backoff to a delivery limit and then dead-letter for support replay. The dead-letter scoping is stated honestly: queue redelivery is at-least-once, while the dead-letter hop is at-most-once by default unless the exchange is configured otherwise [29].

Subscription configuration is assumed to belong to the platform B2B gateway, assumption A13 extending the API-surface assumption A8, so this specification defines the dispatcher and the delivery contract but not a subscription store. The retry schedule and the delivery limit are discretionary values, assumption A18. Two alternatives are rejected. Strict wire ordering is rejected because a broken enterprise endpoint would stall its own stream behind head-of-line blocking. A message-only surface is rejected because enterprises could not react to conversation closure or to participant changes.

Attachment scanning runs on two quorum queues, one for requests and one for results, and it scans at send. The send transaction's HEAD request against the storage backend confirms the object exists, as Section 2's attachment rule already requires; the scan request, carrying the attachment id, the tenant and the object key, is enqueued after that transaction commits, never inside it. If the enqueue fails, the attachment stays pending and the periodic sweep re-enqueues pending attachments past a threshold, so a lost request is repaired rather than silently stranded.

The scan capability consumes the request and publishes `clean`, `infected` or `skipped` on the result queue this service consumes; the result updates `scan_state` idempotently by attachment id, so a duplicate result is harmless. Both queues acknowledge manually with `noAck: false` and carry a dead-letter exchange (DLX) [31], under the quorum delivery limit [29] and the same dead-letter scoping as the webhook flow. A dead-lettered request or a result that never arrives leaves the attachment pending and undownloadable with an alert, never a fallback download; the attachment is visible in the conversation, but the download URL gate Section 3 owns issues nothing until the state is clean. The scan capability's queue interface is assumed on the same terms as the notification capability's job interface.

The placement has a stated benefit: only objects actually attached are scanned, so orphan uploads never consume scan capacity. Two alternatives are rejected. Scanning at upload is rejected because it depends on storage event notifications Selectel may not offer and would scan objects that never become attachments. Inline scanning is rejected because it blocks the send on the scan capability's latency and availability, contradicting the durable-persistence rule that the message is committed before any downstream work.

## 4.9 Degraded mode without Kafka

The service runs without Kafka for one hour, and this subsection answers three questions for that outage: what the user sees, what is lost and how the service catches up. The other contracts of this section do not change; the event log is the only component removed.

What the user sees is live chat unaffected. The relay publishes each outbox row to Centrifugo directly, in the same pass that would otherwise publish it to Kafka, so a committed message reaches the conversation channel within the relay's poll interval whether or not Kafka is reachable. The sender's 201 and the other participants' delivery never pass through Kafka, so sending behaves exactly as it does in normal operation and no user-facing banner is needed. The cost is the dual publish's duplicate window. Each target carries its own stamp, so once a target succeeds its stamp is set and later retries publish only the still-missing target, which shrinks the duplicate window to the retries before the first success; clients still absorb any duplicate on `message_id`, the same duplicate Section 3's recovery path already drops; the extra delivery is a bounded consequence of the design rather than a new failure mode.

What lags is everything downstream of the event log. The notification dispatcher and the webhook dispatcher consume Kafka, so notifications and webhook deliveries stop being enqueued, and the platform audit capability stops receiving new metadata events while the work already in flight completes. The outbox grows with the rows whose Kafka publish failed, and those rows are never pruned by age, so nothing leaves the outbox while Kafka is gone and the backlog is exactly the set of unpublished rows. Flows not sourced from Kafka continue: the attachment scan enqueues its request after the send transaction commits directly onto RabbitMQ, so scanning is unaffected by a Kafka outage.

What is lost is one accepted loss, stated with its number and its owner. A notification delayed past fifteen minutes is dropped rather than delivered as noise, because the user has already seen the message in the app and an hour-old push burst adds interruption without information. The drop is counted in a metric Section 5 alerts on, so the loss is observable rather than silent. The fifteen-minute window is the notification capability's assumed tolerance, flagged A12 and confirmed with its owner, and Section 6 carries the assumption into the open-questions list.

What is not lost is stated with equal care. Audit events and enterprise webhook deliveries replay in full, because their value does not decay and their consumers are owed continuity: an audit trail missing an hour is not an audit trail, and an enterprise endpoint that misses a lifecycle event cannot reconstruct it. Every committed message stays durable in PostgreSQL regardless of Kafka, because the send transaction writes the message and its outbox row together and never waits on a broker. Two alternatives are rejected. Replaying everything, notifications included, is rejected because an hour-old push burst is a bad experience and because it would assume the notification capability accepts stale jobs that A12 does not promise. A blanket drop is rejected because it would break audit continuity and the webhook expectations of enterprise customers.

How the service catches up follows from the same contracts. When Kafka returns, the relay publishes the accumulated outbox rows in created_at order, which the clock_timestamp rule of Section 2.7 preserves as conversation order, and the consumers resume from their committed offsets and process the backlog. The notification dispatcher applies the fifteen-minute freshness rule while enqueueing, so messages older than the window are dropped and newer ones are delivered, and the audit and webhook consumers replay their backlog in full. The seven-day retention bounds the replay horizon, and a one-hour outage sits well inside it, so no replay can outrun the log. Section 5 builds its Kafka-saturation scenario and its alerts on this paragraph, and owns the partition count and the stuck-outbox-row alert the outage exercises.

## 4.10 Flows table

The flows table lists every flow with its producer, consumer, key and routing, delivery guarantee and degraded mode. The ten rows cover both directions: events this service publishes and events and jobs it consumes. The guarantee column reads a scoped at-least-once promise and the degraded-mode column states the per-flow stance; the paragraph in 4.7 owns the broker choice, and this table applies it.

| Flow | Producer | Consumer | Key / routing | Guarantee | Degraded mode |
| --- | --- | --- | --- | --- | --- |
| Realtime publish | Outbox relay | Centrifugo server API | `tenant_id:conversation_id` | At-least-once; clients dedupe on `message_id` | Unchanged - live chat keeps delivering |
| `message.created` | Outbox relay | Notification dispatcher (Kafka consumer group) | `tenant_id:conversation_id` | At-least-once, ordered per conversation | Jobs lag; delayed past fifteen minutes are dropped, counted in a metric |
| `message.created` | Outbox relay | Webhook dispatcher (Kafka consumer group) | `tenant_id:conversation_id` | At-least-once, ordered per conversation | Deliveries lag, then replay in full |
| Lifecycle and participant events, administrator metadata-read event | Outbox relay | Platform audit capability | `tenant_id:conversation_id` | At-least-once | Replay in full |
| Subscription-covered lifecycle and participant events | Webhook dispatcher | Webhook delivery worker to enterprise endpoint | Job per tenant and delivery id | At-least-once, delivery limit and DLX | Retries, then dead-letter for support replay |
| Notification job | Notification dispatcher | Notification capability | Recipient per conversation | At-least-once, retry and DLX | Freshness window of fifteen minutes, then drop with alert |
| Scan request | This service (post-commit) | Scan capability | Attachment id | At-least-once, manual ack and DLX | Attachment stays pending; re-enqueue sweep |
| Scan result | Scan capability | This service | Attachment id | At-least-once, manual ack and DLX | Pending and undownloadable with an alert; never a fallback download |
| Consumed platform events (`trip.booked`, `trip.completed`, `trip.cancelled`, `identity.changed`) | Order and identity services (assumed) | This service's handler consumer group | Per the assumed contract; envelope key `tenant_id:conversation_id` | At-least-once; `consumer_inbox` dedupe | Events wait in Kafka; handlers apply on recovery; sweep repairs consumer-side loss only |
| Dead-lettered events | This service's consumers | `messaging.events.dlq` | Partition as produced | At-least-once into the DLQ; documented replay | Alert plus replay procedure |

Every Kafka row keys the composite `tenant_id:conversation_id`, so partition and consumer-group ordering follow the conversation. RabbitMQ rows route on the attachment id, on the recipient per conversation, or on the tenant and delivery id, as 4.8 states. The dead-letter column carries the same scoping as 4.8: queue redelivery is at-least-once, while the dead-letter hop is at-most-once by default [29].

# 5. Scale, Resilience and Observability

## 5.1 Traffic arithmetic

The table refines Section 2.6's baseline; A10's 150,000 messages per month remains the anchor.

| Term | Value | Derivation |
| --- | --- | --- |
| Trips per day | about 820 | 25,000 / 30.5 |
| Messages per trip | about 3 | A10 |
| Trips opening a conversation | 1 in 2 | A10 |
| Trip messages per day | about 1,230 | 820 x 3 x 0.5 |
| Enterprise messages per day | about 4,000 | 120,000 / 30 |
| Total messages per day | about 5,000 | 1,230 + 4,000 = 5,230, rounded to the A10 anchor of about 5,000 per day |
| 8 am hour, 35% | about 1,750, about 0.49 per second | 5,000 x 0.35 / 3,600; A19 |
| 6 pm hour, 25% | about 1,250, about 0.35 per second | 5,000 x 0.25 / 3,600; A19 |
| Row writes per send | 4 | message, counter, idempotency, outbox; A20 |
| 8 am row writes | about 2 row-writes per second | 4 x 0.49 |
| Relay break-even | about 100 outbox rows per second | A21; two orders above peak |
| PostgreSQL floor | about 2,000 row-writes per second | A28; three orders above peak |

The row-write figure is a floor: system messages and consumed events add writes. Fan-out (A25): about three subscribers per conversation, one Kafka event and one Centrifugo publish per message, at most one notification per message, one webhook delivery per matching event per subscribed tenant. Both margins are arithmetic over assumptions, not benchmark claims.

## 5.2 Scaling order and accepted bottleneck

API pods and Centrifugo replicas scale first because they hold no durable state and carry the user-visible send and read paths; Kafka consumer-group members scale second, bounded by the twelve-partition count; the relay scales last by key partitioning, only above the break-even line; PostgreSQL scales vertically; read replicas are not the first move. The peak shares size the global write estimate and the alert thresholds.

The per-conversation counter row lock is the hard ceiling, contended at the sum of a conversation's participants' per-user limits and capped by the 300 per minute per tenant default; the 5.1 peak keeps the whole service near thirty messages per minute, so the lock never binds on human traffic and Section 3.5's defaults are validated against this arithmetic; the single relay worker is the operational ceiling under A17.

Twelve partitions, chosen for parallelism and key distribution rather than throughput, let each of the three consumer groups run up to twelve members, and no single large tenant concentrates traffic on one partition. The count is one-way (A22): raising it later shifts the key-to-partition mapping for new records and endangers per-conversation ordering across the change [25].

## 5.3 Failure scenarios

| Scenario | What fails | What the user sees |
| --- | --- | --- |
| Redis node loss | One replicated node (A26), detect_lost_writes enabled; failover; recovered false for some clients; presence blips; insurance limiter; coalescing keys lost [72][73][77] | Reconnecting indicator; REST sends succeed; catch-up on reconnect; one extra notification at most; nothing durable lost |
| Kafka saturation | Producers outpace partitions or consumers fall behind; notifications lag, and past fifteen minutes they are dropped and counted (A12); webhook and audit deliveries lag and replay in full | Live chat keeps delivering, no reconnecting indicator; notifications late or dropped |
| Centrifugo unavailable | Realtime publishes fail; the Centrifugo stamp stays unset; Kafka continues | Reconnecting indicator; REST send returns 201; the relay publishes the missed target on return; clients catch up |

A Redis outage also stops Centrifugo's broker: fan-out pauses while REST sends still return 201 and clients catch up on reconnect [6][7][8]. The reconnecting indicator signals Redis or Centrifugo failures and never appears during Kafka saturation.

The per-target stamps are the design: a single stamp would republish a row to Kafka on every pass after a failed Centrifugo publish and, with a bounded batch, let the stuck oldest rows starve newer rows; two nullable stamps, kafka_published_at and centrifugo_published_at, let each target progress and retry independently, prune a row only when both are set, and let the lag alert name the target behind. It keeps live chat during a Kafka outage and integrations during a Centrifugo outage; the relay publishes to Centrifugo first with bounded Kafka producer timeouts (A27, [70]).

## 5.4 Alerts, traces and the dashboard

| Alert | Metric | Threshold | For | Derivation |
| --- | --- | --- | --- | --- |
| Send latency | send p99 | above 1 second | 5 minutes | the send path |
| Send errors | 5xx ratio, floor of 100 sends per window | above 1% | 5 minutes | 146 peak sends per window |
| Outbox lag, per target | oldest row missing a target stamp | above 10 seconds | 2 minutes | forty times the 250 ms relay cadence |
| Consumer lag | time lag, event count backstop | above 5 minutes, or above 10,000 events | 5 minutes | one third of the fifteen-minute notification freshness window [68][71] |

Every threshold is a design proposal (A23) [65][66]. The ticketed tier keeps numeric thresholds for notification drops, stuck outbox rows, scan backlog, DLQ depth and reconciliation mismatch. The 5xx alert stays silent overnight by design.

The four retained traces are the send transaction, relay publish, consumed handler and attachment scan round trip; a collector-side tail policy keeps every trace with an error or a send past the 1 second paging threshold and samples the rest at a baseline percentage (A24), over seven-day retention matching the topic's replay horizon [75][76].

Support opens one Messaging Operations dashboard first, with a paging-metric row, a dependency row and a ticketed row, and every paging alert links to its panel. For example, centrifugo_node_num_clients [12].

# 6. Decisions and Open Questions

## 6.1 Architecture decisions

### ADR-001 PostgreSQL as the message record, partitioned by month

Status: Accepted; Section 2 settles it.

Context: The service needs a durable record for every message, scoped to one tenant on every access path and bounded in lifetime by time, at a working volume held as A10: a rounded planning estimate of about 150,000 messages per month. The record must serve keyset reads, retention scans and one tenant's slice of the table without scanning every tenant's rows.

Decision: PostgreSQL 18.7 is the message record, relied on as assumption A1, and the messages table is declarative-range partitioned on created_at with one partition per month [15]. Partitions are pre-created by the maintenance job and no DEFAULT partition exists. The enterprise dimension the brief requires is served by tenant-leading indexes on every access path rather than by a second partition dimension: every index on messages begins with tenant_id. Every unique key carries the partition key, so the sequence uniqueness constraint is written as (tenant_id, conversation_id, seq, created_at) [15]. Partition maintenance runs through pg_partman with pg_cron or an application scheduler behind one maintenance port, and which scheduler executes it is assumption A2 [40][41][42][43].

Consequences: Partition maintenance becomes a dependency the service operates: the same job creates children ahead of time and applies retention, and the mechanism differs by cloud, which is what A2 records. Retention can work a month at a time for pruning, but it deletes rows under the per-enterprise policy because partitions are shared by every tenant. The monthly row estimate is assumption A10, so the partition choice is justified by a planning figure rather than a measurement; Section 5 refines that figure into peak-aware arithmetic without reopening the choice. A write outside the pre-created calendar fails loudly instead of landing in a catch-all.

Rejected alternatives and why: Tenant-first LIST partitioning would add a second maintenance dimension for a requirement the tenant-leading indexes already satisfy. Subpartitioning each month by tenant is rejected on the leaf-count arithmetic stated in Section 2.6: about fifteen monthly leaves become roughly two hundred and forty when each month is hashed into sixteen buckets, approaching the practical cap of well under one hundred leaves per partitioned table, where planning overhead grows and the job has an order of magnitude more objects to create [15]. An unbounded DEFAULT partition is rejected because it bypasses pruning and retention and turns an out-of-calendar write into a silent catch-all.

### ADR-002 The per-conversation sequence as the ordering key

Status: Accepted; Section 2 settles it.

Context: Ordering must survive pagination, read cursors and reconnect recovery across devices, so every conversation needs a client-visible total order. A server timestamp alone cannot provide one: clock skew between application instances can give a later write an earlier timestamp; equal timestamps provide no total order, so two readers can disagree about which message came first; and a cursor built on timestamps can skip or replay rows when a clock moves backwards or a timestamp repeats.

Decision: Every conversation carries a per-conversation counter in the narrow conversation_sequence table, allocated in the send transaction with a single UPDATE ... RETURNING statement, so the sequence is assigned under the same lock as the insert and two concurrent sends cannot receive the same number [50]. Messages are ordered by (conversation_id, seq), the sequence pairs with the conversation id as the keyset pagination cursor, and timestamps never order anything. The counter starts at zero for a new conversation, and the first message write creates the counter row in the same transaction before incrementing it.

Consequences: The counter row lock is the hard write ceiling: concurrent sends to one conversation serialize on the counter row. The per-conversation counter row lock is the hard ceiling, contended at the sum of a conversation's participants' per-user limits and capped by the 300 per minute per tenant default; the 5.1 peak keeps the whole service near thirty messages per minute, so the lock never binds on human traffic and Section 3.5's defaults are validated against this arithmetic; the single relay worker is the operational ceiling under A17. The client-visible sequence is gapless except when retention or erasure has deleted rows, and that hole is an integrity signal for Section 3's catch-up. Keyset pagination on (conversation_id, seq) never skips or duplicates rows when new messages arrive between pages. System messages consume the same sequence and appear in the same keyset pages, while the unread derivation excludes them, as Section 2.1 states.

Rejected alternatives and why: A timestamp alone as the ordering key is rejected with the three failure modes above: clock skew, equal timestamps, and a cursor that skips or replays rows.

### ADR-003 The conversation-level read cursor

Status: Accepted; Section 2 settles it.

Context: Read state must be per participant and consistent across devices, and it must not grow with the number of messages a participant has read. A per-message read receipt multiplies rows and writes by participants times messages, while the unread answer a messaging interface needs can be computed from one position per participant per conversation.

Decision: Read state is one last_read_seq cursor per participant per conversation. Advancement uses a monotonic update with GREATEST, so an out-of-order or repeated advance never moves the cursor backwards, and one advance is one in-place update of one participant row. Unread counts are derived by counting messages whose seq is greater than last_read_seq, and system messages are excluded from that derivation. The cursor starts at zero for a participant who has never read, and an announcement participant row is inserted lazily on first open with the same default, so announcements use the same mechanism. The cursor's width and its initial value are held as assumptions: the bigint the column declares, and zero for a never-read participant.

Consequences: No per-message read state exists, so a request for who read a given message would need a new design; the cursor answers the unread count, not the per-message audience. The write cost is one in-place row update per advance, storage stays constant per participant per conversation, and write volume scales with read events rather than with messages. Advances are coalesced to a bounded cadence owned by Section 3's API contract, so a fast scroll produces a few updates rather than one per message. Multi-device consistency follows from the monotonic update with GREATEST: a device that falls behind cannot move the cursor backwards when it catches up.

Rejected alternatives and why: Per-message read receipts are rejected because they multiply rows and writes by participants times messages and complicate multi-device sync, while a single cursor gives the same unread answer at constant cost [51][52].

### ADR-004 Tenant isolation enforced twice

Status: Accepted; Section 2 settles it.

Context: A missed application predicate or a leaked session variable must never expose another enterprise's conversations, and tenant isolation is the property the whole schema rests on. One mechanism leaves a single point of failure, because a query can forget its predicate and a policy can be misconfigured.

Decision: Isolation rests on two independent mechanisms: every query carries tenant_id from the request context, and PostgreSQL row-level security policies enforce the same predicate inside the database. The policies are enabled and forced on every table, so table owners obey them too, and the application connects as a non-owner role that holds no bypass. One dedicated exception exists: the outbox relay runs as its own role granted BYPASSRLS, holds access to the outbox table only, and is never used on a request path. The tenant value is set with SET LOCAL inside each transaction and clears when the transaction ends, which is what makes the design safe under pgbouncer transaction pooling: a session-level variable on a pooled connection would leak across tenants, and set local cannot outlive its transaction. Every table carries tenant_id, and the four child tables whose rows belong to one conversation reference their parent with composite foreign keys on (tenant_id, conversation_id).

Consequences: The redundancy is deliberate: if a query forgets its predicate, the policy returns zero rows instead of another enterprise's data, and if a policy is misconfigured, the application predicate still scopes the read. The cost is a policy evaluation on every row access and the operational care the pooled connections require: the non-owner role and the per-transaction tenant setting must be operated correctly on every pooled connection. The relay exception is kept narrow by credentials and grants rather than by policy: its role reaches the outbox table only and is never deployed on a request path, so the bypass cannot be reached from an API call. Administrators never read message content, and the admin role holds no SELECT on any content column, so the second mechanism also bounds the administrative path.

Rejected alternatives and why: Relying on a single mechanism is rejected. An application predicate alone would trust every future query to remember its tenant scope, and a row-level policy alone would leave the database as the only line of defence for a pooled connection whose session state can be misconfigured. The section states the design as deliberately redundant rather than as defence in depth for its own sake.

### ADR-005 The Centrifugo subscribe proxy as the authorization mechanism

Status: Accepted; Section 3 settles it.

Context: A client must never subscribe to a conversation channel it may not read, and channel authorization must be decided where membership is known, without letting a stale token or a client-supplied header decide it. The realtime server holds no business membership, so the decision has to reach the application on every subscription.

Decision: Clients connect over WebSocket with a connection token that carries identity and nothing that could go stale, and every subscribe on that connection is authorized by the subscribe proxy: the proxy resolves the conversation from the channel name, checks the participant rule for trip and enterprise conversations, applies the tenant-membership rule for announcements, scopes provider staff through the conversation's external reference, and admits support agents carrying the `platform_staff` marker by their own rule. The proxy call carries the platform API key in static headers only, because the documented header precedence ranks client-supplied headers above static ones, and a key listed in a dynamic allow-list could be replaced by a client.

Consequences: Channel authentication becomes the participant rule checked at subscribe time rather than the connection token alone; the token establishes identity once per connection, and authorization is decided once per subscription. Proxy denials sit outside the REST application/problem+json envelope, because the proxy error schema has no extension members, so the business code travels in the message field and the error's temporary flag separates a retryable failure from a terminal unsubscribe. Revocation is pushed through the server API, and the proxy remains the backstop on the next subscribe.

Rejected alternatives and why: Per-tenant namespaces are rejected because namespaces are static configuration, so onboarding an enterprise would become a realtime-server configuration change; the tenant id already travels inside the channel name where the proxy reads it. Channel tokens and user-limited channel forms are rejected because the proxy runs only for subscriptions that carry neither, so either mechanism would silently bypass the proxy and disable the admission rule. Treating the connection token alone as channel authorization is rejected because the token carries identity, not per-channel membership, and the participant rule has to be checked at subscribe time.

### ADR-006 The merged integration decision

Status: Accepted; the per-target stamps kafka_published_at and centrifugo_published_at described in Sections 4.5 and 5.3 are part of the accepted design.

Context: The platform needs an event log that other services can read, retain and replay for integration, and it needs reliable per-flow guarantees for work that one consumer must complete, without adding a second message path for live delivery. Live chat must not depend on the event log: a Kafka outage may lag integrations, but a committed message must still reach connected participants.

Decision: Kafka carries facts and RabbitMQ quorum queues carry work, under a facts-versus-work test applied flow by flow: a state change with more than one independent reader belongs on Kafka, and a task one consumer must complete and may fail belongs on RabbitMQ. A single transactional outbox row is written with the message, and one relay on a 250 millisecond poll drains it, publishing to Centrifugo first with bounded Kafka producer timeouts and stamping each target as its own delivery succeeds. The relay is the only producer of both targets.

Consequences: Duplicate delivery is absorbed by event_id on Kafka consumers and by message_id on clients, which is why both keys exist. The accepted degraded-mode loss stands: a notification delayed past fifteen minutes is dropped and counted, under A12. One relay worker preserves per-conversation order, its premise is held as A17, and the single worker is the operational ceiling. The per-target stamps mean a stalled Centrifugo publish no longer republishes an already-accepted Kafka row: each target progresses and retries independently, a row is pruned only when both stamps are set, and a row stuck missing a stamp past a threshold raises the alert Section 5 owns.

Rejected alternatives and why: Kafka-only is rejected because retries and dead-lettering would be rebuilt on Kafka, reversing the stack's RabbitMQ stance without new evidence. Relay fan-out to RabbitMQ is rejected because it moves platform fan-out logic into the relay and puts a RabbitMQ outage on the live-chat path. A Kafka broker between the relay and Centrifugo is rejected because it puts Kafka on the live-chat hot path and makes a Kafka outage visible to every connected user. A hybrid publication mechanism is rejected because it needs two publication paths for live delivery, and no consumer has named a second one.

## 6.2 Open questions

These three questions are the ones whose answers can change the design; the workstreams in 6.3 confirm the contracts and one-way choices named there, and the remaining register entries are held assumptions whose fallbacks are stated at the point of reliance.

### Question 1: The external contracts (platform and B2B team)

What versioning, authentication and error conventions does the public B2B API require this messaging surface to follow?

The answer lives outside this repository, in contracts owned by the platform and B2B team and the services behind the existing B2B API, so the design cannot settle it alone.

The design holds A8 for the B2B API versioning, authentication and error conventions, A11 for the four consumed event contracts, A12 for the notification capability's job interface and staleness tolerance, and A13 for the webhook subscription configuration location.

If the platform and B2B team answer differently, the API conventions and the event and webhook surfaces change with the answer, and the contract freeze waits.

The answer is needed before the contract freeze.

### Question 2: Retention and erasure (legal counsel)

What retention durations apply to each conversation type, and may erasure be implemented through crypto-shredding and tombstone semantics?

The answer is a legal interpretation, never an engineering choice, and it belongs to legal counsel rather than to this design.

The design holds A29, the retention posture Section 2.10 states: the retention durations per conversation type, the acceptability of crypto-shredding and tombstone semantics, and the erasure posture all remain a question for counsel, and the text does not assert that the design satisfies any obligation in the meantime.

If counsel answers differently, the retention DDL, the deletion jobs and the crypto-shredding design change with the answer, and the first deletion job waits.

The answer is needed before the first deletion job.

### Question 3: The managed services (infrastructure owners)

Do the three managed platforms offer PostgreSQL 18.7 with pg_partman and a working scheduler, and do Kafka 4.4 brokers accept kafkajs 2.2.4?

Managed service catalogues and client compatibility sit outside the design, under the infrastructure owners' control, and they change on the providers' schedules rather than on ours.

The design holds A1 and A2 for managed PostgreSQL 18.7 with pg_partman and a working scheduler on all three clouds, and A5 for Kafka 4.4 with kafkajs.

If the answer contradicts either assumption, the version target, the partition-maintenance mechanism and the Kafka client with its fallback change before the first migration is planned, and the first migration waits.

The answer is needed before the first migration.

## 6.3 First 30 days

The first thirty days run three workstreams in order, one workstream per question, with the external contracts first and the staging validation last.

### Workstream 1: Confirm the external contracts

The workstream settles the external contracts the design cannot decide alone, all four of them owned by the platform and B2B team. It meets the owners to confirm the versioning, authentication and error conventions the public B2B API requires, recording the answer that A8 currently holds. It collects the four consumed event contracts behind A11, confirms the notification capability's job interface and its tolerance for delayed jobs behind A12, and locates the webhook subscription configuration behind A13. It closes when the owners sign off on those answers and the contract freeze is declared, with every held assumption either confirmed or replaced by the confirmed contract. It is urgent because the API conventions and the event and webhook surfaces derive from these answers, so no interface can be frozen while they remain assumptions, and every later interface decision inherits the guess.

### Workstream 2: Obtain the legal opinion

The workstream obtains the legal interpretation the design refuses to assert. It puts Question 2 to counsel and asks for retention durations per conversation type, for whether crypto-shredding and tombstone semantics are acceptable as erasure, and for the erasure posture the design should follow, holding A29 in the meantime so the text claims no compliance. It closes when counsel returns a written opinion covering those three points, and the first deletion job is planned against the answer rather than against an engineering guess. It is urgent because the retention DDL, the deletion jobs and the crypto-shredding design all change with the answer, no deletion job may run on an assumed duration, and an opinion obtained after the schema is frozen would reopen the schema.

### Workstream 3: Validate the one-way choices in staging

The workstream validates in staging the one-way choices the design makes on versions and compatibility. It smoke-tests Centrifugo 6.10.4 against centrifuge-js 5.8.0 under A4, verifies PostgreSQL 18.7 with pg_partman and a working scheduler on all three clouds under A1 and A2, and confirms that Kafka 4.4.0 brokers accept kafkajs 2.2.4 under A5. It also runs a small load test against the Section 5 arithmetic, replacing the A10 volume anchor with a measurement. It closes when the staging evidence is recorded and the first migration is planned on validated versions rather than assumed ones. It is urgent because each of these choices is expensive to reverse: the first migration fixes the database version and the scheduler, and replacing the Kafka client or the realtime protocol pair later means rebuilding the code that depends on them.

These thirty days de-risk the design and unblock the build, and they do not deliver production readiness, B2B onboarding or the full platform integration.

## 6.4 Claims audit

Every technical claim is justified in the text or flagged as an assumption at the point of reliance; the consolidated register records the material design assumptions A1 to A29.

This audit covers all six sections, and its consolidated register records the material design assumptions A1 to A29; inline flags mark the remaining points of reliance that carry no register identifier.

The per-section table records, for each of the six sections, what was checked, the outcome and the corrections applied.

| Section | Scope checked | Outcome | Corrections applied |
| --- | --- | --- | --- |
| 1 | Use cases, boundaries and platform constraints | Every claim is cited or carried forward as a held assumption | None |
| 2 | Schema, partitioning, ordering, idempotence, read state and retention posture | Every decision states its cost and its assumption flag | The row-level security DDL and the relay's named BYPASSRLS exception are added; consumer_inbox is added as one of the ten tables; messages and outbox created_at use clock_timestamp(); participant provisioning is reconciled with the read model |
| 3 | Routes, pagination, errors, rate limits, realtime authorization and versioning | Assumed platform conventions are held as A8 | Conversation creation provisions the creating member and any initial participants; the read route states the announcement first-open insert; the client dedupe rule is stated once |
| 4 | Event catalogue, envelopes, relay, broker division and degraded mode | Every flow carries a delivery guarantee and its assumption flags A11 to A18 | participant.removed is dropped from the catalogue and participant.added gains its two producers; per-conversation order is made explicit with clock_timestamp and the head-of-line rule; trip.booked idempotence is stated exactly; the system-message writer rule is reconciled; the stale amendment and supersession sentences are removed |
| 5 | Traffic arithmetic, scaling order, failure scenarios and alerts | Every figure is arithmetic over a flagged assumption | The Kafka saturation row scopes the accepted loss to notifications and says webhook and audit deliveries replay in full; the per-target stamp paragraph is stated as design |
| 6 | ADRs, questions, plan and the audit itself | Every ADR restates settled text and every question holds a registered assumption | ADR-004 states the two-role model and the named relay exception; ADR-006's status records acceptance only; the register description is corrected |

The consolidated register lists the material design assumptions A1 to A29, with each identifier, its confidence and the places that rely on it.

| Id | Assumption | Confidence | Where relied on |
| --- | --- | --- | --- |
| A1 | PostgreSQL 18.7 is available on all three managed clouds with the chosen extension set. | L | Sections 2 and 6 |
| A2 | Partition maintenance runs through pg_cron or an application scheduler, not the pg_partman worker, on every cloud. | L | Sections 2 and 6 |
| A3 | Centrifugo is the open-source edition and no PRO-only feature is assumed. | M | Sections 3 and 6 |
| A4 | Centrifugo 6.10.4 and centrifuge-js 5.8.0 are protocol-compatible in the deployed configuration. | M | Section 6 |
| A5 | Kafka 4.4.0 brokers accept kafkajs 2.2.4 and the cluster runs KRaft. | L | Sections 4 and 6 |
| A6 | The data-access layer may use Kysely rather than a platform-mandated ORM. | L | Section 2 |
| A7 | Object storage is available as S3-compatible buckets on AWS and Selectel and as Azure Blob with SAS. | M | Sections 2 and 3 |
| A8 | The public B2B API's versioning, authentication and error conventions are compatible with a `/v1` messaging surface. | L | Sections 3 and 6 |
| A9 | Attachment limits and rate-limit values are policy configuration rather than technical constraints. | L | Sections 2 and 3 |
| A10 | Message volume is roughly 150,000 messages per month, the planning anchor for partitions and the relay. | M | Sections 2 and 5 |
| A11 | The four event contracts consumed from platform services match the shapes Section 4 assumes. | L | Sections 4 and 6 |
| A12 | The notification capability's job interface accepts delayed jobs and its freshness window is fifteen minutes. | L | Sections 4 and 6 |
| A13 | The webhook subscription configuration lives in the platform B2B gateway. | M | Sections 4 and 6 |
| A14 | The dead-letter topic name is the one Section 4 assumes. | M | Section 4 |
| A15 | A platform-wide schema registry may constrain event schema evolution. | L | Section 4 |
| A16 | Analytics and other unnamed platform consumers read the Kafka topic. | L | Section 4 |
| A17 | One relay worker suffices at the projected volume and preserves per-conversation order. | M | Sections 4 and 5 |
| A18 | The retry schedule and delivery limit are discretionary settings chosen by this design. | M | Section 4 |
| A19 | The diurnal peak shares are as assumed in the Section 5 arithmetic. | L | Section 5 |
| A20 | Each send performs four row writes. | M | Section 5 |
| A21 | The relay break-even point is about 100 outbox rows per second. | M | Section 5 |
| A22 | Twelve Kafka partitions are a one-way choice. | M | Sections 4 and 5 |
| A23 | The alert thresholds are design proposals rather than measured operating limits. | M | Section 5 |
| A24 | Tail sampling runs at the collector rather than in the SDK. | M | Section 5 |
| A25 | The fan-out assumption is about three subscribers per conversation. | L | Section 5 |
| A26 | One replicated Redis node with failover serves the Centrifugo Redis engine. | M | Section 5 |
| A27 | Kafka producer timeouts are bounded so a stalled broker cannot hold the relay. | M | Sections 4 and 5 |
| A28 | PostgreSQL sustains a floor of about 2,000 row-writes per second. | L | Section 5 |
| A29 | The retention posture remains a question for counsel: retention durations per conversation type, the acceptability of crypto-shredding and tombstone semantics, and the erasure posture. | L | Sections 2.10 and 6 |

# References

| # | Source | Used for | Confidence |
|---|---|---|---|
| 1 | https://github.com/centrifugal/centrifugo/releases/tag/v6.10.4 | Current Centrifugo release | H |
| 2 | https://centrifugal.dev/docs/getting-started/installation | v6 documentation, Helm and Redis HA guidance | H |
| 3 | https://centrifugal.dev/docs/server/authentication | Connection JWT algorithms, claims and refresh | H |
| 4 | https://centrifugal.dev/docs/server/channel_token_auth | Subscription tokens and channel claims | H |
| 5 | https://centrifugal.dev/docs/server/presence | Presence, presence stats and load caveat | H |
| 6 | https://centrifugal.dev/docs/server/history_and_recovery | Recovery, epoch/offset, history limits | H |
| 7 | https://centrifugal.dev/docs/server/engines | Redis engine, PUB/SUB semantics, broker types, sharding | H |
| 8 | https://centrifugal.dev/docs/transports/client_api | Client connect, subscribe, `since`, `getState`, `recovered` | H |
| 9 | https://centrifugal.dev/docs/server/server_api | HTTP API, `X-API-Key`, publish, `skip_history` | H |
| 10 | https://centrifugal.dev/docs/server/channels | Namespace syntax and option resolution | H |
| 11 | https://centrifugal.dev/docs/server/channel_permissions | Client publish/subscribe denial by default | H |
| 12 | https://centrifugal.dev/docs/server/observability | Prometheus endpoint and metric names | H |
| 13 | https://github.com/centrifugal/centrifuge-js/releases/tag/5.8.0 | Current JS client release | H |
| 14 | https://www.postgresql.org/support/versioning/ | PostgreSQL 19 and 18 release and support dates | H |
| 15 | https://www.postgresql.org/docs/current/ddl-partitioning.html | Partitioning methods, subpartitioning, unique-key rule | H |
| 16 | https://www.postgresql.org/docs/current/functions-uuid.html | `uuidv7()` and `uuidv4()` | H |
| 17 | https://www.postgresql.org/about/press/presskit18/ | PostgreSQL 18 release and UUIDv7 | H |
| 18 | https://docs.selectel.ru/en/managed-databases/release-notes/ | PostgreSQL 18 in Selectel managed databases, September 2026 | H |
| 19 | https://docs.selectel.ru/managed-databases/postgresql/configurations/ | Selectel supported PostgreSQL versions 15-18 | H |
| 20 | https://learn.microsoft.com/en-us/azure/postgresql/configure-maintain/concepts-supported-versions | Azure supported PostgreSQL majors: 18 current, 19 preview in one region | H |
| 21 | https://github.com/redis/redis/releases/tag/8.12.0 | Current Redis release | H |
| 22 | https://repo1.maven.org/maven2/org/apache/kafka/kafka_2.13/maven-metadata.xml | Kafka 4.4.0 artifact line | H |
| 23 | https://cwiki.apache.org/confluence/display/KAFKA/KIP-679%3A+Producer+will+enable+the+strongest+delivery+guarantee+by+default | Producer idempotence and `acks=all` defaults | M |
| 24 | https://www.confluent.io/blog/introducing-apache-kafka-4-4-0/ | Kafka 4.4 release notes | M |
| 25 | https://kafka.apache.org/intro | Partition ordering, key routing, retention and replay | H |
| 26 | https://docs.nestjs.com/microservices/kafka | NestJS Kafka transport, kafkajs, auto-commit, 16 MiB limit | H |
| 27 | https://www.npmjs.com/package/kafkajs | kafkajs 2.2.4, last modified 2023 | H |
| 28 | https://www.npmjs.com/package/@confluentinc/kafka-javascript | Confluent client 1.11.0 | H |
| 29 | https://www.rabbitmq.com/docs/quorum-queues | Quorum queue durability, acks, delivery limit, DLX | H |
| 30 | https://github.com/rabbitmq/rabbitmq-server/releases/tag/v4.4.1 | Current RabbitMQ release | H |
| 31 | https://docs.nestjs.com/microservices/rabbitmq | NestJS RabbitMQ transport, `noAck`, prefetch, DLX support | H |
| 32 | https://microservices.io/patterns/data/transactional-outbox.html | Transactional outbox, relay and duplicate delivery | H |
| 33 | https://www.postgresql.org/docs/current/sql-select.html | `FOR UPDATE SKIP LOCKED` semantics | H |
| 34 | https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html | Presigned URL expiry, bearer-token caution, checksums | H |
| 35 | https://docs.selectel.ru/en/api/object-storage-s3.md | Selectel SigV4, 15-minute signature, supported and unsupported features | H |
| 36 | https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview | Azure SAS types, user delegation recommendation, audit limits | H |
| 37 | https://docs.nestjs.com/ | NestJS framework baseline | H |
| 38 | https://mobx.js.org/migrating-from-6-to-7.html | MobX 7 proxy-only, decorators, removed APIs | H |
| 39 | https://www.npmjs.com/package/mobx-react-lite | mobx-react-lite 5.1.4 peer ranges | H |
| 40 | https://github.com/pgpartman/pg_partman | pg_partman 5.x native-only, PostgreSQL 14 or later, background worker | H |
| 41 | https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/PostgreSQL_Partitions.html | RDS pg_partman guidance and pg_cron maintenance | M |
| 42 | https://learn.microsoft.com/en-us/azure/postgresql/configure-maintain/how-to-use-pg-partman | Azure pg_partman and `pg_partman_bgw` | H |
| 43 | https://docs.selectel.ru/en/managed-databases/postgresql/add-extensions/ | Selectel supported preload libraries (`pg_cron`, `pg_prewarm`) | M |
| 44 | https://kysely.dev/docs/intro | Type-safe SQL query builder, raw SQL escape hatch | H |
| 45 | https://www.npmjs.com/package/kysely | Kysely 0.29.9 and Node 22 or later | H |
| 46 | https://nodejs.org/dist/index.json | Node.js 26.13.1 LTS | H |
| 47 | https://www.npmjs.com/ (package metadata for the versions in section 2) | Every npm version pinned in this file | H |
| 48 | https://github.com/animir/node-rate-limiter-flexible | Redis store, fixed window, insurance limiter | H |
| 49 | https://fernforge.github.io/devnotes/nestjs-typescript-7/ | TypeScript 7 and NestJS build-path caveat | M |
| 50 | https://www.postgresql.org/message-id/4CC4EBF8.7000000%40postnewspapers.com.au | Per-conversation counter with `UPDATE ... RETURNING` | M |
| 51 | https://www.twilio.com/docs/conversations-classic/read-horizon | Conversation-level read horizon and monotonic advancement | H |
| 52 | https://trtc.io/blog/details/read-receipts-chat-api-sdk-guide | Read cursor, unread derivation, multi-device behaviour | M |
| 53 | https://learn.clickhouse.com/databricks-and-clickhouse-better-together/569652 | ClickHouse primary key is not a uniqueness constraint | H |
| 54 | https://docs.gitlab.com/development/graphql_guide/pagination/ | Keyset pagination for performance and data stability | H |
| 55 | https://kafka.apache.org/blog/2025/03/18/apache-kafka-4.0.0-release-announcement/ | Kafka 4.0 removes ZooKeeper and runs KRaft only | H |
| 56 | https://www.rfc-editor.org/rfc/rfc9457.html | RFC 9457 problem details, media type and extension members (3.4) | H |
| 57 | https://www.rfc-editor.org/rfc/rfc9745.html | RFC 9745 `Deprecation` header and the Sunset ordering rule (3.8) | H |
| 58 | https://www.rfc-editor.org/rfc/rfc8594.html | RFC 8594 `Sunset` header (3.8) | H |
| 59 | https://www.rfc-editor.org/rfc/rfc6585.html | RFC 6585, 429 and `Retry-After` (3.5) | H |
| 60 | https://centrifugal.dev/docs/server/proxy | Subscribe proxy configuration, request fields, override and deny (3.6) | H |
| 61 | https://json-schema.org/draft/2020-12 | JSON Schema Draft 2020-12 per-type event schemas (4.2) | H |
| 62 | https://docs.stripe.com/webhooks/signatures | Timestamped HMAC-SHA256 signed string and tolerance (4.8) | H |
| 63 | https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries | `X-Hub-Signature-256` and constant-time comparison (4.8) | H |
| 64 | https://kafka.js.org/docs/consuming | kafkajs `autoCommit` default, `eachMessage` and manual commit (4.6) | H |
| 65 | https://prometheus.io/docs/practices/alerting/ | Symptom-based alerting (5.4) | H |
| 66 | https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/ | `for:` pending-to-firing semantics (5.4) | H |
| 67 | https://sre.google/workbook/alerting-on-slos/ | Burn-rate alerting | M |
| 68 | https://kafka.apache.org/documentation/#monitoring | Consumer lag semantics (5.4) | H |
| 69 | https://docs.confluent.io/platform/current/installation/configuration/producer-configs.html | Producer timeout and retry configuration | H |
| 70 | https://kafka.js.org/docs/configuration | kafkajs timeouts and retries (5.3) | H |
| 71 | https://kafka.js.org/docs/admin | kafkajs admin offset fetches (5.4) | H |
| 72 | https://redis.io/docs/latest/operate/oss_and_stack/management/replication/ | Redis asynchronous replication (5.3) | H |
| 73 | https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/ | Redis Sentinel failover (5.3) | H |
| 74 | https://redis.io/docs/latest/develop/pubsub/ | Redis Pub/Sub at-most-once delivery | H |
| 75 | https://opentelemetry.io/docs/concepts/sampling/ | Head versus tail sampling (5.4) | H |
| 76 | https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/tailsamplingprocessor | Tail-sampling policy names (5.4) | H |
| 77 | https://github.com/animir/node-rate-limiter-flexible/wiki/Insurance-Strategy | Insurance limiter behaviour (5.3) | H |
