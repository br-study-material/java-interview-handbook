# Book Structure and Master Syllabus

**Audience:** Java developer with 7–8 years of experience  
**Primary coding baseline:** Java 21 LTS  
**Coverage:** Core Java, Spring, backend engineering, distributed systems, databases, system design, DSA and senior-level interviews.

## Priority legend
- **P0:** Essential for senior Java/backend interviews.
- **P1:** Important and commonly useful.
- **P2:** Role-dependent or specialist depth.

## 00 — Interview Foundation

| ID | Topic | Canonical file | Priority | Status |
|---|---|---|---|---|
| IF-001 | Senior interview preparation strategy | `00-interview-foundation/01-interview-strategy.md` | P1 | Not started |
| IF-002 | Resume and project deep-dive preparation | `00-interview-foundation/02-project-deep-dive.md` | P0 | Not started |
| IF-003 | Technical communication and trade-offs | `00-interview-foundation/03-technical-communication.md` | P1 | Not started |

## 01 — Java Fundamentals

| ID | Topic | Canonical file | Priority | Status |
|---|---|---|---|---|
| JF-001 | Java platform, JDK, JRE and JVM | `01-java-fundamentals/01-java-platform-jdk-jre-jvm.md` | P0 | In progress |
| JF-002 | Compilation and execution lifecycle | `01-java-fundamentals/02-compilation-and-execution.md` | P0 | Not started |
| JF-003 | Primitive types, wrappers and conversions | `01-java-fundamentals/03-types-and-conversions.md` | P0 | Not started |
| JF-004 | Operators, control flow and loops | `01-java-fundamentals/04-control-flow.md` | P1 | Not started |
| JF-005 | Java is pass-by-value | `01-java-fundamentals/05-pass-by-value.md` | P0 | Not started |
| JF-006 | ==, equals() and object equality | `01-java-fundamentals/06-equality.md` | P0 | Not started |
| JF-007 | hashCode() contract | `01-java-fundamentals/07-hashcode-contract.md` | P0 | Not started |
| JF-008 | Immutability and defensive copying | `01-java-fundamentals/08-immutability.md` | P0 | Not started |

## 02 — OOP and Language Design

| ID | Topic | Canonical file | Priority | Status |
|---|---|---|---|---|
| OOP-001 | Classes, objects and constructors | `02-oop-and-language-design/01-classes-objects-constructors.md` | P0 | Not started |
| OOP-002 | Four OOP pillars | `02-oop-and-language-design/02-oop-pillars.md` | P0 | Not started |
| OOP-003 | Overloading, overriding and dynamic dispatch | `02-oop-and-language-design/03-overloading-overriding-dispatch.md` | P0 | Not started |
| OOP-004 | Interfaces, abstract classes and composition | `02-oop-and-language-design/04-interfaces-abstract-classes-composition.md` | P0 | Not started |
| OOP-005 | Access modifiers, static, final and initialization | `02-oop-and-language-design/05-modifiers-and-initialization.md` | P0 | Not started |
| OOP-006 | Nested, inner, local and anonymous classes | `02-oop-and-language-design/06-nested-classes.md` | P2 | Not started |

## 03 — Core Java APIs

| ID | Topic | Canonical file | Priority | Status |
|---|---|---|---|---|
| API-001 | String and String Pool | `03-core-java-apis/01-string-and-string-pool.md` | P0 | Not started |
| API-002 | StringBuilder and StringBuffer | `03-core-java-apis/02-stringbuilder-stringbuffer.md` | P0 | Not started |
| API-003 | Object class methods | `03-core-java-apis/03-object-class.md` | P1 | Not started |
| API-004 | Math, BigInteger and BigDecimal | `03-core-java-apis/04-numeric-apis.md` | P1 | Not started |
| API-005 | Date and Time API | `03-core-java-apis/05-date-time-api.md` | P1 | Not started |

## 04 — Collections Framework

