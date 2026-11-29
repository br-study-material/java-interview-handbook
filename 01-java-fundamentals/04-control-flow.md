---
topic_id: "JF-004"
title: "Operators, control flow and loops"
part: "01-java-fundamentals"
status: "Complete"
priority: "P1"
java_baseline: "Java 21"
last_reviewed: "2026-11-29"
tags:
  - java
  - operators
  - control-flow
  - loops
  - interview-preparation
---

# Operators, Control Flow and Loops

> **Audience:** Java developer with 7–8 years of experience
> **Level:** Foundation → Internals → Senior engineering
> **Baseline:** Java 21 unless stated otherwise.

## 1. Learning objectives

After studying this topic, you should be able to:

- Predict operator precedence, promotion, short-circuiting and assignment behavior.
- Choose between `if`, `switch`, ternary expressions and exception-based control.
- Use modern switch expressions and type patterns correctly in Java 21.
- Analyze loop termination, overflow and mutation hazards.
- Explain senior-level trade-offs in cyclomatic complexity and control-flow correctness.

## 2. What and why

### 2.1 Definition

Operators evaluate values or references. Control-flow statements decide which statements execute; loops repeat statements while a condition or iteration protocol holds. Java control-flow constructs do not replace domain invariants or validation.

### 2.2 Problem it solves

Control flow expresses branching, iteration and early exit. Switch expressions reduce duplicated assignment logic. Modern pattern matching lets code test a type and bind a safely narrowed variable in one guard.

### 2.3 When to use it

Use clear `if` chains for ordered decisions, switch expressions for finite mapped values, loops for mutable or streaming state, and enhanced loops or streams depending on the operation and readability.

### 2.4 When not to use it

Do not replace domain validation with deeply nested conditions. Do not use bitwise operators for boolean decisions unless deliberate. Do not use a stream for every loop merely as stylistic modernization.

## 3. Core concepts and terminology

| Term | Explanation |
|---|---|
| Precedence | Rules deciding which operators bind before others. |
| Associativity | Rules deciding operand order for equal-precedence operators. |
| Short-circuit | `&&` and `||` avoid evaluating the right operand where the result is already known. |
| Switch expression | Switch form that yields a value and normally requires exhaustive handling. |
| Pattern variable | Variable introduced after a successful type test and only in scopes where it is definitely matched. |
| Guarded case | Pattern case with an additional `when` condition; guarded pattern matching is not needed for every switch. |
| Label | Identifier used with `break` or `continue` to control an enclosing loop or block. |
| Definite assignment | Compiler rule ensuring a local variable has a value before use. |

## 4. Internal working

### 4.1 Operator groups

Common operators, roughly from highest to lower precedence:

1. Postfix `expr++`, `expr--`
2. Unary `++expr`, `-`, `!`, casts
3. Multiplicative `*`, `/`, `%`
4. Additive `+`, `-`, string concatenation
5. Shift `<<`, `>>`, `>>>`
6. Relational and `instanceof`
7. Equality `==`, `!=`
8. Bitwise `&`, `^`, `|`
9. Logical `&&`, `||`
10. Conditional `?:`
11. Assignment and compound assignment

Parentheses and descriptive intermediate variables are safer than relying on a complete precedence table. Compound assignment performs an implicit narrowing cast where applicable:

```java
byte b = 10;
b += 20; // equivalent to b = (byte)(b + 20)
```

### 4.2 Short-circuit behavior

```java
boolean left = false;
boolean right = true;
boolean result = left && nextCall(); // nextCall() is not invoked
```

`&&` and `||` evaluate left-to-right and short-circuit. `&` and `|` are not short-circuit for booleans or may use bitwise semantics for integral operands. Side effects on the right operand of `&&`/`||` are easy to miss and should be avoided.

### 4.3 Control flow semantics

- `if` decides between statement/expression blocks.
- `switch` selects a label or yields a value.
- `break` leaves a switch or loop.
- `continue` starts the next loop iteration.
- A labeled break/continue targets a named enclosing construct.
- `return` exits the current method.
- An exception exits normal control until caught or the method/thread terminates.

A Java switch expression must produce a value for every permitted case, or reject it with a compile-time exhaustiveness/integral-range rule. Throwing branches are valid where no value is returned.

### 4.4 Loop hazards

For indexed loops, verify:

- Initial value.
- Exclusive or inclusive terminal bound.
- Increment/decrement direction.
- Overflow of a counter near the boundary.
- Mutation of the collection or counter.

An enhanced `for` iterates by `Iterable` or array semantics. It hides the index and uses an `Iterator` for iterables, so mutating the collection can cause a fail-fast iterator error for implementations that detect structural modification.

