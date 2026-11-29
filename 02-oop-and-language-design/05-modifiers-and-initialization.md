---
topic_id: "OOP-005"
title: "Access modifiers, static, final and initialization"
part: "02-oop-and-language-design"
status: "Review"
priority: "P0"
java_baseline: "Java 21"
last_reviewed: "2026-11-29"
tags:
  - java
  - interview-preparation
  - oop
  - modifiers
  - initialization
---

# Access modifiers, static, final and initialization

> **Audience:** Java developer with 7–8 years of experience  
> **Level:** Foundation → Internals → Senior engineering  
> **Baseline:** Java 21 unless stated otherwise.

> **Topic ID:** OOP-005  
> **Status:** Review
> **Priority:** P0

## 1. Learning objectives

After studying this topic, you should be able to:
- Choose `public`, `protected`, package-private and `private` access using compile-time type rules.
- Distinguish class state and behavior from instance state and behavior.
- Apply `final` correctly to variables, references, fields, methods and classes.
- Predict field, block and constructor initialization order.
- Explain active use and lazy class initialization, including circular initialization.
- Describe enum initialization and safe lazy singletons.
- Reason about initialization failures and publication, including cross-links to [JVM-002: class loading and initialization](../08-jvm-memory-and-gc/02-class-loading.md) and [CON-011: Java Memory Model](../07-concurrency-and-multithreading/11-java-memory-model.md).

## 2. What and why

Access control is a compile-time API boundary. Static and instance declarations describe which namespace owns state or behavior. `final` constrains assignment or extension in particular ways, but does not automatically mean immutable. Initialization order determines observable state and is prescribed by the Java Language Specification (JLS), while allocation and cache internals are JVM-dependent.

These rules solve two problems: hiding implementation detail and establishing a predictable, type-safe starting state. For a senior interview, answer the modifier itself, then the owner/type/receiver rules that control it.

## 3. Core concepts and terminology

| Term | Meaning |
|---|---|
| Access modifier | Compile-time rule determining whether a declaration may be referenced |
| Top-level package-private | No modifier on a top-level class/interface; only code in the same package can access it |
| Protected member | Accessible in its package, and outside the package only through an allowed subclass context |
| Static member | Belongs to the class/type and is initialized during class initialization |
| Instance member | Belongs to each created object |
| Constant variable | A primitive or `String` variable that is `static final` and a compile-time constant expression |
| Blank final | A `final` variable with no initializer, requiring definite assignment exactly once |
| Active use | A JLS operation that may trigger initialization of a class or interface |
| Class initialization | Execution of static field initializers and static initializer blocks, once per class/class-loader pair |
| Instance initialization | Execution of instance field initializers and instance initializer blocks in textual order |
| Initialization-on-demand holder | A static nested holder that initializes on its first use, with JVM class-initialization locking |

## 4. Access control

### 4.1 The four levels

| Declaration | Same class | Same package | Subclass in another package | Unrelated outside package |
|---|:---:|:---:|:---:|:---:|
| `private` | Yes | No | No | No |
| package-private (none) | Yes | Yes | No | No |
| `protected` | Yes | Yes | Yes, with receiver restrictions | No |
| `public` | Yes | Yes | Yes | Yes |

Private members are never inherited, but outer and nested classes have special language access. For a top-level declaration there are only two access options: `public` or package-private. A top-level class may not be `private` or `protected`.

Do not infer package-private inheritance: a protected or public member may be inherited, while a package-private member is available to code in the declaring package and is not part of a cross-package subclass's package-based API.

### 4.2 Protected cross-package rules

A protected member:

1. is accessible anywhere in its declaring package;
2. outside that package is accessible from a subclass only;
3. and an access in the subclass body is allowed only where the member is referenced through an expression whose compile-time type is the subclass or a subtype.

This prevents a subclass in another package from obtaining an arbitrary base-class object and using it merely because the same subclass type exists.

```java
// src/p/Base.java
package p;

public class Base {
    protected int value = 3;
    protected void ping() {}
}
```

```java
// src/q/Derived.java
package q;

import p.Base;

public class Derived extends Base {
    public void allowed(Derived d) {
        d.value = 10; // allowed: receiver type is Derived
        d.ping();     // allowed
    }

    public void allowedViaSubclass(Base b) {
        // b.value = 10; // DOES NOT COMPILE: receiver type is Base
    }

    public void compileTime() {
        Derived d = new Derived();
        System.out.println(d.value);
    }
}
```