| ID | Topic | Canonical file | Priority | Status |
|---|---|---|---|---|
| COL-001 | Collections architecture and hierarchy | `04-collections-framework/01-collections-overview.md` | P0 | Not started |
| COL-002 | List, Set, Queue and Deque contracts | `04-collections-framework/02-core-interfaces.md` | P0 | Not started |
| COL-003 | ArrayList internals | `04-collections-framework/03-arraylist-internals.md` | P0 | Not started |
| COL-004 | LinkedList internals | `04-collections-framework/04-linkedlist-internals.md` | P1 | Not started |
| COL-005 | HashSet, LinkedHashSet and TreeSet | `04-collections-framework/05-set-implementations.md` | P0 | Not started |
| COL-006 | HashMap internals | `04-collections-framework/06-hashmap-internals.md` | P0 | Not started |
| COL-007 | LinkedHashMap and TreeMap | `04-collections-framework/07-linkedhashmap-treemap.md` | P1 | Not started |
| COL-008 | Hashtable and legacy collections | `04-collections-framework/08-legacy-collections.md` | P2 | Not started |
| COL-009 | ConcurrentHashMap internals | `04-collections-framework/09-concurrenthashmap.md` | P0 | Not started |
| COL-010 | Iterator, fail-fast and weakly consistent behavior | `04-collections-framework/10-iterators.md` | P0 | Not started |
| COL-011 | Comparable and Comparator | `04-collections-framework/11-comparable-comparator.md` | P1 | Not started |
| COL-012 | Collection selection and complexity | `04-collections-framework/12-selection-and-complexity.md` | P0 | Not started |

## 05 — Modern Java Features

| ID | Topic | Canonical file | Priority | Status |
|---|---|---|---|---|
| MOD-001 | Java 8 and functional programming overview | `05-java-modern-features/01-java8-overview.md` | P0 | Not started |
| MOD-002 | Functional interfaces and lambdas | `05-java-modern-features/02-functional-interfaces-lambdas.md` | P0 | Not started |
| MOD-003 | Method references | `05-java-modern-features/03-method-references.md` | P1 | Not started |
| MOD-004 | Stream API and execution | `05-java-modern-features/04-stream-api.md` | P0 | Not started |
| MOD-005 | Collectors, grouping and reduction | `05-java-modern-features/05-collectors.md` | P0 | Not started |
| MOD-006 | Optional | `05-java-modern-features/06-optional.md` | P0 | Not started |
| MOD-007 | Default and static interface methods | `05-java-modern-features/07-interface-evolution.md` | P1 | Not started |
| MOD-008 | Java 9–17 features | `05-java-modern-features/08-java9-to17.md` | P1 | Not started |
| MOD-009 | Java 18–21: records, sealed types and pattern matching | `05-java-modern-features/09-java18-to21.md` | P0 | Not started |
| MOD-010 | Virtual threads and concurrency evolution | `05-java-modern-features/10-virtual-threads.md` | P0 | Not started |

## 06 — Exception Handling

| ID | Topic | Canonical file | Priority | Status |
|---|---|---|---|---|
| EX-001 | Exception hierarchy and checked vs unchecked | `06-exception-handling/01-exception-hierarchy.md` | P0 | Not started |
| EX-002 | try/catch/finally and try-with-resources | `06-exception-handling/02-exception-handling-flow.md` | P0 | Not started |
| EX-003 | Custom exceptions and exception design | `06-exception-handling/03-custom-exceptions.md` | P1 | Not started |
| EX-004 | Enterprise exception handling | `06-exception-handling/04-enterprise-exception-handling.md` | P0 | Not started |

## 07 — Concurrency and Multithreading

| ID | Topic | Canonical file | Priority | Status |
|---|---|---|---|---|
| CON-001 | Process, thread and thread lifecycle | `07-concurrency-and-multithreading/01-thread-fundamentals.md` | P0 | Not started |
| CON-002 | Runnable, Callable and thread creation | `07-concurrency-and-multithreading/02-runnable-callable.md` | P0 | Not started |
| CON-003 | Synchronization and intrinsic locks | `07-concurrency-and-multithreading/03-synchronization.md` | P0 | Not started |
| CON-004 | volatile, visibility and happens-before | `07-concurrency-and-multithreading/04-volatile-memory-model.md` | P0 | Not started |
| CON-005 | Atomic classes and CAS | `07-concurrency-and-multithreading/05-atomics-cas.md` | P0 | Not started |
| CON-006 | Locks, ReentrantLock and conditions | `07-concurrency-and-multithreading/06-locks.md` | P0 | Not started |
| CON-007 | ExecutorService and thread pools | `07-concurrency-and-multithreading/07-executors-thread-pools.md` | P0 | Not started |
| CON-008 | CompletableFuture | `07-concurrency-and-multithreading/08-completablefuture.md` | P0 | Not started |
| CON-009 | Concurrent collections and blocking queues | `07-concurrency-and-multithreading/09-concurrent-collections.md` | P0 | Not started |
| CON-010 | Deadlocks, starvation and race conditions | `07-concurrency-and-multithreading/10-concurrency-failures.md` | P0 | Not started |
| CON-011 | Java Memory Model | `07-concurrency-and-multithreading/11-java-memory-model.md` | P0 | Not started |

