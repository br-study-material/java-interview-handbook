---
topic_id: "OOP-006"
title: "Nested, inner, local and anonymous classes"
part: "02-oop-and-language-design"
status: "Review"
priority: "P2"
java_baseline: "Java 21"
last_reviewed: "2026-11-29"
tags:
  - java
  - interview-preparation
  - oop
  - nested-types
  - lambdas
---

# Nested, inner, local and anonymous classes

> **Audience:** Java developer with 7–8 years of experience  
> **Level:** Foundation → Internals → Senior engineering  
> **Baseline:** Java 21 unless stated otherwise.

> **Topic ID:** OOP-006  
> **Status:** Review
> **Priority:** P2

## 1. Learning objectives

After studying this chapter, you should be able to:
- Classify static nested, member inner, local, and anonymous classes and explain their lexical scope.
- Explain enclosing instances, qualified `this`, constructor bytecode, and hidden synthetic fields.
- Decide when a nested type should capture a variable, a value, or an enclosing instance.
- Diagnose effectively final variable capture and anonymous-class shadowing bugs.
- Compare anonymous classes with lambdas under [MOD-002](../05-java-modern-features/02-functional-interfaces-lambdas.md).
- Design nested interfaces, enums, and records correctly in Java 21.
- Evaluate serialization and memory-retention risks and choose safer alternatives.
- Use nested types deliberately in Spring services and backend domain APIs.

This chapter builds on [OOP-001](01-classes-objects-constructors.md) for construction and object reachability and on [MOD-002](../05-java-modern-features/02-functional-interfaces-lambdas.md) for target typing and lambda semantics.

## 2. What and why

A **nested type** is a type declared within another type or block. It can reduce namespace pollution, keep implementation details close to their owner, and represent a relationship that belongs to a particular scope.

The term **inner class** is narrower than **nested class**:

| Category | Declared where | Enclosing instance | Typical use |
|---|---|---|---|
| Static nested class | Member of a class/interface | No | Independent implementation detail or DTO |
| Member inner class | Member of a class | Yes | State closely tied to an outer instance |
| Local class | Inside a block | Yes if declared in an instance context; none in a static context | Scoped implementation with access to local variables |
| Anonymous class | An expression | Yes if declared in an instance context; none in a static context | One-off implementation or adaptation |
| Nested interface/enum/record | Member of a class/interface | Interfaces/enums/records are implicitly static | Small public contract or immutable value |

“Nested” means lexical containment. It does not imply that the nested object is physically allocated inside the outer object. An instance of a static nested class is not an object field of the outer instance.

### 2.1 Problem it solves

Nested types solve scope and ownership problems:
- hide a helper type outside the package;
- expose a type only through a containing API;
- allow an implementation to read private outer state;
- preserve a domain vocabulary in a local service flow;
- reduce callback boilerplate only when a named or anonymous type is appropriate.

Overuse creates hidden coupling. In particular, a member inner class may retain its outer instance even after it is no longer otherwise reachable.

### 2.2 When to use it

Prefer a static nested type when the nested state is independent or only uses outer static members. Prefer an inner class when each nested object is legitimately associated with one outer object. Prefer a local or anonymous class for a deliberately short-lived, scope-local implementation.

Prefer a lambda, a method reference, or a named function object when behavior can be expressed by an existing functional interface and no additional named state or overload set is needed.

### 2.3 When not to use it

Do not use an inner class merely for package visibility. Do not expose mutable inner state as a public API. Avoid anonymous classes with substantial code; named classes are easier to test and debug. Avoid serializing inner/local/anonymous types. Do not capture a long-lived mutable object from a small callback if weak/release semantics are intended.

## 3. Core concepts

| Term | Meaning |
|---|---|
| Enclosing instance | The runtime outer object owned by a member inner/local/anonymous instance |
| Synthetic field | A compiler-generated field, commonly `this$0`, used to reach an enclosing instance |
| Capture | The recording of an effectively final local or parameter value needed by an inner/local/anonymous type |
| Lexical scope | Names visible at declaration/use sites, not an object with a scope of its own |
| Shadowing | A local or nested declaration hides an identically named outer declaration |
| Qualified `this` | `Outer.this` in an inner context, used to select the outer instance |
| Effectively final | A local variable or parameter not reassigned after initialization |
| Target type | The functional interface context used to infer the shape and return behavior of a lambda |
| Serialization proxy | A controlled representation that avoids serializing implementation-generated nested types |