The restriction is about compile-time types and declaration context, not runtime class. Code in `q.Unrelated` cannot access `d.value` even if `d` is a `q.Derived`, because it is not in the subclass body and is unrelated to the declaring package.

### 4.3 Static versus instance

Static members belong to a class/type and are accessed through the type (or, legally but badly, through an object expression). Instance members belong to an individual object and require an instance.

```java
class Counter {
    static int global;
    int local;

    static void resetGlobal() { global = 0; }
    void incrementLocal() { local++; }
}
```

Rules and consequences:

- static methods cannot directly use instance fields or `this`;
- instance methods can use static and instance members;
- static nested types do not capture an outer instance;
- a static import is an import/syntax convenience, not a change in initialization semantics;
- accessing static members through a reference does not create a new object, and if the reference is `null` the static access may still succeed.

```java
Counter c = null;
System.out.println(c.global); // succeeds because it is resolved as Counter.global
```

Avoid this style because it obscures ownership. The code compiles, but nullity of `c` is irrelevant.

## 5. `final`

### 5.1 Variables and references

A `final` variable can be assigned no more than once. For a primitive it fixes the value; for a reference it fixes the reference value, not the referred object.

```java
final int[] a = {1, 2};
a[0] = 99; // allowed: array contents are mutable
// a = new int[]{3}; // not allowed: reference variable is final
```

A compile-time constant variable is a primitive or `String` `static final` with a constant initializer and no further assignment. References to its value can be inlined by the compiler, so replacing a library constant may require recompiling dependent classes. This is an API compatibility concern. `final` alone does not create an inlineable constant.

### 5.2 Blank finals

```java
final class BlankFinalDemo {
    private final int id;
    private final int derived;
    private static final int LIMIT;

    static {
        LIMIT = 100;
    }

    BlankFinalDemo(int id) {
        this.id = id;
        if (id > 0) {
            derived = 1;
        } else {
            derived = 0;
        }
    }
}
```

The instance blank finals `id` and `derived` must be definitely assigned on every constructor exit. The static blank final `LIMIT` must be assigned exactly once during class initialization. A constructor can assign an instance blank final using `this(...)` chaining only by ensuring the selected constructor assigns it consistently.

Also note the JLS special rule for blank `final` instance fields: assignments that do not become compile-time assignment errors may still fail if a constructor publishes `this` before definite assignment. Do not publish `this` from a constructor.

### 5.3 Methods and classes

`final` methods cannot be overridden (or, for `Object` methods, a final status may be represented by a declaring class rule). This prevents subclasses from changing a behavioral contract. `final` classes cannot be extended. Java records are implicitly final classes. Sealed hierarchies permit controlled extension and remain relevant for Java 21.

| Target | Meaning | Does it imply? |
|---|---|---|
| `final` primitive variable | one assigned value | no object-related immutability |
| `final` reference variable | one reference value | not deep immutability |
| `final` instance field | assignment once during construction | safe publication when correctly initialized |
| `final` static field | assignment once during class initialization | not thread safety by itself |
| `final` method | no override | still possible for implementation to change internal state |
| `final` class | no subclass | not necessarily immutable |

## 6. Initialization mechanics

### 6.1 Static initialization

At the first active use, the JVM may load and verify a class, then link and initialize it. Loading, linking and initialization are separate JVMS phases; "loading" alone does not execute static initializers. Initialization executes static field initializers and static blocks in textual order, after the superclass and superinterfaces have the required initialization status.

Active uses include:

- creating a new instance;
- invoking a static method;
- assigning or reading a non-constant static field;
- invoking reflective methods for initialization under JLS rules;
- initializing a subclass (before which the superclass is initialized);
- denoting a class or interface as a method/field type for certain reflective operations.

No single implementation can make every reflection call equivalent; verify the JLS/JVMS and JDK API behavior for reflective operations. Class literals generally do not themselves trigger initialization; `Class.forName(..., true, ...)` does. Reading `static final` compile-time constants may be inlined and need not perform a runtime use.

```java
class CountStatic {
    static int a = 10;
    static { System.out.println("static block"); }
    static int b = 20;
}
```

