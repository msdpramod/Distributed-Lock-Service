# Distributed Lock Service — Consensus, Leases & Fencing Tokens

A senior/principal-level HLD case study for designing a distributed coordination service that provides locks, leases, ownership, leader election, and fencing semantics across many clients and services.

The central lesson is:

> A distributed lock is not safe merely because one client believes it owns a key. Correctness requires that stale owners become unable to mutate the protected resource after ownership changes.

---

## 1. Problem Statement

Design a distributed lock service that allows clients to:

- acquire a lock for a resource
- renew a lock/lease
- release a lock
- wait for ownership
- perform leader election
- coordinate singleton work
- recover when clients or lock servers fail

The system must handle:

- process pauses
- network partitions
- clock skew
- lock-server failover
- duplicate requests
- stale owners
- fairness
- deadlocks
- high lock churn
- hot lock keys
- multi-region clients

---

## 2. Functional Requirements

Core APIs:

```http
POST   /locks/{resource}/acquire
POST   /locks/{resource}/renew
DELETE /locks/{resource}/release
GET    /locks/{resource}
```

Conceptual request:

```json
{
  "clientId": "worker-17",
  "requestId": "req-991",
  "ttlMs": 10000,
  "wait": true
}
```

Successful acquisition:

```json
{
  "resource": "job:42",
  "owner": "worker-17",
  "leaseId": "lease-551",
  "fencingToken": 8842,
  "expiresAt": 1786551000000
}
```

---

## 3. Non-Functional Requirements

- mutually exclusive ownership where required
- no stale-owner writes after takeover
- high availability
- low lock latency
- bounded failover time
- durable lock state when semantics require it
- monotonic fencing tokens
- tenant isolation
- observability
- protection against retry storms

---

## 4. What a Distributed Lock Actually Protects

Example:

```text
Lock key: account:123
Protected resource: database row, file, object, job, external service
```

The lock service coordinates ownership.

The protected resource must also participate in stale-owner protection if correctness is critical.

---

## 5. High-Level Architecture

```text
Clients
   |
   v
Lock API / Client Library
   |
   v
Consensus Cluster
   |
   +--> Leader
   +--> Followers
   |
   v
Replicated Lock State Machine
   |
   +--> Lock Table
   +--> Lease Table
   +--> Wait Queues
   +--> Fencing Counter
```

Protected systems:

```text
Database / Storage / Scheduler / Job Runner
        ^
        |
  fencing token validated here
```

---

## 6. Why One Redis Key Is Not the Whole Story

A single atomic key can provide exclusivity while that server is healthy.

But distributed failures introduce cases such as:

```text
client pauses
lease expires
another client acquires lock
old client resumes
```

Both may believe they are allowed to mutate the real resource unless fencing exists.

---

## 7. Lease vs Lock

A traditional lock may last until explicit unlock.

A lease has bounded lifetime:

```text
owner valid until expiry
```

Leases are safer for distributed systems because crashed clients eventually lose ownership.

---

## 8. Lock Record

Example:

```text
resourceKey
ownerClientId
leaseId
expiry
fencingToken
state
```

Optional:

```text
queue position
priority
tenantId
```

---

## 9. Acquire Flow

```text
Client -> Acquire(resource)
       -> consensus leader
       -> replicated state machine
       -> verify resource free/expired
       -> increment fencing token
       -> create lease
       -> return ownership
```

---

## 10. Consensus Why?

If multiple lock servers independently grant ownership, split brain can occur.

Consensus ensures one ordered history of lock mutations.

Conceptually use:

```text
Raft / Paxos-style replicated state machine
```

---

## 11. Consensus Group

Typical cluster:

```text
5 nodes
```

Requires majority:

```text
3/5
```

A minority partition cannot independently commit new ownership.

---

## 12. Leader

Leader serializes lock mutations into consensus log.

Followers replicate committed entries.

If leader fails, quorum elects a new leader.