## 4. Internal working

### 4.1 Static nested and member inner classes

Given:

```java
class Outer {
    int n;
    static class StaticNested {}
    class Inner { int read() { return n; } }
}
```

`StaticNested` behaves like a top-level class with a package-like name `Outer.StaticNested`. It has no `this$0` reference to `Outer` and can access only outer static members.

`Inner` requires an enclosing instance:

```java
Outer outer = new Outer();
Outer.Inner inner = outer.new Inner();
```

The compiler installs a synthetic reference to `outer`. Inner instance methods can access private outer fields. The JVM is not aware of Java syntax: it enforces ordinary classes plus constructor parameters and synthetic fields emitted by `javac`.

```mermaid
flowchart LR
    O[(Outer instance)] <--> I[(Inner instance)]
    O -.not referenced.-> S[(StaticNested instance)]
    I -->|synthetic this$0| O
```

The inner class can keep `Outer` alive. A cache or executor retaining `I` indirectly retains `O`.

### 4.2 Local classes

A local class is declared in a method or initializer block and is visible only in that block:

```java
void configure(String mode) {
    final class Validator {
        boolean valid() {
            return !mode.isBlank();
        }
    }
    Validator v = new Validator();
}
```

The parameter `mode` is captured because `Validator.valid()` uses it. `mode` must be effectively final. A local class can access instance fields and methods of an enclosing outer instance when declared in an instance context.

Local classes have generated names and should not be relied on for serialization, reflection-based configuration, or public APIs.

### 4.3 Anonymous classes

An anonymous class is a class declaration and expression in one construct:

```java
Runnable r = new Runnable() {
    @Override
    public void run() {
        System.out.println("run");
    }
};
```

It can subclass a concrete class or implement an interface, and it can define fields and overloaded methods. It cannot declare both an unrelated superclass and interface list. Its lifecycle and generated class name are implementation details.

An anonymous class is a real object with a distinct runtime class. A lambda is not guaranteed to compile to a synthetic anonymous class; at runtime it may be produced through a hidden lambda metafactory and an invokedynamic call. Only observable behavior and language semantics are specified.

| Concern | Anonymous class | Lambda |
|---|---|---|
| Multiple methods | Yes | No; one functional method, although default methods may exist |
| Instance fields/state | Yes | No instance fields of its own |
| `this` | Anonymous class instance | Lexical enclosing instance/class |
| Shadowing | New class scope | Expression shares lexical scope |
| Serialization | Unstable; usually avoid | Commonly non-serializable and also should not be serialized |
| Version stability | Generated class names vary | No public implementation class contract |

Use a lambda for a target-type functional interface. Use an anonymous class when identity, mutable state, extra methods, a concrete superclass, or an explicit local class name is useful.

### 4.4 Enclosing instances and `this`

An inner object can refer to its own fields with `this`; it refers to an outer field with `Outer.this.field` when shadowed:

```java
class Node {
    private String label = "node";

    final class Cursor {
        private String label = "cursor";

        String labels() {
            return this.label + "/" + Node.this.label;
        }
    }
}
```

The syntax is read as “the instance of `Node` enclosing this `Cursor`.” Unqualified `this` always means the nearest lexically nested class. A lambda has no separate `this`; `this` in a lambda means the enclosing object.

### 4.5 Capturing variables

Java does not share the local variable storage of an inner implementation automatically. The compiler captures a copy of an effectively final local value:

```java
int limit = 10;
Runnable r = () -> System.out.println(limit);
// limit = 11; // not allowed after capture
```

For a local variable of reference type, capture is of the reference value. It does not freeze the referenced mutable object:

```java
var list = new ArrayList<String>();
Runnable r = () -> list.add("captured");
// valid: list is not reassigned
list.add("outside");
```

Both `list.add(...)` calls mutate the same list. The variable `list` is effectively final, but the object it names is mutable.

An inner or lambda can capture `this`, either implicitly (`serviceState`) or explicitly (`Outer.this.field`). Capturing `this` is retaining the enclosing object, not merely copying primitives.

