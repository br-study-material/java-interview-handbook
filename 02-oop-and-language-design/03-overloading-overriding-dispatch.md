---
topic_id: "OOP-003"
title: "Overloading, overriding and dynamic dispatch"
part: "02-oop-and-language-design"
status: "Review"
priority: "P0"
java_baseline: "Java 21"
last_reviewed: "2026-11-29"
tags:
  - java
  - interview-preparation
  - oop
  - overload-resolution
  - overriding
  - dynamic-dispatch
---

# Overloading, overriding and dynamic dispatch

> **Audience:** Java developer with 7–8 years of experience  
> **Level:** Foundation → Internals → Senior engineering  
> **Baseline:** Java 21 unless stated otherwise.

> **Topic ID:** OOP-003  
> **Status:** Review
> **Priority:** P0

## 1. Learning objectives

After studying this topic, you should be able to:
- Separate compile-time overload resolution from runtime method selection.
- Predict the JLS invocation applicability phases and primitive/reference conversion preference.
- Choose or explain a method without relying on the runtime class of an argument.
- Diagnose `int`/`Integer`, `null`, and variable-arity overload ambiguities.
- State the declaration rules for overriding, covariant returns, checked exceptions, and visibility.
- Explain static hiding and why fields, private methods, `final` methods, and constructors are not ordinary overridden instance methods.
- Describe `invokevirtual`, `invokeinterface`, `invokespecial`, and `invokestatic` at a conceptual JVM level.
- Explain how compiler-generated bridge methods preserve polymorphism after generics erasure.
- Answer exact-output, code-review, API-design, and troubleshooting questions for Java 21.

This chapter complements [OOP-002: Four OOP pillars](02-oop-pillars.md), especially virtual dispatch and substitutability. It also touches generics-related signature and bridge behavior; see [LANG-001: Generics, bounds and type erasure](../10-reflection-annotations-and-generics/01-generics.md).

## 2. What and why

### 2.1 Definitions

**Overloading** declares two or more methods or constructors with the same name but different parameter signatures in the same scope. The compiler chooses one signature from static types. Return type and parameter names are not overload discriminators.

**Overriding** occurs when an instance method in a subclass replaces an inherited instance method with the same method signature and satisfying declaration rules. The JVM chooses the implementation from the runtime target class.

**Static hiding** occurs when a subclass declares a static method with the same signature as an inherited static method. Static methods are selected by the compile-time receiver type, not virtual dispatch.

**Dynamic dispatch** is runtime selection of an overridden instance implementation. A variable of type `Animal` can reach a `Dog` object and dispatch `speak()` to `Dog.speak()`.

### 2.2 The two axes

Overload resolution and override resolution answer different questions:

| Question | Stage | Uses | Examples |
|---|---|---|---|
| Which declared signature should this call bind to? | Compile time | Receiver static type, argument static types, overload set | `print(String)` vs `print(Object)` |
| Which implementation of that signature should execute? | Runtime | Runtime class of receiver | `Dog` implementation vs `Animal` implementation |

The argument expression's runtime class never changes overload resolution. For example, `Object x = "x"; method(x)` chooses overloads based on `Object`, even though the object created at runtime is a `String`.

### 2.3 When each mechanism is useful

Use overloads for genuinely convenient families of the same operation: constructors from `String`, `URI`, or `Properties`; `of(...)` methods for input forms; numeric APIs. Preserve compatible semantics.

Use overriding to specialize a supertype operation while preserving its contract. Use composition or a single method with explicit parameters when overloads would create surprising null, numeric, or erasure ambiguities.

Do not use overloading as documentation for unrelated behavior. Do not hide instance fields or static methods merely to share a name.

## 3. Core concepts and terminology

| Term | Explanation |
|---|---|
| Static type | Type known for a variable or expression while compiling |
| Runtime type | Most-derived object class actually stored behind a reference |
| Applicability | Whether an overload can accept all supplied arguments under a JLS conversion phase |
| Strict invocation | Phase using identity and strict widening primitive conversions, no boxing/unboxing |
| Loose invocation | Phase using identity/widening plus boxing or unboxing conversions |
| Variable arity | Method form where an invocation supplies zero or more trailing arguments bound to an array |
| Fixed arity | A method whose parameter count is explicit and does not end in `T...` |
| Most specific | The overload chosen when two or more applicable methods represent a more suitable parameter type |
| Signature | Java name plus parameter types; return type is not included |
| Erasure | The runtime class signature Java generics normally represent through erased types |
| Bridge method | Synthetic method that adapts a generic override signature to a non-generic supertype signature |
| Covariant return | A subclass override return type that is a subtype of the superclass return type |
| Method invocation mode | Specifier of virtual/interface/special/static call behavior in bytecode |

## 4. Compile-time overload resolution

### 4.1 Member lookup and applicability

For an invocation, compilation proceeds conceptually as follows:

```mermaid
flowchart TD
    A[Determine implicit/explicit receiver and argument expressions] --> B[Find methods accessible from the static receiver]
    B --> C[Phase 1: strict invocation]
    C --> D{Applicable method set found?}
    D -->|Yes| E[Choose most-specific applicable overload]
    D -->|No| F[Phase 2: loose invocation with boxing/unboxing]
    F --> G{Applicable method set found?}
    G -->|Yes| H[Choose most-specific overload]
    G -->|No| I[Phase 3: variable arity]
    I --> J[Choose most-specific applicable variable-arity overload or report ambiguity/no match]
```

The JLS has additional detail for expressions that are poly expressions (`<T>`, lambda, switch expressions, and so on). The important senior-level rule is that applicability is determined in phases and that a method is considered at each phase only when the needed conversion category is allowed.

In phase 1, an argument can use:
- identity conversion (`Object` to `Object`);
- widening primitive conversion (`byte` → `short` → `int` → `long` → `float` → `double`);
- widening reference conversion (`Dog` → `Animal`);
- widening plus unchecked conversions for generic invocation scenarios.

Loose invocation adds boxing (`int` → `Integer`) and unboxing (`Integer` → `int`) to the conversions permitted in the phases above.

Variable arity is considered only after strict and loose invocation fail. It can be fixed arity in the sense of binding an array as a final parameter, or it can expand arguments into that array.

### 4.2 Conversion precedence

The broad precedence is:

