---
topic_id: "JF-005"
title: "Java is pass-by-value"
part: "01-java-fundamentals"
status: "Complete"
priority: "P0"
java_baseline: "Java 21"
last_reviewed: "2026-11-29"
tags:
  - java
  - interview-preparation
  - pass-by-value
  - method-invocation
---

# Java is pass-by-value

> **Audience:** Java developer with 7–8 years of experience
> **Level:** Foundation → Internals → Senior engineering
> **Baseline:** Java 21 unless stated otherwise.

> **Topic ID:** JF-005
> **Status:** Complete
> **Priority:** P0

## 1. Learning objectives

After studying this topic, you should be able to:
- Explain what Java copies during method invocation.
- Distinguish reassignment of a parameter from mutation of the object it refers to.
- Predict output for primitive, array, record, and object arguments.
- Explain the correct return-or-mutable-object strategy for data that must leave a method.
- Avoid claiming that Java passes objects “by reference.”

## 2. What and why

### 2.1 Definition

Java uses **pass-by-value**: when a method is invoked, the value of each argument expression is copied into a new formal parameter. For a primitive argument, that value is a primitive. For a reference argument, that value is an object reference: a handle used to find an object. The formal parameter and caller variable are separate variables, even when they initially contain the same reference.

This means Java never copies the object itself as part of an ordinary method invocation.

### 2.2 Problem it solves

The distinction prevents an implementation detail or a confusing interview analogy from leading to incorrect assumptions. It establishes exactly what a method may change:

| Argument kind | The method can... | The method cannot... |
|---|---|---|
| Primitive | Change its local parameter | Change the caller's primitive variable |
| Array or mutable object | Change the referenced object's state | Change the caller variable to refer to a different object |
| Immutable object | Operate on the reference/value locally | Mutate the original object |

The caller must observe a new value through a return value or by mutating a shared object intentionally.

### 2.3 When to use it

Explicitly model pass-by-value when choosing a method contract:
- Return a replacement object for value transformations.
- Mutate a parameter only when the method's API clearly means to perform an in-place operation.
- Copy or defensive-copy data at trust boundaries; pass-by-value is not a deep-copy mechanism.

### 2.4 When not to use it

Do not rely on parameter reassignment as a way to return a result. A method such as `replace(Box box)` can change `box.value`, but it cannot make the caller's variable point to a newly constructed `Box`.

## 3. Core concepts and terminology

| Term | Explanation |
|---|---|
| Argument | Expression evaluated by the caller before invocation |
| Formal parameter | New local variable in the invoked method |
| Reference value | A value that can identify an object; it is not the object |
| Aliasing | Two variables that contain references to the same object |
| Pass-by-reference | A model in which the caller and callee refer to the same variable; Java does not use this model |
| Defensive copy | An independent copy protecting encapsulated state |

## 4. Internal working

### 4.1 Step-by-step invocation

1. Evaluate each argument expression in the caller.
2. Copy each resulting primitive or reference value into the corresponding formal parameter.
3. Execute the method body using that parameter.
4. Return a value, if declared, or return `void`.
5. Discard the stack frame and formal parameter variables when the invocation ends.

```mermaid
flowchart LR
    C[Caller variable] -->|copy reference value| P[Method formal parameter]
    C --> O[(Shared object)]
    P --> O
```

### 4.2 Specification versus implementation

The Java Language Specification describes invocation and assignment semantics. JVM implementation details are not needed to reason at this level. The heap reference itself may be represented differently on different JDK implementations, but Java code observes only reference identity and object state.

### 4.3 `null` and identity

Passing `null` copies the null reference value. The callee must either handle it or risk a `NullPointerException`. `==` between reference variables compares the reference values (object identity for normal objects); see [JF-006: Equality](06-equality.md).

### 4.4 No implicit deep copy

Passing an array or mutable collection only copies a reference to that data structure. The method receives aliasing rights unless the API makes a copy explicitly. A constructor or method can prevent alias exposure by copying, but ordinary pass-by-value does not do so.

## 5. Code examples

### 5.1 Minimal example

```java
public final class PassByValueDemo {
    static final class IntBox {
        int value;

        IntBox(int value) {
            this.value = value;
        }
    }

    static void changePrimitive(int value) {
        value = 99;
    }

    static void mutateObject(IntBox box) {
        box.value = 42;
    }

    static void reassignObject(IntBox box) {
        box = new IntBox(100);
    }

    public static void main(String[] args) {
        int primitive = 5;
        changePrimitive(primitive);
        System.out.println("primitive: " + primitive);

        IntBox box = new IntBox(5);
        mutateObject(box);
        System.out.println("mutated: " + box.value);

        reassignObject(box);
        System.out.println("reassigned parameter in caller: " + box.value);
    }
}
```

**Expected output:**