---

## 13. Why Quorum Matters

Suppose cluster partitions:

```text
3 nodes | 2 nodes
```

Only 3-node side can commit.

This prevents both partitions from granting conflicting canonical locks.

---

## 14. CAP Trade-Off

A strongly consistent lock service favors consistency over availability during partition.

If quorum is unavailable:

```text
new lock acquisitions fail or block
```

This is preferable to unsafe dual ownership for critical coordination.

---

## 15. Lease Expiry

Lease valid until logical expiry.

Example:

```text
TTL = 10 sec
```

Client should renew well before expiration.

---

## 16. Renewal

```text
Client -> Renew(leaseId)
```

Server validates:

- same owner
- lease still current
- lease generation matches

Then extends expiry.

---

## 17. Do Not Renew After Ownership Changed

If lease expired and another client acquired lock:

```text
old lease renewal must fail
```

Never resurrect stale ownership.

---

## 18. Heartbeats

Client may periodically send heartbeat/renewal.

Example:

```text
TTL 15 sec
renew every 5 sec
```

Exact ratio depends on network and pause expectations.

---

## 19. GC Pause Problem

Worker A acquires lock for 10 sec.

Then JVM pauses for 30 sec.

Meanwhile:

```text
lease expires
worker B acquires lock
```

Worker A wakes and continues code.

This is the classic stale-owner failure.

---

## 20. Fencing Token

Every successful lock ownership gets increasing token:

```text
A -> token 41
B -> token 42
C -> token 43
```

Protected resource rejects operations with older token than latest observed.

---

## 21. Fencing Example

Worker A:

```text
token 41
```

Worker B later acquires:

```text
token 42
```

Storage sees token 42.

If A resumes and writes with 41:

```text
reject
```

---

## 22. Why Fencing Is Stronger Than TTL Alone

TTL only tells lock service that old owner is expired.

It does not physically stop old process from running.

Fencing makes downstream system reject stale work.

---

## 23. Downstream Contract

Protected resource stores:

```text
latestFenceToken
```

Mutation:

```text
if incomingToken < latestFenceToken:
    reject
else:
    apply and update latestFenceToken
```

---

## 24. Where Fencing Can Be Enforced

Examples:

- DB row version
- storage metadata version
- job ownership epoch
- message consumer generation
- object metadata generation

External systems that cannot validate tokens limit the safety achievable.

---

## 25. Token Scope

Fencing token should be monotonic for the protected resource/ownership domain.

No need for one global counter across unrelated resources unless design requires it.

---

## 26. Per-Resource Token

```text
lock A token 10
lock B token 998
```

This scales better than a global hot counter.

---

## 27. Lock Acquisition Idempotency

Client sends acquire, server commits, response is lost.

Client retries same `requestId`.

Without dedupe it might enqueue/acquire twice.

Use idempotency key.

---

## 28. Idempotency Record

```text
(clientId, requestId) -> original result
```

Retain long enough for retry window.

---

## 29. Release Idempotency

Duplicate release should be harmless.

If lock already released/ownership changed:

```text
return current state / no-op
```

Do not release another client's lease.

---

## 30. Owner Token on Release

Release request should include:

```text
leaseId / generation
```

Server verifies ownership before unlocking.

---

## 31. Compare-and-Delete

Unsafe:

```text
DELETE lockKey
```

Safe:

```text
delete only if stored leaseId == caller leaseId
```

Prevents stale client deleting a newer owner's lock.

---

## 32. Wait Queue

If lock is busy and client chooses wait:

```text
enqueue waiter
```

Possible states:

```text
WAITING
GRANTED
CANCELLED
TIMED_OUT
```

---

## 33. Fairness

Possible policies:

```text
FIFO
priority
random
best-effort
```

Strict fairness can reduce throughput and increase convoying.

---

## 34. Lock Convoy

Many clients queue behind one slow owner.

On release, one wakes and others remain waiting.

