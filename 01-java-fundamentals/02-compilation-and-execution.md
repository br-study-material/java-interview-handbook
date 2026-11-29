---
topic_id: "JF-002"
title: "Compilation and execution lifecycle"
part: "01-java-fundamentals"
status: "Complete"
priority: "P0"
java_baseline: "Java 21"
last_reviewed: "2026-11-29"
tags:
  - java
  - compilation
  - bytecode
  - jvm
  - interview-preparation
---

# Compilation and Execution Lifecycle

> **Audience:** Java developer with 7–8 years of experience
> **Level:** Foundation → Internals → Senior engineering
> **Baseline:** Java 21 unless stated otherwise.

## 1. Learning objectives

After studying this topic, you should be able to:

- Explain the source-to-bytecode-to-native-execution path.
- Distinguish compilation, class loading, verification, linking and initialization.
- Configure `javac` and `java` correctly with `--release`, class paths and module paths.
- Explain when JIT compilation occurs and why it is implementation-dependent.
- Diagnose class-version, classpath, module and startup failures.

## 2. What and why

### 2.1 Definition

The Java compilation and execution lifecycle converts source text into class files, loads those class files into a JVM, and executes application code using interpretation and/or native compilation.

### 2.2 Problem it solves

Compilation checks much source-level syntax and type information before deployment. The class-file format gives JVM implementations a stable input format and lets applications be run on a compatible platform-specific JVM. The JVM also provides loading, safety checks, memory management and runtime services.

### 2.3 When to use this model

This model is important whenever an application is built, packaged or started: for IDE development, CI builds, containers, modular applications, native/third-party libraries and JVM operational troubleshooting.

### 2.4 When not to overgeneralize

Do not assume every JVM interprets, verifies or JIT-compiles in exactly the same way. Verification, garbage collection and compilation strategy are implementation details. Native-image tools and ahead-of-time compilation are outside the normal `javac`/JVM lifecycle.

## 3. Core concepts and terminology

| Term | Explanation |
|---|---|
| Source file | Text file, conventionally `.java`, containing Java source. |
| Compiler | Tool that checks and translates source; `javac` is the JDK compiler implementation. |
| Class file | Binary JVM input containing bytecode and metadata, conventionally `.class`. |
| Bytecode | JVM instruction set stored in a class file. |
| Class loader | JVM component that finds and loads class-file or module data. |
| Verifier | JVM component that checks structural and type-safety constraints. |
| Linkage | Resolution and preparation of symbolic references and class data. |
| Initialization | Execution of a class's static initializers and initialization of static fields. |
| JIT compiler | Implementation component that converts hot bytecode regions into native code. |
| Class path | Search path for unnamed-module application classes and resources. |
| Module path | Search path for named modules. |

## 4. Internal working

### 4.1 Architecture and components

```mermaid
flowchart LR
    A[Java source] --> B[javac]
    B --> C[Class files]
    C --> D[Java launcher]
    D --> E[Class loading]
    E --> F[Verification]
    F --> G[Resolution and preparation]
    G --> H[Initialization]
    H --> I[Bytecode interpretation/JIT]
    I --> J[Native code and OS services]
```

The arrows indicate the normal startup model, not a promise that a JVM performs every phase at one fixed point or in a unique implementation.

### 4.2 Step-by-step execution flow

1. **Parse and analyze source.** `javac` lexes and parses source, resolves names and types, checks language rules, and performs source-level constant and definite-assignment analysis.
2. **Generate class files.** It emits one or more class files containing bytecode, symbolic references, descriptors and metadata.
3. **Start the runtime.** The `java` launcher selects the JVM, processes options and locates the launch class or main module.
4. **Load classes.** A class loader finds class-file or module data on the class path/module path and creates the runtime class representation.
5. **Verify.** The JVM verifies class-file structure and bytecode type safety before execution. Exactly how and when verification occurs can be implementation-dependent.
6. **Prepare and resolve.** The runtime prepares data structures and resolves symbolic references as required.
7. **Initialize.** Superclasses are initialized before subclasses. Static fields are initialized, and static initializers run once in source order.
8. **Execute.** The JVM executes the bytecode in `main`. It may interpret and may JIT-compile hot methods or loops.
9. **Manage runtime lifecycle.** Threads, exceptions, memory, loading and native calls continue until termination or shutdown.

### 4.3 Specification versus implementation

- The JLS defines Java source language semantics.
- The JVMS defines class-file structure and JVM behavior visible to conforming implementations.
- `javac`, HotSpot and GraalVM are implementations, distributions or tools rather than language guarantees.
- JIT thresholds, methods compiled on startup, escape analysis and garbage collectors are not universal constants.

