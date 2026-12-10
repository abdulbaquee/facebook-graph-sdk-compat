# Facebook Graph SDK 5.7.0-patch3 local compatibility candidate

This is an internal metadata-only candidate, not an official Facebook release.
Derived from immutable compatibility release 5.7.0-patch2 at
`66d527edb89e1610a2ef755182f6f74daef96e4c`, based on upstream 5.7.0 at
`2d8250638b33d73e7a87add65f47fabf91f8ad9b`.

All 76 SDK runtime PHP files, license notices, dependencies and Composer autoload
mappings remain unchanged. Only composer.json, this document and compatibility
provenance differ from patch2. Historical PHP 5/7 declarations are preserved, not
newly certified. Scoped evidence covers exact PHP 8.1.2, 8.1.34, 8.2.35 and 8.3.33,
not all PHP 8.2/8.3 patch versions or comprehensive package/application compatibility.
The 8.1.2 test build is Ubuntu 8.1.2-1ubuntu2.28 (PHP_VERSION_ID 80102).

PHP requirement: `^5.4 || ^7.0 || 8.1.2 || 8.1.34 || 8.2.35 || 8.3.33`.

Retained offline certification passed 104 SDK/wrapper assertions and 53 actual legacy
Facebook/Instagram controller/model assertions per runtime, including app2
initial linking, relinking and reauthentication. HTTP and persistence boundaries
use synthetic fixtures only. Machine-readable outcomes are in compatibility
provenance. Historical evidence identifier: facebook-sdk-patch2-local-20261029.
Accepted PHP 8.3.33 evidence identifier: facebook-sdk-php833-certification-20261210;
report: H-03-20261210-DEP2A-EXEC3.md. That exact patch2 runtime passed 84/84 scoped
lint checks, 104/104 SDK and 53/53 consumer assertions, with 172 SDK and 108 consumer
known deprecation events and zero new/unclassified diagnostics. The 84 lint targets
include 76 SDK runtime files, five consumer files and three certification assets.
Evidence manifest SHA-256:
`90b4d833ec15420366d4b2409a15614cc3cd1671bcb6fdb7880a907145a28569`.
No runtime certification was repeated for this metadata-only candidate.

Existing deprecations and malformed scalar Graph-data TypeError are retained.
This is not native HTTP/TLS, remote Apache/New Relic, browser OAuth, provider
acceptance, database, deployment or security certification. The separate
AgencyPlatform fixture discrepancy is not changed. The Facebook Platform license
is preserved verbatim. Previous certification evidence remains immutable.

This isolated local candidate remains unstaged, uncommitted, untagged and
unpublished. Composer recognition, clean-install/platform verification on exact
PHP 8.2.35 and 8.3.33, private publication and any consumer manifest/lockfile change
require separate authorization. No Composer command or install was run here;
the prior patch2 constraint still excludes PHP 8.3.33, and this candidate is not
an installed release. Do not move existing tags or use a developer-local path
dependency in a deployment lockfile. RUNTIME-SHA256SUMS and UPSTREAM-SHA256SUMS
remain the original immutable source manifests.
