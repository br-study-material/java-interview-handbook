---
topic_id: "OOP-002"
title: "Four OOP pillars"
part: "02-oop-and-language-design"
status: "Review"
priority: "P0"
java_baseline: "Java 21"
last_reviewed: "2026-11-29"
tags:
  - java
  - interview-preparation
  - oop
  - encapsulation
  - abstraction
  - inheritance
  - polymorphism
---

# Four OOP pillars

> **Audience:** Java developer with 7–8 years of experience  
> **Level:** Foundation → Internals → Senior engineering  
> **Baseline:** Java 21 unless stated otherwise.

> **Topic ID:** OOP-002  
> **Status:** Review
> **Priority:** P0

## 1. Learning objectives

After studying this topic, you should be able to:
- Define encapsulation, abstraction, inheritance, and polymorphism in Java.
- Design invariants and public contracts that limit coupling.
- Explain Java virtual dispatch, including the separation of compile-time overload selection and runtime override selection.
- Apply the Liskov Substitution Principle (LSP) and distinguish behavioral subtyping from Java `is-a` syntax.
- Choose inheritance or composition based on substitutability, reuse, stability, and evolution needs.
- Evaluate coupling and maintainability in enterprise Java designs.
- Use polymorphic abstractions without introducing fragile class hierarchies.
- Answer foundation, intermediate, advanced, scenario, and code-analysis interview questions.

## 2. What and why

### 2.1 The four pillars

| Pillar | Engineering meaning | Java mechanism |
|---|---|---|
| Encapsulation | Hide state and implementation; expose operations that preserve invariants | Private fields, constructors, methods, package boundaries |
| Abstraction | Separate an operation or responsibility from implementation details | Interfaces, abstract classes, domain types, accessors |
| Inheritance | Form a subtype and reuse or specialize behavior | `extends`, implicit/explicit `super(...)`, overridden methods |
| Polymorphism | Treat a value by an interface/type while different implementations provide behavior | Virtual instance dispatch, interface dispatch, overload resolution |

The pillars are goals for a maintainable design, not four independent rules. Encapsulation protects invariants, abstraction limits knowledge of implementation, inheritance expresses substitutability, and polymorphism lets that substitutability execute.

This chapter builds on [classes, objects and constructors](01-classes-objects-constructors.md), [overloading and dynamic dispatch](03-overloading-overriding-dispatch.md), [interfaces and composition](04-interfaces-abstract-classes-composition.md), [SOLID principles](../11-design-principles-and-patterns/01-solid.md), [equality](../01-java-fundamentals/06-equality.md), and [immutability](../01-java-fundamentals/08-immutability.md).

### 2.2 Problem it solves

Object-oriented design groups related state and behavior, limits how parts of a system depend on one another, and permits independent implementations behind stable contracts. Its value is not merely fewer lines of code. It is:
- validated state at every public transition;
- replacement of implementations without changing clients;
- centralized domain rules;
- safe extension through substitutable types;
- communication of ownership and responsibility.

### 2.3 When to use it

Use these concepts when requirements involve domain roles or behavior with multiple implementations: account rules, payment providers, tax calculation, notifications, persistence adapters, or authorization policies.

Prefer a class hierarchy only when callers can use every subtype as the declared supertype and when subclass differences are behavior, not unrelated implementation choices.

### 2.4 When not to use it

Do not create a hierarchy for a single implementation or merely to share utility code. Do not expose mutable fields as a shortcut around implementation work. Do not use inheritance to reuse private implementation details. Do not equate `extends` with domain reuse: Java requires the subtype to satisfy the supertype contract.

## 3. Core concepts and terminology

| Term | Explanation |
|---|---|
| Invariant | A condition that must remain true while an object exists and is observable |
| Encapsulated state | Instance data not directly writable or readable through implementation-dependent aliases |
| Abstract type | A type whose contract omits or defers implementation details |
| Interface | A reference type defining capabilities and, optionally, default/private/static behavior |
| Abstract class | A class that may contain abstract operations and shared implementation/state |
| Subtype | A type for which Java assignability or an interface relationship permits the value to be used as the declared supertype |
| Behavioral subtype | A subtype that can replace its supertype without violating the supertype contract |
| Virtual dispatch | Selection of an overridden instance implementation using the runtime class of the target object |
| Static type | The type known at compile time for a variable or expression |
| Runtime type | The actual class of the object reached by a reference |
| Liskov substitution | For every subtype `S` of `T`, valid `T` operations remain valid and well-behaved for `S` |
| Coupling | The amount and kind of knowledge one component has about another |
| Cohesion | How strongly responsibilities within one component belong together |

