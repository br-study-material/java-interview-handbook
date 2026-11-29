---
topic_id: "JF-003"
title: "Primitive types, wrappers and conversions"
part: "01-java-fundamentals"
status: "Complete"
priority: "P0"
java_baseline: "Java 21"
last_reviewed: "2026-11-29"
tags:
  - java
  - primitives
  - wrappers
  - conversions
  - interview-preparation
---

# Primitive Types, Wrappers and Conversions

> **Audience:** Java developer with 7–8 years of experience
> **Level:** Foundation → Internals → Senior engineering
> **Baseline:** Java 21 unless stated otherwise.

## 1. Learning objectives

After studying this topic, you should be able to:

- Recall primitive sizes and distinguish value types from wrapper objects.
- Apply widening, narrowing, boxing and unboxing in assignment and method calls.
- Explain overload resolution and narrowing conversion edge cases.
- Avoid wrapper identity, cache, overflow and precision traps.
- Choose primitive, wrapper and `BigDecimal` representations for production data.

## 2. What and why

### 2.1 Definition

Java has eight primitive types: `boolean`, `byte`, `short`, `char`, `int`, `long`, `float` and `double`. Each has a corresponding wrapper reference type. Conversions transform values between primitive types or between primitives and wrappers.

### 2.2 Problem it solves

Primitives provide compact scalar values and simple arithmetic semantics. Wrappers let primitives participate in object APIs, generic type arguments, collections, reflection and nullable representations. Conversions make APIs and expressions interoperable.

### 2.3 When to use it

Use primitives for hot arithmetic, counters and memory-sensitive arrays. Use wrappers in collections, generic APIs, nullable fields and reflection metadata. Use `BigInteger` or `BigDecimal` for exact integer or decimal arithmetic beyond primitive guarantees.

### 2.4 When not to use it

Do not use wrappers for every local variable or hot loop. Do not use `double` or `float` for money or decimal exactness. Do not use `==` for wrapper value equality or numeric equality across incompatible precision representations.

## 3. Core concepts and terminology

| Type | Width | Default field value | Notes |
|---|---:|---|---|
| `boolean` | JVM-dependent representation | `false` | Values are `true` and `false`; no numeric conversion |
| `byte` | 8 bits | `0` | Signed; range -128 through 127 |
| `short` | 16 bits | `0` | Signed; range -32768 through 32767 |
| `char` | 16 bits | `'\u0000'` | Unsigned UTF-16 code unit |
| `int` | 32 bits | `0` | Signed two's-complement range |
| `long` | 64 bits | `0L` | Signed two's-complement range |
| `float` | 32 bits | `0.0f` | Binary floating point; IEE-754 based on Java specification |
| `double` | 64 bits | `0.0d` | Binary floating point |

The JLS gives primitive ranges and floating-point format behavior. JVM storage layout can differ; fields and array elements have the behavior visible in the language, not necessarily a fixed physical byte layout.

## 4. Internal working

### 4.1 Wrapper mapping

| Primitive | Wrapper |
|---|---|
| `boolean` | `Boolean` |
| `byte` | `Byte` |
| `short` | `Short` |
| `char` | `Character` |
| `int` | `Integer` |
| `long` | `Long` |
| `float` | `Float` |
| `double` | `Double` |
| `void` | `Void` |

Autoboxing converts a primitive to a wrapper by a wrapper factory; unboxing extracts the primitive. The compiler inserts conversions. A wrapper is a reference object and may be `null`.

### 4.2 Conversion categories

**Widening primitive conversion** is implicit and does not lose integer information for the exact conversions guaranteed by the JLS:

`byte -> short -> int -> long -> float -> double`

`char -> int -> long -> float -> double`

`short -> int -> long -> float -> double`

`int -> long -> float -> double`

`float -> double`

Widening to `float` or `double` can lose integer precision. For example, not every `long` value is exactly representable as a `double`.

**Narrowing primitive conversion** requires an explicit cast:

```java
double d = 1.9;
int n = (int) d; // 1
int overflow = (int) 3_000_000_000L; // -1294967296 on this 32-bit int
```

Integer narrowing discards high bits. Floating-point narrowing follows JLS rules and can produce infinity or zero. Casting `NaN` to an integral type produces zero.

**Boxing/unboxing** converts between primitives and wrappers:

```java
Integer boxed = 42;          // boxing
int primitive = boxed;       // unboxing
```

Unboxing `null` throws `NullPointerException`.

### 4.3 Arithmetic promotion

- Unary numeric promotion promotes `byte`, `short`, `char` and `int` to `int` for unary operations, with narrower nuances for unary plus/minus.
- Binary numeric promotion chooses `double`, `float`, `long`, or `int` depending on operands.
- Integer division uses truncation toward zero.
- Integer addition and multiplication use two's-complement modular arithmetic for `int` and `long`; overflow does not throw.
- Floating-point division by zero produces an infinity or `NaN` for the floating-point result type.