Heavy contention can serialize throughput badly.

---

## 35. Thundering Herd

Bad design:

```text
lock released -> wake 10K waiters
```

All race to acquire.

Better:

```text
wake/grant one or small bounded set
```

---

## 36. Server-Side Grant

Instead of notifying all waiters that lock is free, state machine directly assigns next waiter.

This avoids reacquisition race.

---

## 37. Waiter Disconnect

Client disappears while queued.

Need waiter TTL/session cleanup.

Otherwise queues leak forever.

---

## 38. Session-Based Locks

A client can own a session:

```text
sessionId
sessionTTL
```

Multiple ephemeral locks attach to session.

If session expires, locks release automatically.

This resembles coordination-service semantics.

---

## 39. Ephemeral Nodes / Locks

Lock exists only while client session remains valid.

Useful for:

- leader election
- service membership
- singleton tasks

---

## 40. Reentrant Lock

Same client may reacquire lock it already owns.

Store recursion count:

```text
owner=A,count=2
```

Release decrements count.

---

## 41. Reentrancy Risks

Client identity must be stable and unambiguous.

A restarted process reusing old client ID should not inherit stale ownership accidentally.

Use session/instance generation.

---

## 42. Non-Reentrant Simplicity

Many distributed lock services intentionally avoid reentrancy to reduce semantics/bugs.

Application can implement higher-level behavior if required.

---

## 43. Read Lock State

Read API may return:

```text
owner
remaining lease time
queue depth
fencing token
```

But observation is informational; state may change immediately afterward.

---

## 44. Do Not Use Check-Then-Act

Unsafe:

```text
if GET(lock) == free:
    do work
```

Another client may acquire after GET.

Use atomic acquire operation.

---

## 45. Leader Election Using Locks

Workers contend on:

```text
leader:service-X
```

Winner becomes leader while lease/session valid.

Every leadership term receives fencing epoch.

---

## 46. Leader Fencing

Old leader may resume after partition.

Downstream commands carry leadership epoch.

Followers/storage reject stale epoch.

---

## 47. Scheduler Ownership

Distributed scheduler can use:

```text
shard-17 lease + fencingToken
```

Only current epoch schedules jobs for shard.

---

## 48. Lock Granularity

Coarse lock:

```text
entire customer
```

Simple but low concurrency.

Fine lock:

```text
customer/order/item
```

Higher concurrency but more lock management/deadlock risk.

---

## 49. Lock Striping

Map many logical resources to bounded lock stripes:

```text
hash(resource) % 1024
```

Reduces lock metadata but introduces false contention.

---

## 50. Deadlock

Client A:

```text
holds lock X, waits for Y
```

Client B:

```text
holds Y, waits for X
```

Distributed deadlocks can persist until lease expiry.

---

## 51. Deadlock Prevention

Prefer canonical acquisition order:

```text
always lock smaller resource ID first
```

This prevents cycles when all clients follow rule.

---

## 52. Try-Lock + Timeout

Instead of waiting forever:

```text
try acquire for 2 sec
if failure -> release held locks and retry with jitter
```

Reduces permanent deadlock.

---

## 53. Deadlock Detection

Possible but expensive:

```text
build wait-for graph
find cycles
```

For many systems, leases + ordering are simpler.

---

## 54. Lock Timeout Is Not Transaction Timeout

Lock may expire while protected DB transaction still executes.

Fencing/version checks are needed at mutation boundary.

---

## 55. Lease Duration Trade-Off

Short lease:

- faster failure recovery
- more renewals
- sensitive to pauses/network jitter

Long lease:

- fewer renewals
- slower takeover after crash

---

## 56. Adaptive Lease?

Possible but risky.

Critical correctness protocols should prefer predictable lease semantics and robust renewal margins.

---

## 57. Clock Semantics

Clients should not decide ownership by local wall clock.

Canonical expiry belongs to lock service state machine/lease protocol.

