# 📘 Day 17 — Microservices Part 1: Architecture, Communication, Resilience & Maven

**Duration**: ~5 hours
**Goal**: Decide with good reasons between a monolith and microservices, know the building blocks around them (gateway, discovery, configuration), write calls between services that survive failures, and understand Maven well enough to explain any `pom.xml`.

---

## 📑 Table of Contents

1. [Monolith and Microservices](#1-monolith-and-microservices)
   - 1.1 The Monolith · 1.2 Microservices · 1.3 Comparison · 1.4 When to Use Which
   - 1.5 How to Cut: Bounded Contexts · 1.6 One Database per Service · 1.7 Strangler Fig · 1.8 The Fallacies and CAP · 1.9 Teams
2. [Communication](#2-communication)
   - 2.1 Synchronous and Asynchronous · 2.2 REST, gRPC, Messaging · 2.3 The Price of a Chain · 2.4 Compatible Changes · 2.5 API Composition
   - 2.6 A Local Copy, Kept Fresh by Events · 2.7 What Happens When You Open an Address
3. [HTTP Clients in Spring](#3-http-clients-in-spring)
   - 3.1 Overview · 3.2 `RestTemplate` and `RestClient` · 3.3 Errors and Timeouts · 3.4 Declarative: `@HttpExchange` and Feign · 3.5 `WebClient`
   - 3.6 Interceptors · 3.7 Testing a Client · 3.8 Setting Up a Client in Boot
4. [API Gateway](#4-api-gateway)
   - 4.1 What It Does · 4.2 Spring Cloud Gateway · 4.3 A Gateway in 30 Lines · 4.4 Backend for Frontend · 4.5 Releasing Step by Step
   - 4.6 Predicates and Global Filters · 4.7 Gateway, Load Balancer, Service Mesh
5. [Service Discovery](#5-service-discovery)
   - 5.1 The Problem · 5.2 Client-Side and Server-Side · 5.3 Eureka · 5.4 Consul and Kubernetes · 5.5 What `@LoadBalanced` Does · 5.6 Stopping Without Errors
6. [Central Configuration](#6-central-configuration)
   - 6.1 Config Server · 6.2 How `@RefreshScope` Works
7. [Resilience](#7-resilience)
   - 7.1 How a Failure Spreads · 7.2 Timeout · 7.3 Retry · 7.4 Circuit Breaker · 7.5 Bulkhead
   - 7.6 Rate Limiter · 7.7 Fallback · 7.8 Resilience4j · 7.9 The Order Matters · 7.10 Deadlines · 7.11 Choosing the Numbers
8. [Load Balancing](#8-load-balancing)
   - 8.1 Strategies · 8.2 Consistent Hashing
9. [The 12-Factor App](#9-the-12-factor-app)
   - 9.1 The Factors · 9.2 One Artefact, Two Environments
10. [Maven](#10-maven)
    - 10.1 The POM · 10.2 The Lifecycle · 10.3 Scopes · 10.4 Transitive Dependencies · 10.5 Parent, BOM, `dependencyManagement`
    - 10.6 Plugins and Profiles · 10.7 Multi-Module Projects · 10.8 Versions · 10.9 Maven and Gradle · 10.10 Typical Errors
11. [Workshop: Cutting the Hospital Monolith](#11-workshop-cutting-the-hospital-monolith)
12. [Practice — Solved](#12-practice--solved)
13. [Common Mistakes & Anti-Patterns (10)](#13-common-mistakes--anti-patterns)
14. [Interview Questions & Answers (60+)](#14-interview-questions--answers)

> [!NOTE]
> The Java examples (HTTP clients, a small gateway, registry, circuit breaker, load balancer) and all Maven commands were really run, with **Java 21, Spring 6.1 and Maven 3.9**. The patterns are written in plain Java on purpose, so that you see how they work inside. The configuration for **Spring Cloud and Resilience4j is shown for reference and was not run here**. It refers to Spring Cloud 2023.0 (for Boot 3.2 and 3.3) and Resilience4j 2.

---

## 1. Monolith and Microservices

### 1.1 The Monolith

> **Monolith**: the whole application is built, deployed and scaled as **one unit**.

```
 ┌──────────────────── hospital.jar ───────────────────┐
 │  Patients │ Admissions │ Discharge │ Billing │ Lab   │
 │  ───────────────── one process ───────────────────  │
 └───────────────────────┬─────────────────────────────┘
                         ▼
                   ONE database
```

A monolith is not automatically bad code. A **"big ball of mud"** is bad code, and it can be a monolith or fifty services.

### 1.2 Microservices

> **Microservices**: an application made of small services. Each is responsible for one business area, has its **own data**, and can be **deployed independently**.

```
            ┌──────────┐
 Client ───►│ Gateway  │
            └────┬─────┘
       ┌─────────┼───────────┬────────────┐
       ▼         ▼           ▼            ▼
  ┌─────────┐ ┌──────────┐ ┌─────────┐ ┌─────────┐
  │Patient  │ │Admission │ │Billing  │ │  Lab    │
  └────┬────┘ └────┬─────┘ └────┬────┘ └────┬────┘
       ▼           ▼            ▼           ▼
     [DB]        [DB]         [DB]        [DB]
              └────── events (Kafka, RabbitMQ) ─────┘
```

**Principles**: single responsibility, high cohesion inside, loose coupling outside, own data, independent deployment, design for failure, automation, decentralised decisions.

### 1.3 Comparison

| | Monolith | Microservices |
|---|---|---|
| Development at the start | ✅ Fast, one project | ❌ Much infrastructure first |
| Call between modules | A method call: nanoseconds, never "unreachable" | Network: milliseconds, may fail |
| Transactions | ✅ One `@Transactional` | ❌ Saga, eventual consistency (Day 18) |
| Deployment | Everything together | ✅ Each on its own |
| Scaling | The whole application | ✅ Only the service that needs it |
| A memory leak in one part | Takes everything down | Takes one service down, if the others are prepared |
| Technology | One stack | Each team can choose |
| Finding errors | One log, one debugger | Needs tracing and central logs |
| Refactoring across borders | ✅ The IDE does it | ❌ Versions, contracts, coordination |
| Teams | They get in each other's way when many work on it | ✅ Work independently |
| Operation | One application | Dozens: needs CI/CD, containers, monitoring |

### 1.4 When to Use Which

**Start with a monolith** if the team is small (up to about ten people), the business area is new, and nobody knows yet where the borders are. A wrong border between two services is much more expensive than a wrong package.

**Microservices pay off** when several teams block each other during releases, when parts have very different load, or when parts have very different requirements for availability or security.

**The way in between: the modular monolith.** One deployment, but strict modules with clear interfaces, for example with Spring Modulith or separate Maven modules (section 10.7). If a module has to become a service later, the border already exists.

> The most honest sentence for an interview: *"Microservices solve an organisational problem, and you pay for it with technical complexity."*

**The distributed monolith** is the worst of both worlds: many services that must be deployed together, share one database, and call each other in long chains.

### 1.5 How to Cut: Bounded Contexts

Domain-Driven Design (DDD) gives the most useful tool, the **bounded context**: an area in which a word has exactly one meaning.

```
 "Patient" means …
 ┌─ Registration ──┐   ┌─ Ward ────────────┐   ┌─ Billing ─────────┐
 │ name, address,  │   │ bed, vital signs, │   │ insurance number, │
 │ phone, ID card  │   │ allergies, doctor │   │ invoices, address │
 └─────────────────┘   └───────────────────┘   └───────────────────┘
        three models, connected only by the patient ID
```

One huge `Patient` class with 120 fields for everybody is the sign that contexts were mixed.

| Good cut | Bad cut |
|---|---|
| By business capability: Admission, Billing, Lab | By technical layer: UI service, logic service, database service |
| A new requirement usually changes **one** service | Each requirement changes three |
| Services talk about IDs and events | Services exchange complete entities |

**Other DDD words you should recognise**: *Ubiquitous language* (developers and experts use the same words), *Aggregate* (objects that are changed together in one transaction, with one root), *Entity* and *Value Object*, *Domain Event* ("PatientDischarged"), *Anti-Corruption Layer* (a translator between your model and an old system).

### 1.6 One Database per Service

**The rule**: no service reads the tables of another one. Otherwise every change of a table is a change of a public interface that nobody knows about.

| You need | Instead of a JOIN across services |
|---|---|
| Data of another service for one page | Ask its API and combine the results (**API composition**) |
| The same data very often | Keep a **local copy** and update it through events |
| Reports over everything | Load everything into a data warehouse |
| One transaction over two services | Saga (Day 18) |

The price is duplicated data and **eventual consistency**: for a short time, billing may show the old address.

"Own database" can also mean an own schema on the same server, as long as nobody crosses the border.

### 1.7 Strangler Fig

**How do you turn a monolith into services without a big bang?** The name comes from a plant that grows around a tree until it replaces the tree.

```
 1.  Client ──► Proxy ──► Monolith [Patients, Admission, Billing]

 2.  Client ──► Proxy ──┬─/billing──► Billing service [own DB]
                        └─ rest ────► Monolith [Patients, Admission, (Billing off)]

 3.  Client ──► Proxy ──┬─/billing────► Billing
                        ├─/admissions─► Admission
                        └─ rest ──────► Monolith [Patients]   … until nothing is left
```

**Steps for each piece:**

1. Put a proxy or gateway in front that initially forwards everything.
2. Choose a piece with clear borders and few dependencies. Not the most important one first.
3. Build the new service and move the data: copy, then keep in sync, then switch.
4. Send a small part of the traffic to it, compare, increase. You can go back at any time.
5. **Delete the old code.** This step is often forgotten, and then you maintain both.

> [!TIP]
> **From Your Project**: You worked on Java modules in Healthcare and on SQL procedures in Supply Chain. A strong answer to "Would you split your application?" is concrete: name one module that is a good candidate (few tables, clear interface, for example the digital signature), name one that is not, and give the reason.

### 1.8 The Fallacies and CAP

**The fallacies of distributed computing** are assumptions that every developer makes once, and that are all wrong:

| Assumption | Reality | So you need |
|---|---|---|
| The network is reliable | Packets get lost, connections break | Timeout, retry |
| Latency is zero | Every call costs milliseconds | Fewer and larger calls |
| Bandwidth is infinite | Large answers block | Paging, projections |
| The network is secure | Somebody is listening | TLS, tokens, also inside |
| The topology does not change | Instances come and go | Discovery |
| There is one administrator | Many teams, many rules | Contracts |
| Transport costs nothing | Converting to JSON costs CPU | Measure |
| The network is homogeneous | Different protocols and versions | Standards |

**CAP theorem**: if the network between two nodes is interrupted (**P**artition), a distributed system must choose: either all see the same data (**C**onsistency) and some requests are refused, or every request is answered (**A**vailability), perhaps with old data.

- P cannot be "chosen away", because networks fail. The real choice is **CP or AP**, and only during the interruption.
- CP: etcd, ZooKeeper, Consul. AP: Eureka, Cassandra (configurable).
- The question to ask in a project: "Is an old value better than no value here?" For a list of wards yes; for the balance of an account or a dose of medicine, no.

### 1.9 Teams

> **Conway's Law**: organisations build systems that look like their communication structure.

If there is a UI team, a backend team and a database team, you get three layers, and every feature needs all three teams. For microservices, a team should own a service **completely**: code, database, operation. "*You build it, you run it.*"

A rough rule: one team can look after a handful of services, but one service never belongs to two teams. If five developers have to look after thirty services, the cut is too fine (*nanoservices*).

---

## 2. Communication

### 2.1 Synchronous and Asynchronous

```
 SYNCHRONOUS                                ASYNCHRONOUS
 A ──request──► B                           A ──message──► [ queue ] ──► B
 A   waits …                                A   continues at once
 A ◄─response── B                                            B works when it can

 B is down → A has a problem                B is down → the message waits
```

| | Synchronous | Asynchronous |
|---|---|---|
| Use when | The caller needs the answer **now** | "Tell the others that this happened" |
| Coupling in time | Both must be running | No |
| Load peaks | Hit B directly | The queue absorbs them |
| Finding errors | Simple | Harder: messages twice, wrong order, delay |
| Example | "Is this bed free?" | "Patient was discharged": billing, cleaning and statistics react |

### 2.2 REST, gRPC, Messaging

| | REST | gRPC | Messaging |
|---|---|---|---|
| Format | JSON, readable | Protocol Buffers, binary | Any |
| Transport | HTTP/1.1 or 2 | HTTP/2 | Own protocol of the broker |
| Contract | OpenAPI, optional | `.proto` file, mandatory; code is generated | Schema (Avro, JSON Schema) |
| Speed | Good | Better: smaller, one connection, streaming | High throughput |
| Browser | ✅ | Only through a proxy | ❌ |
| Use | Public APIs, most cases | Many small calls between internal services | Events |

What a gRPC contract looks like:

```protobuf
syntax = "proto3";
service PatientService {
  rpc GetPatient (PatientRequest) returns (Patient);
  rpc WatchVitals (PatientRequest) returns (stream Vital);     // the server sends values continuously
}
message PatientRequest { int64 id = 1; }                       // the numbers identify the fields; never reuse them
message Patient { int64 id = 1; string name = 2; }
```

### 2.3 The Price of a Chain

If A calls B and B calls C, all of them must be available, and all times add up:

```java
System.out.println("availability of a chain, if each service has 99.9 %:");
for (int n : new int[]{1, 5, 10, 30}) {
    double a = Math.pow(0.999, n);
    System.out.printf("  %2d services: %.2f %%  → %.1f hours down per year%n", n, a * 100, (1 - a) * 365 * 24);
}
System.out.println("chance that at least one of n parallel calls is one of the slowest 1 %:");
for (int n : new int[]{1, 10, 100}) System.out.printf("  %3d calls: %.0f %%%n", n, (1 - Math.pow(0.99, n)) * 100);
```
**Output**:
```
availability of a chain, if each service has 99.9 %:
   1 services: 99.90 %  → 8.8 hours down per year
   5 services: 99.50 %  → 43.7 hours down per year
  10 services: 99.00 %  → 87.2 hours down per year
  30 services: 97.04 %  → 259.0 hours down per year
chance that at least one of n parallel calls is one of the slowest 1 %:
    1 calls: 1 %
   10 calls: 10 %
  100 calls: 63 %
```

Rules that follow from this:

- Keep chains short, at most two or three synchronous hops.
- Call independent services **in parallel**, not one after the other.
- Prefer events where the caller does not need an answer.
- Never call a service in a loop, once for each element. That is N+1 over the network. Offer a request for many IDs: `GET /patients?ids=1,2,3`.

```java
String url = Mini.start(Map.of(
    "/patient", () -> { Mini.sleep(200); return "200 \"Asha\""; },
    "/bed",     () -> { Mini.sleep(200); return "200 \"ICU-4\""; },
    "/lab",     () -> { Mini.sleep(200); return "200 \"HB 14\""; }));
var client = RestClient.create(url);
Function<String, String> get = path -> client.get().uri(path).retrieve().body(String.class);
get.apply("/patient");                                                                   // warm up

long t = System.nanoTime();
for (String p : List.of("/patient", "/bed", "/lab")) get.apply(p);
System.out.println("one after the other: about " + Math.round((System.nanoTime() - t) / 1e8) * 100 + " ms");

t = System.nanoTime();
try (var pool = Executors.newVirtualThreadPerTaskExecutor()) {
    var all = Stream.of("/patient", "/bed", "/lab").map(p -> CompletableFuture.supplyAsync(() -> get.apply(p), pool)).toList();
    System.out.println(all.stream().map(CompletableFuture::join).toList());
}
System.out.println("in parallel:         about " + Math.round((System.nanoTime() - t) / 1e8) * 100 + " ms");
```
**Output**:
```
one after the other: about 600 ms
["Asha", "ICU-4", "HB 14"]
in parallel:         about 200 ms
```

### 2.4 Compatible Changes

Services are deployed independently, so for some time old and new versions run at the same time.

| Change | Compatible? |
|---|---|
| Add an optional field to a response | ✅ If clients ignore unknown fields (Boot configures Jackson that way) |
| Add an optional request field with a default | ✅ |
| Remove or rename a field | ❌ |
| Add a new value to an enum | ❌ Often forgotten: old clients cannot read it |
| Make a field mandatory | ❌ |

**Expand and contract**: add the new field → all clients switch → remove the old field. Three releases instead of one, but nothing breaks.

**Consumer-driven contract tests** (Spring Cloud Contract, Pact): the client writes down what it needs. The build of the provider fails if a change breaks this expectation.

### 2.5 API Composition

A page needs data from three services. One service collects them **in parallel** and decides what is mandatory and what is optional:

```java
record PatientView(String patient, String bed, String lab) {}

String url = Mini.start(Map.of(
    "/patients/7", () -> "200 Asha",
    "/beds/7",     () -> "200 ICU-4",
    "/labs/7",     () -> { Mini.sleep(5000); return "200 HB 14"; }));                          // the lab is slow today
var client = RestClient.create(url);

try (var pool = Executors.newVirtualThreadPerTaskExecutor()) {
    Function<String, CompletableFuture<String>> load = path -> CompletableFuture.supplyAsync(() -> client.get().uri(path).retrieve().body(String.class), pool);
    var patient = load.apply("/patients/7");                                                    // mandatory: an error is an error
    var bed     = load.apply("/beds/7").exceptionally(e -> "unknown");                          // optional
    var lab     = load.apply("/labs/7").completeOnTimeout("not available at the moment", 300, TimeUnit.MILLISECONDS);   // optional, and I do not wait
    System.out.println(new PatientView(patient.join(), bed.join(), lab.join()));
    pool.shutdownNow();
}
```
**Output**:
```
PatientView[patient=Asha, bed=ICU-4, lab=not available at the moment]
```

The page appears after 300 ms, with a clear note instead of the laboratory values. Without these two lines, the slowest service would decide about the whole page.

### 2.6 A Local Copy, Kept Fresh by Events

The billing service needs the patient's name on every invoice. Instead of asking the patient service thousands of times, it keeps the few fields that it needs:

```java
record PatientChanged(long id, String name, long version) {}                          // the event: small, with a version

class BillingNames {
    private record Copy(String name, long version) {}
    private final Map<Long, Copy> names = new ConcurrentHashMap<>();                   // in reality: an own table
    void on(PatientChanged e) {
        names.merge(e.id(), new Copy(e.name(), e.version()), (old, neu) -> neu.version() > old.version() ? neu : old);      // ignore old events
    }
    String nameOf(long id) { var c = names.get(id); return c == null ? "patient " + id : c.name(); }
}
var billing = new BillingNames();
billing.on(new PatientChanged(7, "Asha", 1));
billing.on(new PatientChanged(7, "Asha Rao", 3));
billing.on(new PatientChanged(7, "Asha R.", 2));                                       // arrives too late
System.out.println(billing.nameOf(7) + ", " + billing.nameOf(8));
```
**Output**:
```
Asha Rao, patient 8
```

| 👍 | 👎 |
|---|---|
| Works even if the patient service is down | The name may be a few seconds old |
| No network call | Data exists twice |
| | Needs a first load and a plan for lost events |

The patient service stays the **only owner**. The copy is never changed by billing itself.

### 2.7 What Happens When You Open an Address

*"You type `https://hospital.example/patients` and press Enter. What happens?"* This is one of the most popular opening questions, because each candidate can go as deep as they are able to.

```
 Browser                                                                        Server
   │ 1 DNS:  hospital.example?  ──► resolver ──► 203.0.113.10
   │ 2 TCP:  SYN ─────────────────────────────────────────────────────────────►  │
   │         ◄───────────────────────────────────────────────────────── SYN-ACK  │
   │         ACK ─────────────────────────────────────────────────────────────►  │   connection is open
   │ 3 TLS:  which methods? certificate, common key ◄─────────────────────────►  │   from here on encrypted
   │ 4 HTTP: GET /patients ───────────────────────────────────────────────────►  │ 5 load balancer → Tomcat
   │         ◄──────────────────────────────────────────────── 200 OK + content  │   → filter → controller → database
   │ 6 Browser shows the page and requests CSS, JavaScript and images
```

**Say it like this** (about 60 seconds):

> "First the browser needs the IP address. It looks in its cache, then asks the DNS server. Then it opens a TCP connection to port 443, in three steps: SYN, SYN-ACK, ACK. With HTTPS, TLS follows: the server shows its certificate, the browser checks it, and both agree on a key. Only now does the HTTP request go out. On the server side, it usually meets a load balancer first, then our application: filter, controller, service, database. The response comes back with a status code, and the browser loads what else belongs to the page. The connection stays open for further requests."

**HTTP is only text on a TCP connection.** This program speaks it by hand, without an HTTP client:

```java
var server = HttpServer.create(new InetSocketAddress("127.0.0.1", 0), 0);
server.createContext("/patients", x -> {
    byte[] b = "[\"Asha\"]".getBytes();
    x.getResponseHeaders().add("Content-Type", "application/json");
    x.sendResponseHeaders(200, b.length);
    x.getResponseBody().write(b);
    x.close();
});
server.start();
try (var socket = new Socket("127.0.0.1", server.getAddress().getPort())) {              // the TCP connection
    socket.getOutputStream().write("GET /patients HTTP/1.1\r\nHost: hospital.example\r\nConnection: close\r\n\r\n".getBytes());
    for (String line : new String(socket.getInputStream().readAllBytes(), StandardCharsets.UTF_8).split("\r\n"))
        if (!line.startsWith("Date")) System.out.println(line);
}
server.stop(0);
```
**Output**:
```
HTTP/1.1 200 OK
Content-type: application/json
Content-length: 8

["Asha"]
```

The empty line separates the headers from the body.

**The terms in one table**

| Term | Meaning | Remember |
|---|---|---|
| IP address / port | Which computer / which program on it | 80 HTTP, 443 HTTPS, 1433 SQL Server, 3306 MySQL, 8080 Tomcat by default |
| DNS | Name → address | The answer is stored for some time (TTL), so a change is not visible everywhere at once |
| TCP | Connection; everything arrives, in the right order | HTTP/1.1, HTTP/2, databases |
| UDP | Packets without a connection; fast, may get lost | DNS, video calls, basis of HTTP/3 |
| TLS | Encryption + proof of who the server is | The S in HTTPS; SSL is the old name |
| Certificate | Public key + name, signed by a trusted authority | Expires: a frequent reason for sudden failures |
| Keep-alive | Use one connection for several requests | Opening costs several round trips, hence connection pools |
| Proxy / reverse proxy | Stands in front of the clients / in front of the servers | Nginx, API gateway |

| | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|
| Based on | TCP | TCP | QUIC over UDP |
| Requests at the same time | One after another per connection | Many on one connection | Many, and a lost packet only stops its own stream |
| Format | Text | Binary | Binary |

**Reading errors correctly** – very useful in everyday work:

```java
String[] targets = {"127.0.0.1:1", "does-not-exist.invalid:80"};
for (String t : targets) {
    String[] p = t.split(":");
    try (var s = new Socket()) {
        s.connect(new InetSocketAddress(InetAddress.getByName(p[0]), Integer.parseInt(p[1])), 1000);
        System.out.println(t + " ok");
    }
    catch (IOException e) { System.out.println(t + " → " + e.getClass().getSimpleName()); }
}
```
**Output**:
```
127.0.0.1:1 → ConnectException
does-not-exist.invalid:80 → UnknownHostException
```

| Exception | Step | Check |
|---|---|---|
| `UnknownHostException` | DNS | Name wrong? DNS or VPN? |
| `ConnectException: Connection refused` | TCP | The computer is there, but nobody is listening on the port. Is the service running? |
| `SocketTimeoutException: Connect timed out` | TCP | Firewall, wrong address |
| `SSLHandshakeException` | TLS | Certificate expired or unknown |
| `SocketTimeoutException: Read timed out` | HTTP | Connected, but the answer takes too long |
| 502 / 503 / 504 | Behind the proxy | Bad answer / no instance / too slow |

> **Interviewer**: The application cannot reach the database. How do you proceed?
>
> **You**: Along these steps. Is the name resolved? Is the port reachable from **this** server? If so, the network is fine, and I look at the login, the certificate and the connection pool. The exception usually already tells me at which step it stopped.

---

## 3. HTTP Clients in Spring

### 3.1 Overview

| Client | Style | Blocking? | State |
|---|---|---|---|
| `RestTemplate` | Classic methods `getForObject`, `exchange` | Yes | Maintained, no new features. Newer Spring versions steer you to `RestClient` |
| **`RestClient`** | Fluent | Yes | **Since Spring 6.1, the recommendation** for normal applications |
| `WebClient` | Fluent, reactive | No | For reactive applications and streaming; needs WebFlux |
| **`@HttpExchange`** | An interface, Spring implements it | Depends on the client below | Since Spring 6, part of the framework |
| OpenFeign (`@FeignClient`) | An interface | Yes | Spring Cloud; feature-complete, `@HttpExchange` is the successor |

### 3.2 `RestTemplate` and `RestClient`

```java
record Patient(Long id, String name) {}

String url = Mini.start(Map.of("/patients/7", () -> "200 {\"id\":7,\"name\":\"Asha\",\"unknownField\":true}", "/patients", () -> "201 {\"id\":8,\"name\":\"Ravi\"}"));

RestTemplate old = new RestTemplate();
System.out.println("RestTemplate: " + old.getForObject(url + "/patients/{id}", Patient.class, 7));

RestClient client = RestClient.builder().baseUrl(url).defaultHeader("X-Client", "ward-app").build();
System.out.println("RestClient:   " + client.get().uri("/patients/{id}", 7).retrieve().body(Patient.class));

ResponseEntity<Patient> created = client.post().uri("/patients").contentType(MediaType.APPLICATION_JSON).body(new Patient(null, "Ravi")).retrieve().toEntity(Patient.class);
System.out.println("POST:         " + created.getStatusCode() + " " + created.getBody());
```
**Output**:
```
RestTemplate: Patient[id=7, name=Asha]
RestClient:   Patient[id=7, name=Asha]
POST:         201 CREATED Patient[id=8, name=Ravi]
```

In a Boot application, inject the prepared `RestClient.Builder` or `RestTemplateBuilder`. They bring the configured Jackson, metrics and tracing. A client created with `new` or `create()` does not have them.

For a generic type, use `body(new ParameterizedTypeReference<List<Patient>>() {})`, because `List<Patient>.class` does not exist (type erasure, Day 3).

### 3.3 Errors and Timeouts

```java
class PatientNotFound extends RuntimeException { PatientNotFound(String m) { super(m); } }

String url = Mini.start(Map.of(
    "/broken", () -> "500 {\"title\":\"database is down\"}",
    "/slow",   () -> { Mini.sleep(3000); return "200 \"late\""; }));

var factory = new JdkClientHttpRequestFactory(HttpClient.newBuilder().connectTimeout(Duration.ofSeconds(1)).build());      // 1. time to connect
factory.setReadTimeout(Duration.ofMillis(300));                                                                          // 2. time to answer
RestClient client = RestClient.builder().baseUrl(url).requestFactory(factory)
    .defaultStatusHandler(s -> s.value() == 404, (req, res) -> { throw new PatientNotFound(req.getURI().getPath()); })      // your own exception
    .build();

for (String path : List.of("/patients/99", "/broken", "/slow"))
    try { client.get().uri(path).retrieve().body(String.class); }
    catch (Exception e) { System.out.println(path + " → " + e.getClass().getSimpleName() + ": " + e.getMessage().replaceAll("\\d+\\.\\d+\\.\\d+\\.\\d+:\\d+", "host").replaceAll("(?s)(I/O error).*", "$1 …")); }
try { RestClient.create("http://127.0.0.1:1").get().uri("/").retrieve().body(String.class); }
catch (ResourceAccessException e) { System.out.println("server not there → ResourceAccessException"); }
```
**Output**:
```
/patients/99 → PatientNotFound: /patients/99
/broken → InternalServerError: 500 Internal Server Error: "{"title":"database is down"}"
/slow → ResourceAccessException: I/O error …
server not there → ResourceAccessException
```

| Exception | Meaning | Try again? |
|---|---|---|
| `HttpClientErrorException` (4xx) | **My** request is wrong | ❌ It will be wrong again (except 429) |
| `HttpServerErrorException` (5xx) | The other side has a problem | ✅ If idempotent |
| `ResourceAccessException` | No connection, or timeout | ✅ If idempotent; the request **may have been executed** |

> The default read timeout of most clients is **endless**. The first thing to do with any client is to set both timeouts.

### 3.4 Declarative: `@HttpExchange` and Feign

You describe the remote API as an interface:

```java
record Patient(Long id, String name) {}

@HttpExchange("/patients")
interface PatientApi {
    @GetExchange("/{id}") Patient byId(@PathVariable("id") Long id);
    @PostExchange         Patient create(@RequestBody Patient p);
}

String url = Mini.start(Map.of("/patients/7", () -> "200 {\"id\":7,\"name\":\"Asha\"}", "/patients", () -> "201 {\"id\":8,\"name\":\"Ravi\"}"));

PatientApi api = HttpServiceProxyFactory.builderFor(RestClientAdapter.create(RestClient.create(url))).build().createClient(PatientApi.class);     // a @Bean in a real project
System.out.println(api.byId(7L));
System.out.println(api.create(new Patient(null, "Ravi")));
```
**Output**:
```
Patient[id=7, name=Asha]
Patient[id=8, name=Ravi]
```

The same with **OpenFeign** (Spring Cloud), which you will meet in many existing projects:

```java
@FeignClient(name = "patient-service", fallback = PatientFallback.class)     // the name is looked up in the service registry
interface PatientClient {
    @GetMapping("/patients/{id}") PatientDto byId(@PathVariable("id") Long id);
}
// + @EnableFeignClients on the application class
```

It looks like a local call, and that is also its danger. It is still a network call that can be slow or fail.

### 3.5 `WebClient`

```java
Mono<Patient> p = webClient.get().uri("/patients/{id}", 7).retrieve().bodyToMono(Patient.class);
Mono<Bed>     b = webClient.get().uri("/beds/{id}", 4).retrieve().bodyToMono(Bed.class);
Mono<View> view = Mono.zip(p, b, View::new).timeout(Duration.ofSeconds(1));      // nothing has happened yet: it starts on subscribe
```

A few threads can wait for thousands of answers. This is worth it for gateways and streaming. For normal applications, **virtual threads** (Java 21, Day 6) reach a similar effect with simple, blocking code. Calling `.block()` on every request gives you the disadvantages of both.

### 3.6 Interceptors

Something that every outgoing call needs, for example the request ID and the token, belongs in an interceptor and not in each method:

```java
class ContextInterceptor implements ClientHttpRequestInterceptor {
    static final ThreadLocal<String> requestId = new ThreadLocal<>();                    // in a real project: from the MDC (Day 16)
    @Override public ClientHttpResponse intercept(HttpRequest req, byte[] body, ClientHttpRequestExecution next) throws IOException {
        req.getHeaders().set("X-Request-Id", requestId.get());
        long t = System.nanoTime();
        ClientHttpResponse res = next.execute(req, body);
        System.out.println(req.getMethod() + " " + req.getURI().getPath() + " → " + res.getStatusCode().value() + " [" + requestId.get() + "] in " + ((System.nanoTime() - t) / 1_000_000 < 2000 ? "time" : "too long"));
        return res;
    }
}
String url = Mini.start(Map.of("/patients/7", () -> "200 {}"));
RestClient client = RestClient.builder().baseUrl(url).requestInterceptor(new ContextInterceptor()).build();
ContextInterceptor.requestId.set("a1b2");
client.get().uri("/patients/7").retrieve().toBodilessEntity();
```
**Output**:
```
GET /patients/7 → 200 [a1b2] in time
```

Micrometer Tracing does this automatically with the header `traceparent` (Day 18).

### 3.7 Testing a Client

`MockRestServiceServer` replaces the network. The test checks both directions: what your code **sends** and how it **reacts**:

```java
record Patient(Long id, String name) {}
class PatientClient {
    private final RestClient http;
    PatientClient(RestClient.Builder b) { http = b.baseUrl("http://patient-service").build(); }
    Optional<Patient> find(long id) {
        try { return Optional.ofNullable(http.get().uri("/patients/{id}", id).retrieve().body(Patient.class)); }
        catch (HttpClientErrorException.NotFound e) { return Optional.empty(); }          // 404 is an answer, not an error
    }
}
class PatientClientTest {
    RestClient.Builder builder = RestClient.builder();
    MockRestServiceServer server = MockRestServiceServer.bindTo(builder).build();
    PatientClient client = new PatientClient(builder);

    @org.junit.jupiter.api.Test void found() {
        server.expect(requestTo("http://patient-service/patients/7")).andRespond(withSuccess("{\"id\":7,\"name\":\"Asha\"}", MediaType.APPLICATION_JSON));
        org.junit.jupiter.api.Assertions.assertEquals("Asha", client.find(7).orElseThrow().name());
        server.verify();
    }
    @org.junit.jupiter.api.Test void notFound() {
        server.expect(requestTo("http://patient-service/patients/99")).andRespond(withResourceNotFound());
        org.junit.jupiter.api.Assertions.assertTrue(client.find(99).isEmpty());
    }
    @org.junit.jupiter.api.Test void serverError() {
        server.expect(requestTo("http://patient-service/patients/7")).andRespond(withServerError());
        org.junit.jupiter.api.Assertions.assertThrows(HttpServerErrorException.class, () -> client.find(7));
    }
}
```
**Output**:
```
PatientClientTest
  ✔ serverError()
  ✔ found()
  ✔ notFound()
3 passed, 0 failed
```

`@RestClientTest` prepares the same thing in a Boot application. For real HTTP, including delays and broken connections, use **WireMock**.

### 3.8 Setting Up a Client in Boot

One configured client bean for each remote service, with timeouts, base URL and error handling in one place:

```java
@SpringBootApplication class WardApp {
    @Bean RestClient patientRestClient(RestClient.Builder builder, @Value("${clients.patient.url}") String url, @Value("${clients.patient.read-timeout}") Duration timeout) {
        var factory = new JdkClientHttpRequestFactory(HttpClient.newBuilder().connectTimeout(Duration.ofSeconds(1)).build());
        factory.setReadTimeout(timeout);
        return builder.baseUrl(url).requestFactory(factory)
            .defaultStatusHandler(HttpStatusCode::isError, (req, res) -> {                            // the service answers with Problem Details (Day 14)
                var p = new com.fasterxml.jackson.databind.ObjectMapper().readTree(res.getBody());
                throw new RemoteException(res.getStatusCode().value(), p.path("title").asText());
            }).build();
    }
}
class RemoteException extends RuntimeException { final int status; RemoteException(int s, String title) { super(s + " " + title); status = s; } }

String url = Mini.start(Map.of("/patients/7", () -> "409 {\"title\":\"Patient is already discharged\",\"status\":409}"));
var ctx = new SpringApplicationBuilder(WardApp.class).web(WebApplicationType.NONE).bannerMode(Banner.Mode.OFF).run("--clients.patient.url=" + url, "--clients.patient.read-timeout=800ms");
try { ctx.getBean(RestClient.class).get().uri("/patients/7").retrieve().body(String.class); }
catch (RemoteException e) { System.out.println("the message of the other service: " + e.getMessage()); }
```
**Output**:
```
the message of the other service: 409 Patient is already discharged
```

| Point | Recommendation |
|---|---|
| Number of clients | One per remote service, created once. A new client for each call also opens a new connection each time |
| Connection pool | The JDK client and Apache HttpClient reuse connections; `SimpleClientHttpRequestFactory` only in a limited way |
| Error text | Pass on what helps the user, not the internal message of another system |
| Logging | Method, path, status, duration. No bodies with patient data |

---

## 4. API Gateway

### 4.1 What It Does

> One entrance for all clients. They know one address and not twenty services.

| Task | Example |
|---|---|
| **Routing** | `/api/patients/**` → patient service |
| Authentication | Check the JWT once at the entrance |
| Rate limiting | 100 requests per minute for each client |
| Load balancing | Spread over the instances |
| Resilience | Timeout and circuit breaker for each route |
| Transformation | Add or remove headers, change paths |
| Cross-cutting | CORS, correlation ID, access log, TLS |

**What does not belong there**: business logic. Otherwise the gateway becomes a new monolith that all teams have to change.

**Dangers**: a single point of failure (run several instances) and one more hop.

**Should the services still check the token?** Yes. The gateway protects the entrance, but the services should not trust everything that comes from inside (*zero trust*). They check the signature and the permissions for their own data.

### 4.2 Spring Cloud Gateway

Three terms: a **route** (where to), **predicates** (when does it apply), and **filters** (what is changed).

```yaml
spring:
  cloud:
    gateway:                                    # Spring Cloud 2025: spring.cloud.gateway.server.webflux
      routes:
        - id: patients
          uri: lb://patient-service             # lb = look it up in the registry and balance the load
          predicates:
            - Path=/api/patients/**
            - Method=GET,POST
          filters:
            - StripPrefix=1                     # /api/patients/7 → /patients/7
            - AddRequestHeader=X-Gateway, true
            - name: CircuitBreaker
              args: { name: patients, fallbackUri: "forward:/fallback/patients" }
            - name: Retry
              args: { retries: 2, methods: GET }
            - name: RequestRateLimiter          # token bucket in Redis
              args: { redis-rate-limiter.replenishRate: 10, redis-rate-limiter.burstCapacity: 20 }
```

- **Predicates**: `Path`, `Method`, `Header`, `Host`, `Query`, `After`, `Weight` (for a step-by-step switch to a new version).
- A **`GlobalFilter`** applies to all routes. That is the place for the correlation ID and the token check.
- It is based on **WebFlux and Netty** and is not blocking. Do not put `spring-boot-starter-web` next to it. Since Spring Cloud 2023, there is also a variant for Spring MVC.
- **Netflix Zuul** was the predecessor. Zuul 1 worked with one thread per request. Spring Cloud no longer supports it.
- Alternatives without Java: Kong, NGINX, Envoy, AWS API Gateway, Azure API Management, Kubernetes Ingress.

### 4.3 A Gateway in 30 Lines

What happens inside? Match the path, change the request, forward it, return the answer:

```java
record Route(String prefix, String target) {}

@RestController class MiniGateway {
    private final List<Route> routes = List.of(new Route("/api/patients", TARGET), new Route("/api/down", "http://127.0.0.1:1"));
    static final String TARGET = start();
    private final RestClient http = RestClient.create();

    @RequestMapping("/api/**") ResponseEntity<String> forward(HttpServletRequest req) {
        if (req.getHeader("Authorization") == null) return ResponseEntity.status(401).body("no token");                  // 1. a check for all services
        String path = req.getRequestURI();
        var route = routes.stream().filter(r -> path.startsWith(r.prefix())).findFirst();                                // 2. predicate
        if (route.isEmpty()) return ResponseEntity.status(404).body("no route");
        try {
            return http.method(HttpMethod.valueOf(req.getMethod())).uri(route.get().target() + path.substring("/api".length()))   // 3. StripPrefix
                .header("X-Request-Id", "r-1")                                                                           // 4. add a header
                .exchange((q, res) -> ResponseEntity.status(res.getStatusCode()).body(new String(res.getBody().readAllBytes())));     // 5. pass the answer on
        } catch (ResourceAccessException e) { return ResponseEntity.status(503).body("service not available"); }          // 6. fallback
    }
    static String start() { try { return Mini.start(Map.of("/patients/7", () -> "200 {\"id\":7,\"name\":\"Asha\"}")); } catch (Exception e) { throw new IllegalStateException(e); } }
}
```
**Requests and responses**:
```http
GET /api/patients/7
→ 401 Unauthorized   text/plain;charset=UTF-8
no token

GET /api/patients/7
Authorization: Bearer x
→ 200 OK   text/plain;charset=UTF-8
{"id":7,"name":"Asha"}

GET /api/patients/99
Authorization: Bearer x
→ 404 Not Found   text/plain;charset=UTF-8
{"title":"Not Found"}

GET /api/unknown
Authorization: Bearer x
→ 404 Not Found   text/plain;charset=UTF-8
no route

GET /api/down/1
Authorization: Bearer x
→ 503 Service Unavailable   text/plain;charset=UTF-8
service not available
```

(`TARGET` is a small test server that plays the patient service.)

### 4.4 Backend for Frontend

```
 Web browser ──► BFF web    ──┐
                              ├──► Patient, Admission, Billing …
 Mobile app  ──► BFF mobile ──┘
```

The mobile app needs little data in one call. The web page needs much more. Instead of one gateway with compromises, each kind of client gets its own small backend. It belongs to the team that builds the client. A second advantage is security: the BFF keeps the tokens on the server, and the browser only has a session cookie (Day 16).

### 4.5 Releasing Step by Step

Because all traffic passes through the gateway, it is the right place to switch between versions:

| Strategy | How | Going back |
|---|---|---|
| **Rolling update** | Replace the instances one after the other | Slowly, the same way |
| **Blue–green** | Two complete environments; the gateway switches from blue to green | Immediately |
| **Canary** | 5 % of the requests go to the new version, then 20 %, 50 %, 100 % | Immediately, and only few users noticed it |
| **Feature flag** | The code is there, but switched off | Immediately, without a deployment |
| **Shadow traffic** | The new version gets a copy of the requests, its answers are only compared | Not needed, users never see it |

```yaml
routes:
  - id: billing-old
    uri: lb://billing-v1
    predicates: [ Path=/billing/**, "Weight=billing, 95" ]
  - id: billing-new
    uri: lb://billing-v2
    predicates: [ Path=/billing/**, "Weight=billing, 5" ]
```

All of them have one condition: the **database** must fit the old and the new version at the same time. So a column is never renamed in one step (expand and contract, section 2.4).

### 4.6 Predicates and Global Filters

Spring Cloud Gateway uses the same path patterns as Spring MVC. You can test them without a gateway:

```java
var parser = new PathPatternParser();
for (String[] c : new String[][]{{"/patients/*", "/patients/7"}, {"/patients/*", "/patients/7/labs"}, {"/patients/**", "/patients/7/labs"}, {"/patients/**", "/patients"}, {"/{service}/api/**", "/billing/api/x/y"}}) {
    var match = parser.parse(c[0]).matchAndExtract(PathContainer.parsePath(c[1]));
    System.out.printf("%-20s %-18s %s%n", c[0], c[1], match == null ? "no" : "yes " + match.getUriVariables());
}
```
**Output**:
```
/patients/*          /patients/7        yes {}
/patients/*          /patients/7/labs   no
/patients/**         /patients/7/labs   yes {}
/patients/**         /patients          yes {}
/{service}/api/**    /billing/api/x/y   yes {service=billing}
```

`*` is exactly one segment. `**` is any number of segments, including none.

A **global filter** applies to every route (reactive code, shown for reference):

```java
@Component
class RequestIdFilter implements GlobalFilter, Ordered {
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        String id = Optional.ofNullable(exchange.getRequest().getHeaders().getFirst("X-Request-Id")).orElse(UUID.randomUUID().toString());
        var request = exchange.getRequest().mutate().header("X-Request-Id", id).build();        // before: "pre" filter
        return chain.filter(exchange.mutate().request(request).build())
                    .then(Mono.fromRunnable(() -> log.info("{} {}", id, exchange.getResponse().getStatusCode())));      // after: "post" filter
    }
    public int getOrder() { return -1; }                                                        // small number = early
}
```

Never block in a gateway filter (no JDBC, no `RestTemplate`). A few threads serve all requests, so one blocked thread stops many clients.

### 4.7 Gateway, Load Balancer, Service Mesh

These three are often mixed up:

| | Load balancer | API gateway | Service mesh (Istio, Linkerd) |
|---|---|---|---|
| Task | Spread requests over equal instances | One entrance for all APIs | Control the traffic **between** services |
| Direction | Any | From outside to inside ("north–south") | Inside ("east–west") |
| Knows | Addresses, health | Paths, tokens, clients | Services, versions, certificates |
| Works through | A central component | A central component | A small proxy (*sidecar*) next to each service |
| Offers | Distribution | Routing, login, limits | mTLS, retries, circuit breaker, metrics, **without code** |

A mesh moves the patterns of section 7 out of the application. The price is one more complex system to operate, and it cannot know your business fallback. For a handful of services, a library is enough.

---

## 5. Service Discovery

### 5.1 The Problem

In the cloud, instances start and stop all the time, each with a new IP address and port. Fixed addresses in a configuration file are wrong within minutes.

```
 1. REGISTER    patient-service #1 ──► Registry   "I am patient-service, 10.0.3.17:8081"
 2. HEARTBEAT   every 30 s ──────────► Registry   "still alive"
 3. LOOK UP     admission-service ───► Registry   "where is patient-service?"  → [10.0.3.17:8081, 10.0.4.2:8081]
 4. CALL        admission-service ──────────────► 10.0.4.2:8081
```

### 5.2 Client-Side and Server-Side

| | Client-side | Server-side |
|---|---|---|
| Who chooses the instance? | The caller, with a list from the registry | A load balancer or the platform |
| Example | **Eureka** + Spring Cloud LoadBalancer | **Kubernetes Service**, AWS load balancer |
| 👍 | No additional hop, clever strategies possible | Works with every language, no library |
| 👎 | A library in every service | One more component |

### 5.3 Eureka

```java
@SpringBootApplication
@EnableEurekaServer                                   // spring-cloud-starter-netflix-eureka-server
public class RegistryApplication { … }
```

```yaml
# the server
server.port: 8761
eureka.client:
  register-with-eureka: false                         # it is the registry itself
  fetch-registry: false
---
# each service: spring-cloud-starter-netflix-eureka-client, no annotation needed any more
spring.application.name: patient-service              # this is the name others look for
eureka.client.service-url.defaultZone: http://registry:8761/eureka
```

```java
@Bean @LoadBalanced RestClient.Builder builder() { return RestClient.builder(); }
// afterwards:  builder.build().get().uri("http://patient-service/patients/7")      ← a name, not a host
```

| Setting | Default |
|---|---|
| Heartbeat | Every 30 s |
| Removed after | 90 s without a heartbeat |
| Clients refresh their list | Every 30 s |

So it can take more than a minute until everybody knows that an instance is dead. **Discovery does not replace timeouts and retries.**

`@EnableEurekaClient` appears in many old tutorials. Current Spring Cloud versions do not have it any more, and it is not needed: the starter on the classpath is enough.

**Self-preservation mode**: if suddenly more than 15 % of the expected heartbeats are missing, Eureka assumes that **the network** is broken and not the services. It stops removing instances. An old address is better than none. (In CAP terms, Eureka prefers availability.) During development with few instances, this is confusing, because dead services stay in the list.

A small registry shows the mechanism:

```java
class Registry {
    record Instance(String service, String address) {}
    private final Map<Instance, Long> lastBeat = new LinkedHashMap<>(); long now = 0;                // simulated seconds
    void heartbeat(String service, String address) { lastBeat.put(new Instance(service, address), now); }
    void evict() {
        var dead = lastBeat.entrySet().stream().filter(e -> now - e.getValue() > 90).map(Map.Entry::getKey).toList();
        if (dead.size() > lastBeat.size() * 0.15 && lastBeat.size() > 5) { System.out.println(now + "s: SELF-PRESERVATION, " + dead.size() + " of " + lastBeat.size() + " silent, nothing is removed"); return; }
        dead.forEach(d -> { lastBeat.remove(d); System.out.println(now + "s: removed " + d.address()); });
    }
    List<String> lookup(String service) { return lastBeat.keySet().stream().filter(i -> i.service().equals(service)).map(Instance::address).toList(); }
}
var r = new Registry();
IntStream.rangeClosed(1, 10).forEach(i -> r.heartbeat("patient-service", "10.0.0." + i));
for (r.now = 30; r.now <= 120; r.now += 30) { IntStream.rangeClosed(1, 9).forEach(i -> r.heartbeat("patient-service", "10.0.0." + i)); r.evict(); }     // number 10 has died
System.out.println("known: " + r.lookup("patient-service").size());
for (r.now = 150; r.now <= 240; r.now += 30) { IntStream.rangeClosed(1, 4).forEach(i -> r.heartbeat("patient-service", "10.0.0." + i)); r.evict(); }     // now five are silent at once
System.out.println("known: " + r.lookup("patient-service").size());
```
**Output**:
```
120s: removed 10.0.0.10
known: 9
240s: SELF-PRESERVATION, 5 of 9 silent, nothing is removed
known: 9
```

### 5.4 Consul and Kubernetes

| | Eureka | Consul | Kubernetes |
|---|---|---|---|
| Health | Heartbeat from the client | Consul **actively** checks each service | Readiness probe |
| In a network split | Prefers availability | Prefers consistency (Raft) | Consistent store (etcd) |
| Also offers | – | Key-value store, DNS, service mesh | Everything around containers |
| Looked up through | Library | DNS or HTTP | **DNS**: `http://patient-service:8080` |

**In Kubernetes you do not need Eureka.** A `Service` has a fixed DNS name and spreads the calls over the healthy pods.

### 5.5 What `@LoadBalanced` Does

An interceptor replaces the service name with a real address before the request is sent. The principle in a few lines:

```java
class LoadBalancerInterceptor implements ClientHttpRequestInterceptor {
    private final Map<String, List<String>> registry; private final AtomicInteger next = new AtomicInteger();
    LoadBalancerInterceptor(Map<String, List<String>> registry) { this.registry = registry; }

    @Override public ClientHttpResponse intercept(HttpRequest req, byte[] body, ClientHttpRequestExecution ex) throws IOException {
        var instances = registry.getOrDefault(req.getURI().getHost(), List.of());                     // the "host" is a service name
        if (instances.isEmpty()) throw new IOException("No instances available for " + req.getURI().getHost());
        String chosen = instances.get(Math.floorMod(next.getAndIncrement(), instances.size()));       // round robin
        URI real = URI.create(chosen + req.getURI().getRawPath());
        return ex.execute(new org.springframework.http.client.support.HttpRequestWrapper(req) { @Override public URI getURI() { return real; } }, body);
    }
}
String one = Mini.start(Map.of("/patients/7", () -> "200 from instance 1")), two = Mini.start(Map.of("/patients/7", () -> "200 from instance 2"));
var client = RestClient.builder().requestInterceptor(new LoadBalancerInterceptor(Map.of("patient-service", List.of(one, two)))).build();
for (int i = 0; i < 3; i++) System.out.println(client.get().uri("http://patient-service/patients/7").retrieve().body(String.class));
try { client.get().uri("http://billing-service/x").retrieve().toBodilessEntity(); } catch (ResourceAccessException e) { System.out.println(e.getCause().getMessage()); }
```
**Output**:
```
from instance 1
from instance 2
from instance 1
No instances available for billing-service
```

If you forget `@LoadBalanced`, the client takes `patient-service` for a real host name, and you get an `UnknownHostException`. That is the first thing to check when you see this error.

### 5.6 Stopping Without Errors

During each deployment, instances stop. If this happens in the wrong order, users see errors:

```
 1. Instance reports "not ready" / signs off at the registry        no NEW requests, please
 2. Wait until all callers have noticed it                          (Eureka: up to a minute; Kubernetes: seconds)
 3. Finish the requests that are running                            server.shutdown=graceful
 4. Close consumers, thread pools, database connections
 5. Exit
```

Step 2 is the one that is usually forgotten. In Kubernetes, a `preStop` hook with a `sleep` of 5 to 10 seconds is the common solution. And because it never works perfectly, callers still need a retry for "connection refused".

---

## 6. Central Configuration

### 6.1 Config Server

**The problem**: 20 services × 3 environments are 60 configuration files. A new database password means 20 changes.

```
 Git repository                Config Server                    Services
 ├── application.yml      ◄──  :8888                    ◄──     patient-service (profile prod)
 ├── patient-service.yml       reads Git, returns JSON          asks at startup:
 └── patient-service-prod.yml                                   GET /patient-service/prod
```

```java
@SpringBootApplication @EnableConfigServer                // spring-cloud-config-server
public class ConfigApplication { … }
```

```yaml
# server
spring.cloud.config.server.git.uri: https://git.hospital.com/config-repo
---
# client: spring-cloud-starter-config
spring:
  application.name: patient-service
  config.import: "optional:configserver:http://config:8888"      # since Boot 2.4; before that: bootstrap.yml
```

**Which file wins?** `patient-service-prod.yml` before `patient-service.yml` before `application-prod.yml` before `application.yml`. The special file for the service and the environment beats the general one.

The same order applies without a config server. Here is the proof with two local files:

```yaml
ward.max-beds: 10
ward.name: default
---
spring.config.activate.on-profile: prod
ward.max-beds: 40
```

```java
@SpringBootApplication class ConfigDemo {}
for (String profile : List.of("dev", "prod")) {
    var env = new SpringApplicationBuilder(ConfigDemo.class).web(WebApplicationType.NONE).bannerMode(Banner.Mode.OFF)
        .run("--spring.profiles.active=" + profile, "--spring.config.import=optional:file:./does-not-exist.yml").getEnvironment();
    System.out.println(profile + ": max-beds=" + env.getProperty("ward.max-beds") + ", name=" + env.getProperty("ward.name"));
}
```
**Output**:
```
dev: max-beds=10, name=default
prod: max-beds=40, name=default
```

The import of a missing file was marked `optional:`, so the application started anyway.

**Changing values without a restart:**

```java
@RestController
@RefreshScope                                             // the bean is created again after a refresh
class WardController {
    @Value("${ward.max-beds}") int maxBeds;
}
```

`POST /actuator/refresh` on **one** instance loads the new values and recreates the beans with `@RefreshScope`. For all instances at once there is **Spring Cloud Bus**: one `POST /actuator/busrefresh`, and the message is distributed through RabbitMQ or Kafka. `@ConfigurationProperties` classes are updated without `@RefreshScope`.

**Good to know:**

- The Git history shows who changed what and when. That is a real advantage.
- `optional:` lets a service start even if the config server is down. Without it, startup fails, which is often better than starting with wrong values.
- **Secrets**: not in plain text in Git. Use HashiCorp Vault, a cloud secret store, or at least `{cipher}…` values.
- In Kubernetes, **ConfigMaps** and **Secrets** do the same job.

### 6.2 How `@RefreshScope` Works

It is a normal Spring **scope** (Day 13) with one additional method: *throw all beans away*. The next access creates them again with the new values:

```java
class MiniRefreshScope implements org.springframework.beans.factory.config.Scope {
    private final Map<String, Object> beans = new ConcurrentHashMap<>();
    public Object get(String name, ObjectFactory<?> factory) { return beans.computeIfAbsent(name, n -> factory.getObject()); }
    public Object remove(String name) { return beans.remove(name); }
    public void registerDestructionCallback(String name, Runnable r) { }
    public Object resolveContextualObject(String key) { return null; }
    public String getConversationId() { return null; }
    void refresh() { beans.clear(); }
}
@Component @Scope(value = "refresh", proxyMode = ScopedProxyMode.TARGET_CLASS) class WardSettings {
    @Value("${ward.max-beds}") int maxBeds;
    public int maxBeds() { return maxBeds; }
}
@Component class NormalSettings { @Value("${ward.max-beds}") int maxBeds; }

var scope = new MiniRefreshScope(); var values = new HashMap<String, Object>(Map.of("ward.max-beds", 10));
var ctx = new AnnotationConfigApplicationContext();
ctx.getEnvironment().getPropertySources().addFirst(new MapPropertySource("git", values));
ctx.getBeanFactory().registerScope("refresh", scope);
ctx.register(WardSettings.class, NormalSettings.class); ctx.refresh();

var settings = ctx.getBean(WardSettings.class); var normal = ctx.getBean(NormalSettings.class);
System.out.println("start:         " + settings.maxBeds() + " / " + normal.maxBeds);
values.put("ward.max-beds", 40);
System.out.println("changed:       " + settings.maxBeds() + " / " + normal.maxBeds);
scope.refresh();
System.out.println("after refresh: " + settings.maxBeds() + " / " + normal.maxBeds);
```
**Output**:
```
start:         10 / 10
changed:       10 / 10
after refresh: 40 / 10
```

Two consequences: the injected object is a **proxy**, which looks up the current bean for each call. And a bean with state in its fields **loses** this state at a refresh.

---

## 7. Resilience

### 7.1 How a Failure Spreads

```
 Lab service becomes slow (30 s per answer)
   → every thread of Admission that calls Lab waits 30 s
     → after 200 requests, all 200 Tomcat threads of Admission are waiting
       → Admission does not answer any more, not even for things without Lab
         → the Gateway and Patient wait for Admission …
           → the whole hospital system is down, because the LAB is slow
```

This is a **cascading failure**. Remember: *a slow service is more dangerous than a dead one*, because a dead one answers immediately with an error.

| Pattern | Question it answers |
|---|---|
| **Timeout** | How long do I wait at most? |
| **Retry** | Was that only a short disturbance? |
| **Circuit breaker** | Does it make sense to call at all right now? |
| **Bulkhead** | How many of my threads may this one service occupy? |
| **Rate limiter** | How many calls per second are allowed? |
| **Fallback** | What do I answer if nothing works? |

### 7.2 Timeout

The most important pattern and the simplest one: set **connect** and **read** timeouts for every client (section 3.3). How long? Take the slowest 1 % of the normal answers (*p99*) and add some reserve. If p99 is 400 ms, 1 second is sensible and 30 seconds is not.

In a chain, the inner timeout must be shorter than the outer one: Gateway 3 s → Admission 2 s → Lab 1 s. Otherwise the caller has already given up while the others are still working for nothing.

### 7.3 Retry

```java
static <T> T retry(int maxAttempts, long firstWaitMs, Supplier<T> call) {
    for (int attempt = 1; ; attempt++) {
        try { return call.get(); }
        catch (HttpClientErrorException e) { throw e; }                                 // 4xx: will never work
        catch (RestClientException e) {
            if (attempt == maxAttempts) throw e;
            long wait = firstWaitMs << (attempt - 1);                                   // exponential backoff: 100, 200, 400 …
            System.out.println("  attempt " + attempt + " failed (" + e.getClass().getSimpleName() + "), wait " + wait + " ms + jitter");
            Mini.sleep(wait + ThreadLocalRandom.current().nextLong(wait / 2 + 1));      // jitter: a random part
        }
    }
}
var calls = new AtomicInteger();
String url = Mini.start(Map.of("/lab", () -> calls.incrementAndGet() < 3 ? "503 {}" : "200 \"HB 14\"", "/wrong", () -> { calls.incrementAndGet(); return "400 {}"; }));
var client = RestClient.create(url);

System.out.println("result: " + retry(4, 100, () -> client.get().uri("/lab").retrieve().body(String.class)));
calls.set(0);
try { retry(4, 100, () -> client.get().uri("/wrong").retrieve().body(String.class)); } catch (RestClientException e) { System.out.println("400 → " + calls + " call only"); }
```
**Output**:
```
  attempt 1 failed (ServiceUnavailable), wait 100 ms + jitter
  attempt 2 failed (ServiceUnavailable), wait 200 ms + jitter
result: "HB 14"
400 → 1 call only
```

**Rules for retries:**

1. Only for **temporary** errors: timeout, 503, 429, connection refused. Never for 400, 401, 404.
2. Only for **idempotent** operations. After a timeout, the first request may have been executed. For POST, use an idempotency key (Day 16).
3. **Exponential backoff**: wait longer each time.
4. **Jitter**: without it, 1,000 clients try again at exactly the same moment.
5. Retry in **one** place only. Three layers with 3 attempts each produce 27 calls to a service that is already in trouble (a *retry storm*).

### 7.4 Circuit Breaker

> Like a fuse in an electrical installation: after too many failures it **opens**, and calls fail immediately without reaching the other service.

```
              failure rate ≥ threshold
   ┌────────┐ ─────────────────────────► ┌────────┐
   │ CLOSED │                            │  OPEN  │  all calls fail at once
   │ normal │                            └───┬────┘  (or go to the fallback)
   └────────┘                                │  wait time is over
       ▲                                     ▼
       │  the test calls succeed      ┌───────────┐
       └───────────────────────────── │ HALF_OPEN │  a few test calls are let through
                                      └───────────┘ ──► a failure: back to OPEN
```

It helps **both** sides: the caller does not waste threads, and the service in trouble gets time to recover.

```java
class CircuitBreaker {
    enum State { CLOSED, OPEN, HALF_OPEN }
    private final int window, testCalls; private final double threshold; private final long waitMs; private final LongSupplier clock;
    private State state = State.CLOSED; private final Deque<Boolean> results = new ArrayDeque<>(); private long openedAt; private int testOk;

    CircuitBreaker(int window, double threshold, long waitMs, int testCalls, LongSupplier clock) { this.window = window; this.threshold = threshold; this.waitMs = waitMs; this.testCalls = testCalls; this.clock = clock; }

    <T> T call(Supplier<T> action, Supplier<T> fallback) {
        if (state == State.OPEN) {
            if (clock.getAsLong() - openedAt < waitMs) return fallback.get();              // do not even try
            to(State.HALF_OPEN); testOk = 0;
        }
        try { T result = action.get(); success(); return result; }
        catch (RuntimeException e) { failure(); return fallback.get(); }
    }
    private void success() {
        if (state == State.HALF_OPEN) { if (++testOk == testCalls) { results.clear(); to(State.CLOSED); } }
        else record(true);
    }
    private void failure() { if (state == State.HALF_OPEN) open(); else { record(false); if (results.size() == window && rate() >= threshold) open(); } }
    private void record(boolean ok) { results.addLast(ok); if (results.size() > window) results.removeFirst(); }       // sliding window
    private double rate() { return results.stream().filter(ok -> !ok).count() / (double) results.size(); }
    private void open() { openedAt = clock.getAsLong(); to(State.OPEN); }
    private void to(State s) { System.out.println("      " + state + " → " + s); state = s; }
}
```

```java
long[] time = {0}; boolean[] labIsDown = {false}; int[] reached = {0};
var cb = new CircuitBreaker(4, 0.5, 10_000, 2, () -> time[0]);                         // the last 4 calls, 50 %, 10 s, 2 test calls
Supplier<String> lab = () -> { reached[0]++; if (labIsDown[0]) throw new IllegalStateException(); return "HB 14"; };
Consumer<String> call = label -> System.out.println(label + cb.call(lab, () -> "fallback: last known value"));

call.accept("1. "); call.accept("2. ");
labIsDown[0] = true;
call.accept("3. "); call.accept("4. ");
call.accept("5. "); call.accept("6. ");
System.out.println("calls that reached the lab so far: " + reached[0]);
time[0] += 10_000;  call.accept("7. after 10 s: ");
labIsDown[0] = false;
time[0] += 10_000;  call.accept("8. after 10 s: "); call.accept("9. ");
```
**Output**:
```
1. HB 14
2. HB 14
3. fallback: last known value
      CLOSED → OPEN
4. fallback: last known value
5. fallback: last known value
6. fallback: last known value
calls that reached the lab so far: 4
      OPEN → HALF_OPEN
      HALF_OPEN → OPEN
7. after 10 s: fallback: last known value
      OPEN → HALF_OPEN
8. after 10 s: HB 14
      HALF_OPEN → CLOSED
9. HB 14
```

Calls 5 and 6 never reached the lab service. Number 7 was a test call that failed, so the breaker opened again. Numbers 8 and 9 succeeded and closed it.

**Which errors count?** Timeouts and 5xx. A 404 is a correct answer and must not open the circuit.

### 7.5 Bulkhead

A ship has walls inside, so that one leak does not sink the whole ship. In software: each remote service gets **its own limited share** of threads.

| | Semaphore | Own thread pool |
|---|---|---|
| How | At most n calls at the same time, in the thread of the caller | The call runs in a separate pool |
| Overhead | Small | Larger |
| Loses the `ThreadLocal` context | No | Yes |

```java
class Bulkhead {
    private final Semaphore free; Bulkhead(int max) { free = new Semaphore(max); }
    <T> T call(Supplier<T> action, T rejected) {
        if (!free.tryAcquire()) return rejected;                                        // full: refuse at once instead of waiting
        try { return action.get(); } finally { free.release(); }
    }
}
var lab = new Bulkhead(3);                                                              // the lab may occupy at most 3 threads
try (var pool = Executors.newFixedThreadPool(10)) {
    var all = IntStream.range(0, 10).mapToObj(i -> pool.submit(() -> lab.call(() -> { Mini.sleep(300); return "ok"; }, "rejected"))).toList();
    var count = new TreeMap<String, Integer>();
    for (var f : all) count.merge(f.get(), 1, Integer::sum);
    System.out.println(count + ": 7 threads are free for other work");
}
```
**Output**:
```
{ok=3, rejected=7}: 7 threads are free for other work
```

### 7.6 Rate Limiter

**Token bucket**: a bucket holds up to n tokens and is refilled at a constant rate. Each request takes one. Short peaks are allowed, but the average is limited.

```java
class TokenBucket {
    private final double capacity, perSecond; private double tokens; private double last = 0;
    TokenBucket(double capacity, double perSecond) { this.capacity = capacity; this.perSecond = perSecond; tokens = capacity; }
    synchronized boolean allow(double now) {
        tokens = Math.min(capacity, tokens + (now - last) * perSecond); last = now;
        if (tokens < 1) return false;
        tokens--; return true;
    }
}
var bucket = new TokenBucket(3, 1);                                                      // 3 at once, 1 per second on average
for (double t : new double[]{0, 0, 0, 0, 1, 1, 5, 5, 5, 5}) System.out.print(t + "s:" + (bucket.allow(t) ? "✔ " : "✘ "));
System.out.println();
```
**Output**:
```
0.0s:✔ 0.0s:✔ 0.0s:✔ 0.0s:✘ 1.0s:✔ 1.0s:✘ 5.0s:✔ 5.0s:✔ 5.0s:✔ 5.0s:✘ 
```

| | Rate limiter | Bulkhead |
|---|---|---|
| Limits | Calls **per time** | Calls **at the same time** |
| Protects | Mainly the called side | Mainly the caller |

### 7.7 Fallback

What do you answer when the other service cannot help?

| Kind | Example |
|---|---|
| Last known value | Laboratory values from the cache, **marked** with their time |
| Default value | No recommendations, an empty list |
| Reduced function | The page without the laboratory section |
| Accept for later | Put the job into a queue, answer 202 |
| An honest error | 503 with a clear message |

> In healthcare, a wrong value is worse than none. "Allergies: none" as a fallback for a failed call would be dangerous. Then the only correct answer is: "The allergies could not be loaded."

### 7.8 Resilience4j

The library for all of this in Spring Boot. Its predecessor **Netflix Hystrix** has been in maintenance since 2018.

```java
@Service class LabClient {
    @CircuitBreaker(name = "lab", fallbackMethod = "cached")
    @Retry(name = "lab")
    @Bulkhead(name = "lab")
    public LabResult latest(Long patientId) { return api.latest(patientId); }

    private LabResult cached(Long patientId, Throwable e) { return cache.last(patientId); }      // same parameters + the exception
}
```

```yaml
resilience4j:
  circuitbreaker.instances.lab:
    sliding-window-size: 20                    # default 100
    minimum-number-of-calls: 10                # default 100: before that, the breaker never opens
    failure-rate-threshold: 50                 # percent
    slow-call-duration-threshold: 2s           # slow calls can count as failures too
    slow-call-rate-threshold: 80
    wait-duration-in-open-state: 10s           # default 60 s
    permitted-number-of-calls-in-half-open-state: 3
    ignore-exceptions: com.hospital.PatientNotFound
  retry.instances.lab:
    max-attempts: 3                            # including the first one
    wait-duration: 200ms
    enable-exponential-backoff: true
  bulkhead.instances.lab.max-concurrent-calls: 10
  ratelimiter.instances.lab: { limit-for-period: 50, limit-refresh-period: 1s, timeout-duration: 0 }
  timelimiter.instances.lab.timeout-duration: 1s         # only for CompletableFuture and reactive types
```

**The order of the aspects** is by default, from outside to inside:

```
 Retry ( CircuitBreaker ( RateLimiter ( TimeLimiter ( Bulkhead ( your method ) ) ) ) )
```

Each part has its own annotation: `@Retry`, `@CircuitBreaker`, `@RateLimiter`, `@TimeLimiter` and `@Bulkhead`. `@TimeLimiter` only works on methods that return a `CompletableFuture` (or a reactive type), because a blocking method cannot simply be abandoned.

Because of this order, every attempt of the retry is counted by the circuit breaker. This leads to a famous trap: if the **fallback is on the circuit breaker**, it turns every exception into a normal result, and the outer retry sees no failure. **Nothing is ever repeated.** Put the fallback on the outermost annotation, here on `@Retry`.

Further points: the annotations need `spring-boot-starter-aop`, and they work with a proxy, so self-invocation has no effect (Day 13). The state is visible through Actuator and Micrometer. An alert "breaker lab is open" is very useful.

> [!TIP]
> **From Your Project**: Think of one external call you know, for example to the digital signature service. What happened when it was slow? Was there a timeout? What did the user see? Describe honestly what was there, and add which of these patterns you would use today.

### 7.9 The Order Matters

This simulation shows the trap with the fallback. The remote service fails twice and then works:

```java
static <T> Supplier<T> retry(int max, Supplier<T> s) { return () -> { for (int i = 1; ; i++) try { return s.get(); } catch (RuntimeException e) { if (i == max) throw e; } }; }
static <T> Supplier<T> fallback(T value, Supplier<T> s) { return () -> { try { return s.get(); } catch (RuntimeException e) { return value; } }; }

int[] calls = {0};
Supplier<String> lab = () -> { if (++calls[0] < 3) throw new IllegalStateException(); return "HB 14"; };

System.out.println("retry( fallback( lab ) ): " + retry(3, fallback("old value", lab)).get() + ", calls: " + calls[0]);
calls[0] = 0;
System.out.println("fallback( retry( lab ) ): " + fallback("old value", retry(3, lab)).get() + ", calls: " + calls[0]);
```
**Output**:
```
retry( fallback( lab ) ): old value, calls: 1
fallback( retry( lab ) ): HB 14, calls: 3
```

In the first line, the inner fallback hides the error, so the retry never happens. The user gets an old value although a second attempt would have brought the real one.

**How do you know that all of this works?** Test it on purpose: stop a service, slow it down, cut the network. Tools for this are Toxiproxy, WireMock with delays, and Chaos Monkey. A pattern that was never triggered in a test is only a hope.

### 7.10 Deadlines

A timeout for each call is not enough if a request makes several calls. The user waits for the **sum**. A deadline is one budget for everything:

```java
record Deadline(long endNanos) {
    static Deadline in(long ms) { return new Deadline(System.nanoTime() + ms * 1_000_000); }
    long left() { return Math.max(0, (endNanos - System.nanoTime()) / 1_000_000); }
}
var deadline = Deadline.in(500);
for (var call : List.of(Map.entry("patient", 200L), Map.entry("bed", 200L), Map.entry("lab", 200L), Map.entry("mail", 200L))) {
    if (deadline.left() < 50) { System.out.println(call.getKey() + ": skipped, no time left"); continue; }
    boolean ok = CompletableFuture.runAsync(() -> Mini.sleep(call.getValue())).completeOnTimeout(null, deadline.left(), TimeUnit.MILLISECONDS).thenApply(x -> deadline.left() > 0).join();
    System.out.println(call.getKey() + ": " + (ok ? "done" : "stopped by the deadline"));
}
```
**Output**:
```
patient: done
bed: done
lab: stopped by the deadline
mail: skipped, no time left
```

gRPC passes the deadline on to the next service automatically. With REST, you can do it with a header such as `X-Deadline-Ms`. A service that sees that the caller has already given up does not need to start.

### 7.11 Choosing the Numbers

| Setting | How to find it | Too small | Too large |
|---|---|---|---|
| Read timeout | p99 of the normal duration + reserve | Healthy calls are cut off | Threads wait for nothing |
| Retry attempts | 2 or 3 | Short disturbances hit the user | Retry storm |
| Window of the breaker | So many calls that one error is not 50 % | Opens by chance | Reacts too late |
| Wait time when open | As long as a restart usually takes | Tests constantly | Users see the fallback longer than necessary |
| Bulkhead | Rate × duration at peak + reserve (section 12.4) | Rejects without a reason | No protection |

Start with careful values, measure in production, and correct them. Numbers copied from a tutorial fit the tutorial.

---

## 8. Load Balancing

| | Server-side | Client-side |
|---|---|---|
| Where | NGINX, HAProxy, AWS ELB, Kubernetes Service | In the calling service: **Spring Cloud LoadBalancer** (Ribbon is legacy) |
| Knows the instances from | Its configuration or health checks | The service registry |

| | Layer 4 (transport) | Layer 7 (application) |
|---|---|---|
| Sees | IP address and port | The HTTP request: path, headers, cookies |
| Can | Forward connections | Route by path, end TLS, add headers, retry |
| Speed | Faster | A little slower |
| Example | AWS NLB, Kubernetes Service | NGINX, AWS ALB, Kubernetes Ingress, API gateway |

One trap: HTTP/2 and gRPC keep **one** connection open for a long time. A layer 4 balancer distributes connections and not requests, so everything lands on the same instance. There you need layer 7 or client-side balancing.

### 8.1 Strategies

```java
interface Strategy { int choose(int[] active); }                                         // active = running requests per server

class RoundRobin implements Strategy { int n; public int choose(int[] a) { return n++ % a.length; } }
class LeastConnections implements Strategy { public int choose(int[] a) { int b = 0; for (int i = 1; i < a.length; i++) if (a[i] < a[b]) b = i; return b; } }
class RandomChoice implements Strategy { final Random r = new Random(1); public int choose(int[] a) { return r.nextInt(a.length); } }

static void simulate(Strategy s) {                                                       // server C is five times slower
    int[] duration = {4, 4, 20}, active = new int[3], total = new int[3], maxActive = new int[3];
    var running = new PriorityQueue<int[]>(Comparator.comparingInt(x -> x[0]));
    for (int t = 0; t < 300; t++) {
        while (!running.isEmpty() && running.peek()[0] <= t) active[running.poll()[1]]--;
        int i = s.choose(active); active[i]++; total[i]++; maxActive[i] = Math.max(maxActive[i], active[i]); running.add(new int[]{t + duration[i], i});
    }
    System.out.printf("%-17s requests A,B,C = %-15s most at the same time = %s%n", s.getClass().getSimpleName(), Arrays.toString(total), Arrays.toString(maxActive));
}
simulate(new RoundRobin()); simulate(new RandomChoice()); simulate(new LeastConnections());
```
**Output**:
```
RoundRobin        requests A,B,C = [100, 100, 100] most at the same time = [2, 2, 7]
RandomChoice      requests A,B,C = [98, 106, 96]   most at the same time = [4, 4, 10]
LeastConnections  requests A,B,C = [150, 135, 15]  most at the same time = [2, 2, 1]
```

| Strategy | Good when |
|---|---|
| **Round robin** | All servers and requests are similar; the usual default |
| Weighted | Servers of different size; a new version gets 5 % |
| **Least connections** | Requests of different length: the slow server gets fewer |
| Random | Many clients that do not know about each other |
| IP hash, consistent hash | The same client should always reach the same server, for example because of a local cache |

**Health checks**: the balancer asks every instance regularly (`/actuator/health/readiness`) and takes sick ones out.

**Sticky sessions**: the balancer sends a user always to the same server, because the session is in its memory. This prevents even distribution, and if the server dies, the session is lost. Better: no state in the server (JWT) or the session in Redis (Spring Session).

**Taking sick servers out.** Besides asking for the health, a balancer can watch the real answers (*passive check*, *outlier detection*). An instance with several errors in a row gets a break:

```java
class Pool {
    private final List<String> servers; private final Map<String, Integer> errors = new HashMap<>(); private final Map<String, Integer> pausedUntil = new HashMap<>(); private int next;
    Pool(String... s) { servers = List.of(s); }
    String choose(int now) {
        for (int i = 0; i < servers.size(); i++) { String s = servers.get(next++ % servers.size()); if (pausedUntil.getOrDefault(s, 0) <= now) return s; }
        return servers.get(next++ % servers.size());                                         // all are paused: better try than give up
    }
    void result(String s, boolean ok, int now) {
        if (ok) errors.remove(s);
        else if (errors.merge(s, 1, Integer::sum) == 3) { pausedUntil.put(s, now + 30); errors.remove(s); System.out.println("  t=" + now + ": " + s + " is taken out for 30 s"); }
    }
}
var pool = new Pool("A", "B", "C"); int failed = 0;
for (int t = 0; t < 60; t++) { String s = pool.choose(t); boolean ok = !s.equals("B"); if (!ok) failed++; pool.result(s, ok, t); }       // B is broken all the time
System.out.println("failed requests: " + failed + " of 60 (without this check: 20)");
```
**Output**:
```
  t=7: B is taken out for 30 s
  t=44: B is taken out for 30 s
failed requests: 6 of 60 (without this check: 20)
```

### 8.2 Consistent Hashing

With `hash(key) % n`, the number of servers is part of the formula. If one server is added, nearly every key moves, and all caches are suddenly useless. **Consistent hashing** places servers and keys on a ring. Each key belongs to the next server on the ring, so only a small part moves:

```java
class Ring {
    private final TreeMap<Integer, String> ring = new TreeMap<>();
    void add(String server) { for (int i = 0; i < 200; i++) ring.put(hash(server + "#" + i), server); }       // 200 virtual nodes: even distribution
    String serverFor(String key) { var e = ring.ceilingEntry(hash(key)); return (e != null ? e : ring.firstEntry()).getValue(); }
    static int hash(String s) { var c = new java.util.zip.CRC32(); c.update(s.getBytes()); long h = c.getValue() * 0x9E3779B97F4A7C15L; return (int) (h >>> 32); }
}
var keys = IntStream.range(0, 10_000).mapToObj(i -> "patient-" + i).toList();
long movedMod = keys.stream().filter(k -> Math.floorMod(Ring.hash(k), 4) != Math.floorMod(Ring.hash(k), 5)).count();

var ring = new Ring(); for (int i = 1; i <= 4; i++) ring.add("server-" + i);
var before = keys.stream().collect(Collectors.toMap(k -> k, ring::serverFor));
ring.add("server-5");
long movedRing = keys.stream().filter(k -> !ring.serverFor(k).equals(before.get(k))).count();
System.out.println("from 4 to 5 servers, moved with modulo:  " + movedMod / 100 + " %");
System.out.println("from 4 to 5 servers, moved with ring:    " + movedRing / 100 + " %  (ideal: 20 %)");
```
**Output**:
```
from 4 to 5 servers, moved with modulo:  80 %
from 4 to 5 servers, moved with ring:    21 %  (ideal: 20 %)
```

Used in Redis Cluster (in a similar form, with slots), Cassandra, and distributed caches.

---

## 9. The 12-Factor App

### 9.1 The Factors

Rules for applications that run well in the cloud:

| # | Factor | Meaning | In Spring Boot |
|---|---|---|---|
| 1 | **Codebase** | One repository per service, many deployments | Git |
| 2 | **Dependencies** | Declare all of them explicitly | `pom.xml`; nothing is assumed on the server |
| 3 | **Config** | In the environment, not in the code | Environment variables, Config Server |
| 4 | **Backing services** | Database, queue, mail are exchangeable resources | A URL in the configuration |
| 5 | **Build, release, run** | Strictly separated; the same artefact for test and production | One JAR or image, different configuration |
| 6 | **Processes** | Stateless; nothing important in memory or on the local disk | Session in Redis, files in object storage |
| 7 | **Port binding** | The application brings its own server | Embedded Tomcat |
| 8 | **Concurrency** | Grow through more processes | More instances |
| 9 | **Disposability** | Start fast, stop cleanly | `server.shutdown=graceful` |
| 10 | **Dev/prod parity** | Environments as similar as possible | Docker, Testcontainers instead of H2 |
| 11 | **Logs** | Write to standard output as a stream of events | Console; collected by ELK |
| 12 | **Admin processes** | Maintenance tasks as separate, one-time processes | Flyway, a Kubernetes Job |

**The usual question** is not to recite all twelve. It is: "Which ones does your application violate?" Typical answers: files on the local disk (6), passwords in the repository (3), different databases in test and production (10).

### 9.2 One Artefact, Two Environments

Factors 3 and 5 together: build **once**, and only the environment decides about the behaviour.

```bash
cat > App.java <<'X'
public class App {
    public static void main(String[] a) {
        String url = System.getenv("DB_URL");
        if (url == null) { System.err.println("DB_URL is missing"); System.exit(1); }       // fail at the start, not at the first request
        System.out.println("started with " + url);
    }
}
X
javac -d out App.java && jar --create --file app.jar --main-class App -C out .

DB_URL=jdbc:sqlserver://test-db java -jar app.jar
DB_URL=jdbc:sqlserver://prod-db java -jar app.jar
java -jar app.jar; echo "exit code: $?"
```
**Output**:
```
started with jdbc:sqlserver://test-db
started with jdbc:sqlserver://prod-db
DB_URL is missing
exit code: 1
```

The file that was tested is exactly the file that goes to production. If you built it again for production, you would have tested something else.

---

## 10. Maven

### 10.1 The POM

Maven **builds** the project, manages **dependencies**, and prescribes a **structure** (*convention over configuration*):

```bash
mkdir -p demo/src/main/java/com/hospital demo/src/test/java/com/hospital && cd demo
cat > pom.xml <<'X'
<project xmlns="http://maven.apache.org/POM/4.0.0">
  <modelVersion>4.0.0</modelVersion>

  <groupId>com.hospital</groupId>          <!-- the organisation -->
  <artifactId>dose</artifactId>            <!-- the project -->
  <version>1.0.0-SNAPSHOT</version>        <!-- SNAPSHOT = in development, may change -->
  <packaging>jar</packaging>               <!-- jar (default), war, pom -->

  <properties>
    <maven.compiler.release>21</maven.compiler.release>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
  </properties>

  <dependencies>
    <dependency>
      <groupId>org.junit.jupiter</groupId>
      <artifactId>junit-jupiter</artifactId>
      <version>5.9.3</version>
      <scope>test</scope>
    </dependency>
  </dependencies>

  <build><plugins>
    <plugin>                               <!-- fix the versions of the plugins too -->
      <artifactId>maven-surefire-plugin</artifactId>
      <version>3.0.0</version>
    </plugin>
  </plugins></build>
</project>
X
cat > src/main/java/com/hospital/Dose.java <<'X'
package com.hospital;
public class Dose { public static int of(int kg, int mgPerKg) { return Math.min(kg * mgPerKg, 1000); } }
X
cat > src/test/java/com/hospital/DoseTest.java <<'X'
package com.hospital;
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.assertEquals;
class DoseTest { @Test void maximum() { assertEquals(1000, Dose.of(200, 10)); } }
X
find . -type f | sort
```
**Output**:
```
./pom.xml
./src/main/java/com/hospital/Dose.java
./src/test/java/com/hospital/DoseTest.java
```

`groupId`, `artifactId` and `version` (**GAV**) identify every artefact in the world.

### 10.2 The Lifecycle

```
 validate → compile → test → package → verify → install → deploy
             │         │       │         │         │         └ to the company repository (Nexus)
             │         │       │         │         └ to the local repository ~/.m2
             │         │       │         └ integration tests, checks
             │         │       └ JAR or WAR in target/
             │         └ unit tests (surefire)
             └ src/main/java → target/classes
```

**If you call a phase, all phases before it run too:**

```bash
mvn package
ls target/*.jar
```
**Output**:
```
[INFO] Scanning for projects...
[INFO] -------------------------< com.hospital:dose >--------------------------
[INFO] Building dose 1.0.0-SNAPSHOT
[INFO]   from pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] --- resources:3.3.1:resources (default-resources) @ dose ---
[INFO] --- compiler:3.13.0:compile (default-compile) @ dose ---
[INFO] --- resources:3.3.1:testResources (default-testResources) @ dose ---
[INFO] --- compiler:3.13.0:testCompile (default-testCompile) @ dose ---
[INFO] --- surefire:3.0.0:test (default-test) @ dose ---
[INFO]  T E S T S
[INFO] Running com.hospital.DoseTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0 - in com.hospital.DoseTest
[INFO] Results:
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0
[INFO] --- jar:3.4.1:jar (default-jar) @ dose ---
[INFO] Building jar: /work/demo/target/dose-1.0.0-SNAPSHOT.jar
[INFO] BUILD SUCCESS
target/dose-1.0.0-SNAPSHOT.jar
```

A line such as `surefire:3.0.0:test (default-test)` means: **plugin : version : goal (execution)**. The phases are only names. The plugins do the work.

There are three lifecycles: `default` (above), `clean` (deletes `target/`) and `site`. Therefore `mvn clean install` runs two of them.

| Command | Effect |
|---|---|
| `mvn clean verify` | The complete build with all tests; the best one for CI |
| `mvn test -Dtest=DoseTest#maximum` | One test method |
| `mvn package -DskipTests` | Compile the tests, but do not run them |
| `mvn package -Dmaven.test.skip=true` | Do not even compile them |
| `mvn dependency:tree` | All dependencies as a tree |
| `mvn -o …`, `mvn -U …` | Offline; look for new SNAPSHOTs |
| `mvn -pl ward -am package` | Only the module `ward` and what it needs |

A failing test stops the build:

```bash
sed -i.bak 's/1000, Dose/999, Dose/' src/test/java/com/hospital/DoseTest.java
mvn package | grep -E 'Tests run|expected|BUILD' | sort -u
sed -i.bak 's/999, Dose/1000, Dose/' src/test/java/com/hospital/DoseTest.java       # repair it again
```
**Output**:
```
[ERROR]   DoseTest.maximum:4 expected: <999> but was: <1000>
[ERROR] Tests run: 1, Failures: 1, Errors: 0, Skipped: 0
[ERROR] Tests run: 1, Failures: 1, Errors: 0, Skipped: 0 <<< FAILURE! - in com.hospital.DoseTest
[INFO] BUILD FAILURE
org.opentest4j.AssertionFailedError: expected: <999> but was: <1000>
```

### 10.3 Scopes

| Scope | Compile | Test | In the final package | Example |
|---|---|---|---|---|
| **compile** (default) | ✅ | ✅ | ✅ | `spring-boot-starter-web` |
| **provided** | ✅ | ✅ | ❌ The server has it | `jakarta.servlet-api` for a WAR |
| **runtime** | ❌ | ✅ | ✅ | JDBC driver |
| **test** | ❌ | ✅ | ❌ | JUnit, Mockito |
| system | ✅ | ✅ | ❌ | A JAR from a path. Avoid it |
| **import** | – | – | – | Only for a BOM in `dependencyManagement` |

Why `runtime` for a JDBC driver? Your code uses only the interfaces in `java.sql`. If somebody imports a class of the driver by accident, the compiler refuses.

`<optional>true</optional>` means: I need it, but do not pass it on to those who use me.

### 10.4 Transitive Dependencies

A needs B, and B needs C, so A gets C automatically. What if two versions of C appear?

> **Nearest wins**: the version with the shortest path to your project. If the paths are equally long, the **first one declared** wins. It is *not* the newest version!

```
 my-app
 ├── lib-a 1.0
 │    └── lib-b 1.0
 │         └── jackson 2.17      distance 3
 └── lib-c 1.0
      └── jackson 2.9            distance 2   ◄── wins, although it is older → NoSuchMethodError at runtime
```

**How do you solve such a conflict?**

1. `mvn dependency:tree -Dverbose -Dincludes=com.fasterxml.jackson.core` shows where the versions come from.
2. Fix the version in `<dependencyManagement>` (the cleanest way).
3. Or exclude it at the source:

```xml
<dependency>
  <groupId>com.example</groupId><artifactId>lib-c</artifactId><version>1.0</version>
  <exclusions>
    <exclusion><groupId>com.fasterxml.jackson.core</groupId><artifactId>jackson-databind</artifactId></exclusion>
  </exclusions>
</dependency>
```

Typical signs of a conflict: `NoSuchMethodError`, `NoClassDefFoundError`, `ClassNotFoundException`, but only at runtime. The *enforcer* plugin with `dependencyConvergence` finds it during the build.

### 10.5 Parent, BOM, `dependencyManagement`

| | `<dependencies>` | `<dependencyManagement>` |
|---|---|---|
| Effect | **Adds** the library | Only **fixes the version**, adds nothing |
| Children | Get it automatically | Declare it without a version if they need it |

**A BOM** (*Bill of Materials*) is a POM that contains only `dependencyManagement`: a list of versions that fit together.

```xml
<!-- Way 1: Boot as the parent: versions + plugin settings -->
<parent>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-parent</artifactId>
  <version>3.3.4</version>
</parent>

<!-- Way 2: the company has its own parent → import the BOM -->
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-dependencies</artifactId>
      <version>3.3.4</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```

That is why you write Spring Boot starters **without a version**. Every POM also inherits from the invisible *Super POM*. `mvn help:effective-pom` shows the final result of everything.

**See it in the effective POM.** The parent fixes the version, and the module only names the library:

```bash
mkdir -p ../bom/ward && cd ../bom
cat > pom.xml <<'X'
<project xmlns="http://maven.apache.org/POM/4.0.0"><modelVersion>4.0.0</modelVersion>
  <groupId>com.hospital</groupId><artifactId>parent</artifactId><version>1.0.0</version><packaging>pom</packaging>
  <modules><module>ward</module></modules>
  <dependencyManagement><dependencies>
    <dependency><groupId>org.junit.jupiter</groupId><artifactId>junit-jupiter</artifactId><version>5.9.3</version><scope>test</scope></dependency>
    <dependency><groupId>org.slf4j</groupId><artifactId>slf4j-api</artifactId><version>2.0.16</version></dependency>
  </dependencies></dependencyManagement>
</project>
X
cat > ward/pom.xml <<'X'
<project xmlns="http://maven.apache.org/POM/4.0.0"><modelVersion>4.0.0</modelVersion>
  <parent><groupId>com.hospital</groupId><artifactId>parent</artifactId><version>1.0.0</version></parent>
  <artifactId>ward</artifactId>
  <dependencies>
    <dependency><groupId>org.junit.jupiter</groupId><artifactId>junit-jupiter</artifactId></dependency>      <!-- no version, no scope -->
  </dependencies>
</project>
X
cd ward && mvn help:effective-pom -Doutput=effective.xml > /dev/null
python3 - <<'X'
import re, textwrap
t = re.sub(r"(?s)<dependencyManagement>.*?</dependencyManagement>", "", open("effective.xml").read())
print(textwrap.dedent(re.search(r"(?s) *<dependencies>.*?</dependencies>", t).group()))
X
cd ../../demo
```
**Output**:
```
<dependencies>
  <dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>5.9.3</version>
    <scope>test</scope>
  </dependency>
</dependencies>
```

Version and scope came from the parent. `slf4j-api` is missing, because the module did not declare it: *managed* is not *added*.

**Where does Maven look for a library?**

```
 1. The reactor (modules of the same build)
 2. ~/.m2/repository                      the local cache, also filled by "mvn install"
 3. The company repository (Nexus)        configured as a mirror in settings.xml
 4. Maven Central                         directly, or through Nexus
```

If a download was interrupted, a `*.lastUpdated` file stays in the local repository, and Maven does not try again for some time. `mvn -U` or deleting that one folder solves it. You do not have to delete the whole `~/.m2`.

### 10.6 Plugins and Profiles

| Plugin | Task |
|---|---|
| `maven-compiler-plugin` | Compile |
| `maven-surefire-plugin` | Unit tests (`*Test`) in the phase `test` |
| `maven-failsafe-plugin` | Integration tests (`*IT`) in `integration-test` and `verify` |
| `spring-boot-maven-plugin` | Executable JAR (`repackage`), `mvn spring-boot:run`, container image |
| `maven-shade-plugin` | Fat JAR without Boot |
| `jacoco-maven-plugin` | Test coverage |

**A profile** changes the build under a condition:

```bash
python3 - <<'X'
p = open("pom.xml").read()
p = p.replace("<dependencies>", """<profiles>
    <profile>
      <id>prod</id>
      <activation><property><name>env</name><value>prod</value></property></activation>
      <build><finalName>dose-prod</finalName></build>
    </profile>
  </profiles>

  <dependencies>""", 1)
open("pom.xml", "w").write(p)
X
mvn package -Pprod | grep 'Building jar'
ls target/*.jar
```
**Output**:
```
[INFO] Building jar: /work/demo/target/dose-prod.jar
target/dose-1.0.0-SNAPSHOT.jar
target/dose-prod.jar
```

`-Denv=prod` would activate it too, because of the `<activation>` element. Do not confuse this with **Spring profiles** (Day 14): Maven profiles work at **build time**, Spring profiles at **start time**. If you build a different JAR for each environment, you break factor 5 of the 12-factor app. Use Spring profiles for that.

### 10.7 Multi-Module Projects

```bash
cd .. && mkdir -p hospital/common/src/main/java/c hospital/ward/src/main/java/w hospital/app/src/main/java/a && cd hospital
cat > pom.xml <<'X'
<project xmlns="http://maven.apache.org/POM/4.0.0"><modelVersion>4.0.0</modelVersion>
  <groupId>com.hospital</groupId><artifactId>hospital</artifactId><version>1.0.0</version>
  <packaging>pom</packaging>                                  <!-- the parent contains no code -->
  <modules><module>app</module><module>ward</module><module>common</module></modules>
  <properties><maven.compiler.release>21</maven.compiler.release><project.build.sourceEncoding>UTF-8</project.build.sourceEncoding></properties>
</project>
X
module() { cat > $1/pom.xml <<X
<project xmlns="http://maven.apache.org/POM/4.0.0"><modelVersion>4.0.0</modelVersion>
  <parent><groupId>com.hospital</groupId><artifactId>hospital</artifactId><version>1.0.0</version></parent>
  <artifactId>$1</artifactId>
  <dependencies>$2</dependencies>
</project>
X
}
dep() { echo "<dependency><groupId>com.hospital</groupId><artifactId>$1</artifactId><version>\${project.version}</version></dependency>"; }
module common ""; module ward "$(dep common)"; module app "$(dep ward)"
echo 'package c; public class Id { public static String of(int n) { return "P-" + n; } }' > common/src/main/java/c/Id.java
echo 'package w; public class Ward { public String first() { return c.Id.of(1); } }'      > ward/src/main/java/w/Ward.java
echo 'package a; public class App { public static void main(String[] x) { System.out.println(new w.Ward().first()); } }' > app/src/main/java/a/App.java

mvn package | grep -E 'Reactor|SUCCESS|pom\]|jar\]'
java -cp app/target/classes:ward/target/classes:common/target/classes a.App
```
**Output**:
```
[INFO] Reactor Build Order:
[INFO] hospital                                                           [pom]
[INFO] common                                                             [jar]
[INFO] ward                                                               [jar]
[INFO] app                                                                [jar]
[INFO] Reactor Summary for hospital 1.0.0:
[INFO] hospital ........................................... SUCCESS
[INFO] common ............................................. SUCCESS
[INFO] ward ............................................... SUCCESS
[INFO] app ................................................ SUCCESS
[INFO] BUILD SUCCESS
P-1
```

In the POM, the order was app, ward, common. The **reactor** calculated the right order from the dependencies. A cycle (common needs app) stops the build with an error, which is exactly what you want in a modular monolith.

### 10.8 Versions

| | SNAPSHOT | Release |
|---|---|---|
| Example | `1.4.0-SNAPSHOT` | `1.4.0` |
| May change? | Yes, Maven looks for a newer one once a day (`-U`: now) | **Never**. The same version must always be the same file |
| Use | During development | Production |

**Semantic versioning**: `MAJOR.MINOR.PATCH`

| Number | Increase when | Example |
|---|---|---|
| MAJOR | Something breaks for the users | 1.9.3 → 2.0.0 |
| MINOR | New function, compatible | 1.9.3 → 1.10.0 |
| PATCH | Bug fix | 1.9.3 → 1.9.4 |

`1.10.0` is newer than `1.9.3`: the parts are compared as numbers and not as text. Never use `LATEST` or version ranges such as `[1.0,2.0)`, because the build of tomorrow would be a different one.

**A company repository** (Nexus, Artifactory) is a cache for Maven Central and the place where `mvn deploy` puts your own artefacts. The addresses and credentials are in `~/.m2/settings.xml`, not in the `pom.xml`.

### 10.9 Maven and Gradle

| | Maven | Gradle |
|---|---|---|
| Language | XML, declarative | Kotlin or Groovy, a program |
| Flexibility | Fixed lifecycle, everybody knows it | Very flexible |
| Speed | Good | Faster: incremental, build cache, daemon |
| Version conflict | Nearest wins | **Newest** wins |
| Typical for | Enterprise Java | Android, large multi-module builds |

**The wrapper** (`mvnw`, `gradlew`) belongs in the repository. It downloads the right version of the build tool, so everybody builds with the same one.

### 10.10 Typical Errors

| Message | Cause | Solution |
|---|---|---|
| `Could not resolve dependencies` / `Could not find artifact` | Wrong name or version, or no access to the repository | Check the GAV, then `settings.xml` and the proxy; `mvn -U` |
| `release version 21 not supported` | Maven runs with an older JDK | `mvn -v` shows it; set `JAVA_HOME` |
| `Tests run: 0` | Class name does not end in `Test`, or the wrong JUnit engine | Rename it, or check the dependency |
| `'dependencies.dependency.version' … is missing` | No parent or BOM sets the version | Add the BOM |
| `no main manifest attribute` when starting | A normal JAR and not an executable one | `spring-boot-maven-plugin` with `repackage` |
| Works in the IDE, fails with Maven | Different JDK, or generated sources | Trust Maven: it is what the CI server uses |
| `The projects in the reactor contain a cyclic reference` | Module A needs B, and B needs A | Move the common part to a third module |

Here is the last one, produced on purpose:

```bash
cat > common/pom.xml <<X
<project xmlns="http://maven.apache.org/POM/4.0.0"><modelVersion>4.0.0</modelVersion>
  <parent><groupId>com.hospital</groupId><artifactId>hospital</artifactId><version>1.0.0</version></parent>
  <artifactId>common</artifactId>
  <dependencies><dependency><groupId>com.hospital</groupId><artifactId>app</artifactId><version>1.0.0</version></dependency></dependencies>
</project>
X
mvn compile | grep -o "The projects in the reactor contain a cyclic reference" | head -1
```
**Output**:
```
The projects in the reactor contain a cyclic reference
```

---

## 11. Workshop: Cutting the Hospital Monolith

**Starting point**: one application with patients, admissions, laboratory, billing and digital signature. Three teams. Releases every six weeks, because everybody waits for everybody. In the morning, the laboratory import slows down the whole system.

### Step 1: Find the Borders

| Candidate | Changes how often? | Load | Dependencies | Decision |
|---|---|---|---|---|
| **Signature** | Rarely | Low | Needs only a document ID and a callback | ✅ **First service**: clear border, slow external calls |
| **Laboratory import** | Often | High peaks | Writes results for a patient ID | ✅ **Second**: it has a different load |
| Billing | Monthly rules | Medium | Reads nearly everything | Later, through events |
| Patients + Admissions | Often, together | Medium | Share transactions (bed + admission) | ❌ **Stay together** |

The last line is the most important one: things that change together and need one transaction belong together.

### Step 2: The Target

```
                       ┌──────────────┐
 Ward app, web ──────► │ API Gateway  │  token check, rate limit, request ID
                       └──────┬───────┘
          ┌───────────────────┼────────────────────┐
          ▼                   ▼                    ▼
   ┌─────────────┐    ┌───────────────┐    ┌──────────────┐
   │ Core        │    │ Laboratory    │    │ Signature    │──► external provider
   │ (monolith:  │◄───│ service       │    │ service      │    (slow, minutes)
   │ patients,   │REST│               │    │              │
   │ admissions) │    └──────┬────────┘    └──────┬───────┘
   └──────┬──────┘           │                    │
        [DB]               [DB]                 [DB]
          └────── events: PatientDischarged, ResultArrived, DocumentSigned ──► Billing (later)
```

### Step 3: A Call That Survives

The core shows laboratory values. It must keep working if the laboratory service is slow or down. This combines the patterns of section 7:

```java
record LabResult(String value, boolean live) {}

class LabClient {
    private final RestClient http; private final CircuitBreaker breaker; private final Semaphore bulkhead = new Semaphore(10);
    private final Map<Long, String> lastKnown = new ConcurrentHashMap<>();
    LabClient(String url, LongSupplier clock) {
        var f = new JdkClientHttpRequestFactory(HttpClient.newBuilder().connectTimeout(Duration.ofMillis(500)).build());
        f.setReadTimeout(Duration.ofMillis(200));                                                      // timeout
        http = RestClient.builder().baseUrl(url).requestFactory(f).build();
        breaker = new CircuitBreaker(4, 0.5, 5_000, 1, clock);                                         // from section 7.4
    }
    LabResult latest(long patient) {
        if (!bulkhead.tryAcquire()) return old(patient);                                               // bulkhead
        try {
            return breaker.call(() -> {
                String v = http.get().uri("/labs/{id}", patient).retrieve().body(String.class);
                lastKnown.put(patient, v);
                return new LabResult(v, true);
            }, () -> old(patient));                                                                    // fallback, marked as old
        } finally { bulkhead.release(); }
    }
    private LabResult old(long patient) { return new LabResult(lastKnown.getOrDefault(patient, "not available"), false); }
}

int[] mode = {0}; long[] now = {0}; var reached = new AtomicInteger();
String url = Mini.start(Map.of("/labs/7", () -> { reached.incrementAndGet(); if (mode[0] == 1) Mini.sleep(1000); return "200 HB 14"; }));
var lab = new LabClient(url, () -> now[0]);
lab.latest(7);

System.out.println("normal:        " + lab.latest(7));
mode[0] = 1;                                                                                           // the service becomes slow
for (int i = 0; i < 2; i++) System.out.println("slow:          " + lab.latest(7));
int before = reached.get(); long t = System.nanoTime();
for (int i = 0; i < 1000; i++) lab.latest(7);
System.out.println("breaker open:  1000 calls, " + (reached.get() - before) + " reached the lab, took less than 100 ms: " + ((System.nanoTime() - t) / 1_000_000 < 100));
mode[0] = 0; now[0] += 5_000;                                                                          // it recovers
System.out.println("recovered:     " + lab.latest(7));
```
**Output**:
```
normal:        LabResult[value=HB 14, live=true]
slow:          LabResult[value=HB 14, live=false]
      CLOSED → OPEN
slow:          LabResult[value=HB 14, live=false]
breaker open:  1000 calls, 0 reached the lab, took less than 100 ms: true
      OPEN → HALF_OPEN
      HALF_OPEN → CLOSED
recovered:     LabResult[value=HB 14, live=true]
```

Without the circuit breaker, these 1,000 calls would have waited 200 ms each: 200 seconds of thread time for nothing.

### Step 4: Prove It With a Test

The behaviour during a failure is a requirement like any other, so it gets a test:

```java
class LabFallback {
    private final RestClient http; private final Map<Long, String> last = new ConcurrentHashMap<>();
    LabFallback(RestClient.Builder b) { http = b.baseUrl("http://lab").build(); }
    String latest(long id) {
        try { String v = http.get().uri("/labs/{id}", id).retrieve().body(String.class); last.put(id, v); return v; }
        catch (HttpServerErrorException | ResourceAccessException e) { return last.containsKey(id) ? last.get(id) + " (old)" : "not available"; }
    }
}
class LabFallbackTest {
    RestClient.Builder builder = RestClient.builder();
    MockRestServiceServer lab = MockRestServiceServer.bindTo(builder).build();
    LabFallback client = new LabFallback(builder);

    @org.junit.jupiter.api.Test void showsTheLastValueAndMarksIt() {
        lab.expect(requestTo("http://lab/labs/7")).andRespond(withSuccess("HB 14", MediaType.TEXT_PLAIN));
        lab.expect(requestTo("http://lab/labs/7")).andRespond(withStatus(HttpStatus.SERVICE_UNAVAILABLE));
        client.latest(7);
        org.junit.jupiter.api.Assertions.assertEquals("HB 14 (old)", client.latest(7));
    }
    @org.junit.jupiter.api.Test void saysSoIfThereIsNoValue() {
        lab.expect(requestTo("http://lab/labs/8")).andRespond(withException(new IOException("connection reset")));
        org.junit.jupiter.api.Assertions.assertEquals("not available", client.latest(8));
    }
}
```
**Output**:
```
LabFallbackTest
  ✔ saysSoIfThereIsNoValue()
  ✔ showsTheLastValueAndMarksIt()
2 passed, 0 failed
```

### Step 5: The Way There

1. Gateway in front of the monolith; everything still goes to the monolith.
2. Build the signature service. The gateway sends `/api/signatures/**` there. Move the tables. Delete the old code.
3. The same for the laboratory import.
4. **Then stop and measure**: Are the releases faster? Is the morning load gone? If the answer is yes, perhaps no further cut is needed.

> [!TIP]
> **From Your Project**: You can adapt this workshop to a system you know. Use its real modules, but say clearly what is a **proposal** and what really exists. "In our project this was one application. If I had to split it, I would begin with …" is a strong and honest answer.

---

## 12. Practice — Solved

### 12.1 Task: Synchronous or Asynchronous?

| Situation | Answer | Reason |
|---|---|---|
| Check whether a bed is free before the admission | Synchronous | The answer decides about the next step |
| Inform billing about a discharge | Event | Nobody waits for the result |
| Load the patient name for a page | Synchronous, or a local copy | Needed immediately; read very often |
| Create a PDF report with 500 pages | Asynchronous: 202 and a status | Takes too long |
| Send an SMS | Queue | The provider may be down; nothing may be lost |
| Check a user's permission | Neither: it is in the token | No call at all is the best call |
| Show free beds on a wall screen in the ward | Event or push (SSE) | Asking every second would load the server for nothing |
| Import 50,000 laboratory values at night | File or queue, in groups | One HTTP call per value would take hours |
| Reserve the last bed | Synchronous | The user must know immediately whether it worked |

The question behind every line is the same: **does the caller need the answer to continue?**

### 12.2 Task: What Is Wrong Here?

```java
@Transactional
public void discharge(Long id) {
    Admission a = repo.findById(id).orElseThrow();
    a.setStatus(DISCHARGED);
    for (Medication m : a.getMedications())
        pharmacyClient.stop(m.getId());                         // HTTP
    billingClient.createInvoice(a);                             // HTTP POST
    mailClient.send(a.getPatient().getEmail(), "Goodbye");      // HTTP
}
```

| # | Problem | Better |
|---|---|---|
| 1 | HTTP calls inside a transaction hold the database connection | Calls outside, or events |
| 2 | A call for each medication: N+1 over the network | One call with a list of IDs |
| 3 | If billing fails, the database rolls back, but the pharmacy has already stopped the medicine | Saga with compensation (Day 18) |
| 4 | A repeated attempt creates a second invoice | Idempotency key |
| 5 | A failed mail prevents the discharge | Event after the commit |
| 6 | No timeout is visible | Configure each client |
| 7 | The whole entity `a` is sent to billing | An own, small DTO |

**The better design**: save the status and an event `PatientDischarged` in the same transaction (outbox). Pharmacy, billing and mail react on their own.

### 12.3 Task: Calculate the Retry Storm

```java
int layers = 3, attempts = 3;
System.out.println("calls to the last service for ONE click: " + (int) Math.pow(attempts, layers));

long[] wait = LongStream.iterate(100, w -> w * 2).limit(5).toArray();
System.out.println("backoff: " + Arrays.toString(wait) + " ms, together " + LongStream.of(wait).sum() + " ms");
System.out.println("user waits at most (5 retries, 1 s timeout each): " + (LongStream.of(wait).sum() + 6 * 1000) + " ms");
```
**Output**:
```
calls to the last service for ONE click: 27
backoff: [100, 200, 400, 800, 1600] ms, together 3100 ms
user waits at most (5 retries, 1 s timeout each): 9100 ms
```

So a retry needs a **total** limit as well. If the user has given up after five seconds, the sixth second is wasted.

### 12.4 Task: Which Size for a Bulkhead?

**Little's Law**: requests in progress = requests per second × duration in seconds.

```java
record Case(String name, double perSecond, double seconds) {}
for (var c : List.of(new Case("normal", 50, 0.1), new Case("peak", 100, 0.2), new Case("lab is slow", 100, 5)))
    System.out.printf("%-12s %3.0f/s × %.1f s = %.0f threads%n", c.name(), c.perSecond(), c.seconds(), c.perSecond() * c.seconds());
```
**Output**:
```
normal        50/s × 0.1 s = 5 threads
peak         100/s × 0.2 s = 20 threads
lab is slow  100/s × 5.0 s = 500 threads
```

A bulkhead of about 25 covers the peak with some reserve. In the third case, 500 threads would be necessary, and Tomcat has 200. This is the cascading failure from section 7.1 in numbers, and the reason why the limit must exist.

### 12.5 Task: Predict the Dependency Version

```
 app
 ├── a:1.0 ── b:1.0 ── json:2.17
 ├── c:1.0 ── json:2.15
 └── d:1.0 ── json:2.9
```

**Answer**: `json:2.15`. The paths through c and d have the same length (2), and **c was declared first**. Version 2.17 is newer but further away. If you write `json:2.17` in your own `dependencyManagement`, it wins, wherever it comes from.

A simulation of the rule:

```java
record Dep(String name, String version, List<Dep> needs) {}
static Map<String, String> resolve(List<Dep> direct) {
    var chosen = new LinkedHashMap<String, String>(); var queue = new ArrayDeque<>(direct);          // breadth-first = nearest first
    while (!queue.isEmpty()) { Dep d = queue.poll(); if (chosen.putIfAbsent(d.name(), d.version()) == null) queue.addAll(d.needs()); }
    return chosen;
}
var a = new Dep("a", "1.0", List.of(new Dep("b", "1.0", List.of(new Dep("json", "2.17", List.of())))));
var c = new Dep("c", "1.0", List.of(new Dep("json", "2.15", List.of())));
var d = new Dep("d", "1.0", List.of(new Dep("json", "2.9", List.of())));
System.out.println("a, c, d:             " + resolve(List.of(a, c, d)));
System.out.println("a, d, c:             " + resolve(List.of(a, d, c)));
System.out.println("json declared by us: " + resolve(List.of(a, c, d, new Dep("json", "2.17", List.of()))));
```
**Output**:
```
a, c, d:             {a=1.0, c=1.0, d=1.0, b=1.0, json=2.15}
a, d, c:             {a=1.0, d=1.0, c=1.0, b=1.0, json=2.9}
json declared by us: {a=1.0, c=1.0, d=1.0, json=2.17, b=1.0}
```

### 12.6 Task: Find the 12-Factor Violations

> "Our application writes PDFs to `/var/reports`. The administrator builds a JAR for test and another one for production, because the database address is in the code. The user's session is in memory, so the load balancer uses sticky sessions. Logs are in `/var/log/app.log`, and somebody logs in to the server to read them."

| Sentence | Factor | Better |
|---|---|---|
| PDFs in `/var/reports` | 6 Processes | Object storage |
| Address in the code | 3 Config | Environment variable |
| Two JARs | 5 Build, release, run | One artefact, two configurations |
| Session in memory | 6 Processes | Redis or token |
| Log files on the server | 11 Logs | Standard output, collected centrally |

### 12.7 Task: Answer in 90 Seconds: "Would You Use Microservices?"

> "It depends on the problem. I would start with a modular monolith: one deployment, but modules with clear borders and no access to each other's tables. That is fast to develop, and transactions are simple. I would separate a service if there is a concrete reason: a part with a very different load, a team that is blocked by the release of others, or slow external calls that endanger the rest. I would cut along business areas and not along technical layers, and each service gets its own data. I would also say what it costs: network errors, eventual consistency, tracing, more operation. If a company has no automatic deployment and no central logs, I would introduce these first."

### 12.8 Task: Design the Health of a Service

**Requirement**: the core needs its database. The laboratory service is optional. What should readiness say?

```java
enum Status { UP, DEGRADED, DOWN }
record Check(String name, boolean ok, boolean mandatory) {}
static Status health(List<Check> checks) {
    if (checks.stream().anyMatch(c -> !c.ok() && c.mandatory())) return Status.DOWN;
    return checks.stream().allMatch(Check::ok) ? Status.UP : Status.DEGRADED;
}
System.out.println(health(List.of(new Check("db", true, true),  new Check("lab", true, false))));
System.out.println(health(List.of(new Check("db", true, true),  new Check("lab", false, false))));
System.out.println(health(List.of(new Check("db", false, true), new Check("lab", true, false))));
```
**Output**:
```
UP
DEGRADED
DOWN
```

If the readiness of the core depended on the laboratory, a failure of the laboratory would remove **all** instances of the core from the load balancer. Only include what you really cannot work without. (More in Day 18.)

### 12.9 Task: Find Eight Problems in This POM

```xml
<project>
  <groupId>com.hospital</groupId>
  <artifactId>ward</artifactId>
  <version>1.0</version>
  <dependencies>
    <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-web</artifactId><version>3.3.4</version></dependency>
    <dependency><groupId>org.springframework</groupId><artifactId>spring-core</artifactId><version>5.3.20</version></dependency>
    <dependency><groupId>com.microsoft.sqlserver</groupId><artifactId>mssql-jdbc</artifactId><version>LATEST</version></dependency>
    <dependency><groupId>org.junit.jupiter</groupId><artifactId>junit-jupiter</artifactId><version>5.10.3</version></dependency>
    <dependency><groupId>jakarta.servlet</groupId><artifactId>jakarta.servlet-api</artifactId><version>6.0.0</version></dependency>
    <dependency><groupId>com.hospital</groupId><artifactId>old-lib</artifactId><version>1.0</version><scope>system</scope><systemPath>C:/libs/old.jar</systemPath></dependency>
  </dependencies>
  <repositories><repository><id>x</id><url>http://admin:secret@nexus/repo</url></repository></repositories>
</project>
```

| # | Problem | Better |
|---|---|---|
| 1 | `modelVersion` is missing | `4.0.0` |
| 2 | Spring 5.3 next to Boot 3.3 → `NoSuchMethodError` | Remove it; Boot brings the right version |
| 3 | No parent or BOM, versions by hand | `spring-boot-starter-parent` |
| 4 | `LATEST`: the build changes by itself | A fixed version; scope `runtime` |
| 5 | JUnit without `<scope>test</scope>` ends up in production | Add the scope |
| 6 | Servlet API without a scope collides with Tomcat's | Remove it, or `provided` |
| 7 | `system` scope with a path that exists on one computer only | Put the JAR into the company repository |
| 8 | Password in the POM, `http` | `settings.xml`, `https` |

Also missing: the Java version and the encoding, so the result depends on the computer.

### 12.10 Task: Separate a Table From the Monolith

**Requirement**: the table `signatures` moves to the new signature service, without downtime. Both systems must work during the change.

| Phase | Monolith | New service | Going back |
|---|---|---|---|
| 1. Hide | All access goes through one class `SignatureStore` | – | Easy |
| 2. Copy | Writes to the old table **and** sends an event | Loads old data once, then applies the events | Switch the events off |
| 3. Compare | Reads the old table | A job compares both every night | – |
| 4. Switch reading | `SignatureStore` calls the new service | Answers | Feature flag |
| 5. Switch writing | No longer writes itself | Owner of the data | Difficult from here on |
| 6. Clean up | Table and old code are deleted | – | – |

Foreign keys from other tables to `signatures` must be removed first. They become simple ID columns without a constraint.

**The most common mistake** is to write to both databases directly from the code (*dual write*). If the second write fails, they differ forever, and nobody notices. Use the outbox pattern (Day 18).

### 12.11 Task: A Supply Chain Control Tower

**Requirement**: a control tower shows shipments from five systems (warehouse, carriers, customs, orders, inventory). Some of them are often unavailable. The overview must be fast and never empty. How do you build it?

```
 Warehouse ──┐
 Carriers  ──┤   events or           ┌───────────────┐        ┌──────────────┐
 Customs   ──┼── regular import ───► │ Ingestion     │ ─────► │ READ MODEL   │ ◄── Overview page
 Orders    ──┤                       │ (idempotent)  │        │ one table,   │     (one query)
 Inventory ──┘                       └───────────────┘        │ "as of 10:42"│
                                                              └──────────────┘
```

| Decision | Reason |
|---|---|
| Do **not** call five systems for each page view | Availability 0.99⁵ = 95 %, and the slowest one decides |
| Copy the data into an own read model | One fast query |
| Show the time of the last update for each source | The user knows how old the value is |
| Make the import idempotent, with the ID of the source | The same message may arrive twice |
| One import for each source, with its own schedule and bulkhead | One broken source does not stop the others |

This is API composition replaced by a **materialized view**, and the entry to CQRS (Day 18).

> [!TIP]
> **From Your Project**: The Supply Chain Central Tower is an application of exactly this kind. Compare this sketch with what your project really did in SQL Server: staging tables, jobs, procedures, views. "We solved the same problem inside the database, and here is what I would do in a service landscape" is a very good answer, because it connects your experience with the new topic.

### 12.12 Task: Respect `Retry-After`

**Requirement**: if a service answers 429 or 503 with `Retry-After`, wait for exactly this time, but never longer than two seconds in total.

```java
static String getPolitely(RestClient client, String path) {
    long budget = 2_000;
    while (true) {
        try { return client.get().uri(path).retrieve().body(String.class); }
        catch (HttpStatusCodeException e) {
            int s = e.getStatusCode().value();
            if (s != 429 && s != 503) throw e;
            String h = e.getResponseHeaders() == null ? null : e.getResponseHeaders().getFirst("Retry-After");
            long wait = h == null ? 200 : Long.parseLong(h) * 1000;
            if (wait > budget) { System.out.println("  should wait " + wait + " ms, but only " + budget + " ms are left → give up"); throw e; }
            System.out.println("  " + s + ", wait " + wait + " ms"); Mini.sleep(wait); budget -= wait;
        }
    }
}
var builder = RestClient.builder(); var server = MockRestServiceServer.bindTo(builder).build(); var client = builder.build();
server.expect(ExpectedCount.once(), requestTo("/a")).andRespond(withStatus(HttpStatus.TOO_MANY_REQUESTS).header("Retry-After", "1"));
server.expect(ExpectedCount.once(), requestTo("/a")).andRespond(withSuccess("ok", MediaType.TEXT_PLAIN));
server.expect(ExpectedCount.once(), requestTo("/b")).andRespond(withStatus(HttpStatus.SERVICE_UNAVAILABLE).header("Retry-After", "60"));
System.out.println(getPolitely(client, "/a"));
try { getPolitely(client, "/b"); } catch (HttpStatusCodeException e) { System.out.println(e.getStatusCode()); }
```
**Output**:
```
  429, wait 1000 ms
ok
  should wait 60000 ms, but only 2000 ms are left → give up
503 SERVICE_UNAVAILABLE
```

The header can also contain a date instead of a number. A complete solution has to read both.

### 12.13 Task: Calls That Depend on Each Other

**Requirement**: load the patient first (100 ms). With the ward from the answer, load the bed plan (100 ms) and the doctors (100 ms). What is the shortest possible time?

```java
Function<String, Supplier<String>> remote = result -> () -> { Mini.sleep(100); return result; };
long t = System.nanoTime();
try (var pool = Executors.newVirtualThreadPerTaskExecutor()) {
    var patient = CompletableFuture.supplyAsync(remote.apply("Asha@ICU"), pool);
    var ward    = patient.thenApply(p -> p.split("@")[1]);
    var plan    = ward.thenApplyAsync(w -> remote.apply("plan of " + w).get(), pool);              // both start as soon as the ward is known
    var doctors = ward.thenApplyAsync(w -> remote.apply("doctors of " + w).get(), pool);
    System.out.println(plan.thenCombine(doctors, (a, b) -> a + " + " + b).join());
}
System.out.println("about " + Math.round((System.nanoTime() - t) / 1e8) * 100 + " ms");
```
**Output**:
```
plan of ICU + doctors of ICU
about 200 ms
```

**200 ms** and not 300: the length of the longest chain decides, and not the number of calls. If the bed plan accepted a patient ID instead of a ward, all three could run in parallel in 100 ms. Sometimes a better API is worth more than a faster server.

---

## 13. Common Mistakes & Anti-Patterns

### Mistake 1: Microservices From the First Day

The borders are not known yet, and every correction needs coordination between services. ✅ Modular monolith first.

### Mistake 2: A Shared Database

Two services on the same tables are one application with two deployments. ✅ Own data, access through the API or events.

### Mistake 3: The Distributed Monolith

If a feature always needs a release of four services in the right order, the cut is wrong. ✅ Merge what changes together.

### Mistake 4: No Timeout

```java
String url = Mini.start(Map.of("/slow", () -> { Mini.sleep(1500); return "200 late"; }));
long t = System.nanoTime();
new RestTemplate().getForObject(url + "/slow", String.class);
System.out.println("waited longer than 1.4 s without any complaint: " + ((System.nanoTime() - t) / 1_000_000 > 1400));
```
**Output**:
```
waited longer than 1.4 s without any complaint: true
```

It would also have waited for an hour. ✅ Connect and read timeout for every client.

### Mistake 5: Retrying Everything

Repeating a POST creates duplicates, and repeating a 400 is useless. ✅ Only temporary errors and idempotent calls, with backoff and jitter.

### Mistake 6: Business Logic in the Gateway

Then every team needs a gateway release. ✅ Only technical tasks.

### Mistake 7: Long Synchronous Chains

A → B → C → D → E has the availability of all five multiplied, and the sum of all times. ✅ Events, local copies, parallel calls.

### Mistake 8: One Library With All Entities for All Services

`hospital-common.jar` with 80 entities couples all services again: a new field means a release of everything. ✅ Each service has its own model. Share only technical helpers.

### Mistake 9: Versions Scattered Over 20 POMs

Four modules with four versions of the same library. ✅ `dependencyManagement` in the parent, or a BOM.

### Mistake 10: `mvn clean install -DskipTests` as a Habit

The build is green, and nobody knows whether the application works. ✅ `mvn verify`; if the tests are too slow, repair the tests (Day 16).

---

## 14. Interview Questions & Answers

### Category A: Architecture (10 Questions)

---

**Q1 🟢: What is the difference between a monolith and microservices?**

**Answer**: A monolith is built and deployed as one unit with one database. Microservices are small services by business area, each with its own data and its own deployment. A monolith is simpler; microservices allow independent releases and scaling, but bring the problems of distributed systems.

---

**Q2 🟡: When would you not use microservices?**

**Answer**: With a small team, a new product whose borders are unknown, or without automated deployment and monitoring. Then the effort is larger than the benefit, and a modular monolith is the better choice.

---

**Q3 🟡: How do you decide where to cut?**

**Answer**: Along business capabilities and bounded contexts. I look at what changes together, what needs one transaction, and which team is responsible. If a requirement usually touches one service, the cut is good.

---

**Q4 🟡: What is a bounded context?**

**Answer**: A term from Domain-Driven Design: an area in which a model and its words have one clear meaning. "Patient" means something different at the ward than in billing. Each context has its own model, and only the ID connects them.

---

**Q5 🟡: Why should each service have its own database?**

**Answer**: Otherwise the tables are a hidden interface, and nobody can change them without breaking others. The price is that joins and transactions across services are no longer possible.

---

**Q6 🟡: What is the Strangler Fig pattern?**

**Answer**: Replacing a monolith piece by piece. A proxy in front sends more and more paths to new services, until the old system is empty. The risk is small, because each step can be taken back.

---

**Q7 🔴: What is a distributed monolith, and how do you recognise it?**

**Answer**: Services that can only be deployed together, share a database or a library with entities, and call each other in long chains. It has the disadvantages of both worlds. The remedy is often to merge services again.

---

**Q8 🟡: What is a modular monolith?**

**Answer**: One deployment, but with strict modules that talk only through interfaces or events and do not use each other's tables. It keeps the simple operation and prepares the borders for a later separation.

---

**Q9 🟡: What is Conway's Law?**

**Answer**: Systems reflect the communication structure of the organisation. For microservices this means: teams by business area that own a service completely, and not teams by technical layer.

---

**Q10 🟡: Explain the CAP theorem.**

**Answer**: During a network partition, a distributed system can either stay consistent and refuse some requests, or stay available and perhaps return old data. Partition tolerance is not optional. Eureka chooses availability, Consul and etcd choose consistency.

### Category B: Communication and Gateway (12 Questions)

---

**Q11 🟢: What is the difference between synchronous and asynchronous communication?**

**Answer**: Synchronous: the caller waits, and both must be running. Asynchronous: the caller leaves a message and continues, and the receiver processes it when it can. I use synchronous calls if I need the answer now, and events for "this has happened".

---

**Q12 🟡: What is gRPC, and when do you use it?**

**Answer**: Remote calls over HTTP/2 with a binary format and a contract in a `.proto` file from which the code is generated. It is fast and supports streaming. I would use it between internal services with many small calls, and REST for public APIs.

---

**Q13 🟢: What does an API gateway do?**

**Answer**: It is the single entrance: routing, authentication, rate limits, load balancing, correlation IDs, TLS. Business logic does not belong there.

---

**Q14 🟡: What are routes, predicates and filters in Spring Cloud Gateway?**

**Answer**: A route is a target with an ID. Predicates decide whether the route applies, for example by path or header. Filters change the request or the response, for example remove a path prefix or add a circuit breaker.

---

**Q15 🟡: What is a Backend for Frontend?**

**Answer**: An own small backend for each kind of client. The mobile app gets exactly the data it needs in one call, and the web client gets something else. It can also keep the tokens on the server.

---

**Q16 🟡: What is the difference between an API gateway and a service mesh?**

**Answer**: The gateway handles the traffic from outside: routing, login, limits. A mesh handles the traffic between the services, with a proxy next to each one: encryption, retries, metrics. They complement each other.

---

**Q17 🟢: What is the difference between `RestTemplate`, `RestClient`, `WebClient` and Feign?**

**Answer**: `RestTemplate` is the classic, blocking client. `RestClient` is its modern, fluent successor since Spring 6.1. `WebClient` is reactive and non-blocking. Feign and `@HttpExchange` are declarative: I write an interface, and the implementation is generated.

---

**Q18 🔴: A page needs data from five services. How do you build it?**

**Answer**: A composing service or a BFF calls them in parallel, with a timeout for each. I decide which parts are mandatory and which are optional and get a fallback. If the page is read very often, I build a read model that is updated by events.

---

**Q19 🟢: Which timeouts do you set for an HTTP client?**

**Answer**: The connect timeout, about one second, and the read timeout, a little above the slowest normal answer. The default is often no limit. In a chain, the inner timeouts are shorter than the outer ones.

---

**Q20 🟡: How do you pass the token and the request ID on to the next service?**

**Answer**: With an interceptor on the client that sets the headers for each request. In the gateway, a global filter creates the request ID if there is none. For traces, Micrometer does this automatically.

---

**Q21 🔴: Is it enough if the gateway checks the token?**

**Answer**: No. Somebody inside the network could call the services directly, and the gateway does not know the rules for the data. The gateway checks early, and each service checks the signature and its own permissions.

---

**Q22 🔴: How do you change an API without breaking the clients?**

**Answer**: Expand and contract: add the new field, let the clients switch, and remove the old one only when nobody uses it. Contract tests in the build show who would break. New enum values are a frequently forgotten breaking change.

### Category C: Discovery and Configuration (7 Questions)

---

**Q23 🟢: Why do you need service discovery?**

**Answer**: Instances get new addresses with every start and every scaling. They register under a name, and callers ask the registry for the current addresses.

---

**Q24 🟡: What is the difference between client-side and server-side discovery?**

**Answer**: Client-side: the caller gets a list from the registry and chooses itself, as with Eureka and Spring Cloud LoadBalancer. Server-side: the caller uses a fixed name, and a load balancer chooses, as with a Kubernetes Service.

---

**Q25 🔴: What is the self-preservation mode of Eureka?**

**Answer**: If too many heartbeats are missing at the same time, Eureka assumes a network problem and stops removing instances. Callers may get dead addresses, but not an empty list. So timeouts and retries are still necessary.

---

**Q26 🟡: Do you need Eureka in Kubernetes?**

**Answer**: No. A Kubernetes Service offers a stable DNS name and distributes the requests over the pods that are ready. Eureka would be a second system for the same task.

---

**Q27 🟡: What is Spring Cloud Config, and how do you change values at runtime?**

**Answer**: A server that delivers configuration from a Git repository to all services. After a change, `/actuator/refresh` creates the beans with `@RefreshScope` again. Spring Cloud Bus distributes the refresh to all instances.

---

**Q28 🔴: You get an `UnknownHostException: patient-service`. What is wrong?**

**Answer**: The name was treated as a real host. Usually `@LoadBalanced` is missing on the builder, or the client was created with `new` and not with the injected builder. In Kubernetes, the name of the Service or the namespace is wrong.

---

**Q29 🟢: What replaced `bootstrap.yml`?**

**Answer**: `spring.config.import=configserver:…` in the normal `application.yml`, since Spring Boot 2.4.

### Category D: Resilience and Load Balancing (13 Questions)

---

**Q30 🟡: Explain the states of a circuit breaker.**

**Answer**: CLOSED: calls pass, and failures are counted. If the rate reaches the threshold, it becomes OPEN, and calls fail immediately. After a waiting time it is HALF_OPEN and lets a few test calls through. If they succeed, it closes; if not, it opens again.

---

**Q31 🟡: What is the difference between retry and circuit breaker?**

**Answer**: A retry is optimistic: the error was short, I try again. A circuit breaker is pessimistic: the service has a real problem, I stop calling. They are used together, with the retry outside, so that it stops when the breaker is open.

---

**Q32 🟡: What is a bulkhead?**

**Answer**: A limit for the number of simultaneous calls to one service, with a semaphore or an own thread pool. A slow service can then occupy only its share of the threads and not all of them.

---

**Q33 🟡: What is the difference between a rate limiter and a bulkhead?**

**Answer**: A rate limiter limits calls per time and mainly protects the called service. A bulkhead limits simultaneous calls and protects the threads of the caller.

---

**Q34 🔴: When is a fallback dangerous?**

**Answer**: If the user takes the replacement for the truth, for example "no allergies" when the service did not answer. Then an honest error is better. Old values must be marked with their time.

---

**Q35 🟡: Why do you need jitter in a retry?**

**Answer**: Without it, all clients that failed at the same time also try again at the same time, and the service gets the next peak. A random part spreads the attempts.

---

**Q36 🔴: You use `@Retry` and `@CircuitBreaker` with a fallback, but nothing is retried. Why?**

**Answer**: By default the retry is outside and the circuit breaker inside. The fallback on the breaker turns the exception into a normal result, so the retry never sees a failure. The fallback belongs on the retry.

---

**Q37 🔴: One service is slow, and the whole system stops. Explain why and how you prevent it.**

**Answer**: The threads of the callers wait for the slow service until the pool is empty. Then they do not answer either, and the problem moves upwards. I prevent it with short timeouts, a bulkhead, a circuit breaker with a fallback, and asynchronous communication where possible.

---

**Q38 🔴: What is the difference between a timeout of 2 seconds and a deadline of 2 seconds?**

**Answer**: A timeout applies to one call. If a request makes four calls, the user may wait 8 seconds. A deadline is one budget for the whole request and is passed on, so each call gets only the time that is left.

---

**Q39 🟢: Which load balancing strategies do you know?**

**Answer**: Round robin, weighted, least connections, random, IP hash and consistent hashing. Round robin is the default. Least connections is better if the duration of requests is very different.

---

**Q40 🔴: How do you stop an instance without errors for the users?**

**Answer**: First it reports that it is not ready, then it waits until the load balancer has noticed, then it finishes the running requests, and only then it stops. In Spring Boot: `server.shutdown=graceful`, plus a short waiting time before that in Kubernetes.

---

**Q41 🟡: What are the disadvantages of sticky sessions?**

**Answer**: The load is unevenly distributed, scaling down loses sessions, and so does a crash. It is better to keep the server stateless with tokens, or to store sessions in Redis.

---

**Q42 🟡: What is the 12-factor app? Name the most important factors.**

**Answer**: Twelve rules for cloud applications. The most important for me: configuration in the environment, stateless processes, one artefact for all environments, fast start and clean stop, logs as a stream, and similar environments.

### Category E: Maven (8 Questions)

---

**Q43 🟢: What are the phases of the Maven lifecycle?**

**Answer**: validate, compile, test, package, verify, install, deploy. Calling one phase runs all phases before it. The work is done by plugin goals that are bound to the phases.

---

**Q44 🟡: What is a SNAPSHOT version?**

**Answer**: A version in development that may change at any time. Maven looks for newer ones regularly. A release never changes. Production must only contain releases.

---

**Q45 🟡: What is the difference between a Maven profile and a Spring profile?**

**Answer**: A Maven profile changes the build, a Spring profile changes the behaviour at startup. For different environments I use Spring profiles or environment variables, so that the same JAR runs everywhere.

---

**Q46 🟢: What is the difference between `install` and `deploy`?**

**Answer**: `install` copies the artefact to the local repository on my computer. `deploy` uploads it to the shared repository of the company.

---

**Q47 🟡: Explain the dependency scopes.**

**Answer**: `compile` is the default and is available everywhere. `provided` is needed for compiling but comes from the server. `runtime` is only needed for running, for example a JDBC driver. `test` is only for tests. `import` brings in a BOM.

---

**Q48 🟡: What is the difference between `dependencies` and `dependencyManagement`?**

**Answer**: `dependencies` adds libraries to the module and its children. `dependencyManagement` only fixes versions. A child must still declare the dependency, but without a version.

---

**Q49 🟡: What is a BOM?**

**Answer**: A POM that contains only versions which fit together, for example `spring-boot-dependencies`. I import it with type `pom` and scope `import` in `dependencyManagement`. After that I declare the libraries without versions.

---

**Q50 🔴: You get a `NoSuchMethodError` at runtime, but the code compiles. What do you do?**

**Answer**: It is probably a version conflict between transitive dependencies. I look at `mvn dependency:tree -Dverbose`, find who brings the old version, and fix the right one in `dependencyManagement` or exclude the wrong one. Maven takes the nearest version and not the newest.

### Category F: Predict the Output (10 Questions)

---

**Q51 🟡: Predict the output — a template variable:**
```java
String url = Mini.start(Map.of("/patients/a b", () -> "200 found"));
var client = RestClient.create(url);
System.out.println(client.get().uri("/patients/{n}", "a b").retrieve().body(String.class));
```
**Answer**:
```
found
```

The value is encoded to `a%20b` automatically, and the server decodes it. This is why you use variables and not string concatenation.

---

**Q52 🔴: Predict the output — a 404 as an `Optional`:**
```java
String url = Mini.start(Map.of());
var client = RestClient.create(url);
try { System.out.println(Optional.ofNullable(client.get().uri("/x").retrieve().body(String.class))); }
catch (RestClientException e) { System.out.println(e.getClass().getSimpleName()); }
```
**Answer**:
```
NotFound
```

`retrieve()` throws an exception for every 4xx and 5xx. The `Optional` never comes into play.

---

**Q53 🔴: Predict the output — nobody reads the answer:**
```java
var n = new AtomicInteger();
String url = Mini.start(Map.of("/count", () -> { n.incrementAndGet(); return "200 ok"; }));
var client = RestClient.create(url);
client.get().uri("/count").retrieve();
System.out.print(n.get() + " ");
client.get().uri("/count").retrieve().toBodilessEntity();
System.out.println(n.get());
```
**Answer**:
```
1 2
```

In Spring 6.1, which was used here, `retrieve()` alone already sends the request, but the answer is never read and the connection is not returned properly. Newer versions send it only when you ask for the result. In both cases the code is wrong: always finish with `body(…)`, `toEntity(…)` or `toBodilessEntity()`.

---

**Q54 🟡: Predict the output — the circuit breaker:**
```java
var cb = new CircuitBreaker(2, 0.5, 1000, 1, () -> 0);
int[] n = {0};
Supplier<String> bad = () -> { n[0]++; throw new IllegalStateException(); };
for (int i = 0; i < 5; i++) cb.call(bad, () -> "f");
System.out.println("reached: " + n[0]);
```
**Answer**:
```
      CLOSED → OPEN
reached: 2
```

After two failures, the window is full and the breaker opens. The clock never moves, so it stays open.

---

**Q55 🟡: Predict the output — the number of attempts:**
```java
int[] n = {0};
Supplier<Integer> s = () -> { n[0]++; throw new IllegalStateException(); };
int max = 3;
for (int attempt = 1; attempt <= max; attempt++) try { s.get(); } catch (IllegalStateException e) { }
System.out.println(n[0]);
```
**Answer**:
```
3
```

`max-attempts: 3` means three calls in total: the first one and two repetitions. In some libraries the number means only the repetitions, so read the documentation.

---

**Q56 🔴: Predict the output — modulo with a negative hash:**
```java
String[] servers = {"A", "B", "C"};
String key = "polygenelubricants";
System.out.println(key.hashCode() + " " + Math.abs(key.hashCode()) % 3 + " " + Math.floorMod(key.hashCode(), 3));
```
**Answer**:
```
-2147483648 -2 1
```

The hash is `Integer.MIN_VALUE`, and `Math.abs` of it is still negative. As an array index, the result would throw an exception. `Math.floorMod` is always correct.

---

**Q57 🟡: Predict the output — parallel calls:**
```java
var pool = Executors.newFixedThreadPool(1);
long t = System.nanoTime();
var a = CompletableFuture.runAsync(() -> Mini.sleep(200), pool);
var b = CompletableFuture.runAsync(() -> Mini.sleep(200), pool);
CompletableFuture.allOf(a, b).join();
System.out.println(Math.round((System.nanoTime() - t) / 1e8) * 100 + " ms");
pool.shutdown();
```
**Answer**:
```
400 ms
```

`CompletableFuture` alone does not make anything parallel. With one thread, the tasks run one after the other.

---

**Q58 🔴: Predict the output — the timeout of a future:**
```java
var finished = new AtomicBoolean();
var f = CompletableFuture.supplyAsync(() -> { Mini.sleep(300); finished.set(true); return "result"; }).completeOnTimeout("fallback", 100, TimeUnit.MILLISECONDS);
System.out.print(f.join() + " ");
Mini.sleep(400);
System.out.println(finished.get());
```
**Answer**:
```
fallback true
```

The caller gets the fallback, but the work **continues** in the background. A timeout frees the caller and not the thread. The client below needs its own timeout.

---

**Q59 🟡: Predict the output — comparing versions:**
```java
System.out.println("1.10.0".compareTo("1.9.3") > 0);
System.out.println(Arrays.compare(Stream.of("1.10.0".split("\\.")).mapToInt(Integer::parseInt).toArray(), Stream.of("1.9.3".split("\\.")).mapToInt(Integer::parseInt).toArray()) > 0);
```
**Answer**:
```
false
true
```

As text, `"1.10"` comes before `"1.9"`, because `'1'` is smaller than `'9'`. Versions must be compared as numbers.

---

**Q60 🔴: Predict the output — the environment wins:**
```java
@SpringBootApplication class Demo2 {}
System.setProperty("ward.name", "system property");
var env = new SpringApplicationBuilder(Demo2.class).web(WebApplicationType.NONE).bannerMode(Banner.Mode.OFF).properties("ward.name=default property").run("--ward.name=command line").getEnvironment();
System.out.println(env.getProperty("ward.name"));
```
**Answer**:
```
command line
```

Command line arguments beat system properties, those beat environment variables, and those beat the files. Default properties are the weakest (Day 14).

---

> [!TIP]
> **Day 17 Completion Checklist** ✅
> - [ ] Can compare monolith and microservices with five criteria
> - [ ] Can say when **not** to use microservices
> - [ ] Can explain bounded context and own database per service
> - [ ] Can describe the Strangler Fig pattern step by step
> - [ ] Know the difference between synchronous and asynchronous, with examples
> - [ ] Can calculate the availability of a chain
> - [ ] Know `RestTemplate`, `RestClient`, `WebClient`, `@HttpExchange`, Feign
> - [ ] Always set connect and read timeouts
> - [ ] Know the tasks of an API gateway: routes, predicates, filters
> - [ ] Can explain Eureka: registration, heartbeat, self-preservation
> - [ ] Know what Kubernetes offers instead
> - [ ] Can explain the Config Server and `@RefreshScope`
> - [ ] Can draw the three states of a circuit breaker
> - [ ] Know the rules for retries: idempotent, backoff, jitter, one place
> - [ ] Can explain bulkhead vs rate limiter
> - [ ] Know the order of the Resilience4j aspects and the fallback trap
> - [ ] Can compare four load balancing strategies
> - [ ] Can explain the 12 factors with examples
> - [ ] Know the Maven lifecycle, scopes, "nearest wins" and `dependencyManagement`
> - [ ] Can explain each step of the hospital workshop
> - [ ] Can predict the output for every question in Category F

---

**Tomorrow (Day 18)**: Microservices Part 2 — saga, CQRS, event sourcing, Kafka and RabbitMQ, tracing, central logging, health checks, Docker, Kubernetes, CI/CD, and Git from the basics to `reflog` 🚀
