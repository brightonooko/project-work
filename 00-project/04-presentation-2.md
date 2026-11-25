---
project_outline: "[[00-project/01-project-outline]]"
---

> This is the second mandatory semester-1 presentation. It presents the project specification, the initial technical proposal, and the implementation plan for semester 2. It follows the course-standard Presented Markdown (PRMD) format.

<!-- 5xl -->
**# Design and Performance Optimization of an EV Charging Network Database with AI Support**

Author: Brighton Onyango Ooko  
Neptun: J2ADF0  
Supervisor: Anett LENART  
Project ID: 2026-LA-01  
GitHub: https://github.com/brightonooko/project-work

---

<!-- 2xl -->
**## Specification summary**

The project will design, implement, and evaluate a normalized relational database for an electric vehicle (EV) charging network. It will manage information about charging stations, charging points, users, vehicles, reservations, charging sessions, energy measurements, tariffs, payments, and technical events.

The main objective is to investigate how database design, SQL query structure, indexing, and query rewriting affect performance when processing a large volume of EV charging network data. AI will be used as a supporting tool to suggest optimizations; its suggestions will be manually reviewed and evaluated through practical measurements.

### Scope and mandatory requirements

| Area | Requirement / acceptance target |
|---|---|
| Database design | At least 10 related tables, targeting Third Normal Form (3NF) |
| Integrity | Primary keys, foreign keys, uniqueness rules, check constraints, and business validation |
| Test data | At least 100,000 charging sessions and 1,000,000 timestamped measurement or status records |
| SQL workload | At least 10 complex analytical queries, collectively using joins, aggregation, time filters, subqueries or CTEs, and window functions |
| Business logic | At least one T-SQL stored procedure or function; a trigger for a rule that requires it, such as reservation-overlap prevention |
| Baseline performance | Detailed baseline analysis of at least 5 queries |
| Optimization | At least 2 indexing or query-rewriting approaches compared |
| Measurement automation | A custom script or application component to execute queries and record repeatable measurements |
| AI evaluation | Optimization suggestions evaluated for at least 3 queries |
| Evidence and delivery | Correctness checks, execution plans, performance results, security notes, documentation, and Git version control |

The detailed technical proposal uses a target dataset of **100,000 sessions and approximately 1,000,000 meter readings**, exceeding the required minimums. It also proposes **10 analytical queries**, with 6 selected for detailed performance analysis and 3 as AI-evaluation candidates.

### Users and expected value

- **Charging-network operators and analysts** need to analyse charging activity, station utilization, energy consumption, revenue, reservations, and technical faults.
- **Database developers and administrators** need to maintain data integrity and investigate query performance.
- **The student / researcher** will implement the database, create the test workload, run controlled experiments, and evaluate AI suggestions.

A complete web or mobile charging application is not required. The project is database-centred and will primarily be operated through SQL Server Management Studio (SSMS), SQL scripts, and custom generation and measurement tools.

---

<!-- 2xl -->
**## Main user journeys and requirements**

### 1. Analyse charging-network activity

1. An operator or analyst selects a business question and a reporting period, such as identifying the most frequently used charging stations.
2. The corresponding SQL query retrieves and processes the relevant stations, charging points, sessions, measurements, tariffs, payments, or technical events.
3. The query returns summaries such as session counts, energy delivered, revenue, station utilization, or fault frequency.
4. The analyst compares results across stations or time periods.

**Expected outcome:** reliable analytical results that support an understanding of charging-network operations.

### 2. Investigate and optimize a slow query

1. The developer runs a selected analytical query on the baseline database.
2. The developer records its Actual Execution Plan, execution time, CPU time, and logical reads.
3. The developer tests an indexing strategy or query rewrite.
4. The same query is rerun against the same data under comparable conditions.
5. The developer checks that the result is unchanged and compares the performance measurements and execution plans.

**Expected outcome:** documented evidence showing whether an optimization improved performance, had no meaningful effect, or made performance worse.

### 3. Evaluate an AI optimization suggestion

1. The developer selects a query with an existing baseline measurement.
2. The query, relevant schema information, and sanitized execution-plan facts are submitted to an external AI service.
3. The developer reviews the proposed rewrite or index for correctness, SQL Server compatibility, and safety.
4. An approved suggestion is tested manually on a restored test copy of the database.
5. The result and performance are compared with the original query and the developer's own best solution.

**Expected outcome:** a measured evaluation of AI suggestions, rather than an assumption that AI-generated SQL is correct or faster.

### Functional and quality requirements

- All required entities must be represented and related through valid keys and constraints.
- Reservations must have valid time intervals; overlapping reservations on the same charging point must be prevented or detected. Measurements and monetary values must satisfy defined validation rules.
- Synthetic data must have plausible relationships, timestamps, durations, and energy values, and generation must be repeatable.
- Optimized queries must preserve the original result set.
- AI-generated SQL and database definition statements must never be executed automatically. Sensitive or personal data must not be included in external AI prompts.

