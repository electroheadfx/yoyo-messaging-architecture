# ADR-003 The conversation-level read cursor

Status: Accepted; Section 2 settles it.

Context: Read state must be per participant and consistent across devices, and it must not grow with the number of messages a participant has read. A per-message read receipt multiplies rows and writes by participants times messages, while the unread answer a messaging interface needs can be computed from one position per participant per conversation.

Decision: Read state is one last_read_seq cursor per participant per conversation. Advancement uses a monotonic update with GREATEST, so an out-of-order or repeated advance never moves the cursor backwards, and one advance is one in-place update of one participant row. Unread counts are derived by counting messages whose seq is greater than last_read_seq, and system messages are excluded from that derivation. The cursor starts at zero for a participant who has never read, and an announcement participant row is inserted lazily on first open with the same default, so announcements use the same mechanism. The cursor's width and its initial value are held as assumptions: the bigint the column declares, and zero for a never-read participant.

Consequences: No per-message read state exists, so a request for who read a given message would need a new design; the cursor answers the unread count, not the per-message audience. The write cost is one in-place row update per advance, storage stays constant per participant per conversation, and write volume scales with read events rather than with messages. Advances are coalesced to a bounded cadence owned by Section 3's API contract, so a fast scroll produces a few updates rather than one per message. Multi-device consistency follows from the monotonic update with GREATEST: a device that falls behind cannot move the cursor backwards when it catches up.

Rejected alternatives and why: Per-message read receipts are rejected because they multiply rows and writes by participants times messages and complicate multi-device sync, while a single cursor gives the same unread answer at constant cost [51][52].