```text
primitive: 5
mutated: 42
reassigned parameter in caller: 42
```

`changePrimitive` changes only its local parameter. `mutateObject` follows the copied reference and changes the shared object. `reassignObject` gives only its local parameter a new reference.

### 5.2 Practical application: mutate or return

```java
import java.util.Objects;

public final class InvoiceAdjustment {
    private static final class Money {
        private final long cents;

        Money(long cents) {
            this.cents = cents;
        }

        long cents() {
            return cents;
        }
    }

    // Functional style: caller explicitly replaces the old value.
    static Money applyTax(Money original, long taxCents) {
        Objects.requireNonNull(original);
        return new Money(original.cents() + taxCents);
    }

    // In-place style: only use when that is a documented API behavior.
    static void addTaxToMutableHolder(long[] invoiceCents, long taxCents) {
        invoiceCents[0] = Math.addExact(invoiceCents[0], taxCents);
    }

    public static void main(String[] args) {
        Money invoice = new Money(10_000);
        Money withTax = applyTax(invoice, 1_800);
        System.out.println("returned cents: " + withTax.cents());
        System.out.println("original cents: " + invoice.cents());

        long[] mutableInvoice = {10_000};
        addTaxToMutableHolder(mutableInvoice, 1_800);
        System.out.println("array cents: " + mutableInvoice[0]);
    }
}
```

**Expected output:**

```text
returned cents: 11800
original cents: 10000
array cents: 11800
```

The first method uses pass-by-value plus a return value to avoid aliasing. The second intentionally shares a mutable array.

### 5.3 Edge cases

- An array parameter can modify element state, because the method and caller share the array reference.
- Reassigning the array parameter does not replace the caller's array variable.
- A `String`, `Integer`, record, or `LocalDate` is value-like from the API perspective; for example, `String` is immutable.
- Passing a mutable object to an untrusted library exposes state. Defensive copying is separate from pass-by-value.

## 6. Performance and complexity

| Operation / scenario | Time complexity | Space complexity | Notes |
|---|---:|---:|---|
| Copy primitive argument | O(1) | O(1) stack slot | Argument size is fixed |
| Copy reference argument | O(1) | O(1) stack slot | Object itself is not copied |
| Defensive copy of array | O(n) | O(n) | Required only by API contract |
| Deep copy object graph | O(n) or more | O(n) or more | Depends on graph shape and sharing |

## 7. Alternatives and comparisons

| Aspect | Pass-by-value in Java | Pass-by-reference (conceptual) | Return a new value |
|---|---|---|---|
| Primitive | Caller variable unchanged unless returned | Could change caller variable | Caller assigns result |
| Object state | Shared object may be mutated | Shared variable/object model | Replacement can preserve immutability |
| Parameter reassignment | Local only | May rebind caller variable | Local and explicit |
| Typical Java use | Standard | Not a Java language model | Preferred for immutable transformations |

## 8. Senior engineering considerations

- **Performance and scalability:** Do not assume copying references is cheap for all call contracts. Sharing mutable state or deep-copying large graphs can dominate latency and memory.
- **Concurrency and thread safety:** A shared mutable object passed across threads can become a data race. Publish immutable values or synchronize ownership.
- **Failure modes:** Methods that mutate input can fail partly, after making external state visible. Prefer atomic, return-based transformations where practical.
- **Observability and troubleshooting:** In tests, distinguish “parameter rebinding” from “state mutation.” Log or assert the ownership contract explicitly.
- **Security:** Passing mutable objects across an authorization or trust boundary can permit callers or libraries to alter credentials or configuration.
- **Maintainability and trade-offs:** Prefer clear in-place vs. replacement contracts, Javadoc or type-level immutability, and no hidden mutations.

## 9. Common mistakes and misconceptions

1. “Java passes objects by reference” is incorrect; Java passes **reference values** by value.
2. “Reassigning a parameter should update the caller's variable” confuses Java with pass-by-reference.
3. “Passing an object copies it” is false; pass-by-value does not imply a deep copy.
4. “Mutating an input is harmless” can break encapsulation and transaction-like consistency.

## 10. Interview questions and answers

### Foundation
**Q1. What does pass-by-value mean in Java?**
**Answer:** Java copies the value of each argument into a formal parameter. Primitive arguments carry primitive values. Reference arguments carry reference values. The formal parameter is a separate variable, while a reference may point to the same object as the caller variable.

### Intermediate
**Q2. Why does reassignment inside a method not change the caller's object variable?**
**Answer:** Reassignment changes only the formal parameter's stored reference. The caller variable has a separate stack slot and still stores the original reference value. The caller must reassign from a return value or mutate the shared object.

