---
topic_id: "OOP-004"
title: "Interfaces, abstract classes and composition"
part: "02-oop-and-language-design"
status: "Review"
priority: "P0"
java_baseline: "Java 21"
last_reviewed: "2026-11-29"
tags:
  - java
  - interview-preparation
  - oop
  - interfaces
  - abstract-classes
  - composition
  - dependency-injection
---

# Interfaces, abstract classes and composition

> **Audience:** Java developer with 7–8 years of experience  
> **Level:** Foundation → Internals → Senior engineering  
> **Baseline:** Java 21 unless stated otherwise.

> **Topic ID:** OOP-004  
> **Status:** Review
> **Priority:** P0

## 1. Learning objectives

After studying this topic, you should be able to:
- Define interface contracts and distinguish structural capability from implementation inheritance.
- Choose between an interface, abstract class, sealed hierarchy, concrete class, and composition.
- Explain implicit public/abstract interface members, constants, default methods, static methods, private methods, and private static methods.
- Resolve conflicting default methods and diamond inheritance deliberately.
- Use composition and delegation to favor change and testability over deep inheritance hierarchies.
- Apply dependency inversion and dependency injection in REST, service, and provider architecture.
- Design interface evolution without breaking source or binary compatibility.
- Answer foundation, intermediate, advanced, scenario, and code-analysis interview questions.

This chapter complements [OOP-002: Four OOP pillars](02-oop-pillars.md), [OOP-003: Overloading, overriding and dynamic dispatch](03-overloading-overriding-dispatch.md), [MOD-007: Default and static interface methods](../05-java-modern-features/07-interface-evolution.md), and [SPR-003: Dependency injection and bean lifecycle](../12-spring-framework-and-spring-boot/03-di-and-bean-lifecycle.md).

## 2. What and why

### 2.1 Definitions

An **interface** is a reference type that declares a capability contract. Before Java 8 it was almost entirely abstract. Java 21 interfaces may contain:
- abstract instance methods;
- constants;
- default instance methods;
- static methods;
- private instance methods;
- private static methods;
- nested types;
- static fields, which are public, static, and final;
- nested types, which are public and static when declared directly in an interface.

An **abstract class** is an incomplete class. It may declare abstract methods, hold state and constructors, and provide non-public methods and implementation. A concrete subclass supplies the missing behavior.

**Composition** builds behavior from collaborating objects. **Delegation** forwards an operation to one of those objects. Composition should be represented with fields and constructor/setter injection rather than inheritance merely for code reuse.

**Dependency inversion** makes policy depend on abstraction, while infrastructure implementations depend on that policy. It does not mean “inject every concrete object”; it means defining boundaries at meaningful responsibilities.

**Dependency injection** supplies a collaborator from outside an object, instead of constructing or looking it up inside it. Constructor injection makes dependencies visible and object state complete before publication.

### 2.2 Problem it solves

Interfaces and abstract classes allow callers to depend on behavior that implementations may change. Composition prevents implementation reuse from becoming is-a coupling. Together they improve:
- replacement of storage and third-party providers;
- isolated tests;
- extensibility and API evolution;
- separation of domain policy from infrastructure;
- independent deployment of stable modules.

Abstraction has a cost: indirection, additional types, delegation, and more difficult tracing. A useful boundary is usually a stable subsystem responsibility, not a separate interface for every class.

### 2.3 When to use it

| Need | Prefer | Reason |
|---|---|---|
| Several unrelated implementations expose one capability | Interface | Models replaceable behavior |
| A type has mandatory and optional operations | Interface plus default/private methods | Optional behavior can be shared carefully |
| Implementations share state or protected template behavior | Abstract class | Constructors and instance state can be owned once |
| Mix capabilities such as `AuditPolicy` and `RateLimiter` | Composition or interfaces | Java inheritance has one class superclass |
| A reusable algorithm has varying steps | Abstract class template or strategy interface | Template controls order; strategy separates complete policies |
| Infrastructure can be swapped | Interface + constructor injection | System policy stays independent of adapter |
| One implementation, no replacement reason | Concrete class | Avoid speculative abstraction |

### 2.4 When not to use it

Do not introduce an interface for “mockability” alone. Do not use an abstract class for utility methods or a stateless marker; Java 21 has static imports and interfaces for some of those needs, but utility classes may simply be final with private constructors.

Do not turn every implementation detail into a protected hook. Protected extension points are public API in practice and create initialization and state synchronization hazards. Prefer final domain classes and strategy composition unless stable framework-style extension is intended.

## 3. Core concepts and terminology

| Term | Meaning |
|---|---|
| Contract | The externally visible operations and documented preconditions, postconditions, exceptions, and state effects |
| Abstract method | An instance method without implementation; implementations must provide it |
| Default method | Interface instance method with a body; inherited by implementations unless overridden |
| Interface constant | A public static final field declared in an interface |
| Static interface method | Invoked through the interface name, not inherited as a class member by implementing classes |
| Private interface method | Helper usable only by code in the declaring interface |
| Abstract class | A class that may be incomplete and may hold state and constructors |
| Template method | An abstract/base-class algorithm that invokes overridable steps in a fixed sequence |
| Strategy | A collaborator interface selected to change a single algorithm or policy |
| Delegation | Forwarding an operation to another object |
| DIP | High-level policy should not depend on low-level implementation details |
| IoC | Object construction/composition is delegated to a container or factory |
| DI | A concrete dependency is supplied, rather than discovered or constructed internally |
| Binary compatibility | Existing compiled call/field bytecode continues to link and run |
| Source compatibility | Existing source continues to compile |
| Diamond inheritance | A class inherits two paths to the same interface or default method |

