---
topic_id: "JF-008"
title: "Immutability and defensive copying"
part: "01-java-fundamentals"
status: "Complete"
priority: "P0"
java_baseline: "Java 21"
last_reviewed: "2026-11-29"
tags:
  - java
  - interview-preparation
  - immutability
  - defensive-copy
  - records
---

# Immutability and defensive copying

> **Audience:** Java developer with 7–8 years of experience
> **Level:** Foundation → Internals → Senior engineering
> **Baseline:** Java 21 unless stated otherwise.

> **Topic ID:** JF-008
> **Status:** Complete
> **Priority:** P0

## 1. Learning objectives

After studying this topic, you should be able to:
- Distinguish immutable, effectively immutable, and unmodifiable values.
- Design immutable classes and records for Java 21.
- Perform defensive copies at object boundaries.
- Explain shallow versus deep copy behavior.
- Use immutability to improve concurrency and API correctness.

## 2. What and why

### 2.1 Definition

An **immutable object** cannot have observable state changed after construction. An **unmodifiable view** rejects modification through that view but may reveal state backed by another mutable object. An **effectively immutable** object may contain mutable internals that are never mutated after publication.

Defensive copying creates an independent representation of mutable input or output data so that another owner cannot change it unexpectedly.

### 2.2 Problem it solves

Immutable values reduce synchronization, accidental aliasing, race conditions, and invalid cached state. Defensive copying protects object invariants and ownership boundaries, especially when an object stores arrays, lists, maps, or custom mutable components.

### 2.3 When to use it

- Value objects such as money, dates, addresses, request snapshots, and configuration.
- Hash keys and cached keys.
- Public API inputs that must remain consistent throughout an operation.
- Records with immutable components or immutable snapshots.

### 2.4 When not to use it

- Frequently edited entity state where copy-on-write creates needless allocation.
- Very large mutable graphs where snapshot isolation is too expensive.
- APIs whose ownership contract intentionally transfers mutable objects and documents single-threaded use.

## 3. Core concepts and terminology

| Term | Explanation |
|---|---|
| Deep immutability | No reachable mutable state can change |
| Shallow immutability | The root object has no setters, but components may be mutable |
| Copy-on-write | Copy state only when a modification is made |
| Defensive copy | Copy input or output to protect encapsulated state |
| Unmodifiable view | Wrapper that rejects supported mutation operations |
| Snapshot | State captured at one point in time |

## 4. Internal working

### 4.1 Design rules

1. Make the class final when it must control its state and avoid subclass mutation.
2. Make fields private and final.
3. Do not expose mutable components directly.
4. Copy mutable constructor inputs.
5. Copy mutable output values or expose an unmodifiable view.
6. Prove that every reachable component is immutable or copied.

For Java 21, records provide a compact constructor and `final` component storage, but they do not make mutable component types immutable.

### 4.2 Copy strategy

```mermaid
flowchart LR
    I[Mutable input] --> C{Copy needed?}
    C -->|Yes| D[Defensive copy]
    C -->|No| T[Transfer or document ownership]
    D --> O[Immutable snapshot]
    O --> G[Mutable getter copy or immutable view]
```

### 4.3 Unmodifiable versus copied

`List.copyOf(elements)` and `Collections.unmodifiableList(elements)` differ in ownership:
- `List.copyOf` returns an unmodifiable list and may be backed by an implementation-specific copy or the source only if it already satisfies copy semantics.
- `Collections.unmodifiableList(elements)` creates a wrapper that prevents through-view mutation, but it may still reflect mutations to its backing list.

For a Java 21 immutable API, copy input with `List.copyOf`, then expose the unmodifiable copy. Do not rely on `Collections.unmodifiableList` around a caller-owned mutable list as a defensive copy.

## 5. Code examples

### 5.1 Minimal immutable record

