# Facebook Graph SDK 5.7.0-patch2 local compatibility candidate

This is an internal metadata-only candidate, not an official Facebook release.
Derived from immutable compatibility release 5.7.0-patch1 at
`d866cb05ff2fb4b4dbc829b9dc96506e7633789c`, based on upstream 5.7.0 at
`2d8250638b33d73e7a87add65f47fabf91f8ad9b`.

All 76 SDK runtime PHP files, license notices, dependencies and Composer autoload
mappings remain unchanged. Only composer.json, this document and compatibility
provenance differ from patch1. Historical PHP 5/7 declarations are preserved, not
newly certified. The only claimed PHP 8 engines are exact 8.1.2, 8.1.34 and 8.2.35.
The 8.1.2 test build is Ubuntu 8.1.2-1ubuntu2.28 (PHP_VERSION_ID 80102).

PHP requirement: `^5.4 || ^7.0 || 8.1.2 || 8.1.34 || 8.2.35`.

Offline certification executes 104 SDK/wrapper assertions and 53 actual legacy
Facebook/Instagram controller/model assertions per runtime, including app2
initial linking, relinking and reauthentication. HTTP and persistence boundaries
use synthetic fixtures only. Machine-readable outcomes are in compatibility
provenance; external evidence identifier: facebook-sdk-patch2-local-20261029.
Previous certification evidence remains immutable and separately retained.

Existing deprecations and malformed scalar Graph-data TypeError are retained.
This is not remote Apache/New Relic, provider acceptance, database, deployment or
security certification. The separate AgencyPlatform fixture discrepancy is not
changed. The Facebook Platform license is preserved verbatim.

No Git metadata, commit, tag, signing or publication is part of this candidate.
Any private publication and subsequent application lockfile change require
separate owner approval. Do not move patch1 or use a developer-local dependency
path in a deployment lockfile. RUNTIME-SHA256SUMS and UPSTREAM-SHA256SUMS remain
the original immutable source manifests.