## 4. Internal working

### 4.1 Interface declaration semantics

Interface method and field modifiers are governed by JLS defaults:

```text
method:
  no modifier                 -> public abstract instance method
  default                     -> public instance method with body
  static                      -> public static method with body
  private                     -> private instance/helper method
  private static              -> private static/helper method

field:
  no modifier                 -> public static final
```

Most modifiers may still be written explicitly, but adding them is redundant. Unlike classes, interfaces do not have instance fields. Java 21 permits `static` and `private` utility implementation in interface bodies, but it does not turn an interface into an instance object.

An interface name can also be a supertype. Assignment and cast rules determine type relationships; virtual dispatch still uses the runtime implementation. `invokeinterface` is used for interface calls; the JVM may optimize or cache dispatch, but the JLS and JVM specification define semantics rather than a specific table layout.

### 4.2 Abstract-class versus interface state

```mermaid
flowchart TD
    D[Need to share?] -->|One operation family + capability| I[Interface]
    D -->|Shared state/constructor invariant| A[Abstract class]
    D -->|Replace algorithm via object| C[Composition + strategy]
    D -->|Framework-style stable extension| T[Template + abstract class]
    I --> E[Could evolve implementation through default/private/static methods]
    A --> F[Protected template/constructor; keep hooks narrow]
```

An abstract class is useful for a true template and shared initialization. It can contain private state, constructors, protected implementation, and final/flexible methods. An interface cannot contain an instance field or constructor, although it can declare nested types and shared static helpers.

If a domain concept has common invariant state and only a few deliberate extension points, an abstract class may be better. If implementations are independent, test doubles are important, or a class may implement several capabilities, prefer interfaces and composition.

### 4.3 Constants

Constants can be declared in interfaces, but they can create accidental coupling:

```java
interface HttpLimits {
    int MAX_RETRIES = 3; // public static final
}
```

It is exported as public API and implementations technically inherit public static fields. A class that uses `MAX_RETRIES` only needs to link to the interface. For production code, constants are often better in a dedicated immutable configuration or enum/domain object. If a provider protocol genuinely defines a stable constant, an interface constant is reasonable.

An abstract class can provide `protected static final` implementation constants, but protected constants are still inherited and can be hidden. Name and domain ownership matter more than modifier notation.

### 4.4 Default, static, and private methods

Default methods support API evolution. They are not a general substitute for class inheritance. They execute in the implementation object and may call abstract and private interface methods.

```java
interface ReportGenerator {
    String generate();

    default String generateAndWrap() {
        return wrap(generate());
    }

    private String wrap(String value) {
        return "[" + value + "]";
    }

    static boolean isSupportedFormat(String format) {
        return format != null && (format.equals("CSV") || format.equals("JSON"));
    }
}
```

`generateAndWrap()` is instance behavior. `wrap()` is private to the interface and unavailable to implementers. `isSupportedFormat()` is accessible as `ReportGenerator.isSupportedFormat(...)`, not as `SomeReport.isSupportedFormat(...)`. A subclass/implementing class may declare a method with the same signature as a static interface method; that is not overriding.

Private interface methods reduce default-method duplication and should not expose implementation. Private static methods reduce duplication among static methods. They were added to keep interface helper methods private and do not create public API.

### 4.5 Default-method conflict resolution

Java has predictable diamond rules:

1. An override declared by the class wins over all defaults.
2. An override declared by a subinterface wins over a superinterface default.
3. Otherwise, if two maximally specific unrelated interfaces provide different defaults, implementing code must resolve the conflict.

Resolution may choose one implementation or combine implementations:

```java
interface Left  { default String label() { return "L"; } }
interface Right { default String label() { return "R"; } }

class Combined implements Left, Right {
    @Override
    public String label() {
        return Left.super.label() + "/" + Right.super.label();
    }
}
```

`Left.super.label()` is legal because `Left` is a direct superinterface. If one interface extends the other:

```java
interface Base { default String label() { return "base"; } }
interface Derived extends Base {
    @Override default String label() { return "derived"; }
}
```

`Derived`'s default is more specific and wins. A class implementing `Base` and `Derived` does not face the unrelated-conflict rule because `Base` is inherited through `Derived`.

Diamond conflict rules apply at source declaration and are not inferred from method content. A class cannot remain silent if unrelated defaults have different bodies.

### 4.6 Diamond inheritance

Interfaces support multiple interface inheritance. The JVM object does not duplicate the state of separate interface supertypes because interfaces have no instance fields. It creates a single class instance and dispatches methods from the declared type hierarchy.

