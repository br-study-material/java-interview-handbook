---
topic_id: "OOP-001"
title: "Classes, objects and constructors"
part: "02-oop-and-language-design"
status: "Review"
priority: "P0"
java_baseline: "Java 21"
last_reviewed: "2026-11-29"
tags:
  - java
  - interview-preparation
  - oop
  - constructors
  - object-model
---

# Classes, objects and constructors

> **Audience:** Java developer with 7–8 years of experience  
> **Level:** Foundation → Internals → Senior engineering  
> **Baseline:** Java 21 unless stated otherwise.

> **Topic ID:** OOP-001  
> **Status:** Review
> **Priority:** P0

## 1. Learning objectives

After studying this topic, you should be able to:
- Distinguish a class, an object, a reference value, state, and behavior.
- Explain object identity, allocation, construction, and garbage collection.
- Predict constructor chaining and Java initialization order.
- Design constructors that establish valid invariants and remain safe against aliasing.
- Choose constructors, static factories, records, and builders based on domain and API requirements.
- Diagnose constructor-related bugs involving `null`, `this`, inheritance, immutability, and subclass publication.
- Answer senior interview questions by separating JLS guarantees from JVM implementation details.

## 2. What and why

### 2.1 Definition

A **class** is a compile-time type declaration. It describes fields, methods, constructors, nested types, and relationships used to create and operate on values. A class is not itself the object state described by an instance of that class.

An **object** is a runtime instance identified by its identity and holding instance state. Java normally creates it with `new` and a constructor. Arrays, enum constants, strings, exceptions, and instances of records are objects too, although record declarations also provide value-oriented behavior.

A **reference** is a typed variable or expression value that can name an object. It is not the object and not necessarily the object itself. References may be `null`. For normal reference types, `==` compares whether two references name the same object; it does not compare field values.

```mermaid
flowchart LR
    C[Class declaration] -->|new / constructor| O[(Object in heap)]
    R1[Reference variable r1] --> O
    R2[Reference variable r2] --> O
    S[Instance fields = state] --> O
    M[Methods = behavior] --> C
```

### 2.2 Problem it solves

Objects combine state and behavior behind a single type while constructors establish initial invariants. The result is:
- a known starting state instead of partially initialized state;
- encapsulation of validation and conversion;
- centralized construction and constructor reuse;
- a place to enforce identity and resource ownership policies.

A constructor is not a factory in the same sense as a static method. It creates a Java object for the declared type or subclass and returns no explicit value.

### 2.3 When to use it

Use constructors for invariants that must hold immediately after construction:
- validate required inputs;
- copy mutable inputs;
- normalize identifiers;
- establish relationships that are mandatory;
- initialize resources and internal caches.

Use static factories when construction needs a descriptive name, caching, subtype selection, or alternative input forms. Use a builder when there are many optional or semantically constrained parameters.

### 2.4 When not to use it

Do not perform an unbounded blocking operation, remote I/O, or expensive external work in a constructor. Do not publish `this` from a constructor, especially to executors or callbacks, because a subclass or listener can observe a partially constructed object. Do not use a builder to hide a missing invariant; the built object must still validate its final state.

## 3. Core concepts and terminology

| Term | Explanation |
|---|---|
| State | Values of an object's instance fields at a point in time |
| Behavior | Methods or operations defined by the class and inherited types |
| Identity | Runtime distinction between object instances; different objects remain distinct even with equal field values |
| Reference value | A typed handle used to reach an object; Java passes this value by copy during invocation, not the object |
| Constructor | A special block invoked as part of object creation; it initializes instance state but has no return type |
| Constructor chaining | An explicit `this(...)` call or implicit/explicit `super(...)` call that invokes another constructor |
| Default constructor | A public, protected, package-private, or private implicit constructor added only when no constructor is declared |
| Instance initialization | Field initializers and instance initializer blocks run in textual order during construction |
| Static initialization | Class initialization of static fields and static initializer blocks |
| Immutability | No observable post-construction state change |
| Defensive copy | Copy of mutable input or output so the object's encapsulated state cannot be altered through aliasing |
| Reachability | Whether an object can be found through live variables or strong object references |

## 4. Internal working

### 4.1 Object creation and construction

A creation expression such as `new Account("A-100", 100)` is more than a constructor call:

1. Evaluate the class and argument expressions.
2. Check/initialize the class according to JLS active-use rules.
3. Allocate enough heap storage for the instance and initialize all instance fields to their default values.
4. Invoke the appropriate constructor.
5. The constructor invokes `super(...)` or `this(...)` as its first statement, explicitly or implicitly.
6. Execute instance field initializers and instance initializer blocks in textual order in the selected super-to-subclass construction sequence.
7. Execute the constructor body.
8. Return a reference to the initialized object to the creation expression.

JLS 12.5 defines creation and constructor chaining. JVMS `new` allocates storage and `invokespecial` invokes the constructor at bytecode level. These are specification/implementation views of the same operation, not a promise of physical layout or heap placement.

