# Content and redistribution policy

This repository is a **content-only** repository for downloadable books and public catalog metadata used by the Islami app.

## Strict separation
- Do not add application source code, build output, app configuration, credentials, access tokens, environment files, customer data, or private project files.
- The app source repository remains separate and private. This repository does not need access to it.
- Only public metadata and files explicitly cleared for redistribution belong here.

## Reading access versus redistribution
- A reader's lawful access to a book is distinct from the app operator's permission to host and redistribute a copy.
- A book may include an HTTPS `readingUrl` to its legitimate publisher, library, or rights-holder page even when redistribution is not approved. The app opens that source; it does not copy or mirror the file.
- Users may import their own locally held PDF files into the in-app reader. Imported files stay on the user's device and are never uploaded to this repository.
- Do not bypass paywalls, access controls, DRM, or source-site restrictions.

## Book admission checklist for app-hosted downloads
A book may be offered for download from this repository only after all of the following are verified for the exact digital copy and edition:
1. The rights holder and edition are identified.
2. The license or written permission explicitly allows hosting and redistribution of the actual digital file.
3. Attribution, non-commercial, share-alike, and other conditions are recorded and can be met.
4. The actual file is complete and readable.
5. Its exact byte size and SHA-256 digest are calculated from the final hosted file.
6. Its HTTPS download URL is publicly accessible without GitHub authentication.

A tool, extractor, database, or catalog license does **not** automatically license the books it contains. A disclaimer does not create redistribution rights.

## Manifest rules
- `manifest.json` is the only published catalog entry point.
- An empty `books` array means no downloadable books are currently listed. Do not add placeholder books or fabricated download links.
- `readingUrl` is a source link for direct reading/access; it is not a redistribution grant.
- The manifest format is defined by [schemas/manifest.schema.json](./schemas/manifest.schema.json).
- Every repository-hosted downloadable book must have `license.status: "approved"` and `license.redistributionAllowed: true`.
- Every file part must include an HTTPS URL, exact byte size, format, and SHA-256 digest.
- Never label a partial set as a complete book.

## Integrity and security
- Never commit secrets or private repository references.
- Review every change before publishing because this repository is public.
- Use HTTPS only for reading and download URLs.
