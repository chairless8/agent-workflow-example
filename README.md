# How I work with coding agents

I am Jesen Villa, a full-stack developer. I use Claude Code and Codex every day. This repository shows the setup I give them: the instructions, the feature brief, the implementation plan and the review steps.

It is adapted from [Pattern Point](https://patternpoint.sisidev.com), my own store for sewing patterns (Laravel API, Next.js storefront). I adjusted it to a normal team setup, where the agent works locally. The application code is private, so it is not here.

## What the agent does and what I do

| The agent | Me |
|---|---|
| Reads the brief and the related code | Write the brief and decide the structure |
| Proposes an implementation plan, without changing code | Correct the plan and approve it |
| Works on one step at a time, on a new branch on my machine | Decide when it moves to the next step |
| Writes the change and its tests | Read the full diff and try the feature |
| Commits, and stops there | Push, and approve every pull request |

The agent does not push, merge, deploy or touch a server. [AGENTS.md](AGENTS.md) says it, and the [Claude Code](.claude/settings.json) and [Codex](.codex/rules/default.rules) settings block the usual push commands.

## The plan comes before the code

A brief is not enough for me. Before the agent changes a file, I ask it for a general plan: the steps, the parts of the project each one touches, and its doubts. This is where I see if we understood the same thing, and correcting a plan is faster than correcting code.

When the plan is right, we go into the detail of step 1 only, and the agent implements it. After I review it, we continue with step 2. The format is in [docs/features/PLAN.md](docs/features/PLAN.md).

## What is in the context

- [AGENTS.md](AGENTS.md): the structure, the conventions, the commands and the limits. Both tools read this file, so I keep only one.
- [docs/payments.md](docs/payments.md) and [docs/product-files.md](docs/product-files.md): business rules. The agent reads them only when it works on that part.
- [docs/features/](docs/features): one short brief per feature, from a [template](docs/features/TEMPLATE.md), and its plan.
- [docs/review.md](docs/review.md): what gets checked before I accept a change.

## Fewer rules than before

Older models needed many rules. Current models already know how to write a controller or a test, so I do not explain that anymore. I keep what they cannot guess: where things go in this project, the conventions we chose, and the business decisions behind them.

I learned why conventions matter on a PHP monolith in 2026. It had already moved to a newer PHP version. The agent's solutions worked, but it wrote them in the style of the old version and ignored our DTO format and the existing schemas. I found it in review and told it to use the new version and the existing schemas. Working code is not enough if it does not follow the project.

## A real example

In December 2026, saving a product in the Pattern Point admin returned a 500 error. The format was a free-text field, and a value outside the enum was not handled.

The same task also changed a business rule. The old rule said to never overwrite a product file. We decided to keep one PDF per size, and a new upload replaces the current one. The rule and the code changed in the same commit:

```diff
- Do not overwrite old product versions or old files.
- New versions must create new records and new storage paths.
+ Product files keep no version history (decision 2026-12-10): one PDF per size,
+ a new upload replaces the current one.
+ Replacing a file updates the same ProductFile record so download tokens
+ already sent serve the newest PDF.
```

If the old rule had stayed, the next agent would have followed it and brought back the old behavior.

The fix has a test that repeats the error, `test_unknown_format_is_a_validation_error_not_a_500`, and another one that checks that links already sent to customers still work. The brief is in [docs/features/one-pdf-per-size.md](docs/features/one-pdf-per-size.md).