---

## 58. Monotonic Time

Within a server process, duration measurement should prefer monotonic clocks where applicable.

Wall clock can jump due to NTP/manual changes.

---

## 59. Distributed Clock Skew

Avoid protocols requiring perfectly synchronized clocks for exclusive ownership.

Consensus ordering + epochs/fencing reduce dependence on wall-clock accuracy.

---

## 60. Lease Expiry Evaluation

Exact implementation can use leader-monotonic time plus bounded assumptions, logical ticks, or consensus lease semantics.

Important invariant:

```text
only canonical state machine grants next ownership
```

---

## 61. Leader Change and Leases

New consensus leader must safely reconstruct lease state.

Do not simply assume old leader's in-memory timers are valid.

---

## 62. Commit Before Grant

Lock acquisition should be committed to quorum before client receives successful ownership.

Otherwise leader crash could forget granted lock.

---

## 63. Release Commit

Release should also become committed state before next waiter is safely granted ownership.

---

## 64. Linearizability

For strict locks, acquire/release should appear in one total order per lock domain.

Consensus-backed state machine naturally provides this.

---

## 65. Read Consistency

Lock-state reads from stale followers can be misleading.

For authoritative ownership decisions, use leader/linearizable read path.

---

## 66. Stale Read Example

Follower says lock is free while leader already granted it.

If client acts based on follower GET without atomic acquire:

```text
correctness violation
```

---

## 67. Sharding Lock Service

One consensus group for every lock globally will not scale indefinitely.

Partition resource keys into many consensus groups.

---

## 68. Lock Shard

```text
shard = hash(resourceKey) % N
```

Each shard is independently replicated/consensus-managed.

---

## 69. Per-Shard Consensus

Example:

```text
100 lock shards
5 replicas per shard
```

Different locks can progress independently.

---

## 70. Cross-Shard Atomic Locking

Acquiring multiple locks across shards atomically requires distributed transaction/2PC/ordering complexity.

Prefer deterministic client lock order where possible.

---

## 71. Hot Lock

One key:

```text
leader:global-job
```

receives 100K acquire attempts/sec.

Consensus for that key becomes hotspot.

---

## 72. Hot Lock Mitigation

- client backoff/jitter
- wait queue instead of polling
- watch/notification mechanism
- redesign workload to shard ownership

A truly exclusive global resource is inherently serial.

---

## 73. Polling vs Watch

Bad:

```text
10K clients GET every 100 ms
```

Better:

```text
clients register wait/watch
server notifies relevant waiter
```

---

## 74. Watch Semantics

Watch is a hint that state changed.

Client should revalidate current canonical state after reconnect.

Do not treat one lost notification as correctness failure.

---

## 75. Queue Persistence

If strict FIFO fairness is promised, wait queue must be replicated/durable.

If fairness is best-effort, queue can be simpler.

Explicitly define contract.

---

## 76. Cancellation

Client waiting for lock may cancel.

Cancellation request is idempotent and removes waiter if still pending.

Race:

```text
grant and cancel happen concurrently
```

State machine ordering resolves one canonical outcome.

---

## 77. Acquire Timeout Race

Client times out locally while server commits acquisition.

Client must not assume it definitely failed.

Retry/status with same request ID resolves ambiguity.

---

## 78. UNKNOWN Outcome

Network timeout means:

```text
operation outcome may be unknown
```

Exactly like payments/other distributed writes.

Idempotency + status lookup matter.

---

## 79. Client Library

Provide library to hide protocol details:

```text
acquire
renew loop
fencing token
release
retry policy
```

But application must still use fencing token correctly.

---

## 80. Auto-Renew Danger

Library auto-renews lease, but application thread may be paused/stuck.

If renewal thread remains alive while business work is unhealthy, lock can be held indefinitely.

Use bounded work deadlines and health-aware renewal.

---

## 81. Renewal Failure

If renew cannot be confirmed before safety margin:

