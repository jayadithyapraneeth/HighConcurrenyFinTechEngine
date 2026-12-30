# Distributed High-Concurrency FinTech Transaction Engine

**Java 21 · Jakarta Servlets · JDBC · MySQL · HikariCP · Apache Tomcat · AWS EC2 · ApacheBench**

An experimental financial transaction-processing system built around a Java-based banking application. This project explores how different concurrency models, transaction-processing strategies, database connection pools, memory-allocation techniques, and JDBC persistence optimizations affect transaction throughput under constrained infrastructure.

The central engineering objective was to build a transaction pipeline capable of accepting concurrent transfer requests, managing incoming work under load, and processing transactions without allowing an unbounded backlog. An engineering target of **10,000 completed transactions per second** guided the optimization experiments; this target was not achieved in the recorded tests.

---

## 1. Engineering Objectives

The project investigates several practical challenges in high-concurrency transaction processing:

- **Concurrent request handling:** Accepting incoming transaction requests while background workers process previously accepted work.
- **Transaction processing:** Separating request reception from database execution to explore asynchronous processing models.
- **Buffer management:** Comparing conventional blocking queues with a custom bounded ring buffer and examining producer backpressure.
- **Database performance:** Evaluating connection-pooling strategies and JDBC batching to reduce persistence overhead.
- **Memory management:** Exploring object reuse to reduce repeated allocation in the transaction-processing path.
- **Recovery mechanisms:** Experimenting with file-backed transaction journaling and startup recovery in earlier architectural versions.
- **Performance measurement:** Comparing architectural iterations through repeatable HTTP load tests on limited cloud infrastructure.

---

## 2. Architecture and Evolution

Rather than treating the application as a single implementation, I developed and tested multiple architectural iterations. Each version introduced or evaluated a specific optimization.

### V2 — Connection Pooling

Introduced Apache DBCP connection pooling to reuse database connections rather than creating a new connection for every transaction request.

**Focus:** Database connection lifecycle management and the effect of connection pooling on concurrent request handling.

### V3 — Asynchronous Transaction Processing

Introduced a background transaction-processing mechanism using Java's `LinkedBlockingQueue`.

Incoming transaction tasks were placed in a queue and processed asynchronously by a background worker. This separated request acceptance from database execution.

This version also introduced file-backed transaction journaling. Transaction records were written to a journal before subsequent processing, and startup recovery logic examined the journal after a server restart to identify incomplete transactions.

**Focus:** Asynchronous processing, transaction journaling, and recovery-oriented design.

### V3-RDS — Remote Database Deployment

Reused the V3 processing approach while moving the MySQL database from the application host to AWS RDS.

**Focus:** Understanding how remote database deployment and network/database constraints affect throughput.

### V4 — Custom Bounded Ring Buffer

Replaced `LinkedBlockingQueue` with a custom bounded ring-buffer implementation.

The ring buffer used preallocated slots and a producer-consumer model. When all slots were occupied, producers waited until the consumer released capacity.

This introduced explicit backpressure rather than permitting an indefinitely growing queue.

The V4 experiments also explored object reuse to reduce repeated transaction-object allocation.

**Focus:** Bounded buffering, producer backpressure, concurrency coordination, and memory-allocation behaviour.

### V4 — JDBC Batch Processing

Extended the ring-buffer implementation with JDBC batch processing to reduce the overhead associated with executing database operations individually.

Different configurations were tested to observe how batching and Tomcat thread limits affected the transaction-processing pipeline.

**Focus:** Database round-trip reduction and application-server concurrency configuration.

### V5 — HikariCP and Combined Optimizations

The final V5 configuration combined:

- HikariCP database connection pooling.
- A custom bounded ring buffer with a capacity of 10,000 slots.
- Producer backpressure when the ring buffer was full.
- Transaction-object reuse to reduce allocation pressure.
- JDBC batch processing for database persistence.

V5 represents the final combination of the optimizations explored throughout the project.

**Important architectural distinction:** The file-backed journal and startup-recovery mechanism were implemented in earlier V3/V4 iterations. The final V5 implementation uses an in-memory ring buffer; it should not be interpreted as retaining the same durable file-backed transaction journal.

---

## 3. Performance Experiments

The application was tested using ApacheBench (ab) under multiple architectural configurations.

The principal benchmark environment was an **AWS EC2 t3.micro instance with 1 vCPU and 1 GB RAM**. In local-database configurations, the application and MySQL shared the instance's limited resources.

### Recorded results