---

<!-- 2xl -->
**## Initial technical proposal**

### Platform and tools

| Component | Proposed technology | Role |
|---|---|---|
| Database | Microsoft SQL Server 2022 Developer Edition; compatibility level 160 | Relational storage and query execution |
| Database language | SQL and T-SQL | Queries, constraints, functions, procedures, and trigger |
| Database client | Current SQL Server Management Studio | Schema development, Actual Execution Plans, and manual testing |
| Generator and measurement runner | Python 3.11+, `pyodbc`, `numpy`, `Faker`, and `PyYAML` | Deterministic Synthetic data generation and automated measurement |
| SQL Server connectivity | Microsoft ODBC Driver 18 | Python-to-SQL Server connection |
| Bulk loading | `bcp` or `BULK INSERT` | Efficient loading of generated CSV files |
| Performance tools | Actual Execution Plans, `SET STATISTICS IO`, `SET STATISTICS TIME`, `SET STATISTICS XML`, and Query Store | Query performance evidence |
| AI support | External LLM, through a chat service or API | Query and index recommendations for manual evaluation |
| Version control | Git and the existing GitHub repository | Source, configuration, results, and documentation history |


The proposed test environment uses the `ev_charging` database as the system under test and a separate `ev_perf` database for measurement results. The draft recommends a machine with at least 4 CPU cores, 16 GB RAM, an SSD, and 20 GB of free disk space. The actual hardware, SQL Server version, compatibility level, maximum server memory, and MAXDOP will be recorded and held constant during comparable experiments. The proposed recovery model is SIMPLE.

### Proposed database structure

The design proposes **13 tables**: the 10 required business entities plus three supporting lookup/model tables.

| Table | Main purpose |
|---|---|
| `station` | Charging station details and location metadata |
| `charging_point` | Individual charging points at each station |
| `app_user` | Synthetic EV driver / account records |
| `vehicle` | Vehicles associated with users |
| `vehicle_model` | Vehicle make, model, battery and charging characteristics |
| `reservation` | Charging-point bookings and reservation intervals |
| `charging_session` | Actual charging events and session outcomes |
| `meter_reading` | Timestamped power and cumulative energy readings |
| `tariff` | Pricing rules and validity periods |
| `payment` | Payment attempts and billing snapshots |
| `technical_event` | Faults, maintenance events, and point-related incidents |
| `connector_type` | Connector type definitions and AC/DC classification |
| `event_type` | Technical-event categories and default severity |

The schema will use primary keys, foreign keys, unique constraints, and check constraints. The proposal uses `DATETIME2(0)` timestamps in UTC, `DECIMAL` data types for energy and monetary amounts, and `ON DELETE NO ACTION` for historical records. Vehicle ownership will be enforced through a composite foreign key from reservations and sessions to the vehicle-owner pair.

A reservation-overlap trigger is proposed because a normal CHECK constraint cannot enforce non-overlap between separate rows. The generator will also validate that sessions do not overlap on the same charging point and that a vehicle is not in two sessions at once.

### Business logic

The proposed T-SQL objects are:

- `ev.fn_session_cost`: calculates a session charge from energy, the applicable tariff price, and any session fee.
- `ev.usp_complete_session`: completes an active session, records its energy and payment, updates the charging-point status, and completes a linked reservation within a transaction.
- `ev.usp_start_session` (proposed): checks point availability, vehicle ownership and connector compatibility, reservation validity, and the applicable tariff before starting a session.
- `ev.trg_reservation_no_overlap` (proposed): rejects overlapping non-cancelled reservations on the same charging point.

At least one stored procedure or function is mandatory. The trigger is included where justified by the reservation-overlap business rule.

### Synthetic data generation

The Python generator will produce deterministic CSV files and load them in foreign-key dependency order using `bcp` or `BULK INSERT`. A seeded configuration is proposed, with default seed `42`; the same seed and configuration should produce identical SHA-256 file manifests. A fixed reference period of 1 January to 31 December 2025 is proposed so generation does not depend on the system clock.

| Profile | Sessions | Meter readings | Purpose |
|---|---:|---:|---|
| Smoke | 1,500 | ~13,500 | Quick schema and generator checks |
| Medium | 15,000 | ~135,000 | Query development and validation |
| Full | 150,000 | ~1,350,000 | Main required experiments |
| Large (optional) | 1,500,000 | ~13,500,000 | Additional scale-up experiment |