```mermaid
flowchart TD
    O[Object: Combined] --> L[Left default label]
    O --> R[Right default label]
    L --> OI[Shared Object supertype]
    R --> OI
```

The diagram is only conceptual: Java's type relation is `Combined -> Left/Right -> Object`. When no conflict exists, inherited behavior is not duplicated or multiplied. If both interfaces declare abstract `label()`, the class implements one method and fulfills both contracts.

### 4.7 Composition and delegation

```text
OrderService
  -> holds PaymentGateway
  -> holds TaxPolicy
  -> delegates pay/calculate
```

Composition expresses has-a/uses-a relationships and typically enables runtime replacement:

```java
final class DeliveryCalculator {
    private final DistancePolicy policy;
    DeliveryCalculator(DistancePolicy policy) { this.policy = policy; }
    long feeKm(long km) { return policy.calculate(km); }
}
```

Delegation forwards part of behavior. Decorator composition adds cross-cutting behavior:

```java
final class LoggingGateway implements PaymentGateway {
    private final PaymentGateway delegate;
    // log, validate or measure, then delegate.operation()
}
```

The decorator and implementation both satisfy `PaymentGateway`, so callers do not know the chain shape.

### 4.8 Dependency inversion and injection

Dependency inversion has two roles:
- **High-level policy:** “place an order” and enforce business rules.
- **Low-level detail:** payment provider, database, queue, HTTP client.

The policy declares interface boundaries. Adapters implement them. Constructor injection moves construction to the composition root:

```text
composition root
  -> create CardPaymentProvider
  -> create PaymentGateway
  -> create CheckoutService(gateway)
  -> create REST handler(service)
```

Spring and other containers may automate this assembly, as discussed in [SPR-003](../12-spring-framework-and-spring-boot/03-di-and-bean-lifecycle.md). Plain Java constructor injection remains valid and testable before a framework is introduced.

Avoid service locators: calling `Container.get(...)` from domain code conceals dependencies and makes initialization order/test setup implicit. Avoid field injection: it delays missing-dependency errors and makes manually constructing the object harder.

### 4.9 API evolution

Adding a default method to an interface can preserve binary compatibility for existing implementors, but it is not risk-free. Existing implementations may inherit behavior they never knew or were not designed to support.

Evolution rules:
- adding a new abstract interface method is source-breaking for implementors and binary-linking incompatible without a default;
- adding a default method can preserve old implementation binaries, but semantics must fit every implementation;
- changing default behavior can change every implementation that depended on inheritance;
- removing a public interface member can break source and binary clients;
- changing a method return type or parameter list is a breaking change;
- adding `@FunctionalInterface` is usually compatible if the interface already has exactly one abstract method;
- static interface methods are not inherited and are less disruptive to implementors;
- private methods are implementation details of that interface and do not affect implementors.

For binary compatibility, test a new interface JAR against a compiled old implementation JAR. For source compatibility, compile an old source client. A default method should be documented and only introduced when every existing implementation can satisfy its contract. When semantics cannot be guaranteed, use a new interface or an abstract adapter, or release a major API version.

## 5. Code examples

### 5.1 Interface features and conflict resolution

This complete Java 21 example demonstrates abstract, default, private, static, and private-static interface members plus a diamond conflict.

```java
interface Formatter {
    String format(String value); // implicitly public abstract

    default String decorate(String value) {
        return brackets(normalize(value));
    }

    private String normalize(String value) {
        return value == null ? "" : value.trim();
    }

    private String brackets(String value) {
        return "[" + value + "]";
    }

    static boolean isBlank(String value) {
        return blank(value);
    }

    private static boolean blank(String value) {
        return value == null || value.isBlank();
    }
}

interface UpperCase extends Formatter {
    @Override
    default String decorate(String value) {
        return "[" + FormatterName.toUpper(format(value)) + "]";
    }
}

interface WithPeriod extends Formatter {
    @Override
    default String decorate(String value) {
        return "[" + format(value) + ".]";
    }
}

final class FormatterName {
    static String toUpper(String value) {
        return value == null ? "" : value.toUpperCase(java.util.Locale.ROOT);
    }
}

final class JsonFormatter implements Formatter, UpperCase, WithPeriod {
    @Override
    public String format(String value) {
        return value == null ? "" : value.trim();
    }

    @Override
    public String decorate(String value) {
        // UpperCase and WithPeriod are unrelated; explicitly select and combine.
        return UpperCase.super.decorate(value) + "/" + WithPeriod.super.decorate(value);
    }

    static void main(String[] args) {
        JsonFormatter formatter = new JsonFormatter();
        System.out.println(formatter.format("  Java  "));
        System.out.println(formatter.decorate("  Java  "));
        System.out.println(Formatter.isBlank(" "));
    }
}
```

Expected output:

```text
Java
[JAVA]/[Java.]
true
```

The `UpperCase` and `WithPeriod` interfaces do not share a default descendant. `JsonFormatter` must resolve `decorate()`, even though both indirectly inherit `Formatter`.

### 5.2 Enterprise REST/service/provider example

The example is framework-neutral. A real HTTP library is not required because the `RestHandler` models a controller boundary. It demonstrates constructor injection, delegation, DIP, and an in-memory adapter.

