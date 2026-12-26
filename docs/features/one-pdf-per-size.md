# One PDF per size

This brief was written for this example, from the commits and tests of the real change.

**Problem.** Saving an edited product can return a 500 error when the format is not in the enum. Each upload also creates a new version of the file, and it is not clear which PDF the customer receives.

**Result.** The admin selects the format and the sizes from fixed options, and uploads one PDF for each size. A wrong value shows a message in the form.

**Decisions.** One PDF per size, without version history (2026-12-10). This replaces the rule "never overwrite existing product files", so update that rule in the same commit.

**Existing code to use.** `ProductFileService` for storage. The `Size`, `ProductFormat` and `Difficulty` enums for the options and the validation.

**Out of scope.** Checkout, emails and the public API response.

**Checks.**

- An unknown format returns a validation error, not a 500.
- A new PDF for size S replaces the current one and keeps the same record.
- A download token created before the replacement still points to that record.
- The old PDF is deleted only after the new one is saved.
- A product with a size that has no PDF shows a warning in the list.

**Plan.** A general plan for this feature is in [one-pdf-per-size-plan.md](one-pdf-per-size-plan.md).

**Open questions.** What happens with files saved before this change? Answer: take the size from the old file name once, in the migration.
