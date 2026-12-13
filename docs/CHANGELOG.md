# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.1.1] - 2026-12-13

### Changed

- PHP 8.6: `composer.json` allows PHP below 8.7 (was below 8.6). CI adds a forward-compatibility workflow with a
  PHP 8.6 cell.

### Documentation

- Spec Kit inventory maps the 1.1 scoped-lookup files; `docs/SECURITY.md` gains the Release security checklist (12.4.1); issue templates restored to the canonical text (REQ compliance sweep 2026-11-16).

[1.1.1]: https://github.com/nowo-tech/BrandContracts/releases/tag/v1.1.1

## [1.1.0] - 2026-11-10

Target: **1.1.0** (new minor). Additive: `BrandProviderInterface` and every value object are unchanged. See
[UPGRADING](UPGRADING.md#to-110).

### Added

- Scoped brand lookup for code without ambient context (Messenger handlers, console commands), DDD P2:
  - `BrandScope` (`final readonly`): an opaque project / tenant / site public id, 1 to 191 printable ASCII characters
    without whitespace; `equals()`.
  - `ScopedBrandProviderInterface extends BrandProviderInterface`: `getBrandFor(BrandScope $scope): Brand`. An unknown
    scope returns the provider's defaults with `isDefault`, like `getBrand()`.
  - `BrandScopeResolverInterface::currentScope(): ?BrandScope`: optional port for providers that derive `getBrand()`
    from an ambient scope.
  - `BrandLookup::brandFor($provider, ?BrandScope $scope = null)`: uses `getBrandFor()` when a scope is given and the
    provider supports it, `getBrand()` otherwise (the scope is then ignored).
  - `BrandLookup::scopedBrandOrNull($provider, BrandScope $scope)`: `getBrandFor()` or null when the provider is not
    scoped, for consumers that must not fall back to the ambient brand.
  - `BrandScope` re-validates its id on `unserialize()` (`__serialize()` / `__unserialize()`); a crafted value throws
    `InvalidArgumentException`.
- Docs (audit KM): the scope selects, it does not authorize, and must come from trusted state, never raw request input;
  hash or encode the id before using it in a PSR-6 cache key or a path.

### Documentation

- USAGE: "Brands per project or tenant" section; the DDD section's known limitations no longer list the missing scope.

- USAGE: new section "Using it from a DDD / hexagonal application" (where the bundle sits in a hexagonal host, the ports, events and DTOs to build an anti-corruption layer on, and the known limitations).

[1.1.0]: https://github.com/nowo-tech/BrandContracts/releases/tag/v1.1.0

## [1.0.0] - 2026-11-08

### Added

- Repository scaffold: package `nowo-tech/brand-contracts` (`Nowo\Brand\Contract\`), Docker / Makefile / CI,
  release workflows, Spec Kit baseline and documentation.
- `BrandAssetSlot`: the five fixed slot names and `extra.<id>` slots with validation helpers.
- Brand contract of spec 220 (slice S0, target 1.0.0):
  - `BrandProviderInterface::getBrand(): Brand`.
  - `Brand` (`final readonly`): name (never empty, no control characters), short name (at most 12 grapheme clusters,
    default the name cut at 12), eyebrow (string or `TranslatableInterface`, `eyebrowText()`), wordmark (default the
    lower-cased name), light / dark `BrandColors`, assets keyed by slot, `isDefault`, `version` (16-hex hash), and
    `asset($slot)` with the fallback chain of section 4.2.
  - `BrandColors` (`final readonly`): seven `#rrggbb` colours, lower-cased; `fromArray()`, `toArray()`, `get()`,
    `primaryContrast()`, `mix()`.
  - `BrandAsset` (`final readonly`) and `BrandAssetOrigin` (`Uploaded`, `ConfigDefault`): safe URLs only (root-relative
    or `https://`), uploads raster only (PNG, JPEG, WebP), `isInlineSafe()` true only for config defaults (Q-O4),
    `isSvg()`, `isSquare()`, `minSide()`, `isSafeUrl()`.
  - `BrandAssetReaderInterface`, `BrandAssetReadException` and `BrandAssetDataUri` (data URI / media type from sniffed
    bytes; non-raster bytes only from inline-safe assets).
  - `ColorMath`: `isHex()`, `normalize()`, `rgb()`, `rgbChannels()`, `relativeLuminance()`, `contrastRatio()`,
    `contrastingOf()`, `mix()` (= CSS `color-mix(in srgb, …)`), `shades()` (UiKit derived tokens in hex),
    `contrastWarnings()` (advisory checks of section 3.3).

### Security

- Batch audit IP (before 1.0.0):
  - IP-L1: `Brand` refuses an `assets` value that is not a `BrandAsset` (a look-alike object skipped every asset rule).
  - IP-L2: text fields refuse blank or invisible-only values (Unicode whitespace, U+200B, NBSP, BOM…), bidi embedding
    / override / isolate controls (U+202A–U+202E, U+2066–U+2069) and line / paragraph separators. ZWJ and ZWNJ inside
    text stay allowed.
  - IP-I3: asset URLs refuse `,`, `(` and `)` (safe unquoted `srcset` candidates); the https host must be non-empty
    dot-separated labels and the port 1–65535.
  - IP-I4: a translatable eyebrow whose string form is not valid UTF-8 throws `InvalidArgumentException`, not
    `JsonException`.

### Changed

- IP-I5: text fields (`name`, `shortName`, a string `eyebrow`, `wordmark`) are trimmed of leading and trailing Unicode
  whitespace, so `" Beacon "` gives the wordmark `beacon`.

### Documentation

- USAGE.md: what the version covers for translatable eyebrows (class and string form; not domain or parameters; custom
  translatables must be `Stringable`) (IP-I1, IP-I2); new "API stability" section: new colour keys arrive optional in
  minors, `BrandAssetOrigin` may gain cases so gate on `isInlineSafe()` (IP-I6), `shades()` follows UiKit's emitter and
  may gain keys (IP-I7). SECURITY.md: text-field and URL rules updated.

[Unreleased]: https://github.com/nowo-tech/BrandContracts/compare/v1.1.1...HEAD
[1.0.0]: https://github.com/nowo-tech/BrandContracts/releases/tag/v1.0.0