## 08 — JVM, Memory and Garbage Collection

| ID | Topic | Canonical file | Priority | Status |
|---|---|---|---|---|
| JVM-001 | JVM architecture and runtime data areas | `08-jvm-memory-and-gc/01-jvm-architecture.md` | P0 | Not started |
| JVM-002 | Class loading, linking and initialization | `08-jvm-memory-and-gc/02-class-loading.md` | P0 | Not started |
| JVM-003 | Heap, stack, metaspace and memory allocation | `08-jvm-memory-and-gc/03-memory-areas.md` | P0 | Not started |
| JVM-004 | Garbage collection fundamentals | `08-jvm-memory-and-gc/04-garbage-collection.md` | P0 | Not started |
| JVM-005 | G1, ZGC and collector selection | `08-jvm-memory-and-gc/05-gc-collectors.md` | P1 | Not started |
| JVM-006 | JIT compilation and runtime optimization | `08-jvm-memory-and-gc/06-jit-compilation.md` | P1 | Not started |
| JVM-007 | Memory leaks, heap dumps and troubleshooting | `08-jvm-memory-and-gc/07-memory-troubleshooting.md` | P0 | Not started |

## 09 — I/O, NIO and Serialization

| ID | Topic | Canonical file | Priority | Status |
|---|---|---|---|---|
| IO-001 | Java I/O streams and readers/writers | `09-io-nio-and-serialization/01-java-io.md` | P1 | Not started |
| IO-002 | NIO buffers, channels and selectors | `09-io-nio-and-serialization/02-java-nio.md` | P1 | Not started |
| IO-003 | Serialization and deserialization | `09-io-nio-and-serialization/03-serialization.md` | P2 | Not started |

## 10 — Reflection, Annotations and Generics

| ID | Topic | Canonical file | Priority | Status |
|---|---|---|---|---|
| LANG-001 | Generics, bounds and type erasure | `10-reflection-annotations-and-generics/01-generics.md` | P0 | Not started |
| LANG-002 | Reflection API and use cases | `10-reflection-annotations-and-generics/02-reflection.md` | P1 | Not started |
| LANG-003 | Annotations and annotation processing | `10-reflection-annotations-and-generics/03-annotations.md` | P1 | Not started |

## 11 — Design Principles and Patterns

| ID | Topic | Canonical file | Priority | Status |
|---|---|---|---|---|
| DP-001 | SOLID principles | `11-design-principles-and-patterns/01-solid.md` | P0 | Not started |
| DP-002 | Composition, coupling and cohesion | `11-design-principles-and-patterns/02-composition-coupling-cohesion.md` | P0 | Not started |
| DP-003 | Creational design patterns | `11-design-principles-and-patterns/03-creational-patterns.md` | P1 | Not started |
| DP-004 | Structural design patterns | `11-design-principles-and-patterns/04-structural-patterns.md` | P1 | Not started |
| DP-005 | Behavioral design patterns | `11-design-principles-and-patterns/05-behavioral-patterns.md` | P1 | Not started |
| DP-006 | Enterprise patterns and dependency injection | `11-design-principles-and-patterns/06-enterprise-patterns.md` | P1 | Not started |

## 12 — Spring Framework and Spring Boot