```text
application should stop protected work
```

Do not continue indefinitely hoping lock is still owned.

---

## 82. Release Best Effort

Client should release explicitly when done.

But correctness must not depend on release arriving; lease expiry handles crashes.

---

## 83. Redis SET NX PX Pattern

Common simple lock:

```text
SET resource uniqueOwnerToken NX PX ttl
```

Release via atomic compare-and-delete.

Good for many non-critical coordination cases.

---

## 84. Redis Failover Caveat

If replication is asynchronous:

```text
primary grants lock
primary dies before replica receives write
replica promoted
second client gets same lock
```

Thus plain failover can violate strict mutual exclusion.

---

## 85. Redlock-Style Multi-Node Approach

A client may attempt to acquire same lock on majority of independent Redis nodes within bounded time.

This improves failure tolerance over one instance in some models.

---

## 86. Redlock Caveat

Redlock-style algorithms have debated safety assumptions around timing, pauses, and failure models.

For critical fencing-sensitive systems, consensus-backed ownership plus fencing tokens is easier to reason about.

---

## 87. ZooKeeper / etcd-Style Coordination

Consensus-backed coordination systems provide primitives such as:

- ephemeral nodes/leases
- compare-and-swap
- watches
- ordered revisions

These are natural foundations for strict distributed locks.

---

## 88. Sequential Node Lock Pattern

Coordination service may create ordered ephemeral nodes:

```text
lock-0001
lock-0002
lock-0003
```

Smallest sequence owns lock.

Each waiter watches predecessor rather than root.

---

## 89. Why Watch Predecessor?

If everyone watches lock root:

```text
release -> herd wakeup
```

Watching predecessor wakes only next contender.

---

## 90. Fair FIFO Lock

Sequential-node pattern naturally provides approximate FIFO fairness.

Trade-off:

more metadata operations than simple CAS lock.

---

## 91. Priority Lock

Priority queue can grant higher-priority waiter first.

Need starvation protection for low-priority clients.

---

## 92. Starvation

One waiter repeatedly loses to new higher-priority contenders.

Mitigate with:

- FIFO
- aging
- max priority burst

---

## 93. Multi-Tenancy

Namespace locks by tenant:

```text
tenantId/resourceKey
```

Apply quotas:

- locks/sec
- concurrent leases
- waiters
- watches

---

## 94. Namespace Security

Client should only acquire locks for authorized resource namespace.

Lock service is infrastructure; unauthorized locking can become denial-of-service.

---

## 95. Authentication

Use:

- mTLS/service identity
- OAuth/JWT where appropriate
- workload identity

---

## 96. Authorization

Policy example:

```text
order-service can lock order/*
job-scheduler can lock scheduler/*
```

---

## 97. Audit Log

Track:

```text
acquire
grant
renew
release
expire
force-revoke
leader change
```

Useful for debugging ownership incidents.

---

## 98. Force Revocation

Administrative revoke may be required.

Revocation should increment generation/fencing state so old owner cannot continue safely.

---

## 99. Lock Version / Epoch

Each ownership transition increments:

```text
epoch
```

This can serve as fencing token.

---

## 100. Storage Model

For each shard consensus group:

```text
resource -> lock state
requestId -> dedupe result
session -> leases
wait queue
```

State is replicated via consensus log and snapshots.

---

## 101. Consensus Log Growth

High lock churn creates large log.

Periodically snapshot state and compact old log entries.

---

## 102. Snapshot Safety

Snapshot must capture state machine revision/index.

Followers restore snapshot then replay newer committed log entries.

---

## 103. Durable Wait Queue Cost

Persisting millions of waiters increases state size.

For extremely hot keys, redesign workload rather than endlessly scale a serial lock queue.

---

## 104. Capacity Estimate

Assume:

```text
10M active lock keys
500K acquire/release ops/sec
RF/consensus replicas = 3 or 5
```