The static initializer prints once. `a` becomes 10, then the block prints, then `b` becomes 20.

### 6.2 Instance initialization

Before a constructor body executes, the runtime creates an instance and assigns default values to all instance fields. Then:

1. the constructor's explicit or implicit `super(...)` call executes;
2. the superclass instance initializers and constructor body execute;
3. the subclass field initializers and instance initializer blocks execute in textual order;
4. the subclass constructor body executes.

Instance field initializers execute in the textual order of declarations. Instance initializer blocks also execute in textual order relative to field initializers; a reference to a later field is subject to normal definite/default-value rules.

```java
class InitOrder {
    int a = print("field a");
    { System.out.println("block 1"); }
    int b = print("field b");

    InitOrder() {
        System.out.println("constructor");
    }

    static int print(String name) {
        System.out.println(name);
        return name.length();
    }
}
```

The output for `new InitOrder()` is:

```text
field a
block 1
field b
constructor
```

### 6.3 Combined static and instance order

For `Sub` that extends `Base`:

```text
initialize Base (Base superclass first)
initialize Sub
allocate Sub and default instance fields
Sub constructor
  invoke Base constructor
    Base instance field initializers and blocks
    Base constructor body
  Sub instance field initializers and blocks
  Sub constructor body
```

The static phase of `Sub` occurs before instance construction. It is not necessary to initialize a superclass for direct field access alone? Access can trigger initialization only for the class that owns a static member or a subclass according to JLS/JVMS rules. Calling `Sub.staticMethod()` initializes `Sub` and therefore `Base` first.

### 6.4 Cyclic initialization

If static initialization creates a circular dependency, the JVM initialization lock coordinates which thread performs initialization. A same-thread reentrant request can continue while a class is already in progress, and static fields remain at their default value until their initializer assignments occur.

```java
class CycleA {
    static int a = CycleB.b;
    static int aa = 1;
}

class CycleB {
    static int b = CycleA.aa;
    static int bb = 2;
}

class CycleDemo {
    public static void main(String[] args) {
        System.out.println(CycleA.a);
        System.out.println(CycleB.b);
    }
}
```

Because the first use initializes `CycleA`, it reads `CycleB.b`:

1. `CycleB` initializes.
2. `CycleB.b = CycleA.aa`.
3. `CycleA.aa` is still default `0` because `CycleA` is in progress.
4. `CycleB.b` becomes 0.
5. `CycleA.a` becomes 0.

Running again reads 0 for `CycleA.a` and 0 for `CycleB.b`. A direct circular static dependency is fragile and can read an incompletely initialized value.

If initialization throws, the first active use receives `ExceptionInInitializerError` (with the original exception available as the cause). The JVM then records that the class is erroneous. Subsequent direct uses generally throw `NoClassDefFoundError` rather than rerunning initializers. Reflective APIs and vendor implementations can expose the failure differently, so application code should treat initialization as a startup/configuration failure rather than a retryable operation.

## 7. Enums and lazy holders

### 7.1 Enum initialization

An enum is a special class. Enum constants are static fields and are initialized before explicit static fields declared after them. A constant is constructed in declaration order using its enum constructor. Its instance field initializers and constructor body execute, then the next constant is initialized. After all constants, static field initializers and static blocks execute in textual order.

```java
enum Mode {
    FAST("fast"),
    SAFE("safe");

    private final String label;
    private static final int COUNT = values().length;

    Mode(String label) {
        this.label = label;
        System.out.println("construct " + label);
    }

    static {
        System.out.println("enum static block");
    }

    String label() { return label; }
}

class EnumDemo {
    public static void main(String[] args) {
        System.out.println(Mode.FAST.label());
    }
}
```

Exact output:

```text
construct fast
construct safe
enum static block
fast
```

Calling `values()` in a static field initializer is legal after constants have been created. During an enum constant constructor, static fields other than constants are in their default state and not fully initialized. Enum constants are implicitly `public static final` and cannot be subclassed outside the enum declaration. Enum classes cannot be manually extended.

The generated enum class initialization is not a reason to treat enum values as lazily loaded: the first active use of the enum initializes all constants.

### 7.2 Initialization-on-demand holder

A nested static holder class is initialized only when the factory/field first accesses it. The JVM performs one class-initialization lock and establishes happens-before relationships between the initializing thread and readers through JLS initialization semantics. This pattern is suitable for a lazily initialized, immutable singleton.