```java
void register() {
    executor.execute(() -> audit(this));
}
```

If `executor` outlives this service instance, this lambda and the service instance remain reachable until the executor drops the task.

### 4.6 Nested interfaces, enums, and records

Type declarations inside an interface are implicitly public and static. Type declarations inside a class:
- nested classes require explicit `static` to become static;
- nested interfaces, enums, and records are implicitly static;
- nested interfaces default to public/static when nested in an interface, or follow normal member access rules when nested in a class;
- nested records are implicitly static and immutable unless their component types or nested state are mutable.

Enums can contain nested types and implement interfaces. Records can contain nested classes or define nested helper records, but a local or nested record's fields are fixed by components. Static nested records are ideal for service DTOs.

### 4.7 Serialization and retention

`Serializable` is an opt-in protocol. Inner, local, and anonymous classes have implementation-specific generated fields/names and may fail due to `serialVersionUID`, synthetic fields, or inaccessible constructors. Prefer a top-level record/value class or explicitly designed DTO.

If a static nested or top-level class is serialized:
- declare a stable `serialVersionUID` for durable compatibility;
- implement custom `writeObject`/`readObject` or use a serialization framework when necessary;
- never capture `this` or a lambda unless a serialization API explicitly supports it.

Member inner classes add a synthetic outer reference. Serializing the inner instance can serialize the outer graph unexpectedly. Local and anonymous classes also encode generated class names and context.

```mermaid
flowchart LR
    T[Task queue] --> L[Lambda]
    L -->|captured reference| V[Captured mutable value]
    L -->|captured this| S[Spring service]
    S --> R[Repository / resources]
```

GC reachability follows strong references. A static nested class does not retain its outer instance; an inner/lambda can. Cancellation and queue removal are therefore senior concerns for callbacks, executors, and scheduled tasks.

## 5. Code examples

### 5.1 Static nested, inner, local, and anonymous types

```java
public final class NestedTypesDemo {
    private final String owner = "service";

    public record Result(String owner, String detail) {}

    public enum State {
        READY,
        RUNNING
    }

    public static final class StaticToken {
        private final String value;

        StaticToken(String value) {
            this.value = value;
        }

        String value() {
            return value;
        }
    }

    public final class InnerReporter {
        Result report(String detail) {
            return new Result(owner, detail);
        }
    }

    public static void main(String[] args) {
        NestedTypesDemo outer = new NestedTypesDemo();

        StaticToken token = new StaticToken("N-42");
        System.out.println("static: " + token.value());

        InnerReporter reporter = outer.new InnerReporter();
        System.out.println("inner: " + reporter.report(State.READY.name()));

        class LocalFormatter {
            String format(Result result) {
                return result.owner() + ":" + result.detail();
            }
        }
        LocalFormatter formatter = new LocalFormatter();
        System.out.println("local: " + formatter.format(reporter.report(State.RUNNING.name())));

        Runnable display = new Runnable() {
            @Override
            public void run() {
                System.out.println("anonymous: " + outer.owner);
            }
        };
        display.run();
    }
}
```

**Expected output:**

```text
static: N-42
inner: service:READY
local: service:RUNNING
anonymous: service
```

The static nested token is independent. The inner reporter requires `outer`, and the anonymous class also captures `outer` by reference.

### 5.2 Capture and mutable state

```java
import java.util.ArrayList;
import java.util.List;

public final class CaptureDemo {
    private final String prefix = "item";

    Runnable makeTask(final int initial, List<String> values) {
        int number = initial;
        // number++ is intentionally absent: captured locals must be effectively final.
        Runnable task = () -> {
            String result = prefix + "-" + number;
            values.add(result);
        };
        values.clear();
        return task;
    }

    public static void main(String[] args) {
        CaptureDemo demo = new CaptureDemo();
        List<String> shared = new ArrayList<>();
        Runnable task = demo.makeTask(7, shared);

        task.run();
        task.run();
        System.out.println(shared);
    }
}
```

**Expected output:**

```text
[item-7, item-7]
```

`number` is effectively final and captured by value. `values` is also effectively final and captured by reference, and `prefix` requires retention of `demo`.

### 5.3 Shadowing and qualified `this`