### 4.4 Wrapper caches and identity

`Integer.valueOf(int)`, `Byte.valueOf`, `Short.valueOf`, `Long.valueOf`, `Character.valueOf`, and `Boolean.valueOf` may use caches. `Integer.valueOf` is required to cache at least -128 through 127, but the cache above that is implementation-dependent. Do not rely on identity:

```java
Integer a = 100;
Integer b = 100;
System.out.println(a == b); // guaranteed true for boxing conversions of this value

Integer c = 1_000;
Integer d = 1_000;
System.out.println(c == d); // may be true or false; do not test identity
```

The JLS guarantees reference identity reuse for boxing conversions in the range -128 through 127: separate boxing conversions of the same value in that range compare with `==`. In practice this is implemented through the cache required for `Integer.valueOf`. It does not guarantee identity reuse above that range, and implementations may cache additional values. Always use `.equals(...)` for wrapper values.

## 5. Code examples

### 5.1 Minimal example

```java
public class TypeConversions {
    public static void main(String[] args) {
        byte small = 7;
        int widened = small;       // implicit widening
        long whole = 42L;
        int narrowed = (int) whole; // explicit narrowing
        Integer boxed = narrowed;  // boxing
        int unboxed = boxed;       // unboxing

        System.out.println(widened);
        System.out.println(narrowed);
        System.out.println(boxed);
        System.out.println(unboxed);
    }
}
```

Compile and run:

```bash
javac --release 21 TypeConversions.java
java TypeConversions
```

Expected output:

```text
7
42
42
42
```

This output does not mean wrapper values are identical objects.

### 5.2 Practical application example

The following example validates an API input, distinguishes a missing value from an invalid value and avoids wrapper arithmetic surprises:

```java
public class ConversionPolicy {
    public static final int MAX_ITEMS = 100;

    static int parseItemCount(Integer supplied) {
        if (supplied == null) {
            return 10; // absence has a domain-specific default
        }
        if (supplied < 1 || supplied > MAX_ITEMS) {
            throw new IllegalArgumentException(
                    "itemCount must be from 1 through " + MAX_ITEMS);
        }
        return supplied;
    }

    public static void main(String[] args) {
        Integer explicit = 25;
        Integer absent = null;

        System.out.println(parseItemCount(explicit));
        System.out.println(parseItemCount(absent));
    }
}
```

Expected output:

```text
25
10
```

The wrapper is appropriate for an API field that can be absent, but it is unboxed only after the `null` check.

### 5.3 Overload resolution and boxing

```java
public class OverloadExample {
    static void describe(int value) {
        System.out.println("primitive int");
    }

    static void describe(Integer value) {
        System.out.println("Integer");
    }

    public static void main(String[] args) {
        describe(7);
        describe(Integer.valueOf(7));
    }
}
```

Expected output:

```text
primitive int
Integer
```

Java overload resolution prefers the method applicable through the exact/widening path over one requiring boxing. Adding overloads can make source behavior surprising, so generated value APIs should avoid ambiguous primitive/wrapper overload pairs.

### 5.4 Edge cases

```java
public class NumericEdgeCases {
    public static void main(String[] args) {
        int overflow = 2_147_483_647 + 1;
        double lost = 9_007_199_254_740_993L;
        Integer nullable = null;

        System.out.println(overflow);
        System.out.println(lost);
        try {
            int value = nullable;
            System.out.println(value);
        } catch (NullPointerException exception) {
            System.out.println("unboxing null");
        }
    }
}
```

Expected output:

```text
-2147483648
9.007199254740992E15
unboxing null
```

The exact `double` approximation is display output from Java 21. Avoid using the implementation example to infer decimal exactness.

## 6. Performance and complexity

| Operation / scenario | Time | Space / behavior | Notes |
|---|---:|---|---|
| Primitive read/write or arithmetic | $O(1)$ | Scalar value | Preferred for hot loops and counters |
| Wrapper access | $O(1)$ after boxing/unboxing | One reference and object data | Boxing may allocate and unboxing may throw |
| Primitive array | $O(1)$ indexed access | No per-element object | Cache/contiguous layout implementation details |
| Wrapper collection | $O(1)$ average collection lookup, plus object overhead | Objects and index/node/table structures | Wrapper identity and hashing matter |

Do not claim a benchmark from complexity alone. Boxing in a hot loop can allocate or add overhead; JIT escape analysis may eliminate allocations for some methods, which is implementation-dependent.

## 7. Alternatives and comparisons