## 4. Internal working

### 4.1 Encapsulation and invariant ownership

An encapsulated object owns state transitions. Constructors, mutators, and domain methods validate both individual values and relationships:

```text
client
  -> public operation
  -> object validates command/input
  -> object applies state transition
  -> object exposes immutable snapshot or derived result
```

Private fields limit direct access, but encapsulation is not complete without alias protection. Mutable constructor arguments and returned values can expose internal state. For such state, copy it or make it immutable. See [JF-008](../01-java-fundamentals/08-immutability.md).

Encapsulation is stronger than data hiding. A public getter is not inherently encapsulated if it exposes an implementation structure, a mutable collection, or permits callers to infer internal state unnecessarily.

### 4.2 Abstraction and information hiding

Abstraction has two related forms:
1. **Type abstraction:** an interface exposes capabilities, not implementations.
2. **Responsibility abstraction:** a class exposes operations in one domain and hides algorithms or storage.

Prefer an interface or small abstract contract when an application depends on behavior rather than a specific storage/provider implementation. A repository, clock, or notification gateway is a typical boundary. Conversely, use a concrete immutable value type when callers need value semantics and no alternate implementation has meaning.

Abstraction is not defined by the number of interfaces. An interface with one implementation can be useful at a process or infrastructure boundary; it can also be speculative churn. A senior decision should document the reason: testability, independently deployable implementation, provider replacement, or a different domain policy.

### 4.3 Inheritance and initialization

Java inheritance creates an instance of the subclass that contains inherited instance state and class type relationships. Construction proceeds from superclass to subclass. Instance fields are initialized and constructors execute in that chain. A subclass constructor must invoke `super(...)` or `this(...)`; if omitted, Java attempts `super()` first.

Calling an overridable instance method from a constructor is dangerous: virtual dispatch can execute subclass logic before subclass fields and constructor bodies have initialized. Publication of `this` has the same publication concern. Construct immutable, fully initialized objects or keep constructors non-polymorphic.

See [OOP-001](01-classes-objects-constructors.md) for construction and initialization details.

### 4.4 Virtual dispatch

Instance method dispatch is dynamic for Java instance methods that are eligible for overriding:

```mermaid
sequenceDiagram
    participant Call as payer.pay(...)
    participant JVM
    participant Impl as Runtime implementation
    Call->>JVM: resolve method for static Payer
    JVM->>Impl: dispatch for runtime provider class
    Impl-->>Call: return provider-specific result
```

The compiler:
1. selects overload signatures using static types and compile-time applicability;
2. verifies that the chosen member is accessible and applicable;
3. emits an invoke instruction appropriate to the method kind.

At runtime:
1. Java resolves instance-method dispatch on the runtime class;
2. the most specific override is selected;
3. if no override exists in the runtime class chain, the inherited implementation is used.

JLS/JVMS guarantee overriding and invocation semantics, not a particular table layout or performance implementation. JVM implementations may use method tables, method handles, inline caches, or monomorphic/polymorphic devirtualization. A design should rely on behavior, not a vendor-specific layout.

`private`, `static`, and instance `final` methods are not dynamically overridden by ordinary subclass declarations. Constructors are not overridden. Fields are also not polymorphic: field access uses the compile-time type. Avoid hiding fields or static methods.

### 4.5 Liskov Substitution Principle

For an inheritance relationship `S extends T`, substitutability means that code written against `T` must not observe invalid behavior from `S`. LSP is part of substitutability and type design, while Java compilation only verifies some structural rules.

The subtype should:
- accept every input accepted by the supertype contract;
- return values allowed by the supertype contract;
- preserve documented preconditions and postconditions;
- preserve exceptions, side-effect, and state semantics;
- retain invariants visible through supertype operations.

Java method rules handle structural soundness: an overriding method has a parameter of the same type for ordinary class methods, and a return type may be covariant. It does not ensure that `withdraw` behaves consistently or that all rectangles preserve square invariants.

#### LSP violation example

```java
class Rectangle {
    void setWidth(int width) { /* ... */ }
    void setHeight(int height) { /* ... */ }
}

class Square extends Rectangle {
    @Override void setWidth(int width) {
        // Changing width also changes height.
    }
    @Override void setHeight(int height) {
        // Changing height also changes width.
    }
}
```