```java
final class LazyRegistry {
    private LazyRegistry() {}

    public static LazyRegistry getInstance() {
        return Holder.INSTANCE;
    }

    private static final class Holder {
        static final LazyRegistry INSTANCE = new LazyRegistry();
    }
}
```

If construction throws, initialization fails and later access must not expect a retrial. This pattern does not make arbitrary mutable state inside the singleton thread-safe.

For eagerly created singleton state, use a `static final` field rather than introducing lazy complexity. For DI-managed components, prefer constructor injection and framework lifecycle management over implementing your own singleton.

## 8. Code examples

### 8.1 Complete initialization trace

```java
class Base {
    static int baseStatic = trace("Base static field");

    static {
        System.out.println("Base static block");
    }

    int baseInstance = trace("Base instance field");

    {
        System.out.println("Base instance block");
    }

    Base() {
        System.out.println("Base constructor");
    }

    static int trace(String name) {
        System.out.println(name);
        return 1;
    }
}

class Child extends Base {
    static int childStatic = trace("Child static field");

    static {
        System.out.println("Child static block");
    }

    int childInstance = trace("Child instance field");

    {
        System.out.println("Child instance block");
    }

    Child() {
        System.out.println("Child constructor");
    }

    static int trace(String name) {
        System.out.println(name);
        return 2;
    }

    public static void main(String[] args) {
        new Child();
    }
}
```

Save as `Child.java` and compile with Java 21. Exact output:

```text
Base static field
Base static block
Child static field
Child static block
Base instance field
Base instance block
Base constructor
Child instance field
Child instance block
Child constructor
```

### 8.2 Complete cyclic static example

```java
class A {
    static int A_VALUE = B.B_VALUE;
    static int A_READY = 10;
}

class B {
    static int B_VALUE = A.A_READY;
}

class CircularInitializationDemo {
    public static void main(String[] args) {
        System.out.println("A_VALUE=" + A.A_VALUE);
        System.out.println("B_VALUE=" + B.B_VALUE);
    }
}
```

Exact output:

```text
A_VALUE=0
B_VALUE=0
```

This output is language-defined by JLS initialization behavior, not a recommended design.

### 8.3 `final` reference and blank final example

```java
import java.util.List;

class FinalReferenceDemo {
    private final int id;
    private final List<Integer> values;

    FinalReferenceDemo(int id, List<Integer> values) {
        this.id = id;
        this.values = List.copyOf(values);
    }

    int id() { return id; }
    List<Integer> values() { return values; }

    public static void main(String[] args) {
        var result = new FinalReferenceDemo(7, List.of(1, 2));
        System.out.println(result.id());
        System.out.println(result.values());
    }
}
```

Exact output:

```text
7
[1, 2]
```

The reference is final and `List.copyOf` produces an unmodifiable copy, so the example demonstrates both reference and object immutability. It would not be deep immutable if the field exposed a mutable list.

## 9. Performance and complexity

| Operation | Time | Space | Notes |
|---|---:|---:|---|
| Accessing an instance field | normally O(1) | no allocation | depends on JVM layout and cache, not language |
| Static initialization | once; O(initializers) | class metadata plus initialized fields | lock serialization and initialization graph |
| Instance construction | O(super chain + initializers) | object plus fields | field initializers execute per object |
| Holder singleton lookup | normally O(1) | one holder class/state | lazy initialization synchronized by JVM, then only field access |
| Defensive copy | O(n) for collection elements/references | O(n) | Java arrays/lists size, not object internals |

Static initialization may have startup or first-request latency. Loading a large dependency graph on a hot path can amplify latency. An eager static final field performs work earlier, which can be desirable for fail-fast startup but delays startup even if never used.

Do not optimize field access by guessing JVM layout. Use allocation and GC metrics for realistic workloads. Marking every field `final` is not a universal performance optimization. It can improve immutability and publication reasoning.

## 10. Alternatives and comparisons

| Approach | Strength | Cost/trade-off |
|---|---|---|
| Constructor blank finals | compile-time invariant | constructor chaining and aliasing care |
| Immutable object/defensive copy | safe state sharing | copy cost and API friction |
| Mutable setter-based object | incremental configuration | temporarily invalid state |
| eager static singleton | simple and fail-fast | always initialized; construction failure is startup/init failure |
| holder singleton | lazy and JVM-synchronized | initialization failure and holder pattern indirection |
| enum singleton | concise enum API and serialization safeguards | enum singleton is eager on enum active use |