## 5. Code examples

### 5.1 Minimal example

```java
public class ControlFlowExample {
    public static void main(String[] args) {
        int score = 82;

        String grade;
        if (score >= 90) {
            grade = "A";
        } else if (score >= 80) {
            grade = "B";
        } else if (score >= 70) {
            grade = "C";
        } else {
            grade = "F";
        }

        System.out.println("grade=" + grade);
    }
}
```

Expected output:

```text
grade=B
```

The branches are ordered, so the first matching range wins.

### 5.2 Switch expression

Java 21 switch expressions support enum constants and `String`; a default can provide exhaustiveness when required:

```java
public class SwitchExpression {
    enum Status {
        NEW, IN_PROGRESS, DONE, CANCELLED
    }

    static String description(Status status) {
        return switch (status) {
            case NEW -> "Waiting to start";
            case IN_PROGRESS -> "Work in progress";
            case DONE -> "Completed";
            case CANCELLED -> "Stopped";
        };
    }

    public static void main(String[] args) {
        System.out.println(description(Status.IN_PROGRESS));
    }
}
```

Expected output:

```text
Work in progress
```

For an enum switch with no future enum constants known at compile time, omitting `default` can force a compiler check against the switch's existing constants. The rules are different for switch expressions over `enum`, `String`, integers and pattern switches.

### 5.3 Pattern matching and guard

Java 21 supports pattern matching for `instanceof` and switch patterns. Domain applicability can vary with preview status and JDK evolution, but the following uses Java 21 final language features:

```java
sealed interface Result permits Success, Failure {}
record Success(String value) implements Result {}
record Failure(String message) implements Result {}

public class PatternFlow {
    static String render(Result result) {
        return switch (result) {
            case Success(var value) when !value.isBlank() -> "ok=" + value;
            case Success(var ignored) -> "ok=<blank>";
            case Failure(var message) -> "error=" + message;
        };
    }

    public static void main(String[] args) {
        System.out.println(render(new Success("  ")));
        System.out.println(render(new Failure("invalid input")));
    }
}
```

Expected output:

```text
ok=<blank>
error=invalid input
```

The switch is exhaustive because `Result` is sealed and permits exactly `Success` and `Failure`.

### 5.4 Loops and labeled break

```java
public class LoopSearch {
    static int find(int[][] matrix, int target) {
        search:
        for (int[] row : matrix) {
            for (int value : row) {
                if (value == target) {
                    break search;
                }
            }
        }

        for (int[] row : matrix) {
            for (int value : row) {
                if (value == target) {
                    return value;
                }
            }
        }
        return -1;
    }

    public static void main(String[] args) {
        int[][] values = {
            {1, 2, 3},
            {4, 5, 6}
        };
        System.out.println(find(values, 5));
    }
}
```

Expected output:

```text
5
```

The labeled break example demonstrates control but performs a second search after the fact. It would be clearer to return the target when found and `-1` after both loops. In production, avoid decorative labels and duplicate searches.

### 5.5 Edge cases

```java
public class EdgeCases {
    public static void main(String[] args) {
        int i = 0;
        int j = 0;

        boolean shortCircuit = false && (++i > 0);
        boolean notShortCircuit = false & (++j > 0);

        System.out.println(shortCircuit);
        System.out.println(notShortCircuit);
        System.out.println("i=" + i + ", j=" + j);
    }
}
```

Expected output:

```text
false
false
i=0, j=1
```

This proves evaluation behavior; a senior implementation should not rely on incidental side effects from boolean expressions.

## 6. Performance and complexity

| Operation / scenario | Time complexity | Space complexity | Notes |
|---|---:|---:|---|
| Indexed array scan | $O(n)$ | $O(1)$ | Increment and bounds dominate |
| Linear collection search | $O(n)$ | $O(1)$ | An iterator may add implementation overhead |
| Binary search over sorted values | $O(\log n)$ | $O(1)$ iterative | Preconditions such as sorting must hold |
| Nested loop over $n \times m$ matrix | $O(nm)$ | $O(1)$ | Break/continue can reduce practical work |
| Switch dispatch | $\Theta(1)$ to $O(k)$ or class implementation-dependent | $O(1)$ per call | Dense enums/ints may use tables; sparse strings hash/select |

Complexity results assume the loop body is constant time and the collection scan starts once. Switch implementation details vary with selector type and JVM bytecode.

## 7. Alternatives and comparisons