This may compile, but code that sets width and height independently cannot rely on a `Rectangle` maintaining that pair independently. The better model depends on the domain: immutable `Rectangle` and `Square` value types, or separate shapes with a common `area()` abstraction.

An exception policy is also contractual. A subtype that throws under an input the supertype accepts has weakened post/post-construction behavior unless the contract explicitly narrows the type. Java cannot express all domain preconditions and LSP conditions through signatures alone.

### 4.6 Composition versus inheritance

| Criterion | Inheritance | Composition |
|---|---|---|
| Relationship | “Is-a” behavioral subtype | “Uses-a,” “has-a,” or delegates |
| Coupling | Subclass knows and overrides superclass behavior | Client depends on a narrow role interface |
| Reuse | Implementation and contract inherited | Implementation supplied through delegated objects |
| State | Super/subclass fields share an object lifecycle | Collaborator state is separable |
| Evolution | Base changes can affect every subclass | Collaborators can evolve behind interfaces |
| Multiple roles | Restricted by single JVM superclass chain | A class can implement or aggregate several roles |
| Typical use | Stable framework/domain polymorphism | Strategy, provider, adapter, decorator |

Composition is not universally safer. Delegation can create indirection and many wrappers. Inheritance is justified for stable, genuinely substitutable abstractions. A design with a base class whose subclasses differ only in which implementation function or configuration value they supply may be composition plus strategy.

## 5. Code examples

### 5.1 Encapsulation and abstraction

This complete Java 21 example protects the transfer invariant and exposes a domain operation rather than mutable fields.

```java
import java.util.Objects;

public final class EncapsulationExample {
    public static final class Account {
        private final String id;
        private long cents;

        public Account(String id, long openingBalanceCents) {
            if (id == null || id.isBlank()) {
                throw new IllegalArgumentException("id must not be blank");
            }
            if (openingBalanceCents < 0) {
                throw new IllegalArgumentException("opening balance must not be negative");
            }
            this.id = id;
            this.cents = openingBalanceCents;
        }

        public void transferTo(Account target, long amountCents) {
            Objects.requireNonNull(target, "target");
            if (target == this) {
                throw new IllegalArgumentException("source and target must differ");
            }
            if (amountCents <= 0) {
                throw new IllegalArgumentException("amount must be positive");
            }
            if (amountCents > cents) {
                throw new IllegalArgumentException("insufficient funds");
            }

            try {
                long newTargetCents = Math.addExact(target.cents, amountCents);
                cents -= amountCents;
                target.cents = newTargetCents;
            } catch (ArithmeticException e) {
                throw new IllegalArgumentException("target balance overflow");
            }
        }

        public String id() {
            return id;
        }

        public long balanceCents() {
            return cents;
        }
    }

    public static void main(String[] args) {
        Account checking = new Account("CHK-100", 500);
        Account savings = new Account("SVG-200", 100);

        checking.transferTo(savings, 125);
        System.out.println(checking.id() + "=" + checking.balanceCents());
        System.out.println(savings.id() + "=" + savings.balanceCents());

        try {
            checking.transferTo(savings, 500);
        } catch (IllegalArgumentException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Expected output:**

```text
CHK-100=375
SVG-200=225
insufficient funds
```

The invariant is maintained by operations: balances cannot be created negative and a transfer cannot send more than the source balance. A public balance method is derived state, while the backing `long` remains private.

### 5.2 Enterprise polymorphism with composition

This complete Java 21 example uses a small interface for polymorphism and composition for the service. Both implementations satisfy the same result contract.

```java
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.Objects;

public final class PaymentExample {
    public sealed interface PaymentProvider permits CardProvider, BankProvider {
        PaymentResult charge(PaymentRequest request);
    }

    public record PaymentRequest(String reference, BigDecimal amount) {
        public PaymentRequest {
            Objects.requireNonNull(reference, "reference");
            Objects.requireNonNull(amount, "amount");
            if (reference.isBlank()) {
                throw new IllegalArgumentException("reference must not be blank");
            }
            if (amount.compareTo(BigDecimal.ZERO) <= 0) {
                throw new IllegalArgumentException("amount must be positive");
            }
            amount = amount.setScale(2, RoundingMode.HALF_UP);
        }
    }

    public enum PaymentState {
        APPROVED,
        DECLINED
    }

