---
project_outline: "[[00-project/01-project-outline]]"
title: "EV Charging Network Database"
text-scale: 92%
h1-scale: 88%
h2-scale: 90%
table-scale: 80%
---

<!-- @slide Project title -->
# Design and Performance Optimization of an EV Charging Network Database with AI Support

Author: Brighton Onyango Ooko  
Neptun: J2ADF0  
Supervisor: Anett LENART  
Project ID: 2026-LA-01

GitHub: https://github.com/brightonooko/project-work

---

<!-- @slide Specification summary -->
# Specification summary

Design, implement, and evaluate a normalized relational database for an electric-vehicle charging network.

The database covers stations, charging points, users, vehicles, reservations, sessions, meter readings, tariffs, payments, and technical events.

**Research question:** How do schema design, SQL query structure, and indexing affect analytical query performance?

AI supports the comparison: suggestions will be reviewed and measured, never executed automatically.

---

<!-- @slide Scope and design targets -->
# Scope and design targets

- Database-focused implementation; **13 related tables** in **Third Normal Form (3NF)**.
- Represent network operations and support analytical reporting.
- Preserve integrity with keys, uniqueness, check constraints, and business rule validation.
- A complete web/mobile application is **out of scope**.
- Real charging/payment integrations and a custom AI model are **out of scope**.

---

<!-- @slide Target users -->
# Target users

- **Charging-network operators** — monitor stations, charging-point availability, sessions, and technical events.
- **Operations and business analysts** — analyse energy consumption, demand, tariffs, and revenue.
- **Database administrators and developers** — maintain data integrity and improve query performance.
- **Researchers and students** — study relational database design, SQL optimization, and AI-assisted development.

---

<!-- @slide Acceptance targets: data and queries -->
# Acceptance targets

| Requirement | Target |
|---|---|
| Database design | At least 10 related tables; target 13 tables in 3NF |
| Test data | At least 100,000 sessions and 1,000,000 timestamped records; proposed full profile: 150,000 sessions and ~1,350,000 readings |
| Analytical workload | At least 10 complex queries using joins, aggregation, time filters, subqueries/CTEs, and window functions |
| Database logic | At least one T-SQL procedure or function; use a trigger where appropriate, such as for reservation overlap prevention |
| Integrity | Primary/foreign keys, unique and check constraints, and business rule validation |

---

<!-- @slide Acceptance targets: evaluation -->
# Acceptance targets: evaluation

- Baseline performance analysis for at least **5 queries**.
- Compare at least **2 approaches**, including indexing and query rewriting.
- Automate data generation and measurement; verify result correctness and retain the metrics.
- Evaluate AI optimization suggestions for at least **3 queries**.

---

<!-- @slide Main user journeys -->
# Main user journeys and requirements

## Charging-network operators and analysts: analyse network activity

1. Monitor station and charging-point availability, active sessions, and technical events.
2. Select a reporting period and question, such as station utilization or energy delivered.
3. Run an analytical query over sessions, readings, tariffs, payments, or events.
4. Compare energy consumption, demand, tariffs, and revenue by station, period, or connector type.

**Requirement:** accurate, reproducible results useful for analysing activity, energy, revenue, reservations, or faults.

---

<!-- @slide Query optimization journey -->
# Database administrators and developers: maintain and optimize

1. Maintain data integrity through schema constraints and business-rule validation.
2. Run a query against the baseline and capture results, execution plan, elapsed/CPU time, and logical reads.
3. Apply an index strategy or query rewrite and rerun under comparable conditions.
4. Confirm results are unchanged; compare measurements and plans.

**Success threshold:** matching results, at least 20% better median warm elapsed time, no increase in logical reads, and improvement beyond baseline run-to-run variation.

Report regressions and inconclusive results as well as improvements.

---

<!-- @slide AI evaluation journey -->
# Researchers and students: evaluate AI-assisted optimization

1. Study the schema and select a query for optimization.
2. Send only the query, necessary schema details, optimization goal, and sanitized plan facts.
3. Manually check correctness, SQL Server compatibility, and safety.
4. Test approved suggestions on a restored copy; compare with baseline and a developer-produced solution.

**Safeguards**

- Never execute AI-generated SQL/DDL automatically or against the main benchmark database.
- Do not share credentials, real/personal data, server/host names, file paths, or unsanitized plan XML.

---

<!-- @slide Data and integrity requirements -->
# Data and integrity requirements

- Reservations have valid intervals; conflicting bookings for a charging point are prevented or detected.
- Sessions, vehicles, and reservations respect ownership, connector compatibility, and time rules.
- Energy, timestamps, and monetary values are validated.
- Session energy reconciles with the final cumulative meter reading.
- Synthetic data has documented, plausible distributions and is reproducible from a fixed seed and reference period.

---

<!-- @slide Initial technical proposal -->
# Initial technical proposal

## Chosen technologies