The full-profile proposal also uses approximately 100 stations, 700 charging points, 20,000 users, 40 vehicle models, 25,000 vehicles, 8 tariffs, 45,000 reservations, 155,000 payments, and 8,000 technical events, alongside the target sessions and meter readings. These are proposed synthetic-data volumes, not separate course minimums.

The generated data will model non-uniform station popularity, weekday and time-of-day demand peaks, varied session durations and energy use, reservation outcomes, payment attempts, and fault concentration at selected charging points. These assumptions will be documented. The generator will assert that the required session and measurement counts have been reached. After loading, validation will check record counts, constraints, reservation/session overlaps, duplicate session/timestamp readings, timestamp boundaries, and reconciliation between session energy and the final cumulative meter reading.

The proposal separates the system under test (`ev_charging`) from the performance-results database (`ev_perf`) so that writing measurement results does not interfere with query benchmarks.

### Analytical query catalogue

The technical proposal defines 12 candidate queries:

| ID | Business question | Detailed performance analysis | AI candidate |
|---|---|:---:|:---:|
| Q01 | Top 10 stations by session activity over the last 90 days, ranked by energy delivered | Yes | No |
| Q02 | Monthly energy, revenue, and average price per kWh for each station | Yes | No |
| Q03 | Charging points with at least 3 faults in the last 30 days, ranked within each station | Yes | Yes |
| Q04 | Charging utilization by hour of day and weekday | No | No |
| Q05 | Average session duration, energy, and price by connector type and tariff | No | No |
| Q06 | Top 20 users by spend, with running total and share of total | Yes | No |
| Q07 | Month-over-month change in energy consumption per station | No | No |
| Q08 | Reservation outcomes by station and week | No | No |
| Q09 | Sessions overlapping a selected time window and peak station concurrency | Yes | Yes |
| Q10 | Peak, mean, and 95th-percentile charging power by connector type | Yes | Yes |
| Q11 | Users whose total spend is above average user spend | No | No |
| Q12 | Charging points with no session in the last 30 days | No | No |

Together, the queries cover multi-table joins, aggregation, time-interval filtering, subqueries or CTEs, and window functions. The final query set and the selected deep-analysis / AI candidates may be adjusted after query development, while preserving the minimum requirements.

### Performance experiment design

The proposed baseline, E0, contains the schema constraints and primary/unique keys but no additional performance indexes. Each experiment starts from a restored baseline backup and updates statistics consistently.

| Experiment | Approach |
|---|---|
| E0 | Baseline: constraints only |
| E1 | Simple indexes, including selected foreign-key indexes |
| E2 | Composite and covering indexes |
| E3 | Filtered indexes added to the selected index set |
| E4 | Query rewrites without the experimental index sets |
| E5 | Best-performing index set combined with selected rewrites |
| E6 (optional) | Nonclustered columnstore experiment for meter-reading analytics |

At least two distinct approaches—indexing and query rewriting—will be compared. Index storage and write overhead will also be considered, because indexes can increase storage use and slow data modification.

For each query variant, the measurement runner is proposed to perform one cold-cache run and ten warm runs. It will capture client elapsed time, server elapsed and CPU time, logical / physical / read-ahead reads, rows returned, result hashes, and actual execution plans. Median, minimum, maximum, and standard deviation will be reported for warm runs. Results will be stored in `ev_perf` and exported to CSV; plan files will be retained as `.sqlplan` files.

An optimization will be accepted as effective only when the result hash matches the reference, the median warm elapsed time improves by at least 20% without increasing logical reads, and the improvement is larger than the baseline run-to-run spread. These are proposed evaluation criteria, not a requirement that every experiment must succeed; ineffective results will also be documented.

### AI evaluation and safeguards

Q03, Q09, and Q10 are the proposed AI-evaluation candidates. Prompts will contain only the query, necessary schema definitions, the optimization goal, and sanitized plan facts. Prompts and responses, including service and model version information, will be logged in the repository.

Credentials, connection strings, server or host names, file paths, real or personal data, and unsanitized plan XML must not be shared. Suggestions will be checked for correctness, SQL Server compatibility, safety, result equivalence, execution cost, and index overhead. Approved suggestions will be run manually on a restored test copy, never automatically or against the main benchmark database.

---

<!-- 2xl -->
**## Semester-2 implementation plan**

The implementation will follow the sequence below. The source documents do not specify calendar dates, so the plan is organized by dependency and deliverable rather than fixed deadlines.

