# 📋 Interview Preparation — Context & Instructions

> **Purpose**: Share this file with any new AI conversation so it understands the full context, requirements, and standards for generating study materials.
>
> **How to use**: Paste or attach this file at the start of a new conversation and say: "Read this context file and generate Day X material."

---

## 1. About Me

### Projects at Cognizant (use these for "From Your Project" examples)

| # | Project | Domain | Tech Stack | Key Work |
|---|---------|--------|-----------|----------|
| 1 | **Healthcare** (Primary) | Patient management, clinical docs | Spring Boot, Spring MVC, JPA/Hibernate, MS SQL Server, Java 8 | Designed RESTful APIs (Controller→Service→Repository), Patient E-Chart, Admission Assessment, DocuSign integration, microservice communication |
| 2 | **Timesheet & Attendance** | Employee time tracking | PL/SQL packages, procedures, functions | Attendance calculations, overtime, leave deductions, batch processing |
| 3 | **Supply Chain Central Tower** | Supply chain operations | SQL Server, stored procedures, database objects | Report generation, data aggregation, query optimization (45s → 2s) |

### Skills
- **Languages**: Core Java, Java 8, Spring Boot, Spring MVC, REST API, Microservices, Git, MS SQL, PL/SQL
- **Tools**: Postman, SSMS, Eclipse/IntelliJ

---

## 2. Goal

- **Preparing for interviews** at **service-based companies** (TCS, Infosys, Wipro, Cognizant lateral, Capgemini, Accenture, HCL, etc.)
- **Timeline**: Complete in **30 days** (4-5 hours/day weekdays, 6-7 hours/day weekends)
- **Scope**: Everything from **basic to advanced** — nothing skipped

---

## 3. Project Structure

All files go into this folder:

```
Interview_Preparation/
├── README.md                          ← 30-day roadmap (master plan)
├── CONTEXT.md                         ← This file
├── init.md                            ← Full generation guide & decision log
├── Java/
│   ├── day00_online_assessment.md     ← Bonus: round 1 (MCQs, aptitude, coding)
│   ├── day01_java_basics_oop.md
│   ├── day02_strings_wrappers_enums.md
│   ├── day03_exceptions_object_class.md
│   ├── day04_collections_part1.md
│   ├── day05_collections_part2_generics.md
│   ├── day06_multithreading.md
│   ├── day07_concurrency_api.md
│   ├── day08_java8_lambda_streams.md
│   ├── day09_java8_optional_datetime_interfaces.md
│   ├── day10_java9_21_serialization_io_reflection.md
│   ├── day11_sql_fundamentals_joins.md
│   ├── day12_sql_advanced.md
│   ├── day13_spring_core.md
│   ├── day14_spring_boot_mvc.md
│   ├── day15_spring_data_jpa_transactions.md
│   ├── day16_rest_security_testing.md
│   ├── day17_microservices_part1.md
│   ├── day18_microservices_part2_docker_git.md
│   ├── day19_dsa_part1.md
│   ├── day20_dsa_part2.md
│   ├── day21_design_patterns.md
│   ├── day22_solid_system_design.md
│   ├── day23_hr_behavioral_part1.md
│   ├── day24_hr_behavioral_part2.md
│   ├── day25_mock_interview_1.md
│   ├── day26_mock_interview_2.md
│   ├── day27_revision_part1.md
│   ├── day28_revision_part2.md
│   ├── day29_mock_interview_3.md
│   ├── day30_confidence_day.md
│   └── project_story_bank.md          ← Stories mapping topics to my projects
```

**File naming**: `dayXX_<topic_summary>.md` inside the `Java/` folder.

---

## 4. 30-Day Roadmap Reference

The master roadmap is at: `README.md` in the repo root.

**Always check this file before creating a new day's content** to see what topics are scheduled.

### Quick Day Summary