```java
import java.time.Instant;
import java.util.List;
import java.util.Objects;

public record DeploymentSnapshot(
        String service,
        Instant deployedAt,
        List<String> regions
) {
    public DeploymentSnapshot {
        Objects.requireNonNull(service);
        Objects.requireNonNull(deployedAt);
        regions = List.copyOf(regions);
    }

    public static void main(String[] args) {
        DeploymentSnapshot snapshot = new DeploymentSnapshot(
                "payments",
                Instant.parse("2026-11-29T12:00:00Z"),
                List.of("eu-west", "ap-south")
        );

        System.out.println(snapshot);
        try {
            snapshot.regions().add("us-east");
        } catch (UnsupportedOperationException e) {
            System.out.println("regions are immutable");
        }
    }
}
```

**Expected output:**

```text
DeploymentSnapshot[service=payments, deployedAt=2026-11-29T12:00:00Z, regions=[eu-west, ap-south]]
regions are immutable
```

This is a snapshot of immutable components; `Instant` is immutable and `List.copyOf` rejects null entries and produces an unmodifiable list.

### 5.2 Defensive copying with mutable address

```java
import java.util.Objects;

public final class ImmutableCustomer {
    public static final class Address {
        private String city;

        public Address(String city) {
            this.city = Objects.requireNonNull(city);
        }

        public Address(Address other) {
            this.city = Objects.requireNonNull(other).city;
        }

        public void setCity(String city) {
            this.city = Objects.requireNonNull(city);
        }

        public String city() {
            return city;
        }
    }

    private final Address address;

    public ImmutableCustomer(Address address) {
        this.address = new Address(Objects.requireNonNull(address));
    }

    public Address address() {
        return new Address(address);
    }

    public static void main(String[] args) {
        Address input = new Address("Pune");
        ImmutableCustomer customer = new ImmutableCustomer(input);

        input.setCity("Mumbai");
        System.out.println("stored: " + customer.address().city());

        Address output = customer.address();
        output.setCity("Delhi");
        System.out.println("after output mutation: " + customer.address().city());
    }
}
```

**Expected output:**

```text
stored: Pune
after output mutation: Pune
```

Both the constructor and getter copy mutable `Address` state. Passing by reference does not remove the need for defensive copying; see [JF-005](05-pass-by-value.md).

### 5.3 Immutable value class

```java
import java.util.Objects;

public final class Money {
    private final String currency;
    private final long cents;

    public Money(String currency, long cents) {
        this.currency = Objects.requireNonNull(currency);
        this.cents = cents;
    }

    public Money plus(Money other) {
        Objects.requireNonNull(other);
        if (!currency.equals(other.currency)) {
            throw new IllegalArgumentException("currency mismatch");
        }
        return new Money(currency, Math.addExact(cents, other.cents));
    }

    public String currency() {
        return currency;
    }

    public long cents() {
        return cents;
    }

    @Override
    public boolean equals(Object other) {
        if (this == other) {
            return true;
        }
        if (!(other instanceof Money that)) {
            return false;
        }
        return cents == that.cents
                && currency.equals(that.currency);
    }

    @Override
    public int hashCode() {
        return Objects.hash(currency, cents);
    }

    @Override
    public String toString() {
        return cents + " " + currency;
    }

    public static void main(String[] args) {
        Money balance = new Money("USD", 12_000);
        Money fee = new Money("USD", 250);
        Money result = balance.plus(fee);

        System.out.println("balance: " + balance);
        System.out.println("fee: " + fee);
        System.out.println("result: " + result);
    }
}
```

**Expected output:**

```text
balance: 12000 USD
fee: 250 USD
result: 12250 USD
```

The operation returns a replacement rather than mutating state. Its equals/hash pair remains valid because both equality fields are final.

## 6. Performance and complexity

| Operation / scenario | Time complexity | Space complexity | Notes |
|---|---:|---:|---|
| Shallow immutable construction | O(k) fields | O(k) | k direct components |
| Array/list defensive copy | O(n) | O(n) | Required snapshot size |
| Deep defensive copy | O(n) plus graph traversal | O(n) or graph size | Cycles need design |
| Copy-on-write update | O(n) for copying structure | O(n) | Alternative: persistent structure |
| Unmodifiable view | O(1) setup | O(1) wrapper | Not necessarily a copy |