```java
import java.util.LinkedHashMap;
import java.util.Map;
import java.util.Objects;
import java.util.concurrent.ConcurrentHashMap;

sealed interface PaymentResult permits PaymentResult.Approved, PaymentResult.Declined {
    record Approved(String transactionId) implements PaymentResult {}
    record Declined(String reason) implements PaymentResult {}
}

interface PaymentGateway {
    PaymentResult pay(String customerId, long cents);
}

final class CardPaymentGateway implements PaymentGateway {
    @Override
    public PaymentResult pay(String customerId, long cents) {
        if (customerId == null || customerId.isBlank()) {
            return new PaymentResult.Declined("customer-required");
        }
        if (cents <= 0) {
            return new PaymentResult.Declined("invalid-amount");
        }
        return new PaymentResult.Approved("txn-" + customerId + "-" + cents);
    }
}

interface PaymentRepository {
    void save(String customerId, long cents, PaymentResult result);
}

final class InMemoryPaymentRepository implements PaymentRepository {
    private final Map<String, PaymentResult> payments = new ConcurrentHashMap<>();

    @Override
    public void save(String customerId, long cents, PaymentResult result) {
        payments.put(customerId, result);
    }

    int size() {
        return payments.size();
    }
}

final class CheckoutService {
    private final PaymentGateway gateway;
    private final PaymentRepository repository;

    CheckoutService(PaymentGateway gateway, PaymentRepository repository) {
        this.gateway = Objects.requireNonNull(gateway);
        this.repository = Objects.requireNonNull(repository);
    }

    public PaymentResult checkout(String customerId, long cents) {
        PaymentResult result = gateway.pay(customerId, cents);
        if (customerId != null && !customerId.isBlank()) {
            repository.save(customerId, cents, result);
        }
        return result;
    }
}

record PaymentRequest(String customerId, long cents) {}

final class PaymentRestHandler {
    private final CheckoutService service;

    PaymentRestHandler(CheckoutService service) {
        this.service = Objects.requireNonNull(service);
    }

    public Map<String, Object> post(PaymentRequest request) {
        if (request == null) {
            return Map.of("status", 400, "error", "body-required");
        }
        PaymentResult result = service.checkout(request.customerId(), request.cents());
        Map<String, Object> response = new LinkedHashMap<>();
        return switch (result) {
            case PaymentResult.Approved approved -> {
                response.put("status", 200);
                response.put("transactionId", approved.transactionId());
                yield response;
            }
            case PaymentResult.Declined declined -> {
                response.put("status", 422);
                response.put("error", declined.reason());
                yield response;
            }
        };
    }

    static void main(String[] args) {
        InMemoryPaymentRepository repository = new InMemoryPaymentRepository();
        CheckoutService service =
                new CheckoutService(new CardPaymentGateway(), repository);
        PaymentRestHandler handler = new PaymentRestHandler(service);

        System.out.println(handler.post(new PaymentRequest("cust-7", 12_500)));
        System.out.println(handler.post(new PaymentRequest("", 12_500)));
        System.out.println("saved=" + repository.size());
    }
}
```

Expected output:

```text
{status=200, transactionId=txn-cust-7-12500}
{status=422, error=customer-required}
saved=1
```

HTTP status mapping, authentication, idempotency, and transaction boundaries are omitted. In Spring, this structure becomes a controller calling an injected `@Service`, but the Java contracts should remain testable and independent.

### 5.3 Abstract-class template example

```java
abstract class BatchImport {
    public final int run(java.util.List<String> rows) {
        int imported = 0;
        for (String row : rows) {
            if (validate(row)) {
                imported += 1;
                onAccepted(row);
            } else {
                onRejected(row);
            }
        }
        onComplete(imported);
        return imported;
    }

    protected abstract boolean validate(String row);
    protected abstract void onAccepted(String row);
    protected abstract void onRejected(String row);
    protected void onComplete(int count) {}
}

final class NonBlankImport extends BatchImport {
    private int rejected;

    @Override
    protected boolean validate(String row) {
        return row != null && !row.isBlank();
    }

    @Override
    protected void onAccepted(String row) {
        System.out.println("accepted=" + row);
    }

    @Override
    protected void onRejected(String row) {
        rejected++;
    }

    @Override
    protected void onComplete(int count) {
        System.out.println("imported=" + count + ", rejected=" + rejected);
    }

    static void main(String[] args) {
        new NonBlankImport().run(java.util.List.of("A", "", "B"));
    }
}
```

Expected output:

```text
accepted=A
accepted=B
imported=2, rejected=1
```

The template fixes the workflow and exposes narrow protected hooks. A new import policy may be a composition strategy instead if the sequence itself is not stable.

### 5.4 Edge cases

- Null contract: explicitly document whether null is accepted. `Objects.requireNonNull` is a precondition for constructor injection, not an HTTP/domain validation policy.
- Default method equality: two interfaces with the same source default method do not eliminate ambiguity unless a subinterface refines it.
- Field hiding: interfaces declare static fields, while implementing classes should not redeclare and hide the same name.
- `toString`/`hashCode`/`equals`: default interface methods cannot override `Object` methods in Java interfaces. An implementation inherits class behavior.
- Marker interfaces: `Serializable` has useful framework semantics but no default behavior. Do not add methods if the concept has no capability contract.
- Module exports: a public interface in a named JPMS module must be exported where implementation or reflection-based injection requires it.