| Phase | Work to complete | Main output / verification |
|---|---|---|
| 1. Confirm and set up | Review proposed assumptions A1–A5 with the supervisor; install/configure SQL Server and SSMS; prepare Git repository, Python environment, ODBC driver, and configuration files. | Working development environment; documented versions and configuration. |
| 2. Design the schema | Finalize the ER diagram, table definitions, data types, keys, constraints, relationships, and normalization decisions. Create database and lookup scripts. | Schema and DDL scripts; integrity and constraint tests pass. |
| 3. Implement database logic | Implement the cost function, session-completion procedure, and justified reservation-overlap trigger; test valid and invalid cases. | T-SQL programmability scripts and repeatable tests. |
| 4. Build the data generator | Implement seeded generation, CSV export, bulk loading, smoke and medium profiles, then the full profile. Run post-load integrity and distribution checks. | Reproducible generator; at least 100,000 sessions and 1,000,000 timestamped records (target: 150,000 and ~1.35 million). |
| 5. Develop analytical queries | Implement Q01–Q12; validate the outputs on the medium dataset; define parameters and deterministic ordering; store reference results. | At least 10 correct analytical queries; proposed target: 12. |
| 6. Build measurement automation | Implement the Python runner, result schema, plan capture, CSV export, environment capture, and repeatable run protocol. | Automated baseline and comparison measurements. |
| 7. Establish baseline | Restore the baseline database, update statistics, and measure at least five queries before optimization. | Baseline plans, IO/time statistics, result hashes, and recorded environment. |
| 8. Run optimization experiments | Compare simple, composite/covering, and filtered indexes; test query rewrites; combine the best candidates. Record index size and write overhead where practical. | At least two approaches compared; before/after evidence and documented negative results. |
| 9. Evaluate AI suggestions | Submit three selected queries with sanitized schema/plan information; review suggestions; test approved variants on a restored copy; compare with baseline and my own solution. | Prompt/response logs, review records, correctness checks, and measured AI comparison. |
| 10. Report and reproduce | Complete validation, consolidate results, document limitations and security controls, test the setup instructions from a clean environment, and update Git. | Final technical report, performance findings, scripts, documentation, and reproducible repository. |

---

<!-- 2xl -->
**## Open risks and next steps**

### Open decisions to confirm with the supervisor

The detailed technical proposal labels the following as assumptions rather than settled course requirements:

- **A1 — SQL Server version:** SQL Server 2022 Developer Edition with compatibility level 160.
- **A2 — Tooling language:** Python 3.11+ with `pyodbc` for generation and measurement.
- **A3 — Dataset target:** 150,000 sessions and approximately 1.35 million meter readings.
- **A4 — Table count:** 13 tables, including the three supporting tables `connector_type`, `event_type`, and `vehicle_model`.
- **A5 — Baseline definition:** primary, unique, foreign-key, and check constraints only, with no additional performance indexes.

The AI service/provider and its data-retention and training settings must also be selected and checked. The optional large dataset profile and columnstore experiment should be agreed separately.

### Main technical risks and mitigations

| Risk | Why it matters | Mitigation / next step |
|---|---|---|
| Dataset may be small relative to RAM | Warm runs may mainly demonstrate logical reads and CPU differences rather than physical disk I/O. | Record hardware and SQL Server settings; use logical reads and CPU as key metrics; include cold runs and consider the optional large profile. |
| Synthetic data may be unrealistic | Performance and business-query conclusions could be misleading. | Document distributions and assumptions; model demand peaks, skew, session duration, energy use, reservations, payments, and fault concentration. |
| Indexes may add cost without improving queries | Extra indexes consume storage and can slow inserts and updates. | Compare index sets, measure storage and write overhead, and retain negative results. |
| Execution plans may vary | SQL Server compatibility level and intelligent query processing can affect plans. | Fix and record compatibility level, MAXDOP, memory settings, machine, and workload conditions; consider an optional compatibility-level comparison. |
| Trigger is disabled during bulk load | Reservation overlaps could enter the dataset if generation contains a defect. | Validate overlaps after loading and test the trigger separately for inserts and updates. |
| AI output may be unsafe, wrong, or non-reproducible | Suggestions may use invalid schema, the wrong SQL dialect, unsafe statements, or change query meaning. | Review manually, scan for unsafe statements, test only on a restored copy, compare result hashes, and log prompts, responses, and model version. |
| External AI may retain submitted content | Schema and design information may be exposed. | Send only the minimum sanitized schema/query details; never share credentials, real personal data, or raw unsanitized plans; check provider settings. |

### Next steps

1. Review the A1–A5 proposals and AI-provider choice with the supervisor.
2. Confirm the final schema and ER diagram, including the reservation-overlap rule and the 13-table proposal.
3. Set up the SQL Server / Python / Git environment and test connectivity with a small smoke dataset.
4. Implement schema and validation scripts before generating the full dataset.
5. Keep the project focused on database design and measured performance optimization; treat the AI component as a comparative evaluation layer, not as the main deliverable.

The project will be evaluated using reproducible implementation evidence and measured results. No performance improvement is assumed in advance, and no full web application, real-world charging/payment integration, or custom AI model is required.