Assumptions should be explicit. “No copy” can be correct under a transfer-of-ownership contract, but it is not defensive safety.

## 7. Alternatives and comparisons

| Approach | External mutation blocked? | Space | Typical use |
|---|---|---|:|
| Truly immutable class | Yes | Per replacement | Value objects |
| Java record | If components are immutable or copied | Low | DTO/snapshot data |
| `List.copyOf` snapshot | Yes | Copy or implementation-specific | Constructor input |
| Unmodifiable wrapper | Through wrapper: yes | Wrapper only | View of privately owned list |
| Transfer ownership | No, but owner contract | None | Internal/mutable pipeline |

## 8. Senior engineering considerations

- **Performance and scalability:** Copies in hot paths can increase GC pressure. Use immutable snapshots, copy-on-write, or internal ownership only after measuring real access patterns.
- **Concurrency and thread safety:** Deep immutable graphs require no synchronization for reads and can be safely published through a stable reference. JMM safe publication still matters for references, such as constructor publication or final fields.
- **Failure modes:** A shallow copy can expose mutable nested state. An unmodifiable wrapper around caller-owned mutable state can change unexpectedly.
- **Observability and troubleshooting:** Snapshot class invariants and include snapshot versions or timestamps; avoid logging mutable secret state.
- **Security:** Copy configuration, credentials, and authorization snapshots only according to the security model. Zero mutable references to callers can reduce privilege escalation.
- **Maintainability and trade-offs:** Immutability makes state changes explicit, but excess copying and return-object allocation can burden throughput-sensitive code.

## 9. Common mistakes and misconceptions

1. A `private` field and no setter do not make a mutable object immutable.
2. `Collections.unmodifiableList` is not a defensive copy.
3. Records do not recursively freeze mutable components.
4. Getter exposure can allow mutation and break invariants.
5. Arrays and `Date`-like mutable components need explicit copy boundaries.
6. Immutability does not solve every concurrency problem, especially external resources or mutable shared dependencies.

## 10. Interview questions and answers

### Foundation
**Q1. What is immutability?**
**Answer:** After construction, no caller-observable state can change. A deeply immutable graph must contain immutable or no mutable reachable components.

### Intermediate
**Q2. What is the difference between an unmodifiable view and a defensive copy?**
**Answer:** An unmodifiable view rejects mutation through it but may reflect mutations through a backing reference. A defensive copy creates independent state and prevents mutations of the original copy from affecting this object.

### Advanced / internal working
**Q3. How can a Java record be shallowly immutable?**
**Answer:** Record components and references are controlled by generated accessors and the record is final, but if a component is a mutable list or custom mutable object, it can still change. The compact constructor and accessor strategy must copy or validate the whole object graph.

**Follow-up:** Does `List.copyOf` make a record deeply immutable?
**Answer:** It makes the list component and its elements immutable as a snapshot, assuming the elements are immutable. It does not make unrelated mutable objects reachable from the record's other fields immutable.

### Scenario-based
**Q4. An API constructor stores a caller-provided array and later returns it. What can go wrong?**
**Answer:** The caller can mutate the array after construction, changing the object's invariant. The object can mutate or leak state through the getter. The fix is to copy in the constructor and copy or expose an immutable view in getters.

**Follow-up:** Is array `clone` sufficient?
**Answer:** It is sufficient for a one-dimensional primitive or reference array only if referenced elements are immutable or also copied. `clone` is shallow and creates no deep copies.

### Scenario-based
**Q5. An immutable object is published to multiple threads. Are reads automatically safe?**
**Answer:** Properly constructed immutable state can be safely shared, but the reference must also be safely published. Constructors that publish `this` before completion or unsynchronized reference publication can expose partial state. Final fields help with JMM construction guarantees when properly published.