Prefer DI-managed lifecycles in enterprise applications. The holder idiom is useful for standalone Java types and caches, not as a substitute for dependency injection.

## 11. Senior engineering considerations

- **Performance:** Avoid static initializers that perform I/O or block; they can turn an unrelated first use into a latency fault. Avoid allocating immutable wrappers repeatedly by retaining valid shared values.
- **Concurrency:** Static fields and class initialization use JVM synchronization. For mutable static state, synchronize or use thread-safe types; initialization safety does not make a mutable object safe. Final fields, under JMM rules, can be safely observed after safe publication. See [CON-011: Java Memory Model](../07-concurrency-and-multithreading/11-java-memory-model.md).
- **Failure modes:** Static initialization exceptions are cached; repeated use may fail rather than rerun initialization. Cyclic and exception-heavy initializers are difficult to diagnose.
- **Observability:** Name static initialization failures with class and root cause. `ExceptionInInitializerError` suppresses the original cause as `getCause()`.
- **Security:** Do not expose protected fields as mutable state. Use least visibility and copy data at trust boundaries.
- **Maintainability:** Constructors should establish invariants, but no constructor should publish `this` or invoke overridable instance methods. Package-private types and private fields can reduce API surface.

## 12. Common mistakes and misconceptions

1. "`final` makes an object immutable." It only fixes assignment of the variable/reference or prevents overriding/extension.
2. "Protected means the same as package-private plus subclasses." Cross-package access also has a receiver restriction.
3. "Static fields initialize when the class is loaded." Loading and initialization are distinct; the JLS defines active use.
4. "Static initializers run in source order across inheritance?" Subclass initialization waits for superclass initialization; within a class, field and block text order matters.
5. "`new` executes only the constructor body." It allocates/defaults fields, initializes static state as required, and runs instance initializers in the construction chain.
6. "Reading `Sub.STATIC_FINAL_CONSTANT` cannot initialize `Sub`." A compile-time constant can be inlined. It is not a runtime field read in compiled code.
7. "Enum constants and enum static fields can mix independent initialization." Constants are initialized before following static fields.
8. "A holder singleton is thread-unsafe." The holder field initialization is class-initialization synchronized; mutable state inside it still needs separate protection.
9. "Blank final assignment in one constructor is enough." Every constructor must assign every blank final on every exit path.
10. "Static access through `null` throws." It is resolved using the compile-time type and may succeed, though this style is misleading.

## 13. Interview questions and answers

### Foundation

**F1. What is package-private access?**  
**Answer:** It is the default top-level/member access when no modifier is written. Members are accessible to code in the declaring package. It is not `protected` because unrelated and subclass code outside the package cannot access it.

**F2. What does `static` mean?**  
**Answer:** The member belongs to the class/type rather than an instance. Static fields are shared per class/class-loader pair and static methods do not receive `this`.

**F3. Does `final` make a reference immutable?**  
**Answer:** No. It prevents reassignment of the reference variable, not mutation of the object. Deep immutability requires immutable types or copies and private/no-mutation policy.

**F4. What is a blank final?**  
**Answer:** A `final` variable declared without an initializer. Static blank finals are assigned during class initialization; instance blank finals must be definitely assigned in every constructor.

**F5. What runs before an instance constructor body?**  
**Answer:** The superclass constructor chain, instance field initializers and instance blocks in textual order for each class in the chain, subject to default field values and definite assignment.

**F6. What is active use?**  
**Answer:** A JLS category of operations that may trigger class/interface initialization. Examples include `new`, static method invocation and non-constant static field access.

**F7. Can a final method be overridden?**  
**Answer:** No. A subclass cannot declare an overriding method with the same signature. It can overload or call the method.

**F8. Can a final class be extended?**  
**Answer:** No. Java records are final in the relevant sense and enum types cannot normally be extended.

### Intermediate

**I1. Explain protected access outside the package.**  
**Answer:** The calling code must be in a subclass context and the member must be accessed through an expression whose type is that subclass or a subtype. Merely being in a subclass in another package does not permit arbitrary base-type receiver access.