```text
exact/identity
  < strict widening primitive
  < widening reference
  < boxing, unboxing
  < variable arity
```

This is a useful interview simplification, not a complete definition. Specific JLS rules decide among methods in the same and later phases; for example, a loose invocation with boxing does not discard all strictly applicable methods. Strict applicability wins before loose applicability is attempted.

```java
static void priority(int value)     { System.out.println("int"); }
static void priority(Integer value) { System.out.println("Integer"); }

// intLiteral is a compile-time int:
priority(7); // strict widening/identity selects int, before Integer boxing

// IntegerLiteral is not a primitive:
Integer x = 7;
priority(x); // Integer identity is applicable in loose invocation;
             // int would require unboxing, so Integer wins
```

Actually use a complete example to avoid ambiguity. The exact result depends on each overload set. `priority(7)` clearly prints `int`; `priority(Integer.valueOf(7))` clearly prints `Integer` because `Integer` to `int` is unboxing but `Integer` to `Integer` is identity. Identity generally beats unboxing at loose invocation.

```java
static void choose(int value)     { System.out.println("int"); }
static void choose(Integer value) { System.out.println("Integer"); }
static void choose(Number value)  { System.out.println("Number"); }

choose(1);              // int
choose(Integer.valueOf(1)); // Integer
choose(Double.valueOf(1));  // Number
```

`choose(Double...)` is not in the set, so `Double` boxes/widen to `Number` through widening reference; the `int` overload requires unboxing plus boxing? `Double` cannot unbox to `int`, so only `Number` is applicable.

### 4.3 Widening and narrowing

Widening primitives is allowed implicitly. Conversion from a narrower primitive to a wider primitive is not a method overload ambiguity. For example, `long` accepts `int` and a separate `double` overload does not make it obvious: the compiler chooses the most-specific applicable parameter type, `long`, while `double` is also applicable in its own right.

Narrowing primitive arguments require an explicit cast. `long x=1; m((int)x)`.

Primitive widening does not require boxing:

```java
static void f(long value) {}
f(1); // int -> long by widening primitive
```

Boxing is a conversion to a wrapper. It is not widening primitive conversion:

```java
static void f(Object value) {}
f(1); // int -> Integer -> Object by boxing followed by widening reference
```

If `f(int)` and `f(Integer)` exist, `f(1)` chooses `int` because strict phase succeeds and loose phase is never considered.

Widening reference conversion follows Java assignability: `String` → `CharSequence` → `Object`, arrays to `Object`, etc.

### 4.4 Most-specific applicability

An applicable overload `A` is more specific than overload `B` when an invocation of `A` could accept an expression of each parameter type that `B` could accept, under the JLS rules. The simplest case is direct subtype relation:

```java
void print(Object value) {}
void print(String value) {}
print("hello"); // String is more specific
```

At runtime, `String` is exact, but the result is fixed by compile-time resolution.

More-specific is not necessarily based on fewer conversions. `String` and `Integer` are unrelated, so:

```java
void m(String value) {}
void m(Integer value) {}
// m(null) is ambiguous
```

The literal `null` is a reference with no compile-time runtime object and has no more-specific preference between unrelated reference types.

Primitive/reference overloads can become ambiguous or surprising:

```java
void m(int value) {}
void m(Integer value) {}
m(null); // selects m(Integer); int is not applicable to null
```

Wait: `m(null)` for only `m(int)` and `m(Integer)` **is applicable** to `Integer` and not applicable to `int`, so it should select `m(Integer)`, not be ambiguous. The following table clarifies canonical cases:

| Call / overload set | Result |
|---|---|
| `m(int)` and `m(Integer)`, `m(null)` | `m(Integer)` |
| `m(String)` and `m(Integer)`, `m(null)` | Ambiguous |
| `m(Object)` and `m(String)`, `m(null)` | `m(String)` |
| `m(int)` and `m(long)`, `m(1)` | `m(int)` |
| `m(int)` and `m(long)`, `m(1L)` | `m(long)` |

A box/widen question can create a compile-time ambiguity: `m(Integer)` and `m(long)`? `m(1)` is strict for `int→long` and loose for `int→Integer`; strict invocation succeeds for `m(long)`, so `m(long)` wins, despite `Integer`? If `m(int)` absent, `m(long)` and `m(Integer)` are both applicable to `int`: strict `int→long` is applicable, loose boxing `int→Integer` also applicable but strict phase prefers. Thus `m(long)`. This demonstrates strict primitive widening before boxing.

Most-specific does not select by return type. These declarations fail to compile with a name clash or ambiguous same parameter types:

```java
// int f(String s) {}
// long f(String s) {} // duplicate method
```

Parameter type erasure also prevents overload differences that erase to the same signature.

### 4.5 Variable arity

Variable arity is a three-dot parameter, represented as an array in bytecode/class-file metadata:

```java
static void va(Object... values) {}
```

Within the method, `values` has type `Object[]`. Invocation treats fixed arity or array arity specially:

```java
va();                       // values = empty array
va("a", "b");               // values = {"a", "b"}
Object[] a = {"a", "b"};
va(a);                      // compiler passes array directly
va((Object[]) null);        // pass null array, not an array containing null
```

Fixed arity overloads win over variable arity if both are applicable:

```java
void log(String value) {}
void log(String... values) {}
log("x"); // fixed String overload
```

An array of primitive values does not convert to `Object...` as an array through widening reference conversion. Java can box each element only in variable-arity expansion; e.g. `Object...` calling `f(new int[]{1,2})` passes one `int[]`, which is an `Object`, because arrays are objects. A `String[]` is a `Object[]`-compatible reference and can be passed as `Object[]`.

An overload set mixing primitive and variable-arity forms can be surprising:

```java
static void show(int value)        { System.out.println("int"); }
static void show(int... values)     { System.out.println("int..."); }

show(1);       // int fixed
show(1, 2);    // int... (only varargs can receive two arguments)
show(new int[] {1, 2}); // int fixed mismatch; int... array invocation
```

The exact JLS has a separate ambiguity restriction for variable arity. A call may be rejected even if one variable-arity overload looks more specific in a way that cannot be achieved without creating a multi-level variable-arity relation. Prefer fixed arity at public API boundaries and avoid `null`/single primitive overload families.

## 5. Overriding and substitution

### 5.1 Structural override rules