### Foundation
**Q6. Should every entity be immutable?**
**Answer:** No. Long-lived JPA entities and domain aggregates often need controlled mutation. A senior design uses immutable value objects within mutable entities and separates snapshots or request DTOs where immutability gives a stronger benefit.

## 11. Follow-up questions

| Main question | Likely follow-up | What interviewer is testing |
|---|---|---|
| How do immutable classes work? | How do fields and components escape? | Construction and encapsulation |
| What makes a defensive copy necessary? | Why is pass-by-value insufficient? | Aliasing |
| Is `List.copyOf` a copy? | Which mutability semantics does it provide? | API knowledge |
| Why copy-on-write? | What is the allocation cost? | Performance trade-offs |
| When should entities mutate? | How would you isolate value objects? | Domain design |

## 12. Interview-ready explanation

### 30-second answer

Immutability means state cannot change after publication. Records and final classes are useful, but mutable components still need copying or immutable types. Defensive copies protect constructor input and getters from aliasing.

### 2-minute answer

An immutable object has no observable mutation after construction. In Java 21, final fields and records help, but a record with a mutable list or nested mutable object is only shallowly immutable. Copy mutable inputs in constructors and avoid exposing mutable getters. `List.copyOf` provides an unmodifiable snapshot, while `Collections.unmodifiableList` only creates a wrapper. Immutability supports thread safety and stable equality/hash keys, but deep copying can increase allocation and latency. The design should balance ownership, access frequency, and consistency requirements.

### Deep-dive answer

Define the graph, not just the root. Make the class final, fields final and private, copy arrays and collections, deep-copy mutable components or convert them to immutable value types, and guard getters and builder-to-snapshot transitions. Records help but their generated accessor and constructor semantics are shallow. Underpass-by-value, references are copied without copying objects, so aliasing is still possible. Use immutable snapshots for cache/config/request data and controlled mutation for entities. Consider copy-on-write and persistent structures when snapshot copying is expensive. Java's final fields and safe publication aid thread visibility, while external mutable resources remain outside the guarantee.

## 13. Quick revision

- Immutable: no observable state changes after construction.
- Record: final component storage, but not automatically deeply immutable.
- `List.copyOf`: snapshot/unmodifiable in Java collections semantics.
- Unmodifiable view: wrapper, not necessarily an independent copy.
- Copy constructor inputs and getters for mutable components.
- Immutability improves equality, caching, and concurrency, but copying has costs.

## 14. Practice tasks

- [ ] Convert a mutable DTO to an immutable record and identify required component copies.
- [ ] Replace an unmodifiable wrapper around caller-owned mutable state with `List.copyOf`.
- [ ] Create a value class with final fields and implement equals/hashCode.
- [ ] Prove constructor and getter alias behavior with a test.
- [ ] Explain copy-on-write in a cache or configuration service.

## 15. References

| Source | What it verifies | Version / date checked |
|---|---|---|
| [JLS 8.10 Record Classes](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html#jls-8.10) | Record component and final-component semantics | Java SE 21 — checked 2026-11-29 |
| [Java 21 `List.copyOf`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html#copyOf(java.util.Collection)) | Unmodifiable snapshot/copy behavior | Java SE 21 API — checked 2026-11-29 |
| [Java 21 `Collections.unmodifiableList`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Collections.html#unmodifiableList(java.util.List)) | View behavior and backing-list relationship | Java SE 21 API — checked 2026-11-29 |
| [JLS 17.5 final Field Semantics](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html#jls-17.5) | Final-field and safe publication-related semantics | Java SE 21 — checked 2026-11-29 |

## 16. Verification

- Record and final-field semantics follow the Java SE 21 language specification.
- Copy versus view behavior follows Java 21 collection API documentation.
- The JMM discussion distinguishes final-field/safe-publication guarantees from implementation-specific publication bugs.
- Verified for Java SE 21 assumptions on 2026-11-29.

## 17. Open questions / items to verify

- None. Immutability and defensive-copy behavior in this chapter follows Java SE 21 language and API specifications.