Capacity must include replication traffic, renewal traffic, watches, and hot-key skew.

---

## 105. Renewal Amplification

1M active leases renewing every 5 sec:

```text
200K renewals/sec
```

Lease duration strongly affects infrastructure load.

---

## 106. Session Aggregation

Instead of renewing 100 locks individually, renew one session lease that owns many ephemeral locks.

Can dramatically reduce heartbeat load.

---

## 107. Session Blast Radius

If one session expires, all attached locks disappear.

Good for process crash cleanup, but understand blast radius.

---

## 108. Multi-Region Architecture

Options:

```text
1. one global consensus group/shard set
2. home region per lock namespace
3. independent regional locks for region-scoped resources
```

Choose based on correctness domain.

---

## 109. Global Consensus Cost

Consensus across distant regions adds WAN RTT to acquisition/renewal.

Strong global locks are inherently latency-sensitive.

---

## 110. Home Region

For globally named resource:

```text
resource -> home region
```

All ownership changes route there.

Reduces consensus geography complexity but remote clients pay WAN latency.

---

## 111. Region-Scoped Locks

If resource itself is regional, keep lock local.

Do not pay global coordination cost unnecessarily.

---

## 112. Multi-Region Partition

If home-region quorum cannot be reached:

```text
stop granting new locks
```

for strict lock semantics.

Availability is sacrificed to preserve ownership safety.

---

## 113. Regional Failover

Failover requires:

- majority/consensus authority
- newer ownership epoch
- downstream fencing

Do not DNS-failover a lock service into an independent writable cluster without shared consensus/fencing semantics.

---

## 114. Disaster Recovery

If consensus quorum is permanently lost, restore from snapshot/log backup only with explicit disaster procedure.

Risk of resurrecting stale lock state must be considered.

---

## 115. Locks Are Usually Ephemeral

After catastrophic restore, many old leases should not simply be treated as valid.

Safer recovery may revoke all leases and require reacquisition with higher global recovery epoch.

---

## 116. Recovery Epoch

Cluster disaster recovery can increment a cluster-wide generation.

All newly issued tokens dominate tokens from pre-disaster state.

Useful when downstream supports composite fencing:

```text
(clusterEpoch, resourceToken)
```

---

## 117. Network Timeout to Lock Service

Client cannot tell if renew succeeded.

If remaining safety window is small:

```text
stop protected work
```

Do not assume success.

---

## 118. Client Partition

Client loses connectivity to lock quorum but can still reach database.

Without fencing, it may continue stale writes.

With fencing, new owner eventually gets higher token and old writes become rejectable.

---

## 119. Protecting External APIs

If external API cannot validate fencing token, lock alone cannot absolutely stop stale calls after lease loss.

Mitigations:

- idempotency keys
- operation versions
- owner epochs stored in intermediary DB

Know the limitation.

---

## 120. Database Fencing Example

```sql
UPDATE job_state
SET status = 'DONE', fence_token = :newToken
WHERE job_id = :id
  AND fence_token <= :newToken;
```

Exact SQL depends on schema, but concept is conditional monotonic update.

---

## 121. Object Storage Fencing

Store generation in object metadata.

Conditional PUT succeeds only if incoming generation is current/newer.

---

## 122. Message Consumer Fencing

Consumer group generation IDs are conceptually similar:

old consumer from previous generation should not commit offsets after rebalance.

---

## 123. Lock vs Semaphore

Lock:

```text
1 owner
```

Semaphore:

```text
N permits
```

Distributed semaphore can use same consensus state-machine approach.

---

## 124. Distributed Semaphore

State:

```text
capacity=100
holders={...}
```

Acquire decrements available permit count atomically.

Useful for concurrency limiting.

---

## 125. Reader-Writer Lock

Multiple readers OR one writer.

More complex distributed state and fairness semantics.

Only implement if real workload requires it.

---

## 126. Barrier / Latch

Coordination service can also support:

