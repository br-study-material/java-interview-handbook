---
topic_id: "JF-007"
title: "hashCode() contract"
part: "01-java-fundamentals"
status: "Complete"
priority: "P0"
java_baseline: "Java 21"
last_reviewed: "2026-11-29"
tags:
  - java
  - interview-preparation
  - hashcode
  - hashset
  - hashmap
---

# hashCode() contract

> **Audience:** Java developer with 7–8 years of experience
> **Level:** Foundation → Internals → Senior engineering
> **Baseline:** Java 21 unless stated otherwise.

> **Topic ID:** JF-007
> **Status:** Complete
> **Priority:** P0

## 1. Learning objectives

After studying this topic, you should be able to:
- State the `hashCode()` contract in precise terms.
- Explain why equal objects must have equal hash codes.
- Implement hash codes for immutable value objects.
- Diagnose hash keys that become missing after mutation.
- Predict hash-bucket behavior for collisions and mutable fields.

## 2. What and why

### 2.1 Definition

`Object.hashCode()` returns an integer used by hash-based collections to narrow a lookup to candidate buckets. `HashMap`, `HashSet`, and related APIs then use `equals` to distinguish objects in the same bucket.

The contract is:
1. Repeated calls on the same object must return the same integer while relevant equals state is unchanged.
2. If `a.equals(b)` is true, `a.hashCode() == b.hashCode()` must be true.
3. Equal hash codes do not imply equal objects. Unrelated objects may collide.

### 2.2 Problem it solves

Hash codes provide an indexable first check. A collection should not need to compare a lookup key against every stored key. Collisions remain correct because `equals` determines final equality.

### 2.3 When to use it

Override `equals` and `hashCode` together for immutable value objects, record components, and stable domain keys used in hash collections.

### 2.4 When not to use it

Do not use mutable fields or objects as hash keys. Do not manually choose a constant hash such as `0` for production value types except for a deliberate, measured collision-heavy edge case.

## 3. Core concepts and terminology

| Term | Explanation |
|---|---|
| Bucket | Array slot or tree/bin selected by transformed hash code |
| Hash collision | Two unequal keys produce the same index |
| Relevant state | Fields used by `equals` |
| Stable key | Object that does not change hash-relevant fields |
| Contract violation | Equal objects with unequal hashes or state changed after insertion |
| Hash distribution | How evenly keys spread across buckets |

## 4. Internal working

### 4.1 Lookup sequence

```mermaid
flowchart TD
    A[Lookup key] --> B[Compute hashCode]
    B --> C[Compute candidate bucket]
    C --> D{Key found in bucket?}
    D -->|equals true| E[Return or remove]
    D -->|hash differs or equals false| F[No match]
```

The exact HashMap bin implementation and collision threshold vary by JDK implementation and configuration. The observable language/API behavior is that equal keys must map correctly.

### 4.2 Contract examples

Assume `x.equals(y)`:

```text
x.hashCode() == y.hashCode()
```

is mandatory.

The reverse is not mandatory:

```text
x.hashCode() == y.hashCode()
```

does not imply `x.equals(y)`.

### 4.3 Implementation choices

Use `Objects.hash(...)` for simplicity in many non-hot paths. It creates an array for its arguments and delegates to a formula that is valid but not maximally cheap.

For performance-sensitive immutable keys, use an incremental formula:

```java
int result = 1;
result = 31 * result + currency.hashCode();
result = 31 * result + Long.hashCode(cents);
```

The value `31` is an arbitrary convention, not a Java guarantee of cryptographic quality or distribution. `Long.hashCode(long)` is specified to return the integer representation of the low and high 32-bit halves of the value.

## 5. Code examples

### 5.1 Minimal immutable value

```java
import java.util.Objects;

public final class StableKey {
    private final String tenant;
    private final long id;

    public StableKey(String tenant, long id) {
        this.tenant = Objects.requireNonNull(tenant);
        this.id = id;
    }

    @Override
    public boolean equals(Object other) {
        if (this == other) {
            return true;
        }
        if (!(other instanceof StableKey that)) {
            return false;
        }
        return id == that.id && tenant.equals(that.tenant);
    }

    @Override
    public int hashCode() {
        return Objects.hash(tenant, id);
    }

    public static void main(String[] args) {
        StableKey first = new StableKey("acme", 42);
        StableKey duplicate = new StableKey("acme", 42);

        System.out.println(first.equals(duplicate));
        System.out.println(first.hashCode() == duplicate.hashCode());
    }
}
```

**Expected output:**

```text
true
true
```

### 5.2 Practical HashMap demonstration

