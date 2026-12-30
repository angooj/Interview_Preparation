# 📘 Day 16 — REST API Design, Spring Security & Testing

**Duration**: ~5 hours
**Goal**: Design a REST API that other teams like to use, protect it with Spring Security and JWT, test it at every level with JUnit 5, Mockito and MockMvc, and add caching, scheduling, async work and useful logs.

---

## 📑 Table of Contents

1. [REST API Design](#1-rest-api-design)
   - 1.1 What REST Means · 1.2 Resource Names · 1.3 Methods and Idempotency · 1.4 Status Codes
   - 1.5 Versioning · 1.6 Paging, Sorting, Filtering · 1.7 HATEOAS · 1.8 Idempotency Keys · 1.9 OpenAPI and Swagger · 1.10 Rate Limits
2. [Spring Security Foundations](#2-spring-security-foundations)
   - 2.1 Authentication and Authorization · 2.2 What the Starter Does · 2.3 The Filter Chain
   - 2.4 `SecurityFilterChain` · 2.5 `UserDetailsService` · 2.6 Password Encoding · 2.7 The `SecurityContext` · 2.8 Basic, Form Login, Sessions · 2.9 Finding Errors
3. [Authorization](#3-authorization)
   - 3.1 Roles and Authorities · 3.2 Rules for URLs · 3.3 Method Security · 3.4 "Only My Own Data" · 3.5 401 and 403 as JSON
4. [CORS and CSRF](#4-cors-and-csrf)
   - 4.1 CORS · 4.2 CSRF · 4.3 The Difference
5. [JWT](#5-jwt)
   - 5.1 The Structure · 5.2 The Flow · 5.3 A Complete Implementation · 5.4 Attacks and Checks · 5.5 Refresh Tokens · 5.6 Advantages and Disadvantages
6. [OAuth2 and OpenID Connect](#6-oauth2-and-openid-connect)
   - 6.1 The Roles · 6.2 Grant Types · 6.3 Resource Server · 6.4 OpenID Connect
7. [Testing](#7-testing)
   - 7.1 The Pyramid · 7.2 JUnit 5 · 7.3 Parameterized Tests · 7.4 Mockito · 7.5 `ArgumentCaptor`, `@Spy`, `doReturn`
   - 7.6 `@WebMvcTest` · 7.7 Testing Security · 7.8 `@DataJpaTest` and `@SpringBootTest` · 7.9 What Makes a Test Good
8. [Caching](#8-caching)
9. [Scheduling and Async](#9-scheduling-and-async)
   - 9.1 `@Scheduled` · 9.2 Cron · 9.3 `@Async`
10. [Logging](#10-logging)
    - 10.1 SLF4J and Logback · 10.2 Levels · 10.3 MDC
11. [Postman](#11-postman)
12. [Practice — Solved](#12-practice--solved)
13. [Common Mistakes & Anti-Patterns (10)](#13-common-mistakes--anti-patterns)
14. [Interview Questions & Answers (55+)](#14-interview-questions--answers)

> [!NOTE]
> The examples were run with **Spring Boot 3.1 and Spring Security 6.1 on Java 21**, and all outputs and HTTP responses are real. Everything shown is also valid for Boot 3.2 to 3.5; differences are mentioned. Host, port and timestamps were made neutral. Imports are left out.

---

## 1. REST API Design

### 1.1 What REST Means

**REST** (Representational State Transfer) is an architectural style, not a standard. It has six constraints:

| Constraint | In plain words |
|---|---|
| Client–server | User interface and data storage are separated |
| **Stateless** | Every request carries everything the server needs; no session on the server |
| Cacheable | A response says whether it may be stored |
| **Uniform interface** | Resources with URIs, standard methods, representations, links |
| Layered system | The client does not know whether a proxy or gateway is in between |
| Code on demand | Optional: the server may send code, for example JavaScript |

**The Richardson Maturity Model** measures how "RESTful" an API is:

```
 Level 3   links (HATEOAS)            the response says what you can do next
 Level 2   HTTP methods + status      GET /patients/7 → 200, DELETE → 204       ◄── most good APIs
 Level 1   resources                  POST /patients/7 with {"action":"delete"}
 Level 0   one URL, one method        POST /service with {"op":"deletePatient"}  (SOAP style)
```

### 1.2 Resource Names

| ❌ | ✅ | Rule |
|---|---|---|
| `GET /getPatients` | `GET /patients` | Nouns, not verbs. The method is the verb |
| `/patient/7` | `/patients/7` | Plural for collections |
| `/patients/7/admissions/3/bed/9/ward` | `/beds/9` | At most two levels |
| `/PatientRecords`, `/patient_records` | `/patient-records` | Lower case with hyphens |
| `/patients/7.json` | `Accept: application/json` | The format belongs in a header |
| `POST /patients/7/delete` | `DELETE /patients/7` | Use the method |

**What about actions that are not CRUD?** Discharging a patient is more than changing a field. There are two good ways:

- Make the action a resource: `POST /admissions/3/discharge` or, better, `POST /discharges` with a body.
- Change the state: `PATCH /admissions/3` with `{"status":"DISCHARGED"}`. This is fine as long as no complex process hangs on it.

### 1.3 Methods and Idempotency

> **Safe**: does not change anything. **Idempotent**: calling it ten times has the same effect on the server as calling it once.

| Method | Use | Safe | Idempotent | Body |
|---|---|---|---|---|
| `GET` | Read | ✅ | ✅ | No |
| `HEAD` | Like GET, headers only | ✅ | ✅ | No |
| `OPTIONS` | What is allowed? (CORS) | ✅ | ✅ | No |
| `POST` | Create, or start an action | ❌ | ❌ | Yes |
| `PUT` | Replace **completely** (or create at a known URI) | ❌ | ✅ | Yes |
| `PATCH` | Change **partially** | ❌ | Not guaranteed | Yes |
| `DELETE` | Remove | ❌ | ✅ | Usually no |

**Why does it matter?** A network fails, and the client does not know whether the request arrived. An idempotent request can simply be repeated. A `POST` cannot (section 1.8).

`DELETE` is idempotent although the second call answers `404`. Idempotency is about the **state of the server**, not about the response.

```java
record Patient(String name, String phone) {}

@RestController @RequestMapping("/patients")
class PatientController {
    private final Map<Long, Patient> db = new ConcurrentHashMap<>(Map.of(7L, new Patient("Asha", "98765")));

    @PutMapping("/{id}") Patient put(@PathVariable Long id, @RequestBody Patient p) { db.put(id, p); return p; }

    @PatchMapping("/{id}") Patient patch(@PathVariable Long id, @RequestBody Map<String, String> changes) {
        return db.computeIfPresent(id, (k, old) -> new Patient(
            changes.containsKey("name")  ? changes.get("name")  : old.name(),            // containsKey, not != null:
            changes.containsKey("phone") ? changes.get("phone") : old.phone()));         // {"phone": null} means "delete the phone"
    }
}
```
**Requests and responses**:
```http
# PATCH changes only what is sent
PATCH /patients/7 {"name":"Asha Rao"}
→ 200 OK   application/json
{"name":"Asha Rao","phone":"98765"}

# PUT replaces everything: the missing phone is gone
PUT /patients/7 {"name":"Asha Rao"}
→ 200 OK   application/json
{"name":"Asha Rao","phone":null}
```

`PATCH` has two standard formats: *JSON Merge Patch* (`{"phone": null}`, as above) and *JSON Patch* (a list of operations: `[{"op":"replace","path":"/name","value":"Asha"}]`). An operation such as "add an element to the list" makes a PATCH non-idempotent.

### 1.4 Status Codes

| Code | Meaning | Typical case |
|---|---|---|
| **200** OK | Done, with a body | GET, PUT, PATCH |
| **201** Created | Created, plus a `Location` header | POST |
| **202** Accepted | Accepted, will be done later | Report generation |
| **204** No Content | Done, no body | DELETE |
| 304 Not Modified | Your copy is still valid | GET with `ETag` |
| **400** Bad Request | The request is malformed or invalid | Validation |
| **401** Unauthorized | **I do not know who you are** | Missing or expired token |
| **403** Forbidden | **I know you, but you may not** | Missing role |
| **404** Not Found | The resource does not exist | Also used to hide that it exists |
| 405 Method Not Allowed | The URL exists, the method does not | |
| **409** Conflict | Contradicts the current state | Duplicate, version conflict |
| 415 Unsupported Media Type | Wrong `Content-Type` | |
| 422 Unprocessable Content | Syntax correct, business rule violated | Some teams use it instead of 400 |
| **429** Too Many Requests | Rate limit | With `Retry-After` |
| **500** Internal Server Error | A bug | Never expose the stack trace |
| 502, 503, 504 | A service behind failed, is overloaded, or too slow | Gateway |

**The responsibility**: `4xx` means the client must change something. `5xx` means the client did nothing wrong and may try again later. Monitoring counts `5xx`, so a wrong code hides a real problem.

### 1.5 Versioning

| Way | Example | 👍 | 👎 |
|---|---|---|---|
| **URI** | `/api/v1/patients` | Visible, easy to test, easy to route | "One resource, two addresses" |
| Header | `X-API-Version: 2` | Clean URIs | Invisible, hard to try in a browser |
| Media type | `Accept: application/vnd.hospital.v2+json` | Closest to REST | Complicated for clients |
| Parameter | `/patients?version=2` | Simple | Mixed with filters |

```java
record V1(String name) {}
record V2(String firstName, String lastName) {}

@RestController class Versions {
    @GetMapping("/api/v1/patients/7") V1 v1() { return new V1("Asha Rao"); }
    @GetMapping("/api/v2/patients/7") V2 v2() { return new V2("Asha", "Rao"); }

    @GetMapping(value = "/patients/7", headers = "X-API-Version=1") V1 h1() { return v1(); }
    @GetMapping(value = "/patients/7", headers = "X-API-Version=2") V2 h2() { return v2(); }

    @GetMapping(value = "/charts/7", produces = "application/vnd.hospital.v2+json") V2 m2() { return v2(); }
}
```
**Requests and responses**:
```http
GET /api/v1/patients/7
→ 200 OK   application/json
{"name":"Asha Rao"}

GET /api/v2/patients/7
→ 200 OK   application/json
{"firstName":"Asha","lastName":"Rao"}

GET /patients/7
X-API-Version: 2
→ 200 OK   application/json
{"firstName":"Asha","lastName":"Rao"}

GET /charts/7
Accept: application/vnd.hospital.v2+json
→ 200 OK   application/vnd.hospital.v2+json
{"firstName":"Asha","lastName":"Rao"}
```

**When do you need a new version?** Only for a **breaking** change: removing or renaming a field, changing a type, making an optional parameter mandatory. A new optional field is not a breaking change, if clients ignore unknown fields. Announce the end of the old version with the headers `Deprecation` and `Sunset`.

### 1.6 Paging, Sorting, Filtering

```
 GET /patients?ward=ICU&minAge=60&page=0&size=20&sort=name,asc
               └──── filter ────┘ └── paging ──┘ └── sorting ─┘
```

```json
{
  "content": [ { "id": 7, "name": "Asha" } ],
  "page": 0, "size": 20, "totalElements": 134, "totalPages": 7
}
```

- Always limit `size` on the server (for example 100). Otherwise somebody will ask for a million.
- Allow sorting only by known fields.
- Do not return Spring's `Page` object directly. Its JSON format is not guaranteed; use your own record, or `PagedModel` since Boot 3.3.
- Use a keyset for very large lists (Day 15).

### 1.7 HATEOAS

*Hypermedia as the Engine of Application State*: the response contains **links** that tell the client what is possible now.

```java
record Link(String href, String method) {}
record AdmissionView(long id, String status, Map<String, Link> _links) {}

@RestController class AdmissionController {
    @GetMapping("/admissions/{id}") AdmissionView one(@PathVariable long id) {
        boolean open = id < 100;
        var links = new LinkedHashMap<String, Link>();
        links.put("self", new Link("/admissions/" + id, "GET"));
        if (open) links.put("discharge", new Link("/admissions/" + id + "/discharge", "POST"));     // only when it is allowed
        return new AdmissionView(id, open ? "ADMITTED" : "DISCHARGED", links);
    }
}
```
**Requests and responses**:
```http
GET /admissions/3
→ 200 OK   application/json
{"id":3,"status":"ADMITTED","_links":{"self":{"href":"/admissions/3","method":"GET"},"discharge":{"href":"/admissions/3/discharge","method":"POST"}}}

GET /admissions/300
→ 200 OK   application/json
{"id":300,"status":"DISCHARGED","_links":{"self":{"href":"/admissions/300","method":"GET"}}}
```

The user interface shows the button "Discharge" only if the link exists, and does not need to know the rule. Spring offers this in the project *Spring HATEOAS* (`EntityModel`, `linkTo(methodOn(…))`). In practice, few APIs go this far. For the interview it is enough to know the idea and why it is rare: more data, more work, and most clients are written for a known API anyway.

### 1.8 Idempotency Keys

How do you make a `POST` safe to repeat? The client sends a unique key. The server remembers the key together with the result:

```java
record Payment(long id, int amount) {}

@RestController class PaymentController {
    private final Map<String, Payment> done = new ConcurrentHashMap<>();          // real project: a table with a UNIQUE key, or Redis
    private final AtomicLong ids = new AtomicLong();

    @PostMapping("/payments") ResponseEntity<Payment> pay(@RequestHeader("Idempotency-Key") String key, @RequestBody Map<String, Integer> body) {
        var p = done.computeIfAbsent(key, k -> new Payment(ids.incrementAndGet(), body.get("amount")));
        return ResponseEntity.status(201).body(p);
    }
}
```
**Requests and responses**:
```http
POST /payments {"amount":500}
Idempotency-Key: 4f1c
→ 201 Created   application/json
{"id":1,"amount":500}

# the answer was lost, the client tries again with the same key
POST /payments {"amount":500}
Idempotency-Key: 4f1c
→ 201 Created   application/json
{"id":1,"amount":500}

POST /payments {"amount":500}
Idempotency-Key: 9a2b
→ 201 Created   application/json
{"id":2,"amount":500}
```

Store the key in the **same transaction** as the payment. Otherwise a crash between the two steps breaks the guarantee.

### 1.9 OpenAPI and Swagger

| Name | What it is |
|---|---|
| **OpenAPI** | The specification: a YAML or JSON file that describes an API |
| **Swagger** | The tools around it: Swagger UI (try it in the browser), Swagger Editor, Codegen. Also the old name of the specification |
| **springdoc-openapi** | The library that generates the OpenAPI document from your Spring controllers |

```xml
<dependency>
  <groupId>org.springdoc</groupId>
  <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
  <version>2.6.0</version>
</dependency>
```

That is enough: `/v3/api-docs` returns the JSON document, and `/swagger-ui.html` shows the page. (Not run here, because it needs the additional library. *Springfox*, which many old tutorials use, does not work with Boot 3.)

```java
@Tag(name = "Patients", description = "Register and find patients")
@RestController
@RequestMapping("/api/v1/patients")
class PatientController {

    @Operation(summary = "Find a patient by ID")
    @ApiResponses({
        @ApiResponse(responseCode = "200", description = "Found"),
        @ApiResponse(responseCode = "404", description = "No patient with this ID",
                     content = @Content(schema = @Schema(implementation = ProblemDetail.class)))
    })
    @GetMapping("/{id}")
    PatientDto one(@Parameter(description = "Internal ID", example = "7") @PathVariable Long id) { … }
}

record PatientDto(
    @Schema(description = "Internal ID", example = "7") Long id,
    @Schema(description = "Full name", example = "Asha Rao") @NotBlank @Size(max = 100) String name) {}
```

springdoc reads your validation annotations too: `@NotBlank` makes the field *required*, `@Size` sets the maximum length.

**Code first or contract first?**

| | Code first | Contract first |
|---|---|---|
| Start with | Controllers; the document is generated | The OpenAPI file; interfaces and clients are generated |
| Good for | One team, internal APIs | Several teams that work in parallel, public APIs |
| Danger | The API reflects the accidental structure of the code | An additional step in the build |

Do not expose Swagger UI publicly in production without a decision: it shows every endpoint to everybody.

### 1.10 Rate Limits

A public API needs a limit per client, or one wrong script stops it for everybody. The answer is **429** with a hint when to try again:

```java
@Component class RateLimitFilter extends OncePerRequestFilter {
    private record Window(long minute, int count) {}
    private final Map<String, Window> windows = new ConcurrentHashMap<>();            // several servers: a counter in Redis
    private static final int LIMIT = 2;

    @Override protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain) throws ServletException, IOException {
        long minute = System.currentTimeMillis() / 60_000;
        String client = Optional.ofNullable(req.getHeader("X-Client-Id")).orElse(req.getRemoteAddr());
        var w = windows.merge(client, new Window(minute, 1), (old, one) -> old.minute() == minute ? new Window(minute, old.count() + 1) : one);
        res.setHeader("X-RateLimit-Remaining", String.valueOf(Math.max(0, LIMIT - w.count())));
        if (w.count() > LIMIT) { res.setStatus(429); res.setHeader("Retry-After", "60"); return; }          // do not continue the chain
        chain.doFilter(req, res);
    }
}
@RestController class DemoController { @GetMapping("/wards") List<String> wards() { return List.of("ICU"); } }
```
**Requests and responses**:
```http
GET /wards
X-Client-Id: app-1
→ 200 OK   application/json
  x-ratelimit-remaining: 1
["ICU"]

GET /wards
X-Client-Id: app-1
→ 200 OK   application/json
  x-ratelimit-remaining: 0
["ICU"]

GET /wards
X-Client-Id: app-1
→ 429 Too Many Requests
  retry-after: 60
  x-ratelimit-remaining: 0

# another client is not affected
GET /wards
X-Client-Id: app-2
→ 200 OK   application/json
  x-ratelimit-remaining: 1
["ICU"]
```

Usually this is the job of the API gateway (Day 17). A fixed window allows double the limit at the border between two minutes; a *token bucket* is smoother.

> [!TIP]
> **From Your Project**: A Healthcare application with many clients (ward screens, the discharge module, the signature service) is a good example for this section. Think about one endpoint you know and ask yourself: Is the name a noun? Which status codes can it return? What happens if the client calls it twice?

---

## 2. Spring Security Foundations

### 2.1 Authentication and Authorization

| | Authentication | Authorization |
|---|---|---|
| Question | **Who are you?** | **What may you do?** |
| Happens | First | Afterwards |
| Failure | `401 Unauthorized` | `403 Forbidden` |
| In Spring | `AuthenticationManager` | `AuthorizationManager` |
| Example | User name and password, token | "Only doctors may prescribe" |

### 2.2 What the Starter Does

Add `spring-boot-starter-security`, change nothing else, and every endpoint is protected:

```java
@RestController class HelloController { @GetMapping("/hello") String hello() { return "Hello"; } }
```
**Requests and responses**:
```http
GET /hello
→ 401 Unauthorized
  cache-control: no-cache, no-store, max-age=0, must-revalidate
  x-content-type-options: nosniff
  x-frame-options: DENY
```

Without configuration you get: all URLs need a login; one user `user` with a random password in the log; a login page and HTTP Basic; CSRF protection; and secure headers. As soon as you define your own `SecurityFilterChain`, you decide about the rules.

### 2.3 The Filter Chain

Spring Security is **a list of servlet filters** in front of the `DispatcherServlet` (Day 14):

```
 Request
   │
   ▼
 Tomcat filters ──► DelegatingFilterProxy ("springSecurityFilterChain")
                        │   a servlet filter that passes the call to a Spring bean
                        ▼
                    FilterChainProxy ──── chooses the FIRST SecurityFilterChain whose pattern matches
                        │
                        ▼
      ┌─────────────────────────────────────────────────────────────┐
      │ SecurityContextHolderFilter      load the context           │
      │ HeaderWriterFilter               X-Frame-Options …          │
      │ CorsFilter                       answer preflight requests  │
      │ CsrfFilter                       check the token            │
      │ LogoutFilter                                                │
      │ UsernamePasswordAuthenticationFilter   form login           │ ◄── your JWT filter goes before this one
      │ BearerTokenAuthenticationFilter        JWT / OAuth2         │
      │ BasicAuthenticationFilter              Authorization: Basic │
      │ AnonymousAuthenticationFilter    nobody logged in? → "anonymousUser" │
      │ ExceptionTranslationFilter       exception → 401 or 403     │
      │ AuthorizationFilter              check the rules (LAST)     │
      └─────────────────────────────────────────────────────────────┘
                        │
                        ▼
                 DispatcherServlet ──► controller ──► (method security through AOP)
```

You can look at the real list:

```java
@RestController class ChainController {
    @Autowired @Qualifier("springSecurityFilterChain") Filter proxy;
    @GetMapping("/chain") List<String> chain() { return ((FilterChainProxy) proxy).getFilterChains().get(0).getFilters().stream().map(f -> f.getClass().getSimpleName()).toList(); }
}
@Configuration class SecurityConfig {
    @Bean SecurityFilterChain api(HttpSecurity http) throws Exception {
        return http.authorizeHttpRequests(a -> a.anyRequest().permitAll())
                   .httpBasic(Customizer.withDefaults()).formLogin(Customizer.withDefaults()).cors(Customizer.withDefaults()).build();
    }
}
```
**Requests and responses**:
```http
GET /chain
→ 200 OK   application/json
["DisableEncodeUrlFilter","WebAsyncManagerIntegrationFilter","SecurityContextHolderFilter","HeaderWriterFilter","CorsFilter","CsrfFilter","LogoutFilter","UsernamePasswordAuthenticationFilter","DefaultLoginPageGeneratingFilter","DefaultLogoutPageGeneratingFilter","BasicAuthenticationFilter","RequestCacheAwareFilter","SecurityContextHolderAwareRequestFilter","AnonymousAuthenticationFilter","ExceptionTranslationFilter","AuthorizationFilter"]
```

Because everything happens in filters, a rejected request never reaches the `DispatcherServlet`. That is why a `@RestControllerAdvice` does **not** see these exceptions (section 3.5).

**What happens during a login?**

```
 filter ──► UsernamePasswordAuthenticationToken(name, password)          not authenticated
              │
              ▼
     AuthenticationManager (ProviderManager)       asks its providers one after the other
              │
              ▼
     DaoAuthenticationProvider ──► UserDetailsService.loadUserByUsername(name)    → UserDetails
              │                 └► PasswordEncoder.matches(raw, storedHash)
              ▼
     Authentication(principal, authorities)                              authenticated
              │
              ▼
     SecurityContextHolder.getContext().setAuthentication(…)
```

### 2.4 `SecurityFilterChain`

```java
@Configuration
@EnableWebSecurity                                        // optional with Boot
class SecurityConfig {

    @Bean SecurityFilterChain api(HttpSecurity http) throws Exception {
        return http
            .authorizeHttpRequests(auth -> auth                                 // 1. rules, from specific to general
                .requestMatchers("/public/**").permitAll()
                .requestMatchers(HttpMethod.GET, "/patients/**").hasAnyRole("NURSE", "DOCTOR")
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated())                                  // 2. everything else needs a login
            .httpBasic(Customizer.withDefaults())                               // 3. how to authenticate
            .csrf(csrf -> csrf.disable())                                       // 4. only for stateless APIs, see section 4
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .build();
    }
    @Bean PasswordEncoder encoder() { return new BCryptPasswordEncoder(); }
    @Bean UserDetailsService users(PasswordEncoder enc) {
        return new InMemoryUserDetailsManager(
            User.withUsername("meera").password(enc.encode("n1")).roles("NURSE").build(),
            User.withUsername("root").password(enc.encode("a1")).roles("ADMIN").build());
    }
}
@RestController class DemoController {
    @GetMapping("/public/info") String info()    { return "open"; }
    @GetMapping("/patients/7")  String patient() { return "Asha"; }
    @GetMapping("/admin/users") String admin()   { return "users"; }
}
```
**Requests and responses**:
```http
GET /public/info
→ 200 OK   text/plain;charset=UTF-8
open

# nobody logged in
GET /patients/7
→ 401 Unauthorized

# meera:n1, a nurse
GET /patients/7
Authorization: Basic bWVlcmE6bjE=
→ 200 OK   text/plain;charset=UTF-8
Asha

# a nurse on an admin page
GET /admin/users
Authorization: Basic bWVlcmE6bjE=
→ 403 Forbidden   application/json
{"timestamp":"2024-03-15T10:00:00Z","status":403,"error":"Forbidden","path":"/admin/users"}

# wrong password
GET /patients/7
Authorization: Basic bWVlcmE6d3Jvbmc=
→ 401 Unauthorized
```

**The rules are checked from top to bottom, and the first match wins.** `anyRequest()` must be last.

**What changed compared with old tutorials?**

| Old (Security 5, Boot 2) | New (Security 6, Boot 3) |
|---|---|
| `extends WebSecurityConfigurerAdapter` | Removed: a `SecurityFilterChain` bean |
| `authorizeRequests()` | `authorizeHttpRequests()` |
| `antMatchers()`, `mvcMatchers()` | `requestMatchers()` |
| `.csrf().disable().and()…` | Lambda style: `.csrf(c -> c.disable())` |
| `@EnableGlobalMethodSecurity(prePostEnabled = true)` | `@EnableMethodSecurity` |
| `javax.servlet` | `jakarta.servlet` |

### 2.5 `UserDetailsService`

In real applications, the users are in a database. You implement **one** method:

```java
record Account(String username, String hash, Set<String> roles, boolean locked) {}

interface AccountRepository { Optional<Account> findByUsername(String name); }

@Service class DbUserDetailsService implements UserDetailsService {
    private final AccountRepository repo;
    DbUserDetailsService(AccountRepository repo) { this.repo = repo; }

    @Override public UserDetails loadUserByUsername(String name) {
        return repo.findByUsername(name)
            .map(a -> User.withUsername(a.username()).password(a.hash()).roles(a.roles().toArray(String[]::new)).accountLocked(a.locked()).build())
            .orElseThrow(() -> new UsernameNotFoundException(name));
    }
}
@Configuration class Beans {
    @Bean PasswordEncoder encoder() { return new BCryptPasswordEncoder(); }
    @Bean AccountRepository repo(PasswordEncoder e) {
        var all = Map.of("rao", new Account("rao", e.encode("d1"), Set.of("DOCTOR"), false), "old", new Account("old", e.encode("x1"), Set.of("DOCTOR"), true));
        return n -> Optional.ofNullable(all.get(n));
    }
    @Bean AuthenticationManager authManager(AuthenticationConfiguration c) throws Exception { return c.getAuthenticationManager(); }
}
@Component class Demo implements CommandLineRunner {
    @Autowired AuthenticationManager manager;
    public void run(String... args) {
        for (var login : List.of(List.of("rao", "d1"), List.of("rao", "wrong"), List.of("nobody", "d1"), List.of("old", "x1")))
            try { System.out.println(login + " → " + manager.authenticate(new UsernamePasswordAuthenticationToken(login.get(0), login.get(1))).getAuthorities()); }
            catch (AuthenticationException e) { System.out.println(login + " → " + e.getClass().getSimpleName() + ": " + e.getMessage()); }
    }
}
```
**Output**:
```
[rao, d1] → [ROLE_DOCTOR]
[rao, wrong] → BadCredentialsException: Bad credentials
[nobody, d1] → BadCredentialsException: Bad credentials
[old, x1] → LockedException: User account is locked
```

Compare lines 2 and 3: an unknown user and a wrong password give **the same message**. This is intended. Otherwise an attacker could find out which users exist.

### 2.6 Password Encoding

> Never store passwords in plain text, never encrypt them, never use MD5 or SHA-256 alone. **Hash** them with a slow, salted algorithm.

```java
var enc = new BCryptPasswordEncoder(10);
String a = enc.encode("secret"), b = enc.encode("secret");
System.out.println("same hash twice? " + a.equals(b));
System.out.println("matches: " + enc.matches("secret", a) + " " + enc.matches("secret", b) + " " + enc.matches("Secret", a));
System.out.println("length " + a.length() + ", begins with " + a.substring(0, 7));
```
**Output**:
```
same hash twice? false
matches: true true false
length 60, begins with $2a$10$
```

```
 $2a$10$N9qo8uLOickgx2ZMRZoMye IjZAgcfl7p92ldGxad68LJZdL17lhWy
 └┬┘└┬┘└──────────┬─────────┘ └──────────────┬──────────────┘
 version │      salt (22)                hash (31)
       cost: 2^10 rounds
```

- **Salt**: random data for each password. The same password gives different hashes, so prepared tables (*rainbow tables*) are useless.
- **Cost**: each step doubles the time. As computers get faster, you raise it. Around 100 to 250 ms per check is a common target.
- BCrypt uses only the first **72 bytes** of the password.
- Alternatives: Argon2, scrypt, PBKDF2.

`PasswordEncoderFactories.createDelegatingPasswordEncoder()` stores the algorithm in front (`{bcrypt}$2a$…`). So you can change the algorithm later, while old hashes still work.

### 2.7 The `SecurityContext`

After authentication, the user is available everywhere in the same thread:

```java
@RestController class WhoController {
    @GetMapping("/me") Map<String, Object> me(Authentication auth, @AuthenticationPrincipal UserDetails user, java.security.Principal p) {
        var viaHolder = SecurityContextHolder.getContext().getAuthentication();           // works in any class, but is hidden
        return new TreeMap<>(Map.of("name", auth.getName(), "authorities", user.getAuthorities().toString(), "same", viaHolder == auth, "principal", p.getName()));
    }
    @GetMapping("/thread") String thread() {
        return CompletableFuture.supplyAsync(() -> String.valueOf(SecurityContextHolder.getContext().getAuthentication())).join();      // another thread
    }
}
@Configuration class Cfg {
    @Bean UserDetailsService users() { return new InMemoryUserDetailsManager(User.withUsername("meera").password("{noop}n1").roles("NURSE").build()); }
}
```
**Requests and responses**:
```http
GET /me
Authorization: Basic bWVlcmE6bjE=
→ 200 OK   application/json
{"authorities":"[ROLE_NURSE]","name":"meera","principal":"meera","same":true}

GET /thread
Authorization: Basic bWVlcmE6bjE=
→ 200 OK   text/plain;charset=UTF-8
null
```

The `SecurityContextHolder` uses a `ThreadLocal` (Day 6). A new thread sees nothing. For `@Async`, wrap the executor in a `DelegatingSecurityContextAsyncTaskExecutor`, or simply pass the user name as a parameter.

### 2.8 Basic, Form Login, Sessions

| | HTTP Basic | Form login | Bearer token (JWT) |
|---|---|---|---|
| Sent | User and password (Base64) with **every** request | Once; then a session cookie | A token with every request |
| State on the server | None needed | Session | None |
| Logout | Not really possible | Delete the session | Wait until it expires, or a block list |
| CSRF danger | Yes, browsers send it automatically | Yes, cookie | No, if sent in a header |
| Typical use | Internal tools, tests | Classic web pages | SPAs, mobile apps, services |

Base64 is **not** encryption. Anybody can decode it, so all three need HTTPS.

Form login with a session:

```java
@RestController class Home { @GetMapping("/home") String home(Authentication a) { return "Hello " + a.getName(); } }
@Configuration class Cfg {
    @Bean SecurityFilterChain web(HttpSecurity http) throws Exception {
        return http.authorizeHttpRequests(a -> a.anyRequest().authenticated())
            .formLogin(f -> f.defaultSuccessUrl("/home"))                 // GET /login shows a page, POST /login checks
            .logout(l -> l.logoutSuccessUrl("/login?logout"))
            .csrf(c -> c.disable())                                       // only to keep this demo short!
            .build();
    }
    @Bean UserDetailsService users() { return new InMemoryUserDetailsManager(User.withUsername("meera").password("{noop}n1").roles("NURSE").build()); }
}
```
**Requests and responses**:
```http
# not logged in: a browser is sent to the login page
GET /home
Accept: text/html
→ 302 Found
  location: http://localhost:8080/login

POST /login username=meera&password=n1
Content-Type: application/x-www-form-urlencoded
→ 302 Found
  location: http://localhost:8080/home?continue

POST /login username=meera&password=wrong
Content-Type: application/x-www-form-urlencoded
→ 302 Found
  location: http://localhost:8080/login?error
```

After the login, Spring changes the session ID. This prevents **session fixation**, where an attacker gives the victim a known session ID in advance.

### 2.9 Finding Errors

```yaml
logging:
  level:
    org.springframework.security: TRACE        # shows each filter, and the rule that rejected the request
```

| Symptom | Usual cause |
|---|---|
| 401 although the token is correct | Token expired, wrong key, `Bearer ` missing, or the filter is not in the chain |
| 401 instead of 403 or 404 | The error page `/error` is protected too (section 4.2) |
| 403 on POST, GET works | CSRF protection |
| 403 although the user has the role | The prefix `ROLE_` is missing or doubled |
| `@PreAuthorize` has no effect | `@EnableMethodSecurity` is missing, self-invocation, or a private method |
| "There is no PasswordEncoder mapped for the id null" | The stored hash has no prefix such as `{bcrypt}`, and no `PasswordEncoder` bean exists |
| Redirect to `/login` instead of 401 | `formLogin` is active for an API |
| CORS error in the browser, Postman works | `http.cors()` is missing |

---

## 3. Authorization

### 3.1 Roles and Authorities

> An **authority** is any permission as a string, such as `patient:read`. A **role** is an authority with the prefix `ROLE_`.

```java
var u = User.withUsername("rao").password("x").roles("DOCTOR").build();
var v = User.withUsername("rao").password("x").authorities("ROLE_DOCTOR", "patient:read", "patient:write").build();
System.out.println(u.getAuthorities());
System.out.println(v.getAuthorities());
```
**Output**:
```
[ROLE_DOCTOR]
[ROLE_DOCTOR, patient:read, patient:write]
```

| Check | Looks for |
|---|---|
| `hasRole("DOCTOR")` | `ROLE_DOCTOR` |
| `hasAuthority("ROLE_DOCTOR")` | `ROLE_DOCTOR` |
| `hasAuthority("DOCTOR")` | `DOCTOR` ← finds nothing if you used `roles(…)` |

Roles describe **who** somebody is, and authorities **what** they may do. In larger systems, a role is a group of permissions, and the code checks only the permission. Then a new role needs no change in the code.

### 3.2 Rules for URLs

```java
http.authorizeHttpRequests(auth -> auth
    .requestMatchers("/actuator/health", "/v3/api-docs/**", "/swagger-ui/**").permitAll()
    .requestMatchers(HttpMethod.GET,    "/api/patients/**").hasAuthority("patient:read")
    .requestMatchers(HttpMethod.DELETE, "/api/**").hasRole("ADMIN")
    .requestMatchers("/internal/**").denyAll()
    .anyRequest().authenticated());
```

End with `anyRequest().authenticated()` or `denyAll()`. Then a new endpoint that somebody forgot is closed and not open (*secure by default*).

### 3.3 Method Security

```java
@Configuration
@EnableMethodSecurity(securedEnabled = true, jsr250Enabled = true)        // @PreAuthorize is on by default, the other two are not
class MethodSecurityConfig {}

record Chart(long id, String owner, String text) {}

@Service class ChartService {
    @PreAuthorize("hasRole('DOCTOR')")                               public String prescribe(String drug)  { return "prescribed " + drug; }
    @PreAuthorize("hasRole('ADMIN') or #owner == authentication.name") public String read(String owner)      { return "chart of " + owner; }
    @PostAuthorize("returnObject.owner == authentication.name")       public Chart find(long id)            { return new Chart(id, "asha", "…"); }
    @PostFilter("filterObject.owner == authentication.name")          public List<Chart> all()              { return new ArrayList<>(List.of(new Chart(1, "asha", "a"), new Chart(2, "ravi", "b"))); }
    @Secured("ROLE_ADMIN")                                            public String secured()                { return "admin only"; }
    @jakarta.annotation.security.RolesAllowed("ADMIN")                public String jsr()                    { return "admin only"; }
}
@Component class Demo implements CommandLineRunner {
    @Autowired ChartService s;
    void as(String user, String role, Callable<Object> c) {
        SecurityContextHolder.getContext().setAuthentication(new UsernamePasswordAuthenticationToken(user, null, AuthorityUtils.createAuthorityList("ROLE_" + role)));
        try { System.out.println(user + "/" + role + ": " + c.call()); } catch (Exception e) { System.out.println(user + "/" + role + ": " + e.getClass().getSimpleName()); }
    }
    public void run(String... args) {
        as("rao", "DOCTOR", () -> s.prescribe("Aspirin"));
        as("meera", "NURSE", () -> s.prescribe("Aspirin"));
        as("asha", "PATIENT", () -> s.read("asha"));
        as("asha", "PATIENT", () -> s.read("ravi"));
        as("asha", "PATIENT", () -> s.find(1).id());
        as("ravi", "PATIENT", () -> s.find(1).id());
        as("ravi", "PATIENT", () -> s.all().size());
        as("root", "ADMIN", () -> s.secured() + ", " + s.jsr());
        as("rao", "DOCTOR", () -> s.jsr());
    }
}
```
**Output**:
```
rao/DOCTOR: prescribed Aspirin
meera/NURSE: AccessDeniedException
asha/PATIENT: chart of asha
asha/PATIENT: AccessDeniedException
asha/PATIENT: 1
ravi/PATIENT: AccessDeniedException
ravi/PATIENT: 1
root/ADMIN: admin only, admin only
rao/DOCTOR: AccessDeniedException
```

| Annotation | From | Expressions (SpEL) | Checked |
|---|---|---|---|
| **`@PreAuthorize`** | Spring | ✅ | Before the method |
| `@PostAuthorize` | Spring | ✅, with `returnObject` | **After** the method: changes have already happened |
| `@PreFilter`, `@PostFilter` | Spring | ✅, with `filterObject` | Filters a collection |
| `@Secured` | Spring, old | ❌ Only names | Before |
| `@RolesAllowed` | Jakarta standard | ❌ Only names | Before |

**Why both URL rules and method security?** URL rules are a coarse fence. Method security protects the business logic, whichever way it is called: a second controller, a message listener, a scheduled job. It uses AOP, so **self-invocation bypasses it** (Day 13).

`@PostFilter` loads everything and then throws most of it away. For large tables, put the condition in the query.

### 3.4 "Only My Own Data"

The most frequent hole in real APIs is not a missing login. It is this:

```
 GET /patients/7   ← my own record
 GET /patients/8   ← I just change the number … and get the record of somebody else
```

It is called **IDOR** (*Insecure Direct Object Reference*) or *Broken Object Level Authorization*, and it is number 1 on the OWASP list of API risks. Role checks do not help here, because both users have the same role. You must check the **object**:

```java
@Component("access")                                                         // a normal bean that can use the database
class AccessPolicy {
    private final Map<Long, String> doctorOfPatient = Map.of(7L, "rao", 8L, "lee");
    public boolean canRead(Authentication auth, long patientId) { return auth.getName().equals(doctorOfPatient.get(patientId)); }
}
@RestController class PatientApi {
    @PreAuthorize("@access.canRead(authentication, #id)")
    @GetMapping("/patients/{id}") public String one(@PathVariable("id") long id) { return "patient " + id; }
}
@Configuration @EnableMethodSecurity class Cfg {
    @Bean UserDetailsService users() { return new InMemoryUserDetailsManager(User.withUsername("rao").password("{noop}d1").roles("DOCTOR").build()); }
}
```
**Requests and responses**:
```http
GET /patients/7
Authorization: Basic cmFvOmQx
→ 200 OK   text/plain;charset=UTF-8
patient 7

GET /patients/8
Authorization: Basic cmFvOmQx
→ 403 Forbidden   application/json
{"timestamp":"2024-03-15T10:00:00Z","status":403,"error":"Forbidden","path":"/patients/8"}
```

### 3.5 401 and 403 as JSON

By default, the security filters answer with an empty body. If your API returns JSON errors, it should do so here too:

```java
@Configuration class SecurityConfig {
    private static void problem(HttpServletResponse res, HttpStatus s, String detail) throws IOException {
        res.setStatus(s.value()); res.setContentType("application/problem+json");
        res.getWriter().write("{\"title\":\"%s\",\"status\":%d,\"detail\":\"%s\"}".formatted(s.getReasonPhrase(), s.value(), detail));
    }
    @Bean SecurityFilterChain api(HttpSecurity http) throws Exception {
        return http.authorizeHttpRequests(a -> a.requestMatchers("/admin").hasRole("ADMIN").anyRequest().authenticated())
            .httpBasic(b -> b.authenticationEntryPoint((req, res, e) -> problem(res, HttpStatus.UNAUTHORIZED, "Please log in")))
            .exceptionHandling(x -> x
                .authenticationEntryPoint((req, res, e) -> problem(res, HttpStatus.UNAUTHORIZED, "Please log in"))              // not logged in
                .accessDeniedHandler((req, res, e) -> problem(res, HttpStatus.FORBIDDEN, "You are not allowed to do this")))      // logged in, not allowed
            .build();
    }
    @Bean UserDetailsService users() { return new InMemoryUserDetailsManager(User.withUsername("meera").password("{noop}n1").roles("NURSE").build()); }
}
@RestController class Admin { @GetMapping("/admin") String a() { return "ok"; } }
```
**Requests and responses**:
```http
GET /admin
→ 401 Unauthorized   application/problem+json;charset=ISO-8859-1
{"title":"Unauthorized","status":401,"detail":"Please log in"}

GET /admin
Authorization: Basic bWVlcmE6bjE=
→ 403 Forbidden   application/problem+json;charset=ISO-8859-1
{"title":"Forbidden","status":403,"detail":"You are not allowed to do this"}
```

`ExceptionTranslationFilter` makes the decision: an `AuthenticationException`, or an `AccessDeniedException` for an **anonymous** user, goes to the entry point (401). An `AccessDeniedException` for a known user goes to the handler (403).

A `@PreAuthorize` on a controller method throws **inside** the `DispatcherServlet`. If your `@RestControllerAdvice` catches `Exception.class`, it catches this one too and turns a 403 into a 500. Add a handler that rethrows `AccessDeniedException`.

---

## 4. CORS and CSRF

### 4.1 CORS

**The same-origin policy**: JavaScript from `https://app.hospital.com` may not read responses from `https://api.hospital.com`. Protocol, host and port must all be equal. **CORS** (*Cross-Origin Resource Sharing*) is the way for a server to allow it.

```
 Browser                                             Server
   │  OPTIONS /patients            ("preflight")        │
   │  Origin: https://app.hospital.com                  │
   │  Access-Control-Request-Method: PUT                │
   │ ─────────────────────────────────────────────────► │
   │  200, Access-Control-Allow-Origin: https://app…    │
   │ ◄───────────────────────────────────────────────── │
   │  PUT /patients/7              (the real request)   │
   │ ─────────────────────────────────────────────────► │
```

A preflight happens for everything that is not "simple": PUT, DELETE, PATCH, JSON bodies, or an `Authorization` header.

```java
@Configuration class SecurityConfig {
    @Bean SecurityFilterChain api(HttpSecurity http) throws Exception {
        return http.cors(Customizer.withDefaults())                               // uses the bean below; answers BEFORE authentication
            .authorizeHttpRequests(a -> a.anyRequest().authenticated()).httpBasic(Customizer.withDefaults()).build();
    }
    @Bean CorsConfigurationSource corsConfigurationSource() {
        var c = new CorsConfiguration();
        c.setAllowedOrigins(List.of("https://app.hospital.com"));                  // exact, no "*" together with credentials
        c.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE"));
        c.setAllowedHeaders(List.of("Authorization", "Content-Type"));
        c.setMaxAge(3600L);                                                        // the browser may remember the answer for an hour
        var source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", c);
        return source;
    }
}
@RestController class PatientController { @PutMapping("/patients/7") String put() { return "ok"; } }
```
**Requests and responses**:
```http
OPTIONS /patients/7
Origin: https://app.hospital.com
Access-Control-Request-Method: PUT
→ 200 OK
  access-control-allow-methods: GET,POST,PUT,DELETE
  access-control-allow-origin: https://app.hospital.com
  access-control-max-age: 3600

OPTIONS /patients/7
Origin: https://evil.example
Access-Control-Request-Method: PUT
→ 403 Forbidden
Invalid CORS request
```

**The classic mistake**: CORS is configured with `@CrossOrigin` or `WebMvcConfigurer`, but not in Spring Security. The preflight request has no `Authorization` header, so the security filter answers 401 before MVC sees it. `http.cors(…)` solves this. It uses a `CorsConfigurationSource` bean, or, if there is none, the MVC configuration.

CORS protects **browsers' users**. It does not protect your server: Postman, `curl` and other servers ignore it.

### 4.2 CSRF

**CSRF** (*Cross-Site Request Forgery*): the user is logged in at the hospital and opens a bad page in another tab. That page contains a hidden form that posts to the hospital. The browser **adds the session cookie automatically**, and the server believes that the user wants this.

```
 evil.example:  <form action="https://hospital.com/transfer" method="post"> … auto-submit
                                 │
 Browser ── POST /transfer  +  Cookie: JSESSIONID=…  ──►  hospital.com: "a logged-in user!"
```

**The protection**: the server puts a random token into its own pages. Every POST, PUT, PATCH or DELETE must contain it. The other page cannot read it (same-origin policy).

```java
@RestController class Transfer {
    @GetMapping("/form") String form(CsrfToken token) { return token.getParameterName() + " / " + token.getHeaderName(); }
    @PostMapping("/transfer") String go() { return "done"; }
}
@Configuration class Cfg {
    @Bean SecurityFilterChain web(HttpSecurity http) throws Exception {
        return http.authorizeHttpRequests(a -> a.dispatcherTypeMatchers(DispatcherType.ERROR).permitAll().anyRequest().authenticated())
                   .httpBasic(Customizer.withDefaults()).build();                                  // CSRF protection is on by default
    }
    @Bean UserDetailsService users() { return new InMemoryUserDetailsManager(User.withUsername("meera").password("{noop}n1").roles("NURSE").build()); }
}
```
**Requests and responses**:
```http
GET /form
Authorization: Basic bWVlcmE6bjE=
→ 200 OK   text/plain;charset=UTF-8
_csrf / X-CSRF-TOKEN

# the password is correct, but the CSRF token is missing
POST /transfer
Authorization: Basic bWVlcmE6bjE=
→ 403 Forbidden   application/json
{"timestamp":"2024-03-15T10:00:00Z","status":403,"error":"Forbidden","path":"/transfer"}
```

**A confusing detail**: without the line `dispatcherTypeMatchers(DispatcherType.ERROR).permitAll()`, the answer here would be **401** instead of 403. The rejected request is forwarded to the error page `/error`, and that page needs a login too. The CSRF filter runs *before* the login filter, so nobody is logged in yet. If you see a 401 although the password is certainly correct, think of this.

| Application | CSRF protection |
|---|---|
| Server-side pages with a session cookie | **On** |
| SPA with a session **cookie** or a JWT **in a cookie** | **On**, with `CookieCsrfTokenRepository` |
| API with a token in the **`Authorization` header** | Can be off: the browser never sends this header by itself |

So "we have a REST API, therefore CSRF is off" is not a correct reason. The correct one is: **"the browser does not send our credentials automatically."** The cookie attribute `SameSite=Lax` or `Strict` is a second layer of protection.

### 4.3 The Difference

| | CORS | CSRF |
|---|---|---|
| What is it? | A **permission** mechanism of browsers | An **attack** |
| Question | May another origin **read** my response? | Was this request really **wanted** by the user? |
| Configured with | Allowed origins | Tokens, `SameSite` |
| Typical error | "blocked by CORS policy" in the browser console | 403 on POST, while GET works |

---

## 5. JWT

### 5.1 The Structure

A **JSON Web Token** is a signed piece of JSON with three parts, separated by dots:

```
 eyJhbGciOiJIUzI1NiJ9 . eyJzdWIiOiJyYW8iLCJyb2xlIjoiRE9DVE9SIn0 . X9VdY-lV1rLzdY3_-JCAP-ad04Onyd3PjHBNIfvAF3g
 └──── HEADER ──────┘   └────────────── PAYLOAD ──────────────┘   └──────────────── SIGNATURE ──────────────┘
   {"alg":"HS256"}        {"sub":"rao","role":"DOCTOR"}             HMAC-SHA256(header + "." + payload, key)
```

Building one by hand shows that there is no magic:

```java
static String b64(byte[] b) { return Base64.getUrlEncoder().withoutPadding().encodeToString(b); }
static String sign(String text, String key) throws Exception {
    Mac mac = Mac.getInstance("HmacSHA256");
    mac.init(new SecretKeySpec(key.getBytes(StandardCharsets.UTF_8), "HmacSHA256"));
    return b64(mac.doFinal(text.getBytes(StandardCharsets.UTF_8)));
}
String key = "a-secret-key-with-at-least-32-bytes!";
String head = b64("{\"alg\":\"HS256\"}".getBytes()), body = b64("{\"sub\":\"rao\",\"role\":\"DOCTOR\"}".getBytes());
String token = head + "." + body + "." + sign(head + "." + body, key);
System.out.println(token);

// Anybody can read it, without the key:
System.out.println("readable: " + new String(Base64.getUrlDecoder().decode(token.split("\\.")[1])));

// An attacker changes the role, but cannot create the signature:
String forged = head + "." + b64("{\"sub\":\"rao\",\"role\":\"ADMIN\"}".getBytes()) + "." + token.split("\\.")[2];
String[] p = forged.split("\\.");
System.out.println("forged token accepted? " + sign(p[0] + "." + p[1], key).equals(p[2]));
```
**Output**:
```
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJyYW8iLCJyb2xlIjoiRE9DVE9SIn0.X9VdY-lV1rLzdY3_-JCAP-ad04Onyd3PjHBNIfvAF3g
readable: {"sub":"rao","role":"DOCTOR"}
forged token accepted? false
```

> A JWT is **signed, not encrypted**. Never put passwords, diagnoses or other secrets into it.

**Standard claims**: `sub` (who), `iss` (who issued it), `aud` (for whom), `exp` (expires at), `iat` (issued at), `nbf` (not before), `jti` (unique ID). Everything else is a custom claim.

| Algorithm | Keys | Use |
|---|---|---|
| **HS256** | One shared secret. Whoever can check tokens can also **create** them | One application |
| **RS256, ES256** | A private key signs, a public key checks | Several services: only the login service has the private key |

### 5.2 The Flow

```
 Client                                   Server
   │  1. POST /login {user, password}        │
   │ ──────────────────────────────────────► │  2. AuthenticationManager checks the password
   │  4. {"accessToken": "eyJ…"}             │  3. create a JWT and sign it
   │ ◄────────────────────────────────────── │     (nothing is stored)
   │                                         │
   │  5. GET /patients/7                     │
   │     Authorization: Bearer eyJ…          │
   │ ──────────────────────────────────────► │  6. filter: check signature, exp, iss
   │                                         │  7. put an Authentication into the SecurityContext
   │  9. 200                                 │  8. AuthorizationFilter checks the role → controller
   │ ◄────────────────────────────────────── │
```

### 5.3 A Complete Implementation

The version with an own filter is what most interviewers want to see. (With the library of section 6.3, you do not need the filter.)

```java
@Service class JwtService {
    private final SecretKey key = new SecretKeySpec("a-secret-key-with-at-least-32-bytes!".getBytes(), "HmacSHA256");      // real project: from a vault
    private final JwtEncoder encoder = new NimbusJwtEncoder(new ImmutableSecret<>(key));
    private final JwtDecoder decoder = NimbusJwtDecoder.withSecretKey(key).macAlgorithm(MacAlgorithm.HS256).build();        // the algorithm is fixed

    String create(Authentication auth, Duration validity) {
        Instant now = Instant.now();
        var claims = JwtClaimsSet.builder().issuer("hospital").subject(auth.getName()).issuedAt(now).expiresAt(now.plus(validity))
            .claim("roles", auth.getAuthorities().stream().map(GrantedAuthority::getAuthority).toList()).build();
        return encoder.encode(JwtEncoderParameters.from(JwsHeader.with(MacAlgorithm.HS256).build(), claims)).getTokenValue();
    }
    Jwt check(String token) { return decoder.decode(token); }                 // throws a JwtException: wrong signature, expired, malformed
}

@Component class JwtFilter extends OncePerRequestFilter {
    private final JwtService jwt;
    JwtFilter(JwtService jwt) { this.jwt = jwt; }

    @Override protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain) throws ServletException, IOException {
        String header = req.getHeader("Authorization");
        if (header != null && header.startsWith("Bearer ")) {
            try {
                Jwt token = jwt.check(header.substring(7));
                var roles = token.getClaimAsStringList("roles").stream().map(SimpleGrantedAuthority::new).toList();
                var context = SecurityContextHolder.createEmptyContext();
                context.setAuthentication(UsernamePasswordAuthenticationToken.authenticated(token.getSubject(), null, roles));
                SecurityContextHolder.setContext(context);
            } catch (JwtException e) { SecurityContextHolder.clearContext(); }       // stay anonymous; the rules decide → 401
        }
        chain.doFilter(req, res);                                                    // ALWAYS continue
    }
}

@Configuration class SecurityConfig {
    @Bean SecurityFilterChain api(HttpSecurity http, JwtFilter filter) throws Exception {
        return http.csrf(c -> c.disable())                                           // token in a header, no cookie
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(a -> a
                .dispatcherTypeMatchers(DispatcherType.ERROR).permitAll()                 // otherwise a 403 turns into a 401, see section 4.2
                .requestMatchers("/login").permitAll()
                .requestMatchers("/admin").hasRole("ADMIN").anyRequest().authenticated())
            .exceptionHandling(x -> x.authenticationEntryPoint(new HttpStatusEntryPoint(HttpStatus.UNAUTHORIZED)))
            .addFilterBefore(filter, UsernamePasswordAuthenticationFilter.class)
            .build();
    }
    @Bean PasswordEncoder encoder() { return new BCryptPasswordEncoder(); }
    @Bean UserDetailsService users(PasswordEncoder e) { return new InMemoryUserDetailsManager(User.withUsername("rao").password(e.encode("d1")).roles("DOCTOR").build()); }
    @Bean AuthenticationManager manager(AuthenticationConfiguration c) throws Exception { return c.getAuthenticationManager(); }
}

record Login(@NotBlank String username, @NotBlank String password) {}
record TokenAnswer(String accessToken, long expiresIn) {}

@RestController class AuthController {
    @Autowired AuthenticationManager manager; @Autowired JwtService jwt;
    @PostMapping("/login") TokenAnswer login(@Valid @RequestBody Login in) {
        var auth = manager.authenticate(UsernamePasswordAuthenticationToken.unauthenticated(in.username(), in.password()));
        return new TokenAnswer(jwt.create(auth, Duration.ofMinutes(15)), 900);
    }
    @ExceptionHandler(AuthenticationException.class) ResponseEntity<Map<String, String>> wrong() { return ResponseEntity.status(401).body(Map.of("error", "Wrong user name or password")); }
}
@RestController class DemoController {
    @GetMapping("/me")    String me(Authentication a) { return a.getName() + " " + a.getAuthorities(); }
    @GetMapping("/admin") String admin()              { return "admin"; }
}
```
**Requests and responses**:
```http
POST /login {"username":"rao","password":"wrong"}
→ 401 Unauthorized   application/json
{"error":"Wrong user name or password"}

POST /login {"username":"rao","password":"d1"}
→ 200 OK   application/json

GET /me
Authorization: Bearer <accessToken>
→ 200 OK   text/plain;charset=UTF-8
rao [ROLE_DOCTOR]

GET /admin
Authorization: Bearer <accessToken>
→ 403 Forbidden   application/json
{"timestamp":"2024-03-15T10:00:00Z","status":403,"error":"Forbidden","path":"/admin"}

GET /me
Authorization: Bearer <accessToken>x
→ 401 Unauthorized

GET /me
→ 401 Unauthorized
```

(The body of the second answer, with the token, was left out. `{{accessToken}}` stands for its value.)

**Two traps in this code:**

- A filter that is a `@Component` is registered **twice**: by Spring Security in its chain, and by Boot as a normal servlet filter for all requests. `OncePerRequestFilter` hides the effect. To be clean, add a `FilterRegistrationBean` with `setEnabled(false)`.
- An exception in the filter does not reach the `@RestControllerAdvice`. That is why the filter catches it.

### 5.4 Attacks and Checks

| Attack | Protection |
|---|---|
| `alg: none`: a token without a signature | Fix the algorithm in the decoder; never read it from the token |
| **Algorithm confusion**: RS256 public key misused as an HS256 secret | The same |
| Weak secret, found by trying | At least 256 random bits, from a vault |
| Stolen token | Short validity, HTTPS, no token in URLs or logs |
| XSS reads `localStorage` | `HttpOnly` cookie (then with CSRF protection), or keep it only in memory |
| Token of another system | Check `iss` and `aud` |

```java
var key = new SecretKeySpec("a-secret-key-with-at-least-32-bytes!".getBytes(), "HmacSHA256");
var encoder = new NimbusJwtEncoder(new ImmutableSecret<>(key));
var decoder = NimbusJwtDecoder.withSecretKey(key).build();
Function<JwtClaimsSet, String> make = c -> encoder.encode(JwtEncoderParameters.from(JwsHeader.with(MacAlgorithm.HS256).build(), c)).getTokenValue();
Consumer<String> check = t -> { try { System.out.println("OK for " + decoder.decode(t).getSubject()); } catch (JwtException e) { System.out.println(e.getMessage().replaceAll("at \\d.*", "at …")); } };

Instant now = Instant.now();
String good = make.apply(JwtClaimsSet.builder().subject("rao").expiresAt(now.plusSeconds(60)).build());
check.accept(good);
check.accept(make.apply(JwtClaimsSet.builder().subject("rao").issuedAt(now.minusSeconds(7200)).expiresAt(now.minusSeconds(3600)).build()));
check.accept(good.substring(0, good.lastIndexOf('.') + 1) + "AAAA");
check.accept(Base64.getUrlEncoder().withoutPadding().encodeToString("{\"alg\":\"none\"}".getBytes()) + "." + good.split("\\.")[1] + ".");
```
**Output**:
```
OK for rao
An error occurred while attempting to decode the Jwt: Jwt expired at …
An error occurred while attempting to decode the Jwt: Signed JWT rejected: Invalid signature
Unsupported algorithm of none
```

The decoder tolerates a clock difference of 60 seconds by default, because the clocks of two servers never agree completely.

### 5.5 Refresh Tokens

**The problem**: an access token cannot be withdrawn, because the server stores nothing. So it must be short-lived. But nobody wants to log in every 15 minutes.

| | Access token | Refresh token |
|---|---|---|
| Validity | 5 to 15 minutes | Days or weeks |
| Sent to | Every API | **Only** to `/refresh` |
| Stored on the server | No | **Yes** (hashed), so it can be withdrawn |
| Format | JWT | Usually a random string |

**Rotation**: each refresh token works **once** and is replaced by a new one. If an old one appears again, it was stolen, and the server ends all sessions of this user:

```java
class RefreshTokens {
    private record Entry(String user, String family, boolean used) {}
    private final Map<String, Entry> store = new HashMap<>(); private int n;                       // real project: a table with the hash and the expiry date

    String issue(String user, String family) { String t = "refresh-" + ++n; store.put(t, new Entry(user, family, false)); return t; }   // real: SecureRandom
    String rotate(String token) {
        Entry e = store.get(token);
        if (e == null) throw new BadCredentialsException("unknown token");
        if (e.used()) { store.values().removeIf(x -> x.family().equals(e.family())); throw new BadCredentialsException("REUSED: all tokens of " + e.user() + "'s login are deleted"); }
        store.put(token, new Entry(e.user(), e.family(), true));
        return issue(e.user(), e.family());
    }
}
var r = new RefreshTokens();
String first = r.issue("rao", "login-1");
String second = r.rotate(first);
System.out.println("rotated: " + first + " → " + second);
for (String t : List.of(first, second)) try { r.rotate(t); } catch (BadCredentialsException e) { System.out.println(t + ": " + e.getMessage()); }
```
**Output**:
```
rotated: refresh-1 → refresh-2
refresh-1: REUSED: all tokens of rao's login are deleted
refresh-2: unknown token
```

The thief used the old token, or the real user did. The server cannot know, so both have to log in again.

### 5.6 Advantages and Disadvantages

| 👍 | 👎 |
|---|---|
| No session storage; any server can answer | Cannot be withdrawn before it expires, except with a block list, which is state again |
| Works across services and domains | Role changes take effect only with the next token |
| Contains the user data, no database call | Larger than a session ID, and sent with every request |
| Good for mobile apps and SPAs | Safe storage in the browser is difficult |

**"JWT or session?"** For one web application with one server, a session with a cookie is simpler and can be ended at any time. For several services, mobile clients, or tokens from a central login, JWT has the advantage.

---

## 6. OAuth2 and OpenID Connect

### 6.1 The Roles

> **OAuth2** is a standard for **delegated authorization**: an application may access data on behalf of a user, **without knowing the user's password**.

| Role | Meaning | Example: "Print my photos from Google" |
|---|---|---|
| Resource owner | The user | You |
| Client | The application that wants access | The print shop |
| **Authorization server** | Checks the login, issues tokens | Google's login; Keycloak, Okta, Microsoft Entra ID |
| **Resource server** | The API with the data | Google Photos; **your Spring Boot API** |

**Scopes** limit what the token allows, for example `patient:read`.

### 6.2 Grant Types

| Grant type | For | Comment |
|---|---|---|
| **Authorization Code + PKCE** | Web apps, SPAs, mobile apps: a user is present | The standard choice |
| **Client Credentials** | Service to service, no user | The client is its own identity |
| Refresh Token | A new access token without a login | |
| Device Code | Televisions, command line tools | The user confirms on the phone |
| ~~Implicit~~ | Old SPAs | Removed in OAuth 2.1 |
| ~~Password~~ | The app collects the password itself | Removed in OAuth 2.1 |

**Authorization Code with PKCE:**

```
 Browser/App                Authorization server              Resource server (your API)
   │ 1. /authorize?client_id&scope&code_challenge=HASH(v)          │
   │ ─────────────────────────────►│                               │
   │ 2. login page, consent        │                               │
   │ 3. redirect with ?code=abc    │                               │
   │ ◄─────────────────────────────│                               │
   │ 4. POST /token  code=abc + code_verifier=v                    │
   │ ─────────────────────────────►│ HASH(v) == challenge?         │
   │ 5. access token (+ refresh + ID token)                        │
   │ ◄─────────────────────────────│                               │
   │ 6. GET /patients   Authorization: Bearer …                    │
   │ ─────────────────────────────────────────────────────────────►│ check the signature with
   │                                                               │ the public key (JWKS)
```

**Why the detour with a code?** The redirect goes through the browser, where a URL can be seen in the history and in logs. The code alone is worthless: it works once, for a short time, and only together with the secret `code_verifier`. That is what **PKCE** adds.

### 6.3 Resource Server

Your API only has to **check** tokens. One dependency (`spring-boot-starter-oauth2-resource-server`) and one property are enough:

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://login.hospital.com/realms/main     # Spring loads the public keys from there
```

```java
@Configuration class SecurityConfig {
    @Bean SecurityFilterChain api(HttpSecurity http) throws Exception {
        return http.authorizeHttpRequests(a -> a.requestMatchers("/patients").hasAuthority("SCOPE_patient:read").requestMatchers("/admin").hasRole("ADMIN").anyRequest().authenticated())
            .oauth2ResourceServer(o -> o.jwt(j -> j.jwtAuthenticationConverter(converter())))             // replaces your own JWT filter
            .build();
    }
    private JwtAuthenticationConverter converter() {
        var scopes = new JwtGrantedAuthoritiesConverter();                                                // default: scope → SCOPE_…
        var c = new JwtAuthenticationConverter();
        c.setJwtGrantedAuthoritiesConverter(jwt -> {
            var all = new ArrayList<>(scopes.convert(jwt));
            for (String r : Optional.ofNullable(jwt.getClaimAsStringList("roles")).orElse(List.of())) all.add(new SimpleGrantedAuthority("ROLE_" + r));
            return all;
        });
        return c;
    }
    @Bean JwtDecoder decoder() {                                                                         // here: a stand-in for a real login server
        return token -> switch (token) {
            case "nurse-token" -> Jwt.withTokenValue(token).header("alg", "RS256").subject("meera").claim("scope", "patient:read").claim("roles", List.of("NURSE")).build();
            default -> throw new BadJwtException("invalid signature");
        };
    }
}
@RestController class DemoController {
    @GetMapping("/patients") String patients(@AuthenticationPrincipal Jwt jwt) { return "patients for " + jwt.getSubject(); }
    @GetMapping("/admin")    String admin() { return "admin"; }
}
```
**Requests and responses**:
```http
GET /patients
Authorization: Bearer nurse-token
→ 200 OK   text/plain;charset=UTF-8
patients for meera

GET /admin
Authorization: Bearer nurse-token
→ 403 Forbidden
  www-authenticate: Bearer error="insufficient_scope", error_description="The request requires higher privileges than provided by the access token.", error_uri="https://tools.ietf.org/html/rfc6750#section-3.1"

GET /patients
Authorization: Bearer something-else
→ 401 Unauthorized
  www-authenticate: Bearer error="invalid_token", error_description="invalid signature", error_uri="https://tools.ietf.org/html/rfc6750#section-3.1"
```

### 6.4 OpenID Connect

| | OAuth2 | OpenID Connect (OIDC) |
|---|---|---|
| Question | What may the application do? | **Who** is the user? |
| Result | Access token | Additionally an **ID token** (a JWT with name, e-mail …) |
| For whom | The API | The client |

OIDC is a thin layer on top of OAuth2. "Log in with Google" is OIDC. In Spring, the client side is `spring-boot-starter-oauth2-client` with `http.oauth2Login(…)`.

A common mistake: sending the **ID token** to the API. The API expects the access token.

> [!TIP]
> **From Your Project**: Hospitals usually have a central login (Active Directory, Entra ID, Keycloak). If your Healthcare application used one, find out: Who issues the token? What is inside? How does a role in the directory become a role in the application? If it was a classic session login, say so and explain what you would change for several services.

---

## 7. Testing

### 7.1 The Pyramid

```
              ╱╲
             ╱  ╲        End-to-end: browser, everything real        few, slow, fragile
            ╱────╲
           ╱      ╲      Integration: @SpringBootTest, @DataJpaTest  some
          ╱────────╲
         ╱          ╲    Unit: JUnit + Mockito, no Spring            many, milliseconds
        ╱────────────╲
```

`spring-boot-starter-test` contains JUnit 5, Mockito, AssertJ, Hamcrest, JSONPath, JSONassert and Spring Test.

### 7.2 JUnit 5

```java
class BedCounterTest {
    static int created = 0;
    List<String> beds;

    @BeforeAll static void once()   { System.out.println("  [BeforeAll]"); }
    @BeforeEach       void setUp()  { beds = new ArrayList<>(List.of("B1", "B2")); created++; }      // fresh data for each test
    @AfterAll  static void end()    { System.out.println("  [AfterAll] setUp ran " + created + " times"); }

    @Test @DisplayName("a new ward has two free beds")
    void size() { assertEquals(2, beds.size()); }

    @Test void throwsForWrongIndex() {
        var e = assertThrows(IndexOutOfBoundsException.class, () -> beds.get(5));
        assertTrue(e.getMessage().contains("5"));
    }
    @Test void severalChecks() {
        assertAll("first bed",                                  // all are checked, even if one fails
            () -> assertEquals("B1", beds.get(0)),
            () -> assertNotNull(beds.get(1)));
    }
    @Test void fast()  { assertTimeout(Duration.ofSeconds(1), () -> beds.sort(null)); }
    @Test @Disabled("waiting for the new API") void later() { fail(); }

    @Nested class WhenAllBedsAreTaken {
        @BeforeEach void take() { beds.clear(); }
        @Test void isEmpty() { assertThat(beds).isEmpty(); }          // AssertJ: reads like a sentence
    }
}
```
**Output**:
```
BedCounterTest
  [BeforeAll]
  ✔ fast()
  ✔ a new ward has two free beds
  ↷ later() (skipped: waiting for the new API)
  ✔ severalChecks()
  ✔ throwsForWrongIndex()
  WhenAllBedsAreTaken
    ✔ isEmpty()
  [AfterAll] setUp ran 5 times
5 passed, 0 failed, 1 skipped
```

| JUnit 4 | JUnit 5 |
|---|---|
| `@Before`, `@After` | `@BeforeEach`, `@AfterEach` |
| `@BeforeClass`, `@AfterClass` | `@BeforeAll`, `@AfterAll` |
| `@Ignore` | `@Disabled` |
| `@RunWith(SpringRunner.class)` | `@ExtendWith(SpringExtension.class)`, already part of `@SpringBootTest` |
| `@Test(expected = X.class)` | `assertThrows(X.class, …)` |
| `org.junit.Test` | `org.junit.jupiter.api.Test` |

- JUnit creates a **new instance of the test class for each test method**, so fields are not shared. `@TestInstance(Lifecycle.PER_CLASS)` changes that.
- The order of the tests is not guaranteed. Tests must not depend on each other.
- The first parameter of `assertEquals` is the **expected** value.

### 7.3 Parameterized Tests

```java
class BmiTest {
    static String category(double bmi) { return bmi < 18.5 ? "under" : bmi < 25 ? "normal" : "over"; }

    @ParameterizedTest(name = "BMI {0} → {1}")
    @CsvSource({"18.4, under", "18.5, normal", "24.9, normal", "25.0, over"})             // the borders are where bugs live
    void borders(double bmi, String expected) { assertEquals(expected, category(bmi)); }

    @ParameterizedTest @ValueSource(strings = {"", " ", "\t"}) @NullSource
    void blank(String s) { assertTrue(s == null || s.isBlank()); }

    @ParameterizedTest @EnumSource(value = DayOfWeek.class, names = {"SATURDAY", "SUNDAY"})
    void weekend(DayOfWeek d) { assertTrue(d.getValue() > 5); }

    @ParameterizedTest @MethodSource("ranges")
    void ranges(double from, double to, String expected) { assertEquals(category(from), category(to)); assertEquals(expected, category(to)); }
    static Stream<Arguments> ranges() { return Stream.of(Arguments.of(19, 24, "normal"), Arguments.of(26, 40, "over")); }
}
```
**Output**:
```
BmiTest
  ranges(double, double, String)
    ✔ [1] from=19, to=24, expected=normal
    ✔ [2] from=26, to=40, expected=over
  borders(double, String)
    ✔ BMI 18.4 → under
    ✔ BMI 18.5 → normal
    ✔ BMI 24.9 → normal
    ✔ BMI 25.0 → over
  blank(String)
    ✔ [1] s=
    ✔ [2] s= 
    ✔ [3] s=	
    ✔ [4] s=null
  weekend(DayOfWeek)
    ✔ [1] d=SATURDAY
    ✔ [2] d=SUNDAY
12 passed, 0 failed
```

### 7.4 Mockito

**A mock** is a replacement object that you control. This is why constructor injection is worth it (Day 13):

```java
record Patient(Long id, String name, String email) {}
interface PatientRepository { Optional<Patient> findById(Long id); Patient save(Patient p); }
interface MailSender { void send(String to, String text); }
class DischargeService {
    private final PatientRepository repo; private final MailSender mail;
    DischargeService(PatientRepository repo, MailSender mail) { this.repo = repo; this.mail = mail; }
    String discharge(Long id) {
        Patient p = repo.findById(id).orElseThrow(() -> new NoSuchElementException("patient " + id));
        if (p.email() != null) mail.send(p.email(), "Get well soon, " + p.name());
        return "discharged " + p.name();
    }
}
```

```java
@ExtendWith(MockitoExtension.class)                                   // creates the mocks before each test
class DischargeServiceTest {
    @Mock PatientRepository repo;
    @Mock MailSender mail;
    @InjectMocks DischargeService service;                            // new DischargeService(repo, mail)

    @Test void sendsMail() {
        when(repo.findById(7L)).thenReturn(Optional.of(new Patient(7L, "Asha", "asha@example.com")));      // given

        String result = service.discharge(7L);                                                             // when

        assertEquals("discharged Asha", result);                                                           // then: the state
        verify(mail).send(eq("asha@example.com"), contains("Asha"));                                       //       the behaviour
        verifyNoMoreInteractions(mail);
    }
    @Test void noMailWithoutAddress() {
        when(repo.findById(7L)).thenReturn(Optional.of(new Patient(7L, "Ravi", null)));
        service.discharge(7L);
        verify(mail, never()).send(any(), any());
    }
    @Test void unknownPatient() {
        assertThrows(NoSuchElementException.class, () -> service.discharge(99L));       // the mock returns Optional.empty() by itself
    }
    @Test void mailServerDown() {
        when(repo.findById(any())).thenReturn(Optional.of(new Patient(7L, "Asha", "a@example.com")));
        doThrow(new IllegalStateException("mail server down")).when(mail).send(any(), any());               // for void methods
        assertThrows(IllegalStateException.class, () -> service.discharge(7L));
    }
}
```
**Output**:
```
DischargeServiceTest
  ✔ mailServerDown()
  ✔ unknownPatient()
  ✔ sendsMail()
  ✔ noMailWithoutAddress()
4 passed, 0 failed
```

| You want | Write |
|---|---|
| Return a value | `when(m.f()).thenReturn(x)` |
| Different values, one after the other | `thenReturn(a, b)` |
| Compute from the arguments | `thenAnswer(inv -> inv.getArgument(0))` |
| Throw | `when(m.f()).thenThrow(ex)`; void: `doThrow(ex).when(m).f()` |
| Check the number of calls | `verify(m, times(2)).f()`, `never()`, `atLeastOnce()` |
| Check the order | `InOrder o = inOrder(a, b); o.verify(a).f(); o.verify(b).g();` |

- What does a mock return without `when`? `null`, `0`, `false`, an empty collection, or an empty `Optional`.
- **If you use one matcher, all arguments must be matchers**: `send(eq("a"), any())` and not `send("a", any())`.
- With the `MockitoExtension`, a `when` that is never used fails the test (`UnnecessaryStubbingException`).

### 7.5 `ArgumentCaptor`, `@Spy`, `doReturn`

```java
class MoreMockito {
    @Test void captor() {
        PatientRepository repo = mock(); MailSender mail = mock();
        when(repo.findById(7L)).thenReturn(Optional.of(new Patient(7L, "Asha", "a@example.com")));
        new DischargeService(repo, mail).discharge(7L);

        ArgumentCaptor<String> text = ArgumentCaptor.forClass(String.class);           // "what exactly was passed?"
        verify(mail).send(any(), text.capture());
        assertThat(text.getValue()).startsWith("Get well").endsWith("Asha");
    }
    @Test void spy() {
        List<String> real = new ArrayList<>();
        List<String> spy = Mockito.spy(real);                                          // a REAL object; you replace only single methods
        spy.add("A");
        doReturn(100).when(spy).size();
        assertEquals("A", spy.get(0));
        assertEquals(100, spy.size());
    }
    @Test void whyDoReturn() {
        List<String> spy = Mockito.spy(new ArrayList<>());
        assertThrows(IndexOutOfBoundsException.class, () -> when(spy.get(0)).thenReturn("x"));      // calls the real get(0)!
        doReturn("x").when(spy).get(0);                                                             // does not call it
        assertEquals("x", spy.get(0));
    }
    @Test void staticMethod() {
        try (MockedStatic<LocalDate> d = mockStatic(LocalDate.class, CALLS_REAL_METHODS)) {
            LocalDate fixed = LocalDate.of(2024, 3, 15);
            d.when(LocalDate::now).thenReturn(fixed);
            assertEquals(fixed, LocalDate.now());
        }
    }
}
```
**Output**:
```
MoreMockito
  ✔ whyDoReturn()
  ✔ captor()
  ✔ spy()
  ✔ staticMethod()
4 passed, 0 failed
```

| | `@Mock` | `@Spy` |
|---|---|---|
| Behind it | Nothing, all methods are empty | A real object |
| Without `when` | Default values | The real method runs |
| Use | Normal case | Legacy code; often a sign that a class does too much |

For the current time, do not mock static methods in new code. Inject a `java.time.Clock` and pass `Clock.fixed(…)` in the test.

**Mock or fake?** Do not mock everything. Value objects, records and simple helpers should be real. If a test consists of ten `when` lines, it tests the mocks and not the code.

### 7.6 `@WebMvcTest`

A **test slice** starts only a part of the application. `@WebMvcTest` starts the web layer: controllers, advice, converters, validation, security. No services, no repositories, no server.

```java
@SpringBootApplication class HospitalApp {}

record PatientDto(Long id, @NotBlank String name) {}
interface PatientService { PatientDto find(Long id); PatientDto create(PatientDto p); }

@RestController @RequestMapping("/patients")
class PatientController {
    private final PatientService service;
    PatientController(PatientService service) { this.service = service; }
    @GetMapping("/{id}") PatientDto one(@PathVariable("id") Long id) { return service.find(id); }
    @PostMapping ResponseEntity<PatientDto> create(@Valid @RequestBody PatientDto in) {
        var p = service.create(in);
        return ResponseEntity.created(URI.create("/patients/" + p.id())).body(p);
    }
    @ExceptionHandler(NoSuchElementException.class) ResponseEntity<Void> notFound() { return ResponseEntity.notFound().build(); }
}
```

```java
@WebMvcTest(PatientController.class)
@WithMockUser                                                          // security is active in the slice
class PatientControllerTest {
    @Autowired MockMvc mvc;
    @Autowired ObjectMapper json;
    @MockBean PatientService service;                                  // Boot 3.4+: @MockitoBean

    @Test void found() throws Exception {
        when(service.find(7L)).thenReturn(new PatientDto(7L, "Asha"));
        mvc.perform(get("/patients/7").accept(MediaType.APPLICATION_JSON))
           .andExpect(status().isOk())
           .andExpect(content().contentTypeCompatibleWith(MediaType.APPLICATION_JSON))
           .andExpect(jsonPath("$.name").value("Asha"));
    }
    @Test void notFound() throws Exception {
        when(service.find(99L)).thenThrow(new NoSuchElementException());
        mvc.perform(get("/patients/99")).andExpect(status().isNotFound());
    }
    @Test void created() throws Exception {
        when(service.create(any())).thenReturn(new PatientDto(8L, "Ravi"));
        mvc.perform(post("/patients").with(csrf()).contentType(MediaType.APPLICATION_JSON).content(json.writeValueAsString(new PatientDto(null, "Ravi"))))
           .andExpect(status().isCreated())
           .andExpect(header().string("Location", "/patients/8"));
    }
    @Test void invalid() throws Exception {
        mvc.perform(post("/patients").with(csrf()).contentType(MediaType.APPLICATION_JSON).content("{\"name\":\"\"}"))
           .andExpect(status().isBadRequest());
        verifyNoInteractions(service);                                 // validation stops the request before the service
    }
}
```
**Output**:
```
PatientControllerTest
  ✔ found()
  ✔ created()
  ✔ notFound()
  ✔ invalid()
4 passed, 0 failed
```

| | `@Mock` | `@MockBean` / `@MockitoBean` |
|---|---|---|
| From | Mockito | Spring |
| Goes into | A field of the test | The **application context**, and replaces the bean there |
| Needs Spring | No, fast | Yes |

`@MockBean` has been deprecated since Boot 3.4 and is removed in Boot 4. Its replacement is `@MockitoBean` from Spring Framework 6.2, used in the same way.

`MockMvc` does not open a network port. It calls the `DispatcherServlet` directly, so it is fast, but servlet container features such as the error page are missing.

### 7.7 Testing Security

```java
@Configuration @EnableMethodSecurity class SecurityConfig {
    @Bean SecurityFilterChain api(HttpSecurity http) throws Exception {
        return http.authorizeHttpRequests(a -> a.requestMatchers(HttpMethod.POST, "/patients").hasRole("DOCTOR").anyRequest().authenticated())
                   .oauth2ResourceServer(o -> o.jwt(Customizer.withDefaults())).build();
    }
    @Bean JwtDecoder decoder() { return t -> { throw new BadJwtException("not used in the test"); }; }
}
@WebMvcTest(PatientController.class) @Import(SecurityConfig.class)
class PatientSecurityTest {
    @Autowired MockMvc mvc; @MockBean PatientService service;

    @Test                               void nobody() throws Exception { mvc.perform(get("/patients/7")).andExpect(status().isUnauthorized()); }
    @Test @WithMockUser(roles = "NURSE") void nurseReads() throws Exception { mvc.perform(get("/patients/7")).andExpect(status().isOk()); }
    @Test @WithMockUser(roles = "NURSE") void nurseMayNotCreate() throws Exception {
        mvc.perform(post("/patients").with(csrf()).contentType(MediaType.APPLICATION_JSON).content("{\"name\":\"X\"}")).andExpect(status().isForbidden());
    }
    @Test void withJwt() throws Exception {
        mvc.perform(get("/patients/7").with(jwt().jwt(j -> j.subject("rao")))).andExpect(status().isOk());
    }
}
```
**Output**:
```
PatientSecurityTest
  ✔ nobody()
  ✔ nurseMayNotCreate()
  ✔ withJwt()
  ✔ nurseReads()
4 passed, 0 failed
```

Test the **forbidden** cases too. A missing rule does not appear in any other test.

### 7.8 `@DataJpaTest` and `@SpringBootTest`

```java
@SpringBootApplication class HospitalApp {}
@Entity class Bed { @Id @GeneratedValue(strategy = GenerationType.IDENTITY) Long id; String ward; boolean occupied; Bed() {} Bed(String w, boolean o) { ward = w; occupied = o; } }
interface BedRepository extends JpaRepository<Bed, Long> { long countByWardAndOccupiedFalse(String ward); }

@DataJpaTest                                                                   // only JPA; every test is rolled back at the end
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)   // the real database type instead of H2
class BedRepositoryTest {
    @Autowired BedRepository repo; @Autowired TestEntityManager em;

    @Test void countsOnlyFreeBeds() {
        em.persist(new Bed("ICU", false)); em.persist(new Bed("ICU", true)); em.persist(new Bed("OPD", false));
        em.flush(); em.clear();                                                // so that the query really reads the database
        assertEquals(1, repo.countByWardAndOccupiedFalse("ICU"));
    }
    @Test void nothingIsLeftFromTheOtherTest() { assertEquals(0, repo.count()); }
}
```
**Output**:
```
BedRepositoryTest
Hibernate: drop table if exists bed
Hibernate: create table bed (occupied bit not null, id bigint not null auto_increment, ward varchar(255), primary key (id)) engine=InnoDB
Hibernate: select count(*) from bed b1_0
  ✔ nothingIsLeftFromTheOtherTest()
Hibernate: insert into bed (occupied,ward) values (?,?)
Hibernate: insert into bed (occupied,ward) values (?,?)
Hibernate: insert into bed (occupied,ward) values (?,?)
Hibernate: select count(b1_0.id) from bed b1_0 where b1_0.ward=? and not(b1_0.occupied)
  ✔ countsOnlyFreeBeds()
2 passed, 0 failed
```

**`@SpringBootTest`** starts the **complete** application. With `RANDOM_PORT`, a real server runs, and you send real HTTP requests:

```java
@SpringBootApplication class HospitalApp {}
@RestController class PingController { @GetMapping("/ping") String ping() { return "pong"; } }

@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT, properties = "spring.security.user.password=test")
class HospitalAppTest {
    @Autowired TestRestTemplate http;
    @Test void ping() {
        var res = http.withBasicAuth("user", "test").getForEntity("/ping", String.class);
        assertEquals(HttpStatus.OK, res.getStatusCode());
        assertEquals("pong", res.getBody());
    }
}
```
**Output**:
```
HospitalAppTest
  ✔ ping()
1 passed, 0 failed
```

| Annotation | Starts | Database | Speed |
|---|---|---|---|
| None, only Mockito | Nothing | No | Milliseconds |
| `@WebMvcTest` | Web layer | No | 1 to 2 s |
| `@DataJpaTest` | JPA, transactions, rollback | Yes | 2 to 3 s |
| `@JsonTest` | Jackson | No | 1 s |
| `@RestClientTest` | HTTP client against a fake server | No | 1 s |
| `@SpringBootTest` | Everything | Yes | Slowest |

- **Context caching**: Spring reuses the context if the configuration is the same. Every new combination of `@MockBean`s creates a **new** context. That is the usual reason for slow test suites.
- `@Transactional` on a test rolls back afterwards. This does **not** work with `RANDOM_PORT`, because the server handles the request in another thread and commits.
- **Testcontainers** starts a real database in Docker for the test: `@Testcontainers`, `@Container`, and `@ServiceConnection` since Boot 3.1. H2 behaves differently from SQL Server in many details, so a query that works in H2 may fail in production.

```java
@SpringBootTest
@Testcontainers
class AdmissionIT {
    @Container @ServiceConnection                                           // Boot takes URL, user and password from the container
    static MSSQLServerContainer<?> db = new MSSQLServerContainer<>("mcr.microsoft.com/mssql/server:2022-latest").acceptLicense();

    @Autowired AdmissionService service;
    @Test void admitsAPatient() { … }
}
```

(Not run here, because it needs Docker.) The container is `static`, so all tests of the class share it. Classes ending in `IT` are run by Maven's *failsafe* plugin in the phase `integration-test`, separately from the fast unit tests.

### 7.9 What Makes a Test Good

| Rule | Reason |
|---|---|
| **Given – when – then**, one topic per test | A failing test tells you immediately what is wrong |
| A name that says what is expected: `rejectsNegativeDose` | It serves as documentation |
| Test **behaviour**, not implementation | Refactoring must not break tests |
| Independent, repeatable, any order | No dependence on time, network, or other tests |
| Test the borders and the error cases | That is where the bugs are |
| No logic (`if`, loops) in the test | Who tests the test? |

**What is a good coverage?** 80 % is a common target, but it only says that lines were **executed**, not that anything was checked. Mutation testing (PIT) changes the code and looks whether a test fails. That is a more honest measure.

---

## 8. Caching

> Keep the result of an expensive call and return it the next time.

```java
record Ward(String code, int beds) {}

@Service class WardService {
    @Cacheable(cacheNames = "wards", key = "#code")                             // in the cache? → do not run the method
    public Ward find(String code) { System.out.println("   … slow query for " + code); return new Ward(code, 10); }

    @CachePut(cacheNames = "wards", key = "#w.code()")                          // ALWAYS run it, and store the result
    public Ward update(Ward w) { return w; }

    @CacheEvict(cacheNames = "wards", key = "#code")                            // remove one entry
    public void delete(String code) { }

    @CacheEvict(cacheNames = "wards", allEntries = true)                        // remove everything
    public void reload() { }

    @Cacheable(cacheNames = "wards", key = "#code", unless = "#result == null", condition = "#code.length() == 3")
    public Ward findOrNull(String code) { System.out.println("   … query " + code); return null; }
}
@Configuration @EnableCaching class CacheConfig {}

@Component class Demo implements CommandLineRunner {
    @Autowired WardService s;
    public void run(String... args) {
        System.out.println("1 " + s.find("ICU"));
        System.out.println("2 " + s.find("ICU"));
        s.update(new Ward("ICU", 12));
        System.out.println("3 " + s.find("ICU"));
        s.delete("ICU");
        System.out.println("4 " + s.find("ICU"));
        s.findOrNull("XYZ"); s.findOrNull("XYZ");
    }
}
```
**Output**:
```
   … slow query for ICU
1 Ward[code=ICU, beds=10]
2 Ward[code=ICU, beds=10]
3 Ward[code=ICU, beds=12]
   … slow query for ICU
4 Ward[code=ICU, beds=10]
   … query XYZ
   … query XYZ
```

| Annotation | Runs the method? | Use |
|---|---|---|
| `@Cacheable` | Only if nothing is stored | Reading |
| `@CachePut` | Always | Updating |
| `@CacheEvict` | Always | Deleting |
| `@Caching` | – | Several of them on one method |
| `@CacheConfig` | – | Common settings for a class |

**Providers:**

| Provider | Where | Shared by several servers? | Expiry |
|---|---|---|---|
| `ConcurrentHashMap` (default) | In the JVM | ❌ | ❌ **Never expires, grows without limit** |
| Caffeine, Ehcache | In the JVM | ❌ | ✅ |
| **Redis**, Hazelcast | Separate server | ✅ | ✅ |

```yaml
spring:
  cache:
    type: redis
    redis:
      time-to-live: 10m
```

Your code stays the same. This is what "cache **abstraction**" means.

**Pitfalls:**

- `@Cacheable` uses a proxy, so self-invocation does not work.
- The default key consists of **all** parameters. If one of them is irrelevant (for example a request object), you never get a hit.
- The JVM cache returns the **same object** to everybody. If somebody changes it, the cache is changed.
- **Stale data**: with several servers and local caches, a change on server A is unknown to server B until the entry expires.
- **Cache stampede**: an entry expires, and 500 requests start the same query at the same time. `@Cacheable(sync = true)` lets only one thread compute the value.
- Do not cache data that depends on the user under a key without the user. That is a data leak.

**What is worth caching?** Data that is read often, changes rarely, and may be a little old: wards, medicine catalogues, settings. **Not**: bed status or vital signs.

---

## 9. Scheduling and Async

### 9.1 `@Scheduled`

```java
@Configuration @EnableScheduling class SchedulingConfig {}

@Component class Jobs {
    @Scheduled(fixedRate = 5000)                             void a() {}     // every 5 s, measured from START to start
    @Scheduled(fixedDelay = 5000, initialDelay = 10_000)     void b() {}     // 5 s pause between END and the next start
    @Scheduled(cron = "0 30 2 * * *", zone = "Asia/Kolkata") void c() {}     // every day at 02:30
    @Scheduled(cron = "${report.cron:-}")                    void d() {}     // from the configuration; "-" switches it off
}
```

```
 fixedRate = 5 s        |███ job (3 s) ███|__|███ job ███|__|███            start every 5 s
 fixedDelay = 5 s       |███ job (3 s) ███|_____5 s_____|███ job ███|_____   5 s after the end
```

**Four things that surprise people:**

1. **All `@Scheduled` methods share ONE thread by default.** A job that hangs stops all the others. Set `spring.task.scheduling.pool.size=5`.
2. With `fixedRate`, a job that takes too long does not run in parallel with itself. The next start waits.
3. With three servers, the job runs **three times**. Use *ShedLock* (a lock in the database) or Quartz in cluster mode.
4. The method has no parameters and returns nothing. Exceptions are logged, and the next run happens anyway.

### 9.2 Cron

```
 ┌─────────── second (0-59)
 │ ┌───────── minute (0-59)
 │ │ ┌─────── hour (0-23)
 │ │ │ ┌───── day of month (1-31)
 │ │ │ │ ┌─── month (1-12 or JAN-DEC)
 │ │ │ │ │ ┌─ day of week (0-7 or MON-SUN; 0 and 7 are Sunday)
 │ │ │ │ │ │
 0 30 2 * * *
```

Spring has **six** fields and begins with seconds. Unix cron has five. `CronExpression` shows you what an expression does:

```java
var from = LocalDateTime.of(2024, 3, 15, 10, 7, 0);                                  // a Friday
for (String c : List.of("0 0 * * * *", "0 */15 * * * *", "0 0 9-17 * * MON-FRI", "0 30 2 * * *", "0 0 0 1 * *", "0 0 8 * * MON", "0 0 0 L * *")) {
    var next = CronExpression.parse(c).next(from);
    System.out.printf("%-22s %s, then %s%n", c, next, CronExpression.parse(c).next(next));
}
```
**Output**:
```
0 0 * * * *            2024-03-15T11:00, then 2024-03-15T12:00
0 */15 * * * *         2024-03-15T10:15, then 2024-03-15T10:30
0 0 9-17 * * MON-FRI   2024-03-15T11:00, then 2024-03-15T12:00
0 30 2 * * *           2024-03-16T02:30, then 2024-03-17T02:30
0 0 0 1 * *            2024-04-01T00:00, then 2024-05-01T00:00
0 0 8 * * MON          2024-03-18T08:00, then 2024-03-25T08:00
0 0 0 L * *            2024-03-31T00:00, then 2024-04-30T00:00
```

| Sign | Meaning |
|---|---|
| `*` | Every value |
| `,` `-` | List, range |
| `/` | Step: `*/15` = 0, 15, 30, 45 |
| `L` | Last day of the month |
| `MON#2` | Second Monday |

### 9.3 `@Async`

The method runs in **another thread**, and the caller continues immediately:

```java
@Configuration @EnableAsync class AsyncConfig {
    @Bean("mailPool") ThreadPoolTaskExecutor mailPool() {
        var e = new ThreadPoolTaskExecutor();
        e.setCorePoolSize(2); e.setMaxPoolSize(4); e.setQueueCapacity(100); e.setThreadNamePrefix("mail-");
        e.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());                 // queue full: the caller does the work
        e.setWaitForTasksToCompleteOnShutdown(true);
        return e;
    }
}
@Service class ReportService {
    @Async("mailPool") public void sendMail(String to)              { sleep(100); System.out.println("mail to " + to + " in " + Thread.currentThread().getName().replaceAll("\\d", "N")); }
    @Async("mailPool") public CompletableFuture<Integer> count(int n) { sleep(300); return CompletableFuture.completedFuture(n * 10); }
    @Async("mailPool") public void broken()                         { throw new IllegalStateException("nobody will catch me"); }
    static void sleep(long ms) { try { Thread.sleep(ms); } catch (InterruptedException e) { Thread.currentThread().interrupt(); } }
}
@Component class Demo implements CommandLineRunner {
    @Autowired ReportService s;
    public void run(String... args) {
        s.sendMail("ward ICU");
        System.out.println("the caller continues");
        try { s.broken(); System.out.println("no exception here"); } catch (Exception e) { System.out.println("never printed"); }
        long t = System.nanoTime();
        var a = s.count(1); var b = s.count(2);                                                   // both run at the same time
        System.out.println(a.join() + b.join() + ", faster than one after the other: " + ((System.nanoTime() - t) / 1_000_000 < 580));
    }
}
```
**Output**:
```
the caller continues
no exception here
mail to ward ICU in mail-N
30, faster than one after the other: true
```

- Return type `void` or `CompletableFuture<T>`. With `void`, an exception is only logged, or passed to an `AsyncUncaughtExceptionHandler`.
- Self-invocation does not work (proxy).
- The other thread has **no transaction, no `SecurityContext` and no MDC** from the caller.
- Define your own executor. Boot's default has 8 threads and an **unlimited queue**, so an overload fills the memory without any warning. (Plain Spring without Boot creates a new thread for each call.)
- With Java 21 and Boot 3.2+, `spring.threads.virtual.enabled=true` uses virtual threads (Day 6).
- If the application stops, waiting tasks are lost. Use a message queue for work that must not be lost (Day 18).

---

## 10. Logging

### 10.1 SLF4J and Logback

```
 your code ──► SLF4J (interface) ──► Logback (implementation, default in Boot)  ──► console, file, ELK
                                └─► or Log4j2, java.util.logging
```

The facade is the reason why you can exchange the implementation without changing code.

```java
@Service class AdmissionService {
    private static final Logger log = LoggerFactory.getLogger(AdmissionService.class);        // with Lombok: @Slf4j on the class

    void admit(long patientId, String ward) {
        log.debug("Looking for a bed in {}", ward);                       // placeholders: the text is built only if DEBUG is on
        log.info("Patient {} admitted to {}", patientId, ward);
        try { throw new IllegalStateException("printer offline"); }
        catch (IllegalStateException e) { log.warn("Wristband for patient {} not printed", patientId, e); }    // exception LAST, without {}
    }
}
```

### 10.2 Levels

| Level | For | In production |
|---|---|---|
| `ERROR` | Something failed and somebody must act | On |
| `WARN` | Unexpected, but handled | On |
| `INFO` | Important business steps, start and stop | On, the default |
| `DEBUG` | Details for developers | Off, can be switched on per package |
| `TRACE` | Every detail | Off |

```yaml
logging:
  level:
    root: INFO
    com.hospital: DEBUG
    org.hibernate.SQL: DEBUG
  file:
    name: logs/app.log
  logback:
    rollingpolicy:
      max-file-size: 50MB
      max-history: 14
```

With Actuator, you can change a level while the application is running: `POST /actuator/loggers/com.hospital {"configuredLevel":"DEBUG"}`.

For more control there is `logback-spring.xml` with appenders, patterns and `<springProfile name="prod">`.

### 10.3 MDC

**The problem**: 200 requests write into one log at the same time. Which lines belong together? The **Mapped Diagnostic Context** is a map per thread whose values are added to every line:

```java
@Component class RequestIdFilter extends OncePerRequestFilter {
    @Override protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain) throws ServletException, IOException {
        String id = Optional.ofNullable(req.getHeader("X-Request-Id")).orElse(UUID.randomUUID().toString().substring(0, 8));
        MDC.put("requestId", id);
        res.setHeader("X-Request-Id", id);
        try { chain.doFilter(req, res); }
        finally { MDC.clear(); }                                      // the thread goes back to the pool!
    }
}
```

```yaml
logging:
  pattern:
    console: "%d{HH:mm:ss.SSS} %-5level [%X{requestId}] %logger{1} - %msg%n"
```

This is what it looks like:

```java
var ctx = (ch.qos.logback.classic.LoggerContext) LoggerFactory.getILoggerFactory();
var enc = new ch.qos.logback.classic.encoder.PatternLayoutEncoder(); enc.setContext(ctx); enc.setPattern("%-5level [%X{requestId}] %logger{0} - %msg%n%ex{0}"); enc.start();
var app = new ch.qos.logback.core.ConsoleAppender<ch.qos.logback.classic.spi.ILoggingEvent>(); app.setContext(ctx); app.setEncoder(enc); app.start();
var log = ctx.getLogger("com.hospital.AdmissionService"); log.addAppender(app); log.setAdditive(false); log.setLevel(ch.qos.logback.classic.Level.INFO);

MDC.put("requestId", "a1b2");
log.info("Patient {} admitted to {}", 7, "ICU");
log.debug("not visible, the level is INFO");
MDC.put("requestId", "c3d4");
log.warn("Bed {} is already taken", 12);
log.error("Could not print", new IllegalStateException("offline"));
MDC.clear();
log.info("outside of a request");
```
**Output**:
```
INFO  [a1b2] AdmissionService - Patient 7 admitted to ICU
WARN  [c3d4] AdmissionService - Bed 12 is already taken
ERROR [c3d4] AdmissionService - Could not print
java.lang.IllegalStateException: offline
INFO  [] AdmissionService - outside of a request
```

Now you can search for `a1b2` and see exactly one request. For several services, the ID is passed on in a header; this is called *distributed tracing* (Day 18).

**What never belongs in a log**: passwords, tokens, card numbers, diagnoses and other patient data. Logs are read by many people and kept for a long time. Log the ID of the patient, not the name.

---

## 11. Postman

| Term | Meaning |
|---|---|
| **Collection** | A folder of saved requests that can be shared |
| **Environment** | A set of variables, for example `dev`, `test`, `prod` with different `baseUrl` |
| Variables | `{{baseUrl}}/patients/7`. Order of precedence: local, data, environment, collection, global |
| Params, Headers, Body | Query parameters; headers; body as raw JSON, `form-data` (files), `x-www-form-urlencoded` |
| Authorization tab | Basic, Bearer Token, OAuth 2.0; can be inherited from the collection |
| Pre-request script | JavaScript **before** the request: create a timestamp, fetch a token |
| Tests (Post-response) | JavaScript **after** the response |
| Runner, Newman | Run the whole collection, also with a CSV file; Newman does it on the command line and in CI |

**A login that stores the token for all following requests:**

```javascript
// Post-response script of POST {{baseUrl}}/login
pm.test("login works", () => pm.response.to.have.status(200));
const body = pm.response.json();
pm.expect(body.accessToken).to.be.a("string");
pm.environment.set("accessToken", body.accessToken);        // use it as: Authorization: Bearer {{accessToken}}
```

**Typical tests:**

```javascript
pm.test("status is 201", () => pm.response.to.have.status(201));
pm.test("has a Location header", () => pm.response.to.have.header("Location"));
pm.test("fast enough", () => pm.expect(pm.response.responseTime).to.be.below(500));
pm.test("name is correct", () => pm.expect(pm.response.json().name).to.eql("Asha"));
```

Postman does not replace automated tests in Java, and it ignores CORS. "It works in Postman but not in the browser" is nearly always a CORS problem. Never store real passwords in a shared collection.

---

## 12. Practice — Solved

### 12.1 Task: Design the API

**Requirement**: patients, their admissions, discharge, and documents to be signed.

| Action | Request | Success | Errors |
|---|---|---|---|
| Search patients | `GET /api/v1/patients?name=ash&page=0&size=20` | 200 | 400 |
| Register | `POST /api/v1/patients` | 201 + `Location` | 400, 409 (duplicate) |
| Change the phone number | `PATCH /api/v1/patients/7` | 200 | 400, 404, 409 (version) |
| Admissions of a patient | `GET /api/v1/patients/7/admissions` | 200, also if empty `[]` | 404 (no such patient) |
| Admit | `POST /api/v1/patients/7/admissions` | 201 | 409 (no free bed) |
| Discharge | `POST /api/v1/admissions/3/discharge` | 200 | 409 (already discharged) |
| Start signing | `POST /api/v1/documents/9/signature-requests` | **202** + `Location` | 404 |
| Ask for the status | `GET /api/v1/signature-requests/55` | 200 `{"status":"PENDING"}` | 404 |

**Why 202 for the signature?** An external service needs minutes until a person has signed. The API answers immediately, and the client asks for the status or receives a callback (*webhook*).

An empty list is **200** with `[]` and not 404. The collection exists; it is only empty.

### 12.2 Task: Find Eight Problems

```java
@RestController
public class UserController {
    @Autowired UserRepository repo;

    @GetMapping("/deleteUser")
    public User delete(@RequestParam Long id, @RequestParam String token) {
        log.info("Delete user " + id + " with token " + token);
        User u = repo.findById(id).get();
        repo.delete(u);
        return u;
    }
}
```

| # | Problem | Better |
|---|---|---|
| 1 | GET changes data; a crawler or a prefetching browser can delete users | `DELETE` |
| 2 | Verb in the URL | `/users/{id}` |
| 3 | Token in the query string: visible in logs, history, proxies | `Authorization` header |
| 4 | Token in the log | Never log it |
| 5 | No authorization: everybody can delete everybody | `@PreAuthorize` |
| 6 | Returns the entity, perhaps with the password hash | 204, or a DTO |
| 7 | `.get()` without a check → 500 | 404 |
| 8 | Repository in the controller, field injection | Service, constructor injection |

### 12.3 Task: Two Kinds of Clients

**Requirement**: the API under `/api/**` uses tokens. The admin pages use a login form with a session. Solution: **two chains**.

```java
@Configuration class TwoChains {
    @Bean @org.springframework.core.annotation.Order(1)
    SecurityFilterChain api(HttpSecurity http) throws Exception {
        return http.securityMatcher("/api/**")                                     // this chain is only for these URLs
            .authorizeHttpRequests(a -> a.anyRequest().authenticated())
            .csrf(c -> c.disable())
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .httpBasic(Customizer.withDefaults()).build();                         // or oauth2ResourceServer
    }
    @Bean @org.springframework.core.annotation.Order(2)
    SecurityFilterChain web(HttpSecurity http) throws Exception {                  // everything else
        return http
            .authorizeHttpRequests(a -> a.dispatcherTypeMatchers(DispatcherType.ERROR).permitAll().anyRequest().authenticated())
            .formLogin(Customizer.withDefaults()).build();
    }
}
@RestController class Pages { @GetMapping("/api/x") String x() { return "x"; } @GetMapping("/admin") String a() { return "a"; } }
```
**Requests and responses**:
```http
GET /api/x
→ 401 Unauthorized   application/json
{"timestamp":"2024-03-15T10:00:00Z","status":401,"error":"Unauthorized","path":"/api/x"}

GET /admin
→ 302 Found
  location: http://localhost:8080/login
```

`securityMatcher` decides **which chain** is responsible. `requestMatchers` decides **about the rule** inside a chain. Only one chain is used for each request.

Without the line for `DispatcherType.ERROR`, `/api/x` would answer with a **redirect to the login page**. The first chain rejects the request with 401, the container forwards to `/error`, this URL belongs to the **second** chain, and that one sends an unknown user to `/login`.

### 12.4 Task: Block a Login After Three Failures

Spring Security publishes events. You only need to listen:

```java
@Component class LoginAttempts {
    private final Map<String, Integer> failures = new ConcurrentHashMap<>();
    @org.springframework.context.event.EventListener void failed(org.springframework.security.authentication.event.AuthenticationFailureBadCredentialsEvent e) { failures.merge(e.getAuthentication().getName(), 1, Integer::sum); }
    @org.springframework.context.event.EventListener void ok(org.springframework.security.authentication.event.AuthenticationSuccessEvent e)                  { failures.remove(e.getAuthentication().getName()); }
    boolean blocked(String user) { return failures.getOrDefault(user, 0) >= 3; }
}
@Configuration class Cfg {
    @Bean UserDetailsService users(LoginAttempts attempts) {
        return name -> User.withUsername(name).password("{noop}d1").roles("DOCTOR").accountLocked(attempts.blocked(name)).build();
    }
    @Bean org.springframework.security.authentication.AuthenticationEventPublisher publisher(ApplicationEventPublisher p) { return new org.springframework.security.authentication.DefaultAuthenticationEventPublisher(p); }
    @Bean AuthenticationManager manager(AuthenticationConfiguration c) throws Exception { return c.getAuthenticationManager(); }
}
@Component class Demo implements CommandLineRunner {
    @Autowired AuthenticationManager m;
    public void run(String... args) {
        for (String pw : List.of("x", "y", "z", "d1"))
            try { m.authenticate(new UsernamePasswordAuthenticationToken("rao", pw)); System.out.println(pw + ": logged in"); }
            catch (AuthenticationException e) { System.out.println(pw + ": " + e.getClass().getSimpleName()); }
    }
}
```
**Output**:
```
x: BadCredentialsException
y: BadCredentialsException
z: BadCredentialsException
d1: LockedException
```

The fourth attempt had the **correct** password and still failed. In a real project, the counter is in the database or in Redis with an expiry time. And consider: an attacker can lock out a doctor on purpose. Slowing down after each failure, or a limit per IP address, is often better than a hard lock.

### 12.5 Task: Test a Method That Uses the Current Time

```java
record Prescription(LocalDate validUntil) {}
class PrescriptionService {
    private final Clock clock;
    PrescriptionService(Clock clock) { this.clock = clock; }                     // production: a bean Clock.systemDefaultZone()
    boolean isValid(Prescription p) { return !LocalDate.now(clock).isAfter(p.validUntil()); }
}
class PrescriptionServiceTest {
    Clock fixed = Clock.fixed(Instant.parse("2024-03-15T10:00:00Z"), ZoneOffset.UTC);
    PrescriptionService service = new PrescriptionService(fixed);

    @ParameterizedTest(name = "valid until {0}: {1}")
    @CsvSource({"2024-03-14, false", "2024-03-15, true", "2024-03-16, true"})
    void borders(LocalDate until, boolean expected) { assertEquals(expected, service.isValid(new Prescription(until))); }
}
```
**Output**:
```
PrescriptionServiceTest
  borders(LocalDate, boolean)
    ✔ valid until 2024-03-14: false
    ✔ valid until 2024-03-15: true
    ✔ valid until 2024-03-16: true
3 passed, 0 failed
```

Without the `Clock`, this test would be correct today and wrong tomorrow.

### 12.6 Task: Test-Driven: A Dose Calculator

**Requirement**: dose = weight × mg per kg, at most 1,000 mg, rounded to whole mg. Weight must be positive. Write the tests first:

```java
class DoseCalculatorTest {
    private final DoseCalculator calc = new DoseCalculator();

    @ParameterizedTest(name = "{0} kg × {1} mg/kg = {2} mg")
    @CsvSource({"70, 10, 700", "3.45, 10, 35", "99.9, 10, 999", "100, 10, 1000", "100.1, 10, 1000", "250, 10, 1000"})
    void normalAndMaximum(BigDecimal weight, BigDecimal perKg, int expected) { assertEquals(expected, calc.dose(weight, perKg)); }

    @ParameterizedTest @ValueSource(strings = {"0", "-1"})
    void rejectsImpossibleWeight(BigDecimal weight) {
        var e = assertThrows(IllegalArgumentException.class, () -> calc.dose(weight, BigDecimal.TEN));
        assertThat(e).hasMessageContaining("weight");
    }
    @Test void rejectsNull() { assertThrows(NullPointerException.class, () -> calc.dose(null, BigDecimal.TEN)); }
}
class DoseCalculator {
    private static final BigDecimal MAX = new BigDecimal(1000);
    int dose(BigDecimal weightKg, BigDecimal mgPerKg) {
        Objects.requireNonNull(weightKg, "weight"); Objects.requireNonNull(mgPerKg, "mgPerKg");
        if (weightKg.signum() <= 0) throw new IllegalArgumentException("weight must be positive: " + weightKg);
        return weightKg.multiply(mgPerKg).min(MAX).setScale(0, java.math.RoundingMode.HALF_UP).intValueExact();
    }
}
```
**Output**:
```
DoseCalculatorTest
  normalAndMaximum(BigDecimal, BigDecimal, int)
    ✔ 70 kg × 10 mg/kg = 700 mg
    ✔ 3.45 kg × 10 mg/kg = 35 mg
    ✔ 99.9 kg × 10 mg/kg = 999 mg
    ✔ 100 kg × 10 mg/kg = 1000 mg
    ✔ 100.1 kg × 10 mg/kg = 1000 mg
    ✔ 250 kg × 10 mg/kg = 1000 mg
  rejectsImpossibleWeight(BigDecimal)
    ✔ [1] weight=0
    ✔ [2] weight=-1
  ✔ rejectsNull()
9 passed, 0 failed
```

The interesting values are the borders: exactly at the maximum, just below, just above, zero, and a value that must be rounded.

**The cycle of test-driven development**: red (write a failing test) → green (the simplest code that passes) → refactor (clean up, the tests stay green).

---

## 13. Common Mistakes & Anti-Patterns

### Mistake 1: 200 for Errors

`{"success": false}` with status 200 deceives clients, gateways and monitoring. ✅ Use 4xx and 5xx.

### Mistake 2: Disabling CSRF Without Thinking

"The tutorial did it." It is correct for tokens in a header and dangerous with session cookies. ✅ Ask whether the browser sends the credentials by itself.

### Mistake 3: Rules in the Wrong Order

```java
@Configuration class Cfg {
    @Bean SecurityFilterChain api(HttpSecurity http) throws Exception {
        return http.authorizeHttpRequests(a -> a
            .requestMatchers("/api/**").authenticated()                  // ❌ matches first
            .requestMatchers("/api/admin/**").hasRole("ADMIN")           //    never reached
            .anyRequest().denyAll()).httpBasic(Customizer.withDefaults()).build();
    }
    @Bean UserDetailsService users() { return new InMemoryUserDetailsManager(User.withUsername("meera").password("{noop}n1").roles("NURSE").build()); }
}
@RestController class Pages { @GetMapping("/api/admin/users") String x() { return "all users"; } }
```
**Requests and responses**:
```http
GET /api/admin/users
Authorization: Basic bWVlcmE6bjE=
→ 200 OK   text/plain;charset=UTF-8
all users
```

A nurse sees the admin page. ✅ From specific to general.

### Mistake 4: Mixing `hasRole` and `hasAuthority`

`hasRole("ROLE_ADMIN")` fails at startup in Security 6, and `hasAuthority("ADMIN")` never matches a user with `roles("ADMIN")`. ✅ `hasRole("ADMIN")` or `hasAuthority("ROLE_ADMIN")`.

### Mistake 5: Secrets in the JWT or in the Code

Everybody can read the payload, and everybody with access to the repository can read the key. ✅ Only IDs and roles in the token; the key from the environment or a vault.

### Mistake 6: Checking the Role but Not the Owner

`/patients/8` works for every logged-in user. ✅ Check the object, in the query or with `@PreAuthorize("@access.canRead(…)")`.

### Mistake 7: `@SpringBootTest` for Everything

The suite takes 20 minutes, and nobody runs it any more. ✅ Unit tests for logic, slices for the borders, and a few complete tests.

### Mistake 8: Testing the Mock

```java
class Useless {
    interface Repo { String name(int id); }
    @Test void test() {
        Repo repo = mock(Repo.class);
        when(repo.name(1)).thenReturn("Asha");
        assertEquals("Asha", repo.name(1));                    // ❌ tests Mockito, not your code
    }
}
```
**Output**:
```
Useless
  ✔ test()
1 passed, 0 failed
```

The green check mark means nothing. ✅ Call **your** class and mock only its neighbours.

### Mistake 9: `@Async` and `@Scheduled` Without an Own Pool

One slow job blocks all schedules, or an unlimited queue fills the memory. ✅ Set pool size, queue capacity and names for the threads.

### Mistake 10: `log.error(e.getMessage())` and Then Rethrow

The stack trace is lost, and the same error appears several times in the log. ✅ Log **or** throw. If you log, pass the exception as the last argument.

---

## 14. Interview Questions & Answers

### Category A: REST (10 Questions)

---

**Q1 🟢: What are the constraints of REST?**

**Answer**: Client–server, stateless, cacheable, uniform interface, layered system, and optionally code on demand. In practice the two most important ones are statelessness and the uniform interface with resources, methods and status codes.

---

**Q2 🟢: What does idempotent mean? Which methods are idempotent?**

**Answer**: Repeating the request has the same effect on the server as sending it once. GET, HEAD, OPTIONS, PUT and DELETE are idempotent, POST is not, and PATCH is not guaranteed to be. It matters when a client repeats a request after a timeout.

---

**Q3 🟢: What is the difference between PUT, PATCH and POST?**

**Answer**: POST creates a resource or starts an action, and the server chooses the URI. PUT replaces the whole resource at a known URI, so missing fields are removed. PATCH changes only the fields that are sent.

---

**Q4 🟢: What is the difference between 401 and 403?**

**Answer**: 401 means "not authenticated": login missing or token expired. 403 means "authenticated but not allowed". Logging in again helps only with 401.

---

**Q5 🟡: How do you make a POST safe to repeat?**

**Answer**: With an idempotency key in a header. The server stores the key and the result in the same transaction as the business data, with a unique constraint. For a known key it returns the stored result.

---

**Q6 🟡: How do you version an API?**

**Answer**: I prefer the version in the URI, because it is visible, easy to route and easy to test. Alternatives are a header or a media type. I create a new version only for breaking changes and announce the end of the old one.

---

**Q7 🟡: What is HATEOAS?**

**Answer**: The response contains links to the actions that are possible next. The client does not have to build URLs or know the rules. It is level 3 of the Richardson model and rarely used completely.

---

**Q8 🟢: What is the difference between Swagger and OpenAPI?**

**Answer**: OpenAPI is the specification of the format. Swagger is a set of tools for it, such as Swagger UI. In Spring Boot 3, springdoc-openapi generates the document from the controllers.

---

**Q9 🟡: Which status code do you return for an empty list, a duplicate, and a failed validation?**

**Answer**: An empty list is 200 with `[]`, because the collection exists. A duplicate is 409. Failed validation is 400, or 422 if the team distinguishes between syntax and business rules.

---

**Q10 🔴: How do you design an operation that takes five minutes?**

**Answer**: `POST` returns 202 with a `Location` to a status resource. The work runs in the background through a queue. The client polls the status or gets a webhook. When finished, the status resource links to the result.

### Category B: Spring Security (13 Questions)

---

**Q11 🟢: What is the difference between authentication and authorization?**

**Answer**: Authentication determines who the user is, authorization what this user may do. Authentication comes first. The errors are 401 and 403.

---

**Q12 🟡: How does Spring Security work internally?**

**Answer**: `DelegatingFilterProxy` passes the request to the `FilterChainProxy`, which selects the first matching `SecurityFilterChain`. Its filters load the context, check CSRF, authenticate, and at the end the `AuthorizationFilter` checks the rules. Everything happens before the `DispatcherServlet`.

---

**Q13 🟡: Describe what happens during a login with user name and password.**

**Answer**: The filter creates an unauthenticated token and gives it to the `AuthenticationManager`. The `DaoAuthenticationProvider` loads the user through the `UserDetailsService` and compares the password with the `PasswordEncoder`. The authenticated result is stored in the `SecurityContext`.

---

**Q14 🟢: Why BCrypt and not SHA-256?**

**Answer**: SHA-256 is fast, so an attacker can try billions of passwords per second. BCrypt is slow on purpose, the cost can be raised, and it has a random salt in each hash, so equal passwords look different.

---

**Q15 🟢: What replaced `WebSecurityConfigurerAdapter`?**

**Answer**: A bean of type `SecurityFilterChain`, configured with lambdas on `HttpSecurity`. `antMatchers` became `requestMatchers`, and `@EnableGlobalMethodSecurity` became `@EnableMethodSecurity`.

---

**Q16 🟡: What is the difference between a role and an authority?**

**Answer**: Technically, a role is an authority with the prefix `ROLE_`. `hasRole("ADMIN")` looks for `ROLE_ADMIN`. By meaning, a role is a group of users, and an authority is a single permission.

---

**Q17 🟡: What is the difference between `@PreAuthorize`, `@Secured` and `@RolesAllowed`?**

**Answer**: `@PreAuthorize` accepts expressions with parameters and beans, for example `#owner == authentication.name`. `@Secured` and `@RolesAllowed` only accept names. `@RolesAllowed` is the Jakarta standard. The last two must be switched on separately.

---

**Q18 🔴: How do you make sure that a user sees only their own data?**

**Answer**: A role check is not enough. I put the user into the query, `where id = ? and owner = ?`, or check the object with `@PreAuthorize("@access.canRead(…)")`. For a foreign object I return 404 if even its existence is confidential. This hole is called IDOR.

---

**Q19 🟡: What is CORS, and how do you configure it with Spring Security?**

**Answer**: It lets a server allow browsers to read its responses from another origin. I define a `CorsConfigurationSource` and call `http.cors()`. Otherwise the preflight request, which has no token, is rejected with 401.

---

**Q20 🟡: What is CSRF, and when may you disable the protection?**

**Answer**: Another web page makes the browser send a request with the session cookie of the user. The protection is a random token in the page. It can be disabled if the credentials are not sent automatically, for example a bearer token in a header.

---

**Q21 🟡: Can an application have several `SecurityFilterChain`s?**

**Answer**: Yes. Each has a `securityMatcher` and an `@Order`. The first chain that matches is used, and only this one. A typical case is a stateless API under `/api/**` and a login form for the rest.

---

**Q22 🔴: Why does an exception in a security filter not reach the `@RestControllerAdvice`?**

**Answer**: The advice belongs to the `DispatcherServlet`, and the filters run before it. I configure an `AuthenticationEntryPoint` and an `AccessDeniedHandler`, which can also delegate to the `HandlerExceptionResolver`.

---

**Q23 🔴: How do you get the current user in a service, and what happens with `@Async`?**

**Answer**: Through `SecurityContextHolder.getContext().getAuthentication()`, or better as a parameter from the controller. The holder uses a `ThreadLocal`, so it is empty in an async thread. A `DelegatingSecurityContextExecutor` copies it.

### Category C: JWT and OAuth2 (7 Questions)

---

**Q24 🟢: Explain the structure of a JWT.**

**Answer**: Header with the algorithm, payload with the claims, and signature, all Base64URL-encoded and separated by dots. The payload is readable by everybody. The signature only guarantees that nobody has changed it.

---

**Q25 🟡: How do you log out a user with JWT?**

**Answer**: The client deletes the token, but it stays valid until it expires. For a real logout I delete the refresh token and keep the access token short. If it must be immediate, I need a block list with the `jti`, for example in Redis with the remaining lifetime.

---

**Q26 🟡: What is a refresh token? Why rotate it?**

**Answer**: A long-lived token that is only used to get new access tokens. It is stored on the server and can be withdrawn. With rotation each one works once. If an old one is used again, the server knows that it was stolen and ends the login.

---

**Q27 🟡: HS256 or RS256?**

**Answer**: HS256 uses one shared secret, so every service that checks tokens could also create them. RS256 signs with a private key and checks with a public key. For several services I use RS256.

---

**Q28 🔴: Where do you store a token in the browser?**

**Answer**: `localStorage` can be read by any script, so XSS steals it. An `HttpOnly` cookie cannot be read by scripts, but needs CSRF protection and `SameSite`. A good compromise is the access token in memory and the refresh token in an `HttpOnly` cookie. The safest is a backend for the frontend that keeps the tokens.

---

**Q29 🟡: What is the difference between OAuth2 and OpenID Connect?**

**Answer**: OAuth2 is about access: an application may use an API on behalf of the user. OIDC adds identity: an ID token that says who the user is. A login with Google is OIDC.

---

**Q30 🟡: Which grant type do you use for a web application, and which one between services?**

**Answer**: Authorization Code with PKCE if a user is present, and Client Credentials between services. Implicit and Password are no longer recommended.

### Category D: Testing (8 Questions)

---

**Q31 🟢: What is the difference between `@Mock` and `@MockBean`?**

**Answer**: `@Mock` creates a Mockito object for a plain unit test. `@MockBean` replaces a bean in the Spring context. Since Boot 3.4, its successor is `@MockitoBean`.

---

**Q32 🟡: What is the difference between `@WebMvcTest`, `@DataJpaTest` and `@SpringBootTest`?**

**Answer**: `@WebMvcTest` starts only the web layer, with mocked services. `@DataJpaTest` starts only JPA and rolls back after each test. `@SpringBootTest` starts everything. I use the smallest one that can answer my question.

---

**Q33 🟡: What is the difference between `@Mock` and `@Spy`? Why `doReturn`?**

**Answer**: A mock is empty, a spy wraps a real object. With a spy, `when(spy.f())` calls the real method during the preparation. `doReturn(x).when(spy).f()` does not.

---

**Q34 🟢: How do you test that a method throws an exception?**

**Answer**: With `assertThrows(X.class, () -> …)`. It returns the exception, so I can also check its message.

---

**Q35 🟢: What is the difference between `@BeforeEach` and `@BeforeAll`?**

**Answer**: `@BeforeEach` runs before every test method and prepares fresh data. `@BeforeAll` runs once for the class and must be static, unless the life cycle is `PER_CLASS`. It is for expensive things such as starting a container.

---

**Q36 🟡: H2 or a real database in tests?**

**Answer**: H2 is fast, but it differs in SQL dialect, locking and types. I use Testcontainers with the same database as in production, at least for repositories with native queries.

---

**Q37 🟡: What is an `ArgumentCaptor`?**

**Answer**: It catches the argument that was passed to a mock, so that I can check it in detail, for example an object that my method created itself.

---

**Q38 🔴: Your test suite takes 15 minutes. What do you do?**

**Answer**: I look at how often the Spring context starts. Different `@MockBean` combinations and `@DirtiesContext` prevent reuse. I convert logic tests to plain unit tests, use slices, share one base class for integration tests, reuse the database container, and then run tests in parallel.

### Category E: Caching, Jobs, Logging (7 Questions)

---

**Q39 🟢: What is the difference between `@Cacheable` and `@CachePut`?**

**Answer**: `@Cacheable` skips the method if the value is stored. `@CachePut` always runs the method and stores the result, which is right for updates.

---

**Q40 🟡: What is the difference between `fixedRate` and `fixedDelay`?**

**Answer**: `fixedRate` measures from start to start, `fixedDelay` from the end to the next start. If the duration varies and runs must have a pause, I take `fixedDelay`.

---

**Q41 🔴: Your scheduled job runs on three servers. How do you prevent it from running three times?**

**Answer**: With a lock that all servers share, for example ShedLock with a database table, or Quartz as a cluster, or a job outside the application such as a Kubernetes CronJob. The job should be idempotent in any case.

---

**Q42 🟡: When does `@Async` not work?**

**Answer**: If `@EnableAsync` is missing, if the method is called through `this`, if it is private, or if the object is not a bean. It also has no transaction and no security context of the caller.

---

**Q43 🔴: You have several servers with a local cache. What is the problem?**

**Answer**: After a change on one server, the others still return the old value until it expires. Solutions: a shared cache such as Redis, a message that tells all servers to evict the entry, or a short lifetime if old values are acceptable.

---

**Q44 🟢: What is SLF4J, and why use placeholders?**

**Answer**: A facade for logging frameworks; Logback is the default implementation in Boot. With `log.debug("x {}", value)`, the text is built only if the level is active. It is also easier to read than `+`.

---

**Q45 🟡: What is the MDC?**

**Answer**: A map per thread in SLF4J. I put a request ID into it in a filter, and the log pattern prints it on each line. I must clear it at the end, because threads are reused.

### Category F: Predict the Output (10 Questions)

---

**Q46 🟡: Predict the output — a cache and `this`:**
```java
@Configuration @EnableCaching class C1 {}
@Service class Price {
    int calls = 0;
    @Cacheable("p") public int price(int id) { return ++calls; }
    public int twice(int id) { return price(id) + price(id); }
}
@Component class Demo implements CommandLineRunner {
    @Autowired Price p;
    public void run(String... a) { System.out.println(p.price(1) + " " + p.price(1) + " " + p.twice(1) + " " + p.price(1)); }
}
```
**Answer**:
```
1 1 5 1
```

The first two calls come through the proxy: 1, and then 1 from the cache. `twice` calls `this.price`, so the method runs twice: 2 + 3 = 5. The last call finds the old 1 in the cache.

---

**Q47 🔴: Predict the output — a mock without `when`:**
```java
interface Repo { int count(); String name(); List<String> all(); Optional<String> one(); Integer boxed(); boolean ok(); }
Repo r = mock(Repo.class);
System.out.println(r.count() + " " + r.name() + " " + r.all() + " " + r.one() + " " + r.boxed() + " " + r.ok());
```
**Answer**:
```
0 null [] Optional.empty 0 false
```

Wrapper types return 0 and not `null`. Collections and `Optional` are empty. Only other objects, such as `String`, are `null`.

---

**Q48 🟡: Predict the output — several return values:**
```java
Supplier<Integer> s = mock();
when(s.get()).thenReturn(1, 2);
System.out.println(s.get() + " " + s.get() + " " + s.get());
```
**Answer**:
```
1 2 2
```

After the last value, Mockito repeats it.

---

**Q49 🔴: Predict the output — which status?**
```java
@Configuration class Cfg {
    @Bean SecurityFilterChain api(HttpSecurity http) throws Exception {
        return http.authorizeHttpRequests(a -> a.requestMatchers("/open").permitAll().anyRequest().authenticated()).httpBasic(Customizer.withDefaults()).build();
    }
}
@RestController class Pages { @GetMapping("/open") String o() { return "open"; } }
```
**Answer**:
```http
GET /open
→ 200 OK   text/plain;charset=UTF-8
open

# valid page, wrong password
GET /open
Authorization: Basic bWVlcmE6d3Jvbmc=
→ 401 Unauthorized

# unknown page
GET /nothing-here
→ 401 Unauthorized
```

`permitAll` does not mean "no security". The filters still run, so a wrong password is rejected even on an open page. And an unknown URL gives 401 and not 404, because the rules are checked first.

---

**Q50 🟡: Predict the output — authorities:**
```java
var user = User.withUsername("x").password("p").roles("ADMIN").authorities("report:read").build();
System.out.println(user.getAuthorities());
```
**Answer**:
```
[report:read]
```

`authorities(…)` **replaces** what `roles(…)` has set. Use only one of them.

---

**Q51 🔴: Predict the output — the matcher:**
```java
interface Mail { boolean send(String to, String text); }
Mail m = mock(Mail.class);
when(m.send(anyString(), anyString())).thenReturn(true);
System.out.println(m.send("a", "b") + " " + m.send("a", null));
```
**Answer**:
```
true false
```

`anyString()` does not match `null`. `any()` does.

---

**Q52 🟡: Predict the output — BCrypt:**
```java
var e = new BCryptPasswordEncoder(4);
String h = e.encode("pw");
System.out.println(e.encode("pw").equals(h) + " " + e.matches("pw", h) + " " + e.matches(h, h));
```
**Answer**:
```
false true false
```

A new salt gives a new hash. `matches` expects the raw password first. The hash itself is not the password.

---

**Q53 🔴: Predict the output — an async exception:**
```java
@Configuration @EnableAsync class C2 {}
@Service class W {
    @Async public CompletableFuture<String> work() { if (true) throw new IllegalStateException("boom"); return null; }
}
@Component class Demo implements CommandLineRunner {
    @Autowired W w;
    public void run(String... a) {
        var f = w.work();
        System.out.println("started");
        try { f.join(); } catch (CompletionException e) { System.out.println(e.getCause().getMessage()); }
    }
}
```
**Answer**:
```
started
boom
```

The exception travels inside the `CompletableFuture`. If nobody calls `join` or `exceptionally`, nobody sees it.

---

**Q54 🟡: Predict the output — cron:**
```java
var friday = LocalDateTime.of(2024, 3, 15, 18, 0);
System.out.println(CronExpression.parse("0 0 18 * * MON-FRI").next(friday));
```
**Answer**:
```
2024-03-18T18:00
```

`next` is strictly **after** the given time. The next working day is Monday, March 18.

---

**Q55 🔴: Predict the output — the JUnit life cycle:**
```java
class CounterTest {
    int n = 0;
    @Test void a() { n++; assertEquals(1, n); }
    @Test void b() { n++; assertEquals(1, n); }
    @Test void c() { n++; assertEquals(1, n); }
}
```
**Answer**:
```
CounterTest
  ✔ a()
  ✔ b()
  ✔ c()
3 passed, 0 failed
```

Each test method gets its own instance of the class, so `n` always starts with 0.

---

> [!TIP]
> **Day 16 Completion Checklist** ✅
> - [ ] Can name resources well and choose the right method and status code
> - [ ] Can explain idempotency and idempotency keys
> - [ ] Know four ways of versioning and when a new version is needed
> - [ ] Know what OpenAPI, Swagger UI and springdoc are
> - [ ] Can explain authentication vs authorization, 401 vs 403
> - [ ] Can draw the security filter chain
> - [ ] Can write a `SecurityFilterChain` for Security 6
> - [ ] Know why BCrypt, and what salt and cost mean
> - [ ] Can use `@PreAuthorize` with roles, parameters and an own bean
> - [ ] Can explain IDOR and how to prevent it
> - [ ] Can explain CORS and CSRF, and when CSRF protection can be off
> - [ ] Can explain the parts of a JWT and write the filter
> - [ ] Know refresh tokens and rotation
> - [ ] Can explain Authorization Code + PKCE and Client Credentials
> - [ ] Know the JUnit 5 annotations and write parameterized tests
> - [ ] Can use `when`, `verify`, `ArgumentCaptor`, `@Spy`, `doReturn`
> - [ ] Can choose between unit test, `@WebMvcTest`, `@DataJpaTest`, `@SpringBootTest`
> - [ ] Can use the caching annotations and name their pitfalls
> - [ ] Know `fixedRate` vs `fixedDelay`, cron with six fields, and `@Async`
> - [ ] Can explain log levels and the MDC
> - [ ] Can predict the output for every question in Category F

---

**Tomorrow (Day 17)**: Microservices Part 1 — monolith vs microservices, API gateway, service discovery and configuration, circuit breaker and the other resilience patterns, load balancing, the 12-factor app, HTTP clients, and Maven 🚀
