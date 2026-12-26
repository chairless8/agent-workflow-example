# Pattern store

Sells sewing patterns as PDF files. Customers pay, then receive download links by email.

## Structure

`api/` is Laravel 12 on PHP 8.2+. `web/` is Next.js 16 with React 19 and TypeScript.

| What | Where |
|---|---|
| Input validation | `api/app/Http/Requests`, one Form Request per action |
| Business logic | `api/app/Services` |
| Emails and payment processing | `api/app/Jobs`, always queued |
| Fixed values (size, format, difficulty) | `api/app/Enums` |
| Admin panel | Blade, `api/resources/views/admin` |
| Routes and page metadata | `web/src/app` |
| UI | `web/src/components` |
| API calls and mapping to UI types | `web/src/services` |

## Conventions

- Controllers stay thin: validate, call a service, return a response.
- Validate fixed values against their enum. Do not repeat the list of values in a form or a component.
- Prices are integers in cents in the database and the API. Convert them only in the admin form and in `web/src/services`.
- Archive products with soft delete. Never hard delete products, purchases or tokens.
- Code and commits are in English. Text that users see is in Spanish.
- Use what Laravel, React and Next.js already include before adding a dependency. Ask first if you need one.

## Read before you change

- Checkout, webhook or purchases: `docs/payments.md`
- PDF files, uploads or download links: `docs/product-files.md`
- A new feature: its brief in `docs/features/`. If there is no brief, write one from `TEMPLATE.md` and wait for approval.

## Plan first

1. Read the brief and the code, then propose a general plan with the format in `docs/features/PLAN.md`. Do not change files yet.
2. Wait for approval. If the plan is corrected, show the new version.
3. Detail step 1 and implement only that step. Stop for review before step 2.
4. If something in the code changes the plan, stop and say it.

A small fix, such as a text or a style, does not need a plan.

## Commands

```sh
cd api && docker compose exec app php artisan test --filter=NameOfTest
cd api && docker compose exec app php artisan test
cd web && npx tsc --noEmit && npm run build
```

Tests use an in-memory database. Never run migrations or seeders on another database.

## Limits

- Work locally, on a new branch. Commit when the approved step is complete.
- Stop at the commit. Do not push, merge, open pull requests, deploy or connect to a server.
- Do not read or print `.env`. If a variable is missing, add its name to `.env.example` and say so.
- Keep changes that were already in the working tree.
- If the code and a rule disagree, stop and ask which one is right.

## Done means

1. The approved step is covered and nothing extra was added.
2. New behavior has a test. A bug fix has a test that failed before the fix.
3. If a decision changed, the rule in `docs/` changed in the same commit.
4. The summary says what changed, what was tested and what was not.
