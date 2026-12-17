# php-8-3-38-platform-pin

## Feature exercised

Pins the PHP 8.3.38 runtime through `require.php` (`~8.3.38`),
`config.platform` (php, ext-*, lib-pcre faked to 8.3.38-era values)
and ext-* platform requirements, alongside a small real Packagist
graph with `require` and `require-dev` scopes.

Mapped catalog patterns (the directory name is a release label, not
a catalog entry): `platform-packages` +
`config-platform-override`, with `require-dev-scope` and
`transitive-only-dep` shapes. Trigger: Mend-SCA-relevant release
PHP 8.3.38 (category: bundled_pm_change).

## Expected dependency tree

Lock-driven (composer.lock present, no pre-step needed).

| Package               | Version | Scope | Parent            |
|-----------------------|---------|-------|-------------------|
| monolog/monolog       | 3.5.0   | main  | root (direct)     |
| psr/log               | 3.0.0   | main  | monolog/monolog   |
| mockery/mockery       | 1.6.7   | dev   | root (direct)     |
| hamcrest/hamcrest-php | v2.0.1  | dev   | mockery/mockery   |

- All four come from Packagist (`source: registry`, GitHub zipball
  dist URLs).
- Platform packages MUST NOT appear as nodes: `php`, `ext-json`,
  `ext-mbstring`, `ext-ctype` (root), `lib-pcre` (required by
  mockery/mockery).
- `composer.lock` records `platform` (`php: ~8.3.38`, `ext-json`,
  `ext-mbstring`), `platform-dev` (`ext-ctype`) and
  `platform-overrides` (the `config.platform` values).
- Dev nodes appear only with `php.includeDevDependencies=true`.
  Mend default is false, so a default scan is expected to report
  only `monolog/monolog` and `psr/log`.

## Mend failure modes targeted

- `php` / `ext-*` / `lib-pcre` surfacing as dependency nodes.
- `config.platform` or `platform-overrides` leaking into the tree.
- Resolver filters only the literal `php` key (per resolver doc)
  but not `ext-*` / `lib-*`; this probe has `ext-json`,
  `ext-mbstring`, `ext-ctype` at root and `lib-pcre` inside
  mockery/mockery to expose that. The UA doc says only `php` is
  removed from direct deps and children, so ext-/lib- nodes may leak.
  `expected-tree.json` encodes the CORRECT tree (no platform nodes).
- Children built from lock `require-dev` (monolog) yielding phantom
  nodes absent from the lockfile.
- Mend reading the host PHP instead of 8.3.38.

## Mend config

Bucket B — no .whitesource (composer.json platform.php covers it).
No Composer tool-version pin is required. The resolver doc does not
describe PHP-version detection, so PHP-runtime-version handling by
Mend is exploratory rather than regression-bound.

## Provenance and caveats

- Resolver knowledge: `.knowledge-cache/resolvers/php.md`
  (php resolver, local cache).
- Authored without registry or Composer access. Package versions are
  real, but source reference SHAs, timestamps and the per-package
  `require-dev` blocks were written from memory; verify them before
  relying on them. `content-hash` was computed with Composer's
  documented algorithm (md5 of relevant composer.json keys incl.
  `config.platform`).
- `psr/log` 3.0.0 and `monolog/monolog` 3.5.0 require php >=8.0 /
  >=8.1; `mockery/mockery` 1.6.7 requires php >=7.3 and
  `hamcrest/hamcrest-php` v2.0.1 `^5.3|^7.0|^8.0`; all compatible
  with PHP 8.3.x.