- barrier
- countdown latch
- election

But keep core lock primitive small and reliable.

---

## 127. Lock Service vs Database Row Lock

If all contenders already use one strongly consistent database, a DB row/advisory lock may be simpler.

Do not introduce distributed lock service unnecessarily.

---

## 128. Optimistic Concurrency Alternative

Instead of locking:

```text
UPDATE ... WHERE version = oldVersion
```

CAS/optimistic concurrency often scales better for low-contention business data.

---

## 129. When Not to Use Distributed Locks

Avoid locks when:

- operation can be made idempotent
- DB unique constraint solves problem
- CAS/versioning is enough
- work can be partitioned deterministically
- queue ownership already serializes processing

Locks add coordination latency and failure modes.

---

## 130. Example: Inventory

Instead of distributed lock around inventory:

```sql
UPDATE inventory
SET available = available - 1
WHERE sku = ? AND available > 0;
```

Atomic DB constraint may be simpler and safer.

---

## 131. Example: Singleton Job

A recurring cleanup job should execute once cluster-wide.

Lease + fencing epoch works well.

If old worker resumes, downstream job state rejects stale epoch.

---

## 132. Example: File Processing

Multiple workers discover same file.

Better options:

```text
queue partition ownership
DB conditional claim
or lock + fencing
```

Choose simplest primitive supporting correctness.

---

## 133. Retry Policy

Acquire retry:

```text
exponential backoff + jitter
```

Do not hammer consensus leader every few milliseconds.

---

## 134. Retry Budget

Bound total retries per client/request.

During lock-service overload, unlimited retry amplifies failure.

---

## 135. Circuit Breaker

For noncritical lock use cases, callers can fail fast if service unhealthy.

For correctness-critical lock, bypassing lock is usually unsafe.

---

## 136. Fail-Open vs Fail-Closed

Critical financial/job ownership:

```text
fail closed
```

Optional cache-refresh coordination:

```text
may fail open and allow duplicate refresh
```

Semantics depend on consequence of duplicate work.

---

## 137. Graceful Degradation

During consensus degradation:

- deny new critical locks if no quorum
- preserve existing valid leases only according to safe lease semantics
- reject huge wait queues
- shed diagnostic reads
- prioritize renewals vs low-priority acquires carefully

---

## 138. Renewal Priority

If service overloaded, blindly prioritizing all renewals may let stale workloads monopolize resources.

Use tenant/priority policy and admission control.

---

## 139. Hot Shard

Hash distribution may still produce one shard with many hot locks.

Support shard split/reassignment and capacity-aware placement.

---

## 140. Rebalancing Lock Shards

Moving consensus groups requires preserving:

- committed lock state
- fencing counters
- wait queues
- session ownership

Never reset fencing token during migration.

---

## 141. Migration Epoch

Shard migration can increment configuration epoch so stale old replicas cannot serve writes.

---

## 142. Observability

Key metrics:

```text
acquire_latency_p50/p95/p99
acquire_success_rate
renew_latency
renew_failures
active_leases
expired_leases
wait_queue_depth
lock_contention_rate
fencing_rejections
consensus_commit_latency
leader_changes
quorum_unavailable
```

---

## 143. Hot-Key Metrics

Track top contended resources:

```text
waiters per key
acquires/sec
hold duration
renew count
```

Often application redesign is needed.

---

## 144. Lease Health Metrics

Track:

```text
lease remaining time at renewal
late renewals
expired while working
client pause durations
```

Useful for JVM/GC-sensitive workloads.

---

## 145. Consensus Metrics

```text
leader election count
commit index lag
replication lag
snapshot duration
log size
quorum health
```

---

## 146. SLO Example

Assumptions:

```text
99.9% uncontended acquire < 25 ms within region
99.99% successful renewal before safety deadline
```

Exact values depend on consensus topology and durability.

---

## 147. Security Failure Scenario