## 6. Performance and complexity

Interface, abstract, and composition decisions add method calls or indirection but should not be judged by a single guessed nanosecond.

| Operation / scenario | Time complexity | Space cost | Notes |
|---|---:|---:|---|
| Interface virtual dispatch | JLS: conceptually constant dispatch; JVM implementation/JIT varies | Per-object fields depend on implementation | JIT may inline monomorphic implementations |
| Default method dispatch | Same interface-dispatch rules | No separate instance field required | Keep hot defaults small; behavior varies by JVM |
| Abstract template call | Constant plus overridden hooks | Base fields plus subclass fields | Virtual constructor hooks are hazardous |
| Composition delegation | O(1) per one-hop delegate | One reference plus delegate state | Deep chains can multiply latency |
| Decorator chain | O(n) for n wrappers | n wrapper objects/calls | Add wrappers only for real policy |
| Constructor injection | O(1) assembly cost | One reference per dependency | Container startup cost is configuration-dependent |

Measure application-level throughput and P95 latency with realistic JIT warmup before changing abstractions for performance.

## 7. Alternatives and comparisons

| Aspect | Interface | Abstract class | Concrete class + composition |
|---|---|---|---|
| State | No instance state | Instance state and constructors | Delegating object owns state |
| Inheritance | One or many interfaces | One superclass chain | No hierarchy required |
| Reuse | Default/private implementation | Shared state/template | Inject strategy/decorator |
| Evolution | Default/static/private methods | Change inherited protected/public contract | Replace collaborator behind interface |
| Testability | Interface mock/fake | Subclass or state setup | Fake or real strategy |
| Main risk | Broad default or conflicting contract | Fragile protected hooks | Excessive indirection |

## 8. Senior engineering considerations

- **Performance and scalability:** keep hot abstractions narrow. An interface call is normally JIT-friendly. Do not create one wrapper per tiny helper unless observability or policy requires it.
- **Concurrency and thread safety:** collaborate through immutable dependencies where possible. Document whether provider/repository implementations are thread-safe. A default method must not mutate shared interface state because interfaces have no instance fields.
- **Failure modes:** return domain errors or throw checked/unchecked exceptions according to a documented contract. Do not expose provider exceptions unchanged through a business interface.
- **Observability:** log provider, route, and attempt identity—not credentials or payload secrets. Measures/metrics should surround the abstraction and include implementation labels.
- **Security:** validate at trust boundaries. A payment provider implementation must enforce authorization and avoid leaking secrets. Interface methods should not expose mutable internal documents or credentials.
- **Maintainability:** favor narrow roles (`Clock`, `PaymentGateway`) over a `WhateverManager` interface containing unrelated operations.
- **Binary and source compatibility:** run an API compatibility test and a compatibility matrix for old clients and implementations.
- **Module design:** in JPMS, export package and require modules explicitly. A provider from a separate module may need `provides ... with ...` only for `ServiceLoader`, not ordinary constructor injection.

## 9. Common mistakes and misconceptions

1. “An interface is only a declaration.” Java interfaces may contain default, static, and private implementations.
2. “Abstract classes are a faster interface alternative.” Java dispatch and JIT behavior vary; use semantics and state to choose.
3. “Interface constants are inheritance namespaces.” Constants belong in configuration/domain types unless they are truly protocol constants.
4. “Multiple inheritance means multiple state sets.” Interfaces have no instance state; implementations have one object state.
5. “Composition is always better than inheritance.” Composition is safer for independent reuse, but stable templates and true is-a types can justify inheritance.
6. “Constructor calls cannot fail.” Enforce dependencies and invariants with `requireNonNull` and fail-fast validation.
7. “A default method fixes every API evolution problem.” It can silently alter behavior and may introduce method conflicts.
8. “Dependency injection is exclusively a framework feature.” Plain constructor injection is framework-independent.
9. “Mock every interface.” Mock boundaries with substitution needs; a pure immutable value object should not be abstracted unnecessarily.
10. “Protected is private.” It is accessible to subclasses and therefore part of an extension contract.

## 10. Interview questions and answers

### Foundation

**Q1. What is an interface in Java?**  
**Answer:** A reference type that declares capabilities and may include abstract, default, static, private, and private-static methods plus public static final fields and nested types. It is implemented by a class or extended by another interface. An implementation supplies required abstract methods.

**Q2. Can an interface have instance fields?**  
**Answer:** No instance fields. Fields declared in an interface are implicitly `public static final`. It cannot store per-object state.

**Q3. Can an interface have constructors?**  
**Answer:** No. It defines no instance construction. `new` can create a class or anonymous implementation, not an interface itself.

**Q4. What is an abstract class?**  
**Answer:** A class that can contain abstract methods and complete implementation, instance state, constructors, and visibility levels. It cannot be instantiated unless the missing methods are supplied by an anonymous or concrete subclass.

