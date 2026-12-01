# ADR-002 The per-conversation sequence as the ordering key

Status: Accepted; Section 2 settles it.

Context: Ordering must survive pagination, read cursors and reconnect recovery across devices, so every conversation needs a client-visible total order. A server timestamp alone cannot provide one: clock skew between application instances can give a later write an earlier timestamp; equal timestamps provide no total order, so two readers can disagree about which message came first; and a cursor built on timestamps can skip or replay rows when a clock moves backwards or a timestamp repeats.

Decision: Every conversation carries a per-conversation counter in the narrow conversation_sequence table, allocated in the send transaction with a single UPDATE ... RETURNING statement, so the sequence is assigned under the same lock as the insert and two concurrent sends cannot receive the same number [50]. Messages are ordered by (conversation_id, seq), the sequence pairs with the conversation id as the keyset pagination cursor, and timestamps never order anything. The counter starts at zero for a new conversation, and the first message write creates the counter row in the same transaction before incrementing it.

Consequences: The counter row lock is the hard write ceiling: concurrent sends to one conversation serialize on the counter row. The per-conversation counter row lock is the hard ceiling, contended at the sum of a conversation's participants' per-user limits and capped by the 300 per minute per tenant default; the 5.1 peak keeps the whole service near thirty messages per minute, so the lock never binds on human traffic and Section 3.5's defaults are validated against this arithmetic; the single relay worker is the operational ceiling under A17. The client-visible sequence is gapless except when retention or erasure has deleted rows, and that hole is an integrity signal for Section 3's catch-up. Keyset pagination on (conversation_id, seq) never skips or duplicates rows when new messages arrive between pages. System messages consume the same sequence and appear in the same keyset pages, while the unread derivation excludes them, as Section 2.1 states.

Rejected alternatives and why: A timestamp alone as the ordering key is rejected with the three failure modes above: clock skew, equal timestamps, and a cursor that skips or replays rows.

