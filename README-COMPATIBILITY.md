# Facebook Graph SDK 5.7.0 compatibility packaging

**Internal compatibility identifier: 5.7.0-patch1. This is NOT an official
Facebook release.** This independent local repository prepares an internally
maintained compatibility packaging; organizational ownership and canonical URL
must be approved before publication. No organization/remote is invented here.

Base: official facebook/php-graph-sdk 5.7.0, immutable commit
`2d8250638b33d73e7a87add65f47fabf91f8ad9b`.
All runtime PHP source files are unchanged. The full verified upstream source
archive content, license, copyright notices, namespace and autoload behavior
are preserved. Only composer.json metadata and these provenance documents differ.

Certified PHP8 target: **8.2.35 only**, not a general PHP8 support claim.
Requirement: `^5.4 || ^7.0 || 8.2.35`. Existing PHP5/7 declarations are retained;
targeted PHP7.4.33 backward tests passed. Runtime PHP8 deprecations remain.

`PHASE5B2_RESUMED_CERTIFICATION_REPORT.md` (hash in the JSON provenance) records
104 SDK assertions plus 53 actual-controller/model assertions with fake
transport. This is not live provider approval, security-advisory clearance or
deployment readiness. Scalar malformed Graph data retains the pre-existing
TypeError observed on PHP7.4.33 and PHP8.2.35; no runtime guard was added.

See `COMPATIBILITY-PROVENANCE.json`, `RUNTIME-SHA256SUMS` and
`UPSTREAM-SHA256SUMS`. The upstream checksum manifest describes the original
archive: its composer.json hash intentionally differs from compatibility
metadata. Runtime checksums verify unchanged PHP source.

Upstream license: **Facebook Platform**, retained verbatim in `LICENSE` and
source headers. Compatibility changes are only a version field and the narrowly
targeted PHP requirement; no runtime dependencies were added.

The local Git commit/tag is unsigned. No approved signing infrastructure was
provided. No publication/push or canonical remote is configured. Git identities
use an explicitly synthetic local preparation identity, not an organizational
maintainer claim. Fixed commit/tag dates and file hashes support reproduction.
Future canonical publication must preserve the reviewed commit/tag and provide
organization-approved ownership, immutable retrieval and applicable license
approval. Application repositories must not depend on a developer-local path.