For an ordinary instance method, an override declaration must:
1. use the same name;
2. use the same parameter types after substitutability and erasure rules;
3. have a return type that is covariant or the exact same return type;
4. not reduce visibility;
5. not throw a broader checked exception set;
6. not be `static`, `private`, or `final` in a way that prevents override;
7. satisfy generic method override rules.

`@Override` should be used for correctness and documentation. It is optional but compilation then verifies that the declaration really overrides or implements a method.

### 5.2 Signature versus name

The method signature is name plus parameter types. `throws` and return type do not distinguish overloads. `String m(int)` and `int m(int)` is duplicate code.

Generic erasure can prevent two overloads:

```java
// void consume(List<String> values) {}
// void consume(List<Integer> values) {}
// Compile error: both erase to List
```

Overriding is structural and subtype-based, but parameter types for ordinary overriding must match (with Java generics and type substitution accounted for). Changing `String f(String)` to `String f(Object)` is an overload when also in the subclass, not an override.

### 5.3 Covariant returns

A subclass override may return a subtype of the superclass return type:

```java
class Document { Document copy() { return new Document(); } }
class Invoice extends Document {
    @Override
    Invoice copy() { return new Invoice(); }
}
```

This is safe only with reference return types. A primitive must have exactly the same return type for overriding. A `void` override must remain `void`. Arrays are reference types, so `Object[] clone()` and `String[] clone()` can participate as covariance, subject to `Cloneable` details.

An overriding method cannot return a wider type:

```java
// @Override Object id() in a superclass returning String: compile error
```

### 5.4 Checked exceptions

An overriding method may throw:
- no checked exception;
- the same checked exception;
- a subtype of a checked exception declared by the supertype.

It may also throw unchecked exceptions irrespective of the supertype.

```java
class Parent {
    void read() throws java.io.IOException {}
}
class Child extends Parent {
    @Override
    void read() throws java.io.FileNotFoundException {}
}
```

An override cannot add `SQLException` when the supertype declares only `IOException`, and it cannot add a broader checked exception. The client is checked against the static type used to invoke the call:

```java
Parent p = new Child();
p.read(); // checked based on Parent.read(); IOException must be caught
```

Runtime dispatch can choose `Child.read()`, but the compiler handles checked exceptions using the invocation's static member.

### 5.5 Visibility

Visibility of an override cannot be weaker:

```text
public     strongest
protected
package-private
private     not inherited for ordinary overriding
```

An override can become more visible: `protected` → `public`. It cannot make `public` → `protected`. Interface implementations are usually public.

### 5.6 `static`, `private`, `final`, and constructors

| Declaration | Same signature in subclass | Result |
|---|---|---|
| Instance method, ordinary | No conflicting final/package/private rules | Overrides |
| `static` method | Same signature | Hides, selected by static receiver type |
| `private` method | Same name/parameters | A separate declaration; superclass method is not overridden |
| `final` instance method | Same signature | Compile-time error |
| Constructor | Same name as class, not inherited | Not overriding; `super(...)`/`this(...)` invokes a constructor |

A class can declare `static` and instance methods with the same signature only if illegal inheritance/hiding conflict rules reject it. JLS can prohibit declarations that produce incompatible static/instance combinations.

`private` methods are not inherited. A subclass declaration with the same signature is unrelated even though source often looks like an override. `@Override` on a private method will not compile.

`final` prevents an override, although the method can be overloaded in a subclass.

### 5.7 Fields and methods

Fields are not overridden:

```java
class Base {
    String label = "base";
    void print() { System.out.println(label); }
}
class Child extends Base {
    String label = "child";
}

Base b = new Child();
System.out.println(b.label); // base
System.out.println(((Child) b).label); // child
b.print(); // base, because Base.print reads Base.label
```

This is field hiding, not polymorphism. A method can read its declared class's field or a field from its actual declaring class. The compiler emits a field-access based on the static field owner in the bytecode instruction context.

Avoid field hiding. Expose behavior instead: `getLabel()` can dispatch while data remains appropriately encapsulated.

## 6. Runtime dispatch

### 6.1 Receiver and call target

Runtime dispatch uses the runtime class of the **receiver object**, not the runtime classes of arguments. A call like `shout(animal)` reaches overload `shout(Animal)` based on `animal` static type and override `Animal.shout` or `Dog.shout` based on the actual receiver.

Conceptually:

```text
compile:
  choose overload by receiver/argument static types
  emit invoke signature

runtime:
  start at runtime class
  find first matching override for resolved name/signature
  execute implementation
  fall back to inherited implementation
```

For interfaces, dispatch resolves an implementation using interface method metadata and runtime class. For class methods, `invokevirtual` is common. JVM implementations cache resolution results and can perform JIT devirtualization; these details are vendor/runtime implementation, not source guarantees.

### 6.2 Bytecode instructions

| Instruction | Typical use | Dispatch concept |
|---|---|---|
| `invokestatic` | Static methods | Compile-time named class member; no virtual receiver dispatch |
| `invokespecial` | Constructors, `super.method()`, private instance calls, `<init>` | Specific target, no ordinary override lookup |
| `invokevirtual` | Ordinary instance method on a class | Virtual lookup for runtime receiver implementation |
| `invokeinterface` | Interface receiver/target | Interface dispatch, runtime implementation lookup |
| `invokedynamic` | Language/runtime dynamic call bootstrap | Runtime call-site bootstrap; lambdas use it, source semantics remain Java-defined |

`invokespecial` can invoke private and superclass methods. `invokevirtual` does not imply every JVM implementation maintains a literal dispatch table exactly this way. It is a symbolic bytecode concept; the JLS/JVMS define resolution behavior while JIT internals vary.

### 6.3 `super` calls

`super.method()` asks for a specific superclass implementation rather than ordinary virtual dispatch on the runtime class for that member resolution. Invoking `super` from a subclass does not necessarily route the call back through the subclass override; it begins at the named superclass search context.

Example:

```java
class A {
    void id() { System.out.println("A"); }
}
class B extends A {
    @Override void id() { System.out.println("B"); }
    void callSuper() { super.id(); }
}
```

`callSuper()` prints `A`, while `id()` prints `B` on a `B` receiver.

### 6.4 Bridges

After erasure, a generic superclass/method declaration may need an adaptation member. A generic bridge is commonly generated for:

```java
class GenericParent<T> {
    void consume(T value) {}
}
class StringChild extends GenericParent<String> {
    @Override
    void consume(String value) { /* Java implementation */ }
}
```

In bytecode, `StringChild` generally receives a method `consume(Object)` that invokes `consume(String)`. It is synthetic and acts as the bridge from erased `GenericParent.consume(Object)`.

The bridge can be observed via reflection. Its presence is implementation behavior of standard Java compilers, but the need for it follows language erasure and subtype polymorphism. Do not write source code that depends on a bridge existing as an ordinary overload. Reflection's `getDeclaredMethods()` may include synthetic bridge methods.

Covariant bridge methods can appear for overridden methods whose declared return types differ. For example, `Child.make()` returning `Child` while `Parent.make()` returns `Parent` may result in a synthetic `Parent make()` bridge delegating to `Child make()`.

### 6.5 Implementation-specific behavior

The JLS guarantees Java-level resolution and dispatch outcomes. It does not guarantee:
- bytecode instruction names for every JIT-deoptimized path;
- method-table layout;
- inline cache implementation;
- reflection ordering;
- performance of virtual/interface dispatch;
- garbage collection or heap layout.

When a question asks about JVM behavior, state it separately. JIT behavior varies among OpenJDK, HotSpot, Graal, vendor JDKs, and JVM flags. The 2026-11-29 references below verify source semantics, not benchmark claims.

## 7. Worked Java 21 examples

### 7.1 Complete overload and dispatch example

```java
// JavaBaseline: Java 21
// File: DispatchLab.java
import java.io.IOException;

abstract class Animal {
    String name() { return "Animal"; }
    void move() { System.out.println("Animal.move"); }
}

final class Dog extends Animal {
    @Override
    String name() { return "Dog"; }

    @Override
    void move() { System.out.println("Dog.move"); }
}

final class Cat extends Animal {
    @Override
    String name() { return "Cat"; }

    @Override
    void move() { System.out.println("Cat.move"); }
}

public class DispatchLab {
    static void describe(Animal animal) {
        System.out.println("overload=Animal, runtime=" + animal.name());
        animal.move();
    }

    static void describe(Dog dog) {
        System.out.println("overload=Dog, runtime=" + dog.name());
        dog.move();
    }

    static void numeric(int value) {
        System.out.println("numeric=int:" + value);
    }

    static void numeric(long value) {
        System.out.println("numeric=long:" + value);
    }

    static void numeric(Integer value) {
        System.out.println("numeric=Integer:" + value);
    }

    public static void main(String[] args) {
        Animal receiver = new Dog();
        describe(receiver);          // overload: Animal
        numeric(7);                  // strict phase: int
        numeric(Integer.valueOf(7)); // identity: Integer
        numeric((byte) 7);           // int after widening? result below

        Animal cat = new Cat();
        cat.move();                  // virtual dispatch: Cat.move
    }
}
```

Expected output:

```text
overload=Animal, runtime=Dog
Dog.move
numeric=int:7
numeric=Integer:7
numeric=int:7
Cat.move
```

Reasoning:
- `describe(receiver)` binds `Animal` overload because `receiver` static type is `Animal`.
- `Dog.move()` executes because `receiver` runtime type is `Dog`; a method call's target receiver drives virtual dispatch.
- `numeric(7)` sees exact `int` before boxing.
- `numeric(Integer.valueOf(7))` uses exact `Integer`.
- `(byte)7` widens to `int` before loose boxing to `Integer`, so `int`.

### 7.2 Complete bridge/return/exception example

```java
// JavaBaseline: Java 21
// File: OverrideLab.java
import java.io.FileNotFoundException;
import java.io.IOException;

class Base {
    Number make() throws IOException {
        return Integer.valueOf(1);
    }
}

class Derived extends Base {
    @Override
    Integer make() throws FileNotFoundException {
        return Integer.valueOf(2);
    }
}

public class OverrideLab {
    static void print(Base base) {
        try {
            System.out.println(base.make().getClass().getSimpleName()
                               + ":" + base.make());
        } catch (IOException ex) {
            System.out.println("caught=" + ex);
        }
    }

    public static void main(String[] args) {
        print(new Base());
        print(new Derived());

        Base staticView = new Derived();
        try {
            Number number = staticView.make();
            System.out.println("staticView=" + number);
        } catch (IOException ex) {
            System.out.println("staticView=caught");
        }
    }
}
```

Expected output:

```text
Integer:1
Integer:2
staticView=2
```

Reasoning:
- `Derived.make()` has covariant return `Integer` and a narrower checked exception `FileNotFoundException`.
- Virtual dispatch invokes `Derived.make()` when the receiver runtime type is `Derived`.
- The call in `print(Base)` is checked against `Base.make()`'s `IOException`, so `catch (IOException)` is required.
- Covariant returns do not widen the runtime object's type? `Base.make()` returns a reference value statically typed `Number`, while runtime dispatch returns an `Integer`; in this example the later call also dynamically creates values.

The example calls `base.make()` twice for `new Base()` and `new Derived()`, in each case printing the runtime class and value. It is intentionally simple and does not mutate state.

### 7.3 Complete variable-arity and ambiguity demonstration

This complete program contains no ambiguous overload:

```java
// JavaBaseline: Java 21
// File: VarargsLab.java
public class VarargsLab {
    static void fixed(String value) {
        System.out.println("fixed");
    }

    static void vararg(String... values) {
        System.out.println("vararg:" + values.length);
    }

    static void mixed(Object value) {
        System.out.println("mixed:Object");
    }

    static void mixed(String value, Object... rest) {
        System.out.println("mixed:String-vararg:" + rest.length);
    }

    public static void main(String[] args) {
        fixed("x"); // fixed overload only in this call set
        vararg();   // not an overload of fixed(String), in this set it is fixed? explained below
        vararg("a", "b");
        String[] direct = {"a", "b"};
        vararg(direct);

        mixed("x");
        mixed("x", "y", "z");
    }
}
```

Expected output:

```text
fixed
vararg:0
vararg:2
vararg:2
mixed:String-vararg:0
mixed:String-vararg:2
```

`fixed("x")` has no competing overload because `fixed` and `vararg` are separate method names. The method `fixed(String)` is fixed-arity, while `vararg(String...)` is variable-arity. The comments should not imply that both names constitute a call set.