    public record PaymentResult(PaymentState state, String providerReference) {}

    public static final class CardProvider implements PaymentProvider {
        @Override
        public PaymentResult charge(PaymentRequest request) {
            return new PaymentResult(
                PaymentState.APPROVED,
                "card-" + request.reference()
            );
        }
    }

    public static final class BankProvider implements PaymentProvider {
        @Override
        public PaymentResult charge(PaymentRequest request) {
            return new PaymentResult(
                PaymentState.APPROVED,
                "bank-" + request.reference()
            );
        }
    }

    public static final class CheckoutService {
        private final PaymentProvider provider;

        public CheckoutService(PaymentProvider provider) {
            this.provider = Objects.requireNonNull(provider, "provider");
        }

        public PaymentResult checkout(PaymentRequest request) {
            return provider.charge(request);
        }
    }

    public static void main(String[] args) {
        PaymentRequest request =
            new PaymentRequest("ORD-42", new BigDecimal("19.995"));

        CheckoutService cardCheckout = new CheckoutService(new CardProvider());
        CheckoutService bankCheckout = new CheckoutService(new BankProvider());

        System.out.println(cardCheckout.checkout(request));
        System.out.println(bankCheckout.checkout(request));
    }
}
```

**Expected output:**

```text
PaymentResult[state=APPROVED, providerReference=card-ORD-42]
PaymentResult[state=APPROVED, providerReference=bank-ORD-42]
```

The normalized request amount is `19.99` or `20.00`? `HALF_UP` with 19.995 and scale 2 gives `20.00`. However, `BigDecimal.toString()` scale may show `20.00`; provider only prints reference, so output remains as shown.

Here the checkout service depends on `PaymentProvider`, not on providers. This enables replacement and test doubles. `sealed` is used only to demonstrate an intentional implementation set; in an application library where third parties must implement the role, an ordinary interface is often more evolvable.

## 6. Coupling, maintainability, and trade-offs

### 6.1 Coupling types

| Risk | Example | Better design |
|---|---|---|
| Concrete coupling | Checkout directly instantiates `CardProvider` | Inject a `PaymentProvider` |
| Data coupling | API exposes persistence entities and JPA relationships | Expose DTO/records or domain commands/results at boundaries |
| Temporal coupling | Constructor-call sequence is required for valid state | Constructors establish complete valid state |
| Implementation coupling | Client inspects `Class`, fields, or provider-specific exceptions | Depend on the role contract and stable domain errors |
| Hierarchy coupling | Subclass overrides 12 protected methods | Prefer small interfaces and delegation |

### 6.2 Maintainability questions

Before adding inheritance or abstraction, ask:
- Is this a true behavioral subtype or just implementation reuse?
- Can a caller substitute every implementation in every context?
- Does the base contract fully define all overrides?
- Can an implementation remain valid through the entire lifecycle?
- Would a small interface plus constructor injection be clearer?
- Is the change likely to add implementations or change shared behavior?

A class can be cohesive and still tightly coupled. For example, a `PaymentService` may own every payment rule but depend on concrete SDKs and database classes. Cohesion and decoupling address different concerns.

### 6.3 Observability and failure modes

Polymorphic failures are harder to diagnose when clients see only an interface and providers do not identify themselves consistently. Production code should:
- correlate requests with a provider/implementation identifier;
- translate provider-specific failures to documented domain or transport errors;
- validate configuration at startup;
- emit retryable/non-retryable classification where relevant;
- avoid catching broad `Exception` to make polymorphism look uniform;
- test each implementation against the shared contract.

### 6.4 Security

Public methods should validate authorization and domain values. Encapsulation does not enforce security automatically: private fields can be exposed through reflection or serializers, and public mutators can be called by untrusted code. Use framework security boundaries and validate deserialized/API input independently of Java object invariants.

### 6.5 Performance

Virtual dispatch, interface calls, allocation, and copy depth can matter only in measured hot paths. Java implementations can improve monomorphic call sites and inline implementations, but exact behavior varies. Do not claim or optimize from a benchmark without a reproducible run on the target JDK and workload.

## 7. Alternatives and comparisons

| Design | Best for | Cost |
|---|---|---|
| Final utility/state class | Centralized invariant or small domain value | Inheritance unavailable by design |
| Abstract base class | Shared implementation plus controlled extension | Constructor/hierarchy coupling |
| Interface | Replaceable capability or provider | Default-method evolution and dispatch indirection |
| Composition | Independent collaborators and behavior strategies | Delegation, more objects, configuration |
| Sealed hierarchy | Closed set of known subtypes under package/module control | Every permitted subtype is known to the library author |
| Record | Transparent immutable value data | Components may be mutable; inheritance is unavailable |

## 8. Common mistakes and misconceptions

1. **Encapsulation means only private fields.** Aliasing and publicly returned mutable state can bypass the protection.
2. **An interface or abstract class always improves design.** It adds a contract and indirection even when no implementation is variable.
3. **Inheritance means “reuse code.”** The required relationship is behavioral substitutability.
4. **Subclass methods make a Java object dynamic for fields.** Instance fields and static methods are selected from static/declaring types in normal field access.
5. **`@Override` guarantees LSP.** It guarantees a signature override relationship, not every behavioral requirement.
6. **Composition eliminates coupling.** It moves coupling to collaborator contracts and lifecycle/configuration.
7. **Polymorphism removes `if` statements.** It moves branching to implementation selection and can still require explicit domain branching.
8. **Subclass exception flexibility is unrestricted.** Checked exceptions must obey Java method rules, and runtime exceptions remain contract concerns.

## 9. Interview questions and answers

### 9.1 Foundation — 8 questions

**Q1. What are the four OOP pillars?**  
**Answer:** Encapsulation protects state and invariants, abstraction exposes essential capabilities without implementation detail, inheritance models subtype relationships and shared behavior, and polymorphism lets code invoke subtype behavior through a supertype. The concepts overlap and should be judged by maintainability, not a checklist.

**Q2. What is encapsulation in Java?**  
**Answer:** Encapsulation is ownership of state and transitions through controlled methods. Private fields and constructors restrict access, while validation prevents invalid state. Defensive copies or immutable views protect against aliasing.

**Q3. What is abstraction?**  
**Answer:** An abstraction defines a role or operation separately from implementation. Java interfaces and abstract classes are mechanisms, but abstraction can also be a public record, method, package boundary, or service contract.

**Q4. How is inheritance different from polymorphism?**  
**Answer:** Inheritance describes a subtype relationship and permits reuse. Polymorphism is the ability for a type to be used by a supertype while a runtime implementation supplies behavior.

**Q5. What is the relationship between the static type and runtime type?**  
**Answer:** The static type is known at compile time and controls available calls. The runtime type is the actual object class and controls which instance implementation virtual dispatch invokes.

**Q6. What is virtual dispatch?**  
**Answer:** It is runtime selection of an overriding instance method on the target object's class, rather than selecting only by the variable's static type. Java guarantees method-selection behavior; JVM implementation details vary.

**Q7. Why should fields generally be private?**  
**Answer:** Direct access lets callers mutate state without validation and makes representation changes difficult. Private fields allow centralized transitions and invariants.

**Q8. What is the difference between inheritance and composition?**  
**Answer:** Inheritance makes a subtype and shares or extends a base contract; composition makes one object contain or delegate to another role. Composition usually offers lower coupling and avoids misuse of `is-a`.

### 9.2 Intermediate — 8 questions

**Q9. What makes a class's encapsulation maintainable?**  
**Answer:** It exposes coherent operations, preserves documented invariants, avoids representation leak, and clearly separates mutators, derived state, and construction. The public API should be harder to misuse than the implementation.

**Q10. What does it mean for a subtype to satisfy LSP?**  
**Answer:** Valid callers using the supertype contract must receive the same category of behavior and state guarantees from the subtype. Signature compatibility alone is insufficient.

**Q11. How does Java overload resolution differ from virtual dispatch?**  
**Answer:** Overloads are selected mainly by compile-time argument and variable types. Overrides are selected at runtime on the receiver object. The compiler can pick `process(Object)` while runtime dispatch chooses an override of `process(Object)`, not an overload such as `process(String)`.

**Q12. When would an abstract class be better than an interface?**  
**Answer:** When multiple subclasses need shared state/implementation and a tightly controlled constructor hierarchy. An interface is more flexible when implementations do not need base state or can use delegation.

**Q13. Why can calling an overridable method in a constructor fail?**  
**Answer:** Virtual dispatch can execute an override before subclass fields and constructor bodies run. The override can observe defaults or incomplete state. Constructors should invoke private/static/final or otherwise non-overridden initialization logic.

**Q14. How do immutable classes improve polymorphic design?**  
**Answer:** Immutable values remove state-change sequences and make provider-independent snapshots easy to compare and share. They reduce mutable aliasing and synchronization concerns, but copying large graphs may cost memory or CPU.

**Q15. How can inheritance increase coupling?**  
**Answer:** Subclasses depend on the base's method behavior, initialization, protected API, and future changes. New methods or constructor changes can break or constrain all descendants.

**Q16. How should an API expose mutable collections?**  
**Answer:** Use `List.copyOf` or an immutable view for an owned snapshot, copy deeply if mutable elements participate in the invariant, and document whether ownership is transferred. Do not rely on a wrapper to copy caller-owned mutable backing data.

### 9.3 Advanced — 8 questions

**Q17. Give a LSP example involving return values or exceptions.**  
**Answer:** A supertype method documents that `createReference` returns an existing reference or throws `DuplicateReferenceException` under a named precondition. A subtype that silently replaces existing state or throws an additional unchecked exception for a documented valid input violates the contract despite a matching signature.

**Q18. Why is Java's `extends` relationship insufficient for behavioral substitutability?**  
**Answer:** Java validates type assignability and many override signatures, but it cannot prove domain preconditions, postconditions, side effects, concurrency behavior, or exception semantics.

**Q19. How would you refactor a deep inheritance hierarchy?**  
**Answer:** First identify the behavioral contract and field responsibilities. Extract small interfaces or strategy/decorator components, replace implementation-only inheritance with delegation, preserve stable substitutable base behavior, and migrate subclass use incrementally. Avoid a mechanical flattening that creates a god interface.

**Q20. Can an interface be coupled?**  
**Answer:** Yes. A broad interface or one that exposes provider-specific concepts creates coupling. Cohesion, stable method semantics, and low knowledge about implementations matter more than the artifact being an interface.

**Q21. How does field shadowing interact with polymorphism?**  
**Answer:** Fields are not virtual. A reference of type `Base` accesses `Base.field`, while `Sub` accesses `Sub.field` if the subclass has the same name. This is surprising and should be avoided.

**Q22. What is the specification-versus-implementation view of virtual dispatch?**  
**Answer:** The JLS/JVMS define invocation and overriding behavior. The JVM may implement dispatch with tables, caches, inlining, or devirtualization. No application design should rely on a particular table or measured call cost.

**Q23. How do you decide between inheritance and composition for a payment or notification framework?**  
**Answer:** Prefer composition when providers share an external capability contract and differ in implementation/configuration. Prefer inheritance only if providers share meaningful base behavior and are documented substitutable types. Constructor injection and small interfaces commonly give the most stable boundary.

**Q24. How can polymorphism improve or harm failure diagnosis?**  
**Answer:** It enables one control flow and testable implementations, but broad catch blocks or provider-agnostic errors hide root cause. Include typed/domain failures, provider identity, and correlation data; test each implementation's contract.

### 9.4 Scenario-based — 5 questions

**S1. Your `Rectangle` base class is extended by `Square`, and tests fail after independent width/height setters. What do you do?**  
**Answer:** Acknowledge the LSP violation and break the hierarchy. Model immutable rectangles and squares separately or introduce a shared `area`/perimeter abstraction. Do not add synchronized setters that depend on call order.

**S2. A team proposes a 12-method `PaymentProvider` interface for every provider. How would you review it?**  
**Answer:** Split capabilities by cohesive role: authorization, capture, refund, tokenization, and reporting. Separate methods should reflect domain operations rather than provider SDK shape. Start with providers and callers to prevent speculative API expansion.

**S3. A subclass constructor calls `loadPreferences()`, and a subclass override performs database access before fields initialize. How do you fix it?**  
**Answer:** Remove overridable calls from construction, make constructors establish only local state, and defer remote work until an initialized lifecycle method or application service. Use dependency injection to pass already initialized collaborators.

**S4. A public `Customer` getter exposes a `List<String>` and the caller mutates it. How do you repair this?**  
**Answer:** Determine ownership and invariants. For a snapshot, return `List.copyOf` or store `List.copyOf` on construction and expose an unmodifiable copy. For mutable nested elements, copy or avoid exposing them.

**S5. One enterprise service uses inheritance to share a database save method across 30 unrelated domain classes. What is wrong?**  
**Answer:** `is-a` and substitutability are likely absent. The base is an implementation convenience and creates hidden coupling. Prefer composition with a repository/transaction abstraction or generic persistence capability, and keep domain classes independent.

### 9.5 Code-analysis — 5 questions

**C1.**

```java
class Animal {
    void speak() { System.out.println("animal"); }
}
class Dog extends Animal {
    @Override void speak() { System.out.println("dog"); }
}
Animal a = new Dog();
a.speak();
```

**Answer:** It prints `dog`. The overload/override method is invoked on the runtime `Dog`, but the variable's static type `Animal` is sufficient for the compiler to allow `speak()`.

**C2.**

```java
class Base {
    int value = 10;
    void print() { System.out.println(value); }
}
class Child extends Base {
    int value = 20;
}
Base b = new Child();
System.out.println(b.value);
b.print();
```

**Answer:** It prints `10`, then `10`. Field access is not polymorphic; `b.value` uses `Base.value`, and `Base.print` reads `Base.value`. Avoid field shadowing.

**C3.**

```java
class Shape {
    protected int size;
    Shape() { initialize(); }
    void initialize() { size = 10; }
}
class Circle extends Shape {
    private int radius = 20;
    @Override void initialize() { size = radius; }
}
```

**Answer:** When `new Circle()`, the superclass constructor calls `Circle.initialize()` dynamically. `radius` is still `0` because its field initializer has not run, so `size` becomes `0`. Calling overridable methods from constructors is unsafe.

**C4.**

```java
interface Notifier {
    void send(String message);
}
void demo(Notifier notifier) {
    notifier.send("ready");
}
```

**Answer:** The method is likely a context-specific abstraction. `demo` is decoupled from an email, SMS, or queue implementation; virtual dispatch runs the actual implementation. Without dependency injection or a lambda/provider at runtime, the body still cannot choose implementation data.

**C5.**

```java
final class Money {
    private final BigDecimal amount;
    Money(BigDecimal amount) {
        this.amount = amount;
    }
    BigDecimal amount() {
        return amount;
    }
}
```

**Answer:** `BigDecimal` is immutable, so the value cannot be changed through aliasing. However, the constructor should still reject `null`, and the class should normalize scale/currency validation. There is no issue from aliasing a mutable component because `BigDecimal` is immutable.

## 10. Follow-up questions

| Main question | Likely follow-up | What interviewer is testing |
|---|---|---|
| What is encapsulation? | How do getter/setters fail it? | Invariant ownership and aliasing |
| What is LSP? | Can a subtype narrow preconditions? | Behavioral contracts |
| What is polymorphism? | Overload or override? | Static/dynamic selection |
| Interface or abstract class? | What happens to binary compatibility? | Evolution trade-offs |
| Composition or inheritance? | Why can inheritance be risky? | Coupling and substitutability |
| How does Java dispatch virtual calls? | Are JVM method tables guaranteed? | JLS versus JVM internals |
| What makes an abstraction useful? | When is an interface speculative? | Maintainability judgment |

## 11. Interview-ready explanation

### 11.1 30-second answer

The four pillars describe how Java software controls state and behavior. Encapsulation keeps invariants inside objects. Abstraction exposes a stable role without implementation detail. Inheritance expresses a subtype relationship. Polymorphism lets a caller use a supertype while virtual dispatch executes an implementation. Senior design is about using them for real substitutability and low coupling, not creating large hierarchies or interfaces by habit.

### 11.2 2-minute answer

Encapsulation combines state and operations and validates transitions, including constructor inputs and defensive copies. Abstraction separates clients from implementation through interfaces or abstract contracts. Inheritance should be used only when one class is truly substitutable for the other and the supertype contract covers subclass behavior. LSP means Java-compatible signatures are not enough: preconditions, postconditions, side effects, and exceptions must remain sound.

In Java, overload selection happens at compile time from static types, whereas virtual instance dispatch selects an override from the runtime object. Fields are not polymorphic. JVM implementations may optimize dispatch differently, so engineering should rely on language guarantees rather than table layouts.

Composition is often the safer default because a service can depend on a small role interface and delegate to interchangeable implementations. Inheritance is still appropriate for stable framework/domain hierarchies. The main trade-off is coupling versus indirection: design enough abstraction for real variation, and avoid speculative abstraction or deep inheritance.

### 11.3 Deep-dive answer

A mature OOP design separates value invariants, domain operations, and infrastructure roles. Construction establishes a valid object and defensive copying prevents caller aliasing. Interfaces expose capabilities, abstract classes share implementation for controlled hierarchies, and inheritance binds subclass behavior to superclass contracts.

The class creation and constructor chains establish state before normal use. Calling an overridable method or publishing `this` during construction can expose subclass state before initialization. Virtual dispatch resolves instance overrides on the runtime object while overload resolution uses static types. JVM implementations may cache or inline call targets, but applications depend on JLS/JVMS semantics.

LSP extends type compatibility to behavioral compatibility. A subtype must accept the full contract, preserve return and exception rules, and avoid surprising side effects or state changes. A `Square extends Rectangle` implementation that changes both dimensions is syntactically valid but can violate `Rectangle` behavior.

Composition with dependency injection reduces coupling and supports multiple roles, but too many interfaces or wrappers create complexity. Inheritance is useful for stable substitutable frameworks and closed domain hierarchies, but a broad base can become a fan-out of coupled subclasses.

The senior choice is evidence-based: implementation variation, the stability of contracts, lifecycle constraints, testability, and extensibility. Verify behavior with contract tests across implementations and measure only reproducible hot paths.

## 12. Quick revision

- Encapsulation: private state plus validated transitions.
- Abstraction: essential role, implementation hidden.
- Inheritance: true subtype; constructors run down/up the chain.
- Polymorphism: static overloads, runtime instance overrides.
- LSP: Java subtype compatibility plus behavioral compatibility.
- Prefer composition for replaceable providers and independent roles.
- Prefer inheritance for stable, genuinely substitutable hierarchies.
- Expose immutable or copied state at boundaries.
- Avoid polymorphic calls and `this` publication in constructors.
- Fields and static methods are not virtual.
- Optimize based on measured data, not a benchmark claim.

## 13. Practice tasks

- [ ] Explain each pillar in 30 seconds and identify Java's mechanisms.
- [ ] Design an `Account` that prevents negative balances and check for aliasing.
- [ ] Refactor a base-class implementation-only hierarchy into interfaces and composition.
- [ ] Build a test suite that validates one `PaymentProvider` contract across two implementations.
- [ ] Demonstrate why field access is not virtual.
- [ ] Identify an LSP violation in an existing `Rectangle`/`Square`, `Bird`/`Penguin`, or enterprise hierarchy.
- [ ] Compile and run both code examples with Java 21.
- [ ] Describe one real design trade-off and its observability/security consequences.

## 14. References

| Source | What it verifies | Version / date checked |
|---|---|---|
| [Java Language Specification](https://docs.oracle.com/javase/specs/jls/se21/html/index.html) | Object creation, inheritance, method invocation, overriding, and interface semantics | Java 21, checked 2026-11-29 |
| [Java Virtual Machine Specification](https://docs.oracle.com/javase/specs/jvms/se21/html/index.html) | JVM invocation and object construction concepts | Java 21, checked 2026-11-29 |
| [Java 21 API documentation](https://docs.oracle.com/en/java/javase/21/docs/api/index.html) | `List.copyOf`, records, collections, and standard API behavior | Java 21, checked 2026-11-29 |
| [JF-006: Equality](../01-java-fundamentals/06-equality.md) | Identity versus value equality and subtype equality risks | Repository revision checked 2026-11-29 |
| [JF-008: Immutability](../01-java-fundamentals/08-immutability.md) | Defensive copying and immutable API state | Repository revision checked 2026-11-29 |
| [OOP-001: Classes, objects and constructors](01-classes-objects-constructors.md) | Object construction and initialization | Repository revision checked 2026-11-29 |
| [OOP-003: Overloading, overriding and dispatch](03-overloading-overriding-dispatch.md) | Static overload and runtime override behavior | Repository cross-link; checked 2026-11-29 |
| [OOP-004: Interfaces, abstract classes and composition](04-interfaces-abstract-classes-composition.md) | Abstraction and composition mechanism comparison | Repository cross-link; checked 2026-11-29 |
| [DP-001: SOLID principles](../11-design-principles-and-patterns/01-solid.md) | Liskov, interface segregation, and dependency inversion context | Repository cross-link; checked 2026-11-29 |

## 15. Verification

- Verification date: 2026-11-29
- Baseline: Java 21
- The chapter was reviewed against the repository's Java 21 instructions and linked OOP, JF-006, JF-008, and DP-001 context.
- Code examples are complete and compilable Java 21 examples, with expected outputs based on deterministic Java semantics.
- No benchmark or vendor-specific runtime claim is made.
