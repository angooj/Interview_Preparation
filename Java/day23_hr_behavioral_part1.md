# 📘 Day 23 — HR & Behavioral Part 1: Introduction, HR Questions, Salary, Agile

**Duration**: ~5 hours, much of it speaking aloud
**Goal**: Introduce yourself in two minutes, have an honest and prepared answer for the 19 most common HR questions, talk about salary calmly, and explain SDLC, Scrum and Kanban with examples from daily work.

---

## 📑 Table of Contents

1. [What the HR Round Is About](#1-what-the-hr-round-is-about)
   - 1.1 What Is Assessed · 1.2 Three Layers of a Good Answer · 1.3 Your Private Fact Sheet · 1.4 The Process From Application to First Day
   - 1.5 Phone, Video, Office · 1.6 Useful Sentences · 1.7 Clear Language
2. [Introduce Yourself in Two Minutes](#2-introduce-yourself-in-two-minutes)
   - 2.1 Structure · 2.2 Three Lengths · 2.3 How Long Is Two Minutes? · 2.4 Good and Bad Sentences · 2.5 Adapt It to the Position · 2.6 Does the Résumé Fit?
3. [The 19 Questions](#3-the-19-questions)
   - 3.1 – 3.5 About You and the Change · 3.6 – 3.10 Strengths, Weaknesses, Successes · 3.11 – 3.15 How You Work · 3.16 – 3.19 Conditions and Your Questions
   - 3.20 Thirteen More Questions in Brief · 3.21 "How Do You Use AI Tools in Your Work?"
4. [Salary Negotiation](#4-salary-negotiation)
   - 4.1 Preparation · 4.2 Understand the CTC · 4.3 Your Three Numbers · 4.4 Scripts · 4.5 After the Offer · 4.6 Counter-Offers · 4.7 Resigning Well · 4.8 When You Are Asked Too Early
5. [SDLC Models](#5-sdlc-models)
   - 5.1 Waterfall · 5.2 V-Model · 5.3 Iterative and Incremental · 5.4 Spiral · 5.5 Comparison · 5.6 Tests in the SDLC
   - 5.7 Environments and Release · 5.8 The Life of a Bug
6. [Agile and Scrum](#6-agile-and-scrum)
   - 6.1 Values and Principles · 6.2 Roles · 6.3 Artifacts · 6.4 Ceremonies · 6.5 User Stories · 6.6 Story Points and Velocity · 6.7 Definition of Done
   - 6.8 One Sprint, Day by Day · 6.9 When Scrum Does Not Work · 6.10 Terms You May Be Asked About
   - 6.11 "Explain Your Agile Process"
7. [Kanban](#7-kanban)
8. [Practice — Solved](#8-practice--solved)
9. [Common Mistakes (10)](#9-common-mistakes)
10. [Interview Questions & Answers (60+)](#10-interview-questions--answers)

> [!IMPORTANT]
> The example answers in this file are **patterns, not facts about you**. Everything personal is a blank such as `____`. Fill the blanks in on a **private copy** and not in this repository. Never say anything in an interview that is not true: HR checks dates, salary and previous employers.

> [!NOTE]
> The small calculations (speaking time, salary, velocity) are real Java programs, and the outputs come from running them on Java 21. All amounts are invented examples. They are not market data and no financial or tax advice.

---

## 1. What the HR Round Is About

### 1.1 What Is Assessed

The technical round asks: **can** you do the job? The HR round asks: **will** you do it, **with us**, and **for how long**?

| They ask | They want to know |
|---|---|
| "Tell me about yourself" | Can you explain something in a structured way? |
| "Why are you leaving?" | Will you leave us for the same reason? |
| "Why our company?" | Do you want **this** job or just any job? |
| "A conflict in the team?" | Are you pleasant to work with? |
| "Your weakness?" | Do you know yourself? Can you learn? |
| "Salary, notice period?" | Does it fit at all? |

The HR person usually does not know what a `HashMap` is. Explain without technical terms:

| For a developer | For HR |
|---|---|
| "I fixed an N+1 problem with a JOIN FETCH" | "I found out why a page was slow, and made it many times faster" |
| "I integrated a REST API with OAuth and webhooks" | "I connected our hospital software with a service for electronic signatures" |
| "Wrote PL/SQL packages" | "I automated the calculation of working hours and overtime" |

### 1.2 Three Layers of a Good Answer

```
 1. Statement      one sentence that answers the question
 2. Proof          a concrete example from your work
 3. Connection     why this is good for THIS job
```

Example: "Are you able to learn quickly?"

> *(statement)* "Yes, that was necessary in my project. *(proof)* When I joined, I knew Java but not Spring Boot. I read the code of one module per day and took a small ticket in the first week. `____` weeks later I had my own module. *(connection)* You use Kafka, which I only know from studying. I would start in the same way."

**Rules for all answers:**

1. Answer the question in the first sentence. Then explain.
2. 60 to 90 seconds. Only the introduction takes two minutes.
3. One concrete example is better than three adjectives.
4. Nothing bad about former employers, managers or colleagues.
5. If you do not know something: "I haven't done this yet. I would approach it like this …"

### 1.3 Your Private Fact Sheet

Many people hesitate at simple questions, because they never wrote down the facts. Fill in this table on a private copy:

| Fact | Your value |
|---|---|
| Total experience, in years and months | `____` |
| Start date at the current company | `____` |
| Role and main tasks in one sentence | `____` |
| Current fixed salary / variable part | `____` / `____` |
| Expected salary (three numbers, see 4.3) | `____` / `____` / `____` |
| Notice period; can it be shortened? | `____` |
| Earliest start date | `____` |
| Possible places, remote or office | `____` |
| Other interviews running? | `____` |
| Reason for the change, in one sentence | `____` |
| Two people who may be asked about me | `____` |

The values must be the **same** in the résumé, in the form, on the phone and in the interview. Differences are the most common reason for uncomfortable questions.

### 1.4 The Process From Application to First Day

```
 Application ─► Phone call ─► Technical 1 ─► Technical 2 / Design ─► Manager ─► HR / salary ─► Offer ─► Documents ─► First day
                (recruiter)   (Java, SQL)     (project, system)       (team)
```

| Step | Who | What is decided | Your preparation |
|---|---|---|---|
| Phone call | Recruiter | Do the basic facts fit? | Fact sheet (1.3), 30-second introduction |
| Technical 1 | Developer | Fundamentals | Days 1–20 |
| Technical 2 | Senior or architect | Depth, own project | Days 17–22, Day 24 |
| Manager | Future manager | Do they want to work with you? | Stories (Day 24), good questions |
| HR | HR department | Conditions, honesty, salary | Sections 3 and 4 |
| Documents | External company or HR | Are the statements true? | Certificates, last payslips, relieving letter |

The order can be different, and some companies have only three steps. Ask at the end of the first call: "Which steps are there, and how long does it usually take?"

**Three rules between the steps:**

1. Write down **directly afterwards** which questions were asked and where you hesitated. Many of them come again in the next company.
2. No answer after the promised date? A friendly question after two or three working days is normal.
3. Go on applying until a contract is **signed**. A spoken promise is not a contract.

**A short question after a week without an answer:**

> "Hello `____`, thank you again for the conversation on `____`. I found the part about `____` very interesting. Can you already say how the process goes on? If you still need something from me, just let me know. Kind regards, `____`"

### 1.5 Phone, Video, Office

| | Phone | Video | Office |
|---|---|---|---|
| Before | Quiet place, charged phone, résumé and fact sheet in front of you | Test camera, microphone and screen sharing one day earlier | Know the way, arrive ten minutes early |
| Appearance | Stand up or sit upright: one can hear it | Light from the front, camera at eye level, tidy background | Clothes slightly better than their daily ones |
| Eyes | – | Into the **camera** when you speak | At everybody in the room, not only at the boss |
| Notes | Allowed, but do not read aloud | A few key words beside the camera | Notebook with your questions |
| Emergency | "The line was bad. Could you repeat the question?" | Have the phone number of the other side ready | Call if you are late |

**Video checklist, 15 minutes before:**

- [ ] Notifications off, unnecessary programs and tabs closed
- [ ] IDE with an empty project open and a large font, if code could be written
- [ ] Water, paper and pen
- [ ] Résumé and advertisement printed or on a second screen
- [ ] Phone as a second internet connection
- [ ] Told the family or flatmates

**Body and voice**: sit upright, hands visible, speak more slowly than usual. A pause of three seconds feels long to you and looks thoughtful to them.

### 1.6 Useful Sentences

| Situation | Sentence |
|---|---|
| You did not understand the question | "Do you mean `____` or `____`?" |
| You need time | "Good question. Let me think about it for a moment." |
| You do not know it | "I haven't worked with this yet. I know that `____`. I would find out by `____`." |
| You notice a mistake | "Let me correct myself: …" |
| You have lost the thread | "The most important point is: …" |
| You have talked for too long | "That was the short version. Which part is interesting for you?" |
| A question is too personal | "I'd like to keep that private. It has no influence on my work." |
| The other side is silent | Wait. They are probably writing. |
| At the end | "Thank you. I like the task, especially `____`. How does it go on?" |

**Questions that are usually not appropriate**: marriage, wish for children, religion, origin, politics. You may answer, but you do not have to. A friendly way: "Do you ask because of the travelling? That is no problem for me."

### 1.7 Clear Language

Interviews with international companies are often in English. Short sentences are better than elegant ones. Some expressions are only usual in certain countries and can be misunderstood:

| Instead of | Better | Why |
|---|---|---|
| "I will revert back to you" | "I'll get back to you" | *Revert* means to return to an earlier state |
| "Please do the needful" | "Could you please check this?" | Sounds unclear |
| "I have a doubt" | "I have a question" | *Doubt* sounds as if you did not believe it |
| "I passed out in `____`" | "I graduated in `____`" | *Pass out* means to faint |
| "Myself `____`" | "I'm `____`" | Grammar |
| "I am having three years of experience" | "I have three years of experience" | Grammar |
| "We can prepone the call" | "Can we move the call forward?" | Not known everywhere |
| "Basically, actually, you know …" | A short pause | Filler words |

**Verbs that show your own part**: built, analysed, fixed, designed, tested, documented, suggested, introduced, measured, explained. Avoid "was involved in" and "was responsible for" without saying what you **did**.

> [!TIP]
> **From Your Project**: You have worked on three projects in different areas: healthcare, time recording, and supply chain. For HR, this is an advantage that you should say clearly: "I have learned three times to understand a new subject." Prepare one sentence without technical terms for each project.

---

## 2. Introduce Yourself in Two Minutes

"Tell me about yourself" is almost always the first question. It is the only one that you can prepare completely, and it decides which questions come next: **what you mention will be asked**.

### 2.1 Structure

```
 PRESENT   20 s   who am I today: role, years, main technologies
 PAST      60 s   what have I done: the main project with ONE result, others in one sentence each
 FUTURE    25 s   why am I here: what I am looking for and why it fits
 HAND OVER  5 s   "Would you like to hear more about the project?"
```

**Example:**

> **Present**: "My name is `____`. I'm a Java backend developer with about `____` years of experience at Cognizant. I work mainly with Java, Spring Boot and SQL Server.
>
> **Past**: My main project is a healthcare application for hospitals. It covers the way of a patient from admission to discharge. I work on the backend: REST interfaces, business logic and the database. One task I liked was the search in the patient chart. It took about eight seconds. I analysed the query and its execution plan, and afterwards it took less than half a second. I also worked on the connection to DocuSign, so that documents can be signed electronically. Before that, I wrote PL/SQL packages for a time recording system and stored procedures for a supply chain application. So I'm also at home on the database side.
>
> **Future**: Now I'm looking for a role in which I can take more responsibility for the design of services. Your position mentions `____`, and that is exactly the direction I want to go.
>
> Shall I tell you more about one of the projects?"

Only say "I" where it was you. Use "we" for the work of the team. The interviewer will ask about it.

**What does not belong in it**: date of birth, parents, hobbies in detail, school marks, every single technology, the complete history in the order of the years.

### 2.2 Three Lengths

You need the introduction in three versions:

| Version | Where | Content |
|---|---|---|
| **30 seconds** | Phone, at the beginning of a technical round | Role, years, technologies, one project |
| **2 minutes** | HR round, manager | Complete structure |
| **5 minutes** | "Walk me through your resume" | Plus reasons for every change and one example per project |

The short version:

> "I'm a Java backend developer with `____` years of experience. At Cognizant, I work on a hospital application with Spring Boot and SQL Server, mainly on patient admission, assessments and an electronic signature. I'm strong in SQL as well, because I wrote many stored procedures in two earlier projects. I'm looking for a position in which I can design services myself."

### 2.3 How Long Is Two Minutes?

People speak about 120 to 150 words per minute in an interview. So two minutes are 240 to 300 words. Count yours:

```java
static String check(String name, String text, int minSec, int maxSec) {
    int words = text.trim().split("\\s+").length;
    int seconds = (int) Math.round(words / 135.0 * 60);     // 135 words per minute
    String verdict = seconds < minSec ? "too short" : seconds > maxSec ? "too long" : "fits";
    return "%s: %d words, about %d s → %s".formatted(name, words, seconds, verdict);
}
String shortVersion = """
        I'm a Java backend developer with several years of experience. At Cognizant, I work on a hospital
        application with Spring Boot and SQL Server, mainly on patient admission, assessments and an
        electronic signature. I'm strong in SQL as well, because I wrote many stored procedures in two
        earlier projects. I'm looking for a position in which I can design services myself.""";
System.out.println(check("short version", shortVersion, 20, 40));
System.out.println(check("250 words", "word ".repeat(250), 90, 130));
System.out.println(check("450 words", "word ".repeat(450), 90, 130));
```
**Output**:
```
short version: 61 words, about 27 s → fits
250 words: 250 words, about 111 s → fits
450 words: 450 words, about 200 s → too long
```

**How to practise:**

1. Write down **key words** and not sentences: role – hospital – search 8 s – signature – SQL – design.
2. Speak aloud, record it with your phone, and listen to it.
3. Note "um", long sentences, and places where you hesitate.
4. Repeat it three times with slightly **different** words. If it sounds learned by heart, use fewer notes.
5. Tell it to somebody who is not a developer. Did they understand what you do?

### 2.4 Good and Bad Sentences

| ❌ | ✅ | Why |
|---|---|---|
| "As you can see in my resume …" | "My focus is …" | They want to hear it from you |
| "I'm a hard-working team player" | "We released every two weeks, and I took over the support for our module" | Proof instead of adjectives |
| "I only did backend" | "I'm a backend developer" | Do not make yourself small |
| "We developed a system with Java, J2EE, Spring, Hibernate, HTML, CSS …" | "Java, Spring Boot and SQL Server" | Three are remembered, ten are not |
| "That's all." | "Shall I go into one of the projects?" | A clear end that leads on |
| "I did everything" | "My part was …" | Believable |

### 2.5 Adapt It to the Position

Present and future stay almost the same. The **middle part** changes, because every position needs something else. Three versions from the same experience:

**Position with Spring Boot and interfaces:**

> "At the moment I work on the backend of a hospital application. I've built REST interfaces for admission and assessments, and connected an external service for electronic signatures. The interesting part was reliability: what happens if the other side doesn't answer, or answers twice?"

**Position with a lot of database work:**

> "The database runs through all my projects. First PL/SQL packages for working times, then stored procedures for a supply chain with tables of more than a million rows, and now Spring Boot with SQL Server. One report took 45 seconds, and after the analysis two seconds."

**Position in healthcare or insurance:**

> "I know the way of a patient from admission to discharge from the software side. So I know why an audit log, access rights and data protection are not a side issue. I've worked closely with people from the department."

**How to choose**: mark the three words in the advertisement that appear most often. Each of them should appear in your middle part, if it is true.

| Word in the advertisement | My sentence for it |
|---|---|
| `____` | `____` |
| `____` | `____` |
| `____` | `____` |

### 2.6 Does the Résumé Fit?

The interviewer has your résumé in hand while you speak. Both must tell the same story. Check each line in the project section:

| Weak line | Strong line |
|---|---|
| "Worked on Healthcare project using Java, Spring Boot" | "Developed REST interfaces for patient admission with Spring Boot and SQL Server" |
| "Responsible for performance tuning" | "Reduced the time of the patient search from 8 s to 0.3 s (query, index, pagination)" |
| "Involved in DocuSign integration" | "Connected DocuSign for consent forms, including handling of duplicate callbacks" |
| "Wrote stored procedures" | "Rewrote a report procedure: from 45 s to 2 s" |

The pattern: **verb + what + with what + result**. Only write numbers that you can explain.

**The test for every line**: could you speak about it for three minutes? If not, delete it or learn it. Everything in the résumé is allowed as a question, also the technology in the last line.

- [ ] One to two pages, the present position first
- [ ] The three words from the advertisement appear (if they are true)
- [ ] No gaps without an explanation
- [ ] The dates are the same as in the application form
- [ ] A second person has checked the spelling
- [ ] File name with name and position, as PDF

---

## 3. The 19 Questions

For each question: what is behind it, a structure, an example with blanks, a weak answer, and what comes next.

### 3.1 "Tell me about yourself"

This is section 2. Use the two-minute version, and stop after it.

**Behind it**: can you choose what is important? Many people tell everything, in the order of the years.

**What is likely to come next** – because you have mentioned it yourself:

| You said | Next question | Ready? |
|---|---|---|
| "from eight seconds to less than half a second" | "How did you do that?" | Day 24, story 1 |
| "electronic signature" | "What was difficult about it?" | 3.9 |
| "more responsibility" | "What do you mean by that?" | 3.5 |
| "Cognizant" | "Why do you want to leave?" | 3.3 |

> **HR**: Tell me something about yourself.
>
> **You**: *(two minutes)* … Shall I tell you more about one of the projects?
>
> **HR**: Gladly. But first: you said that you want more responsibility. What does that mean?
>
> **You**: At present I implement what others have designed. I'd like to be there earlier: which interfaces do we need, how do we divide the data? In the signature module I did this for the first time, and I'd like to do more of it.

*Comment*: you lead the conversation with your own words. So only mention what you like to talk about.

### 3.2 "Walk me through your resume"

**Behind it**: is there a line in it? Are there gaps?

**Structure**: in time order, briefly. For each station: *what was my task → what did I learn → why did I move on?*

> "I started at Cognizant in `____`. My first project was a time recording system. There I wrote PL/SQL packages that calculate working time and overtime, and I learned to work carefully with data, because each error was visible on a payslip. Then came a supply chain application with SQL Server. There, performance was the topic: large tables and slow reports. Since `____`, I have been in the healthcare project. Here I moved from the database to the backend with Spring Boot. This is the kind of work I want to go deeper into."

❌ **Weak**: reading out the résumé line by line.

| Follow-up | Answer idea |
|---|---|
| "What did you do between `____` and `____`?" | The truth in one sentence, then back to the job |
| "Why did you change projects?" | Assigned by the company, plus what you gained |
| "Which project did you like most?" | The one that is closest to the new position |

**Build your own answer:**

1. My stations with month and year: `____` → `____` → `____`
2. What I learned at each one, in one sentence: `____`
3. The line through it ("from the database to the backend"): `____`
4. Every gap longer than two months, with its reason: `____`

**How the conversation could go on:**

> **HR**: You worked with PL/SQL first and then with Spring Boot. Was that your wish?
>
> **You**: The first project was assigned to me. The change to the backend was my wish. I told my manager and prepared for it with a small project of my own.
>
> **HR**: So you're not a database person any more?
>
> **You**: I still like it. When something is slow, I look at the query first. But I'd like the backend to be the main part of my work.

*Comment*: The answer turns a possible criticism ("many changes") into a direction. Say only what was really like this. If the change was a decision of the company, say so and add what you gained.

### 3.3 "Why are you leaving Cognizant?"

**Behind it**: will you leave us for the same reason? Do you speak badly about others?

**Structure**: something good about the old one → what you are looking for → why it is here. Speak about the future (**towards** something) and not about the past (**away from** something).

> "I learned a lot at Cognizant: three projects, different subjects and good colleagues. Now I'd like to `____` *(your true reason, for example: work on one product for a longer time / work with microservices / take more responsibility for design)*. In my present project, this is hardly possible, because `____`. In your position, I saw exactly this point."

| Your true reason | How you can say it |
|---|---|
| Salary too low | "Besides the content, I'd like a salary that fits my experience now." Honest, but not as the only point |
| Boring project | "I'd like to work with newer technologies such as `____`" |
| Difficult manager | "I'm looking for a place with more regular feedback" – no names, no stories |
| No promotion | "I'd like to take the next step, and it takes long at my present place" |
| Project ended | "The project is coming to an end, a good moment for a change" |
| Dismissed | Say it briefly and factually, and what happened since then. It will come out anyway |

**Another version**, if the project has ended:

> "My project will be finished in `____`. I could move to the next one, but it would be `____`. I'd like to use the moment and look for something in which I can deepen my Spring knowledge."

❌ **Weak**: "The management is bad, and the salary is a joke."

| Follow-up | Answer idea |
|---|---|
| "Did you talk to your manager about it?" | Yes or no, and the result |
| "What if they offer you more money?" | "My reason is the kind of work, and that would not change" (only if true) |

**Build your own answer:**

1. What I liked and am grateful for: `____`
2. What I am looking for and don't have there: `____`
3. The place in the job advertisement where I found it: `____`
4. My sentence, at most 30 seconds long: `____`

**How the conversation could go on:**

> **HR**: Why do you want to leave after this time?
>
> **You**: I've worked in three projects and learned a lot. Now I'd like to stay with one product for longer and see how my decisions work out after a year.
>
> **HR**: And if Cognizant offered you such a project tomorrow?
>
> **You**: That would be nice, but I decided on this change after thinking about it for a long time. A product company works differently, and that is what I'd like to get to know.
>
> **HR**: How long have you been looking?
>
> **You**: For about `____` weeks. I only apply where the position really fits.

*Comment*: The second question tests whether the reason was real. If money is part of the reason, you may say it here: calmly, and as one point of several.

### 3.4 "Why do you want to join our company?"

**Behind it**: did you prepare? Do you want this position?

**Structure**: product or company → technology or way of working → your contribution. **One specific fact** you can only know if you looked.

> "Three reasons. First the product: I read that you `____`. I have worked with hospital data, so I like software that people depend on every day. Second the technology: the position mentions `____`. I know Spring Boot well and would like to go deeper into this. And third I can contribute something right away: `____`, for example experience with integrating external systems and with slow queries."

❌ **Weak**: "You are a big company with a good reputation." This fits every company.

**Preparation in 20 minutes**: website (product, customers), the last two or three news items, the job advertisement line by line, the engineering blog if there is one, the profile of the interviewer if you know the name. Write down **three facts** and **two questions**.

**Build your own answer:**

1. Fact 1 about the product: `____`
2. Fact 2 about technology or way of working: `____`
3. Fact 3, something current: `____`
4. What I can contribute in the first three months: `____`

**How the conversation could go on:**

> **HR**: Why us, and not one of the larger companies?
>
> **You**: I'd like to see the whole path of a function, from the first idea to operation. With a team of your size, that's more likely.
>
> **HR**: What do you think is difficult about our product?
>
> **You**: From outside I can only guess. I imagine that the interfaces to the customers' systems are difficult, because each one is different. I know that from the hospital project. Is that right?

*Comment*: The question at the end turns an interrogation into a conversation. A guess is allowed if you call it a guess.

### 3.5 "Where do you see yourself in five years?"

**Behind it**: will you stay for a while? Do you have a direction?

> "In the first one or two years, I'd like to know your product and technology really well, and be somebody whom others ask. After that, I'd like to be responsible for the design of a larger part, and help newer colleagues. I don't know today whether that will be more on the technical side or with a team. At the moment, I lean towards the technical side."

**Another version**, if you are interested in leading people:

> "In the next years I'd like to become technically strong. I like helping new colleagues, and that went well with one of them. In five years, I could imagine leading a small team, but I'd still like to write code."

❌ **Weak**: "In your position." / "I'd like to have my own company." / "No idea."

| Follow-up | Answer idea |
|---|---|
| "Do you want to become a manager?" | Honest, with a reason. Both answers are fine |
| "What are you doing for it today?" | Something concrete: a course, a project, a book |

**Build your own answer:**

1. What I want to be good at in two years: `____`
2. Which responsibility I want in five years: `____`
3. What I do for it today: `____`

**How the conversation could go on:**

> **HR**: Where do you see yourself in five years?
>
> **You**: As somebody who designs a larger part of the system and is responsible for it.
>
> **HR**: And if there is no such position here in five years?
>
> **You**: Then I'd first look for the responsibility and not for the title: a module, a difficult topic, new colleagues. In my experience, the role follows from that.

*Comment*: They are not asking for a prophecy. They want to hear a direction that is possible in **their** company.

### 3.6 "What are your strengths?"

**Behind it**: do you know what you are good at, and does it fit?

**Structure**: two strengths that appear in the **job advertisement**, each with a proof.

> "Two things. First, I look for the cause and not only for the symptom. When our patient search was slow, the first suggestion was a faster server. I looked at the execution plan and found out that the index could not be used. After the change, it was fast on the same server. Second, I'm careful with data. I come from the database side, so I think about transactions, duplicates and constraints from the beginning."

**Choose from this list only what you can prove:**

| Strength | Proof from your projects could be |
|---|---|
| Analytical | Search 8 s → 0.3 s, report 45 s → 2 s |
| Reliable | A deadline kept, a release accompanied |
| Learns quickly | From PL/SQL to Spring Boot |
| Communicates early | Risks reported before the deadline |
| Helps others | A new colleague became independent |
| Careful | Tests, constraints, duplicate callbacks |

❌ **Weak**: "Hard-working, honest, punctual, team player, flexible." Five words, no proof.

**Build your own answer:**

1. Three requirements from the advertisement: `____`, `____`, `____`
2. My proof for each one: `____`, `____`, `____`
3. The two with the best proof are my strengths

**How the conversation could go on:**

> **HR**: You say that you are analytical. How would a colleague notice this?
>
> **You**: I ask for the facts first. In our error discussions, I'm usually the one who asks: since when, for whom, and what was changed before?
>
> **HR**: Isn't that annoying sometimes?
>
> **You**: Sometimes, yes, if it has to go fast. If production is down, I first help to restore the old version, and I look for the cause afterwards.

*Comment*: "How would a colleague notice this?" is a frequent follow-up. Prepare the answer for both strengths.

### 3.7 "What are your weaknesses?"

**Behind it**: are you honest with yourself, and what do you do about it?

**Structure**: a **real** weakness that is not essential for the job → what you do about it → what has already improved.

> "I sometimes work on a problem alone for too long before I ask. Once I spent almost a day on an error that a colleague knew. Since then I have had a rule: after an hour without progress, I write down what I tried and ask somebody. Often, writing it down already helps."

**Other possible examples** (only if they are true for you):

| Weakness | What you do |
|---|---|
| Speaking in front of many people | Volunteered for the demo in the sprint review; key words instead of sentences |
| Too much detail at the beginning | First the simple version, then a review, then details |
| Finds it hard to say no | Asks for the priority: "Which of the two is more important?" |
| Little experience with cloud | Is learning it, says which part, and since when |

❌ **Weak**: "I'm a perfectionist" (everybody says it), "I have none", or something essential: "I don't like working with others", "I'm often late".

**Build your own answer:**

1. A real weakness, not essential for this job: `____`
2. A situation in which it was a disadvantage: `____`
3. My rule or measure: `____`
4. Since when, and what is better now: `____`

**How the conversation could go on:**

> **HR**: What is your weakness?
>
> **You**: I ask for help too late. I've had a one-hour rule for that since last year.
>
> **HR**: Does it work?
>
> **You**: Mostly. I still forget it when a problem is very interesting. A colleague knows about it and asks me in the daily.
>
> **HR**: And a second weakness?
>
> **You**: Speaking in front of larger groups. That's why I volunteered for two demos. The second one was much calmer.

*Comment*: Prepare **two**, because the second question comes often. "Mostly" is more believable than "I've solved it completely".

### 3.8 "What is your greatest achievement?"

**Behind it**: what is important to you? What do you call a success?

**Structure**: STAR (Day 24): situation, task, action, result. With a **number**.

> "`____` *(your own achievement: a competition, a difficult release, a measurable improvement)*. The situation was `____`. My part was `____`. In the end, `____`. I'm proud of it because `____`."

If you have nothing outstanding, take the performance improvement. It has everything: a problem, your own action and a number.

❌ **Weak**: something from school if you have years of work experience, or an achievement of the whole team without your part.

| Follow-up | Answer idea |
|---|---|
| "What would you do differently today?" | One honest point. Prepare it! |
| "What exactly was your part?" | "I" sentences |

**Build your own answer:**

1. Situation, one sentence: `____`
2. My own part, not that of the team: `____`
3. Result with a number: `____`
4. Why it is important to me: `____`

**How the conversation could go on:**

> **HR**: What are you most proud of?
>
> **You**: That our patient search is fast again. It took eight seconds, and afterwards less than half a second.
>
> **HR**: Was that difficult?
>
> **You**: The change itself was small. The difficult part was to find the reason, because everybody suspected the server. I proved with the execution plan that it was the query.
>
> **HR**: Who noticed the improvement?
>
> **You**: The users first. We also saw it in the response times. After that I wrote down the rules for the team, so that the same mistake doesn't happen again.

*Comment*: The achievement does not have to be large. **Why** it was difficult and **what changed** are more interesting than its size.

### 3.9 "Tell me about a challenging project"

**Behind it**: how do you act when it becomes difficult?

> "The connection to the electronic signature. The difficulty was not the call itself but what happens afterwards: the confirmation comes later as a callback, sometimes twice, and sometimes our system was just being restarted. I solved it by storing the ID of the transaction and ignoring a second message. I also `____` *(for example: a job that asks for open documents)*. What I learned: with external systems, you have to plan for the failure from the beginning."

**For HR, shorter**: "We had to connect our software with an external one. The other side sometimes answered twice or not at all. I found a solution for both cases."

**Build your own answer:**

1. The project in one sentence without technical terms: `____`
2. The one real difficulty: `____`
3. What I tried, also what did not work: `____`
4. Result and lesson: `____`

**How the conversation could go on:**

> **HR**: What was the most difficult project?
>
> **You**: Connecting our hospital software with a service for electronic signatures.
>
> **HR**: What was difficult about it?
>
> **You**: The answer from the other side doesn't come immediately. Sometimes it comes twice, and sometimes not at all. A doctor must still be able to rely on the status.
>
> **HR**: How did you find a solution?
>
> **You**: I drew all the cases on one page: normal, twice, too late, never. For each one, I wrote down what should happen. After that, the programming was quite easy.

*Comment*: HR hears here: this person structures a problem before starting. That is worth more than any product name.

### 3.10 "How do you handle pressure and tight deadlines?"

**Behind it**: do you become unfriendly, silent or careless?

**Structure**: method → example → limit.

> "I sort first. What must be finished by the date, and what can come later? Then I tell people early if something will not work. In the admission module, the requirements came late. I began with the interface, because the frontend team was waiting for it, took a class that we already had, and gave a short status every day. It was finished in time. What I don't leave out under pressure are the tests for the critical parts. That would come back later."

❌ **Weak**: "I work well under pressure." (No example.) "Then I just work until midnight." (No plan.)

**Build your own answer:**

1. How I decide what comes first: `____`
2. A real example with a date: `____`
3. When and how I reported the risk: `____`
4. What I never leave out: `____`

**How the conversation could go on:**

> **HR**: What do you do if you notice that you won't finish on time?
>
> **You**: I say it as soon as I notice it, with a suggestion: this part will be ready on the date, that part three days later.
>
> **HR**: And if your manager says that everything must be finished?
>
> **You**: Then I ask what happens on this date and who needs which part. Often there is one important part. If it is really everything, we need help or fewer functions. I say this openly.

*Comment*: The most important sentence is "as soon as I notice it". Every manager has already experienced the opposite.

### 3.11 "Tell me about a conflict with a colleague"

**Behind it**: do you stay factual? Can you give in?

**Structure**: factual topic → I listened → common criterion → result → relationship is fine.

> "A colleague and I disagreed about `____` *(for example: whether the logic should go into a stored procedure or into the service)*. In the review, it went back and forth. I suggested talking directly instead of writing comments. I first asked about the reasons, and one of them was good: `____`. Then we compared both ways with the criteria speed, testing and maintenance. We decided on `____`. We still worked well together afterwards."

**Another version**, about priorities instead of technology:

> "A tester and I disagreed about whether an error had to be fixed before the release. To me it looked small, to the tester it was critical. I asked for a demonstration. Then I saw that nurses would run into it several times a day. So we fixed it, and I now look at errors together with the tester before I judge them."

❌ **Weak**: "I never have conflicts." / "The other one was simply wrong, and my manager confirmed it."

A disagreement about a technical matter is the best choice. Avoid stories about character, private matters or salary.

**Build your own answer:**

1. The factual topic: `____`
2. The other person's good argument: `____`
3. What I did to find a solution: `____`
4. Result, and how we work together today: `____`

**How the conversation could go on:**

> **HR**: Tell me about a conflict.
>
> **You**: We disagreed about where a calculation belongs: into the database or into the application.
>
> **HR**: Who was right?
>
> **You**: Both, partly. For the large nightly run, the database was better. For the individual case, the application, because we could test it. So we separated the two.
>
> **HR**: What would you do if you couldn't agree?
>
> **You**: Then somebody must decide, for example the lead developer. I say my concerns once, clearly, and then I support the decision.

*Comment*: "Who was right?" is a trap. An answer such as "I was, of course" costs more than the conflict itself.

### 3.12 "What motivates you?"

> "Two things: understanding a difficult problem, and seeing that somebody uses the result. When the search in our patient chart became fast, a nurse in the test group said `____` *(only if it is true)*. I also like it when I learn something new and can explain it to others."

**Another version**, if you like order:

> "I like it when something becomes simpler. We had a list with manual steps for each release. I turned some of them into scripts. It saved everybody time, and that made me satisfied."

❌ **Weak**: "Money." Also weak: "Challenges." Which ones?

**Build your own answer:**

1. A day at work after which I was satisfied: `____`
2. What exactly was the reason? `____`
3. Where I would find it in the new position: `____`

**How the conversation could go on:**

> **HR**: What motivates you?
>
> **You**: When I understand something that nobody understood before. And when it is used.
>
> **HR**: And what demotivates you?
>
> **You**: Work that nobody needs. If I don't know what something is for, I ask. Usually there is a good reason, and then it's fine.

*Comment*: The opposite question comes regularly. Name something harmless, and say how you deal with it.

### 3.13 "Why should we hire you?"

**Behind it**: a summary. This is your closing argument.

**Structure**: three requirements from the advertisement → your proof for each → motivation.

> "You are looking for somebody who knows Spring Boot, is good with SQL and works with external interfaces. I've done all three in a productive system: `____`, `____`, `____`. In addition, I come from a field in which mistakes have consequences, so I'm careful. And I'd like to work on exactly this product, because `____`."

**Another version**, if you do not meet every requirement:

> "You're looking for five things, and I bring four of them from practice: `____`, `____`, `____` and `____`. The fifth one, `____`, I only know from my own examples. But I've shown in three projects that I learn quickly. And I stay with a problem until I know the cause."

❌ **Weak**: "Because I need the job." / "I'm better than the others." You do not know them.

**Build your own answer:**

1. Requirement 1 + proof: `____`
2. Requirement 2 + proof: `____`
3. Requirement 3 + proof: `____`
4. Why I want this position: `____`

**How the conversation could go on:**

> **HR**: Other applicants have more experience. Why should we take you?
>
> **You**: I don't know the others. I can tell you what you get with me: Spring Boot and SQL from a productive system, and somebody who becomes familiar with a new subject quickly. I've done this three times.
>
> **HR**: You have no experience with Kafka.
>
> **You**: That's right. I know the concepts and have tried them in a small project. I would need some weeks for daily work. Who in the team could I ask at the beginning?

*Comment*: Admit a gap in one sentence, then say what you do about it. Do not apologise for a long time.

### 3.14 "Do you prefer to work alone or in a team?"

> "Both, depending on the task. I need quiet for a difficult analysis. For design decisions, I want a second opinion, because I miss things alone. In my project, it was usually like this: planning together, implementing alone, then a review by a colleague."

❌ **Weak**: only one of the two.

**Build your own answer:**

1. A task I did alone: `____`
2. A task that was only good because of the team: `____`

**How the conversation could go on:**

> **HR**: Alone or in a team?
>
> **You**: Both. I analyse alone, and I decide with others.
>
> **HR**: What role do you usually have in a team?
>
> **You**: I'm not the loudest one. I listen first and then I summarise: we have two ways, and this is the difference. And I take care of the database topics.

*Comment*: The question about the **role** in a team is the more interesting one. Prepare one sentence.

### 3.15 "What do you know about us?"

This is the test for 3.4. Three sentences: **what** they do, **for whom**, and **something current**.

> "You develop `____` for `____`. I read that you recently `____`. What I'd like to know: `____`?"

If you do not know something, do not invent it: "I haven't found out much about this. How is it organised?"

**Build your own answer:**

1. What they do, in my own words: `____`
2. For whom: `____`
3. Something from the last months: `____`
4. What I could not find out: `____` *(this becomes my question)*

**How the conversation could go on:**

> **HR**: What do you know about us?
>
> **You**: You make software for `____`, mainly for `____`. I saw that you opened a second location this year.
>
> **HR**: Correct. How did you hear about us?
>
> **You**: Through the advertisement on `____`. Then I read your blog article about `____` and thought that it fits.

*Comment*: Two minutes on their website already make you better than many other applicants.

### 3.16 "What are your salary expectations?"

The details are in section 4. The short form:

> "I've looked at what is usual for this role and my experience. I'm thinking of a fixed salary between `____` and `____`. But the whole package and the task are important to me. Which range have you planned for the position?"

❌ **Weak**: "As per company standards." You give away your position, and some people hear: "does not know their own value".

**Build your own answer:**

1. Lowest acceptable amount: `____` *(never say it)*
2. Realistic amount: `____`
3. Good amount: `____`
4. My reason in one sentence: `____`

**How the conversation could go on:**

> **HR**: What salary do you have in mind?
>
> **You**: I've looked at what is usual for the role. Which range did you plan for the position?
>
> **HR**: I'd like to hear your number first.
>
> **You**: I'm thinking of `____` to `____` fixed. The exact number also depends on the whole package.
>
> **HR**: That is at the upper end for us.
>
> **You**: Good to know that we are close to each other. What would be possible in addition, for example a joining bonus or a review after six months?

*Comment*: One counter-question is fine. If they ask again, give a number. Avoiding it a third time looks uncertain.

### 3.17 "What is your notice period?"

> "`____` days according to my contract. I've checked: it can / cannot be shortened by `____`. I would like to hand over my work properly."

| Follow-up | Answer idea |
|---|---|
| "Can you start earlier?" | Only promise what is in the contract or confirmed by the employer |
| "Would you pay for the notice period yourself?" | Do not decide immediately. Ask whether the new company takes it over (*buyout*) |

How you leave your old company is a sign for the new one. "I'll just stop coming" is no advantage.

**Build your own answer:**

1. Notice period according to the contract: `____`
2. Remaining holiday: `____`
3. What my employer says about shortening it: `____`
4. Earliest date: `____`

**How the conversation could go on:**

> **HR**: When could you start?
>
> **You**: My notice period is `____` days. If I resign next week, the first day would be `____`.
>
> **HR**: We need somebody earlier.
>
> **You**: I can ask whether they let me go earlier when the handover is finished. I don't want to promise it, because I don't decide it alone.

*Comment*: Promise only what you can keep. A broken promise before the first day is a bad beginning.

### 3.18 "Are you willing to relocate?"

> **Yes**: "Yes, `____` is possible for me. I'd need about `____` weeks for the move. Is there support for it?"
>
> **Under conditions**: "In principle yes, preferably `____`. How many days per week are in the office?"
>
> **No**: "At the moment I can't leave `____`. Would working from home or from the office in `____` be possible?"

Do not say yes if you mean no. It will only cost both sides time.

**Build your own answer:**

1. Places I can really imagine: `____`
2. Conditions (family, date, support): `____`
3. My clear answer: yes / yes, if … / no

**How the conversation could go on:**

> **HR**: The position is in `____`. Is that a problem?
>
> **You**: No, I've already thought about it. I'd need about four weeks for a flat and the move.
>
> **HR**: And your family?
>
> **You**: We have talked about it, and it's all right.

*Comment*: You do not have to tell private details. "It's all right" is enough.

### 3.19 "Do you have any questions for us?"

**Behind it**: real interest. "No" is the worst answer.

| To HR | To the manager | To developers |
|---|---|---|
| What are the next steps, and when will I hear from you? | What should I have achieved after six months? | What does a normal day look like? |
| How is further training organised? | Why is the position open? | How often do you release? |
| How many days are in the office? | What is the biggest problem of the team at the moment? | How do reviews and tests work? |
| How does feedback work? | How is the team made up? | Which part of the code would you like to rewrite? |

Prepare five and ask two or three, because some will be answered during the interview. If all are answered: "You have already explained the releases and the team. One more question: …"

❌ **Not in the first round**: "How much holiday do I get?" as the first question, or anything that is on the first page of the website.

**Build your own answer:**

1. Question about the task: `____`
2. Question about the team: `____`
3. Question about the product: `____`
4. Question about the next step: `____`

**How the conversation could go on:**

> **HR**: Do you have any questions?
>
> **You**: Yes, three. What should I have achieved after the first three months?
>
> **HR**: You should know our module and take over your first own tickets.
>
> **You**: Good. Who would introduce me to it? And how does the application process go on after today?

*Comment*: The question about the first three months almost always works. You learn what is really expected, and they already imagine you in the job.

### 3.20 Thirteen More Questions in Brief

| Question | What it is about | Idea for the answer |
|---|---|---|
| "How do you organise your day?" | Self-organisation | The most difficult thing first, messages at fixed times, one list |
| "What was your worst day at work?" | Dealing with stress | A production error; what you did, and what is different now |
| "Which feedback did you get last?" | Self-awareness | One positive point, one to work on, with your measure |
| "Describe your ideal manager" | Does it fit? | "Clear goals, open feedback, trust in how I do it" |
| "What do you do in your free time?" | Small talk | One sentence, true, with a bit of enthusiasm |
| "How do you learn something new?" | Method | Read an overview, build something small, explain it to somebody |
| "Did you ever break a rule?" | Judgement | Something harmless, with a reason, and you reported it |
| "Would you work in shifts or be on call?" | Conditions | What is possible for you, and: "How often, and how is it paid?" |
| "What do you do if two people give you urgent tasks?" | Priorities | Bring both together or ask the lead; do not decide secretly |
| "How do you deal with a boring task?" | Reliability | Do it, and automate it if it comes regularly |
| "Have you ever missed a deadline?" | Honesty | Yes, when, how you reported it, what you learned |
| "How do you work with people in other time zones?" | Communication | Written, complete messages; fixed overlapping hours |
| "Why didn't you change earlier?" | Loyalty or fear | "There was always something new to learn. Now is the right moment" |

**Build your own answer** for the three that would be most unpleasant for you:

1. `____`
2. `____`
3. `____`

Exactly these three you should practise aloud first.

### 3.21 "How Do You Use AI Tools in Your Work?"

The question is asked more and more often, by developers as well as by HR. **They want to know** whether you work with such tools, whether you **check** the results, and whether you handle confidential data responsibly.

| ❌ | Why | ✅ |
|---|---|---|
| "I don't use that." | Sounds like refusal | "I have not used it in the project, because it is not permitted there. Privately, I tried `____`." |
| "It writes most of my code." | Who understands it, then? | "It gives me a first version. I decide what stays." |
| "I copy the error message into it." | With patient data in it? | "I describe the problem without names and data." |

**Structure**: what for – how do I check – where is my limit.

> "I mainly use it for three things: `____`, for example a first draft of unit tests, explanations of code that I don't know, and regular expressions. I read every line before it goes into the project, and I run the tests. If I can't explain it in the review, it doesn't go in. I follow the rules of the client: no patient data and no internal code in tools that have not been approved."

*Only say what is true for you. If you use no such tool, say so and say what you would try first.*

**The usual follow-up questions**

> **Interviewer**: Has such a tool ever been wrong?
>
> **You**: Yes. *(Your own example: `____`. Typical: a method that does not exist, an old version of a library, or a query that ignores `NULL`.)* I noticed it because `____`.
>
> **Interviewer**: Are you afraid that it will replace developers?
>
> **You**: It takes over writing, not deciding. Somebody has to understand what the department needs, notice that a requirement contradicts another one, and answer for it when something goes wrong. I think that people who can check results well become more important.
>
> **Interviewer**: Would you use one in this interview?
>
> **You**: Only if you allow it. I would then say aloud what I ask and what I change in the answer.

**During an online test or interview**, using such a tool secretly is cheating. Many tests record the screen and the camera, and in the next round you would have to explain the solution.

**A small exercise**: this method was "generated". It looks good. What is wrong with it?

```java
class Generated {                                                       // "returns the average stay in days"
    static double average(List<Integer> days) {
        int sum = 0;
        for (int d : days) sum += d;
        return sum / days.size();
    }
}
System.out.println(Generated.average(List.of(1, 2)));
try {
    Generated.average(List.of());
} catch (ArithmeticException e) { System.out.println("empty list: " + e.getMessage()); }
System.out.println(Stream.of(1, 2).mapToInt(d -> d).average().orElse(0));  // checked and corrected
```
**Output**:
```
1.0
empty list: / by zero
1.5
```

Integer division and the empty list: exactly the kind of mistakes that you only find by testing the edge cases yourself.

---

## 4. Salary Negotiation

A negotiation is not a fight. Both sides want the same thing at this point: that you start. The company has a range, and your aim is to find out where you stand in it.

### 4.1 Preparation

**Find out what is usual** – with several sources, because each one alone is inaccurate:

| Source | Good for | Careful |
|---|---|---|
| AmbitionBox, Glassdoor | Companies in India, also reviews | Old entries, mixed experience levels |
| Levels.fyi | Large technology companies, by level | Little about service companies |
| Recruiters | Current range for a certain position | They have their own interest |
| Friends in the industry | Honest values | Compare the city and the experience |
| Job advertisements with a range | The real range of the company | Often only the lower part is offered |

**Write down for every value**: company, city, role, years of experience, fixed or total, year of the entry. "15 lakh" without this information means nothing.

**A table for your research** (fill it in on the private copy):

| Source | Company / role | City | Years | Fixed | Total | Year of entry |
|---|---|---|---|---|---|---|
| `____` | `____` | `____` | `____` | `____` | `____` | `____` |
| `____` | `____` | `____` | `____` | `____` | `____` | `____` |
| `____` | `____` | `____` | `____` | `____` | `____` | `____` |

Five entries are better than one average value. Delete the highest and the lowest one, and look at the rest.

**What influences your value:**

- experience with exactly the technologies in the advertisement
- how urgently the position must be filled
- another **written** offer
- city, type of company (service company, product company, start-up)
- your present salary – many companies ask for it, but it should not be the only basis

People often speak about an increase of 30 to 50 % when changing. This is a rule of thumb and no right. It depends on the market, and it can be less or more. **Argue with the value of the role and not with a percentage.**

### 4.2 Understand the CTC

In India, an offer usually contains the **CTC** (*Cost to Company*): everything you cost the company in a year. This is **not** what arrives in your account.

| Part | What it is | Arrives every month? |
|---|---|---|
| **Basic** | Basis for other parts | Yes |
| **HRA** | House rent allowance | Yes |
| Special allowance | The rest of the fixed salary | Yes |
| Employer's PF | Provident fund, often 12 % of basic or a fixed maximum | No, retirement saving |
| Gratuity | About 4.81 % of basic | No, normally only after several years |
| **Variable pay** | Bonus depending on results | No, usually once or twice a year, not guaranteed |
| Joining bonus | Once; must often be paid back if you leave early | Once |
| Shares (ESOP, RSU) | Usually over four years (*vesting*) | No |
| Insurance, meals | Sometimes included in the CTC | No |

Two offers with the same CTC can be very different. An invented example:

```java
record Offer(String name, int basic, int hra, int special, int variable, int joining, int insurance) {
    double pf() { return basic * 0.12; }
    double gratuity() { return basic * 0.0481; }
    int fixed() { return basic + hra + special; }
    double ctc() { return fixed() + pf() + gratuity() + variable + joining + insurance; }
    // the employee's own PF share is deducted, too; tax comes on top
    double monthly() { return (fixed() - pf()) / 12; }
}
var a = new Offer("A", 480_000, 240_000, 320_000, 60_000, 0, 20_000);
var b = new Offer("B", 400_000, 160_000, 220_000, 220_000, 100_000, 32_760);
for (Offer o : List.of(a, b))
    System.out.printf("%s: CTC %,.0f | fixed %,d | variable %,d | once %,d | per month before tax %,.0f%n", o.name(), o.ctc(), o.fixed(), o.variable(), o.joining(), o.monthly());
System.out.printf("second year without the joining bonus, with half of the variable part: A %,.0f, B %,.0f%n",
        a.ctc() - a.variable() / 2.0, b.ctc() - b.joining() - b.variable() / 2.0);
```
**Output**:
```
A: CTC 1,200,688 | fixed 1,040,000 | variable 60,000 | once 0 | per month before tax 81,867
B: CTC 1,200,000 | fixed 780,000 | variable 220,000 | once 100,000 | per month before tax 61,000
second year without the joining bonus, with half of the variable part: A 1,170,688, B 990,000
```

Nearly the same CTC, but every month there is a clear difference. So always ask:

1. "How much of it is **fixed**?"
2. "How much of the variable part was really paid in the last two years?"
3. "Is the joining bonus part of the CTC? Under which conditions must it be paid back?"
4. "Is the employer's contribution to PF and gratuity included?"
5. "When is the next salary review, and does it already apply to me?"

Rules for PF, gratuity and tax change, and companies calculate differently. Let HR show you the **monthly breakdown in writing** before you agree. For questions about tax, ask a tax adviser.

### 4.3 Your Three Numbers

| Number | Meaning | Do you say it? |
|---|---|---|
| **Minimum** | Below it, you say no | **Never** |
| **Target** | You would be satisfied | Lower end of your range |
| **Opening** | High, but you can give reasons | Upper end of your range |

If you name a range, the other side hears the lower end. So your **target** must be at the bottom and not your minimum.

```java
record Range(int minimum, int target, int opening) {
    String answer(int offer) {
        if (offer < minimum) return "politely say no, or ask what else is possible";
        if (offer < target) return "ask for more, with a reason";
        if (offer < opening) return "good: discuss details, then agree";
        return "agree, and check the conditions";
    }
}
var mine = new Range(100, 115, 130);                        // in per cent of an invented base value
for (int offer : new int[]{95, 105, 120, 135}) System.out.println(offer + ": " + mine.answer(offer));
```
**Output**:
```
95: politely say no, or ask what else is possible
105: ask for more, with a reason
120: good: discuss details, then agree
135: agree, and check the conditions
```

**Decide on the minimum before the conversation**, in peace and in writing. In the conversation, joy or pressure decides.

### 4.4 Scripts

**You are asked for your present salary:**

> "My fixed salary is `____`, plus a variable part of `____`. More important for me is the value of the new position. For this I'm thinking of `____` to `____`."

Tell the truth if you give a number. Payslips are often checked.

**You are asked for your expectation, and you do not know the range:**

> "I'd like to know more about the tasks first, so that my number is realistic. Which range is planned?"

**The offer is lower than expected:**

> "Thank you for the offer. I'd be happy to work with you. I had expected a bit more, because `____` *(experience with X, responsibility for Y, usual range for the role)*. Would `____` be possible?"
>
> *(Then be silent. Really. Let the other side answer.)*

**The fixed salary cannot be changed:**

> "I understand. What about the other points: a joining bonus, a review after six months with a fixed target, more days at home, or a budget for certificates?"

**You have another offer:**

> "I'd like to be open: I have another offer, and I must answer by `____`. You are my first choice, because `____`. If we could meet at `____`, I would agree immediately."

Only say this if the offer **exists**, and if you would really agree.

**You need time:**

> "Thank you, I'm very pleased. I'd like to read the contract in peace. Is it all right if I answer by `____`?"

A complete negotiation, briefly:

> **HR**: We can offer you `____`.
>
> **You**: Thank you, I'm happy about the offer. How is it divided into fixed and variable?
>
> **HR**: 80 % fixed, 20 % variable.
>
> **You**: The task fits very well. For the fixed part, I had thought of `____`, because I would take over the database topics as well. Is there room?
>
> **HR**: That would be difficult. We have a fixed range.
>
> **You**: I understand. Where in this range does the offer lie?
>
> **HR**: In the middle.
>
> **You**: Then I'd suggest `____`. If this doesn't work now, a review after six months with clear targets would help me, in the contract.
>
> **HR**: I'll clarify that with the department.
>
> **You**: Thank you. When may I expect your answer?

Look at what happens: friendly tone, a reason, a question about the range, an alternative, and a date at the end.

### 4.5 After the Offer

**Before you sign, check:**

- [ ] Fixed salary, variable part and when it is paid
- [ ] Job title and place of work
- [ ] Probation period and notice period on both sides
- [ ] Bonus: conditions for paying it back
- [ ] Training agreement (*bond*): how long, how much?
- [ ] Rules about side jobs and own software projects
- [ ] Working hours, shifts, on-call duty, and how it is paid
- [ ] Start date, and what happens if your notice period takes longer
- [ ] Everything you agreed on orally is written down

**The right order:**

```
 written offer ─► check ─► clarify questions ─► sign ─► resign ─► hand over ─► relieving letter ─► start
                                                          ▲
                                            NEVER resign before the written offer
```

**Compare two offers** with your own weights. Money is only one line:

```java
var weights = new LinkedHashMap<String, Integer>();
weights.put("salary", 30);
weights.put("task", 25);
weights.put("learning", 20);
weights.put("team", 15);
weights.put("commute", 10);
// points from 1 to 10
Map<String, int[]> offers = new TreeMap<>(Map
        .of("A", new int[]{9, 5, 4, 6, 7}, "B", new int[]{7, 8, 9, 7, 6}));
offers.forEach((name, points) -> {
    int i = 0; double sum = 0;
    for (int w : weights.values()) sum += w * points[i++] / 100.0;
    System.out.printf("offer %s: %.2f of 10%n", name, sum);
});
```
**Output**:
```
offer A: 6.35 of 10
offer B: 7.55 of 10
```

The number does not decide for you. But if the result **disappoints** you, you know what you really want.

**Saying no** – friendly, short and quickly, because one meets again:

> "Thank you very much for the offer and your time. After careful thought, I have decided on another position, which is closer to `____`. I enjoyed our conversations, and I would be glad if our paths crossed again."

### 4.6 Counter-Offers

You resign, and suddenly your present employer offers more money. Ask yourself:

| Question | Why |
|---|---|
| Why only now? | The money was obviously there before |
| Does it change my real reason? | Tasks, team and development stay the same |
| What will they think of me? | "Wanted to leave" remains in memory |
| What about the company that has my signature? | A broken promise gets around |

**Declining politely:**

> "Thank you, I appreciate it very much. My decision was not mainly about the salary, but about `____`. I've given my word, and I'll hand over everything properly."

Sometimes staying is right, for example if the real reason disappears. Then have it in writing, and cancel with the new company immediately and honestly.

**Etiquette in the whole process:**

- Do not accept two offers "to be on the safe side".
- Do not play companies off against each other for weeks. One round is normal, a third one is not.
- No threats, no "take it or leave it".
- Be as friendly to the assistant as to the director.

> [!TIP]
> **From Your Project**: Your best argument is a combination: Java backend **and** strong SQL **and** hospital knowledge. Look in the advertisement for the point that few others can offer, for example experience with external interfaces or slow queries, and use exactly this as the reason for your number.

### 4.7 Resigning Well

The conversation with your manager comes **first**, then the e-mail, then the colleagues.

> **You**: Do you have ten minutes? I'd like to tell you something personally. I've decided to leave the company. My last day according to the contract would be `____`.
>
> **Manager**: That surprises me. Is it about the money?
>
> **You**: No, mainly about `____`. I've learned a lot here, especially in the hospital project, and I'm grateful for it.
>
> **Manager**: Can we do anything to change your mind?
>
> **You**: Thank you, but the decision is made. I'd like to hand over my work well. I suggest: this week I'll write a list of open topics, and then I'll introduce `____` to the signature module.
>
> **Manager**: Good. Could you stay two weeks longer?
>
> **You**: I've promised a fixed start date. But I'll make sure that everything important is written down.

**The e-mail** – short, factual, no criticism:

```
Subject: Resignation – ____

Dear ____,

as discussed today, I hereby resign from my position as ____ .
According to my notice period, my last working day is ____ .

I will gladly support the handover. Please send me a short confirmation
and the information about the relieving letter.

Thank you for the good cooperation.

Kind regards
____
```

**Handover checklist:**

- [ ] Open tickets with status and next step
- [ ] Knowledge that is only in your head: written down
- [ ] Access rights and passwords handed over properly
- [ ] No company data on private devices
- [ ] Payslips and certificates saved for yourself, as far as this is allowed
- [ ] Goodbye message to the colleagues

### 4.8 When You Are Asked Too Early

Many application forms and phone calls want a number before you know the task. These are your possibilities:

| Situation | What you can do |
|---|---|
| Optional field in the form | Leave it empty or write "to be discussed" |
| Required field for numbers | Enter the upper end of your range, and explain it in the conversation |
| Recruiter: "I need a number, otherwise I can't go on" | Name the range: "`____` to `____`, depending on the task" |
| "What do you earn now?" | Give the true number **and** your expectation in one sentence, or: "I'd like to talk about the value of the new role" |
| "Our range is `____`", and it is far below yours | Say it at once and in a friendly way. It saves both sides three rounds |

**The short form for the phone:**

> "I'm thinking of `____` to `____` fixed per year. If the task and the package fit, I'm open to talk. Is that within your range?"

If the answer is no:

> "Thank you for being open. Then it doesn't fit at the moment. If you have a position in this range later, I'd be glad if you called."

Two sentences, and the contact remains a good one. Recruiters often come back with a better position months later.

---

## 5. SDLC Models

**SDLC** (*Software Development Life Cycle*) = the steps from the idea to operation:

```
 Requirements ─► Design ─► Implementation ─► Test ─► Release ─► Operation & maintenance
      ▲                                                              │
      └──────────────────────────────────────────────────────────────┘
```

| Phase | Result | Who | In your daily work |
|---|---|---|---|
| Requirements | User stories, specification | Product owner, analyst | Refinement: ask questions |
| Design | Data model, interfaces | Developers, architect | API draft, tables |
| Implementation | Code | Developers | Branch, commits, review |
| Test | Test report | Developers, QA | Unit and integration tests, UAT |
| Release | Version in production | DevOps, team | Pipeline, migration scripts |
| Maintenance | Fixes, improvements | Team, support | Monitoring, tickets |

All models contain the same steps. The difference is the **order** and **how often** they are repeated.

### 5.1 Waterfall

Each phase is completely finished before the next one begins.

```
 Requirements
      └─► Design
             └─► Implementation
                      └─► Test
                            └─► Release
```

| Good | Bad |
|---|---|
| Easy to plan, clear documents | The customer sees something only at the end |
| Fits fixed requirements, laws, hardware | A mistake in the requirements is discovered very late |

### 5.2 V-Model

Waterfall with a **test level for every design level**. It is usual in medicine, cars and railways, where evidence is required.

```
 Requirements ───────────────────────────► Acceptance test
      System design ─────────────────► System test
           Component design ─────► Integration test
                 Module design ─► Unit test
                        Implementation
```

### 5.3 Iterative and Incremental

- **Incremental**: finished parts one after the other: first the login, then the search, then the invoice.
- **Iterative**: the same part several times, better each time: first simple, then beautiful, then fast.

Agile methods do **both**.

### 5.4 Spiral

Each round has four steps: set goals → **assess risks** → develop → plan the next round. It is meant for large projects with high risk. It is expensive, because risk analysis needs experience.

### 5.5 Comparison

| | Waterfall | V-Model | Iterative | Spiral | Agile |
|---|---|---|---|---|---|
| Requirements | Fixed | Fixed | Roughly known | Unclear, risky | Change |
| First usable version | At the end | At the end | After some rounds | After some rounds | After 2–4 weeks |
| Customer involved | Beginning and end | Beginning and end | After each round | After each round | All the time |
| Cost of a change | High | High | Medium | Medium | Low |
| Documents | Many | Very many | Medium | Many | As many as necessary |
| Example | Tender by an authority | Medical device | Extension of a system | Research | Web application |

Why late mistakes are expensive, with an invented but typical growth factor:

```java
String[] phases = {"requirements", "design", "implementation", "test", "production"};
double cost = 1;
for (String p : phases) { System.out.printf("%-15s %5.0f hours%n", p, cost); cost *= 3; }
```
**Output**:
```
requirements        1 hours
design              3 hours
implementation      9 hours
test               27 hours
production         81 hours
```

The factor is different in each project. The direction is always the same: **the earlier, the cheaper**. This is why there are reviews, automatic tests and short sprints.

**"Is waterfall always bad?"** No. If the requirements are really fixed, for example by a law with a date, it is a sensible choice. In practice, there are many mixtures: a fixed budget and date outside, sprints inside.

### 5.6 Tests in the SDLC

| Level | Question | Who | Tool |
|---|---|---|---|
| Unit test | Does this class work alone? | Developers | JUnit, Mockito |
| Integration test | Do the parts work together, also with a database? | Developers | `@SpringBootTest`, Testcontainers |
| System test | Does the complete application work? | QA | Postman, Selenium |
| **UAT** (*user acceptance test*) | Is it what the department needs? | Users | Checklist |
| Regression test | Does the old still work? | Pipeline | All automatic tests |
| Smoke test | Does it run at all after the release? | Pipeline, team | A few calls |

*Verification* asks: are we building it **correctly**? (review, unit test) *Validation* asks: are we building the **right thing**? (UAT, review with users)

### 5.7 Environments and Release

```
 DEV ───► TEST / QA ───► UAT / STAGING ───► PRODUCTION
 every     every night    before release     every sprint or more often
 commit    automatic      users check        after approval
```

| Environment | Data | Who changes it? |
|---|---|---|
| Development | Invented | Everybody |
| Test | Invented or anonymised | Pipeline |
| Staging | Similar to production, **anonymised** | Pipeline |
| Production | Real | Only the pipeline, after approval |

Real patient data must not go into a test system. This is a typical question for people from healthcare projects.

A **hotfix** goes the short way: a branch from the released version, the fix with a test, a quick review, release, and then **back into the main branch**. Whoever forgets the last step will have the same error again in the next release.

### 5.8 The Life of a Bug

```
 New ──► Assigned ──► In progress ──► Fixed ──► Retest ──► Closed
  │                                                │
  ├──► Rejected ("works as intended")              └──► Reopened ──► In progress
  ├──► Duplicate
  └──► Deferred (later)
```

**Severity or priority?** Severity = how bad is the damage technically? Priority = how quickly must it be fixed?

| | High priority | Low priority |
|---|---|---|
| **High severity** | Admission crashes for everybody | Crash in a report that runs once a year |
| **Low severity** | Wrong company name on the home page | Typing error in a help text |

A transition that is not allowed should not be possible in the tool either:

```java
enum Bug {
    NEW, ASSIGNED, IN_PROGRESS, FIXED, RETEST, CLOSED, REOPENED, REJECTED;
    static final Map<Bug, Set<Bug>> ALLOWED = Map.of(
            NEW, Set.of(ASSIGNED, REJECTED), ASSIGNED, Set.of(IN_PROGRESS), IN_PROGRESS, Set.of(FIXED),
            FIXED, Set.of(RETEST), RETEST, Set.of(CLOSED, REOPENED), REOPENED, Set.of(IN_PROGRESS),
                    CLOSED, Set.of(REOPENED), REJECTED, Set.of(REOPENED));
    Bug to(Bug next) {
        if (!ALLOWED.get(this).contains(next))
            throw new IllegalStateException(this + " → " + next + " is not allowed");
        return next;
    }
}
Bug bug = Bug.NEW;
for (Bug next : List.of(Bug.ASSIGNED, Bug.IN_PROGRESS, Bug.FIXED, Bug.RETEST, Bug.REOPENED,
        Bug.IN_PROGRESS)) bug = bug.to(next);
System.out.println("now: " + bug);
try { bug.to(Bug.CLOSED); } catch (IllegalStateException e) { System.out.println(e.getMessage()); }
```
**Output**:
```
now: IN_PROGRESS
IN_PROGRESS → CLOSED is not allowed
```

**A good bug report** contains: title, environment and version, steps, expected result, actual result, log or screenshot, and how often it happens.

---

## 6. Agile and Scrum

### 6.1 Values and Principles

**Agile** is a way of thinking. **Scrum** and **Kanban** are methods for it. The four values of the Agile Manifesto (2001), in short:

| More important | than |
|---|---|
| People and how they work together | Processes and tools |
| Working software | Complete documentation |
| Working with the customer | Negotiating contracts |
| Reacting to change | Following a plan |

The right side is **not** worthless. The left side is only worth more. "Agile means that we don't document anything" is wrong.

The twelve principles, summarised in six points:

1. Deliver usable software early and often.
2. Changes are welcome, even late.
3. Developers and business people work together daily.
4. Trust motivated people and speak directly with each other.
5. Pay attention to good technology, simplicity and a steady speed.
6. Look back regularly and improve.

### 6.2 Roles

```
             ┌───────────────────────────── Scrum Team (up to about 10 people) ───┐
 Customer ──►│  Product Owner          Developers              Scrum Master       │
 Management  │  WHAT and why           HOW and how much        HOW WE WORK        │
             └────────────────────────────────────────────────────────────────────┘
```

| Role | Responsible for | Does **not** do |
|---|---|---|
| **Product Owner** | Value of the product, order of the backlog | Distribute tasks to individuals |
| **Scrum Master** | The process works, obstacles disappear | Give orders; this is not a project manager |
| **Developers** | A finished, tested increment; the estimate | Decide on the order of the features alone |

Testers, designers and database people are also "Developers" in the Scrum Guide: everybody who works on the increment.

### 6.3 Artifacts

| Artifact | Content | Belongs to it (*commitment*) |
|---|---|---|
| **Product backlog** | Everything that could be done, in order | Product goal |
| **Sprint backlog** | The selection for this sprint + the plan | Sprint goal |
| **Increment** | The finished, usable result | Definition of Done |

### 6.4 Ceremonies

The sprint is the frame: 1 to 4 weeks, in practice usually two. The length stays the same.

```
 Mon                                                                   Fri (week 2)
 ┌──────────┬───────────────────────────────────────────────┬────────┬───────┐
 │ Planning │  Daily  Daily  Daily  …  (+ refinement)  Daily │ Review │ Retro │
 └──────────┴───────────────────────────────────────────────┴────────┴───────┘
```

| Event | Question | Who | Longest time for one month |
|---|---|---|---|
| **Sprint planning** | What do we achieve, and how? | Team | 8 h (2 weeks: about 4 h) |
| **Daily scrum** | Do we still reach the goal? | Developers | 15 min, always |
| **Sprint review** | What is finished, and what do the users say? | Team + customers | 4 h (2 weeks: about 2 h) |
| **Retrospective** | How do we work better? | Team | 3 h (2 weeks: about 1.5 h) |
| *Refinement* | Are the next stories clear and small enough? | Team | Not an official event, but usual |

**A good daily** is about the goal and not about a report to the boss:

| ❌ | ✅ |
|---|---|
| "Yesterday I worked on ticket 471. Today I'll go on." | "The signature works in the test. Today the callback. I'm missing access to the test system – who can help?" |
| Discussing a technical problem for ten minutes | "Let's talk about it afterwards, the two of us" |

**A good retrospective** ends with one or two concrete steps, with a name and a date:

| Topic | Weak result | Good result |
|---|---|---|
| Deployment failed because of a missing column | "We have to be more careful" | "From the next sprint on, every change of the schema is a migration script. `____` sets it up" |
| Reviews take three days | "Review faster" | "First thing in the morning: 30 minutes of reviews" |

### 6.5 User Stories

```
 As a    <role>
 I want  <function>
 so that <benefit>
```

> **As a** ward nurse, **I want** to find a patient by the beginning of the surname, **so that** I can open the chart quickly in an emergency.

A good story is **INVEST**:

| | Meaning | Test question |
|---|---|---|
| **I**ndependent | Independent of others | Can we do it first? |
| **N**egotiable | Open for discussion | Is only the goal fixed? |
| **V**aluable | Useful | Who would miss it? |
| **E**stimable | Can be estimated | Do we know enough? |
| **S**mall | Fits into a sprint | At most a few days? |
| **T**estable | Can be tested | How do we know that it is finished? |

**Acceptance criteria** say when it is correct. The form *given – when – then* can be turned directly into tests:

```
 GIVEN  the patients "Rao", "Raman" and "Mehta"
 WHEN   I search for "Ra"
 THEN   I see "Raman" and "Rao", in alphabetical order

 GIVEN  fewer than 2 characters
 WHEN   I search
 THEN   I see a hint, and no query is started
```

```java
static List<String> search(List<String> names, String text) {
    if (text.length() < 2) throw new IllegalArgumentException("please enter at least 2 characters");
    return names.stream().filter(n -> n.toLowerCase().startsWith(text.toLowerCase())).sorted().toList();
}
var names = List.of("Rao", "Raman", "Mehta");
System.out.println("criterion 1: " + search(names, "Ra").equals(List.of("Raman", "Rao")));
try {
    search(names, "R");
} catch (IllegalArgumentException e) { System.out.println("criterion 2: " + e.getMessage()); }
```
**Output**:
```
criterion 1: true
criterion 2: please enter at least 2 characters
```

**Epic → story → task**:

```
 Epic   Electronic signature
   ├── Story  Send a consent form for signature
   │     ├── Task  table for the status
   │     ├── Task  client for the provider
   │     └── Task  tests
   ├── Story  Show the status in the chart
   └── Story  Remind the patient after three days
```

**Splitting a story that is too large** – always so that each part is useful alone, and never by layers ("first the database, then the backend"):

| Way | Example |
|---|---|
| By steps | First send, then remind, then archive |
| By variants | First the consent form, later the discharge letter |
| By data | First one ward, then all |
| Simple before comfortable | First exact search, then with typing errors |

### 6.6 Story Points and Velocity

**Story points** measure the size of a task **in comparison** to others: amount of work, difficulty and uncertainty together. They are not hours.

Why the sequence 1, 2, 3, 5, 8, 13? The larger something is, the less exactly we can estimate it. Nobody knows whether it is a 12 or a 13.

**Planning poker**: everybody chooses a card secretly, and all of them are shown at the same time. The highest and the lowest explain their number, then a second round. The discussion is more valuable than the number.

```java
static String poker(int... cards) {
    int min = Arrays.stream(cards).min().getAsInt(), max = Arrays.stream(cards).max().getAsInt();
    var order = List.of(1, 2, 3, 5, 8, 13);
    int gap = order.indexOf(max) - order.indexOf(min);
    return Arrays.toString(cards) + " → " + (gap <= 1
            ? "take " + max : "talk: why " + min + ", why " + max + "?");
}
System.out.println(poker(3, 3, 5, 3));
System.out.println(poker(2, 3, 13, 3));
```
**Output**:
```
[3, 3, 5, 3] → take 5
[2, 3, 13, 3] → talk: why 2, why 13?
```

**Velocity** = finished points per sprint. A story that is 90 % finished counts **0**.

```java
int[] finished = {34, 42, 38, 22, 41, 39};                  // the fourth sprint: two people on holiday
int[] sorted = finished.clone(); Arrays.sort(sorted);
double average = Arrays.stream(finished).average().getAsDouble();
System.out.printf("average %.0f, worst %d, best %d%n", average, sorted[0], sorted[5]);

int backlog = 200;
System.out.println("sprints for " + backlog + " points: best case "
        + (int) Math.ceil(backlog / (double) sorted[5]) + ", average "
        + (int) Math.ceil(backlog / average) + ", worst case " + (int) Math.ceil(backlog / (double) sorted[0]));

var random = new Random(7); int runs = 10_000; var needed = new TreeMap<Integer, Integer>();
for (int r = 0; r < runs; r++) {                            // draw a random past sprint each time
    int rest = backlog, sprints = 0;
    while (rest > 0) { rest -= finished[random.nextInt(finished.length)]; sprints++; }
    needed.merge(sprints, 1, Integer::sum);
}
int sum = 0;
for (var e : needed.entrySet()) {
    sum += e.getValue();
    System.out.printf("finished after %d sprints: %.0f %%%n", e.getKey(), 100.0 * sum / runs);
}
```
**Output**:
```
average 36, worst 22, best 42
sprints for 200 points: best case 5, average 6, worst case 10
finished after 5 sprints: 8 %
finished after 6 sprints: 84 %
finished after 7 sprints: 100 %
finished after 8 sprints: 100 %
```

So the honest answer to "When will it be finished?" is a **probability** and not a date. This small simulation is called *Monte Carlo forecast*.

**What velocity is not:**

- no comparison between teams – every team has its own scale
- no measure for a person
- no target. If it becomes a target, the estimates grow and not the results

**Burndown chart**: how much work is left?

```java
int total = 40, days = 10;
int[] left = {40, 40, 37, 37, 32, 27, 27, 19, 11, 3, 0};
for (int d = 0; d <= days; d += 2) {
    int ideal = total - total * d / days;
    System.out.printf("day %2d  %-40s %2d (ideal %2d)%n", d, "█".repeat(left[d]), left[d], ideal);
}
```
**Output**:
```
day  0  ████████████████████████████████████████ 40 (ideal 40)
day  2  █████████████████████████████████████    37 (ideal 32)
day  4  ████████████████████████████████         32 (ideal 24)
day  6  ███████████████████████████              27 (ideal 16)
day  8  ███████████                              11 (ideal  8)
day 10                                            0 (ideal  0)
```

Until day 6, the team is behind the ideal line: 27 instead of 16. Typical reasons: stories are too large, or everything waits for the test. If the line falls only at the end, look at the size of the stories.

### 6.7 Definition of Done

| | Definition of Ready | Acceptance criteria | **Definition of Done** |
|---|---|---|---|
| Valid for | Before the start | **One** story | **All** stories |
| Question | Can we begin? | Does it do the right thing? | Is it really finished? |
| Example | Goal clear, estimated | "Search from 2 characters" | Tests green, reviewed, documented |

An example for a Definition of Done:

- [ ] Code reviewed by a second person
- [ ] Unit and integration tests written, pipeline green
- [ ] Acceptance criteria shown to the product owner
- [ ] Migration script for changes of the database
- [ ] API documentation updated
- [ ] Runs on the test system, no new critical warning

### 6.8 One Sprint, Day by Day

An invented example that you can compare with your own experience:

| Day | What happens | What you learn from it |
|---|---|---|
| 1 | Planning: goal "Consent forms can be signed". 5 stories, 27 points | The goal is a sentence and not a list |
| 2 | Daily: access to the test system of the provider is missing | An obstacle; the Scrum Master takes care of it |
| 3 | You finish the client with a simulated answer | You go on, although something is missing |
| 4 | The access is there. The real answer has another format | Uncertainty was right in the estimate |
| 5 | Refinement for the next sprint: "Reminder" is too large, split into three | Small stories |
| 6 | Production error in the search, half a day | It becomes visible on the board |
| 7 | The board shows four stories in review. The team stops new work and reviews | WIP limit |
| 8 | Test finds: the callback comes twice | Good test cases save a night |
| 9 | One story will not be finished. The product owner decides: the goal is more important, "PDF archive" goes out | Talk about it early |
| 10 | Review: a doctor asks for a list of open signatures. Retro: "ask for access rights before the sprint" | New backlog entry, one concrete measure |

**Result**: 22 of 27 points, the sprint goal was reached. This is a **good** sprint.

### 6.9 When Scrum Does Not Work

Interviewers like to ask for problems, because everybody can recite the theory:

| Sign | Cause | What you can do |
|---|---|---|
| The daily takes 40 minutes | Problems are solved there | "Afterwards, the two of us" |
| Everything is finished on the last day | Stories are too large, testing comes at the end | Split them, test from the first day |
| Half of the stories move on every time | Too much planned | Plan by velocity and not by wish |
| Nobody says anything in the retro | Fear, or nothing ever changes | One measure, and check it next time |
| New tasks every day | No protection for the sprint | Something comes in, something goes out |
| "Done" but not tested | No Definition of Done | Agree on it and make it visible |
| The product owner tells everybody what to do | Misunderstood role | Talk about it with the Scrum Master |
| Points increase, results do not | Velocity is used as a target | Look at finished functions |

### 6.10 Terms You May Be Asked About

| Term | Short explanation |
|---|---|
| **MVP** (*minimum viable product*) | The smallest version from which one can learn something |
| **Epic** | A large topic that is divided into stories |
| **Spike** | Limited time to find something out |
| **Timebox** | Fixed maximum duration |
| **Increment** | The usable result of a sprint |
| **Technical debt** | A shortcut today that costs time later |
| **Lead time** / **cycle time** | From the request / from the start of work until finished |
| **CI/CD** | Every change is built and tested automatically, and can be delivered |
| **DevOps** | Development and operation are one task of one team |
| **SAFe**, **LeSS**, Scrum of Scrums | Ways for several teams to work on one product |
| **Pair programming** | Two people, one task |
| **TDD** | First the test, then the code |
| **Shift left** | Test earlier |

### 6.11 "Explain Your Agile Process"

This question comes in almost every interview. The answer takes 90 seconds and follows **one story** through the sprint, instead of listing meetings:

> *(frame)* "We work with Scrum in sprints of `____` weeks. There are `____` of us, with a product owner and a tester.
>
> *(beginning)* In the refinement, the product owner introduces a story, and we ask questions until the criteria are clear. In the planning, we estimate with Fibonacci numbers and take as much as we managed in the last sprints.
>
> *(middle)* I take a story from the board, create a branch, and write code and tests. Then a colleague does the review, the pipeline runs, and the tester checks the criteria on the test system. In the daily, we talk about whether we reach the goal and who needs help.
>
> *(end)* In the review, we show the result to the users. In the retrospective, we decide on one improvement. One of them was `____` *(for example: migration scripts after a failed release)*, and it still helps us today."

**What usually follows:**

> **Interviewer**: And if the product owner changes the requirement in the middle of the sprint?
>
> **You**: Small clarifications are normal. If the size changes, we talk: what goes out instead? Otherwise it becomes a new story.
>
> **Interviewer**: Who decides that a story is finished?
>
> **You**: The Definition of Done and the criteria, and the product owner accepts it. Not the developer alone.
>
> **Interviewer**: Do you use a tool?
>
> **You**: Yes, `____` *(for example Jira)*. The board has the columns to do, in progress, review, test and done.
>
> **Interviewer**: What would you change about your process?
>
> **You**: `____`. For example: reviews often wait too long. I'd set a limit for this column.

**If your project does not really work in an agile way**, say so: "On paper it's Scrum. In practice, the date and content are often fixed. What we really use are the daily and short releases." That is more believable than a perfect textbook.

---

## 7. Kanban

Kanban has no sprints. Work **flows** over a board, and the most important rule is a limit for work that has been started: **WIP** (*work in progress*).

```
 To do          In progress (max 3)    Review (max 2)     Test (max 2)      Done
 ┌──────────┐   ┌──────────────┐       ┌──────────┐       ┌──────────┐      ┌──────────┐
 │ #21      │   │ #17  Asha    │       │ #14      │       │ #12      │      │ #09      │
 │ #22      │   │ #18  Ravi    │       │ #15 FULL │       │          │      │ #10      │
 │ #23      │   │ #19  Meera   │       │          │       │          │      │ #11      │
 └──────────┘   └──────────────┘       └──────────┘       └──────────┘      └──────────┘
                 Review is full: nobody starts something new, somebody reviews
```

**The four practices to remember**: make work visible, limit WIP, watch the flow, improve step by step.

**Why a limit makes you faster** – *Little's law*:

```
 average time per ticket = tickets in progress / tickets finished per day
```

```java
for (int wip : new int[]{4, 8, 16})
    System.out.printf("%2d tickets in progress, 2 finished per day → a ticket takes %.0f days%n", wip,
            wip / 2.0);

static String compare(int tasks, int daysEach, boolean parallel) {             // one person
    double sum = 0;
    // day on which task i is finished
    for (int i = 1; i <= tasks; i++) sum += parallel ? (tasks * daysEach - (tasks - i)) : i * daysEach;
    return "average day of completion: " + sum / tasks;
}
System.out.println("3 tasks of 4 days, one after the other: " + compare(3, 4, false));
System.out.println("3 tasks of 4 days, changing every day:  " + compare(3, 4, true));
```
**Output**:
```
 4 tickets in progress, 2 finished per day → a ticket takes 2 days
 8 tickets in progress, 2 finished per day → a ticket takes 4 days
16 tickets in progress, 2 finished per day → a ticket takes 8 days
3 tasks of 4 days, one after the other: average day of completion: 8.0
3 tasks of 4 days, changing every day:  average day of completion: 11.0
```

**A bottleneck** shows itself on the board without any analysis. Here, development finishes 3 tickets per day, and the test only 2:

```java
static void board(int limit) {
    int waiting = 0, done = 0, started = 0;
    var line = new StringJoiner(" ");
    for (int day = 1; day <= 10; day++) {
        int ready = Math.min(3, limit - waiting);  // with a limit, development stops when the column is full
        waiting += ready; started += ready;
        int tested = Math.min(2, waiting);
        waiting -= tested; done += tested;
        line.add("" + waiting);
    }
    System.out.println("limit " + (limit > 100 ? "none" : limit) + ": waiting for the test " + line
            + " | done " + done);
}
board(1000);
board(4);
```
**Output**:
```
limit none: waiting for the test 1 2 3 4 5 6 7 8 9 10 | done 20
limit 4: waiting for the test 1 2 2 2 2 2 2 2 2 2 | done 20
```

The same number of tickets is finished in both cases. Without a limit, the pile grows, and each ticket waits longer. With a limit, developers have time to **help with testing**, and that is the only thing that makes the whole faster.

The last task is finished on day 12 in both cases. But one after the other, two of the three are useful much earlier. And changing costs time that is not even counted here.

**Scrum or Kanban?**

| | Scrum | Kanban |
|---|---|---|
| Rhythm | Fixed sprints | Continuous |
| Roles | Product Owner, Scrum Master, Developers | None prescribed |
| Limit | By the sprint backlog | By WIP per column |
| Changes | Preferably not during the sprint | At any time, as soon as there is room |
| Measure | Velocity | Lead time, throughput |
| Fits | Product development | Support, operation, many small requests |

**Lead time**: from the request until it is finished. **Cycle time**: from the beginning of the work until it is finished. The customer feels the lead time.

*Scrumban* is a mixture: sprints and planning as in Scrum, but with WIP limits. Many teams work in this way without calling it that.

> [!TIP]
> **From Your Project**: Your story bank describes two-week sprints, estimating with Fibonacci numbers and a retrospective that led to migration scripts (Flyway). This is a complete answer to "Explain your Agile process", because it shows an **effect** and not only names of meetings. Adjust the details (length, team size, tools) to what it was really like: `____` people, `____` weeks, tool `____`.

---

## 8. Practice — Solved

### 8.1 The Phone Call With a Recruiter

Read the conversation aloud, preferably with a second person. Then answer in **your own words**.

> **Recruiter**: Hello, this is `____` from `____`. You applied as a Java developer. Do you have ten minutes?
>
> **You**: Hello, yes, gladly. One moment, I'll go to a quiet place. — Now I can hear you well.
>
> **Recruiter**: Would you introduce yourself briefly?
>
> **You**: I'm a Java backend developer with `____` years of experience. At Cognizant, I work on a hospital application with Spring Boot and SQL Server. Before that, I wrote stored procedures in two projects. I'm looking for a position in which I can design services myself.
>
> **Recruiter**: Do you have experience with microservices?
>
> **You**: In my present project, we have one application with clear modules. I know the concepts well: gateway, service discovery, circuit breaker and messages. I've built a small example with them, but I haven't operated them in production yet.
>
> **Recruiter**: Okay. What about Spring Security?
>
> **You**: Yes. Our API is protected with JWT, and I know roles and method security.
>
> **Recruiter**: What is your notice period?
>
> **You**: `____` days according to the contract.
>
> **Recruiter**: And your salary expectation?
>
> **You**: I'd like to understand the tasks better first. Which range have you planned?
>
> **Recruiter**: Between `____` and `____`.
>
> **You**: That fits what I have in mind. I'm interested.
>
> **Recruiter**: Good. Then the next step would be a technical conversation of 60 minutes. Does Thursday at 5 p.m. suit you?
>
> **You**: Yes, that suits me. What will it be about, and will I write code?
>
> **Recruiter**: Java, Spring, and one small coding task.
>
> **You**: Thank you. Could you send me the invitation with the name of the interviewer? Then I can prepare.

**What was good?**

| Moment | Why |
|---|---|
| Microservices | No lie: concepts yes, production no, own example yes |
| Salary | One friendly counter-question, and the range came |
| End | Date, topic and name of the interviewer clarified |

### 8.2 A Complete HR Interview

> **HR**: Welcome. Did you find us easily?
>
> **You**: Yes, thank you. The description was good.
>
> **HR**: Tell me something about yourself.
>
> **You**: *(two-minute version from section 2)* … Shall I tell you more about one of the projects?
>
> **HR**: Yes, about the hospital. What exactly is your part?
>
> **You**: There are `____` of us. I'm responsible for the backend of the admission: the interfaces for the frontend, the rules and the database access. When a nurse fills in the questions at admission, my code checks and stores them, and calculates the risk.
>
> **HR**: What was the most difficult situation there?
>
> **You**: A release that I hadn't prepared well enough. A column in the database was missing, and the admission didn't work for half an hour. I restored the old version, clarified it with the database colleagues, and told the team openly that it was my mistake. After that, we introduced scripts that change the database automatically. The problem hasn't occurred again since then.
>
> **HR**: How did your team react?
>
> **You**: Factually. Nobody was happy, but everybody appreciated that I said it immediately.
>
> **HR**: Why do you want to leave this company?
>
> **You**: I've learned a lot there. Now I'd like to work on one product for longer. In your advertisement, I liked that the team also operates its software.
>
> **HR**: What would your colleagues criticise about you?
>
> **You**: That I ask for help too late. I've made a rule for this: after an hour, I ask. It has become better.
>
> **HR**: What do you do if you disagree with your manager?
>
> **You**: I say it once, clearly and in private, with a reason and a suggestion. If the decision remains, I support it. The only exception would be something that is not allowed or endangers patients.
>
> **HR**: Good. Do you have any questions?
>
> **You**: Yes. What would be my first task? And how do new people get to know the subject here?
>
> **HR**: You would first work with `____` on the interfaces. There is a plan for the first four weeks.
>
> **You**: That sounds good. When may I expect an answer?
>
> **HR**: By the end of next week.
>
> **You**: Thank you for the conversation. I especially liked `____`.

**Analysis:**

| Question | Technique |
|---|---|
| "Your part?" | "I" sentences, explained without technical terms |
| "Most difficult situation?" | A real mistake, responsibility taken, a lasting improvement |
| "Colleagues' criticism?" | The same weakness as in 3.7. The answers must fit together |
| "Disagree with your manager?" | Say it once, in private, then support it, with a clear limit |
| Last question | A date, so that you know when you may ask |

### 8.3 The Salary Conversation

> **HR**: We would like to make you an offer: `____` per year.
>
> **You**: Thank you, I'm very pleased! How is this amount made up?
>
> **HR**: 85 % fixed, 10 % variable, and the rest is insurance and retirement saving.
>
> **You**: And how much of the variable part was paid in the last two years?
>
> **HR**: Between 70 and 100 %, depending on the results.
>
> **You**: Thank you for being open. I'd like to come to you. For the fixed part I had expected `____`. My reason: you were also looking for somebody for the slow reports, and I have done exactly this work.
>
> **HR**: That is above our range for this level.
>
> **You**: I understand. Where does the range end?
>
> **HR**: At `____`.
>
> **You**: If we meet there, I'll agree today.
>
> **HR**: I need to clarify that. We might reach `____`, a bit lower.
>
> **You**: Then I suggest: `____` now, and a review after six months with targets that we write down together. Is that possible?
>
> **HR**: I think so. I'll send you the new offer tomorrow.
>
> **You**: Thank you very much. I'll read the contract carefully and answer by Friday.

**Count**: five questions, one reason, one alternative, one date. No threat, and no apology.

### 8.4 Agile in the Manager Round

> **Manager**: How do you work at present? Scrum?
>
> **You**: Yes, with two-week sprints. Planning on Monday, a daily of 15 minutes, and at the end a review and a retrospective.
>
> **Manager**: What happens if a story isn't finished at the end of the sprint?
>
> **You**: It counts as not finished, with zero points, and goes back to the backlog. The product owner decides whether it comes into the next sprint. And we discuss why in the retrospective. Usually it was too large.
>
> **Manager**: What do you do if you're finished two days before the end?
>
> **You**: First I look at the board: does somebody need a review or help? Then a test that is missing. Only after that do I take something new, after talking to the team.
>
> **Manager**: The product owner wants to put an urgent task into the current sprint.
>
> **You**: Then we look at it together. How large is it, and what goes out instead? If it's a production error, we start immediately. But it must be visible that the sprint goal is in danger.
>
> **Manager**: Your estimate was 3 points, and it takes twice as long.
>
> **You**: I say it in the next daily and not on the last day. Then we decide: get help, split it, or leave something out. Afterwards I'd like to know what we didn't see during the estimate.
>
> **Manager**: What don't you like about Scrum?
>
> **You**: If the daily becomes a report to the boss. And if the points are used to compare people. Then everybody estimates higher, and the numbers are worth nothing.

### 8.5 A Difficult Interviewer

Some interviewers put you under pressure on purpose. Stay calm, answer the factual part, and do not become personal.

> **HR**: I've read your resume. To be honest: three projects in a few years. Can't you stay with anything?
>
> **You**: The changes were planned by the company. In each project, I stayed until my part was finished. I've been in the hospital project the longest.
>
> **HR**: Your knowledge sounds rather average to me.
>
> **You**: May I ask which point you mean? Then I can give you an example.
>
> **HR**: Well, microservices, for instance.
>
> **You**: That's fair. I know the concepts, and I've built a small example. I haven't operated them in production. What I bring from practice is the integration of external systems, with retries and duplicate messages. That is an important part of it.
>
> **HR**: Other applicants have that as well, and they are cheaper.
>
> **You**: That may be. I can only speak for myself. For which task do you need somebody most urgently? Then I'll tell you honestly how quickly I could help.
>
> **HR**: *(is silent and writes)*
>
> **You**: *(waits, too)*
>
> **HR**: All right. How would you behave if a customer spoke to you like that?
>
> **You**: Just as now: I'd ask what exactly the problem is. Usually there is a real worry behind it.

**The last question shows it**: it was a test. Even if it was not one, you have learned something about the company. You are allowed to say no as well.

### 8.6 Retrospective: From Complaint to Measure

**Task**: turn the four sentences into measures that can be checked in two weeks.

| Complaint | Question behind it | Measure |
|---|---|---|
| "The requirements are always unclear" | Which story, and what was missing? | No story without two acceptance criteria goes into the sprint |
| "The tests are unstable" | Which ones, and how often? | The three worst ones are repaired or removed by Friday; name: `____` |
| "We're interrupted all the time" | By whom, and with what? | One person per week takes all requests, the others work without interruption |
| "Nobody reads my reviews" | How long do they wait? | Maximum of 4 hours for the first reaction, measured on the board |

A measure has a **name**, a **date** and a **sign** by which you recognise success.

### 8.7 Severity and Priority

**Task**: classify them. Cover the last two columns.

| Bug | Severity | Priority |
|---|---|---|
| The dose is shown with a wrong decimal point | Critical | Immediately |
| The login fails for one user of 5,000 | Medium | High (this user cannot work) |
| The logo is blurred, and the presentation for the board is tomorrow | Low | High |
| Export crashes with more than 100,000 rows, the largest customer has 20,000 | High | Low |
| A button is two pixels too far to the left | Low | Low |

Severity is judged by testers and developers, priority by the product owner.

### 8.8 Improve These Answers

**Task**: what is wrong, and how would it be better?

**1. "Why should we hire you?" – "I'm hard-working, I learn quickly, and I would give 100 %."**

- *Problem*: everybody could say this. No connection to the position.
- *Better*: "You're looking for somebody for the interfaces to the laboratories. I've connected an external system, including the cases in which the other side doesn't answer. So I could take over a part of it after a short time."

**2. "Why did you leave the last project?" – "It was chaos. Nobody knew what they were doing."**

- *Problem*: speaks badly about others. The question remains: and what did **you** do about it?
- *Better*: "The requirements changed often. I suggested short meetings with the department twice a week, and that helped. Now I'd like to work in a team in which this is already normal."

**3. "Do you know Docker?" – "Yes, of course." (In reality, only read about it.)**

- *Problem*: the next question is "How do you make an image smaller?"
- *Better*: "I know the basics: I've written a Dockerfile and started an application with Compose, but only on my own computer. We don't use it in the project."

**4. "Tell me about a mistake." – "I can't think of any."**

- *Problem*: either not honest or not aware of it.
- *Better*: the story about the missing column (Day 24, STAR).

**5. "Where do you see yourself in five years?" – "In management, with 20 people."**

- *Problem*: not wrong in itself, but it does not fit a developer position without a reason.
- *Better*: "First I'd like to become really good technically. I enjoy helping new colleagues, so later I could imagine leading a small team."

**6. "Can you work at weekends?" – "No." (or: "Always!")**

- *Problem*: both close the conversation.
- *Better*: "For a release or an emergency, yes, I've done that before. If it's regular, I'd like to know how it is planned and compensated."

### 8.9 One Project, Three Listeners

**Task**: explain the slow patient search to three people.

> **HR (20 seconds)**: "Doctors had to wait eight seconds to find a patient. I found the reason, and since then it takes less than half a second."
>
> **Manager (40 seconds)**: "The search was slow, because the database read the complete table each time. The first idea was a larger server. I showed with an analysis that the query was the problem. We changed the query and the index, without any extra cost, and wrote down rules for the team."
>
> **Developer (60 seconds)**: "The query had `LOWER(name)` and a `LIKE` with a leading percent sign, so there was a table scan over half a million rows. We needed only 5 of more than 30 columns. We changed the search to a full-text index, created a suitable index for the status, and added pagination. I compared the execution plans before and after it."

The content is the same. What changes is what the listener needs: **benefit**, **decision** or **technique**.

### 8.10 Write a User Story

**Task**: "We need reminders for appointments." Make a story out of it, with criteria and questions.

> **As a** patient, **I want** to get a message one day before my appointment, **so that** I don't forget it.

```
 GIVEN  an appointment tomorrow at 10:00 and a stored mobile number
 WHEN   the reminder job runs at 09:00
 THEN   exactly one SMS is sent, with date, time and place

 GIVEN  the appointment was cancelled
 THEN   no message is sent

 GIVEN  the job is started a second time
 THEN   nobody gets a second message
```

**Questions to the product owner**: which channel? What about patients without a mobile number? Which languages? May the name of the department be in it (privacy!)? Who sees that a message could not be delivered?

**Splitting it**: first SMS for one department → then all departments → then e-mail → then "confirm or cancel by reply".

```java
record Appointment(int id, LocalDateTime at, boolean cancelled, String mobile) {}
class ReminderJob {
    private final Set<Integer> done = new HashSet<>();  // in the real world: a column or table with a unique key
    List<String> run(LocalDate today, List<Appointment> all) {
        return all.stream()
                .filter(a -> a.at().toLocalDate().equals(today.plusDays(1)))
                .filter(a -> !a.cancelled() && a.mobile() != null)
                .filter(a -> done.add(a.id()))
                .map(a -> "SMS for appointment " + a.id() + " at " + a.at().toLocalTime())
                .toList();
    }
}
var day = LocalDate.of(2000, 1, 3);
var list = List.of(new Appointment(1, day.plusDays(1).atTime(10, 0), false, "x"),
        new Appointment(2, day.plusDays(1).atTime(11, 0), true, "x"),
        new Appointment(3, day.plusDays(2).atTime(9, 0), false, "x"),
                new Appointment(4, day.plusDays(1).atTime(12, 0), false, null));
var job = new ReminderJob();
System.out.println("first run:  " + job.run(day, list));
System.out.println("second run: " + job.run(day, list));
```
**Output**:
```
first run:  [SMS for appointment 1 at 10:00]
second run: []
```

Each criterion became one line of code. This is exactly what good criteria are for.

### 8.11 Plan a Sprint

**Task**: the last three sprints had 34, 38 and 30 points. In the next sprint, one of five developers is on holiday. The backlog in its order: A 13, B 8, C 5, D 8, E 3, F 5. What do you plan?

```java
double velocity = IntStream.of(34, 38, 30).average().getAsDouble();
int capacity = (int) (velocity * 4 / 5);
var backlog = new LinkedHashMap<String, Integer>();
backlog.put("A", 13);
backlog.put("B", 8);
backlog.put("C", 5);
backlog.put("D", 8);
backlog.put("E", 3);
backlog.put("F", 5);
int sum = 0; var plan = new ArrayList<String>();
for (var e : backlog.entrySet()) if (sum + e.getValue() <= capacity) {
    plan.add(e.getKey());
    sum += e.getValue();
}
System.out.println("capacity " + capacity + " → " + plan + " with " + sum + " points");
```
**Output**:
```
capacity 27 → [A, B, C] with 26 points
```

A, B and C fill 26 points exactly to the possible 27. Nothing else fits, and that is fine: a small reserve is no waste. If D is more important for the sprint goal than C, talk to the product owner. The order is the product owner's decision, and the amount is the team's decision.

### 8.12 Compare Two Offers

**Task**: offer A pays 12 % more than offer B, but it is in a more expensive city. Calculate with your own numbers what remains. Invented example per month:

```java
record Month(String name, int net, int rent, int living, int travel) {
    int left() { return net - rent - living - travel; }
}
var a = new Month("A, large city", 84_000, 28_000, 22_000, 6_000);
var b = new Month("B, smaller city", 75_000, 15_000, 18_000, 2_500);
for (var m : List.of(a, b)) System.out.printf("%-16s net %,d, remaining %,d%n", m.name(), m.net(), m.left());
```
**Output**:
```
A, large city    net 84,000, remaining 28,000
B, smaller city  net 75,000, remaining 39,500
```

More salary does not always mean more money at the end of the month. But consider the other side as well: what will the position be worth in three years?

### 8.13 The Same Answer for Two Companies

"Why do you want to join us?" – once for a hospital software company, once for an online shop:

| | Hospital software | Online shop |
|---|---|---|
| Product | "I know how wards work, and I'd like to go on improving this" | "Millions of people notice immediately if something is slow" |
| Technology | "Interfaces between systems are my topic" | "High load, caching and messages: I'd like to use this in practice" |
| Contribution | "I need no introduction to the subject" | "Slow queries, and careful work with data" |
| Question | "How do you deal with data protection?" | "What does the day of a big sale look like for the team?" |

If your answer fits **both** companies without a change, it is not good enough yet.

### 8.14 Rate the Answer

**Task**: give points: 1 = weak, 2 = okay, 3 = good. Cover the right-hand columns.

| Question | Answer | Points | Reason |
|---|---|---|---|
| Strength? | "Problem solving" | 1 | One word, no proof |
| Strength? | "I find causes. Example: the search, from 8 s to 0.3 s" | 3 | Statement and proof |
| Weakness? | "I work too much" | 1 | A hidden compliment |
| Weakness? | "Presentations. I now do the demo in the review" | 3 | Real, with a measure |
| Notice period? | "60 days, but we can talk about everything" | 2 | What does that mean exactly? |
| Relocation? | "Yes" (thinks: never) | 1 | Will become a problem later |
| Conflict? | "We compared both ways and took the one that could be tested" | 3 | Factual, with a result |
| Questions? | "No, everything is clear" | 1 | Looks uninterested |
| Salary? | "`____` to `____`, depending on the package" | 3 | A clear range |
| Why us? | "I heard good things about you" | 1 | What things? From whom? |

### 8.15 Refinement: Ask the Right Questions

**Task**: the product owner says: "The nurses want to print the assessments." Which questions do you ask before you estimate?

> **Product Owner**: The nurses want to print the assessments. That's a small thing, isn't it?
>
> **You**: Maybe. What do they do with the paper?
>
> **Product Owner**: They take it along when a patient moves to another ward.
>
> **You**: Can the other ward see the assessment on the screen?
>
> **Product Owner**: Hm. Actually yes. But they don't know where.
>
> **You**: Then perhaps a clearly visible link in the chart would be enough? Or do they need it when the network is down as well?
>
> **Product Owner**: Good point. I'll ask. If they need the paper, what else do you have to know?
>
> **You**: Which data may be on it, and who is allowed to print it. Whether it must look like the present form. And whether the printing has to be recorded.
>
> **Product Owner**: And how many points is it?
>
> **You**: The link: 2. The PDF with rights and recording: probably 8. That's why the question about the paper is worth it.

**What happened here?** The wish ("print") was a **solution**. You asked about the **problem** ("the other ward cannot find it"). In this way, 8 points sometimes become 2.

### 8.16 Improve the Daily

**Task**: rewrite the messages, at most 20 seconds each.

| Before | After |
|---|---|
| "I worked on the ticket yesterday, and I'm still at it." | "The table and the API are ready. Today the error cases. I'll finish tomorrow." |
| "I have a problem with the test. So I tried this, and then the log said …" | "I'm stuck with the test data. Who knows the admission module? I need 15 minutes afterwards." |
| "Nothing new from me." | "I've been waiting for access since Monday. Without it, the signature will not be finished in this sprint." |
| "I fixed twelve small things." | "The search errors are done. Next I'll take over the review for `____`, so that the story can be closed." |

### 8.17 The First 90 Days

**Question**: "What would you do in your first three months with us?"

> "In the first **30 days**, I'd listen and learn: get the project running, read the most important modules, talk to everybody in the team once, and solve small tickets. I write down what I had to ask, so that the next person finds it more easily.
>
> By day **60**, I'd like to finish normal stories alone and take part in reviews. By then I'd know the most frequent errors in operation.
>
> By day **90**, I'd like to take over a small area, and suggest **one** improvement that I've discussed with the team. Does that fit what you expect?"

**Why this is a good answer**: first learn, then change. Anyone who wants to rebuild everything in the first week worries the team.

### 8.18 Is the Change Worth It?

**Task**: compare "stay and wait for the annual increase" with "change now, with a joining bonus". The numbers are invented:

```java
static double total(double fixed, double yearlyRaise, int years, double once) {
    double sum = once;
    for (int y = 0; y < years; y++) { sum += fixed; fixed *= 1 + yearlyRaise; }
    return sum;
}
for (int years : new int[]{1, 3, 5})
    System.out.printf("%d year(s): stay %,.0f | change %,.0f%n", years, total(700_000, 0.08, years, 0),
            total(900_000, 0.06, years, 50_000));

double needed = 900_000 / 700_000.0 - 1;
System.out.printf("the change is an increase of %.0f %%; with 8 %% per year it takes %.1f years to get there%n", needed * 100, Math.log(1 + needed) / Math.log(1.08));
```
**Output**:
```
1 year(s): stay 700,000 | change 950,000
3 year(s): stay 2,272,480 | change 2,915,240
5 year(s): stay 4,106,621 | change 5,123,384
the change is an increase of 29 %; with 8 % per year it takes 3.3 years to get there
```

The calculation shows only the money. Not in it: what you learn, how safe the position is, the way to work, the colleagues. Write these four down as well before you decide.

### 8.19 The Background Check

After the offer, many companies let an external company check the statements. Usually checked: employers with dates, position, certificates, sometimes the last salary, sometimes two references.

| Situation | What to do |
|---|---|
| The date in the résumé is wrong by one month | Correct it yourself, **before** they find it |
| A former company no longer exists | Have the contract, payslips or tax documents ready |
| References are requested | Ask the people beforehand and tell them what it is about |
| The present employer must not know anything | Say clearly: "Please contact them only after I have resigned" |
| Certificates are missing | Order them early, it can take weeks |

### 8.20 From the Advertisement to the Preparation

**Task**: analyse this invented advertisement and prepare for it.

```
 Java Backend Developer (3–6 years)

 You develop services for our laboratory platform, which 300 clinics use every day.

 • Java 17, Spring Boot, REST
 • Experience with relational databases and query optimisation
 • Integration of external systems
 • Kafka is a plus
 • You work in a Scrum team and take responsibility for your services in operation
```

**Step 1: mark and compare.**

| Requirement | My proof | Gap? |
|---|---|---|
| Java 17, Spring Boot, REST | Backend for admission and assessments | Which Java version do I use? `____` Know the new features (Day 10) |
| Query optimisation | Search 8 s → 0.3 s, report 45 s → 2 s | No |
| External systems | Electronic signature | No |
| Kafka | Only an own example | Yes: repeat Day 18, say it honestly |
| Responsibility in operation | `____` | Which example do I have? |

**Step 2: read between the lines.**

| They write | It could mean | My question |
|---|---|---|
| "in operation" | On-call duty | "How is on-call duty organised?" |
| "300 clinics" | Many different customers | "Does each clinic have its own version?" |
| "is a plus" | They use it already, or plan to | "Where do you use Kafka at the moment?" |

**Step 3: my three sentences for "Why should we hire you?"**

> "You connect laboratories with clinics. I've worked on the clinic side: admission, assessments, and connecting an external service. You need somebody for slow queries, and I've solved two such cases measurably. I only know Kafka from my own example. I'd like to learn it in practice with you."

**Step 4: expect their technical questions.** Laboratory platform + external systems → "What do you do if a message arrives twice?" (Day 18) Many clinics → "How do you separate the data of the customers?" (Day 22)

This takes 30 minutes. It is worth more than another hundred general questions.

### 8.21 The Evening Before

- [ ] Read the advertisement again, three requirements with proof
- [ ] Three facts about the company, five questions
- [ ] Two-minute introduction spoken aloud **once** (not ten times)
- [ ] Clothes, route or link, documents
- [ ] Three numbers for the salary
- [ ] The names of the people in the conversation
- [ ] Go to bed on time. An awake head beats another two hours of learning

**Pack for an interview in the office:**

- [ ] Two printed copies of the résumé
- [ ] Notebook with questions, a pen that works
- [ ] Identity card, if you need it at the entrance
- [ ] The phone number of the contact person
- [ ] Water, and something small to eat for afterwards

**Directly after the conversation, five minutes:**

1. Which questions came? `____`
2. Where did I hesitate? `____`
3. What have I learned about the company? `____`
4. Do I still want it? `____`

---

## 9. Common Mistakes

### Mistake 1: A Learned Text

It sounds like reading aloud, and a question in between throws you off. ✅ Key words, and different words each time.

### Mistake 2: Speaking Badly About the Old Company

The listener thinks: that is how they will speak about us one day. ✅ Say what you are looking for.

### Mistake 3: Claiming What Is Not True

Invented experience is discovered with the second question, and a wrong date in the background check. ✅ "I know the concept, but I haven't used it in production yet."

### Mistake 4: "We" in Every Sentence

Nobody knows what you did. ✅ "We" for the team, "I" for your part.

### Mistake 5: Answers of Five Minutes

✅ 60 to 90 seconds, then ask: "Shall I go into more detail?"

### Mistake 6: Saying a Number Too Early and Without Preparation

A number on the phone "from the stomach" stays in the file. ✅ Know your three numbers **before** the first call.

### Mistake 7: Only Comparing the CTC

```java
int ctcA = 1_200_000, fixedA = 1_040_000, ctcB = 1_300_000, fixedB = 900_000;
System.out.println("B has " + (ctcB - ctcA) + " more CTC, but " + (fixedA - fixedB) / 12
        + " less fixed salary per month");
```
**Output**:
```
B has 100000 more CTC, but 11666 less fixed salary per month
```

✅ Compare the fixed part, and ask how often the variable part is really paid.

### Mistake 8: Resigning Without a Written Offer

✅ First the signed contract, then the resignation.

### Mistake 9: Reciting Scrum Terms

"Planning, daily, review, retro" is the list. ✅ Tell what your team really did, and one thing that became better because of it.

### Mistake 10: No Questions at the End

✅ Always bring five questions with you.

---

## 10. Interview Questions & Answers

The answers are patterns. Replace everything that is not true for you.

### Category A: About You (12 Questions)

---

**Q1 🟢: Tell me about yourself.**

**Answer**: Present, past, future: "I'm a Java backend developer with `____` years at Cognizant. My main project is a hospital application with Spring Boot, before that I wrote a lot of SQL in two projects. I like finding out why something is slow or fails. Now I'm looking for a position with more responsibility for the design." About two minutes, then stop.

---

**Q2 🟢: What does your normal working day look like?**

**Answer**: "At half past nine is the daily. Then I usually work on my ticket until noon and do reviews after lunch. Two or three times a week, there is a discussion about requirements. If something happens in production, that comes first."

---

**Q3 🟢: How would your colleagues describe you?**

**Answer**: "Calm and thorough. They come to me when a query is slow. And they would say that I sometimes ask one question too many before I start." A small honest point makes the rest believable.

---

**Q4 🟡: What was your most important lesson in your career so far?**

**Answer**: "That most mistakes happen between people and not in the code. Since a failed release, I've written down who needs to know what before a change. It takes five minutes and has saved us a lot."

---

**Q5 🟡: What would you do in your first 90 days with us?**

**Answer**: "In the first month, learn: get the project running, get to know the people, solve small tickets. In the second, finish normal stories alone. In the third, take over a small area and suggest one improvement. I'd ask you after four weeks whether I'm on the right track."

---

**Q6 🟡: What do you expect from your next manager?**

**Answer**: "Clear goals, and trust in how I reach them. And honest feedback, preferably immediately and not once a year. In return, I say early when something doesn't work." Do not describe the opposite of your present manager.

---

**Q7 🟡: Why did you become a developer?**

**Answer**: A short true story: `____`. For example: "I wanted to know how `____` works, and I built a small program. What I still like today: I build something, and it helps somebody." Not: "Because the job market is good."

---

**Q8 🟡: What do you do to stay up to date?**

**Answer**: "I choose one topic per month and build something small with it. The last one was `____`. I also read release notes, for example for new Java versions, and look at how colleagues solve things in reviews."

---

**Q9 🟡: What would you improve in your present project if you could decide alone?**

**Answer**: "More automatic tests for the interfaces. The unit tests are good, but we still test the connections by hand. I suggested it, and we have started with the most important one." Critical but constructive, and with your own contribution.

---

**Q10 🟡: Which line in your resume are you most proud of?**

**Answer**: Choose the line that fits the position and tell the story behind it in 60 seconds: problem, my part, number. "The one with the report: from 45 seconds to two. Everybody had got used to waiting. I wanted to know why it took so long, and I found the reason in the execution plan."

---

**Q11 🔴: You have only worked in one company. Isn't that one-sided?**

**Answer**: "It was one company, but three projects with different subjects, teams and technologies. I had to start again each time. But it's true that I want to know another way of working now, and that is one reason for the change."

---

**Q12 🔴: Is there anything that is not in your resume but that we should know?**

**Answer**: Use it for one additional positive point: "I created a guide for new colleagues, and it's still being used." If there is something that will come out anyway, such as a booked holiday or a gap, this is the right moment.

### Category B: Difficult Questions (10 Questions)

---

**Q13 🟡: Why do you have a gap in your resume?**

**Answer**: Short, true, without justification: "From `____` to `____`, I `____` *(family, illness, course, looking for a job)*. During this time I also `____`. Now I'm fully available." You do not need to name an illness.

---

**Q14 🟡: What do you do if you don't understand a task?**

**Answer**: "I first try to say it in my own words and write down what I assume. Then I ask specifically: do you mean A or B? That is quicker for the other person than 'I don't understand it.'"

---

**Q15 🟡: What do you do if a colleague doesn't do their part?**

**Answer**: "I talk to them in private and ask first. Often there is a reason I don't know. I offer help and we agree on something concrete. Only if nothing changes and the goal is in danger do I talk to the lead, and I say this to the colleague before."

---

**Q16 🟡: Two people give you urgent tasks at the same time. What do you do?**

**Answer**: "I ask both of them until when they need it, and what happens if it comes later. Usually the order is clear then. If not, I bring the two together or ask the lead. I don't decide secretly and disappoint somebody."

---

**Q17 🟡: How do you deal with criticism?**

**Answer**: "At the first moment, nobody is happy about it. I ask for an example so that I understand it. A colleague told me that my reviews sounded strict. Since then I've written the reason to each comment, and what I like."

---

**Q18 🔴: You are overqualified or underqualified. What do you say?**

**Answer**: Underqualified: "I'm missing `____`, that's true. I have `____`, which is close to it, and I learned `____` in `____` weeks." Overqualified: "I chose the position because of the task. I'd like to `____`, and I can do that here."

---

**Q19 🔴: What do you do if your manager asks for something you think is wrong?**

**Answer**: "I explain my concern once, with the risk and an alternative. If the decision remains, I do it and support it. Something illegal or dangerous for patients, I would refuse, and I'd say so openly."

---

**Q20 🔴: Do you have other interviews at the moment?**

**Answer**: "Yes, I'm in talks with two other companies, one of them is further along. Your position is particularly interesting for me because of `____`." You need not name the companies. If there are none: "At the moment I'm concentrating on a few positions that really fit."

---

**Q21 🔴: What will you do if we reject you?**

**Answer**: "I'd be disappointed and would ask what was missing. Then I'd work on it. I like the product, so I might apply again in a year."

---

**Q22 🔴: Sell me this pen.**

**Answer**: It is not about the pen but about questions: "When did you last write something by hand? What bothered you?" Then name exactly **this** benefit. It shows that you ask about the need before you offer a solution, and developers need this, too.

### Category C: Company, Change and Salary (10 Questions)

---

**Q23 🟢: Why do you want to change?**

**Answer**: "I've learned a lot. Now I'd like to `____`. This is hardly possible in my project, because `____`. Your position offers exactly this." About the future, without criticism.

---

**Q24 🟢: What do you know about our company?**

**Answer**: What it does, for whom, and one current fact, then a question. "You develop `____` for `____`, and recently you `____`. How does that change the work of your team?"

---

**Q25 🟢: What is the difference between CTC, gross and net salary?**

**Answer**: CTC is everything I cost the company, including retirement contributions, insurance and variable parts. Gross is my salary before deductions. Net is what arrives in my account after tax and contributions.

---

**Q26 🟡: What is your salary expectation?**

**Answer**: "According to my research and with my experience, `____` to `____` fixed. The complete package is important to me. Does this fit into your range?"

---

**Q27 🟡: Why do you ask for so much more than you earn now?**

**Answer**: "My present salary comes from the time when I started. Since then I've taken over `____`. I looked at what this role is worth on the market, and my number is based on that."

---

**Q28 🟡: How do you react to an offer that is too low?**

**Answer**: Thank them, show interest, give a reason and a number, then be silent. If the salary cannot be changed, ask for alternatives: joining bonus, earlier review, working from home, training.

---

**Q29 🔴: Would you accept if we matched your present salary?**

**Answer**: "For the change, I'd like to improve, because I also give up security. I'm flexible about how: `____` fixed, or a bit less and a fixed review after six months." If the answer is no, say it politely now and not after three more rounds.

---

**Q30 🔴: Your present employer makes a counter-offer. What do you do?**

**Answer**: "I would say thank you and go on. My reason is `____`, and money doesn't change it. And if I've given my word, I keep it."

---

**Q31 🟡: What do you check before you sign a contract?**

**Answer**: Fixed and variable salary, title, place, probation and notice period, conditions for paying back a bonus, a training bond, on-call duty and rules for side jobs. Everything that was agreed orally must be in it. I only resign after both sides have signed.

---

**Q32 🟡: When can you start?**

**Answer**: "My notice period is `____`. So the earliest date is `____`. I'll ask whether it can be shortened, but I'd like to hand over my work properly."

### Category D: SDLC and Agile (12 Questions)

---

**Q33 🟢: What is the SDLC?**

**Answer**: The path of software from the requirements over design, implementation, test and release to maintenance. Every model has these phases, but they differ in the order and in how often they are repeated.

---

**Q34 🟢: What is the difference between waterfall and agile?**

**Answer**: In waterfall, each phase is finished before the next one, and the customer sees the result at the end. Agile teams deliver small, usable parts every few weeks and adjust the plan. Waterfall fits fixed requirements, agile fits changing ones.

---

**Q35 🟡: When would you choose the V-model?**

**Answer**: If evidence for each requirement is prescribed, for example with medical devices. Each design level has its own test level. The price is that changes become expensive.

---

**Q36 🟡: What is the difference between iterative and incremental?**

**Answer**: Incremental means adding finished parts one after the other. Iterative means improving the same part several times. Scrum does both: each sprint brings something new and improves what exists.

---

**Q37 🟢: What is the difference between severity and priority?**

**Answer**: Severity describes the technical damage, priority how quickly it must be fixed. A wrong company name on the home page has low severity but high priority. A crash in a report that runs once a year is the other way round.

---

**Q38 🟡: What is UAT, and how is it different from a system test?**

**Answer**: In the system test, QA checks whether the application meets the specification. In the user acceptance test, the department checks whether it helps them in their work. Something can meet the specification and still be useless.

---

**Q39 🟡: How do you handle an urgent error in production?**

**Answer**: First limit the damage, often by going back to the old version. Then reproduce the error, write a test, fix it on a hotfix branch, have it reviewed and release it. After that, bring it back into the main branch and discuss the cause without looking for somebody to blame.

---

**Q40 🟢: What is the difference between agile and Scrum?**

**Answer**: Agile is an attitude with values and principles. Scrum is a concrete framework for it with roles, events and artifacts. Kanban is another one.

---

**Q41 🟢: Explain the roles in Scrum.**

**Answer**: The product owner decides what is most valuable and orders the backlog. The developers decide how and how much, and build the increment. The Scrum Master makes sure that the process works and removes obstacles.

---

**Q42 🟢: Which ceremonies are there in Scrum?**

**Answer**: Sprint planning at the beginning, a daily of 15 minutes, the review with the users and the retrospective at the end. The sprint is the frame. Many teams also have a refinement.

---

**Q43 🟡: What is the difference between a sprint review and a retrospective?**

**Answer**: The review is about the **product**: we show what is finished and get feedback from users. The retrospective is about **how we work**: only the team, with one or two concrete improvements as the result.

---

**Q44 🟡: When do you choose Kanban instead of Scrum?**

**Answer**: If work arrives unpredictably, for example in support. There, a fixed sprint makes little sense. Kanban limits the number of tasks in progress and measures how long a task takes.

### Category E: Agile in Practice (10 Questions)

---

**Q45 🟢: What makes a good user story?**

**Answer**: It names role, wish and benefit, is small enough for a sprint, and has criteria that can be tested. INVEST helps as a checklist: independent, negotiable, valuable, estimable, small, testable.

---

**Q46 🟡: What is the difference between acceptance criteria and the Definition of Done?**

**Answer**: Acceptance criteria belong to **one** story and say what it must do. The Definition of Done is valid for **all** stories, for example reviewed, tested and documented. A story is finished only if both are fulfilled.

---

**Q47 🟡: What are story points? Why not hours?**

**Answer**: A relative measure of size: amount, difficulty and uncertainty. People compare better than they estimate absolutely. Hours depend on the person, points on the task.

---

**Q48 🟡: What is velocity, and what is it used for?**

**Answer**: The number of finished points per sprint, as an average over several sprints. It helps the team to plan how much fits. It is not suitable for comparing teams or people.

---

**Q49 🔴: Velocity falls for three sprints. What do you do?**

**Answer**: First look for the cause: holidays, more production errors, larger stories, technical debt, waiting times? I would look at where tickets get stuck on the board and take the topic to the retrospective. "Work faster" is not a measure.

---

**Q50 🟡: What do you do with technical debt in Scrum?**

**Answer**: Make it visible as an entry in the backlog, with its effect: "each change here takes two days longer". Then the product owner can decide. Small things are cleaned up together with a story that touches the same place.

---

**Q51 🟡: What did you change because of a retrospective?**

**Answer**: One true example with an effect: "After a failed release, we introduced migration scripts. Since then, the database and the application have always fitted together." Or: "`____`". Without an example, the answer sounds as if the retro was only a formality.

---

**Q52 🔴: The product owner is never available. What are the consequences, and what do you do?**

**Answer**: The team guesses, builds the wrong thing and notices it in the review. I would suggest a fixed appointment of 30 minutes twice a week, collect questions, and write down assumptions. If this does not help, it is an obstacle for the Scrum Master.

---

**Q53 🟡: What does a WIP limit do?**

**Answer**: It limits how many tasks may be in a column at the same time. If the review is full, nobody starts something new but helps with the review. So the individual ticket is finished faster, and bottlenecks become visible.

---

**Q54 🔴: How do you estimate something you have never done before?**

**Answer**: With a *spike*: a limited time, for example one day, to find out how it works. The result is knowledge and not finished code. After that, the team estimates the real story.

### Category F: Predict the Output (10 Questions)

Five times a number, five times a reaction.

---

**Q55 🟡: Predict the output — what is left of an increase:**
```java
int fixedOld = 700_000, variableOld = 0, fixedNew = 780_000, variableNew = 200_000;
System.out.printf("CTC +%.0f %%, fixed +%.0f %%%n", 100.0 * (fixedNew + variableNew) / fixedOld - 100,
        100.0 * fixedNew / fixedOld - 100);
```
**Answer**:
```
CTC +40 %, fixed +11 %
```

"40 % more" was offered. Guaranteed are 11 %.

---

**Q56 🟡: Predict the output — velocity with an unfinished story:**
```java
record Story(int points, int percentDone) {}
var sprint = List.of(new Story(8, 100), new Story(5, 100), new Story(13, 90), new Story(3, 100));
System.out.println(sprint.stream().filter(s -> s.percentDone() == 100).mapToInt(Story::points).sum());
```
**Answer**:
```
16
```

90 % finished counts as 0. A story with 13 points should have been split.

---

**Q57 🔴: Predict the output — two increases one after the other:**
```java
double s = 100;
s *= 1.30; s *= 1.10;
System.out.printf("%.0f, and after -10 %% and +10 %%: %.0f%n", s, 100 * 0.9 * 1.1);
```
**Answer**:
```
143, and after -10 % and +10 %: 99
```

Percentages are multiplied and not added. 30 % and then 10 % are 43 % together. Down 10 % and up 10 % is less than before.

---

**Q58 🔴: Predict the output — Little's law:**
```java
int inProgress = 12; double finishedPerDay = 1.5;
System.out.println(inProgress / finishedPerDay + " days, with a limit of 6: " + 6 / finishedPerDay + " days");
```
**Answer**:
```
8.0 days, with a limit of 6: 4.0 days
```

Half as many started tickets, half the waiting time, with the same number of people.

---

**Q59 🟡: Predict the output — number of conversations in a team:**
```java
for (int n : new int[]{3, 6, 12}) System.out.print(n * (n - 1) / 2 + " ");
System.out.println();
```
**Answer**:
```
3 15 66 
```

Twice the people means about four times the connections. This is why Scrum teams are small.

---

**Q60 🟢: Predict the next question: you say "I only have a little experience with Kafka."**

**Answer**: "What exactly have you done with it?" or "Do you think you can learn it?" So add the answer immediately: "I've built an example with a producer and two consumers, and I know partitions and groups. I'd need a few weeks for productive use."

---

**Q61 🟡: Predict the reaction: you name your present salary, and it is far below their range.**

**Answer**: Many companies will orient themselves by it and offer less than planned. So name the value of the **new** role in the same sentence. "At present `____`. For this role, I'm thinking of `____` to `____`, because `____`."

---

**Q62 🟡: Predict the next question: "The project was stressful, and we often worked at night."**

**Answer**: "Why was that? What did you do about it?" The interviewer hears poor planning. Say it differently: "Before the release we had two intense weeks. After that, we planned smaller releases, and it became calmer."

---

**Q63 🔴: Predict the reaction: after your salary number, the other side is silent for ten seconds.**

**Answer**: Most people become nervous and lower their number themselves. The silence usually only means that somebody is writing or thinking. Wait. If it takes very long, ask: "How does that fit your range?"

---

**Q64 🔴: Predict the next question: you say "My greatest achievement was that our team finished the project."**

**Answer**: "And what was **your** part?" The answer should already have contained it. Prepare two sentences that begin with "I", and one number.

---

> [!TIP]
> **Day 23 Completion Checklist** ✅
> - [ ] Filled in the fact sheet on a private copy
> - [ ] Recorded the two-minute introduction and listened to it
> - [ ] Have the versions for 30 seconds and 5 minutes as well
> - [ ] Have my own key words for all 19 questions
> - [ ] Can say in two sentences why I am leaving, without criticism
> - [ ] Have two strengths with proof and two weaknesses with a measure
> - [ ] Found three facts about a company in 20 minutes
> - [ ] Have five questions for the end
> - [ ] Know the usual salary range from at least two sources
> - [ ] Wrote down minimum, target and opening
> - [ ] Can explain CTC, fixed, variable and net
> - [ ] Practised the salary conversation aloud
> - [ ] Know what to check before signing
> - [ ] Can compare waterfall, V-model, iterative, spiral and agile
> - [ ] Can explain Scrum roles, artifacts and events with an example
> - [ ] Can write a user story with acceptance criteria
> - [ ] Can explain story points, velocity, WIP and Definition of Done
> - [ ] Can solve every question in Category F

---

**Tomorrow (Day 24)**: HR and Behavioral Part 2 — the STAR method, eight stories from your own work, the three projects in 3 and 7 minutes, and the questions that dig deeper 🚀