### 4.4 Class initialization and loading guarantees

The Java language and JVMS specify initialization timing for active uses such as invoking a static method or accessing a static field. `Class.forName(...)` and reflection have separate initialization behavior. Avoid relying on implementation timing for side effects; initialize resources explicitly and make startup work observable.

## 5. Code examples

### 5.1 Minimal example

Create `HelloLifecycle.java`:

```java
public class HelloLifecycle {
    public static void main(String[] args) {
        System.out.println("Hello, Java " + Runtime.version().feature());
    }
}
```

Compile and run with Java 21:

```bash
javac --release 21 HelloLifecycle.java
java HelloLifecycle
```

Expected output on Java 21:

```text
Hello, Java 21
```

`javac --release 21` uses Java 21 language and API signatures and emits a Java 21 class-file level. It is stronger than checking only a newer JDK's installation.

The output for `HelloLifecycle.class` is not tied to processor architecture. A compatible Java 21+ JVM on the target platform can execute it, subject to the application and dependencies.

### 5.2 Practical build layout

```java
// src/app/Main.java
package app;

public class Main {
    public static void main(String[] args) {
        String mode = args.length == 0 ? "default" : args[0];
        System.out.println("mode=" + mode);
    }
}
```

Compile into an isolated output directory:

```bash
javac --release 21 -d out src/app/Main.java
java -cp out app.Main production
```

Expected output:

```text
mode=production
```

Keeping build output in `out` avoids mixing generated and source files. For a real build, Maven or Gradle should own the classpath and module options rather than long shell commands.

### 5.3 Classpath versus module path

```bash
# Class path, for classes in the unnamed module
java -cp "app.jar:lib/*" app.Main

# Module path, for named modules
java --module-path app.jar:mods --module app/com.acme.Main
```

On Windows, use semicolons (`;`) as the class-path separator. The examples above use Unix separators; the separator is platform-dependent.

The module form requires a `module-info.java` or an external launcher/module graph. Do not add dependencies to both paths without understanding their module names.

### 5.4 Initialization demonstration

```java
public class InitializationOrder {
    static {
        System.out.println("first static block");
    }

    static int value = initialize();

    static {
        System.out.println("second static block");
    }

    static int initialize() {
        System.out.println("initialize static field");
        return 42;
    }

    public static void main(String[] args) {
        System.out.println("value=" + value);
    }
}
```

Expected output:

```text
first static block
initialize static field
second static block
value=42
```

This is source and initialization order for this class. It does not prove exact loading timing; loading and initialization are distinct JVMS concepts.

## 6. Performance and complexity

| Operation / scenario | Complexity | Notes |
|---|---:|---|
| Source compilation | Typically $O(n)$ to $O(n^2)$ by source and type resolution | Build complexity varies with symbols, generics and annotation processors |
| Class loading | Cached after load | First load and I/O may dominate startup |
| JIT compilation | Native code after warm-up, implementation-specific | Measure in the deployed JVM; no fixed threshold |
| Verification | Per class, then cached by runtime | Usually startup cost, not steady-state application complexity |

There is no portable asymptotic bound for a JVM implementation. Startup and steady-state performance need release- and workload-specific measurement.

## 7. Alternatives and comparisons

| Aspect | Standard `javac` + JVM | Ahead-of-time/native image | Trade-off |
|---|---|---|---|
| Artifact | Portable class files | Platform-specific native executable | Portability versus startup/native packaging |
| Startup | Runtime loading and JIT | Can start faster in supported workloads | Native tooling has reachability and reflection constraints |
| Peak optimization | JIT observes runtime behavior | More work at build time | Runtime flexibility versus build cost |
| Diagnostics | Standard JVM tools | Tool support is implementation-specific | Native images can reduce dynamic introspection options |
| Deployment | One JAR plus compatible JVM | Native executable plus platform libraries | JVM patching versus native rebuild policy |

An AOT/native-image solution is appropriate only after evaluating framework reachability, reflection, dynamic class loading and support for the chosen JVM/tool.

## 8. Senior engineering considerations