| Technology / tool | Selected role | Why it is appropriate |
|---|---|---|
| **Microsoft SQL Server 2022 Developer Edition** | Relational database engine | Provides relational constraints, T-SQL programmability, indexing, execution plans, Query Store, and analytical query capabilities in a development environment. |
| **SQL and T-SQL** | Schema, queries, and business logic | SQL expresses relational retrieval and analysis; T-SQL adds stored procedures, functions, transactions, and triggers required by the project. |
| **SQL Server Management Studio (SSMS)** | Database development and manual testing | Provides a practical interface for schema scripts, query execution, Actual Execution Plans, and SQL Server performance diagnostics. |

---

<!-- @slide Chosen technologies: Python -->
# Chosen technology: Python

| Technology / tool | Selected role | Why it is appropriate |
|---|---|---|
| **Python 3.11+ (standard library: `random`, `datetime`, `csv`, and `hashlib`)** | Data generation and measurement automation | Provides the scripting environment. Built-in modules generate repeatable values, timestamps, CSV files, and SHA-256 manifests without extra data-generation packages. |

---

<!-- @slide Supporting tools -->
# Supporting tools

| Technology / tool | Selected role | Why it is appropriate |
|---|---|---|
| **Actual Execution Plans, `SET STATISTICS IO/TIME/XML`, Query Store** | Performance measurement and diagnostics | Collect complementary evidence on plans, logical reads, CPU, elapsed time, and workload behavior. |
| **External LLM chat service or API (provider TBD)** | AI optimization suggestions for controlled comparison | Human review and manual execution preserve safety and correctness. |
| **Git and the existing GitHub repository** | Version control and project history | Track SQL, generator/runner code, documentation, and experiment history. |

---

<!-- @slide Proposed data model -->
# Proposed data model

The proposed **13 tables**:

`station` · `charging_point` · `app_user` · `vehicle` · `vehicle_model`  
`reservation` · `charging_session` · `meter_reading` · `tariff` · `payment`  
`technical_event` · `connector_type` · `event_type`

---

<!-- @slide Entity relationships: network -->
# Data relationships: network

```mermaid
erDiagram
    STATION ||--o{ CHARGING_POINT : contains
    CONNECTOR_TYPE ||--o{ CHARGING_POINT : supports
    APP_USER ||--o{ VEHICLE : owns
    VEHICLE_MODEL ||--o{ VEHICLE : describes
    CHARGING_POINT ||--o{ RESERVATION : booked_for
    VEHICLE ||--o{ RESERVATION : books
```

---

<!-- @slide Entity relationships: charging -->
# Data relationships: charging

```mermaid
erDiagram
    CHARGING_POINT ||--o{ CHARGING_SESSION : serves
    VEHICLE ||--o{ CHARGING_SESSION : uses
    RESERVATION o|--o{ CHARGING_SESSION : may_start
    CHARGING_SESSION ||--o{ METER_READING : records
    TARIFF ||--o{ CHARGING_SESSION : prices
    CHARGING_SESSION ||--o{ PAYMENT : billed_by
    CHARGING_POINT ||--o{ TECHNICAL_EVENT : reports
    EVENT_TYPE ||--o{ TECHNICAL_EVENT : classifies
```

---

<!-- @slide Data model rules -->
# Data model rules

- Use UTC `DATETIME2(0)` timestamps and `DECIMAL` for energy and monetary values.
- Use `ON DELETE NO ACTION` for historical records.
- Enforce vehicle ownership in reservations and sessions with a composite foreign key.
- Use a reservation-overlap trigger: a standard CHECK constraint cannot compare separate rows.

---

<!-- @slide Synthetic data profiles -->
# Synthetic data generation

- Use Python standard-library `random`, `datetime`, `csv`, and `hashlib`.
- Verify reproducibility with SHA-256 file manifests.
- Load generated CSVs in foreign-key dependency order.

| Profile | Sessions | Meter readings (approx.) |
|---|---:|---:|
| Smoke (for quick schema testing) | 1,500 | 13,500 |
| Medium (for query development and validation) | 15,000 | 135,000 |
| Full (for the main required experiment) | 150,000 | 1,350,000 |
| Large (optional) (for additional experiments for upscaling) | 1,500,000 | 13,500,000 |

---

<!-- @slide Synthetic data validation -->
# Data realism and validation

Model station popularity skew, weekday/time-of-day demand, varied session duration and energy, reservation outcomes, payment attempts, and fault concentration.

After loading, validate:

- Record counts, constraints, and reservation/session overlaps.
- Duplicate session/timestamp readings and timestamp boundaries.
- Reconciliation between session energy and the final cumulative meter reading.

---

<!-- @slide Database business logic -->
# Database business logic

- `ev.fn_session_cost`: calculate session cost from energy, applicable tariff, and any session fee.
- `ev.usp_complete_session`: complete a session, record energy/payment, update point status, and complete a linked reservation in a transaction.
- `ev.trg_reservation_no_overlap`: reject overlapping non-cancelled reservations on the same charging point.
- Proposed `ev.usp_start_session`: validate availability, ownership, connector compatibility, reservation, and tariff before starting a session.

The cost function, completion procedure, and justified trigger form the proposed implementation.

---

<!-- @slide Analytical query catalogue 1 -->
# Analytical workload: Q01–Q06