**Q5. What modifiers are implicit for interface methods?**  
**Answer:** A method with no modifier is implicitly public abstract. `default` is public instance code, `static` is public static code, and `private` methods are private interface helpers.

**Q6. What is composition?**  
**Answer:** Building an object from fields that provide collaborators or capabilities. The object delegates operations rather than inheriting implementation.

**Q7. What is the difference between interface static and default methods?**  
**Answer:** Static methods belong to the interface and are called on the interface name. Default methods belong to implementing instances and participate in virtual dispatch.

**Q8. Why might a record implement an interface?**  
**Answer:** A record can implement interfaces and act as a domain value with behavior, but it cannot extend a class or abstract class. It has fixed final state and supplied value semantics.

### Intermediate

**Q9. How does a default method participate in method dispatch?**  
**Answer:** It is an instance method declared in the interface. If no class override is selected, the most-specific inherited default is selected. Interface dispatch eventually reaches the runtime implementation.

**Q10. How are conflicting default methods resolved?**  
**Answer:** A class override wins. A subinterface default is more specific. For unrelated defaults, the implementing class or subinterface must override and explicitly choose or combine implementations. `X.super.method()` selects the direct superinterface `X`.

**Q11. What is diamond inheritance?**  
**Answer:** Multiple interface paths lead to one superinterface. Java permits this because it is interface inheritance and one implementation object; conflicts are resolved only for competing default implementations.

**Q12. Which is more suitable for shared protected state, interface or abstract class?**  
**Answer:** Abstract class. It can own instance fields and constructors and expose protected hooks. Interfaces cannot hold instance state.

**Q13. What is the template method pattern?**  
**Answer:** A base algorithm fixes an ordered workflow and calls overridable steps. In Java, a final public operation can invoke abstract or protected hooks. Composition with a strategy can be better if the workflow itself should be replaced.

**Q14. Why use constructor injection?**  
**Answer:** It makes dependencies explicit, prevents publication of a partially initialized object, and permits immutable final fields. It also makes unit construction predictable.

**Q15. What is dependency inversion?**  
**Answer:** High-level policy depends on abstractions owned at the application boundary, and low-level adapters implement those abstractions. It reduces policy-to-infrastructure coupling.

**Q16. Is composition always preferred over inheritance?**  
**Answer:** No. Use inheritance only for a stable, behaviorally substitutable is-a relationship. Composition is generally preferred for independent implementation reuse or multiple capabilities.

### Advanced

**Q17. Can adding a default method break binary compatibility?**  
**Answer:** Usually it permits an old implementation to link where a new abstract method would not. The old implementation receives inherited behavior, which may violate its contract or alter semantics. It should be tested as binary compatibility plus behavioral compatibility.

**Q18. Can an interface declare `@Override`?**  
**Answer:** A private/default implementation can override a superinterface default and can use `@Override`. An abstract interface method may use `@Override` when it redeclares an inherited method contract.

**Q19. How should a library evolve a required interface operation?**  
**Answer:** Prefer a backward-compatible default with a documented, safe implementation. If semantics cannot be implemented consistently, introduce a new capability interface or break the major version. Test old source and old compiled implementors.

**Q20. What wins between a class method and an inherited default method?**  
**Answer:** The class's concrete or abstract override wins. An abstract method in a class can also require implementing a default inherited from an interface.

**Q21. Can private interface methods be overridden?**  
**Answer:** No. They are private implementation details of the declaring interface. Private static methods and private instance methods cannot be overridden or invoked through an implementor.

**Q22. What is the Liskov concern with abstract/template inheritance?**  
**Answer:** Subclasses must preserve the supertype's postconditions and documented preconditions. Protected hooks can violate them if a base class assumes state or order that subclasses change. Finalize algorithms or limit hooks where invariants are critical.

**Q23. How does an abstract class differ from sealed type inheritance?**  
**Answer:** Sealed inheritance restricts allowed direct subclasses, enabling exhaustive switch logic; it does not imply that methods are abstract or that a shared implementation exists. It can be combined with abstract or concrete classes.

**Q24. Why can interface dispatch and composition affect testability?**  
**Answer:** Interfaces permit substituting providers and repositories. Composition exposes dependencies through constructors or factories. This makes setup explicit and boundaries replaceable, but a fake should verify behavior relevant to the contract rather than every implementation detail.

### Scenario-based

**S1. A REST service depends on a `UserDaoImpl` concrete class. What should change?**  
**Answer:** Extract a narrow `UserRepository` interface for operations used by policy. Constructor-inject it into the service. Implement it with JDBC/JPA/provider adapters. Keep DTO/HTTP concerns out of the service contract. A Spring container can assemble them.

**S2. Two teams need to add behavior to a widely implemented interface. How should it evolve?**  
**Answer:** Determine whether one universal behavior exists. If yes, document a default and test old implementors. If no, add a separate capability interface and migrate consumers, or schedule a major break. Do not default to a dangerous network/database operation.

**S3. A codebase has `BaseAuditService` with 12 subclasses and protected fields. What is the risk?**  
**Answer:** The subclasses share mutable state and unknown protected hooks, and superclass changes affect many types. Replace shared invariant setup with an abstract class only for the stable template or, more often, composition around small interfaces such as `AuditSink` and `AuditPolicy`.