For overload sets, fixed arity wins:

```java
// Add this pair to a separate complete class:
static void choose(String value) {}
static void choose(String... values) {}
choose("x"); // fixed String
```

Do not use this pair with `mixed`; it is shown as a separate rule.

### 7.4 Ambiguous compile-time examples

These snippets compile only where noted:

```java
// Ambiguous: compile error
static void x(String value) {}
static void x(Integer value) {}
// x(null); // compile error

// Fixed and varargs in separate overload sets: first is more specific
static void y(String value) {}
static void y(Object... values) {}
// y("x") chooses y(String)
// y(new Object[] {"x"}) may choose y(Object...)
```

`y("x")` fixed String is applicable and variable arity `Object...` is also applicable; fixed phase/arity wins.

## 8. API and engineering design

### 8.1 Numeric overloads

Avoid overload families that only differ by wrapper versus primitive unless users have a clear need:

```java
void save(int id)
void save(Integer id)
```

The overload set creates accidental boxing vs primitive behavior and an API-level `null` split.

Prefer one reference-free primitive contract or a documented wrapper API:

```java
final class Orders {
    static void saveById(long id) {}
    static void saveMissingId() {}
}
```

If `null` is meaningful, represent it as an explicit domain object or overload name: `saveRequired`, `cancel`, `saveOptional`.

### 8.2 `null` overloads

Names and overloads should reveal the domain:

```java
void redirectTo(String url)
void redirectTo(URI uri)
```

Calling `redirectTo(null)` is ambiguous; overload names can prevent it:

```java
void redirectToUrl(String url)
void redirectToUri(URI uri)
```

Do not rely on casting `null` as a regular API solution. A cast is a signal of ambiguity in the API design.

### 8.3 Varargs public APIs

Variable arity is convenient, but it can form arrays in every call and it exposes `null` ambiguity. It can also accept an array directly. For fixed counts or contract boundaries, use overloads or immutable `List<T>`.

Never mix `T...` with another overload that accepts `T[]` for the same base name solely for convenience: calls can become ambiguous.

Varargs are not automatically expensive for each call. A compiler/JVM can stack or heap create an array depending on invocation shape and implementation, but the source semantics require zero or more arguments represented as an array. Do not claim a guaranteed allocation count.

### 8.4 Override contracts

An override must preserve preconditions and postconditions. Java permits a structurally valid override that breaks LSP. Examples:
- a `payment` override rejects valid inputs accepted by a supertype;
- an `iterator` override omits removals promised by interface contract;
- a `copy()` override returns a new object but mutates receiver state unexpectedly;
- an override changes thread safety or duplicate behavior.

Use `@Override`, tests, and contract comments. Avoid calling overridable methods from constructors and from `clone`/deserialization paths.

### 8.5 Performance and observability

| Concern | Guidance |
|---|---|
| Overload resolution | Compile-time cost, no runtime search for overload choice |
| Virtual dispatch | Runtime receiver lookup; JIT can optimize stable call sites |
| Interface dispatch | Can require interface-specific lookup, but JITs use caches and type guards |
| Bridge methods | Extra class member/dispatch adapter; source behavior is unchanged |
| Varargs | Array creation is implementation-dependent; avoid hot, one-item loops if profiling shows cost |
| Reflection | Synthetic bridges are visible; filter `isSynthetic()` when introspecting source methods |

Do not use micro-benchmarks from one JVM to claim universal performance. Observe in production-like workloads and report JDK/vendor/flags.

## 9. Output and code-analysis patterns

Use this sequence for every exact-output question:

1. Mark the receiver static type.
2. Mark argument static types.
3. Resolve overload by compile-time phases.
4. Mark the receiver runtime type.
5. Dispatch instance implementation.
6. Include boxing/unboxing and field differences.

### 9.1 Exact-output question 1

```java
class A {
    void f(Object value) { System.out.println("A:Object"); }
}
class B extends A {
    @Override void f(Object value) { System.out.println("B:Object"); }
    void f(String value) { System.out.println("B:String"); }
}
class Q1 {
    public static void main(String[] args) {
        A a = new B();
        a.f("hello");
        B b = new B();
        b.f("hello");
    }
}
```

Expected:

```text
B:Object
B:String
```

The call on `A` binds `A.f(Object)`, then dispatches to `B.f(Object)`. The call on `B` binds the most-specific overload `B.f(String)`, with no override of that overload (it is a new overload), so `B.String` prints.

### 9.2 Exact-output question 2

```java
class Base {
    String label = "base";
    void show() { System.out.println(label); }
}
class Child extends Base {
    String label = "child";
}
class Q2 {
    public static void main(String[] args) {
        Base base = new Child();
        System.out.println(base.label);
        base.show();
    }
}
```

Expected:

```text
base
base
```

Both accesses use a field in `Base`. `base.show()` is virtual dispatch to `Base.show()` because `Child` does not override it, and `Base.show()` reads `Base.label`.

### 9.3 Exact-output question 3

```java
class P3 {
    static void f(Object value) { System.out.println("Object"); }
    static void f(String value) { System.out.println("String"); }
}
class Q3 {
    public static void main(String[] args) {
        Object o = "x";
        P3.f(o);
        P3.f((String) o);
        P3.f(null);
    }
}
```

Expected:

```text
Object
String
String
```

For `o`, static type `Object` selects `Object`. The cast gives static type `String`, selects `String`. `null` selects the more-specific `String` rather than `Object`.

### 9.4 Exact-output question 4

```java
class P4 {
    static void f(int value) { System.out.println("int"); }
    static void f(Integer value) { System.out.println("Integer"); }
    static void f(long value) { System.out.println("long"); }
}
class Q4 {
    public static void main(String[] args) {
        P4.f(1);
        P4.f(Integer.valueOf(1));
        P4.f((byte) 1);
    }
}
```

Expected:

```text
int
Integer
int
```

The strict phase for `1` sees `int` exactly. `Integer` has exact identity and selects `Integer`. `(byte)1` widens to `int` and the exact `int` overload is preferred.

### 9.5 Exact-output question 5