```java
import java.util.HashMap;
import java.util.Map;
import java.util.Objects;

public final class MutableKeyDemo {
    static final class MutableKey {
        private String name;

        MutableKey(String name) {
            this.name = name;
        }

        void rename(String newName) {
            name = newName;
        }

        @Override
        public boolean equals(Object other) {
            if (this == other) {
                return true;
            }
            if (!(other instanceof MutableKey that)) {
                return false;
            }
            return Objects.equals(name, that.name);
        }

        @Override
        public int hashCode() {
            return Objects.hash(name);
        }

        @Override
        public String toString() {
            return name;
        }
    }

    public static void main(String[] args) {
        MutableKey key = new MutableKey("before");
        Map<MutableKey, Integer> values = new HashMap<>();
        values.put(key, 100);

        System.out.println("before lookup: " + values.get(key));
        key.rename("after");
        System.out.println("after lookup: " + values.get(key));
        System.out.println("map size: " + values.size());
        System.out.println("remove changed key: " + values.remove(key));
    }
}
```

**Expected output:**

```text
before lookup: 100
after lookup: null
map size: 1
remove changed key: null
```

The exact bucket behavior can make other mutations still return a match, but the map is already invalid for that key. A single mutable key can become unreachable and leave stale state in the map.

### 5.3 Record shortcut

```java
public record AccountKey(String tenantId, long accountId) {
    public AccountKey {
        java.util.Objects.requireNonNull(tenantId);
    }
}
```

The record generated `equals`, `hashCode`, and `toString` implementations use every component. The record itself is not automatically deeply immutable, so mutable component types require defensive copies or a value-type component.

## 6. Performance and complexity

| Operation / scenario | Time complexity (average) | Time complexity (worst case) | Notes |
|---|---:|---:|---|
| HashMap get/put | O(1) | O(log n) or implementation-dependent | Modern HashMap may use trees for highly collided bins |
| HashSet add/contains | O(1) | O(log n) or implementation-dependent | Equality required after bucket/entry selection |
| Constant hash key | O(n) comparison | O(n) | Severe bucket collision |
| Mutating key | Undefined reliable lookup | Unbounded stale state | Contract violation / invalid collection ownership |

`HashMap` implementation and worst-case behavior can differ among JDK releases and application conditions. The language/API guarantee is correctness under equals/hashCode contract, not one universal performance model.

## 7. Alternatives and comparisons

| Approach | Correctness | Speed | Trade-off |
|---|---|---|---|
| `Objects.hash` | Good for immutable fields | Allocation in general | Simple, moderate hot-path cost |
| Handwritten hash | Good | Fast | More maintenance |
| Constant hash | Correct but colliding | Poor lookup | Simple but degrades collection |
| Random/per-object identity hash | Distinguishable | Often good | Does not support equal-but-distinct values |

## 8. Senior engineering considerations

- **Performance and scalability:** In high-volume maps, benchmark value types and hot paths before manually optimizing. Objects with poor distribution can turn O(1) operations into scans.
- **Concurrency and thread safety:** Hash-based collections are not thread-safe by default; mutation and hash changes create additional races.
- **Failure modes:** A key mutated after insertion can leave entries invisible for lookup and removal.
- **Observability and troubleshooting:** Heap dumps and map debugging may show entries despite `get` returning null. Instrument key class invariants and hash changes.
- **Security:** For untrusted objects, hash work must not create denial-of-service loops or extreme allocations. Avoid custom hash values derived from attacker-controlled text unless the collection implementation mitigates hash collisions.
- **Maintainability and trade-offs:** Adding a field to `equals` without `hashCode` is a high-risk code-review bug. Generate/verify both from the complete relevant field set.

## 9. Common mistakes and misconceptions

1. Overriding `equals` but not `hashCode`.
2. Including fields in `hashCode` that `equals` ignores.
3. Mutating a map key.
4. Assuming unequal objects must have different hash codes.
5. Assuming a `constant` hash is “safe” for correctness despite poor performance.
6. Relying on a hash code being cryptographically unique or a stable external format.

## 10. Interview questions and answers

### Foundation
**Q1. State the `hashCode()` contract.**
**Answer:** Consistent calls must return the same integer when relevant state is unchanged. Equal objects must return the same hash. Unequal objects may collide.

### Intermediate
**Q2. Why does HashMap need both `hashCode` and `equals`?**
**Answer:** Hash code identifies candidate buckets. Equals confirms whether candidate keys actually represent the same value. Hash code narrows the search and equals supplies final semantics.

### Advanced / internal working
**Q3. What happens when a HashMap key becomes mutable?**
**Answer:** Hash-based lookup may no longer find it because its hash and bucket changed. The entry can remain in the map, but get and remove may miss it. Such state violates practical hash-key ownership, even if one lookup happens to work.