| Aspect | `if/else` | Switch expression | Loop |
|---|---|---|---|
| Decision shape | Arbitrary predicates and ranges | Finite constants/patterns | Repeated work |
| Readability | Ordered ranges | One result per match | Sequential state mutation |
| Extensibility | Easy but can become nested | Enum evolution can require updates | Natural for unknown-sized inputs |
| Return/yield | Statement form or ternary | Direct expression | `return` or accumulator |
| Main risk | Ordering and missing defaults | Incomplete/non-exhaustive cases | Infinite loop, mutation and bounds |

The ternary operator should remain short. Use it for a simple value choice, not nested conditional expressions.

## 8. Senior engineering considerations

- **Performance and scalability:** Keep loop bodies simple and bounds cheap; calculate collection size once when iteration semantics allow. Avoid allocation in million-item hot loops.
- **Concurrency and thread safety:** Do not mutate a collection during an enhanced iteration unless the collection contract permits it. Synchronize or copy shared state before iteration.
- **Failure modes:** Infinite loops, integer counter overflow, off-by-one boundaries and incomplete switch cases are common. Close or terminate long-running loops with deadlines or cancellation checks.
- **Observability and troubleshooting:** Record loop termination mode and the relevant external input. Thread dumps and flight recorder data can identify runaway or blocked loops.
- **Security:** Validate sizes and ranges before loops. An untrusted upper bound can cause CPU exhaustion or large allocation.
- **Maintainability and trade-offs:** Extract complex conditions into domain methods. Prefer early returns and guard clauses over deeply nested control. Watch cyclomatic complexity and test every branch.

## 9. Common mistakes and misconceptions

1. `&&` and `||` are only for optimization; their short-circuit behavior is guaranteed and can affect correctness.
2. `=` is a comparison in Java.
3. Every switch is implemented as an integer jump table.
4. `break` always exits the innermost loop and has no label behavior.
5. Enhanced `for` iterates by index for every collection.
6. A switch expression can omit a result for an enum case when it is otherwise unhandled.

## 10. Interview questions and answers

### Foundation

**Q1. What is the difference between `&&` and `&` for boolean operands?**
**Answer:** `&&` short-circuits; if the left operand determines the result, it does not evaluate the right operand. `&` evaluates both operands and applies boolean AND. It should not be used for an ordinary boolean decision when short-circuit semantics are expected.

**Follow-ups:**
- What are the corresponding `||` and `|` behaviors?
- How can short-circuit cause null checks to be missed?

### Intermediate

**Q2. When should an enhanced `for` loop be used?**
**Answer:** Use it when every element is needed and the index is unnecessary. It works for arrays and `Iterable` implementations and reduces index mistakes. It cannot safely support arbitrary collection mutation or direct index assignment.

**Follow-ups:**
- What happens to collection iteration during structural modification?
- How can a list be removed safely?
- When is an index loop clearer?

### Advanced / internal working

**Q3. What rules govern pattern variables in Java 21?**
**Answer:** A pattern variable is introduced only when a pattern test succeeds. It is in scope in subsequent code only where the compiler can prove that the pattern has matched. Logical operators and switch cases require the variable to have definite scoping; negated or alternative patterns cannot introduce a variable universally.

**Follow-ups:**
- Why does Java prohibit `if (!(x instanceof String s) && s.isEmpty())`?
- How do guarded cases differ in Java 21?
- Why are sealed hierarchies useful with switch?

### Scenario-based

**Q4. A loop over a list occasionally throws `ConcurrentModificationException`. What is the likely cause?**
**Answer:** A fail-fast iterator detects structural modification of the collection not made through the iterator. Remove elements with `Iterator.remove`, copy and transform the collection, or synchronize/copy shared state. A separate-thread concurrent mutation is not made safe merely by catching this exception.

**Follow-ups:**
- Why are weakly consistent concurrent iterators different?
- How would you design the collection update transaction?
- Can the loop catch the exception and safely continue?

### Operator

**Q5. What does this expression do: `int value = 5; value += 2.5;`?**
**Answer:** It is a compound assignment, and Java permits the implicit narrowing equivalent to `value = (int)(value + 2.5)`. The result is `7`. The compound-assignment rule is easy to miss because ordinary `int value = 5.0` requires an explicit cast, while `+=` internally casts the arithmetic result back to `int`.

**Follow-ups:**
- What is the exact compound-assignment rule?
- Is this safer than an explicit cast?
- How can precision be lost?

### Language design

**Q6. Why prefer switch expressions over repeated assignment in a switch statement?**
**Answer:** A switch expression yields a value and enforces that each arm produces a result or throws. It reduces duplicated assignment and can catch missed branches at compile time. It is most valuable for finite mappings and sealed/pattern hierarchies; large imperative cases may remain clearer as statements.