| ID | Topic | Canonical file | Priority | Status |
|---|---|---|---|---|
| SPR-001 | Spring ecosystem and modules | `12-spring-framework-and-spring-boot/01-spring-overview.md` | P0 | Not started |
| SPR-002 | IoC container, BeanFactory and ApplicationContext | `12-spring-framework-and-spring-boot/02-ioc-container.md` | P0 | Not started |
| SPR-003 | Dependency injection and bean lifecycle | `12-spring-framework-and-spring-boot/03-di-and-bean-lifecycle.md` | P0 | Not started |
| SPR-004 | Bean scopes, configuration and profiles | `12-spring-framework-and-spring-boot/04-beans-scopes-profiles.md` | P0 | Not started |
| SPR-005 | Spring Boot auto-configuration internals | `12-spring-framework-and-spring-boot/05-auto-configuration.md` | P0 | Not started |
| SPR-006 | Starters, embedded servers and application startup | `12-spring-framework-and-spring-boot/06-boot-startup.md` | P1 | Not started |
| SPR-007 | AOP and proxy mechanisms | `12-spring-framework-and-spring-boot/07-aop-proxies.md` | P0 | Not started |

## 13 — Spring Web, Security and Data

| ID | Topic | Canonical file | Priority | Status |
|---|---|---|---|---|
| WEB-001 | Spring MVC request lifecycle and DispatcherServlet | `13-spring-web-security-and-data/01-spring-mvc-request-flow.md` | P0 | Not started |
| WEB-002 | REST API design and HTTP semantics | `13-spring-web-security-and-data/02-rest-api-design.md` | P0 | Not started |
| WEB-003 | Validation, exception handling and API errors | `13-spring-web-security-and-data/03-validation-and-errors.md` | P0 | Not started |
| WEB-004 | Spring Security architecture and filter chain | `13-spring-web-security-and-data/04-spring-security.md` | P0 | Not started |
| WEB-005 | Authentication, authorization, JWT and OAuth2 | `13-spring-web-security-and-data/05-auth-jwt-oauth2.md` | P0 | Not started |
| WEB-006 | Spring Data repositories and pagination | `13-spring-web-security-and-data/06-spring-data.md` | P0 | Not started |

## 14 — Hibernate, JPA and Transactions

| ID | Topic | Canonical file | Priority | Status |
|---|---|---|---|---|
| JPA-001 | JPA architecture and entity lifecycle | `14-hibernate-jpa-and-transactions/01-jpa-overview-entity-lifecycle.md` | P0 | Not started |
| JPA-002 | Entity relationships and mappings | `14-hibernate-jpa-and-transactions/02-entity-relationships.md` | P0 | Not started |
| JPA-003 | Fetch types, N+1 and query optimization | `14-hibernate-jpa-and-transactions/03-fetching-and-n-plus-one.md` | P0 | Not started |
| JPA-004 | Persistence context, dirty checking and caching | `14-hibernate-jpa-and-transactions/04-persistence-context.md` | P0 | Not started |
| JPA-005 | Spring transactions and propagation | `14-hibernate-jpa-and-transactions/05-transactions-propagation.md` | P0 | Not started |
| JPA-006 | Isolation, locking and optimistic/pessimistic concurrency | `14-hibernate-jpa-and-transactions/06-isolation-and-locking.md` | P0 | Not started |

## 15 — SQL and Databases

| ID | Topic | Canonical file | Priority | Status |
|---|---|---|---|---|
| DB-001 | Relational fundamentals and normalization | `15-sql-and-databases/01-relational-fundamentals.md` | P0 | Not started |
| DB-002 | Joins, subqueries, CTEs and window functions | `15-sql-and-databases/02-sql-querying.md` | P0 | Not started |
| DB-003 | Indexes and query execution plans | `15-sql-and-databases/03-indexing-and-query-plans.md` | P0 | Not started |
| DB-004 | ACID, isolation levels and locking | `15-sql-and-databases/04-acid-isolation-locking.md` | P0 | Not started |
| DB-005 | Connection pooling and database performance | `15-sql-and-databases/05-connection-pooling-performance.md` | P1 | Not started |
| DB-006 | NoSQL and MongoDB fundamentals | `15-sql-and-databases/06-nosql-mongodb.md` | P1 | Not started |

## 16 — Microservices and Distributed Systems