| Day | Topics |
|-----|--------|
| 0 (bonus) | Online Assessment — strategy, technical MCQs, aptitude, coding tasks, complete mock |
| 1 | Java Basics (JDK/JRE/JVM, Data Types, Operators, Control Flow, Arrays, Packages) + OOP (4 Pillars, Object Class, Relationships, Keywords, Constructors, Memory Model) |
| 2 | Strings (Pool, immutability, StringBuilder, all methods), Wrapper Classes (autoboxing, Integer cache), Enums (advanced), Inner Classes (all 4 types) |
| 3 | Exception Handling (hierarchy, try-catch-finally, throw/throws, multi-catch, try-with-resources, custom exceptions, best practices) + Object Class (all 11 methods, equals/hashCode contract, clone) |
| 4 | Collections Part 1 — List (ArrayList, LinkedList), Set (HashSet, TreeSet), Map (HashMap deep dive — internal structure, put/get flow, collisions, rehashing) |
| 5 | Collections Part 2 — More Maps (LinkedHashMap, TreeMap, ConcurrentHashMap), Queue (PriorityQueue, ArrayDeque), Generics (wildcards, bounded types, type erasure) |
| 6 | Multithreading (Thread lifecycle, creation, synchronization, deadlock, wait/notify) |
| 7 | Concurrency API (ExecutorService, Callable/Future, CompletableFuture, Concurrent collections, Locks, CountDownLatch, CyclicBarrier) |
| 8 | Java 8 Features Part 1 — Lambda, Functional Interfaces, Method References, Stream API (intermediate + terminal operations) |
| 9 | Java 8 Features Part 2 — Optional, Date/Time API, Default/Static interface methods, Collection & Map additions |
| 10 | Java 9-21 Features + Serialization + I/O + Reflection & Annotations |
| 11-12 | SQL (Joins, Subqueries, CTEs, Indexes, Transactions, Stored Procedures, Window Functions) |
| 13-14 | Spring Core + AOP, then Spring Boot + Spring MVC |
| 15 | Spring Data JPA + Hibernate + Transactions |
| 16 | REST API Design + Spring Security + Testing |
| 17-18 | Microservices (Parts 1 and 2), Docker, Git, Maven |
| 19-20 | DSA (Arrays, Strings, LinkedList, Stack, Queue, Trees, Sorting, Searching, Hashing, Graph basics) |
| 21 | Design Patterns (all 23 GoF) |
| 22 | System Design Basics + SOLID Principles |
| 23-24 | HR + Behavioral Questions, STAR stories, Project deep dive |
| 25-26 | Mock Interviews 1 and 2 |
| 27-28 | Revision Days 1 and 2 |
| 29 | Mock Interview 3 (with HR round) |
| 30 | Confidence Day |

> The daily DSA warm-up (Days 8–18) and weekly mini mocks (Days 7, 12, 18) in `README.md` are practice only — do NOT include them in the day files.

---

## 5. Content Format & Style Requirements

### Structure of Each Day File

Every day file MUST follow this structure:

```markdown
# 📘 Day X — [Topic Name]

**Duration**: ~4.5 hours
**Goal**: [One-line goal]

---

## 📑 Table of Contents
[Numbered list of all sections with anchor links]

---

## [Section 1: Topic]
### [Subsection with explanation]
- Detailed, easy-to-understand explanations
- Code examples with comments
- Comparison tables
- Visual ASCII diagrams where applicable
- "From Your Project" boxes connecting to Healthcare/Supply Chain/Timesheet projects
- Tips, Notes, Cautions using GitHub alerts

...

## Common Mistakes & Anti-Patterns
### Mistake 1: [Title]
[❌ Bad code with explanation]
[✅ Good code with explanation]
(8 mistakes per day minimum)

## Interview Questions & Answers
### Category A: [Subtopic] (X Questions)
**Q1 🟢: [Question]**
**Answer**: [Detailed answer with code if needed]
(55-65 questions per day)

---

> [!TIP]
> **Day X Completion Checklist** ✅
> - [ ] Checklist items...

---

**Tomorrow (Day X+1)**: [Preview of next day's topics] 🚀
```

### Mandatory Elements in Every Day

| Element | Description | Example |
|---------|-------------|---------|
| **Visual ASCII diagrams** | Memory layouts, hierarchies, data structures | String Pool diagram, HashMap buckets, call stack |
| **Comparison tables** | Side-by-side feature comparisons | ArrayList vs LinkedList, Checked vs Unchecked |
| **Code examples** | Every concept with runnable Java code | With comments explaining each line |
| **"From Your Project" sections** | Connect concepts to my actual project work | "In your Healthcare project, you used @Transactional for..." |
| **GitHub alerts** | `> [!NOTE]`, `> [!TIP]`, `> [!IMPORTANT]`, `> [!CAUTION]` | For key insights, traps, and important rules |
| **Real-world analogies** | Make abstract concepts concrete | "HashMap is like a library index card system" |
| **"Why" explanations** | Don't just say WHAT — explain WHY Java designed it this way | "Why is String immutable? 5 reasons: security, pool, thread safety..." |

### Difficulty Labels on Questions

Every question title MUST have one of these labels:

| Label | Meaning | When to Use |
|-------|---------|-------------|
| 🟢 | **Basic** — Asked in every interview, must-know | Fundamental concepts everyone should know |
| 🟡 | **Intermediate** — Asked in most interviews | Shows solid understanding, separates good from average |
| 🔴 | **Advanced** — Differentiator | Impresses experienced interviewers, nice-to-know |