```java
public final class QualifiedThisDemo {
    private final String name = "outer";

    public final class Inner {
        private final String name = "inner";

        public String names() {
            return "this=" + this.name
                    + ", Inner.this=" + Inner.this.name
                    + ", Outer.this=" + QualifiedThisDemo.this.name;
        }
    }

    public static void main(String[] args) {
        QualifiedThisDemo outer = new QualifiedThisDemo();
        System.out.println(outer.new Inner().names());
    }
}
```

**Expected output:**

```text
this=inner, Inner.this=inner, Outer.this=outer
```

`this` and `Inner.this` name the inner instance; `QualifiedThisDemo.this` names the enclosing outer instance.

### 5.4 Record and interface in a Spring service

The following example requires a Spring Boot 3.x dependency set and Java 21. It shows a static nested request/response contract in a service, avoiding member-inner retention and public implementation pollution.

```java
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.Objects;
import java.util.UUID;

@Service
public class EnrollmentService {
    private final MemberRepository members;

    public EnrollmentService(MemberRepository members) {
        this.members = members;
    }

    public record EnrollmentRequest(UUID memberId, String planCode) {
        public EnrollmentRequest {
            Objects.requireNonNull(memberId, "memberId");
            Objects.requireNonNull(planCode, "planCode");
            if (planCode.isBlank()) {
                throw new IllegalArgumentException("planCode must not be blank");
            }
        }
    }

    public record EnrollmentResponse(UUID memberId, String planCode, String status) {}

    @Transactional
    public EnrollmentResponse enroll(EnrollmentRequest request) {
        Member member = members.findById(request.memberId())
                .orElseThrow(() -> new IllegalArgumentException("unknown member"));

        member.activate(request.planCode());
        members.save(member);
        return new EnrollmentResponse(member.id(), member.planCode(), "ACTIVE");
    }

    public interface MemberRepository {
        java.util.Optional<Member> findById(UUID id);
        Member save(Member member);
    }

    public interface Member {
        UUID id();
        String planCode();
        void activate(String planCode);
    }
}
```

The nested records are implicitly static, so instances do not retain `EnrollmentService`. The nested interfaces remain package/API contracts. Spring normally proxies the service; nested types do not change proxy or AOP behavior.

For a compile-only sample, add Spring Boot dependencies and supply simple implementations of `MemberRepository` and `Member`. The handler would also typically validate before invoking `enroll`.

### 5.5 Anonymous class versus lambda in a service

```java
import java.util.List;
import java.util.function.Predicate;

public final class StrategyDemo {
    public static void main(String[] args) {
        List<String> plans = List.of("basic", "pro", "enterprise");

        Predicate<String> startsWithB = plan -> plan.startsWith("b");

        Predicate<String> startsWithE = new Predicate<>() {
            private final String prefix = "e";

            @Override
            public boolean test(String plan) {
                return plan.startsWith(prefix);
            }
        };

        System.out.println("lambda: " + plans.stream().filter(startsWithB).toList());
        System.out.println("anonymous: " + plans.stream().filter(startsWithE).toList());
    }
}
```

**Expected output:**

```text
lambda: [basic]
anonymous: [enterprise]
```

The predicate is both a lambda and an anonymous-class-style implementation in separate variables. Use the lambda for behavior. Use the anonymous form only when additional fields or methods justify it.

## 6. Performance and complexity

Nested types do not have an inherent algorithmic complexity. Cost is primarily object identity, retention, and allocation.

| Choice | Additional heap state | Reachability risk | Typical cost |
|---|---|---|---|
| Static nested | No outer reference | Independent of outer instance | Minimal |
| Member inner | Synthetic enclosing-instance field | Strongly retains outer | One reference plus object |
| Local/anonymous capturing primitive | Captured field(s) | Captures enclosing `this` only if used | Compiler-generated object/class |
| Lambda capturing primitive | Captured field(s) | Retains captured values; may retain `this` | Usually allocation costs optimize via JIT |
| Lambda capturing mutable object | Reference field(s) | Retains referenced objects | One lambda instance plus references |

Do not treat lambda allocation as free. Escape analysis and JIT can scalar-replace or reuse in some paths, but these are implementation optimizations, not language guarantees. Performance-sensitive code should measure, not infer.

For an inner object that is one strong reference to a large outer graph, the outer graph remains reachable until the inner object becomes unreachable.

