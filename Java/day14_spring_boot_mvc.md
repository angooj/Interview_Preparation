# 📘 Day 14 — Spring Boot & Spring MVC: Auto-Configuration, REST Controllers, Validation & Error Handling

**Duration**: ~5 hours
**Goal**: Explain what Spring Boot does behind `@SpringBootApplication`, follow one HTTP request through Spring MVC from the first filter to the JSON response, and build a REST API with validation and clean error responses.

---

## 📑 Table of Contents

1. [Why Spring Boot](#1-why-spring-boot)
   - 1.1 Before and After · 1.2 Starters · 1.3 Boot 2, 3 and 4 · 1.4 What Changes With Boot 4
2. [How Auto-Configuration Works](#2-how-auto-configuration-works)
   - 2.1 `@SpringBootApplication` · 2.2 The Mechanism · 2.3 The Conditions
   - 2.4 Write Your Own · 2.5 See What Was Configured · 2.6 What `run()` Does
3. [Configuration](#3-configuration)
   - 3.1 Properties vs YAML · 3.2 Which Value Wins · 3.3 Profiles
   - 3.4 `@ConfigurationProperties` · 3.5 Secrets
4. [Running and Operating](#4-running-and-operating)
   - 4.1 Embedded Server and the Executable JAR · 4.2 Actuator · 4.3 DevTools
5. [Spring MVC Architecture](#5-spring-mvc-architecture)
   - 5.1 The Journey of a Request · 5.2 The Parts · 5.3 Content Negotiation · 5.4 `@EnableWebMvc` · 5.5 Long Requests
6. [Handling Requests](#6-handling-requests)
   - 6.1 Mappings · 6.2 Path Variables and Parameters · 6.3 The Body
   - 6.4 Headers, Cookies, Forms and Files · 6.5 Converting Values · 6.6 Many Filters
7. [Building Responses](#7-building-responses)
   - 7.1 `ResponseEntity` · 7.2 Status Codes · 7.3 Shaping the JSON · 7.4 Caching With `ETag`
8. [Validation](#8-validation)
   - 8.1 The Constraints · 8.2 `@Valid` in Action · 8.3 Nested Objects and Lists
   - 8.4 Custom Constraint · 8.5 Groups · 8.6 Validating Parameters and Services · 8.7 `BindingResult`
9. [Exception Handling](#9-exception-handling)
   - 9.1 Without Any Handling · 9.2 `@ExceptionHandler` and `@RestControllerAdvice`
   - 9.3 Problem Details · 9.4 `ResponseEntityExceptionHandler` · 9.5 `@ResponseStatus` and `ResponseStatusException` · 9.6 Which Handler Wins · 9.7 Errors in a Filter
10. [Filters, Interceptors and AOP](#10-filters-interceptors-and-aop)
    - 10.1 The Order · 10.2 Comparison · 10.3 A Correlation-ID Filter · 10.4 An Interceptor · 10.5 CORS
11. [Workshop: The Patient E-Chart API](#11-workshop-the-patient-e-chart-api)
12. [Practice — Solved](#12-practice--solved)
13. [Common Mistakes & Anti-Patterns (10)](#13-common-mistakes--anti-patterns)
14. [Interview Questions & Answers (60+)](#14-interview-questions--answers)

> [!NOTE]
> The examples were run with **Spring Boot 3.3 on Java 21**, and the HTTP responses are real. In the transcripts, `→` starts the response. Host, port and timestamps were made neutral. Imports are left out.

---

## 1. Why Spring Boot

### 1.1 Before and After

**A web application with plain Spring Framework** needed all of this before the first business class:

```
 1. Find versions of ~20 libraries that work together
 2. web.xml or a WebApplicationInitializer to register the DispatcherServlet
 3. Beans for: message converters, view resolver, data source, entity manager,
    transaction manager, validator, logging …
 4. Install a Tomcat, build a WAR, copy it into webapps/
```

**With Spring Boot**, a complete web application is one file:

```java
@SpringBootApplication
@RestController
class HospitalApplication {
    public static void main(String[] args) { SpringApplication.run(HospitalApplication.class, args); }

    @GetMapping("/hello")
    Map<String, String> hello() { return Map.of("message", "Hospital API is running"); }
}
```
**Requests and responses**:
```http
GET /hello
→ 200 OK   application/json
{"message":"Hospital API is running"}
```

Boot contributes four things:

| Part | What it does |
|---|---|
| **Starters** | One dependency brings a matching set of libraries |
| **Auto-configuration** | Creates the usual beans if you have not created them yourself |
| **Embedded server** | Tomcat runs **inside** your application; you start a JAR |
| **Production features** | Actuator: health, metrics, configuration |

The principle is **convention over configuration**: sensible defaults, and you configure only what differs.

### 1.2 Starters

A starter is an almost empty JAR whose `pom.xml` lists dependencies that belong together.

```
spring-boot-starter-web
 ├── spring-boot-starter              → core, auto-configuration, logging (Logback), YAML
 ├── spring-boot-starter-json         → Jackson, with java.time support
 ├── spring-boot-starter-tomcat       → embedded Tomcat
 ├── spring-web                       → HTTP basics, RestClient
 └── spring-webmvc                    → DispatcherServlet, @RestController
```

| Starter | You get |
|---|---|
| `-web` | REST APIs and MVC on Tomcat |
| `-data-jpa` | Spring Data JPA, Hibernate, HikariCP |
| `-security` | Spring Security: everything is locked by default |
| `-validation` | Hibernate Validator. **Not part of `-web` since Boot 2.3** |
| `-test` | JUnit 5, Mockito, AssertJ, MockMvc |
| `-actuator` | Health and metrics endpoints |
| `-aop`, `-cache`, `-mail` | As the names say |

**Where do the versions come from?** The parent POM (`spring-boot-starter-parent`) imports a list of tested versions, the *bill of materials*. So you write dependencies **without** a version:

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.3.4</version>
</parent>

<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>   <!-- no <version>: the parent knows it -->
    </dependency>
</dependencies>
```

**Replacing a part**, for example Undertow instead of Tomcat: exclude `spring-boot-starter-tomcat` and add `spring-boot-starter-undertow`. The auto-configuration notices what is on the classpath.

### 1.3 Boot 2, 3 and 4

| | Boot 2.7 | Boot 3.x | Boot 4.0 |
|---|---|---|---|
| Spring Framework | 5.3 | 6.x | 7.0 |
| Java | 8+ | **17+** | 17+ |
| Packages | `javax.*` | **`jakarta.*`** | `jakarta.*` |
| Security | `WebSecurityConfigurerAdapter` (deprecated) | `SecurityFilterChain` bean only | Same |
| Tracing | Spring Cloud Sleuth | Micrometer Tracing | Same |
| Error format | Own | Also `ProblemDetail` | Same |
| Auto-config list | `spring.factories` or the new file | `AutoConfiguration.imports` only | Same |

**How would you migrate from Boot 2 to 3?** First go to 2.7 and remove everything that is deprecated. Move to Java 17. Then change to Boot 3, replace `javax.*` with `jakarta.*` (the tool OpenRewrite can do it), rewrite the security configuration, and check every third-party library for a Jakarta version. `spring-boot-properties-migrator` reports renamed properties.

`javax.sql` and `javax.crypto` do **not** change. They belong to the JDK and not to Jakarta EE.

### 1.4 What Changes With Boot 4

Boot 4 was not run here. You should know the direction and be able to say what makes the move expensive:

| Topic | Change | Consequence for a project |
|---|---|---|
| Base | Spring Framework 7, Jakarta EE 11, Servlet 6.1; Java 17 is still the minimum | Check the application server and libraries |
| JSON | **Jackson 3**: packages move from `com.fasterxml.jackson` to `tools.jackson` (the annotations stay) | Own serializers and `ObjectMapper` configurations must be adapted |
| Tests | `@MockBean` and `@SpyBean` are **removed** | Use `@MockitoBean` and `@MockitoSpyBean` (available since 3.4) |
| Server | No support for Undertow | Tomcat or Jetty |
| Structure | The large auto-configuration JAR is divided into smaller modules | Sometimes an additional starter is needed |
| Web | Built-in support for API versions, for example `@GetMapping(path = "/patients", version = "1.1")` | Own solutions with paths or headers can become unnecessary |
| Old things | Everything that was deprecated in Boot 3 is gone | First remove all warnings in 3.5 |

> **Interviewer**: Your project is on Boot 3.3. How do you get to 4?
>
> **You**: In two steps. First to the latest 3.x version, and there I remove every deprecation warning. That is possible in small pieces and can be released each time. Only then the jump to 4. I expect the most work with Jackson and with libraries that do not support Framework 7 yet. The tests tell me whether the JSON still looks the same.

---

## 2. How Auto-Configuration Works

### 2.1 `@SpringBootApplication`

It is a composed annotation:

```java
@SpringBootConfiguration        // = @Configuration: this class can contain @Bean methods
@EnableAutoConfiguration        // = switch on auto-configuration
@ComponentScan                  // = scan this package and everything below
@interface LooksLikeSpringBootApplication {}
```

| Part | Without it |
|---|---|
| `@SpringBootConfiguration` | `@Bean` methods in the main class are not in full mode, and tests cannot find the application |
| `@EnableAutoConfiguration` | No Tomcat, no Jackson, no DataSource beans |
| `@ComponentScan` | Your own `@Service` classes are not found |

### 2.2 The Mechanism

```
 @EnableAutoConfiguration
      │  imports AutoConfigurationImportSelector
      ▼
 reads   META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
         from every JAR on the classpath        ← a plain text list of class names
      │
      ▼
 ~150 candidates:  WebMvcAutoConfiguration, DataSourceAutoConfiguration, JacksonAutoConfiguration …
      │
      ▼
 check the CONDITIONS of each one
      │      "Is Tomcat on the classpath?"  "Has the user already defined an ObjectMapper?"
      ▼
 the ones that pass become normal @Configuration classes
```

> Auto-configuration is **not magic and not code generation**. It is a list of ordinary `@Configuration` classes, protected by conditions, that are read **after** your own beans.

"After your own beans" is the important part. That is why your bean always wins.

You can read the list yourself:

```java
var list = org.springframework.boot.context.annotation.ImportCandidates.load(AutoConfiguration.class, null).getCandidates();
System.out.println(list.size() + " candidates in this version, for example:");
list.stream().filter(s -> s.matches(".*(WebMvcAuto|DispatcherServletAuto|JacksonAuto|DataSourceAuto).*")).forEach(System.out::println);
```
**Output**:
```
152 candidates in this version, for example:
org.springframework.boot.autoconfigure.graphql.servlet.GraphQlWebMvcAutoConfiguration
org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration
org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration
org.springframework.boot.autoconfigure.jdbc.JndiDataSourceAutoConfiguration
org.springframework.boot.autoconfigure.jdbc.XADataSourceAutoConfiguration
org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration
org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration
```

> [!NOTE]
> Older material says that the list is in `META-INF/spring.factories`. That was true until Boot 2.6. Version 2.7 introduced the new file, and Boot 3 no longer reads auto-configurations from `spring.factories`. Mentioning this shows that your knowledge is up to date.

### 2.3 The Conditions

| Annotation | True when |
|---|---|
| `@ConditionalOnClass` | A class is on the classpath: "Is the library there?" |
| `@ConditionalOnMissingClass` | …it is not |
| `@ConditionalOnBean` | A bean of this type exists |
| **`@ConditionalOnMissingBean`** | It does not exist: "The user has not made one" |
| `@ConditionalOnProperty` | A property has a certain value |
| `@ConditionalOnWebApplication` | It is a web application |
| `@ConditionalOnResource` | A file exists |
| `@ConditionalOnExpression` | A SpEL expression is true |
| `@ConditionalOnJava` | A certain Java version is running |

Here is a shortened version of what Boot does for JSON:

```java
@AutoConfiguration
@ConditionalOnClass(ObjectMapper.class)                 // only if Jackson is there
class SimplifiedJacksonAutoConfiguration {
    @Bean
    @ConditionalOnMissingBean                           // only if you have none
    ObjectMapper objectMapper() { return new ObjectMapper().findAndRegisterModules(); }
}
```

### 2.4 Write Your Own

Suppose that every service in the company should have the same audit client. A shared library with an auto-configuration gives it to all of them:

```java
class AuditClient { final String target; AuditClient(String target) { this.target = target; } }

@AutoConfiguration
@ConditionalOnProperty(prefix = "audit", name = "enabled", havingValue = "true", matchIfMissing = true)
class AuditAutoConfiguration {
    @Bean @ConditionalOnMissingBean
    AuditClient auditClient(@Value("${audit.target:console}") String target) { return new AuditClient(target); }
}

@Configuration class MyOwn { @Bean AuditClient mine() { return new AuditClient("my own bean"); } }

var runner = new org.springframework.boot.test.context.runner.ApplicationContextRunner()       // a tool for testing this
        .withConfiguration(AutoConfigurations.of(AuditAutoConfiguration.class));

runner.run(c -> System.out.println("default:        " + c.getBean(AuditClient.class).target));
runner.withPropertyValues("audit.target=kafka").run(c -> System.out.println("property:       " + c.getBean(AuditClient.class).target));
runner.withUserConfiguration(MyOwn.class).run(c -> System.out.println("own bean wins:  " + c.getBean(AuditClient.class).target));
runner.withPropertyValues("audit.enabled=false").run(c -> System.out.println("switched off:   " + c.getBeansOfType(AuditClient.class).size() + " beans"));
```
**Output**:
```
default:        console
property:       kafka
own bean wins:  my own bean
switched off:   0 beans
```

To ship it, add the class name as one line to the file `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` in the library. Do not put such a class where component scanning finds it, because then it would be read too early and `@ConditionalOnMissingBean` could not be trusted.

By convention, your own starter is called `audit-spring-boot-starter`. Names that begin with `spring-boot-` are reserved for the Spring team.

### 2.5 See What Was Configured

| Question | How to find out |
|---|---|
| Why was something configured, or not? | Start with `--debug`: Boot prints the **conditions evaluation report** |
| In a running application | Actuator: `/actuator/conditions` and `/actuator/beans` |
| How do I switch one off? | `@SpringBootApplication(exclude = DataSourceAutoConfiguration.class)` or `spring.autoconfigure.exclude=…` |

```
============================
CONDITIONS EVALUATION REPORT          (shape of the output of --debug, shortened)
============================
Positive matches:
   DispatcherServletAutoConfiguration matched:
      - @ConditionalOnClass found required class 'org.springframework.web.servlet.DispatcherServlet'
Negative matches:
   MongoAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'com.mongodb.client.MongoClient'
```

The famous startup error **"Failed to configure a DataSource: 'url' attribute is not specified"** is also explained by this mechanism. The JPA starter is on the classpath, so `DataSourceAutoConfiguration` applies, but there is no URL. Set `spring.datasource.url`, or remove the starter if you do not need a database.

### 2.6 What `run()` Does

```
SpringApplication.run(App.class, args)
  1. create the Environment      read properties, profiles, arguments
  2. print the banner
  3. create the ApplicationContext    web → AnnotationConfigServletWebServerApplicationContext
  4. load bean definitions       your scan first, then auto-configuration
  5. refresh()                   create beans; Tomcat is started here
  6. call ApplicationRunner and CommandLineRunner beans
  7. publish ApplicationReadyEvent
```

```java
@SpringBootApplication class App {
    @Bean CommandLineRunner first()  { return raw -> System.out.println("CommandLineRunner: " + Arrays.toString(raw)); }
    @Bean ApplicationRunner second() { return a -> System.out.println("ApplicationRunner: options " + a.getOptionNames() + ", others " + a.getNonOptionArgs()); }
}
var ctx = SpringApplication.run(App.class, "--ward=ICU", "import.csv");
System.out.println(ctx.getClass().getSimpleName());
System.out.println("ward = " + ctx.getEnvironment().getProperty("ward"));
```
**Output**:
```
ApplicationRunner: options [ward], others [import.csv]
CommandLineRunner: [--ward=ICU, import.csv]
AnnotationConfigServletWebServerApplicationContext
ward = ICU
```

`CommandLineRunner` gets the raw strings. `ApplicationRunner` gets them parsed. Every `--name=value` also becomes a property.

---

## 3. Configuration

### 3.1 Properties vs YAML

```properties
# application.properties
server.port=8081
spring.datasource.url=jdbc:sqlserver://localhost:1433;databaseName=hospital
hospital.wards[0]=ICU
hospital.wards[1]=OPD
```

```yaml
# application.yml: the same content
server:
  port: 8081
spring:
  datasource:
    url: jdbc:sqlserver://localhost:1433;databaseName=hospital
hospital:
  wards: [ICU, OPD]
```

| | `.properties` | `.yml` |
|---|---|---|
| Structure | Flat, prefixes repeat | Nested, shorter |
| Lists and maps | Awkward | Natural |
| Risk | Few | Indentation; `no`, `on`, `08:30` may be read as another type, so quote them |
| `@PropertySource` | ✅ | ❌ Not supported |
| Both present in the same place | `.properties` wins | |

### 3.2 Which Value Wins

Properties can come from many places. **The outside beats the inside**, so that operations can change a value without building the application again. From strongest to weakest:

```
 1. Command line                 --server.port=9000
 2. Java system properties       -Dserver.port=9000
 3. Environment variables        SERVER_PORT=9000
 4. Files OUTSIDE the JAR        ./config/application.yml, ./application.yml
 5. Files INSIDE the JAR         classpath:application.yml
 6. @PropertySource
 7. Defaults in code             SpringApplication.setDefaultProperties
```

At 4 and 5, a **profile-specific** file (`application-prod.yml`) beats the general one.

```properties
ward.a=file
ward.b=file
ward.c=file
```

```java
@SpringBootApplication class App {}

System.setProperty("ward.b", "system property");
System.setProperty("ward.c", "system property");
var app = new SpringApplication(App.class);
app.setDefaultProperties(Map.of("ward.a", "default", "ward.b", "default", "ward.c", "default", "ward.d", "default"));
var env = app.run("--ward.c=command line").getEnvironment();
for (String k : List.of("ward.a", "ward.b", "ward.c", "ward.d")) System.out.println(k + " = " + env.getProperty(k));
```
**Output**:
```
ward.a = file
ward.b = system property
ward.c = command line
ward.d = default
```

### 3.3 Profiles

```yaml
hospital:
  name: City Hospital
  sign-url: http://localhost:9999
---
spring:
  config:
    activate:
      on-profile: prod
hospital:
  sign-url: https://sign.example.com
```

```java
@SpringBootApplication class App {}
for (String[] a : new String[][]{{}, {"--spring.profiles.active=prod"}}) {
    var env = SpringApplication.run(App.class, a).getEnvironment();
    System.out.println(Arrays.toString(env.getActiveProfiles()) + " " + env.getProperty("hospital.name") + " | " + env.getProperty("hospital.sign-url"));
}
```
**Output**:
```
[] City Hospital | http://localhost:9999
[prod] City Hospital | https://sign.example.com
```

A profile **adds** to the general configuration and overrides single values. It does not replace the whole file. You can use separate files, `application-dev.yml` and `application-prod.yml`, or sections separated by `---` as above.

**Profile groups** combine several: `spring.profiles.group.prod=proddb,prodmq`.

> [!WARNING]
> Do not write `spring.profiles.active=dev` in the `application.yml` that is packaged with the application. Sooner or later somebody deploys it and forgets to override it. Set the profile from outside, in the environment.

### 3.4 `@ConfigurationProperties`

For more than two related values, bind them to one typed object:

```yaml
hospital:
  name: City Hospital
  max-beds: 120
  sign:
    url: https://sign.example.com
    timeout: 5s
  wards:
    - ICU
    - OPD
  phone-extensions:
    icu: 201
    opd: 305
```

```java
@ConfigurationProperties(prefix = "hospital")
@Validated
record HospitalProperties(
        @NotBlank String name,
        @Min(1) int maxBeds,                               // max-beds → maxBeds: "relaxed binding"
        @Valid Sign sign,
        @DefaultValue("GENERAL") List<String> wards,
        Map<String, Integer> phoneExtensions) {
    record Sign(@NotNull URI url, @DefaultValue("10s") Duration timeout) {}      // "5s" → Duration
}

@SpringBootApplication
@ConfigurationPropertiesScan                               // or @EnableConfigurationProperties(HospitalProperties.class)
class App {}

System.out.println(SpringApplication.run(App.class).getBean(HospitalProperties.class));
```
**Output**:
```
HospitalProperties[name=City Hospital, maxBeds=120, sign=Sign[url=https://sign.example.com, timeout=PT5S], wards=[ICU, OPD], phoneExtensions={icu=201, opd=305}]
```

**Now with an invalid value:**

```java
@ConfigurationProperties(prefix = "hospital") @Validated
record HospitalProperties(@NotBlank String name, @Min(1) int maxBeds) {}
@SpringBootApplication @ConfigurationPropertiesScan class App {}

try { SpringApplication.run(App.class, "--hospital.name=City", "--hospital.max-beds=0"); }
catch (Exception e) {
    Throwable t = e; while (t.getCause() != null) t = t.getCause();
    ((org.springframework.boot.context.properties.bind.validation.BindValidationException) t).getValidationErrors()
            .forEach(x -> System.out.println("does not start: " + ((FieldError) x).getField() + " " + x.getDefaultMessage()));
}
```
**Output**:
```
does not start: maxBeds must be greater than or equal to 1
```

The application refuses to start with a wrong configuration. That is much better than an error at the first request.

**Relaxed binding**: the property `hospital.max-beds` can be written in several forms.

| Form | Where it is used |
|---|---|
| `hospital.max-beds` | Recommended in `.yml` and `.properties` |
| `hospital.maxBeds` | Also accepted |
| `HOSPITAL_MAXBEDS` | Environment variables: dots become underscores, dashes are removed |

| | `@Value` | `@ConfigurationProperties` |
|---|---|---|
| Relaxed binding | Limited | ✅ |
| Validation at startup | ❌ | ✅ |
| Nested objects, lists, `Duration`, `DataSize` | Weak | ✅ |
| SpEL | ✅ | ❌ |
| Auto-completion in the IDE | ❌ | ✅ With the configuration processor |
| Use for | One single value | Groups of values |

### 3.5 Secrets

Passwords and API keys do not belong in Git, not even in a private repository, because the history keeps them forever.

```yaml
spring:
  datasource:
    username: ${DB_USER}
    password: ${DB_PASSWORD}          # comes from the environment, no default: fail if missing
```

In larger systems the values come from a secret store such as HashiCorp Vault, AWS Secrets Manager or Kubernetes Secrets. If a secret was committed by accident, deleting the line is not enough. The secret must be **changed**.

---

## 4. Running and Operating

### 4.1 Embedded Server and the Executable JAR

```
app.jar  (built by spring-boot-maven-plugin)
├── META-INF/MANIFEST.MF          Main-Class: …launch.JarLauncher,  Start-Class: com.hospital.App
├── org/springframework/boot/loader/   the launcher that can read JARs inside a JAR
└── BOOT-INF/
    ├── classes/                  your code and application.yml
    └── lib/                      all dependencies, including Tomcat
```

| | Executable JAR | Classic WAR |
|---|---|---|
| Server | Inside the application | Installed separately |
| Start | `java -jar app.jar` | Copy to the server |
| One server per application | ✅ | Usually shared |
| Fits containers and microservices | ✅ | Poorly |
| When to choose | Default | A company with an existing application server. Extend `SpringBootServletInitializer` |

**Useful settings:**

| Property | Default | Meaning |
|---|---|---|
| `server.port` | 8080 | `0` picks a free port, useful in tests |
| `server.servlet.context-path` | empty | `/api` puts a prefix before everything |
| `server.tomcat.threads.max` | 200 | Requests handled at the same time |
| `server.shutdown` | `graceful` from Boot 3.4, before that `immediate` | Finish running requests before stopping |
| `spring.threads.virtual.enabled` | `false` | Java 21: one virtual thread per request |

**"How many requests can your application handle at the same time?"** With the defaults, 200 threads work and further connections wait. But the database pool (HikariCP) has only **10** connections by default, so for requests that use the database the real limit is much lower. This answer shows that you think about the whole system.

### 4.2 Actuator

`spring-boot-starter-actuator` adds endpoints for operations:

| Endpoint | Shows |
|---|---|
| `/actuator/health` | `UP` or `DOWN`, also for database and disk |
| `/actuator/info` | Version, Git commit, if you configure it |
| `/actuator/metrics` | JVM, HTTP requests, connection pool |
| `/actuator/env`, `/beans`, `/conditions`, `/mappings` | Configuration details |
| `/actuator/loggers` | Read and **change** log levels at runtime |
| `/actuator/threaddump`, `/heapdump` | Diagnosis |

Over HTTP only `/health` is exposed by default. You choose the others:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
  endpoint:
    health:
      show-details: when-authorized
```

> [!WARNING]
> `include: "*"` on a public address is a known security hole. `/heapdump` contains everything in memory, including passwords and patient data, and `/env` shows the configuration. Expose only what you need, protect it with Spring Security, or put it on a separate internal port with `management.server.port`.

**A custom health indicator** (not run here, because the Actuator library was not available):

```java
@Component
public class SignatureServiceHealth implements HealthIndicator {          // shown under its bean name
    private final SignatureClient client;
    public SignatureServiceHealth(SignatureClient client) { this.client = client; }

    @Override public Health health() {
        try {
            client.ping();                                                // with a short timeout!
            return Health.up().withDetail("provider", "reachable").build();
        } catch (Exception e) {
            return Health.down().withDetail("reason", e.getClass().getSimpleName()).build();
        }
    }
}
```

Think about what "DOWN" causes. If Kubernetes uses this endpoint as a **liveness** probe, a failing partner service would restart your healthy application in a loop. External systems belong at most in **readiness** (Day 18).

### 4.3 DevTools

`spring-boot-devtools` is for development only:

- **Automatic restart** when a class changes. It is fast because two class loaders are used: one for the libraries, which stays, and one for your classes, which is replaced.
- **LiveReload** for the browser.
- Template caches are switched off.

It is disabled automatically when you start a packaged JAR. Declare it as `optional` (Maven) or `developmentOnly` (Gradle).

---

## 5. Spring MVC Architecture

### 5.1 The Journey of a Request

```
 Client
   │  GET /patients/7
   ▼
 ┌──────────────────────── Tomcat (servlet container) ─────────────────────────────┐
 │  Filter 1 → Filter 2 → …               (Spring Security is here)                 │
 │      │                                                                          │
 │      ▼                                                                          │
 │  ┌─────────────────────────── DispatcherServlet ──────────────────────────────┐ │
 │  │ 1. HandlerMapping:   which method handles GET /patients/7 ?                 │ │
 │  │ 2. HandlerInterceptor.preHandle()                                           │ │
 │  │ 3. HandlerAdapter:   resolve the arguments (@PathVariable, @RequestBody …)  │ │
 │  │ 4.        ★ your controller method ★  → service → repository                │ │
 │  │ 5a. REST:  HttpMessageConverter writes the object as JSON                   │ │
 │  │ 5b. pages: ViewResolver finds the template → View is rendered               │ │
 │  │ 6. HandlerInterceptor.postHandle() / afterCompletion()                      │ │
 │  │ ✗  exception? → HandlerExceptionResolver → @ExceptionHandler                │ │
 │  └────────────────────────────────────────────────────────────────────────────┘ │
 └─────────────────────────────────────────────────────────────────────────────────┘
   │  200 OK  {"id":7,…}
   ▼
 Client
```

`DispatcherServlet` is an example of the **Front Controller** pattern: one servlet receives every request and delegates the work.

### 5.2 The Parts

| Part | Task | Usual implementation |
|---|---|---|
| `HandlerMapping` | URL and method → handler | `RequestMappingHandlerMapping` |
| `HandlerAdapter` | Calls the handler | `RequestMappingHandlerAdapter` |
| `HandlerMethodArgumentResolver` | Fills one kind of parameter | One per annotation |
| `HttpMessageConverter` | Body ↔ Java object | `MappingJackson2HttpMessageConverter` |
| `ViewResolver` | View name → template | Thymeleaf, JSP |
| `HandlerExceptionResolver` | Exception → response | `ExceptionHandlerExceptionResolver` |

You can add your own parts. An argument resolver for the current user removes repeated code from every controller:

```java
@Target(ElementType.PARAMETER) @Retention(RetentionPolicy.RUNTIME) @interface CurrentUser {}

@Component class CurrentUserResolver implements org.springframework.web.method.support.HandlerMethodArgumentResolver {
    public boolean supportsParameter(MethodParameter p) { return p.hasParameterAnnotation(CurrentUser.class); }
    public Object resolveArgument(MethodParameter p, org.springframework.web.method.support.ModelAndViewContainer m,
                                  NativeWebRequest request, org.springframework.web.bind.support.WebDataBinderFactory f) {
        return Optional.ofNullable(request.getHeader("X-User")).orElse("anonymous");
    }
}
@Configuration class WebConfig implements WebMvcConfigurer {
    @Autowired CurrentUserResolver resolver;
    public void addArgumentResolvers(List<org.springframework.web.method.support.HandlerMethodArgumentResolver> r) { r.add(resolver); }
}
@RestController class MeController { @GetMapping("/me") String me(@CurrentUser String user) { return "you are " + user; } }
```
**Requests and responses**:
```http
GET /me
→ 200 OK   text/plain;charset=UTF-8
you are anonymous

GET /me
X-User: dr.rao
→ 200 OK   text/plain;charset=UTF-8
you are dr.rao
```

**`@Controller` vs `@RestController`:**

```java
@Controller class PageController {
    @GetMapping("/page") String page() { return "patients"; }                          // a VIEW NAME: patients.html
    @GetMapping("/data") @ResponseBody String data() { return "patients"; }            // the BODY
}
@RestController class ApiController {
    @GetMapping("/api") String api() { return "patients"; }                            // the BODY
}
```
**Requests and responses**:
```http
GET /data
→ 200 OK   text/plain;charset=UTF-8
patients

GET /api
→ 200 OK   text/plain;charset=UTF-8
patients

GET /page
→ 404 Not Found   application/json;charset=UTF-8
{"timestamp":"2024-03-15T10:00:00Z","status":404,"error":"Not Found","path":"/page"}
```

The last one fails in this demo: there is no template called `patients`, so the name is treated as a URL and nothing is found there. A forgotten `@RestController` is a typical reason for a surprising 404.

### 5.3 Content Negotiation

The client says what it **sends** (`Content-Type`) and what it **wants** (`Accept`). Spring looks for a converter that fits.

```java
record Bed(int no, String ward) {}

@RestController class BedController {
    @GetMapping(value = "/beds/1", produces = MediaType.APPLICATION_JSON_VALUE) Bed json() { return new Bed(1, "ICU"); }
    @GetMapping(value = "/beds/1", produces = "text/csv")                       String csv() { return "no,ward\n1,ICU\n"; }
    @PostMapping(value = "/beds", consumes = MediaType.APPLICATION_JSON_VALUE)  Bed add(@RequestBody Bed b) { return b; }
}
```
**Requests and responses**:
```http
GET /beds/1
Accept: application/json
→ 200 OK   application/json
{"no":1,"ward":"ICU"}

GET /beds/1
Accept: text/csv
→ 200 OK   text/csv;charset=UTF-8
no,ward
1,ICU

GET /beds/1
Accept: image/png
→ 406 Not Acceptable

POST /beds no=5
Content-Type: text/plain
→ 415 Unsupported Media Type   application/json
{"timestamp":"2024-03-15T10:00:00Z","status":415,"error":"Unsupported Media Type","path":"/beds"}
```

| Status | Meaning |
|---|---|
| **406** Not Acceptable | I cannot produce what you `Accept` |
| **415** Unsupported Media Type | I cannot read the `Content-Type` that you sent |

### 5.4 `@EnableWebMvc`

In plain Spring this annotation switches MVC on. **In Spring Boot, do not use it.** It tells Boot "I configure everything myself", and `WebMvcAutoConfiguration` steps back. You lose the JSON settings, static resources and more:

```java
record Visit(LocalDate day) {}
@RestController class VisitController { @GetMapping("/visit") Visit v() { return new Visit(LocalDate.of(2024, 3, 15)); } }
```

```java
@Configuration class Nothing {}
```
**Requests and responses**:
```http
GET /visit
→ 200 OK   application/json
{"day":"2024-03-15"}
```

```java
@Configuration @EnableWebMvc class TakesOver {}
```
**Requests and responses**:
```http
GET /visit
→ 200 OK   application/json
{"day":[2024,3,15]}
```

Same controller, different JSON for the date, because Boot's prepared `ObjectMapper` is no longer used. To **add** something to MVC, implement `WebMvcConfigurer` in a `@Configuration` class without `@EnableWebMvc`.

### 5.5 Long Requests: Asynchronous and Streaming

A controller can release the Tomcat thread while it waits for a result:

```java
@RestController class ReportController {
    @GetMapping("/report") CompletableFuture<String> report() {                    // or Callable<String>, DeferredResult<String>
        String tomcat = Thread.currentThread().getName().replaceAll("\\d+", "N");
        return CompletableFuture.supplyAsync(() -> "accepted by " + tomcat + ", finished by " + Thread.currentThread().getName().replaceAll("-\\d+$", ""));
    }
    @GetMapping("/big") ResponseEntity<StreamingResponseBody> big() {              // written piece by piece, constant memory
        return ResponseEntity.ok().contentType(MediaType.TEXT_PLAIN).body(out -> { for (int i = 1; i <= 3; i++) out.write(("row " + i + "\n").getBytes()); });
    }
    @GetMapping("/events") SseEmitter events() throws IOException {                // Server-Sent Events: the server pushes
        var e = new SseEmitter();
        e.send("bed 4 is free"); e.send("bed 7 is free"); e.complete();
        return e;
    }
}
```
**Requests and responses**:
```http
GET /report
→ 200 OK   text/plain;charset=UTF-8
accepted by http-nio-auto-N-exec-N, finished by ForkJoinPool.commonPool-worker

GET /big
→ 200 OK   text/plain
row 1
row 2
row 3

GET /events
→ 200 OK   text/event-stream
data:bed 4 is free

data:bed 7 is free
```

| Return type | Use for |
|---|---|
| `CompletableFuture`, `Callable` | Slow calls to other systems, without blocking a Tomcat thread |
| `StreamingResponseBody` | Large exports |
| `SseEmitter` | Live updates to the browser, one direction |
| WebSocket | Both directions, e.g. chat |

With virtual threads (Java 21), the first case is rarely necessary, because a blocked virtual thread costs almost nothing.

---

## 6. Handling Requests

### 6.1 Mappings

```java
@RestController
@RequestMapping("/api/patients")                                  // common prefix
class PatientController {
    @GetMapping                      String list()                    { return "all patients"; }
    @GetMapping("/{id}")             String one(@PathVariable long id){ return "patient " + id; }
    @GetMapping("/search")           String search()                  { return "search"; }       // more specific than /{id}
    @GetMapping(params = "ward")     String byWard(@RequestParam String ward) { return "patients in " + ward; }
    @PostMapping                     String create()                  { return "created"; }
    @PutMapping("/{id}")             String replace(@PathVariable long id) { return "replaced " + id; }
    @PatchMapping("/{id}")           String change(@PathVariable long id)  { return "changed " + id; }
    @DeleteMapping("/{id}")          String remove(@PathVariable long id)  { return "removed " + id; }
}
```
**Requests and responses**:
```http
GET /api/patients
→ 200 OK   text/plain;charset=UTF-8
all patients

GET /api/patients/search
→ 200 OK   text/plain;charset=UTF-8
search

GET /api/patients?ward=ICU
→ 200 OK   text/plain;charset=UTF-8
patients in ICU

PATCH /api/patients/7
→ 200 OK   text/plain;charset=UTF-8
changed 7

DELETE /api/patients
→ 405 Method Not Allowed   application/json
  allow: GET, POST
{"timestamp":"2024-03-15T10:00:00Z","status":405,"error":"Method Not Allowed","path":"/api/patients"}
```

- `@GetMapping("/x")` is short for `@RequestMapping(value = "/x", method = RequestMethod.GET)`.
- `@RequestMapping` **without** `method` accepts every HTTP method. Do not use it that way on methods.
- The path exists, but the method does not: **405**, and the `Allow` header lists what is possible.
- Two methods with the same mapping stop the application at startup with "Ambiguous mapping".

| Attribute | Example | Purpose |
|---|---|---|
| `path` / `value` | `"/{id:\\d+}"` | URL, may contain a regular expression |
| `params` | `"ward"`, `"!ward"`, `"mode=full"` | Request parameter must be there, missing or equal |
| `headers` | `"X-Version=2"` | Header must match |
| `consumes` | `"application/json"` | Checks `Content-Type` → 415 |
| `produces` | `"application/json"` | Checks `Accept` → 406 |

> [!NOTE]
> Since Spring 6, `/api/patients/` with a slash at the end no longer matches `/api/patients`. After an upgrade from Boot 2, old clients may suddenly get 404.

### 6.2 Path Variables and Parameters

```java
enum Severity { LOW, HIGH }

@RestController class SearchController {
    @GetMapping("/wards/{ward}/beds/{no}")
    String bed(@PathVariable String ward, @PathVariable("no") int bedNumber) { return ward + "#" + bedNumber; }

    @GetMapping("/search")
    String search(@RequestParam String name,                                      // required
                  @RequestParam(defaultValue = "0") int page,                     // optional with default
                  @RequestParam(required = false) Severity severity,              // optional, null if missing
                  @RequestParam Optional<LocalDate> since,                        // optional
                  @RequestParam(defaultValue = "") List<String> tag) {            // ?tag=a&tag=b or ?tag=a,b
        return name + " page=" + page + " severity=" + severity + " since=" + since.orElse(null) + " tags=" + tag;
    }
}
```
**Requests and responses**:
```http
GET /wards/ICU/beds/12
→ 200 OK   text/plain;charset=UTF-8
ICU#12

GET /search?name=ravi&severity=HIGH&since=2024-03-15&tag=a&tag=b
→ 200 OK   text/plain;charset=UTF-8
ravi page=0 severity=HIGH since=2024-03-15 tags=[a, b]

GET /search
→ 400 Bad Request   application/json
{"timestamp":"2024-03-15T10:00:00Z","status":400,"error":"Bad Request","path":"/search"}

GET /search?name=ravi&page=two
→ 400 Bad Request   application/json
{"timestamp":"2024-03-15T10:00:00Z","status":400,"error":"Bad Request","path":"/search"}
```

A missing parameter and a value of the wrong type both give **400**, without a line of your code.

| | `@PathVariable` | `@RequestParam` |
|---|---|---|
| Part of the URL | `/patients/7` | `?ward=ICU` |
| Use for | Identifying **one resource** | Filtering, sorting, paging |
| Optional | Rarely | Often |

`@RequestParam int page` with `required = false` fails, because `null` does not fit into an `int`. Use `Integer`, or give a default.

### 6.3 The Body

```java
record NewPatient(String name, LocalDate birthDate, List<String> allergies) {}

@RestController class IntakeController {
    @PostMapping("/patients")
    String create(@RequestBody NewPatient p) {
        return p.name() + " born " + p.birthDate() + " allergies " + p.allergies();
    }
}
```
**Requests and responses**:
```http
POST /patients {"name":"Asha","birthDate":"1990-05-17","allergies":["dust"],"unknown":"ignored"}
→ 200 OK   text/plain;charset=UTF-8
Asha born 1990-05-17 allergies [dust]

POST /patients {"name":"Asha"}
→ 200 OK   text/plain;charset=UTF-8
Asha born null allergies null

POST /patients {"name":"Asha","birthDate":"17.05.1990"}
→ 400 Bad Request   application/json
{"timestamp":"2024-03-15T10:00:00Z","status":400,"error":"Bad Request","path":"/patients"}

POST /patients {"name":
→ 400 Bad Request   application/json
{"timestamp":"2024-03-15T10:00:00Z","status":400,"error":"Bad Request","path":"/patients"}

POST /patients
→ 400 Bad Request   application/json
{"timestamp":"2024-03-15T10:00:00Z","status":400,"error":"Bad Request","path":"/patients"}
```

- `HttpMessageConverter` (Jackson) builds the object from the JSON.
- **Unknown** fields are ignored in Spring Boot. A plain `new ObjectMapper()` would throw an exception.
- **Missing** fields become `null`. Jackson does not validate; section 8 does.
- Unreadable JSON causes `HttpMessageNotReadableException` → 400.
- There can be only **one** `@RequestBody` per method, because the body is a stream that is read once.

### 6.4 Headers, Cookies, Forms and Files

```java
class LoginForm { private String user; private boolean remember;
    public String getUser() { return user; } public void setUser(String u) { user = u; }
    public boolean isRemember() { return remember; } public void setRemember(boolean r) { remember = r; } }

@RestController class MiscController {
    @GetMapping("/lang") String lang(@RequestHeader(name = "Accept-Language", defaultValue = "en") String lang,
                                     @RequestHeader HttpHeaders all) { return lang + " (" + (all.size() > 0) + ")"; }

    @GetMapping("/set")  ResponseEntity<String> set() {
        ResponseCookie c = ResponseCookie.from("theme", "dark").httpOnly(true).path("/").build();
        return ResponseEntity.ok().header(HttpHeaders.SET_COOKIE, c.toString()).body("cookie set");
    }
    @GetMapping("/get")  String get(@CookieValue(defaultValue = "light") String theme) { return theme; }

    @PostMapping("/login") String login(@ModelAttribute LoginForm f) { return f.getUser() + " remember=" + f.isRemember(); }

    @PostMapping("/upload") String upload(@RequestParam MultipartFile file) { return file.getOriginalFilename() + " " + file.getSize() + " bytes"; }
}
```
**Requests and responses**:
```http
GET /lang
Accept-Language: hi-IN
→ 200 OK   text/plain;charset=UTF-8
hi-IN (true)

GET /get
→ 200 OK   text/plain;charset=UTF-8
light

GET /set
→ 200 OK   text/plain;charset=UTF-8
  set-cookie: theme=dark; Path=/; HttpOnly
cookie set

GET /get
→ 200 OK   text/plain;charset=UTF-8
dark

POST /login user=asha&remember=true
Content-Type: application/x-www-form-urlencoded
→ 200 OK   text/plain;charset=UTF-8
asha remember=true

POST /upload file=@report.txt hello
Content-Type: multipart/form-data; boundary=XX
→ 200 OK   text/plain;charset=UTF-8
report.txt 5 bytes
```

| Annotation | Reads |
|---|---|
| `@RequestHeader` | One header, or all with `HttpHeaders` |
| `@CookieValue` | One cookie |
| `@ModelAttribute` | Form fields and query parameters → object, through setters or the constructor |
| `@RequestParam MultipartFile` | An uploaded file |
| `@RequestBody` | The whole body, usually JSON |

**`@ModelAttribute` vs `@RequestBody`**: the first binds name=value pairs, the second converts one document. A GET request with ten filter parameters is a good case for `@ModelAttribute` with a record.

For uploads, set limits: `spring.servlet.multipart.max-file-size` (default 1 MB) and `max-request-size` (default 10 MB). Never use the file name of the client as a path on your disk: `../../etc/passwd` is also a file name.

### 6.5 Converting Values

URL values are text. Spring converts them to numbers, enums, dates, UUIDs and so on. For your own types, write a `Converter`:

```java
record PatientId(String prefix, int number) {}

@Component class PatientIdConverter implements org.springframework.core.convert.converter.Converter<String, PatientId> {
    public PatientId convert(String s) {
        String[] p = s.split("-");
        if (p.length != 2) throw new IllegalArgumentException("format is XX-123");
        return new PatientId(p[0], Integer.parseInt(p[1]));
    }
}
@RestController class IdController {
    @GetMapping("/charts/{id}") String chart(@PathVariable PatientId id) { return id.toString(); }
}
```
**Requests and responses**:
```http
GET /charts/BLR-42
→ 200 OK   text/plain;charset=UTF-8
PatientId[prefix=BLR, number=42]

GET /charts/42
→ 400 Bad Request   application/json
{"timestamp":"2024-03-15T10:00:00Z","status":400,"error":"Bad Request","path":"/charts/42"}
```

Boot registers every `Converter` bean automatically.

### 6.6 Many Filters: One Object

Eight `@RequestParam`s in one method are hard to read. A record collects them, with validation and defaults:

```java
record PatientFilter(String ward, @Min(0) Integer minAge, @Pattern(regexp = "name|age") String sort) {
    PatientFilter { if (sort == null) sort = "name"; }                // default value
}
@RestController class FilterController {
    @GetMapping("/patients") String search(@Valid @ModelAttribute PatientFilter f) { return f.toString(); }
}
```
**Requests and responses**:
```http
GET /patients?ward=ICU&minAge=60
→ 200 OK   text/plain;charset=UTF-8
PatientFilter[ward=ICU, minAge=60, sort=name]

GET /patients?sort=password
→ 400 Bad Request   application/json
{"timestamp":"2024-03-15T10:00:00Z","status":400,"error":"Bad Request","path":"/patients"}
```

The second request shows why `sort` needs a list of allowed values. A free text that ends up in an `ORDER BY` is an SQL injection.

---

## 7. Building Responses

### 7.1 `ResponseEntity`

Returning an object gives status 200. When you need another status or headers, return a `ResponseEntity`:

```java
record Patient(Long id, String name) {}

@RestController @RequestMapping("/api/patients") class PatientController {
    private final Map<Long, Patient> db = new ConcurrentHashMap<>(Map.of(1L, new Patient(1L, "Ravi")));
    private final AtomicLong ids = new AtomicLong(1);

    @GetMapping("/{id}")
    ResponseEntity<Patient> one(@PathVariable Long id) {
        return ResponseEntity.of(Optional.ofNullable(db.get(id)));             // 200 with body, or 404
    }
    @PostMapping
    ResponseEntity<Patient> create(@RequestBody Patient in) {
        Patient saved = new Patient(ids.incrementAndGet(), in.name());
        db.put(saved.id(), saved);
        URI location = ServletUriComponentsBuilder.fromCurrentRequest().path("/{id}").buildAndExpand(saved.id()).toUri();
        return ResponseEntity.created(location).body(saved);                   // 201 + Location header
    }
    @DeleteMapping("/{id}")
    ResponseEntity<Void> delete(@PathVariable Long id) {
        db.remove(id);
        return ResponseEntity.noContent().build();                             // 204, no body
    }
    @GetMapping("/export")
    ResponseEntity<byte[]> export() {
        return ResponseEntity.ok()
                .header(HttpHeaders.CONTENT_DISPOSITION, "attachment; filename=\"patients.csv\"")
                .contentType(MediaType.parseMediaType("text/csv")).body("id,name\n1,Ravi\n".getBytes());
    }
}
```
**Requests and responses**:
```http
GET /api/patients/1
→ 200 OK   application/json
{"id":1,"name":"Ravi"}

GET /api/patients/9
→ 404 Not Found

POST /api/patients {"name":"Asha"}
→ 201 Created   application/json
  location: http://localhost:8080/api/patients/2
{"id":2,"name":"Asha"}

DELETE /api/patients/2
→ 204 No Content

GET /api/patients/export
→ 200 OK   text/csv
  content-disposition: attachment; filename="patients.csv"
id,name
1,Ravi
```

If the status is always the same, `@ResponseStatus(HttpStatus.CREATED)` on the method is shorter.

### 7.2 Status Codes

| Code | Name | Use it when |
|---|---|---|
| **200** | OK | Successful GET, PUT, PATCH with a body |
| **201** | Created | POST created something; add the `Location` header |
| **202** | Accepted | The work will be done later, asynchronously |
| **204** | No Content | Success without a body, e.g. DELETE |
| **301** / **302** | Moved Permanently / Found | Redirect |
| **304** | Not Modified | The cached copy of the client is still valid |
| **400** | Bad Request | Malformed or invalid input |
| **401** | Unauthorized | **Not logged in**, or an invalid token |
| **403** | Forbidden | Logged in, but **not allowed** |
| **404** | Not Found | The resource does not exist |
| **405** | Method Not Allowed | The path exists, this method does not |
| **406** / **415** | Not Acceptable / Unsupported Media Type | Section 5.3 |
| **409** | Conflict | Contradicts the current state: duplicate, already discharged, version conflict |
| **422** | Unprocessable Content | Readable, but breaks a business rule. Some teams use 400 for this |
| **429** | Too Many Requests | Rate limit reached |
| **500** | Internal Server Error | A bug on the server |
| **502 / 503 / 504** | Bad Gateway / Unavailable / Gateway Timeout | Problems behind or around your service |

**The rule behind it**: 4xx means that the **client** must change something, 5xx means that the **server** has a problem. Alerts watch 5xx, so a wrong code has consequences: a validation error reported as 500 wakes somebody up at night.

> [!TIP]
> **401 vs 403** is asked again and again. The name "Unauthorized" for 401 is misleading; it means *unauthenticated*. Remember: 401 = "Who are you?", 403 = "I know who you are, and the answer is no."

### 7.3 Shaping the JSON

```java
@JsonInclude(JsonInclude.Include.NON_NULL)                       // leave null fields out
record PatientView(
        @JsonProperty("patient_id") long id,                     // other name in JSON
        String name,
        @JsonFormat(pattern = "dd-MM-yyyy") LocalDate birthDate,
        @JsonIgnore String internalNote,                         // never written
        String phone,
        Gender gender) {
    @JsonProperty int nameLength() { return name.length(); }     // computed field
}
enum Gender { @JsonProperty("f") FEMALE, @JsonProperty("m") MALE }

@RestController class JsonController {
    @GetMapping("/view") PatientView v() { return new PatientView(7, "Asha", LocalDate.of(1990, 5, 17), "secret", null, Gender.FEMALE); }
}
```
**Requests and responses**:
```http
GET /view
→ 200 OK   application/json
{"name":"Asha","birthDate":"17-05-1990","gender":"f","nameLength":4,"patient_id":7}
```

| Setting | Effect |
|---|---|
| `spring.jackson.property-naming-strategy: SNAKE_CASE` | `birthDate` → `birth_date` everywhere |
| `spring.jackson.default-property-inclusion: non_null` | No `null` fields anywhere |
| `spring.jackson.deserialization.fail-on-unknown-properties: true` | Strict input |
| `@JsonProperty(access = WRITE_ONLY)` | Accepted as input, never shown: passwords |

**Why should a controller not return an entity?** This is one of the most frequent review comments, with four reasons:

1. **Security**: a new column such as `passwordHash` appears in the API automatically.
2. **Coupling**: renaming a database column breaks your clients.
3. **Lazy loading**: Jackson touches every relationship and causes extra queries, or a `LazyInitializationException`.
4. **Endless recursion** with bidirectional relationships: patient → admissions → patient → …

Use a **DTO** (a record is ideal) for input and another one for output. For the input this also prevents **mass assignment**: a client cannot set `role=ADMIN` if the request DTO has no such field.

### 7.4 Caching With `ETag`

An `ETag` is a fingerprint of the response. The client sends it back with the next request. If nothing has changed, the server answers **304** without a body.

```java
record WardInfo(String name, int beds) {}
@RestController class WardInfoController {
    @GetMapping("/ward-info") ResponseEntity<WardInfo> get(WebRequest request) {
        var info = new WardInfo("ICU", 12);
        String etag = "\"v" + info.hashCode() + "\"";                         // usually the version column of the row
        if (request.checkNotModified(etag)) return null;                      // Spring has already set 304
        return ResponseEntity.ok().cacheControl(CacheControl.maxAge(Duration.ofMinutes(1)).cachePrivate()).eTag(etag).body(info);
    }
}
```
**Requests and responses**:
```http
GET /ward-info
→ 200 OK   application/json
  cache-control: max-age=60, private
  etag: "v2241777"
{"name":"ICU","beds":12}

GET /ward-info
If-None-Match: "v2241777"
→ 304 Not Modified
```

| Header | Meaning |
|---|---|
| `Cache-Control: max-age=60` | The client may use its copy for 60 seconds without asking |
| `Cache-Control: no-store` | Never store it. **Right for patient data** on shared computers |
| `ETag` + `If-None-Match` | Ask whether the copy is still valid → 304 |
| `ETag` + `If-Match` on `PUT` | Change only if nobody else changed it → 412 Precondition Failed |

The last line is optimistic locking over HTTP. `ShallowEtagHeaderFilter` computes an ETag for every response automatically. It saves bandwidth, but not the work on the server.

---

## 8. Validation

`spring-boot-starter-validation` brings Hibernate Validator, the implementation of the standard *Jakarta Validation*.

### 8.1 The Constraints

| Constraint | `null` allowed? | Meaning |
|---|---|---|
| `@NotNull` | ❌ | Any value, also an empty text |
| `@NotEmpty` | ❌ | Text, collection, map or array with length > 0 |
| `@NotBlank` | ❌ | Text with at least one character that is not a space |
| `@Size(min, max)` | ✅ | Length or number of elements |
| `@Min`, `@Max`, `@Positive`, `@PositiveOrZero`, `@Negative` | ✅ | Numbers |
| `@DecimalMin("0.01")`, `@Digits(integer = 6, fraction = 2)` | ✅ | `BigDecimal` |
| `@Email`, `@Pattern(regexp)` | ✅ | Text format |
| `@Past`, `@PastOrPresent`, `@Future` | ✅ | Dates |
| `@AssertTrue` | ✅ | A boolean method, for rules over several fields |

**Most constraints accept `null`.** `@Size(min = 3)` alone lets a missing value through. Combine it with `@NotNull` or `@NotBlank`.

```java
record Texts(@NotNull String a, @NotEmpty String b, @NotBlank String c, @Size(min = 3) String d) {}
Validator v = Validation.buildDefaultValidatorFactory().getValidator();
for (String s : new String[]{null, "", "  ", "ok!"})
    System.out.printf("%-6s fails: %s%n", s == null ? "null" : "'" + s + "'", v.validate(new Texts(s, s, s, s)).stream()
            .map(x -> x.getConstraintDescriptor().getAnnotation().annotationType().getSimpleName()).sorted().toList());
```
**Output**:
```
null   fails: [NotBlank, NotEmpty, NotNull]
''     fails: [NotBlank, NotEmpty, Size]
'  '   fails: [NotBlank, Size]
'ok!'  fails: []
```

### 8.2 `@Valid` in Action

```java
record PatientRequest(
        @NotBlank(message = "Name is required") @Size(max = 50) String name,
        @NotNull @Past LocalDate birthDate,
        @Email String email,
        @Pattern(regexp = "\\d{10}", message = "Phone must have 10 digits") String phone) {}

@RestController class PatientController {
    @PostMapping("/patients") @ResponseStatus(HttpStatus.CREATED)
    PatientRequest create(@Valid @RequestBody PatientRequest r) { return r; }          // without @Valid nothing is checked
}

@RestControllerAdvice class ValidationErrors {
    @ExceptionHandler(MethodArgumentNotValidException.class) @ResponseStatus(HttpStatus.BAD_REQUEST)
    Map<String, String> handle(MethodArgumentNotValidException e) {
        Map<String, String> errors = new TreeMap<>();
        e.getBindingResult().getFieldErrors().forEach(f -> errors.merge(f.getField(), f.getDefaultMessage(), (a, b) -> a + "; " + b));
        return errors;
    }
}
```
**Requests and responses**:
```http
POST /patients {"name":"Asha","birthDate":"1990-05-17","email":"asha@example.com","phone":"9876543210"}
→ 201 Created   application/json
{"name":"Asha","birthDate":"1990-05-17","email":"asha@example.com","phone":"9876543210"}

POST /patients {"name":" ","birthDate":"2990-01-01","email":"not-an-email","phone":"123"}
→ 400 Bad Request   application/json
{"birthDate":"must be a past date","email":"must be a well-formed email address","name":"Name is required","phone":"Phone must have 10 digits"}
```

All errors are reported **together**, so the user can fix the form in one go. If the message contains braces, `message = "{patient.name.required}"`, it is read from `ValidationMessages.properties` in the language of the user.

### 8.3 Nested Objects and Lists

```java
record Address(@NotBlank String city) {}
record Bad(@NotBlank String name, Address address) {}
record Good(@NotBlank String name, @NotNull @Valid Address address, List<@NotBlank String> allergies) {}

Validator v = Validation.buildDefaultValidatorFactory().getValidator();
System.out.println("without @Valid: " + v.validate(new Bad("Ravi", new Address(""))).size() + " errors");
v.validate(new Good("Ravi", new Address(""), List.of("dust", " ")))
        .stream().map(e -> e.getPropertyPath() + " " + e.getMessage()).sorted().forEach(System.out::println);
```
**Output**:
```
without @Valid: 0 errors
address.city must not be blank
allergies[1].<list element> must not be blank
```

`@Valid` on the field means "go inside". Forgetting it is a silent gap: the constraints on `Address` are there, but nobody evaluates them.

### 8.4 Custom Constraint

You need an annotation and a `ConstraintValidator`:

```java
@Target({ElementType.FIELD, ElementType.PARAMETER, ElementType.RECORD_COMPONENT})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = BloodGroupValidator.class)
@interface BloodGroup {
    String message() default "unknown blood group";                // these three are required
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

public class BloodGroupValidator implements ConstraintValidator<BloodGroup, String> {
    private static final Set<String> KNOWN = Set.of("A+", "A-", "B+", "B-", "AB+", "AB-", "O+", "O-");
    public boolean isValid(String value, ConstraintValidatorContext ctx) {
        return value == null || KNOWN.contains(value);             // null is the job of @NotNull
    }
}

record Donor(@NotNull @BloodGroup String group) {}
Validator v = Validation.buildDefaultValidatorFactory().getValidator();
for (String g : new String[]{"O+", "X+", null})
    System.out.println(g + " → " + v.validate(new Donor(g)).stream().map(ConstraintViolation::getMessage).toList());
```
**Output**:
```
O+ → []
X+ → [unknown blood group]
null → [must not be null]
```

In a Spring application, a `ConstraintValidator` can have **injected beans**, for example a repository.

**A rule over two fields**: put the constraint on the class, or use an `@AssertTrue` method for simple cases:

```java
record Stay(@NotNull LocalDate admitted, LocalDate discharged) {
    @AssertTrue(message = "discharge must not be before admission")
    boolean isOrderCorrect() { return discharged == null || admitted == null || !discharged.isBefore(admitted); }
}
Validator v = Validation.buildDefaultValidatorFactory().getValidator();
v.validate(new Stay(LocalDate.of(2024, 3, 15), LocalDate.of(2024, 3, 10))).forEach(e -> System.out.println(e.getPropertyPath() + ": " + e.getMessage()));
```
**Output**:
```
orderCorrect: discharge must not be before admission
```

### 8.5 Groups

The same DTO, different rules: when creating, the ID must be missing; when updating, it must be there. Groups are plain marker interfaces, and Spring's `@Validated` selects one:

```java
interface OnCreate {}
interface OnUpdate {}

record WardDto(@Null(groups = OnCreate.class) @NotNull(groups = OnUpdate.class) Long id,
               @NotBlank(groups = {OnCreate.class, OnUpdate.class}) String name) {}

@RestController class WardController {
    @PostMapping("/wards") String create(@Validated(OnCreate.class) @RequestBody WardDto w) { return "created " + w.name(); }
    @PutMapping("/wards")  String update(@Validated(OnUpdate.class) @RequestBody WardDto w) { return "updated " + w.id(); }
}
```
**Requests and responses**:
```http
POST /wards {"name":"ICU"}
→ 200 OK   text/plain;charset=UTF-8
created ICU

PUT /wards {"name":"ICU"}
→ 400 Bad Request   application/json
{"timestamp":"2024-03-15T10:00:00Z","status":400,"error":"Bad Request","path":"/wards"}

PUT /wards {"id":4,"name":"ICU"}
→ 200 OK   text/plain;charset=UTF-8
updated 4
```

A constraint without `groups` belongs to the group `Default` and is **not** checked when you select only `OnCreate`. Two separate DTOs are often easier to understand than groups.

| | `@Valid` | `@Validated` |
|---|---|---|
| From | Jakarta Validation | Spring |
| Groups | ❌ | ✅ |
| Nested fields | ✅ | ❌ |
| On a class | ❌ | ✅ Switches on method validation |

### 8.6 Validating Parameters and Services

```java
@RestController class PageController {
    @GetMapping("/list") String list(@RequestParam @Min(0) int page, @RequestParam @Max(100) int size) { return page + "/" + size; }
}

@Service @Validated class DoseService {                                   // class level: a proxy checks the calls
    double perDay(@Positive double mg, @Min(1) @Max(6) int times) { return mg * times; }
}
@RestController class DoseController {
    private final DoseService doses;
    DoseController(DoseService doses) { this.doses = doses; }
    @GetMapping("/dose") double dose(@RequestParam double mg, @RequestParam int times) { return doses.perDay(mg, times); }
}
@RestControllerAdvice class Errors {
    @ExceptionHandler(HandlerMethodValidationException.class) @ResponseStatus(HttpStatus.BAD_REQUEST)
    List<String> controller(HandlerMethodValidationException e) { return e.getAllErrors().stream().map(x -> "controller: " + x.getDefaultMessage()).toList(); }
    @ExceptionHandler(ConstraintViolationException.class) @ResponseStatus(HttpStatus.BAD_REQUEST)
    List<String> service(ConstraintViolationException e) { return e.getConstraintViolations().stream().map(x -> "service: " + x.getPropertyPath() + " " + x.getMessage()).toList(); }
}
```
**Requests and responses**:
```http
GET /list?page=0&size=20
→ 200 OK   text/plain;charset=UTF-8
0/20

GET /list?page=-1&size=500
→ 400 Bad Request   application/json
["controller: must be greater than or equal to 0","controller: must be less than or equal to 100"]

GET /dose?mg=250&times=9
→ 400 Bad Request   application/json
["service: perDay.times must be less than or equal to 6"]
```

| You validate | Exception | Default status |
|---|---|---|
| `@Valid @RequestBody` | `MethodArgumentNotValidException` | 400 |
| Constraints directly on controller parameters (Spring 6.1+) | `HandlerMethodValidationException` | 400 |
| Service methods with `@Validated` on the class | `ConstraintViolationException` | **500**, unless you handle it |

### 8.7 `BindingResult`

If the parameter directly **after** the validated object is a `BindingResult`, Spring does not throw. You decide yourself:

```java
record Note(@NotBlank String text) {}
@RestController class NoteController {
    @PostMapping("/notes") String add(@Valid @RequestBody Note n, BindingResult result) {
        return result.hasErrors() ? "saved as draft, " + result.getErrorCount() + " problem(s)" : "saved";
    }
}
```
**Requests and responses**:
```http
POST /notes {"text":""}
→ 200 OK   text/plain;charset=UTF-8
saved as draft, 1 problem(s)
```

This is common with HTML forms, where the page is shown again with the errors. In REST APIs, global handling is better, because no controller can forget it.

---

## 9. Exception Handling

### 9.1 Without Any Handling

```java
@RestController class RawController {
    @GetMapping("/npe") String npe() { String s = null; return s.trim(); }
}
```
**Requests and responses**:
```http
GET /npe
→ 500 Internal Server Error   application/json
{"timestamp":"2024-03-15T10:00:00Z","status":500,"error":"Internal Server Error","path":"/npe"}
```

Spring Boot catches it, logs the stack trace, and forwards to `/error`, where `BasicErrorController` builds this JSON. The message is left out on purpose (`server.error.include-message=never`), because exception texts can contain internal details.

It is safe but not helpful: every problem looks like 500.

### 9.2 `@ExceptionHandler` and `@RestControllerAdvice`

```java
class PatientNotFoundException extends RuntimeException { PatientNotFoundException(long id) { super("Patient " + id + " not found"); } }
class AlreadyDischargedException extends RuntimeException { AlreadyDischargedException(long id) { super("Patient " + id + " is already discharged"); } }

record ApiError(int status, String code, String message, String path) {}

@RestControllerAdvice                                                       // = @ControllerAdvice + @ResponseBody
class GlobalExceptionHandler {
    @ExceptionHandler(PatientNotFoundException.class)
    ResponseEntity<ApiError> notFound(PatientNotFoundException e, HttpServletRequest r) { return build(HttpStatus.NOT_FOUND, "PATIENT_NOT_FOUND", e.getMessage(), r); }

    @ExceptionHandler(AlreadyDischargedException.class)
    ResponseEntity<ApiError> conflict(AlreadyDischargedException e, HttpServletRequest r) { return build(HttpStatus.CONFLICT, "ALREADY_DISCHARGED", e.getMessage(), r); }

    @ExceptionHandler(Exception.class)                                      // the safety net
    ResponseEntity<ApiError> other(Exception e, HttpServletRequest r) {
        // log.error("Unexpected error", e);                                // the details go to the LOG
        return build(HttpStatus.INTERNAL_SERVER_ERROR, "INTERNAL_ERROR", "Something went wrong", r);     // not to the client
    }
    private ResponseEntity<ApiError> build(HttpStatus s, String code, String msg, HttpServletRequest r) {
        return ResponseEntity.status(s).body(new ApiError(s.value(), code, msg, r.getRequestURI()));
    }
}

@RestController class DischargeController {                                 // no try/catch anywhere
    @PostMapping("/patients/{id}/discharge") String discharge(@PathVariable long id) {
        if (id > 100) throw new PatientNotFoundException(id);
        if (id == 5) throw new AlreadyDischargedException(id);
        if (id == 0) throw new IllegalStateException("jdbc:sqlserver://10.0.0.5 refused");
        return "discharged " + id;
    }
}
```
**Requests and responses**:
```http
POST /patients/7/discharge
→ 200 OK   text/plain;charset=UTF-8
discharged 7

POST /patients/500/discharge
→ 404 Not Found   application/json
{"status":404,"code":"PATIENT_NOT_FOUND","message":"Patient 500 not found","path":"/patients/500/discharge"}

POST /patients/5/discharge
→ 409 Conflict   application/json
{"status":409,"code":"ALREADY_DISCHARGED","message":"Patient 5 is already discharged","path":"/patients/5/discharge"}

POST /patients/0/discharge
→ 500 Internal Server Error   application/json
{"status":500,"code":"INTERNAL_ERROR","message":"Something went wrong","path":"/patients/0/discharge"}
```

The internal address in the last exception did not reach the client. That is the purpose of the safety net.

A machine-readable `code` is worth having. The front end can translate `ALREADY_DISCHARGED`, while a text may change at any time.

> [!TIP]
> **From Your Project**: The story bank has a ready answer about a global `@RestControllerAdvice` in the Healthcare project. Add one decision to it, if it fits what you did: which exception became which status, and why. For example: "already discharged is 409 and not 400, because the request itself was correct; it only contradicted the current state".

### 9.3 Problem Details

RFC 9457 (it replaced RFC 7807) defines a **standard** JSON format for errors. Spring 6 has the class `ProblemDetail` for it:

```java
class BedNotFreeException extends RuntimeException { final int bed; BedNotFreeException(int bed) { super("Bed " + bed + " is occupied"); this.bed = bed; } }

@RestControllerAdvice class ProblemHandler {
    @ExceptionHandler ProblemDetail handle(BedNotFreeException e) {
        ProblemDetail p = ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT, e.getMessage());
        p.setTitle("Bed not available");
        p.setType(URI.create("https://api.hospital.example/problems/bed-not-free"));
        p.setProperty("bed", e.bed);                                        // your own fields are allowed
        return p;
    }
}
@RestController class BedController { @PostMapping("/beds/{no}") void take(@PathVariable int no) { throw new BedNotFreeException(no); } }
```
**Requests and responses**:
```http
POST /beds/12
→ 409 Conflict   application/problem+json
{"type":"https://api.hospital.example/problems/bed-not-free","title":"Bed not available","status":409,"detail":"Bed 12 is occupied","instance":"/beds/12","bed":12}
```

| Field | Meaning |
|---|---|
| `type` | URI that identifies the kind of problem |
| `title` | Short text, the same for all errors of the type |
| `status` | HTTP status |
| `detail` | Text for this particular case |
| `instance` | The request that failed |

The content type is `application/problem+json`. With `spring.mvc.problemdetails.enabled=true`, Boot uses the format for Spring's own exceptions too.

### 9.4 `ResponseEntityExceptionHandler`

Spring MVC itself throws about 20 kinds of exceptions: wrong method, unreadable JSON, missing parameter and so on. If your advice extends this base class, all of them are already handled in the `ProblemDetail` format, and you override only what you want to change:

```java
@RestControllerAdvice class ApiExceptionHandler extends ResponseEntityExceptionHandler {
    @Override
    protected ResponseEntity<Object> handleMethodArgumentNotValid(MethodArgumentNotValidException e, HttpHeaders h, HttpStatusCode s, WebRequest r) {
        ProblemDetail p = e.getBody();
        p.setDetail("Validation failed");
        p.setProperty("errors", e.getFieldErrors().stream().map(f -> Map.of("field", f.getField(), "message", f.getDefaultMessage())).toList());
        return handleExceptionInternal(e, p, h, s, r);
    }
}
record Ward(@NotBlank String name) {}
@RestController class WardController { @PostMapping("/wards") Ward add(@Valid @RequestBody Ward w) { return w; } }
```
**Requests and responses**:
```http
POST /wards {"name":""}
→ 400 Bad Request   application/problem+json
{"type":"about:blank","title":"Bad Request","status":400,"detail":"Validation failed","instance":"/wards","errors":[{"field":"name","message":"must not be blank"}]}

POST /wards {oops
→ 400 Bad Request   application/problem+json
{"type":"about:blank","title":"Bad Request","status":400,"detail":"Failed to read request","instance":"/wards"}

PUT /wards {"name":"ICU"}
→ 405 Method Not Allowed   application/problem+json
{"type":"about:blank","title":"Method Not Allowed","status":405,"detail":"Method 'PUT' is not supported.","instance":"/wards"}
```

### 9.5 `@ResponseStatus` and `ResponseStatusException`

```java
@ResponseStatus(HttpStatus.NOT_FOUND) class WardNotFoundException extends RuntimeException {}

@RestController class QuickController {
    @GetMapping("/a") String a() { throw new WardNotFoundException(); }
    @GetMapping("/b") String b() { throw new ResponseStatusException(HttpStatus.GONE, "This ward was closed"); }
}
```
**Requests and responses**:
```http
GET /a
→ 404 Not Found   application/json
{"timestamp":"2024-03-15T10:00:00Z","status":404,"error":"Not Found","path":"/a"}

GET /b
→ 410 Gone   application/json
{"timestamp":"2024-03-15T10:00:00Z","status":410,"error":"Gone","path":"/b"}
```

| Approach | Advantage | Disadvantage |
|---|---|---|
| `@ResponseStatus` on the exception | One line | Fixed status, no own body, web code inside a business exception |
| `ResponseStatusException` | No exception class needed | Scattered over the controllers |
| **`@RestControllerAdvice`** | One place, any format | A little more code |

### 9.6 Which Handler Wins

```java
class A extends RuntimeException {}
class B extends A {}

@RestController class C1 {
    @GetMapping("/c1") String x() { throw new B(); }
    @ExceptionHandler(A.class) String local() { return "local handler"; }
}
@RestController class C2 { @GetMapping("/c2") String x() { throw new B(); } @GetMapping("/c3") String y() { throw new IllegalStateException(new A()); } }

@RestControllerAdvice class Global {
    @ExceptionHandler(RuntimeException.class) String r() { return "global RuntimeException"; }
    @ExceptionHandler(A.class) String a() { return "global A"; }
}
```
**Requests and responses**:
```http
GET /c1
→ 200 OK   text/plain;charset=UTF-8
local handler

GET /c2
→ 200 OK   text/plain;charset=UTF-8
global A

GET /c3
→ 200 OK   text/plain;charset=UTF-8
global RuntimeException
```

1. A handler **in the controller** comes before any advice.
2. Within one class, the **closest type** wins: for `B`, the handler for `A` is closer than the one for `RuntimeException`.
3. With several advice classes, `@Order` decides, and the **first class that has any matching handler** is used. A catch-all in an advice with high priority hides a better handler in another one.

**What does `@ControllerAdvice` not catch?** Exceptions thrown in **filters**, because they run before the `DispatcherServlet`. That is why errors of a JWT filter need separate treatment (Day 16).

### 9.7 Errors in a Filter

An exception in a filter never reaches the advice. You can hand it over yourself with the `HandlerExceptionResolver`, so that all errors have the same format:

```java
class BadTokenException extends RuntimeException { BadTokenException() { super("token is missing or invalid"); } }

@Component class TokenFilter extends OncePerRequestFilter {
    private final HandlerExceptionResolver resolver;
    TokenFilter(@Qualifier("handlerExceptionResolver") HandlerExceptionResolver resolver) { this.resolver = resolver; }

    protected void doFilterInternal(HttpServletRequest q, HttpServletResponse s, FilterChain chain) throws ServletException, IOException {
        if (q.getHeader("X-Token") == null) { resolver.resolveException(q, s, null, new BadTokenException()); return; }   // stop the chain
        chain.doFilter(q, s);
    }
}
@RestControllerAdvice class Advice {
    @ExceptionHandler ProblemDetail token(BadTokenException e) { return ProblemDetail.forStatusAndDetail(HttpStatus.UNAUTHORIZED, e.getMessage()); }
}
@RestController class SafeController { @GetMapping("/safe") String safe() { return "welcome"; } }
```
**Requests and responses**:
```http
GET /safe
→ 401 Unauthorized   application/problem+json
{"type":"about:blank","title":"Unauthorized","status":401,"detail":"token is missing or invalid","instance":"/safe"}

GET /safe
X-Token: demo
→ 200 OK   text/plain;charset=UTF-8
welcome
```

---

## 10. Filters, Interceptors and AOP

### 10.1 The Order

```java
@Component class TraceFilter extends OncePerRequestFilter {
    protected void doFilterInternal(HttpServletRequest q, HttpServletResponse s, FilterChain chain) throws ServletException, IOException {
        Trace.log("1 filter in");
        chain.doFilter(q, s);                                               // without this line the request stops here
        Trace.log("9 filter out, status " + s.getStatus());
    }
}
@Component class TraceInterceptor implements HandlerInterceptor {
    public boolean preHandle(HttpServletRequest q, HttpServletResponse s, Object handler) { Trace.log("  2 preHandle → " + ((org.springframework.web.method.HandlerMethod) handler).getMethod().getName()); return true; }
    public void postHandle(HttpServletRequest q, HttpServletResponse s, Object h, ModelAndView m) { Trace.log("  7 postHandle"); }
    public void afterCompletion(HttpServletRequest q, HttpServletResponse s, Object h, Exception e) { Trace.log("  8 afterCompletion"); }
}
@Configuration class WebConfig implements WebMvcConfigurer {
    @Autowired TraceInterceptor i;
    public void addInterceptors(InterceptorRegistry r) { r.addInterceptor(i).addPathPatterns("/**").excludePathPatterns("/health"); }
}
@Aspect @Component class TraceAspect {
    @Around("within(com.hospital.WorkController)") Object a(ProceedingJoinPoint p) throws Throwable {
        Trace.log("    4 aspect in"); try { return p.proceed(); } finally { Trace.log("    6 aspect out"); }
    }
}
@ControllerAdvice class TraceBody extends RequestBodyAdviceAdapter {
    public boolean supports(MethodParameter p, java.lang.reflect.Type t, Class<? extends HttpMessageConverter<?>> c) { return true; }
    public Object afterBodyRead(Object b, HttpInputMessage m, MethodParameter p, java.lang.reflect.Type t, Class<? extends HttpMessageConverter<?>> c) { Trace.log("   3 body converted: " + b); return b; }
}
@RestController class WorkController {
    @PostMapping("/work") String work(@RequestBody String in) { Trace.log("      5 controller"); if (in.equals("fail")) throw new IllegalStateException(); return "done"; }
    @ExceptionHandler String oops(IllegalStateException e) { Trace.log("   x exception handler"); return "handled"; }
}
class Trace { static void log(String s) { System.out.println(s); } }
```
**Requests and responses**:
```http
POST /work ok
Content-Type: text/plain
1 filter in
  2 preHandle → work
   3 body converted: ok
    4 aspect in
      5 controller
    6 aspect out
  7 postHandle
  8 afterCompletion
9 filter out, status 200
→ 200 OK   text/plain;charset=UTF-8
done

POST /work fail
Content-Type: text/plain
1 filter in
  2 preHandle → work
   3 body converted: fail
    4 aspect in
      5 controller
    6 aspect out
    4 aspect in
   x exception handler
    6 aspect out
  8 afterCompletion
9 filter out, status 200
→ 200 OK   text/plain;charset=UTF-8
handled
```

Look at the second request: when the controller throws, `postHandle` is **skipped**, but `afterCompletion` still runs. So cleanup belongs in `afterCompletion`. The aspect appears twice, because its pointcut `within(…)` covers every method of the class, and the exception handler is one of them.

### 10.2 Comparison

| | Filter | Interceptor | AOP |
|---|---|---|---|
| Belongs to | Servlet specification | Spring MVC | Spring |
| Sees | Raw request and response | Request, response **and the handler method** | Method arguments and return value |
| Applies to | **Every** request, also static files and 404 | Requests with a handler | Any bean, also without a web request |
| Can replace the request or response object | ✅ | ❌ | ❌ |
| Exceptions reach `@ControllerAdvice` | ❌ | ✅ (`preHandle`) | ✅ |
| Typical use | Security, CORS, compression, correlation ID | Checking an annotation on the controller, measuring time, locale | Transactions, audit, caching |

**How to choose**: raw HTTP → filter. You need to know which controller method will run → interceptor. Business methods, whoever calls them → AOP.

### 10.3 A Correlation-ID Filter

When something fails in production, you want all log lines of **one** request. The filter gives every request an ID and puts it in the logging context (MDC):

```java
@Component
@Order(org.springframework.core.Ordered.HIGHEST_PRECEDENCE)                      // before all other filters
class CorrelationIdFilter extends OncePerRequestFilter {
    static final String HEADER = "X-Correlation-Id";

    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain) throws ServletException, IOException {
        String id = Optional.ofNullable(req.getHeader(HEADER)).filter(s -> s.matches("[\\w-]{1,64}"))       // do not trust the client
                .orElseGet(() -> UUID.randomUUID().toString());
        MDC.put("cid", id);
        res.setHeader(HEADER, id);
        try { chain.doFilter(req, res); }
        finally { MDC.clear(); }                                                // the thread goes back to the pool
    }
}
@RestController class CidController { @GetMapping("/cid") String cid() { return "log lines carry cid=" + MDC.get("cid"); } }
```
**Requests and responses**:
```http
GET /cid
X-Correlation-Id: abc-123
→ 200 OK   text/plain;charset=UTF-8
  x-correlation-id: abc-123
log lines carry cid=abc-123
```

With `%X{cid}` in the Logback pattern, the ID appears in each log line. `OncePerRequestFilter` guarantees a single run even if the request is forwarded internally, for example to `/error`.

To limit a filter to certain URLs, register it with a `FilterRegistrationBean` and call `addUrlPatterns("/api/*")`.

### 10.4 An Interceptor

The advantage of an interceptor is that it knows the handler method, so it can read **your own annotation**:

```java
@Target(ElementType.METHOD) @Retention(RetentionPolicy.RUNTIME) @interface OpeningHours { int from(); int to(); }

@Component class OpeningHoursInterceptor implements HandlerInterceptor {
    private final Clock clock = Clock.fixed(Instant.parse("2024-03-15T20:00:00Z"), ZoneOffset.UTC);       // 8 p.m. for the demo
    public boolean preHandle(HttpServletRequest q, HttpServletResponse s, Object handler) {
        if (handler instanceof org.springframework.web.method.HandlerMethod m && m.getMethodAnnotation(OpeningHours.class) instanceof OpeningHours o) {
            int hour = LocalTime.now(clock).getHour();
            if (hour < o.from() || hour >= o.to()) throw new ResponseStatusException(HttpStatus.SERVICE_UNAVAILABLE, "closed");
        }
        return true;                                                            // false would stop the request here
    }
}
@Configuration class Cfg implements WebMvcConfigurer { @Autowired OpeningHoursInterceptor i; public void addInterceptors(InterceptorRegistry r) { r.addInterceptor(i); } }
@RestController class LabController {
    @OpeningHours(from = 8, to = 18) @GetMapping("/lab/book") String book() { return "booked"; }
    @GetMapping("/lab/results") String results() { return "results"; }
}
```
**Requests and responses**:
```http
GET /lab/book
→ 503 Service Unavailable   application/json
{"timestamp":"2024-03-15T10:00:00Z","status":503,"error":"Service Unavailable","path":"/lab/book"}

GET /lab/results
→ 200 OK   text/plain;charset=UTF-8
results
```

### 10.5 CORS

The browser blocks JavaScript from `https://app.hospital.example` that calls `https://api.hospital.example`, because the **origin** (scheme, host and port) differs. The server can allow it:

```java
@Configuration class CorsConfig implements WebMvcConfigurer {
    public void addCorsMappings(CorsRegistry r) {
        r.addMapping("/api/**").allowedOrigins("https://app.hospital.example").allowedMethods("GET", "POST").maxAge(3600);
    }
}
@RestController class DataController { @GetMapping("/api/data") String data() { return "data"; } }
```
**Requests and responses**:
```http
GET /api/data
Origin: https://app.hospital.example
→ 200 OK   text/plain;charset=UTF-8
  access-control-allow-origin: https://app.hospital.example
data

GET /api/data
Origin: https://evil.example
→ 403 Forbidden
Invalid CORS request

OPTIONS /api/data
Origin: https://app.hospital.example
Access-Control-Request-Method: POST
→ 200 OK
  access-control-allow-methods: GET,POST
  access-control-allow-origin: https://app.hospital.example
```

- The `OPTIONS` request is the **preflight**: before a "non-simple" request (JSON, own headers, PUT, DELETE), the browser asks for permission.
- For one controller, `@CrossOrigin(origins = "…")` is enough.
- Spring answers a foreign `Origin` with 403, but CORS is a **browser** mechanism: Postman, `curl` and other servers simply do not send that header. So CORS does not protect your API. "It works in Postman but not in the browser" is the typical symptom.
- With Spring Security, CORS must be switched on there as well (Day 16).

---

## 11. Workshop: The Patient E-Chart API

**Requirement**: design and build the API for a patient's electronic chart. A chart has entries such as notes and vital signs. Entries can be added and corrected. After the chart is **signed**, nothing may be changed.

### 11.1 Design First

| Method and path | Purpose | Success | Errors |
|---|---|---|---|
| `POST /api/v1/patients` | Register a patient | 201 + `Location` | 400, 409 (duplicate MRN) |
| `GET /api/v1/patients/{id}` | One patient | 200 | 404 |
| `GET /api/v1/patients?ward=&page=&size=` | Search | 200, a page | 400 |
| `GET /api/v1/patients/{id}/chart` | The chart | 200 | 404 |
| `POST /api/v1/patients/{id}/chart/entries` | Add an entry | 201 | 400, 404, 409 (signed) |
| `PUT /api/v1/patients/{id}/chart/signature` | Sign the chart; repeating it changes nothing | 204 | 404 |

**Decisions worth explaining in an interview:**

- **Nouns**, not verbs: not `/signChart`, but the resource `signature`.
- `PUT` for the signature, because signing twice must have the same effect as signing once (**idempotent**).
- A signed chart gives **409**, because the request is valid but contradicts the current state.
- The **MRN** (medical record number) is unique, but the ID in the URL is a technical one. Business numbers can change and are sensitive.

### 11.2 The Code

```java
// ---------- DTOs: what the client sees -------------------------------------------------
record PatientRequest(@NotBlank @Pattern(regexp = "MRN-\\d{4}", message = "format is MRN-1234") String mrn,
                      @NotBlank @Size(max = 80) String name, @NotNull @Past LocalDate birthDate, @NotBlank String ward) {}
record PatientResponse(long id, String mrn, String name, int age, String ward) {}
record EntryRequest(@NotNull EntryType type, @NotBlank @Size(max = 500) String text) {}
record EntryResponse(long id, EntryType type, String text) {}
record ChartResponse(long patientId, boolean signed, List<EntryResponse> entries) {}
record PageResponse<T>(List<T> content, int page, int size, long total) {}
enum EntryType { NOTE, VITALS }

// ---------- Domain ------------------------------------------------------------------------
class Patient {
    final long id; final String mrn, name, ward; final LocalDate birthDate;
    final List<EntryResponse> entries = new ArrayList<>(); boolean signed;
    Patient(long id, PatientRequest r) { this.id = id; mrn = r.mrn(); name = r.name(); ward = r.ward(); birthDate = r.birthDate(); }
}
abstract class BusinessException extends RuntimeException {
    final HttpStatus status; final String code;
    BusinessException(HttpStatus status, String code, String message) { super(message); this.status = status; this.code = code; }
}
class PatientNotFound extends BusinessException { PatientNotFound(long id) { super(HttpStatus.NOT_FOUND, "PATIENT_NOT_FOUND", "No patient with id " + id); } }
class DuplicateMrn    extends BusinessException { DuplicateMrn(String m)   { super(HttpStatus.CONFLICT, "DUPLICATE_MRN", m + " is already registered"); } }
class ChartSigned     extends BusinessException { ChartSigned(long id)     { super(HttpStatus.CONFLICT, "CHART_SIGNED", "The chart of patient " + id + " is signed"); } }

// ---------- Repository (in memory; tomorrow it becomes JPA) --------------------------------
@Repository class PatientRepository {
    private final Map<Long, Patient> rows = new ConcurrentSkipListMap<>();
    private final AtomicLong ids = new AtomicLong();
    Patient insert(PatientRequest r) { var p = new Patient(ids.incrementAndGet(), r); rows.put(p.id, p); return p; }
    Optional<Patient> findById(long id) { return Optional.ofNullable(rows.get(id)); }
    boolean existsByMrn(String mrn) { return rows.values().stream().anyMatch(p -> p.mrn.equals(mrn)); }
    List<Patient> findByWard(String ward) { return rows.values().stream().filter(p -> ward == null || p.ward.equals(ward)).toList(); }
}

// ---------- Service: the rules ----------------------------------------------------------------
@Service class ChartService {
    private final PatientRepository patients; private final Clock clock; private final AtomicLong entryIds = new AtomicLong();
    ChartService(PatientRepository patients, Clock clock) { this.patients = patients; this.clock = clock; }

    PatientResponse register(PatientRequest r) {
        if (patients.existsByMrn(r.mrn())) throw new DuplicateMrn(r.mrn());
        return toResponse(patients.insert(r));
    }
    PatientResponse get(long id) { return toResponse(find(id)); }
    PageResponse<PatientResponse> search(String ward, int page, int size) {
        var all = patients.findByWard(ward);
        return new PageResponse<>(all.stream().skip((long) page * size).limit(size).map(this::toResponse).toList(), page, size, all.size());
    }
    ChartResponse chart(long id) { var p = find(id); return new ChartResponse(id, p.signed, List.copyOf(p.entries)); }
    EntryResponse addEntry(long id, EntryRequest r) {
        var p = find(id);
        if (p.signed) throw new ChartSigned(id);
        var e = new EntryResponse(entryIds.incrementAndGet(), r.type(), r.text());
        p.entries.add(e);
        return e;
    }
    void sign(long id) { find(id).signed = true; }

    private Patient find(long id) { return patients.findById(id).orElseThrow(() -> new PatientNotFound(id)); }
    private PatientResponse toResponse(Patient p) {
        return new PatientResponse(p.id, p.mrn, p.name, Period.between(p.birthDate, LocalDate.now(clock)).getYears(), p.ward);
    }
}

// ---------- Controller: HTTP only, no business rules ---------------------------------------------
@RestController @RequestMapping("/api/v1/patients")
class PatientController {
    private final ChartService service;
    PatientController(ChartService service) { this.service = service; }

    @PostMapping ResponseEntity<PatientResponse> register(@Valid @RequestBody PatientRequest r) {
        var p = service.register(r);
        return ResponseEntity.created(ServletUriComponentsBuilder.fromCurrentRequest().path("/{id}").build(p.id())).body(p);
    }
    @GetMapping("/{id}") PatientResponse get(@PathVariable long id) { return service.get(id); }
    @GetMapping PageResponse<PatientResponse> search(@RequestParam(required = false) String ward,
            @RequestParam(defaultValue = "0") @Min(0) int page, @RequestParam(defaultValue = "20") @Min(1) @Max(100) int size) {
        return service.search(ward, page, size);
    }
    @GetMapping("/{id}/chart") ChartResponse chart(@PathVariable long id) { return service.chart(id); }
    @PostMapping("/{id}/chart/entries") @ResponseStatus(HttpStatus.CREATED)
    EntryResponse addEntry(@PathVariable long id, @Valid @RequestBody EntryRequest r) { return service.addEntry(id, r); }
    @PutMapping("/{id}/chart/signature") @ResponseStatus(HttpStatus.NO_CONTENT) void sign(@PathVariable long id) { service.sign(id); }
}

// ---------- Errors --------------------------------------------------------------------------------------
@RestControllerAdvice class ApiErrors extends ResponseEntityExceptionHandler {
    @ExceptionHandler ProblemDetail business(BusinessException e) {
        var p = ProblemDetail.forStatusAndDetail(e.status, e.getMessage());
        p.setProperty("code", e.code);
        return p;
    }
    @Override protected ResponseEntity<Object> handleMethodArgumentNotValid(MethodArgumentNotValidException e, HttpHeaders h, HttpStatusCode s, WebRequest r) {
        var p = e.getBody();
        p.setProperty("code", "VALIDATION_FAILED");
        p.setProperty("errors", e.getFieldErrors().stream().collect(Collectors.toMap(FieldError::getField, FieldError::getDefaultMessage, (a, b) -> a, TreeMap::new)));
        return handleExceptionInternal(e, p, h, s, r);
    }
}
@SpringBootApplication class EChartApplication {
    @Bean Clock clock() { return Clock.fixed(Instant.parse("2024-03-15T10:00:00Z"), ZoneOffset.UTC); }
}
```
**Requests and responses**:
```http
# 1. Register
POST /api/v1/patients {"mrn":"MRN-1001","name":"Asha","birthDate":"1990-05-17","ward":"ICU"}
→ 201 Created   application/json
  location: http://localhost:8080/api/v1/patients/1
{"id":1,"mrn":"MRN-1001","name":"Asha","age":33,"ward":"ICU"}

POST /api/v1/patients {"mrn":"MRN-1001","name":"Copy","birthDate":"1990-05-17","ward":"ICU"}
→ 409 Conflict   application/problem+json
{"type":"about:blank","title":"Conflict","status":409,"detail":"MRN-1001 is already registered","instance":"/api/v1/patients","code":"DUPLICATE_MRN"}

POST /api/v1/patients {"mrn":"17","name":"","birthDate":"1990-05-17","ward":"ICU"}
→ 400 Bad Request   application/problem+json
{"type":"about:blank","title":"Bad Request","status":400,"detail":"Invalid request content.","instance":"/api/v1/patients","code":"VALIDATION_FAILED","errors":{"mrn":"format is MRN-1234","name":"must not be blank"}}

# 2. Read
GET /api/v1/patients?ward=ICU&size=5
→ 200 OK   application/json
{"content":[{"id":1,"mrn":"MRN-1001","name":"Asha","age":33,"ward":"ICU"}],"page":0,"size":5,"total":1}

GET /api/v1/patients/99
→ 404 Not Found   application/problem+json
{"type":"about:blank","title":"Not Found","status":404,"detail":"No patient with id 99","instance":"/api/v1/patients/99","code":"PATIENT_NOT_FOUND"}

# 3. The chart
POST /api/v1/patients/1/chart/entries {"type":"VITALS","text":"BP 120/80"}
→ 201 Created   application/json
{"id":1,"type":"VITALS","text":"BP 120/80"}

PUT /api/v1/patients/1/chart/signature
→ 204 No Content

PUT /api/v1/patients/1/chart/signature
→ 204 No Content

POST /api/v1/patients/1/chart/entries {"type":"NOTE","text":"late remark"}
→ 409 Conflict   application/problem+json
{"type":"about:blank","title":"Conflict","status":409,"detail":"The chart of patient 1 is signed","instance":"/api/v1/patients/1/chart/entries","code":"CHART_SIGNED"}

GET /api/v1/patients/1/chart
→ 200 OK   application/json
{"patientId":1,"signed":true,"entries":[{"id":1,"type":"VITALS","text":"BP 120/80"}]}
```

### 11.3 What Is Still Missing for Production

- **A race**: two requests with the same MRN at the same moment can both pass `existsByMrn`. Only a **unique constraint in the database** really prevents it. Translate the `DataIntegrityViolationException` to 409 as well.
- **A lost update**: two doctors change the same entry. Optimistic locking with `@Version` detects it (Day 15).
- **Security**: who may read which chart? (Day 16)
- **Audit**: who read or changed what, and when.
- `Patient` is not thread-safe here. With JPA, every request works on its own copy.

---

## 12. Practice — Solved

### 12.1 Task: Explain `@SpringBootApplication` in One Minute

> "It combines three annotations. `@SpringBootConfiguration` makes the class a configuration class. `@ComponentScan` finds my own components in this package and below. `@EnableAutoConfiguration` reads the list of auto-configuration classes from `AutoConfiguration.imports` in every JAR. Each of them has conditions, such as `@ConditionalOnClass` and `@ConditionalOnMissingBean`. So if Tomcat and Spring MVC are on the classpath, I get a `DispatcherServlet` and an embedded Tomcat, and if I define my own bean, Boot steps back. With `--debug` I can see which conditions matched."

### 12.2 Task: Find Six Problems

```java
@RestController
public class PatientCtrl {
    @Autowired PatientRepository repo;

    @GetMapping("/getPatient")
    public PatientEntity getPatient(@RequestParam Long id) {
        try {
            return repo.findById(id).get();
        } catch (Exception e) {
            return null;
        }
    }

    @RequestMapping("/deletePatient")
    public String delete(Long id) {
        repo.deleteById(id);
        return "Deleted successfully";
    }
}
```

| # | Problem | Better |
|---|---|---|
| 1 | Verbs in the URL | `GET /patients/{id}`, `DELETE /patients/{id}` |
| 2 | Returns the entity | A response DTO |
| 3 | The exception is swallowed: a missing patient and a broken database both give **200 with an empty body** | Throw `PatientNotFoundException`, handle it centrally → 404 |
| 4 | `@RequestMapping` without a method: a **GET** can delete. A crawler or a preloading browser is enough | `@DeleteMapping` |
| 5 | Field injection, and the controller talks to the repository directly | Constructor injection and a service |
| 6 | "Deleted successfully" as text, status 200 | 204 without a body |

### 12.3 Task: Which Status Code?

| Situation | Answer | Reason |
|---|---|---|
| Birth date in the future | 400 | Invalid input |
| Wrong password at login | 401 | Not authenticated |
| A nurse opens the salary list | 403 | Known, but not allowed |
| Discharging a patient twice | 409 | Contradicts the state |
| Creating a report that takes 5 minutes | 202 + a URL to check the status | Accepted, not finished |
| The lab system does not answer in time | 504 or 503 | Not the fault of the client |
| Deleting a patient that does not exist | 404, or 204 | Both are defensible: 204 says "it is gone, as you wanted". Choose one and be consistent |
| Searching a ward without patients | **200** with an empty list | An empty result is not an error |

### 12.4 Task: Return CSV or JSON From One Endpoint

Instead of two methods, teach Spring a new format with an `HttpMessageConverter`:

```java
record Bed(int no, String ward) {}

@Component class CsvConverter extends AbstractHttpMessageConverter<List<?>> {
    CsvConverter() { super(new MediaType("text", "csv")); }
    protected boolean supports(Class<?> c) { return List.class.isAssignableFrom(c); }
    protected List<?> readInternal(Class<? extends List<?>> c, HttpInputMessage m) { throw new HttpMessageNotReadableException("write only", m); }
    protected void writeInternal(List<?> rows, HttpOutputMessage out) throws IOException {
        var sb = new StringBuilder();
        for (Object row : rows) {
            var line = new StringJoiner(",");
            for (var c : row.getClass().getRecordComponents())
                try { var m = c.getAccessor(); m.setAccessible(true); line.add(String.valueOf(m.invoke(row))); } catch (ReflectiveOperationException e) { throw new IOException(e); }
            sb.append(line).append('\n');
        }
        out.getBody().write(sb.toString().getBytes());
    }
}
@RestController class BedController { @GetMapping("/beds") List<Bed> beds() { return List.of(new Bed(1, "ICU"), new Bed(2, "OPD")); } }
```
**Requests and responses**:
```http
GET /beds
Accept: application/json
→ 200 OK   application/json
[{"no":1,"ward":"ICU"},{"no":2,"ward":"OPD"}]

GET /beds
Accept: text/csv
→ 200 OK   text/csv
1,ICU
2,OPD
```

The controller did not change. That is what content negotiation is for.

### 12.5 Task: Debug Checklist

| Symptom | Check |
|---|---|
| 404 for a controller that exists | Package scanned? `@RestController`? Context path? Slash at the end? |
| 405 | Wrong HTTP method; a browser address bar always sends GET |
| 415 | `Content-Type: application/json` missing |
| 400 without a message | Set `logging.level.org.springframework.web=DEBUG`, or handle `HttpMessageNotReadableException` |
| All fields of the DTO are `null` | `@RequestBody` forgotten, or the names in the JSON differ |
| Validation does not run | `@Valid` forgotten, or the validation starter is missing |
| Port 8080 already in use | Another instance is running; `server.port=0` or stop it |
| Property is ignored | Wrong profile, wrong indentation, or overridden from outside (3.2) |

### 12.6 Task: Make POST Safe to Repeat

**Problem**: the client sends "admit patient", the network fails before the answer arrives, and the client sends it again. **Solution**: the client creates a random key once and sends it with every attempt.

```java
record Stored(int status, Object body) {}

@Component class IdempotencyStore {
    private final Map<String, CompletableFuture<Stored>> done = new ConcurrentHashMap<>();      // production: a table with a unique key

    Stored once(String key, Supplier<Stored> work) {
        var mine = new CompletableFuture<Stored>();
        var other = done.putIfAbsent(key, mine);                      // atomic: only one thread gets null
        if (other != null) return other.join();                       // a repetition, or a parallel request: use its result
        try { var r = work.get(); mine.complete(r); return r; }
        catch (RuntimeException e) { done.remove(key); mine.completeExceptionally(e); throw e; }      // a failed attempt may be repeated
    }
}
@RestController class AdmissionController {
    private final IdempotencyStore store; private final AtomicInteger ids = new AtomicInteger();
    AdmissionController(IdempotencyStore store) { this.store = store; }

    @PostMapping("/admissions") ResponseEntity<Object> admit(@RequestHeader("Idempotency-Key") String key, @RequestBody Map<String, String> in) {
        var r = store.once(key, () -> new Stored(201, Map.of("admissionId", ids.incrementAndGet())));
        return ResponseEntity.status(r.status()).body(r.body());
    }
}
```
**Requests and responses**:
```http
POST /admissions {"patient":"Asha"}
Idempotency-Key: k-1
→ 201 Created   application/json
{"admissionId":1}

POST /admissions {"patient":"Asha"}
Idempotency-Key: k-1
→ 201 Created   application/json
{"admissionId":1}

POST /admissions {"patient":"Ravi"}
Idempotency-Key: k-2
→ 201 Created   application/json
{"admissionId":2}
```

In a real system, the key is stored in the **same transaction** as the admission, and old keys are deleted after a day or so.

### 12.7 Task: PATCH — "Missing" Is Not "null"

`{"phone": null}` should delete the phone number. `{}` should leave it alone. With a normal DTO, both arrive as `null`. A `Map` or a `JsonNode` keeps the difference:

```java
@RestController class ContactController {
    private String phone = "9876543210", email = "asha@example.com";

    @PatchMapping("/contact") Map<String, Object> patch(@RequestBody Map<String, String> changes) {
        for (String k : changes.keySet()) if (!Set.of("phone", "email").contains(k)) throw new ResponseStatusException(HttpStatus.BAD_REQUEST);
        if (changes.containsKey("phone")) phone = changes.get("phone");
        if (changes.containsKey("email")) email = changes.get("email");
        var r = new LinkedHashMap<String, Object>(); r.put("phone", phone); r.put("email", email);
        return r;
    }
}
```
**Requests and responses**:
```http
PATCH /contact {"email":"new@example.com"}
→ 200 OK   application/json
{"phone":"9876543210","email":"new@example.com"}

PATCH /contact {"phone":null}
→ 200 OK   application/json
{"phone":null,"email":"new@example.com"}

PATCH /contact {}
→ 200 OK   application/json
{"phone":null,"email":"new@example.com"}

PATCH /contact {"role":"ADMIN"}
→ 400 Bad Request   application/json
```

There are two standard formats for this: *JSON Merge Patch* (RFC 7396), which is what this code does, and *JSON Patch* (RFC 6902), a list of operations.

### 12.8 Task: A Safe File Upload

```java
@RestController class DocumentController {
    private static final Set<String> ALLOWED = Set.of("application/pdf", "text/plain");
    private final Path root = Files.createTempDirectory("docs");
    DocumentController() throws IOException {}

    @PostMapping("/documents") ResponseEntity<Map<String, String>> upload(@RequestParam MultipartFile file) throws IOException {
        if (file.isEmpty()) throw new ResponseStatusException(HttpStatus.BAD_REQUEST);
        if (!ALLOWED.contains(file.getContentType())) throw new ResponseStatusException(HttpStatus.UNSUPPORTED_MEDIA_TYPE);
        String id = UUID.nameUUIDFromBytes(file.getBytes()).toString();          // our own name, never the client's
        try (var in = file.getInputStream()) { Files.copy(in, root.resolve(id), StandardCopyOption.REPLACE_EXISTING); }
        return ResponseEntity.status(HttpStatus.CREATED).body(new TreeMap<>(Map.of("id", id, "name", Path.of(file.getOriginalFilename()).getFileName().toString())));
    }
}
```
**Requests and responses**:
```http
POST /documents file=@../../etc/report.txt hello
Content-Type: multipart/form-data; boundary=XX
→ 201 Created   application/json
{"id":"5d41402a-bc4b-3a76-b971-9d911017c592","name":"report.txt"}
```

1. **Own file name** on disk; the original name is only information, without its path.
2. **Size limits** by configuration.
3. **Allowed types**. The `Content-Type` comes from the client and can be a lie, so for sensitive systems check the first bytes too, and run a virus scan.
4. Store files **outside** the web root, or in object storage, and not in the application's container.

### 12.9 Task: Tell the Story of One Request

Practise this aloud, in about 90 seconds, for `POST /api/v1/patients`:

> "Tomcat accepts the connection and takes a thread from its pool. The request passes the **filters**: correlation ID, then security. The **`DispatcherServlet`** asks the **`HandlerMapping`** which method is responsible, runs the **interceptors**, and the **`HandlerAdapter`** prepares the arguments. For `@RequestBody`, Jackson converts the JSON to my DTO, and because of `@Valid` the constraints are checked. If that fails, a `MethodArgumentNotValidException` goes to my **`@RestControllerAdvice`**, and the client gets 400 with the list of errors.
>
> Otherwise the controller calls the **service**. That is a proxy, so a transaction starts. The service checks the business rules, and the **repository** saves the patient. The transaction commits, the service returns a response DTO, and the controller returns a `ResponseEntity` with **201** and the `Location` header. Jackson writes the JSON, the interceptors and filters finish in reverse order, and the thread goes back to the pool."

If you can tell this without stopping, you have answered about ten separate interview questions.

---

## 13. Common Mistakes & Anti-Patterns

### Mistake 1: Forgetting `@Valid`

```java
record P(@NotBlank String name) {}
@RestController class C { @PostMapping("/p") String add(@RequestBody P p) { return "saved '" + p.name() + "'"; } }      // ❌ no @Valid
```
**Requests and responses**:
```http
POST /p {"name":""}
→ 200 OK   text/plain;charset=UTF-8
saved ''
```

There is no warning. ✅ Write one test per endpoint that sends invalid data.

### Mistake 2: `@NotNull` for Text

`@NotNull String name` accepts `""` and `"   "`. ✅ Use `@NotBlank` for text and `@NotEmpty` for collections.

### Mistake 3: Returning 200 for Errors

```java
@GetMapping("/{id}") Map<String, Object> get(@PathVariable long id) {
    return Map.of("success", false, "message", "not found");        // ❌ status 200
}
```

Caches, monitoring, retries and clients all look at the **status**. ✅ Use the correct code.

### Mistake 4: Showing Internal Details

`e.getMessage()` or a stack trace in the response tells an attacker table names, paths and versions. ✅ Log the details with a correlation ID, and return a neutral text with the same ID.

### Mistake 5: Business Logic in the Controller

Rules in a controller cannot be reused by a scheduled job or a message listener, and their tests need HTTP. ✅ The controller translates between HTTP and Java, and nothing else.

### Mistake 6: `@EnableWebMvc` in Spring Boot

It switches off Boot's MVC configuration (section 5.4). ✅ Only implement `WebMvcConfigurer`.

### Mistake 7: Defining a New `ObjectMapper`

```java
record V(LocalDate day) {}
@Configuration class Json { @Bean ObjectMapper mapper() { return new ObjectMapper(); } }           // ❌ replaces Boot's prepared one
@RestController class C { @GetMapping("/v") V v() { return new V(LocalDate.of(2024, 3, 15)); } }
```
**Requests and responses**:
```http
GET /v
→ 500 Internal Server Error   application/json
{"timestamp":1710496800000,"status":500,"error":"Internal Server Error","path":"/v"}
```

The `java.time` module is missing now. ✅ Use `spring.jackson.*` properties or a `Jackson2ObjectMapperBuilderCustomizer` bean, which change the prepared mapper instead of replacing it.

### Mistake 8: Many `@Value` Fields for One Topic

Six `@Value("${mail…}")` in three classes have no validation and no overview. ✅ One `@ConfigurationProperties` record.

### Mistake 9: Swallowing Exceptions in the Controller

`catch (Exception e) { return null; }` hides the bug and gives the client a success. ✅ Let exceptions rise to the `@RestControllerAdvice`.

### Mistake 10: Consuming the Body in a Filter

A filter that reads `request.getInputStream()` for logging leaves nothing for `@RequestBody`, which then fails with 400. ✅ Wrap the request with `ContentCachingRequestWrapper` and read the copy **after** the chain. In healthcare, better do not log bodies at all.

---

## 14. Interview Questions & Answers

### Category A: Spring Boot Fundamentals (20 Questions)

---

**Q1 🟢: What is Spring Boot, and why is it used?**

**Answer**: A layer on top of Spring Framework that removes most of the setup. It offers starters with matching versions, auto-configuration, an embedded server and production features such as health checks. You get a running application with very little configuration, and you can still override everything.

---

**Q2 🟢: What does `@SpringBootApplication` contain?**

**Answer**: `@SpringBootConfiguration` (a `@Configuration`), `@EnableAutoConfiguration` and `@ComponentScan` for the package of the class and below.

---

**Q3 🟡: How does auto-configuration work?**

**Answer**: `@EnableAutoConfiguration` loads class names from `META-INF/spring/…AutoConfiguration.imports` in all JARs. These are configuration classes with conditions, for example `@ConditionalOnClass` and `@ConditionalOnMissingBean`. They are evaluated after the user's beans, so my own bean always has priority.

---

**Q4 🟡: How do you disable or override an auto-configuration?**

**Answer**: Override it by defining your own bean of the type. Disable it with `@SpringBootApplication(exclude = X.class)` or `spring.autoconfigure.exclude`. Often a property is enough.

---

**Q5 🟢: What is a starter?**

**Answer**: A dependency that brings a set of libraries for one purpose, with tested versions. `spring-boot-starter-web` brings Spring MVC, Jackson and Tomcat. The auto-configuration then reacts to these libraries.

---

**Q6 🔴: How would you write your own starter?**

**Answer**: A library with an `@AutoConfiguration` class, `@ConditionalOnMissingBean` on its beans, a `@ConfigurationProperties` class for settings, and the class name in the `AutoConfiguration.imports` file. I test it with `ApplicationContextRunner`. The name is `xyz-spring-boot-starter`.

---

**Q7 🟢: What is the difference between `application.properties` and `application.yml`?**

**Answer**: The same content in another format. YAML is hierarchical and better for lists, but sensitive to indentation, and `@PropertySource` cannot read it. If both exist in one place, `.properties` wins.

---

**Q8 🟡: In which order does Spring Boot read configuration?**

**Answer**: From strongest to weakest: command line, system properties, environment variables, files outside the JAR, files inside the JAR, `@PropertySource`, defaults. Profile-specific files beat general ones. The idea is that the outside beats the inside.

---

**Q9 🟡: What is the difference between `@Value` and `@ConfigurationProperties`?**

**Answer**: `@Value` injects one value and supports SpEL. `@ConfigurationProperties` binds a whole group to a typed object, with relaxed names, nested objects, conversion to `Duration`, and validation at startup.

---

**Q10 🟡: What is relaxed binding?**

**Answer**: One property can be written in several styles: `max-beds`, `maxBeds`, or `HOSPITAL_MAXBEDS` as an environment variable. Boot maps all of them to the same field.

---

**Q11 🟢: How do profiles work in Spring Boot?**

**Answer**: `application-prod.yml` is loaded in addition to `application.yml` when the profile `prod` is active, and its values win. You activate a profile with `spring.profiles.active`, usually as an environment variable.

---

**Q12 🟢: What is Actuator? Which endpoints do you know?**

**Answer**: Endpoints for monitoring: `/health`, `/info`, `/metrics`, `/loggers`, `/env`, `/beans`, `/threaddump`. By default only `/health` is available over HTTP. The others must be exposed explicitly and protected.

---

**Q13 🟡: What is the difference between `CommandLineRunner` and `ApplicationRunner`?**

**Answer**: Both run after the context is ready. `CommandLineRunner` receives the raw `String...`, `ApplicationRunner` receives parsed `ApplicationArguments` with options and values.

---

**Q14 🟡: What changed from Spring Boot 2 to 3?**

**Answer**: Java 17 is the minimum, `javax.*` became `jakarta.*`, and Spring Framework 6 is underneath. `WebSecurityConfigurerAdapter` is gone, `spring.factories` is no longer used for auto-configuration, Sleuth was replaced by Micrometer Tracing, and there is support for native images and `ProblemDetail`.

---

**Q15 🟡: What does Spring Boot DevTools do?**

**Answer**: It restarts the application automatically when classes change, using a second class loader for your code, so that the libraries need not be loaded again. It also refreshes the browser and disables template caches. In a packaged JAR it is inactive.

---

**Q16 🟡: What is inside an executable Spring Boot JAR?**

**Answer**: `BOOT-INF/classes` with my code, `BOOT-INF/lib` with all dependencies including Tomcat, and Spring Boot's loader. The manifest starts `JarLauncher`, which can read JARs inside a JAR and then calls my main class.

---

**Q17 🟡: How can you replace the embedded Tomcat?**

**Answer**: Exclude `spring-boot-starter-tomcat` from the web starter and add the starter for Jetty or Undertow. Auto-configuration detects the server on the classpath.

---

**Q18 🟡: What is graceful shutdown?**

**Answer**: When the application gets the stop signal, it accepts no new requests but finishes the running ones, up to a time limit (`spring.lifecycle.timeout-per-shutdown-phase`, 30 seconds by default). It is set with `server.shutdown=graceful` and is the default since Boot 3.4. Without it, a deployment cuts off users in the middle of a request.

---

**Q19 🟡: How do you keep passwords out of the configuration files?**

**Answer**: The file contains only a placeholder such as `${DB_PASSWORD}`. The value comes from an environment variable or a secret store such as Vault. I give no default, so that a missing secret stops the startup. A password that was committed to Git must be changed, because the history keeps it.

---

**Q20 🔴: Two libraries define the same bean name. What happens in Spring Boot?**

**Answer**: Boot forbids overriding bean definitions by default, so the start fails with `BeanDefinitionOverrideException` and names both places. I rename one bean. `spring.main.allow-bean-definition-overriding=true` would hide the problem, and the winner would depend on the loading order.

### Category B: Spring MVC and Requests (15 Questions)

---

**Q21 🟢: What is the `DispatcherServlet`?**

**Answer**: The front controller of Spring MVC. It receives all requests and delegates: `HandlerMapping` finds the method, `HandlerAdapter` calls it, a message converter writes the JSON or a view is rendered, and exception resolvers handle errors.

---

**Q22 🟡: Describe the path of a request through Spring MVC.**

**Answer**: Filters → `DispatcherServlet` → `HandlerMapping` → interceptor `preHandle` → `HandlerAdapter` resolves the arguments and calls the controller → the return value is converted to JSON, or a `ViewResolver` finds a view → `postHandle`, `afterCompletion` → back through the filters.

---

**Q23 🟢: What is the difference between `@Controller` and `@RestController`?**

**Answer**: `@RestController` is `@Controller` plus `@ResponseBody`. In a `@Controller`, a returned `String` is a view name. In a `@RestController`, the return value is the body.

---

**Q24 🟢: What is the difference between `@PathVariable` and `@RequestParam`?**

**Answer**: `@PathVariable` takes a part of the path, `/patients/7`, and identifies a resource. `@RequestParam` takes a query or form parameter, `?ward=ICU`, for filters and options, with `required` and `defaultValue`.

---

**Q25 🟢: What does `@RequestBody` do?**

**Answer**: It converts the body of the request into an object through an `HttpMessageConverter`, for JSON with Jackson. Unreadable JSON gives 400, a wrong content type 415.

---

**Q26 🟡: What is the difference between `@RequestBody` and `@ModelAttribute`?**

**Answer**: `@RequestBody` converts one document, usually JSON. `@ModelAttribute` binds separate name=value pairs from the query string or a form to the properties of an object.

---

**Q27 🟡: What is content negotiation?**

**Answer**: Choosing the format of the response. The client sends `Accept`, and Spring looks for a converter that can write the object in this type. If there is none, the answer is 406. For the request body, `Content-Type` counts, and the error is 415.

---

**Q28 🟡: What happens if a JSON contains a field that the DTO does not have?**

**Answer**: In Spring Boot it is ignored, because Boot switches off `FAIL_ON_UNKNOWN_PROPERTIES`. A plain `ObjectMapper` throws `UnrecognizedPropertyException`. I can make it strict with a property or with `@JsonIgnoreProperties(ignoreUnknown = false)`.

---

**Q29 🟡: When do you use `ResponseEntity`?**

**Answer**: When I need control over the status or the headers, for example 201 with `Location`, 204, or a download. If it is always 200 with a body, I return the DTO directly.

---

**Q30 🟢: What is the difference between 401 and 403?**

**Answer**: 401: not authenticated, there is no valid login. 403: authenticated, but without the permission.

---

**Q31 🟡: Which status do you return for creating, deleting and for a duplicate?**

**Answer**: Creating: 201 with the `Location` header. Deleting: 204. A duplicate: 409 Conflict. An asynchronous job: 202.

---

**Q32 🟡: Why should you not return JPA entities from a controller?**

**Answer**: New columns would become visible automatically, the API would depend on the database schema, lazy relationships cause extra queries or exceptions, and bidirectional relationships cause endless recursion. DTOs avoid all four, and for input they prevent mass assignment.

---

**Q33 🟡: How do you implement PATCH correctly?**

**Answer**: The problem is to distinguish a missing field from an explicit `null`. I read the body as a `Map` or `JsonNode`, change only the fields that are present, allow only known names, and validate the result. The formats JSON Merge Patch and JSON Patch are standards for this.

---

**Q34 🔴: What is an `ETag`?**

**Answer**: A version mark of a resource. With `If-None-Match` the client asks whether its copy is still valid, and gets 304 if so. With `If-Match` on an update, the server refuses with 412 if somebody else has changed the resource, which prevents lost updates.

---

**Q35 🔴: A client sends the same POST twice because of a timeout. How do you avoid two records?**

**Answer**: The client sends a unique `Idempotency-Key` header. The server stores the key with the result, protected by a unique constraint, and returns the stored result for a repeated key. Alternatively, a natural unique key such as the MRN with a unique constraint gives 409.

### Category C: Validation and Errors (10 Questions)

---

**Q36 🟢: What is the difference between `@NotNull`, `@NotEmpty` and `@NotBlank`?**

**Answer**: `@NotNull`: not `null`, but `""` is allowed. `@NotEmpty`: not `null` and length > 0, also for collections. `@NotBlank`: text with at least one character that is not a space.

---

**Q37 🟡: What is the difference between `@Valid` and `@Validated`?**

**Answer**: `@Valid` is standard and also descends into nested objects. `@Validated` is from Spring, supports groups, and on a class it switches on validation of method parameters.

---

**Q38 🟡: How do you create a custom validation annotation?**

**Answer**: An annotation with `@Constraint(validatedBy = …)` and the three attributes `message`, `groups`, `payload`, plus a class that implements `ConstraintValidator<Annotation, Type>` with `isValid`. `null` should count as valid, because `@NotNull` is responsible for that.

---

**Q39 🟡: What is `BindingResult`?**

**Answer**: A parameter directly after the validated object that receives the errors. Then Spring does not throw, and the method decides. It is common in form processing; in REST APIs I prefer global handling.

---

**Q40 🟢: How do you handle exceptions globally?**

**Answer**: With a `@RestControllerAdvice` class and `@ExceptionHandler` methods that map each exception to a status and a uniform error body, plus one handler for `Exception` that logs the details and returns a neutral 500.

---

**Q41 🟡: What is the difference between `@ControllerAdvice` and `@RestControllerAdvice`?**

**Answer**: The second one also contains `@ResponseBody`, so return values are written as JSON. Besides exception handlers, an advice can contain `@InitBinder` and `@ModelAttribute` methods for all controllers.

---

**Q42 🔴: Which exception handler is chosen when several match?**

**Answer**: First, handlers in the controller itself. Then the advice classes in `@Order`: the first class with any matching handler is used. Within a class, the closest exception type wins.

---

**Q43 🔴: Does `@ControllerAdvice` catch exceptions from filters?**

**Answer**: No. Filters run outside the `DispatcherServlet`. Such an exception ends at the container's error page. In a filter, I write the error response myself or delegate to the `HandlerExceptionResolver`.

---

**Q44 🟡: What is `ProblemDetail`?**

**Answer**: Spring 6's class for the standard error format RFC 9457: `type`, `title`, `status`, `detail`, `instance`, and own properties, with the content type `application/problem+json`.

---

**Q45 🟡: Validation of a `@Service` method gives status 500. Why?**

**Answer**: With `@Validated` on the class, a proxy throws `ConstraintViolationException`, which Spring MVC does not know as a client error. I add an `@ExceptionHandler` that maps it to 400.

### Category D: Filters, Interceptors and Operation (8 Questions)

---

**Q46 🟡: What is the difference between a filter and an interceptor?**

**Answer**: A filter belongs to the servlet container, sees every request before the `DispatcherServlet` and may replace request and response. An interceptor belongs to Spring MVC, runs around the controller and knows the handler method. Security and CORS are filters; checks on controller annotations are interceptors.

---

**Q47 🟡: What are the three methods of `HandlerInterceptor`?**

**Answer**: `preHandle`, before the controller, where `false` stops the request; `postHandle`, after the controller but only if there was no exception; and `afterCompletion`, always at the end, for cleanup.

---

**Q48 🟡: In which order do filters, interceptors and aspects run?**

**Answer**: Filter → interceptor `preHandle` → aspect → controller, and back in reverse. Several filters are sorted with `@Order`.

---

**Q49 🔴: Why `OncePerRequestFilter` and not simply `Filter`?**

**Answer**: A request can pass the chain more than once, for example with a forward to `/error` or an asynchronous dispatch. `OncePerRequestFilter` marks the request and runs only once, and it already casts to `HttpServletRequest`.

---

**Q50 🟡: What is CORS, and where do you configure it?**

**Answer**: A browser rule that blocks JavaScript calls to another origin unless the server allows it with `Access-Control-Allow-Origin`. In Spring: `@CrossOrigin`, `addCorsMappings` in `WebMvcConfigurer`, or in the security configuration. It is no protection for the API, because other clients ignore it.

---

**Q51 🟡: How many requests can a Spring Boot application process in parallel?**

**Answer**: By default Tomcat has 200 worker threads. The practical limit is usually the connection pool, with 10 connections by default, or a slow remote service. On Java 21, virtual threads remove the thread limit, but not the limit of the database.

---

**Q52 🟡: How do you secure a file upload?**

**Answer**: Limit the size, allow only certain types, generate my own file name, store it outside the web root, and scan it. The name and the content type sent by the client must not be trusted.

---

**Q53 🔴: `@Async` in a controller loses the correlation ID in the logs. Why?**

**Answer**: MDC is stored in a `ThreadLocal`, and the asynchronous method runs in another thread. A `TaskDecorator` on the executor can copy the MDC map before the task and clear it afterwards.

### Category E: Predict the Output (10 Questions)

---

**Q54 🟢: Predict the output — a returned `String`:**
```java
@Controller class Home { @GetMapping("/home") @ResponseBody String home() { return "index"; } }
```
**Answer**:
```http
GET /home
→ 200 OK   text/plain;charset=UTF-8
index
```

With `@ResponseBody` the text is the body. Without it, Spring would look for a view called `index`.

---

**Q55 🟡: Predict the output — two properties:**
```java
@SpringBootApplication class App { @Bean CommandLineRunner r(@Value("${x:1}") int x, @Value("${y:${x:5}}") int y) { return a -> System.out.println(x + " " + y); } }
SpringApplication.run(App.class, "--x=7");
```
**Answer**:
```
7 7
```

`y` is not set, so its default is used, and the default is itself a placeholder for `x`.

---

**Q56 🔴: Predict the output — which bean?**
```java
@AutoConfiguration class Auto { @Bean @ConditionalOnMissingBean Duration limit() { return Duration.ofSeconds(1); } }
@Configuration class Mine { @Bean Duration myLimit() { return Duration.ofSeconds(9); } }
new org.springframework.boot.test.context.runner.ApplicationContextRunner()
        .withConfiguration(AutoConfigurations.of(Auto.class)).withUserConfiguration(Mine.class)
        .run(c -> System.out.println(c.getBeansOfType(Duration.class)));
```
**Answer**:
```
{myLimit=PT9S}
```

`@ConditionalOnMissingBean` compares the **type** (the return type of the method) and not the name. A `Duration` exists already, so the default bean is not created.

---

**Q57 🟡: Predict the output — status codes:**
```java
@RestController class Q { @PostMapping("/q") @ResponseStatus(HttpStatus.CREATED) void add(@RequestBody Map<String, Integer> m) { if (m.get("n") < 0) throw new ResponseStatusException(HttpStatus.BAD_REQUEST); } }
```
**Answer**:
```http
POST /q {"n":1}
→ 201 Created

POST /q {"n":-1}
→ 400 Bad Request   application/json

POST /q {}
→ 500 Internal Server Error   application/json

GET /q
→ 405 Method Not Allowed   application/json
```

The third request causes a `NullPointerException` when unboxing, and an unhandled exception is a 500.

---

**Q58 🔴: Predict the output — validation of a list:**
```java
record Item(@NotBlank String name) {}
record Order1(@NotEmpty List<Item> items) {}
@RestController class O { @PostMapping("/orders") String add(@Valid @RequestBody Order1 o) { return "ok " + o.items().size(); } }
```
**Answer**:
```http
POST /orders {"items":[]}
→ 400 Bad Request   application/json

POST /orders {"items":[{"name":""}]}
→ 200 OK   text/plain;charset=UTF-8
ok 1
```

The list is not empty, so the second request passes. The elements are checked only with `List<@Valid Item>`.

---

**Q59 🟡: Predict the output — handler priority:**
```java
@RestController class R { @GetMapping("/r") String r() throws Exception { throw new java.io.FileNotFoundException("x"); } }
@RestControllerAdvice class H {
    @ExceptionHandler(Exception.class) String a() { return "Exception"; }
    @ExceptionHandler(IOException.class) String b() { return "IOException"; }
}
```
**Answer**:
```http
GET /r
→ 200 OK   text/plain;charset=UTF-8
IOException
```

`FileNotFoundException` extends `IOException`, which is closer than `Exception`. The order in the source code does not matter. The status is 200, because neither handler sets one. This is a frequent mistake.

---

**Q60 🔴: Predict the output — an interceptor that returns `false`:**
```java
@Configuration class W implements WebMvcConfigurer {
    public void addInterceptors(InterceptorRegistry r) {
        r.addInterceptor(new HandlerInterceptor() { public boolean preHandle(HttpServletRequest q, HttpServletResponse s, Object h) { return q.getParameter("ok") != null; } });
    }
}
@RestController class Z { @GetMapping("/z") String z() { return "z"; } }
```
**Answer**:
```http
GET /z?ok=1
→ 200 OK   text/plain;charset=UTF-8
z

GET /z
→ 200 OK
```

`false` means: "I have handled the response myself". Since nothing was written, the client sees an empty **200**. Set a status before you return `false`.

---

**Q61 🟡: Predict the output — JSON of a class:**
```java
class Person { public String name = "Asha"; private int age = 30; private String city = "Pune"; public String getCity() { return city; } public boolean isActive() { return true; } }
System.out.println(new ObjectMapper().writeValueAsString(new Person()));
```
**Answer**:
```
{"name":"Asha","city":"Pune","active":true}
```

Jackson uses public fields and getters. `age` has neither, so it is missing. `isActive()` becomes `active`.

---

**Q62 🟡: Predict the output — profile and default:**
```java
@Configuration class Cfg { @Bean @Profile("dev") String a() { return "dev"; } @Bean @Profile("default") String b() { return "default"; } }
@SpringBootApplication class App {}
System.out.println(SpringApplication.run(App.class).getBeansOfType(String.class).values());
System.out.println(SpringApplication.run(App.class, "--spring.profiles.active=prod").getBeansOfType(String.class).values());
```
**Answer**:
```
[default]
[]
```

The profile `default` is active only if **no** profile is set. With `prod`, neither bean exists.

---

**Q63 🔴: Predict the output — a primitive parameter:**
```java
@RestController class N { @GetMapping("/n") String n(@RequestParam(required = false) int size) { return "size " + size; } }
```
**Answer**:
```http
GET /n?size=3
→ 200 OK   text/plain;charset=UTF-8
size 3

GET /n
→ 500 Internal Server Error   application/json
```

`null` cannot be converted to `int`. Spring throws an `IllegalStateException`, so the client gets a 500 although it did nothing wrong. Use `Integer` or `defaultValue`.

---

> [!TIP]
> **Day 14 Completion Checklist** ✅
> - [ ] Can explain `@SpringBootApplication` and auto-configuration in one minute
> - [ ] Know six `@Conditional…` annotations
> - [ ] Know where the list of auto-configurations is stored, and what changed in Boot 3
> - [ ] Know which configuration source wins
> - [ ] Can write a validated `@ConfigurationProperties` record
> - [ ] Know the important Actuator endpoints and their risks
> - [ ] Can draw the path of a request through Spring MVC
> - [ ] Know all annotations for reading a request
> - [ ] Can choose the right status code for 12 situations
> - [ ] Can explain why entities do not belong in the API
> - [ ] Know the difference between `@NotNull`, `@NotEmpty` and `@NotBlank`
> - [ ] Can write a custom constraint
> - [ ] Know the exceptions of the three kinds of validation
> - [ ] Can build a global exception handler with `ProblemDetail`
> - [ ] Know which handler wins, and why filters are not covered
> - [ ] Can compare filter, interceptor and AOP, with the order
> - [ ] Can explain CORS and the preflight request
> - [ ] Have built the E-Chart API and can explain every decision
> - [ ] Can predict the output for every question in Category E

---

**Tomorrow (Day 15)**: Spring Data JPA, Hibernate & Transactions — entity mapping, relationships, the N+1 problem, the persistence context, repositories and queries, and `@Transactional` with propagation and isolation 🚀
