# 📘 Day 18 — Microservices Part 2: Distributed Data, Messaging, Observability, Docker, CI/CD & Git

**Duration**: ~5 hours
**Goal**: Keep data consistent across services with sagas and the outbox pattern, explain Kafka and RabbitMQ, follow a request through many services, put an application into a container, describe a delivery pipeline, and use Git with confidence, also when something went wrong.

---

## 📑 Table of Contents

1. [Data Across Services](#1-data-across-services)
   - 1.1 The Problem · 1.2 Saga: Choreography · 1.3 Saga: Orchestration · 1.4 What a Saga Does Not Give You
   - 1.5 The Outbox Pattern · 1.6 Idempotent Consumers · 1.7 CQRS · 1.8 Event Sourcing · 1.9 Which One When
2. [Messaging](#2-messaging)
   - 2.1 Basic Terms · 2.2 Kafka · 2.3 Kafka: Order, Groups, Offsets · 2.4 Kafka: Safety · 2.5 RabbitMQ
   - 2.6 Kafka or RabbitMQ · 2.7 When Processing Fails · 2.8 Consumer Lag · 2.9 Events Change Too
3. [Observability](#3-observability)
   - 3.1 Three Kinds of Signals · 3.2 Distributed Tracing · 3.3 Central Logs: ELK · 3.4 Metrics · 3.5 Health: Liveness and Readiness · 3.6 Alerts and Error Budgets · 3.7 The Trace ID and Threads · 3.8 Linux Commands for a Broken Server
4. [Docker](#4-docker)
   - 4.1 Container and Virtual Machine · 4.2 Images and Layers · 4.3 The Dockerfile · 4.4 `CMD` and `ENTRYPOINT`
   - 4.5 Multi-Stage Builds · 4.6 Commands · 4.7 Volumes and Networks · 4.8 Compose · 4.9 Java in a Container · 4.10 Security · 4.11 When a Container Does Not Work
5. [Kubernetes in 15 Minutes](#5-kubernetes-in-15-minutes)
   - 5.1 The Objects · 5.2 A Rolling Update · 5.3 Automatic Scaling
6. [CI/CD](#6-cicd)
   - 6.1 The Terms · 6.2 A Pipeline · 6.3 Jenkins · 6.4 GitHub Actions · 6.5 What a Pipeline Really Is
7. [Git](#7-git)
   - 7.1 How Git Thinks · 7.2 The Daily Commands · 7.3 Branches and Merge · 7.4 Rebase · 7.5 Conflicts
   - 7.6 Cherry-Pick · 7.7 Stash · 7.8 Reset · 7.9 Revert · 7.10 Remote: Fetch, Pull, Push · 7.11 Reflog: the Safety Net
   - 7.12 Finding Things: Log, Blame, Bisect · 7.13 `.gitignore` · 7.14 Branching Strategies · 7.15 Pull Requests
   - 7.16 Settings and Worktrees
8. [Workshop: A Complete Hospital Architecture](#8-workshop-a-complete-hospital-architecture)
9. [Practice — Solved](#9-practice--solved)
10. [Common Mistakes & Anti-Patterns (10)](#10-common-mistakes--anti-patterns)
11. [Interview Questions & Answers (60+)](#11-interview-questions--answers)

> [!NOTE]
> All **Git** sessions are real (Git 2.5x), and so are the Java programs. Kafka, RabbitMQ, Kubernetes, Jenkins and the `docker build` and `docker run` commands were **not run here**. Their mechanics are shown with small simulations in plain Java, and their configuration is shown for reference.

---

## 1. Data Across Services

### 1.1 The Problem

In a monolith, this was one transaction:

```
 @Transactional discharge():   admission closed  +  bed released  +  invoice created     all or nothing
```

With three services, there are three databases. If the invoice fails, the admission is already closed. What now?

**Two-phase commit (2PC, XA)**: a coordinator first asks everybody "can you commit?" and then says "commit".

| Why it is rarely used between services |
|---|
| All participants hold their locks until the slowest one has answered |
| If the coordinator dies in the middle, the others wait with open locks |
| Kafka, most NoSQL databases and REST services do not support it |

The usual answer is a **saga**.

### 1.2 Saga: Choreography

> **Saga**: a chain of **local transactions**. If a step fails, the earlier steps are undone with **compensating actions**.

**Choreography**: there is no boss. Each service reacts to events and publishes its own:

```
 Admission ──"PatientDischarged"──► Bed ──"BedReleased"──► Billing ──"InvoiceCreated"──► …
                                                              │ fails
 Admission ◄──"DischargeCancelled"── Bed ◄──"InvoiceFailed"───┘      everybody undoes their own step
```

```java
class Bus {                                                                             // stands for Kafka or RabbitMQ
    private final Map<String, List<Consumer<String>>> handlers = new LinkedHashMap<>();
    void on(String event, Consumer<String> h) { handlers.computeIfAbsent(event, k -> new ArrayList<>()).add(h); }
    void publish(String event, String id) { System.out.println("  event " + event); handlers.getOrDefault(event, List.of()).forEach(h -> h.accept(id)); }
}
static Map<String, String> run(boolean billingWorks) {
    var bus = new Bus(); var state = new TreeMap<>(Map.of("admission", "OPEN", "bed", "OCCUPIED", "invoice", "none"));
    bus.on("PatientDischarged", id -> { state.put("bed", "FREE"); bus.publish("BedReleased", id); });                        // bed service
    bus.on("BedReleased",       id -> { if (billingWorks) { state.put("invoice", "CREATED"); bus.publish("InvoiceCreated", id); } else bus.publish("InvoiceFailed", id); });
    bus.on("InvoiceFailed",     id -> { state.put("bed", "OCCUPIED"); bus.publish("BedReservedAgain", id); });               // compensation
    bus.on("BedReservedAgain",  id -> state.put("admission", "OPEN"));                                                       // compensation
    state.put("admission", "DISCHARGED"); bus.publish("PatientDischarged", "7");
    return state;
}
System.out.println(run(true)); System.out.println(run(false));
```
**Output**:
```
  event PatientDischarged
  event BedReleased
  event InvoiceCreated
{admission=DISCHARGED, bed=FREE, invoice=CREATED}
  event PatientDischarged
  event BedReleased
  event InvoiceFailed
  event BedReservedAgain
{admission=OPEN, bed=OCCUPIED, invoice=none}
```

### 1.3 Saga: Orchestration

**Orchestration**: one component, the **orchestrator**, knows all steps, calls them, and in case of an error calls the compensations **in reverse order**:

```java
record Step(String name, Runnable action, Runnable compensation) {}

class Saga {
    private final List<Step> steps = new ArrayList<>();
    Saga step(String name, Runnable action, Runnable compensation) { steps.add(new Step(name, action, compensation)); return this; }
    boolean run() {
        var done = new ArrayDeque<Step>();
        for (Step s : steps) {
            try { s.action().run(); done.push(s); System.out.println("  ✔ " + s.name()); }                // real project: save the state after each step
            catch (RuntimeException e) {
                System.out.println("  ✘ " + s.name() + ": " + e.getMessage());
                while (!done.isEmpty()) { Step u = done.pop(); u.compensation().run(); System.out.println("  ↩ undo " + u.name()); }
                return false;
            }
        }
        return true;
    }
}
boolean ok = new Saga()
    .step("close admission", () -> {}, () -> {})
    .step("release bed",     () -> {}, () -> {})
    .step("create invoice",  () -> { throw new IllegalStateException("insurance number is missing"); }, () -> {})
    .step("send letter",     () -> {}, () -> {})
    .run();
System.out.println("completed: " + ok);
```
**Output**:
```
  ✔ close admission
  ✔ release bed
  ✘ create invoice: insurance number is missing
  ↩ undo release bed
  ↩ undo close admission
completed: false
```

| | Choreography | Orchestration |
|---|---|---|
| Control | Distributed, through events | One central place |
| Coupling | Loose | The orchestrator knows all participants |
| Where do I see the process? | Nowhere completely | In one class |
| Good for | 2 to 4 simple steps | Many steps, branches, waiting times |
| Danger | Cycles, nobody understands the whole | Too much business logic in the orchestrator |
| Tools | Kafka, RabbitMQ | Camunda, Temporal, Spring State Machine, own code with a state table |

### 1.4 What a Saga Does Not Give You

A saga is **ACD without the I**: there is no isolation. Others can see the state between the steps, for example a free bed that is taken back a moment later.

- **Compensation is not a rollback.** An invoice is not deleted. It is *cancelled* with a second document. A mail cannot be unsent; you send a correction.
- Show the state in between: `DISCHARGE_PENDING` instead of `DISCHARGED`. Others then know that it is not final (*semantic lock*).
- Order the steps well: first the ones that can fail, last the ones that cannot be undone.
- Compensations must succeed in the end. They are repeated until they do, so they must be **idempotent**.
- After a crash, the orchestrator must know where it was, so it stores its state in a database.

### 1.5 The Outbox Pattern

**The dual-write problem**: how do you change the database **and** send a message, without losing one of them?

```
 save(); send();    crash in between → the message is lost
 send(); save();    save fails       → a message about something that never happened
```

**The solution**: write the message into a table, in the **same transaction** as the business data. A separate process sends it:

```
 ┌──────────── one transaction ───────────┐        ┌─────────────┐
 │ UPDATE admission SET status = …        │        │  Relay      │
 │ INSERT INTO outbox (id, type, payload) │ ─────► │ reads outbox│ ──► Kafka
 └────────────────────────────────────────┘        │ marks "sent"│
                                                   └─────────────┘
```

```java
record Msg(long id, String type, String payload) {}
class Db2 { final List<String> admissions = new ArrayList<>(); final LinkedHashMap<Long, Msg> outbox = new LinkedHashMap<>(); long n; }

class Relay {
    private final Db2 db; private final List<Msg> broker;
    Relay(Db2 db, List<Msg> broker) { this.db = db; this.broker = broker; }
    void poll(boolean crashBeforeMark) {
        for (Msg m : List.copyOf(db.outbox.values())) {
            broker.add(m);                                                            // 1. send
            if (crashBeforeMark) { System.out.println("  crash after sending, before marking"); return; }
            db.outbox.remove(m.id());                                                 // 2. mark as sent
        }
    }
}
var db = new Db2(); var broker = new ArrayList<Msg>(); var relay = new Relay(db, broker);
db.admissions.add("7:DISCHARGED"); db.outbox.put(1L, new Msg(++db.n, "PatientDischarged", "7"));          // together in ONE transaction
relay.poll(true);
relay.poll(false);                                                                                       // after the restart
System.out.println("in the broker: " + broker);
```
**Output**:
```
  crash after sending, before marking
in the broker: [Msg[id=1, type=PatientDischarged, payload=7], Msg[id=1, type=PatientDischarged, payload=7]]
```

The message arrived **twice**. The outbox guarantees *at least once*, never "lost". So the receiver must be able to handle duplicates (next section).

Instead of polling, **Change Data Capture** (Debezium) reads the transaction log of the database and sends new outbox rows with very little delay.

### 1.6 Idempotent Consumers

```java
class BillingConsumer {
    private final Set<Long> processed = new HashSet<>(); int invoices = 0;            // in reality: a table with the message ID as the primary key
    void on(long messageId, String patient) {
        if (!processed.add(messageId)) { System.out.println("  message " + messageId + " already known, ignored"); return; }
        invoices++;                                                                   // in the SAME transaction as the insert of the ID
    }
}
var billing = new BillingConsumer();
billing.on(1, "7"); billing.on(1, "7"); billing.on(2, "8");
System.out.println("invoices: " + billing.invoices);
```
**Output**:
```
  message 1 already known, ignored
invoices: 2
```

Other ways: make the operation idempotent by nature (`SET status = 'PAID'` instead of `balance = balance - 100`), or use a unique key from the business (`invoice per admission`).

### 1.7 CQRS

> **Command Query Responsibility Segregation**: one model for **writing** and another one for **reading**.

```
 Command (discharge) ──► WRITE model: normalized, rules, transactions ──► [SQL]
                                          │ event
                                          ▼
 Query (overview) ◄── READ model: one flat table, exactly like the page ◄── projection
```

```java
record Discharged(long admission, String patient, String ward, LocalDate date) {}

class WriteModel {                                                                    // rules
    private final Set<Long> open = new HashSet<>(Set.of(1L, 2L, 3L)); private final List<Consumer<Discharged>> listeners = new ArrayList<>();
    void subscribe(Consumer<Discharged> l) { listeners.add(l); }
    void discharge(long id, String patient, String ward) {
        if (!open.remove(id)) throw new IllegalStateException("already discharged");
        listeners.forEach(l -> l.accept(new Discharged(id, patient, ward, LocalDate.of(2024, 3, 15))));
    }
}
class WardStatistics {                                                                // read model: prepared for ONE question
    final Map<String, Integer> perWard = new TreeMap<>();
    void on(Discharged e) { perWard.merge(e.ward(), 1, Integer::sum); }
}
var write = new WriteModel(); var read = new WardStatistics(); write.subscribe(read::on);
write.discharge(1, "Asha", "ICU"); write.discharge(2, "Ravi", "OPD"); write.discharge(3, "Meera", "ICU");
System.out.println("discharges per ward: " + read.perWard);
```
**Output**:
```
discharges per ward: {ICU=2, OPD=1}
```

| 👍 | 👎 |
|---|---|
| Fast queries without joins | The read model is a little behind (eventual consistency) |
| Reading and writing scale separately | More code, more moving parts |
| Several read models, also in Elasticsearch | Must be rebuilt if it was wrong |

**CQRS does not need** event sourcing, two databases, or microservices. The small version is just: entities for commands, DTO projections for queries (Day 15). Often this is enough.

### 1.8 Event Sourcing

> Do not store the current **state**, but **all events** that led to it. The state is calculated.

```java
sealed interface Event permits Admitted, Moved, DischargedEv {}
record Admitted(String patient, String ward) implements Event {}
record Moved(String ward) implements Event {}
record DischargedEv(String reason) implements Event {}

record Stay(String patient, String ward, boolean open) {
    static Stay replay(List<Event> events) {
        Stay s = null;
        for (Event e : events) s = switch (e) {
            case Admitted a      -> new Stay(a.patient(), a.ward(), true);
            case Moved m         -> new Stay(s.patient(), m.ward(), true);
            case DischargedEv d  -> new Stay(s.patient(), s.ward(), false);
        };
        return s;
    }
}
List<Event> log = List.of(new Admitted("Asha", "ER"), new Moved("ICU"), new Moved("WARD-7"), new DischargedEv("recovered"));
System.out.println("now:             " + Stay.replay(log));
System.out.println("after two events: " + Stay.replay(log.subList(0, 2)));
```
**Output**:
```
now:             Stay[patient=Asha, ward=WARD-7, open=false]
after two events: Stay[patient=Asha, ward=ICU, open=true]
```

| 👍 | 👎 |
|---|---|
| Complete history, nothing is overwritten | Querying needs read models (CQRS) |
| Any moment in the past can be reconstructed | Old event formats must remain readable forever |
| New read models can be built from old events | Long histories need **snapshots** |
| | Deleting personal data is difficult (data protection) |

You know the principle: a bank account is a list of bookings, and Git is a list of commits. Use it where the **history** has business value, and not for master data.

### 1.9 Which One When

| Situation | Choose |
|---|---|
| Both changes are in one service | A local transaction. **Always check this first!** |
| A process over several services | Saga |
| Change data and publish an event | Outbox |
| Receive events | Idempotent consumer |
| Reading is much more frequent or needs other structures than writing | CQRS |
| The history itself has business value | Event sourcing |
| "It must be consistent at every moment, over three services" | Reconsider the cut: these three probably belong together |

---

## 2. Messaging

### 2.1 Basic Terms

| Term | Meaning |
|---|---|
| **Producer, consumer** | Sends, receives |
| **Broker** | The server in between |
| **Queue** (point to point) | Each message is processed by **one** consumer |
| **Topic** (publish/subscribe) | Each group of subscribers gets **every** message |
| **Command** | "Do this!" (one receiver, imperative: `CreateInvoice`) |
| **Event** | "This has happened" (any number of receivers, past tense: `PatientDischarged`) |

**Delivery guarantees:**

| Guarantee | Meaning | Achieved by |
|---|---|---|
| At most once | May be lost, never twice | Confirm **before** processing |
| **At least once** | Never lost, may come twice | Confirm **after** processing |
| Exactly once | Neither | Inside Kafka with transactions; otherwise **at least once + idempotent consumer** |

### 2.2 Kafka

> Kafka is a **distributed log**. Messages are appended and stay there, even after somebody has read them.

```
 Topic "admissions"
 Partition 0  │ 0 │ 1 │ 2 │ 3 │ 4 │ 5 │──► new messages at the end
 Partition 1  │ 0 │ 1 │ 2 │ 3 │──►                 each number is an OFFSET
 Partition 2  │ 0 │ 1 │ 2 │ 3 │ 4 │──►
                        ▲
                        └ consumer group "billing" has read up to here
```

| Term | Meaning |
|---|---|
| **Topic** | A named log |
| **Partition** | A part of the topic. The unit for **parallel work and for order** |
| **Offset** | The position of a message in its partition |
| **Key** | Decides about the partition: the same key always goes to the same partition |
| **Consumer group** | Consumers that share the work. Each partition belongs to exactly one of them |
| **Broker, cluster** | One server, all servers together |
| **Replication factor** | On how many brokers a copy exists, usually 3 |
| **Retention** | How long messages are kept: 7 days by default |
| KRaft | Kafka manages itself. ZooKeeper is no longer needed since version 4.0 |

### 2.3 Kafka: Order, Groups, Offsets

A small model of a topic shows the three most important rules:

```java
record Rec(String key, String value) {}
class Topic {
    final List<List<Rec>> partitions; int roundRobin = 0;
    Topic(int n) { partitions = IntStream.range(0, n).mapToObj(i -> (List<Rec>) new ArrayList<Rec>()).toList(); }
    void send(String key, String value) {                                                          // Kafka uses the murmur2 hash; the principle is the same
        int p = key == null ? roundRobin++ % partitions.size() : Math.floorMod(key.hashCode(), partitions.size());
        partitions.get(p).add(new Rec(key, value));
    }
}
class Group {
    final String name; final Topic topic; final int[] offset;
    Group(String name, Topic t) { this.name = name; topic = t; offset = new int[t.partitions.size()]; }
    Map<String, List<Integer>> assign(int consumers) {                                             // each partition gets exactly one consumer
        var m = new TreeMap<String, List<Integer>>(); for (int c = 1; c <= consumers; c++) m.put(name + "-" + c, new ArrayList<>());
        for (int p = 0; p < offset.length; p++) m.get(name + "-" + (p % consumers + 1)).add(p);
        return m;
    }
    List<String> poll(int partition) { var l = topic.partitions.get(partition); var r = l.subList(offset[partition], l.size()).stream().map(Rec::value).toList(); offset[partition] = l.size(); return r; }
}
var t = new Topic(3);
for (String e : List.of("admitted", "moved", "discharged")) for (String patient : List.of("P1", "P2", "P3", "P4")) t.send(patient, patient + " " + e);
for (int p = 0; p < 3; p++) System.out.println("partition " + p + ": " + t.partitions.get(p).stream().map(Rec::value).toList());

var billing = new Group("billing", t); var statistics = new Group("statistics", t);
for (int n : new int[]{1, 2, 3, 4}) System.out.println(n + " consumers: " + billing.assign(n));
System.out.println("billing reads partition 1:    " + billing.poll(1));
System.out.println("billing reads it again:       " + billing.poll(1));
System.out.println("statistics reads partition 1: " + statistics.poll(1).size() + " messages, independently");
billing.offset[1] = 0;
System.out.println("billing resets its offset:    " + billing.poll(1).size() + " messages again");
```
**Output**:
```
partition 0: [P1 admitted, P4 admitted, P1 moved, P4 moved, P1 discharged, P4 discharged]
partition 1: [P2 admitted, P2 moved, P2 discharged]
partition 2: [P3 admitted, P3 moved, P3 discharged]
1 consumers: {billing-1=[0, 1, 2]}
2 consumers: {billing-1=[0, 2], billing-2=[1]}
3 consumers: {billing-1=[0], billing-2=[1], billing-3=[2]}
4 consumers: {billing-1=[0], billing-2=[1], billing-3=[2], billing-4=[]}
billing reads partition 1:    [P2 admitted, P2 moved, P2 discharged]
billing reads it again:       []
statistics reads partition 1: 3 messages, independently
billing resets its offset:    3 messages again
```

**The rules:**

1. **Order is guaranteed only inside a partition.** Events of one patient must have the same key, here the patient ID. Then "admitted" always comes before "discharged".
2. **More consumers than partitions are useless.** The fourth consumer has nothing to do. The number of partitions is the upper limit for parallel work.
3. **Groups are independent.** Each has its own offsets. A new service can read all old messages from the beginning.

A **rebalance** happens when a consumer joins or leaves: the partitions are distributed again, and processing stops for a moment. If processing takes longer than `max.poll.interval.ms` (5 minutes), Kafka considers the consumer dead, and the messages are processed a second time by another one.

If you add partitions later, `hash(key) % n` changes, and new events of a patient go to another partition than the old ones. So plan enough partitions at the start.

### 2.4 Kafka: Safety

| Setting | Value | Meaning |
|---|---|---|
| `acks` | `0` | Do not wait: fast, messages can be lost |
| | `1` | The leader has it |
| | **`all`** | All in-sync replicas have it (default since 3.0) |
| `min.insync.replicas` | `2` | With `acks=all`: refuse writing if fewer replicas are alive |
| `enable.idempotence` | `true` | A repeated send of the producer creates no duplicate (default since 3.0) |
| `enable.auto.commit` | `false` | Confirm the offset only after processing. Spring does this for you |
| `auto.offset.reset` | `latest` / `earliest` | Where a **new** group starts |

**In Spring:**

```java
@Service class AdmissionEvents {
    private final KafkaTemplate<String, PatientDischarged> kafka;
    void publish(PatientDischarged e) { kafka.send("admissions", e.patientId().toString(), e); }      // topic, KEY, value
}

@Component class BillingListener {
    @KafkaListener(topics = "admissions", groupId = "billing", concurrency = "3")                      // 3 threads = up to 3 partitions
    void on(PatientDischarged e) { billing.createInvoice(e); }                                         // an exception → repeat, then dead letter topic
}
```

**Why is Kafka so fast?** It writes at the end of files (sequential access), sends messages in batches, uses the cache of the operating system, and copies data directly from the file to the network (*zero copy*).

### 2.5 RabbitMQ

> RabbitMQ is a classic **message broker**. The producer sends to an **exchange**. Rules (**bindings**) decide which **queues** get a copy. A message is deleted after it was confirmed.

```
                       binding "admission.*"      ┌─────────────┐
 Producer ──► EXCHANGE ─────────────────────────► │ billing     │ ──► Consumer (ack)
   routing key         binding "#"                ├─────────────┤
   "admission.closed"  ─────────────────────────► │ audit       │ ──► Consumer
                                                  └─────────────┘
```

| Exchange type | Delivers to |
|---|---|
| **direct** | Queues whose binding key is equal to the routing key |
| **topic** | Queues whose pattern matches: `*` = one word, `#` = zero or more words |
| **fanout** | All bound queues |
| headers | By header values |
| default | The queue with the name of the routing key |

```java
static boolean matches(String pattern, String key) { return m(pattern.split("\\."), 0, key.split("\\."), 0); }
static boolean m(String[] p, int i, String[] k, int j) {
    if (i == p.length) return j == k.length;
    if (p[i].equals("#")) return m(p, i + 1, k, j) || j < k.length && m(p, i, k, j + 1);
    return j < k.length && (p[i].equals("*") || p[i].equals(k[j])) && m(p, i + 1, k, j + 1);
}
var bindings = new LinkedHashMap<String, String>();
bindings.put("billing", "admission.closed"); bindings.put("ward", "admission.*"); bindings.put("icu", "*.*.icu"); bindings.put("audit", "#");
for (String key : List.of("admission.closed", "admission.opened", "admission.closed.icu", "lab"))
    System.out.printf("%-22s → %s%n", key, bindings.entrySet().stream().filter(b -> matches(b.getValue(), key)).map(Map.Entry::getKey).toList());
```
**Output**:
```
admission.closed       → [billing, ward, audit]
admission.opened       → [ward, audit]
admission.closed.icu   → [icu, audit]
lab                    → [audit]
```

**Important settings**: *durable* queue and *persistent* message (survive a restart), **manual ack** after processing, `prefetch` (how many unconfirmed messages one consumer may hold), publisher confirms, *TTL*, and *quorum queues* for replicated data.

```java
@RabbitListener(queues = "billing") void on(PatientDischarged e) { … }
rabbitTemplate.convertAndSend("hospital", "admission.closed", event);        // exchange, routing key, message
```

### 2.6 Kafka or RabbitMQ

| | Kafka | RabbitMQ |
|---|---|---|
| Model | Log: read as often as you want | Queue: deleted after confirmation |
| Who remembers the position? | The consumer (offset) | The broker |
| Throughput | Very high | High |
| Order | Per partition | Per queue, with one consumer |
| Routing | Simple: topic and key | **Very flexible** |
| Read old messages again | ✅ | ❌ (only with *streams*) |
| Priorities, delay, TTL per message | ❌ | ✅ |
| Good for | Event streams, many readers, analysis, event sourcing | Work queues, commands, complex routing |

**In one sentence:** *Kafka for "this has happened, whoever is interested", RabbitMQ for "somebody please do this job".*

### 2.7 When Processing Fails

```
 message ──► process ──► ok ──► ack / commit offset
                │ error
                ├── temporary (database down) ──► repeat with backoff
                └── permanent (invalid data)  ──► DEAD LETTER QUEUE / TOPIC ──► alert, look, repair, send again
```

A **poison message** can never be processed. Without a dead letter queue, it is repeated forever and blocks everything behind it:

```java
var queue = new ArrayDeque<>(List.of("invoice 1", "BROKEN", "invoice 2")); var attempts = new HashMap<String, Integer>(); var dead = new ArrayList<String>();
while (!queue.isEmpty()) {
    String m = queue.poll();
    try { if (m.equals("BROKEN")) throw new IllegalArgumentException("cannot read it"); System.out.println("processed " + m); }
    catch (IllegalArgumentException e) {
        if (attempts.merge(m, 1, Integer::sum) >= 3) dead.add(m); else queue.addFirst(m);
        System.out.println("attempt " + attempts.get(m) + " for " + m + (dead.contains(m) ? " → dead letter queue" : ""));
    }
}
System.out.println("dead letters: " + dead);
```
**Output**:
```
processed invoice 1
attempt 1 for BROKEN
attempt 2 for BROKEN
attempt 3 for BROKEN → dead letter queue
processed invoice 2
dead letters: [BROKEN]
```

In Spring Kafka, `DefaultErrorHandler` with a `DeadLetterPublishingRecoverer` does this, and `@RetryableTopic` moves the repetitions to separate topics so that the partition is not blocked.

> Somebody has to **look** at the dead letter queue. An alert for "more than 0 messages" belongs to the feature.

### 2.8 Consumer Lag

**Lag** = newest offset − offset of the group. It is the most important number of a Kafka system: how far is a consumer behind?

```java
int produced = 1000, perConsumer = 300, partitions = 6;                                           // messages per second
for (int consumers : new int[]{2, 3, 4, 8}) {
    int working = Math.min(consumers, partitions), capacity = working * perConsumer, lagAfterMinute = Math.max(0, (produced - capacity) * 60);
    System.out.printf("%d consumers: %4d/s → lag after one minute: %d%n", consumers, capacity, lagAfterMinute);
}
System.out.println("needed: " + Math.ceilDiv(produced, perConsumer) + " consumers, so at least as many partitions, better twice as many");
```
**Output**:
```
2 consumers:  600/s → lag after one minute: 24000
3 consumers:  900/s → lag after one minute: 6000
4 consumers: 1200/s → lag after one minute: 0
8 consumers: 1800/s → lag after one minute: 0
needed: 4 consumers, so at least as many partitions, better twice as many
```

A constant lag is harmless. A **growing** lag means that the consumers are too slow. Then: more consumers (up to the number of partitions), process in batches, or look for the slow database call in the listener.

### 2.9 Events Change Too

Producer and consumer are deployed at different times, and old events stay in the topic for days. So a consumer must be able to read **older and newer** versions:

```java
@JsonIgnoreProperties(ignoreUnknown = true)                                               // newer events: additional fields do not matter
record PatientDischarged(long patientId, String ward, @JsonProperty(defaultValue = "UNKNOWN") String reason) {
    PatientDischarged { if (reason == null) reason = "UNKNOWN"; }                          // older events: the field is missing
}
var json = new ObjectMapper();
System.out.println("old:  " + json.readValue("{\"patientId\":7,\"ward\":\"ICU\"}", PatientDischarged.class));
System.out.println("now:  " + json.readValue("{\"patientId\":7,\"ward\":\"ICU\",\"reason\":\"RECOVERED\"}", PatientDischarged.class));
System.out.println("new:  " + json.readValue("{\"patientId\":7,\"ward\":\"ICU\",\"reason\":\"RECOVERED\",\"doctor\":12}", PatientDischarged.class));
```
**Output**:
```
old:  PatientDischarged[patientId=7, ward=ICU, reason=UNKNOWN]
now:  PatientDischarged[patientId=7, ward=ICU, reason=RECOVERED]
new:  PatientDischarged[patientId=7, ward=ICU, reason=RECOVERED]
```

| Term | Meaning |
|---|---|
| **Backward compatible** | A new consumer can read old events |
| **Forward compatible** | An old consumer can read new events |
| Schema registry | Stores the versions (Avro, JSON Schema, Protobuf) and refuses an incompatible change **before** it is sent |

For a change that breaks everything, create a new event type or topic (`admissions.v2`) and send both for some time.

> [!TIP]
> **From Your Project**: Healthcare systems often exchange messages (HL7, FHIR) between laboratory, ward and billing. If you know such an interface, use these terms to describe it: Is it a command or an event? What happens with a message that cannot be read? Can a message arrive twice, and what would happen then?

---

## 3. Observability

### 3.1 Three Kinds of Signals

| | Metrics | Logs | Traces |
|---|---|---|---|
| Question | **Is** something wrong? | **What** exactly happened? | **Where** is it slow or broken? |
| Form | Numbers over time | Single lines | The path of one request |
| Volume | Small | Large | Medium, usually only a sample |
| Tools | Prometheus + Grafana | ELK, Loki, Splunk | Zipkin, Jaeger, Tempo |

A typical search: an **alert** from a metric ("5 % errors in Billing") → a **trace** shows the slow step → the **logs** with this trace ID show the reason.

### 3.2 Distributed Tracing

```
 trace 4bf92f35…
 ├─ span: gateway            GET /patients/7        0 ────────────────────── 420 ms
 │   └─ span: core           GET /patients/7         10 ──────────────────── 410
 │       ├─ span: database   SELECT                   15 ─ 25
 │       └─ span: lab        GET /labs/7                30 ───────────────── 400   ◄── here!
```

| Term | Meaning |
|---|---|
| **Trace ID** | The same for the whole request, in all services |
| **Span ID** | One step, with start and end |
| **Parent ID** | The step that caused it |
| Propagation | The IDs are passed on in the HTTP header `traceparent` (W3C standard) |
| Sampling | Only a part is recorded, for example 10 % |

```java
class Tracer {
    record Span(String name, String id, String parent, long start, long[] end) {}
    final List<Span> spans = new ArrayList<>(); private final Deque<Span> open = new ArrayDeque<>(); private int n; long clock;
    <T> T span(String name, Supplier<T> work) {
        var s = new Span(name, "s" + ++n, open.isEmpty() ? "-" : open.peek().id(), clock, new long[1]); spans.add(s); open.push(s);
        try { return work.get(); } finally { open.pop(); s.end()[0] = clock; }
    }
    void wait(int ms) { clock += ms; }
}
var t = new Tracer();
t.span("gateway", () -> { t.wait(10); return t.span("core", () -> { t.span("database", () -> { t.wait(10); return 0; }); t.span("lab", () -> { t.wait(370); return 0; }); t.wait(10); return 0; }); });
for (var s : t.spans) System.out.printf("%-9s id=%s parent=%-2s %3d ms%n", s.name(), s.id(), s.parent(), s.end()[0] - s.start());
System.out.println("header to the next service: traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01");
```
**Output**:
```
gateway   id=s1 parent=-  400 ms
core      id=s2 parent=s1 390 ms
database  id=s3 parent=s2  10 ms
lab       id=s4 parent=s2 370 ms
header to the next service: traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
```

**In Spring Boot 3**, tracing is part of **Micrometer Tracing**. (Spring Cloud Sleuth was the predecessor and does not work with Boot 3.)

```xml
<dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-actuator</artifactId></dependency>
<dependency><groupId>io.micrometer</groupId><artifactId>micrometer-tracing-bridge-brave</artifactId></dependency>
<dependency><groupId>io.zipkin.reporter2</groupId><artifactId>zipkin-reporter-brave</artifactId></dependency>
```

```yaml
management:
  tracing.sampling.probability: 0.1                                   # default 0.1 = 10 %
  zipkin.tracing.endpoint: http://zipkin:9411/api/v2/spans
```

Trace ID and span ID appear in the logs automatically. The header is passed on only if the client was built with the injected `RestClient.Builder` or `RestTemplateBuilder` (Day 17). `new RestTemplate()` interrupts the trace.

### 3.3 Central Logs: ELK

```
 Services ──► standard output ──► Filebeat / Fluentd ──► Logstash ──► Elasticsearch ──► Kibana
                                  collects               converts      stores, indexes   search, charts
```

With 20 services and 60 instances, nobody can log in to each server. And in containers, the log is gone together with the container.

**Write logs as JSON**, so that nobody has to take texts apart with regular expressions:

```json
{"@timestamp":"2024-03-15T10:00:00Z","level":"WARN","service":"billing","traceId":"4bf92f35","message":"Invoice not created","admissionId":3}
```

Boot 3.4 can do this without a library: `logging.structured.format.console=ecs`. Before that: `logstash-logback-encoder`.

### 3.4 Metrics

**Micrometer** is for metrics what SLF4J is for logs: a facade. Prometheus regularly **fetches** `/actuator/prometheus`, and Grafana shows the charts.

| Type | Only goes … | Example |
|---|---|---|
| **Counter** | Up | Number of discharges |
| **Gauge** | Up and down | Free beds, queue length |
| **Timer** | – | Duration and number of requests |

```java
Counter.builder("discharges").tag("ward", ward).register(registry).increment();
```

Do not use the patient ID as a tag. Each value creates a new time series, and Prometheus runs out of memory (*high cardinality*).

**What do you watch?** For services **RED**: *Rate, Errors, Duration*. For machines **USE**: *Utilization, Saturation, Errors*. Look at percentiles and not at the average:

```java
long[] ms = LongStream.concat(LongStream.generate(() -> 100).limit(95), LongStream.of(4000, 5000, 6000, 7000, 8000)).sorted().toArray();
System.out.println("average: " + (long) LongStream.of(ms).average().orElse(0) + " ms");
for (int p : new int[]{50, 95, 99}) System.out.println("p" + p + ": " + ms[(int) Math.ceil(p / 100.0 * ms.length) - 1] + " ms");
```
**Output**:
```
average: 395 ms
p50: 100 ms
p95: 100 ms
p99: 7000 ms
```

An average of 395 ms describes **nobody**: 95 users waited 100 ms, and five waited for up to 8 seconds.

### 3.5 Health: Liveness and Readiness

| | Liveness | Readiness |
|---|---|---|
| Question | Is the process **broken** so that only a restart helps? | Can it take requests **right now**? |
| If not | Kubernetes **restarts** the container | It gets **no traffic**, but keeps running |
| Checks | Only itself: deadlock, out of memory | Also things it cannot work without |
| Actuator | `/actuator/health/liveness` | `/actuator/health/readiness` |

> **Never check the database in the liveness probe.** If the database fails, Kubernetes would restart all instances again and again, which helps nobody and makes the recovery harder.

A third one, the **startup probe**, gives slow applications time to start before the other two begin.

`/actuator/info` shows version and Git commit. That is useful to see what is really running.

### 3.6 Alerts and Error Budgets

| Term | Meaning | Example |
|---|---|---|
| **SLI** (indicator) | What is measured | Share of requests without a 5xx |
| **SLO** (objective) | The internal goal | 99.9 % per month |
| **SLA** (agreement) | The contract with the customer | 99.5 %, otherwise money back |
| **Error budget** | What may go wrong | 0.1 % |

```java
for (double slo : new double[]{99, 99.9, 99.99}) System.out.printf("%.2f %% → %.1f minutes per month may fail%n", slo, (100 - slo) / 100 * 30 * 24 * 60);
```
**Output**:
```
99.00 % → 432.0 minutes per month may fail
99.90 % → 43.2 minutes per month may fail
99.99 % → 4.3 minutes per month may fail
```

If the budget is used up, stability comes before new features. If much of it is left, the team may take more risks.

**A good alert** is about something the **user** notices ("discharge fails in 5 % of the cases"), needs an action, and links to a description of what to do. "CPU at 80 %" at three o'clock in the night is not a good alert. If people get used to ignoring alerts, they also ignore the real one.

### 3.7 The Trace ID and Threads

The trace ID is stored in a `ThreadLocal` (the MDC, Day 16). In another thread it is missing, and the trace has a hole:

```java
class Ctx { static final ThreadLocal<String> traceId = new ThreadLocal<>(); static void log(String m) { System.out.println("[" + traceId.get() + "] " + m); } }

static Runnable withContext(Runnable task) {
    String captured = Ctx.traceId.get();                                    // in the thread of the caller
    return () -> {
        String before = Ctx.traceId.get();
        Ctx.traceId.set(captured);                                          // in the thread of the pool
        try { task.run(); } finally { if (before == null) Ctx.traceId.remove(); else Ctx.traceId.set(before); }
    };
}
try (var pool = Executors.newSingleThreadExecutor()) {
    Ctx.traceId.set("4bf9");
    Ctx.log("request arrives");
    pool.submit(() -> Ctx.log("async, without help")).get();
    pool.submit(withContext(() -> Ctx.log("async, context passed on"))).get();
    pool.submit(() -> Ctx.log("the next task has nothing left over")).get();
}
```
**Output**:
```
[4bf9] request arrives
[null] async, without help
[4bf9] async, context passed on
[null] the next task has nothing left over
```

In Spring, a `TaskDecorator` on the `ThreadPoolTaskExecutor` does this (`ContextPropagatingTaskDecorator` with Micrometer). For Kafka, the ID travels in the **headers** of the message.

### 3.8 Linux Commands for a Broken Server

*"The application is running on a Linux server and users report errors. What do you type?"* You do not have to be an administrator, but these commands should come without hesitation.

**First an overview:**

| Question | Command |
|---|---|
| Is the process running? | `ps aux \| grep java`, or `jps -l` |
| Who is using the processor and memory? | `top` (or `htop`) |
| Is the disk full? | `df -h`, then `du -sh * \| sort -h` |
| How much memory is free? | `free -h` |
| Who is listening on port 8080? | `ss -ltnp \| grep 8080`, or `lsof -i :8080` |
| Does the application answer? | `curl -i http://localhost:8080/actuator/health` |
| What does the service say? | `systemctl status hospital`, `journalctl -u hospital -n 100` |
| Follow the log | `tail -f app.log` |
| Stop politely / by force | `kill PID` / `kill -9 PID` |

`kill` sends SIGTERM, and Spring Boot can finish its work. `kill -9` cannot be caught: open requests are lost. Use it only if nothing else works. Before that, take a thread dump with `jstack PID > threads.txt`, otherwise the evidence is gone.

**Then the log file.** The following commands were really run, on this small file:

```bash
cat > app.log <<'LOG'
09:00:01 INFO  [a1] GET /patients/7 200 35ms
09:00:02 ERROR [b2] BedService - bed 7 is taken
09:00:02 INFO  [b2] POST /admissions 409 12ms
09:00:05 ERROR [c3] SignatureClient - Read timed out
java.net.SocketTimeoutException: Read timed out
    at com.hospital.SignatureClient.send(SignatureClient.java:42)
09:00:05 INFO  [c3] POST /signatures 500 5003ms
09:00:09 ERROR [d4] SignatureClient - Read timed out
09:00:09 INFO  [d4] POST /signatures 500 5001ms
09:00:12 INFO  [e5] GET /patients/8 200 28ms
LOG
echo "errors: $(grep -c ERROR app.log)"
echo "--- which class how often"
grep ERROR app.log | awk '{print $4}' | sort | uniq -c | sort -rn | sed 's/^ *//'
echo "--- with one line before and two after"
grep -B1 -A2 'c3. Sig' app.log
echo "--- everything about one request"
grep '\[b2\]' app.log
echo "--- requests over one second"
awk '$NF ~ /ms$/ { t=$NF; sub("ms","",t); if (t+0 > 1000) print $1, $5, $NF }' app.log
```
**Output**:
```
errors: 3
--- which class how often
2 SignatureClient
1 BedService
--- with one line before and two after
09:00:02 INFO  [b2] POST /admissions 409 12ms
09:00:05 ERROR [c3] SignatureClient - Read timed out
java.net.SocketTimeoutException: Read timed out
    at com.hospital.SignatureClient.send(SignatureClient.java:42)
--- everything about one request
09:00:02 ERROR [b2] BedService - bed 7 is taken
09:00:02 INFO  [b2] POST /admissions 409 12ms
--- requests over one second
09:00:05 /signatures 5003ms
09:00:09 /signatures 5001ms
```

**How to read the chain** in the second command: `grep` filters lines, `awk '{print $4}'` takes the fourth column, `sort` puts equal ones together, `uniq -c` counts them, `sort -rn` puts the largest number first. This one chain answers most questions about log files.

| Command | Meaning |
|---|---|
| `grep -i`, `-v`, `-r`, `-n` | Ignore case, exclude, search in folders, show the line number |
| `less app.log`, then `/ERROR`, `n`, `G` | Page through large files: search, next hit, end. Do **not** open them with an editor |
| `zgrep ERROR app.log.gz` | Search in a compressed file |
| `head -20`, `tail -200` | Beginning, end |
| `find . -name "*.log" -mtime -1` | Files changed in the last 24 hours |
| `chmod 640 file` | Rights: owner reads and writes, group reads, others nothing |
| `cmd > file 2>&1` | Normal output and errors into one file |
| `nohup cmd &` | Continues after logging out; for services, `systemd` is better |

**The rights in numbers**: read 4, write 2, execute 1. So `640` = 4+2, 4, 0:

```bash
touch secret.conf script.sh
chmod 640 secret.conf; chmod 755 script.sh
ls -l secret.conf script.sh | awk '{print $1, $NF}' | tr -d '@'
```
**Output**:
```
-rwxr-xr-x script.sh
-rw-r----- secret.conf
```

> **Interviewer**: The application no longer answers, but the process is still running. What do you do?
>
> **You**: First save the evidence, then restart. `curl` on the health address, `top` for processor and memory, `df -h`, because a full disk is a surprisingly frequent cause. Then two or three thread dumps with `jstack`, a few seconds apart. If all threads are waiting for the same thing, for example a database connection, I have found the cause. Only then do I restart.

---

## 4. Docker

### 4.1 Container and Virtual Machine

```
   VIRTUAL MACHINES                          CONTAINERS
 ┌───────┐ ┌───────┐ ┌───────┐            ┌───────┐ ┌───────┐ ┌───────┐
 │ App A │ │ App B │ │ App C │            │ App A │ │ App B │ │ App C │
 │ Libs  │ │ Libs  │ │ Libs  │            │ Libs  │ │ Libs  │ │ Libs  │
 │ OS    │ │ OS    │ │ OS    │            └───┬───┘ └───┬───┘ └───┬───┘
 └───┬───┘ └───┬───┘ └───┬───┘                └── Docker Engine ──┘
     └── Hypervisor ─────┘                        ONE operating system
         Hardware                                 Hardware
```

| | Virtual machine | Container |
|---|---|---|
| Contains | A complete operating system | Application + libraries |
| Isolation | Strong, own kernel | Processes on the shared kernel (*namespaces*, *cgroups*) |
| Size | Gigabytes | Megabytes |
| Start | Minutes | Seconds or less |

**What does Docker solve?** "It works on my machine." The image contains Java, libraries and settings, so the same thing runs everywhere.

### 4.2 Images and Layers

| Term | Comparison with Java |
|---|---|
| **Image** | A class: a template that does not change |
| **Container** | An object: a running instance of it |
| **Dockerfile** | The source code |
| **Registry** (Docker Hub, ECR) | Maven Central |
| Tag (`ward:1.4.0`) | The version. `latest` is only a name and not "the newest" |

Each instruction in a Dockerfile that changes files creates a **layer**. Layers are cached and shared:

```
 container layer (writable, gone when the container is deleted)
 ─────────────────────────────────────────
 COPY target/app.jar      50 MB   ← changes at every build
 COPY libs                40 MB   ← changes rarely, comes from the cache
 FROM eclipse-temurin    200 MB   ← shared by all Java services
```

**The most important rule for fast builds: what changes rarely goes to the top, what changes often to the bottom.** As soon as one layer has changed, all layers below it are built again.

### 4.3 The Dockerfile

```dockerfile
FROM eclipse-temurin:21-jre-alpine            # the base image; always with a version
LABEL team="ward"
WORKDIR /app                                  # change to this directory, create it if needed
RUN addgroup -S app && adduser -S app -G app  # run a command while BUILDING
COPY target/ward.jar app.jar                  # copy from the project into the image
ENV SPRING_PROFILES_ACTIVE=prod               # environment variable, can be overwritten at the start
EXPOSE 8080                                   # documentation only! It does not open anything
USER app                                      # do not run as root
HEALTHCHECK CMD wget -qO- http://localhost:8080/actuator/health || exit 1
ENTRYPOINT ["java", "-jar", "app.jar"]        # what runs when the container STARTS
```

| Instruction | When | Remember |
|---|---|---|
| `FROM` | Build | First instruction |
| `RUN` | **Build** | Connect commands with `&&`, so that only one layer is created |
| `COPY` | Build | The normal choice |
| `ADD` | Build | Like `COPY`, but also unpacks archives and loads URLs. Use it only if you need this |
| `WORKDIR` | Both | Better than `RUN cd …`, which has no effect on the next line |
| `ENV` | Both | Visible in the running container |
| `ARG` | **Build only** | `docker build --build-arg VERSION=1.4`; not for secrets, they stay in the history |
| `EXPOSE` | – | Only a note. `-p` opens the port |
| `VOLUME` | Start | Marks a directory for data outside the container |
| `USER` | Both | From here on this user |
| `CMD` | **Start** | Default command or default arguments |
| `ENTRYPOINT` | **Start** | Fixed command |

`.dockerignore` works like `.gitignore`: without it, `target/`, `.git/` and perhaps `.env` with passwords are sent to the build.

### 4.4 `CMD` and `ENTRYPOINT`

| Dockerfile | `docker run img` | `docker run img --debug` |
|---|---|---|
| `CMD ["java","-jar","app.jar"]` | `java -jar app.jar` | `--debug` ← **replaces** everything → error |
| `ENTRYPOINT ["java","-jar","app.jar"]` | `java -jar app.jar` | `java -jar app.jar --debug` |
| `ENTRYPOINT ["java","-jar","app.jar"]` + `CMD ["--server.port=8080"]` | `java -jar app.jar --server.port=8080` | `java -jar app.jar --debug` |

> **`ENTRYPOINT` is the program, `CMD` are the default arguments.** Arguments after the image name replace `CMD`, not `ENTRYPOINT`.

**Exec form or shell form?** `ENTRYPOINT ["java", …]` starts Java directly as process number 1. `ENTRYPOINT java -jar app.jar` starts a shell, and Java is its child. The signal `SIGTERM` from `docker stop` then reaches only the shell, Java is killed after 10 seconds, and there is no graceful shutdown. You can see the difference without Docker:

```bash
cat > App.java <<'X'
public class App {
    public static void main(String[] a) throws Exception {
        Runtime.getRuntime().addShutdownHook(new Thread(() -> System.out.println("  graceful shutdown")));
        System.out.println("  started"); Thread.sleep(3000);
    }
}
X
javac App.java
echo "exec form:";  java App & p=$!;                  sleep 1; kill -TERM $p; wait $p 2>/dev/null; echo "  exit code $?"
echo "shell form:"; bash -c 'java App; true' & p=$!;  sleep 1; kill -TERM $p; wait $p 2>/dev/null; echo "  exit code $? (only the shell has ended)"
sleep 3
```
**Output**:
```
exec form:
  started
  graceful shutdown
  exit code 143
shell form:
  started
  exit code 143 (only the shell has ended)
  graceful shutdown
```

In the first case, the shutdown hook ran at once. In the second one, the signal never reached Java, which simply continued until its own end three seconds later. (Exit code 143 = 128 + 15, and 15 is `SIGTERM`.)

### 4.5 Multi-Stage Builds

**The problem**: to build, you need Maven, a JDK and the source code. To run, you need only a JRE and the JAR.

```dockerfile
# ---------- stage 1: build ----------
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /src
COPY pom.xml .
RUN mvn -B dependency:go-offline              # own layer: only again if pom.xml has changed
COPY src ./src
RUN mvn -B package -DskipTests

# ---------- stage 2: run ----------
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY --from=build /src/target/ward.jar app.jar      # only the result
USER 1000
ENTRYPOINT ["java", "-jar", "app.jar"]
```

The final image contains neither Maven nor the source code. It is smaller (often 200 MB and not 800 MB) and has fewer security holes.

**Even better for Spring Boot**: split the JAR into layers, so that a small code change does not transfer all libraries again:

```dockerfile
RUN java -Djarmode=tools -jar app.jar extract --layers --launcher       # Boot 3.3+; before: -Djarmode=layertools
```

Or without a Dockerfile: `mvn spring-boot:build-image` (Cloud Native Buildpacks), or Google's *Jib* plugin.

### 4.6 Commands

| Command | Effect |
|---|---|
| `docker build -t ward:1.0 .` | Build an image. The dot is the directory that is sent to the build |
| `docker run -d --name ward -p 8080:8080 ward:1.0` | Start in the background; **host port : container port** |
| `docker run --rm -it alpine sh` | Start interactively and delete afterwards |
| `docker run -e DB_URL=… --memory 512m ward:1.0` | Environment variable, memory limit |
| `docker ps`, `docker ps -a` | Running containers; all containers |
| `docker logs -f ward` | Follow the log |
| `docker exec -it ward sh` | A shell inside the running container |
| `docker stop ward`, `docker kill ward` | `SIGTERM` and 10 s of patience; immediately |
| `docker rm ward`, `docker rmi ward:1.0` | Delete a container; delete an image |
| `docker images`, `docker history ward:1.0` | Images; their layers |
| `docker inspect ward`, `docker stats` | All details; current use of CPU and memory |
| `docker tag …`, `docker push …`, `docker pull …` | Name, upload, download |
| `docker system prune` | Delete unused things. Look first at what it lists |

**`docker run` or `docker start`?** `run` creates a **new** container from an image. `start` starts an existing, stopped one again.

### 4.7 Volumes and Networks

A container's own file system disappears with the container. Data that must stay needs one of these:

| Kind | Example | Use |
|---|---|---|
| **Volume** | `-v dbdata:/var/lib/mysql` | Managed by Docker; the normal choice for data |
| **Bind mount** | `-v ./config:/app/config:ro` | A directory of the host; for development and configuration |
| tmpfs | `--tmpfs /tmp` | Only in memory |

| Network | Meaning |
|---|---|
| **bridge** (default) | Private network on one host |
| Own bridge (`docker network create hospital`) | Additionally, containers find each other **by name** (DNS) |
| host | No isolation, uses the network of the host directly |
| none | No network |
| overlay | Across several hosts (Swarm) |

**The classic mistake**: inside a container, `localhost` is **the container itself**, not your computer and not the database container. Use the service name: `jdbc:mysql://db:3306/hospital`.

### 4.8 Compose

Several containers with one file and one command:

```bash
cat > compose.yml <<'X'
services:
  ward:
    image: ward:${TAG:-latest}
    ports: ["8080:8080"]
    environment:
      DB_URL: jdbc:mysql://db:3306/hospital        # "db" is the name of the other service
      DB_PASSWORD: ${DB_PASSWORD:?please set it}
    depends_on:
      db: { condition: service_healthy }           # wait until the database really answers
    restart: unless-stopped
  db:
    image: mysql:8.4
    environment:
      MYSQL_DATABASE: hospital
      MYSQL_ROOT_PASSWORD: ${DB_PASSWORD}
    volumes: ["dbdata:/var/lib/mysql"]
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 5s
      retries: 10
volumes:
  dbdata:
X
echo "--- without the password:"; docker compose config 2>&1 | tail -1
echo "--- services in start order, volumes:"
DB_PASSWORD=x TAG=1.4.0 docker compose config --services
DB_PASSWORD=x docker compose config --volumes
echo "--- what Compose makes of it (excerpt):"
DB_PASSWORD=x TAG=1.4.0 docker compose config | grep -E 'image:|condition:|published|target:|DB_URL'
```
**Output**:
```
--- without the password:
error while interpolating services.ward.environment.DB_PASSWORD: required variable DB_PASSWORD is missing a value: please set it
--- services in start order, volumes:
db
ward
dbdata
--- what Compose makes of it (excerpt):
    image: mysql:8.4
        target: /var/lib/mysql
        condition: service_healthy
      DB_URL: jdbc:mysql://db:3306/hospital
    image: ward:1.4.0
        target: 8080
        published: "8080"
```

`docker compose config` checks the file and shows the result after replacing the variables. It does not need a running Docker.

| Command | Effect |
|---|---|
| `docker compose up -d --build` | Build and start everything |
| `docker compose logs -f ward` | Follow the log of one service |
| `docker compose down` | Stop and remove containers and network. **Volumes stay** |
| `docker compose down -v` | Also deletes the volumes, and so **the data** |

`depends_on` without a condition waits only for the **start** of the container and not until the database is ready.

### 4.9 Java in a Container

- Since Java 10, the JVM knows the memory limit of the container. By default, the heap is only **25 %** of it. Set `-XX:MaxRAMPercentage=75`.
- The heap is not everything: metaspace, thread stacks and direct buffers need memory too. If the process exceeds the limit, the kernel kills it: **`OOMKilled`, exit code 137** (128 + 9). There is no `OutOfMemoryError` in the log.
- With less than 2 CPUs or less than about 1.8 GB, the JVM chooses the simple **Serial GC**. If you want another one, set it explicitly.

You can check the effect without a container by telling the JVM how much memory there is (`MaxRAM`):

```bash
heap() { java "$@" -XX:+PrintFlagsFinal -version 2>/dev/null | awk '/ MaxHeapSize /{print $4/1024/1024 " MB"}'; }
echo "1 GB, default:              $(heap -XX:MaxRAM=1g)"
echo "1 GB, MaxRAMPercentage=75:  $(heap -XX:MaxRAM=1g -XX:MaxRAMPercentage=75)"
gc() { java "$@" -XX:+PrintFlagsFinal -version 2>/dev/null | awk '/ Use(Serial|G1)GC /&&/true/{print $2}'; }
echo "1 CPU:  $(gc -XX:ActiveProcessorCount=1 -XX:MaxRAM=1g)"
echo "4 CPUs: $(gc -XX:ActiveProcessorCount=4 -XX:MaxRAM=4g)"
```
**Output**:
```
1 GB, default:              256 MB
1 GB, MaxRAMPercentage=75:  768 MB
1 CPU:  UseSerialGC
4 CPUs: UseG1GC
```

### 4.10 Security

| Rule | Reason |
|---|---|
| Small base image (`alpine`, `distroless`, `-jre`) | What is not there cannot be attacked |
| `USER`: not root | An attacker who breaks out is not an administrator |
| No secrets in `ENV`, `ARG` or files of the image | `docker history` and every user of the image can see them |
| Fixed versions, regularly renewed | A two-year-old image has two years of known holes |
| Scan the image in the pipeline (Trivy, Docker Scout) | Finds known holes before production does |
| Read-only file system: `--read-only --tmpfs /tmp` | An attacker cannot store anything |
| Never mount `/var/run/docker.sock` without need | It gives full control over the host |

### 4.11 When a Container Does Not Work

| Symptom | Look at | Usual cause |
|---|---|---|
| It ends immediately | `docker logs X`, exit code in `docker ps -a` | The main process has ended; a container lives only as long as process number 1 |
| Exit code 125, 126, 127 | The command | Docker itself failed; not executable; command not found |
| Exit code 137 | `docker inspect X` → `OOMKilled` | Memory limit |
| Exit code 143 | – | Normal: ended by `docker stop` |
| Port not reachable | `docker ps`, column PORTS | `-p` is missing, or the application listens only on `127.0.0.1` inside the container |
| `exec format error` | Architecture | Image for ARM on an Intel server, or the other way round: `--platform linux/amd64` |
| Works locally, not on the server | Image tag and environment variables | An old `latest` in the cache; a missing variable |

---

## 5. Kubernetes in 15 Minutes

### 5.1 The Objects

**Why?** Docker runs containers on **one** computer. Kubernetes runs them on many: it distributes them, restarts them, scales them, and replaces old versions with new ones.

> The principle: you describe the **desired state** ("three instances of version 1.4"), and Kubernetes compares it continuously with reality and corrects the differences.

```
 Internet ──► Ingress ──► Service "ward" ──┬──► Pod (ward 1.4)  ┐
              (HTTP rules)  (fixed name,    ├──► Pod (ward 1.4)  ├── ReplicaSet ◄── Deployment
                             balances)      └──► Pod (ward 1.4)  ┘
```

| Object | Task |
|---|---|
| **Pod** | The smallest unit: one or more containers with one IP. Can disappear at any time |
| **Deployment** | "I want 3 pods of this version"; rolling updates and going back |
| **Service** | A fixed name and IP in front of changing pods |
| **Ingress** | HTTP access from outside: host names, paths, TLS |
| **ConfigMap, Secret** | Configuration; confidential values (only Base64-encoded by default, **not** encrypted) |
| Namespace | Separates teams or environments |
| StatefulSet | Pods with a fixed identity and own storage: databases |
| Job, CronJob | Run once; run on a schedule |
| HorizontalPodAutoscaler | More pods under load |
| Node | A computer. The *control plane* manages all of them |

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: ward }
spec:
  replicas: 3
  selector: { matchLabels: { app: ward } }
  template:
    metadata: { labels: { app: ward } }
    spec:
      containers:
        - name: ward
          image: registry.hospital.com/ward:1.4.0
          ports: [ { containerPort: 8080 } ]
          envFrom: [ { configMapRef: { name: ward-config } }, { secretRef: { name: ward-secret } } ]
          resources:
            requests: { cpu: 250m, memory: 512Mi }      # needed to find a node with enough space
            limits:   { memory: 768Mi }                 # more than this → OOMKilled
          readinessProbe: { httpGet: { path: /actuator/health/readiness, port: 8080 } }
          livenessProbe:  { httpGet: { path: /actuator/health/liveness,  port: 8080 } }
---
apiVersion: v1
kind: Service
metadata: { name: ward }                                # reachable as http://ward:8080
spec:
  selector: { app: ward }
  ports: [ { port: 8080 } ]
```

| Command | Effect |
|---|---|
| `kubectl apply -f ward.yml` | Create or change the desired state |
| `kubectl get pods`, `kubectl describe pod X` | Overview; details with **events** (the first place to look for errors) |
| `kubectl logs X --previous` | Log of the container that crashed before |
| `kubectl rollout undo deployment/ward` | Back to the previous version |
| `kubectl scale deployment/ward --replicas=5` | More instances |

| Status | Usual cause |
|---|---|
| `ImagePullBackOff` | Wrong image name, or no access to the registry |
| `CrashLoopBackOff` | The application ends immediately: `logs --previous` |
| `OOMKilled` | Memory limit too small, or a leak |
| `Pending` | No node has enough free resources |
| Running, but `0/1` ready | The readiness probe fails |

### 5.2 A Rolling Update

`kubectl set image deployment/ward ward=ward:1.5.0` replaces the pods step by step. Two settings control how: `maxSurge` (how many additional ones) and `maxUnavailable` (how many may be missing). A simulation of the default strategy with 4 replicas (25 % each, so 1 and 1):

```java
int replicas = 4, surge = 1, unavailable = 1, old = 4, ready = 0, starting = 0; int step = 0;
while (old > 0 || ready < replicas) {
    int canStop = Math.min(old, old + ready - (replicas - unavailable)); old -= Math.max(0, canStop);         // never fewer than 3 that work
    int canStart = Math.min(replicas - ready - starting, replicas + surge - (old + ready + starting));       // never more than 5 in total
    starting += Math.max(0, canStart);
    System.out.printf("step %d: old=%d new ready=%d new starting=%d → can answer: %d%n", ++step, old, ready, starting, old + ready);
    ready += starting; starting = 0;                                                                         // the READINESS probe succeeds
}
System.out.printf("done:   old=%d new ready=%d%n", old, ready);
```
**Output**:
```
step 1: old=3 new ready=0 new starting=2 → can answer: 3
step 2: old=1 new ready=2 new starting=2 → can answer: 3
step 3: old=0 new ready=4 new starting=0 → can answer: 4
done:   old=0 new ready=4
```

There were always at least three instances that could answer. This only works if

- the **readiness probe** is honest: a pod that says "ready" too early gets requests and answers with errors;
- the application stops cleanly (Day 17, section 5.6);
- old and new version can work with the **same database** at the same time.

If the new version never becomes ready, the update stops by itself, and the old pods keep working. That is the best protection against a broken release.

### 5.3 Automatic Scaling

The HorizontalPodAutoscaler compares a measured value with a goal:

```java
record Case(int pods, int cpuNow, int cpuGoal) {}
for (var c : List.of(new Case(3, 90, 60), new Case(3, 60, 60), new Case(5, 20, 60)))
    System.out.printf("%d pods with %d %% CPU, goal %d %% → %d pods%n", c.pods(), c.cpuNow(), c.cpuGoal(), (int) Math.ceil(c.pods() * (double) c.cpuNow() / c.cpuGoal()));
```
**Output**:
```
3 pods with 90 % CPU, goal 60 % → 5 pods
3 pods with 60 % CPU, goal 60 % → 3 pods
5 pods with 20 % CPU, goal 60 % → 2 pods
```

It needs `resources.requests`, because the percentage refers to them. More pods do not help if the **database** is the bottleneck: 20 pods with 10 connections each need 200 connections. For Kafka consumers, scale by the lag (KEDA) and not by CPU.

---

## 6. CI/CD

### 6.1 The Terms

| | Meaning | Ends with |
|---|---|---|
| **Continuous Integration** | Everybody merges often; each push is built and tested automatically | A tested artefact |
| **Continuous Delivery** | The artefact is always ready for production and is deployed to staging automatically | A **human** presses the button |
| **Continuous Deployment** | Everything that passes the tests goes to production | No button |

### 6.2 A Pipeline

```
 push ─► build ─► unit tests ─► code analysis ─► integration ─► image ─► staging ─► smoke ─► [approval] ─► production
         │         │             SonarQube       tests                                test                    canary / rolling
         └─────────┴── fast feedback: stop at the first error, within about 10 minutes ──┘
```

- **Build once, deploy many times**: the same image moves through all environments (Day 17).
- Fast checks first, slow ones later.
- Database changes (Flyway) must be compatible with the old version, because both run at the same time.
- Secrets come from the secret store of the CI system and never from the repository.
- It must be possible to go back quickly. Practise it.

### 6.3 Jenkins

```groovy
pipeline {
    agent any
    tools { jdk 'jdk-21'; maven 'maven-3.9' }
    options { timeout(time: 30, unit: 'MINUTES') }
    stages {
        stage('Build and test') { steps { sh 'mvn -B clean verify' } }
        stage('Image')          { steps { sh 'docker build -t registry/ward:${GIT_COMMIT} .' } }
        stage('Staging')        { when { branch 'main' } steps { sh './deploy.sh staging' } }
        stage('Production') {
            when { branch 'main' }
            input { message 'Deploy to production?' }                       // Continuous DELIVERY: a human decides
            steps { sh './deploy.sh production' }
        }
    }
    post {
        always  { junit 'target/surefire-reports/*.xml' }
        failure { mail to: 'team@example.com', subject: "Build failed: ${env.JOB_NAME}", body: env.BUILD_URL }
    }
}
```

The `Jenkinsfile` is in the repository: *pipeline as code*. Terms: **controller** (manages), **agent** (does the work), **stage**, **step**, **webhook** (Git informs Jenkins about a push).

### 6.4 GitHub Actions

```yaml
name: build
on:
  push: { branches: [ main ] }
  pull_request:
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: 21, cache: maven }
      - run: mvn -B verify
  deploy:
    needs: test                                     # only if the tests passed
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: production                         # can require an approval
    steps:
      - run: ./deploy.sh
        env: { TOKEN: "${{ secrets.DEPLOY_TOKEN }}" }
```

A **workflow** consists of **jobs** (parallel by default, connected with `needs`), and these consist of **steps**. An **action** is a reusable step.

### 6.5 What a Pipeline Really Is

Under the surface, a pipeline is a list of commands. The first one that returns an exit code other than 0 stops it:

```bash
mkdir -p ci/server && cd ci
stage() { name=$1; shift; if "$@" > log.txt 2>&1; then echo "✔ $name"; else echo "✘ $name (exit code $?): $(head -1 log.txt)"; return 1; fi; }

cat > Dose.java <<'X'
class Dose { static int of(int kg) { return Math.min(kg * 10, 1000); } }
X
cat > DoseTest.java <<'X'
class DoseTest { public static void main(String[] a) { if (Dose.of(200) != 1000) throw new AssertionError("maximum"); System.out.println("tests ok"); } }
X
pipeline() { stage "build" javac Dose.java DoseTest.java && stage "test" java DoseTest && stage "package" jar --create --file dose.jar Dose.class && stage "deploy" cp dose.jar server/; }

pipeline; echo "result: $?"
sed -i.bak 's/1000)/9999)/' Dose.java                         # a developer breaks the rule
echo "--- next push:"; pipeline; echo "result: $?"
```
**Output**:
```
✔ build
✔ test
✔ package
✔ deploy
result: 0
--- next push:
✔ build
✘ test (exit code 1): Exception in thread "main" java.lang.AssertionError: maximum
result: 1
```

`package` and `deploy` were not reached in the second run. This is the whole idea of a **quality gate**. Jenkins and GitHub Actions add: a clean machine for each run, parallel jobs, storage for logs and artefacts, secrets, and a nice view.

---

## 7. Git

### 7.1 How Git Thinks

```
 WORKING DIRECTORY ──git add──► STAGING AREA (index) ──git commit──► LOCAL REPOSITORY ──git push──► REMOTE
      your files                 what the next commit                 all commits                    GitHub
                                 will contain
        ◄──────── git restore ───────┘      ◄────── git reset ───────────┘   ◄──────── git fetch ────────┘
```

Four facts explain nearly everything:

1. A **commit** is a complete **snapshot** of all files, not a difference. It has an ID (a hash), an author, a message, and points to its parent.
2. A **branch** is only a **movable pointer** to a commit: a file with 40 characters. That is why branches cost nothing.
3. **HEAD** points to the current branch.
4. Commits are never changed. "Changing" always means creating a **new** commit. The old one stays for a while, and this is what saves you (section 7.11).

```bash
git init -q demo && cd demo
echo "Asha" > patients.txt && git add patients.txt && git commit -q -m "Add first patient"
echo "HEAD:            $(cat .git/HEAD)"
echo "branch main:     $(cat .git/refs/heads/main)"
echo "--- the commit:"; git cat-file -p HEAD
echo "--- its files:";  git cat-file -p 'HEAD^{tree}'
```
**Output**:
```
HEAD:            ref: refs/heads/main
branch main:     6945172bf1a7713140b84018831633175bfb0925
--- the commit:
tree d749c9cace698acabcf9b810604d2d12ab482bdf
author Dev <dev@example.com> 1710497580 +0000
committer Dev <dev@example.com> 1710497580 +0000

Add first patient
--- its files:
100644 blob 9117b40faae91c8c797cde7057ca786999118952	patients.txt
```

### 7.2 The Daily Commands

```bash
echo "Ravi" >> patients.txt
echo "todo" > notes.txt
git status --short
git add patients.txt
echo "Meera" >> patients.txt
echo "--- after 'add' and one more change:"; git status --short
echo "--- not staged:";  git diff --unified=0 | tail -1
echo "--- staged:";      git diff --staged --unified=0 | tail -1
git commit -q -m "Add Ravi" && git add . && git commit -q -m "Add Meera and notes"
git log --oneline
```
**Output**:
```
 M patients.txt
?? notes.txt
--- after 'add' and one more change:
MM patients.txt
?? notes.txt
--- not staged:
+Meera
--- staged:
+Ravi
c0370cd Add Meera and notes
6c71df3 Add Ravi
6945172 Add first patient
```

In the short status, the **left** letter is the staging area and the **right** one the working directory. `MM` means: a part is staged, and there are newer changes. `??` is a file that Git does not know yet.

| Command | Effect |
|---|---|
| `git clone URL` | Copy a repository with its whole history |
| `git add -p` | Choose single parts of a file for the commit |
| `git restore file` | Throw away changes in the working directory (**cannot be undone**) |
| `git restore --staged file` | Take a file out of the staging area; the change stays |
| `git commit --amend` | Replace the last commit: forgotten file, better message |
| `git show ID`, `git diff main..feature` | One commit; difference between two branches |
| `git rm --cached file` | Stop tracking a file but keep it on the disk |

### 7.3 Branches and Merge

`git switch` and `git restore` (since Git 2.23) split the two tasks of the old `git checkout`:

| Old | New |
|---|---|
| `git checkout main` | `git switch main` |
| `git checkout -b feature` | `git switch -c feature` |
| `git checkout -- file` | `git restore file` |

**Case 1: fast-forward.** Nothing has happened on `main`, so the pointer simply moves forward:

```bash
git switch -q -c feature/phone
echo "phone: 123" >> notes.txt && git commit -q -am "Add phone"
git switch -q main
git merge feature/phone
git log --oneline --graph
```
**Output**:
```
Updating c0370cd..b551bbb
Fast-forward
 notes.txt | 1 +
 1 file changed, 1 insertion(+)
* b551bbb Add phone
* c0370cd Add Meera and notes
* 6c71df3 Add Ravi
* 6945172 Add first patient
```

**Case 2: three-way merge.** Both branches have new commits. Git compares the common ancestor with both ends and creates a **merge commit** with two parents:

```bash
git switch -q -c feature/email
echo "asha@example.com" > emails.txt && git add . && git commit -q -m "Add email"
git switch -q main
echo "John" >> patients.txt && git commit -q -am "Add John"
git merge -q -m "Merge feature/email" feature/email
git log --oneline --graph
```
**Output**:
```
*   0b79c8c Merge feature/email
|\  
| * e86fbdb Add email
* | e947d6f Add John
|/  
* b551bbb Add phone
* c0370cd Add Meera and notes
* 6c71df3 Add Ravi
* 6945172 Add first patient
```

`git merge --no-ff` always creates a merge commit, so that you can see later which commits belonged to a feature. `git merge --squash` collects all changes into one single commit.

### 7.4 Rebase

> **Rebase** takes your commits and applies them again **on top of** another commit. The result is a straight line, with **new** commit IDs.

```bash
git switch -q -c feature/age
echo "age: 40" >> emails.txt && git commit -q -am "Add age"
echo "age: 41" >> emails.txt && git commit -q -am "Fix age"
git switch -q main && echo "Lee" >> patients.txt && git commit -q -am "Add Lee"
git switch -q feature/age
echo "--- before:"; git log --oneline --graph --all -5
git rebase -q main
echo "--- after:";  git log --oneline --graph --all -5
```
**Output**:
```
--- before:
* b624df6 Add Lee
| * 79a923a Fix age
| * 9e1bcc8 Add age
|/  
*   0b79c8c Merge feature/email
|\  
| * e86fbdb Add email
--- after:
* 0bfb698 Fix age
* aadb137 Add age
* b624df6 Add Lee
*   0b79c8c Merge feature/email
|\  
| * e86fbdb Add email
```

Compare the IDs of "Add age" and "Fix age" before and after. They are different commits.

| | Merge | Rebase |
|---|---|---|
| History | Shows what really happened, with branches | A straight line, easy to read |
| Changes existing commits | ❌ No | ✅ Creates new ones |
| Conflicts | Once | Possibly for each commit |
| Safe on shared branches | ✅ | ❌ |
| Use | Bring a feature into `main` | Update your own feature branch before the pull request |

> **The golden rule: never rebase commits that others already have.** Their copies still contain the old commits, and after the next pull everything exists twice.

**Interactive rebase** (`git rebase -i HEAD~3`) cleans up your own commits before the review: `pick`, `reword` (change the message), `squash` and `fixup` (combine with the previous one), `edit`, `drop`, and changing the order.

### 7.5 Conflicts

A conflict appears if both sides have changed **the same lines**, or if one side changed a file that the other one deleted.

```bash
git switch -q main && git merge -q feature/age
git switch -q -c fix/a && sed -i.bak 's/^Asha$/Asha Rao/'   patients.txt && rm *.bak && git commit -q -am "Full name"
git switch -q main     && sed -i.bak 's/^Asha$/Asha Kumar/' patients.txt && rm *.bak && git commit -q -am "New name"
git merge fix/a
echo "--- the file:"; head -5 patients.txt
echo "--- status:";   git status --short
```
**Output**:
```
Auto-merging patients.txt
CONFLICT (content): Merge conflict in patients.txt
Automatic merge failed; fix conflicts and then commit the result.
--- the file:
<<<<<<< HEAD
Asha Kumar
=======
Asha Rao
>>>>>>> fix/a
--- status:
UU patients.txt
```

```
 <<<<<<< HEAD          my side: the branch I am on
 Asha Kumar
 =======
 Asha Rao              the other side: the branch that comes in
 >>>>>>> fix/a
```

**The solution**: edit the file so that it is **right** (this can also be a mixture), delete the markers, `add`, and `commit`:

```bash
sed -i.bak -e '/^<<<<<<</d' -e '/^=======/d' -e '/^>>>>>>>/d' -e '/^Asha Kumar$/d' patients.txt && rm *.bak
git add patients.txt && git commit -q -m "Merge fix/a, keep the name Rao"
head -2 patients.txt
git log --oneline --graph -4
```
**Output**:
```
Asha Rao
Ravi
*   00c6cb9 Merge fix/a, keep the name Rao
|\  
| * 432c815 Full name
* | d946612 New name
|/  
* 0bfb698 Fix age
```

| Help | Effect |
|---|---|
| `git merge --abort`, `git rebase --abort` | Back to the state before |
| `git checkout --ours file`, `--theirs file` | Take one side completely |
| `git diff --check` | Finds forgotten conflict markers |
| `git config merge.conflictStyle zdiff3` | Also shows the original version in the middle, which helps a lot |

**When does Git see a conflict, and when not?** It compares three versions of each line: the common ancestor (*base*), ours, and theirs:

| Base | Ours | Theirs | Result |
|---|---|---|---|
| A | A | A | A |
| A | **B** | A | B: only we changed it |
| A | A | **C** | C: only they changed it |
| A | **B** | **B** | B: both did the same |
| A | **B** | **C** | ⚠️ Conflict |
| A | *deleted* | **C** | ⚠️ Conflict |

No conflict does **not** mean that the result is correct. If one side renames a method and the other side adds a new call of the old name, the merge succeeds, and the code does not compile. Therefore CI must also test the **merged** state.

**Watch out**: during a **rebase**, "ours" and "theirs" are reversed. "Ours" is the branch onto which you rebase, because your commits are the ones being added.

Avoid conflicts: small branches, merge often, and do not reformat whole files in a feature branch.

### 7.6 Cherry-Pick

Apply **one** commit from another branch. The typical case is a fix that must also go into the old release:

```bash
git switch -q -c release/1.0 HEAD~2
git switch -q main && echo "fixed" > hotfix.txt && git add . && git commit -q -m "Fix crash in discharge"
id=$(git rev-parse --short HEAD)
git switch -q release/1.0
git cherry-pick -x $id | head -1
echo "--- message:"; git log -1 --format=%B
```
**Output**:
```
[release/1.0 0720365] Fix crash in discharge
--- message:
Fix crash in discharge

(cherry picked from commit 2f8445c613fc8884585b8157c95ad991f8c2e2fb)
```

The new commit has a different ID. `-x` adds a line that tells where it came from.

### 7.7 Stash

Put unfinished work aside because something urgent comes in:

```bash
git switch -q main
echo "half done" >> notes.txt; echo "new" > draft.txt
git stash push -u -m "phone format"
git status --short; echo "(clean)"
git stash list
git stash pop | tail -1
git status --short
```
**Output**:
```
Saved working directory and index state On main: phone format
(clean)
stash@{0}: On main: phone format
Dropped refs/stash@{0} (688509358ad3e51f2ecb3f82d5a2ee32b64a6b9f)
 M notes.txt
?? draft.txt
```

| Command | Effect |
|---|---|
| `git stash push -u -m "text"` | Put aside. **`-u` includes new files**, otherwise they stay where they are |
| `git stash list`, `git stash show -p` | List; content |
| `git stash pop` | Bring back **and delete** from the list |
| `git stash apply` | Bring back and **keep** it |
| `git stash drop`, `git stash clear` | Delete one; delete all |

A stash is easily forgotten. For more than an hour, a commit "WIP" on an own branch is safer.

### 7.8 Reset

`git reset` moves the **branch** to another commit. The three modes differ in what happens to the files:

| | Commit | Staging area | Working directory | Use |
|---|---|---|---|---|
| `--soft` | Undone | **Kept** | Kept | Combine the last commits into one |
| `--mixed` (default) | Undone | Emptied | **Kept** | Divide the changes differently |
| `--hard` | Undone | Emptied | **Overwritten** ⚠️ | Throw everything away |

```bash
git add -A && git commit -q -m "Base"
for mode in soft mixed hard; do
  echo "$mode" >> notes.txt && git commit -q -am "Commit for $mode"
  git reset -q --$mode HEAD~1
  echo "--$mode: staged=[$(git diff --staged --name-only)] unstaged=[$(git diff --name-only)] last commit=$(git log -1 --format=%s)"
  git reset -q --hard
done
```
**Output**:
```
--soft: staged=[notes.txt] unstaged=[] last commit=Base
--mixed: staged=[] unstaged=[notes.txt] last commit=Base
--hard: staged=[] unstaged=[] last commit=Base
```

`HEAD~1` is the parent, `HEAD~3` three commits back. `HEAD^2` is the **second parent** of a merge commit.

### 7.9 Revert

`git revert` creates a **new commit** that does the opposite. Nothing disappears from the history:

```bash
echo "wrong dose" > dose.txt && git add . && git commit -q -m "Add dose table"
git revert --no-edit HEAD | head -1
git log --oneline -3
ls dose.txt 2>&1
```
**Output**:
```
[main a840c03] Revert "Add dose table"
a840c03 Revert "Add dose table"
8844d01 Add dose table
eb4b984 Base
ls: dose.txt: No such file or directory
```

| | `reset` | `revert` |
|---|---|---|
| History | Rewritten | Extended |
| Shared branches (`main`) | ❌ | ✅ |
| Which commits | Everything after a point | A single one, also from long ago |

To revert a **merge commit**, you must say which side is the main line: `git revert -m 1 ID`. Attention: if you later merge the same branch again, Git thinks that these commits are already there. You must first revert the revert.

### 7.10 Remote: Fetch, Pull, Push

```bash
cd .. && git clone -q --bare demo server.git
git clone -q server.git asha && git clone -q server.git ravi
(cd ravi && echo "from Ravi" > r.txt && git add . && git commit -q -m "Work of Ravi" && git push -q)
cd asha && echo "from Asha" > a.txt && git add . && git commit -q -m "Work of Asha"
echo "--- push:"; git push 2>&1 | grep -E 'rejected|hint: Updates' 
git fetch -q
echo "--- after fetch: $(git status -sb | head -1)"
git pull -q --rebase && git push -q
git log --oneline -3
```
**Output**:
```
--- push:
 ! [rejected]        main -> main (fetch first)
hint: Updates were rejected because the remote contains work that you do not
--- after fetch: ## main...origin/main [ahead 1, behind 1]
d9c36ef Work of Asha
26e0a20 Work of Ravi
a840c03 Revert "Add dose table"
```

| | Effect |
|---|---|
| `git fetch` | Downloads the new commits and updates `origin/main`. **Your branch does not change.** Always safe |
| `git pull` | `fetch` + `merge` |
| `git pull --rebase` | `fetch` + `rebase`: no unnecessary merge commits |
| `git push -u origin feature` | Upload and remember the connection |
| `git push --force` | Overwrites the branch on the server, **also the work of others** |
| `git push --force-with-lease` | Only if nobody has pushed in the meantime. After a rebase, always use this one |
| `git remote -v` | Shows the addresses |

`main` is your branch. `origin/main` is your **memory** of where the server's branch was at the last contact.

### 7.11 Reflog: the Safety Net

"I did a `reset --hard`, and three hours of work are gone!" Usually not. Git notes every movement of HEAD in the **reflog**:

```bash
echo "important" > work.txt && git add . && git commit -q -m "Three hours of work"
git reset -q --hard HEAD~1
ls work.txt 2>&1
echo "--- reflog:"; git reflog -3
git reset -q --hard 'HEAD@{1}'
cat work.txt
```
**Output**:
```
ls: work.txt: No such file or directory
--- reflog:
d9c36ef HEAD@{0}: reset: moving to HEAD~1
aec8d00 HEAD@{1}: commit: Three hours of work
d9c36ef HEAD@{2}: pull -q --rebase (finish): returning to refs/heads/main
important
```

- It also helps after a failed rebase, an unwanted `--amend`, or a deleted branch: `git branch rescued ID`.
- It exists **only locally**, and entries are deleted after 90 days (30 days for commits that nothing points to).
- **It saves only what was committed** (or at least staged, with more effort). Therefore: commit often.

### 7.12 Finding Things: Log, Blame, Bisect

| Question | Command |
|---|---|
| Who changed this line, and why? | `git blame file`, then `git show ID` |
| When was this text added or removed? | `git log -S "calculateDose"` |
| All changes of one file, also after renaming | `git log --follow -p file` |
| What did somebody do last week? | `git log --author=Dev --since="1 week ago"` |
| Which commits are in `feature`, but not in `main`? | `git log main..feature` |
| **Which commit introduced the bug?** | `git bisect` |

`git bisect` is a **binary search** through the history. With a test script, it runs by itself:

```bash
cd .. && git init -q bug && cd bug
for i in $(seq 1 100); do
  [ $i -lt 68 ] && echo "good" > state.txt || echo "wrong" > state.txt
  echo $i > n.txt; git add . ; git commit -q -m "Change $i"
done
git bisect start HEAD HEAD~99 > /dev/null 2>&1        # bad, good
git bisect run grep -q good state.txt > log.txt 2>&1      # exit code 0 = good
echo "first bad commit: $(git log -1 --format=%s refs/bisect/bad)"
echo "tests needed: $(grep -c "^running" log.txt) for 100 commits"
git bisect reset > /dev/null 2>&1
```
**Output**:
```
first bad commit: Change 68
tests needed: 6 for 100 commits
```

This works only if **every** commit can be built. That is a good argument for small, complete commits.

**Tags** mark releases. An *annotated* tag has an author, a date and a message:

```bash
git tag -a v1.0.0 -m "First release" HEAD~40 && git tag -a v1.1.0 -m "Second release" HEAD~5
git tag -n
echo "where am I?      $(git describe)"
echo "new since v1.1.0: $(git log --oneline v1.1.0..HEAD | wc -l | tr -d ' ') commits"
```
**Output**:
```
v1.0.0          First release
v1.1.0          Second release
where am I?      v1.1.0-5-gc1154f5
new since v1.1.0: 5 commits
```

`v1.1.0-5-g…` means: five commits after `v1.1.0`. Tags must be pushed separately: `git push --tags`.

**Hooks** are scripts that Git runs at certain moments. A `pre-commit` hook can stop a commit that contains a password:

```bash
cat > .git/hooks/pre-commit <<'X'
#!/bin/sh
if git diff --cached | grep -qiE '^\+.*password *='; then echo "STOP: this looks like a password"; exit 1; fi
X
chmod +x .git/hooks/pre-commit
echo "password = secret" > config.txt && git add config.txt
git commit -m "Add config"; echo "exit code $?"
git rm -q --cached config.txt && rm config.txt
```
**Output**:
```
STOP: this looks like a password
exit code 1
```

Hooks are not part of the repository, so each developer has to install them. Everybody can skip them with `--no-verify`. The binding check therefore belongs in the CI pipeline.

### 7.13 `.gitignore`

```gitignore
target/
*.class
*.log
.idea/
*.iml
.env
!important.log
/build
```

| Pattern | Meaning |
|---|---|
| `target/` | Every directory with this name |
| `/build` | Only in the main directory |
| `**/tmp` | At any depth |
| `!important.log` | An exception |

**`.gitignore` works only for files that Git does not track yet:**

```bash
cd .. && git init -q ign && cd ign
echo "password=1" > app.env && git add . && git commit -q -m "Oops"
echo "*.env" > .gitignore && git add . && git commit -q -m "Ignore env files"
echo "password=2" > app.env
echo "still tracked:  [$(git status --short)]"
git rm -q --cached app.env && git commit -q -m "Stop tracking"
echo "after rm --cached: [$(git status --short)], file exists: $(cat app.env)"
echo "but in the history: $(git show HEAD~2:app.env)"
```
**Output**:
```
still tracked:  [ M app.env]
after rm --cached: [], file exists: password=2
but in the history: password=1
```

The password is still in the history. **Change the password first.** Then you can clean the history with `git filter-repo` or BFG. If it was on a public server, consider it known.

**"How do I undo …?"** The most useful table of this chapter:

| Situation | Command |
|---|---|
| Change in a file, not staged | `git restore file` ⚠️ gone forever |
| `git add` by mistake | `git restore --staged file` |
| Wrong message in the last commit, not pushed | `git commit --amend` |
| Forgot a file in the last commit, not pushed | `git add file && git commit --amend --no-edit` |
| Last commit on the wrong branch, not pushed | `git switch right && git cherry-pick main`, then on `main`: `git reset --hard HEAD~1` |
| A commit that is already pushed | `git revert ID` |
| `reset --hard` too far, deleted branch | `git reflog`, then `git reset --hard ID` or `git branch name ID` |
| In the middle of a conflict that I do not want | `git merge --abort` |

### 7.14 Branching Strategies

| | GitFlow | GitHub Flow | Trunk-based |
|---|---|---|---|
| Permanent branches | `main`, `develop` | `main` | `main` |
| Others | `feature/*`, `release/*`, `hotfix/*` | Short feature branches | Very short ones (hours), or none |
| Release | Planned, with versions | After each merge | Continuously |
| Unfinished work | Stays in its branch | Stays in its branch | In `main`, behind a **feature flag** |
| Good for | Software with several supported versions | Web applications | Experienced teams with very good tests |
| Problem | Heavy, late integration | Needs good CI | Needs discipline |

```
 GitFlow
 main      ●───────────────────●──────────●            only releases, with tags
            \                 /          /
 hotfix      \               /     ●────●───┐
 release      \        ●────●               │
 develop       ●──●───●──────────●──────────●──►
                \    /
 feature         ●──●
```

### 7.15 Pull Requests

**A good pull request** is small (under about 400 lines), does **one** thing, explains **why**, contains tests, and is green in CI before somebody looks at it.

**As a reviewer** you look at: correctness, border cases, security, readability, tests. Not at formatting, because a tool does that. Ask questions and do not give orders: "What happens if the list is empty?"

**Good commit messages:**

```
 Prevent double discharge of a patient                 ← imperative, at most ~50 characters, no full stop
                                                       ← an empty line
 Two parallel requests could both see the status OPEN. ← WHY, not what (the diff shows that)
 The status is now checked in the UPDATE statement.

 Refs: HOSP-1234
```

**Ways to merge on GitHub**: *merge commit* (everything stays), *squash* (one commit per pull request, a clean `main`), *rebase* (single commits without a merge commit).

### 7.16 Settings and Worktrees

| Setting | Effect |
|---|---|
| `git config --global user.name "…"`, `user.email` | Author of your commits |
| `git config --global pull.rebase true` | `git pull` uses rebase |
| `git config --global rerere.enabled true` | Remembers how you solved a conflict and does it again |
| `git config --global core.autocrlf input` (`true` on Windows) | Line endings, against "every line has changed" |
| `git config --global alias.lg "log --oneline --graph --all"` | Your own command: `git lg` |

**Worktrees**: a second branch in a second folder, at the same time and without `stash`:

```bash
git switch -q -c feature/y 2>/dev/null; echo "in progress" > y.txt
git worktree add -q ../hotfix -b hotfix/1 && ls ..  | grep -E 'hotfix|ign'
(cd ../hotfix && echo fix > fix.txt && git add . && git commit -q -m "Urgent fix")
git worktree remove ../hotfix && git log --oneline -1 hotfix/1
echo "my unfinished file is untouched: $(cat y.txt)"
```
**Output**:
```
hotfix
ign
6588894 Urgent fix
my unfinished file is untouched: in progress
```

---

## 8. Workshop: A Complete Hospital Architecture

### 8.1 The Picture

```
     Ward app (mobile)        Web browser              External: insurance, signature provider
            │                      │                                    ▲
            ▼                      ▼                                    │
 ┌────────────────────────── API GATEWAY ───────────────────────────┐   │
 │  TLS · routing · JWT check · rate limit · request ID / trace     │   │
 └───────┬───────────────┬──────────────────┬───────────────┬───────┘   │
         │               │                  │               │           │
   ┌─────▼─────┐  ┌──────▼──────┐    ┌──────▼─────┐   ┌─────▼──────┐    │
   │ Patient   │  │ Admission   │───►│ Laboratory │   │ Signature  │────┘
   │ service   │◄─│ service     │REST│ service    │   │ service    │  circuit breaker, timeout
   └─────┬─────┘  └──┬───────┬──┘    └──────┬─────┘   └─────┬──────┘
       [SQL]       [SQL + outbox]         [SQL]           [SQL]
                       │
 ══════════════════════▼═══════ KAFKA: admissions, lab-results, signatures ═══════════════
         │                    │                         │
   ┌─────▼─────┐       ┌──────▼───────┐        ┌────────▼────────┐
   │ Billing   │       │ Notification │        │ Overview        │  CQRS read model
   │ [SQL]     │       │ mail, SMS    │        │ [Elasticsearch] │  for dashboards
   └───────────┘       └──────────────┘        └─────────────────┘

 Around it:  Identity provider (OAuth2/OIDC) · Discovery (Kubernetes DNS) · Config (ConfigMap, Vault)
             Prometheus + Grafana · Zipkin · ELK · CI/CD pipeline · Kubernetes
```

### 8.2 The Journey of One Request

**"Show patient 7 with the latest laboratory values."**

| # | Where | What happens |
|---|---|---|
| 1 | Browser | `GET /api/patients/7/overview`, header `Authorization: Bearer …` |
| 2 | DNS, load balancer | Leads to one of the gateway instances; TLS ends here |
| 3 | **Gateway** | Checks signature and expiry of the JWT, rate limit; creates the trace ID |
| 4 | Gateway | Predicate `Path=/api/patients/**` matches; removes `/api` |
| 5 | **Discovery** | `patient-service` → three healthy instances; the load balancer chooses one |
| 6 | **Patient service** | Security filter: checks the token again, sets the `SecurityContext` |
| 7 | `DispatcherServlet` → controller → service | `@PreAuthorize`: may this doctor see this patient? |
| 8 | Repository | Connection from the pool, `SELECT`, connection back |
| 9 | **Call to the laboratory** | `RestClient`: bulkhead → circuit breaker → timeout 1 s; headers with token and `traceparent` |
| 10 | Laboratory service | Its own checks, its own database, answer |
| 11 | If the laboratory does not answer | Fallback: last known values, marked with their time |
| 12 | Back | DTO → Jackson → JSON → gateway → browser |
| 13 | At the same time | Logs with the trace ID → ELK; durations → Prometheus; spans → Zipkin |

### 8.3 The Journey of a Change

**"Discharge patient 7."**

```
 POST /api/admissions/3/discharge   (with Idempotency-Key)
   → Admission service: ONE local transaction
        UPDATE admission SET status = 'DISCHARGE_PENDING' WHERE id = 3 AND status = 'OPEN'     ← 0 rows → 409
        INSERT INTO outbox …('DischargeRequested', key = patient 7)
   → 202 Accepted + Location of the status
   → Relay → Kafka topic "admissions"
        ├─► Billing:      creates the invoice (idempotent) → "InvoiceCreated" or "InvoiceFailed"
        ├─► Signature:    asks for the signature of the doctor
        └─► Overview:     updates the read model
   → Admission service receives the answers: all good → DISCHARGED;  an error → back to OPEN + message to the ward
```

### 8.4 Questions the Interviewer Will Ask

| Question | Answer |
|---|---|
| What if the admission service crashes after the `COMMIT`? | The event is in the outbox and will be sent after the restart |
| What if the event is sent twice? | Billing knows the message ID and ignores it |
| What if billing is down for an hour? | Kafka keeps the events; billing continues at its offset |
| What if the laboratory is slow? | Timeout, circuit breaker, old values. The ward keeps working |
| Why are patient and admission two services? | Discuss it! If they always change together, put them together |
| Where is the single point of failure? | None of the parts runs only once: gateway, Kafka and databases are replicated |
| How do you find an error that only one user has? | Ask for the request ID, look at the trace, then at the logs |

> [!TIP]
> **From Your Project**: Use this drawing for practice, and be careful with the wording. "This is how I **would** design it" is correct. If your Healthcare project was one application with SQL Server, say so, and then explain which two of these parts would have helped most, and which ones would have been too much.

---

## 9. Practice — Solved

### 9.1 Task: Find the Saga Steps

**Requirement**: a planned operation needs an operating room, a surgeon and a blood reserve. Each is managed by another service.

| # | Step | Compensation | Can it fail? |
|---|---|---|---|
| 1 | Create the operation as `PENDING` | Mark as `CANCELLED` | No |
| 2 | Reserve the room (with an expiry time) | Release the room | Yes |
| 3 | Reserve the surgeon | Release the surgeon | Yes |
| 4 | Reserve blood | Release it | Yes |
| 5 | **Confirm: `PLANNED`** ← the *pivot*: from here on only forward | – | No |
| 6 | Inform patient and ward | – (repeat until it works) | Repeat |

The reservations **expire by themselves**. So even if a compensation is lost, nothing stays blocked forever. This is often simpler than a perfect rollback.

### 9.2 Task: A Saga That Survives a Crash

The orchestrator stores its position after each step. After a restart it continues, and because the steps are idempotent, a repeated one does no harm:

```java
class SagaStore { final Map<String, Integer> next = new HashMap<>(); }                         // in reality: a table

class PersistentSaga {
    private final SagaStore store; private final List<String> steps; private final Set<String> effects;
    PersistentSaga(SagaStore store, List<String> steps, Set<String> effects) { this.store = store; this.steps = steps; this.effects = effects; }
    void run(String id, String crashAfter) {
        for (int i = store.next.getOrDefault(id, 0); i < steps.size(); i++) {
            String s = steps.get(i);
            System.out.println("  " + s + (effects.add(id + "/" + s) ? "" : " (already done, no second effect)"));      // idempotent
            if (s.equals(crashAfter)) { System.out.println("  *** crash before the position was saved ***"); return; }
            store.next.put(id, i + 1);
        }
        System.out.println("  finished");
    }
}
var store = new SagaStore(); var effects = new HashSet<String>(); var steps = List.of("reserve room", "reserve surgeon", "reserve blood", "confirm");
new PersistentSaga(store, steps, effects).run("op-1", "reserve surgeon");
System.out.println("restart:");
new PersistentSaga(store, steps, effects).run("op-1", null);
```
**Output**:
```
  reserve room
  reserve surgeon
  *** crash before the position was saved ***
restart:
  reserve surgeon (already done, no second effect)
  reserve blood
  confirm
  finished
```

### 9.3 Task: Two Relays, One Outbox

**Requirement**: two instances of the service read the same outbox table. No message may be sent by both. `FOR UPDATE SKIP LOCKED` lets each of them take different rows without waiting. This ran on a real MySQL database:

```java
static Connection open() throws SQLException { var c = DriverManager.getConnection(DbUrl.URL, "root", ""); c.setAutoCommit(false); return c; }
static List<Long> take(Connection c, int n) throws SQLException {
    var ids = new ArrayList<Long>();
    try (var rs = c.createStatement().executeQuery("select id from outbox where sent = false order by id limit " + n + " for update skip locked")) { while (rs.next()) ids.add(rs.getLong(1)); }
    return ids;
}
try (var a = open(); var b = open()) {
    a.createStatement().execute("drop table if exists outbox");
    a.createStatement().execute("create table outbox (id bigint primary key auto_increment, payload varchar(50), sent boolean not null default false)");
    for (int i = 1; i <= 5; i++) a.createStatement().execute("insert into outbox (payload) values ('event " + i + "')");
    a.commit();

    var ofA = take(a, 3); var ofB = take(b, 3);                                // both transactions are open at the same time
    System.out.println("relay A takes " + ofA + ", relay B takes " + ofB);
    for (long id : ofA) a.createStatement().execute("update outbox set sent = true where id = " + id);
    a.commit();
    b.rollback();                                                              // relay B crashes: its rows are free again
    System.out.println("next round: " + take(a, 3));
    a.rollback();
}
```
**Output**:
```
relay A takes [1, 2, 3], relay B takes [4, 5]
next round: [4, 5]
```

In SQL Server, the same is written as `WITH (UPDLOCK, READPAST, ROWLOCK)` (Day 12).

Two relays also mean that the **order** between them is no longer guaranteed. If the order matters, use one relay, or divide the rows by patient.

### 9.4 Task: How Many Partitions?

**Requirement**: 2,000 events per second at peak. One consumer manages 250 per second. The order must be kept for each patient. Growth: factor 2 in two years.

- Needed today: 2000 / 250 = **8** consumers, so at least 8 partitions.
- With growth: 16. With some reserve: **24** (divisible by 2, 3, 4, 6, 8, 12, so the work is distributed evenly).
- Key: the **patient ID**. Not the ward: a large ward would fill one partition (*hot partition*).
- Replication factor 3, `min.insync.replicas=2`, `acks=all`.

Why not simply 1,000 partitions? Each one costs files, memory and time when a broker fails. And you can add partitions later, but not remove them, and adding changes the assignment of the keys.

### 9.5 Task: Find Eight Problems in This Dockerfile

```dockerfile
FROM maven:latest
COPY . /app
WORKDIR /app
RUN mvn package
ENV DB_PASSWORD=secret123
RUN apt-get update
RUN apt-get install -y curl
EXPOSE 8080
CMD java -jar target/app.jar
```

| # | Problem | Better |
|---|---|---|
| 1 | `latest`: another image tomorrow | A fixed version |
| 2 | JDK, Maven and source code in the final image | Multi-stage build |
| 3 | `COPY .` before the dependencies: each code change downloads everything again | First `pom.xml`, then `src` |
| 4 | No `.dockerignore`: `.git`, `target`, `.env` end up in it | Create one |
| 5 | Password in the image, visible with `docker history` | Pass it at the start, or use a secret |
| 6 | `apt-get update` in its own layer becomes old in the cache | One `RUN` with `&&`, and delete the lists |
| 7 | Runs as root | `USER` |
| 8 | Shell form: `SIGTERM` does not reach Java | `ENTRYPOINT ["java", "-jar", "…"]` |

### 9.6 Task: Git Emergency

**Situation**: you committed twice on `main` by mistake. The commits belong on a feature branch. Nothing has been pushed.

```bash
git init -q --bare srv.git && git clone -q srv.git work 2>/dev/null && cd work
echo 1 > a && git add . && git commit -q -m "Base" && git push -q
echo 2 > b && git add . && git commit -q -m "Feature part 1"
echo 3 > c && git add . && git commit -q -m "Feature part 2"

git branch feature/x                      # 1. keep the commits: a second pointer to the same place
git reset -q --hard origin/main           # 2. move main back to where the server is
git switch -q feature/x                   # 3. continue there
git log --oneline --graph --all
```
**Output**:
```
* 7635cfe Feature part 2
* 736226f Feature part 1
* e133def Base
```

Nothing was copied. Only pointers were moved.

**Next situation**: before the pull request, the two commits should become one, with a good message:

```bash
git reset -q --soft origin/main
git commit -q -m "Show the age of the patient" -m "The ward asked for it, because the dose depends on the age."
git log --oneline --graph --all
git log -1 --format=%B
```
**Output**:
```
* e67f4f7 Show the age of the patient
* e133def Base
Show the age of the patient

The ward asked for it, because the dose depends on the age.
```

**Next situation**: you deleted a branch that was not merged:

```bash
git switch -q main && git branch -D feature/x
id=$(git reflog | grep "Show the age" | head -1 | cut -d' ' -f1)
git branch feature/x $id && git log --oneline -1 feature/x
```
**Output**:
```
Deleted branch feature/x (was e67f4f7).
e67f4f7 Show the age of the patient
```

### 9.7 Task: "Since This Morning, Discharges Are Slow"

| # | Step | Tool | What you see |
|---|---|---|---|
| 1 | What exactly, since when, for whom? | Metrics (RED) | p95 of `POST /discharge` rose from 300 ms to 6 s at 09:12 |
| 2 | What changed at that time? | Pipeline, Git | A deployment of billing at 09:10 |
| 3 | Where does the time go? | Trace | 5.7 s in `billing → SELECT` |
| 4 | Why? | Logs, execution plan | A new query without an index |
| 5 | **Restore the service first** | `kubectl rollout undo` | Back to normal at 09:31 |
| 6 | Then the real solution | Index, test, new deployment | |
| 7 | Learn from it | Review without blame | A test with realistic data, an alert on p95 |

The most important point for an interview: **first restore, then repair**. And "why did the discharge have to wait for billing at all?" leads back to events.

### 9.8 Task: Explain Kafka in 90 Seconds

> "Kafka is a distributed log. Producers append messages to a topic, which is divided into partitions. Messages with the same key go to the same partition, and inside a partition the order is guaranteed. Consumers work in groups: each partition is read by exactly one consumer of the group, so the number of partitions limits the parallelism. Different groups read independently, each with its own offset. Messages are not deleted after reading but after a retention time, so a new service can read old events. For safety, partitions are replicated, and with `acks=all` a message is only confirmed when the in-sync replicas have it. Delivery is at least once in practice, so I make my consumers idempotent. I would use Kafka for event streams with several readers. For a simple work queue with complex routing, I would prefer RabbitMQ."

### 9.9 Task: Which Git Command?

| Situation | Answer |
|---|---|
| Your feature branch is 20 commits behind `main`, only you work on it | `git fetch`, `git rebase origin/main`, `push --force-with-lease` |
| The same, but two colleagues work on the branch too | `git merge origin/main` |
| A fix on `main` must also go into release 1.0 | `git cherry-pick -x ID` on the release branch |
| A commit on `main` broke production | `git revert ID`: quick and visible |
| Six "WIP" commits before the review | `git rebase -i`, or `reset --soft` and one new commit |
| You need another branch for five minutes | `git stash -u`, or a worktree |
| Somebody asks why this `if` exists | `git blame`, then `git show` |

### 9.10 Task: Find Six Problems in This Compose File

```yaml
services:
  app:
    image: hospital:latest
    ports: ["8080:8080", "5005:5005"]
    environment:
      DB_URL: jdbc:mysql://localhost:3306/hospital
      DB_PASSWORD: Secret123
    depends_on: [db]
  db:
    image: mysql
    ports: ["3306:3306"]
```

| # | Problem | Better |
|---|---|---|
| 1 | `localhost` inside the container `app` is the container itself | `db:3306` |
| 2 | Password in the file, and so in Git | `${DB_PASSWORD:?}` and an `.env` file that is ignored |
| 3 | No volume: `down` deletes the data | `dbdata:/var/lib/mysql` |
| 4 | `depends_on` waits only for the start, not for the database | `condition: service_healthy` with a `healthcheck` |
| 5 | `latest` and no tag | Fixed versions |
| 6 | Debug port 5005 and database port are open to everybody | Remove them, or bind them to `127.0.0.1:3306:3306` |

### 9.11 Task: Rename a Column Without Downtime

**Requirement**: `patient.tel` becomes `patient.phone`. During a rolling update, the old and the new version run at the same time.

| Release | Database | Application |
|---|---|---|
| 1 | Add `phone` (nullable) | Writes **both**, reads `tel` |
| – | Copy old values in small groups | – |
| 2 | – | Writes both, reads `phone` |
| 3 | – | Writes only `phone` |
| 4 | Drop `tel` | – |

It sounds like much work for one name, but each step can be taken back, and nobody notices it. The alternative, `ALTER TABLE … RENAME` in one step, breaks all old instances in the same second. The first question should be: is the new name worth it?

### 9.12 Task: Repair a Read Model

**Situation**: the projection for the dashboard had a bug and counted moves as discharges. The numbers have been wrong for a week. With a log, you can simply calculate them again:

```java
record Ev(long offset, String type, String ward) {}
interface Projection { void on(Ev e); Map<String, Integer> result(); }

class Wrong implements Projection { final Map<String, Integer> m = new TreeMap<>(); public void on(Ev e) { if (!e.type().equals("Admitted")) m.merge(e.ward(), 1, Integer::sum); } public Map<String, Integer> result() { return m; } }
class Right implements Projection { final Map<String, Integer> m = new TreeMap<>(); public void on(Ev e) { if (e.type().equals("Discharged")) m.merge(e.ward(), 1, Integer::sum); } public Map<String, Integer> result() { return m; } }

var topic = List.of(new Ev(0, "Admitted", "ICU"), new Ev(1, "Moved", "ICU"), new Ev(2, "Discharged", "OPD"), new Ev(3, "Admitted", "ICU"), new Ev(4, "Discharged", "ICU"));
Projection live = new Wrong(); topic.forEach(live::on);
System.out.println("live, wrong:   " + live.result());

Projection v2 = new Right(); topic.forEach(v2::on);          // a new consumer group starts at offset 0 and fills a NEW table
live = v2;                                                   // when it has caught up: switch the reading over
System.out.println("rebuilt:       " + live.result());
```
**Output**:
```
live, wrong:   {ICU=2, OPD=1}
rebuilt:       {ICU=1, OPD=1}
```

This is one of the strongest arguments for keeping events. The condition: the retention time must be long enough. For the full history, use an unlimited retention time or a *compacted* topic, which keeps the newest message for each key.

### 9.13 Task: Right or Wrong?

| Statement | Answer |
|---|---|
| "Kafka guarantees the order of messages." | Only inside one partition |
| "With `acks=all`, nothing can be lost." | Only together with `min.insync.replicas` ≥ 2 and a producer that repeats |
| "A saga gives us ACID across services." | No isolation: others see the states in between |
| "Containers are lightweight virtual machines." | They are isolated processes on the kernel of the host |
| "`EXPOSE 8080` opens the port." | It is only documentation; `-p` opens it |
| "Kubernetes Secrets are encrypted." | By default they are only Base64-encoded |
| "`git pull` is always safe." | It changes your branch and may cause conflicts; `git fetch` is safe |
| "After `reset --hard`, the commits are deleted." | The reflog still knows them for weeks |

### 9.14 Task: Improve These Commit Messages

| ❌ | ✅ | Reason |
|---|---|---|
| `fix` | `Prevent discharge without an open admission` | Says what was wrong |
| `changes from review` | Combine it with the original commit | It has no value of its own later |
| `Changed the variable x to y in Service.java` | `Read the timeout from the configuration` | The diff shows the "what", the message explains the "why" |
| `Added feature, fixed bug, new version of Spring` | Three commits | Each can be reverted on its own |

A simple test: "If this commit is applied, it will … **prevent discharge without an open admission**." The sentence must make sense.

### 9.15 Task: Events in the Wrong Order

**Requirement**: "discharged" (version 3) arrives before "moved" (version 2). The read model must not show the patient in a ward again after the discharge.

```java
record Ev2(String patient, int version, String state) {}
class Overview {
    private final Map<String, Ev2> current = new TreeMap<>(); final List<String> decisions = new ArrayList<>();
    void on(Ev2 e) {
        Ev2 old = current.get(e.patient());
        if (old != null && e.version() <= old.version()) { decisions.add("v" + e.version() + " ignored"); return; }           // older or duplicate
        if (e.version() > (old == null ? 0 : old.version()) + 1) decisions.add("v" + e.version() + " taken, a gap before it");
        else decisions.add("v" + e.version() + " taken");
        current.put(e.patient(), e);
    }
    String of(String p) { return current.get(p).state(); }
}
var o = new Overview();
for (var e : List.of(new Ev2("Asha", 1, "ICU"), new Ev2("Asha", 3, "discharged"), new Ev2("Asha", 2, "WARD-7"), new Ev2("Asha", 3, "discharged"))) o.on(e);
System.out.println(o.decisions + " → " + o.of("Asha"));
```
**Output**:
```
[v1 taken, v3 taken, a gap before it, v2 ignored, v3 ignored] → discharged
```

The version protects against duplicates **and** against wrong order. It works if each event contains the complete new state. If events contain only differences ("+1 bed"), the consumer must wait for the missing one.

---

## 10. Common Mistakes & Anti-Patterns

### Mistake 1: `save()` and `send()` Without an Outbox

Sooner or later, one of them succeeds and the other one does not. ✅ Outbox in the same transaction.

### Mistake 2: Consumers That Cannot Handle Duplicates

Every message broker in practice delivers some messages twice. ✅ Store the message ID or use a unique business key.

### Mistake 3: No Key, but Order Is Expected

Without a key, "discharged" can be processed before "admitted". ✅ The patient ID as the key.

### Mistake 4: Events That Are Too Large or Too Small

The whole patient with 120 fields couples all services. Only an ID forces everybody to ask back. ✅ The ID, the changed facts, a time and a version.

### Mistake 5: The Database in the Liveness Probe

A short database problem leads to a restart of all instances. ✅ It belongs to readiness, if at all.

### Mistake 6: `latest` in Production

Nobody knows what is running, and going back is impossible. ✅ A version or the commit ID as the tag.

### Mistake 7: Data in a Container Without a Volume

`docker rm`, and the database is empty. ✅ A volume, and a backup.

### Mistake 8: `git push --force` on a Shared Branch

```bash
git init -q --bare s.git && git clone -q s.git asha 2>/dev/null && (cd asha && echo 1 > a && git add . && git commit -q -m "Base" && git push -q)
git clone -q s.git ravi && (cd ravi && echo r > r && git add . && git commit -q -m "Work of Ravi" && git push -q)
cd asha && git commit -q --amend -m "Better message"
echo "with lease:"; git push --force-with-lease 2>&1 | grep -o 'rejected.*'
echo "server: $(git --git-dir=../s.git log --oneline main | wc -l | tr -d ' ') commits"
git push -q --force
echo "after --force: $(git --git-dir=../s.git log --oneline main | wc -l | tr -d ' ') commit, the work of Ravi is gone from the server"
```
**Output**:
```
with lease:
rejected]        main -> main (stale info)
server: 2 commits
after --force: 1 commit, the work of Ravi is gone from the server
```

✅ `--force-with-lease`, and protected branches on the server.

### Mistake 9: A Pull Request With 3,000 Lines

It gets the comment "looks good", because nobody can read it. ✅ Small steps, one topic each.

### Mistake 10: Secrets in the Repository

They stay in the history, also after deleting. ✅ Change the secret immediately, then clean up; a scanner in the pipeline.

---

## 11. Interview Questions & Answers

### Category A: Distributed Data (9 Questions)

---

**Q1 🟢: What is a saga?**

**Answer**: A business process over several services as a chain of local transactions. If a step fails, the steps before it are undone by compensating actions. It replaces a distributed transaction and accepts eventual consistency.

---

**Q2 🟡: What is the difference between choreography and orchestration?**

**Answer**: With choreography, services react to each other's events, without a central place. With orchestration, one component controls the steps and the compensations. I use choreography for a few simple steps and orchestration if the process is long or must be visible.

---

**Q3 🔴: Why not a two-phase commit?**

**Answer**: All participants hold locks until the slowest one has answered, a failure of the coordinator blocks everybody, and Kafka, REST services and many NoSQL databases do not support it. It reduces exactly the independence for which one builds services.

---

**Q4 🔴: What is the problem with "save and then send a message"? What is the solution?**

**Answer**: A crash in between leaves the database and the broker inconsistent. The outbox pattern stores the message in the same transaction as the data. A relay sends it later, perhaps twice, so consumers must be idempotent.

---

**Q5 🟡: What is an idempotent consumer?**

**Answer**: One that has the same effect if it receives the same message twice. I store the message ID with a unique key in the same transaction as the business change, or use operations that are idempotent by nature.

---

**Q6 🟡: What is CQRS?**

**Answer**: Separate models for writing and reading. The write side protects the rules, the read side is prepared for the queries. The read model is updated by events and is a little behind. In a simple form, entities for commands and DTO projections for queries are enough.

---

**Q7 🟡: What is event sourcing, and what is the difference from CQRS?**

**Answer**: Event sourcing stores all events and calculates the state from them. CQRS only separates reading and writing. Event sourcing nearly always needs CQRS for queries, but CQRS works without event sourcing.

---

**Q8 🟡: What is the difference between a compensation and a rollback?**

**Answer**: A rollback makes changes unseen, as if nothing had happened. A compensation is a new business action, such as a cancellation, and others may have seen the state in between.

---

**Q9 🔴: What does "eventual consistency" mean for the user?**

**Answer**: After a change, other parts of the system may show the old state for a short time. I design the interface for that: a status such as "in progress", the time of the last update, and reading one's own change directly from the write model.

### Category B: Messaging (11 Questions)

---

**Q10 🟢: Explain topic, partition, offset and consumer group.**

**Answer**: A topic is a named log, divided into partitions. The offset is the position of a message in its partition. In a consumer group, each partition is read by exactly one consumer, and the group remembers its offsets.

---

**Q11 🟡: How does Kafka guarantee the order?**

**Answer**: Only inside a partition. Messages with the same key go to the same partition, so I choose the ID of the object as the key. There is no order over the whole topic, except with a single partition.

---

**Q12 🟡: What happens if there are more consumers than partitions?**

**Answer**: The additional ones are idle. They are only a reserve in case another one fails. To process more in parallel, I need more partitions.

---

**Q13 🟡: What do `acks=0`, `1` and `all` mean?**

**Answer**: How many brokers must confirm a message: nobody, only the leader, or all in-sync replicas. With `all` and `min.insync.replicas=2`, a confirmed message survives the loss of one broker.

---

**Q14 🔴: At most once, at least once, exactly once: explain.**

**Answer**: If I confirm before processing, a crash loses the message: at most once. If I confirm afterwards, it may come again: at least once. Exactly once exists inside Kafka with transactions. With an external database, I use at least once and an idempotent consumer.

---

**Q15 🟡: What is a rebalance?**

**Answer**: The partitions of a group are distributed again, because a consumer joined, left, or was too slow. Processing pauses for a moment, and some messages may be processed twice.

---

**Q16 🟢: Which exchange types does RabbitMQ have?**

**Answer**: Direct with an exact key, topic with patterns, fanout to all queues, and headers. The producer sends to the exchange and not to the queue. Bindings decide where the message goes.

---

**Q17 🟡: Kafka or RabbitMQ?**

**Answer**: Kafka is a log: high throughput, several independent readers, reading old events again. RabbitMQ is a broker for tasks: flexible routing, priorities, and the message disappears after confirmation. Events go to Kafka, jobs to RabbitMQ.

---

**Q18 🟡: What is consumer lag, and what do you do if it grows?**

**Answer**: The distance between the newest message and the position of the group. If it grows, the consumers are too slow. I add consumers up to the number of partitions, process in batches, or speed up the processing itself.

---

**Q19 🔴: How do you change the format of an event?**

**Answer**: Only in a compatible way: new optional fields, and consumers ignore unknown ones. A schema registry checks it. For a breaking change, I create a new version and send both for some time.

---

**Q20 🟡: What is a dead letter queue?**

**Answer**: A place for messages that could not be processed after several attempts. They no longer block the others and can be examined and sent again. It needs an alert, otherwise nobody notices them.

### Category C: Observability (6 Questions)

---

**Q21 🟢: What is the difference between metrics, logs and traces?**

**Answer**: Metrics show that something is wrong, traces show where, and logs show what exactly. I usually go from the alert to the trace and with its ID to the logs.

---

**Q22 🟡: How does distributed tracing work?**

**Answer**: The first service creates a trace ID. Each step is a span with its own ID and the ID of its parent. The IDs travel in the header `traceparent`. Each service sends its spans to Zipkin, which shows the whole path. In Boot 3, this is Micrometer Tracing; Sleuth is no longer supported.

---

**Q23 🟡: What is the difference between liveness and readiness?**

**Answer**: If liveness fails, Kubernetes restarts the container. If readiness fails, the instance gets no traffic but keeps running. The database does not belong in liveness, because a restart does not repair it.

---

**Q24 🟡: How do you investigate a slow request in a system with ten services?**

**Answer**: Metrics tell me since when and which endpoint. A trace shows which step takes the time. With the trace ID I find the logs of this step. If a deployment happened at the same time, I first go back to the old version and look for the reason afterwards.

---

**Q25 🟢: What is the ELK stack?**

**Answer**: Elasticsearch stores and searches the logs, Logstash collects and converts them, and Kibana shows them. Today, a light collector such as Filebeat or Fluentd usually stands in front. Without central logs, I would have to search on every instance.

---

**Q26 🟡: Why percentiles and not averages?**

**Answer**: A few very slow requests disappear in an average, or they pull it up so that it describes nobody. The p95 says: 95 % of the users were faster than this.

### Category D: Docker, Kubernetes, CI/CD (13 Questions)

---

**Q27 🟢: What is the difference between a container and a virtual machine?**

**Answer**: A virtual machine has its own operating system on virtual hardware. Containers are isolated processes that share the kernel of the host. So they are smaller and start faster, but the isolation is weaker.

---

**Q28 🟢: What is the difference between an image and a container?**

**Answer**: The image is the unchangeable template, the container a running instance with a thin writable layer. From one image I can start any number of containers.

---

**Q29 🟡: What is the difference between `CMD` and `ENTRYPOINT`?**

**Answer**: `ENTRYPOINT` is the fixed program, `CMD` the default arguments or default command. Arguments of `docker run` replace `CMD`. I use the exec form with brackets, so that Java receives the stop signal.

---

**Q30 🟢: What is the difference between `COPY` and `ADD`?**

**Answer**: `COPY` only copies. `ADD` also unpacks local archives and can load URLs. I use `COPY`, because it has no surprises.

---

**Q31 🟢: What does Docker Compose do?**

**Answer**: It describes several containers with networks and volumes in one file and starts them with one command. It is ideal for development and tests on one computer. In production, Kubernetes usually takes this role.

---

**Q32 🟡: What is a multi-stage build?**

**Answer**: Several `FROM` in one Dockerfile. The first stage builds with Maven and a JDK, the last one contains only a JRE and the JAR. The image is smaller and has fewer security holes.

---

**Q33 🟡: How do you make Docker builds fast?**

**Answer**: I put what changes rarely at the top: first `pom.xml` and the dependencies, then the source code. As soon as a layer changes, all following ones are rebuilt. A `.dockerignore` keeps unnecessary files out.

---

**Q34 🟡: Your container cannot reach the database on `localhost`. Why?**

**Answer**: `localhost` is the container itself. In a common Docker network, I use the name of the other container or Compose service.

---

**Q35 🔴: A Java container ends with exit code 137. What happened?**

**Answer**: The process was killed with signal 9, usually because it exceeded its memory limit. The heap plus metaspace, threads and buffers was larger than the limit. I check the limit, set `MaxRAMPercentage`, and look for a leak.

---

**Q36 🟢: What are Pod, Deployment and Service in Kubernetes?**

**Answer**: A pod is the smallest unit with one or more containers. A Deployment ensures that the wanted number of pods of a version is running, and performs updates. A Service gives the changing pods a fixed name and distributes requests.

---

**Q37 🟡: How does a rolling update work without downtime?**

**Answer**: Kubernetes starts new pods, waits until their readiness probe succeeds, and only then stops old ones. For this, the probe must be honest, the application must stop cleanly, and both versions must work with the same database schema.

---

**Q38 🟡: What happens to the data when you delete a container?**

**Answer**: Everything in its writable layer is gone. Data that must stay belongs in a volume. `docker compose down` keeps volumes, `down -v` deletes them.

---

**Q39 🟢: What is the difference between Continuous Delivery and Continuous Deployment?**

**Answer**: With delivery, each version could go to production, but a person decides. With deployment, every change that passes the tests goes there automatically.

### Category E: Git (14 Questions)

---

**Q40 🟢: What is the difference between `merge` and `rebase`?**

**Answer**: Merge connects two branches with a merge commit and changes nothing that exists. Rebase applies my commits again on top of the other branch, with new IDs and a straight history. I rebase only commits that nobody else has.

---

**Q41 🟢: What is the difference between `fetch` and `pull`?**

**Answer**: `fetch` downloads the changes and updates only `origin/main`. `pull` is `fetch` plus `merge` or `rebase` into my branch.

---

**Q42 🟡: Explain `reset --soft`, `--mixed` and `--hard`.**

**Answer**: All three move the branch. `soft` keeps the changes staged, `mixed` keeps them in the working directory only, and `hard` overwrites everything. `hard` is the only one that can destroy uncommitted work.

---

**Q43 🟢: What is the difference between `reset` and `revert`?**

**Answer**: `reset` rewrites the history and is for local commits. `revert` adds a new commit that undoes an old one and is safe on shared branches.

---

**Q44 🟡: How do you get a commit back after `reset --hard`?**

**Answer**: With `git reflog`, which lists every position of HEAD, and then `git reset --hard ID` or `git branch rescued ID`. This works only for things that were committed.

---

**Q45 🟡: What is a fast-forward merge?**

**Answer**: If the target branch has no new commits of its own, Git only moves its pointer forward and creates no merge commit. With `--no-ff`, I force a merge commit, so that the feature stays visible as a unit.

---

**Q46 🟡: When do you use `cherry-pick`?**

**Answer**: To bring a single commit to another branch, typically a fix from `main` to an old release. With `-x`, the original ID is noted in the message. For whole branches I use merge, because copies of commits lead to conflicts later.

---

**Q47 🟡: What is the difference between `stash pop` and `stash apply`?**

**Answer**: Both bring the changes back. `pop` also removes the entry from the list, `apply` keeps it. If `pop` leads to a conflict, the entry is kept.

---

**Q48 🟢: What is the staging area for?**

**Answer**: It contains what the next commit will include. So I can divide my changes into several meaningful commits, even parts of one file with `git add -p`.

---

**Q49 🟡: A password was committed and pushed. What do you do?**

**Answer**: First change the password, because it must be considered known. Then remove it from the history with `git filter-repo`, inform the team, and add a scanner to the pipeline. `.gitignore` alone does not help afterwards.

---

**Q50 🟡: How do you solve a merge conflict?**

**Answer**: I look at both sides and at the original, decide what is correct, remove the markers, run the tests, then `add` and `commit`. If I do not understand the other change, I ask its author. With `merge --abort` I can always go back.

---

**Q51 🟡: Compare GitFlow, GitHub Flow and trunk-based development.**

**Answer**: GitFlow has permanent `main` and `develop` branches plus release and hotfix branches, for software with planned versions. GitHub Flow has only `main` and short feature branches. Trunk-based integrates at least daily into `main` and hides unfinished work behind feature flags.

---

**Q52 🟡: What makes a good pull request?**

**Answer**: It is small, does one thing, explains why, contains tests, and is green in CI. As a reviewer, I look at correctness, border cases, security and readability, and leave the formatting to a tool.

---

**Q53 🔴: You find a bug that did not exist 200 commits ago. How do you find the commit?**

**Answer**: With `git bisect`: I name a good and a bad commit, and Git searches by halving. That takes about eight tests. With a script, `git bisect run` does it alone.

### Category F: Predict the Output (10 Questions)

---

**Q54 🟡: Predict the output — what is in the commit?**
```bash
git init -q p1 && cd p1
echo one > f.txt && git add f.txt
echo two > f.txt
git commit -q -m "First"
git show HEAD:f.txt
```
**Answer**:
```
one
```

`git add` stores the content **at that moment**. The later change is not in the commit.

---

**Q55 🔴: Predict the output — a new file and `commit -a`:**
```bash
git init -q p2 && cd p2
echo 1 > a.txt && git add . && git commit -q -m "First"
echo 2 > a.txt && echo 1 > b.txt
git commit -q -a -m "Second"
git ls-files; git status --short
```
**Answer**:
```
a.txt
?? b.txt
```

`-a` stages only files that Git already knows. `b.txt` stays untracked. This is the typical reason for "it works on my machine, but not in CI".

---

**Q56 🟡: Predict the output — `stash` and new files:**
```bash
git init -q p3 && cd p3
echo 1 > a.txt && git add . && git commit -q -m "First"
echo 2 > a.txt && echo new > b.txt
git stash -q
ls; cat a.txt
```
**Answer**:
```
a.txt
b.txt
1
```

Without `-u`, only the change in `a.txt` was put aside. The new file is still there.

---

**Q57 🔴: Predict the output — `HEAD^2` and `HEAD~2`:**
```bash
git init -q p4 && cd p4
git commit -q --allow-empty -m A && git commit -q --allow-empty -m B
git switch -q -c feature && git commit -q --allow-empty -m F
git switch -q main && git commit -q --allow-empty -m C
git merge -q -m M feature
git log -1 --format='%s' HEAD^2; git log -1 --format='%s' HEAD~2
```
**Answer**:
```
F
B
```

`^2` is the second parent of the merge, so the feature. `~2` is two steps back along the first parents: M → C → B.

---

**Q58 🟡: Predict the output — detached HEAD:**
```bash
git init -q p5 && cd p5
git commit -q --allow-empty -m A && git commit -q --allow-empty -m B
git switch -q --detach HEAD~1
git commit -q --allow-empty -m X
git switch -q main 2> /dev/null
git log --oneline --all --format=%s
```
**Answer**:
```
B
A
```

`X` was created without a branch. After switching away, nothing points to it, so `--all` does not show it. The reflog still knows it. Before leaving, `git switch -c name` would have kept it.

---

**Q59 🔴: Predict the output — two groups and one queue:**
```java
var log = List.of("m1", "m2", "m3", "m4");                                   // a topic with one partition
var queue = new ArrayDeque<>(log);                                           // a queue with the same messages
int billingOffset = 0, auditOffset = 0; int fromQueueA = 0, fromQueueB = 0;
while (billingOffset < log.size()) billingOffset++;
while (auditOffset < log.size()) auditOffset++;
while (!queue.isEmpty()) { queue.poll(); fromQueueA++; if (queue.poll() != null) fromQueueB++; }
System.out.println(billingOffset + " " + auditOffset + " | " + fromQueueA + " " + fromQueueB);
```
**Answer**:
```
4 4 | 2 2
```

In Kafka, each **group** gets all messages. In a queue, two consumers **share** them.

---

**Q60 🟡: Predict the output — the partition of a key:**
```java
int before = Math.floorMod("P1".hashCode(), 3), after = Math.floorMod("P1".hashCode(), 4);
System.out.println(before + " " + after);
```
**Answer**:
```
0 1
```

After adding a fourth partition, the same patient lands somewhere else. Old and new events of this patient are now in different partitions, and the order between them is lost.

---

**Q61 🔴: Predict the output — confirm first or process first?**
```java
static int run(boolean confirmFirst) {
    int offset = 0, processed = 0; boolean crashed = false;
    while (offset < 3) {
        if (confirmFirst) { offset++; if (offset == 2 && !crashed) { crashed = true; continue; } processed++; }       // crash between the two steps
        else { processed++; if (offset == 1 && !crashed) { crashed = true; continue; } offset++; }
    }
    return processed;
}
System.out.println(run(true) + " " + run(false));
```
**Answer**:
```
2 4
```

Three messages, one crash. Confirming first loses one (*at most once*). Processing first handles one twice (*at least once*).

---

**Q62 🟡: Predict the output — an environment variable and a child process:**
```bash
NAME=ward
sh -c 'echo "1: $NAME"'
export NAME
sh -c 'echo "2: $NAME"'
NAME=lab sh -c 'echo "3: $NAME"'
echo "4: $NAME"
```
**Answer**:
```
1: 
2: ward
3: lab
4: ward
```

Only exported variables reach a child process. The form in line 3 is valid for one command only. `docker run -e` works in the same way: it sets the variable for the process in the container.

---

**Q63 🔴: Predict the output — compensation in the right order:**
```java
var done = new ArrayDeque<String>(); var out = new StringJoiner(" ");
for (String s : List.of("room", "surgeon", "blood")) { if (s.equals("blood")) break; done.push(s); }
while (!done.isEmpty()) out.add("undo-" + done.pop());
System.out.println(out);
```
**Answer**:
```
undo-surgeon undo-room
```

A saga is undone from the last completed step to the first. The failed step itself has nothing to undo.

---

> [!TIP]
> **Day 18 Completion Checklist** ✅
> - [ ] Can explain a saga with compensation, and choreography vs orchestration
> - [ ] Know what a saga does not guarantee
> - [ ] Can explain the dual-write problem and the outbox pattern
> - [ ] Can write an idempotent consumer
> - [ ] Can explain CQRS and event sourcing, and the difference
> - [ ] Can explain topic, partition, key, offset, consumer group
> - [ ] Know the four RabbitMQ exchange types
> - [ ] Can compare Kafka and RabbitMQ
> - [ ] Know what a dead letter queue is for
> - [ ] Can explain trace ID and span ID, and the path from alert to log
> - [ ] Can explain liveness and readiness
> - [ ] Can explain image, layer, container and volume
> - [ ] Can write a multi-stage Dockerfile and explain `CMD` vs `ENTRYPOINT`
> - [ ] Can read a Compose file and a Kubernetes Deployment
> - [ ] Can explain CI, Continuous Delivery and Continuous Deployment
> - [ ] Can explain the three areas of Git
> - [ ] Can explain merge vs rebase, reset vs revert, fetch vs pull
> - [ ] Can solve a conflict and rescue a commit with the reflog
> - [ ] Can compare three branching strategies
> - [ ] Can draw the hospital architecture and describe the way of a request through it
> - [ ] Can predict the output for every question in Category F

---

**Tomorrow (Day 19)**: DSA Part 1 — time and space complexity, arrays, strings, linked lists, and stacks, with a pattern for each type of problem, plus recursion and bit manipulation 🚀