## 7. Alternatives and comparisons

| Need | Preferred type | Alternative | Senior trade-off |
|---|---|---|---|
| Independent helper | Static nested class | Top-level package-private class | Avoids outer reference and namespace clutter |
| Outer-instance iterator/view | Member inner class | Explicit outer parameter | Concise but creates strong reachability edge |
| One-method callback | Lambda/method reference | Anonymous class | Lambda is smaller but has lexical `this` |
| Callback with mutable state | Named class or anonymous class | Captured mutable object | Named state is testable; local mutation is fragile |
| Serializable value | Record/top-level class | Inner class | Stable shape and controlled serialization |
| Constant set | Nested enum | String constants | Type safety and validation |
| Scoped helper | Local class | Private static nested class | Local scope but generated name and capture |

## 8. Senior engineering considerations

- **Object lifetime:** Inner classes retain an outer instance through a synthetic reference. This is a direct retention edge, not a GC trick.
- **Concurrency:** Captured mutable lists and counters are not made thread-safe by capture rules. Lambda capture does not create happens-before behavior.
- **Spring lifecycle:** Prefer static nested DTO records and private static helpers. Do not store prototype/per-request state in a singleton service inner instance.
- **Proxies:** A Spring bean method's nested callback is ordinary Java code. A lambda calling `this` bypasses an injected proxy; it invokes the underlying target bean instance, while a call from the proxy may use AOP. Framework interception depends on the call site.
- **Serialization:** Java serialization of inner/local/anonymous types is brittle and framework serialization may differ. Use explicit DTOs with stable names and fields.
- **Security:** Do not put secret-bearing outer state in callbacks retained beyond the intended request. Clear or cancel scheduled tasks.
- **Observability:** Generated anonymous/local class names are poor diagnostic/API names. Add named log context instead of anonymous implementations for important state machines.
- **Maintainability:** Keep nested types to implementation details or stable public value types. If a nested helper grows, promote it to a top-level package-private type.

## 9. Common mistakes and misconceptions

1. “Inner means an object is physically inside another object.” Inner means the class has an enclosing instance relationship.
2. “Static nested means the instance is shared.” Static only means no outer instance; the class can create many instances.
3. “Effectively final means the object is immutable.” It means the variable is not reassigned.
4. “A lambda captures variables and shares them.” It captures values/references as specified; mutable object contents remain mutable.
5. “A lambda is an anonymous inner class.” It is a target-typed expression with a separate language/runtime model.
6. “All nested types serialize safely.” Synthetic outer references and generated names make inner/local/anonymous serialization unsafe for stable protocols.
7. “Nested `this` always names the outer.” An inner object's `this` names the nearest nested instance.
8. “Nested enum/record declarations create inner instances.” They are implicitly static members.

## 10. Interview questions and answers

### Foundation

**Q1. What is the difference between a nested class and an inner class?**  
**Answer:** A nested class is lexically declared inside another type. A member inner class is a non-static nested class with an enclosing instance. Static nested classes do not have one. The distinction controls access and reachability.

**Q2. Can a static nested class access non-static members of the outer class?**  
**Answer:** Not without an outer instance. It can access outer static members and private static fields through normal Java access rules, but there is no implicit outer reference.

**Q3. How is a member inner instance created?**  
**Answer:** A reference to an outer instance is used: `outer.new Inner()`. The instance is associated with that outer object and can access its private members.

**Q4. What does effectively final mean?**  
**Answer:** A local variable or parameter that is initialized once and never reassigned after initialization. Captured locals must be effectively final.

**Q5. Is a nested enum an inner or static nested type?**  
**Answer:** Static. Nested enums, interfaces, and records are implicitly static.

**Q6. What does `Outer.this` mean?**  
**Answer:** It denotes the instance of `Outer` that encloses the current inner/local/anonymous context, and is useful when `this` or a field name is shadowed.

**Q7. Can an anonymous class have fields and extra methods?**  
**Answer:** Yes. It is a real class expression and may have instance fields, methods, and an initializer. Extra methods must be invoked through a variable of a suitable type or via an inner variable-specific approach.

**Q8. Why do local and anonymous classes have serialization hazards?**  
**Answer:** Their generated names and synthetic context fields are implementation-dependent and can be captured as runtime state. Stable serialization should use top-level or explicitly designed classes/records.