**I2. How does static initialization differ from instance initialization?**  
**Answer:** Static initialization executes once per class/class-loader pair on first active use. Instance initialization executes for every object in the super/subclass chain and occurs after allocation/defaulting.

**I3. Why can cyclic static initialization yield zeros?**  
**Answer:** During initialization, a field has its default value until its initializer finishes. A cycle can read that default through an already-in-progress class. The design should be broken and not relied upon.

**I4. Why is the holder idiom lazy and thread-safe?**  
**Answer:** The holder class has no initialization until `Holder.INSTANCE` is first read. The JVM serializes class initialization and guarantees visibility under JLS initialization rules.

**I5. How are enum constants initialized?**  
**Answer:** In declaration order. A constant constructor and the enum instance initializers run for each constant before the enum's subsequent static fields and blocks.

**I6. What happens if static initialization throws?**  
**Answer:** Initialization fails and is cached; callers later receive an initialization failure rather than rerunning the initializer. Code should handle startup/configuration failures rather than use retry loops.

**I7. Why might a compile-time constant not trigger enum/class initialization?**  
**Answer:** It may be compiled directly into the use site, so the JVM does not execute a field access. Use JLS constant-variable rules rather than only checking `static final`.

**I8. Is a static method inherited?**  
**Answer:** Static members are not instance-dispatched. A subclass can declare a compatible hidden static method; it cannot override it. Invocation through a qualified subclass or type may resolve to the visible declared member statically.

### Advanced / internal

**A1. What phases precede static initialization?**  
**Answer:** Class loading creates/locates binary representation, linking verifies and prepares storage, and resolution may occur. Initialization then runs static initializers. JVM implementations may overlap or defer resolution details, while JLS semantics remain the answer. See [JVM-002](../08-jvm-memory-and-gc/02-class-loading.md).

**A2. What is the exact effect of instance field final publication?**  
**Answer:** Correctly initialized final fields have JMM guarantees after a reference is safely published. They prevent the initializing thread's writes from being observed as stale due to data races in the normal safe-publication case. Mutable objects referenced by them remain ordinary mutable objects.

**A3. Why does publishing `this` from a constructor violate safe initialization?**  
**Answer:** A listener, subclass or static registry may observe default or partially initialized instance fields before the constructor and subclass initializers finish. Use factories or post-construction registration.

**A4. How should a base constructor react to overridable methods?**  
**Answer:** It should not call overridable instance methods or pass `this` to code. A subclass override may run before subclass fields or constructor body execute.

**A5. How does a blank final interact with constructor delegation?**  
**Answer:** The compiler performs definite-assignment analysis across `this(...)` chains. The blank final must be assigned exactly once and only by constructors that ensure no other constructor path assigns it twice.

**A6. Is initialization thread-safe, and what does thread-safe mean here?**  
**Answer:** Class initialization is serialized and initialization visibility is specified. It does not serialize all later field access or make mutable static state thread-safe.

**A7. Why may `A.B` initialize differently from `Sub.STATIC`?**  
**Answer:** Resolution is determined by the referenced class/member and JLS active-use rules. Qualified compile-time constants can be inlined, while a non-constant static field read triggers initialization of the class that declares it and relevant superclasses.

**A8. How should enum constructors validate state?**  
**Answer:** Use constructor arguments and private state invariants, as enum constants are initialized once. Do not depend on static fields declared after the constants during construction.

### Scenario-based

**S1. A protected field is added to a public library base class. What should clients do?**  
**Answer:** Prefer a public/protected method or immutable API rather than changing package and receiver access. Protected fields expand implementation coupling and can be bypassed by subclasses in ways an encapsulated method would prevent.

**S2. A static registry is set to `null` to reduce memory. What happens?**  
**Answer:** There is no lazy reconstruction unless code is written to initialize it. Static `final` fields cannot be reassigned. A mutable static cache needs lifecycle and concurrency policy.

**S3. Startup is slow because a utility class loads. How do you fix it?**  
**Answer:** Separate costly static work from passive utility types, use lazy holder or explicit lifecycle initialization only when useful, and measure first-use latency. Do not remove thread safety for an entire application cache.

**S4. A `final` configuration object can be mutated by callers. How do you correct it?**  
**Answer:** Copy mutable inputs, expose immutable views or values, and do not retain caller-owned collections. The field can remain final while the referenced object becomes effectively immutable.