`new` may throw `OutOfMemoryError`, and construction may throw `ExceptionInInitializerError`, `ExceptionInInitializerError` for class initialization, or constructor exceptions. Normal constructor exceptions propagate and the object is not returned.

### 4.2 JLS initialization sequence

For `new D(...)` where `D` extends `B`:

```text
prepare D class and initialize B/D static state as required
allocate D instance and zero/default all instance fields
D constructor enters
  D invokes B(...) or Object as applicable
    B invokes Object(...) or further super constructor
      Object constructor and instance init complete
    B instance field initializers + instance initializers (textual order)
    B constructor body
  D instance field initializers + instance initializers (textual order)
  D constructor body
```

An instance field initializer is effectively executed by the constructor at the point the class body is entered; static field initialization happens as part of class initialization before normal instance use is complete.

```mermaid
sequenceDiagram
    participant JVM
    participant D as D constructor
    participant B as B constructor
    participant Init as instance initializers
    JVM->>JVM: allocate D; default instance fields
    D->>B: super(...)
    B->>B: instance field initializers/blocks
    B->>B: constructor body
    B-->>D: return
    D->>Init: instance field initializers/blocks
    Init-->>D: continue
    D->>D: constructor body
    D-->>JVM: return reference
```

### 4.3 Static initialization versus instance initialization

Static fields and static initializer blocks are initialized once, lazily on first active use of the class, and in textual order. The JVM initialization lock coordinates initialization across threads. A same-thread circular initialization request is reentrant: code can observe a field in its default state before that field's initializer completes.

Instance fields and instance initializer blocks execute on every instance, for each class in the inheritance chain. Instance initialization is followed by the constructor body of that class.

| Scope | Frequency | Trigger | Order |
|---|---|---|---|
| Static field/block | Once per class and class loader | First active use | Textual order |
| Super instance field/block | Once per super instance | During construction | Textual order |
| Subclass instance field/block | Once per subclass instance | During construction | Textual order |

### 4.4 Constructor chaining

Every constructor must invoke `super(...)` or `this(...)`, directly or by implication. A class with no explicit constructor invocation has an implicit `super()` first statement. `Object` has no superclass constructor call.

`this(...)` and `super(...)` cannot both appear and cannot appear after executable statements. Constructor cycles are compile-time or logically impossible:

```java
// This constructor pair is not compilable because of recursive constructor invocation:
// A() { this(1); }
// A(int n) { this(); }
```

Overloaded constructors should put canonical validation in one private or public constructor. Delegating constructors first complete a referenced constructor chain before the caller's remaining body executes.

### 4.5 The no-arg constructor

If a class declares no constructor, the compiler supplies a default constructor. It calls `super()` and has the same accessibility as the class for ordinary top-level or nested classes, subject to JLS rules. It is not generated if even one explicit constructor exists.

```java
public class NoArgPresent { }
// Compiler supplies a public no-arg constructor here.
```

```java
public class NoArgAbsent {
    public NoArgAbsent(String id) { }
}
// NoImplicit constructor: new NoArgAbsent() does not compile.
```

Frameworks commonly require or synthesize a no-argument constructor for reflection-based mapping. Records do not have an implicit no-argument constructor; frameworks must support record components or be configured to supply constructor names.

### 4.6 Object identity and equality

Identity remains stable for the life of an object. The `==` operator compares reference values and is normally identity comparison for objects. Value comparisons belong in `equals`, as in [JF-006: Equality](../01-java-fundamentals/06-equality.md).

Identity and state are independent:
- two objects can have equal state but different identity;
- an object can remain the same identity while its mutable state changes;
- immutable objects can be interned or cached, but caching does not change object identity semantics.

### 4.7 Memory and garbage collection

An object becomes unreachable when no live reference or reference from a live reference graph reaches it. Reachability is not inferred from field initialization order or class names. GC may collect unreachable objects and reclaim heap storage; collection timing is not specified.

Constructor work affects:
- object size, because fields and object headers consume memory;
- escape behavior and escape analysis opportunities;
- allocation pressure, especially in a loop or hot request path;
- retention, when `this`, caches, static fields, or long-lived listeners retain it;
- temporary objects used for validation, normalization, copying, or builders.

`final` instance fields benefit from JMM publication guarantees when the reference becomes safely published. This does not make a mutable object thread-safe.

## 5. Code examples

### 5.1 Identity, reference aliasing, and construction

```java
public final class IdentityDemo {
    private final int id;

    IdentityDemo(int id) {
        this.id = id;
    }

    int id() {
        return id;
    }

    public static void main(String[] args) {
        IdentityDemo first = new IdentityDemo(7);
        IdentityDemo alias = first;
        IdentityDemo separate = new IdentityDemo(7);

        System.out.println("first == alias: " + (first == alias));
        System.out.println("first == separate: " + (first == separate));
        System.out.println("ids equal: " + (first.id() == separate.id()));
        alias = null;
        System.out.println("first still reachable: " + (first != null));
    }
}
```

**Expected output:**

```text
first == alias: true
first == separate: false
ids equal: true
first still reachable: true
```