| Aspect | Primitive | Wrapper | `BigDecimal` / `BigInteger` |
|---|---|---|---|
| Value versus object | Direct value | Reference object | Immutable reference object |
| Nullable | No | Yes | Yes |
| Generic collection | Not allowed directly | Allowed | Allowed |
| Exact decimal | No | No | `BigDecimal` scale-based exact decimal |
| Overflow | Modular for integer primitives | Depends on operation but wrapper alone boxes primitive | Arbitrary precision |
| Performance | Usually best | Allocation/boxing caveat | Most expensive for arithmetic |

Use `BigDecimal` for financial amounts only with an explicit scale and rounding policy. Never create it from an approximate `double`.

## 8. Senior engineering considerations

- **Performance and scalability:** Keep primitive state in hot paths and primitive arrays where memory and throughput matter. Profile before removing wrapper abstractions from distributed or API code.
- **Concurrency and thread safety:** Primitive state in a single-threaded object has no special synchronization. Shared mutable primitive fields require volatile/atomic/synchronization semantics; wrapper references can also be reassigned.
- **Failure modes:** `null` unboxing, silent integer overflow, floating-point `NaN`, precision loss and unsigned/char misunderstandings are common. Set explicit validation and domain boundaries.
- **Observability and troubleshooting:** Log original text and validated domain values. Do not expose wrapper or floating-point equality bugs as opaque API errors.
- **Security:** Numeric validation must happen before allocation, array size, loop bound or `double` conversion decisions. Avoid integer overflow turning a large requested size into a small array or loop.
- **Maintainability and trade-offs:** Prefer domain types to raw primitives for money, identifiers and quantities when the added type safety reduces misuse.

## 9. Common mistakes and misconceptions

1. `Integer a = 1000; Integer b = 1000; a == b` is safe because wrappers are objects and caches vary.
2. Integer overflow should be detected by `NaN` or an exception.
3. `double` represents decimal fractions exactly.
4. `(byte) 128` and `128` are both within an API's expected range.
5. Every wrapper cache guarantee is implementation-wide.
6. `char` contains a complete Unicode character; it is a UTF-16 code unit.

## 10. Interview questions and answers

### Foundation

**Q1. What is the difference between an `int` and an `Integer`?**
**Answer:** `int` is a primitive 32-bit signed value. `Integer` is a reference object wrapping an `int` value and can be `null`. The compiler boxes and unboxes between them, and unboxing `null` throws `NullPointerException`.

**Follow-ups:**
- Can generics use `int` directly?
- Is `Integer` immutable?

### Intermediate

**Q2. Why is `Integer` comparison with `==` unreliable?**
**Answer:** `==` compares wrapper references. Some small values may share cache objects, but cached identity is not a value-equality contract for the desired range. Use `equals`, or unbox first if a primitive comparison is the intended semantics.

**Follow-ups:**
- What range does `Integer.valueOf` cache?
- What happens for `Integer` values created by `new Integer(...)`?
- How does `new Integer(...)` differ in modern Java?

### Advanced / internal working

**Q3. How does Java handle integer overflow?**
**Answer:** Signed `int` and `long` arithmetic wraps using two's-complement modular semantics. It does not throw for overflow under ordinary addition or multiplication. A method requiring checked arithmetic must validate before the operation or use `Math.multiplyExact`, `addExact`, `subtractExact`, or `BigInteger`.

**Follow-ups:**
- Which exact-math methods are available in Java 21?
- How would you prevent array-size overflow?
- Why does conversion to a narrower integer truncate?

### Scenario-based

**Q4. An API stores currency as `double`. What risks should you address?**
**Answer:** Binary floating point does not exactly represent decimal values such as `0.1`, so totals and comparisons can drift. Use `BigDecimal` with scale and rounding policy, or a fixed smallest currency unit in `long`, and never construct `BigDecimal` from a `double` unless conversion semantics are intentionally controlled.

**Follow-ups:**
- What rounding mode is required?
- How do currencies with three decimal places differ?
- How should serialization and database mappings be designed?

### Conversion

**Q5. What happens in `long x = 1; double y = x;` and in `(int) y`?**
**Answer:** `1` can be assigned to `long` through widening. `long` to `double` is also a widening conversion, but not every `long` is exactly representable, so precision can be lost. `(int) y` requires explicit narrowing, and fractional or out-of-range behavior follows Java casting rules.

**Follow-ups:**
- Can `char` be assigned directly to `byte`?
- Why can `float` hold a `long` only approximately?
- How does explicit narrowing differ from arithmetic rounding?

### Precision

**Q6. Why can a small wrapper cache create a false success in an identity test?**
**Answer:** Cached wrapper objects may be reused within specified or implementation-specific ranges, so `==` can appear to work for small values. It remains reference identity and fails to describe wrapper value equality for values outside caching or for differently constructed objects. Tests must compare `.equals(...)`.