**S5. Static initialization throws only after deployment. What is the response?**  
**Answer:** Inspect the cause and initialization stack, surface a clear startup/first-use failure, and ensure configuration validation happens early. Restart or redeploy may be required because initialization failure is not automatically retried in-process.

### Code-analysis

**C1.**

```java
class X {
    static final int I = 1;
    static int j = I;
}
class C1 {
    public static void main(String[] args) {
        System.out.println(X.j);
    }
}
```

**Answer:** Output `1`. Initialization is triggered by reading `X.j`, then `j` is assigned 1. `I` itself may be inlined where referenced, but that does not hide `X.j` initialization.

**C2.**

```java
class C2 {
    static class Base {
        protected int n = 1;
    }
    static class Other {
        void fail(Base b) {
            // System.out.println(b.n);
        }
    }
    public static void main(String[] args) {}
}
```

**Answer:** The shown assignment line is a comment, so it compiles. In the actual cross-package protected case, an unrelated type cannot access `b.n` through a `Base` receiver. Package location and source nesting rules determine the result; this sample nests types in the same top-level class, which does not create a cross-package context.

**C3.**

```java
class C3 {
    static final String[] ITEMS = {"A"};
    public static void main(String[] args) {
        ITEMS[0] = "B";
        System.out.println(ITEMS[0]);
    }
}
```

**Answer:** Output `B`. `ITEMS` is a final reference, but the array object is mutable. It would require a copy or immutable abstraction to prevent mutation.

**C4.**

```java
class C4 {
    final int x;

    C4(boolean a) {
        if (a) {
            x = 1;
        }
    }
}
```

**Answer:** Does not compile: `x` is not assigned on the `false` path. This is definite-assignment analysis.

**C5.**

```java
class C5 {
    int y = x();
    int z = y;

    int x() { return 5; }

    public static void main(String[] args) {
        C5 c = new C5();
        System.out.println(c.y + ":" + c.z);
    }
}
```

**Answer:** Output `5:5`. Instance field initializers execute textually: `y` is assigned 5, then `z` is assigned the current value of `y`.

## 14. Follow-up questions

| Main question | Likely follow-up | What interviewer is testing |
|---|---|---|
| What is `protected`? | What receiver is legal cross-package? | JLS 6.6 protected rules |
| Explain static vs instance | Can static access use `null`? | Member ownership and resolution |
| Explain `final` | Does it imply immutability? | Reference vs object semantics |
| Explain blank finals | How do constructor chains interact? | Definite assignment |
| Explain initialization | Loading vs linking vs initialization? | JVMS/JLS distinction |
| Explain cyclic init | What values can be observed? | Default-value and circularity behavior |
| Explain enum init | Are later static fields ready in a constructor? | Enum initialization order |
| Explain holder idiom | Does it cover mutable singleton state? | JVM initialization and concurrency boundaries |

## 15. Interview-ready explanation

### 30-second answer

Java access modifiers control compile-time reachability: private is class-only, package-private is package-wide, protected adds subclass access with cross-package receiver restrictions, and public is unrestricted. Static members belong to a type; instance members belong to objects. Final fixes assignment or prevents override/extension but not mutation. Class initialization runs static initializers once on active use; instance construction executes superclass and instance initializers before constructor bodies.

### 2-minute answer

Start by separating API visibility from runtime ownership. An access modifier is checked against declaration context and, for protected members, the receiver's compile-time type. Static state belongs to a class/class-loader pair and initializes lazily on first JLS active use. Instance state is defaulted and then initialized through the superclass-to-subclass construction chain. Field initializers and instance blocks execute textually as part of that chain; static field initializers and static blocks execute textually during class initialization.

`final` means assignment once for blank or ordinary variables, prevents method override or class extension depending on target, and is not an immutability guarantee. A reference may be final while the array/list remains mutable. For lazy singletons, initialization-on-demand holders use JVM class initialization locking; cyclic static dependencies and static initialization exceptions need particular care.

In production, avoid publishing `this`, calling overridable methods from constructors, mutable static registries without synchronization, and work-heavy static initializers. For concurrency, combine final fields and safe publication according to [CON-011](../07-concurrency-and-multithreading/11-java-memory-model.md), and use [JVM-002](../08-jvm-memory-and-gc/02-class-loading.md) for loading/linking distinctions.

