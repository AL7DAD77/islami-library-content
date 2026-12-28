# Content and redistribution policy

This repository is a **content-only** repository for the Islami app's downloadable library.

## Strict separation
- Do not add application source code, build output, app configuration, credentials, access tokens, environment files, customer data, or private project files.
- The app source repository remains separate and private. This repository does not need access to it.
- Only public metadata and files explicitly cleared for redistribution belong here.

## Book admission checklist
A book may be added to the public manifest only after all of the following are verified for the exact digital copy/edition:
1. The rights holder and edition are identified.
2. The license or written permission explicitly allows hosting and redistribution of the file.
3. Any attribution, non-commercial, share-alike, or other license conditions are recorded and can be met.
4. The actual file is complete and readable.
5. The file's byte size and SHA-256 digest are independently calculated and checked.
6. The HTTPS download URL is publicly accessible without GitHub authentication.

A tool, extractor, database, or catalog license does **not** automatically license the books it contains. A disclaimer does not create redistribution rights.

## Manifest rules
- `manifest.json` is the only published catalog entry point.
- An empty `books` array means no downloadable books have been approved yet. Do not add placeholder books or fabricated download links.
- Each listed book must have a license status of `approved` and `redistributionAllowed: true` before the app is allowed to offer its files.
- Every file part must include an HTTPS URL, exact byte size, media type, and SHA-256 digest.
- Keep large books split into manageable, complete parts; never label a partial set as a complete book.

## Integrity and security
- Never commit secrets or private repository references.
- Review every change before publishing because this repository is public.
- Use HTTPS only for downloadable files.
