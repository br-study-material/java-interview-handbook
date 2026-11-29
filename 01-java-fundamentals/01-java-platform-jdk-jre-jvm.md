---
topic_id: "JF-001"
title: "Java Platform, JDK, JRE and JVM"
part: "01-java-fundamentals"
status: "In progress"
priority: "P0"
java_baseline: "Java 21"
last_reviewed: "2026-11-29"
tags:
  - java
  - jdk
  - jre
  - jvm
  - interview-preparation
---

# Java Platform, JDK, JRE and JVM

> **Audience:** Java developer with 7–8 years of experience  
> **Level:** Foundation → Internals → Senior engineering  
> **Baseline:** Java 21. Packaging details can differ by vendor and release.

## 1. Learning objectives

After studying this topic, you should be able to:

- Explain the relationship between the Java language, Java platform, JVM, JRE and JDK.
- Describe how Java source becomes executable bytecode.
- Explain why Java is described as platform-independent while a concrete JVM implementation is platform-specific.
- Discuss modern JDK distributions without relying on outdated assumptions about a separately installed JRE.

## 2. What and why

### 2.1 Java language and Java platform

The **Java language** defines source-code syntax and semantics: types, expressions, statements, classes, interfaces and other language constructs.

The **Java platform** is broader. It includes the Java Virtual Machine (JVM) specification, standard libraries and supporting runtime/development tools. A typical Java application is compiled into class files containing bytecode that a compatible JVM implementation can execute.

### 2.2 JVM

The **Java Virtual Machine** is an abstract machine specified by the Java Virtual Machine Specification. A concrete JVM implementation loads and verifies class files, manages runtime execution and memory, and may interpret bytecode or compile frequently executed code to native machine code.

Distinguish:
- The JVM specification describes required behavior and the class-file/runtime model.
- HotSpot is one widely used JVM implementation; it is not synonymous with the JVM specification.
- Different JVM implementations can have different internals while conforming to the specification.

### 2.3 JRE

Historically, the **Java Runtime Environment (JRE)** referred to the runtime components needed to run Java applications, including a JVM and required runtime libraries.

Modern Java distributions, particularly after the module system was introduced in Java 9, are commonly delivered as JDK distributions. A separate general-purpose JRE installer is no longer the universal packaging model. Custom runtime images can be built using tools such as `jlink`.

In interviews, explain the historical concept but qualify current packaging by vendor and release.

### 2.4 JDK

The **Java Development Kit (JDK)** provides the runtime plus development tools. Common tools include:

- `javac` — Java compiler.
- `java` — application launcher.
- `javadoc` — API documentation generator.
- `jar` — archive tool.
- `jcmd`, `jstack`, `jmap` — diagnostic tools, subject to platform and release details.
- `jshell` — interactive Java shell.

The exact tool set can vary by release and distribution.

## 3. Relationship at a glance

```mermaid
flowchart TB
    A[Java source: .java] --> B[JDK development tools]
    B --> C[Compiler: javac]
    C --> D[Bytecode: .class files]
    D --> E[JVM implementation]
    E --> F[Operating system and hardware]
    G[Java standard libraries] --> E
    H[Runtime image / modules] --> E
```

Conceptually, the JDK is used to develop and package applications; runtime components and the JVM execute them; the JVM implementation interacts with the host operating system and hardware.

## 4. Compilation and execution lifecycle

1. A developer writes source code in a `.java` file.
2. `javac` compiles source into class files containing JVM bytecode.
3. The Java launcher starts the selected runtime and invokes the requested application entry point.
4. The class-loading subsystem loads required classes.
5. The bytecode verifier checks class-file correctness and safety constraints.
6. The JVM links and initializes classes as required.
7. Execution begins. A JVM may interpret bytecode and use Just-In-Time (JIT) compilation for frequently executed code.
8. The runtime manages memory, threads, exceptions and other execution services.

The exact runtime strategy is implementation-dependent. Do not describe every JVM as using the same interpreter/JIT architecture.

## 5. Practical example

Create `HelloJava.java`:

```java
public class HelloJava {
    public static void main(String[] args) {
        System.out.println("Hello, Java!");
    }
}
```

Compile and run:

```bash
javac HelloJava.java
java HelloJava
```

Expected output:

```text
Hello, Java!
```

The compiler produces `HelloJava.class`. The launcher starts a compatible runtime and executes the class.

## 6. Platform independence

The standard Java compiler produces platform-neutral class-file bytecode rather than a native executable for one operating system. A compatible JVM implementation on the target platform executes that bytecode.

However:
- A compatible runtime must exist on the target environment.
- Native libraries, filesystem paths, environment variables, encodings and operating-system behavior can affect portability.
- Java platform independence does not guarantee that every Java application is portable without testing.

## 7. Java versions and runtime distributions

- Java 9 introduced the module system and changed platform organization and packaging.
- Java 21 is an LTS release and the primary baseline for this handbook.
- Vendors may provide different builds, support terms, update schedules and optional components.
- Runtime images can be tailored for deployment rather than shipping a full development kit.