```java
class Q5Parent {
    Number make() { return Integer.valueOf(1); }
}
class Q5Child extends Q5Parent {
    @Override
    Integer make() { return Integer.valueOf(2); }
}
class Q5 {
    public static void main(String[] args) {
        Q5Parent p = new Q5Child();
        System.out.println(p.make());
        System.out.println(p.make() instanceof Integer);
    }
}
```

Expected:

```text
2
true
```

The call signature is `Q5Parent.make(): Number`, but virtual dispatch executes `Q5Child.make(): Integer`, which is source covariance. The runtime value remains an `Integer`.

## 10. Interview questions and answers

### Foundation

**Q1. What is the difference between overload and override?**  
**Answer:** Overload resolution chooses a parameter signature at compile time based on static types. Override resolution occurs for an instance method and chooses an implementation at runtime based on the receiver runtime class. `@Override` only verifies source overriding; it does not add dynamic dispatch.

**Q2. Why does overload resolution use argument static types?**  
**Answer:** Java compiler bytecode and overload signatures are fixed at compile time. It cannot change one call site’s bound signature after the runtime argument class is known. The object may have a different runtime type, but overload resolution is already complete.

**Q3. Is return type part of an overloaded method signature?**  
**Answer:** No. Java method signatures in source are name plus parameter types. Two methods with identical parameters and different returns are duplicate declarations, except covariant overriding is a subtype relation in a subclass.

**Q4. What happens when `null` is passed to `f(Object)` and `f(String)`?**  
**Answer:** `String` is more specific than `Object`, so `f(String)` is selected. It does not execute with a `String` object at runtime: `null` is the argument.

**Q5. Can fields be overridden?**  
**Answer:** No. A field with the same name in a subclass hides the superclass field. Selection is based on the compile-time expression type. Methods are polymorphic; fields are not.

**Q6. What is static hiding?**  
**Answer:** A subclass static method with the same signature redeclared as static hides the inherited static method. Calls bind by the receiver static type and do not dynamically dispatch. Prefer a different name or instance method if polymorphism is intended.

**Q7. Can a `private` subclass method override a superclass private method?**  
**Answer:** No. Private superclass methods are not inherited and therefore are not overridden. Same-source-signature declarations are separate methods. `@Override` should fail.

**Q8. What does a covariant return allow?**  
**Answer:** A subclass instance method override may declare a reference return type that is a subtype of the superclass return type. Primitive and `void` types remain exact, with ordinary override rules.

### Intermediate

**Q9. What are Java overload resolution phases?**  
**Answer:** Phase 1 tries strict invocation with identity and widening; phase 2 allows loose invocation, adding boxing/unboxing; phase 3 allows variable arity. Strict matching takes precedence over loose matching. The JLS includes method applicability and most-specific detail beyond this summary.

**Q10. Why does `m(1)` select `m(int)` over `m(Integer)`?**  
**Answer:** `int` to `int` is identity, while `int` to `Integer` requires boxing. Phase 1 finds `m(int)` and phase 2 is unnecessary.

**Q11. Why does `m(1)` select `m(long)` over `m(Integer)` if only those two exist?**  
**Answer:** Strict invocation can widen `int` to `long`, while `Integer` requires boxing and is considered only in loose invocation. Strict phase succeeds, so `m(long)` wins.

**Q12. How does fixed-arity selection interact with variable arity?**  
**Answer:** Fixed arity is considered before variable arity. An applicable fixed overload wins over a variable-arity overload for a call, if there is no ambiguity in more-specific selection.

**Q13. What happens for `m(String)` and `m(Integer)` when called with `null`?**  
**Answer:** The literal is applicable to both reference overloads, but neither `String` nor `Integer` is more specific than the other. The call is ambiguous.

**Q14. What checked exception can an override throw?**  
**Answer:** No broader checked exception set than the supertype. It may throw the same or subtype, or omit checked exceptions. It may throw arbitrary unchecked exceptions.

**Q15. How do variable-arity parameters appear in bytecode/class metadata?**  
**Answer:** Conceptually the parameter is an array type. Source calls with separate arguments are expanded into an array, subject to compiler/JVM behavior. Passing an array directly avoids expansion.

**Q16. What is a bridge method and when is one needed?**  
**Answer:** A bridge method is a compiler-generated synthetic method adapting a generic erasure or covariant return signature to a supertype signature. It lets polymorphic calls dispatch after type erasure. The synthetic method is not intended as source overload API.

### Advanced

**Q17. Explain overload resolution for lambda arguments.**  
**Answer:** A lambda can be a poly expression and is influenced by target-type applicability. The compiler considers overload parameters and lambda shape; invocation phases and ambiguity rules still apply. Lambdas with incompatible target shapes or no unique target type can make calls ambiguous.

**Q18. What is an exact output rule for a superclass static type and subclass receiver?**  
**Answer:** Argument and receiver overloads use static type; runtime instance method dispatch uses receiver runtime class. A call through `Base` for `method(Derived)` still binds `method(Derived)` only if overload resolution sees `Derived` static type. Passing it as `Base` binds `method(Base)`.

**Q19. What does `invokevirtual` guarantee at the language level?**  
**Answer:** `invokevirtual` encodes ordinary virtual instance invocation for Java class methods. Resolution finds the matching override for the runtime receiver and executes it. The JLS/JVMS guarantee semantics, not specific cache/table implementation.

**Q20. What is the difference between `invokeinterface` and `invokevirtual`?**  
**Answer:** `invokeinterface` resolves an interface target and implementation for the runtime receiver; `invokevirtual` resolves a class or class-inherited target. Both are virtual instance dispatch. Private/default/interface behavior is resolved according to JLS/JVMS specific rules.

**Q21. Why can a generic `@Override` declaration require a bridge method?**  
**Answer:** Generic superclass code has erased signatures in class files. A subclass source override parameter may be more specific, for example `String` where erased superclass declares `Object`. The bridge preserves a `consume(Object)` entry point that delegates to `consume(String)`.

**Q22. Can reflection reveal bridge and synthetic methods?**  
**Answer:** Yes. `Method.isBridge()` or `Modifier`/`isSynthetic()` can identify generated adapters in some reflection views. Such details belong to Java compiler/runtime reflection; source code should not overload against bridges as public API.

**Q23. What happens if a subclass changes an instance method into `static`?**  
**Answer:** It does not override and usually is an incompatible declaration compile-time error. A static method cannot hide an instance method with the same signature in an inheritance relationship.

