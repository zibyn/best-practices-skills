---
name: typescript-best-practices
description: TypeScript best practices for type modelling, runtime boundaries, naming, modules, and tests. Use when writing, reviewing, or refactoring `.ts` or `.tsx` code, when choosing between `type` and `interface`, handling `any`/`unknown`, validating external data, modelling variants with discriminated unions, or establishing project-wide TypeScript conventions. Do not use for styling or layout alone.
license: MIT
metadata:
  version: "1.0.0"
---

# TypeScript Best Practices

Opinionated, framework-neutral TypeScript conventions. The rules are defaults: explicit repository conventions, compiler settings, and configured linters take precedence.

## When to Apply

- Writing or modifying `.ts` / `.tsx` files
- Reviewing a TypeScript diff or pull request
- Modelling state, API payloads, or component props
- Choosing between `any`, `unknown`, assertions, and runtime validation
- Organizing modules, imports, or tests
- Establishing conventions for a new TypeScript project

## Workflow

1. Inspect the consuming repository's existing conventions, `tsconfig.json`, and lint configuration.
2. Let the repository's explicit conventions win over this guide.
3. Identify the primary topic and read only the matching reference.
4. Apply, review, or explain the conventions in context.
5. Leave deterministic checks to TypeScript, ESLint, and the formatter instead of restating them in prose.

## Core Rules

| Rule | Summary |
| --- | --- |
| Discriminated unions | Model mutually exclusive variants with a shared literal discriminant so impossible states cannot be represented. No optional-field bags. |
| Branded types | Brand primitives with `& { readonly __brand: "X" }` so they cannot be mixed up. Validate once at the boundary. A brand comes from a verifying type guard, never from `as`. |
| Constructive modelling | Build the shape so the illegal value cannot be constructed: `[T, ...T[]]` for non-empty, `[T, T][]` for even length, `start` plus `duration` for a range. |
| Simplest total type | Keep `T[]` while every operation on it stays total. Strengthen to `NonEmpty<T>` only where the loose type forces `!`, a cast, or a "should never happen" throw. |
| `unknown` over `any` | External data is `unknown`. Narrow it before use. `any` disables checking and spreads. |
| Schemas before guards | Before hand-writing a property-by-property type guard, use the repository's runtime schema library and infer the type from the schema. Do not add a new schema dependency for one guard. |
| No `as` casts | Cast only after the type system or a runtime schema has verified the claim. `satisfies` validates without widening. |
| Narrowing hierarchy | Discriminant switch > `in` operator > `typeof`/`instanceof` > user-defined type guard > `as`. |
| Type guards | A guard must verify the claim. A lying guard is worse than `as` because the bug hides behind a name that says it is safe. Name them `isX` or `hasX`. |
| Exhaustiveness | Inline `const _exhaustive: never = x;` in default arms so the compiler errors when a new variant is added. |
| Boundary validation | Parse where data crosses in, into a named domain type. `Record<string, unknown>` stops at that parse. Trust types inside. |
| Schema-derived types | Reach for `Pick`/`Omit`/`Parameters`/`ReturnType`/`Awaited`/`typeof` before declaring a new interface. Generate types from API, GraphQL, or database contracts when possible. |
| Inference first | Annotate when it narrows or documents a boundary; otherwise let TypeScript infer. Avoid redundant annotations. |
| Immutability | Prefer `Readonly` / `ReadonlyArray` and return new values instead of mutating inputs. |
| Object args | Pass objects, not long positional lists, so argument order is self-documenting. Skip on hot paths where allocation matters. |
| Real tests | Test observable behaviour, not implementation details. Prefer real primitives over mocks; mock only what cannot run locally. |

## Reference Routing

Read only the reference for the task's primary topic. Read multiple references only when the task substantively spans topics.

- [`references/type-system.md`](references/type-system.md) — strict type discipline: branded types, constructive modelling, boundary validation, schema-first parsing, no-cast policy, exhaustiveness. Takes precedence for narrowing `unknown` and removing assertions.
- [`references/types.md`](references/types.md) — type inference, immutability, `as const satisfies`, template literal types, `any` vs `unknown`, assertions, `type` vs `interface`, array syntax, type-only imports, and generated service types.
- [`references/discriminated-unions.md`](references/discriminated-unions.md) — modelling variants, required vs optional properties, application state, function arguments, and React props.
- [`references/functions.md`](references/functions.md) — single responsibility, purity, side effects, object arguments, required vs optional parameters, and return types.
- [`references/variables.md`](references/variables.md) — `const` assertions, enums vs literal unions, boolean flags, and `null` vs `undefined`.
- [`references/naming.md`](references/naming.md) — named exports, variables, booleans, constants, generics, acronyms, React naming, hooks, comments, and TSDoc.
- [`references/source-organization.md`](references/source-organization.md) — feature collocation, relative vs absolute imports, and frontend/backend project structure.
- [`references/react.md`](references/react.md) — component and hook APIs, props-to-state, component roles, data flow, state placement, and compound components.
- [`references/tests.md`](references/tests.md) — Arrange-Act-Assert, isolation, implementation details, mocking, test descriptions, and snapshots.

For React performance rules, use the `react-best-practices` skill. This skill covers TypeScript conventions; that skill covers rendering and data-fetching performance.

## Boundaries

- Do not reimplement deterministic TypeScript, ESLint, or formatting checks.
- Do not introduce unrelated conventions merely because this skill is active.
- Do not add a runtime schema, state, or data-fetching library just to satisfy a rule; use what the repository already trusts.
- Treat these conventions as defaults when the consuming repository is silent.
