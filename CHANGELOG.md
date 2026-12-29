# Changelog

## 10.0.1 — Final planned release

- Updates Guzzle to 7.19.2 in the lockfile and raises the supported minimum to 7.19.1.
- Excludes affected Symfony Filesystem versions from dependency resolution ([GHSA-6prc-h956-hxjq](https://github.com/symfony/symfony/security/advisories/GHSA-6prc-h956-hxjq)).
- Includes the Symfony YAML and HttpFoundation updates already prepared for this release.

Cooker maintenance ends 30 days after this release is published. Existing releases will remain available. For new projects or to move an existing app off Cooker, see [Migrating from Cooker to Vite](MIGRATION.md).
