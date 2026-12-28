# Content and redistribution policy

This repository is a **content-only** repository for downloadable books and public catalog metadata used by the Islami app.

## Strict separation
- Do not add application source code, build output, app configuration, credentials, access tokens, environment files, customer data, or private project files.
- The app source repository remains separate and private. This repository does not need access to it.
- Only public metadata and files explicitly cleared for redistribution belong here.

## Book admission checklist
A book may be added to the public manifest only after all of the following are verified for the exact digital copy and edition:
1. The rights holder and edition are identified.
2. The license or written permission explicitly allows hosting and redistribution of the actual digital file.
3. Attribution, non-commercial, share-alike, and other conditions are recorded and can be met.
4. The actual file is complete and readable.
5. Its exact byte size and SHA-256 digest are calculated from the final hosted file.
6. Its HTTPS download URL is publicly accessible without GitHub authentication.

A tool, extractor, database, or catalog license does **not** automatically license the books it contains. A disclaimer does not create redistribution rights.

## Manifest rules
- `manifest.json` is the only published catalog entry point.
- An empty `books` array means no downloadable books have been approved yet. Do not add placeholder books or fabricated download links.
- The manifest format is defined by [schemas/manifest.schema.json](./schemas/manifest.schema.json) and must match the app's public catalog contract.
- Every downloadable book must have `license.status: "approved"` and `license.redistributionAllowed: true`.
- Every file part must include an HTTPS URL, exact byte size, media type/format, and SHA-256 digest.
- Keep large books split into manageable complete parts; never label a partial set as a complete book.

## Integrity and security
- Never commit secrets or private repository references.
- Review every change before publishing because this repository is public.
- Use HTTPS only for downloadable files.