**S4. A service needs payment, tax, and fraud providers. Should it implement all interfaces in one provider class?**  
**Answer:** It may implement independent capability interfaces, but should not combine unrelated operations simply to share configuration. Prefer three collaborators and constructor injection, unless one provider system intentionally owns all three in a documented transaction boundary.

**S5. An interface has unrelated defaults `validate()` that differ. How do you resolve this?**  
**Answer:** Do not select silently. Override `validate()` in the implementing class or subinterface and explicitly call/compose the chosen implementations. Prefer separate capability names if both behaviors are independently meaningful.

## 11. Code-analysis questions

**CA1.**

```java
interface A { default void run() { System.out.println("A"); } }
interface B extends A { @Override default void run() { System.out.println("B"); } }
class C implements A, B {}
class Main {
    public static void main(String[] args) { new C().run(); }
}
```

**Answer:** Prints `B`. `B` is a subinterface and provides the more-specific default.

**CA2.**

```java
interface X { default String name() { return "X"; } }
interface Y { default String name() { return "Y"; } }
class Z implements X, Y {}
```

**Answer:** It fails to compile because two unrelated defaults conflict. Add `public String name()` to `Z`, and optionally combine `X.super.name()` and `Y.super.name()`.

**CA3.**

```java
abstract class Base {
    Base() { init(); }
    void init() { System.out.println("base"); }
}
class Child extends Base {
    String value = "child";
    @Override void init() { System.out.println(value); }
}
```

**Answer:** Constructing `Child` prints `null` for the field-backed `value` because `value` has not reached its explicit field initializer; virtual dispatch from the constructor can expose uninitialized subclass state. Keep constructors non-polymorphic.

**CA4.**

```java
interface Cfg { int LIMIT = 10; }
class Impl implements Cfg {}
System.out.println(Impl.LIMIT);
```

**Answer:** Prints `10`, because interface fields are inherited public static final fields. This is legal but coupling a class to a constants interface. Prefer dedicated configuration/domain types.

**CA5.**

```java
interface P {
    static void log() { System.out.println("P"); }
}
class Q implements P {
    static void log() { System.out.println("Q"); }
}
P.log();
Q.log();
P p = new Q() {};
// p.log();
```

**Answer:** Prints `P`, then `Q`. `P.log()` and `Q.log()` are static calls selected by compile-time type. An interface static method is not inherited by `P` references and is not invoked through the implementation in the style of a default. The commented call would not compile; call `P.log()` explicitly.

## 12. Follow-up questions

| Main question | Likely follow-up | What interviewer is testing |
|---|---|---|
| Interface or abstract class? | What state or constructor invariant exists? | Trade-off reasoning |
| What is a default method? | How will old implementations behave? | API evolution and compatibility |
| How resolve diamond conflict? | Which interface is maximally specific? | JLS method selection |
| What is composition? | Is the relationship has-a or is-a? | Coupling and responsibility |
| What is dependency inversion? | How is the composition root assembled? | Architecture, not framework syntax |
| How evolve an interface? | Source or binary compatibility? | Deployment and release thinking |
| How test a provider? | How do you ensure contract semantics? | Contract testing and fakes |
| Why constructor injection? | What happens in cycles or optional dependencies? | Object lifecycle and Spring/DI awareness |

## 13. Interview-ready explanation

### 30-second answer

An interface defines a capability contract and may provide default or helper behavior. An abstract class also owns state and constructors and is useful for stable templates. Composition gives objects collaborators and delegates behavior to them. Choose interfaces and constructor-injected composition for replaceable enterprise components, and use inheritance only for stable, substitutable is-a relationships.

### 2-minute answer

Java interfaces are public-capability contracts. Without a modifier, methods are public abstract; Java 21 interfaces may also declare constants, default instance methods, static helpers, and private helper methods. Default methods support evolution, but conflicts in unrelated diamonds must be resolved explicitly. Abstract classes can hold instance state and protect an algorithm with template hooks.

Composition is generally better for implementation reuse because a class delegates to collaborators and can implement multiple capability interfaces. A REST handler should depend on a service abstraction or service; the service should depend on repository and provider abstractions; constructor injection supplies implementations from a composition root. This is dependency inversion, and a framework container is optional.

The design trade-off is not merely testability or decoupling. It should reflect stable boundaries and behavioral compatibility. Adding a default method may preserve binary linkage for old implementations, but it can still create a semantic break. Measure abstractions, keep contracts narrow, and test old clients and implementations during upgrades.

### Deep-dive answer

Java separates compile-time signature selection from runtime method dispatch. The interface is a supertype checked by the compiler; invocation semantics dispatch to the runtime implementation. In a diamond, a class override wins, a subinterface default is maximally specific, and otherwise competing unrelated defaults require an explicit override. Private methods are helpers with no public/public implementor API, and static interface methods are called by interface name.

Abstract classes own state and initialization and can provide stable template algorithms. They are appropriate for a small set of deliberate protected extension points, but virtual calls from constructors are unsafe because subclass fields are not initialized yet.