### Deep-dive answer

Object construction begins after active class initialization for the relevant type and, for subclass construction, superclass initialization. Allocation creates storage and zero/default initializes fields. The constructor invokes a superclass constructor or constructor delegation chain. Each superclass instance initialization section executes, then subclass instance initializers and constructor bodies execute. Static initialization is a separate once-per-class process: static initializers execute in textual order after required superclasses/interfaces initialize, protected by JVM initialization locking.

The JLS gives the initialization semantics and active-use rules. The JVMS defines loading, verification, preparation, resolution and initialization operations. JVM vendors and JDK reflective APIs vary in implementation details, but not in the JLS-visible initialization results for normal direct use.

Cyclic static initializers can expose default values without creating a second initialization. A thrown initialization creates a cached failure. Enum constants are static fields initialized declaration-by-declaration, and enum static fields should not be assumed ready during constant construction. Holder idioms exploit first-use holder initialization and JLS memory guarantees, not arbitrary thread safety.

## 16. Quick revision

- `private` < package-private < `protected` < `public` for broadness.
- Protected outside a package requires subclass context and a subclass/subtype receiver.
- Static = type owner; instance = object owner.
- `final` reference ≠ immutable object.
- Blank finals require definite assignment.
- Static initializers: once, active use, textual order.
- Instance initializers: every object, superclass to subclass, textual order.
- `new` = initialize class as required, allocate/default, construction chain.
- Cycles can expose default values; initialization failures are cached.
- Enum constants precede later enum static fields.
- Holder idiom = lazy one-time initialization by JVM.
- Avoid `this` publication and overridable constructor calls.

## 17. Practice tasks

- [ ] Create two packages and prove the protected receiver rule with one compilable pair of classes.
- [ ] Trace static and instance initialization for a three-level inheritance hierarchy.
- [ ] Refactor a mutable static cache to an explicit lifecycle or thread-safe holder.
- [ ] Write a blank-final constructor chain with and without delegation.
- [ ] Build an enum with constructor fields and add a static block; predict exact output.
- [ ] Demonstrate `ExceptionInInitializerError` and print its cause once.
- [ ] Explain why `List.copyOf` can make a `final` field's object immutable.
- [ ] Compare eager singleton, holder singleton and enum singleton in production startup terms.
- [ ] Add a test for a protected API using a subclass and an unrelated class.
- [ ] Answer the 30-second and 2-minute explanations without notes.

## 18. References

| Source | What it verifies | Version / date checked |
|---|---|---|
| [JLS 6.6: Access Control](https://docs.oracle.com/javase/specs/jls/se21/html/jls-6.html#jls-6.6) | public/protected/package/private and receiver rules | Java 21; 2026-11-29 |
| [JLS 8.3.1.2: final fields](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html#jls-8.3.1.2) | instance blank final assignment and initialization | Java 21; 2026-11-29 |
| [JLS 12.4: Initialization of Classes and Interfaces](https://docs.oracle.com/javase/specs/jls/se21/html/jls-12.html#jls-12.4) | active use and initialization semantics | Java 21; 2026-11-29 |
| [JLS 12.5: Creation of New Class Instances](https://docs.oracle.com/javase/specs/jls/se21/html/jls-12.html#jls-12.5) | instance creation and constructor initialization order | Java 21; 2026-11-29 |
| [JLS 8.9: Enum Classes](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html#jls-8.9) | enum declarations, constants and final/extension rules | Java 21; 2026-11-29 |
| [JVMS 5.5: Initialization](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-5.html#jvms-5.5) | JVM class initialization and synchronization | Java 21; 2026-11-29 |
| [JVMS 2.9: Final classes and fields](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-2.html#jvms-2.9) | JVM representation context; language vs JVM distinction | Java 21; 2026-11-29 |
| [JLS 17.5: final Field Semantics](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html#jls-17.5) | final-field freeze and publication semantics | Java 21; 2026-11-29 |
| [Java `List.copyOf` API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html#copyOf(java.util.Collection)) | unmodifiable copy behavior | Java 21; 2026-11-29 |
| [Java `Class.forName` API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Class.html#forName(java.lang.String,boolean,java.lang.ClassLoader)) | initialization parameter semantics | Java 21; 2026-11-29 |
