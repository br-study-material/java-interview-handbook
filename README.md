# Java Interview Handbook

A living, senior-level interview preparation knowledge base for a Java developer with 7–8 years of experience.

## Source of truth

This Git repository is the canonical source. Markdown is the content format, Obsidian is the reading/navigation interface, and GitHub provides remote storage and version history.

## Start here

- [[BOOK_STRUCTURE|Master syllabus and topic registry]]
- [[AI_INSTRUCTIONS|AI authoring and editing rules]]
- [[CONTRIBUTING|Content workflow and quality gates]]
- [[PROGRESS|Progress tracker]]
- [[CHANGELOG|Change history]]
- [[GLOSSARY|Technical glossary]]

## How to use

1. Clone this repository.
2. Open the cloned folder as an Obsidian vault.
3. Read `AI_INSTRUCTIONS.md`.
4. Use `BOOK_STRUCTURE.md` to locate the canonical file for a topic.
5. Create or update one focused topic at a time using `templates/TOPIC_TEMPLATE.md`.
6. Review the Git diff before committing.

## Content standards

- Primary coding baseline: Java 21 LTS.
- Explain foundations, internal working and senior-level trade-offs.
- Distinguish Java specification/API guarantees from OpenJDK implementation details.
- Prefer official specifications, API documentation and source code.
- Keep one concept or closely related concepts per Markdown file.
- Update existing content incrementally; do not regenerate unrelated chapters.
- Never commit secrets, employer source code or confidential material.

## Folder map

`00-interview-foundation/` · `01-java-fundamentals/` · `02-oop-and-language-design/` · `03-core-java-apis/` · `04-collections-framework/` · `05-java-modern-features/` · `06-exception-handling/` · `07-concurrency-and-multithreading/` · `08-jvm-memory-and-gc/` · `09-io-nio-and-serialization/` · `10-reflection-annotations-and-generics/` · `11-design-principles-and-patterns/` · `12-spring-framework-and-spring-boot/` · `13-spring-web-security-and-data/` · `14-hibernate-jpa-and-transactions/` · `15-sql-and-databases/` · `16-microservices-and-distributed-systems/` · `17-kafka-and-messaging/` · `18-redis-and-caching/` · `19-system-design/` · `20-testing-and-code-quality/` · `21-cloud-devops-and-observability/` · `22-dsa-and-coding/` · `23-senior-engineer-scenarios/` · `24-mock-interviews/`

## Obsidian

Open the repository folder as a vault. Enable the built-in Backlinks, Outgoing links and Templates plugins if useful. No community plugin is required.

## Git workflow

```bash
git status
git diff
git add .
git commit -m "docs: add HashMap resizing explanation"
git push
```