### Intermediate

**Q9. How does capture differ from normal variable scope?**  
**Answer:** Normal scope ends when control leaves the block. A nested implementation may outlive that block, so the compiler stores needed effectively final values in fields. Reference-type capture stores the reference, not a snapshot of mutable object state.

**Q10. Why can an inner instance unexpectedly retain an entire outer instance?**  
**Answer:** The compiler adds a synthetic enclosing-instance reference. If a cache, executor, or callback retains the inner object, reachability from that queue or cache extends through the synthetic reference to the outer object.

**Q11. How would you expose a private inner class safely?**  
**Answer:** Prefer not exposing the inner implementation. Return a public interface and keep construction private, or use a static nested immutable record. If the public API really needs an association, make the relationship explicit.

**Q12. An anonymous class implements `Runnable`; is `this` the outer or anonymous instance?**  
**Answer:** In an instance method of the anonymous class, `this` names the anonymous instance. In a lambda, `this` names the enclosing class instance. Qualified `Outer.this` still names the outer if the anonymous class has one.

**Q13. What can a lambda do that a local class cannot?**  
**Answer:** It is a target-typed expression for a functional interface and need not declare a named generated class or `this` object. Otherwise many ordinary scope and capture rules overlap.

**Q14. Why might a Spring singleton retain request-specific objects?**  
**Answer:** A callback may capture `this` or an outer/request object and be retained by an executor or queue. It must be canceled or released, and mutable request state should not be stored in singleton fields.

**Q15. When is a nested record preferable to a private static nested class?**  
**Answer:** When the state is value-like, has no additional behavior beyond accessors/equality, and mutability is undesirable. Components define the state, while class-based nested types are preferable for behavior or mutable state.

**Q16. What happens if a captured local variable is reassigned after lambda creation?**  
**Answer:** Compilation fails because the variable is not effectively final. This prevents the lambda's captured copy from differing from the original variable's later value.

### Advanced / internal working

**Q17. What fields might `javac` emit for an inner class?**  
**Answer:** It may emit synthetic fields such as `this$0` for the enclosing instance and synthetic constructor parameters/fields for captured locals. Names and implementation details are compiler-specific and must not be serialized as an API.

**Q18. Why is invoking a private outer method from an inner class legal?**  
**Answer:** Nestmates share JVM/nested access metadata. `javac` arranges permitted access through synthetic accessors or nestmate privilege, subject to the JLS and JVM nest rules.

**Q19. Why can escape analysis make lambda allocation costs uncertain?**  
**Answer:** The JIT may scalar replace or inline an escaping lambda; no-JIT or interpreter behavior and vendor/JDK differences prevent a portable allocation guarantee.

**Q20. What memory graph is dangerous in an executor?**  
**Answer:** `Executor -> queued task -> captured this -> service -> repositories/resources` or even a large outer instance. The correct fix is cancellation/removal and a callback that captures only a small immutable dependency or no service state.

**Q21. Why might Java serialization deserialize an inner value incorrectly?**  
**Answer:** Synthetic outer references and compiler-generated class names are not stable serialization contracts. A missing `serialVersionUID` can make compatibility depend on compiler output. Class definitions and byte streams can become incompatible.

**Q22. How does a lambda differ in a static method versus an instance method?**  
**Answer:** In a static method, `this` is not available and a lambda cannot capture it. It can capture static fields and effectively final locals. In an instance method, it can also capture `this`.

**Q23. Can a nested interface extend another interface and declare nested enums?**  
**Answer:** Yes. Interface member types are public/static, and nested enum declarations are valid independent static declarations with normal interface access rules.

**Q24. How should a lambda that closes over mutable state behave under concurrency?**  
**Answer:** It should synchronize or use a thread-safe value, and the class must reason about visibility and happens-before. Capture creates no thread safety and no publication guarantee beyond Java memory model operations.

### Scenario-based

**S1. A scheduled callback retains a 2 GB outer cache after the service bean is replaced.**  
**Answer:** Inspect reachability and find that the callback is likely an inner/lambda capture of `this`. Replace it with a static runnable capturing a small immutable dependency or weak reference only if `WeakReference` matches lifecycle semantics. Cancel scheduled tasks, remove jobs, and expose reachability in a heap dump. Use an explicit `close`/`shutdown` method to stop and wait for tasks.

