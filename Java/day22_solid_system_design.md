# 📘 Day 22 — SOLID, System Design Basics & Dynamic Programming

**Duration**: ~5.5 hours
**Goal**: Explain each SOLID principle with bad and good code, know the building blocks of a scalable system, design a URL shortener and a parking lot in front of an interviewer, and solve the classic dynamic programming problems (stretch).

---

## 📑 Table of Contents

1. [SOLID](#1-solid)
   - 1.1 Overview · 1.2 Single Responsibility · 1.3 Open/Closed · 1.4 Liskov Substitution · 1.5 Interface Segregation · 1.6 Dependency Inversion · 1.7 SOLID in a Spring Application
2. [Other Principles](#2-other-principles)
   - 2.1 DRY, KISS, YAGNI · 2.2 Coupling and Cohesion · 2.3 Law of Demeter
3. [Building Blocks of a System](#3-building-blocks-of-a-system)
   - 3.1 Layered Architecture · 3.2 MVC, MVP, MVVM · 3.3 Scaling · 3.4 Load Balancing · 3.5 Caching: Where and How
   - 3.6 Eviction: LRU, LFU, FIFO · 3.7 Problems With Caches · 3.8 Redis and CDN · 3.9 Replication · 3.10 Sharding
   - 3.11 CAP · 3.12 Message Queues · 3.13 Rate Limiting · 3.14 SQL or NoSQL · 3.15 Estimating · 3.16 Availability
4. [The System Design Interview](#4-the-system-design-interview)
5. [Design: a URL Shortener](#5-design-a-url-shortener)
6. [Design: a Parking Lot](#6-design-a-parking-lot)
7. [Design: Appointment Booking in a Hospital](#7-design-appointment-booking-in-a-hospital)
8. [Dynamic Programming (Stretch)](#8-dynamic-programming-stretch)
   - 8.1 The Idea · 8.2 One Dimension · 8.3 Coins and Knapsack · 8.4 Two Strings · 8.5 Sequences and Grids · 8.6 Which Pattern?
9. [Greedy Algorithms (Stretch)](#9-greedy-algorithms-stretch)
10. [Practice — Solved](#10-practice--solved)
    - 10.1 – 10.12 Tasks and Small Designs · 10.13 Design a Small Online Shop · 10.14 Design a Task Scheduler
11. [Common Mistakes & Anti-Patterns (10)](#11-common-mistakes--anti-patterns)
12. [Interview Questions & Answers (60+)](#12-interview-questions--answers)

> [!NOTE]
> Every output in this file comes from running the code on Java 21. Redis, a CDN and real load balancers were **not run here**. Their behaviour is shown with small simulations in plain Java.

---

## 1. SOLID

### 1.1 Overview

Five principles for classes that are easy to change. Software is read and changed much more often than it is written.

| | Principle | In one sentence | Warning sign |
|---|---|---|---|
| **S** | Single Responsibility | A class has only one reason to change | "and" in the description of the class |
| **O** | Open/Closed | Open for extension, closed for modification | A `switch` on the type that grows |
| **L** | Liskov Substitution | A subtype can be used wherever the base type is expected | `UnsupportedOperationException`, `instanceof` |
| **I** | Interface Segregation | Nobody should depend on methods that they do not use | Empty methods in an implementation |
| **D** | Dependency Inversion | Depend on abstractions and not on details | `new` for services inside of business code |

### 1.2 Single Responsibility

❌ This class changes if the registration rule changes, **and** if the mail text changes, **and** if the table changes:

```java
class UserService {
    void register(String name, String mail) {
        if (!mail.contains("@")) throw new IllegalArgumentException("mail");
        System.out.println("INSERT INTO users …");          // database
        System.out.println("SMTP: Welcome " + name);        // mail
        System.out.println("LOG file: registered");         // audit
    }
}
```

✅ Each class has one task. The service only coordinates:

```java
record User(String name, String mail) {}
class UserValidator {
    void check(User u) {
        if (!u.mail().contains("@")) throw new IllegalArgumentException("not a mail address: " + u.mail());
    }
}
interface UserRepository { void save(User u); }
interface WelcomeMail { void send(User u); }

class UserService {
    private final UserValidator validator;
    private final UserRepository users;
    private final WelcomeMail mail;
    UserService(UserValidator v, UserRepository r, WelcomeMail m) { validator = v; users = r; mail = m; }
    void register(User u) {
        validator.check(u);
        users.save(u);
        mail.send(u);
    }
}
var saved = new ArrayList<User>();
var service = new UserService(new UserValidator(), saved::add, u -> System.out.println("mail to " + u.mail()));
service.register(new User("Asha", "asha@example.com"));
try {
    service.register(new User("Ravi", "ravi"));
} catch (IllegalArgumentException e) { System.out.println(e.getMessage()); }
System.out.println(saved.size() + " user saved");
```
**Output**:
```
mail to asha@example.com
not a mail address: ravi
1 user saved
```

**Where is the limit?** "One responsibility" does not mean "one method". Ask: **who** asks for changes? The accounting department wants another calculation, the marketing department another mail text. Two groups of people, so two classes. If a change always affects both parts together, leave them together.

### 1.3 Open/Closed

❌ Every new way of payment changes this tested class:

```java
double fee(String type, double amount) {
    if (type.equals("CARD")) return amount * 0.02;
    if (type.equals("UPI")) return 0;
    // the next one here … and in three other methods
    throw new IllegalArgumentException(type);
}
```

✅ A new way of payment is a new class. The existing code stays unchanged:

```java
interface PaymentMethod { String name(); double fee(double amount); }
record Card() implements PaymentMethod {
    public String name() { return "CARD"; }
    public double fee(double a) { return a * 0.02; }
}
record Upi() implements PaymentMethod {
    public String name() { return "UPI"; }
    public double fee(double a) { return 0; }
}

class Cashier {                                             // closed: it never changes again
    private final Map<String, PaymentMethod> methods = new TreeMap<>();
    Cashier(List<PaymentMethod> all) { all.forEach(m -> methods.put(m.name(), m)); }
    double total(String method, double amount) { return amount + methods.get(method).fee(amount); }
}
// the extension
record NetBanking() implements PaymentMethod {
    public String name() { return "NET"; }
    public double fee(double a) { return 5; }
}

var cashier = new Cashier(List.of(new Card(), new Upi(), new NetBanking()));
for (String m : List.of("CARD", "UPI", "NET")) System.out.print(m + " " + cashier.total(m, 1000) + "  ");
System.out.println();
```
**Output**:
```
CARD 1020.0  UPI 1000.0  NET 1005.0  
```

Strategy, decorator, template method and observer (Day 21) are the tools for this principle.

**Do not overdo it.** You cannot be open for every change. Create the extension point where changes really happen. The first `if` is allowed.

### 1.4 Liskov Substitution

"If it looks like a duck and quacks like a duck, but needs batteries, you have the wrong abstraction."

The classic example: mathematically, a square is a rectangle. In code, it is not:

```java
class Rectangle {
    protected int w, h;
    void setWidth(int w) { this.w = w; }
    void setHeight(int h) { this.h = h; }
    int area() { return w * h; }
}
class Square extends Rectangle {
    @Override void setWidth(int x) { w = h = x; }           // changes the height as well: surprise!
    @Override void setHeight(int x) { w = h = x; }
}
static String resize(Rectangle r) {                         // correct for every rectangle
    r.setWidth(5); r.setHeight(4);
    return r.getClass().getSimpleName() + ": expected 20, got " + r.area();
}
System.out.println(resize(new Rectangle()));
System.out.println(resize(new Square()));
```
**Output**:
```
Rectangle: expected 20, got 20
Square: expected 20, got 16
```

✅ No inheritance between the two, and immutable objects:

```java
sealed interface Shape permits Rect, Sq { int area(); }
record Rect(int w, int h) implements Shape {
    public int area() { return w * h; }
    Rect withWidth(int x) { return new Rect(x, h); }
}
record Sq(int side) implements Shape { public int area() { return side * side; } }
System.out.println(Stream.of(new Rect(5, 4), new Sq(5)).mapToInt(Shape::area).sum());
```
**Output**:
```
45
```

**The rules for a subclass:**

| Rule | Violation |
|---|---|
| Do not demand **more** (preconditions) | The base accepts `null`, the subclass throws an exception |
| Do not deliver **less** (postconditions) | The base always returns a list, the subclass sometimes `null` |
| Do not break what always holds (invariants) | A "read-only" type gets a setter |
| No new checked exceptions | The compiler already forbids this |

There is a violation in the JDK itself: `List.of(1).add(2)` throws an `UnsupportedOperationException`, although `List` promises `add`.

```java
static void addDefault(List<String> wards) { wards.add("OPD"); }
var ok = new ArrayList<>(List.of("ICU")); addDefault(ok); System.out.println(ok);
try {
    addDefault(List.of("ICU"));
} catch (UnsupportedOperationException e) { System.out.println("a List that is not a full List"); }
```
**Output**:
```
[ICU, OPD]
a List that is not a full List
```

### 1.5 Interface Segregation

❌ One large interface forces a simple printer to lie:

```java
interface MultiFunctionDevice { void print(String d); void scan(String d); void fax(String d); }
class SimplePrinter implements MultiFunctionDevice {
    public void print(String d) { /* ok */ }
    public void scan(String d) { throw new UnsupportedOperationException(); }  // ❌ and Liskov is broken, too
    public void fax(String d) { }  // ❌ even worse: silently does nothing
}
```

✅ Small interfaces by ability. A class takes what it can really do:

```java
interface Signable { String sign(String by); }
interface Printable { String print(); }
interface Exportable { String toCsv(); }

record ConsentForm(String patient) implements Signable, Printable {
    public String sign(String by) { return patient + " signed by " + by; }
    public String print() { return "consent of " + patient; }
}
record LabReport(String patient, double hb) implements Printable, Exportable {
    public String print() { return patient + ": Hb " + hb; }
    public String toCsv() { return patient + ";" + hb; }
}
// needs both abilities
static <T extends Signable & Printable> String signAndPrint(T doc) {
    return doc.sign("Dr. Rao") + " / " + doc.print();
}

System.out.println(signAndPrint(new ConsentForm("Asha")));
System.out.println(Stream.of(new LabReport("Asha", 13.5), new LabReport("Ravi", 14))
        .map(Exportable::toCsv).toList());
// signAndPrint(new LabReport(…)) does not compile: a report cannot be signed
```
**Output**:
```
Asha signed by Dr. Rao / consent of Asha
[Asha;13.5, Ravi;14.0]
```

In Spring Data, `Repository`, `CrudRepository` and `JpaRepository` are such steps. If a class may only read, let your interface extend the empty `Repository` and declare only the reading methods.

### 1.6 Dependency Inversion

```
 ❌ OrderService ───────► StripePayment            the business logic depends on a detail

 ✅ OrderService ──► PaymentGateway ◄── StripePayment
                      (interface)   ◄── TestPayment      both depend on the abstraction
```

```java
interface PaymentGateway { boolean pay(double amount); }  // belongs to the BUSINESS side and speaks its language

class OrderService {
    private final PaymentGateway gateway;
    OrderService(PaymentGateway gateway) { this.gateway = gateway; }
    String order(double amount) { return gateway.pay(amount) ? "ordered" : "payment refused"; }
}
class StripePayment implements PaymentGateway {
    public boolean pay(double a) { System.out.println("  calls the provider: " + a); return true; }
}

System.out.println(new OrderService(new StripePayment()).order(99));
System.out.println(new OrderService(a -> a < 50).order(99));                // in a test: one lambda, no network
```
**Output**:
```
  calls the provider: 99.0
ordered
payment refused
```

Three terms that are often confused:

| Term | Meaning |
|---|---|
| Dependency **Inversion** | The **principle**: both sides depend on an abstraction |
| Dependency **Injection** | The **technique**: the dependency comes from outside, for example over the constructor |
| **Inversion of Control** | The general **idea**: the framework calls you and creates the objects |

You can inject a concrete class. This is injection without inversion.

### 1.7 SOLID in a Spring Application

| Principle | You already see it in | You break it with |
|---|---|---|
| **S** | Controller, service, repository, `@RestControllerAdvice` for errors | A controller with SQL, a service with 40 methods |
| **O** | A new `Converter`, `Filter` or `HealthIndicator` bean extends Spring without a change | `if (type.equals(…))` in the service |
| **L** | Every `DataSource` works with `JdbcTemplate` | A subclass of a service that forbids methods |
| **I** | `CrudRepository`, `PagingAndSortingRepository`, `ApplicationRunner` | `CommonService` with everything for everybody |
| **D** | Constructor injection of interfaces | `new RestTemplate()` in the middle of a method |

How do you find a class with too many tasks? Count what it needs. Seven constructor parameters are a sign of several responsibilities. This is a reason to like constructor injection: the problem becomes **visible**. With `@Autowired` on fields, nobody notices it.

```java
static String smell(Class<?> c) {
    int needs = c.getDeclaredConstructors()[0].getParameterCount();
    return c.getSimpleName() + " needs " + needs + (needs > 5 ? " → split it?" : " → ok");
}
class AdmissionService { AdmissionService(Object patients, Object beds, Object events) { } }
class PatientService {
    PatientService(Object repo, Object mail, Object pdf, Object audit, Object billing, Object lab,
            Object sms) { }
}
System.out.println(smell(AdmissionService.class) + "\n" + smell(PatientService.class));
```
**Output**:
```
AdmissionService needs 3 → ok
PatientService needs 7 → split it?
```

With ArchUnit, such rules can run as a test, for example "no class in `controller` may use a class from `repository`".

> [!TIP]
> **From Your Project**: Prepare one sentence per principle from the Healthcare project. The story bank offers: **S** – notifications moved out of `PatientService`; **O** – a new scoring class per assessment type; **L** – every `Assessment` subtype works in the same process; **I** – `Signable` and `Printable` instead of one large document interface; **D** – services know only repository interfaces, therefore tests can use mocks. Tell only what was really like this. For the rest, "today I would do it like this" is a perfectly good answer.

---

## 2. Other Principles

### 2.1 DRY, KISS, YAGNI

| Principle | Says | Typical violation | Exaggeration |
|---|---|---|---|
| **DRY** – Don't Repeat Yourself | Each piece of **knowledge** exists once | The rule "adult from 18" stands in five classes | Joining things that only **look** alike by accident |
| **KISS** – Keep It Simple | Take the simplest solution that works | Reflection where an `if` is enough | Simple is not the same as short |
| **YAGNI** – You Aren't Gonna Need It | Do not build for a possible future | An interface "in case we change the database" | No tests, no thinking ahead |

DRY is misunderstood most often. Two methods with the same three lines are not automatically a problem:

```java
class Rules {
    static boolean mayDonateBlood(int age) { return age >= 18; }
    static boolean mayVote(int age) { return age >= 18; }   // the same code, but a DIFFERENT rule
}
System.out.println(Rules.mayDonateBlood(17) + " " + Rules.mayVote(18));
```
**Output**:
```
false true
```

If one law changes, the other one stays. A shared method `isAtLeast18` would connect two things that have nothing to do with each other. DRY is about knowledge, not about characters.

*Rule of three*: the first time write it, the second time accept the copy, the third time move it out.

### 2.2 Coupling and Cohesion

- **Coupling**: how strongly do classes depend on each other? It should be **low**.
- **Cohesion**: how well do the parts **inside** a class belong together? It should be **high**.

```
 ❌ low cohesion, high coupling              ✅ high cohesion, low coupling

  ┌───────┐ ←──→ ┌───────┐                   ┌─────────┐        ┌─────────┐
  │ a x ? │ ←──→ │ ! b y │                   │ a a a a │ ─────► │ b b b b │
  └───────┘ ←──→ └───────┘                   └─────────┘        └─────────┘
```

A practical test: how many files do you change for a small requirement? If it is ten files in five packages, the parts that belong together are not together. The same is true for microservices (Day 17).

### 2.3 Law of Demeter

"Only talk to your friends, not to strangers."

```java
record City(String name) {}
record Address(City city) {}
record Patient(String name, Address address) {
    // the patient object answers itself
    String cityName() { return address == null ? "unknown" : address.city().name(); }
}
var a = new Patient("Asha", new Address(new City("Pune")));
var b = new Patient("Ravi", null);
// a.address().city().name()   ❌ the caller knows three classes, and Ravi leads to a NullPointerException
System.out.println(a.cityName() + ", " + b.cityName());
```
**Output**:
```
Pune, unknown
```

A chain such as `a.getB().getC().getD()` connects the caller with the complete structure. Streams and builders are no violation: each step returns the same kind of object.

---

## 3. Building Blocks of a System

### 3.1 Layered Architecture

```
 Controller    HTTP, validation, status codes        knows only the service
     ▼
 Service       business rules, transactions          knows only repositories and other services
     ▼
 Repository    data access                           knows only the database
     ▼
 Database
```

| Rule | Why |
|---|---|
| Calls only go downwards | No circles, each layer can be tested alone |
| No business logic in the controller | The same logic is needed by a scheduler or a message listener |
| No `HttpServletRequest` in the service | Otherwise it only works for web requests |
| No entities in the response | The API would change with each change of the table (DTO, Day 16) |

**Advantages**: everybody knows it, clear places, simple. **Disadvantages**: many classes only pass calls on, and the database is the centre of thinking.

**Hexagonal architecture** (*ports and adapters*) turns the last dependency around: the business logic is in the middle and defines interfaces (ports). Web, database and message broker are adapters around it. This is dependency inversion for the whole application. It pays off for complicated business rules, and it is too much for simple data maintenance.

### 3.2 MVC, MVP, MVVM

| | Who connects view and data? | View knows | Used in |
|---|---|---|---|
| **MVC** | Controller receives the request and chooses the view | The model | Spring MVC |
| **MVP** | Presenter; talks to the view over an interface | Only the presenter | Older Android and desktop applications |
| **MVVM** | ViewModel; the view binds itself to its fields | The ViewModel (data binding) | Angular, Vue, modern Android |

### 3.3 Scaling

| | Vertical (*scale up*) | Horizontal (*scale out*) |
|---|---|---|
| Means | A stronger machine | More machines |
| Limit | The largest available machine | Practically none |
| Failure | Everything is down | The others take over |
| Code | No change | Must be **stateless** |
| First choice for | Databases (at the beginning) | Application servers |

**Stateless** means: no request depends on something that is only in the memory of one instance. The session goes to Redis, or everything necessary is in the token (JWT). Files go to an object store and not to the local disk.

```java
class Instance {
    final Map<String, String> session = new HashMap<>();
    void login(String id, String user) { session.put(id, user); }
    String whoAmI(String id) { return session.getOrDefault(id, "please log in"); }
}
var a = new Instance(); var b = new Instance();
a.login("s1", "Asha");
System.out.println("next request on instance A: " + a.whoAmI("s1") + ", on instance B: " + b.whoAmI("s1"));

var shared = new HashMap<String, String>();                 // Redis in the real world
shared.put("s1", "Asha");
System.out.println("with a shared store, every instance finds: " + shared.get("s1"));
```
**Output**:
```
next request on instance A: Asha, on instance B: please log in
with a shared store, every instance finds: Asha
```

### 3.4 Load Balancing

| Algorithm | Idea | Good for |
|---|---|---|
| **Round robin** | One after the other | Equal servers, equal requests |
| **Weighted** round robin | Strong servers get more | Servers of different size |
| **Least connections** | To the one with the fewest open requests | Requests of different length |
| **IP hash** | The address of the client decides | The same client always reaches the same server (*sticky*) |
| Random of two | Choose two at random, take the emptier one | Large systems; simple and nearly as good |

```java
interface Balancer { int choose(int[] open, String ip); }

static int maxOpen(Balancer balancer) {                     // 3 servers; every 3rd request is slow
    int[] open = new int[3];
    var ends = new PriorityQueue<int[]>(Comparator.comparingInt(x -> x[0]));  // {time of the end, server}
    int worst = 0;
    for (int t = 0; t < 600; t++) {
        while (!ends.isEmpty() && ends.peek()[0] <= t) open[ends.poll()[1]]--;
        int s = balancer.choose(open, "10.0.0." + t % 7);
        open[s]++;
        ends.add(new int[]{t + (t % 3 == 0 ? 60 : 2), s});
        worst = Math.max(worst, open[s]);
    }
    return worst;
}
var next = new AtomicInteger();
Balancer roundRobin = (open, ip) -> next.getAndIncrement() % 3;
Balancer least = (open, ip) -> IntStream.range(0, 3).boxed().min(Comparator.comparingInt(i -> open[i])).get();
Balancer ipHash = (open, ip) -> Math.floorMod(ip.hashCode(), 3);
System.out.println("most open requests on one server: round robin " + maxOpen(roundRobin)
        + ", least connections " + maxOpen(least) + ", IP hash " + maxOpen(ipHash));
```
**Output**:
```
most open requests on one server: round robin 20, least connections 8, IP hash 11
```

In this example, every third request is slow, and with round robin all of them reach **the same** server. This looks constructed, but it happens in reality with regular jobs.

**Layer 4 or layer 7?** A layer 4 balancer knows only addresses and ports, so it is fast. A layer 7 balancer understands HTTP. It can decide by path or header, end TLS and compress, for example Nginx, AWS ALB, or an API gateway.

The balancer needs **health checks**, and it must not be a single point of failure itself: usually there are two, with a shared address.

### 3.5 Caching: Where and How

```
 Browser ─► CDN ─► Gateway ─► Application (Caffeine) ─► Redis ─► Database (buffer pool)
 the earlier a request is answered, the cheaper it is
```

**Four ways to use a cache:**

| Strategy | Read | Write | Remark |
|---|---|---|---|
| **Cache-aside** (lazy loading) | Application asks the cache, then the database, and fills the cache | To the database, then **delete** the entry | **The normal case**; `@Cacheable` works like this |
| **Read-through** | The cache itself loads from the database | – | The application knows only the cache |
| **Write-through** | From the cache | Into the cache **and** immediately into the database | Always up to date, slower writing |
| **Write-behind** (write-back) | From the cache | Into the cache, later into the database | Very fast; data loss if the cache crashes |

```java
class Db {
    int reads, writes;
    final Map<Integer, String> rows = new HashMap<>(Map.of(1, "Asha"));
    String read(int id) { reads++; return rows.get(id); }
    void write(int id, String v) { writes++; rows.put(id, v); }
}

class CacheAside {
    final Db db = new Db(); final Map<Integer, String> cache = new HashMap<>();
    String get(int id) {
        String v = cache.get(id);
        if (v == null) { v = db.read(id); if (v != null) cache.put(id, v); }
        return v;
    }
    void update(int id, String v) { db.write(id, v); cache.remove(id); }        // delete, do not overwrite
}
class WriteBehind {
    final Db db = new Db(); final Map<Integer, String> cache = new HashMap<>(), dirty = new LinkedHashMap<>();
    void update(int id, String v) { cache.put(id, v); dirty.put(id, v); }
    void flush() { dirty.forEach(db::write); dirty.clear(); }
}
var ca = new CacheAside();
for (int i = 0; i < 5; i++) ca.get(1);
ca.update(1, "Asha R."); ca.get(1);
System.out.println("cache-aside: 6 reads by the application, " + ca.db.reads + " in the database, value "
        + ca.get(1));
var wb = new WriteBehind();
for (int i = 0; i < 100; i++) wb.update(1, "v" + i);
wb.flush();
System.out.println("write-behind: 100 changes, " + wb.db.writes + " write in the database");
```
**Output**:
```
cache-aside: 6 reads by the application, 2 in the database, value Asha R.
write-behind: 100 changes, 1 write in the database
```

**Why delete instead of overwrite?** If two requests write at the same time, the older value could reach the cache last and stay there. After deleting, the next reader simply loads the current value.

### 3.6 Eviction: LRU, LFU, FIFO

A cache is smaller than the database. What leaves when it is full?

| Policy | Removes | Weakness |
|---|---|---|
| **FIFO** | The oldest entry | Ignores whether it is used |
| **LRU** – Least Recently Used | What was not used for the longest time | One complete scan throws everything useful out |
| **LFU** – Least Frequently Used | What was used least often | Former favourites stay forever |
| **TTL** | What is older than x minutes | It is a time limit, not a reaction to a full cache |

```java
static double hitRate(List<Integer> requests, int size, String policy) {
    var used = new HashMap<Integer, Integer>();             // number of uses, for LFU
    var order = new LinkedHashSet<Integer>();               // the first one is the oldest
    int hits = 0;
    for (int key : requests) {
        used.merge(key, 1, Integer::sum);
        if (order.contains(key)) {
            hits++;
            if (policy.equals("LRU")) { order.remove(key); order.add(key); }    // now it is the newest
            continue;
        }
        if (order.size() == size) {
            int victim = policy.equals("LFU") ? order.stream().min(Comparator.comparing(used::get)).get()
                    : order.iterator().next();
            order.remove(victim);
        }
        order.add(key);
    }
    return 100.0 * hits / requests.size();
}
var random = new Random(5);
// a few keys are popular
var skewed = Stream.generate(() -> (int) Math.abs(random.nextGaussian() * 20)).limit(20_000).toList();
// 7 favourites, in between always new ones
var scan = IntStream.range(0, 20_000).mapToObj(i -> i % 4 == 0 ? 1_000 + i : i % 7).toList();
for (String p : List.of("FIFO", "LRU", "LFU"))
    System.out.printf("%-5s popular keys: %.0f %%   favourites with a scan: %.0f %%%n", p,
            hitRate(skewed, 20, p), hitRate(scan, 8, p));
```
**Output**:
```
FIFO  popular keys: 51 %   favourites with a scan: 25 %
LRU   popular keys: 53 %   favourites with a scan: 50 %
LFU   popular keys: 67 %   favourites with a scan: 75 %
```

Both columns come from the same cache size. The best policy depends on the kind of access, so **measure the hit rate** in production (Micrometer shows it). LRU is a good default. Caffeine uses a mixture of LRU and LFU.

You have already written an LRU cache on Day 19, section 9.9.

### 3.7 Problems With Caches

"There are only two hard things in computer science: cache invalidation and naming things."

| Problem | What happens | Solution |
|---|---|---|
| **Stale data** | The cache shows an old value | TTL, delete after a change |
| **Stampede** (*thundering herd*) | A popular entry expires, and 1,000 requests go to the database at the same time | Only one loads, the others wait |
| **Penetration** | Somebody asks for IDs that do not exist, again and again | Store "does not exist" for a short time, check the input |
| **Avalanche** | All entries expire in the same second | TTL plus a random number |
| Different values per instance | Every instance has its own local cache | Redis, or a very short TTL |

```java
var loads = new AtomicInteger();
Supplier<String> slow = () -> {
    loads.incrementAndGet();
    try { Thread.sleep(50); } catch (InterruptedException e) { }
    return "value";
};

var simple = new ConcurrentHashMap<String, String>();
try (var pool = Executors.newFixedThreadPool(20)) {
    for (int i = 0; i < 20; i++) pool.submit(() -> {
        if (simple.get("k") == null) simple.put("k", slow.get());
    });
}
System.out.println("get + put: more than one load → " + (loads.get() > 1));

loads.set(0);
var safe = new ConcurrentHashMap<String, String>();
try (var pool = Executors.newFixedThreadPool(20)) {
    for (int i = 0; i < 20; i++) pool.submit(() -> safe.computeIfAbsent("k", k -> slow.get()));
}
System.out.println("computeIfAbsent: " + loads.get() + " load");
```
**Output**:
```
get + put: more than one load → true
computeIfAbsent: 1 load
```

In Spring, `@Cacheable(sync = true)` does the same, but only within one instance.

**What should not go into a cache?** Data that must be exact at every moment (stock before a sale, a dose), data that is hardly ever read twice, and personal data without a clear time limit.

### 3.8 Redis and CDN

**Redis** is a key-value store in memory. Typical answer times are below a millisecond. Each command runs alone, one after the other, so a single command is always atomic.

| Data type | Commands | Use |
|---|---|---|
| String | `SET k v EX 60`, `GET`, `INCR` | Cache, counters, rate limit |
| Hash | `HSET user:7 name Asha` | An object with fields |
| List | `LPUSH`, `BRPOP` | Simple queue |
| Set | `SADD`, `SISMEMBER` | Unique visitors, tags |
| **Sorted set** | `ZADD`, `ZRANGE` | Ranking list, sliding window |
| Pub/sub, streams | `PUBLISH`, `XADD` | Messages |

```
SET session:s1 "asha" EX 1800          expires by itself after 30 minutes (TTL)
SET lock:job-7 "node-1" NX EX 30       only if it does not exist: a simple distributed lock
INCR login:asha                        1, 2, 3 … atomic, also with many servers
```

Redis can store its data on disk, but it is mostly used as a **copy** whose loss is only a loss of time.

A **CDN** (*Content Delivery Network*) keeps copies of files on servers all over the world (*edge servers*). A user in Mumbai loads pictures from Mumbai and not from Frankfurt.

- Good for: images, JavaScript, CSS, videos, public GET responses.
- Controlled by: `Cache-Control: public, max-age=31536000` and **names with a version** (`app.3f9a.js`). A new version has a new name, so nothing must be deleted.
- Not for: personal data. For them, `Cache-Control: private, no-store`.

### 3.9 Replication

Several copies of the **same** data.

| | Primary–replica (*master–slave*) | Multi-primary (*master–master*) |
|---|---|---|
| Writing | Only on the primary | On each one |
| Reading | On all replicas | On each one |
| Problem | Replicas are a little behind | Two changes to the same row: a **conflict** |
| Use | Many readers, few writers: the normal case | Several regions; difficult |

**The classic trap** is *read your own writes*: the user saves, the page reloads, and the old value appears, because the replica does not have the change yet.

```java
class Replicated {
    private final Map<String, String> primary = new HashMap<>(), replica = new HashMap<>();
    private final Queue<Runnable> log = new ArrayDeque<>();
    // the replica follows later
    void write(String k, String v) { primary.put(k, v); log.add(() -> replica.put(k, v)); }
    void replicate() { while (!log.isEmpty()) log.poll().run(); }
    String readReplica(String k) { return replica.get(k); }
    String readPrimary(String k) { return primary.get(k); }
}
var db = new Replicated();
db.write("phone", "111"); db.replicate();
db.write("phone", "222");
System.out.println("replica: " + db.readReplica("phone") + ", primary: " + db.readPrimary("phone"));
db.replicate();
System.out.println("a moment later, replica: " + db.readReplica("phone"));
```
**Output**:
```
replica: 111, primary: 222
a moment later, replica: 222
```

Solutions: after a write, let this user read from the primary for some seconds, or show the new value directly from the response of the write request. In Spring, `@Transactional(readOnly = true)` can be used together with a routing data source to send reading to the replicas.

Replication helps with **reading** and with failures. It does not help if there is too much **writing** or too much data.

### 3.10 Sharding

The data is **divided** over several databases. Each one has only a part.

| Strategy | Rule | Advantage | Problem |
|---|---|---|---|
| **Range** | A–H, I–P, Q–Z, or by month | Range queries stay on one shard | *Hotspots*: everybody writes into the current month |
| **Hash** | `hash(key) % n` | Even distribution | Range queries ask all shards; a new shard moves nearly everything |
| **Directory** | A table says where each key is | Flexible | One more request; the table must not fail |

The problem of `% n` and its solution, **consistent hashing**: servers and keys lie on a ring. A key belongs to the next server clockwise. If a server is added, only the keys in front of it move.

```java
class Ring {
    private final TreeMap<Integer, String> ring = new TreeMap<>();
    static int hash(String s) {  // String.hashCode spreads similar names badly, so mix it
        int h = s.hashCode();
        h ^= h >>> 16; h *= 0x85ebca6b; h ^= h >>> 13; h *= 0xc2b2ae35;
        return h ^ h >>> 16;
    }
    // 200 virtual places each
    void add(String server) { for (int i = 0; i < 200; i++) ring.put(hash(server + "#" + i), server); }
    String find(String key) {
        var e = ring.ceilingEntry(hash(key));
        return (e != null ? e : ring.firstEntry()).getValue();  // after the end, the ring begins again
    }
}
var keys = IntStream.range(0, 10_000).mapToObj(i -> "patient-" + i).toList();
long moved = keys.stream().filter(k -> Math.floorMod(Ring.hash(k), 4) != Math.floorMod(Ring.hash(k), 5)).count();
System.out.printf("hash %% n, from 4 to 5 shards: %.0f %% of the keys move%n", moved / 100.0);

var ring = new Ring(); for (int i = 0; i < 4; i++) ring.add("db" + i);
var before = keys.stream().collect(Collectors.toMap(k -> k, ring::find));
ring.add("db4");
System.out.printf("consistent hashing:            %.0f %% move, all of them to db4: %b%n",
        keys.stream().filter(k -> !before.get(k).equals(ring.find(k))).count() / 100.0,
        keys.stream().filter(k -> !before.get(k).equals(ring.find(k)))
                .allMatch(k -> ring.find(k).equals("db4")));
```
**Output**:
```
hash % n, from 4 to 5 shards: 81 % of the keys move
consistent hashing:            22 % move, all of them to db4: true
```

**The price of sharding**: no joins and no simple transactions across shards, unique numbers need another solution, and changing the key later is a large project. So it is the **last** step:

```
 1. better indexes and queries → 2. cache → 3. read replicas → 4. stronger machine → 5. archive old data → 6. sharding
```

**Choosing the key**: it must be in nearly every query and spread evenly. For a hospital group: the hospital or the patient, but not the date.

### 3.11 CAP

If the network between the nodes is interrupted (**P**artition), a distributed system has to choose:

- **C**onsistency: refuse the request rather than return an old value. Examples: etcd, ZooKeeper, a database with synchronous replication.
- **A**vailability: answer, even if the value could be old. Examples: Cassandra, DynamoDB (default setting), DNS.

"Choose two of three" is the usual sentence, but it is misleading. You cannot avoid partitions, so the choice is really **CP or AP, and only during the interruption**. The extension **PACELC** adds: **e**lse (without an interruption), you choose between **l**atency and **c**onsistency.

| Data | Choose | Reason |
|---|---|---|
| Account balance, last free bed | C | A wrong value costs money or trust |
| Number of likes, product description | A | An old value hurts nobody |

A single database on one server is not a topic for CAP: it is not distributed.

### 3.12 Message Queues

Details are in Day 18. For a design interview, three reasons are enough:

1. **Decoupling**: the sender does not know who reads.
2. **Asynchronous**: the user does not wait for the mail or the PDF.
3. **Buffer**: a peak of 10,000 orders is processed at the speed of the consumers.

```java
int[] incoming = {100, 100, 900, 800, 100, 50, 0, 0, 0};                       // per second
int capacity = 300, waiting = 0;
var line = new StringJoiner(" ");
for (int in : incoming) { waiting = Math.max(0, waiting + in - capacity); line.add("" + waiting); }
System.out.println("waiting messages per second: " + line);
```
**Output**:
```
waiting messages per second: 0 0 600 1100 900 650 350 50 0
```

Without the queue, about 1,100 requests would have failed. With it, some of them wait a few seconds. The prices are: later results, duplicates, and one more system to operate.

### 3.13 Rate Limiting

Protects against attacks, faulty clients and high costs. The answer is `429 Too Many Requests`, with `Retry-After`.

| Algorithm | Idea | Weakness |
|---|---|---|
| **Fixed window** | Counter per minute | Twice the limit at the border of two windows |
| **Sliding window log** | Remember the time of every request | Memory |
| **Sliding window counter** | Current counter plus a share of the last one | A good approximation |
| **Token bucket** | A bucket is filled steadily; each request takes a token | **Allows short peaks**; the usual choice |
| **Leaky bucket** | A queue that runs out at a constant speed | Peaks wait or are refused |

```java
interface Limiter { boolean allow(long ms); }

class FixedWindow implements Limiter {                      // 10 per second
    private long window = -1; private int count;
    public boolean allow(long ms) {
        if (ms / 1000 != window) { window = ms / 1000; count = 0; }
        return ++count <= 10;
    }
}
class SlidingLog implements Limiter {
    private final Deque<Long> times = new ArrayDeque<>();
    public boolean allow(long ms) {
        while (!times.isEmpty() && times.peekFirst() <= ms - 1000) times.pollFirst();
        if (times.size() >= 10) return false;
        times.addLast(ms);
        return true;
    }
}
class TokenBucket implements Limiter {
    private double tokens = 10; private long last;          // capacity 10, 10 new tokens per second
    public boolean allow(long ms) {
        tokens = Math.min(10, tokens + (ms - last) / 1000.0 * 10);  // calculated when needed, no timer necessary
        last = ms;
        if (tokens < 1) return false;
        tokens--;
        return true;
    }
}
// 20 requests in 20 ms, around the border
long[] burst = LongStream.concat(LongStream.range(990, 1000), LongStream.range(1000, 1010)).toArray();
for (Limiter l : List.of(new FixedWindow(), new SlidingLog(), new TokenBucket()))
    System.out.println(l.getClass().getSimpleName() + ": "
            + Arrays.stream(burst).filter(l::allow).count() + " of 20 allowed");
```
**Output**:
```
FixedWindow: 20 of 20 allowed
SlidingLog: 10 of 20 allowed
TokenBucket: 10 of 20 allowed
```

The fixed window lets all 20 pass, although 10 per second is the limit. With several instances, the counter must be shared, for example in Redis with `INCR` and a TTL. Usually, the API gateway does this (Day 17).

### 3.14 SQL or NoSQL

| | Relational | NoSQL |
|---|---|---|
| Structure | Fixed tables | Flexible |
| Transactions | ACID over several tables | Often only for one document (today sometimes more) |
| Queries | Any, with joins | What the model was made for |
| Scaling | Vertical, replicas; sharding is difficult | Horizontal, built in |
| Kinds | SQL Server, Oracle, MySQL, PostgreSQL | Document (MongoDB), key-value (Redis), column (Cassandra), graph (Neo4j) |

**In an interview**: "I start with a relational database, because the data has relationships and we need transactions. If one part has special requirements, such as billions of measured values, I would take a suitable store for this part." This is better than naming a fashionable product.

### 3.15 Estimating

Interviewers want to see that you can calculate roughly. Five numbers help:

| Rule | Value |
|---|---|
| A day has | 86,400 s, rounded: **100,000 s** |
| 1 million requests per day | ≈ 12 per second |
| Peak | 3 to 10 times the average |
| Memory access / SSD / network within a data centre / across an ocean | 100 ns / 0.1 ms / 0.5 ms / 150 ms |
| 1 character | 1 byte; a small record ≈ 0.5–1 KB |

```java
long users = 10_000_000, readsPerUser = 10, writesPerUser = 1, bytes = 500;
double readRate = users * readsPerUser / 86_400.0, writeRate = users * writesPerUser / 86_400.0;
System.out.printf("reads %.0f/s, peak x5: %.0f/s; writes %.0f/s%n", readRate, readRate * 5, writeRate);
System.out.printf("storage: %.1f GB per day, %.1f TB in 5 years%n", users * writesPerUser * bytes / 1e9,
        users * writesPerUser * bytes * 365 * 5 / 1e12);
System.out.printf("a cache for the most popular 20 %% of one day's reads: %.0f GB%n",
        users * readsPerUser * 0.2 * bytes / 1e9);
```
**Output**:
```
reads 1157/s, peak x5: 5787/s; writes 116/s
storage: 5.0 GB per day, 9.1 TB in 5 years
a cache for the most popular 20 % of one day's reads: 10 GB
```

The result decides: 6,000 reads per second can be done by one database with a cache. 600,000 cannot.

### 3.16 Availability

"The system must be available 99.9 %." What does this mean?

```java
for (double a : new double[]{99, 99.9, 99.99, 99.999}) {
    double minutes = 365 * 24 * 60 * (1 - a / 100);
    System.out.printf("%.3f %%  → %7.1f minutes per year = %5.1f hours%n", a, minutes, minutes / 60);
}
```
**Output**:
```
99.000 %  →  5256.0 minutes per year =  87.6 hours
99.900 %  →   525.6 minutes per year =   8.8 hours
99.990 %  →    52.6 minutes per year =   0.9 hours
99.999 %  →     5.3 minutes per year =   0.1 hours
```

Each additional nine is much more expensive. So ask what is really needed: a statistics page and an intensive care unit have different answers.

| Tool | Protects against |
|---|---|
| Several instances, health checks | Failure of one server |
| Several data centres (*availability zones*) | Failure of a building |
| Replica with automatic switch-over (*failover*) | Failure of the database |
| Timeout, retry, circuit breaker (Day 17) | A slow neighbour that pulls you down with it |
| Fallback, for example an old value from the cache | Less function instead of no function |
| **Backup** | Deleted or damaged data |

**A replica is not a backup.** A wrong `DELETE` reaches the replica within a second. And a backup that nobody has ever restored is only a hope.

Two terms from this area: **RPO** (*Recovery Point Objective*) says how much data may be lost, for example the last 5 minutes. **RTO** (*Recovery Time Objective*) says how long the restart may take.

> [!TIP]
> **From Your Project**: You know several of these blocks from practice. Say so concretely: "Our bottleneck was a query and not the number of servers. We solved it with an index and a rewritten procedure, and we did not need a cache." It shows that you look for the cause first. Many candidates suggest Redis and Kafka for everything.

---

## 4. The System Design Interview

With a few years of experience, nobody expects a perfect YouTube. The interviewer wants to see **how you think**: do you ask questions, do you start simply, can you give reasons?

| Step | Time (of 45 min) | What you do |
|---|---|---|
| 1. Requirements | 5 min | Ask what it must do, and what it does **not** have to do |
| 2. Estimate | 3 min | Requests per second, storage, reads versus writes |
| 3. API | 5 min | The 2–4 most important endpoints |
| 4. Data model | 5 min | Tables, keys, indexes |
| 5. Simple drawing | 7 min | Client → application → database: it **works** |
| 6. Go deeper | 15 min | The most interesting problem, then the bottlenecks |
| 7. Summary | 5 min | Weak points, monitoring, what would come next |

**Questions that fit every task:**

1. Who uses it, and how many?
2. Are there more reads or more writes?
3. How up to date must the data be?
4. What must never happen? (double booking, lost payment)
5. What may we leave out today?

**Two kinds of design questions:**

| | High-level design (HLD) | Low-level design (LLD) |
|---|---|---|
| Question | "Design a URL shortener" | "Design a parking lot" |
| Result | Boxes, data flow, database, scaling | Classes, interfaces, methods, patterns |
| Section | 5 | 6 |

**Sentences that help:**

- "I start with the simplest version that works, and then we look for the bottleneck."
- "There are two ways. The first is simpler, the second scales better. With these numbers, I take the first."
- "I don't know this product in detail. I need something that does X."

**What makes a bad impression**: drawing at once without a question, naming ten technologies, being silent for minutes, defending a decision although the interviewer gives a hint.

---

## 5. Design: a URL Shortener

**Task**: `https://example.com/a/very/long/address` becomes `https://sho.rt/3kTMd`. Whoever opens the short address is redirected.

### 5.1 Requirements

| Functional | Non-functional |
|---|---|
| Shorten a long URL | Redirecting must be fast (below 50 ms) |
| Redirect to the original | High availability: a dead link is bad |
| Optional: own name, expiry date | Codes should not be easy to guess |
| Optional: count the clicks | Reads : writes ≈ 100 : 1 |

*Not included today*: user accounts, payment, statistics by country.

### 5.2 Estimate

```java
double newPerDay = 1_000_000, readsPerDay = newPerDay * 100, bytes = 500;
System.out.printf("writes %.0f/s, reads %.0f/s, peak x5 %.0f/s%n", newPerDay / 86_400,
        readsPerDay / 86_400, readsPerDay / 86_400 * 5);
System.out.printf("5 years: %.1f billion rows, %.1f TB%n", newPerDay * 365 * 5 / 1e9,
        newPerDay * 365 * 5 * bytes / 1e12);
for (int n = 5; n <= 8; n++) System.out.printf("%d characters: %,.0f codes%n", n, Math.pow(62, n));
```
**Output**:
```
writes 12/s, reads 1157/s, peak x5 5787/s
5 years: 1.8 billion rows, 0.9 TB
5 characters: 916,132,832 codes
6 characters: 56,800,235,584 codes
7 characters: 3,521,614,606,208 codes
8 characters: 218,340,105,584,896 codes
```

**Conclusion**: 7 characters of `0-9A-Za-z` (62 characters) are enough for a very long time. One database can store the rows. The reads need a cache.

### 5.3 API and Data Model

```
POST /api/urls            {"url": "https://…", "alias": null, "expiresAt": null}
                          201 Created, Location: https://sho.rt/3kTMd
GET  /{code}              302 Found, Location: https://…       404 unknown      410 expired
```

```sql
CREATE TABLE short_url (
    id          BIGINT PRIMARY KEY,
    code        VARCHAR(10) NOT NULL UNIQUE,      -- the index for the redirect
    long_url    VARCHAR(2048) NOT NULL,
    created_at  TIMESTAMP NOT NULL,
    expires_at  TIMESTAMP NULL
);
```

**301 or 302?** With `301 Moved Permanently`, the browser remembers the target and never asks again: less load, but we cannot count clicks or change the target. With `302 Found`, every click comes to us. Because of the statistics, I choose 302.

### 5.4 How Is the Code Created?

| Way | Advantage | Disadvantage |
|---|---|---|
| Hash of the URL (MD5), first 7 characters | The same URL gets the same code | **Collisions** must be checked |
| Random code | Cannot be guessed | Collisions must be checked, too |
| **Number → Base62** | No collision, short | Codes can be guessed (1, 2, 3 …); one counter for all |

I take a number and Base62. So that nobody can guess the next one, the number is mixed first, in a way that can be undone. So it stays unique:

```java
class Base62 {
    private static final String CHARS = "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz";
    static String encode(long n) {
        if (n == 0) return "0";
        var sb = new StringBuilder();
        for (; n > 0; n /= 62) sb.append(CHARS.charAt((int) (n % 62)));
        return sb.reverse().toString();
    }
    static long decode(String s) {
        long n = 0;
        for (char c : s.toCharArray()) n = n * 62 + CHARS.indexOf(c);
        return n;
    }
}
class Mixer {  // multiply modulo 62^7: unique, if the factor has no common divisor
    private static final long M = 3_521_614_606_208L, FACTOR = 1_580_030_173L;
    static long mix(long id) {
        return java.math.BigInteger.valueOf(id).multiply(java.math.BigInteger.valueOf(FACTOR))
                .mod(java.math.BigInteger.valueOf(M)).longValue();
    }
}
for (long id : new long[]{1_000_000, 1_000_001, 1_000_002})
    System.out.println(id + " → " + Base62.encode(id) + "   mixed: " + Base62.encode(Mixer.mix(id)));
System.out.println("decode: " + Base62.decode("4C92"));
var all = LongStream.range(0, 200_000).map(Mixer::mix).distinct().count();
System.out.println("different codes for 200000 numbers: " + all);
```
**Output**:
```
1000000 → 4C92   mixed: fJfV4iG
1000001 → 4C93   mixed: fLOQijt
1000002 → 4C94   mixed: fN7MMlW
decode: 1000000
different codes for 200000 numbers: 200000
```

This only makes guessing harder. It is **no protection**. Private documents need a login and not a secret address.

**Where does the number come from?** One counter in the database would be asked at each request. Better: every server takes a **block** of 1,000 numbers. If the server crashes, some numbers are lost. That does not matter.

```java
class IdBlocks {
    private final AtomicLong database = new AtomicLong();   // UPDATE counter SET next = next + 1000
    final AtomicInteger databaseCalls = new AtomicInteger();
    class Server {
        private long next, end;
        synchronized long id() {
            if (next == end) {
                databaseCalls.incrementAndGet();
                next = database.getAndAdd(1000);
                end = next + 1000;
            }
            return next++;
        }
    }
}
var blocks = new IdBlocks();
var servers = List.of(blocks.new Server(), blocks.new Server(), blocks.new Server());
Set<Long> ids = ConcurrentHashMap.newKeySet();
try (var pool = Executors.newFixedThreadPool(6)) {
    for (int i = 0; i < 30_000; i++) { var s = servers.get(i % 3); pool.submit(() -> ids.add(s.id())); }
}
System.out.println(ids.size() + " different numbers with " + blocks.databaseCalls + " calls to the database");
```
**Output**:
```
30000 different numbers with 30 calls to the database
```

### 5.5 The Service

```java
interface UrlStore { void save(String code, String url, Instant expires); Optional<Entry> find(String code); }
record Entry(String url, Instant expires) {}

class Shortener {
    private final UrlStore store; private final Clock clock;
    private final Map<String, Entry> cache = new ConcurrentHashMap<>();
    private final Map<String, LongAdder> clicks = new ConcurrentHashMap<>();
    private final AtomicLong ids = new AtomicLong(1_000_000);
    int storeReads;

    Shortener(UrlStore store, Clock clock) { this.store = store; this.clock = clock; }

    String shorten(String url, Duration ttl) {
        var uri = java.net.URI.create(url);
        if (!Set.of("http", "https").contains(String.valueOf(uri.getScheme())))
            throw new IllegalArgumentException("only http and https");
        String code = Long.toString(ids.getAndIncrement(), 36);  // Base62 from 5.4 in the real version
        store.save(code, url, ttl == null ? null : clock.instant().plus(ttl));
        return code;
    }
    String redirect(String code) {
        Entry e = cache.computeIfAbsent(code, c -> { storeReads++; return store.find(c).orElse(null); });
        if (e == null) return "404";
        if (e.expires() != null && clock.instant().isAfter(e.expires())) { cache.remove(code); return "410"; }
        // written to the database later, in a batch
        clicks.computeIfAbsent(code, c -> new LongAdder()).increment();
        return "302 " + e.url();
    }
    long clicks(String code) { return clicks.getOrDefault(code, new LongAdder()).sum(); }
}
class MemoryStore implements UrlStore {
    final Map<String, Entry> rows = new ConcurrentHashMap<>();
    public void save(String c, String u, Instant e) {
        if (rows.putIfAbsent(c, new Entry(u, e)) != null) throw new IllegalStateException("code exists");
    }
    public Optional<Entry> find(String c) { return Optional.ofNullable(rows.get(c)); }
}
class TestClock extends Clock {
    Instant now = Instant.EPOCH;
    public Instant instant() { return now; }
    public ZoneId getZone() { return ZoneOffset.UTC; }
    public Clock withZone(ZoneId z) { return this; }
}
var clock = new TestClock();
var s = new Shortener(new MemoryStore(), clock);
String code = s.shorten("https://example.com/a/very/long/address", Duration.ofDays(1));
for (int i = 0; i < 3; i++) System.out.println(s.redirect(code));
System.out.println("clicks " + s.clicks(code) + ", reads from the store " + s.storeReads + ", unknown: "
        + s.redirect("zzz"));
clock.now = clock.now.plus(Duration.ofDays(2));
System.out.println("two days later: " + s.redirect(code));
try {
    s.shorten("javascript:alert(1)", null);
} catch (IllegalArgumentException e) { System.out.println(e.getMessage()); }
```
**Output**:
```
302 https://example.com/a/very/long/address
302 https://example.com/a/very/long/address
302 https://example.com/a/very/long/address
clicks 3, reads from the store 1, unknown: 404
two days later: 410
only http and https
```

### 5.6 Drawing and Data Flow

```
                 ┌────────┐      ┌──────────────┐      ┌─────────────────┐
  Browser ─────► │  CDN / │ ───► │ Load balancer│ ───► │ Shortener (×3)  │
                 │  DNS   │      └──────────────┘      │ stateless       │
                 └────────┘                            └───┬─────────┬───┘
                                                    1. GET │         │ 3. clicks
                                                           ▼         ▼
                                                      ┌────────┐  ┌────────┐     ┌────────────┐
                                                      │ Redis  │  │ Queue  │ ──► │ Statistics │
                                                      └───┬────┘  └────────┘     └────────────┘
                                                  2. only │ if not found
                                                          ▼
                                                    ┌───────────┐ ──► replica
                                                    │  primary  │ ──► replica
                                                    └───────────┘
```

| Flow | Steps |
|---|---|
| **Write** | Check the URL → number from the block → Base62 → `INSERT` → 201 |
| **Read** | Redis → (only if missing) replica → fill Redis → 302 → click into the queue |

### 5.7 Scaling and Weak Points

| Question | Answer |
|---|---|
| "10 times the reads?" | More instances, a larger cache, more replicas |
| "10 times the writes?" | Sharding by the hash of the code; each redirect needs exactly one shard |
| "Redis is down?" | The database answers. Limits protect it from being overloaded |
| "New code, but the replica does not have it yet?" | Write it into Redis immediately when creating it |
| "Bad links?" | Check against a list of known addresses, a limit per user, a way to report links |
| "Delete old links?" | `expires_at` is checked when reading. A job deletes old rows at night |

---

## 6. Design: a Parking Lot

A typical low-level design. The result is classes, not servers.

### 6.1 Requirements

*Ask first:* Several floors? Which vehicles? How is the price calculated? Several entrances?

Assumptions: several floors; motorcycle, car, truck; a small vehicle may use a larger spot; price by started hours; several entrances **at the same time**.

### 6.2 Find the Classes

Trick: write the requirement as sentences. **Nouns** become classes, **verbs** become methods.

> A *vehicle* **enters** the *parking lot*, gets a *ticket* and a free *spot* on a *floor*. When it **leaves**, the *price* is **calculated** and the spot is **released**.

```
 ParkingLot ◆────► * Floor ◆────► * Spot (id, size, vehicle)
     │                                   ▲
     │ creates                           │ refers to
     ▼                                   │
   Ticket (id, vehicle, spot, start) ────┘

 ParkingLot ────► «interface» SpotStrategy      which spot?
 ParkingLot ────► «interface» PricingStrategy   how much?
```

| Class | Responsibility |
|---|---|
| `Spot` | Knows its size and whether it is free |
| `Floor` | Contains spots |
| `Ticket` | Who, where, since when; immutable |
| `SpotStrategy` | Chooses a spot; can be exchanged |
| `PricingStrategy` | Calculates; can be exchanged |
| `ParkingLot` | Facade: `enter` and `leave` |

### 6.3 The Code

```java
enum Size { MOTORCYCLE, CAR, TRUCK }                        // the order is important: small < large
record Vehicle(String plate, Size size) {}
record Ticket(int id, Vehicle vehicle, Spot spot, Instant start) {}

class Spot {
    final String id; final Size size;
    private final AtomicReference<Vehicle> vehicle = new AtomicReference<>();
    Spot(String id, Size size) { this.id = id; this.size = size; }
    boolean fits(Vehicle v) { return vehicle.get() == null && v.size().compareTo(size) <= 0; }
    boolean tryPark(Vehicle v) { return vehicle.compareAndSet(null, v); }       // only ONE thread wins
    void release() { vehicle.set(null); }
}
record Floor(int number, List<Spot> spots) {}

interface SpotStrategy { Stream<Spot> candidates(List<Floor> floors, Vehicle v); }
interface PricingStrategy { long price(Ticket t, Instant end); }

class SmallestFitting implements SpotStrategy {             // so that cars do not take the spots of the trucks
    public Stream<Spot> candidates(List<Floor> floors, Vehicle v) {
        return floors.stream().flatMap(f -> f.spots().stream()).filter(s -> s.fits(v))
                .sorted(Comparator.comparing(s -> s.size));
    }
}
class PerStartedHour implements PricingStrategy {
    private final Map<Size, Long> rate = Map.of(Size.MOTORCYCLE, 10L, Size.CAR, 30L, Size.TRUCK, 60L);
    public long price(Ticket t, Instant end) {
        long minutes = Duration.between(t.start(), end).toMinutes();
        return Math.max(1, (minutes + 59) / 60) * rate.get(t.vehicle().size());
    }
}

class ParkingLot {
    private final List<Floor> floors; private final SpotStrategy spots; private final PricingStrategy pricing;
    private final Map<Integer, Ticket> open = new ConcurrentHashMap<>();
    private final Set<String> inside = ConcurrentHashMap.newKeySet();
    private final AtomicInteger ids = new AtomicInteger();

    ParkingLot(List<Floor> f, SpotStrategy s, PricingStrategy p) { floors = f; spots = s; pricing = p; }

    Optional<Ticket> enter(Vehicle v, Instant now) {
        if (!inside.add(v.plate())) throw new IllegalStateException(v.plate() + " is already inside");
        for (Spot s : spots.candidates(floors, v).toList())
            if (s.tryPark(v)) {                             // somebody else was faster? then the next one
                var t = new Ticket(ids.incrementAndGet(), v, s, now);
                open.put(t.id(), t);
                return Optional.of(t);
            }
        inside.remove(v.plate());
        return Optional.empty();                            // full: a normal case and no exception
    }
    long leave(int ticketId, Instant now) {
        Ticket t = open.remove(ticketId);                   // remove is atomic: nobody can pay twice
        if (t == null) throw new IllegalArgumentException("unknown ticket " + ticketId);
        t.spot().release();
        inside.remove(t.vehicle().plate());
        return pricing.price(t, now);
    }
}
static List<Floor> floors() {
    return List.of(new Floor(0, List.of(new Spot("0-T1", Size.TRUCK), new Spot("0-C1", Size.CAR))),
            new Floor(1, List.of(new Spot("1-M1", Size.MOTORCYCLE), new Spot("1-C1", Size.CAR))));
}
var lot = new ParkingLot(floors(), new SmallestFitting(), new PerStartedHour());
Instant t0 = Instant.parse("2000-01-01T08:00:00Z");
var bike = lot.enter(new Vehicle("KA-01", Size.MOTORCYCLE), t0).get();
var car = lot.enter(new Vehicle("KA-02", Size.CAR), t0).get();
var car2 = lot.enter(new Vehicle("KA-03", Size.CAR), t0).get();
var car3 = lot.enter(new Vehicle("KA-04", Size.CAR), t0).get();
System.out.println("bike " + bike.spot().id + ", cars " + car.spot().id + " " + car2.spot().id + " "
        + car3.spot().id);
System.out.println("truck: " + lot.enter(new Vehicle("KA-05", Size.TRUCK), t0).map(t -> t.spot().id)
        .orElse("full"));
System.out.println("price after 61 minutes: " + lot.leave(car3.id(), t0.plus(Duration.ofMinutes(61))));
System.out.println("truck now: " + lot.enter(new Vehicle("KA-05", Size.TRUCK), t0).map(t -> t.spot().id)
        .orElse("full"));
try { lot.leave(car3.id(), t0); } catch (IllegalArgumentException e) { System.out.println(e.getMessage()); }

var small = new ParkingLot(floors(), new SmallestFitting(), new PerStartedHour());
var got = new AtomicInteger(); Set<String> used = ConcurrentHashMap.newKeySet();
try (var pool = Executors.newFixedThreadPool(8)) {
    for (int i = 0; i < 100; i++) {
        var v = new Vehicle("X" + i, Size.CAR);
        pool.submit(() -> small.enter(v, t0).ifPresent(t -> { got.incrementAndGet(); used.add(t.spot().id); }));
    }
}
System.out.println("100 cars at the same time for 3 spots: " + got + " tickets, " + used.size()
        + " different spots");
```
**Output**:
```
bike 1-M1, cars 0-C1 1-C1 0-T1
truck: full
price after 61 minutes: 60
truck now: 0-T1
unknown ticket 4
100 cars at the same time for 3 spots: 3 tickets, 3 different spots
```

### 6.4 What the Interviewer Asks Next

| Question | Answer |
|---|---|
| "Two entrances, one free spot?" | `compareAndSet`. In a database: `UPDATE spot SET vehicle = ? WHERE id = ? AND vehicle IS NULL`, and check the number of changed rows |
| "Weekend prices?" | A new `PricingStrategy` (Open/Closed) |
| "A sign with free spots per floor?" | Observer, or simply a counter per floor |
| "1,000,000 spots?" | A queue of free spots per size instead of the search: O(1) |
| "Electric cars?" | A set of features per spot instead of a new subclass |
| "Is `ParkingLot` a singleton?" | One object is enough, but I create it once at the start. A singleton would make testing difficult |

**Which SOLID principles are visible?** S: each class has one task. O and D: two strategy interfaces. L: no vehicle needs an exception, because there is no hierarchy of vehicles at all.

---

## 7. Design: Appointment Booking in a Hospital

A task that fits your experience, and the interviewer likes to hear it. **What must never happen?** Two patients at the same time with the same doctor.

### 7.1 Data Model

```sql
CREATE TABLE appointment (
    id          BIGINT PRIMARY KEY,
    doctor_id   BIGINT NOT NULL,
    patient_id  BIGINT NOT NULL,
    slot_start  TIMESTAMP NOT NULL,
    status      VARCHAR(12) NOT NULL,
    CONSTRAINT uq_slot UNIQUE (doctor_id, slot_start)       -- the database guarantees it
);
```

### 7.2 The Race

```
 Request A                    Request B
 SELECT … 10:00 is free
                              SELECT … 10:00 is free
 INSERT 10:00
                              INSERT 10:00        ← double booking without the constraint
```

"Check, then act" is not safe, not even inside a transaction with the usual isolation level (Day 9). Three solutions:

| Solution | How | When |
|---|---|---|
| **Unique constraint** | Just insert, and translate the error into 409 | **First choice**, simple |
| Pessimistic lock | `SELECT … FOR UPDATE` on the row of the slot | Many requests for the same row, longer logic |
| Optimistic lock | `@Version` | The row already exists, conflicts are rare |

```java
record Slot(int doctor, LocalTime start) {}

class CheckThenAct {
    final List<Slot> table = Collections.synchronizedList(new ArrayList<>());
    boolean book(Slot s) {
        if (table.contains(s)) return false;
        try { Thread.sleep(5); } catch (InterruptedException e) { }  // the time between SELECT and INSERT
        return table.add(s);
    }
}
class WithConstraint {
    final Set<Slot> table = ConcurrentHashMap.newKeySet();
    boolean book(Slot s) { return table.add(s); }           // atomic, like a unique index
}
static int success(Predicate<Slot> book) {
    var ok = new AtomicInteger();
    try (var pool = Executors.newFixedThreadPool(10)) {
        for (int i = 0; i < 10; i++) pool.submit(() -> {
            if (book.test(new Slot(7, LocalTime.of(10, 0)))) ok.incrementAndGet();
        });
    }
    return ok.get();
}
System.out.println("check, then act: more than one booking → " + (success(new CheckThenAct()::book) > 1));
System.out.println("unique constraint: " + success(new WithConstraint()::book) + " booking");
```
**Output**:
```
check, then act: more than one booking → true
unique constraint: 1 booking
```

A cancelled appointment must release the slot again. So either delete the row and keep the history in an audit table, or use a constraint that only counts active rows (a *partial* or *filtered* index; SQL Server and PostgreSQL support this).

### 7.3 The Rest in Short

- **API**: `GET /doctors/7/slots?date=…`, `POST /appointments` (409 if occupied), `DELETE /appointments/{id}`.
- **Client clicks twice**: `Idempotency-Key` in the header (Day 18).
- **Reminder**: a message to the queue after the commit. A failed SMS must not undo the booking.
- **Cache**: the list of free slots may be some seconds old, because the constraint has the last word.
- **Time zones**: store UTC, display local time. Appointments in the far future need the zone, too.
- **Load**: a hospital with 2,000 appointments per day needs no sharding. Say so!

> [!TIP]
> **From Your Project**: If your project contains admissions, assessments or signatures, prepare this kind of drawing for **your** module: tables, endpoints, the most dangerous race, and what happens if an external system is not available. This is system design as well, and you know all the details.

---

## 8. Dynamic Programming (Stretch)

### 8.1 The Idea

Dynamic programming (**DP**) = recursion **with a memory**. It fits if two conditions are true:

1. **Overlapping subproblems**: the same smaller question appears again and again.
2. **Optimal substructure**: the best answer consists of best answers of smaller questions.

```
                    fib(5)
                  /        \
             fib(4)          fib(3)  ← calculated again
            /      \         /    \
        fib(3)   fib(2)  fib(2)  fib(1)
```

| | Memoization (*top-down*) | Tabulation (*bottom-up*) |
|---|---|---|
| Form | Recursion + map or array | Loop + table |
| Advantage | Close to the idea, only calculates what is needed | No stack overflow, usually faster |
| Disadvantage | Deep recursion | You must find the right order |

```java
class Fib {
    long calls;
    long naive(int n) { calls++; return n < 2 ? n : naive(n - 1) + naive(n - 2); }
    long memo(int n, long[] m) {
        calls++;
        return n < 2 ? n : m[n] != 0 ? m[n] : (m[n] = memo(n - 1, m) + memo(n - 2, m));
    }
    static long table(int n) {
        long a = 0, b = 1;                                  // only the last two values are needed: O(1) memory
        for (int i = 0; i < n; i++) { long c = a + b; a = b; b = c; }
        return a;
    }
}
var f = new Fib();
System.out.print("naive " + f.naive(30) + " with " + f.calls + " calls; "); f.calls = 0;
System.out.println("memo " + f.memo(30, new long[31]) + " with " + f.calls + " calls; table " + Fib.table(30));
```
**Output**:
```
naive 832040 with 2692537 calls; memo 832040 with 59 calls; table 832040
```

**The recipe in four steps:**

1. **State**: what does `dp[i]` mean? Write it as a sentence!
2. **Transition**: how do I get `dp[i]` from smaller values? What was the **last decision**?
3. **Start**: which values are known?
4. **Order and answer**: in which order do I calculate, and where is the result?

### 8.2 One Dimension

**Climbing stairs**: 1 or 2 steps at a time. In how many ways can you reach step n?
*State*: `dp[i]` = number of ways to step i. *Last decision*: from i−1 or from i−2. So `dp[i] = dp[i-1] + dp[i-2]`.

**House robber**: the largest sum without two neighbours. *Last decision*: take house i (then not i−1) or leave it.

```java
static int climb(int n) {
    int a = 1, b = 1;
    for (int i = 2; i <= n; i++) { int c = a + b; a = b; b = c; }
    return b;
}
static int rob(int[] v) {
    int skip = 0, take = 0;
    for (int x : v) { int best = Math.max(skip, take); take = skip + x; skip = best; }
    return Math.max(skip, take);
}

System.out.println(climb(5) + " ways, robber: " + rob(new int[]{2, 7, 9, 3, 1}));
```
**Output**:
```
8 ways, robber: 12
```

### 8.3 Coins and Knapsack

**Coin change**: the smallest number of coins. *State*: `dp[a]` = fewest coins for the amount a. *Last decision*: which coin was the last one?

```java
static int fewestCoins(int[] coins, int amount) {
    int[] dp = new int[amount + 1];
    Arrays.fill(dp, amount + 1);  // "impossible"; not MAX_VALUE, because +1 would overflow
    dp[0] = 0;
    for (int a = 1; a <= amount; a++)
        for (int c : coins) if (c <= a) dp[a] = Math.min(dp[a], dp[a - c] + 1);
    return dp[amount] > amount ? -1 : dp[amount];
}
static int waysToPay(int[] coins, int amount) {             // the number of combinations
    int[] dp = new int[amount + 1];
    dp[0] = 1;
    for (int c : coins)                                     // coins OUTSIDE: 1+2 and 2+1 count only once
        for (int a = c; a <= amount; a++) dp[a] += dp[a - c];
    return dp[amount];
}
System.out.println(fewestCoins(new int[]{1, 3, 4}, 6) + " " + fewestCoins(new int[]{2}, 3)
        + ", ways for 5 with 1, 2, 5: " + waysToPay(new int[]{1, 2, 5}, 5));
```
**Output**:
```
2 -1, ways for 5 with 1, 2, 5: 4
```

**0/1 knapsack**: things with weight and value, capacity W, each thing **at most once**.
*State*: `dp[w]` = best value with capacity w. *Decision*: take the thing or leave it.

```java
static int knapsack(int[] weight, int[] value, int capacity) {
    int[] dp = new int[capacity + 1];
    for (int i = 0; i < weight.length; i++)
        for (int w = capacity; w >= weight[i]; w--)         // BACKWARDS: each thing only once
            dp[w] = Math.max(dp[w], dp[w - weight[i]] + value[i]);
    return dp[capacity];
}
static int unbounded(int[] weight, int[] value, int capacity) {
    int[] dp = new int[capacity + 1];
    for (int i = 0; i < weight.length; i++)
        for (int w = weight[i]; w <= capacity; w++)         // FORWARDS: each thing as often as you like
            dp[w] = Math.max(dp[w], dp[w - weight[i]] + value[i]);
    return dp[capacity];
}
int[] weight = {1, 3, 4, 5}, value = {2, 5, 6, 7};
System.out.println("0/1: " + knapsack(weight, value, 7) + ", unbounded: " + unbounded(weight, value, 7));
```
**Output**:
```
0/1: 11, unbounded: 14
```

The complete table shows why it works (rows = things, columns = capacity):

```java
static int[][] table(int[] weight, int[] value, int capacity) {
    int[][] dp = new int[weight.length + 1][capacity + 1];
    for (int i = 1; i <= weight.length; i++)
        for (int w = 0; w <= capacity; w++) {
            dp[i][w] = dp[i - 1][w];                        // leave it
            // take it
            if (weight[i - 1] <= w)
                dp[i][w] = Math.max(dp[i][w], dp[i - 1][w - weight[i - 1]] + value[i - 1]);
        }
    return dp;
}
int[] weight = {1, 3, 4, 5}, value = {2, 5, 6, 7};
int[][] dp = table(weight, value, 7);
for (int[] row : dp)
    System.out.println(Arrays.stream(row).mapToObj(x -> "%2d".formatted(x)).collect(Collectors.joining(" ")));
var taken = new ArrayList<Integer>();
for (int i = weight.length, w = 7; i > 0; i--) if (dp[i][w] != dp[i - 1][w]) {
    taken.add(weight[i - 1]);
    w -= weight[i - 1];
}
System.out.println("taken weights: " + taken);
```
**Output**:
```
 0  0  0  0  0  0  0  0
 0  2  2  2  2  2  2  2
 0  2  2  5  7  7  7  7
 0  2  2  5  7  8  8 11
 0  2  2  5  7  8  9 11
taken weights: [4, 3]
```

**Subset sum**: can some of the numbers reach exactly a target? It is a knapsack with `boolean`:

```java
static boolean subsetSum(int[] a, int target) {
    boolean[] dp = new boolean[target + 1];
    dp[0] = true;
    for (int x : a) for (int t = target; t >= x; t--) dp[t] |= dp[t - x];
    return dp[target];
}
// two equal halves
static boolean canSplit(int[] a) {
    int sum = Arrays.stream(a).sum();
    return sum % 2 == 0 && subsetSum(a, sum / 2);
}

System.out.println(subsetSum(new int[]{3, 34, 4, 12, 5, 2}, 9) + " " + canSplit(new int[]{1, 5, 11, 5})
        + " " + canSplit(new int[]{1, 2, 3, 5}));
```
**Output**:
```
true true false
```

### 8.4 Two Strings

**Longest common subsequence (LCS)**: the order stays, gaps are allowed.
*State*: `dp[i][j]` = LCS of the first i and the first j characters.
*Decision*: are the last characters equal? Then diagonal + 1. Otherwise the better one of top and left.

```java
static String lcs(String a, String b) {
    int[][] dp = new int[a.length() + 1][b.length() + 1];
    for (int i = 1; i <= a.length(); i++)
        for (int j = 1; j <= b.length(); j++)
            dp[i][j] = a.charAt(i - 1) == b.charAt(j - 1)
                    ? dp[i - 1][j - 1] + 1 : Math.max(dp[i - 1][j], dp[i][j - 1]);
    var sb = new StringBuilder();                           // walk back through the table
    for (int i = a.length(), j = b.length(); i > 0 && j > 0; ) {
        if (a.charAt(i - 1) == b.charAt(j - 1)) { sb.append(a.charAt(i - 1)); i--; j--; }
        else if (dp[i - 1][j] >= dp[i][j - 1]) i--;
        else j--;
    }
    return sb.reverse().toString();
}
static int editDistance(String a, String b) {               // insert, delete, replace
    int[][] dp = new int[a.length() + 1][b.length() + 1];
    for (int i = 0; i <= a.length(); i++) dp[i][0] = i;     // delete everything
    for (int j = 0; j <= b.length(); j++) dp[0][j] = j;     // insert everything
    for (int i = 1; i <= a.length(); i++)
        for (int j = 1; j <= b.length(); j++)
            dp[i][j] = a.charAt(i - 1) == b.charAt(j - 1) ? dp[i - 1][j - 1]
                     : 1 + Math.min(dp[i - 1][j - 1], Math.min(dp[i - 1][j], dp[i][j - 1]));
    return dp[a.length()][b.length()];
}
System.out.println(lcs("ABCBDAB", "BDCABA") + " " + lcs("abc", "xyz").isEmpty()
        + ", distance horse → ros: " + editDistance("horse", "ros"));
```
**Output**:
```
BCBA true, distance horse → ros: 3
```

`git diff` is based on the LCS idea. The edit distance finds "Did you mean …?" suggestions, for example for misspelled patient names.

**Longest palindromic subsequence** = LCS of the word and its reverse:

```java
static int longestPalindrome(String s) {
    int n = s.length(); int[][] dp = new int[n][n];         // dp[i][j]: the part from i to j
    for (int i = n - 1; i >= 0; i--) {
        dp[i][i] = 1;
        for (int j = i + 1; j < n; j++)
            dp[i][j] = s.charAt(i) == s.charAt(j) ? dp[i + 1][j - 1] + 2 : Math.max(dp[i + 1][j], dp[i][j - 1]);
    }
    return dp[0][n - 1];
}
System.out.println(longestPalindrome("bbbab") + " " + longestPalindrome("character"));
```
**Output**:
```
4 5
```

### 8.5 Sequences and Grids

**Longest increasing subsequence (LIS)**, in O(n²) and in O(n log n):

```java
static int lis(int[] a) {
    int[] dp = new int[a.length]; int best = 0;             // dp[i]: the longest one that ENDS at i
    for (int i = 0; i < a.length; i++) {
        dp[i] = 1;
        for (int j = 0; j < i; j++) if (a[j] < a[i]) dp[i] = Math.max(dp[i], dp[j] + 1);
        best = Math.max(best, dp[i]);
    }
    return best;
}
static int lisFast(int[] a) {
    int[] tails = new int[a.length]; int size = 0;  // tails[k]: the smallest end of a sequence with length k+1
    for (int x : a) {
        int p = Arrays.binarySearch(tails, 0, size, x);
        if (p < 0) p = -p - 1;
        tails[p] = x;
        if (p == size) size++;
    }
    return size;
}
int[] a = {10, 9, 2, 5, 3, 7, 101, 18};
System.out.println(lis(a) + " " + lisFast(a));
var rnd = new Random(1); boolean same = true;
for (int k = 0; k < 500; k++) { int[] r = rnd.ints(30, 0, 50).toArray(); same &= lis(r) == lisFast(r); }
System.out.println("equal for 500 random arrays: " + same);
```
**Output**:
```
4 4
equal for 500 random arrays: true
```

**Unique paths** in a grid, only to the right and down, and the **cheapest path**:

```java
static int uniquePaths(int m, int n) {
    int[] row = new int[n]; Arrays.fill(row, 1);
    for (int i = 1; i < m; i++) for (int j = 1; j < n; j++) row[j] += row[j - 1];  // from above + from the left
    return row[n - 1];
}
static int minPath(int[][] g) {
    int[] dp = new int[g[0].length]; Arrays.fill(dp, Integer.MAX_VALUE); dp[0] = 0;
    for (int[] r : g)
        for (int j = 0; j < r.length; j++) dp[j] = r[j] + (j == 0 ? dp[0] : Math.min(dp[j], dp[j - 1]));
    return dp[dp.length - 1];
}
System.out.println(uniquePaths(3, 7) + " paths, cheapest "
        + minPath(new int[][]{{1, 3, 1}, {1, 5, 1}, {4, 2, 1}}));
```
**Output**:
```
28 paths, cheapest 7
```

**Matrix chain multiplication** (awareness): in which order should A·B·C be multiplied? The result is always equal, but the work is not. *State*: `dp[i][j]` = least work for the matrices i to j. *Decision*: where is the last cut k? O(n³).

```java
static int matrixChain(int[] d) {                           // matrix i has d[i] rows and d[i+1] columns
    int n = d.length - 1; int[][] dp = new int[n][n];
    for (int len = 2; len <= n; len++)
        for (int i = 0; i + len - 1 < n; i++) {
            int j = i + len - 1; dp[i][j] = Integer.MAX_VALUE;
            for (int k = i; k < j; k++)
                dp[i][j] = Math.min(dp[i][j], dp[i][k] + dp[k + 1][j] + d[i] * d[k + 1] * d[j + 1]);
        }
    return dp[0][n - 1];
}
System.out.println("(AB)C: " + (10 * 30 * 5 + 10 * 5 * 60) + ", A(BC): " + (30 * 5 * 60 + 10 * 30 * 60)
        + ", best: " + matrixChain(new int[]{10, 30, 5, 60}));
```
**Output**:
```
(AB)C: 4500, A(BC): 27000, best: 4500
```

### 8.6 Which Pattern?

| Words in the task | Pattern | Time |
|---|---|---|
| "In how many ways", steps | One dimension, add | O(n) |
| "Fewest", "best value", limited capacity | Knapsack | O(n · W) |
| Each thing once / as often as you like | Loop backwards / forwards | O(n · W) |
| Two strings | Two-dimensional table | O(n · m) |
| Palindrome, brackets, "last cut" | Interval `dp[i][j]` | O(n²) – O(n³) |
| "Longest … subsequence" of an array | `dp[i]` = ends at i | O(n²) or O(n log n) |
| Grid, right and down | Row by row | O(n · m) |

---

## 9. Greedy Algorithms (Stretch)

**Greedy** = always take what looks best now, and never go back. It is fast and simple, but it is only correct for some problems. You need a **reason**.

### 9.1 Coins: Works or Not?

```java
static int greedyCoins(int[] coins, int amount) {
    int n = 0;
    for (int c : Arrays.stream(coins).boxed().sorted(Comparator.reverseOrder()).toList()) {
        n += amount / c;
        amount %= c;
    }
    return amount == 0 ? n : -1;
}
static int best(int[] coins, int amount) {
    int[] dp = new int[amount + 1]; Arrays.fill(dp, amount + 1); dp[0] = 0;
    for (int a = 1; a <= amount; a++) for (int c : coins) if (c <= a) dp[a] = Math.min(dp[a], dp[a - c] + 1);
    return dp[amount] > amount ? -1 : dp[amount];
}
int[] real = {1, 2, 5, 10, 20, 50}, strange = {1, 3, 4};
System.out.println("real coins, equal up to 500: "
        + IntStream.rangeClosed(1, 500).allMatch(a -> greedyCoins(real, a) == best(real, a)));
System.out.println("coins 1, 3, 4, amount 6: greedy " + greedyCoins(strange, 6) + " (4+1+1), best "
        + best(strange, 6) + " (3+3)");
```
**Output**:
```
real coins, equal up to 500: true
coins 1, 3, 4, amount 6: greedy 3 (4+1+1), best 2 (3+3)
```

### 9.2 Intervals

**Activity selection**: as many meetings as possible in one room. Sort by the **end**: whoever ends first leaves the most time for the others.

**Minimum platforms**: how many trains (or patients) are there at the same time?

```java
static List<int[]> activities(int[][] m) {
    var sorted = Arrays.stream(m).sorted(Comparator.comparingInt(x -> x[1])).toList();
    var chosen = new ArrayList<int[]>(); int end = Integer.MIN_VALUE;
    for (int[] x : sorted) if (x[0] >= end) { chosen.add(x); end = x[1]; }
    return chosen;
}
static int platforms(int[] arrive, int[] depart) {
    int[] a = arrive.clone(), d = depart.clone(); Arrays.sort(a); Arrays.sort(d);
    int now = 0, most = 0;
    for (int i = 0, j = 0; i < a.length; ) if (a[i] <= d[j]) {
        most = Math.max(most, ++now);
        i++;
    } else { now--; j++; }
    return most;
}
System.out.println(activities(new int[][]{{1, 4}, {3, 5}, {0, 6}, {5, 7}, {3, 9}, {5, 9}, {6, 10},
        {8, 11}}).stream().map(Arrays::toString).toList());
System.out.println(platforms(new int[]{900, 940, 950, 1100, 1500, 1800},
        new int[]{910, 1200, 1120, 1130, 1900, 2000}) + " platforms");
```
**Output**:
```
[[1, 4], [5, 7], [8, 11]]
3 platforms
```

Why not sort by the start, or by the length? Counterexamples: one meeting begins first but lasts all day. A short one lies exactly between two others and blocks both.

### 9.3 Fractional Knapsack and Job Sequencing

If things can be **divided** (flour, not laptops), greedy is correct: take the best value per kilogram first.

**Job sequencing**: each job takes one day, has a deadline and a profit. Take the most valuable first, and put it on the **latest** free day.

```java
record Item(double weight, double value) {}
static double fractional(List<Item> items, double capacity) {
    double total = 0;
    for (Item i : items.stream().sorted(Comparator.comparingDouble((Item x) -> x.value() / x.weight())
            .reversed()).toList()) {
        double take = Math.min(capacity, i.weight());
        total += take * i.value() / i.weight(); capacity -= take;
    }
    return total;
}
record Job(String name, int deadline, int profit) {}
static String schedule(List<Job> jobs) {
    var day = new TreeMap<Integer, Job>();
    for (Job j : jobs.stream().sorted(Comparator.comparingInt(Job::profit).reversed()).toList())
        for (int d = j.deadline(); d > 0; d--) if (day.putIfAbsent(d, j) == null) break;
    return day.values().stream().map(Job::name).toList() + " profit "
            + day.values().stream().mapToInt(Job::profit).sum();
}
System.out.println(fractional(List.of(new Item(10, 60), new Item(20, 100), new Item(30, 120)), 50));
System.out.println(schedule(List.of(new Job("a", 2, 100), new Job("b", 1, 19), new Job("c", 2, 27),
        new Job("d", 1, 25), new Job("e", 3, 15))));
```
**Output**:
```
240.0
[c, a, e] profit 142
```

**Huffman coding** (awareness): frequent characters get short codes. The greedy step: always join the two **rarest** nodes, with a `PriorityQueue`. ZIP and JPEG use it.

```java
record Node(char c, int count, Node left, Node right) {}
static void codes(Node n, String code, Map<Character, String> out) {
    if (n.left() == null) { out.put(n.c(), code); return; }
    codes(n.left(), code + "0", out);
    codes(n.right(), code + "1", out);
}
String text = "aaaaaabbbccd";
var q = new PriorityQueue<Node>(Comparator.comparingInt(Node::count).thenComparing(Node::c));
text.chars().mapToObj(c -> (char) c).collect(Collectors.groupingBy(c -> c, TreeMap::new, Collectors.counting()))
        .forEach((c, n) -> q.add(new Node(c, n.intValue(), null, null)));
while (q.size() > 1) {
    Node a = q.poll(), b = q.poll();                        // the two rarest
    q.add(new Node((char) Math.min(a.c(), b.c()), a.count() + b.count(), a, b));
}
var codes = new TreeMap<Character, String>();
codes(q.poll(), "", codes);
int bits = text.chars().map(c -> codes.get((char) c).length()).sum();
System.out.println(codes + ": " + bits + " bits instead of " + text.length() * 8);
```
**Output**:
```
{a=0, b=10, c=111, d=110}: 21 bits instead of 96
```

No code is the beginning of another one. So the text can be read back without separators.

### 9.4 Greedy or DP?

| | Greedy | Dynamic programming |
|---|---|---|
| Decision | One, final | Compares all possibilities |
| Time | Usually O(n log n) because of sorting | O(n · W), O(n²) … |
| Correct | Only with a proof | Always, if the transition is right |
| Test | Look for a counterexample with small numbers | – |
| Examples | Fractional knapsack, intervals, Dijkstra, Huffman | 0/1 knapsack, coins, LCS |

**In an interview**: "My first idea is greedy. Let me look for a counterexample." If you find one, change to DP. This sentence makes a better impression than an immediate solution.

---

## 10. Practice — Solved

### 10.1 Find the SOLID Violations

**Task**: which principles are broken here?

```java
class ReportService {
    private final MySqlConnection db = new MySqlConnection("prod-db");         // (1)

    byte[] create(String type, long patientId) {
        var data = db.query("SELECT … WHERE id = " + patientId);               // (2)
        if (type.equals("PDF")) return toPdf(data);                            // (3)
        else if (type.equals("CSV")) return toCsv(data);
        else throw new RuntimeException("type");
    }
    void mail(byte[] report, String to) { /* SMTP */ }                         // (4)
}
class ReadOnlyReportService extends ReportService {
    @Override void mail(byte[] r, String to) { throw new UnsupportedOperationException(); }        // (5)
}
```

| # | Principle | Reason |
|---|---|---|
| 1 | **D** | Creates a detail itself; no test without the production database |
| 2 | **S** | SQL in the business logic (and concatenation: SQL injection, if it were a string) |
| 3 | **O** | Each format changes the class |
| 4 | **S** | Creating and sending are two tasks |
| 5 | **L**, and **I** | The subclass cannot do what the base class promises; the interface is too large |

**Solution:**

```java
record Report(long patientId, List<String> lines) {}
interface ReportData { Report load(long patientId); }
interface Format { String type(); byte[] write(Report r); }
interface Sender { void send(byte[] file, String to); }

record Csv() implements Format {
    public String type() { return "CSV"; }
    public byte[] write(Report r) { return String.join(";", r.lines()).getBytes(); }
}
record Html() implements Format {
    public String type() { return "HTML"; }
    public byte[] write(Report r) { return ("<p>" + String.join("<br>", r.lines()) + "</p>").getBytes(); }
}

class ReportService {                                       // only creates
    private final ReportData data; private final Map<String, Format> formats;
    ReportService(ReportData data, List<Format> all) {
        this.data = data;
        formats = all.stream().collect(Collectors.toMap(Format::type, f -> f));
    }
    byte[] create(String type, long id) {
        var f = Optional.ofNullable(formats.get(type))
                .orElseThrow(() -> new IllegalArgumentException("unknown format " + type + ", known: "
                + new TreeSet<>(formats.keySet())));
        return f.write(data.load(id));
    }
}
class ReportMailer {                                        // only coordinates
    private final ReportService reports; private final Sender sender;
    ReportMailer(ReportService r, Sender s) { reports = r; sender = s; }
    void send(String type, long id, String to) { sender.send(reports.create(type, id), to); }
}
var reports = new ReportService(id -> new Report(id, List.of("Hb 13.5", "K 4.1")),
        List.of(new Csv(), new Html()));
new ReportMailer(reports, (file, to) -> System.out.println(to + " ← " + new String(file)))
        .send("HTML", 7, "ward");
System.out.println(new String(reports.create("CSV", 7)));
try { reports.create("PDF", 7); } catch (IllegalArgumentException e) { System.out.println(e.getMessage()); }
```
**Output**:
```
ward ← <p>Hb 13.5<br>K 4.1</p>
Hb 13.5;K 4.1
unknown format PDF, known: [CSV, HTML]
```

Whoever only wants to read simply takes `ReportService`. No subclass that forbids something is necessary.

### 10.2 Design a Rate Limiter per User

**Task**: 5 requests per second and user, many users, thread-safe, and memory must not grow forever.

```java
class UserLimiter {
    private record Bucket(double tokens, long at) {}
    private final Map<String, Bucket> buckets = new ConcurrentHashMap<>();
    private final double capacity, perMs;
    UserLimiter(double capacity, double perSecond) { this.capacity = capacity; perMs = perSecond / 1000; }

    boolean allow(String user, long now) {
        boolean[] ok = new boolean[1];
        buckets.compute(user, (u, b) -> {                   // atomic per key; other users do not wait
            double t = b == null ? capacity : Math.min(capacity, b.tokens() + (now - b.at()) * perMs);
            ok[0] = t >= 1;
            return new Bucket(ok[0] ? t - 1 : t, now);
        });
        return ok[0];
    }
    // full bucket = as if new
    void cleanUp(long now) {
        buckets.values().removeIf(b -> b.tokens() + (now - b.at()) * perMs >= capacity);
    }
    int size() { return buckets.size(); }
}
var limiter = new UserLimiter(5, 5);
System.out.println("asha: " + IntStream.range(0, 8)
        .mapToObj(i -> limiter.allow("asha", 0) ? "ok" : "429").toList());
System.out.println("ravi: " + limiter.allow("ravi", 0) + ", asha after 200 ms: "
        + limiter.allow("asha", 200) + " " + limiter.allow("asha", 200));

var count = new AtomicInteger();
try (var pool = Executors.newFixedThreadPool(8)) {
    for (int i = 0; i < 1000; i++) pool.submit(() -> { if (limiter.allow("load", 0)) count.incrementAndGet(); });
}
limiter.cleanUp(10_000);
System.out.println("1000 parallel requests: " + count + " allowed; buckets after cleaning: " + limiter.size());
```
**Output**:
```
asha: [ok, ok, ok, ok, ok, 429, 429, 429]
ravi: true, asha after 200 ms: true false
1000 parallel requests: 5 allowed; buckets after cleaning: 0
```

**Follow-ups**: "Several instances?" → Redis with a small Lua script, so that reading and writing are one step. "Which key?" → user or API key; the IP address only for the login, because a whole hospital can have one address.

### 10.3 Design a Notification Service

**Task**: other services want to send mails, SMS and push messages. 5 million per day.

```
 Services ──► API: POST /notifications ──► table + outbox ──► queue: mail ──► workers ──► mail provider
              (Idempotency-Key)                            ├─► queue: sms  ──► workers ──► SMS provider
              answer: 202 Accepted                         └─► queue: push ──► workers ──► push provider
                                                                   │
                                                                   └─ 5 failures ──► dead letter queue
```

| Question | Decision |
|---|---|
| Synchronous or asynchronous? | `202 Accepted`; nobody waits for a mail server |
| Why one queue per channel? | A slow SMS provider must not stop the mails (*bulkhead*) |
| Sent twice? | Idempotency key, unique in the table |
| The provider is down? | Retry with growing pauses, then a second provider |
| Important before advertising? | A separate queue with priority |
| The user does not want SMS | Table with settings; checked by the service and not by each caller |
| Which patterns? | Strategy (channel), adapter (provider), template for the text |

**Estimate**: 5,000,000 / 86,400 ≈ 58 per second, a peak of perhaps 500. With 200 ms per call, one thread manages 5 per second, so about 100 threads at the peak, spread over a few instances.

### 10.4 Design an Elevator (LLD)

**Task**: one elevator, requests from several floors. In which order does it stop?

It goes on in one direction as long as there are targets, then it turns around (*SCAN*). Two sorted sets are enough:

```java
class Elevator {
    enum Direction { UP, DOWN, IDLE }
    private int floor; private Direction direction = Direction.IDLE;
    private final TreeSet<Integer> targets = new TreeSet<>();
    Elevator(int floor) { this.floor = floor; }

    void request(int f) { targets.add(f); }

    Optional<Integer> nextStop() {
        if (targets.isEmpty()) { direction = Direction.IDLE; return Optional.empty(); }
        Integer up = targets.ceiling(floor), down = targets.floor(floor);
        boolean goUp = switch (direction) {
            case UP -> up != null;                          // go on, if there is something above
            case DOWN -> down == null;
            case IDLE -> down == null || up != null && up - floor <= floor - down;                 // the nearest
        };
        direction = goUp ? Direction.UP : Direction.DOWN;
        floor = goUp ? up : down;
        targets.remove(floor);
        return Optional.of(floor);
    }
}
var e = new Elevator(4);
for (int f : new int[]{7, 2, 5, 9}) e.request(f);
var stops = new ArrayList<Integer>();
stops.add(e.nextStop().get());
e.request(3); e.request(6);                                 // pressed while travelling
for (var s = e.nextStop(); s.isPresent(); s = e.nextStop()) stops.add(s.get());
System.out.println(stops);
```
**Output**:
```
[5, 6, 7, 9, 3, 2]
```

**Follow-ups**: several elevators → a `Dispatcher` with a strategy ("the nearest one in the right direction"). States such as "door open" → state pattern (Day 21).

### 10.5 Cache in Front of a Slow Query

**Task**: a dashboard asks for the bed occupancy every second. 200 users, and the query takes 800 ms. What do you do?

1. **Look at the query first**: index, execution plan (Day 11). Perhaps the problem is solved then.
2. 200 identical queries per second → **cache with a TTL of 5 seconds**. Then there is 1 query per 5 seconds instead of 1,000.
3. When the entry expires, 200 requests come at once → `sync = true`, only one loads.
4. Better: a job calculates the value every 5 seconds. Nobody ever waits.
5. Ask the department: "Is a value from 5 seconds ago acceptable?" For a dashboard yes, for assigning a bed no.

```java
long requestsPerSecond = 200, ttl = 5;
System.out.println("queries in 5 s without cache: " + requestsPerSecond * ttl + ", with: 1, hit rate "
        + (100.0 * (requestsPerSecond * ttl - 1) / (requestsPerSecond * ttl)) + " %");
```
**Output**:
```
queries in 5 s without cache: 1000, with: 1, hit rate 99.9 %
```

### 10.6 More DP Tasks

**Word break**: can a text be divided into words of a dictionary? **Decode ways**: "A" = 1 … "Z" = 26, how many readings does a number have? **Largest product** of a subarray.

```java
static boolean wordBreak(String s, Set<String> words) {
    boolean[] dp = new boolean[s.length() + 1];             // dp[i]: the first i characters can be divided
    dp[0] = true;
    for (int i = 1; i <= s.length(); i++)
        for (int j = 0; j < i && !dp[i]; j++) dp[i] = dp[j] && words.contains(s.substring(j, i));
    return dp[s.length()];
}
static int decodeWays(String s) {
    int[] dp = new int[s.length() + 1];
    dp[0] = 1;
    for (int i = 1; i <= s.length(); i++) {
        if (s.charAt(i - 1) != '0') dp[i] += dp[i - 1];     // one digit
        if (i > 1) {
            int two = Integer.parseInt(s.substring(i - 2, i));
            if (two >= 10 && two <= 26) dp[i] += dp[i - 2];
        }
    }
    return dp[s.length()];
}
static int maxProduct(int[] a) {
    int best = a[0], hi = a[0], lo = a[0];
    for (int i = 1; i < a.length; i++) {
        int x = a[i], h = Math.max(x, Math.max(hi * x, lo * x));
        // minus · minus = plus, so remember the smallest, too
        lo = Math.min(x, Math.min(hi * x, lo * x)); hi = h;
        best = Math.max(best, hi);
    }
    return best;
}
System.out.println(wordBreak("bloodtest", Set.of("blood", "test", "bloo")) + " "
        + wordBreak("bloodtests", Set.of("blood", "test")));
System.out.println(decodeWays("226") + " " + decodeWays("06") + " " + decodeWays("10") + ", product "
        + maxProduct(new int[]{2, 3, -2, 4, -1}));
```
**Output**:
```
true false
3 0 1, product 48
```

### 10.7 From Recursion to a Table

**Task**: solve "minimum cost to climb stairs" (each step costs something, you may take 1 or 2 steps) in three stages. This is the way you should show it in an interview:

```java
static int recursive(int[] cost, int i) {
    return i < 2 ? 0 : Math.min(recursive(cost, i - 1) + cost[i - 1], recursive(cost, i - 2) + cost[i - 2]);
}

static int memo(int[] cost, int i, Integer[] m) {
    if (i < 2) return 0;
    if (m[i] == null) m[i] = Math.min(memo(cost, i - 1, m) + cost[i - 1], memo(cost, i - 2, m) + cost[i - 2]);
    return m[i];
}
static int table(int[] cost) {
    int a = 0, b = 0;
    for (int i = 2; i <= cost.length; i++) { int c = Math.min(b + cost[i - 1], a + cost[i - 2]); a = b; b = c; }
    return b;
}
int[] cost = {1, 100, 1, 1, 1, 100, 1, 1, 100, 1};
System.out.println(recursive(cost, cost.length) + " "
        + memo(cost, cost.length, new Integer[cost.length + 1]) + " " + table(cost));
```
**Output**:
```
6 6 6
```

1. **Recursion**: write down the decision. 2. **Memory**: `Integer[]` with `null` = "not yet calculated". 3. **Table**: turn the order around. 4. **Save memory**: which old values are still needed?

### 10.8 Greedy Tasks

**Jump game**: each number says how far you may jump. Can you reach the end, and with how many jumps? **Gas station**: from which station can you drive around the circle?

```java
static boolean canReach(int[] a) {
    int far = 0;
    for (int i = 0; i <= far && i < a.length; i++) far = Math.max(far, i + a[i]);
    return far >= a.length - 1;
}

static int jumps(int[] a) {
    int n = 0, end = 0, far = 0;
    for (int i = 0; i < a.length - 1; i++) { far = Math.max(far, i + a[i]); if (i == end) { n++; end = far; } }
    return n;
}
static int start(int[] gas, int[] cost) {
    int total = 0, tank = 0, start = 0;
    for (int i = 0; i < gas.length; i++) {
        int d = gas[i] - cost[i]; total += d; tank += d;
        if (tank < 0) { start = i + 1; tank = 0; }          // no start between the old one and i can work
    }
    return total >= 0 ? start : -1;
}
System.out.println(canReach(new int[]{2, 3, 1, 1, 4}) + " " + canReach(new int[]{3, 2, 1, 0, 4})
        + ", jumps " + jumps(new int[]{2, 3, 1, 1, 4}) + ", station " + start(new int[]{1, 2, 3, 4, 5},
        new int[]{3, 4, 5, 1, 2}));
```
**Output**:
```
true false, jumps 2, station 3
```

### 10.9 Choose the Building Block

| Requirement | Building block |
|---|---|
| Images load slowly for users in other countries | CDN |
| The same three queries are 80 % of the load | Cache |
| Sending the invoice takes 6 seconds | Queue |
| One client sends 10,000 requests per minute | Rate limiter |
| Reports slow down the daily work | Read replica |
| The table has 5 billion rows, and writing is too slow | Sharding, before that archive |
| One server crashes and everything stops | Load balancer + a second instance |
| After the login, the user is sometimes unknown | Session in Redis, or a token |
| A search with typing errors in long texts | Search index (Elasticsearch) |
| 10 GB videos | Object store (S3), only the address in the database |

### 10.10 A Cache With Expiry and Size Limit

**Task**: "Write a thread-safe cache with TTL and a maximum size." It combines Day 6, Day 19 and today:

```java
class TtlCache<K, V> {
    private record Timed<V>(V value, long until) {}
    private final int max; private final long ttl; private final LongSupplier clock;
    private final LinkedHashMap<K, Timed<V>> map = new LinkedHashMap<>(16, 0.75f, true);  // access order = LRU
    long hits, misses;
    TtlCache(int max, long ttl, LongSupplier clock) { this.max = max; this.ttl = ttl; this.clock = clock; }

    synchronized V get(K key, Function<K, V> load) {        // synchronized: get() changes the order, too
        var t = map.get(key);
        if (t != null && clock.getAsLong() < t.until()) { hits++; return t.value(); }
        misses++;
        V v = load.apply(key);
        map.put(key, new Timed<>(v, clock.getAsLong() + ttl));
        // the one not used for the longest time
        if (map.size() > max) map.remove(map.keySet().iterator().next());
        return v;
    }
    synchronized void evict(K key) { map.remove(key); }
    synchronized Set<K> keys() { return new LinkedHashSet<>(map.keySet()); }
}
long[] now = {0};
var cache = new TtlCache<String, String>(2, 100, () -> now[0]);
Function<String, String> load = k -> k.toUpperCase();
cache.get("a", load); cache.get("b", load); cache.get("a", load); cache.get("c", load);
System.out.println("after a b a c: " + cache.keys());
now[0] = 150;
cache.get("a", load);
System.out.println("hits " + cache.hits + ", misses " + cache.misses
        + " (the last one, because the entry was too old)");
```
**Output**:
```
after a b a c: [a, c]
hits 1, misses 4 (the last one, because the entry was too old)
```

**Weak points you should mention yourself**: while one key is loading, all others wait. Better is one lock per key, or `ConcurrentHashMap<K, CompletableFuture<V>>`. Old entries that nobody asks for stay until the limit is reached. In a real project: "I would use Caffeine, which solves both."

### 10.11 Design a Document Store

**Task**: doctors upload documents (PDF, up to 50 MB), sign them, and find them again. 20,000 per day. They must be kept for 10 years.

```java
double perDay = 20_000, mb = 2, years = 10;
System.out.printf("%.0f GB per day, %.0f TB in %.0f years, %.1f uploads per second%n", perDay * mb / 1000,
        perDay * mb * 365 * years / 1e6, years, perDay / 86_400);
```
**Output**:
```
40 GB per day, 146 TB in 10 years, 0.2 uploads per second
```

**Conclusion**: few requests, but a lot of data. The storage is the topic here, not the number of servers.

```
 Browser ──1. POST /documents (name, size, patient)──► Service ──► database: metadata, status UPLOADING
         ◄─2. address for the upload, valid 10 minutes──┘
         ──3. PUT file ─────────────────────────────────► object store
                                                              │ 4. event "file is complete"
                                                              ▼
                                               queue ──► virus scan ──► status READY ──► signature
```

| Decision | Reason |
|---|---|
| Files in an object store, only metadata in the database | 146 TB in the database would make each backup impossible |
| The browser uploads **directly** with a signed address | The service does not have to pass on 50 MB |
| Status in the table | An interrupted upload is visible and can be cleaned up |
| Virus scan over a queue | It takes seconds; the doctor does not wait |
| Never overwrite: a new version instead | A signed document must not be changed |
| Checksum (SHA-256) in the table | Proves that nothing was changed |
| Every access is written into an audit table | Health data: who has seen what? |
| Older than one year → cheaper storage class | Hardly anybody reads it |

```java
static String sha256(byte[] b) throws Exception {
    return HexFormat.of().formatHex(java.security.MessageDigest.getInstance("SHA-256").digest(b));
}
byte[] signed = "I agree to the treatment".getBytes();
String stored = sha256(signed);
byte[] later = "I agree to the treatments".getBytes();
System.out.println("unchanged: " + sha256(signed).equals(stored) + ", changed document detected: "
        + !sha256(later).equals(stored));
```
**Output**:
```
unchanged: true, changed document detected: true
```

### 10.12 Do You Talk Like a Designer?

| Weak | Strong |
|---|---|
| "I take MongoDB, because it scales." | "20 writes per second. A relational database is enough, and I need transactions." |
| "We use a cache." | "Cache-aside with 60 seconds TTL. An old value is acceptable, because …" |
| "The service must never fail." | "99.9 % means almost 9 hours per year. Is that enough for the department?" |
| "Then I do microservices." | "I start with one application with clear modules. I would split off the part with a different load." |
| "That's done with Kafka." | "The mail may arrive later, so a queue. RabbitMQ or Kafka? We don't need the history, so RabbitMQ." |
| Silence | "I'm thinking about two ways …" |

### 10.13 Design a Small Online Shop

**Ask first**: How many products and orders per day? *(10,000 products, 5,000 orders)* What must never happen? *(Selling something that is not there, charging twice)* Is payment done by an external provider? *(Yes)*

**Estimate**: 5,000 orders per day are less than one per second, even with ten times as many in a sale about one per second. But each order is preceded by many page views. So: **reading must be fast, ordering must be correct.**

```
 Browser ─► CDN (images)
    │
    ▼
 Load balancer ─► Shop (2×, stateless) ─► Cache: products
                     │        │
                     │        └────────► Database: products, stock, carts, orders
                     │                        │ outbox
                     ▼                        ▼
               Payment provider            Queue ─► E-mail, shipping, statistics
               (callback)
```

| Table | Important columns | Rule in the database |
|---|---|---|
| `products` | id, name, price | – |
| `stock` | product_id, quantity | `CHECK (quantity >= 0)` |
| `orders` | id, customer_id, status, idempotency_key | `UNIQUE (idempotency_key)` |
| `order_items` | order_id, product_id, quantity, **price** | Copy the price: it may change tomorrow, but not for this order |
| `payments` | order_id, provider_id, status | `UNIQUE (provider_id)` against double callbacks |

**The status of an order** only moves along these lines:

```
 NEW ──► PAID ──► SHIPPED ──► DELIVERED
  │        │
  └────────┴──► CANCELLED      (give the stock back; if paid, refund)
```

**The critical place** is the last piece. Fifty customers at the same time, three pieces in stock, and one customer clicks twice:

```java
enum Status { NEW, PAID, SHIPPED, CANCELLED }
class Shop {
    private final Map<String, Integer> stock = new ConcurrentHashMap<>(Map.of("mask", 3));
    private final Map<String, Status> orders = new ConcurrentHashMap<>();
    /** like UPDATE stock SET quantity = quantity - 1 WHERE id = ? AND quantity >= 1 */
    private boolean reserve(String product) {
        var ok = new boolean[1];
        stock.computeIfPresent(product, (k, n) -> { if (n < 1) return n; ok[0] = true; return n - 1; });
        return ok[0];
    }
    String order(String key, String product) {
        if (orders.putIfAbsent(key, Status.NEW) != null) return "already received";  // UNIQUE (idempotency_key)
        if (reserve(product)) return "ok";
        orders.put(key, Status.CANCELLED); return "sold out";
    }
    void paymentFailed(String key, String product) {
        if (orders.replace(key, Status.NEW, Status.CANCELLED)) stock.merge(product, 1, Integer::sum);
    }
    int left(String product) { return stock.get(product); }
}
var shop = new Shop(); var results = new ConcurrentLinkedQueue<String>();
try (var pool = Executors.newFixedThreadPool(16)) {
    for (int i = 0; i < 50; i++) {
        String key = "order-" + i;
        pool.submit(() -> results.add(shop.order(key, "mask")));
    }
}
System.out.println(new TreeMap<>(results.stream()
        .collect(Collectors.groupingBy(x -> x, Collectors.counting()))) + ", left " + shop.left("mask"));

String first = shop.order("order-100", "mask");
System.out.println("second click with the same key: " + shop.order("order-100", "mask"));

// the callback comes twice
var small = new Shop();
small.order("x", "mask");
small.paymentFailed("x", "mask");
small.paymentFailed("x", "mask");
System.out.println("payment failed, stock again: " + small.left("mask"));
```
**Output**:
```
{ok=3, sold out=47}, left 0
second click with the same key: already received
payment failed, stock again: 3
```

**What the interviewer asks next**

| Question | Answer |
|---|---|
| "When do you reduce the stock: with the cart or with the order?" | "With the order. In the cart, it would be blocked for hours. I reserve when ordering, for example for 15 minutes, until the payment is there." |
| "What if the payment succeeds, but our server crashes?" | "The provider repeats the callback. In addition, a job asks about orders that have been *NEW* for more than 15 minutes." |
| "May the price come from the browser?" | "Never. The browser only sends product and quantity. The price comes from our database." |
| "How do you survive a sale?" | "Cache for product pages, CDN for images, several instances. And the order goes through a queue if necessary: 'We are processing your order.'" |
| "Microservices?" | "Not with this size. One application with modules: catalogue, order, payment. If something is split off, then the catalogue, because it is read most often." |

### 10.14 Design a Task Scheduler

*"Users can create tasks that run at a certain time, for example a report every night at two."*

**Ask first**: How exact? *(To the minute)* How many? *(100,000 tasks per day)* May a task run twice? *(Better not, but once too often is better than never)*

**The inside of one server** is a `PriorityQueue` sorted by time. The worker looks at the first element and sleeps until then. The clock is passed in here, so that you can see the behaviour without waiting:

```java
record Task(String name, long at, long every, int attempt) { }
class Scheduler {
    private final PriorityQueue<Task> queue = new PriorityQueue<>(Comparator.comparingLong(Task::at)
            .thenComparing(Task::name));
    private final Predicate<Task> work; final List<String> log = new ArrayList<>();
    Scheduler(Predicate<Task> work) { this.work = work; }
    void add(String name, long at, long every) { queue.add(new Task(name, at, every, 1)); }
    void runUntil(long now) {
        while (!queue.isEmpty() && queue.peek().at() <= now) {
            Task t = queue.poll();
            boolean ok = work.test(t); log.add(t.at() + ":" + t.name() + (ok ? "" : "✘"));
            // again after 2, 4 minutes
            if (!ok && t.attempt() < 3)
                queue.add(new Task(t.name(), t.at() + (1L << t.attempt()), t.every(), t.attempt() + 1));
            else if (t.every() > 0) queue.add(new Task(t.name(), t.at() + t.every(), t.every(), 1));
        }
    }
}
var s = new Scheduler(t -> !(t.name().equals("mail") && t.attempt() < 3));  // the mail only works the third time
s.add("report", 10, 10); s.add("mail", 5, 0); s.add("backup", 25, 0);
s.runUntil(30);
System.out.println(s.log);
```
**Output**:
```
[5:mail✘, 7:mail✘, 10:report, 11:mail, 20:report, 25:backup, 30:report]
```

The JDK has this ready: `ScheduledExecutorService`, and in Spring `@Scheduled`. The real task begins with **several servers** and restarts:

```
 API ─► tasks (id, run_at, status, locked_until, attempts)
              ▲            │ every few seconds: "which are due?"
              │            ▼
              │      Worker 1   Worker 2   Worker 3        each one takes some tasks and locks them
              └────────────┴──────────┴──────────┘         DONE or new time
```

**Each worker takes work with one statement**, so two never get the same task. T-SQL, not run here:

```sql
UPDATE TOP (10) tasks WITH (READPAST, UPDLOCK, ROWLOCK)          -- skip rows that others have locked
SET    status = 'RUNNING', locked_until = DATEADD(MINUTE, 5, SYSUTCDATETIME()), attempts = attempts + 1
OUTPUT inserted.id, inserted.payload
WHERE  run_at <= SYSUTCDATETIME()
  AND (status = 'WAITING' OR (status = 'RUNNING' AND locked_until < SYSUTCDATETIME()));   -- the worker has crashed
```

| Question | Answer |
|---|---|
| "A worker crashes in the middle of a task." | "`locked_until` expires, and another one takes over. So a task can run twice and must be idempotent." |
| "A task takes longer than five minutes." | "The worker extends the lock regularly, as a sign of life." |
| "100,000 tasks at midnight?" | "Distribute by a random offset of a few minutes, where it does not matter. And more workers." |
| "Time zones, change to summer time?" | "Save the rule and the zone, calculate the next time from them, store it as UTC. 02:30 can be missing once a year or occur twice." |
| "What do you monitor?" | "The age of the oldest due task. If it grows, there are too few workers or something is stuck." |
| "Is there something ready-made?" | "Yes: Quartz with a database, ShedLock for `@Scheduled` on several instances, Kubernetes CronJob for complete processes." |

---

## 11. Common Mistakes & Anti-Patterns

### Mistake 1: An Interface for Every Class

`UserService` + `UserServiceImpl`, although there will never be a second one. ✅ An interface where there are several implementations or a border to the outside. Mockito can mock classes as well.

### Mistake 2: Understanding SRP as "One Method per Class"

200 classes with 10 lines each, and nobody finds the process any more. ✅ One **reason for change**.

### Mistake 3: DRY at Any Price

A shared method with five `boolean` parameters. ✅ Only join what changes for the same reason.

### Mistake 4: Drawing Immediately

Ten boxes before you know who uses it. ✅ Five minutes of questions and a small estimate first.

### Mistake 5: Kafka, Redis and Kubernetes for 100 Users

✅ Calculate. Start with one application and one database, and say **when** you would add the next part.

### Mistake 6: Forgetting the Weak Point

```java
double server = 0.99, database = 0.99;
System.out.printf("one server + one database: %.2f %%%n", 100 * server * database);
System.out.printf("three servers + one database: %.2f %%%n", 100 * (1 - Math.pow(1 - server, 3)) * database);
System.out.printf("three servers + two databases: %.2f %%%n",
        100 * (1 - Math.pow(1 - server, 3)) * (1 - Math.pow(1 - database, 2)));
```
**Output**:
```
one server + one database: 98.01 %
three servers + one database: 99.00 %
three servers + two databases: 99.99 %
```

Three application servers do not help much if there is only one database. ✅ Go through the drawing: "What happens if **this** box fails?" (The calculation assumes that failures are independent. In reality, they often are not.)

### Mistake 7: A Cache Without a Plan for Changes

"We take Redis" – and when is the entry deleted? ✅ Always say TTL, deletion and what an old value would mean.

### Mistake 8: Sharding as the First Idea

✅ Index → cache → replica → larger machine → archive → sharding.

### Mistake 9: Wrong Loop Direction in the Knapsack

```java
static int wrong(int[] weight, int[] value, int cap) {
    int[] dp = new int[cap + 1];
    for (int i = 0; i < weight.length; i++)
        for (int w = weight[i]; w <= cap; w++) dp[w] = Math.max(dp[w], dp[w - weight[i]] + value[i]);
    return dp[cap];
}
System.out.println("one laptop (2 kg, value 10), 6 kg allowed: " + wrong(new int[]{2}, new int[]{10}, 6));
```
**Output**:
```
one laptop (2 kg, value 10), 6 kg allowed: 30
```

The one laptop was packed three times. ✅ 0/1 → backwards.

### Mistake 10: Greedy Without a Reason

✅ Look for a counterexample, or say why it is correct.

---

## 12. Interview Questions & Answers

### Category A: SOLID (9 Questions)

---

**Q1 🟢: What does SOLID mean?**

**Answer**: Single responsibility, open/closed, Liskov substitution, interface segregation and dependency inversion. Five principles that make classes easy to understand, test and change.

---

**Q2 🟡: Explain the single responsibility principle with an example.**

**Answer**: A class should have only one reason to change. If a `UserService` checks, stores and sends mails, three different requirements change it. I move the storage into a repository and the mail into its own class. The service only coordinates.

---

**Q3 🟡: How do you add a new payment method without changing the existing code?**

**Answer**: With the open/closed principle. There is an interface `PaymentMethod`, and each method is an implementation. Spring injects all of them as a list or map. A new one is a new class, and the tested code stays untouched.

---

**Q4 🟡: Why is a square not a rectangle in code?**

**Answer**: A rectangle promises that width and height can be changed independently. A square breaks this promise, so code that works with rectangles gets wrong results. This is a violation of Liskov. Without setters, or without the inheritance, the problem disappears.

---

**Q5 🔴: How do you recognise a violation of Liskov in a code review?**

**Answer**: By an `UnsupportedOperationException` in a subclass, by `instanceof` in the calling code, by an empty overridden method, or if the subclass demands more or returns less than the base class. Usually composition is the better solution.

---

**Q6 🟡: What is interface segregation?**

**Answer**: Several small interfaces are better than one large one. A simple printer should not have to implement `fax()`. In my code, I separate abilities such as `Printable` and `Signable`. A caller gets only what it needs.

---

**Q7 🟡: What is the difference between dependency inversion and dependency injection?**

**Answer**: Inversion is the principle: the business logic depends on an interface and not on a concrete class. Injection is the technique with which the object comes from outside, for example over the constructor. Spring does the injection, but I must create the interface myself.

---

**Q8 🟡: Which SOLID principles does Spring support?**

**Answer**: Mainly dependency inversion with its container. Open/closed: with a new bean, I extend the behaviour without changing old code. AOP helps with single responsibility, because transactions and logging are not in the business code.

---

**Q9 🔴: Can one overdo SOLID?**

**Answer**: Yes. Too many small classes and interfaces with a single implementation make code difficult to follow. I start simply and split if a class changes for different reasons or a second implementation comes. SOLID is a tool and not a goal.

### Category B: Other Principles and Architecture (6 Questions)

---

**Q10 🟢: What do DRY, KISS and YAGNI mean?**

**Answer**: DRY: each piece of knowledge exists only once. KISS: take the simplest solution that works. YAGNI: do not build anything that nobody needs yet.

---

**Q11 🟡: When is duplicated code all right?**

**Answer**: If the code looks the same by accident but follows different rules. A shared method would connect things that change separately. Between microservices as well, a small duplication is often better than a shared library.

---

**Q12 🟢: What do coupling and cohesion mean?**

**Answer**: Coupling is the dependency between classes, and it should be low. Cohesion says how well the content of one class belongs together, and it should be high. Then a change stays in one place.

---

**Q13 🟢: Why do we use a layered architecture?**

**Answer**: Controller, service and repository have clear tasks. Each layer can be tested alone and exchanged. The business logic does not depend on HTTP, so a scheduler can use it as well.

---

**Q14 🟡: What is the difference between layered and hexagonal architecture?**

**Answer**: In layers, the business logic depends on the data access. In a hexagonal architecture, it is in the middle and defines interfaces, and database and web are adapters. This is worth it for complicated logic. For simple applications, layers are enough.

---

**Q15 🟡: What is the difference between MVC and MVVM?**

**Answer**: In MVC, a controller receives the input and chooses the view. In MVVM, the view is bound to a ViewModel and updates itself when the data changes. Spring MVC uses the first, Angular and Vue are close to the second.

### Category C: Building Blocks (18 Questions)

---

**Q16 🟢: What is the difference between vertical and horizontal scaling?**

**Answer**: Vertical means a stronger machine: simple, but limited, and there is still only one. Horizontal means more machines behind a load balancer. For this, the application must be stateless.

---

**Q17 🟡: What does stateless mean, and how do you achieve it?**

**Answer**: No request depends on the memory of a certain instance. Sessions go to Redis or into a token, files to an object store, and scheduled jobs get a lock. Then I can add and remove instances at any time.

---

**Q18 🟡: Which load balancing algorithms do you know?**

**Answer**: Round robin takes one after the other. The weighted version considers the strength of the servers. Least connections chooses the least busy one and fits requests of different length. IP hash always sends a client to the same server.

---

**Q19 🟡: Explain cache-aside.**

**Answer**: The application asks the cache first. If the value is missing, it reads the database and stores the value in the cache. When something changes, it writes to the database and deletes the cache entry. In Spring, these are `@Cacheable` and `@CacheEvict`.

---

**Q20 🔴: What is the difference between write-through and write-behind?**

**Answer**: Write-through writes into the cache and the database at once: safe but slower. Write-behind writes only into the cache first and into the database later, together with other changes. It is very fast, but data is lost if the cache crashes before that.

---

**Q21 🟡: What is the difference between LRU and LFU?**

**Answer**: LRU removes what was not used for the longest time. LFU removes what was used least often. LRU adapts quickly to new behaviour, LFU survives a single large scan better. LRU is the usual default.

---

**Q22 🔴: What is a cache stampede, and how do you prevent it?**

**Answer**: A popular entry expires, and many requests go to the database at the same time. I let only one request load, with a lock or `sync = true`. In addition, the TTL gets a random part, or the value is renewed in the background before it expires.

---

**Q23 🟡: What do you use Redis for?**

**Answer**: As a shared cache for several instances, for sessions, counters and rate limits, rankings with sorted sets, and simple locks. Each command is atomic, and entries can expire by themselves. I do not use it as the only place for important data.

---

**Q24 🟢: What is a CDN?**

**Answer**: A network of servers all over the world that keep copies of static files. The user loads from a server nearby. Files get a version in their name, so that they can be cached for a very long time.

---

**Q25 🟡: What is the difference between replication and sharding?**

**Answer**: Replication copies the same data to several servers. This helps with reading and failures. Sharding divides the data, so each server has only a part. This helps with writing and with the amount of data. Large systems combine both.

---

**Q26 🔴: A user saves something and sees the old value. What is the reason?**

**Answer**: Probably the value comes from a replica that is behind, or from a cache. After a write, I let this user read from the primary for a short time, or I return the new value in the response. The cache entry must be deleted when writing.

---

**Q27 🔴: How do you choose a sharding key?**

**Answer**: It must appear in nearly every query, spread the data evenly and never change. In a hospital group, the hospital or patient ID fits. The date is bad, because everybody writes into the newest shard.

---

**Q28 🔴: What does consistent hashing solve?**

**Answer**: With `hash % n`, nearly all keys move when a server is added. On a ring, each key belongs to the next server, so only about one n-th moves. Virtual places make the distribution even.

---

**Q29 🟡: Explain CAP.**

**Answer**: If the network between nodes is interrupted, a distributed system must choose: either consistent answers, then it refuses some requests, or it always answers, then values may be old. For an account I choose consistency, for likes availability.

---

**Q30 🟡: Which algorithms for rate limiting do you know?**

**Answer**: Fixed window counts per time window, but allows twice the amount at the border. Sliding window is exact and needs more memory. Token bucket fills steadily and allows short peaks. That is what most gateways use.

---

**Q31 🟡: What does an availability of 99.9 % mean?**

**Answer**: The system may be down for about 8.8 hours per year. Each additional nine costs much more, because servers, database and data centre must exist several times. If a request needs two systems one after the other, their availabilities are multiplied.

---

**Q32 🟡: Is a replica a backup?**

**Answer**: No. A wrong `DELETE` is copied to the replica immediately. The replica protects against the failure of a server. Against wrong or deleted data, I need a backup of an earlier time, and I must have tested restoring it.

---

**Q33 🟡: When do you choose NoSQL?**

**Answer**: If the structure changes a lot, if there is a very large amount of data with simple access by a key, or if a special model fits, such as documents or a graph. For related data with transactions, I stay with a relational database.

### Category D: Design Tasks (11 Questions)

---

**Q34 🟡: How do you start a system design interview?**

**Answer**: With questions: who uses it, how many, more reading or writing, what must never happen, what can we leave out? Then a short estimate, the API and the data model. Only then do I draw the simplest version and improve the bottleneck.

---

**Q35 🟡: What is the difference between high-level and low-level design?**

**Answer**: High-level design shows the large parts: services, databases, queues, data flow and scaling. Low-level design shows classes, interfaces, methods and patterns within one part. "Design a URL shortener" usually means the first, "design a parking lot" the second. If I am not sure, I ask.

---

**Q36 🟡: Should you draw a cache and a queue in every design?**

**Answer**: No. Every additional part costs operation and brings new errors, such as old values or duplicates. I add a part only if the numbers or a requirement ask for it, and I say this reason aloud.

---

**Q37 🟡: How does a URL shortener create the short code?**

**Answer**: Every URL gets a unique number, and I write it in Base62. With 7 characters, there are about 3.5 trillion codes. Each server gets a block of numbers, so there are no collisions and no bottleneck. The number is mixed so that the codes do not follow each other.

---

**Q38 🔴: Why not simply use a hash of the URL?**

**Answer**: A complete hash is too long. If I shorten it, two URLs can get the same code. Then I must check and try again. It is possible, but the counter is simpler. An advantage of the hash is that the same URL always gets the same code.

---

**Q39 🟡: 301 or 302 for the redirect?**

**Answer**: With 301, the browser remembers the target and does not ask again. This saves load, but clicks cannot be counted and the target cannot be changed. For statistics I take 302.

---

**Q40 🟡: Which classes do you need for a parking lot?**

**Answer**: `Vehicle`, `Spot`, `Floor`, `Ticket` and `ParkingLot`, and two interfaces for choosing the spot and for the price. Both are strategies, because these rules change. `ParkingLot` offers only `enter` and `leave`.

---

**Q41 🔴: Two cars arrive at the last spot at the same time. How do you solve this?**

**Answer**: Checking and occupying must be one step. In memory with `compareAndSet`, in the database with an `UPDATE … WHERE vehicle IS NULL` and a look at the number of changed rows. Whoever changes 0 rows looks for the next spot.

---

**Q42 🔴: How do you prevent double bookings of appointments?**

**Answer**: With a unique constraint on doctor and start time. A check in the code alone is not enough, because two requests can check at the same time. I catch the error of the constraint and answer with 409 Conflict.

---

**Q43 🟡: Where do you store large files?**

**Answer**: In an object store such as S3, and only the metadata and the key in the database. The browser uploads directly with a signed address that is valid for a short time. So the application does not have to pass on the data, and the database stays small.

---

**Q44 🔴: Your system must handle ten times the load. What do you do?**

**Answer**: First I measure where the bottleneck is. Often it is a query, so index and execution plan. Then cache, more stateless instances, slow work into a queue, and replicas for reading. Sharding is the last step. After each step, I measure again.

### Category E: Dynamic Programming and Greedy (6 Questions)

---

**Q45 🟡: How do you recognise a dynamic programming problem?**

**Answer**: The task asks for a number of ways, a maximum or a minimum, and each step has a decision. In the recursion, the same subproblems appear several times. Then I store the results.

---

**Q46 🟢: What is the difference between memoization and tabulation?**

**Answer**: Memoization is recursion with a store, from top to bottom. Tabulation fills a table with loops, from bottom to top. The second one needs no stack and can often save memory. The first one is usually easier to write.

---

**Q47 🔴: Why does the inner loop of the 0/1 knapsack run backwards?**

**Answer**: `dp[w - weight]` must still be the value **without** the current thing. If I go forwards, it was already changed, and the thing would be used several times. That is exactly right for the unbounded knapsack.

---

**Q48 🔴: What is the time complexity of the knapsack? Is it polynomial?**

**Answer**: O(n · W). It looks polynomial, but W is a value and not the size of the input. Twice the digits in W mean the square of the work. This is called pseudo-polynomial.

---

**Q49 🟡: What is the difference between a subsequence and a substring?**

**Answer**: A substring has no gaps, a subsequence may have gaps but keeps the order. For "abcde", "bcd" is both, "ace" is only a subsequence. In the DP table for the longest common **substring**, a different character means 0. For the subsequence, it means the maximum of the neighbours.

---

**Q50 🟡: When is a greedy algorithm correct?**

**Answer**: If a locally best choice can always be part of a best overall solution. For intervals, one can show it by exchanging: the meeting that ends first can replace any other first one. If I have no reason, I look for a counterexample.

### Category F: Predict the Output (10 Questions)

---

**Q51 🔴: Predict the output — a square as a rectangle:**
```java
class R { int w = 1, h = 1; void w(int x) { w = x; } void h(int x) { h = x; } int area() { return w * h; } }
class S extends R { void w(int x) { w = h = x; } void h(int x) { w = h = x; } }
R r = new S();
r.w(2); r.h(3); r.w(4);
System.out.println(r.area() + " " + r.h);
```
**Answer**:
```
16 4
```

The last call sets both to 4. With a real rectangle, it would be 12 and 3.

---

**Q52 🟡: Predict the output — LRU with `LinkedHashMap`:**
```java
var lru = new LinkedHashMap<String, Integer>(16, 0.75f, true) {
    protected boolean removeEldestEntry(Map.Entry<String, Integer> e) { return size() > 2; }
};
lru.put("a", 1); lru.put("b", 2); lru.get("a"); lru.put("c", 3); lru.containsKey("a"); lru.put("d", 4);
System.out.println(lru.keySet());
```
**Answer**:
```
[c, d]
```

`get` makes "a" new, so "b" leaves. `containsKey` does **not** count as access, so "a" leaves with the next `put`.

---

**Q53 🟡: Predict the output — climbing stairs with 3 steps:**
```java
int[] dp = new int[6];
dp[0] = 1;
for (int i = 1; i < 6; i++) for (int s = 1; s <= 3; s++) if (i >= s) dp[i] += dp[i - s];
System.out.println(Arrays.toString(dp));
```
**Answer**:
```
[1, 1, 2, 4, 7, 13]
```

Every value is the sum of the last three.

---

**Q54 🔴: Predict the output — coins inside or outside:**
```java
int[] a = new int[5], b = new int[5];
a[0] = b[0] = 1;
for (int c : new int[]{1, 2}) for (int s = c; s < 5; s++) a[s] += a[s - c];
for (int s = 1; s < 5; s++) for (int c : new int[]{1, 2}) if (s >= c) b[s] += b[s - c];
System.out.println(a[4] + " " + b[4]);
```
**Answer**:
```
3 5
```

Coins outside: combinations (1111, 112, 22). Coins inside: the order counts as well (112, 121, 211 …).

---

**Q55 🟡: Predict the output — fixed window:**
```java
int limit = 3, count = 0; long window = -1;
var out = new StringBuilder();
for (long ms : new long[]{800, 900, 950, 990, 1000, 1010}) {
    if (ms / 1000 != window) { window = ms / 1000; count = 0; }
    out.append(++count <= limit ? "ok " : "429 ");
}
System.out.println(out);
```
**Answer**:
```
ok ok ok 429 ok ok 
```

At 1000 ms, a new window begins. Five requests in 210 ms passed, although the limit is 3 per second.

---

**Q56 🟢: Predict the output — round robin and a negative hash:**
```java
int hash = -7;
System.out.println(hash % 3 + " " + Math.floorMod(hash, 3) + " " + Math.abs(Integer.MIN_VALUE));
```
**Answer**:
```
-1 2 -2147483648
```

`%` can be negative and would lead to an `ArrayIndexOutOfBoundsException`. `Math.abs` does not always help either. Use `floorMod`.

---

**Q57 🟡: Predict the output — two caches:**
```java
var db = new HashMap<>(Map.of("k", "old"));
var cache1 = new HashMap<>(db); var cache2 = new HashMap<>(db);  // two instances, each with a local cache
db.put("k", "new"); cache1.remove("k");
System.out.println(cache1.computeIfAbsent("k", db::get) + " " + cache2.computeIfAbsent("k", db::get));
```
**Answer**:
```
new old
```

Only instance 1 knows about the change. Local caches need a short TTL, a message to all instances, or Redis.

---

**Q58 🔴: Predict the output — greedy with coins:**
```java
int amount = 30, n = 0;
for (int c : new int[]{25, 10, 1}) { n += amount / c; amount %= c; }
System.out.println(n);
```
**Answer**:
```
6
```

25 + 5 · 1 = 6 coins. The best solution is 3 · 10 = 3 coins. Greedy fails here.

---

**Q59 🟡: Predict the output — dependency from outside:**
```java
interface Rate { double of(double x); }
record Shop(Rate rate) { double total(double x) { return x + rate.of(x); } }
Rate vat = x -> x * 0.5;
System.out.println(new Shop(vat).total(10) + " " + new Shop(x -> 0).total(10) + " "
        + new Shop(vat).equals(new Shop(vat)));
```
**Answer**:
```
15.0 10.0 true
```

The same class behaves differently, because the rule comes from outside. Records compare their components, and here it is the same object.

---

**Q60 🟡: Predict the output — minimum with an overflow:**
```java
int[] dp = new int[4];
Arrays.fill(dp, Integer.MAX_VALUE); dp[0] = 0;
for (int s = 2; s < 4; s++) dp[s] = Math.min(dp[s], dp[s - 2] + 1);            // one coin: 2
System.out.println(dp[2] + " " + dp[3]);
```
**Answer**:
```
1 -2147483648
```

`MAX_VALUE + 1` becomes the smallest `int` and is seen as the "best" solution. Therefore use `amount + 1` for "impossible".

---

> [!TIP]
> **Day 22 Completion Checklist** ✅
> - [ ] Can explain each SOLID principle with bad and good code
> - [ ] Can explain dependency inversion, dependency injection and IoC
> - [ ] Have one sentence per principle from my own project
> - [ ] Know when DRY does harm
> - [ ] Can compare vertical and horizontal scaling and explain "stateless"
> - [ ] Know four load balancing algorithms
> - [ ] Can explain cache-aside, write-through and write-behind
> - [ ] Know LRU, LFU, TTL and the cache stampede
> - [ ] Can explain replication, sharding and consistent hashing
> - [ ] Can explain CAP without "two of three"
> - [ ] Can compare fixed window, sliding window and token bucket
> - [ ] Can estimate requests per second and storage
> - [ ] Can design a URL shortener in 30 minutes
> - [ ] Can write the parking lot classes, also safe for several threads
> - [ ] Can prevent a double booking
> - [ ] Can solve coins, knapsack, LCS and LIS with state and transition (stretch)
> - [ ] Can find a counterexample for a greedy idea (stretch)
> - [ ] Can predict the output for every question in Category F

---

**Tomorrow (Day 23)**: HR and Behavioral Part 1 — introduce yourself in two minutes, answers to the 19 most common HR questions, salary negotiation, Agile and Scrum 🚀
