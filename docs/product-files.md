# Product files

- One PDF per size. A new upload replaces the current one. There is no version history. (Decision 2026-12-10.)
- Replacing a PDF updates the same `ProductFile` record, so links already sent open the newest file.
- Save the new file first and delete the old one after. A failed upload must not lose the current PDF.
- The size is stored in `product_files.size`. Do not guess it from the file name.
- Files are private. Customers download them with a token that expires and has a download limit.
- To resend an order, create new tokens. Do not extend the old ones.