Compromised client acquires thousands of locks and never releases intentionally.

Mitigate with:

- authz namespace limits
- max lease duration
- concurrent lock quotas
- tenant rate limits
- administrative revoke

---

## 148. Operational Failure Scenario

Consensus leader GC pauses for 20 sec.

Followers elect new leader.

Old leader wakes.

Consensus protocol prevents it from committing stale entries once it recognizes newer term.

Downstream fencing protects against stale clients from old ownership terms.

---

## 149. Principal Engineer Failure Scenario

Assume:

```text
5-node consensus group
300K lock operations/sec
1M active leases
```

During peak processing:

```text
leader experiences 18-second GC pause
network isolates leader from 3 nodes but leaves it connected to clients
majority elects new leader
several clients held 10-second leases from old term
new leader expires/reassigns those locks
old clients continue talking to old leader briefly
some protected workers can still reach database
client retry traffic triples
```

A weak design can produce:

```text
old leader/client believes lease valid
+
new leader grants replacement lease
-> two workers mutate same resource
```

Principal-level response:

1. consensus requires majority before granting/renewing ownership
2. isolated old leader cannot commit lease renewals without quorum
3. newly granted ownership receives higher fencing token
4. protected database/storage validates fencing tokens on every critical mutation
5. old worker with lower token is rejected even if process continues running
6. clients treat uncertain renew result as unsafe near expiry and stop protected work
7. deduplicate retries with request IDs
8. rate-limit and jitter reacquisition storm
9. prioritize consensus health and bounded renewal traffic
10. avoid waking all waiters after failover
11. recover wait queues from replicated state/snapshot
12. preserve fencing counters across leader changes and shard migration
13. alert on stale-fence rejections because they reveal real split-brain/stale-worker behavior
14. use session expirations for crashed clients, but do not rely on TTL alone
15. fail closed for correctness-critical ownership while quorum is unavailable
16. investigate GC pause separately; coordination layer should use tuned runtimes and small predictable state

Core principle:

> Consensus decides who the current owner is; fencing ensures everybody else is powerless after ownership changes.

---

## 150. Interview Follow-Up Questions

Be prepared for:

- What is the difference between a lock and a lease?
- Why do distributed locks expire?
- What happens if a client pauses longer than TTL?
- What is a fencing token?
- Why is fencing necessary even with leases?
- Where is fencing validated?
- Why use consensus for strict locks?
- How does quorum prevent split brain?
- What happens when lock-service leader fails?
- How do you safely release a lock?
- Why compare-and-delete?
- How do idempotent acquire retries work?
- How do wait queues avoid thundering herd?
- FIFO vs priority fairness?
- How do distributed deadlocks happen?
- How can you prevent deadlocks?
- What are ephemeral/session locks?
- Redis SET NX PX limitations?
- What are Redlock-style caveats?
- How would ZooKeeper/etcd implement locks?
- How do you shard a distributed lock service?
- What happens to fencing tokens during migration?
- How would you design multi-region locks?
- When should you avoid distributed locks entirely?

---

## 151. Interview Summary

The transferable concepts in this design are:

```text
Consensus
Quorum
Linearizability
Leases
Lease renewal
Session expiry
Fencing tokens
Ownership epochs
Idempotency
Compare-and-delete
Wait queues
Fairness
Thundering herd
Deadlocks
Leader election
Ephemeral ownership
Hot locks
Sharded consensus groups
Redlock caveats
ZooKeeper/etcd coordination
Backpressure
Multi-region coordination
Fail-open vs fail-closed
Observability
```

A strong HLD answer should separate three problems:

```text
1. Ownership decision — who owns the lock now?
2. Failure detection — when may ownership safely move?
3. Stale-owner protection — how do we stop the previous owner from causing damage?
```

The Principal-level insight is:

> **A distributed lock without downstream fencing may provide the illusion of mutual exclusion while still allowing stale owners to corrupt the protected resource.**