At the architecture level, dependency inversion is the relationship: policy owns its boundary interface and infrastructure implements it. Constructor injection makes the dependency graph explicit and production assembly moves to a composition root. Spring, Jakarta EE, or plain Java can assemble the graph. The container should not be used as a service locator in domain code.

API evolution requires source and binary compatibility analysis. Adding an abstract method breaks implementors. A default method often preserves old class binaries and is less source-breaking, but no universal default can be guaranteed. Use a new capability interface or major release when old implementations cannot safely implement the contract.

For REST, a controller transforms HTTP, a service enforces domain policy, and providers implement external I/O. The service should be injectable and hold interfaces, not concrete infrastructure. Persistence and provider adapters keep transaction and provider concerns outside policy. This improves replacement and testing, but only if contracts are narrow and exception semantics are intentional.

## 14. Quick revision

- Interface: capability contract; no instance state or constructor.
- Interface fields: public static final.
- Default: public instance implementation; class > subinterface > explicit conflict resolution.
- Static interface method: call on interface name.
- Private interface method: helper; private/static-private helper forms.
- Abstract class: state, constructor, abstract methods, protected hooks.
- Composition: has-a/uses-a; delegation; replaceable collaborator.
- DIP: policy depends on abstraction; adapter depends on policy.
- DI: supply dependency; constructor injection is preferred.
- API evolution: abstract method is breaking; default may need behavioral compatibility tests.
- Diamond: interfaces combine; implementations remain one object.
- REST/service/provider: boundary, policy, adapter.

## 15. Practice tasks

- [ ] Declare an interface with an abstract operation and a private helper used by two default methods.
- [ ] Implement one contract in two classes and explain why composition is better than inheritance.
- [ ] Create an interface diamond with a conflict and resolve it both by class override and subinterface override.
- [ ] Write a complete abstract-class template and move the algorithm to a strategy interface; compare change risk.
- [ ] Build a provider/fake pair for a service and explain the contract’s pre/postconditions.
- [ ] Add a default method to a public interface and test an old compiled implementation in a separate source invocation.
- [ ] Draw the dependency graph for a REST controller, service, repository, and provider.
- [ ] Explain constructor injection in Spring and in plain Java using the same contract.
- [ ] Answer all 34 questions in this chapter aloud in 2-minute interview style.
- [ ] Review a real interface for methods that have different responsibility or provider semantics.
- [ ] Measure interface dispatch in an application profile; do not optimize before evidence.

## 16. References

| Source | What it verifies | Version / date checked |
|---|---|---|
| [JLS 9: Interface Declarations](https://docs.oracle.com/javase/specs/jls/se21/html/jls-9.html) | Interface fields, methods, default/private/static methods, inheritance | Java SE 21; checked 2026-11-29 |
| [JLS 9.4.1: Inheritance and Overriding](https://docs.oracle.com/javase/specs/jls/se21/html/jls-9.html#jls-9.4.1) | Interface method inheritance and overriding | Java SE 21; checked 2026-11-29 |
| [JLS 9.4.3: Requirements in Overriding](https://docs.oracle.com/javase/specs/jls/se21/html/jls-9.html#jls-9.4.1.3) | Interface default and abstract overriding | Java SE 21; checked 2026-11-29 |
| [JLS 8.1.1.1: Abstract Classes](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html#jls-8.1.1.1) | Abstract class declarations | Java SE 21; checked 2026-11-29 |
| [JLS 15.12: Method Invocation](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html#jls-15.12) | Compile-time invocation and polymorphic dispatch context | Java SE 21; checked 2026-11-29 |
| [JVMS 6.5: invokevirtual/invokeinterface](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-6.html#jvms-6.5.invokevirtual) | Conceptual JVM method invocation semantics | Java SE 21; checked 2026-11-29 |
| [Java 21 API documentation](https://docs.oracle.com/en/java/javase/21/docs/api/index.html) | Java SE API and interface behavior | Java SE 21; checked 2026-11-29 |
| [Spring Framework Core: Dependency Injection](https://docs.spring.io/spring-framework/reference/core/beans/dependencies/factory-collaborators.html) | Constructor injection and container composition | Current reference; checked 2026-11-29 |
| [MOD-007: Default and static interface methods](../05-java-modern-features/07-interface-evolution.md) | Interface evolution details | Handbook cross-link; checked 2026-11-29 |
| [SPR-003: Dependency injection and bean lifecycle](../12-spring-framework-and-spring-boot/03-di-and-bean-lifecycle.md) | Spring DI and lifecycle details | Handbook cross-link; checked 2026-11-29 |
| [OOP-002: Four OOP pillars](02-oop-pillars.md) | Abstraction, polymorphism, inheritance and composition context | Handbook cross-link; checked 2026-11-29 |
| [OOP-003: Overloading, overriding and dynamic dispatch](03-overloading-overriding-dispatch.md) | Dispatch and overriding rules | Handbook cross-link; checked 2026-11-29 |

## 17. Open questions / items to verify

- Confirm the example module boundaries and provider naming with a real service or framework version before production reuse.
- Re-run binary/source compatibility samples with the exact Java distribution and build tool used by a downstream product.