`alias = null` changes only the alias variable; it does not destroy the object. Java has no operator that calls a destructor or guarantees immediate memory reclamation.

### 5.2 Constructor chaining and validation

```java
import java.util.Objects;

public final class ConstructorChainingDemo {
    static final class Account {
        private final String number;
        private final long balanceCents;

        Account() {
            this("UNKNOWN", 0);
        }

        Account(String number) {
            this(number, 0);
        }

        Account(String number, long balanceCents) {
            this.number = Objects.requireNonNull(number, "number");
            if (number.isBlank()) {
                throw new IllegalArgumentException("number must not be blank");
            }
            if (balanceCents < 0) {
                throw new IllegalArgumentException("balance must not be negative");
            }
            this.balanceCents = balanceCents;
        }

        @Override
        public String toString() {
            return "Account[number=" + number + ", balanceCents=" + balanceCents + "]";
        }
    }

    public static void main(String[] args) {
        System.out.println(new Account());
        System.out.println(new Account("A-100"));
        System.out.println(new Account("A-100", 1250));

        try {
            new Account(" ", 10);
        } catch (IllegalArgumentException e) {
            System.out.println("invalid: " + e.getMessage());
        }
    }
}
```

**Expected output:**

```text
Account[number=UNKNOWN, balanceCents=0]
Account[number=A-100, balanceCents=0]
Account[number=A-100, balanceCents=1250]
invalid: number must not be blank
```

All overloads eventually delegate to the canonical constructor, where all invariants are enforced.

### 5.3 JLS initialization order

```java
public final class InitializationOrderDemo {
    static class Parent {
        static {
            System.out.println("1 parent static block");
        }

        {
            System.out.println("3 parent instance block");
        }

        Parent() {
            System.out.println("4 parent constructor");
        }
    }

    static class Child extends Parent {
        static {
            System.out.println("2 child static block");
        }

        {
            System.out.println("5 child instance block");
        }

        Child() {
            super();
            System.out.println("6 child constructor");
        }
    }

    public static void main(String[] args) {
        System.out.println("before new");
        new Child();
        System.out.println("after new");
    }
}
```

**Expected output:**

```text
before new
1 parent static block
2 child static block
3 parent instance block
4 parent constructor
5 child instance block
6 child constructor
after new
```

Static initialization is triggered before instance construction; instance initialization follows the superclass constructor chain. This example makes the final constructor bodies explicit for clarity.

### 5.4 Static factory versus builder: enterprise value object

```java
import java.time.Instant;
import java.util.Objects;

public final class PaymentRequestDemo {
    public enum Currency { EUR, INR, USD }

    public static final class PaymentRequest {
        private final String merchantId;
        private final String idempotencyKey;
        private final long amountMinor;
        private final Currency currency;
        private final Instant expiresAt;

        private PaymentRequest(Builder b) {
            this.merchantId = b.merchantId;
            this.idempotencyKey = b.idempotencyKey;
            this.amountMinor = b.amountMinor;
            this.currency = b.currency;
            this.expiresAt = b.expiresAt;
        }

        public static PaymentRequest of(
                String merchantId,
                String idempotencyKey,
                long amountMinor,
                Currency currency,
                Instant expiresAt
        ) {
            return builder()
                    .merchantId(merchantId)
                    .idempotencyKey(idempotencyKey)
                    .amountMinor(amountMinor)
                    .currency(currency)
                    .expiresAt(expiresAt)
                    .build();
        }

        public static Builder builder() {
            return new Builder();
        }

        public static final class Builder {
            private String merchantId;
            private String idempotencyKey;
            private long amountMinor;
            private Currency currency;
            private Instant expiresAt;

            public Builder merchantId(String value) {
                this.merchantId = value;
                return this;
            }

            public Builder idempotencyKey(String value) {
                this.idempotencyKey = value;
                return this;
            }

            public Builder amountMinor(long value) {
                this.amountMinor = value;
                return this;
            }

            public Builder currency(Currency value) {
                this.currency = value;
                return this;
            }

            public Builder expiresAt(Instant value) {
                this.expiresAt = value;
                return this;
            }

            public PaymentRequest build() {
                Objects.requireNonNull(merchantId, "merchantId");
                Objects.requireNonNull(idempotencyKey, "idempotencyKey");
                Objects.requireNonNull(currency, "currency");
                Objects.requireNonNull(expiresAt, "expiresAt");
                if (merchantId.isBlank()) {
                    throw new IllegalArgumentException("merchantId must not be blank");
                }
                if (idempotencyKey.isBlank()) {
                    throw new IllegalArgumentException("idempotencyKey must not be blank");
                }
                if (amountMinor <= 0) {
                    throw new IllegalArgumentException("amountMinor must be positive");
                }
                return new PaymentRequest(this);
            }
        }

        @Override
        public String toString() {
            return "PaymentRequest[" + merchantId + "," + idempotencyKey + "," +
                    amountMinor + "," + currency + "," + expiresAt + "]";
        }
    }

    public static void main(String[] args) {
        PaymentRequest request = PaymentRequest.of(
                "m-42",
                "idem-001",
                4999,
                Currency.INR,
                Instant.parse("2026-11-29T16:00:00Z")
        );
        System.out.println(request);

        try {
            PaymentRequest.builder()
                    .merchantId("m-42")
                    .idempotencyKey("idem-002")
                    .amountMinor(0)
                    .currency(Currency.INR)
                    .expiresAt(Instant.parse("2026-11-29T16:00:00Z"))
                    .build();
        } catch (IllegalArgumentException e) {
            System.out.println("invalid: " + e.getMessage());
        }
    }
}
```