**Q24. Can constructor calls use polymorphic dispatch?**  
**Answer:** Constructors are not polymorphic overrides. An object constructor chain invokes constructors directly. Calling overridable methods during construction is dangerous because virtual dispatch can execute subclass code before subclass initialization is complete.

### Scenario-based

**Q25. A library overload is `process(Object)` and `process(String)`. A caller stores a `String` in `Object` and sees `process(Object)`. What should you explain?**  
**Answer:** The overload is selected by compile-time static type. Change the API call or variable type and the overload will change. If runtime class-specific behavior is intended, use one method and `instanceof`/polymorphic dispatch or a domain method; do not use overload resolution to implement an object-type switch.

**Q26. A team has `charge(int)` and `charge(Integer)` and `charge(null)` gets surprising behavior. How do you fix it?**  
**Answer:** Remove `Integer` where `null` is invalid or meaningful. Use a single primitive contract plus a separate explicit nullable/optional API. Rename methods if they represent separate domain operations. Casts should be a last resort and not public API convention.

**Q27. A method overrides `read()` and is asked to add `SQLException`, but the superclass only declares `IOException`. What code rule applies?**  
**Answer:** The checked exception set is not broader in the override. `SQLException` is not a subtype of `IOException`, so the declaration is illegal. Convert to a declared subtype or an unchecked domain exception with conversion policy. Callers compile against the static supertype declaration.

**Q28. A subclass wants to reuse a private implementation helper with the same signature as a superclass private method. What is the result?**  
**Answer:** It is a separate declaration, not override. `@Override` fails. Give it a distinct name or expose a protected/package contract for deliberate polymorphic behavior. Do not assume private inheritance.

**Q29. A framework sees extra methods in reflection for an overridden generic getter. Should source code treat them as overloads?**  
**Answer:** Likely bridge methods. Filter synthetic/bridge methods for source-level API reflection or process them as adapters. Their presence is compiler/erasure implementation. Framework code should dispatch by return/parameter erasure and annotations safely.

### Code-analysis

**Q30.**

```java
class C30 {
    void f(double value) { System.out.println("double"); }
    void f(Integer value) { System.out.println("Integer"); }
}
class Main30 {
    public static void main(String[] args) {
        new C30().f(1);
    }
}
```

**Answer:** Which overload wins? `int` can widen to `double` in strict invocation and box to `Integer` only in loose invocation. Strict phase is successful, so it prints `double`.

**Q31.**

```java
class C31 {
    void f(Object value) { System.out.println("Object"); }
    void f(String value) { System.out.println("String"); }
}
class Main31 {
    public static void main(String[] args) {
        Object value = new String("x");
        new C31().f(value);
    }
}
```

**Answer:** `f(Object)` prints `Object`. The actual object is a `String`, but overload resolution sees `Object`; runtime dispatch on argument types is not used.

**Q32.**

```java
class C32 {
    static void f(String value) { System.out.println("String"); }
    static void f(Object value) { System.out.println("Object"); }
}
class D32 extends C32 {
    static void f(Integer value) { System.out.println("Integer"); }
}
class Main32 {
    public static void main(String[] args) {
        C32 c = new D32();
        c.f("x");
    }
}
```

**Answer:** Prints `String`. Static calls are selected by compile-time receiver type `C32`, and `String` is more specific than `Object`; `D32.f(Integer)` is not in the type-visible static overload set.

**Q33.**

```java
class C33 {
    void f(int value) { System.out.println("int"); }
    void f(long value) { System.out.println("long"); }
}
class Main33 {
    public static void main(String[] args) {
        new C33().f((short) 3);
    }
}
```

**Answer:** Prints `int`. `short` widens to `int`, and `int` is more specific than `long`.

**Q34.**

```java
class P34 {
    void f() { System.out.println("P"); }
}
class D34 extends P34 {
    @Override
    void f() { System.out.println("D"); }
}
class Main34 {
    public static void main(String[] args) {
        P34 p = new D34();
        p.f();
    }
}
```

**Answer:** Prints `D`. The overload is fixed by the static signature `P34.f()`, while runtime dispatch invokes `D34.f()` for the `D34` receiver.

## 11. Comparison table

| Mechanism | Selected at | Arguments matter? | Receiver runtime class matters? | Main rule |
|---|---|---|---|---|
| Overload | Compile time | Yes, by static type | No | Strict, loose, varargs; most-specific |
| Override | Runtime dispatch | No for overload selection | Yes | Same signature, covariant return, exception/visibility rules |
| Static hiding | Compile time | Static call type | No | Redeclared static member selected by static owner/type |
| Field hiding | Compile time | No | No | Compile-time expression type chooses field |
| Constructor chaining | Construction time | Constructor static signature | No polymorphic override | `this(...)`/`super(...)` named invocation |

## 12. Common mistakes and misconceptions

1. “Overloads are chosen by runtime type.” False; overloads use static types.
2. “The JVM dispatches overload calls.” False; overload choice is compiled. The JVM dispatches the implementation of the chosen signature.
3. “Primitive narrowing happens before boxing.” False in standard overload phases: strict widening primitive and loose boxing occur in separate precedence phases.
4. “Any `String` or `Integer` overload makes `null` compile.” `null` can only compile unambiguously when one applicable type is most specific; unrelated types are ambiguous.
5. “A method with wider checked exceptions can override because the superclass is broad.” No; it cannot add broader checked exceptions.
6. “A private method is overridden.” No; private methods are not inherited and ordinary subclass declarations are separate.
7. “Fields follow polymorphism.” No; fields are hidden and chosen statically.
8. “The JVM must maintain a literal Java vtable.” No; this is implementation detail. JVM semantics, not layout, are guaranteed.
9. “Covariant return changes parameter/exception rules.” It only addresses return type.
10. “Varargs always allocate an array.” Source semantics require array representation inside the method, but call-site allocation may be optimized by implementations.

## 13. Follow-up questions

