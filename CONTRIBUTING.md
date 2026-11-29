# Content Workflow and Contribution Rules

## Standard workflow

1. Identify the topic in `BOOK_STRUCTURE.md`.
2. Read the target file and directly related references.
3. Clarify scope if multiple chapters may be affected.
4. Make the smallest coherent change.
5. Check accuracy, links, code blocks and formatting.
6. Update status only when justified.
7. Add a changelog entry for meaningful changes.
8. Review the Git diff before committing.

## Suggested AI request

```text
ACTION: UPDATE
TOPIC ID: COL-006
TARGET: HashMap internals
REQUEST: Add detailed resizing and treeification explanations.
DEPTH: Senior level
CONSTRAINTS:
- Preserve existing material.
- Avoid duplicating hashCode/equality explanations; link to JF-006 and JF-007.
- Use Java 21 as the coding baseline.
- Verify implementation-specific claims against relevant OpenJDK source.
DELIVERABLE:
- Update only the relevant topic file and changelog.
- Report files changed and unresolved verification.
```

## Review checklist

- [ ] Correct topic ID and canonical file
- [ ] No duplicate canonical explanation
- [ ] Java version clearly stated
- [ ] Specification guarantees separated from implementation details
- [ ] Code is complete and plausibly compilable
- [ ] Edge cases and trade-offs included
- [ ] Complexity stated where relevant
- [ ] Interview questions and follow-ups included
- [ ] Credible references included
- [ ] Obsidian links resolve
- [ ] Changelog updated when appropriate

## Git commands

```bash
git status
git diff
git add .
git commit -m "docs: explain HashMap resizing"
git push
```
