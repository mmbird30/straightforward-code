---
name: straightforward-code
description: Write, refactor, or review readable application code with explicit control flow, domain names, and minimal indirection. Use when implementing features, fixing bugs, or simplifying a diff, especially for Go services, state transitions, response mapping, and batched data access.
---

# Straightforward code

Write code a maintainer can follow from the entry point through the result. Adapt these decisions to the language and the surrounding project.

## Shape the change

- Read an adjacent implementation and its callers. Fix the behavior where it is decided. A missing response field belongs in the existing mapping. A new precondition belongs next to the operation it guards.
- Keep the routine path visible in execution order. Load what the operation needs, handle its failure, check the business conditions, then write or return the result. Use an early return or a loop `continue` when that ends the case and reduces nesting.
- For several alternatives of one known state or type, use the language's ordinary `switch` or equivalent. Name domain states where the code makes decisions. Give asymmetric branches separate bodies when that makes the business difference easier to see.
- Group adjacent lines by purpose. Keep related fields in one named-field construction, use the project's formatter and give temporary values names that reveal what they contain. Use comments to explain business rules or ordering constraints the code cannot express on its own.

## Keep the data flow visible

- At a boundary, show the fields that make up the response or write. Preserve contractual zero values, empty collections and defaults. Prefer explicit field assignments when the reader needs to see where the values came from.
- When multiple rows need related data, fetch the needed records together if the existing API supports it, index by the lookup key, then build the result in input order. Handle a missing lookup according to the caller's contract.
- Keep failure handling next to the operation that can fail. Preserve the distinction between absent data, an invalid request and a failed operation. Keep dependent writes behind the checked prerequisites and use the project's existing atomic operation when they must succeed together.

## Choose the smallest useful abstraction

- Start with a direct call to an existing API. Keep a one-use assignment, guard, or short mapping at its call site when extracting it would make the reader jump for details.
- Extract a named helper when it owns a cohesive rule, a genuine repeated mechanism, or a resource lifecycle. Keep the varying data close to its caller. For example, two report formats can assemble their own fields and share the code that opens, fills and writes the template.
- Before finishing, read the diff in execution order. Look for avoidable nesting, wrapper-only helpers, opaque conditions and unrelated edits. Keep the lines that make an important constraint, failure or response field clear.

Read [examples.md](references/examples.md) when choosing between a local change and an abstraction, or when the code mixes a batch lookup with response construction.