| Main question | Likely follow-up | What interviewer is testing |
|---|---|---|
| Difference overload/override | What static/runtime types control it? | Two-stage binding |
| Resolution phases | Why primitive beats boxing? | JLS applicability |
| `null` ambiguity | Which overload is chosen? | Most-specific and unrelated types |
| Covariant return | Why can `Integer` replace `Number`? | Substitutable return |
| Exception restrictions | Which checked exception is checked? | Static supertype and override set |
| Static hiding | How can field and method static selection differ? | Compile-time binding |
| Bridge methods | Which synthetic signature is in bytecode? | Erasure and polymorphism |
| Bytecode | Is `invokevirtual` an implementation table? | JLS/JVMS separation |
| Constructor dispatch | Why call overridable methods carefully? | Initialization safety |
| Varargs | Fixed versus variable arity? | Phase 3 and API design |

## 14. Interview-ready explanation

### 30-second answer

Java has two distinct selections. Overloading chooses a method signature at compile time from the static receiver and argument types. Java first considers strict widening, then boxing/unboxing, then variable arity and most-specific applicability. Overriding then chooses the instance implementation at runtime from the receiver object's class. Fields are hidden, static methods are hidden, and private/final methods are not ordinary virtual overrides.

### 2-minute answer

Start with a call. The compiler finds accessible overloaded members and determines applicability. It prefers strict identity/widening over loose boxing/unboxing and then variable arity. It chooses the most-specific applicable signature, but unrelated reference types and null can be ambiguous. The compiler fixes the invocation signature and emits a bytecode call kind.

At runtime, an ordinary instance call uses the runtime receiver class. The JVM searches for the matching implementation and invokes the first override along the class hierarchy. `super` calls and constructor/private calls use specific targets; static calls do not virtual dispatch. Fields and static methods are statically selected/hide, not polymorphically overridden.

Override declarations preserve name and parameters, allow a covariant reference return, cannot weaken visibility or broaden checked exceptions, and cannot override private/final/static declarations. Generic erased types may produce bridge methods. JLS guarantees these semantics; JIT tables/caches are implementation-specific.

### Deep-dive answer

The compiler is performing type-directed method invocation:

1. determine implicit/explicit receiver;
2. collect accessible methods;
3. test fixed and variable-arity applicability;
4. apply strict, loose, then variable-arity phases;
5. select a most-specific method;
6. verify accessibility, ambiguity, and thrown/returned types;
7. emit a symbolic call with resolved class/member metadata.

For ordinary instance methods, the call site remains virtual. `invokevirtual` or `invokeinterface` performs runtime target resolution using the receiver, plus class/interface hierarchy rules. `invokespecial` targets constructors, private calls, and specific superclass calls. `invokestatic` and static references do not dispatch by runtime class.

Generic erasure and covariant returns may require bridge methods that bridge erased/supertype signatures. Reflection should treat them as compiler-synthesized. JVM implementations can cache these results or inline monomorphic call sites, but this is vendor/JIT behavior.

Senior API design avoids accidental overload sets. Primitive/wrapper pairs, `null` variants, and fixed/varargs combinations become ambiguous as their callers evolve. Use one domain type or intentionally named methods. Override behavior must preserve the supertype contract; Java checks structural rules, not behavioral LSP.

## 15. Quick revision

- Overload: compile-time signature, static types, strict → loose → varargs.
- Widen primitive before boxing if strict phase succeeds.
- `null`: `String` beats `Object`; unrelated types are ambiguous.
- Fixed arity beats variable arity.
- Override: runtime receiver, same parameters, covariant return, visibility/exception rules.
- Private/final/static/constructor: no ordinary override.
- Fields: hidden by static type, not polymorphic.
- `@Override` is compile-time verification.
- Bridge methods support erasure/covariant returns.
- `invokevirtual`/`invokeinterface`: virtual; `invokespecial`: specific; `invokestatic`: static.
- JIT dispatch internals are implementation-specific.

## 16. Practice tasks

- [ ] Explain in 30 seconds why overload choice does not use argument runtime type.
- [ ] Write complete examples for widening, boxing, unboxing, and variable arity; compile on Java 21 and record exact output.
- [ ] Produce two ambiguous `null` overload sets and explain why one resolves.
- [ ] Design an API that avoids primitive/wrapper overloads and add explicit domain names.
- [ ] Add a bridge-return example and inspect `getDeclaredMethods()`, filtering synthetic methods.
- [ ] Trace `P p = new D(); p.f("x")` through overload and override stages.
- [ ] Refactor a field-hiding hierarchy into polymorphic methods.
- [ ] Demonstrate a legal and an illegal checked-exception override.
- [ ] Explain `super.f()` versus `f()` using runtime dispatch.
- [ ] Review a public varargs API for array, `null`, and `T[]` ambiguity.

## 17. References

| Source | What it verifies | Version / date checked |
|---|---|---|
| [JLS Chapter 15.12 — Method Invocation Expressions](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html#jls-15.12) | Search, applicability, strict/loose/variable-arity phases, and most-specific rules | Java 21; checked 2026-11-29 |
| [JLS Chapter 8.4 — Method Declarations](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html#jls-8.4) | Signatures, overriding, hiding, return, throws, and receiver rules | Java 21; checked 2026-11-29 |
| [JLS Chapter 9.4 — Interface Method Declarations](https://docs.oracle.com/javase/specs/jls/se21/html/jls-9.html#jls-9.4) | Interface inheritance, default methods, and override interactions | Java 21; checked 2026-11-29 |
| [JVMS Chapter 6.5 — Method Invocation Instructions](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-6.html#jvms-6.5) | `invokestatic`, `invokespecial`, `invokevirtual`, `invokeinterface`, resolution concepts | Java 21; checked 2026-11-29 |
| [JLS Chapter 5 — Conversions and Contexts](https://docs.oracle.com/javase/specs/jls/se21/html/jls-5.html) | Identity, primitive widening, reference widening, boxing, and unboxing | Java 21; checked 2026-11-29 |
| [JLS Chapter 15.12.2.5 — Most Specific Method](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html#jls-15.12.2.5) | Formal most-specific algorithm | Java 21; checked 2026-11-29 |
| [Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/) | Reflection, `Method`, `isBridge()`, `isSynthetic()`, and Java APIs used in examples | Java 21; checked 2026-11-29 |
| [The Java Tutorials — Overriding and Hiding Methods](https://docs.oracle.com/javase/tutorial/java/IandI/override.html) | Educational overview of override/hiding concepts | Java 21 baseline; checked 2026-11-29 |

No external benchmark or vendor-specific performance claim is made in this chapter.