| ID | Topic | Canonical file | Priority | Status |
|---|---|---|---|---|
| MS-001 | Monolith vs microservices and decomposition | `16-microservices-and-distributed-systems/01-architecture-and-decomposition.md` | P0 | Not started |
| MS-002 | API Gateway, discovery and configuration | `16-microservices-and-distributed-systems/02-gateway-discovery-config.md` | P0 | Not started |
| MS-003 | Synchronous and asynchronous communication | `16-microservices-and-distributed-systems/03-service-communication.md` | P0 | Not started |
| MS-004 | Resilience, retries, timeouts and circuit breakers | `16-microservices-and-distributed-systems/04-resilience-patterns.md` | P0 | Not started |
| MS-005 | Saga, outbox and distributed transactions | `16-microservices-and-distributed-systems/05-distributed-transactions.md` | P0 | Not started |
| MS-006 | Idempotency, consistency and distributed locking | `16-microservices-and-distributed-systems/06-idempotency-consistency-locking.md` | P0 | Not started |
| MS-007 | Service security and observability | `16-microservices-and-distributed-systems/07-security-observability.md` | P0 | Not started |

## 17 — Kafka and Messaging

| ID | Topic | Canonical file | Priority | Status |
|---|---|---|---|---|
| KAF-001 | Messaging concepts and Kafka architecture | `17-kafka-and-messaging/01-kafka-architecture.md` | P0 | Not started |
| KAF-002 | Topics, partitions, offsets and replication | `17-kafka-and-messaging/02-topics-partitions-replication.md` | P0 | Not started |
| KAF-003 | Producers, consumers and consumer groups | `17-kafka-and-messaging/03-producers-consumers.md` | P0 | Not started |
| KAF-004 | Delivery semantics, ordering and retries | `17-kafka-and-messaging/04-delivery-semantics.md` | P0 | Not started |
| KAF-005 | Kafka transactions, idempotence and DLQ | `17-kafka-and-messaging/05-transactions-idempotence-dlq.md` | P1 | Not started |
| KAF-006 | Spring Kafka implementation and operations | `17-kafka-and-messaging/06-spring-kafka.md` | P0 | Not started |

## 18 — Redis and Caching

| ID | Topic | Canonical file | Priority | Status |
|---|---|---|---|---|
| RED-001 | Caching fundamentals and strategies | `18-redis-and-caching/01-caching-fundamentals.md` | P0 | Not started |
| RED-002 | Redis data structures and internals | `18-redis-and-caching/02-redis-data-structures.md` | P0 | Not started |
| RED-003 | Cache consistency, eviction and invalidation | `18-redis-and-caching/03-cache-consistency-eviction.md` | P0 | Not started |
| RED-004 | Spring Cache and Redis integration | `18-redis-and-caching/04-spring-cache-redis.md` | P1 | Not started |

## 19 — System Design

| ID | Topic | Canonical file | Priority | Status |
|---|---|---|---|---|
| SD-001 | System design interview framework | `19-system-design/01-interview-framework.md` | P0 | Not started |
| SD-002 | Requirements, capacity estimation and APIs | `19-system-design/02-requirements-capacity-apis.md` | P0 | Not started |
| SD-003 | Scalability, availability and reliability | `19-system-design/03-scalability-availability.md` | P0 | Not started |
| SD-004 | Load balancing, caching and CDN | `19-system-design/04-load-balancing-caching-cdn.md` | P0 | Not started |
| SD-005 | Data partitioning, replication and consistency | `19-system-design/05-data-distribution.md` | P0 | Not started |
| SD-006 | Case study: URL shortener | `19-system-design/06-url-shortener.md` | P1 | Not started |
| SD-007 | Case study: notification system | `19-system-design/07-notification-system.md` | P0 | Not started |
| SD-008 | Case study: order/payment platform | `19-system-design/08-order-payment-platform.md` | P0 | Not started |

## 20 — Testing and Code Quality

| ID | Topic | Canonical file | Priority | Status |
|---|---|---|---|---|
| TST-001 | Unit testing and JUnit 5 | `20-testing-and-code-quality/01-junit.md` | P0 | Not started |
| TST-002 | Mockito, stubbing and verification | `20-testing-and-code-quality/02-mockito.md` | P0 | Not started |
| TST-003 | Integration testing and Testcontainers | `20-testing-and-code-quality/03-integration-testing.md` | P1 | Not started |
| TST-004 | Code review, clean code and refactoring | `20-testing-and-code-quality/04-code-quality.md` | P0 | Not started |