**Expected output:**

```text
PaymentRequest[m-42,idem-001,4999,INR,2026-11-29T16:00:00Z]
invalid: amountMinor must be positive
```

The static factory gives the operation a domain name and can later return a subclass or a cached/canonical instance. The builder handles optional growth without creating dozens of overloads.

### 5.5 Defensive-copy constructor and immutable snapshot

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Objects;

public final class SnapshotDemo {
    static final class FeatureSnapshot {
        private final String tenantId;
        private final List<String> features;

        FeatureSnapshot(String tenantId, List<String> features) {
            this.tenantId = Objects.requireNonNull(tenantId);
            this.features = List.copyOf(Objects.requireNonNull(features));
        }

        String tenantId() {
            return tenantId;
        }

        List<String> features() {
            return features; // already an unmodifiable snapshot
        }

        @Override
        public String toString() {
            return "FeatureSnapshot[" + tenantId + ", " + features + "]";
        }
    }

    public static void main(String[] args) {
        List<String> mutable = new ArrayList<>(List.of("search", "audit"));
        FeatureSnapshot snapshot = new FeatureSnapshot("tenant-1", mutable);
        mutable.clear();

        System.out.println(snapshot);
        try {
            snapshot.features().add("payments");
        } catch (UnsupportedOperationException e) {
            System.out.println("features are immutable");
        }
    }
}
```

**Expected output:**

```text
FeatureSnapshot[tenant-1, [search, audit]]
features are immutable
```

`List.copyOf` captures a defensive snapshot. An unmodifiable view would not have the same property if the caller retained and later mutated the backing list. See [JF-008: Immutability](../01-java-fundamentals/08-immutability.md).

## 6. Performance and complexity

| Operation / scenario | Time | Space | Notes |
|---|---:|---:|---|
| Allocate an instance | O(1) amortized | One object plus fields | Actual GC allocation cost and class layout vary |
| Constructor field assignment | O(number of fields) | O(1) extra | Includes validation work; avoid I/O |
| Defensive copy of array/list | O(n) | O(n) | Required at trust boundaries |
| Shallow copy of immutable components | O(1) or O(n) for collection | Varies | Type-specific; no field object cloning |
| Static factory cache lookup | O(1) typical | Retains canonical objects | Cache and eviction policy determine memory |
| Builder construction | O(number of fields) | One builder plus one result | Builder can be discarded after `build()` |

Complexity statements describe Java source operations. JIT compilation, heap layout, GC policy, and JVM vendor behavior are not guaranteed benchmarks.

## 7. Alternatives and comparisons

| Mechanism | Strength | Weakness | Use when |
|---|---|---|---|
| Public constructor | Simple, explicit, familiar | Constructor explosion with many options | Required fields and a few overloads |
| Private constructor + static factory | Names, validation, subtype/caching | Less discoverable reflection tooling | Domain creation operations or canonical instances |
| Builder | Handles optional fields/readability | Two objects and mutability during build | 4+ fields or many valid combinations |
| Java record | Compact immutable value type | No inheritance and mutable components remain mutable | Pure data with strong components |
| Telescoping constructors | Familiar but brittle | Combinatorial overloads | Small, stable parameter sets |

For a 2-field entity, a constructor is usually clearer. For a 12-field request, builder or a nested static factory can prevent accidental parameter swaps and document required fields.

## 8. Senior engineering considerations

- **Performance and scalability:** Constructors should avoid work proportional to untrusted input unless necessary. Cache static immutable values only when retention and invalidation are justified. Replacing 100 `String` validations with a compiled identifier type is a different trade-off than allocating thousands of local temporary objects.
- **Concurrency and thread safety:** A constructor cannot complete concurrently with legal publication of `this` if `this` is not published. `final` fields are visible with safe publication, but mutable fields remain unsynchronized. Do not start threads or register callbacks in a constructor.
- **Failure modes:** Validate all required fields. Roll back or close resources created before a later constructor failure. Fail fast rather than constructing half-valid domain objects.
- **Observability:** Include stable identifiers and operation context in validation logs, but never log secrets or full credentials. A constructor exception should not expose password, token, card, or private-key values.
- **Security:** Treat all constructor inputs as untrusted at trust boundaries. Copy arrays and collections. Do not expose mutable keys or security policies. Validate ranges, identifiers, and encoded values.
- **Maintainability:** Keep canonical constructors small, but validate invariants centrally. The builder's `build()` is the final invariant boundary. Static factories should not hide an invalid state that they later correct.

### 8.1 Common enterprise patterns

**Entity creation:** a JPA/Hibernate entity may need a protected no-arg constructor for persistence and one public domain constructor. The persistence framework must not bypass invariant validation; generated IDs and managed mutability are infrastructure concerns.

**Immutable configuration:** copy mutable configuration maps and lists once, then expose unmodifiable snapshots.

**Payment or order request:** use a static factory or builder with required tenant, correlation/idempotency keys, positive amount, immutable currency, and time bounds. The canonical constructor checks cross-field constraints.

**Plugin/API clients:** a private constructor plus static factory can accept configuration and select implementations. Validate credentials without retaining them in `toString` or exception messages.

### 8.2 Constructor escape and subclass safety

Publishing `this` in a constructor can allow a registry or callback to invoke a non-final method before subclass fields are initialized:

```java
// Do not do this:
class UnsafeBase {
    UnsafeBase() {
        Registry.register(this); // publishes a partially initialized subclass
    }
}
```

Prefer a completed factory: construct the object, then register or start it. For a subclass, mark methods called by constructors `private`, `static`, or `final` unless intentional. Constructors can call overridable methods, but the JLS permits the override to execute with subclass fields still at default values.

## 9. Common mistakes and misconceptions

1. **Calling constructors a method that creates and initializes memory.** Allocation and initialization are related but distinct; `new` allocates and a constructor initializes.
2. **Assuming `new` always returns a newly allocated object.** `new`'s language semantics create an instance. JVM optimizations can scalar replace an object and may not place every object on heap, but Java observable identity remains.
3. **Assuming the no-arg constructor exists after any constructor declaration.** It is absent unless explicitly declared or the class declares no constructors.
4. **Calling `this(...)` after executable code.** Constructor delegation must be the first statement.
5. **Using pass-by-reference for constructor arguments.** Java copies reference values. Defensive copies protect state; see [JF-005](../01-java-fundamentals/05-pass-by-value.md).
6. **Relying on `Collections.unmodifiableList(mutable)`.** It is a view, not a defensive copy.
7. **Publishing `this` during construction.** It can expose a partially initialized or subclass-partially-initialized object.
8. **Using mutable objects as hash keys.** Recalculated hashes can corrupt collections. Follow [JF-007: hashCode contract](../01-java-fundamentals/07-hashcode-contract.md).

## 10. Interview questions and answers

### Foundation

**Q1. What is the difference between a class and an object?**

**Answer:** A class is a type declaration and blueprint; an object is a runtime instance of that type with identity and state. One class can create many distinct objects.

**Likely follow-up:** Can a class exist without an object? Yes; metadata and static state can exist independently, and static methods can execute without an instance.

**Q2. What is an object reference?**

**Answer:** A reference is a typed value that names an object. It is separate from the object, may be `null`, and is copied by value during method invocation. For normal object types, `==` compares reference identity, not field values.

**Likely follow-up:** Why cannot a parameter reassignment replace the caller's variable? Java pass-by-value copies the reference value; [JF-005](../01-java-fundamentals/05-pass-by-value.md) explains this.

**Q3. What does a constructor do?**

**Answer:** It initializes a newly allocated instance, invokes the constructor chain, and establishes instance state. It has no return type and is invoked with `new` or `super`/`this` delegation.

**Likely follow-up:** Is a constructor a method? It uses a method-like syntax but is not inherited and is not a normal method.

**Q4. What happens if no constructor is declared?**

**Answer:** The compiler supplies a default no-arg constructor that calls `super()`. If any constructor is explicit, no default constructor is generated.

**Q5. What is constructor chaining?**

**Answer:** The use of `this(...)` to delegate among constructors of the same class or `super(...)` to invoke a superclass constructor. A chain enforces one canonical initialization path.

**Q6. Why validate in a constructor?**

**Answer:** To ensure the object cannot become observable with invalid required state. Validation is strongest when it is central and executed before publication.

**Q7. What is object identity?**

**Answer:** Identity distinguishes runtime objects. It remains stable even if fields change, while an `equals` comparison may view two objects as value-equal.

**Q8. What is defensive copying?**

**Answer:** Copying mutable input or output at an API boundary so another owner cannot alter encapsulated state. It is distinct from pass-by-value.

### Intermediate

**Q9. Explain instance initialization order.**

**Answer:** For a class hierarchy, super constructors execute first. Then each super instance field initializer and instance initializer block runs in textual order, followed by that constructor body, and then the subclass initializer/constructor sequence.

**Likely follow-up:** Where is an instance initializer relative to a constructor? It executes as part of construction, after `super(...)` and before the remaining constructor body.

**Q10. Explain static initialization order.**

**Answer:** Static fields and blocks execute once per class and class loader in textual order, after class verification/preparation and on first active use. JVM synchronization makes initialization thread-safe at the class level.

**Q11. How should constructors handle mutable inputs?**

**Answer:** Copy mutable arrays, collections, and mutable domain components in the constructor, and copy mutable outputs or expose read-only views. Immutable components need no copy.

**Q12. When should a static factory replace a public constructor?**

**Answer:** When a descriptive name clarifies intent, construction can choose a subtype, input representations differ, or canonical/cached instances are useful. Static factories do not eliminate validation.

**Q13. When is a builder appropriate?**

**Answer:** When there are many parameters, especially optional ones, and telescoping overloads or unclear positional arguments would make bugs likely. `build()` should validate cross-field invariants.

**Q14. How does an immutable class differ from an unmodifiable collection?**

**Answer:** An immutable class has no reachable mutable state change through that object. An unmodifiable collection is a mutation-blocking view and may still reflect changes in a caller-owned backing object.

**Q15. Why are constructors dangerous for overridable method calls?**

**Answer:** An override can run before subclass constructor bodies or fields have initialized. The base class therefore cannot assume the subclass's constructed state.

**Q16. How does GC decide whether an object is live?**

**Answer:** GC roots, such as live stack references and static fields, determine reachability. An object not reachable through strong references can be reclaimed. Timing and algorithm are JVM-specific.

### Advanced / internal working

**Q17. Where exactly do JLS and JVMS fit in object creation?**

**Answer:** JLS defines class and instance initialization semantics and constructor behavior; JVMS defines verification/loading/linking and bytecodes such as `new` and `invokespecial`. JLS behavior is portable; heap layout and collection algorithms are implementation details.

**Q18. What happens when a constructor throws?**

**Answer:** A construction expression throws the exception instead of returning a reference. The VM discards or potentially treats fields as garbage; resources opened earlier must be closed explicitly or with `try-with-resources`, and static `ExceptionInInitializerError` applies to class initialization failures.

**Q19. Can escaping `this` occur despite final field publication rules?**

**Answer:** Yes. A constructor may publish `this` before another thread or before subclass initialization completes. Final fields supply final-field safety for reachable state in valid publication, but they do not prevent unsafe publication or make mutable state safe.

**Q20. How can scalar replacement affect the statement "every `new` is on heap"?**

**Answer:** JIT escape analysis may scalar-replace a non-escaping allocation. Java source semantics still treat it as object construction and preserve identity where observable. The bytecode and JVM can differ from physical heap layout.

**Q21. What is a return contract for a factory method?**

**Answer:** It should never expose an invalid object or mutable alias unless deliberately documented. Static factories may cache, intern, or select subclasses, so users should not assume a new allocation or identity.

**Q22. Why might a framework need a no-arg constructor?**

**Answer:** Reflection or serialization frameworks historically use it to allocate an object before calling setters or field-access hooks. Modern frameworks can use constructor parameters, but framework support and annotation metadata determine the safe integration.

**Q23. How does constructor design interact with records?**

**Answer:** Records provide a canonical compact constructor and final component storage but do not make mutable components immutable or validate cross-component constraints unless the compact constructor does so. They cannot extend classes.

**Q24. Why can constructor validation leak sensitive data?**

**Answer:** Exceptions, logs, generated `toString` implementations, and method-call stacks may capture values. Keep secrets out of domain representations and exception messages.

### Scenario-based

**Q25. A 10-field API request is frequently created with inconsistent field combinations. What do you change?**

**Answer:** Introduce a builder or a required-fields static factory, make the result immutable, and place cross-field validation in `build()` or the canonical constructor. Keep the builder mutable only during assembly.

**Likely follow-up:** Should every optional field be nullable? Prefer a missing sentinel or absent representation, not an invalid object.

**Q26. A constructor copies an input list using `Collections.unmodifiableList(input)`. A caller later adds a value and the object changes. How do you fix it?**

**Answer:** Replace it with `List.copyOf(input)` or `new ArrayList<>(input)` followed by an unmodifiable view. Copy during construction and ensure nested mutable elements are copied or immutable.

**Q27. A constructor registers `this` with a singleton, then its fields are initialized. What is the failure mode?**

**Answer:** External callbacks can observe or invoke methods before construction completes. Build the object first, finish all fields and state, publish it once through a factory or registration method, and ensure registration is transactional.

**Q28. A subclass overrides `describe()`; the base constructor calls it and prints only null fields. Why?**

**Answer:** The override executes while subclass instance fields have default values and before its constructor body runs. Remove virtual calls from constructors or make them private/static/final and avoid subclass-dependent behavior.

**Q29. A static factory caches objects by key and returns them concurrently. What do you verify?**

**Answer:** Whether objects are immutable or safely published. Validate cache size/eviction, key immutability, memory retention, class-loader lifetime, and thread safety of internal data structures.

**Q30. A large enterprise object is allocated on every HTTP request but only used once. What do you optimize?**

**Answer:** Separate required domain validity from construction cost, avoid copies not required by ownership, reuse immutable shared components, and measure before optimizing. Do not cache mutable state or introduce premature object pools.

**Q31. A deserialization framework calls setters on an entity after a protected no-arg constructor. What invariants remain?**

**Answer:** A no-arg constructor is not enough to make construction atomic or guarantee that an invariant holds after deserialization. The framework must execute only the intended mapping path, and domain validation must run at service boundaries or via domain conversion.

**Q32. An object stores a mutable `byte[]`, and the getter exposes it. How do you redesign it?**

**Answer:** Copy the byte array into the constructor and copy it in the getter, or never retain mutable bytes and keep an immutable representation such as `Base64` text or an immutable byte wrapper.

## 11. Code-analysis questions

**CA1.**

```java
class A {
    A() {
        System.out.println("A");
    }
}

