# 📘 Day 30 — Confidence Day

**Duration**: ~4 hours, then rest
**Goal**: Today brings no new topics. You polish your introduction and your project, prepare documents and technology, research the company, warm up with easy exercises, and go to bed early.

---

## 📑 Table of Contents

1. [The Plan for Today](#1-the-plan-for-today)
2. [The Final Introduction](#2-the-final-introduction)
   - 2.1 Build the Final Version · 2.2 Three Openings · 2.3 Record and Listen · 2.4 Speaking Exercises · 2.5 Words That Are Hard to Say · 2.6 The First Two Minutes · 2.7 Three Complete Versions
3. [The Project in 3 and 7 Minutes](#3-the-project-in-3-and-7-minutes)
   - 3.1 One Card Is Enough · 3.2 The Drawing in 60 Seconds · 3.3 Twenty Follow-Up Questions · 3.4 "Show Me Some Code" · 3.5 The Other Two Projects · 3.6 Rate Yourself · 3.7 Three Topics to Offer
4. [Logistics](#4-logistics)
   - 4.1 Résumé · 4.2 Documents · 4.3 Technology for Video · 4.4 The Way to the Office · 4.5 Plan B
5. [Company Research](#5-company-research)
   - 5.1 The Template · 5.2 A Filled-In Example · 5.3 Read the Advertisement · 5.4 "Why Do You Want to Join Us?" · 5.5 Four Types of Companies
6. [Calm Before the Interview](#6-calm-before-the-interview)
7. [During and After the Interview](#7-during-and-after-the-interview)
8. [Warm-Up: Thirty Easy Exercises](#8-warm-up-thirty-easy-exercises)
   - 8.1 Java · 8.2 Streams · 8.3 Spring · 8.4 SQL · 8.5 Find the Bug · 8.6 Repair Four Queries
9. [Ten Topics That Almost Always Come Up](#9-ten-topics-that-almost-always-come-up)
10. [True or False? 40 Statements](#10-true-or-false-40-statements)
11. [A Friendly Interview in 20 Minutes](#11-a-friendly-interview-in-20-minutes)
12. [Common Mistakes (10)](#12-common-mistakes)
13. [Interview Questions & Answers (60+)](#13-interview-questions--answers)

> [!IMPORTANT]
> Blanks (`____`) are for your own facts. Fill them in on a **private copy**, not in this repository. Examples about companies and people are invented.

> [!NOTE]
> The outputs come from running the code on Java 21 (Spring examples: Spring Boot 3.3; SQL results: SQLite with the practice tables of Days 11 and 12).

---

## 1. The Plan for Today

| Time | What | Result |
|---|---|---|
| 60 min | Introduction | A recording that you like |
| 60 min | Project in 3 and 7 minutes | One card, one drawing |
| 30 min | Documents and technology | Everything tested, folder ready |
| 30 min | Company research | One filled-in page per company |
| 45 min | Warm-up (section 8) | The feeling: "I can do this" |
| Evening | Nothing | Sleep |

**The most important rule**: if you notice a gap today, write it on a slip of paper and **do not** study it. One evening does not close a gap, but it can take away your calm. In the interview, you can say: "I have not used this in depth yet."

**What you have done in 29 days** – read this if you become nervous:

```java
var days = new LinkedHashMap<String, Integer>();
days.put("Java and concurrency", 10);
days.put("SQL", 2);
days.put("Spring", 4);
days.put("Microservices", 2);
days.put("Algorithms", 2);
days.put("Patterns and design", 2);
days.put("HR and projects", 2);
days.put("Mock interviews and revision", 5);
days.forEach((k, v) -> System.out.printf("%-30s %s%n", k, "■".repeat(v)));
System.out.println(days.values().stream().mapToInt(Integer::intValue).sum()
        + " days, more than 50 questions each");
```
**Output**:
```
Java and concurrency           ■■■■■■■■■■
SQL                            ■■
Spring                         ■■■■
Microservices                  ■■
Algorithms                     ■■
Patterns and design            ■■
HR and projects                ■■
Mock interviews and revision   ■■■■■
29 days, more than 50 questions each
```

---

## 2. The Final Introduction

### 2.1 Build the Final Version

You know the structure from Day 23. Today you decide on **one** version. Write only key words, not sentences:

| Part | Time | My key words |
|---|---|---|
| Who I am | 10 s | `____` years, Java backend, `____` |
| What I do now | 40 s | Healthcare, Spring Boot, SQL Server, my area `____` |
| What I am proud of | 35 s | `____`, with a number that I can explain |
| Why I am here | 25 s | `____` from their advertisement |
| Last sentence | 5 s | "I am looking forward to your questions." |

**A model** (about 100 seconds):

> "Good morning. I am a Java backend developer with `____` years of experience at Cognizant.
>
> At the moment I work on an application for hospitals. It accompanies patients from admission to discharge. We use Spring Boot, JPA and SQL Server. My area is `____`, from the REST interface down to the database.
>
> What I like most is finding out why something is slow or goes wrong. For example, `____`. The result was `____`. Before that, I worked on a system for working hours and on reports for a supply chain, mostly in SQL. I still benefit from this today, because many problems in the backend are in fact problems in the database.
>
> Your advertisement says that `____`. This is exactly the direction in which I want to develop, and that is why I applied.
>
> I am looking forward to your questions."

**Check each sentence**: is it true? Can I answer a question about it? Does it say something that is not in the résumé in the same words?

### 2.2 Three Openings

The first sentence depends on who is sitting there:

| Listener | Emphasis | First sentence after the greeting |
|---|---|---|
| HR | Person, reason, clear words | "I build the part of the software that you don't see: the calculations, the rules and the data." |
| Developer | Technology, problems | "I work with Spring Boot and SQL Server, mostly on transactions and slow queries." |
| Manager | Result, responsibility | "I am responsible for the module `____` that about `____` nurses use every day." |

The rest stays the same. You only need to practise one version and three first sentences.

### 2.3 Record and Listen

1. Record it once. **Do not listen yet.** Record it a second time.
2. Listen to the second one. Note three things that are good. Really three.
3. Note **one** thing that you want to change.
4. Third recording. Finished. Do not make a tenth.

Many people find their own voice unpleasant. This is normal: you usually hear it through the bones of the head too, and on a recording you don't. Other people only know the version on the recording.

| Listen for | Good sign |
|---|---|
| Speed | You can write down the key words while listening |
| End of the sentence | The voice goes down, not up as in a question |
| Pauses | One short one after each part |
| Filler words | At most five |
| Length | 1:45 to 2:15 |

This small program counts filler words, if your phone turns the recording into text:

```java
// your text
String text = "So basically I work on, um, a hospital application and actually my part is, um, the admission. Basically it is Spring Boot.";
var fillers = List.of("um", "basically", "actually", "so", "like", "you know");
var found = new TreeMap<String, Long>();
for (String f : fillers) {
    long n = java.util.regex.Pattern.compile("\\b" + f + "\\b", java.util.regex.Pattern.CASE_INSENSITIVE)
            .matcher(text).results().count();
    if (n > 0) found.put(f, n);
}
System.out.println(found + ", together " + found.values().stream().mapToLong(x -> x).sum() + " in "
        + text.split(" ").length + " words");
```
**Output**:
```
{actually=1, basically=2, so=1, um=2}, together 6 in 22 words
```

**The remedy for "um"** is not concentration, but a pause. Close your mouth and breathe. What feels long to you is a short moment for the listener.

### 2.4 Speaking Exercises

Five minutes, best standing up:

1. **Hum** for 30 seconds, then yawn. This loosens the voice.
2. Read a paragraph of this page aloud, **exaggeratedly slowly**.
3. Say your first sentence five times and stress a different word each time.
4. Say the introduction to somebody, or to the mirror. Look into the eyes when you say your name and the last sentence.
5. Say it once while tidying up. If it works on the side, it is firmly in your memory.

### 2.5 Words That Are Hard to Say

Say each word aloud three times. Hesitating at a technical term sounds like not knowing it.

| Word | Roughly like this |
|---|---|
| cache | "kash" (not "catch" and not "ka-shay") |
| queue | "kyoo" |
| deque | "deck" |
| tuple | "too-pul" or "tup-pul" |
| SQL | "S-Q-L" or "sequel" – both are fine, stay with one |
| NGINX | "engine X" |
| Kubernetes | "koo-ber-NET-eez" |
| PostgreSQL | "POST-gres-Q-L" |
| idempotent | "eye-dem-POH-tent" |
| asynchronous | "ay-SIN-kruh-nus" |
| hierarchy | "HIGH-er-ar-kee" |
| schema | "SKEE-ma" |
| Hibernate | "HIGH-ber-nate" |
| JWT | "jot" or "J-W-T" |

### 2.6 The First Two Minutes

Before the first question, there is small talk. It has a purpose: both sides get used to each other's voice.

> **Interviewer**: Good morning, can you hear me well?
>
> **You**: Good morning, `____`. Yes, very well. Can you hear and see me too?
>
> **Interviewer**: Yes, perfect. How are you?
>
> **You**: Fine, thank you. I have been looking forward to our conversation. And you?
>
> **Interviewer**: Good, thanks. Shall we start? Please introduce yourself.
>
> **You**: Gladly.

No jokes about the weather are needed. A smile, the name of the other person, one complete sentence. That is enough.

### 2.7 One Person, Three Complete Versions

So that you hear the difference: the same content, about 45 seconds each.

**For HR:**

> "Good morning, my name is `____`. I am a software developer and have worked for `____` years on programs that nurses and doctors use every day. My part is what you don't see on the screen: the rules, the calculations and the data. What I enjoy most is when something that used to be annoying suddenly simply works. I am looking for a position where I can develop new services, and that is why your advertisement caught my attention."

**For a developer:**

> "Hello, I'm `____`, backend, `____` years. Spring Boot, JPA, SQL Server, a layered application with an external signature service. I spend most of the time on transactions, on interfaces and on queries that are slower than they should be. Last time it was `____`. You work with events, which I only know from callbacks and from studying. I am curious about how you do it."

**For a manager:**

> "Good morning, I'm `____`. In our hospital application, I look after the module `____`. That means: I talk to the testers and the client about what is needed, build it, and take care of it when something goes wrong. In the last year, `____` was the most important result. I like taking responsibility for something from the idea to operation, and I understood your advertisement in this way."

**Notice**: no version is untrue, none lists technologies, and each one ends with **them**, not with you.

---

## 3. The Project in 3 and 7 Minutes

The full texts are in Day 24, sections 3.2 and 3.3. Today you make them short enough to keep in your head.

### 3.1 One Card Is Enough

Write a card the size of a postcard:

```
 ┌───────────────────────────────────────────────────────────┐
 │ HEALTHCARE                                                │
 │ 1 For whom?    nurses, doctors: admission → discharge     │
 │ 2 Built how?   browser → Spring Boot (3 layers) → SQL Srv │
 │                + electronic signature (callback)          │
 │ 3 My part      ____________________                       │
 │ 4 Example      problem ________ → solution ________       │
 │ 5 Result       ____________________                       │
 │ 6 Offer        "signature, transactions, or search?"      │
 └───────────────────────────────────────────────────────────┘
```

**3 minutes** = lines 1 to 6, each in two or three sentences.
**7 minutes** = the same six lines, plus the drawing for line 2, one request step by step, a second example, and one decision with an alternative.

So you only learn **one** text. The long version is the short one with four extensions:

| Extension | Begins with |
|---|---|
| Drawing | "I'll quickly draw how it fits together." |
| One request | "Let me take one example: a nurse admits a patient." |
| Second example | "Another point where I learned a lot was …" |
| Decision | "We had to choose between `____` and `____`." |

Practise the transition: tell the short version, let somebody interrupt you after line 2 with "How is it built exactly?", and add the drawing.

### 3.2 The Drawing in 60 Seconds

Set the timer. Draw five boxes and four arrows, and speak:

```
   ①              ②                                ③
 Browser ──────► Spring Boot ───────────────────► SQL Server
          JSON   controller → service → repository
                          │        ▲
                    send  ▼        │ callback
                       ④ Signature service

 ⑤ around everything: login (filter), logs, tests
```

Three attempts, then it works without thinking. If you draw online: test **today** which tool you use (a simple one is enough), or hold paper up to the camera.

### 3.3 Twenty Follow-Up Questions

Cover the right-hand column. One sentence is enough, the interviewer will ask further.

| # | Question | Model answer in one sentence |
|---|---|---|
| 1 | How large was the team? | "`____` people: `____` in the backend, `____` in the frontend, `____` testers." |
| 2 | How long have you been there? | "Since `____`." |
| 3 | What did you do on your first day? | "I got the application running and corrected a small bug." |
| 4 | How large is the database? | "`____` tables, the largest with about `____` rows." |
| 5 | Which Java version? | "`____`. I know the newer features from my preparation." |
| 6 | Why no microservices? | "One team, one database, one release. The advantages would not have been worth the effort." |
| 7 | How do you release? | "Every `____` weeks, first to the test environment, then production." |
| 8 | How do you test? | "Unit tests for the rules, a few with the database, and the testers go through the processes." |
| 9 | What happens in case of an error? | "Clear message for the user, details in the log, and an ID to search for." |
| 10 | Where is the transaction? | "At the service method that contains the complete operation." |
| 11 | Two nurses save at the same time? | "The version number shows it. The second one gets a message and sees the new state." |
| 12 | How do you protect patient data? | "Login, roles, check for each patient, logging of access, no data in the logs." |
| 13 | What was slow? | "`____`. The reason was `____`." |
| 14 | How did you find it? | "First measured, then looked at the execution plan." |
| 15 | What did you decide yourself? | "`____`." |
| 16 | What was your biggest mistake? | "`____`. Since then, I `____`." |
| 17 | What do you not like about the system? | "`____`, and I would solve it like this: `____`." |
| 18 | What would happen with ten times the load? | "First the database would become the bottleneck: indexes, cache, then a copy for reading." |
| 19 | How do you work with the testers? | "I show them early what has changed, and they tell me the cases I forget." |
| 20 | What did you learn there? | "`____`." |

If you can fill in numbers 1, 2, 4, 5, 7, 13, 15 and 16, you are prepared for almost every conversation about the project.

### 3.4 "Show Me Some Code"

Sometimes you are asked to write a typical piece of your project. Have **one** ready that you can write from memory and that shows several things at once:

```java
@SpringBootApplication class App { }
record AdmitRequest(@NotBlank String name, @NotBlank String ward) { }
record AdmitResponse(long id, String name, String ward) { }
class WardFull extends RuntimeException { WardFull(String w) { super("ward " + w + " has no free bed"); } }

@Service class AdmissionService {
    // in the project: a repository
    private final Map<String, Integer> free = new ConcurrentHashMap<>(Map.of("ICU", 1, "ER", 5));
    private final AtomicLong ids = new AtomicLong();
    AdmitResponse admit(AdmitRequest r) {
        Integer left = free.computeIfPresent(r.ward(), (w, n) -> n - 1);
        if (left == null || left < 0) {
            free.computeIfPresent(r.ward(), (w, n) -> 0);
            throw new WardFull(r.ward());
        }
        return new AdmitResponse(ids.incrementAndGet(), r.name(), r.ward());
    }
}
@RestController @RequestMapping("/admissions") class AdmissionController {
    private final AdmissionService service;
    AdmissionController(AdmissionService service) { this.service = service; }
    @PostMapping ResponseEntity<AdmitResponse> admit(@Valid @RequestBody AdmitRequest r) {
        var a = service.admit(r);
        return ResponseEntity.created(URI.create("/admissions/" + a.id())).body(a);
    }
}
@RestControllerAdvice class Errors {
    @ExceptionHandler ProblemDetail full(WardFull e) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT, e.getMessage());
    }
}
```
**Requests and responses**:
```http
POST /admissions {"name":"Asha","ward":"ICU"}
→ 201 Created   application/json
{"id":1,"name":"Asha","ward":"ICU"}

POST /admissions {"name":"Ravi","ward":"ICU"}
→ 409 Conflict   application/problem+json
{"type":"about:blank","title":"Conflict","status":409,"detail":"ward ICU has no free bed","instance":"/admissions"}

POST /admissions {"name":"","ward":"ER"}
→ 400 Bad Request   application/json
{"timestamp":"2024-03-15T10:00:00Z","status":400,"error":"Bad Request","path":"/admissions"}
```

**Say while writing**: "The controller only translates between HTTP and Java. The rule is in the service. A full ward is not a server error, therefore 409. The check of the input takes place before my code."

### 3.5 The Other Two Projects

One minute each is enough. Prepare one sentence that connects them to a Java position:

| Project | In one sentence | Connection to the position |
|---|---|---|
| Timesheet and attendance | "PL/SQL packages calculate hours and overtime from the times of coming and going." | "I learned to write down rules exactly and to test the edges: midnight, breaks, missing entries." |
| Supply Chain Central Tower | "Tables and stored procedures for reports about stock and deliveries." | "I learned to read execution plans. I still use this for JPA queries." |

> **Interviewer**: So you have done a lot of SQL. Are you a database person?
>
> **You**: I am a backend developer who is not afraid of the database. In my current project, I spend most of the time with Java. But if a page is slow, I can find out myself whether it is because of the query.

### 3.6 Rate Yourself

Tell the 3-minute version one last time and tick:

- [ ] The first sentence says **what** the application is for, without technology
- [ ] Somebody without technical knowledge would have understood the first 30 seconds
- [ ] "I" occurs at least five times
- [ ] One problem, one solution, one result
- [ ] Under 3:30 minutes
- [ ] The last sentence offers the listener a choice

> [!TIP]
> **From Your Project**: today is the last chance to remove a sentence that you cannot defend. Go through the story bank and cross out everything where you would hope that nobody asks. A smaller true story carries you better than a large one.

### 3.7 Three Topics to Offer – and What Comes Then

At the end of the short version, you offer three topics. Whoever offers something must be able to stand the next five minutes. Practise these three conversations aloud. Replace them if your topics are different.

**Topic 1: the transactions**

> **Interviewer**: Then tell me something about the transactions.
>
> **You**: For an admission, three things must happen: create the stay, occupy the bed, prepare the first assessment. Either all or none.
>
> **Interviewer**: What if the bed was occupied one second earlier?
>
> **You**: Then the update of the bed changes no row. I see this from the number, throw an exception, and everything is undone.
>
> **Interviewer**: Show me.

```java
class Hospital {
    final Map<Integer, String> beds = new TreeMap<>(Map.of(7, "free"));
    final List<String> stays = new ArrayList<>();
    void admit(String name, int bed) {
        // in the project, the database does this
        var before = new TreeMap<>(beds); int stayCount = stays.size();
        try {
            stays.add(name);
            if (!beds.replace(bed, "free", name)) throw new IllegalStateException("bed " + bed + " is taken");
        } catch (IllegalStateException e) {
            beds.clear();
            beds.putAll(before);
            while (stays.size() > stayCount) stays.removeLast();
            throw e;
        }
    }
}
var h = new Hospital(); h.admit("Asha", 7);
try { h.admit("Ravi", 7); } catch (IllegalStateException e) { System.out.println(e.getMessage()); }
System.out.println(h.stays + " " + h.beds);
```
**Output**:
```
bed 7 is taken
[Asha] {7=Asha}
```

**Topic 2: the search**

> **Interviewer**: What was slow about the search?
>
> **You**: It searched for a part of the name with a wildcard at the front. An index does not help there, so every row was read.
>
> **Interviewer**: And the solution?
>
> **You**: We asked the nurses. They always type the beginning of the last name. So the wildcard at the front could go, and an index was enough.

```sql
CREATE TABLE people(id INTEGER PRIMARY KEY, last_name TEXT COLLATE NOCASE, ward TEXT);
CREATE INDEX ix_name ON people(last_name);
EXPLAIN QUERY PLAN SELECT * FROM people WHERE last_name LIKE '%ra%';
EXPLAIN QUERY PLAN SELECT * FROM people WHERE last_name LIKE 'ra%';
```
**Plan**:
```
SCAN people
SEARCH people USING INDEX ix_name (last_name>? AND last_name<?)
```

The nicest part of this story is not the index, but the question to the users. *An invented example: tell it only if it was similar for you.*

**Topic 3: the signature**

> **Interviewer**: What was difficult about the integration?
>
> **You**: The answer comes much later, sometimes twice, and sometimes in the wrong order.
>
> **Interviewer**: In the wrong order?
>
> **You**: *Signed* can arrive before *delivered*. So each status has a rank, and we only go forwards.

```java
enum Status { SENT, DELIVERED, SIGNED }
class Doc { Status s = Status.SENT; final Set<String> seen = new HashSet<>();
    String on(String messageId, Status next) {
        if (!seen.add(messageId)) return "duplicate";
        if (next.compareTo(s) <= 0) return "too old";
        s = next;
        return "now " + s;
    }
    }
var d = new Doc();
System.out.println(d.on("m2", Status.SIGNED) + ", " + d.on("m1", Status.DELIVERED) + ", "
        + d.on("m2", Status.SIGNED) + " → " + d.s);
```
**Output**:
```
now SIGNED, too old, duplicate → SIGNED
```

**The bridge back**: after each topic, finish with one sentence that leads back to the position: "I assume that with your events, the same questions about order and duplicates come up?"

---

## 4. Logistics

### 4.1 Résumé

Go through it line by line with a pen:

| Check | ☐ |
|---|---|
| One to two pages, PDF, file name `Firstname_Lastname_Java.pdf` | ☐ |
| Phone number and e-mail are right; the address sounds professional | ☐ |
| Times without gaps, the same format everywhere | ☐ |
| Each project: purpose, technology, **my** part, result | ☐ |
| Each line begins with a verb: built, reduced, tested | ☐ |
| Every technology listed: can I talk about it for five minutes? If not → remove it | ☐ |
| Spelling: Spring Boot, JavaScript, MySQL, GitHub, PostgreSQL | ☐ |
| Read by a second person | ☐ |

| Weak line | Strong line |
|---|---|
| "Responsible for backend development" | "Built the REST interfaces of the admission module with Spring Boot" |
| "Worked on performance" | "Reduced the search from `____` to `____` with a suitable index" |
| "Good knowledge of testing" | "Wrote unit tests with JUnit 5 and Mockito for the calculation rules" |

Spelling mistakes in technology names are noticed first by developers. A small check:

```java
var right = List.of("Spring Boot", "JavaScript", "MySQL", "GitHub", "PostgreSQL", "Hibernate", "JUnit",
        "SQL Server", "Mockito");
// the skills line from your résumé
String cv = "Springboot, Hibernate, JUNIT, MySql, Github, Javascript, Mockito";
for (String s : cv.split(",\\s*")) {
    String key = s.replace(" ", "").toLowerCase();
    right.stream().filter(r -> r.replace(" ", "").toLowerCase().equals(key) && !r.equals(s)).findFirst()
            .ifPresent(r -> System.out.println(s + " → " + r));
}
```
**Output**:
```
Springboot → Spring Boot
JUNIT → JUnit
MySql → MySQL
Github → GitHub
Javascript → JavaScript
```

### 4.2 Documents

Prepare a folder, on paper **and** digital:

| Document | Paper | Digital | ☐ |
|---|---|---|---|
| Résumé, 3 copies | ✔ | PDF | ☐ |
| Identity document | Original | – | ☐ |
| Degree and certificates | Copies | PDF | ☐ |
| Letters from present and former employers | Copies | PDF | ☐ |
| Last three payslips (only show them if asked, usually at the end) | – | PDF | ☐ |
| Advertisement and invitation | Printed | ✔ | ☐ |
| Paper and two pens | ✔ | – | ☐ |

Store the digital copies in a private, protected place, **never** in a public repository. Send documents with sensitive data only when you know who gets them and what for. A serious company does not ask for bank details, passwords or money before the contract.

### 4.3 Technology for Video

**Today**, not five minutes before:

| Test | How |
|---|---|
| Link | Open it. Does the program have to be installed? |
| Camera | At eye level: put books under the laptop |
| Light | From the front. A window behind you makes your face dark |
| Sound | Record and listen. A simple headset is better than the built-in microphone |
| Internet | Best by cable. Have the phone ready as a second connection |
| Screen sharing | Try it once. On macOS, a permission and a restart of the program may be needed |
| IDE | Empty project open, font size 16 or more, a test run done |
| Name | The displayed name is your real name |
| Notifications | Off, also on the phone |
| Battery | Power supply plugged in |

**Prepare an empty project** in which `Hello` already runs. In a live task, nobody wants to watch a build tool downloading something:

```java
System.out.println("ready, Java " + Runtime.version().feature());
```
**Output**:
```
ready, Java 21
```

### 4.4 The Way to the Office

- Look up the route **and** an alternative. Plan 30 minutes more than the map says.
- Be in the building ten minutes early, not half an hour.
- Name and phone number of the contact person on paper, in case the phone is empty.
- Clothes ready the evening before: clean, comfortable, one level better than their everyday style.
- Eat something light. Take water with you.
- Be friendly to everybody, also at the reception. People talk.

### 4.5 Plan B

| What if … | Then |
|---|---|
| The internet fails | Dial in with the phone, and send a message: "I am back in two minutes" |
| The program does not start | Join in the browser. Phone number of the contact person ready |
| You are late | Call **before** the agreed time, and give a new time |
| You are ill | Cancel early and suggest two new times. Better than a weak interview with a fever |
| The interviewer does not come | Wait 10 minutes, then write a friendly message |
| Noise at home | Apologize once, mute when you are not speaking |

**A message for the emergency**, ready to copy:

> "Hello `____`, my internet connection has just failed. I am dialling in again with my phone and will be back in a few minutes. My number is `____`. I apologize."

---

## 5. Company Research

30 minutes per company are enough. You do not have to know everything, but **three things** must be right: what they do, what they are looking for, and why you fit.

### 5.1 The Template

Copy it for each company:

| Question | Where to look | My notes |
|---|---|---|
| What does the company sell, and to whom? | Website: products, about us | `____` |
| How large, since when, where? | Website, business press | `____` |
| Important customers or sectors | References, case studies | `____` |
| Technology | Advertisements (also others), tech blog, talks | `____` |
| News from the last six months | News, press | `____` |
| What do employees say? | Review sites: look for patterns, not for single opinions | `____` |
| Who is interviewing me? | Invitation; a look at the professional profile is normal | `____` |
| Which three requirements are most important? | Advertisement: at the top or repeated | `____` |
| Why do **I** want to go there? | – | `____` |
| My three questions for them | Day 29, section 7.5 | `____` |

**Handle reviews with care**: a single angry entry says little. Ten entries about the same topic (for example overtime) are a reason for a neutral question: "How do you plan releases, and how often is there work in the evening?"

### 5.2 A Filled-In Example

*MedTrack Systems is an invented company.*

| Question | Notes |
|---|---|
| Product | Software for the logistics of hospitals: medicines, beds, devices |
| Size | About 400 people, three places |
| Customers | Hospitals, two large pharmacies |
| Technology | Java 17, Spring Boot, Kafka, PostgreSQL, AWS |
| News | New product for tracking devices |
| Reviews | Good team, often short-term changes of plan |
| Interviewer | Team lead of the backend, writes about tests |
| Requirements | Spring Boot, SQL, own responsibility |
| Why? | I know hospitals from the user side, and want to work with events |
| Questions | How do changes of plan come about? Who operates the services? |

**What you make of it:**

| Finding | Use in the interview |
|---|---|
| Customers are hospitals | Tell the healthcare project first |
| Kafka, not known in practice | Say it yourself: "I know Kafka from studying. We solved the same problem with callbacks and a table." |
| Team lead writes about tests | Have an example of a test ready |
| Changes of plan | Neutral question at the end |

### 5.3 Read the Advertisement

Compare the requirements with your résumé. Words that you really know should be written there **in the same way**:

```java
// your own texts
String ad = "java spring boot kafka postgresql docker rest junit aws",
        cv = "java spring boot jpa rest sql junit docker plsql";
var need = new TreeSet<>(List.of(ad.split(" "))); var have = new TreeSet<>(List.of(cv.split(" ")));
var both = new TreeSet<>(need); both.retainAll(have); var open = new TreeSet<>(need); open.removeAll(have);
System.out.printf("covered %d of %d: %s%nprepare a sentence for: %s%n", both.size(), need.size(), both, open);
```
**Output**:
```
covered 6 of 9: [boot, docker, java, junit, rest, spring]
prepare a sentence for: [aws, kafka, postgresql]
```

For each open word, a sentence of the form *what I know – what is similar – how I would start*:

| Open | Sentence |
|---|---|
| Kafka | "Not in production yet. I know topics, groups and offsets, and why receivers must be idempotent. I had this last problem with callbacks." |
| PostgreSQL | "I work with SQL Server. The language is almost the same. I would first look at the differences in locking and in the execution plans." |
| AWS | "So far, others have operated our servers. I know what EC2, S3 and RDS are for, and I would like to learn more." |

**Do not** add words to the résumé that you do not know. The interviewer will ask about exactly these.

### 5.4 "Why Do You Want to Join Us?"

Three sentences: **something specific about them – something about me – the connection.**

> "You are building software for hospital logistics, and with the new product for tracking devices you work a lot with events. I have been working for hospitals for `____` years, and know how annoying it is when a device cannot be found. I would like to bring this knowledge with me and at the same time learn how systems with events are built."

**The test**: replace the name of the company with another one. If the answer still fits, it is too general.

> **Interviewer**: What do you find less good about us?
>
> **You**: From outside, I cannot judge that properly. I read several times that plans change at short notice. How do you deal with that in the team?

### 5.5 Four Types of Companies

The same person, but a different emphasis:

| Type | They value | Tell first | Ask |
|---|---|---|---|
| IT service company | Different projects, dealing with customers, reliability | Three projects in three fields, contact with the client | "How are people assigned to projects?" |
| Product company | Depth, responsibility over years | A module that you looked after for a long time | "How do you decide what is built next?" |
| Start-up | Speed, breadth, initiative | Something you built or solved alone | "What must work in six months?" |
| Bank, insurance, health | Correctness, traceability, security | Transactions, audit entries, tests | "How does a change get into production?" |

**One experience, four emphases** (*electronic signature*):

- *Service company*: "I coordinated with the customer which documents are signed."
- *Product company*: "I improved the module over several releases."
- *Start-up*: "I read the documentation, built a first version in two weeks, and showed it."
- *Bank*: "Each status is recorded, and no message is processed twice."

All four are true at the same time, if you experienced them. You only choose what comes first.

> **Interviewer** *(start-up)*: With us, everything changes every week. Does that suit you?
>
> **You**: I am used to fixed releases, so it would be a change. What appeals to me is seeing quickly whether something is used. What stays the same with you when everything changes?

---

## 6. Calm Before the Interview

### 6.1 What Nervousness Is

The heart beats faster, the hands get cold, thoughts race. The body is preparing for something important. It is the same reaction as with **joy**, only with a different name. Many people find it helpful to say to themselves: "I am excited, because it matters to me."

A little tension is useful. Only too much of it blocks you. And: you feel it far more than others see it.

### 6.2 Three Exercises That Work in Two Minutes

**Breathing 4–6**: breathe in through the nose for 4 seconds, out through the mouth for 6 seconds. Ten times. The long breath out has a calming effect.

```java
int in = 4, out = 6, rounds = 10;
System.out.printf("%d rounds: %d seconds, %.0f breaths per minute%n", rounds, rounds * (in + out),
        60.0 / (in + out));
```
**Output**:
```
10 rounds: 100 seconds, 6 breaths per minute
```

**Feet on the floor**: feel both feet, lower the shoulders, look at three things in the room and name them. This brings your thoughts back from *what if* to *now*.

**The film**: close your eyes and go through the interview as it goes **well**: the greeting, your first sentence, a difficult question and how you calmly say "Let me think for a moment", the goodbye. Imagine the difficult part too, and how you deal with it.

### 6.3 Answers to Your Own Thoughts

| Thought | Answer |
|---|---|
| "I don't know enough." | "Nobody knows everything. They want to see how I think." |
| "What if I have a blackout?" | "Then I say: 'One moment, please.' I have a sentence for that." |
| "The others are better." | "I don't know the others. I only know my own preparation." |
| "This is my only chance." | "It is one conversation. There are more companies than I can apply to." |
| "They will notice that I am nervous." | "Yes, perhaps. Most interviewers have sat here themselves." |
| "I should quickly read about Kubernetes." | "No. I should go to bed." |

If fear regularly keeps you from sleeping or from going to interviews at all, it is a good idea to talk to somebody about it: friends, a doctor or a counsellor. This is nothing unusual.

### 6.4 The Evening Before

```
 18:00  folder, clothes, technology ready
 18:30  tell the introduction once, the project once – and stop
 19:00  eat, go for a walk, do something nice
 21:30  screens off, set two alarms
 22:30  sleep
```

Did you sleep badly? This happens to many people before important days. One short night has less effect than you fear, and the tension wakes you up by itself.

### 6.5 The Morning

| Time before | What |
|---|---|
| 2 hours | Get up, move, breakfast, coffee as always (not more) |
| 60 min | Two or three easy exercises from section 8. **No new topic** |
| 30 min | Look at the card, the drawing and the three questions for them |
| 15 min | Technology, water, toilet |
| 5 min | Breathing 4–6, stand up straight, smile |
| 0 | "Good morning, `____`." |

---

## 7. During and After the Interview

### 7.1 Sentences for Difficult Moments

Learn these ten by heart. In a stressful moment, you do not have to look for words:

| Moment | Sentence |
|---|---|
| Not understood acoustically | "The connection was bad for a moment. Could you repeat the question?" |
| Not understood in content | "Do you mean … or rather …?" |
| Need time | "Good question. Let me think for a moment." |
| Lost the thread | "Let me start again. The core is …" |
| Only half known | "I am sure about this part: … I am not sure whether …" |
| Not known | "I have not worked with that. I would assume that …" |
| Wrong answer noticed | "I have to correct myself: …" |
| Hint received | "Ah, so the point is …" |
| Interrupted | Stop and listen. "Yes, exactly. Then I will go straight to …" |
| Question too personal | "I would prefer to keep that private. Is it important for the position?" |

### 7.2 Reading Signals

| Signal | Possible meaning | Your reaction |
|---|---|---|
| Asks many follow-up questions | Interest | Go deeper |
| Looks at the clock, types | Answer too long, or writes notes | Finish the sentence, offer a choice |
| Is silent after your answer | Thinks, or tests | Stay quiet, do not add anything |
| "Interesting …" | Everything possible | Do not interpret |
| Tells a lot about the team | Often a good sign | Ask a question |

Signals are unreliable. Many people think afterwards that it went badly and receive an offer, and the other way round.

### 7.3 The Last Two Minutes

> "Thank you for the conversation. I liked the part about `____` best. The task fits what I am looking for. What are the next steps, and by when can I expect an answer?"

### 7.4 Directly Afterwards

Ten minutes, before you forget it:

| Note | Content |
|---|---|
| Questions that were asked | `____` |
| Where I hesitated | `____` |
| What went well | `____` |
| What I promised | `____` |
| Names | `____` |
| Promised date | `____` |

**A thank-you message** on the same or next day, short:

> "Hello `____`, thank you for the pleasant conversation today. I found it exciting how you `____`. This strengthened my interest in the position. I am happy to answer further questions. Kind regards, `____`"

### 7.5 If the Answer Is No

It is disappointing, and you may be annoyed for an evening. Then remember: often there was one position and several suitable people. A rejection says *not here and now*, and not *not good enough*.

> "Thank you for letting me know, even though I would have been pleased about a different answer. Could you tell me one point that I could improve? I would be glad to stay in contact."

| After the interview | Question for yourself |
|---|---|
| Failed in the first call | Do salary, place and time fit my applications? |
| Failed in the technical round | Which **one** topic was missing? |
| Failed in the last round | Often a close decision. Continue in the same way |
| No answer | Ask once, then continue |

### 7.6 If the Answer Is Yes

Say thank you, be pleased, and ask for the offer in writing. Do **not** accept immediately and do not resign before the contract is signed. The checklist is in Day 23, section 4.5.

### 7.7 Between Two Interviews

Stay warm with 30 minutes a day, no more:

| Day | 30 minutes |
|---|---|
| Monday | Two coding problems from Day 29, section 5.3 |
| Tuesday | Three SQL queries on paper |
| Wednesday | One round of rapid fire (Day 28, section 10) |
| Thursday | Tell the project aloud |
| Friday | The questions from the last interview |
| Weekend | Free |

### 7.8 An Example From the Invitation to the Day After

| When | What | Written down |
|---|---|---|
| Monday | Invitation for Thursday, video, two developers | Confirmed on the same day, asked about the length and the content |
| Tuesday | 30 minutes of research | One page, three questions |
| Wednesday, 17:00 | Technology test with a friend | The headset was muted. Good that it was not five minutes before |
| Wednesday, 18:30 | Introduction and project told once | Stopped |
| Thursday, 9:00 | Three warm-up exercises | – |
| Thursday, 10:00 | Interview, 70 minutes | – |
| Thursday, 11:15 | Notes | "Hesitated at `REQUIRES_NEW`; the question about the search went very well" |
| Thursday, 16:00 | Thank-you message | Four sentences |
| Friday | Read about `REQUIRES_NEW` for 20 minutes | One page for the gap |
| The following Friday | No answer yet, date has passed | Friendly question |

**The confirmation of the invitation:**

> "Hello `____`, thank you for the invitation. I confirm the appointment on `____` at `____`. Could you tell me how long the conversation will take, and whether there will be a coding task? I am looking forward to it. Kind regards, `____`"

Asking about the content is not a weakness. Most companies gladly tell you.

---

## 8. Warm-Up: Thirty Easy Exercises

These exercises are **easy on purpose**. The aim is not to learn, but to get your hands moving and to feel that it works. Two minutes each. Do ten today and three on the morning of the interview.

### 8.1 Java

**1. Reverse a text**

Without `reverse()`.

```java
String s = "admission", r = "";
for (char c : s.toCharArray()) r = c + r;
System.out.println(r + " " + new StringBuilder(s).reverse().toString().equals(r));
```
**Output**:
```
noissimda true
```

For long texts, `StringBuilder`, because `+` creates a new text each time.

**2. Palindrome**

Ignore spaces and upper case.

```java
Predicate<String> palindrome = t -> {
    String s = t.replaceAll("[^A-Za-z0-9]", "").toLowerCase();
    int i = 0, j = s.length() - 1;
    while (i < j) if (s.charAt(i++) != s.charAt(j--)) return false;
    return true;
};
System.out.println(palindrome.test("Never odd or even") + " " + palindrome.test("Java"));
```
**Output**:
```
true false
```

Two pointers from the outside to the inside.

**3. FizzBuzz**

From 1 to 15.

```java
System.out.println(IntStream.rangeClosed(1, 15)
        .mapToObj(i -> i % 15 == 0 ? "FizzBuzz" : i % 3 == 0 ? "Fizz" : i % 5 == 0 ? "Buzz" : ""
        + i).collect(Collectors.joining(" ")));
```
**Output**:
```
1 2 Fizz 4 Buzz Fizz 7 8 Fizz Buzz 11 Fizz 13 14 FizzBuzz
```

First the strictest condition: 15 before 3 and 5.

**4. Largest and second largest number**

In one pass.

```java
int[] a = {4, 9, 2, 9, 7}; int first = Integer.MIN_VALUE, second = Integer.MIN_VALUE;
for (int x : a) if (x > first) { second = first; first = x; } else if (x > second && x < first) second = x;
System.out.println(first + " " + second);
```
**Output**:
```
9 7
```

`x < first` ensures that the second 9 is not counted as second place.

**5. Prime number**

Up to the square root.

```java
IntPredicate prime = n -> n > 1 && IntStream.rangeClosed(2, (int) Math.sqrt(n)).noneMatch(d -> n % d == 0);
System.out.println(IntStream.rangeClosed(1, 30).filter(prime).boxed().toList());
```
**Output**:
```
[2, 3, 5, 7, 11, 13, 17, 19, 23, 29]
```

If there is a divisor, the smaller one is at most the root.

**6. Count characters**

How often does each letter occur?

```java
var n = new TreeMap<Character, Integer>();
for (char c : "assessment".toCharArray()) n.merge(c, 1, Integer::sum);
System.out.println(n);
```
**Output**:
```
{a=1, e=2, m=1, n=1, s=4, t=1}
```

`merge` replaces *is it there? then plus 1, otherwise 1*.

**7. Missing number**

The numbers 1 to n, one is missing.

```java
int[] a = {1, 2, 4, 5}; int n = a.length + 1;
System.out.println(n * (n + 1) / 2 - Arrays.stream(a).sum());
```
**Output**:
```
3
```

The expected sum minus the real one.

**8. Remove duplicates, keep the order**

One line.

```java
System.out.println(new ArrayList<>(new LinkedHashSet<>(List.of("ICU", "ER", "ICU", "OPD", "ER"))));
```
**Output**:
```
[ICU, ER, OPD]
```

`LinkedHashSet` remembers the order of insertion.

**9. Factorial, twice**

With a loop and recursively.

```java
class F {
    static long loop(int n) { long r = 1; for (int i = 2; i <= n; i++) r *= i; return r; }
    static long rec(int n) { return n < 2 ? 1 : n * rec(n - 1); }
}
System.out.println(F.loop(10) + " " + F.rec(10) + " " + F.loop(20) + " " + (F.loop(21) > 0));
```
**Output**:
```
3628800 3628800 2432902008176640000 false
```

From 21 on, `long` is no longer sufficient. Then `BigInteger`.

**10. An immutable class**

As a record with a check.

```java
record Patient(String name, List<String> allergies) {
    Patient {
        if (name == null || name.isBlank()) throw new IllegalArgumentException("name");
        allergies = List.copyOf(allergies);
    }
}
var l = new ArrayList<>(List.of("nuts")); var p = new Patient("Asha", l); l.add("milk");
System.out.println(p + " " + p.equals(new Patient("Asha", List.of("nuts"))));
```
**Output**:
```
Patient[name=Asha, allergies=[nuts]] true
```

The copy protects against changes from outside.

### 8.2 Streams

**11. Filter, transform, collect**

Names of all patients in the ICU, in upper case, sorted.

```java
record P(String name, String ward) { }
var all = List.of(new P("Ravi", "ICU"), new P("Asha", "ICU"), new P("Mia", "ER"));
System.out.println(all.stream().filter(p -> p.ward().equals("ICU")).map(p -> p.name().toUpperCase())
        .sorted().toList());
```
**Output**:
```
[ASHA, RAVI]
```

**12. Group and count**

Patients per ward.

```java
Map<String, Long> n = Stream.of("ICU", "ER", "ICU", "OPD")
        .collect(Collectors.groupingBy(w -> w, TreeMap::new, Collectors.counting()));
System.out.println(n);
```
**Output**:
```
{ER=1, ICU=2, OPD=1}
```

**13. Sum and average**

In one pass.

```java
var s = IntStream.of(1000, 2500, 1500).summaryStatistics();
System.out.println(s.getSum() + " " + Math.round(s.getAverage()) + " " + s.getMax());
```
**Output**:
```
5000 1667 2500
```

**14. Longest word**

With `max`.

```java
System.out.println(Stream.of("bed", "discharge", "ward").max(Comparator.comparingInt(String::length))
        .orElse("none"));
```
**Output**:
```
discharge
```

**15. Flatten lists**

All diagnoses of all patients, each once.

```java
System.out.println(List.of(List.of("flu", "fever"), List.of("fever", "asthma")).stream()
        .flatMap(List::stream).distinct().toList());
```
**Output**:
```
[flu, fever, asthma]
```

**16. Sort by two criteria**

Ward ascending, age descending.

```java
record P(String ward, int age) { }
System.out.println(Stream.of(new P("ICU", 40), new P("ER", 30), new P("ICU", 70))
        .sorted(Comparator.comparing(P::ward).thenComparing(P::age, Comparator.reverseOrder())).toList());
```
**Output**:
```
[P[ward=ER, age=30], P[ward=ICU, age=70], P[ward=ICU, age=40]]
```

### 8.3 Spring

**17. The smallest REST interface**

`GET /hello?name=…` with a default value.

```java
@SpringBootApplication class App { }
@RestController class Hello {
    @GetMapping("/hello") String hello(@RequestParam(defaultValue = "world") String name) {
        return "Hello " + name;
    }
}
```
**Requests and responses**:
```http
GET /hello
→ 200 OK   text/plain;charset=UTF-8
Hello world

GET /hello?name=Asha
→ 200 OK   text/plain;charset=UTF-8
Hello Asha
```

**18. Inject a dependency**

Through the constructor.

```java
@Component class Clocks { String now() { return "08:00"; } }
@Service class Shift {
    private final Clocks clocks;
    Shift(Clocks c) { clocks = c; }
    String start() { return "shift begins at " + clocks.now(); }
}
try (var c = new AnnotationConfigApplicationContext(Clocks.class, Shift.class)) {
    System.out.println(c.getBean(Shift.class).start());
}
```
**Output**:
```
shift begins at 08:00
```

With only one constructor, `@Autowired` is not needed.

**19. Save and find**

An entity with JPA.

```java
tx("", () -> em.persist(new Patient("Asha", "ICU")));
tx("", () -> System.out.println(em.createQuery("select p from Patient p where p.ward = 'ICU'",
        Patient.class).getSingleResult().getName()));
```
**Output**:
```
Asha
```

**20. Turn a missing patient into a 404**

With an exception and an annotation.

```java
@SpringBootApplication class App { }
@ResponseStatus(HttpStatus.NOT_FOUND) class NotFound extends RuntimeException { }
@RestController class Api {
    @GetMapping("/patients/{id}") String one(@PathVariable int id) {
        return Optional.ofNullable(Map.of(1, "Asha").get(id)).orElseThrow(NotFound::new);
    }
}
```
**Requests and responses**:
```http
GET /patients/1
→ 200 OK   text/plain;charset=UTF-8
Asha

GET /patients/2
→ 404 Not Found   application/json
{"timestamp":"2024-03-15T10:00:00Z","status":404,"error":"Not Found","path":"/patients/2"}
```

### 8.4 SQL

**21. All from one department**

With the name of the department.

```sql
SELECT e.name FROM employees e JOIN departments d ON d.id = e.dept_id WHERE d.name = 'IT' ORDER BY e.name;
```
**Result**:

|  name  |
|--------|
| Asha   |
| Bilal  |
| Chitra |

**22. Without a department**

`IS NULL`, not `= NULL`.

```sql
SELECT name FROM employees WHERE dept_id IS NULL;
```
**Result**:

| name |
|------|
| Hari |

**23. Average per department**

Only departments with an average above 70,000.

```sql
SELECT d.name, AVG(e.salary) AS average FROM employees e JOIN departments d ON d.id = e.dept_id GROUP BY d.id, d.name HAVING AVG(e.salary) > 70000 ORDER BY average DESC;
```
**Result**:

|  name   | average  |
|---------|----------|
| IT      | 100000.0 |
| HR      | 72500.0  |
| Finance | 72500.0  |

**24. Second highest salary**

The short version.

```sql
SELECT MAX(salary) AS second FROM employees WHERE salary < (SELECT MAX(salary) FROM employees);
```
**Result**:

| second |
|--------|
| 90000  |

**25. Employee and manager**

Including the person without a manager.

```sql
SELECT e.name, COALESCE(m.name, '–') AS manager FROM employees e LEFT JOIN employees m ON m.id = e.manager_id ORDER BY e.id;
```
**Result**:

|  name  | manager |
|--------|---------|
| Asha   | –       |
| Bilal  | Asha    |
| Chitra | Asha    |
| Dev    | Asha    |
| Esha   | Dev     |
| Farhan | Asha    |
| Gita   | Farhan  |
| Hari   | Asha    |

**26. Number the visits**

The first, second, … visit of each patient.

```sql
SELECT p.name, v.admitted, ROW_NUMBER() OVER (PARTITION BY p.id ORDER BY v.admitted) AS visit FROM patients p JOIN visits v ON v.patient_id = p.id ORDER BY p.id, visit;
```
**Result**:

| name  |  admitted  | visit |
|-------|------------|-------|
| Amit  | 2024-01-05 | 1     |
| Amit  | 2024-02-10 | 2     |
| Amit  | 2024-02-15 | 3     |
| Bina  | 2024-01-20 | 1     |
| Bina  | 2024-03-05 | 2     |
| Carl  | 2023-12-15 | 1     |
| Carl  | 2024-02-01 | 2     |
| Divya | 2024-02-28 | 1     |

**27. Costs per ward**

Sum and number.

```sql
SELECT ward, COUNT(*) AS stays, SUM(bill) AS total FROM visits GROUP BY ward ORDER BY total DESC;
```
**Result**:

| ward | stays | total |
|------|-------|-------|
| ICU  | 2     | 70000 |
| ER   | 2     | 33000 |
| OPD  | 4     | 4700  |

**28. Everybody above the average**

Subquery with one value.

```sql
SELECT name, salary FROM employees WHERE salary > (SELECT AVG(salary) FROM employees) ORDER BY salary DESC, id;
```
**Result**:

|  name  | salary |
|--------|--------|
| Asha   | 120000 |
| Bilal  | 90000  |
| Chitra | 90000  |
| Farhan | 85000  |

**29. Insert, change, delete**

And look at the result.

```sql
CREATE TABLE beds(no INT PRIMARY KEY, ward TEXT);
INSERT INTO beds VALUES (1, 'ICU'), (2, 'ICU'), (3, 'ER');
UPDATE beds SET ward = 'OPD' WHERE no = 2;
DELETE FROM beds WHERE ward = 'ER';
SELECT * FROM beds;
```
**Result**:

| no | ward |
|----|------|
| 1  | ICU  |
| 2  | OPD  |

**30. Undo**

A transaction with `ROLLBACK`.

```sql
CREATE TABLE beds(no INT, ward TEXT);
INSERT INTO beds VALUES (1, 'ICU');
BEGIN;
DELETE FROM beds;
ROLLBACK;
SELECT COUNT(*) AS still_there FROM beds;
```
**Result**:

| still_there |
|-------------|
| 1           |

### 8.5 Find the Bug

Seven short pieces of code. In each one there is **one** error that you now recognize at once.

**Bug 1: the comparison**

```java
Integer a = 1000, b = 1000; String s = new String("ICU");
System.out.println((a == b) + " " + (s == "ICU"));
```
**Output**:
```
false false
```

*Reason*: `==` compares references. For small numbers up to 127, it would even work by chance.

```java
Integer a = 1000, b = 1000; String s = new String("ICU");
System.out.println(a.equals(b) + " " + "ICU".equals(s));
```
**Output**:
```
true true
```

**Bug 2: the forgotten result**

```java
String name = "  asha "; name.strip().toUpperCase();
var price = new BigDecimal("10"); price.add(BigDecimal.ONE);
System.out.println("[" + name + "] " + price);
```
**Output**:
```
[  asha ] 10
```

*Reason*: `String` and `BigDecimal` are immutable. The method returns a new object.

```java
String name = "  asha "; name = name.strip().toUpperCase();
var price = new BigDecimal("10"); price = price.add(BigDecimal.ONE);
System.out.println("[" + name + "] " + price);
```
**Output**:
```
[ASHA] 11
```

**Bug 3: deleting in the loop**

```java
var l = new ArrayList<>(List.of("ICU", "ER", "OPD"));
try {
    for (String w : l) if (w.equals("ICU")) l.remove(w);
} catch (ConcurrentModificationException e) { System.out.println("ConcurrentModificationException"); }
```
**Output**:
```
ConcurrentModificationException
```

*Reason*: The iterator notices that the list has changed behind its back.

```java
var l = new ArrayList<>(List.of("ICU", "ER", "OPD"));
l.removeIf(w -> w.equals("ICU"));
System.out.println(l);
```
**Output**:
```
[ER, OPD]
```

**Bug 4: the swallowed exception**

```java
class Reader { int parse(String s) { try { return Integer.parseInt(s); } catch (Exception e) { return 0; } } }
System.out.println("dose: " + new Reader().parse("5O"));                                     // the letter O
```
**Output**:
```
dose: 0
```

*Reason*: The error is invisible, and a wrong value goes on. With a dose, this would be dangerous.

```java
class Reader {
    int parse(String s) {
        try {
            return Integer.parseInt(s);
        } catch (NumberFormatException e) { throw new IllegalArgumentException("not a dose: '" + s + "'", e); }
    }
}
try { new Reader().parse("5O"); } catch (IllegalArgumentException e) { System.out.println(e.getMessage()); }
```
**Output**:
```
not a dose: '5O'
```

**Bug 5: the integer division**

```java
int occupied = 7, beds = 9;
System.out.println("occupancy " + occupied / beds * 100 + " %");
```
**Output**:
```
occupancy 0 %
```

*Reason*: `7 / 9` is 0 in whole numbers, and only then is it multiplied.

```java
int occupied = 7, beds = 9;
System.out.printf("occupancy %.1f %%%n", occupied * 100.0 / beds);
```
**Output**:
```
occupancy 77.8 %
```

**Bug 6: one step too far**

```java
int[] beds = {3, 5, 2}; int sum = 0;
try {
    for (int i = 0; i <= beds.length; i++) sum += beds[i];
} catch (ArrayIndexOutOfBoundsException e) { System.out.println(e.getMessage()); }
```
**Output**:
```
Index 3 out of bounds for length 3
```

*Reason*: The last index is `length - 1`. If you do not need the index, use the for-each loop.

```java
int[] beds = {3, 5, 2}; int sum = 0;
for (int b : beds) sum += b;
System.out.println(sum);
```
**Output**:
```
10
```

**Bug 7: the old `switch`**

```java
String ward = "ER"; int days = 0;
switch (ward) { case "ICU": days = 7; case "ER": days = 1; case "OPD": days = 0; }
System.out.println(days);
```
**Output**:
```
0
```

*Reason*: Without `break`, it falls through to the next case. The new form with an arrow does not do this.

```java
String ward = "ER";
int days = switch (ward) { case "ICU" -> 7; case "ER" -> 1; default -> 0; };
System.out.println(days);
```
**Output**:
```
1
```

### 8.6 Repair Four Queries

The same with SQL. Say the reason before you read on.

**Query 1: a condition too late**

*Wanted*: All departments with the number of people who earn more than 80,000.

```sql
SELECT d.name, COUNT(e.id) AS n FROM departments d LEFT JOIN employees e ON e.dept_id = d.id WHERE e.salary > 80000 GROUP BY d.id, d.name ORDER BY d.name;
```
**Result**:

|  name   | n |
|---------|---|
| Finance | 1 |
| IT      | 3 |

*Reason*: The `WHERE` removes the departments without a hit. The condition belongs in the `ON`.

```sql
SELECT d.name, COUNT(e.id) AS n FROM departments d LEFT JOIN employees e ON e.dept_id = d.id AND e.salary > 80000 GROUP BY d.id, d.name ORDER BY d.name;
```
**Result**:

|  name   | n |
|---------|---|
| Finance | 1 |
| HR      | 0 |
| IT      | 3 |
| Legal   | 0 |

**Query 2: `NOT IN` and `NULL`**

*Wanted*: Employees who are nobody's manager.

```sql
SELECT COUNT(*) AS n FROM employees WHERE id NOT IN (SELECT manager_id FROM employees);
```
**Result**:

| n |
|---|
| 0 |

*Reason*: Asha has no manager, so there is a `NULL` in the list. Then `NOT IN` is never true.

```sql
SELECT COUNT(*) AS n FROM employees e WHERE NOT EXISTS (SELECT 1 FROM employees x WHERE x.manager_id = e.id);
```
**Result**:

| n |
|---|
| 5 |

**Query 3: `AND` and `OR` without parentheses**

*Wanted*: Stays in the ICU or ER with a bill above 40,000.

```sql
SELECT id, ward, bill FROM visits WHERE ward = 'ICU' OR ward = 'ER' AND bill > 40000 ORDER BY id;
```
**Result**:

| id  | ward | bill  |
|-----|------|-------|
| 101 | ICU  | 70000 |
| 104 | ICU  | NULL  |

*Reason*: `AND` binds more strongly than `OR`. The limit only applies to the ER.

```sql
SELECT id, ward, bill FROM visits WHERE ward IN ('ICU', 'ER') AND bill > 40000 ORDER BY id;
```
**Result**:

| id  | ward | bill  |
|-----|------|-------|
| 101 | ICU  | 70000 |

**Query 4: average with whole numbers**

*Wanted*: The share of employees with a department, in percent.

```sql
SELECT COUNT(dept_id) / COUNT(*) * 100 AS percent FROM employees;
```
**Result**:

| percent |
|---------|
| 0       |

*Reason*: The same error as in Java: 7 / 8 is 0. Begin with `100.0`. (MySQL calculates with decimal places here, SQL Server, PostgreSQL and SQLite do not.)

```sql
SELECT 100.0 * COUNT(dept_id) / COUNT(*) AS percent FROM employees;
```
**Result**:

| percent |
|---------|
| 87.5    |

---

## 9. Ten Topics That Almost Always Come Up

You know all this. Read each answer aloud **once**, look at the picture, and go on. Three minutes per topic. If you would say it differently: even better, use your own words.

### 9.1 `HashMap`

> "A `HashMap` is an array of buckets. The hash code of the key determines the bucket, and `equals` finds the right entry inside. That is why keys need both methods and should not change. From eight entries in a bucket on, it becomes a tree, and when the map is 75 percent full, it doubles."

```
 key ──hashCode()──► index ──► bucket ──equals()──► value
                       0  │ –
                       1  │ [ER|5] → [OPD|2]      collision: list, later tree
                       2  │ [ICU|1]
```

```java
record Bad(String s) { @Override public int hashCode() { return 1; } }                       // allowed, but slow
var m = new HashMap<Bad, Integer>(); for (int i = 0; i < 1000; i++) m.put(new Bad("k" + i), i);
System.out.println(m.size() + " " + m.get(new Bad("k500")));
```
**Output**:
```
1000 500
```

**If they ask further**: not thread-safe → `ConcurrentHashMap`; one `null` key allowed; no order.

### 9.2 Threads and Locks

> "If several threads change the same data, one needs protection: `synchronized` or a lock for several steps, an atomic class for a single number. The best protection is not to share data at all. In practice, I use a pool and do not create threads myself."

```
 NEW ─start()─► RUNNABLE ──► TERMINATED
                 │     ▲
     lock taken  ▼     │      wait(), join(), sleep()
              BLOCKED  └──── WAITING / TIMED_WAITING
```

```java
class Account {
    int balance = 100;
    synchronized boolean take(int n) { if (balance < n) return false; balance -= n; return true; }
}
var a = new Account(); var ok = new AtomicInteger();
try (var pool = Executors.newFixedThreadPool(8)) {
    for (int i = 0; i < 50; i++) pool.submit(() -> { if (a.take(10)) ok.incrementAndGet(); });
}
System.out.println(ok + " withdrawals succeeded, balance " + a.balance);
```
**Output**:
```
10 withdrawals succeeded, balance 0
```

**If they ask further**: deadlock → fixed order; `volatile` → only visibility; virtual threads → many waiting tasks.

### 9.3 Streams

> "A stream has a source, steps in between and an end. The steps only run when the end is called, and each element goes through individually. The source is not changed. I use them for filtering, transforming and grouping. For complicated processes with several results, a loop is more readable."

```
 source ──► filter ──► map ──► sorted ──► toList
            lazy       lazy    lazy       starts everything
```

```java
record Visit(String ward, int bill) { }
var v = List.of(new Visit("ICU", 5000), new Visit("ER", 800), new Visit("ICU", 7000));
Map<String, Integer> total = v.stream().collect(Collectors
        .groupingBy(Visit::ward, TreeMap::new, Collectors.summingInt(Visit::bill)));
System.out.println(total);
```
**Output**:
```
{ER=800, ICU=12000}
```

**If they ask further**: `map` or `flatMap`; `orElse` or `orElseGet`; parallel only with a measurement.

### 9.4 Dependency Injection

> "My class says in the constructor what it needs, and the container hands it in. So the class does not know who creates the object, and in the test I hand in a mock. I use the constructor because the fields can then be `final` and nothing can be missing."

```
 container: create ► inject ► @PostConstruct ► proxy ► in use ► @PreDestroy
```

```java
interface Rates { int perDay(); }
@Component class RealRates implements Rates { public int perDay() { return 1000; } }
@Service class Billing {
    private final Rates rates;
    Billing(Rates r) { rates = r; }
    int bill(int days) { return days * rates.perDay(); }
}
try (var c = new AnnotationConfigApplicationContext(RealRates.class, Billing.class)) {
    System.out.println("container " + c.getBean(Billing.class).bill(3) + ", test "
            + new Billing(() -> 1).bill(3));
}
```
**Output**:
```
container 3000, test 3
```

**If they ask further**: two implementations → `@Qualifier`; scope → singleton, therefore no state.

### 9.5 `@Transactional`

> "Spring puts a proxy in front of my bean. It begins the transaction before the method and commits afterwards. With an unchecked exception, it rolls back. Therefore, a call within the class has no effect, and with checked exceptions I need `rollbackFor`."

```
 caller ──► proxy: BEGIN ──► my method ──► proxy: COMMIT or ROLLBACK
              ▲
              └── a call with this.… does not pass here
```

```java
@Service class Move {
    @Autowired EntityManager em;
    @Transactional public void run(String to) {
        em.find(Patient.class, 1L).setWard(to);
        if (to.equals("FULL")) throw new IllegalStateException();
    }
}
tx("", () -> em.persist(new Patient("Asha", "ER")));
bean(Move.class).run("ICU");
try { bean(Move.class).run("FULL"); } catch (IllegalStateException e) { }
tx("", () -> System.out.println("ward after both calls: " + em.find(Patient.class, 1L).getWard()));
```
**Output**:
```
ward after both calls: ICU
```

**If they ask further**: `REQUIRED` and `REQUIRES_NEW`; keep it short; no external call inside.

### 9.6 REST

> "Addresses name things, the methods say what happens to them. `GET` reads, `POST` creates, `PUT` replaces, `DELETE` removes. The status code tells the caller the result: 2xx worked, 4xx your error, 5xx our error. The server remembers nothing between two requests."

```java
@SpringBootApplication class App { }
@RestController @RequestMapping("/beds") class Beds {
    private final Map<Integer, String> beds = new TreeMap<>(Map.of(1, "free"));
    @GetMapping("/{no}") ResponseEntity<String> one(@PathVariable int no) {
        return ResponseEntity.of(Optional.ofNullable(beds.get(no)));
    }
    @PutMapping("/{no}") ResponseEntity<Void> set(@PathVariable int no, @RequestParam String state) {
        return ResponseEntity.status(beds.put(no, state) == null ? 201 : 204).build();
    }
}
```
**Requests and responses**:
```http
GET /beds/1
→ 200 OK   text/plain;charset=UTF-8
free

PUT /beds/2?state=taken
→ 201 Created

PUT /beds/2?state=taken
→ 204 No Content

GET /beds/9
→ 404 Not Found
```

**If they ask further**: idempotent → `GET`, `PUT`, `DELETE`; 401 or 403; validation with `@Valid`.

### 9.7 N+1

> "One query loads the list, and then for each element another one loads the relation. With 100 patients, these are 101 queries. I notice it in the SQL log. I solve it with `JOIN FETCH`, an entity graph, or by loading only the columns I show."

```java
tx("", () -> {
    for (String n : List.of("Asha", "Ravi")) {
        var p = new Patient(n, "ICU");
        p.addAdmission(new Admission("a"));
        em.persist(p);
    }
});
tx("with JOIN FETCH", () -> em.createQuery("select p from Patient p join fetch p.admissions",
        Patient.class).getResultList().forEach(p -> System.out.println(p.getName() + " " + p.getAdmissions().size())));
```
**Output**:
```
-- with JOIN FETCH
SQL: select p1_0.id,a1_0.patient_id,a1_0.id,a1_0.reason,p1_0.name,p1_0.ward from patients p1_0 join admissions a1_0 on p1_0.id=a1_0.patient_id
Asha 1
Ravi 1
```

**If they ask further**: why not `EAGER` → it does not reduce the number and applies everywhere; paging → batch size.

### 9.8 Joins and Groups

> "I start with the table whose rows I want to see completely. An inner join only shows pairs, a left join also shows rows without a partner. Then I group. A condition on rows belongs in the `WHERE`, a condition on groups in the `HAVING`."

```
 FROM ► JOIN ► WHERE ► GROUP BY ► HAVING ► SELECT ► ORDER BY
```

```sql
SELECT p.name, COUNT(v.id) AS visits, COALESCE(SUM(v.bill), 0) AS total
FROM patients p LEFT JOIN visits v ON v.patient_id = p.id
GROUP BY p.id, p.name HAVING COUNT(v.id) < 3 ORDER BY total DESC;
```
**Result**:

| name  | visits | total |
|-------|--------|-------|
| Bina  | 2      | 19100 |
| Carl  | 2      | 1200  |
| Divya | 1      | 900   |
| Emil  | 0      | 0     |

**If they ask further**: `COUNT(*)` or `COUNT(column)`; condition in the `ON` or in the `WHERE`.

### 9.9 Window Functions

> "They calculate over several rows without combining them. `PARTITION BY` forms the groups, `ORDER BY` the order inside. This is how I find the best per group, running totals and the difference from the previous row."

```sql
SELECT d.name AS department, e.name, e.salary,
       DENSE_RANK() OVER (PARTITION BY d.id ORDER BY e.salary DESC) AS place,
       e.salary - LAG(e.salary) OVER (PARTITION BY d.id ORDER BY e.salary DESC) AS gap
FROM employees e JOIN departments d ON d.id = e.dept_id ORDER BY d.name, place, e.name;
```
**Result**:

| department |  name  | salary | place |  gap   |
|------------|--------|--------|-------|--------|
| Finance    | Farhan | 85000  | 1     | NULL   |
| Finance    | Gita   | 60000  | 2     | -25000 |
| HR         | Esha   | 75000  | 1     | NULL   |
| HR         | Dev    | 70000  | 2     | -5000  |
| IT         | Asha   | 120000 | 1     | NULL   |
| IT         | Bilal  | 90000  | 2     | -30000 |
| IT         | Chitra | 90000  | 2     | 0      |

**If they ask further**: `ROW_NUMBER`, `RANK`, `DENSE_RANK`; filter only outside, in a CTE.

### 9.10 Clean Design

> "Each class has one task, and dependencies go over interfaces. If a new case comes, I would like to add a class and not change five places. But I only build this in when the second or third case is there. Before that, simple code is better."

```java
sealed interface Payment permits Cash, Card, Insurance { }
record Cash(int amount) implements Payment { }
record Card(int amount, int fee) implements Payment { }
record Insurance(int amount, int percent) implements Payment { }
// a forgotten case does not compile
ToIntFunction<Payment> toPay = p -> switch (p) {
    case Cash c -> c.amount();
    case Card c -> c.amount() + c.fee();
    case Insurance i -> i.amount() * (100 - i.percent()) / 100;
};
System.out.println(Stream.of(new Cash(1000), new Card(1000, 20), new Insurance(1000, 80)).mapToInt(toPay)
        .boxed().toList());
```
**Output**:
```
[1000, 1020, 200]
```

**If they ask further**: one SOLID example of your own; one pattern from your project; the disadvantage of your solution.

---

## 10. True or False? 40 Statements

Read a statement, say *true* or *false* **and** a reason. Five seconds each. At the end, count only the wrong ones. There will be few.

**Java**

| # | Statement | ✔/✘ | Reason |
|---|---|---|---|
| 1 | `String` objects can be changed. | ✘ | Every change creates a new object |
| 2 | Two equal objects must have the same hash code. | ✔ | Contract |
| 3 | Two objects with the same hash code are equal. | ✘ | Collisions are allowed |
| 4 | Java passes objects by reference. | ✘ | The reference is copied: always by value |
| 5 | `ArrayList.get(i)` is O(1). | ✔ | Array |
| 6 | `HashMap` keeps the order of insertion. | ✘ | `LinkedHashMap` does |
| 7 | `finally` runs even with a `return` in the `try`. | ✔ | Except with `System.exit` and a crash |
| 8 | An interface may have methods with a body. | ✔ | `default`, `static`, `private` |
| 9 | `volatile` makes `count++` safe. | ✘ | Three steps; `AtomicInteger` |
| 10 | A constructor can be inherited. | ✘ | Only called with `super(…)` |
| 11 | `List.of()` allows `null`. | ✘ | `NullPointerException` |
| 12 | A stream can be used twice. | ✘ | `IllegalStateException` |

**Spring**

| # | Statement | ✔/✘ | Reason |
|---|---|---|---|
| 13 | Beans are singletons by default. | ✔ | One per container |
| 14 | `@Transactional` works with a call within the class. | ✘ | Past the proxy |
| 15 | A checked exception leads to a rollback by default. | ✘ | Only unchecked ones and `Error` |
| 16 | `@ManyToOne` is `LAZY` by default. | ✘ | `EAGER` – set it to `LAZY` |
| 17 | `@RestController` contains `@ResponseBody`. | ✔ | Result directly as the body |
| 18 | 401 means: logged in, but not allowed. | ✘ | That is 403 |
| 19 | `PUT` is idempotent. | ✔ | Twice has the same effect as once |
| 20 | The content of a JWT is encrypted. | ✘ | Only signed; everybody can read it |
| 21 | Constructor injection needs `@Autowired` in every case. | ✘ | Not with a single constructor |
| 22 | Spring Boot starts Tomcat inside the application. | ✔ | Embedded, exchangeable |

**SQL**

| # | Statement | ✔/✘ | Reason |
|---|---|---|---|
| 23 | `WHERE` is executed before `GROUP BY`. | ✔ | `HAVING` afterwards |
| 24 | `NULL = NULL` is true. | ✘ | *Unknown*; use `IS NULL` |
| 25 | `COUNT(column)` counts `NULL` too. | ✘ | Only `COUNT(*)` counts every row |
| 26 | A table can have several clustered indexes. | ✘ | One: the order of the table itself |
| 27 | `UNION` removes duplicates. | ✔ | `UNION ALL` does not |
| 28 | `DENSE_RANK` leaves gaps. | ✘ | `RANK` does |
| 29 | An index makes everything faster. | ✘ | Writing becomes slower |
| 30 | A foreign key may be `NULL`. | ✔ | If the column allows it |
| 31 | `DELETE` without `WHERE` deletes the table. | ✘ | All rows, the table remains |
| 32 | `BETWEEN 1 AND 5` contains the 5. | ✔ | Both ends are included |

**Design**

| # | Statement | ✔/✘ | Reason |
|---|---|---|---|
| 33 | A circuit breaker repeats failed calls. | ✘ | It stops calls; `Retry` repeats |
| 34 | Decorator and original have the same interface. | ✔ | That is why they can be stacked |
| 35 | With microservices, each service has its own data. | ✔ | Access only over the interface |
| 36 | A saga undoes steps with a `ROLLBACK`. | ✘ | With compensating actions |
| 37 | DRY means: never write similar lines twice. | ✘ | It is about knowledge, not about lines |
| 38 | Messages can arrive twice. | ✔ | Receivers must be idempotent |
| 39 | CAP always forbids two of three properties. | ✘ | The choice only arises when the network breaks |
| 40 | An image is a running container. | ✘ | The container is the running instance |

Wrong answers? Write the **reason** once by hand. That is enough for today.

---

## 11. A Friendly Interview in 20 Minutes

### 11.1 With a Developer

The last three interviews were strict on purpose. Many real ones sound more like this. Read the part of *You* aloud, and replace the blanks.

> **Interviewer**: Nice that you are here. Did you find the way, or rather the link, easily?
>
> **You**: Yes, thank you, everything worked at once.
>
> **Interviewer**: Tell me a little about yourself.
>
> **You**: *(your introduction, 2 minutes)*
>
> **Interviewer**: Hospital software, interesting. What is special about it compared with other software?
>
> **You**: Two things. Errors can affect people, so we test the rules very carefully. And the data is sensitive. We record who looked at which patient.
>
> **Interviewer**: How do you do that technically?
>
> **You**: The service saves an entry when a chart is opened, with user, time and patient. It runs in its own transaction, so that it is kept even if something fails afterwards.
>
> **Interviewer**: And if someone writes the log entry in the same class?
>
> **You**: *(smiles)* Then the annotation has no effect, because the call does not go through the proxy. It has to be another bean.
>
> **Interviewer**: Exactly. We fell into this trap too. Which collection would you use to find patients by their number?
>
> **You**: A `HashMap` with the number as the key. Finding is on average O(1). If I also needed them sorted by number, a `TreeMap`.
>
> **Interviewer**: And with several threads?
>
> **You**: `ConcurrentHashMap`. But with several servers, I would think about whether this belongs in memory at all.
>
> **Interviewer**: Good point. Shall we write something small? Count how often each ward occurs in a list.
>
> **You**: Gladly. Do you want the wards sorted?

```java
var wards = List.of("ICU", "ER", "ICU", "OPD", "ICU");
Map<String, Long> n = wards.stream().collect(Collectors.groupingBy(w -> w, TreeMap::new, Collectors.counting()));
System.out.println(n);
System.out.println(Collections.max(n.entrySet(), Map.Entry.comparingByValue()).getKey());
```
**Output**:
```
{ER=1, ICU=3, OPD=1}
ICU
```

> **You**: `TreeMap`, so that it is sorted. And the second line shows the most frequent one, in case that is needed.
>
> **Interviewer**: And the same in SQL?
>
> **You**: `GROUP BY ward`, `COUNT(*)`, and `ORDER BY` the number, descending.

```sql
SELECT ward, COUNT(*) AS n FROM visits GROUP BY ward ORDER BY n DESC, ward;
```
**Result**:

| ward | n |
|------|---|
| OPD  | 4 |
| ER   | 2 |
| ICU  | 2 |

> **Interviewer**: Do you know Kafka?
>
> **You**: Only from studying. I know what topics and groups are, and that a message can arrive twice. In our project, we had the same problem with callbacks. *(only if it was like this)*
>
> **Interviewer**: How did you solve it?
>
> **You**: With a unique key on the ID of the message. The second insert fails, and we answer that everything is fine.
>
> **Interviewer**: That is precisely what we do too. Do you have any questions for me?
>
> **You**: Yes. What does a normal week look like in your team? And what should the new person take over first?
>
> **Interviewer**: *(tells for three minutes)*
>
> **You**: That sounds good. One last question: what are the next steps?

**What do you notice?**

- No answer longer than four sentences.
- One honest "only from studying", with a bridge to something known.
- Two questions to the interviewer in the middle of the conversation.
- No perfect answer, but a pleasant colleague.

### 11.2 A Friendly Conversation With the Manager

This person does not ask about `HashMap`. They want to know what it is like to work with you.

> **Manager**: I have read what my colleagues wrote. Technically it fits. What is important to you in a team?
>
> **You**: That one can ask questions without feeling stupid. And that we decide things and then stick to them for a while.
>
> **Manager**: How do you notice that you are stuck with a task?
>
> **You**: When I have tried the same thing for the third time. My rule is about an hour. Then I write down what I have tried and ask somebody. Quite often, I find it while writing.
>
> **Manager**: We have an old application that nobody likes. The new person would have to look after it too.
>
> **You**: How much of the time would that be?
>
> **Manager**: About a third at the beginning.
>
> **You**: That is all right for me. I have worked on old code before. I would first write tests for the parts we change most often. Is there a plan to replace it?
>
> **Manager**: In two years, if everything goes well. What should I know about you as your manager?
>
> **You**: That I say early if something takes longer. And that I work best when I know what a task is for. If I get only the ticket without the reason, I will ask.
>
> **Manager**: *(laughs)* That is a good habit. What do you need from me?
>
> **You**: Regular feedback, also in small things. Not only once a year.

**What works here:**

| Sentence | Shows |
|---|---|
| "My rule is about an hour." | Independence with a limit |
| "How much of the time would that be?" | No quick yes, but no refusal either |
| "I say early if something takes longer." | What every manager wants to hear – if it is true |
| "I will ask." | Self-confidence without arrogance |

---

## 12. Common Mistakes

### Mistake 1: Studying Until Midnight

What you learn tired in the last three hours is hardly available tomorrow. What you already know becomes harder to access. ✅ Stop at 18:30.

### Mistake 2: Changing the Introduction Again

✅ The third recording counts. Tomorrow you speak freely along the key words, and it may sound a little different.

### Mistake 3: Learning the Text by Heart

If one word is missing, everything is gone. ✅ Six key words and freely formulated sentences.

### Mistake 4: Testing the Technology Five Minutes Before

Updates, permissions, wrong microphone. ✅ Test the complete way today, with a call to a friend.

### Mistake 5: Leaving Something in the Résumé That You Cannot Explain

✅ Delete it today. Nobody misses a missing word. A wrong one leads to the most unpleasant three minutes of the conversation.

### Mistake 6: Knowing Nothing About the Company

> **Interviewer**: What do you know about us?
>
> **You**: You make software for hospital logistics, and you have a new product for tracking devices. I would like to know how the two are connected.

✅ One page from section 5, 30 minutes. Two facts and a question are enough.

### Mistake 7: Reading Answers From the Screen

One can see it in the eyes and hear it in the voice. ✅ Six key words on a slip of paper beside the camera.

### Mistake 8: Drinking Too Much Coffee

It makes the heart beat faster, exactly like nervousness. ✅ As much as always.

### Mistake 9: Reading the Questions of Others at the Last Minute

Reports from the internet make you think everybody is asked the most difficult things. ✅ You have done three complete mock interviews. That is a better measure.

### Mistake 10: Making Everything Depend on This One Interview

✅ Apply to several companies, best starting with those that are less important to you. The fifth interview is much easier than the first.

---

## 13. Interview Questions & Answers

The last round. Many of these questions are easy, so that you end with a good feeling.

### Category A: The Beginning of the Conversation (9 Questions)

---

**Q1 🟢: How are you today?**

**Answer**: "Fine, thank you. I have been looking forward to our conversation. And how are you?" Short, friendly, with a question back. Nobody expects a report on your night.

---

**Q2 🟢: Did you find our office easily?**

**Answer**: "Yes, thank you, the description was good." If it was difficult: "I took a little detour, but I had planned enough time."

---

**Q3 🟢: Would you like to introduce yourself, or shall we begin?**

**Answer**: "I would like to introduce myself first." The introduction is the only part you determine completely. Do not give it away.

---

**Q4 🟡: What should we know about you that is not in your résumé?**

**Answer**: Something true that helps in the job and can be shown: "I like explaining things. New colleagues in the team often come to me first." Nothing private that you do not want to discuss.

---

**Q5 🟡: Why are you interested in this position in particular?**

**Answer**: Name two points from the advertisement and connect each one with an experience. The formula from section 5.4: something about them, something about you, the connection.

---

**Q6 🟡: What do you know about us?**

**Answer**: Three facts in three sentences, then a question: "… I read that you have a new product for tracking devices. Would I work on it?"

---

**Q7 🟡: What did you do to prepare for today?**

**Answer**: "I looked at your products and your advertisement, and repeated the fundamentals of Java, Spring and SQL." Honest preparation is a compliment, not a weakness.

---

**Q8 🟡: Are you nervous?**

**Answer**: "A little, because the position interests me. That will pass as soon as we talk about technology." Admitting it takes away the pressure.

---

**Q9 🟢: Do you need a break?**

**Answer**: If you need one: yes. "Two minutes would be nice, thank you." Being refreshed is better than being brave.

### Category B: The Project (9 Questions)

---

**Q10 🟢: Explain your project so that my grandmother would understand it.**

**Answer**: "When somebody comes to hospital, a lot has to be written down: who they are, what is wrong with them, which bed is free. This used to be on paper. Our program makes sure that everybody sees the same information at the same time."

---

**Q11 🟡: What happens between a click on *Save* and the entry in the table?**

**Answer**: "The browser sends JSON to the controller. It is checked. The service opens a transaction and applies the rules. The repository turns the object into an `INSERT`. After the commit, the answer goes back with 201."

```java
var path = List.of("browser", "filter: logged in?", "controller: valid?", "service: allowed? transaction",
        "repository: INSERT", "commit", "201 + JSON");
System.out.println(String.join(" → ", path));
```
**Output**:
```
browser → filter: logged in? → controller: valid? → service: allowed? transaction → repository: INSERT → commit → 201 + JSON
```

---

**Q12 🟡: What was the last bug you fixed?**

**Answer**: Have a real one ready: symptom, cause, correction, and the test that prevents it from coming back. A small bug, clearly explained, is better than a spectacular one that you only know from hearsay.

---

**Q13 🟡: Which part of the code are you proud of?**

**Answer**: Choose something **simple** that has proved itself: "A class with 40 lines that calculates the bed occupancy. It has 20 tests, and since then nobody has had to look at it again."

---

**Q14 🔴: How would you explain the project to a new colleague in the first week?**

**Answer**: First what it is for, then follow **one** patient through all pages, then the same path in the code with the debugger. On the third day, a small ticket. Architecture diagrams only when the first path is familiar.

---

**Q15 🟡: What data did you keep about a patient, and how did you model it?**

**Answer**: "The patient is a table of their own. Each stay is a row in the admissions, because a patient can come several times. Assessments belong to the stay, not to the patient."

```java
record Assessment(String type, int score) { }
record Stay(String ward, List<Assessment> assessments) { }
record Person(String name, List<Stay> stays) { }
var p = new Person("Asha", List.of(new Stay("ER", List.of(new Assessment("pain", 6))),
        new Stay("ICU", List.of(new Assessment("pain", 3), new Assessment("fall risk", 2)))));
System.out.println(p.stays().stream().flatMap(s -> s.assessments().stream())
        .filter(a -> a.type().equals("pain")).map(Assessment::score).toList());
```
**Output**:
```
[6, 3]
```

---

**Q16 🟡: How did you make sure that nothing was lost in a crash?**

**Answer**: "Everything that belongs together is in one transaction. For work that happens later, we write a row with the status *open*. After a restart, a job picks up what is still open." *(Only if it was like this.)*

```java
var jobs = new TreeMap<>(Map.of(1, "OPEN", 2, "OPEN", 3, "OPEN"));
for (int id : List.of(1, 2)) { if (id == 2) break; jobs.put(id, "DONE"); }  // crash before number 2
System.out.print(jobs + " → after the restart: ");
jobs.replaceAll((id, s) -> s.equals("OPEN") ? "DONE" : s);
System.out.println(jobs);
```
**Output**:
```
{1=DONE, 2=OPEN, 3=OPEN} → after the restart: {1=DONE, 2=DONE, 3=DONE}
```

---

**Q17 🟡: What did you learn from the database projects?**

**Answer**: That a clear query often replaces a hundred lines of code, and that one should look at the plan before guessing. And that business rules in procedures are harder to test than in Java.

---

**Q18 🔴: If you had two more weeks for the project, what would you do?**

**Answer**: One thing, with a reason: "Tests for the interfaces between modules. That is where most errors occurred in the last releases." *(Only if that is true for you: `____`.)*

### Category C: Java, Calmly (11 Questions)

---

**Q19 🟢: Which Java version do you like best, and why?**

**Answer**: "21, because of records, pattern matching in the `switch` and virtual threads. In the project we use `____`."

```java
record Point(int x, int y) { }
Object o = new Point(3, 4);
if (o instanceof Point(int x, int y)) System.out.println(Math.sqrt(x * x + y * y));
```
**Output**:
```
5.0
```

---

**Q20 🟢: What is the difference between an abstract class and an interface?**

**Answer**: An abstract class can have state and a constructor, but only one can be extended. An interface describes an ability, and a class can have several. Since Java 8, interfaces may also contain methods with a body.

---

**Q21 🟡: How do you sort a map by its values?**

**Answer**: Stream over the entries, sort, and collect in a `LinkedHashMap`, so that the order is kept.

```java
var m = Map.of("ICU", 3, "ER", 9, "OPD", 5);
Map<String, Integer> sorted = m.entrySet().stream()
        .sorted(Map.Entry.<String, Integer>comparingByValue().reversed()).collect(Collectors.toMap(Map.Entry::getKey, Map.Entry::getValue, (a, b) -> a, LinkedHashMap::new));
System.out.println(sorted);
```
**Output**:
```
{ER=9, OPD=5, ICU=3}
```

---

**Q22 🟡: How do you find common elements of two lists?**

**Answer**: Put one into a set, filter the other. O(n + m) instead of O(n · m).

```java
var a = List.of(1, 2, 3, 4); var b = new HashSet<>(List.of(3, 4, 5));
System.out.println(a.stream().filter(b::contains).toList());
```
**Output**:
```
[3, 4]
```

---

**Q23 🟡: How do you calculate somebody's age?**

**Answer**: With `Period`, and with the current day as a parameter, so that it can be tested.

```java
BiFunction<LocalDate, LocalDate, Integer> age = (born, today) -> Period.between(born, today).getYears();
System.out.println(age.apply(LocalDate.of(1990, 6, 15), LocalDate.of(2024, 6, 14)) + " "
        + age.apply(LocalDate.of(1990, 6, 15), LocalDate.of(2024, 6, 15)));
```
**Output**:
```
33 34
```

---

**Q24 🟡: How do you read a file and count the words?**

**Answer**: `Files.readString` for small files, `Files.lines` for large ones.

```java
Path f = Files.createTempFile("note", ".txt"); Files.writeString(f, "bed ready\nbed taken\n");
try (var lines = Files.lines(f)) {
    Map<String, Long> n = lines.flatMap(l -> Arrays.stream(l.split(" ")))
            .collect(Collectors.groupingBy(w -> w, TreeMap::new, Collectors.counting()));
    System.out.println(n);
}
Files.delete(f);
```
**Output**:
```
{bed=2, ready=1, taken=1}
```

---

**Q25 🟡: How do you wait for several tasks at the same time?**

**Answer**: `invokeAll` with a pool, or `CompletableFuture.allOf`.

```java
try (var pool = Executors.newFixedThreadPool(3)) {
    var results = pool.invokeAll(List.<Callable<Integer>>of(() -> 1, () -> 2, () -> 3));
    int sum = 0;
    for (Future<Integer> f : results) sum += f.get();
    System.out.println(sum);
}
```
**Output**:
```
6
```

---

**Q26 🟢: How do you swap two variables without a third one?**

**Answer**: For the exercise with addition or XOR. In real code, I would use a third variable, because everybody understands it immediately.

```java
int a = 5, b = 9; a ^= b; b ^= a; a ^= b;
System.out.println(a + " " + b);
```
**Output**:
```
9 5
```

---

**Q27 🟡: How do you check whether a text only contains digits?**

**Answer**: With `chars().allMatch`, or with a regular expression. Do not forget the empty text: `allMatch` is then `true`.

```java
Predicate<String> digits = s -> !s.isEmpty() && s.chars().allMatch(c -> c >= '0' && c <= '9');
System.out.println(digits.test("0815") + " " + digits.test("08a") + " " + digits.test("") + " "
        + "".chars().allMatch(Character::isDigit));
```
**Output**:
```
true false false true
```

---

**Q28 🔴: How would you write a simple rate limiter?**

**Answer**: A bucket with tokens: each request takes one, and it is refilled over time. The clock comes from outside, so that the test does not have to wait.

```java
class Bucket { final int max; final double perSecond; double tokens; long last; Bucket(int max, double perSecond) {
    this.max = max;
    this.perSecond = perSecond;
    tokens = max;
}
    synchronized boolean allow(long nowMs) {
        tokens = Math.min(max, tokens + (nowMs - last) / 1000.0 * perSecond);
        last = nowMs;
        if (tokens < 1) return false;
        tokens--;
        return true;
    }
    }
var b = new Bucket(2, 1);
System.out.println(LongStream.of(0, 0, 0, 500, 1000, 1100).mapToObj(b::allow).toList());
```
**Output**:
```
[true, true, false, false, true, false]
```

---

**Q29 🔴: How do you make an own class usable in a for-each loop?**

**Answer**: Implement `Iterable`. The iterator remembers where it is.

```java
record Range(int from, int to) implements Iterable<Integer> {
    public Iterator<Integer> iterator() {
        return new Iterator<>() {
            int i = from;
            public boolean hasNext() { return i < to; }
            public Integer next() { if (!hasNext()) throw new NoSuchElementException(); return i++; }
        };
    }
}
for (int i : new Range(3, 6)) System.out.print(i + " ");
System.out.println();
```
**Output**:
```
3 4 5 
```

### Category D: Spring and SQL, Calmly (13 Questions)

---

**Q30 🟢: Why does the industry use Spring Boot so much?**

**Answer**: It takes over the repetitive work: server, configuration, database, security. It has a large community, and almost every problem has already been solved by somebody.

---

**Q31 🟡: How do you call another REST service?**

**Answer**: With `RestClient` (since Spring Boot 3.2) or `WebClient`. Always with a timeout, and with a decision about what happens in case of an error.

```java
// instead of the real service
var builder = org.springframework.web.client.RestClient.builder().baseUrl("http://beds");
var server = org.springframework.test.web.client.MockRestServiceServer.bindTo(builder).build();
server.expect(org.springframework.test.web.client.match.MockRestRequestMatchers
        .requestTo("http://beds/free/ICU")).andRespond(org.springframework.test.web.client.response.MockRestResponseCreators.withSuccess("3", MediaType.APPLICATION_JSON));
System.out.println("free beds: " + builder.build().get().uri("/free/{w}", "ICU").retrieve().body(Integer.class));
```
**Output**:
```
free beds: 3
```

---

**Q32 🟡: How do you run something every night?**

**Answer**: `@Scheduled` with a cron expression. With several instances, make sure that only one runs it, for example with a lock in the database.

```java
var cron = org.springframework.scheduling.support.CronExpression.parse("0 30 2 * * MON-FRI");
var next = LocalDateTime.of(2024, 3, 15, 10, 0);
for (int i = 0; i < 2; i++) { next = cron.next(next); System.out.println(next + " " + next.getDayOfWeek()); }
```
**Output**:
```
2024-03-18T02:30 MONDAY
2024-03-19T02:30 TUESDAY
```

---

**Q33 🟡: How do you return a clear message if a field is missing?**

**Answer**: `@Valid` plus an `@ExceptionHandler` that collects the fields.

```java
@SpringBootApplication class App { }
record Req(@NotBlank(message = "is missing") String name,
        @Min(value = 0, message = "must not be negative") int age) { }
@RestController class Api {
    @PostMapping("/patients") String add(@Valid @RequestBody Req r) { return "ok"; }
    @ExceptionHandler @ResponseStatus(HttpStatus.BAD_REQUEST) Map<String, String> bad(MethodArgumentNotValidException e) {
        var m = new TreeMap<String, String>();
        e.getFieldErrors().forEach(f -> m.put(f.getField(), f.getDefaultMessage()));
        return m;
    }
}
```
**Requests and responses**:
```http
POST /patients {"name":"","age":-1}
→ 400 Bad Request   application/json
{"age":"must not be negative","name":"is missing"}

POST /patients {"name":"Asha","age":40}
→ 200 OK   text/plain;charset=UTF-8
ok
```

---

**Q34 🟡: What is the difference between `CrudRepository` and `JpaRepository`?**

**Answer**: `JpaRepository` can do everything that `CrudRepository` can, plus paging, sorting, `flush` and deleting in batches. Lists come back as `List` instead of `Iterable`.

---

**Q35 🟡: How do you read a setting with a default value?**

**Answer**: `@Value("${name:default}")` for a single one, `@ConfigurationProperties` for several that belong together.

```java
@Component class Limits {
    final int max;
    final String unit;
    Limits(@Value("${beds.max:20}") int max, @Value("${beds.unit:beds}") String unit) {
        this.max = max;
        this.unit = unit;
    }
}
System.setProperty("beds.max", "35");
try (var c = new AnnotationConfigApplicationContext(Limits.class)) {
    var l = c.getBean(Limits.class);
    System.out.println(l.max + " " + l.unit);
}
System.clearProperty("beds.max");
```
**Output**:
```
35 beds
```

---

**Q36 🟡: What does `Optional` have to do with Spring Data?**

**Answer**: `findById` returns an `Optional`, because the row may be missing. In the service, I turn that into a clear exception, which becomes a 404.

```java
Function<Integer, Optional<String>> findById = id -> Optional.ofNullable(Map.of(1, "Asha").get(id));
System.out.println(findById.apply(1).orElseThrow());
try {
    findById.apply(9).orElseThrow(() -> new NoSuchElementException("patient 9 not found"));
} catch (NoSuchElementException e) { System.out.println(e.getMessage()); }
```
**Output**:
```
Asha
patient 9 not found
```

---

**Q37 🟢: How do you get the five newest entries?**

**Answer**: Sort descending and limit. SQL Server: `TOP 5`. A second column makes the order unique.

```sql
SELECT id, ward, admitted FROM visits ORDER BY admitted DESC, id DESC LIMIT 5;
```
**Result**:

| id  | ward |  admitted  |
|-----|------|------------|
| 108 | OPD  | 2024-03-05 |
| 106 | OPD  | 2024-02-28 |
| 107 | ER   | 2024-02-15 |
| 102 | OPD  | 2024-02-10 |
| 104 | ICU  | 2024-02-01 |

---

**Q38 🟡: How do you find patients who were in several different wards?**

**Answer**: Group and count the different values.

```sql
SELECT p.name, COUNT(DISTINCT v.ward) AS wards FROM patients p JOIN visits v ON v.patient_id = p.id
GROUP BY p.id, p.name HAVING COUNT(DISTINCT v.ward) > 1 ORDER BY wards DESC, p.name;
```
**Result**:

| name | wards |
|------|-------|
| Amit | 3     |
| Bina | 2     |
| Carl | 2     |

---

**Q39 🟡: What is the average length of a stay per ward?**

**Answer**: Difference of the dates, then `AVG`. Open stays without a discharge do not count.

```sql
SELECT ward, COUNT(discharged) AS finished, ROUND(AVG(JULIANDAY(discharged) - JULIANDAY(admitted)), 1) AS days
FROM visits GROUP BY ward ORDER BY ward;
```
**Result**:

| ward | finished | days |
|------|----------|------|
| ER   | 2        | 2.0  |
| ICU  | 1        | 7.0  |
| OPD  | 4        | 0.0  |

---

**Q40 🔴: What percentage of all costs does each ward cause?**

**Answer**: Aggregate, and a window over the result of the aggregation.

```sql
SELECT ward, SUM(bill) AS total, ROUND(100.0 * SUM(bill) / SUM(SUM(bill)) OVER (), 1) AS percent
FROM visits GROUP BY ward ORDER BY total DESC;
```
**Result**:

| ward | total | percent |
|------|-------|---------|
| ICU  | 70000 | 65.0    |
| ER   | 33000 | 30.6    |
| OPD  | 4700  | 4.4     |

---

**Q41 🟡: How do you calculate how many patients are in the hospital on a certain day?**

**Answer**: Admitted on or before this day, and not discharged before it. `NULL` means: still there.

```sql
SELECT d.day, COUNT(v.id) AS patients FROM (SELECT '2024-02-10' AS day UNION SELECT '2024-02-28' UNION SELECT '2024-03-05') d
LEFT JOIN visits v ON v.admitted <= d.day AND (v.discharged IS NULL OR v.discharged >= d.day)
GROUP BY d.day ORDER BY d.day;
```
**Result**:

|    day     | patients |
|------------|----------|
| 2024-02-10 | 2        |
| 2024-02-28 | 2        |
| 2024-03-05 | 2        |

---

**Q42 🔴: You have five minutes for a slow page. Where do you look?**

**Answer**: In the browser: is it the server or the display? In the log: how many SQL statements, and how long? Many short ones → N+1. One long one → execution plan. Neither → an external call or waiting for a connection.

### Category E: The End of the Conversation (8 Questions)

---

**Q43 🟢: Is there anything else you would like to tell us?**

**Answer**: "Yes, one thing: `____`." Something important that was not mentioned, in two sentences. Or: "No, we have talked about everything that is important to me. Thank you for the good conversation."

---

**Q44 🟡: What would keep you from accepting our offer?**

**Answer**: "At the moment, nothing. I would like to see the task and the conditions in writing, and then decide quickly." No list of worries.

---

**Q45 🟡: How do you rate yourself in Java, from 1 to 10?**

**Answer**: A number with a reason: "7. I am confident in the fundamentals, collections and streams. I know the memory model and tuning of the JVM, but I have little practice in it." With 10, you invite the hardest questions.

---

**Q46 🟡: We will get back to you. Is there a deadline on your side?**

**Answer**: If there is one, name it honestly. If not: "No fixed one. I would be glad to hear from you by the end of next week."

---

**Q47 🟡: What if we offered you a different position than the one you applied for?**

**Answer**: "What would it be about?" First listen, then compare with what you want. An answer on the spot is not necessary.

---

**Q48 🔴: Why should we decide on you today?**

**Answer**: "I know your type of application from daily work, I am honest about what I still have to learn, and I learn quickly. An example of this: `____`." Three points, one example, a friendly look.

---

**Q49 🟡: How did you like the interview?**

**Answer**: "I liked that we talked about real problems, for example `____`. That gives me a good picture of the work." Something concrete, no flattery.

---

**Q50 🟢: What will you do if you get the position?**

**Answer**: "Be pleased, and then ask what I can read until I start." This question may be answered with a smile.

### Category F: Predict the Output (10 Questions)

---

**Q51 🟢: Predict the output — a warm-up:**
```java
int x = 5; x += 2 * 3; x++;
System.out.println(x + " " + (x > 10 ? "big" : "small") + " " + x % 5);
```
**Answer**:
```
12 big 2
```

5 + 6 + 1 = 12.

---

**Q52 🟢: Predict the output — text methods:**
```java
String s = " ICU-7 ";
System.out.println(s.strip().split("-")[1] + s.length() + s.indexOf("C") + s.strip().toLowerCase().charAt(0));
```
**Answer**:
```
772i
```

Because the first part is a text, everything is appended: 7, 7, 2, i.

---

**Q53 🟡: Predict the output — overriding and fields:**
```java
class A { String f = "A"; String m() { return "mA"; } }
class B extends A { String f = "B"; @Override String m() { return "mB"; } }
A a = new B(); System.out.println(a.f + " " + a.m() + " " + ((B) a).f);
```
**Answer**:
```
A mB B
```

Methods are chosen by the object, fields by the declared type.

---

**Q54 🟡: Predict the output — a set with own objects:**
```java
record R(int n) { } class C { final int n; C(int n) { this.n = n; } }
System.out.println(Set.copyOf(List.of(new R(1), new R(1))).size() + " "
        + Set.copyOf(List.of(new C(1), new C(1))).size());
```
**Answer**:
```
1 2
```

Records have `equals` and `hashCode`, a normal class does not.

---

**Q55 🟡: Predict the output — streams with numbers:**
```java
System.out.println(IntStream.iterate(1, i -> i * 2).limit(6).skip(2).sum() + " "
        + Stream.of(1, 2, 3, 4).takeWhile(i -> i < 3).toList() + " " + Stream.of(1, 2, 3,
        4).dropWhile(i -> i < 3).toList());
```
**Answer**:
```
60 [1, 2] [3, 4]
```

4 + 8 + 16 + 32 = 60.

---

**Q56 🔴: Predict the output — exception on the way:**
```java
class Res implements AutoCloseable {
    Res() { System.out.print("open "); }
    public void close() { System.out.print("close "); }
}
try (var t = new Res()) {
    System.out.print("work ");
    throw new IllegalStateException();
} catch (IllegalStateException e) { System.out.print("catch "); } finally { System.out.println("finally"); }
```
**Answer**:
```
open work close catch finally
```

It is closed **before** the `catch` block.

---

**Q57 🟡: Predict the output — which bean wins?:**
```java
interface Greeting { String text(); }
@Configuration class Cfg {
    @Bean @Primary Greeting a() { return () -> "morning"; }
    @Bean Greeting b() { return () -> "evening"; }
}
@Component class Desk {
    final String t;
    Desk(Greeting g, @Qualifier("b") Greeting h, List<Greeting> all) {
        t = g.text() + " " + h.text() + " " + all.size();
    }
}
try (var c = new AnnotationConfigApplicationContext(Cfg.class, Desk.class)) {
    System.out.println(c.getBean(Desk.class).t);
}
```
**Answer**:
```
morning evening 2
```

Without anything: `@Primary`. With `@Qualifier`: the named one. As a list: all of them.

---

**Q58 🟢: Predict the output — counting:**
```sql
SELECT COUNT(*) AS a, COUNT(dept_id) AS b, COUNT(DISTINCT dept_id) AS c FROM employees;
```
**Answer**:

| a | b | c |
|---|---|---|
| 8 | 7 | 3 |

Hari has no department, and there are three different ones.

---

**Q59 🟡: Predict the output — sorting with `CASE`:**
```sql
SELECT DISTINCT ward FROM visits ORDER BY CASE ward WHEN 'ICU' THEN 1 WHEN 'ER' THEN 2 ELSE 3 END;
```
**Answer**:

| ward |
|------|
| ICU  |
| ER   |
| OPD  |

This is how you determine your own order.

---

**Q60 🟢: Predict the output — the last question:**
```java
var days = IntStream.rangeClosed(1, 30).boxed().collect(Collectors.toList());
days.removeIf(d -> d <= 30);
System.out.println(days.isEmpty() ? "nothing left to learn today, go to bed" : "continue " + days);
```
**Answer**:
```
nothing left to learn today, go to bed
```

Exactly.

---

> [!TIP]
> **Day 30 Completion Checklist** ✅
> - [ ] Introduction recorded three times; the last one between 1:45 and 2:15
> - [ ] Three first sentences for HR, developer and manager
> - [ ] Project card written, drawing finished in 60 seconds
> - [ ] Told the project in 3 and in 7 minutes
> - [ ] Filled in the blanks in the 20 follow-up questions
> - [ ] Can write one typical piece of code from memory
> - [ ] Résumé read by a second person
> - [ ] Documents ready on paper and digitally
> - [ ] Camera, sound, link and screen sharing tested
> - [ ] Plan B with a phone number
> - [ ] One page about the company, and three questions for them
> - [ ] A sentence for each open requirement in the advertisement
> - [ ] Learned the ten sentences for difficult moments
> - [ ] Ten warm-up exercises solved
> - [ ] Breathing 4–6 tried once
> - [ ] Two alarms set, and early to bed

---

**The 30 days are complete.** You have repeated Java, Spring, SQL, algorithms, design and your own projects, and passed three mock interviews. Tomorrow you do not have to be perfect. Show how you think, and be the person others would like to work with. Good luck! 🚀