| ID | Business question | Deep analysis | AI |
|---|---|:---:|:---:|
| Q01 | Most active stations over 90 days, ranked by delivered energy | Yes | |
| Q02 | Monthly station energy, revenue, and average price per kWh | Yes | |
| Q03 | Charging points with at least 3 recent faults, ranked per station | Yes | Yes |
| Q04 | Utilization by hour of day and weekday | | |
| Q05 | Session duration, energy, and price by connector and tariff | | |
| Q06 | Highest-spending users with running total and share of spend | Yes | |

---

<!-- @slide Analytical query catalogue 2 -->
# Analytical workload: Q07–Q12

| ID | Business question | Deep analysis | AI |
|---|---|:---:|:---:|
| Q07 | Month-over-month energy change per station | | |
| Q08 | Reservation outcomes by station and week | | |
| Q09 | Sessions overlapping a time window and peak station concurrency | Yes | Yes |
| Q10 | Peak, mean, and 95th-percentile charging power by connector type | Yes | Yes |
| Q11 | Users whose spend is above average user spend | | |
| Q12 | Charging points with no session in the last 30 days | | |

The final set may change during development while retaining the required query count and coverage.

---

<!-- @slide Performance experiment design -->
# Performance experiment design

Keep the system under test (`ev_charging`) separate from the results database (`ev_perf`).

**Baseline:** schema constraints and primary/unique keys, with no additional performance indexes. Restore the same baseline and update statistics consistently between experiments.

Compare:

- Simple indexes; composite/covering indexes; filtered indexes.
- Query rewrites without experimental index sets.
- The best combined index and rewrite candidates.
- Optional nonclustered columnstore experiment.

Consider index storage and write overhead as well as read performance.

---


<!-- @slide AI evaluation and safeguards -->
# AI evaluation and safeguards

Evaluate **Q03, Q09, and Q10** using sanitized prompts containing only the query, necessary schema, optimization goal, and plan facts.

- Log prompts/responses and model/service version.
- Review every suggestion
- Check correctness, SQL Server compatibility, safety, result equivalence, performance, and index overhead.
- Select the AI provider and check its data-retention settings before use.

---

<!-- @slide Semester 2: phases 1–4 -->
# Semester-2 implementation plan

| Phase | Work and deliverable |
|---|---|
| 1. Design and validate schema | Finalize ER diagram, 3NF decisions, data types, keys, constraints, and DDL; test valid and invalid cases. |
| 2. Implement database logic | Add and test the cost function, session procedures, and justified reservation-overlap trigger. |
| 3. Generate and load data | Build seeded CSV generator and loader; verify smoke and medium profiles before the full target; run integrity and distribution checks. |

---

<!-- @slide Semester 2: phases 5–7 -->
# Semester-2 implementation plan

| Phase | Work and deliverable |
|---|---|
| 4. Develop analytical workload | Implement and validate at least 10 queries (proposed: Q01–Q12); define parameters, deterministic ordering, and reference results. |
| 5. Automate measurement | Build runner, result storage, plan capture, CSV export, and environment capture; verify repeatable runs. |
| 6. Establish baseline | Restore baseline, update statistics, and measure at least 5 queries; save plans, result hashes, IO/time statistics, and environment. |

---

<!-- @slide Semester 2: phases 8–10 -->
# Semester-2 implementation plan

| Phase | Work and deliverable |
|---|---|
| 7. Compare optimizations | Test indexing and query rewrites; combine best candidates; record correctness, performance, storage/write overhead, and negative results. |
| 8. Evaluate AI | Review and test suggestions for at least 3 queries; compare with baseline and developer solutions. |

---

<!-- @slide Open risks and next steps -->
# Open risks and next steps

| Risk | Mitigation |
|---|---|
| Dataset fits in memory, limiting physical-I/O conclusions | Record hardware/server configuration; prioritize logical reads and CPU; include cold runs and consider the optional large profile. |
| Synthetic distributions do not represent realistic workloads | Document assumptions and model skew, demand peaks, session behavior, reservations, payments, and fault concentration. |
| Indexes increase write cost/storage or fail to help | Compare index sets, measure overhead where practical, and report regressions as well as gains. |

---

<!-- @slide Risks and immediate actions -->
# Risks and immediate actions

| Risk | Mitigation |
|---|---|
| Execution plans vary with environment/settings | Hold machine and workload conditions comparable; record compatibility level, MAXDOP, memory settings, and SQL Server version. |
| Bulk load bypasses trigger checks | Validate reservation overlaps after loading; test trigger behavior separately for inserts and updates. |
| AI suggestions are incorrect, unsafe, or expose information | Minimize and sanitize prompts; check provider policies; review manually; test only on restored copies; verify result equivalence and log model version. |

---

<!-- @slide Next-->
# Next

1. Finalize the schema, ER diagram, and reservation-overlap rule.
2. Set up and record the environment; verify connectivity with a smoke dataset.
3. Implement schema and validation scripts before generating the full dataset.
4. Keep the deliverable focused on reproducible database design and measured performance; AI remains a manually evaluated comparison.