| Experiment | Configuration | Recorded result |
|---|---|---:|
| Baseline | No connection pool | 493.31 requests/s |
| V2 | DBCP connection pool | 283.68 requests/s |
| V3 | DBCP + LinkedBlockingQueue + local MySQL | 5,191.04 requests/s |
| V3-RDS | DBCP + LinkedBlockingQueue + AWS RDS | 2,943.93 requests/s |
| V4 | Ring buffer + local MySQL | 2,399.64 requests/s |
| V4 | Ring buffer + object reuse | 1,859.53 requests/s |
| V4 | Ring buffer + JDBC batching and configuration changes | Up to 3,649.69 requests/s |
| V5 | HikariCP + ring buffer + object reuse + JDBC batching | 3,228.99 requests/s |

These figures represent recorded ApacheBench HTTP request rates from different experimental configurations. They are not a directly comparable measurement of committed transaction throughput in every test.

### Final V5 observations

The final V5 test records include:

- A 10,000-request ApacheBench run with zero failed HTTP requests.
- Approximately 9.6 seconds to process 10,000 transaction requests at concurrency 800.
- Approximately 9.7 seconds at concurrency 1,000.
- Corresponding processing rates of approximately 1,042 and 1,031 transactions per second, respectively, as recorded in the test notes.

A higher-load 20,000-request experiment caused the resource-constrained EC2 instance to become unresponsive after accepting approximately 15,000 requests.

### Interpreting the results

The experiments demonstrate that individual optimizations do not necessarily produce a linear improvement in throughput.

For example, the V3 configuration recorded a higher peak HTTP request rate than the final V5 configuration. This is useful evidence of the trade-offs involved in changing queueing, buffering, memory allocation, database connection management, and persistence strategies.

The final V5 implementation sustained approximately 1,000+ transactions per second in the recorded tests. The 10,000-TPS objective remains an engineering target rather than an achieved benchmark.

---

## 4. Technology Stack

| Area | Technologies |
|---|---|
| Language | Java 21 |
| Web application | Jakarta Servlets |
| Application server | Apache Tomcat |
| Database | MySQL |
| Database access | JDBC |
| Connection pooling | Apache DBCP, HikariCP |
| Concurrency | Java Multithreading, LinkedBlockingQueue, custom bounded ring buffer |
| Persistence optimization | JDBC batching |
| Infrastructure | AWS EC2, AWS RDS |
| Benchmarking | ApacheBench |

---

## 5. Repository Contents


```text
HighConcurrenyFinTechEngine-TSRBank/
│
├── README.md
├── LICENSE
│
├── High concurrency fintech engine test logs.txt
│
├── V1_TSRBank.sql
├── V2_tsrbank.sql
│
├── V1_TSRBank.war
├── V2_TSRBank.war
├── V3_TSRBank.war
├── V3RDS_TSRBank.war
├── V4_RB_TSRBank.war
├── V4_RBZGC_TSRBank.war
├── V4_RBJB_TSRBank.war
└── V5_HCP_TSRBank.war
│
core-banking-code/ - it contains source code for the initial TSRBank servlet application.
│
low-latency-engine/ — it contains the successive high-concurrency implementations code, with the latest commit containing V5_HCP_TSRBank.
```

The WAR files represent different stages of the application's evolution. The benchmark log contains the recorded load-test observations and performance comparisons.

---

## 6. Key Engineering Learnings

This project provided practical experience investigating the relationship between concurrency, buffering, database performance, and infrastructure constraints.

Key takeaways include:

- Separating request reception from background transaction execution can change how an application behaves under concurrent load.
- Bounded queues provide explicit control over memory consumption and can introduce backpressure when consumers cannot keep up with producers.
- Connection pooling reduces connection-creation overhead, but pool configuration alone does not guarantee higher throughput.
- JDBC batching can reduce database round trips, although its benefit depends on the workload and database capacity.
- Object reuse can reduce allocation pressure, but does not automatically eliminate JVM garbage collection.
- A benchmark must distinguish HTTP request throughput from successfully completed and persisted financial transactions.
- Application-server limits, CPU, memory, and database resources all influence the performance ceiling.

---

## 7. Scope and Experimental Limitations

This is an experimental engineering and learning project, not a production banking platform.

- The 10,000-TPS figure is an engineering objective, not a measured result.
- The highest recorded HTTP request rate and the final V5 transaction-processing measurements belong to different configurations and should not be treated as equivalent metrics.
- The final V5 implementation does not provide the same file-backed recovery mechanism used in earlier V3/V4 experiments.
- The custom ring buffer is a synchronized producer-consumer implementation; it is not a lock-free LMAX Disruptor implementation.
- The experiments were conducted on constrained infrastructure and do not establish performance under larger production deployments.

---

## 8. Project Ownership

I designed and iteratively developed the transaction-processing architecture, implemented the different queueing and persistence approaches, configured the database connection strategies, and conducted the performance experiments.

The project reflects an engineering exploration of high-concurrency financial transaction processing, with an emphasis on measuring actual behaviour and understanding the trade-offs behind each optimization.
