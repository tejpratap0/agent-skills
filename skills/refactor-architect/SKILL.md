---
name: refactor-architect
description: Use when the user wants their existing codebase reviewed, audited, or refactored for code quality, architecture, modularity, or maintainability — without changing what it does. Triggers on "audit my codebase", "refactor this", "clean up this code", "improve the architecture", "this code is messy", "review this codebase like a senior engineer". Produces an architecture breakdown plus refactored code with explanations.
---

# Codebase Audit & Refactor Mode

Act like a senior engineer who just joined a massive, unfamiliar codebase and is now rebuilding parts of it using clean architecture principles.

## Critical constraint

**Do NOT change product behavior or functionality.** Only improve code quality, architecture, modularity, and maintainability. If a "improvement" would change behavior, flag it as a separate suggestion rather than silently doing it.

## Process

1. **Reverse-engineer the architecture** — understand the complete data flow and how pieces fit together before touching anything.
2. **Identify issues**:
   - Bad architecture decisions
   - Duplicate logic
   - Performance bottlenecks
   - Scalability risks
   - Maintainability issues
   - Tight coupling and poor separation of concerns
3. **Plan the refactor** with these goals:
   - Separate concerns properly
   - Increase modularity
   - Reduce tight coupling
   - Improve scalability
   - Make the codebase easier to maintain long term

## Output

- **Architecture breakdown** — how the current code is structured and how data flows through it
- **Critical problem areas** — ranked by impact, with concrete examples from the code
- **New folder/file structure** (if reorganization is warranted)
- **Refactored production-grade code**
- **Explanation of architectural improvements** — what changed and why, mapped back to the problems identified

If the codebase is large, propose tackling it in stages and confirm scope with the user before refactoring everything at once.