For production discussions, identify the exact vendor, release, build and runtime options.

## 8. Senior engineering considerations

### Deployment

Choose between a full JDK image and a smaller runtime image based on diagnostics needs, security updates, native dependencies, image size and operational requirements.

### Troubleshooting

Useful diagnostic information includes:
- `java -version` and `javac -version`.
- Runtime vendor and build.
- JVM flags and relevant environment variables.
- Thread dumps, heap dumps and Java Flight Recorder data where appropriate.
- Container memory/CPU limits and operating-system constraints.

### Security and maintenance

Keep supported JDK distributions patched. Minimize unnecessary runtime components in production images and understand the support lifecycle of the selected vendor.

## 9. Common misconceptions

1. **"JVM and JDK are the same."** The JVM is the execution machine/specification; the JDK is a development kit containing tools and runtime components.
2. **"JRE is always installed separately."** This is an outdated generalization; current packaging varies and custom runtime images are common.
3. **"Java is completely platform-independent."** Bytecode portability depends on a compatible runtime, and applications can still rely on platform-specific behavior.
4. **"Every JVM uses HotSpot."** HotSpot is an implementation, not the JVM specification.
5. **"Java source is executed directly by the CPU."** In the standard workflow, source is compiled to bytecode; a JVM implementation executes it, potentially using JIT-compiled native code.

## 10. Interview questions and answers

### Q1. What is the difference between JDK, JRE and JVM?

**Answer:** The JVM is the abstract execution machine defined by the JVM specification, with concrete implementations responsible for running bytecode. JRE is the traditional term for runtime components needed to run Java applications. JDK includes development tools such as the compiler and launcher along with runtime components. Modern distributions commonly package runtime components through JDKs or custom runtime images rather than a separate general-purpose JRE installer.

**Follow-ups:**
- Can an application run without the full JDK?
- What is the difference between the JVM specification and HotSpot?
- What does `jlink` do?

### Q2. Why is Java platform-independent?

**Answer:** The standard Java compiler produces class files containing JVM bytecode rather than machine code for one specific operating system. A compatible JVM implementation on the target platform loads and executes that bytecode. Portability still depends on the application avoiding incompatible native or operating-system-specific assumptions.

**Follow-ups:**
- Is bytecode identical to native machine code?
- Can a Java application still be platform-dependent?
- What is JNI?

### Q3. What happens after running `java HelloJava`?

**Answer:** The Java launcher starts the selected runtime, configures the class path or module path, loads the main class and invokes its entry point. The JVM loads, verifies, links and initializes classes as needed. It executes bytecode, potentially using interpretation and JIT compilation depending on implementation and runtime behavior.

**Follow-ups:**
- What is class loading?
- What does bytecode verification check?
- What is JIT compilation?

### Q4. Is JVM platform-independent?

**Answer:** The JVM specification defines a platform-independent abstract machine and class-file format, but a concrete JVM implementation is platform-specific because it must interact with the host operating system, processor and native runtime environment.

## 11. Interview-ready explanation

### 30-second answer

"JDK is the development kit containing tools such as `javac` and the Java launcher, along with runtime components. The JVM is the execution engine that runs Java bytecode. JRE is the traditional name for the runtime environment required to run Java applications, although modern Java distributions package runtime components differently. Java achieves portability because source code is compiled into bytecode that a compatible JVM can execute on the target platform."

### 2-minute answer

Expand with the compilation lifecycle, class loading, verification, linking, initialization and possible JIT compilation. Mention that platform-specific native dependencies can still affect portability.

## 12. Quick revision

- `javac`: compiles Java source into class files.
- `.class`: contains JVM bytecode and class-file metadata.
- JVM: executes bytecode according to the JVM specification.
- JDK: development tools plus runtime components.
- JRE: traditional runtime packaging concept; modern packaging varies.
- Java portability: bytecode plus a compatible runtime, not a guarantee that every application is platform-neutral.
- HotSpot: a JVM implementation, not the specification itself.

## 13. Practice tasks

- [ ] Explain JDK vs JRE vs JVM without notes.
- [ ] Compile and run the sample using Java 21.
- [ ] Inspect the class file using `javap -c HelloJava`.
- [ ] Explain why a Java application can still have platform-specific dependencies.
- [ ] Explain the difference between JVM specification and a JVM implementation.

## 14. References

- [Java SE 21 Documentation](https://docs.oracle.com/en/java/javase/21/)
- [Java Virtual Machine Specification, Java SE 21](https://docs.oracle.com/javase/specs/jvms/se21/html/)
- [Java Language Specification, Java SE 21](https://docs.oracle.com/javase/specs/jls/se21/html/)
- [OpenJDK](https://openjdk.org/)

## 15. Open questions / items to verify

- Add a vendor-specific comparison of current Java 21 distribution packaging if a particular deployment target is selected.
- Add a deeper class-loading sequence in the canonical JVM class-loading chapter and link to it here.
