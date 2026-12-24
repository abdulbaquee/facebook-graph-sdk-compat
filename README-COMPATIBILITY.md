# Facebook Graph SDK 5.7.0-patch4 compatibility

This private, metadata-only compatibility candidate is based on `5.7.0-patch3`
(`9983eca89454ed41fa8a3a399a4ca3f2867308dc`). It is not an official Facebook release.
The SDK runtime, dependencies, autoload mappings, and Facebook Platform license
are unchanged.

**Composer PHP requirement:** `^5.4 || ^7.0 || ~8.1.0 || ~8.2.0 || ~8.3.0`.
This preserves the historical PHP 5/7 ranges and permits patch releases on PHP
8.1, 8.2, and 8.3.

**Tested PHP CLI versions:** The range change passed 104 SDK/wrapper and 53
Facebook/Instagram controller/model assertions on each of PHP 8.1.34, 8.2.33,
and 8.3.33 using synthetic fixtures. Earlier evidence also covers PHP
8.1.2-1ubuntu2.28 and 8.2.35. The declared ranges do not mean that every patch
release was tested. PHP 8.3.38 is accepted by Composer; its Apache web runtime
was not exercised by the SDK suite. PHP 5/7 was not retested.

Known deprecations and the existing `TypeError` for malformed scalar Graph data
remain. The offline checks do not certify live provider calls, native HTTP/TLS,
browser OAuth, database behavior, or deployment. `COMPATIBILITY-PROVENANCE.json`
preserves the patch3 preparation record and its historical test results.
