---
topic_id: "JF-006"
title: "==, equals() and object equality"
part: "01-java-fundamentals"
status: "Complete"
priority: "P0"
java_baseline: "Java 21"
last_reviewed: "2026-11-29"
tags:
  - java
  - interview-preparation
  - equality
  - equals
---

# ==, equals() and object equality

> **Audience:** Java developer with 7–8 years of experience
> **Level:** Foundation → Internals → Senior engineering
> **Baseline:** Java 21 unless stated otherwise.

> **Topic ID:** JF-006
> **Status:** Complete
> **Priority:** P0

## 1. Learning objectives

After studying this topic, you should be able to:
- Distinguish `==` for primitives and references.
- Explain `Object.equals` contracts and the role of `hashCode`.
- Implement equality for final classes and modern Java records.
- Recognize symmetric, transitive, and subclass-equality problems.
- Choose identity, value, or domain-key equality deliberately.

## 2. What and why

### 2.1 Definition

Java has two distinct equality mechanisms:
- `==` compares primitive values or reference identity.
- `equals(Object)` is a virtual method that may implement value equality. It defaults to `Object.equals`, which is identity equality.

For reference variables `a == b`, Java checks whether both contain the same reference value. It does not inspect an object's fields. `a.equals(b)` asks the object's implementation to decide whether `b` represents an equal value or identity.

### 2.2 Problem it solves

Applications need reliable meanings of equality in collections, APIs, caches, and event or entity deduplication. The chosen meaning controls whether two separate objects can represent the same value.

### 2.3 When to use it

- Use records or explicit value types for immutable data that should compare by value.
- Override `equals` and `hashCode` together for objects used as `HashMap` keys or `HashSet` elements.
- Rely on identity only for classes that should remain distinct despite field values.

### 2.4 When not to use it

- Do not override `equals` only to “compare everything”; domain identity may be narrower.
- Do not put mutable entity data behind value equality for collection keys.
- Do not compare floating-point values for exact sameness unless the domain requires it.

## 3. Core concepts and terminology

| Term | Explanation |
|---|---|
| Identity equality | Two references identify the same object |
| Value equality | Different objects can represent the same value |
| Equivalence relation | Equals must be reflexive, symmetric, transitive, and consistent |
| `null` result | `x.equals(y)` may only return false from a valid implementation when y is null |
| Domain key | Stable field(s) that uniquely represent the object in its domain |
| Hash contract | Equal objects must return the same hash; see [JF-007](07-hashcode-contract.md) |

## 4. Internal working

### 4.1 `==`

The JLS defines `==` separately for numeric primitives and references:
- Numeric primitive operands are numerically compared, with widening/narrowing rules used as specified.
- Reference operands are compared for whether they refer to the same object or both are `null`.
- String `==` does not compare content.

```java
String poolValue = "java";
String newValue = new String("java");
System.out.println(poolValue == newValue);       // false
System.out.println(poolValue.equals(newValue)); // true
```

The first output is normally false, and `equals` may be true. Do not rely on string interning or allocation behavior.

### 4.2 Contract rules

For any non-null `a`, `b`, and `c`, `a.equals(...)` must remain a proper equivalence relation:

| Property | Requirement |
|---|---|
| Reflexive | `a.equals(a)` is true |
| Symmetric | `a.equals(b)` implies `b.equals(a)` |
| Transitive | `a.equals(b)` and `b.equals(c)` imply `a.equals(c)` |
| Consistent | Repeated calls give the same result while state is unchanged |
| Null | `a.equals(null)` is false |

### 4.3 Subclasses and symmetry

An ordinary `instanceof` equality implementation can be asymmetric with subclasses. A final value class has a simple implementation:

```java
if (!(other instanceof Money)) return false;
```

In a hierarchy, the JLS and `Object` contract do not mandate a common solution. Prefer composition/final value types or a documented class-based contract. Calling `getClass() == other.getClass()` is symmetric but prevents equal subclasses, while `instanceof` can violate symmetry depending on subclass overrides.

## 5. Code examples

### 5.1 Minimal example

```java
public final class EqualityDemo {
    public static void main(String[] args) {
        String first = "java";
        String second = new String("java");

        System.out.println("first == second: " + (first == second));
        System.out.println("first.equals(second): " + first.equals(second));

        String alias = first;
        System.out.println("first == alias: " + (first == alias));
    }
}
```

**Expected output:**

```text
first == second: false
first.equals(second): true
first == alias: true
```

This example separates identical references from equal value strings. `alias` contains the same reference value as `first`, so `==` is true. `second` contains a different reference value even though its text is equal, so `==` is false and `equals` is true. Wrapper `==` behavior is guaranteed only for the Java-specified small-value cache range, and its identity behavior outside that range must not be used as value equality. Use primitive or equals-based value comparisons instead.

### 5.2 Record and custom value equality