**Follow-ups:**
- How do arrow and colon fall-through differ?
- What happens when a new enum constant is added?
- Does exhaustiveness mean runtime validation is unnecessary?

## 11. Follow-up questions

| Main question | Likely follow-up | What interviewer is testing |
|---|---|---|
| Difference between `&&` and `&` | What is the side-effect risk? | Evaluation semantics |
| Enhanced loop | When does it use an iterator? | Collection behavior |
| Switch expression | Is it exhaustive? | Modern Java and compile-time rules |
| Pattern switch | How does flow scoping work? | Java 21 pattern matching |
| Loop termination | What happens on integer overflow? | Defensive control flow |

## 12. Interview-ready explanation

### 30-second answer

"Java operators have precedence and promotion rules, while `&&` and `||` guarantee short-circuit evaluation. `if` handles predicates, switch handles finite or patterned choices, and loops repeat indexed or iterable work. Java 21 switch expressions yield values and support exhaustiveness and pattern matching. Loop bounds and mutation must be reviewed carefully."

### 2-minute answer

"Start with operators and expressions: arithmetic promotes operands, assignments and compound assignments have conversion rules, and `&&`/`||` evaluate left-to-right only as far as necessary. Control flow is usually clearest with guard clauses, ordered `if` ranges or switch expressions for finite choices.

Modern switch expressions yield a value and should be exhaustive. Pattern switches can test a type and introduce a scoped variable. On loops, choose index iteration when indices or mutation matter and enhanced iteration when the element is the only concern.

Senior control-flow review includes collection mutation, counter overflow, CPU and timeout bounds, exception boundaries and test coverage of every branch."

### Deep-dive answer

Explain that source control flow is translated into bytecode branches and jumps; the JVM/JIT may optimize branches, but code should be based on Java language semantics. Switch bytecode can use tables, lookups or equivalence depending on selectors and implementation. Pattern matching introduces a scoped variable and domain exhaustiveness checks, particularly useful with sealed hierarchies.

For maintainability, use value-producing switch expressions for total mappings, guard clauses for preconditions, and iterators or snapshots for mutation. Add a deadline or cancellation check to externally triggered loops and do not expose an untrusted loop bound.

## 13. Quick revision

- Use parentheses to make precedence explicit.
- `&&`/`||` short-circuit; `&`/`|` evaluate differently.
- Switch expressions yield values and should cover every permitted case.
- Pattern variables are scope-sensitive.
- Enhanced loops hide iteration details and are not mutation-safe.
- Validate loop bounds and counters to prevent overflow and denial of service.
- Compound assignment performs implicit narrowing according to Java rules.
- Prefer exhaustive/domain checks over exception-driven normal control flow.

## 14. Practice tasks

- [ ] Explain operator precedence for a mixed expression without notes.
- [ ] Demonstrate `&&` side effects and rewrite it without side effects.
- [ ] Implement grade bands with an `if` chain and switch expression.
- [ ] Add a pattern switch for a sealed interface.
- [ ] Remove an element safely from a collection.
- [ ] Implement binary search iteratively and test overflow boundaries.
- [ ] Find a loop that can become infinite and add a termination invariant.
- [ ] Explain switch expression exhaustiveness for an enum and sealed type.

## 15. References

| Source | What it verifies | Version / date checked |
|---|---|---|
| [JLS: Expressions and Operators](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html) | Precedence, promotion and evaluation semantics | Java SE 21, checked 2026-11-29 |
| [JLS: Statements](https://docs.oracle.com/javase/specs/jls/se21/html/jls-14.html) | `if`, switch, loops and definite control-flow behavior | Java SE 21, checked 2026-11-29 |
| [JLS: Pattern Matching](https://docs.oracle.com/javase/specs/jls/se21/html/jls-14.html#jls-14.30) | Pattern variable flow scoping | Java SE 21, checked 2026-11-29 |
| [JEP 441: Pattern Matching for switch](https://openjdk.org/jeps/441) | Java 21 switch pattern matching and guarded cases | JDK 21, checked 2026-11-29 |
| [Java 21 `Iterator` API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Iterator.html) | Iterator removal and collection iteration contracts | Java 21, checked 2026-11-29 |

## 16. Verification

- Operator, statement, definite-assignment and pattern-matching behavior follows JLS/JEP specifications for Java 21.
- Switch bytecode, JIT branch optimization and loop optimization remain JVM-implementation details.
- No concurrency, throughput or branch prediction benchmark is asserted.
- Verified for Java SE 21 assumptions on 2026-11-29.

## 17. Open questions / items to verify

- Switch bytecode representation and JIT dispatch optimization vary by JVM implementation and workload.