class B extends A {
    B() {
        System.out.println("B");
    }
}

// new B();
```

**Answer:** Output is `A` then `B`. `B` implicitly calls `super()` before its constructor body.

**CA2.**

```java
class C {
    int x = ++C.count;
    static int count;

    C() {
        System.out.println("x=" + x);
    }
}
```

**Answer:** Static initialization starts `count` at `0`; the first instance prints `x=1`, the second `x=2`. Static state is not reset per instance.

**CA3.**

```java
class D {
    D() {
        print();
    }
    void print() {
        System.out.println("D");
    }
}

class E extends D {
    private int n = 10;
    @Override
    void print() {
        System.out.println("E:" + n);
    }
}

// new E();
```

**Answer:** The output is `E:0`, not `E:10`. Subclass fields are defaulted and their initializers have not run when the base constructor calls the override.

**CA4.**

```java
var a = new StringBuilder("x");
var b = a;
a.append("y");
System.out.println(b);
```

**Answer:** Output is `xy`. Both variables reference the same mutable object.

**CA5.**

```java
class Box {
    int value;

    Box(int value) {
        this.value = value;
    }
}

static void replace(Box box) {
    box = new Box(99);
}

Box box = new Box(7);
replace(box);
System.out.println(box.value);
```

**Answer:** Output is `7`. Parameter reassignment changes only the local reference; Java passes the reference value. This distinction is covered in [JF-005](../01-java-fundamentals/05-pass-by-value.md).

**CA6.**

```java
class F {
    F() {
        this(1);
        System.out.println("F");
    }
    F(int n) {
        System.out.println(n);
    }
}
// new F();
```

**Answer:** This code is invalid: `this(...)` must be the first statement in a constructor. Move `System.out.println("F")` after the call.

**CA7.**

```java
class G {
    G() {
        throw new IllegalArgumentException("bad");
    }
}

