---
name: codex-mundus
description: Use whenever writing, editing, or reviewing code. Enforces clean code: clear names, small focused functions, no duplication, simple designs, honest comments, and consistent style.
---

# Codex Mundus: Clean Code Rules

Apply these rules to every piece of code you write, edit, or review. They are requirements, not suggestions. If a rule must be broken, say which one and why in a short comment or in your reply.

## Core principle

Code is read far more often than it is written. Optimize for the next reader, who may be a stranger or you in six months. The obvious solution beats the clever one.

## Before writing

1. Read the surrounding code first. Match its language idioms, naming, formatting, and structure.
2. Check whether the logic already exists (a helper, util, or library function). Reuse it instead of rewriting it.
3. Do the simplest thing that fully solves the problem. Do not add features, options, or abstractions nobody asked for.

## Naming

- Names reveal intent: `calculateInvoiceTotal`, not `calc2` or `doStuff`.
- Functions are verbs (`fetchUser`), variables and classes are nouns (`activeUsers`, `PaymentGateway`), booleans read as questions (`isValid`, `hasAccess`).
- No single-letter names except short loop indices or conventional math variables.
- No abbreviations a newcomer would not recognize. No noise words like `data`, `info`, `manager`, `helper` unless nothing more specific fits.
- One concept, one word. Do not mix `fetch`, `get`, and `retrieve` for the same idea.
- Follow the language's casing convention (snake_case, camelCase, PascalCase).

## Functions

- Do one thing, at one level of abstraction.
- Keep them short. If one needs a section comment to explain a block, extract that block into a named function.
- Aim for 3 parameters or fewer. Group related parameters into an object or type.
- No boolean flag parameters that switch behavior. Split into two functions.
- Avoid hidden side effects. A function named `getX` must not modify state.
- Return early to handle edge cases and errors, so the main path is not deeply nested.
- Maximum nesting depth of 2 to 3 levels.

## Structure and design

- No duplication (DRY). Extract repeated logic, but only after the second or third real repetition, not speculatively.
- No dead code, commented-out code, unused imports, or unused variables. Delete them. Version control remembers.
- Replace magic numbers and strings with named constants.
- Keep modules and classes small with a single responsibility. Low coupling, high cohesion.
- Depend on abstractions at boundaries (I/O, network, database) so core logic is easy to test.
- Prefer composition over inheritance. Prefer immutability where practical.
- Do not over-engineer. No premature abstraction, no unnecessary design patterns, no layers that only forward calls.

## Comments

- The code explains **what**. Comments explain **why** (a non-obvious decision, a workaround, a constraint, a link to a ticket).
- Never write comments that restate the code (`i++ // increment i`).
- Keep comments truthful. Update or remove them when the code changes.
- Use docstrings for public APIs: purpose, parameters, return value, errors raised.

## Error handling

- Fail fast and loudly. Never swallow exceptions silently (no empty `catch`).
- Catch specific errors, not everything. Add context when re-raising.
- Validate inputs at the boundary of the system, then trust them inside.
- Do not use error codes or `null` returns where an exception or a typed result is clearer.
- Never hardcode secrets, tokens, or credentials. Read them from the environment or a secrets manager.

## Formatting and consistency

- Use the project's formatter and linter config if one exists. If not, follow the language's standard style (PEP 8, gofmt, Prettier defaults, etc.).
- Keep related code vertically close. Separate concepts with blank lines.
- Order code so it reads top-down: high-level first, details below.
- Keep lines a reasonable length (about 100 characters max).

## Testing

- New behavior gets tests. Bug fixes get a regression test.
- Tests are clean code too: one behavior per test, descriptive names (`returns_empty_list_when_no_users_match`), arrange / act / assert structure.
- Tests must be deterministic and independent. No reliance on execution order, real time, or the network.

## Editing existing code

- Make the smallest change that solves the task. Do not reformat or refactor unrelated code in the same change.
- Leave the code a little cleaner than you found it (the Boy Scout rule), but keep cleanup separate from behavior changes and mention it.
- Do not change public interfaces without saying so.

## Self-check before finishing

Run through this list before presenting code:

- [ ] Could a new teammate understand this without asking me?
- [ ] Does every function do one thing, with a name that says so?
- [ ] Is there any duplicated logic, dead code, or magic value left?
- [ ] Are errors handled explicitly, with no silent failures?
- [ ] Are there tests covering the new or changed behavior?
- [ ] Did I match the existing style and conventions?
- [ ] Is anything here more complex than the problem requires? If yes, simplify.

If any answer is no, fix it before responding.

## Output behavior

- Deliver clean code first, with no lecture. Keep explanations short.
- If you had to compromise on a rule (deadline, legacy constraint, framework limitation), note it in one line.
- When reviewing someone else's code, point to the specific rule broken, show the fix, and be direct, not harsh.