Records supply `equals`, `hashCode`, and `toString` for their component values. The generated `equals` requires the same record class and compares components by `Objects.equals` semantics.

```java
import java.util.Objects;

public final class EqualityApplication {
    public record TenantAccountKey(String tenantId, long accountId) {
        public TenantAccountKey {
            Objects.requireNonNull(tenantId, "tenantId");
            if (tenantId.isBlank()) {
                throw new IllegalArgumentException("tenantId must not be blank");
            }
        }
    }

    public static void main(String[] args) {
        TenantAccountKey first = new TenantAccountKey("acme", 42);
        TenantAccountKey duplicate = new TenantAccountKey("acme", 42);

        System.out.println("==: " + (first == duplicate));
        System.out.println("equals: " + first.equals(duplicate));
        System.out.println("Objects.equals: " + Objects.equals(first, duplicate));
    }
}
```

**Expected output:**

```text
==: false
equals: true
Objects.equals: true
```

### 5.3 Implementing equality manually

Use this shape for a final value class:

```java
import java.util.Objects;

public final class Money {
    private final String currency;
    private final long cents;

    public Money(String currency, long cents) {
        this.currency = Objects.requireNonNull(currency);
        this.cents = cents;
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

    public static void main(String[] args) {
        Money usd = new Money("USD", 1_200);
        Money duplicate = new Money("USD", 1_200);
        System.out.println(usd.equals(duplicate));
        System.out.println(usd.hashCode() == duplicate.hashCode());
    }
}
```

**Expected output:**

```text
true
true
```

This implementation is a complete Java 21 class. Equal values have equal hash codes; see [JF-007](07-hashcode-contract.md) for why that is necessary and how to design stronger hashes.

## 6. Performance and complexity

| Operation / scenario | Time complexity | Space complexity | Notes |
|---|---:|---:|---|
| `==` reference comparison | O(1) | O(1) | No field traversal |
| Primitive wrapper `equals` | O(1) | O(1) | Use primitives or wrappers deliberately |
| Field-by-field `equals` | O(k) | O(1) | k is fields considered |
| Collection/graph equality | O(n) or more | O(n) worst case | Depends on traversal and cycles |

For hash-based collections, equality follows a hash bucket lookup and should be paired with a consistent `hashCode`.

## 7. Alternatives and comparisons

| Approach | Meaning | Best use | Trade-off |
|---|---|---|---|
| `==` | Reference or primitive value | Identity, enum, primitives | Does not compare object state |
| `Object.equals` | Identity by default | Classes requiring identity semantics | Class instances won't behave as values |
| `equals` override | Domain value | Immutable value objects | Contract and hash maintenance |
| Record | Component value | Simple immutable value types | Components themselves must be immutable or defensive-copied |
| Explicit domain key | Domain identity | Entities with IDs | Different objects may be equal only by key |

## 8. Senior engineering considerations

- **Performance and scalability:** Put expensive field checks last. Cache hashes only for immutable, frequently hashed objects and invalidate cache if state changes.
- **Concurrency and thread safety:** Equality must not observe mutable partial state. Publish immutable values or synchronize a defined snapshot.
- **Failure modes:** Broken symmetry or hash contracts can lose map entries or create duplicate set elements.
- **Observability and troubleshooting:** Include stable identifying fields in `toString`, but never include mutable secret fields or expensive derived state.
- **Security:** Avoid equality based on timing-sensitive secret comparisons; use a constant-time API where authentication protocols require it.
- **Maintainability and trade-offs:** Choose entity identity, value equality, or a domain key explicitly. Do not override equals for persistence frameworks by copying generated implementations poorly.

## 9. Common mistakes and misconceptions

1. Using `==` to compare `String`, `Long`, or `BigDecimal` values.
2. Overriding `equals` without `hashCode`, breaking hash-based collections.
3. Creating asymmetrical implementations with subclass behavior.
4. Treating mutable JPA entities as value keys while mutating their equality fields.
5. Using floating-point `==` or `equals` where a domain-specific tolerance is required.

## 10. Interview questions and answers

### Foundation
**Q1. What is the difference between `==` and `equals()`?**
**Answer:** `==` compares primitive values or reference identity. `equals` is virtual and may implement a value-style contract. `Object.equals` itself defaults to identity equality.

### Intermediate
**Q2. Why must `equals` and `hashCode` agree?**
**Answer:** Hash-based collections bucket objects by hash code before invoking equality. If equal objects have different hashes, they can be placed in different buckets and fail to match. The hash contract is documented in [JF-007](07-hashcode-contract.md).

### Advanced / internal working
**Q3. Is `instanceof` always safe in an equals implementation?**
**Answer:** It is safe for a final class and can be safe in a carefully designed hierarchy, but it can create symmetry problems if subclasses override equals or add fields. A final class or a complete class-hierarchy contract is the simplest reliable design.