- **Performance and scalability:** Separate build time, JVM startup, warm-up and steady-state throughput. Baseline on the deployment JDK and container limits.
- **Concurrency and thread safety:** Class initialization is serialized by the JVM for normal active initialization. Static initialization should avoid blocking and avoid launching work that depends on the remaining initialization sequence.
- **Failure modes:** Class `UnsupportedClassVersionError` means the runtime is older than the class-file level. `NoClassDefFoundError` means a class existed at compile/load time but is unavailable at runtime. `ClassNotFoundException` is a load-time resource lookup failure. `IncompatibleClassChangeError` often indicates stale or mismatched artifacts.
- **Observability and troubleshooting:** Record `java -version`, `javac -version`, JDK vendor/build, launch command, class/module path, JVM flags and application/dependency versions. Use `jcmd`, Flight Recorder or a heap/thread dump when appropriate.
- **Security:** Do not put untrusted code or configuration on a privileged class/module path. Signing and sealing are not substitutes for secure dependency and supply-chain controls. Patch the runtime vendor release.
- **Maintainability and trade-offs:** Pin JDK major/minor and vendor as an engineering artifact. Use `--release` for reproducible API targeting and CI builds. Prefer a build tool's dependency and module management over hand-maintained long class paths.

## 9. Common mistakes and misconceptions

1. `javac` success means the deployed runtime has the dependencies and modules.
2. `-source` or `-target` alone replaces `--release`; `--release` constrains APIs and class-file level consistently.
3. `java -cp app.jar` is not the module path; class-path and module-path resolution differ.
4. A class file is not a native executable.
5. JIT compilation is immediate or deterministic in every JVM.
6. Loading a class means its static initializers have run.

## 10. Interview questions and answers

### Foundation

**Q1. What happens when `javac` is run on a Java source file?**
**Answer:** `javac` parses the source, performs name and type analysis, checks language rules and emits class files containing JVM bytecode and metadata. It can also run configured annotation processors. It does not execute application business code.

**Follow-ups:**
- What is the advantage of `--release 21`?
- Does compilation guarantee runtime class availability?

### Intermediate

**Q2. What happens after `java -cp out app.Main` starts?**
**Answer:** The launcher starts a JVM, locates `app.Main` on the class path, loads and verifies required classes, initializes classes, resolves the entry point and invokes `public static void main(String[])`. The JVM may then interpret or JIT-compile executed code.

**Follow-ups:**
- When do static initializers run?
- What is the difference between class loading and initialization?
- What does a JIT compile?

### Advanced / internal working

**Q3. Why can class loading succeed while initialization later fail?**
**Answer:** Loading creates a runtime representation from bytes or module data. Initialization is a separate phase that executes static fields and static initializers. A static initializer can throw `ExceptionInInitializerError`; later observers may receive `NoClassDefFoundError` for a class that is now known to be erroneous.

**Follow-ups:**
- Is a class necessarily initialized when loaded?
- How can static initialization deadlock or block startup?
- How should startup-time dependency checks be implemented?

### Scenario-based

**Q4. A Java 17 image is deployed a JAR compiled on Java 21. What is likely to fail?**
**Answer:** If it uses Java 21 class files, the Java 17 runtime can report `UnsupportedClassVersionError`. Compile with `--release 21` only if Java 21 is supported; for a Java 17 deployment, compile for Java 17 and ensure dependencies are compatible. A JVM cannot execute API or bytecode beyond its supported level by installing a jar alone.

**Follow-ups:**
- What about a Java 21 runtime executing Java 17 bytecode?
- How can CI prevent this drift?
- How would module/API incompatibilities differ?

### Production troubleshooting

**Q5. A service gets `NoClassDefFoundError` in production but starts in development. How do you investigate?**
**Answer:** Capture the exact missing class and cause. Compare packaged classes and dependencies, deployment class/module paths, overlapping library versions, packaging omissions and initialization failures. Then run the same launch command and JDK build in an equivalent environment; use the missing class and stack trace to distinguish packaging, classpath and initialization issues.

**Follow-ups:**
- How can the build distinguish `NoClassDefFoundError` and `ClassNotFoundException`?
- Why can dependency shading hide errors?
- What metadata should a build artifact publish?

### JIT

**Q6. Does JIT compilation make Java faster than interpretation from the first request?**
**Answer:** No. JIT compilation requires enough observed execution and runtime-specific warm-up; compilation itself has overhead. Frequently executed methods can become faster after optimization, but startup and short-lived workloads may not benefit. Measure latency distributions and sustained throughput on the target JDK.

**Follow-ups:**
- Is JIT compilation guaranteed by the Java specification?
- How can warm-up and tiered compilation affect benchmarks?
- Why can JIT itself introduce deoptimization?

## 11. Follow-up questions

| Main question | Likely follow-up | What interviewer is testing |
|---|---|---|
| What happens to Java source? | What does `javac --release` guarantee? | Compiler and target-release knowledge |
| What is bytecode? | Is bytecode platform-independent? | JVMS versus native/OS details |
| What is class loading? | How does loading differ from initialization? | Internal lifecycle precision |
| Why might startup fail? | How do you inspect class/module paths? | Production debugging |
| How does JIT help? | How would you benchmark it? | Avoiding implementation assumptions |