**Follow-up:** How can you remove it?
**Answer:** If the key is mutated back to its original state, removal may work. Better practice is to remove it before mutation or never expose mutable hash-relevant fields. Replacing the key is not guaranteed to match stale entries.

### Scenario-based
**Q4. A HashSet has duplicate-looking values. What should you inspect?**
**Answer:** Verify that the class overrides both equals and hashCode, that equals and hash use the same relevant fields, and that keys remain unchanged after insertion. Also verify that an equals implementation is symmetric and that subclasses do not add conflicting semantics.

**Follow-up:** Does Java detect this violation?
**Answer:** No general runtime detection exists. Hash-based collections cannot reliably infer intended equality from inconsistent hashes.

### Scenario-based
**Q5. An entity is used as a key before and after being persisted. Its generated ID changes. What should you do?**
**Answer:** Do not use it in a hash collection across that transition, or use a stable surrogate key that is not mutated. Persistence may assign an ID after insertion, changing hash/relevant identity unexpectedly.

### Foundation
**Q6. Can two unequal objects have the same hash code?**
**Answer:** Yes. Hash collisions are permitted and handled with equals. The only requirement is that equal objects have the same hash code.

## 11. Follow-up questions

| Main question | Likely follow-up | What interviewer is testing |
|---|---|---|
| Why equal objects need equal hashes? | What if they hash into different buckets? | Collection lookup mechanics |
| Can unequal objects share a hash? | How does equals handle them? | Collision correctness |
| Why mutate a key? | Which fields should be immutable? | Ownership and lifecycle |
| Why does a constant hash fail? | How severe is O(n) collision performance? | Distribution and scalability |

## 12. Interview-ready explanation

### 30-second answer

`hashCode` lets hash collections narrow lookups to candidate buckets. Equal objects must have equal hashes. Unequal objects may collide. Hash-relevant fields must remain unchanged for collection keys.

### 2-minute answer

HashMap and HashSet use `hashCode` to find a candidate bucket and `equals` to verify whether a key matches. If equal objects return different hashes, one can be invisible. Collisions are valid and resolved by equals. Hash methods should include every field used by equals and exclude unrelated mutable data. Objects used as keys should be immutable or removed before mutation. Poor distribution also turns hash operations from near constant time toward collision-heavy behavior.

### Deep-dive answer

The contract has consistency and equality implications, not uniqueness. For stable state, repeated hash calls should remain stable. For `a.equals(b)`, hash equality is mandatory. HashMap's internal indexing and collision bins are implementation details, but correctness depends on the contract. The implementation uses candidate buckets, equality, and resizing to manage collisions. A senior engineer considers hot-path allocation, hash distribution, mutable lifecycle, persistence-assigned identity, security, and collection ownership. The simplest reliable design is an immutable, final value key with `equals` and `hashCode` generated or reviewed together.

## 13. Quick revision

- Equal objects must have equal hash codes.
- Hash collisions are valid; unequal objects may share a hash.
- HashMap/HashSet compare hash first and equals second.
- Include every equals field in hash calculation.
- Never mutate hash-relevant fields after key insertion.
- `Objects.hash` is simple; handwritten formulas may be faster.

## 14. Practice tasks

- [ ] Implement a record key and verify equal instances in a `HashSet`.
- [ ] Reproduce the mutable-key bug and document the entry count before and after.
- [ ] Refactor `Objects.hash` in a hot key type and benchmark only with representative data.
- [ ] Find a class that overrides equals but omits or mismatches hashCode.
- [ ] Explain the lookup flow in a HashMap under a collision.

## 15. References

| Source | What it verifies | Version / date checked |
|---|---|---|
| [Java 21 `Object.hashCode`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html#hashCode()) | Hash consistency and equal-object requirements | Java SE 21 API — checked 2026-11-29 |
| [Java 21 `Objects.hash`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Objects.html#hash(java.lang.Object...)) | Utility hash formula behavior | Java SE 21 API — checked 2026-11-29 |
| [Java 21 `HashMap`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/HashMap.html) | Hash-based map contract and key-state behavior | Java SE 21 API — checked 2026-11-29 |
| [JLS 8.10 Record Classes](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html#jls-8.10) | Record-generated hashCode behavior | Java SE 21 — checked 2026-11-29 |

## 16. Verification

- The equal-object/equal-hash requirement follows `Object` and `HashMap`/`HashSet` contracts in Java SE 21.
- Hash bucket layout, collision bins and resizing behavior are implementation-specific and documented only as general hash-collection mechanics.
- No measured collision or throughput claim is used.
- Verified for Java SE 21 assumptions on 2026-11-29.

## 17. Open questions / items to verify

- None. Hash contract behavior in this chapter follows Java SE 21 API documentation.