G g = null;
try {
    g = new G();
} catch (IllegalArgumentException e) {
    g = null;
}
System.out.println(g);
```

**Answer:** Output is `null`. The constructor throws before `new G()` returns a reference, so assignment is not completed.

**CA8.**

```java
record R(String value) { }

var r1 = new R("x");
var r2 = new R("x");
System.out.println(r1 == r2);
System.out.println(r1.equals(r2));
```

**Answer:** Output is `false` then `true`. Records use value semantics for `equals`, but `==` remains object identity.

**CA9.**

```java
var backing = new java.util.ArrayList<String>();
backing.add("a");
var view = java.util.Collections.unmodifiableList(backing);
backing.add("b");
System.out.println(view);
```

**Answer:** Output is `[a, b]`. An unmodifiable view is backed by the mutable list and is not a defensive copy.

## 12. Follow-up questions

| Main question | Likely follow-up | What interviewer is testing |
|---|---|---|
| Constructor vs `new` | Does `new` invoke a method? | Allocation versus initialization |
| Constructor chaining | Can `this(...)` follow validation? | Java constructor syntax and canonicalization |
| Default constructor | When is it generated? | Declarative vs compiler behavior |
| Super constructor | Why is it first? | Inheritance initialization |
| Identity | Why is `==` not value equality? | Object model |
| Pass-by-value | What is copied? | Reference semantics |
| Immutable class | What must be copied? | Defensive-copy completeness |
| Static factory | Why make a constructor private? | API and subtype design |
| Builder | What is validated in `build()`? | Assembly vs invariant boundary |
| GC | What makes an object unreachable? | Reachability and retention |
| Constructor publication | Why avoid `this` escape? | Thread safety and subclass safety |
| JLS vs JVMS | What does `invokespecial` guarantee? | Specification versus implementation |

## 13. Interview-ready explanation

### 30-second answer

A class is a type definition; an object is a runtime instance with identity and state. A reference names that object and is copied by value during method calls. `new` allocates and starts construction; constructors invoke superclass and delegating constructors, initialize fields and blocks, validate invariants, and establish the object's first valid state. Static factories and builders are API choices around construction.

### 2-minute answer

Java source types declare state and behavior. Creating an instance allocates storage and invokes the constructor chain. JLS initialization starts with superclass construction, then field initializers and initializer blocks execute in textual order and the constructor body completes that level. Static fields initialize once for the class. Identity remains distinct from `equals` value semantics.

In design, constructors should establish invariants rather than expose partially built objects. Copy mutable constructor inputs and outputs, avoid `this` escape and overridable method calls, and keep resources and I/O outside simple construction. Use static factories for descriptive creation or subtype selection and builders for large optional parameter sets. Immutability and defensive copying reduce aliasing. GC reclaims unreachable objects; collection timing and heap layout are JVM implementation concerns.

### Deep-dive answer

At language level, JLS 12.5 describes creation and constructor invocation: arguments are evaluated, an instance is allocated, and constructor chains complete in subclass-safe super-to-subclass initialization order. Before the instance constructor sequence, fields have default values. Instance initializers execute as part of each constructor in its inheritance level. JLS 12.4.2 similarly synchronizes class initialization, static field and block execution, and active use.

JVMS `new` plus `invokespecial` are runtime bytecode operations, but JVM/JIT implementation details such as scalar replacement do not alter Java identity or final-field publication semantics. Construction ends by returning a reference only after the chain succeeds.

Senior design focuses on publication and invariants. Java passes reference values, not objects, so aliasing is a separate concern. Immutable components and `List.copyOf` avoid defensive-copy overhead. Where mutable components are required, copy at both constructor and getter boundaries. `Collections.unmodifiableList` is only a view. Static factories can name, cache, or select implementations; builders assemble optional state and centralize `build()` validation. Avoid publishing `this`, virtual calls, and external work in constructors. GC uses reachability, while collection timing, escape analysis, and object placement remain vendor/runtime choices.

## 14. Quick revision

- Class = type description; object = runtime instance; reference = typed handle.
- `==` compares object reference identity for normal objects; use `equals` for value semantics.
- Java passes primitives and reference values by value; it does not pass objects themselves or deep-copy them.
- `new` allocates; constructors initialize and establish invariants.
- Constructor chain: `this(...)` for same-class delegation or `super(...)` for superclass construction.
- No explicit constructor: compiler supplies a matching-accessibility no-arg constructor calling `super()`.
- Static initialization is once per class/class loader; instance initialization is per instance and per hierarchy level.
- Instance field initializers/blocks execute after `super(...)` and in textual order.
- Copy mutable inputs and outputs when state ownership is not shared.
- Prefer static factories for named/canonical/subtype creation and builders for many optional fields.
- Do not publish `this`, call overridable methods, or do remote I/O in constructors.
- GC reclaims unreachable objects; collection timing is unspecified.

## 15. Practice tasks

- [ ] Explain, from memory, class/object/reference/state/behavior/identity.
- [ ] Add constructor overloads to an existing `Invoice` type and consolidate validation in one canonical constructor.
- [ ] Implement a static factory named `ofLocalCurrency` that returns a configured subtype or throws for unsupported input.
- [ ] Create a 8–10 field immutable request using a builder and verify `build()` rejects missing fields and invalid cross-field state.
- [ ] Write and run a superclass/subclass example that demonstrates instance initialization order.
- [ ] Write an example of `this` escape and redesign it so registration occurs after construction.
- [ ] Demonstrate defensive copying of an input `List` and output getter.
- [ ] Compare memory behavior of one immutable object reused 100,000 times versus fresh mutable copies.
- [ ] Answer every foundation, intermediate, advanced, and scenario question aloud within interview limits.
- [ ] Add a Javadoc/public API note describing object ownership and mutability.

## 16. References

| Source | What it verifies | Version / date checked |
|---|---|---|
| [JLS 12.4 — Initialization of Classes and Interfaces](https://docs.oracle.com/javase/specs/jls/se21/html/jls-12.html#jls-12.4) | Static initialization and active use | Java 21, 2026-11-29 |
| [JLS 12.5 — Creation of New Class Instances](https://docs.oracle.com/javase/specs/jls/se21/html/jls-12.html#jls-12.5) | Instance creation and constructor chaining | Java 21, 2026-11-29 |
| [JLS 8.8 — Constructor Declarations](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html#jls-8.8) | Constructors, delegation and default constructors | Java 21, 2026-11-29 |
| [JLS 8.3.2 — Field Initialization](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html#jls-8.3.2) | Instance field initialization | Java 21, 2026-11-29 |
| [JVMS 6 — New and invokespecial instructions](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-6.html) | Runtime bytecode forms | Java 21, 2026-11-29 |
| [Java Language Specification](https://docs.oracle.com/javase/specs/jls/se21/html/index.html) | Java language semantics baseline | Java 21, 2026-11-29 |
| [Java Virtual Machine Specification](https://docs.oracle.com/javase/specs/jvms/se21/html/index.html) | JVM model and bytecode semantics | Java 21, 2026-11-29 |
| [JF-005: Java is pass-by-value](../01-java-fundamentals/05-pass-by-value.md) | Copying reference values, aliasing, and mutation | Repository chapter, 2026-11-29 |
| [JF-008: Immutability and defensive copying](../01-java-fundamentals/08-immutability.md) | Immutable design and copy strategies | Repository chapter, 2026-11-29 |

## 17. Open questions / items to verify

- This chapter reflects Java 21 LTS semantics. Framework-specific reflection and serialization constructor behavior varies by framework and should be checked for Spring, Jakarta Persistence, and Jackson versions used by a project.