**Follow-ups:**
- What wrapper values are guaranteed cached?
- Why should implementation-dependent behavior not be tested?
- How do IDEs assist in detecting `==` comparisons?

## 11. Follow-up questions

| Main question | Likely follow-up | What interviewer is testing |
|---|---|---|
| Primitive versus wrapper | What is the cost of boxing? | Memory and runtime awareness |
| Widening versus narrowing | How can precision be lost? | Conversion precision |
| Wrapper equality | Is `Integer.valueOf(100) == 100` safe? | Reference semantics |
| Integer overflow | How would you detect it? | Defensive numeric code |
| Currency representation | Why not `double`? | Domain modeling |

## 12. Interview-ready explanation

### 30-second answer

"Java primitives hold values directly; wrappers are objects that can represent the same values and `null`. The compiler inserts boxing and unboxing conversions. Widening can be implicit, narrowing requires a cast, and wrapper `==` compares references. Integer arithmetic wraps on overflow, and floating-point types can lose precision."

### 2-minute answer

"A primitive is a scalar value with fixed language-visible width. A wrapper gives it object semantics for collections and APIs. The compiler boxes primitives on assignment to wrapper types and unboxes wrapper values for primitive contexts. That can add allocations and can throw `NullPointerException`.

Conversions have different rules. Widening primitive conversions are implicit, but widening to `float` or `double` can lose integer precision. Narrowing requires a cast and can truncate high bits or behave by floating-point cast rules.

Integer `int` and `long` arithmetic wraps on overflow. For exact money, use `BigDecimal` or a smallest-currency-unit primitive and define scale and rounding. Wrapper equality must use `.equals(...)`; `==` is reference identity."

### Deep-dive answer

Separate language guarantees from object behavior. The JLS defines primitive widths, conversion contexts and arithmetic promotion. Wrapper caches are API/implementation behavior, not a general identity guarantee. Generic type erasure means collections store references, but primitive values are boxed before insertion. JIT escape analysis may remove some boxing allocations, so memory claims should be verified rather than generalized from source alone.

For numeric domain design, validate range before conversion, use exact arithmetic APIs for money and exact quantities, use checked methods where overflow is an exceptional state, and make rounding explicit at boundaries.

## 13. Quick revision

- Eight primitives: `boolean`, `byte`, `short`, `char`, `int`, `long`, `float`, `double`.
- Primitive to wrapper = boxing; wrapper to primitive = unboxing.
- Unboxing `null` throws `NullPointerException`.
- Widening can be implicit; narrowing usually requires a cast.
- Integer overflow wraps; use exact/checked alternatives for overflow-sensitive logic.
- Never use `double` for exact currency calculations.
- Wrapper `==` is reference identity; use `.equals(...)`.
- `char` is a UTF-16 code unit, not a full Unicode code-point abstraction.

## 14. Practice tasks

- [ ] Explain every widening primitive conversion without notes.
- [ ] Write code proving integer overflow and a `double` precision issue.
- [ ] Compare wrapper `.equals(...)` with `==` on small and large values.
- [ ] Add a `null` wrapper check before unboxing.
- [ ] Replace a fictitious monetary `double` calculation with `BigDecimal` or cents.
- [ ] Inspect overload resolution with primitive and wrapper overloads.
- [ ] Use `Math.addExact` for an overflow-sensitive operation.
- [ ] Explain why boxing is costly in a hot loop.

## 15. References

| Source | What it verifies | Version / date checked |
|---|---|---|
| [JLS: Primitive Types and Values](https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html#jls-4.2) | Primitive widths, ranges and `char` semantics | Java SE 21, checked 2026-11-29 |
| [JLS: Conversions and Promotions](https://docs.oracle.com/javase/specs/jls/se21/html/jls-5.html) | Boxing, widening, narrowing and promotion | Java SE 21, checked 2026-11-29 |
| [Java 21 `Integer` API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Integer.html) | Constants and integer conversion behavior | Java 21, checked 2026-11-29 |
| [Java 21 `Math` API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Math.html) | Exact arithmetic methods | Java 21, checked 2026-11-29 |
| [Java 21 `BigDecimal` API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/math/BigDecimal.html) | Exact decimal arithmetic and scale/rounding | Java 21, checked 2026-11-29 |

## 16. Verification

- Primitive widths, conversions and promotions follow JLS sections and Java SE 21 API contracts.
- Integer overflow, `NaN`, wrapper equality and currency precision warnings were reviewed for Java 21.
- JIT boxing elimination and exact wrapper-cache behavior were not assumed.
- Verified for Java SE 21 assumptions on 2026-11-29.

## 17. Open questions / items to verify

- Verify JIT boxing-elimination behavior only against the deployed JVM implementation and workload.
