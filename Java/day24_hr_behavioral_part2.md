# 📘 Day 24 — HR & Behavioral Part 2: STAR Stories & Project Explanation

**Duration**: ~5 hours, at least half of it speaking aloud
**Goal**: Tell eight stories with the STAR method, explain all three projects in 3 and 7 minutes, draw their architecture, and stay calm when the questions go deeper.

---

## 📑 Table of Contents

1. [The STAR Method](#1-the-star-method)
   - 1.1 The Four Parts · 1.2 From Weak to Strong · 1.3 Numbers That You Can Explain · 1.4 One Story, Many Questions
2. [Eight Stories](#2-eight-stories)
   - 2.1 A Difficult Technical Problem · 2.2 A Slow Procedure · 2.3 A Disagreement · 2.4 A Tight Deadline
   - 2.5 Learning Something New Quickly · 2.6 A Mistake · 2.7 Helping a Colleague · 2.8 A Proud Achievement
   - 2.9 Sixteen More Situations
3. [Explaining a Project](#3-explaining-a-project)
   - 3.1 Structure · 3.2 Healthcare in 3 Minutes · 3.3 Healthcare in 7 Minutes · 3.4 Timesheet and Attendance · 3.5 Supply Chain Central Tower · 3.6 Numbers to Know · 3.7 Words From the Three Fields
   - 3.8 The Two Database Projects in 3 and 7 Minutes
4. [Drawing the Architecture](#4-drawing-the-architecture)
   - 4.1 Components · 4.2 Data Flow: an Admission · 4.3 Integration: a Signature · 4.4 Database Projects · 4.5 How to Draw While Speaking
5. [Questions That Dig Deeper](#5-questions-that-dig-deeper)
   - 5.1 Why Spring Boot? · 5.2 Why Layers? · 5.3 Errors · 5.4 Tests · 5.5 Validation · 5.6 Transactions
   - 5.7 The Signature Integration · 5.8 Stored Procedures · 5.9 SQL Optimisation · 5.10 What Would You Do Differently?
   - 5.11 JPA and N+1 · 5.12 Parallel Loading · 5.13 Login and Permissions · 5.14 Logs and Monitoring · 5.15 From Commit to Production
   - 5.16 Patterns in the Project · 5.17 Caching · 5.18 Working With the Frontend
6. [Traps in Your Own Stories](#6-traps-in-your-own-stories)
7. [Practice — Solved](#7-practice--solved)
8. [Common Mistakes (10)](#8-common-mistakes)
9. [Interview Questions & Answers (60+)](#9-interview-questions--answers)

> [!IMPORTANT]
> The stories are based on `project_story_bank.md`. **Only tell what you really did.** Change every detail that was different, and delete a story that is not yours. Personal facts are blanks (`____`): fill them in on a private copy. An interviewer finds out with two follow-up questions whether you were there.

> [!NOTE]
> The code examples are small models in plain Java that show an idea from the projects. They are not code from the projects. The outputs come from running them on Java 21.

---

## 1. The STAR Method

"Tell me about a time when …" wants a **story** and no opinion. The idea behind it: how you behaved in the past shows best how you will behave in the future.

### 1.1 The Four Parts

| | Part | Question | Share | Typical beginning |
|---|---|---|---|---|
| **S** | Situation | Where and when? What was the problem? | 15 % | "In our hospital project, …" |
| **T** | Task | What was **your** task? | 10 % | "My task was to …" |
| **A** | Action | What did **you** do, step by step, and why? | 55 % | "First I …, then I …" |
| **R** | Result | What came out of it, preferably with a number? What did you learn? | 20 % | "In the end, …" |

```
 S ███                 "The patient search took eight seconds."
 T ██                  "I was to find the cause within a sprint."
 A ███████████         "First I …, then I …, because …"
 R ████                "300 ms. And since then, we …"
```

A story of 90 seconds has about 200 words:

```java
var share = new LinkedHashMap<String, Integer>();
share.put("Situation", 15); share.put("Task", 10); share.put("Action", 55); share.put("Result", 20);
int seconds = 90, wordsPerMinute = 135;
share.forEach((part, percent) -> System.out
        .printf("%-10s %2d s, about %3d words%n", part, seconds * percent / 100,
        Math.round(seconds / 60.0 * wordsPerMinute * percent / 100)));
```
**Output**:
```
Situation  13 s, about  30 words
Task        9 s, about  20 words
Action     49 s, about 111 words
Result     18 s, about  41 words
```

Many people need 60 of the 90 seconds for the situation. The interviewer then knows the project but not **you**.

### 1.2 From Weak to Strong

**Question**: "Tell me about a problem that you solved."

❌ "We had performance problems, and then we optimised the database, and after that it was better."

| What is missing? | Ask yourself |
|---|---|
| Who? | "We" – and what did you do? |
| What exactly? | Which page, how slow, for whom? |
| How? | What did you look at first? |
| Why? | Why this solution and not a larger server? |
| Result? | "Better" – how much? |

✅ "The patient search in our hospital application took about eight seconds *(S)*. I was asked to find the cause in the current sprint *(T)*. First I looked at the SQL that Hibernate generates, and ran it with the execution plan. The database read the whole table, because we changed the name with a function and searched for a text in the middle of it. The proposal was a faster server. I showed that it was the query. Then I replaced the search with a full-text index, loaded only the columns we need, and added pagination *(A)*. After that, a search took 300 milliseconds. We wrote down the three rules for the team *(R)*."

### 1.3 Numbers That You Can Explain

A number makes a story believable, **if** you can say where it comes from.

| Number | Expected question | Prepare |
|---|---|---|
| "from 8 s to 300 ms" | "How did you measure it?" | Tool, environment, with which data |
| "500,000 patients" | "How many rows did the query return?" | Rough distribution |
| "from 101 queries to one" | "Which one do you mean?" | The N+1 problem (Day 15) |
| "velocity of 40" | "With how many people?" | Team size |

```java
record Case(String name, double beforeMs, double afterMs) {
    String text() {
        return "%s: %.0f times faster, %.0f %% less time"
                .formatted(name, beforeMs / afterMs, 100 * (1 - afterMs / beforeMs));
    }
}
for (var c : List.of(new Case("patient search", 8_000, 300),
        new Case("supply chain report", 45_000, 2_000), new Case("dashboard", 3_000, 1_000)))
    System.out.println(c.text());
```
**Output**:
```
patient search: 27 times faster, 96 % less time
supply chain report: 23 times faster, 96 % less time
dashboard: 3 times faster, 67 % less time
```

Do not mix the two: "three times faster" and "67 % less time" are the same. "300 % faster" confuses everybody.

**No number?** Then a clear before and after: "Before, we tested each release by hand for a day. Afterwards, the pipeline did it in the background."

### 1.4 One Story, Many Questions

You do not need 30 stories. Eight are enough, if you know what each one can be used for:

| Story | Problem | Deadline | Conflict | Mistake | Learning | Help | Initiative | Pride |
|---|---|---|---|---|---|---|---|---|
| 2.1 Signature | ✔ | | | | ✔ | | | ✔ |
| 2.2 Slow procedure | ✔ | | | | | | ✔ | ✔ |
| 2.3 Disagreement | | | ✔ | | ✔ | | | |
| 2.4 Deadline | | ✔ | | | | | ✔ | |
| 2.5 Learning | | ✔ | | | ✔ | | ✔ | |
| 2.6 Mistake | ✔ | | | ✔ | ✔ | | ✔ | |
| 2.7 Colleague | | | | | | ✔ | ✔ | |
| 2.8 Achievement | | ✔ | | | | ✔ | | ✔ |

Only the emphasis changes. The same story answers "a difficult problem" (tell more about the analysis) and "initiative" (tell more about why you started without being asked).

---

## 2. Eight Stories

Each story has: the short version in STAR, the key words for your notes, the questions that will follow, and the points **you** have to adjust.

### 2.1 A Difficult Technical Problem: the Electronic Signature

**Fits**: "most difficult problem", "integration", "something you are proud of".

> **S**: "In our hospital application, patients had to sign consent forms on paper. They were to be signed electronically over DocuSign.
>
> **T**: I was responsible for the connection in the backend: sending documents, receiving the result, and showing the right status.
>
> **A**: The sending itself was quickly done. The service logs in with a signed token, gets an access token for a limited time, and we store it until shortly before it expires. The difficult part was the answer. It arrives later as a callback, and we could not rely on it: sometimes the same message came twice, and sometimes our system was just being restarted. So I did three things. I stored the ID of the transaction with a unique key, so that a second message changes nothing. I made the receiving part very short: save first, process later. And I repeated failed calls with growing pauses, but only for errors that can disappear by themselves.
>
> **R**: After that, the status was reliable, also with duplicate messages. What I took from it: with external systems, I first write down what can go wrong, and only then do I write code."

**Key words**: paper → DocuSign → callback twice / never → unique key, save first, retry → write down errors first.

**The core as a small model:**

```java
class SignatureInbox {
    private final Set<String> seen = ConcurrentHashMap.newKeySet();            // in the database: a unique key
    private final Map<String, String> status = new ConcurrentHashMap<>();
    String receive(String envelopeId, String event) {
        // answer OK, otherwise the sender repeats it
        if (!seen.add(envelopeId + ":" + event)) return "200, already known";
        status.put(envelopeId, event);
        return "200, saved";
    }
    String status(String id) { return status.getOrDefault(id, "sent"); }
}
var inbox = new SignatureInbox();
System.out.println(inbox.status("env-7"));
System.out.println(inbox.receive("env-7", "completed"));
System.out.println(inbox.receive("env-7", "completed"));
System.out.println(inbox.status("env-7"));
```
**Output**:
```
sent
200, saved
200, already known
completed
```

| Follow-up question | Your answer |
|---|---|
| "What if the callback **never** arrives?" | A job asks for the status of old, open documents |
| "How do you know that it really comes from DocuSign?" | Check the signature of the message (HMAC) with a shared secret |
| "Which errors do you repeat?" | Timeouts, 429 and 5xx; not 400, because it will never work |
| "Why not wait in the same request?" | A person signs hours later |
| "What about personal data?" | Only what is necessary, encrypted connection, access is recorded |

**Adjust**: which of the three measures did **you** build? `____` How many documents? `____` Is there really a job for missing callbacks? `____`

**In 30 seconds**: "I connected our hospital software with DocuSign. The sending was easy. The difficult part was the answer, which sometimes came twice or not at all. With a unique key, short processing and retries, the status became reliable."

**For HR**: "Patients can now sign on a tablet or at home. I made sure that the hospital always sees the right status, even if the other company's system has a problem."

**How it could go on:**

> **Interviewer**: Why did you save first and process later?
>
> **You**: The sender only waits a few seconds for our answer. If we take too long, it regards the message as lost and sends it again. Saving takes milliseconds.
>
> **Interviewer**: And if your system crashes after saving?
>
> **You**: Then the message is in the table with the status *new*. A job processes everything that is still open.
>
> **Interviewer**: How many times do you try again?
>
> **You**: `____` times with growing pauses. After that, the entry is marked as failed, and somebody gets a message. Endless repeating only hides the problem.

### 2.2 A Slow Procedure in the Supply Chain Project

**Fits**: "performance", "analysis", "initiative", "SQL".

> **S**: "In the supply chain project, there was a report about orders per warehouse. The stored procedure ran for about 45 seconds, over two tables with more than two million rows each.
>
> **T**: I was to make it faster without changing the result, because other reports used the same numbers.
>
> **A**: First I saved the old result, so that I could compare it later. Then I looked at the actual execution plan. Two things stood out: a subquery that ran once per row, and a join that went through the second table again for each row, because no suitable index existed. I replaced the subquery with a common table expression and a join, and created an index on date, status and warehouse. I changed one thing at a time and measured after each step.
>
> **R**: The report needed about two seconds, and the numbers were identical. The people no longer had to start it in advance. For me, it became a habit: first save the result, then measure, then change."

**Key words**: 45 s → save the result → execution plan → subquery per row, missing index → CTE + join, index → one change at a time → 2 s, equal numbers.

**Why the subquery per row is so expensive** – the same effect in Java:

```java
record Order(int warehouse, int amount) {}
var random = new Random(1);
var orders = IntStream.range(0, 6_000).mapToObj(i -> new Order(random.nextInt(200), random.nextInt(100)))
        .toList();

long[] looked = new long[1];
var slow = new TreeMap<Integer, Integer>();
for (Order o : orders)                                      // for EVERY row, calculate the sum again
    slow.put(o.warehouse(), orders.stream().peek(x -> looked[0]++)
            .filter(x -> x.warehouse() == o.warehouse()).mapToInt(Order::amount).sum());
System.out.printf("subquery per row: %,d rows read%n", looked[0]);

looked[0] = 0;
var fast = new TreeMap<Integer, Integer>();
// once through, grouped
for (Order o : orders) { looked[0]++; fast.merge(o.warehouse(), o.amount(), Integer::sum); }
System.out.printf("grouped once:     %,d rows read, same result: %b%n", looked[0], slow.equals(fast));
```
**Output**:
```
subquery per row: 36,000,000 rows read
grouped once:     6,000 rows read, same result: true
```

| Follow-up question | Your answer |
|---|---|
| "Why this order of the columns in the index?" | Columns with `=` first, then the range (date). If the date came first, the index would help less. Be prepared for this! See section 6 |
| "What does the index cost?" | Writing becomes slower, and it needs space |
| "How did you make sure that the result is equal?" | Compared old and new with `EXCEPT` in both directions |
| "Nested loop or hash join?" | Nested loop is good for few rows, hash join for large amounts without a suitable order |

**Adjust**: the real tables and numbers `____`, how you measured `____`, who used the report `____`.

**In 30 seconds**: "A report needed 45 seconds. In the execution plan, I saw a subquery per row and a missing index. After the change it was two seconds, with identical numbers."

**For HR**: "A daily report took so long that people started it and did something else. I found the reason, and now it is there almost immediately."

**How it could go on:**

> **Interviewer**: What did you look at first in the plan?
>
> **You**: At the thickest arrows, meaning the most rows, and at the difference between estimated and actual rows.
>
> **Interviewer**: What if the index had not been allowed?
>
> **You**: The rewriting of the subquery alone already helped a lot. Another way would have been a table with prepared totals, updated at night. But then the numbers are from yesterday, and I would have to ask whether that's enough.
>
> **Interviewer**: Have you ever had an index that made something worse?
>
> **You**: `____` *(only if true)*. In principle yes: every index costs time when writing. That's why I check whether an existing one can be extended.

### 2.3 A Disagreement in the Team

**Fits**: "conflict", "different opinions", "how do you deal with criticism".

> **S**: "In the hospital project, a colleague and I disagreed about where a calculation should be: in a stored procedure or in the Java service.
>
> **T**: We both had to work with it, and the story was planned for this sprint. So we needed a decision quickly.
>
> **A**: At first we wrote comments under the pull request, and it became longer and longer. I suggested talking for 20 minutes. I began with the question of why the procedure was important to my colleague. The reason was good: for the large nightly run, the data does not have to leave the database. My reason was that we can test the logic in Java easily. Then we wrote down both cases next to each other: single calculation during the day, and mass processing at night.
>
> **R**: We decided to use Java for the individual case and the procedure for the nightly run, with a common test that compares both results. Since then I pick up the phone after the third comment. And we still work together well."

**Key words**: procedure or Java → comments → 20 minutes → first ask about the reason → two cases → both, with a common test → phone after the third comment.

| Follow-up question | Your answer |
|---|---|
| "Who was right?" | "Both, for different cases." |
| "And if you had not agreed?" | "Then the lead decides, and I support it." |
| "Isn't it bad to have the logic twice?" | "Yes, that's the price. That's why there is the common test. Today I would first check whether the nightly run could also …" |
| "What would your colleague say about it?" | "That I talked too long about tests." A small self-critical remark is allowed |

**Adjust**: take a **real** disagreement of yours. Topic `____`, the other person's good argument `____`, result `____`.

**In 30 seconds**: "A colleague wanted the logic in the database, I wanted it in Java. I asked about the reason, and we found that we were talking about two different cases. We solved both, each in the right place."

**For HR**: "We had different opinions. Instead of writing long comments, we talked for 20 minutes. It turned out that both of us had a good reason, and we found a solution with both."

**How it could go on:**

> **Interviewer**: What would you do differently today?
>
> **You**: I'd talk earlier. We lost two days with comments.
>
> **Interviewer**: Were you angry?
>
> **You**: A little, at first. That's why I didn't answer on the same evening.
>
> **Interviewer**: And if a colleague is always against everything?
>
> **You**: Then I'd ask in private what is behind it. Often somebody was right about something once, and nobody listened.

### 2.4 A Tight Deadline: the Admission Assessment

**Fits**: "deadline", "pressure", "priorities", "communication".

> **S**: "The module for the admission assessment had to be ready for the user test in two weeks. The requirements were only final three days before the start.
>
> **T**: I was responsible for the backend: a form with several steps, validation, the calculation of the scores, and the connection to the admission.
>
> **A**: On the first day, I divided it into small parts and marked what others were waiting for. That was the interface for the frontend. So I defined it first and delivered fixed example data, so that the colleagues could begin immediately. I used the assessment class that already existed, instead of building something new. I wrote the tests for the scores together with the code, because mistakes there would be dangerous. And I told the team lead every evening in two sentences where I was, and on the fourth day also that the PDF export would not be finished in time.
>
> **R**: The backend was ready one day before the test. The users found two small display errors, which were fixed on the same day. The export came in the next sprint. What I learned: it helps most to unblock the others first."

**Key words**: 2 weeks, late requirements → divide → interface first + example data → reuse → tests for scores → report daily, say early what won't work → one day early, 2 small errors.

| Follow-up question | Your answer |
|---|---|
| "What did you leave out?" | The export, agreed with the product owner. **Not** the tests |
| "Did you work overtime?" | The truth. "Two evenings. But the division into parts was more important" |
| "Why were the requirements so late?" | Without blaming anybody: "The department had to clarify a rule" |

**Adjust**: the length `____`, what was really left out `____`, who praised or criticised what `____`.

**In 30 seconds**: "Two weeks for an assessment module, with late requirements. I delivered the interface first so that others could work, and said early what would not be finished. It was ready one day before the test."

**For HR**: "We had little time. I sorted what others needed most urgently, and gave a short status every day. So nobody was surprised, and we were finished in time."

**How it could go on:**

> **Interviewer**: How did you decide what to leave out?
>
> **You**: I asked the product owner: which part do the users need to be able to test at all? The export wasn't part of it.
>
> **Interviewer**: What if you had not finished?
>
> **You**: I would have known by the middle of the first week, because the parts were small. Then: get help, or test with fewer steps in the form.
>
> **Interviewer**: Did the quality suffer?
>
> **You**: There was one place where I took a shortcut, and I wrote it down as a ticket. We cleaned it up in the next sprint.

### 2.5 Learning Something New Quickly: From PL/SQL to Spring Boot

**Fits**: "learning", "change", "outside your comfort zone".

> **S**: "After a project with a lot of PL/SQL, I came into the hospital project. There, the backend was written with Spring Boot and JPA. I knew Java, but Spring only from courses.
>
> **T**: I was to deliver my first own stories within a few weeks.
>
> **A**: I did not start with a book but with one request: I followed the call for a patient from the controller to the database with the debugger, and drew it on one page. Everything I did not understand came on a list. Each evening I read about one point of it, and built it myself in a small project. I took small tickets on purpose, in different places. And I asked for strict reviews. In return, I could help the team with slow queries from the first week.
>
> **R**: After `____` weeks I took over my first story alone, and after `____` months the signature module. I still learn in this way: first follow one real path through the system, then read the theory."

**Key words**: PL/SQL → Spring → follow one request → list → small project → small tickets, strict reviews → give something back (SQL) → own module.

| Follow-up question | Your answer |
|---|---|
| "What was the most difficult thing?" | For example: "Understanding what Spring does by itself. Why does `@Transactional` not work with a call inside the same class?" (Day 13) |
| "How would you learn Kafka now?" | In the same way: one real message path, a small example, then the details |
| "What did you misunderstand at first?" | One honest example, such as N+1 queries |

**Adjust**: your real way `____`, time `____`, first own story `____`.

**In 30 seconds**: "I came from PL/SQL into a Spring project. I followed one request through the whole system, wrote down my questions, and built small examples. After a few weeks I took over my own stories."

**For HR**: "I had to learn a new technology for a new project. I looked for one real example, asked a lot, and helped the team with what I already knew."

**How it could go on:**

> **Interviewer**: What do you do if nobody has time to explain?
>
> **You**: First I read the tests, because they show how something is meant. Then I collect my questions and ask for 15 minutes a day instead of asking every ten minutes.
>
> **Interviewer**: How do you know that you have understood something?
>
> **You**: When I can explain it to somebody without notes, and predict what happens if I change it.
>
> **Interviewer**: What are you learning at the moment?
>
> **You**: `____`. Last week I built `____` with it.

### 2.6 A Mistake: the Missing Column

**Fits**: "mistake", "failure", "responsibility", "improvement of a process".

> **S**: "In the hospital project, I released a new version of a service that needed a new column in the database.
>
> **T**: The release was my responsibility. I had not arranged the change of the database with the colleagues who are responsible for production.
>
> **A**: After the start, the admission did not work, because the column was missing. First I went back to the old version, so that the wards could work again. Then I informed the team lead and said clearly that it was my mistake. Together with the database colleagues, we added the column and released again. In the retrospective, I did not only say "I'll be more careful". I suggested that every change of the database becomes a script in the repository, which runs automatically with the release: Flyway.
>
> **R**: The admission was down for about 30 minutes. The team introduced the scripts, and this kind of error has not happened again. Since then I ask before each release: what must be there **before** my code starts?"

**Key words**: new column → not arranged → 30 min → first back to the old version → "my mistake" → script instead of good intentions (Flyway) → never again.

**Why this story is good**: a real mistake with consequences, no excuse, first limit the damage, then a **technical** measure instead of a promise.

**The idea of Flyway in small:**

```java
class Migrations {
    private final TreeMap<Integer, String> scripts = new TreeMap<>();
    private final Set<Integer> done = new TreeSet<>();      // Flyway: table flyway_schema_history
    final Set<String> columns = new TreeSet<>(Set.of("id", "name"));
    void add(int version, String newColumn) { scripts.put(version, newColumn); }
    int migrate() {
        int n = 0;
        for (var e : scripts.entrySet()) if (done.add(e.getKey())) { columns.add(e.getValue()); n++; }
        return n;
    }
}
static String start(Migrations db, boolean withScripts) {
    if (withScripts) System.out.print("  scripts run: " + db.migrate() + " → ");
    return db.columns.contains("risk_score") ? "application starts" : "Invalid column name 'risk_score'";
}
var production = new Migrations();
production.add(1, "ward"); production.add(2, "risk_score");
System.out.println("by hand, forgotten: " + start(production, false));
System.out.println(start(production, true));
System.out.println(start(production, true));
```
**Output**:
```
by hand, forgotten: Invalid column name 'risk_score'
  scripts run: 2 → application starts
  scripts run: 0 → application starts
```

| Follow-up question | Your answer |
|---|---|
| "Why didn't you notice it in the test?" | "The column had been added there by hand. That was the real cause." (if this is true) |
| "How do you change a column without downtime?" | Add first, then release, remove the old one later (*expand and contract*) |
| "What did your manager say?" | Factually: "Not happy, but appreciated that I said it immediately" |
| "Another mistake?" | Prepare a second, smaller one `____` |

**Adjust**: the real length and effect `____`, your part in the introduction of the scripts `____`.

**In 30 seconds**: "I released a version without the matching change in the database. I went back immediately, told everybody that it was my mistake, and suggested automatic scripts. The error has not happened again."

**For HR**: "I made a mistake during a release, and a part of the system did not work for half an hour. I restored it, admitted it openly, and made sure that it can't happen to anybody again."

**How it could go on:**

> **Interviewer**: Was it really only your mistake? There was no check?
>
> **You**: The mistake was mine. The process made it easy. Both are true, and I said both in this order.
>
> **Interviewer**: How did the wards work during this half hour?
>
> **You**: With the emergency forms on paper, and they entered the data later. That made it clear to me what 30 minutes mean there. *(only if you know it)*
>
> **Interviewer**: Do you still trust yourself with releases?
>
> **You**: Yes, more than before. I know what I have to check.

### 2.7 Helping a Colleague

**Fits**: "mentoring", "teamwork", "leadership without a title".

> **S**: "A new colleague joined our team and came straight from university. Dependency injection, JPA relationships and our way of designing interfaces were new.
>
> **T**: Nobody had been officially assigned. I remembered my own beginning, and I offered to help.
>
> **A**: We programmed the first two stories together, and the colleague was at the keyboard, not me. In the reviews, I wrote the reason to every point and not only what should be changed. I noticed that the same questions came that I had had. So I wrote a short guide: how do I start the project, where do I find what, which mistakes does everybody make. After three weeks, I helped less on purpose.
>
> **R**: After about three weeks, the colleague delivered stories alone. The guide is still used for new people. And I noticed that I only really understand something when I can explain it."

**Key words**: new, straight from university → offered → pair programming, hands off the keyboard → give reasons → guide → help less → alone after 3 weeks.

| Follow-up question | Your answer |
|---|---|
| "Didn't your own work suffer?" | "About two hours a day at the beginning. I had agreed it with the lead" |
| "What do you do if somebody doesn't make progress?" | Smaller tasks, ask for the reason, then speak openly |
| "Do you want to lead people?" | The same answer as in Day 23, 3.5! |

**Adjust**: time `____`, content of the guide `____`, the colleague's progress `____`. Do not say the colleague's name.

**In 30 seconds**: "I helped a new colleague to get started: programming together, reviews with reasons, and a short guide. After three weeks, the colleague worked alone."

**For HR**: "A new person joined us and nobody was responsible. I offered to help. After three weeks it was no longer necessary, and that was the aim."

**How it could go on:**

> **Interviewer**: What was the most difficult thing for you?
>
> **You**: Not to take over the keyboard. It would have been faster, but only for this one day.
>
> **Interviewer**: How do you give critical feedback?
>
> **You**: In private, soon, and about the thing: 'This method does three things' and not 'You program badly'. And I ask what the idea behind it was.
>
> **Interviewer**: What did you learn from the colleague?
>
> **You**: `____`. For example: questions that I had stopped asking because we have always done it like this.

### 2.8 A Proud Achievement

**Fits**: "greatest achievement", "something outside your job", "working under pressure".

There is no ready story here, because it must be **yours**. Suitable are: a competition, a difficult release, an exam alongside your job, something you organised, or a measurable improvement.

> **S**: "`____` *(Where, when, how many people or teams?)*
>
> **T**: `____` *(What was the goal? What was your role?)*
>
> **A**: `____` *(Three steps with "I". What was difficult? What did you decide?)*
>
> **R**: `____` *(Result with a number or a place. What did you learn that is useful for this job?)*"

**Test questions for your story:**

- [ ] Is it from the last five years?
- [ ] Is my own part clear?
- [ ] Does somebody understand it who was not there?
- [ ] Does it show something that the new position needs?
- [ ] Can I tell it in 90 seconds without bragging?

If you have nothing suitable, take story 2.2. An improvement from 45 to 2 seconds with your own analysis is a good achievement.

**In 30 seconds**: "`____`: what, how large, my part, the result. Four sentences."

**For HR**: "I'm proud of `____`, because `____`."

**How it could go on:**

> **Interviewer**: What was the most difficult moment?
>
> **You**: `____` *(one concrete moment, not "everything")*
>
> **Interviewer**: What was your part, and what was that of the others?
>
> **You**: "I did `____`. `____` was done by the others. Without them it would not have worked."
>
> **Interviewer**: How does this help you in your job today?
>
> **You**: `____` *(one sentence about working under pressure, presenting, deciding)*

### 2.9 Sixteen More Situations

These questions sound new, but you can answer them with the eight stories. For each one: the story, the situation in half a sentence, the core of your action, and the most likely follow-up. Fill in what is missing on your private copy.

**1. "Tell me about a time you took the initiative."**

- *Story*: 2.6 or 2.7
- *Situation*: Nobody asked me to. I noticed that `____`
- *Action*: Suggested it, tried it small, showed the effect
- *Follow-up*: "Why did you not simply wait?" → `____`

**2. "Tell me about a time you had to convince somebody."**

- *Story*: 2.2
- *Situation*: Everybody wanted a faster server
- *Action*: Showed the plan and the measured values instead of an opinion
- *Follow-up*: "And if they had not believed you?" → `____`

**3. "Tell me about a time you received difficult feedback."**

- *Story*: 2.5 or `____`
- *Situation*: In a review, somebody told me that `____`
- *Action*: Asked for an example, changed one thing, asked again after two weeks
- *Follow-up*: "Was the feedback right?" → `____`

**4. "Tell me about a time you had to work with incomplete information."**

- *Story*: 2.4
- *Situation*: The requirements were not final
- *Action*: Wrote down assumptions, had them confirmed, built the uncertain part last
- *Follow-up*: "Which assumption was wrong?" → `____`

**5. "Tell me about a time you had to set priorities."**

- *Story*: 2.4
- *Situation*: Several things were needed at the same time
- *Action*: Asked: who is waiting for it? Did that first
- *Follow-up*: "Who was unhappy about it?" → `____`

**6. "Tell me about a time you failed."**

- *Story*: 2.6
- *Situation*: The release without the column
- *Action*: Limited the damage, admitted it, changed the process
- *Follow-up*: "What did it cost?" → `____`

**7. "Tell me about a time you disagreed with your manager."**

- *Story*: `____`
- *Situation*: The date / the solution / the order
- *Action*: Said it in private, with numbers and an alternative; then accepted the decision
- *Follow-up*: "Who was right in the end?" → `____`

**8. "Tell me about a time you helped a customer or user."**

- *Story*: 2.2 or 2.1
- *Situation*: Users had to wait / sign on paper
- *Action*: Looked at how they really work, solved the actual problem
- *Follow-up*: "How did you find out what they need?" → `____`

**9. "Tell me about a time you had to say no."**

- *Story*: 2.4
- *Situation*: An additional wish shortly before the date
- *Action*: Showed the consequence, offered a later date
- *Follow-up*: "How did the other person react?" → `____`

**10. "Tell me about a time you improved a process."**

- *Story*: 2.6
- *Situation*: Changes to the database by hand
- *Action*: Scripts in the repository, automatic with each release
- *Follow-up*: "Who was against it, and why?" → `____`

**11. "Tell me about a time you worked with difficult old code."**

- *Story*: `____`
- *Situation*: A method with several hundred lines and no tests
- *Action*: First a test for the present behaviour, then small steps
- *Follow-up*: "Why did you not write it again from scratch?" → `____`

**12. "Tell me about a time you had two tasks at the same time."**

- *Story*: 2.7
- *Situation*: My own stories and helping a new colleague
- *Action*: Fixed times for both, agreed with the lead
- *Follow-up*: "What did you neglect?" → `____`

**13. "Tell me about a time a project changed suddenly."**

- *Story*: 2.5
- *Situation*: A new project with a new technology
- *Action*: Followed one real request, list of questions, small tickets
- *Follow-up*: "What annoyed you about it?" → `____`

**14. "Tell me about a time you found an error nobody had seen."**

- *Story*: 2.1
- *Situation*: The same callback arrived twice
- *Action*: Looked at the log, reproduced it, added a unique key
- *Follow-up*: "Why had nobody seen it?" → `____`

**15. "Tell me about a decision you regret."**

- *Story*: 5.10
- *Situation*: `@Async` without storing the task first / tests too late
- *Action*: What I knew then, what I know today, what I do differently
- *Follow-up*: "Did you correct it?" → `____`

**16. "Tell me about a time you worked with another team."**

- *Story*: 2.4 or 2.6
- *Situation*: Frontend waited for the interface / database colleagues
- *Action*: Agreed on the interface early, a common example, short ways
- *Follow-up*: "What was difficult about it?" → `____`

**If you really have no example**: "I haven't had exactly this situation yet. The closest one was … I'd do it like this: …" This is allowed **once** per conversation.

---

## 3. Explaining a Project

"Tell me about your current project" comes in **every** round. It is the most important answer after the introduction, because the next 20 minutes depend on it.

### 3.1 Structure

```
 1. PURPOSE      Who uses it for what?                    1–2 sentences, without technology
 2. OVERVIEW     Modules and technologies                 the large parts
 3. MY PART      Which module, which tasks?               "I"
 4. DEPTH        ONE difficult thing and its solution     the main part
 5. RESULT       What came out of it?                     number or effect
 6. HAND OVER    "What would you like to go deeper into?"
```

| Length | Parts | When |
|---|---|---|
| 30 seconds | 1 + 3 | Introduction, phone |
| **3 minutes** | 1–6, one example | Technical round, manager |
| **7 minutes** | 1–6 with a drawing, two examples, one decision with alternatives | "Explain it in detail", architect |

**The most frequent mistake**: beginning with the technologies. "It's a Spring Boot application with JPA and …" tells the listener nothing. First **what for**, then **how**.

### 3.2 Healthcare in 3 Minutes

> **Purpose**: "It's an application for hospitals. It accompanies patients from admission to discharge: personal data, assessments by the nurses, the electronic chart, and documents to be signed. Doctors and nurses use it all day.
>
> **Overview**: The frontend is written in Angular. The backend is Spring Boot, in layers: controller, service, repository. The data is in SQL Server, and most of the access goes through Spring Data JPA. For a few large reports, we call stored procedures.
>
> **My part**: I work on the backend. My main topics were the admission with its assessments, and the electronic signature with DocuSign.
>
> **Depth**: The admission was interesting because several things have to happen together: the case is created, a bed is assigned, and the first assessment is prepared. If one step fails, nothing may remain half finished. So it's one transaction. The audit entry is different: it must remain, even if the admission fails. So it runs in its own transaction. We noticed in the tests that `____` *(your own finding, for example: a call within the same class does not start a new transaction, so the audit service became its own bean)*.
>
> **Result**: The module has been in use since `____`. The part I'm proudest of is the search. It went from eight seconds to 300 milliseconds.
>
> Shall I tell you more about the signature, the transactions, or the search?"

The last sentence is important: **you** offer three topics that you know well.

### 3.3 Healthcare in 7 Minutes

Use the same structure, but draw (section 4.1) and add these blocks:

| Minute | Content | Drawing |
|---|---|---|
| 0–1 | Purpose, users, size: `____` hospitals, `____` users, about 500,000 patients | – |
| 1–2 | Overview from the browser to the database, external systems | 4.1 |
| 2–3 | One request step by step: the admission | 4.2 |
| 3–5 | First example: the signature with duplicate callbacks | 4.3 |
| 5–6 | Second example **or** a decision with an alternative | – |
| 6–7 | Results, what you would do differently today, handing over | – |

**The decision with an alternative** shows experience. The pattern:

> "We had two possibilities: `____` and `____`. The first one had the advantage `____`, the second one `____`. For us, `____` was more important, so we took `____`. The price was `____`."

Example:

> "For complicated reports, we could have used JPQL or stored procedures. JPQL stays in Java, is easier to test and does not depend on the database. The procedures were already there and faster with large amounts of data. For daily work we took JPA, and for a few reports procedures. The price: this logic is harder to test, and we are bound to SQL Server there."

**The complete text as a pattern** (about seven minutes with drawing and pauses):

> **(Minute 0)** "I'll tell you about our hospital application. It accompanies patients from admission to discharge. Before, much of it was on paper: the nurse filled in a form, somebody typed it in later, and the doctor asked for it on the phone. Now everybody sees the same data at the same time. About `____` people work with it.
>
> **(Minute 1, starts drawing)** On the left is the browser with an Angular application. It talks to our backend over HTTPS, and sends a token with each request. The backend is one Spring Boot application. Inside there are four modules: patient, admission, assessment and documents. At the bottom is SQL Server. And on the right, the only external system for signatures.
>
> **(Minute 2)** Let me show you a request: a nurse admits a patient. The controller checks whether all the information is there. The service opens a transaction, creates the case, occupies a bed, and prepares the first assessment. If the bed was taken in the meantime, everything is undone, and the nurse sees a clear message. The audit entry remains in any case.
>
> **(Minute 3)** The most exciting part for me was the signature. *(draws the arrow to the right)* We send a document, and the patient signs minutes or days later. The answer comes as a callback. *(draws the arrow back)* In the first weeks, we saw that some messages arrived twice. So I made the ID unique in our table. The second message is recognised and answered with 200, but it changes nothing.
>
> **(Minute 4)** The second problem: if we needed too long for the processing, the other side regarded the message as lost. So now we only save it and answer immediately. The rest happens afterwards. If the server is restarted in between, a job finds the open entries.
>
> **(Minute 5)** One decision I'd like to mention: we had to choose between JPQL and stored procedures for reports. For daily work, we stayed with JPA, because it's easier to test. For `____` large reports, we call procedures. The price is that we need our own tests for them.
>
> **(Minute 6)** The result: documents are signed without paper, and the search takes 300 milliseconds instead of eight seconds. Today I'd introduce the migration scripts from the first day, and use a queue for the callbacks.
>
> That was the overview. What would you like to go deeper into: the signature, the transactions, or the search?"

**Mark in your own version** where you draw, where you pause, and which sentence you can leave out if the time is short. "In the first weeks, we saw …" may only stay if it was like this.

**After about two minutes, look up**: does the interviewer want to ask something? A conversation is better than a lecture of seven minutes.

### 3.4 Timesheet and Attendance

**In 90 seconds:**

> **Purpose**: "The application records the working time of employees and calculates presence, overtime and absences. The result goes into the payroll, so every mistake would be visible at the end of the month.
>
> **Overview**: The logic is in the Oracle database, in PL/SQL packages, each with procedures and functions for one topic.
>
> **My part**: I wrote and extended packages for `____`: checking the entries, calculating the hours, and the monthly summary.
>
> **Depth**: The special cases were difficult: shifts over midnight, missing check-outs, public holidays. We process the entries in groups. If one entry is wrong, the whole run must not stop. So each error is written into a table with the reason, and the others go on.
>
> **Result**: The monthly run needs no manual work, except for the entries in the error table. I learned to ask for the special cases first."

**The special case as a model** – a shift over midnight:

```java
record Entry(int employee, LocalDateTime in, LocalDateTime out) {}
record Result(Map<Integer, Double> hours, List<String> errors) {}
static Result calculate(List<Entry> entries) {
    var hours = new TreeMap<Integer, Double>();
    var errors = new ArrayList<String>();
    for (Entry e : entries) {
        try {
            if (e.out() == null) throw new IllegalArgumentException("check-out is missing");
            double h = Duration.between(e.in(), e.out()).toMinutes() / 60.0;
            if (h <= 0 || h > 16) throw new IllegalArgumentException("implausible: " + h + " hours");
            hours.merge(e.employee(), h, Double::sum);
        // go on with the next one
        } catch (IllegalArgumentException x) {
            errors.add("employee " + e.employee() + ": " + x.getMessage());
        }
    }
    return new Result(hours, errors);
}
var d = LocalDate.of(2000, 1, 3);
var r = calculate(List.of(
        new Entry(1, d.atTime(9, 0), d.atTime(17, 30)),
        new Entry(2, d.atTime(22, 0), d.plusDays(1).atTime(6, 0)),              // over midnight
        new Entry(3, d.atTime(8, 0), null),
        new Entry(1, d.plusDays(1).atTime(9, 0), d.plusDays(1).atTime(8, 0))));
System.out.println(r.hours());
r.errors().forEach(System.out::println);
```
**Output**:
```
{1=8.5, 2=8.0}
employee 3: check-out is missing
employee 1: implausible: -1.0 hours
```

If only the time had been stored without the date, the night shift would have had −16 hours. This is a typical question for this project.

| Likely question | Idea for the answer |
|---|---|
| "Why packages and not single procedures?" | Group of related things, public and private parts, constants in one place, loaded together |
| "Cursor or `BULK COLLECT`?" | Row by row is slow because of the change between SQL and PL/SQL; `BULK COLLECT` with `LIMIT` and `FORALL` (Day 12) |
| "How did you handle errors?" | `EXCEPTION` block, error table written with an autonomous transaction, so that it remains after a rollback |
| "Which day does a night shift belong to?" | A rule of the department: `____`. Ask instead of guessing |

### 3.5 Supply Chain Central Tower

**In 90 seconds:**

> **Purpose**: "It's an overview for the supply chain: where are the goods, which orders are late, how full are the warehouses? The planners see everything in one place. That's where the name comes from, like a control tower.
>
> **Overview**: The data comes from several systems into a SQL Server. Procedures prepare it for reports and overviews.
>
> **My part**: I worked on the database: tables, stored procedures and indexes. And I improved slow reports.
>
> **Depth**: The best example is the report that needed 45 seconds … *(story 2.2)*.
>
> **Result**: Two seconds, with the same numbers. Besides, I learned when it's right to store something twice: the detailed data is normalised, but for the monthly overview, there is a table with prepared totals."

**The idea of the prepared totals as a model:**

```java
record Order(String warehouse, YearMonth month, int amount) {}
var random = new Random(3);
var orders = new ArrayList<Order>();
for (int i = 0; i < 100_000; i++)
    orders.add(new Order("W" + random.nextInt(5), YearMonth.of(2000, 1 + random.nextInt(12)), 1
            + random.nextInt(50)));

record Key(String warehouse, YearMonth month) {}
// the nightly job
var totals = orders.stream().collect(Collectors
        .groupingBy(o -> new Key(o.warehouse(), o.month()), Collectors.summingInt(Order::amount)));
var wanted = new Key("W2", YearMonth.of(2000, 6));
int direct = orders.stream().filter(o -> o.warehouse().equals("W2") && o.month().equals(wanted.month()))
        .mapToInt(Order::amount).sum();
System.out.println("direct: reads " + orders.size() + " rows; prepared: table with " + totals.size()
        + " rows; equal: " + (direct == totals.get(wanted)));

orders.add(new Order("W2", wanted.month(), 1000));          // a new order arrives during the day
int now = orders.stream().filter(o -> o.warehouse().equals("W2") && o.month().equals(wanted.month()))
        .mapToInt(Order::amount).sum();
System.out.println("during the day, the prepared total is behind by " + (now - totals.get(wanted)));
```
**Output**:
```
direct: reads 100000 rows; prepared: table with 60 rows; equal: true
during the day, the prepared total is behind by 1000
```

This is the price of denormalisation, in one number. Say it yourself before you are asked.

| Likely question | Idea for the answer |
|---|---|
| "What is third normal form?" | Each column depends on the key, the whole key, and nothing but the key. Example: the city belongs to the warehouse and not to every order |
| "When do you denormalise?" | If much is read and little written, and an older value is acceptable |
| "CTE or temporary table?" | CTE for readability; a temporary table if the intermediate result is large or used several times |
| "How did the data get into the system?" | `____` (nightly import, interface, files) |

### 3.6 Numbers to Know

If you do not know them exactly, find out or say "about". Fill in the table for each project on the private copy:

| Question | Healthcare | Timesheet | Supply Chain |
|---|---|---|---|
| How many users? | `____` | `____` | `____` |
| Largest table, rows | about 500,000 patients | `____` | more than 2 million |
| Requests per second / per day | `____` | – | – |
| Team size and roles | `____` | `____` | `____` |
| How long were you there? | `____` | `____` | `____` |
| Versions: Java, Spring Boot, database | `____` | `____` | `____` |
| How often was it released? | `____` | `____` | `____` |
| How many tests, which coverage? | `____` | `____` | `____` |
| Where does it run? | `____` | `____` | `____` |

**"I don't know" in a good way**: "I don't know the exact number of users. I know that at the busiest time, about `____` admissions per hour were created."

### 3.7 Words From the Three Fields

If you worked in a field, you should be able to explain its words. Interviewers from the same industry notice it immediately.

**Hospital:**

| Word | Meaning |
|---|---|
| **EHR / EMR** | Electronic health record: across several institutions / within one |
| Admission, discharge, transfer (**ADT**) | The three basic movements of a patient |
| Inpatient / outpatient | Stays overnight / only comes for a visit |
| Assessment | Structured questions with a score, for example pain or risk of falling |
| Consent form | The patient agrees to a treatment in writing |
| **HL7**, **FHIR** | Standards for exchanging medical data; FHIR uses REST and JSON |
| **HIPAA** (USA), **DPDP Act** (India), GDPR (EU) | Laws that protect personal data |
| Audit log | Who saw or changed what, and when? |

**Working time:**

| Word | Meaning |
|---|---|
| Shift, night shift | Working period, possibly over midnight |
| Overtime | Hours above the agreed time, often with a supplement |
| Regularisation | Later correction of a missing entry, with approval |
| Leave balance | Days of holiday that are left |
| Payroll | The monthly calculation of the salaries; needs our result |

**Supply chain:**

| Word | Meaning |
|---|---|
| **SKU** | Number of an article that is kept in stock |
| Lead time | Time from the order to the delivery |
| Stock level, safety stock | What is there / the reserve that should always be there |
| Backorder | Ordered but not in stock at the moment |
| Carrier | Company that transports the goods |
| Control tower | A central view of all orders and deliveries |

**Practise**: explain each project to somebody without using a word from these tables. Then once more **with** them.

### 3.8 The Two Database Projects in 3 and 7 Minutes

The 90-second versions from 3.4 and 3.5 are the core. This is how you extend them:

**Timesheet and Attendance, 3 minutes:**

| Part | Content | Time |
|---|---|---|
| Purpose | Presence, overtime, absences; result goes to payroll | 20 s |
| Overview | Entries → nightly package → summary → payroll | 25 s |
| My part | Checking, calculating, summary: `____` | 20 s |
| Depth | Night shifts, missing check-outs, error table | 80 s |
| Result | No manual work except the error list; special cases first | 25 s |
| Hand over | "Shall I go into the processing in groups or the errors?" | 10 s |

> "*(depth, written out)* The calculation itself is simple: out minus in. The special cases were difficult. A night shift begins on Monday and ends on Tuesday: which day do the hours belong to? The department decided `____`. Somebody forgets to check out: we don't guess, we write an error with the reason, and HR clarifies it. And one wrong row must not stop the run for `____` other employees. So the package processes the entries in groups, saves errors in a separate transaction, and goes on."

**Extending it to 7 minutes** – add these three blocks:

1. **Drawing** (4.4): from the terminal to the payroll. Say where you worked.
2. **Performance**: row by row with a cursor was slow. `BULK COLLECT` with a limit and `FORALL` reduced the changes between SQL and PL/SQL. Before `____`, afterwards `____`.
3. **Repeatability**: what happens if the job is started twice? First delete the summary of this month, then calculate it again, all in one transaction. The result is the same as after one run.

```java
class MonthlyJob {
    final Map<String, Double> summary = new TreeMap<>();
    // ❌ a second run doubles
    void addUp(String month, List<Double> hours) {
        hours.forEach(h -> summary.merge(month, h, Double::sum));
    }
    // ✅ idempotent
    void replace(String month, List<Double> hours) {
        summary.put(month, hours.stream().mapToDouble(h -> h).sum());
    }
}
var hours = List.of(8.0, 8.5, 7.5);
var bad = new MonthlyJob(); bad.addUp("January", hours); bad.addUp("January", hours);
var good = new MonthlyJob(); good.replace("January", hours); good.replace("January", hours);
System.out.println("started twice: add up " + bad.summary + ", replace " + good.summary);
```
**Output**:
```
started twice: add up {January=48.0}, replace {January=24.0}
```

**Supply Chain Central Tower, 3 minutes:**

| Part | Content | Time |
|---|---|---|
| Purpose | One view of orders, stock and deliveries for planners | 20 s |
| Overview | Several sources → import → normalised tables → procedures → reports | 30 s |
| My part | Tables, procedures, indexes: `____` | 20 s |
| Depth | Report from 45 s to 2 s (story 2.2) | 75 s |
| Result | Same numbers, faster; monthly totals prepared | 25 s |
| Hand over | "Shall I explain the plan or the data model?" | 10 s |

> "*(overview, written out)* The orders come from one system, the stock from the warehouses, and the deliveries from the carriers. Each source has its own numbers for the same article. So during the import, everything is translated into our own keys and checked. After that, the data is in normalised tables: the city belongs to the warehouse and not to each order. For the monthly overview, there is an additional table with totals, because the planners open it all day long and yesterday's numbers are enough there."

**Extending it to 7 minutes:**

1. **Drawing** (4.4): three sources, one import, tables, reports.
2. **Data model**: draw four tables (order, order line, article, warehouse) and explain one decision about normalisation.
3. **A second problem**: different numbers in two reports. The cause was `____` *(typical: one counted cancelled orders, the other did not)*. The solution: one common view that contains the rule, and both reports use it.

| Question for both projects | Short answer |
|---|---|
| "Why did you leave the project?" | Assigned to a new one; what I took with me: `____` |
| "Would you do it with Java today?" | "The calculation in the database yes, the control and the interfaces in Java" |
| "How did you work with the department?" | Examples with real cases, checked together before programming |

> [!TIP]
> **From Your Project**: The Healthcare project should take about 70 % of the time, because it is the current one and closest to a Java position. But for a position with a lot of SQL, begin with the supply chain report. The order is your decision.

---

## 4. Drawing the Architecture

"Please draw the architecture" – on paper, on a whiteboard, or in a tool for video calls. Practise each drawing until you can do it in two minutes. If your system was different, **change the drawings**.

### 4.1 Components

```
 ┌───────────────┐  HTTPS / JSON   ┌───────────────────────────────────────────────┐
 │ Browser       │ ───────────────►│ Spring Boot application                       │
 │ (Angular)     │   JWT           │                                               │
 └───────────────┘                 │  Security filter: who are you, may you?       │
                                   │        ▼                                      │
                                   │  Controller: check input, status codes        │
                                   │        ▼                                      │
                                   │  Service: rules, transactions                 │
                                   │   patient │ admission │ assessment │ document │
                                   │        ▼                              │       │
                                   │  Repository (Spring Data JPA)         │       │
                                   └────────┼──────────────────────────────┼───────┘
                                            ▼                              ▼
                                     ┌────────────┐                ┌───────────────┐
                                     │ SQL Server │                │ DocuSign      │
                                     │ + reports  │                │ (external)    │
                                     └────────────┘                └───────┬───────┘
                                                                           │ callback
                                            Document controller ◄──────────┘
```

**Sentences while drawing**: "At the top left is the user … The request first goes through the security filter … Here is the part I worked on … And here is the only external connection, with its answer coming back later."

### 4.2 Data Flow: an Admission

```
 Browser        Controller        AdmissionService        Repositories        AuditService
    │ POST /admissions │                  │                     │                   │
    ├─────────────────►│ @Valid           │                     │                   │
    │                  ├─────────────────►│ BEGIN               │                   │
    │                  │                  ├── find patient ────►│                   │
    │                  │                  ├── save case ───────►│                   │
    │                  │                  ├── occupy bed ──────►│                   │
    │                  │                  ├── first assessment ►│                   │
    │                  │                  ├── record ───────────┼──────────────────►│ BEGIN … COMMIT
    │                  │                  │ COMMIT (or ROLLBACK)│                   │ (stays in any case)
    │                  │◄─────────────────┤                     │                   │
    │ 201 Created      │                  │                     │                   │
    │◄─────────────────┤                  │                     │                   │
```

```java
class Db {                                                  // a very small transaction model
    final Map<String, List<String>> tables = new TreeMap<>();
    void insert(String table, String row) { tables.computeIfAbsent(table, t -> new ArrayList<>()).add(row); }
}
static void transaction(Db db, Consumer<Db> work) {
    Db copy = new Db(); db.tables.forEach((t, rows) -> copy.tables.put(t, new ArrayList<>(rows)));
    work.accept(copy);                                      // an exception leaves here: nothing is taken over
    copy.tables.forEach((t, rows) -> { if (!t.equals("audit")) db.tables.put(t, rows); });
}
static void admit(Db db, String patient, boolean bedFree) {
    transaction(db, tx -> {
        tx.insert("admission", patient);
        db.insert("audit", "admission of " + patient + " started");  // REQUIRES_NEW: directly into the database
        if (!bedFree) throw new IllegalStateException("no bed available");
        tx.insert("bed", patient);
    });
}
var db = new Db();
admit(db, "Asha", true);
try {
    admit(db, "Ravi", false);
} catch (IllegalStateException e) { System.out.println("409: " + e.getMessage()); }
System.out.println(db.tables);
```
**Output**:
```
409: no bed available
{admission=[Asha], audit=[admission of Asha started, admission of Ravi started], bed=[Asha]}
```

For Ravi, nothing remains except the entry in the audit log. This is exactly what the drawing shows.

### 4.3 Integration: a Signature

```
 Application                               DocuSign                      Patient
     │ 1. token request (signed JWT)          │                             │
     ├───────────────────────────────────────►│                             │
     │ 2. access token (limited time)         │                             │
     │◄───────────────────────────────────────┤                             │
     │ 3. create envelope with the document   │                             │
     ├───────────────────────────────────────►│ 4. e-mail / link            │
     │    ID → table, status SENT             ├────────────────────────────►│
     │                                        │ 5. signs (minutes to days)  │
     │ 6. callback: completed                 │◄────────────────────────────┤
     │◄───────────────────────────────────────┤                             │
     │ 7. 200 OK immediately                  │                             │
     ├───────────────────────────────────────►│                             │
     │ 8. later: load the document, status SIGNED                           │
```

**Three places at which you should stop while drawing:**

- At **2**: "We keep the token until shortly before it expires. Otherwise, every document would need an additional call."
- At **6**: "This message can come twice or not at all. That's why the ID is unique, and `____`."
- At **7**: "We answer immediately and do the work afterwards."

```java
class TokenCache {
    private String token; private long validUntil; int requests;
    String get(long now) {
        // 60 seconds earlier, so that it does not expire on the way
        if (token == null || now >= validUntil - 60) {
            requests++; token = "token-" + requests; validUntil = now + 3600;
        }
        return token;
    }
}
var cache = new TokenCache();
for (long second = 0; second < 7200; second += 10) cache.get(second);
System.out.println("720 documents in two hours, " + cache.requests + " token requests");
```
**Output**:
```
720 documents in two hours, 3 token requests
```

### 4.4 Database Projects

**Timesheet and Attendance:**

```
 Check-in terminal / form ──► table TIME_ENTRY
                                   │
                                   ▼   nightly job
                     ┌── package ATTENDANCE ───────────────┐
                     │ validate → calculate → summarise    │
                     └──┬──────────────┬───────────────────┘
                        ▼              ▼
              MONTHLY_SUMMARY     ERROR_LOG ──► clarified by HR
                        ▼
                     payroll
```

**Supply Chain Central Tower:**

```
 Order system ──┐
 Warehouses   ──┼──► import ──► normalised tables ──► procedures ──► reports, overviews
 Carriers     ──┘               (orders, warehouses)       │
                                                           └──► table with monthly totals (nightly)
```

### 4.5 How to Draw While Speaking

1. **First the frame**: user on the left, database at the bottom, external systems on the right.
2. **Arrows with words**: what flows, and how (HTTPS, SQL, callback)?
3. **Mark your part**: "I worked on this box."
4. **At most ten boxes.** Details only when asked.
5. **Speak while drawing**, and pause before the next part.
6. **Say what is missing**: "I've left out logging and monitoring here."

| Question about the drawing | Answer idea |
|---|---|
| "What happens if this box fails?" | Go through each one: application, database, DocuSign |
| "Where is the bottleneck?" | The database, because all requests end there |
| "How would you scale it?" | The application is stateless because of the JWT, so more instances. Then cache and replica (Day 22) |
| "Where are the logs?" | `____` |
| "Why not microservices?" | Team size, one common transaction for the admission, simpler operation. A good candidate for splitting off would be the signature module, because it is already asynchronous |

---

## 5. Questions That Dig Deeper

The interviewer now takes one point and asks "why?" several times. For each topic: a short answer, the next level, and a model of it.

### 5.1 "Why Spring Boot?"

> "Because it takes over what every application needs: a server, configuration, security, database access. So we write mainly the logic of the hospital. The team knew Spring, there are many ready-made connections, and it is easy to test."

**One level deeper**: "And what are the disadvantages?"

> "A lot happens in the background. If you don't know auto-configuration, you look for errors for a long time. And it starts more slowly and needs more memory than a small framework. For our application, which runs all the time, this didn't matter."

| Alternative | When it would be better |
|---|---|
| Quarkus, Micronaut | Very fast start and little memory, for example in functions in the cloud |
| Jakarta EE on an application server | If the company already operates such servers |
| Node.js | If the team writes JavaScript everywhere |
| Plain Java | A small tool without the web |

> **Interviewer**: What does Spring Boot do when it starts?
>
> **You**: It creates the context, looks for my components, and configures everything that it finds on the classpath. If the driver for SQL Server is there, it creates a data source. Then it starts Tomcat.
>
> **Interviewer**: How do you find out why a configuration was not applied?
>
> **You**: I start with `--debug`. Then a report shows which conditions were true and which were not.
>
> **Interviewer**: Which one have you replaced yourself?
>
> **You**: `____`. For example the `ObjectMapper` for the date format, or the thread pool for `@Async`.

### 5.2 "Why a Layered Architecture?"

> "Everyone in the team finds their way immediately. The rules are in the service and can be tested without the web and a database. We also call the same service from a nightly job. If the logic were in the controller, this would not be possible."

**One level deeper**: "Which disadvantages did you notice?"

> "For simple data, a method only passes the call on. And there is a danger that services become too large. We had one with `____`, and we divided it by topics."

**"What belongs where?"** – the quick test:

| Code | Layer |
|---|---|
| "Is the field empty?" | Controller (`@Valid`) |
| "May this patient be admitted a second time?" | Service |
| "Give me all open cases of this ward" | Repository |
| "409 for a duplicate admission" | `@RestControllerAdvice` |
| "Send an e-mail after the admission" | Service or event listener, after the commit |

**A dialogue:**

> **Interviewer**: Your controller calls the repository directly in one place. Is that bad?
>
> **You**: For a simple list without rules, it works. But then there are two ways, and the next person copies the shorter one also where a rule is needed. We therefore stayed consistent.
>
> **Interviewer**: Where does the conversion from entity to DTO happen?
>
> **You**: `____`. I prefer the service, because the LAZY data is still available there, inside the transaction.

### 5.3 "How Did You Handle Errors?"

> "The services throw exceptions from the language of the hospital, such as *patient not found* or *already admitted*. One central class with `@RestControllerAdvice` turns them into status codes and one common format. So there is no try-catch in the controllers. The user gets an understandable message and an error number, and the details are only in the log."

```java
sealed abstract class HospitalException extends RuntimeException {
    HospitalException(String m) { super(m); }
}
final class NotFound extends HospitalException {
    NotFound(String what, long id) { super(what + " " + id + " does not exist"); }
}
final class AlreadyAdmitted extends HospitalException {
    AlreadyAdmitted(long id) { super("patient " + id + " is already admitted"); }
}

record ErrorResponse(int status, String message, String errorId) {}
static ErrorResponse handle(RuntimeException e, String errorId) {
    return switch (e) {
        case NotFound n -> new ErrorResponse(404, n.getMessage(), errorId);
        case AlreadyAdmitted a -> new ErrorResponse(409, a.getMessage(), errorId);
        // NO details
        default -> new ErrorResponse(500, "An error has occurred. Please give this number to the support.", errorId);
    };
}
System.out.println(handle(new NotFound("patient", 7), "e-1"));
System.out.println(handle(new AlreadyAdmitted(8), "e-2"));
System.out.println(handle(new NullPointerException("Cannot invoke \"Bed.getWard()\""), "e-3"));
```
**Output**:
```
ErrorResponse[status=404, message=patient 7 does not exist, errorId=e-1]
ErrorResponse[status=409, message=patient 8 is already admitted, errorId=e-2]
ErrorResponse[status=500, message=An error has occurred. Please give this number to the support., errorId=e-3]
```

> **Interviewer**: Why unchecked exceptions?
>
> **You**: With checked ones, every method between the repository and the controller would have to declare them, although it can't do anything about them. And Spring only rolls back by default with unchecked ones.
>
> **Interviewer**: What do you do with a checked one, for example an IOException?
>
> **You**: I wrap it into my own exception and pass on the cause. Otherwise, the real reason would be missing in the log.
>
> **Interviewer**: How do you find an error that a user reports?
>
> **You**: By the error number. It is in the log with all details. `____` *(tool, for example Kibana or Splunk)*.

### 5.4 "How Did You Test?"

> "Mostly with unit tests with JUnit and Mockito for the services, above all for the calculation of the scores and the rules of the admission. For the web layer, there are tests with MockMvc: status codes, validation, permissions. And a few with a database for our own queries. Everything runs in the pipeline before each merge."

**Honest version, if there was less**: "The coverage was not even. The new parts were well tested, the old ones hardly. When I changed something old, I first wrote a test for the present behaviour."

| Next question | Answer idea |
|---|---|
| "What coverage did you have?" | `____` %. "More important to me: are the special cases of the score covered?" |
| "What do you **not** test with mocks?" | Queries. A mock always says yes. That needs a real database, for example with Testcontainers |
| "How do you test the DocuSign connection?" | A simulated server (WireMock) that also answers with 500, slowly, or twice |
| "Give me an example of a good test" | The limit values of a score |

```java
static String risk(int score) {
    if (score < 0 || score > 10) throw new IllegalArgumentException("score " + score);
    return score >= 7 ? "HIGH" : score >= 4 ? "MEDIUM" : "LOW";
}
// exactly at the limits
var expected = new TreeMap<>(Map.of(0, "LOW", 3, "LOW", 4, "MEDIUM", 6, "MEDIUM", 7, "HIGH", 10,
        "HIGH"));
expected.forEach((s, r) -> System.out.print(s + (risk(s).equals(r) ? " ok  " : " WRONG  ")));
for (int bad : new int[]{-1, 11}) try {
    risk(bad);
    System.out.print(bad + " WRONG ");
} catch (IllegalArgumentException e) { System.out.print(bad + " refused  "); }
System.out.println();
```
**Output**:
```
0 ok  3 ok  4 ok  6 ok  7 ok  10 ok  -1 refused  11 refused  
```

Errors sit at the limits: `>` instead of `>=`. A test with 5 would find nothing.

**A dialogue:**

> **Interviewer**: You say 80 % coverage. Is that good?
>
> **You**: The number alone says little. A test without an assertion also increases it. I look at whether the limits of the scores and the error cases are covered.
>
> **Interviewer**: Did you write tests before the code?
>
> **You**: For calculations often, because the examples came from the department. For the rest, usually together with the code.
>
> **Interviewer**: What do you do with a test that fails sometimes?
>
> **You**: Find the reason, usually time, order or shared data. If I can't do it immediately, I switch it off visibly, with a ticket. A test that nobody believes is worse than none.

### 5.5 "How Did You Validate the Input?"

> "In three places. In the frontend, so that the user sees it immediately. In the controller with Bean Validation, because nobody has to use our frontend. And in the database with constraints, as the last protection. Rules that need data, such as 'the bed must be free', are in the service."

| Level | Checks | Example | Answer |
|---|---|---|---|
| Frontend | Convenience | Required field is red | – |
| Controller | Format | `@NotBlank`, `@Past`, `@Size` | 400 |
| Service | Rules | Discharge not before admission | 409 or 422 |
| Database | Last protection | `UNIQUE`, `NOT NULL`, `CHECK` | 409 |

**A typical follow-up**: "Why do you need the database constraint if the service checks?" – "Two requests can check at the same time and both find that it's free" (Day 22, section 7).

**All errors at once**, not one after the other:

```java
record Request(String name, LocalDate born, String ward) {}
static Map<String, String> check(Request r, LocalDate today) {
    var errors = new TreeMap<String, String>();
    if (r.name() == null || r.name().isBlank()) errors.put("name", "must not be empty");
    if (r.born() == null || r.born().isAfter(today)) errors.put("born", "must be in the past");
    if (!Set.of("ICU", "OPD").contains(String.valueOf(r.ward()))) errors.put("ward", "unknown ward " + r.ward());
    return errors;
}
System.out.println(check(new Request(" ", LocalDate.of(2090, 1, 1), "X"), LocalDate.of(2000, 1, 1)));
System.out.println(check(new Request("Asha", LocalDate.of(1990, 1, 1), "ICU"), LocalDate.of(2000, 1, 1)));
```
**Output**:
```
{born=must be in the past, name=must not be empty, ward=unknown ward X}
{}
```

**A dialogue:**

> **Interviewer**: Where do you check that the discharge is after the admission?
>
> **You**: In the service, because it needs two pieces of data. Within a single request object, my own annotation would work as well.
>
> **Interviewer**: What does the user see?
>
> **You**: All errors at once, at the right field. The response contains a map from the field to the message.
>
> **Interviewer**: And if somebody sends 10 MB of text in the field for remarks?
>
> **You**: `@Size` in the DTO, a limit for the size of the request on the server, and the length of the column in the database.

### 5.6 "How Did You Use Transactions?"

> "`@Transactional` is on the service methods. The admission writes to several tables, and either everything is saved or nothing. The audit log has `REQUIRES_NEW`, so that it remains even after a rollback. Methods that only read are marked with `readOnly = true`."

**What comes next, almost certainly:**

| Question | Short answer |
|---|---|
| "What happens with a checked exception?" | No rollback by default. With `rollbackFor = Exception.class`, there is one |
| "And if you call the audit method in the same class?" | The proxy is not involved, so there is no new transaction. It must be another bean |
| "What is dangerous about `REQUIRES_NEW`?" | It needs a **second** connection. If the pool is empty, the application waits for itself |
| "May you call DocuSign inside the transaction?" | No: the connection to the database would be blocked while waiting. And the call cannot be rolled back |

The third point, made visible with a pool of two connections:

```java
static int finished(int poolSize, int requests) throws InterruptedException {
    var connections = new Semaphore(poolSize);
    var ok = new AtomicInteger();
    var allStarted = new CountDownLatch(requests); var allTried = new CountDownLatch(requests);
    try (var threads = Executors.newFixedThreadPool(requests)) {
        for (int i = 0; i < requests; i++) threads.submit(() -> {
            connections.acquire();                          // outer transaction
            allStarted.countDown(); allStarted.await();
            boolean second = connections.tryAcquire(300, TimeUnit.MILLISECONDS);  // REQUIRES_NEW
            if (second) { ok.incrementAndGet(); connections.release(); }
            allTried.countDown(); allTried.await();
            connections.release();
            return null;
        });
    }
    return ok.get();
}
System.out.println("pool 2, 2 requests at the same time: " + finished(2, 2) + " finished");
System.out.println("pool 3, 2 requests at the same time: " + finished(3, 2) + " finished");
```
**Output**:
```
pool 2, 2 requests at the same time: 0 finished
pool 3, 2 requests at the same time: 2 finished
```

If all requests hold their first connection and wait for the second one, nobody can go on. Hardly any applicant knows this point, and it makes a good impression.

**A dialogue:**

> **Interviewer**: Why is `@Transactional` on the service and not on the repository?
>
> **You**: Because the service knows what belongs together. Each repository method alone would be its own transaction, and a half-finished admission would be possible.
>
> **Interviewer**: Which isolation level did you use?
>
> **You**: The default of SQL Server, read committed. For the assignment of the beds, that is not enough. There a constraint protects us.
>
> **Interviewer**: What did you see when two nurses changed the same patient?
>
> **You**: `____`. A version column with `@Version` is suitable: the second one gets a 409 and sees the new state.

### 5.7 "Tell Me More About the Signature Integration"

The first three levels are in 2.1 and 4.3. Now it becomes detailed:

| Question | Short answer |
|---|---|
| "How does the login work?" | OAuth 2.0 with a JWT: we sign a request with our private key and get an access token. No user has to log in |
| "Where is the private key?" | Not in the code or in Git, but in a secret store (`____`) |
| "How do you check the callback?" | HMAC over the body with a shared secret, compared in constant time |
| "What happens with the order of the events?" | *declined* after *completed* is not possible, but an older message can arrive later. So only allow certain changes of the status |
| "How do you test it?" | Provider's test environment, WireMock in the pipeline |
| "What if the provider changes its API?" | Only the adapter class changes (Day 21) |

```java
static String hmac(String secret, String body) throws Exception {
    var mac = javax.crypto.Mac.getInstance("HmacSHA256");
    mac.init(new javax.crypto.spec.SecretKeySpec(secret.getBytes(), "HmacSHA256"));
    return Base64.getEncoder().encodeToString(mac.doFinal(body.getBytes()));
}
static boolean genuine(String secret, String body, String signature) throws Exception {
    // constant time
    return java.security.MessageDigest.isEqual(hmac(secret, body).getBytes(), signature.getBytes());
}
String body = "{\"envelope\":\"env-7\",\"status\":\"completed\"}";
String signature = hmac("shared-secret", body);             // the provider sends this in a header
System.out.println("genuine: " + genuine("shared-secret", body, signature));
System.out.println("changed: " + genuine("shared-secret", body.replace("env-7", "env-8"), signature));
```
**Output**:
```
genuine: true
changed: false
```

**Important**: calculate it over the **unchanged** body, before the JSON is converted. A single different space, and the check fails.

### 5.8 "Why Stored Procedures?"

> "For large amounts of data, it's faster to calculate where the data is, instead of sending millions of rows through the network. In the timesheet project, the whole logic was in packages, because several applications used the same database. In the hospital project, we only used procedures for a few reports."

| For | Against |
|---|---|
| Fewer network calls, close to the data | Hard to test automatically |
| Several applications share the logic | Tied to one database product |
| Permissions only on the procedure | Easily forgotten in version control (✅ migration scripts) |
| Execution plan can be reused | The database is harder to scale than the application |

**Follow-up**: "Function or procedure?" – A function returns a value and can be used in a `SELECT`. A procedure can change data, have several outputs and control transactions (Day 12).

**A dialogue:**

> **Interviewer**: How do you test a stored procedure?
>
> **You**: With a test that creates known data, calls the procedure, compares the result and rolls everything back. For the report, I compared the old and the new version with `EXCEPT`.
>
> **Interviewer**: How do you deploy it?
>
> **You**: As a script in the repository, with `CREATE OR ALTER`. Then it's visible who changed what.
>
> **Interviewer**: Should new logic go into a procedure?
>
> **You**: Only if a lot of data is calculated there. Rules that change often belong in Java, where we can test them easily.

### 5.9 "How Do You Approach a Slow Query?"

This answer should come without thinking, as a fixed sequence:

```
 1. MEASURE     which query, how long, how often, with which parameters?
 2. PLAN        actual execution plan: scan? large difference between estimated and actual rows?
 3. CAUSE       missing index │ function on the column │ too many columns │ N+1 │ old statistics │ locks
 4. ONE change  then measure again
 5. COMPARE     is the result still the same? do writes become slower?
 6. KEEP        note it, monitor it
```

**A function on the column** makes the index useless. The same effect with a `TreeMap` as an index:

```java
var index = new TreeMap<String, Integer>();                 // sorted by name, like a B-tree index
for (int i = 0; i < 100_000; i++) index.put("PATIENT%06d".formatted(i), i);

long read = index.subMap("PATIENT01234", "PATIENT01235").size();
System.out.println("LIKE 'PATIENT01234%'   → range in the index, " + read + " entries read");
long all = index.keySet().stream().filter(k -> k.toLowerCase().contains("01234")).count();
System.out.println("LOWER(name) LIKE '%01234%' → " + index.size() + " entries read, " + all + " found");
```
**Output**:
```
LIKE 'PATIENT01234%'   → range in the index, 10 entries read
LOWER(name) LIKE '%01234%' → 100000 entries read, 11 found
```

> **Interviewer**: The query is fast for you, but slow for the user. Why?
>
> **You**: Other parameters, for example a ward with a hundred times more data. Or a plan that was made for other parameters: parameter sniffing. Or locks from other transactions.
>
> **Interviewer**: How do you see locks?
>
> **You**: In SQL Server with `sys.dm_exec_requests` and the column `blocking_session_id`, or in the activity monitor.
>
> **Interviewer**: The index is there but isn't used. Why?
>
> **You**: A function on the column, a wrong data type in the comparison, a `LIKE` with a percent sign at the beginning, or the query returns so many rows that reading the whole table is cheaper.

### 5.10 "What Would You Do Differently Today?"

**Behind it**: do you think about your work? "Nothing" is the worst answer. "Everything" is the second worst.

The pattern: *decision then → reason then → what we learned → today*.

> "Three things. **First**: we introduced the migration scripts only after a failed release. Today I'd use Flyway from the first day. **Second**: the callback processing is asynchronous with `@Async`. If the server is restarted at this moment, a task is lost. We had the table to catch up. Today I'd use a message queue. **Third**: `____` *(your own point)*. At that time, the decisions were understandable. We were under time pressure, and there were few documents."

**Suitable topics** from your stories, if they apply:

| Decision | Today |
|---|---|
| Tests added later | Interface tests from the beginning |
| `HashMap` as a cache in a bean | Caffeine with a TTL and a size limit |
| `RestTemplate` | `RestClient` (Spring Boot 3.2+) |
| Search with `LIKE '%…%'` | Full-text index from the beginning |
| Large service class | Divided by topics |
| Logic twice, in Java and SQL | One place, or at least one common test |

**A dialogue:**

> **Interviewer**: Why didn't you do it that way at the time?
>
> **You**: We expected few documents, and a queue would have been one more system to operate. For the beginning, that was reasonable.
>
> **Interviewer**: When would have been the right time to change it?
>
> **You**: When the first task was lost. We extended the table then, which was enough. With ten times as many documents, I'd introduce the queue.
>
> **Interviewer**: Did you suggest it?
>
> **You**: `____`. *(Only the truth. "No, not at that time. Today I would" is a good answer.)*

### 5.11 "How Did You Use JPA, and What Went Wrong?"

> "Entities for patient, admission and assessment, with LAZY relationships everywhere. What went wrong at first: a list of 100 patients with their admissions was slow. In the SQL log, I saw 101 queries. We solved it with `JOIN FETCH` for this one list, and with projections for overviews that only need some columns."

| Next question | Short answer |
|---|---|
| "Why not EAGER everywhere?" | Then **every** query loads everything, also where nobody needs it |
| "What is a `LazyInitializationException`?" | Access to a LAZY relationship after the session has ended. Solution: load what is needed in the service, or return a DTO |
| "Why no entities in the response?" | Endless loops in the JSON, unwanted fields, and the API changes with the table |
| "`save()` for a changed entity?" | Not necessary inside a transaction: dirty checking recognises the change |
| "What do you do for 50,000 new rows?" | JDBC batch, `flush` and `clear` in groups, or a bulk import |

```java
class Session {                                             // counts what Hibernate would send
    int queries;
    List<Integer> patients() { queries++; return IntStream.rangeClosed(1, 100).boxed().toList(); }
    List<String> admissions(int patient) { queries++; return List.of("A" + patient); }
    Map<Integer, List<String>> patientsWithAdmissions() {
        queries++;
        return IntStream.rangeClosed(1, 100).boxed().collect(Collectors.toMap(p -> p, p -> List.of("A" + p)));
    }
    Map<Integer, List<String>> admissionsOf(List<Integer> ids) {
        queries++;
        return ids.stream().collect(Collectors.toMap(p -> p, p -> List.of("A" + p)));
    }
}
var lazy = new Session(); lazy.patients().forEach(lazy::admissions);
var fetch = new Session(); fetch.patientsWithAdmissions();
var batch = new Session();
var ids = batch.patients();
for (int i = 0; i < ids.size(); i += 25) batch.admissionsOf(ids.subList(i, Math.min(i + 25, ids.size())));
System.out.println("LAZY in a loop: " + lazy.queries + ", JOIN FETCH: " + fetch.queries
        + ", batch size 25: " + batch.queries);
```
**Output**:
```
LAZY in a loop: 101, JOIN FETCH: 1, batch size 25: 5
```

The third way (`hibernate.default_batch_fetch_size`) is the simplest one if pagination is needed.

**A dialogue:**

> **Interviewer**: How did you notice the N+1 problem?
>
> **You**: The list took two seconds with the test data of 100 patients. In the log, I saw the same query again and again, only with another ID.
>
> **Interviewer**: How do you prevent it from coming back?
>
> **You**: With a test that counts the number of queries. Hibernate has statistics for that. If someone adds a loop, the test fails.
>
> **Interviewer**: And `JOIN FETCH` with two lists at once?
>
> **You**: With two `List` relationships, there is a `MultipleBagFetchException`. I load one with `JOIN FETCH` and the other with a second query, or by batch size.

### 5.12 "You Loaded the Dashboard in Parallel. How?"

> "The page needs four independent things: personal data, earlier stays, laboratory values and medication. One after the other, the times add up. With `CompletableFuture`, all four run at the same time, and the slowest one decides."

```java
static String load(String what, int ms) {
    try { Thread.sleep(ms); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    return what;
}

var parts = new LinkedHashMap<String, Integer>();
parts.put("patient", 100); parts.put("stays", 150); parts.put("laboratory", 200); parts.put("medication", 150);

long t = System.nanoTime();
parts.forEach((what, ms) -> load(what, ms));
long oneByOne = (System.nanoTime() - t) / 1_000_000;

t = System.nanoTime();
try (var pool = Executors.newFixedThreadPool(4)) {
    var futures = parts.entrySet().stream()
            .map(p -> CompletableFuture.supplyAsync(() -> load(p.getKey(), p.getValue()), pool)
                    .completeOnTimeout("(not available)", 1, TimeUnit.SECONDS))
            .toList();
    System.out.println(futures.stream().map(CompletableFuture::join).toList());
}
long parallel = (System.nanoTime() - t) / 1_000_000;
System.out.println("one after the other: about " + Math.round(oneByOne / 100.0) * 100
        + " ms, parallel: about " + Math.round(parallel / 100.0) * 100 + " ms");
```
**Output**:
```
[patient, stays, laboratory, medication]
one after the other: about 600 ms, parallel: about 200 ms
```

| Next question | Short answer |
|---|---|
| "Why your own pool?" | The common pool is shared by the whole JVM and is made for calculations, not for waiting |
| "What if the laboratory doesn't answer?" | Time limit and a replacement value. The rest of the page still appears |
| "Is the transaction passed on?" | No. It belongs to the thread. Each part has its own |
| "And the logged-in user?" | Also belongs to the thread; needs a `DelegatingSecurityContextExecutor` |
| "How would you do it with Java 21?" | Virtual threads: normal code, one thread per task (Day 10) |

The last three points show whether somebody has really done it.

### 5.13 "How Do Login and Permissions Work?"

> "The user logs in once and gets a JWT with a limited time. The browser sends it with each request. A filter checks the signature and the date and stores the user in the security context. Then `@PreAuthorize` decides at the method who may do what."

**Permission by role is not enough in a hospital**: a nurse may see patients, but only those of the own ward. This rule needs data:

```java
record User(String name, String role, Set<String> wards) {}
record Patient(int id, String ward) {}
static boolean maySee(User u, Patient p) {
    return switch (u.role()) {
        case "ADMIN" -> false;                              // manages accounts, but does not need medical data!
        case "DOCTOR", "NURSE" -> u.wards().contains(p.ward());
        default -> false;                                   // unknown → no
    };
}
var patient = new Patient(7, "ICU");
for (var u : List.of(new User("nurse A", "NURSE", Set.of("ICU")),
        new User("nurse B", "NURSE", Set.of("OPD")), new User("admin", "ADMIN", Set.of())))
    System.out.println(u.name() + ": " + (maySee(u, patient) ? "200" : "403"));
```
**Output**:
```
nurse A: 200
nurse B: 403
admin: 403
```

| Next question | Short answer |
|---|---|
| "What is in the token?" | User, roles, expiry. **No** medical data, because everybody can read the content |
| "How do you block a user immediately?" | Short lifetime plus refresh token, or a list of blocked tokens |
| "401 or 403?" | 401: I don't know who you are. 403: I know you, but you may not |
| "What about an emergency?" | *Break the glass*: access with a reason, and the audit log reports it |

**A dialogue:**

> **Interviewer**: What happens if somebody changes the patient number in the address?
>
> **You**: The service checks whether this user may see this patient. If not, there is a 403, or a 404 so that nobody learns that the patient exists. And the attempt is in the audit log.
>
> **Interviewer**: Do you know what this attack is called?
>
> **You**: *Insecure direct object reference*, today *broken access control*, number one in the OWASP list.
>
> **Interviewer**: How do you test it?
>
> **You**: With MockMvc and two users: the right one gets 200, the wrong one 403. For each interface with an ID.

### 5.14 "How Do You Notice That Something Is Wrong?"

> "`____` *(your tools)*. In general, there are three levels: logs say **what** happened, metrics say **how much** and **how fast**, and traces show **where** the time was spent. For us, an alarm came if `____`."

**Good log lines** have a number that connects them, and no personal data:

| ❌ | ✅ |
|---|---|
| `Error!` | `admission failed, request=e-3, case=4711, reason=no bed available` |
| `Patient Asha Rao, born 1990 …` | `patient=7` |
| The same exception on five levels | Once, where it is handled |

**Which metrics?** For each interface: number of requests, share of errors, duration. For the duration, the average is misleading:

```java
var random = new Random(4);
int[] ms = IntStream.range(0, 1000).map(i -> i % 25 == 0
        ? 3000 + random.nextInt(1000) : 40 + random.nextInt(40)).sorted().toArray();
System.out.printf("average %.0f ms, median %d ms, p95 %d ms, p99 %d ms%n",
        Arrays.stream(ms).average().getAsDouble(), ms[500], ms[950], ms[990]);
```
**Output**:
```
average 197 ms, median 60 ms, p95 79 ms, p99 3791 ms
```

The average describes nobody: most users wait 60 ms, and one in 25 waits more than three seconds. The 99th percentile shows it, the 95th does not see it here.

**A dialogue:**

> **Interviewer**: An alarm comes at night: the response time is ten times higher. What do you do?
>
> **You**: First look at what changed: a release, more requests, a nightly job? Then at the slowest interfaces, and in the database at locks.
>
> **Interviewer**: And if it was the release?
>
> **You**: Back to the last version. I look for the cause afterwards.
>
> **Interviewer**: What do you do the next day?
>
> **You**: Write down briefly what happened, when we noticed it, and what we change. Without names. The most interesting question is why the alarm didn't come earlier.

### 5.15 "How Does Your Code Get Into Production?"

```
 branch ─► pull request ─► pipeline: build, tests, analysis ─► review ─► merge
                                                                          │
   production ◄── approval ◄── staging, user test ◄── test system ◄── image / artifact
```

> "I create a branch from the main branch and push small commits. The pipeline builds and tests. A colleague reviews. After the merge, the version goes to the test system automatically, and after the approval to production, with the migration scripts. We release every `____` weeks."

| Next question | Short answer |
|---|---|
| "What if the release has an error?" | Back to the last version. This only works if the database fits **both** versions |
| "How do you rename a column without downtime?" | Four steps: add new, write both, copy and read new, delete old |
| "Which tools?" | `____` (Jenkins, GitHub Actions, Azure DevOps …) |
| "Do you use Docker?" | The truth: `____`. The concepts are in Day 18 |

**Renaming a column, step by step** – every version works with the database before and after it:

| Release | Database | Application |
|---|---|---|
| 1 | Column `ward_name` is added | Writes to both, reads the old one |
| 2 | Old values are copied | Writes to both, reads the new one |
| 3 | – | Only uses the new one |
| 4 | Column `ward` is deleted | – |

**A dialogue:**

> **Interviewer**: How long does it take from the merge to production?
>
> **You**: `____`. The technical part takes minutes, the approval takes longer.
>
> **Interviewer**: What would you improve?
>
> **You**: Smaller releases. If only one thing changes, everybody immediately knows what caused the error.

### 5.16 "Which Patterns Did You Use?"

> "Consciously the strategy: each type of assessment calculates its score differently. With each new type, we add one class. And the observer in the form of Spring events: after an admission, several parts react without knowing each other."

```java
interface ScoringStrategy { String type(); int score(Map<String, Integer> answers); }
record Pain() implements ScoringStrategy {
    public String type() { return "PAIN"; }
    public int score(Map<String, Integer> a) { return a.get("level"); }
}
record FallRisk() implements ScoringStrategy {
    public String type() { return "FALL"; }
    public int score(Map<String, Integer> a) { return (a.get("age") > 65 ? 2 : 0) + a.get("falls") * 3; }
}
class AssessmentService {
    private final Map<String, ScoringStrategy> strategies;
    AssessmentService(List<ScoringStrategy> all) {          // Spring provides all beans of this type
        strategies = all.stream().collect(Collectors.toMap(ScoringStrategy::type, s -> s));
    }
    int score(String type, Map<String, Integer> answers) {
        var s = strategies.get(type);
        if (s == null) throw new IllegalArgumentException("no calculation for " + type);
        return s.score(answers);
    }
}
var service = new AssessmentService(List.of(new Pain(), new FallRisk()));
System.out.println(service.score("PAIN", Map.of("level", 7)) + " "
        + service.score("FALL", Map.of("age", 70, "falls", 1)));
try {
    service.score("WOUND", Map.of());
} catch (IllegalArgumentException e) { System.out.println(e.getMessage()); }
```
**Output**:
```
7 5
no calculation for WOUND
```

**Next question**: "What happens if two classes have the same type?" – `toMap` throws an exception at the **start** of the application. This is good: the error appears immediately and not at the first patient.

### 5.17 "Did You Use a Cache?"

> "For master data that hardly ever changes: wards, types of assessments, texts. In memory with a time limit. Not for patient data: an old allergy entry could be dangerous."

This answer is stronger than "yes, Redis", because it contains a **boundary**.

| Next question | Short answer |
|---|---|
| "What if there are two instances?" | Each has its own cache. With a TTL of a few minutes, this is all right for master data |
| "How is an entry deleted after a change?" | `@CacheEvict` at the method that changes it, and the TTL for the other instance |
| "How do you know that the cache helps?" | Hit rate over Micrometer: `____` % |

### 5.18 "How Did You Work With the Frontend Team?"

> "We agreed on the interface first, before anybody programmed: address, fields, errors. I delivered fixed example data on the first day, so the Angular colleagues could start. Changes were discussed beforehand, and we only added fields and did not rename any."

| Next question | Short answer |
|---|---|
| "What is CORS, and when did you need it?" | The browser blocks calls to another origin unless the server allows them. Needed when frontend and backend run at different addresses |
| "How do you change an interface that is in use?" | New optional fields are harmless. For everything else, a new version (`/v2`), and the old one stays for a while |
| "How large was a page of a list?" | `____` rows; with page number and total, or with a cursor for very long lists |
| "Who checks the permissions, frontend or backend?" | **Always** the backend. The frontend only hides buttons |

Which changes are dangerous? A small check of two versions of an interface:

```java
record Api(Map<String, String> response, Set<String> required) {}
static List<String> breaking(Api before, Api after) {
    var problems = new ArrayList<String>();
    before.response().forEach((field, type) -> {
        if (!after.response().containsKey(field)) problems.add("field removed: " + field);
        else if (!after.response().get(field).equals(type)) problems.add("type changed: " + field);
    });
    after.required().stream().filter(f -> !before.required().contains(f)).sorted()
            .forEach(f -> problems.add("new required input: " + f));
    return problems;
}
var v1 = new Api(new TreeMap<>(Map.of("id", "number", "name", "string")), Set.of("name"));
var better = new Api(new TreeMap<>(Map.of("id", "number", "name", "string", "ward", "string")), Set.of("name"));
var worse = new Api(new TreeMap<>(Map.of("id", "string", "fullName", "string")), Set.of("name", "ward"));
System.out.println("only added: " + breaking(v1, better));
System.out.println("rebuilt:    " + breaking(v1, worse));
```
**Output**:
```
only added: []
rebuilt:    [type changed: id, field removed: name, new required input: ward]
```

> **Interviewer**: The frontend shows a wrong value. How do you find out whose mistake it is?
>
> **You**: I look at the response in the network tab of the browser. If the value is wrong there, it's on our side, otherwise in the display. I send the colleague the request with it, instead of just writing that it isn't our fault.
>
> **Interviewer**: Have you ever changed something in Angular yourself?
>
> **You**: `____`. For example small changes to texts and fields. I can read it, but I'm not a frontend developer.

---

## 6. Traps in Your Own Stories

Interviewers listen carefully. These places in your stories invite follow-up questions. If you know the answers, they become strengths:

| You say | The interviewer thinks | Be prepared with |
|---|---|---|
| "An index on date, status, warehouse" | The date is a range. Should it not be at the end? | "Columns with `=` first, then the range: `(status, warehouse_id, order_date)` is usually better. With the date first, only the date limits the range." Check what it was really like |
| "An index on the name for `LIKE '%john%'`" | A normal index does not help here | "Right. It helps for `LIKE 'john%'`. For the middle of the text we needed the **full-text index**." |
| "Full-text index instead of `LIKE '%john%'`" | It searches for words and not for parts of words | "Yes, `ohn` is no longer found. The department only needed whole words and beginnings." |
| "I rewrote it as a hash join" | You do not write a join type, the optimiser chooses it | "I changed the query and the index so that the optimiser chose a hash join. I did not force it." |
| "`HashMap` as a cache" | In a singleton bean? Thread-safe? | "Within **one** request, as a local variable. For shared data, a `ConcurrentHashMap`." |
| "`ConcurrentHashMap` with segments" | Only until Java 7 | "Since Java 8: CAS and a lock per bucket" |
| "`TreeMap`, sorted by date" | Two patients on the same day? | "The key was date **and** ID" – otherwise one would overwrite the other |
| "`CompletableFuture` for four parallel queries" | Which thread pool? What about the transaction? | "Our own pool. Each query has its own transaction, only reading." |
| "`@Async` for the callback" | What about a restart? | "Saved in the table first, a job processes open entries" |
| "101 queries became one" with `JOIN FETCH` | Together with pagination? | "Not together with pages: Hibernate would load everything into memory. There we use two queries or a batch size" (Day 15) |
| "No error for months" | Are you measuring it at all? | How it is monitored: `____` |

Try two of them out:

```java
record P(String name, LocalDate admitted, int id) {}
var day = LocalDate.of(2000, 1, 3);
var patients = List.of(new P("Asha", day, 1), new P("Ravi", day, 2), new P("Meera", day.plusDays(1), 3));

var wrong = new TreeMap<LocalDate, P>();
patients.forEach(p -> wrong.put(p.admitted(), p));
System.out.println("key = date: " + wrong.size() + " of 3 patients, first: "
        + wrong.firstEntry().getValue().name());

var right = new TreeSet<>(Comparator.comparing(P::admitted).thenComparing(P::id));
right.addAll(patients);
System.out.println("date and ID: " + right.size() + " of 3 patients, first: " + right.first().name());
```
**Output**:
```
key = date: 2 of 3 patients, first: Ravi
date and ID: 3 of 3 patients, first: Asha
```

```java
record Row(LocalDate date, String status, int warehouse) {}
var random = new Random(2); var start = LocalDate.of(2000, 1, 1);
var rows = Stream.generate(() -> new Row(start.plusDays(random.nextInt(365)), random.nextInt(10) == 0
        ? "OPEN" : "DONE", random.nextInt(50))).limit(200_000).toList();
var from = start.plusDays(100); var to = start.plusDays(190);
Predicate<Row> inRange = r -> !r.date().isBefore(from) && r.date().isBefore(to);
// the index can only limit the date, the rest is checked entry by entry
long dateFirst = rows.stream().filter(inRange).count();
long equalFirst = rows.stream().filter(r -> r.status().equals("OPEN") && r.warehouse() == 7)
        .filter(inRange).count();
System.out.println("index (date, status, warehouse): reads " + dateFirst + " entries");
System.out.println("index (status, warehouse, date): reads " + equalFirst + " entries, the same result");
```
**Output**:
```
index (date, status, warehouse): reads 49491 entries
index (status, warehouse, date): reads 109 entries, the same result
```

This applies if the query asks for **one** warehouse and **one** status. If the report shows **all** warehouses, the order `(status, order_date)` with the other columns included can be better. "It depends on the query" plus this explanation is the best possible answer.

> [!TIP]
> **From Your Project**: Go through `project_story_bank.md` once with this table. Behind every technical statement write: "How do I know this? What would I ask as an interviewer?" If you cannot remember a detail, tell the story **without** it. A smaller true story is better than a larger one that collapses at the second question.

---

## 7. Practice — Solved

Read each conversation aloud. Then cover the answers and give your own.

### 7.1 Technical Interview About the Main Project

> **Interviewer**: Tell me about your current project.
>
> **You**: *(three-minute version from 3.2)* … Shall I tell you more about the signature, the transactions, or the search?
>
> **Interviewer**: The transactions. You said that the audit log is saved even after a rollback. How exactly?
>
> **You**: The method in the audit service has `REQUIRES_NEW`. Spring pauses the outer transaction, takes a second connection, and commits it independently.
>
> **Interviewer**: What happens if the audit entry itself fails?
>
> **You**: Then the exception also reaches the admission, and it would be rolled back. For health data, this was right: no admission without a record. In another system, I would catch the exception and only write it into the log.
>
> **Interviewer**: You need two connections per request. Is that a problem?
>
> **You**: It can be. If all connections are taken by outer transactions, each waits for a second one, and nothing goes on. So the pool must be larger than the number of requests at the same time. Or you write the entry only after the end.
>
> **Interviewer**: How would you do that?
>
> **You**: With an event and `@TransactionalEventListener`. For *after commit* and *after rollback* there are separate phases. Then the entry needs only one connection after the other. But if the application crashes in between, the entry is missing.
>
> **Interviewer**: Which one would you take?
>
> **You**: For an audit that is required by law, `REQUIRES_NEW` and a pool that is large enough. For statistics, the event.
>
> **Interviewer**: Good. How do you prevent a patient from being admitted twice?
>
> **You**: With a check in the service for the friendly message, and a unique index in the database for open cases, because two requests can check at the same time.
>
> **Interviewer**: And what does the user see?
>
> **You**: The second request gets a 409 with the text that the patient is already admitted, and the frontend shows the existing case.
>
> **Interviewer**: How would you change the architecture if there were 200 hospitals instead of `____`?
>
> **You**: First I'd measure what the limit is. The application can run several times, because it keeps no state. For the database, I'd look at reading replicas for reports. Then the question is whether each hospital needs its own data. If yes, a separation by hospital suggests itself.
>
> **Interviewer**: What don't you like about your project?
>
> **You**: The tests for the interfaces came too late. That's why we still test a lot by hand before each release. We have begun with the admission, because mistakes there cost the most.

**What was good?**

| Moment | Why |
|---|---|
| "Which one would you take?" | A decision **with a condition**, not "it depends" and the end |
| 200 hospitals | First measure, then the cheapest step |
| "What don't you like?" | Honest, with a measure that has already started |

### 7.2 The Manager Asks for a Failure

> **Interviewer**: Tell me about a situation in which something went wrong.
>
> **You**: I released a version that needed a new column, and it was not there. The admission was down for about half an hour.
>
> **Interviewer**: How did you notice it?
>
> **You**: I was watching the log during the release. The first error came after a minute. I went back immediately and looked for the cause afterwards.
>
> **Interviewer**: What did you do for the users?
>
> **You**: I informed the support, so that they could say how long it would take. After that, I told them when it was running again.
>
> **Interviewer**: And how did you make sure that it doesn't happen again?
>
> **You**: I suggested that changes of the database come as scripts with the code. For that, I built an example and showed it to the team. Two sprints later, we used it everywhere.
>
> **Interviewer**: Were all of them immediately in favour?
>
> **You**: No. The database colleagues were afraid of losing control. That's why they now review the scripts before they are merged. With that, it was better for them than before.
>
> **Interviewer**: How do you deal with colleagues who make such a mistake?
>
> **You**: As I would have wanted it: first help, then talk about the process. Whoever is afraid hides mistakes.
>
> **Interviewer**: What would your team miss if you left?
>
> **You**: I think that somebody looks at the queries before they become slow. And the guide for new people, but that stays there.

### 7.3 Digging Into the Supply Chain Report

> **Interviewer**: In your resume it says: from 45 to 2 seconds. What exactly did you do?
>
> **You**: It was a procedure for a report per warehouse. The plan showed two problems: a subquery that ran per row, and a join without a suitable index. I solved both one after the other.
>
> **Interviewer**: How did you rewrite the subquery?
>
> **You**: First a common table expression that calculates the sums once per warehouse with `GROUP BY`. Then a join to it. So the table is only read once.
>
> **Interviewer**: Isn't a CTE calculated several times?
>
> **You**: In SQL Server, a CTE is not stored. If I use it twice, it can be calculated twice. Here I used it once. Otherwise I would have taken a temporary table.
>
> **Interviewer**: Which index did you create?
>
> **You**: One with the columns of the condition and the join. The columns with an equals sign first, then the date. And the amount as an included column, so that the table itself was not needed any more.
>
> **Interviewer**: How did you know that the result was right?
>
> **You**: I saved the old result for three different months and compared it with `EXCEPT` in both directions. Both had to be empty.
>
> **Interviewer**: What would you have done if it had still taken 20 seconds?
>
> **You**: Then a table with prepared totals per day, updated at night. But before that I would have asked whether data from yesterday is acceptable.

Notice how each answer contains **one** fact that leads to the next question. If you do not remember a detail: "I don't remember exactly how the index looked. Today I would create it like this, because …"

### 7.4 Questions About PL/SQL in a Java Interview

> **Interviewer**: You wrote PL/SQL packages. What is the advantage of a package?
>
> **You**: Things that belong together are in one place. The specification shows what others may use, and the body hides the rest. And I can change the body without making other objects invalid.
>
> **Interviewer**: How did you process large amounts of entries?
>
> **You**: In groups with `BULK COLLECT` and a `LIMIT`, and written with `FORALL`. So the change between SQL and PL/SQL happens once per group and not once per row.
>
> **Interviewer**: What happens if one row in the group is wrong?
>
> **You**: With `SAVE EXCEPTIONS`, the run goes on. After that I read the errors and write them into the error table with the reason.
>
> **Interviewer**: And if the transaction is rolled back at the end, are the error entries gone as well?
>
> **You**: The procedure for logging is an autonomous transaction. So its entries remain.
>
> **Interviewer**: You are applying for a Java position. Does it bother you that you did so much PL/SQL?
>
> **You**: No, it helps me. Many performance problems of a Java application are in the database. But I'd like to do mainly Java now.

### 7.5 The Architect Asks

> **Interviewer**: You drew one application and one database. Where is the first bottleneck?
>
> **You**: The database. All requests end there, and I can't simply add a second one for writing.
>
> **Interviewer**: What would you do first?
>
> **You**: Look at which queries take the most time in total: duration times number. Often the first five are responsible for most of the load.
>
> **Interviewer**: Say the queries are good. What next?
>
> **You**: Take away reading: a cache for master data, and a replica for reports. Reports from some seconds ago are acceptable.
>
> **Interviewer**: Which risk does the replica bring?
>
> **You**: Somebody saves something and doesn't see it immediately in the list. So only reports may read from there, and not the page after saving.
>
> **Interviewer**: The hospital group wants to connect a laboratory system. How do you do that?
>
> **You**: First I'd ask who starts: does the laboratory send, or do we ask? And how quickly must a result be there? If they send, I'd make it like the signature: receive, save, answer, process later. With a unique ID per result.
>
> **Interviewer**: And if the laboratory sends a wrong format?
>
> **You**: Then the message goes to a table for errors, with the reason, and somebody is informed. The others go on. And I'd test the format with example files from the laboratory before we start.
>
> **Interviewer**: Would you make a separate service of it?
>
> **You**: Only if there is a reason: another team, another load, or another rhythm of releases. At the beginning, a separate module in the same application is enough. If it communicates only over an interface, it can be separated later.
>
> **Interviewer**: How do you protect the data between the two?
>
> **You**: Encrypted connection, both sides identify themselves, for example with certificates or OAuth. And only the fields that are needed. Each access goes into the audit log.
>
> **Interviewer**: What did you forget in your design?
>
> **You**: Monitoring. I'd like to know if no result has come for an hour. This is more dangerous than an error, because nobody notices it.

"What did you forget?" is a popular last question. Name **one** real point, and say why it matters.

### 7.6 Live Task: "Write the Admission Service"

**Task**: in 15 minutes, without Spring, with a test. "A patient can only be admitted once at the same time, and only if there is a free bed. Write the class and show that it works."

**First ask**: Several wards? Who decides on the bed? What should happen with two requests at once? Then write down the interface before the logic:

```java
record Case(int id, int patient, String bed) {}
class BedNotAvailable extends RuntimeException {
    BedNotAvailable(String ward) { super("no free bed in " + ward); }
}
class AlreadyAdmitted extends RuntimeException {
    AlreadyAdmitted(int patient) { super("patient " + patient + " is already admitted"); }
}

interface Cases { void insertOpenCase(Case c); void close(int patient); }  // the first throws AlreadyAdmitted
interface Beds { Optional<String> occupy(String ward); void release(String bed); }

class AdmissionService {
    private final Cases cases; private final Beds beds; private final AtomicInteger ids = new AtomicInteger();
    AdmissionService(Cases cases, Beds beds) { this.cases = cases; this.beds = beds; }
    Case admit(int patient, String ward) {
        String bed = beds.occupy(ward).orElseThrow(() -> new BedNotAvailable(ward));
        try {
            var c = new Case(ids.incrementAndGet(), patient, bed);
            cases.insertOpenCase(c);
            return c;
        // in the real application, the rollback does this
        } catch (RuntimeException e) { beds.release(bed); throw e; }
    }
    void discharge(Case c) { cases.close(c.patient()); beds.release(c.bed()); }
}
class MemoryCases implements Cases {
    private final Map<Integer, Case> open = new ConcurrentHashMap<>();
    public void insertOpenCase(Case c) {
        if (open.putIfAbsent(c.patient(), c) != null) throw new AlreadyAdmitted(c.patient());
    }
    public void close(int patient) { open.remove(patient); }
}
class MemoryBeds implements Beds {
    private final Map<String, Queue<String>> free = new ConcurrentHashMap<>();
    MemoryBeds(String ward, int n) {
        free.put(ward, new ConcurrentLinkedQueue<>(IntStream.rangeClosed(1, n)
                .mapToObj(i -> ward + "-" + i).toList()));
    }
    public Optional<String> occupy(String ward) {
        return Optional.ofNullable(free.getOrDefault(ward, new ConcurrentLinkedQueue<>()).poll());
    }
    public void release(String bed) { free.get(bed.split("-")[0]).add(bed); }
}
static String attempt(Supplier<Case> s) {
    try {
        return s.get().toString();
    } catch (RuntimeException e) { return e.getClass().getSimpleName() + ": " + e.getMessage(); }
}

var service = new AdmissionService(new MemoryCases(), new MemoryBeds("ICU", 2));
var first = service.admit(7, "ICU");
System.out.println(first);
System.out.println(attempt(() -> service.admit(7, "ICU")));
System.out.println(attempt(() -> service.admit(8, "ICU")));  // the bed of the failed attempt is free again
System.out.println(attempt(() -> service.admit(9, "ICU")));
service.discharge(first);
System.out.println(attempt(() -> service.admit(9, "ICU")));

var parallel = new AdmissionService(new MemoryCases(), new MemoryBeds("OPD", 50));
var ok = new AtomicInteger();
try (var pool = Executors.newFixedThreadPool(8)) {
    for (int i = 0; i < 40; i++) pool.submit(() -> { parallel.admit(1, "OPD"); return ok.incrementAndGet(); });
}
System.out.println("40 requests for the same patient at the same time: " + ok + " admission");
```
**Output**:
```
Case[id=1, patient=7, bed=ICU-1]
AlreadyAdmitted: patient 7 is already admitted
Case[id=3, patient=8, bed=ICU-2]
BedNotAvailable: no free bed in ICU
Case[id=4, patient=9, bed=ICU-1]
40 requests for the same patient at the same time: 1 admission
```

**Say while writing**: "I check by inserting and not with a query before it, because two requests could check at the same time." "In the database, this is a unique index on open cases." "The tests come in this order: success, twice, full, free again, parallel."

### 7.7 Quick Questions in Ten Seconds

One sentence each. Cover the right column:

| Question | Answer |
|---|---|
| Which Java version? | `____` |
| Which Spring Boot version? | `____` |
| Which database? | SQL Server, earlier Oracle |
| Maven or Gradle? | `____` |
| How many people in the team? | `____` |
| How long is a sprint? | `____` weeks |
| Which branch strategy? | `____` |
| How do you document the API? | `____` (for example OpenAPI) |
| Where does the application run? | `____` |
| Who tests? | Developers with automatic tests, then `____` |
| Who decides what is built? | The product owner, `____` |
| The most difficult error so far? | The missing column / the duplicate callback |
| Favourite part of the code? | `____` |
| What would you delete? | `____` |

If you hesitate here, it looks as if you had not been there. So fill in the table **before** the first interview.

### 7.8 Repair the STAR Answers

**Task**: which part is missing or too long?

**1.** "We had a big project with 40 people, three locations, two providers, and the customer was a hospital group that already had another system, which came from … *(60 seconds)* … and then I fixed the error."

- *Problem*: 90 % situation, no action.
- *Better*: one sentence of situation. "In our hospital project, the discharge letters were sometimes sent twice. I was to find the reason …"

**2.** "The report was slow. I optimised it. Now it is fast."

- *Problem*: no action, no number, no reason.
- *Better*: story 2.2.

**3.** "We analysed the problem, we found a solution, and we implemented it."

- *Problem*: who is "we"?
- *Better*: "I did the analysis. A colleague changed the frontend. I then tested both together."

**4.** "I worked every weekend for a month, and so we were finished in time."

- *Problem*: shows diligence but poor planning, and nobody noticed anything.
- *Better*: what was sorted, left out, reported early?

**5.** "In the end it didn't work, because the other team didn't deliver."

- *Problem*: somebody else is to blame, and no lesson.
- *Better*: "The other team delivered later. I had asked too late. Since then I agree on an intermediate date with a small example."

**6.** "I would first analyse the problem and then talk to everybody involved …"

- *Problem*: the question was what you **did** and not what you **would do**.
- *Better*: a real situation, even a small one.

### 7.9 Measure Your Story

**Task**: write down a story, mark the parts, and let the program check the shares:

```java
static void check(String story) {
    var words = new LinkedHashMap<String, Integer>();
    for (String part : story.split("(?=\\[[STAR]\\])"))
        if (!part.isBlank())
            words.merge(part.substring(1, 2), part.substring(3).trim().split("\\s+").length, Integer::sum);
    int all = words.values().stream().mapToInt(i -> i).sum();
    var low = story.toLowerCase();
    long we = Pattern.compile("\\bwe\\b").matcher(low).results().count(),
            i = Pattern.compile("\\bi\\b").matcher(low).results().count();
    words.forEach((p, n) -> System.out.printf("%s %.0f %%  ", p, 100.0 * n / all));
    System.out.printf("| about %d s | I: %d, we: %d | number: %s%n", Math.round(all / 135.0 * 60), i, we,
            story.matches("(?s).*\\d.*") ? "yes" : "NO");
    if (words.getOrDefault("A", 0) < all * 0.4) System.out.println("  → tell more about what YOU did");
    if (we > i) System.out.println("  → too much \"we\"");
}
check("[S] We had a big project with many people and we had a lot of trouble because the system was old and slow. [T] We had to fix it. [A] We optimised it. [R] It was better.");
check("[S] The patient search took 8 seconds. [T] I was asked to find the cause. [A] First I looked at the generated SQL. Then I ran it with the execution plan and saw a full table scan. I replaced the search with a full-text index, loaded only the needed columns and added pages. [R] Now it takes 300 milliseconds, and we wrote down the rules.");
```
**Output**:
```
S 67 %  T 15 %  A 9 %  R 9 %  | about 15 s | I: 0, we: 4 | number: NO
  → tell more about what YOU did
  → too much "we"
S 10 %  T 11 %  A 61 %  R 18 %  | about 27 s | I: 4, we: 1 | number: yes
```

### 7.10 The Same Project for Three Listeners

**Task**: explain the electronic signature to a person from HR, a developer and an architect, in two sentences each.

> **HR**: "Patients can now sign documents electronically instead of on paper. I made sure that the hospital always sees the correct status."
>
> **Developer**: "I connected the REST API of DocuSign with a JWT login, and processed the callbacks so that duplicates do no harm. The ID of the transaction is a unique key."
>
> **Architect**: "The integration is asynchronous and is hidden behind an interface of our own, so the provider can be exchanged. We accept that the status is a few seconds behind, and in return a failure of the provider doesn't block the admission."

### 7.11 Seven "Why?" in a Row

**Task**: go as deep as possible. A good test for every line in your résumé:

| Level | Question | Answer |
|---|---|---|
| 1 | Why was the search slow? | The database read the whole table |
| 2 | Why the whole table? | The index could not be used |
| 3 | Why not? | There was a function on the column and a `%` at the beginning |
| 4 | Why does this matter? | A B-tree is sorted by the beginning of the value |
| 5 | Why does a full-text index help? | It stores the single words and where they appear |
| 6 | Why not always use one? | It needs space, is updated with a delay, and finds words and not parts of words |
| 7 | Why did nobody notice it earlier? | With little test data, everything is fast. Since then we test with realistic amounts |

If you reach level 4, you are better prepared than most people. At the point where you no longer know it: "I'd have to look that up. My guess is …"

### 7.12 A Question You Cannot Answer

> **Interviewer**: How does DocuSign make sure that a signature is legally valid?
>
> **You**: I don't know the legal details. I know that there is a certificate for each transaction, with the time and the steps. We stored it together with the document.
>
> **Interviewer**: And what is the difference between a simple and a qualified signature?
>
> **You**: I'm not sure. I think that with the qualified one, the identity is checked by a recognised body. Our legal department decided which kind we needed. I'd ask them before I build something like that.
>
> **Interviewer**: Good.

**The pattern**: what I know → what I assume (and call it an assumption) → how I would find out.

### 7.13 Your Story Cards

**Task**: create eight cards, one for each story, on paper. The front has the title and the fitting questions. The back has at most 20 words:

```
 ┌────────────────────────────────┐   ┌────────────────────────────────┐
 │ MISSING COLUMN                 │   │ S new column, release          │
 │                                │   │ T my responsibility            │
 │ • mistake                      │   │ A back → said it → scripts     │
 │ • responsibility               │   │ R 30 min, never again          │
 │ • improving a process          │   │                                │
 │ • pressure                     │   │ Why? "What must be there       │
 │                                │   │  BEFORE my code starts?"       │
 └────────────────────────────────┘   └────────────────────────────────┘
```

Shuffle them. Somebody asks a question from section 2.9, and you have five seconds to choose a card.

### 7.14 Which Story Fits the Company?

| The advertisement says | Tell first | Emphasise |
|---|---|---|
| "high load", "performance" | 2.2 slow procedure | Analysis and measuring |
| "integration", "partners" | 2.1 signature | Behaviour when errors occur |
| "ownership", "you build it, you run it" | 2.6 mistake | Responsibility and monitoring |
| "fast-moving environment" | 2.4 deadline | Priorities, telling others early |
| "teamwork", "mentoring" | 2.7 colleague | Explaining, patience |
| "new technologies" | 2.5 learning | Your way to learn |

### 7.15 Practise Alone

1. Write the 16 questions from section 2.9 on small pieces of paper.
2. Draw one, wait five seconds, and speak for 90 seconds. Record it.
3. Listen: did the first sentence answer the question? Was there a number? How often "we" and "um"?
4. Repeat the same story for **another** question.
5. Draw the architecture (4.1) while explaining it aloud, in three minutes.

After three rounds, the stories sound natural, because you no longer look for the content but only for the words.

### 7.16 A Behavioral Round in One Piece

Four stories in ten minutes. Notice how short the first answers are, and how the details only come when asked. Several details are invented to show the form. Use your own ones:

> **Interviewer**: I'd like to hear some examples today. Tell me about a time you had to convince somebody.
>
> **You**: In the supply chain project, a report was slow, and everybody wanted a larger server. I was to look at it first. I looked at the plan and wrote both ways next to each other: the server with its costs and an uncertain effect, and the change to the query with one day of work. We tried the query first. It took two seconds instead of 45, and nobody spoke about the server any more.
>
> **Interviewer**: What if your change had not helped?
>
> **You**: Then we would have lost one day and known more. I had said that beforehand.
>
> **Interviewer**: Tell me about a time somebody criticised you.
>
> **You**: A colleague said that my comments in the reviews sounded strict. I asked for an example, and in fact, it only said 'wrong'. Since then I've written the reason and a suggestion. A few weeks later, I asked whether it was better.
>
> **Interviewer**: And was it?
>
> **You**: Yes, with one exception, on a Friday evening. Now I leave the difficult reviews for the next morning.
>
> **Interviewer**: Tell me about a time you did more than you had to.
>
> **You**: When a new colleague started, nobody was responsible for the introduction. I offered to help, and wrote a short guide at the same time. It's still being used today.
>
> **Interviewer**: Did you expect something in return?
>
> **You**: No. But it did come back: today the colleague takes work off my hands.
>
> **Interviewer**: What has been your most difficult week?
>
> **You**: The week with the failed release. Not because of the half hour, but because I knew that wards were waiting. I told the team openly and suggested the scripts. Since then I've been calmer with releases, because I know what I have to check.
>
> **Interviewer**: Thank you. Which of these examples says the most about you?
>
> **You**: The report. I prefer looking for the cause to buying a solution.

**Which stories were used?** 2.2 (convincing), `____` (criticism: your own example), 2.7 (initiative), 2.6 (difficult week). Not one of them was told twice, although the questions were different from the ones prepared.

**The last question** asks you to choose. Take the story that is closest to the new position, and give the reason in one sentence.

### 7.17 Evaluate Yourself

After each practice round, 0 to 2 points per line. From 14 points on, the story is ready:

| Criterion | 0 | 1 | 2 |
|---|---|---|---|
| First sentence | Beats around the bush | Partly | Answers the question |
| Situation | Longer than 30 seconds | 20–30 seconds | At most two sentences |
| My part | Only "we" | Mixed | Clear "I" |
| Reasons | None | One | Why this way and not another |
| Result | Missing | "Better" | Number or before/after |
| Lesson | Missing | General | Concrete, applied since then |
| Length | Over 3 minutes | 2–3 minutes | 60–90 seconds |
| Follow-up questions | Hesitated | One answered | Two answered |
| Language | Read aloud | A few filler words | Natural |

```java
Map<String, int[]> rounds = new LinkedHashMap<>();
rounds.put("round 1", new int[]{1, 0, 1, 1, 1, 0, 0, 1, 1});
rounds.put("round 2", new int[]{2, 1, 1, 1, 2, 1, 1, 1, 1});
rounds.put("round 3", new int[]{2, 2, 2, 1, 2, 2, 2, 2, 1});
String[] criteria = {"first sentence", "situation", "my part", "reasons", "result", "lesson", "length",
        "follow-ups", "language"};
rounds.forEach((name, p) -> {
    int sum = Arrays.stream(p).sum(), min = Arrays.stream(p).min().getAsInt();
    var weak = IntStream.range(0, p.length).filter(i -> p[i] == min).mapToObj(i -> criteria[i]).toList();
    System.out.println(name + ": " + sum + " of 18" + (sum >= 14 ? ", ready" : "") + ", work on " + weak);
});
```
**Output**:
```
round 1: 6 of 18, work on [situation, lesson, length]
round 2: 11 of 18, work on [situation, my part, reasons, lesson, length, follow-ups, language]
round 3: 16 of 18, ready, work on [reasons, language]
```

The numbers are an example. Write down your own ones: the improvement from round to round is motivating, and you see what you should practise next.

---

## 8. Common Mistakes

### Mistake 1: A Long Situation, a Short Action

✅ Two sentences of situation. More than half of the time belongs to what **you** did.

### Mistake 2: "We" All the Time

✅ Use "we" for the team's decision and "I" for your step.

### Mistake 3: A Story Without a Result

✅ A number, a before and after, or at least what you do differently since then.

### Mistake 4: Telling a Story That Is Not Yours

The second follow-up question reveals it. ✅ Better a small one of your own.

### Mistake 5: Beginning the Project With Technologies

✅ First: who uses it and what for?

### Mistake 6: Blaming Others in the Story About a Mistake

"The tester should have found it." ✅ Your part first, then the process, no names.

### Mistake 7: Giving Away Internal Information

Names of customers and patients, internal numbers, source code, passwords. ✅ "A large hospital group" is enough. "I can't go into detail here" is a good sign and not a weakness.

### Mistake 8: Not Knowing the Reason for a Decision

"It was already like that." ✅ "It was decided before my time. I assume because of `____`. The advantage was `____`, and it bothered us when `____`."

### Mistake 9: Exaggerated Numbers

```java
int before = 8_000, after = 300;
System.out.printf("right: %.0f times faster or %.1f %% less time; wrong: \"%d %% faster\"%n",
        (double) before / after, 100.0 * (before - after) / before, before / after * 100);
```
**Output**:
```
right: 27 times faster or 96.3 % less time; wrong: "2600 % faster"
```

✅ One number, correctly expressed, and you know how it was measured.

### Mistake 10: Defending Everything

"No, that was the best solution." ✅ "At that time it was right, because `____`. With today's knowledge, I'd `____`."

---

## 9. Interview Questions & Answers

The answers are short versions. The long ones are in sections 2 to 6.

### Category A: STAR and Stories (12 Questions)

---

**Q1 🟢: What is the STAR method?**

**Answer**: A structure for examples: situation, task, action, result. The action takes more than half of the time, and the result contains a number or what I learned.

---

**Q2 🟢: Tell me about a difficult technical problem.**

**Answer**: "We connected an electronic signature. The confirmation came as a callback, sometimes twice or not at all. I stored the ID with a unique key, saved first and processed later, and repeated failed calls with growing pauses. After that, the status was reliable."

---

**Q3 🟡: Tell me about a performance problem that you solved.**

**Answer**: "A report ran for 45 seconds. I saved the old result, looked at the execution plan, and found a subquery per row and a missing index. After both changes, it was two seconds with identical numbers."

---

**Q4 🟡: Tell me about a conflict in the team.**

**Answer**: "A colleague wanted a calculation in the database, I wanted it in Java. I suggested a conversation instead of comments, and asked for the reason first. We found that there were two cases, and solved each in the right place, with a common test."

---

**Q5 🟡: Tell me about a mistake that you made.**

**Answer**: "I released a version without the new column in the database. I went back immediately, said that it was my mistake, and suggested scripts that run automatically. The admission was down for half an hour. It has not happened again."

---

**Q6 🟡: Tell me about a tight deadline.**

**Answer**: "Two weeks for the admission assessment, with late requirements. I delivered the interface first because others were waiting for it, reused an existing class, and said on the fourth day that the export would come later. The backend was finished one day early."

---

**Q7 🟡: How did you learn a new technology quickly?**

**Answer**: "I followed one real request through the whole Spring application, wrote down what I didn't understand, and rebuilt one point each evening. Small tickets and strict reviews helped. After `____` weeks, I worked alone."

---

**Q8 🟡: Did you ever help or train somebody?**

**Answer**: "Yes, a new colleague. We programmed the first two stories together, I gave reasons in every review, and wrote a short guide. After three weeks, my help was no longer necessary."

---

**Q9 🔴: Tell me about a decision that turned out to be wrong.**

**Answer**: "Processing callbacks with `@Async`, without storing the task first. During a restart, one was lost. Now we save first, and a job finishes what is open. I learned to ask of every asynchronous step: what happens if the power fails right now?" Only if it was like this, otherwise your own example.

---

**Q10 🟡: Tell me about a time you had to convince others.**

**Answer**: "Everybody wanted a larger server for a slow report. I put the two ways next to each other, with costs, risk and time, and suggested trying the query first, for one day. The measured result convinced them, and not my opinion."

---

**Q11 🟡: Tell me about a time you had to say no.**

**Answer**: "Shortly before a date, there was an additional wish. I didn't just say no, but showed what it would cost: either this function or the tests. I suggested the next sprint. The product owner agreed, because the decision was clear."

---

**Q12 🔴: Tell me about a time you could not reach a goal.**

**Answer**: Choose a real one, with your part and the consequence. "`____` was not finished on the date. I noticed on day `____` and said it on day `____`, which was too late. Since then I check in the middle of the time whether half of the work is done."

### Category B: The Projects (10 Questions)

---

**Q13 🟢: Tell me about your current project.**

**Answer**: Purpose, overview, my part, one difficult thing, result, then an offer: "Shall I tell you more about the signature, the transactions or the search?" Three minutes.

---

**Q14 🟢: What was your role in the project?**

**Answer**: "Backend developer in a team of `____`. I was responsible for the admission with its assessments and the signature: from the discussion of the requirements over the implementation and tests to support after the release."

---

**Q15 🟡: Explain the architecture of your project.**

**Answer**: "Angular in the browser, one Spring Boot application with controllers, services and repositories, SQL Server, and DocuSign as an external system. The login works with JWT, so the application keeps no session." And draw it at the same time.

---

**Q16 🟡: What happens technically when a patient is admitted?**

**Answer**: "The request passes the security filter, the controller validates it, and the service opens a transaction: find the patient, create the case, occupy the bed, prepare the assessment. The audit entry has its own transaction. At the end, the response is a 201 with the new case."

---

**Q17 🟡: What was the most important thing you learned from the timesheet project?**

**Answer**: "To ask for the special cases first: shifts over midnight, missing check-outs, public holidays. The normal case takes one day, the special cases take a week. And that one wrong row must not stop the whole run."

---

**Q18 🟡: What did the supply chain application do?**

**Answer**: "It gave planners an overview of orders, warehouses and deliveries in one place. I worked on the database: tables in third normal form, procedures for the reports, and a table with prepared monthly totals."

---

**Q19 🟡: How large was the system?**

**Answer**: "About 500,000 patients in the largest table, `____` users, `____` releases per year." If a number is missing: "I don't know this one exactly. My estimate is `____`, because `____`."

---

**Q20 🟡: What happens if the nightly job of the timesheet project is started twice?**

**Answer**: "Nothing bad may happen. The job first deletes the summary of the month and calculates it again, in one transaction. So the result is the same as after one run. If it simply added up, all hours would be doubled."

---

**Q21 🟡: Two reports show different numbers. How do you proceed?**

**Answer**: "I take one single case that differs and follow it through both queries. Often the definition is different, for example with or without cancelled orders. Then the department decides, and the rule goes into one view that both reports use."

---

**Q22 🔴: Which part of the system would you build again from scratch?**

**Answer**: One part with a reason, and not everything: "The search. It grew step by step. Today I'd plan it with a full-text index and pagination from the beginning, and test with realistic amounts of data."

### Category C: Digging Into Technology (18 Questions)

---

**Q23 🟡: Why did you choose Spring Boot?**

**Answer**: "It provides a server, configuration, security and database access, and the team knew it. The disadvantage is that a lot happens in the background, and that it starts slowly and needs more memory. For an application that runs all the time, that was all right."

---

**Q24 🟡: Why three layers? Isn't that too much for simple things?**

**Answer**: "For simple master data, a method often only passes the call on, that's true. In return, everybody knows where something is, and the rules can be tested without the web. Our nightly job uses the same services."

---

**Q25 🟡: How did you handle errors in the project?**

**Answer**: "Exceptions with names from the subject, a central `@RestControllerAdvice` that turns them into status codes, and one common format with an error number. Details are only in the log."

---

**Q26 🟡: How did you test your application?**

**Answer**: "Unit tests with JUnit and Mockito for the rules and scores, MockMvc for the web layer, and tests with a real database for our own queries. For external systems, a simulated server that also answers slowly or with errors."

---

**Q27 🟡: How did you validate input?**

**Answer**: "Format with Bean Validation in the controller, rules in the service, and constraints in the database as the last protection. The frontend checks as well, but only for convenience."

---

**Q28 🔴: Why does the audit log need its own transaction, and what is the risk?**

**Answer**: "Otherwise it would disappear with the rollback. The risk is the second connection: if all connections of the pool are used by outer transactions, all of them wait. So the pool must be large enough, or the entry is written after the end."

---

**Q29 🔴: How did you make the callbacks safe?**

**Answer**: "The signature of the message is checked with HMAC over the unchanged body. The ID and the event are unique, so a repetition changes nothing. We save, answer immediately with 200, and process later. A job asks for documents that stay open for too long."

---

**Q30 🔴: May you call an external service inside a transaction?**

**Answer**: "Better not. The connection to the database would be blocked while we wait, and the call can't be rolled back. I save the order first, and call after the commit, or use an outbox table."

---

**Q31 🟡: When do you use a stored procedure, and when JPA?**

**Answer**: "JPA for the daily work with single objects. A procedure or native SQL if millions of rows are calculated and only a few go to the application. The price is that the logic is harder to test and tied to one database."

---

**Q32 🟡: How do you proceed with a slow query?**

**Answer**: "Measure, look at the actual plan, find the cause, change one thing, measure again, compare the result. The usual causes: a missing index, a function on the column, too many columns, N+1."

---

**Q33 🔴: Your index was (date, status, warehouse). Why this order?**

**Answer**: "If the date is a range, it should be behind the columns with an equals sign: (status, warehouse, date). Then the index leads directly to the matching rows. With the date first, all rows of the period are read. If the report shows all warehouses, it looks different again, so I always check the plan."

---

**Q34 🟡: What is the N+1 problem, and how did you solve it?**

**Answer**: "One query loads 100 patients, and then one more query per patient loads the admissions: 101 altogether. I saw it in the SQL log. For this list we used `JOIN FETCH`, for overviews a projection, and with pagination a batch size."

---

**Q35 🔴: You used `CompletableFuture`. What about the transaction?**

**Answer**: "It belongs to the thread, so it is not passed on. Each parallel query has its own. For reading this is all right. For writing that belongs together, I would not run it in parallel."

---

**Q36 🟡: How do login and permissions work in your application?**

**Answer**: "After the login, the browser sends a JWT with each request. A filter checks it, and `@PreAuthorize` checks the role. In addition, the service checks whether the patient belongs to the user's own ward, because a role alone is not enough."

---

**Q37 🟡: What did you put into a cache, and what not?**

**Answer**: "Master data such as wards and types of assessments, with a time limit. No patient data, because an old value could be dangerous there. The boundary was more important to me than the product."

---

**Q38 🟡: How do you change an interface that others already use?**

**Answer**: "Adding optional fields is harmless. Removing, renaming, or new required fields break the callers. For that, there is a new version, and the old one stays until nobody uses it any more. I see this in the metrics for each version."

---

**Q39 🔴: How do you rename a column without downtime?**

**Answer**: "In several releases: add the new column, write to both, copy the old values, read from the new one, and delete the old one at the end. So the old and the new version of the application both work at any time, and I can go back."

---

**Q40 🔴: You use `HashMap` as a cache. Is that thread-safe?**

**Answer**: "No. Inside one method it's all right, because each request has its own. As a field of a bean, all threads would share it. There I use `ConcurrentHashMap`, or better Caffeine, because it also has a time limit and a maximum size."

### Category D: Decisions and Experience (9 Questions)

---

**Q41 🟡: What would you do differently today?**

**Answer**: "Migration scripts from the first day, a queue instead of `@Async` for important tasks, and interface tests earlier. At that time, the decisions had understandable reasons: little time and few documents."

---

**Q42 🟡: Why did you not build microservices?**

**Answer**: "One team, one database, and admission, bed and assessment belong into one transaction. Several services would have made this harder, without solving a problem. If I had to separate something, then the signature, because it's already asynchronous."

---

**Q43 🔴: How would the system handle ten times as many users?**

**Answer**: "The application is stateless, so more instances. The first bottleneck would be the database: check the queries, cache master data, use a replica for reports. I'd test it with a load test before I change anything."

---

**Q44 🔴: What is the greatest technical risk in your project?**

**Answer**: An honest point with a countermeasure: "`____`. For example, we depend on one external provider for signatures. If it fails, documents wait. We show the status, repeat automatically, and there is still the form on paper."

---

**Q45 🟡: How do you make sure that your code is good?**

**Answer**: "Tests for the special cases, a review by a second person, static analysis in the pipeline, and small changes. And I read my own changes once more before I ask for a review. I find about one mistake each time."

---

**Q46 🟡: How do you notice an error in production before the users do?**

**Answer**: "With metrics for each interface: number, error rate and duration, with an alarm for unusual values. I also watch what does **not** happen: if no callback has come for an hour, something is wrong as well. In our project, we used `____`."

---

**Q47 🟡: What do you look for in a code review?**

**Answer**: "First: does it do what the story asks for, also in special cases? Then: is it understandable, are there tests, what about errors, transactions and queries? The format is checked by a tool. I also write what I like."

---

**Q48 🟡: How do you deal with protected data such as patient data?**

**Answer**: "Only authorised people have access, and each access is recorded. No real data in test systems, no names in logs, encrypted connections. In this interview, I don't mention any customers either."

---

**Q49 🔴: You inherit an old application without tests. What do you do?**

**Answer**: "Not write it again. First make it run and understand the most important process. Then tests for the present behaviour at the places that I have to change. Then improve in small steps, always together with a real task."

### Category E: Closing the Conversation (4 Questions)

---

**Q50 🟢: Is there anything you would like to add?**

**Answer**: "Yes, one thing: you asked about Kafka before, and I answered briefly. I've built an example with a producer and two consumer groups, and I can send you the link." Use the chance to improve one weak answer.

---

**Q51 🟡: How do you think the interview went?**

**Answer**: "I enjoyed the part about the architecture. With the question about `____`, I wasn't sure, and I'll look it up this evening. Did you miss anything that I could still explain?"

---

**Q52 🟡: What can we expect from you in the first six months?**

**Answer**: "After four weeks, normal stories on my own. After three months, a small area of my own. After six months, one measurable improvement. At my last change, it was `____`. What would be most important for you?"

---

**Q53 🔴: Why should we choose you and not somebody with more experience?**

**Answer**: "I've seen the complete path: requirement, database, backend, external systems, operation. I can show with two examples how I find causes. And I still want to learn a lot, which fits a team that is growing."

### Category F: Predict the Output (10 Questions)

Five times code, five times "What will be asked next?"

---

**Q54 🟡: Predict the output — duplicate callbacks:**
```java
Set<String> seen = new HashSet<>();
int processed = 0;
for (String event : List.of("env-1:sent", "env-1:completed", "env-1:completed", "env-2:completed", "env-1:sent"))
    if (seen.add(event)) processed++;
System.out.println(processed);
```
**Answer**:
```
3
```

`add` returns `false` if the entry already exists. In the database, a unique key does the same, also with several servers.

---

**Q55 🔴: Predict the output — retry with growing pauses:**
```java
int pause = 1, total = 0;
var plan = new ArrayList<Integer>();
for (int attempt = 1; attempt <= 5; attempt++) {
    plan.add(pause);
    total += pause;
    pause = Math.min(pause * 2, 10);
}
System.out.println(plan + " " + total);
```
**Answer**:
```
[1, 2, 4, 8, 10] 25
```

Doubled each time, but never more than 10 seconds. In real life, a random part is added, so that not all clients come back at the same moment.

---

**Q56 🔴: Predict the output — the working time without a date:**
```java
LocalTime in = LocalTime.of(22, 0), out = LocalTime.of(6, 0);
System.out.println(Duration.between(in, out).toHours() + " " + Duration.between(in, out).plusDays(1).toHours());
```
**Answer**:
```
-16 8
```

With the time alone, the night shift has minus 16 hours. So always store date **and** time.

---

**Q57 🟡: Predict the output — N+1:**
```java
int patients = 100, queries = 1;                            // SELECT … FROM patient
for (int i = 0; i < patients; i++) queries++;               // patient.getAdmissions()
System.out.println(queries + " queries, at 5 ms each: " + queries * 5 + " ms");
```
**Answer**:
```
101 queries, at 5 ms each: 505 ms
```

Each single query is fast. The number is the problem. With `JOIN FETCH`, it is one (Day 15).

---

**Q58 🟡: Predict the output — grouping by severity:**
```java
record P(String name, int severity, String ward) {}
var result = Stream.of(new P("Asha", 2, "ICU"), new P("Ravi", 5, "OPD"), new P("Meera", 4, "ICU"))
        .sorted(Comparator.comparing(P::severity).reversed())
        .collect(Collectors.groupingBy(P::ward, TreeMap::new, Collectors.mapping(P::name, Collectors.toList())));
System.out.println(result);
```
**Answer**:
```
{ICU=[Meera, Asha], OPD=[Ravi]}
```

The order from sorting remains inside each group. Without `TreeMap::new`, the order of the groups is not guaranteed.

---

**Q59 🟢: Predict the next question: you say "I optimised a query from 8 seconds to 300 milliseconds."**

**Answer**: "How did you find the cause?" and then "What exactly did you change?" Have the sequence ready: measure, plan, cause, change, compare.

---

**Q60 🟡: Predict the next question: you say "We used `REQUIRES_NEW` for the audit log."**

**Answer**: "What happens if you call this method from the same class?" The answer: no proxy, no new transaction. Mention it yourself, then you show that you know the trap.

---

**Q61 🟡: Predict the next question: "The integration was asynchronous."**

**Answer**: "What happens if the server is restarted at this moment?" Be prepared to explain where the task is stored: in a table or in a queue.

---

**Q62 🔴: Predict the next question: you draw a single database at the bottom.**

**Answer**: "What happens if it fails?" Name the backup, the replica and what the users can still do. If there was no replica: "A restore would have taken about `____`. For us, that was `____`."

---

**Q63 🔴: Predict the reaction: you say "I don't know" and nothing else.**

**Answer**: A short silence, and the next question on another topic. The chance is gone. Better: "I don't know it exactly. I would assume `____`, because `____`. I'd check it by `____`."

---

> [!TIP]
> **Day 24 Completion Checklist** ✅
> - [ ] Can explain STAR and the shares of the four parts
> - [ ] Have eight story cards with my own true details
> - [ ] Told each story aloud twice, in at most 90 seconds
> - [ ] Know at least two questions for each story
> - [ ] Filled in my own achievement on a private copy
> - [ ] Can explain Healthcare in 3 minutes, without beginning with the technology
> - [ ] Can explain Healthcare in 7 minutes with a drawing
> - [ ] Can explain Timesheet and Supply Chain in 90 seconds each
> - [ ] Filled in the table with the numbers for each project
> - [ ] Can draw components, admission and signature from memory
> - [ ] Can answer "Why?" on at least four levels for my best story
> - [ ] Know the traps in my own stories (section 6)
> - [ ] Can explain errors, tests, validation and transactions with an example
> - [ ] Have an honest answer to "What would you do differently?"
> - [ ] Have a pattern for questions that I cannot answer
> - [ ] Can solve every question in Category F

---

**Tomorrow (Day 25)**: Mock Interview 1 — Core Java, Collections and Java 8: 30 questions under time pressure, with an evaluation 🚀