**Distribution target**: ~20% 🟢, ~60% 🟡, ~20% 🔴

Format: `**Q1 🟢: What is...?**`

### Common Mistakes Section

- **Minimum 8 mistakes per day**
- Each mistake has: ❌ Bad code → ✅ Good code → Explanation
- Focus on real bugs developers make in production
- Placed BEFORE the interview questions section

### Completion Checklist

- End every day file with a checkbox list of key takeaways
- Uses `- [ ]` format for trackable items
- Covers all major concepts from the day

---

## 6. What's Been Completed

| File | Status | Lines | Questions |
|------|--------|-------|-----------|
| `day00_online_assessment.md` | ✅ Done | ~3,516 | 57 + 166 MCQs |
| `day01_java_basics_oop.md` | ✅ Done | ~3,481 | 65 |
| `day02_strings_wrappers_enums.md` | ✅ Done | ~3,213 | 55 |
| `day03_exceptions_object_class.md` | ✅ Done | ~3,046 | 55 |
| `day04_collections_part1.md` | ✅ Done | ~3,064 | 65 |
| `day05_collections_part2_generics.md` | ✅ Done | ~3,146 | 64 |
| `day06_multithreading.md` | ✅ Done | ~3,152 | 65 |
| `day07_concurrency_api.md` | ✅ Done | ~3,142 | 65 |
| `day08_java8_lambda_streams.md` | ✅ Done | ~3,011 | 62 |
| `day09_java8_optional_datetime_interfaces.md` | ✅ Done | ~3,002 | 60 |
| `day10_java9_21_serialization_io_reflection.md` | ✅ Done | ~3,148 | 60 |
| `day11_sql_fundamentals_joins.md` | ✅ Done | ~3,015 | 58 |
| `day12_sql_advanced.md` | ✅ Done | ~3,053 | 63 |
| `day13_spring_core.md` | ✅ Done | ~3,003 | 59 |
| `day14_spring_boot_mvc.md` | ✅ Done | ~3,021 | 63 |
| `day15_spring_data_jpa_transactions.md` | ✅ Done | ~3,002 | 59 |
| `day16_rest_security_testing.md` | ✅ Done | ~3,026 | 55 |
| `day17_microservices_part1.md` | ✅ Done | ~3,107 | 60 |
| `day18_microservices_part2_docker_git.md` | ✅ Done | ~3,102 | 63 |
| `day19_dsa_part1.md` | ✅ Done | ~3,478 | 57 |
| `day20_dsa_part2.md` | ✅ Done | ~3,145 | 56 |
| `day21_design_patterns.md` | ✅ Done | ~3,008 | 57 |
| `day22_solid_system_design.md` | ✅ Done | ~3,163 | 60 |
| `day23_hr_behavioral_part1.md` | ✅ Done | ~3,061 | 64 |
| `day24_hr_behavioral_part2.md` | ✅ Done | ~3,008 | 63 |
| `day25_mock_interview_1.md` | ✅ Done | ~3,001 | 56 |
| `day26_mock_interview_2.md` | ✅ Done | ~3,119 | 56 |
| `day27_revision_part1.md` | ✅ Done | ~3,001 | 60 |
| `day28_revision_part2.md` | ✅ Done | ~3,007 | 56 |
| `day29_mock_interview_3.md` | ✅ Done | ~3,003 | 57 |
| `day30_confidence_day.md` | ✅ Done | ~3,003 | 60 |
| `project_story_bank.md` | ✅ Done | ~1,038 | 38 stories |

---

## 7. Quality Standards

1. **Length**: Each day should be 3,000-3,800 lines (comprehensive but not bloated)
2. **Questions**: 55-65 interview questions with detailed answers per day
3. **Code**: All code must be syntactically correct Java and well-commented
4. **Explanations**: Written for someone who knows basics — don't be too simple, don't assume expert knowledge. Explain clearly with examples.
5. **No content skipped**: Cover EVERYTHING from the roadmap for that day — every sub-topic
6. **Service-based company focus**: Questions should reflect what TCS, Infosys, Wipro, Cognizant, Capgemini, Accenture, HCL actually ask
7. **Output prediction questions**: Include 8-10 "predict the output" tricky code questions per day (interviewers love these)
8. **Continuity**: End each day with a preview of what's next. Start each day with context of where we are in the journey.

---

## 8. Key Reminders

- **File location**: Always write to the `Java/` folder in the repo root
- **Check the roadmap** (`README.md`) before creating content — follow the day-wise topic breakdown
- **Don't create plans or ask questions** — just generate the content directly
- **Focus only on content** — no meta-suggestions, no asking what to improve
- **Maintain consistency** — same format, style, and depth across all days
- **Keep the same project structure** — files go in `Java/` subfolder
