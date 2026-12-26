# Plan: one PDF per size

This plan was written for this example, from the commits and tests of the real change.

**Understanding.** The admin chooses the format and sizes from fixed options and uploads one PDF per size. A new PDF replaces the current one, and links already sent to customers keep working. A wrong value shows a message, not a 500.

**Steps.**

| Step | What changes | Where | How it is checked |
|---|---|---|---|
| 1 | Validate format, difficulty and sizes against their enums | Form Requests, admin form | An unknown format returns a validation error |
| 2 | A new upload replaces the PDF of that size in the same record | `ProductFileService`, rules in `docs/` | The old token still points to the record, the old PDF is gone |
| 3 | Store the size in the database | Migration, `ProductFile`, `ProductFileService` | The size is read from the column, not from the file name |
| 4 | Show the sizes that have no PDF | Admin product list | The list shows the warning |

**Risks.** Download links already sent to customers. Files saved before the size column exists.

**Doubts.** Should old versions be kept? Answer: no, one PDF per size (2026-12-10).

## Step 1 in detail

1. Write the test that saves a product with an unknown format. It fails with a 500.
2. Add the letter-size format to `ProductFormat`.
3. Use `Rule::enum()` in the store and update requests.
4. Change the text fields to selects that read their options from the enums.
5. Run the new test, then the full suite.
