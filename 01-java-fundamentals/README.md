# Java Fundamentals

This chapter establishes the Java mental model used throughout the handbook: source semantics, compilation, runtime execution, primitive and reference types, control flow, parameter passing, object equality, hash codes and immutability.

**Audit status:** JF-001 through JF-008 passed independent technical review on 2026-11-29. Java 21 code blocks in these topics were compiled and run during the audit where applicable.

Read the topics in the sequence below. Later chapters assume that you can distinguish language rules, JVM requirements and implementation-specific behavior.

## Learning objectives

After completing this chapter, you should be able to:

- Explain the relationship between Java source, class files, the JVM and the JDK.
- Describe compilation and runtime execution, including class loading and JIT compilation.
- Choose primitive and wrapper types deliberately and predict conversion behavior.
- Read and write Java control flow safely.
- Explain Java's pass-by-value semantics.
- Implement equality and `hashCode()` contracts correctly.
- Design immutable values and apply defensive copying where mutable dependencies remain.

## Topic navigation

| ID | Topic | Priority | Status |
|---|---|---|---|
| JF-001 | [[01-java-platform-jdk-jre-jvm\|Java platform, JDK, JRE and JVM]] | P0 | Complete |
| JF-002 | [[02-compilation-and-execution\|Compilation and execution lifecycle]] | P0 | Complete |
| JF-003 | [[03-types-and-conversions\|Primitive types, wrappers and conversions]] | P0 | Complete |
| JF-004 | [[04-control-flow\|Operators, control flow and loops]] | P1 | Complete |
| JF-005 | [[05-pass-by-value\|Java is pass-by-value]] | P0 | Complete |
| JF-006 | [[06-equality\|==, equals() and object equality]] | P0 | Complete |
| JF-007 | [[07-hashcode-contract\|hashCode() contract]] | P0 | Complete |
| JF-008 | [[08-immutability\|Immutability and defensive copying]] | P0 | Complete |

## Recommended learning sequence

1. Build the platform model with JF-001.
2. Follow source from `javac` through JVM loading and execution in JF-002.
3. Learn type representations and conversions in JF-003.
4. Review control-flow and operator behavior in JF-004.
5. Separate primitive values from object references in JF-005.
6. Study identity and semantic equality in JF-006.
7. Apply the `hashCode()` contract in JF-007.
8. Finish with immutable design and defensive copying in JF-008.

## Related chapters

- [[../02-oop-and-language-design/README\|OOP and Language Design]]
- [[../04-collections-framework/README\|Collections Framework]]
- [[../08-jvm-memory-and-gc/README\|JVM, Memory and Garbage Collection]]
- [[../10-reflection-annotations-and-generics/README\|Reflection, Annotations and Generics]]

See [[../BOOK_STRUCTURE|the master syllabus]] for the complete registry. Follow [[../AI_INSTRUCTIONS|the AI authoring instructions]] and use [[../templates/TOPIC_TEMPLATE|the topic template]].