## 21 — Cloud, DevOps and Observability

| ID | Topic | Canonical file | Priority | Status |
|---|---|---|---|---|
| OPS-001 | Docker images, containers and networking | `21-cloud-devops-and-observability/01-docker.md` | P0 | Not started |
| OPS-002 | Kubernetes architecture and workloads | `21-cloud-devops-and-observability/02-kubernetes.md` | P1 | Not started |
| OPS-003 | AWS services for Java backend engineers | `21-cloud-devops-and-observability/03-aws-for-backend.md` | P1 | Not started |
| OPS-004 | CI/CD pipelines and deployment strategies | `21-cloud-devops-and-observability/04-cicd.md` | P1 | Not started |
| OPS-005 | Logging, metrics, tracing and alerting | `21-cloud-devops-and-observability/05-observability.md` | P0 | Not started |

## 22 — Data Structures and Algorithms

| ID | Topic | Canonical file | Priority | Status |
|---|---|---|---|---|
| DSA-001 | Complexity analysis and problem solving | `22-dsa-and-coding/01-complexity-and-problem-solving.md` | P0 | Not started |
| DSA-002 | Arrays and strings | `22-dsa-and-coding/02-arrays-strings.md` | P0 | Not started |
| DSA-003 | Hashing and frequency patterns | `22-dsa-and-coding/03-hashing.md` | P0 | Not started |
| DSA-004 | Two pointers and sliding window | `22-dsa-and-coding/04-two-pointers-sliding-window.md` | P0 | Not started |
| DSA-005 | Linked lists | `22-dsa-and-coding/05-linked-lists.md` | P0 | Not started |
| DSA-006 | Stacks and queues | `22-dsa-and-coding/06-stacks-queues.md` | P0 | Not started |
| DSA-007 | Binary search and sorting | `22-dsa-and-coding/07-searching-sorting.md` | P0 | Not started |
| DSA-008 | Trees, BST and heaps | `22-dsa-and-coding/08-trees-heaps.md` | P0 | Not started |
| DSA-009 | Graphs | `22-dsa-and-coding/09-graphs.md` | P1 | Not started |
| DSA-010 | Recursion and backtracking | `22-dsa-and-coding/10-recursion-backtracking.md` | P1 | Not started |
| DSA-011 | Dynamic programming | `22-dsa-and-coding/11-dynamic-programming.md` | P1 | Not started |
| DSA-012 | Java coding and output questions | `22-dsa-and-coding/12-java-coding-interview-set.md` | P0 | Not started |

## 23 — Senior Engineer Scenarios

| ID | Topic | Canonical file | Priority | Status |
|---|---|---|---|---|
| SEN-001 | Production incident and debugging scenarios | `23-senior-engineer-scenarios/01-production-debugging.md` | P0 | Not started |
| SEN-002 | Performance and scalability scenarios | `23-senior-engineer-scenarios/02-performance-scenarios.md` | P0 | Not started |
| SEN-003 | Architecture decisions and trade-offs | `23-senior-engineer-scenarios/03-architecture-decisions.md` | P0 | Not started |
| SEN-004 | Ownership, mentoring and technical leadership | `23-senior-engineer-scenarios/04-leadership-and-ownership.md` | P1 | Not started |

## 24 — Mock Interviews

| ID | Topic | Canonical file | Priority | Status |
|---|---|---|---|---|
| MOCK-001 | Core Java senior-level mock interview | `24-mock-interviews/01-core-java-mock.md` | P0 | Not started |
| MOCK-002 | Spring and microservices mock interview | `24-mock-interviews/02-spring-microservices-mock.md` | P0 | Not started |
| MOCK-003 | System design mock interview | `24-mock-interviews/03-system-design-mock.md` | P0 | Not started |
| MOCK-004 | Project and behavioral mock interview | `24-mock-interviews/04-project-behavioral-mock.md` | P1 | Not started |

## Registry maintenance rules

- Keep topic IDs unique and stable.
- Add new topics under the most relevant part.
- Do not create duplicate canonical explanations.
- Update this registry when a file is added, renamed or moved.
- Use only `Not started`, `In progress`, `Review` or `Complete`.
- Mark a topic `Complete` only after it passes the quality gate in `AI_INSTRUCTIONS.md`.
