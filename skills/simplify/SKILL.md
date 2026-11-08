---
name: simplify
description: Subtraction-first refactor for human readability — remove surface area, prefer boring code, optimize for the next reader
compatibility: opencode
---

Looking at the code, simplify it for the human who has to read it next. The bar is not "is this clever" or "does this follow a pattern" — it is "could a tired teammate understand this in thirty seconds?" When in doubt, delete.

**The primary directive: subtract.** This skill is biased even harder toward removal than `/refactor`. A change that adds lines, options, parameters, or abstractions is justified only when it removes more cognitive load than it introduces. Net-zero is a yellow flag; net-positive is a red flag.

> [!NOTE]
> **This skill vs `/refactor` and `/ship-simplify`:** `/refactor` covers full engineering excellence (SOLID, purity, reliability, DDD). `/simplify` is narrower and more aggressive: it optimizes specifically for human readability and minimal surface area, and it actively removes things `/refactor` would leave alone (rarely-used parameters, speculative abstractions, defensive code with no real caller, unused configurability). For autonomous GitLab-tracked looping that picks up backlog issues and applies these rules while implementing, use `/ship-simplify`.

> [!NOTE]
> **When NOT to use:** Don't use to add features — this skill only subtracts and reshapes. Don't use on a public library API where the surface area is contractual to external consumers (a flag with two callers in one repo is fair game; an exported function with thousands of downstream users is not). Don't mix simplification with feature work — separate the diffs.

> [!TIP]
> **Effort:** Single function or file → XS. Module-level surface reduction → S–M. If the simplification turns into a redesign, stop and reassess scope rather than expanding mid-session.

## Protocol

1. Read the relevant files. Read the call sites of any function or option you might remove — surface area lives at the boundary.
2. State the candidate subtractions with one-line rationales — then apply them in the same response. Do not pause for confirmation on individual deletions.
3. After every change, ask: did anything else just become redundant? Sweep again.
4. Verify behavior is preserved (run tests if present). Do not change observable behavior.

---

## The readability lens

Each of these is a question to ask out loud while reading the code. A "no" is a finding.

### Cognitive load

- Could a tired teammate understand this function in thirty seconds without scrolling?
- Does each name say what the thing _is_, not how it's implemented?
- Are there fewer than ~3 levels of nesting? Fewer than ~5 parameters?
- Does control flow read top-to-bottom, with the happy path on the left margin?

### Surface area — every flag, parameter, and exported symbol is a tax

- **Unused parameters and options** — delete them; if they were planned for the future, delete them harder
- **Single-caller indirection** — inline a function called from exactly one place unless the name is materially clarifying
- **Speculative abstractions** — interfaces with one implementation, factories that wrap a single constructor, base classes with one subclass
- **Configurability with no real demand** — a flag with two callers, both passing `true`, is not configurability
- **Exported symbols nobody outside the file uses** — make them private
- **Re-exports and barrel files** that exist only to flatten import paths — usually net-negative once IDE jump-to-definition exists

### Boring is good

- Standard library before clever utility
- Inline expression before named helper, when the inline is shorter and clearer
- One obvious way to do something, not three equivalent ways
- Plain data over wrapper objects when the wrapper does nothing
- Direct call over event/subscription when there is exactly one listener

### Defensive code with no real caller

- Null checks for arguments the type system already guarantees
- `try/catch` that catches and rethrows unchanged
- Validation duplicated at three layers when one is sufficient
- `// in case X` comments where X cannot actually happen

### Comments and naming

- Delete comments that restate the code
- Delete commented-out code — `git log` is the archive
- Rename anything whose current name forced a comment to exist
- Replace clever names with boring ones (`getUserById` beats `fetchUserRecord` beats `lookupPersonEntity`)

---

## What stays

Subtraction is not vandalism. Keep:

- Public API contracts that real external consumers depend on
- Comments that explain _why_ a non-obvious choice was made
- Defensive code at trust boundaries (untrusted input, network edges)
- Abstractions with three or more real implementations
- Tests that assert behavior — even if they look redundant, they describe intent

When unsure whether something is load-bearing, search for callers. If the search is empty, it isn't.

---

## Stopping condition

When running in a loop, stop scheduling further invocations when a full pass over the target produces no further subtractions: every name is boring and accurate, every parameter has a real caller, every abstraction has earned its place, and the next reader would not stumble. A pass that finds nothing to remove is the signal — that is success, not stall.

Emit this exact phrase so a loop runner recognizes it:

> **Loop exit:** Nothing left to subtract — code is as small and readable as it can honestly be. Stopping.