## 12. Interview-ready explanation

### 30-second answer

"Java source is compiled by `javac` into class files containing JVM bytecode. The `java` launcher starts a JVM and loads the entry class. The JVM verifies and resolves required classes, initializes static state, then executes bytecode, optionally JIT-compiling hot code to native code. Loading, initialization and JIT timing are separate JVM concepts, and implementation details vary."

### 2-minute answer

"The source lifecycle starts with `javac`: it parses, performs Java type checking and emits class files. `--release` makes a Java 21 build consistent in language, APIs and class-file target. The Java launcher starts a selected JVM and finds classes through the class path or named modules.

Loading reads the class representation. Verification checks structure and bytecode safety; resolution and preparation link symbolic references and allocate runtime representation. Initialization runs static fields and static initializers once, after superclass initialization. Then bytecode execution begins.

HotSpot or another JVM may interpret or JIT-compile hot regions. JIT thresholds and optimizations are implementation-specific, so they are not portable API behavior. Senior diagnosis requires separating compile-time errors, class-file version errors, runtime dependencies, class/module path issues and static initialization failures."

### Deep-dive answer

Explain source semantics through the JLS, class-file semantics through the JVMS and implementation behavior separately. `javac` resolves source, but bytecode symbolic references are later loaded and resolved by the JVM. Initialization ordering follows JVMS rules, while loading strategies depend on class loaders. JIT compilation uses runtime profile data and can be deoptimized; garbage collection and code compilation belong to the JVM implementation rather than the language specification.

For production, publish JDK vendor/build and target level, use reproducible builds, keep launch/module metadata, and test startup and steady-state behavior on the actual deployment image.

## 13. Quick revision

- Source → `javac` → class files/bytecode.
- Load → verify → prepare/resolve → initialize → execute.
- Loading and initialization are different.
- Class path serves the unnamed module; module path serves named modules.
- `--release 21` avoids accidentally compiling against newer APIs.
- JIT behavior and thresholds are implementation-specific.
- `UnsupportedClassVersionError`, `NoClassDefFoundError` and `ClassNotFoundException` have different meanings.
- Bytecode portability still requires a compatible runtime and compatible dependencies.

## 14. Practice tasks

- [ ] Explain the lifecycle without notes.
- [ ] Compile `HelloLifecycle.java` and run it with Java 21.
- [ ] Use `javap -c` to identify bytecode for `main`.
- [ ] Add a static initializer and explain the exact output.
- [ ] Produce a class-file version mismatch in a local test and explain the error.
- [ ] Compare class-path and module-path launch failures.
- [ ] Document JDK vendor/build, target release and launch command for a service.
- [ ] Explain JIT warm-up without inventing a fixed threshold.

## 15. References

| Source | What it verifies | Version / date checked |
|---|---|---|
| [Java Language Specification, Java SE 21](https://docs.oracle.com/javase/specs/jls/se21/html/) | Source type semantics and initialization concepts | Java SE 21, checked 2026-11-29 |
| [Java Virtual Machine Specification, Java SE 21](https://docs.oracle.com/javase/specs/jvms/se21/html/) | Class-file format, loading, linking and initialization | Java SE 21, checked 2026-11-29 |
| [Oracle Java 21 Documentation](https://docs.oracle.com/en/java/javase/21/) | Java SE 21 platform and tools | Java 21, checked 2026-11-29 |
| [Oracle `javac` specification](https://docs.oracle.com/en/java/javase/21/docs/specs/man/javac.html) | Compiler options including `--release` | Java 21, checked 2026-11-29 |
| [Oracle `java` specification](https://docs.oracle.com/en/java/javase/21/docs/specs/man/java.html) | Launcher options, class path and module path | Java 21, checked 2026-11-29 |
| [Oracle `javap` specification](https://docs.oracle.com/en/java/javase/21/docs/specs/man/javap.html) | Class-file disassembly and inspection | Java 21, checked 2026-11-29 |

## 16. Verification

- Class-file, loading, linking and initialization concepts follow the Java SE 21 JVMS/JLS.
- Java 21 language/API availability is assumed for code examples and `--release 21`.
- JIT thresholds, verification timing and bytecode optimization are implementation-dependent.
- Verified with Java 21.0.11 in the repository environment for compilation/run behavior.

## 17. Open questions / items to verify

- Vendor-specific JIT, verification or startup behavior should be verified against the deployed JVM implementation and build.