**S2. A method has `int retries = 3;` then increments it inside a lambda. Compilation fails.**  
**Answer:** Captured variables must be effectively final. Refactor to a mutable request object, `AtomicInteger`, or a named state class. For a retry count, prefer passing an immutable state explicitly: `int next = retries - 1` in a loop or use a recursion/loop where no invalid capture is needed.

**S3. A framework serializes anonymous callbacks.**  
**Answer:** Reject the callback for that protocol or replace it with a stable top-level/record DTO and a non-serialized task specification. Java serialization of lambdas also is not a portable persistence model; frameworks that support serialization have their own explicit contract.

**S4. A Spring service `save()` method returns a nested inner record.**  
**Answer:** Verify that record is static. Nested records are implicitly static, and they may expose a domain value safely. A record should not expose mutable component objects or repositories. If framework mapping needs a public constructor, keep the generated canonical constructor valid.

**S5. A team wants to build a strategy object with 10 private fields and callbacks.**  
**Answer:** Use a named private static nested class or top-level package-private class. Anonymous classes or lambdas hide too much state and are difficult to test, subclass, and instrument.

## 11. Follow-up questions

| Main question | Likely follow-up | What interviewer is testing |
|---|---|---|
| Define nested types | Which nested types have an enclosing instance? | Type classification |
| Explain capture | Why effectively final? | Compiler behavior |
| Compare lambda/anonymous | Why `this` differs? | Lexical versus class scope |
| Discuss memory retention | How does GC reach the outer? | Object graph reasoning |
| Explain serialization | Why is inner type unstable? | API stability and protocol design |
| Use nested types in Spring | Is a nested record static? | Framework coding judgment |

## 12. Code-analysis questions

### CA1

```java
class Outer {
    private int value = 1;
    class Inner {
        int value = 2;
        int result() { return value + Outer.this.value; }
    }
}
```

**Answer:** `result()` returns `3`. `value` means inner field `2`; `Outer.this.value` disambiguates `1`.

### CA2

```java
void execute() {
    int x = 10;
    Runnable r = () -> System.out.println(x);
    x = 11;
}
```

**Answer:** It does not compile. An assignment after lambda creation makes `x` not effectively final.

### CA3

```java
class E {
    static class S {}
    interface I {}
    record R(int id) {}
}
```

**Answer:** `S` is explicitly static, and `I` and `R` are implicitly static. None has an enclosing instance.

### CA4

```java
Runnable r = new Runnable() {
    @Override
    public void run() {
        System.out.println(this);
    }
};
```

**Answer:** `this` refers to the anonymous `Runnable` instance. Replacing it with a lambda in an instance method makes `this` refer to the enclosing object.

### CA5

```java
class CacheHolder {
    byte[] data = new byte[1_000_000];
    Runnable job = new Runnable() {
        public void run() {}
    };
}
```

**Answer:** The `Runnable` is an instance of an anonymous class and captures `CacheHolder.this` even though the `run()` method does not use it. It can remain in a queue and retain the outer plus its `byte[]`. Replacing it with `() -> {}` in a static context or field could remove the outer capture, but a lambda in an instance field may still capture `this` only if the body refers to it.

## 13. Interview-ready explanation

### 30-second answer

Nested types are declarations inside another type. Static nested types have no outer instance; member inner types do. Local and anonymous types live in a lexical scope and can capture effectively final locals or `this`. Lambdas are target-typed function expressions with lexical `this`, while anonymous classes are real classes with their own `this` and state. Prefer static nested records/classes, and avoid inner serialization or callback retention.

### 2-minute answer

Start with the four categories: static nested, member inner, local, and anonymous. Static nested types are independent and are useful for helpers and DTOs. Inner types have a synthetic enclosing-instance reference, so they can access private outer members but also retain the outer object. Local types can access block locals and an instance context; captured locals must be effectively final.

Anonymous classes are class declarations in expressions. They can have fields and several methods and use a class-local `this`. Lambdas implement functional interfaces, have lexical `this`, and should be used for simple behavior. Nested interfaces/enums/records are implicitly static. Records are strong candidates for immutable DTOs.