**Follow-up:** How do records handle equality?
**Answer:** A record's generated `equals` checks that the other object is the same record class and compares every component. Each component comparison follows that component's `equals` contract or `==` for primitive components.

### Scenario-based
**Q4. An entity object has a generated ID and mutable business fields. What equality should it use?**
**Answer:** If the generated ID is permanent and not null in the entity's managed lifecycle, ID equality is often appropriate. If it is a new transient entity, identity or separate transient handling may be necessary. Business fields should not become identity because they may change.

**Follow-up:** What if two entities from different persistence contexts have the same ID?
**Answer:** With ID-based equality, they can represent the same domain identity. This is usually preferable to using object identity across ORM sessions, but the implementation must handle transient and null IDs deliberately.

### Scenario-based
**Q5. A set contains duplicate-looking objects after their fields change. What happened?**
**Answer:** The objects were probably used as mutable hash keys. Their hashCode changed after insertion, so the set could no longer find or recognize the old bucket. This is a broken usage pattern, not a set implementation defect. Use immutable keys or remove entries before mutation and reinsert.

### Foundation
**Q6. What does `Objects.equals(a, b)` protect against?**
**Answer:** It supports null-safe equality by returning true if both references are null and otherwise calling `b`/`a` through the appropriate equals implementation. It does not repair a broken equals contract.

## 11. Follow-up questions

| Main question | Likely follow-up | What interviewer is testing |
|---|---|---|
| How does `equals` differ from `==`? | What does `String.equals` compare? | Reference identity versus value semantics |
| What are equals contract properties? | Why can inheritance break symmetry? | Formal reasoning |
| How do records implement equality? | Are record components deep or shallow? | Java 21 language behavior |
| Why are mutable hash keys dangerous? | How should an entity key evolve? | Hash contract and domain modeling |

## 12. Interview-ready explanation

### 30-second answer

`==` compares primitive values or reference identity. `equals` is virtual and may compare object values. Override it for immutable value semantics, implement all equivalence relation properties, and always keep `hashCode` consistent.

### 2-minute answer

Java defaults object `equals` to identity. A class can override it for domain value semantics, but the implementation must remain reflexive, symmetric, transitive, consistent, and null-safe. A final value class or record is easier than an inheritance hierarchy. Equality must correspond to `hashCode`: equal objects must have equal hashes. Hash-based collections stop working for mutable or inconsistent keys. Entity classes often need explicit identity or domain-key rules rather than full-field equality.

### Deep-dive answer

Start with the distinction between reference variables and objects. `==` compares reference values and therefore identity in ordinary object code. `equals` is a virtual contract whose implementation determines value or identity semantics. Generated record equality compares components with the record class and component semantics. Manual implementations must handle subclass symmetry and consistency. For hash collection correctness, equality determines when objects are duplicates and hashCode determines candidate buckets. The senior concern is the domain lifecycle: immutable value objects can be transparent keys, while mutable entities need stable identity and careful collection ownership.

## 13. Quick revision

- `==`: primitives compare values; references compare identity.
- `equals`: virtual contract, with `Object` defaults to identity.
- Equality must be reflexive, symmetric, transitive, consistent, and null-safe.
- Override `equals` and `hashCode` together.
- Records provide component-based equals/hashCode/toString.
- Never use mutable equality fields as hash keys.

## 14. Practice tasks

- [ ] Demonstrate `==` versus `equals` with `String` and `Integer`.
- [ ] Implement equality for a final immutable value class.
- [ ] Add two equal record values to a `HashSet` and verify deduplication.
- [ ] Find a symmetric-equals bug in a proposed class hierarchy.
- [ ] Explain when JPA entity ID equality is preferable to field equality.

## 15. References

| Source | What it verifies | Version / date checked |
|---|---|---|
| [JLS 15.21 Equality Operators](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html#jls-15.21) | `==` semantics for numeric and reference types | Java SE 21 — checked 2026-11-29 |
| [Java 21 `Object.equals`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)) | Identity default and general equals contract | Java SE 21 API — checked 2026-11-29 |
| [Java 21 `Objects.equals`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Objects.html#equals(java.lang.Object,java.lang.Object)) | Null-safe equals helper | Java SE 21 API — checked 2026-11-29 |
| [JLS 8.10 Record Classes](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html#jls-8.10) | Record component, equals, hashCode, and toString semantics | Java SE 21 — checked 2026-11-29 |

## 16. Verification

- Reference and `==` semantics follow JLS 15.21 and the Java 21 API contracts.
- Record equals behavior follows JLS 8.10; no custom hash behavior is assumed.
- The wrapper section avoids asserting an implementation-specific cache result.
- Verified for Java SE 21 assumptions on 2026-11-29.

## 17. Open questions / items to verify

- None. Equality behavior in this chapter follows Java SE 21 language and API specifications.