### Advanced / internal working
**Q3. How should you distinguish pass-by-value from pass-by-reference in an explanation?**
**Answer:** The key test is rebinding: in Java, a method can mutate an object reached through a copied reference but cannot rebind the caller variable. In a true pass-by-reference model, rebinding the parameter could rebind the caller variable. The JVM and heap implementation do not change this language-level guarantee.

### Scenario-based
**Q4. A method receives a list and should return a result but also adds items to that list. What risks does this create?**
**Answer:** Because the list is shared, the method has an aliasing side effect. A caller may be surprised, concurrent consumers may see partial updates, and callers can alter the list later unless copied. The API should clearly document mutation or return an immutable result and avoid mutating inputs.

**Follow-up:** Which fix would you choose?
**Answer:** If immutability is possible, copy or construct a replacement list and return it. For a large performance-sensitive input, an in-place contract may be valid if ownership is explicitly transferred or documented, but mutation should be synchronized or confined to a single owner.

### Scenario-based
**Q5. Can an immutable object demonstrate pass-by-value more clearly?**
**Answer:** Yes. A `String` or record component can be passed, but rebinding the parameter has no effect on the caller and the object cannot be changed. The returned or reassigned variable is a separate result.

**Follow-up:** Does immutability make deep copying unnecessary?
**Answer:** No. An immutable container can still own mutable components unless it copies and wraps them. API guarantees depend on the whole object graph.

### Foundation
**Q6. Is passing an array a deep copy?**
**Answer:** No. Passing an array copies only its reference. Element changes are visible to the caller. For an independent copy, use `Arrays.copyOf`, `clone` for appropriate arrays, or another documented copy API.

## 11. Follow-up questions

| Main question | Likely follow-up | What interviewer is testing |
|---|---|---|
| Does Java pass objects by reference? | Can you show a parameter reassignment example? | Precise terminology and local rebinding |
| Can a method mutate an argument? | How does aliasing affect callers? | Object ownership and side effects |
| Is a reference value the object? | What does `==` compare? | Identity versus state |
| How would you return multiple values? | Would you use a record or in-place holder? | API design and immutability |

## 12. Interview-ready explanation

### 30-second answer

Java is pass-by-value. For primitives, the value is copied. For objects, the reference value is copied, not the object. That lets a method mutate the shared object but prevents it from rebinding the caller's variable.

### 2-minute answer

At invocation, Java evaluates arguments and copies primitive or reference values into formal parameters. The caller and callee therefore have separate variables. If both variables hold the same reference, mutation through the callee affects the shared object. Reassignment of the formal parameter only changes that parameter. No deep copy occurs. For immutable or replacement-oriented APIs, construct and return a new value. For explicitly mutable APIs, document and control aliasing, copying, and thread ownership.

### Deep-dive answer

Focus on the variable model: primitives contain values, while reference variables contain reference values that identify heap objects. Invocation copies those values into method stack frames. This is distinct from pass-by-reference, where parameter rebinding could affect a caller variable. Aliasing still permits state mutation. Contracts must define ownership: either a method mutates shared state, creates a defensive copy, or returns a replacement. The JVM representation does not change these Java language guarantees. Senior API design considers partial failure, concurrency, defensive copying, and surprising side effects.

## 13. Quick revision

- Java passes a primitive value or a reference value, never a copy of the object.
- Parameter reassignment changes only the parameter.
- Shared mutable objects permit visible state changes.
- Pass-by-value does not imply defensive copying or deep copying.
- Prefer explicit return values for immutable transformations.

## 14. Practice tasks

- [ ] Run the minimal example with Java 21 and explain each line by variable.
- [ ] Modify `reassignObject` to return `IntBox` and update the caller.
- [ ] Write a test showing that `Arrays.sort` changes the caller's array.
- [ ] Implement a method that copies an input list and cannot expose a caller alias.
- [ ] Answer Q1–Q6 aloud without notes and include a follow-up answer.

## 15. References

| Source | What it verifies | Version / date checked |
|---|---|---|
| [JLS 8.4.1 Formal Parameters](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html#jls-8.4.1) | Formal parameters and invocation semantics | Java SE 21 — checked 2026-11-29 |
| [JLS 15.12.4.5 Create a Frame](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html#jls-15.12.4.5) | Argument values are used to create the invocation frame | Java SE 21 — checked 2026-11-29 |
| [JLS 4.12.2 Variables](https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html#jls-4.12.2) | Primitive and reference variable kinds | Java SE 21 — checked 2026-11-29 |

## 16. Verification

- The pass-by-value model follows the Java Language Specification's variable and method-invocation rules.
- The examples were not benchmarked: heap layout and reference representation vary by JVM.
- Defensive-copy and aliasing recommendations describe API ownership, not implementation-specific JVM internals.
- Verified for Java SE 21 assumptions on 2026-11-29.

## 17. Open questions / items to verify

- None. Invocation behavior in this chapter follows the Java SE 21 language specification.