At senior level, discuss capture of mutable values, queue retention, serialization, Spring proxies, and Spring singleton lifecycle. Never use serialization for inner/local/anonymous implementation details. If a callback retains `this`, cancellation and heap reachability matter.

### Deep-dive answer

Explain that `javac` lowers a member inner class to a normal class with synthetic constructor fields and an enclosing-instance reference. Local and anonymous classes also capture needed values. `this` disambiguation uses `Outer.this`, while lambdas deliberately have no lambda-local `this`.

Describe reachability as an object graph: executor → task → lambda/inner → captured object or outer service. Effective-final rules copy immutable local values or references for capture; they do not snapshot mutable object state.

Contrast anonymous classes and lambdas: a lambda uses functional-interface target typing and can be lowered to invokedynamic; an anonymous class is an allocation with a generated runtime class and possible extra state. Neither is a default serialization format.

End with engineering choices: static nested records for DTOs, private static helpers for algorithms, named inner types only for genuine outer association, and explicit cancellation/release for tasks. Under Spring, protect singleton lifecycle and AOP call semantics.

## 14. Quick revision

- Nested = declared inside; inner = non-static with an enclosing instance.
- Static nested, nested interface, enum, and record have no implicit outer instance.
- Member inner classes compile with a synthetic outer reference.
- Captured locals must be effectively final; mutable object contents are not frozen.
- `this` is the current anonymous/inner instance; lambda `this` is lexical.
- `Outer.this.field` resolves an outer field hidden by shadowing.
- Anonymous class: real class, fields, extra methods, class-local `this`.
- Lambda: target-typed, lexical `this`, preferably simple behavior.
- Inner callbacks retain outer objects and may retain large graphs.
- Avoid serializing local, anonymous, inner, or lambda implementation types.
- Spring service DTO records should normally be static nested or top-level.

## 15. Practice tasks

- [ ] Draw the object graph for `Executor -> lambda -> outer Service -> Repository`.
- [ ] Convert an anonymous `Comparator` to a lambda and a named static nested comparator; explain the trade-offs.
- [ ] Write a static nested immutable cache entry and verify that it has no outer reference.
- [ ] Demonstrate capture by mutable object and explain why a reassigned local fails.
- [ ] Write a member inner iterator and show shadowing plus `Outer.this`.
- [ ] Identify which objects are reachable after canceling a scheduled task.
- [ ] Add a stable nested record to a Spring service and explain record/static semantics.
- [ ] Refactor a large anonymous class into a private static nested class.

## 16. References

| Source | What it verifies | Version / date checked |
|---|---|---|
| [JLS: Nested Classes and Interfaces](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html#jls-8.5) | Nested type declarations and implicit static behavior | Java SE 21 — 2026-11-29 |
| [JLS: Inner Classes and Enclosing Instances](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html#jls-8.1.3) | Member classes and enclosing instances | Java SE 21 — 2026-11-29 |
| [JLS: Local and Anonymous Classes](https://docs.oracle.com/javase/specs/jls/se21/html/jls-14.html#jls-14.3) | Local/anonymous declaration scope and capture | Java SE 21 — 2026-11-29 |
| [JLS: Lambda Expressions](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html#jls-15.27) | Lambda type, lexical scope, and variable capture | Java SE 21 — 2026-11-29 |
| [Java SE 21 Language Changes](https://openjdk.org/projects/jdk21/) | Baseline feature and version context | JDK 21 — 2026-11-29 |
| [Java Serialization Specification](https://docs.oracle.com/en/java/javase/21/docs/specs/serialization/serial-spec.html) | `Serializable`, UID, and serialization protocol | Java SE 21 — 2026-11-29 |
| [Spring Framework Reference](https://docs.spring.io/spring-framework/reference/) | Spring beans, proxies, and lifecycle context | Current site checked 2026-11-29 |
| [OOP-001: Classes, Objects and Constructors](01-classes-objects-constructors.md) | Object creation and reachability prerequisites | Repository chapter — 2026-11-29 |
| [MOD-002: Functional Interfaces and Lambdas](../05-java-modern-features/02-functional-interfaces-lambdas.md) | Functional interface and lambda prerequisites | Repository chapter — 2026-11-29 |
