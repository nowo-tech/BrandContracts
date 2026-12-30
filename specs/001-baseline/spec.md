# Feature Specification: Baseline (BrandContracts)

**Feature Branch**: `main` (baseline)
**Created**: 2026-11-08
**Status**: Baseline
**Source**: nowo-tech spec 220 (brand fully configurable from the bundles), section 2.3 and slice S0.

## Summary

`nowo-tech/brand-contracts` is the shared brand contract read by nowo-tech bundles (UiKit, Pwa, MailKit, LegalKit,
SeoKit) and host renderers (emails, PDFs). It is a framework-free package of interfaces and value objects. Integrators get: one provider seam (`BrandProviderInterface`,
optionally scoped), one immutable `Brand` value (names, colours, assets, content-hash `version`), the asset fallback
chain, a data URI helper and the colour maths shared with UiKit. The package has no configuration root, no services, no
controllers, no Twig, no CLI, no assets and no translations: it ships PHP types only.

## Scope of this baseline

The whole 1.0.0 API (slice S0): interfaces, value objects, the data URI helper and colour math. No I/O, no
framework wiring, no default provider.

## User scenarios

- **US-01** (bundle author): as an author of a bundle that needs the brand, I type-hint `BrandProviderInterface` and
  read a `Brand`. *Given* a provider that returns a `Brand`, *when* I call `getBrand()`, *then* I get validated names,
  colours and assets, and a `version` that changes only when a field changes (FR-002, FR-003, FR-005).
- **US-02** (host application): as a host with several tenants, I implement `ScopedBrandProviderInterface`. *Given* a
  `BrandScope` of 1 to 191 printable ASCII characters, *when* a bundle calls `BrandLookup::brandFor()`, *then* it gets
  `getBrandFor($scope)`; *given* no scope or an unscoped provider, *then* it gets `getBrand()` (FR-010).
- **US-03** (renderer): as an email or PDF renderer, I ask for a slot. *Given* a brand without `logo_dark`, *when* I call
  `Brand::asset(BrandAssetSlot::LogoDark)`, *then* I get `logo_light` (chain of FR-004); *given* an unknown slot, *then*
  the call is refused.
- **US-04** (renderer): as a renderer that cannot fetch URLs, I inline an asset. *Given* a `ConfigDefault` asset, *when*
  I read it through a `BrandAssetReaderInterface` and `BrandAssetDataUri`, *then* I get a data URI; *given* uploaded
  bytes that are not PNG, JPEG or WebP, *then* they are refused (FR-007, FR-008).
- **US-05** (theme author): as a theme author, I derive tokens. *Given* a `BrandColors`, *when* I call
  `ColorMath::shades()`, `mix()` and `contrastWarnings()`, *then* I get the same hex values as UiKit's emitter and the
  list of failed WCAG checks (FR-006, FR-009).
- **US-06** (security): as a host that stores brand data entered by users, *given* control characters, bidi controls,
  invisible-only text, an unsafe URL or a scope id with whitespace, *when* I build the value, *then* it is refused
  with an exception (FR-003, FR-007, FR-010).

## Requirements

Grouped by domain: package (FR-000), slots and providers (FR-001, FR-002, FR-010), brand value (FR-003 to FR-005),
colours (FR-006, FR-009), assets (FR-007, FR-008).

- **FR-000**: `composer.json` declares `nowo-tech/brand-contracts`, type `library`, MIT, PHP `>=8.2 <8.7`, PSR-4
  namespace `Nowo\Brand\Contract\`, and no framework runtime dependency except `symfony/translation-contracts`.
- **FR-001**: `BrandAssetSlot` names the five fixed slots (`logo_light`, `logo_dark`, `mark`, `app_icon`, `favicon`)
  and the extra slots `extra.<id>` (`<id>` matches `[a-z][a-z0-9_]{0,63}`, no trailing newline); `isValid()`,
  `isExtra()`, `extra()` and `assertValid()` refuse everything else.

- **FR-002**: `BrandProviderInterface::getBrand(): Brand` is the provider seam; the package ships no provider.
- **FR-010** (1.1, DDD P2): `ScopedBrandProviderInterface` extends `BrandProviderInterface` with
  `getBrandFor(BrandScope): Brand` (unknown scope = defaults with `isDefault`). `BrandScope` accepts 1 to 191 printable
  ASCII characters without whitespace. `BrandScopeResolverInterface::currentScope(): ?BrandScope` is an optional
  provider port. `BrandLookup::brandFor()` calls `getBrandFor()` only with a scope and a scoped provider, and
  `getBrand()` otherwise; `BrandLookup::scopedBrandOrNull()` returns null for an unscoped provider. `BrandScope`
  re-validates on unserialize. The scope is a selector, not an authorization (docs).
- **FR-003**: `Brand` refuses, in text fields, invalid UTF-8, values that are blank or invisible-only (Unicode
  whitespace and `\p{Cf}`), control characters, bidi embedding / override / isolate controls (U+202A–U+202E,
  U+2066–U+2069) and `\p{Zl}` / `\p{Zp}` (ZWJ / ZWNJ inside text stay allowed); a short name over 12 grapheme
  clusters; an asset value that is not a `BrandAsset` and an asset whose key differs from its slot; a translatable
  eyebrow whose string form is not valid UTF-8. Text fields are trimmed of Unicode whitespace. Defaults: short name =
  trimmed name cut at 12 graphemes (trailing space trimmed), wordmark = `mb_strtolower(name)`, empty eyebrow = null.
- **FR-004**: `Brand::asset()` applies the chain of spec 220 section 4.2 (logo_dark → logo_light; mark → app_icon;
  app_icon → mark when square ±2 % and ≥ 512 px; favicon → mark → app_icon; extra itself) and refuses unknown slots.
- **FR-005**: `Brand::$version` is the first 16 hex characters of a SHA-256 over every field, independent of asset
  order.
- **FR-006**: `BrandColors` accepts `#rrggbb` only (lower-cased); `primaryContrast()` picks surface or text by WCAG
  ratio (surface on a tie); `mix()` accepts colour names or hex.
- **FR-007**: `BrandAsset` accepts root-relative or `https://host[:port]` URLs only (printable ASCII, no quotes, angle
  brackets, backticks, backslashes, commas, parentheses, whitespace or userinfo, ≤ 2048; host of non-empty labels,
  port 1–65535), `image/*` types, positive or null dimensions and
  64-hex sha256; uploads must be PNG, JPEG or WebP; `isInlineSafe()` is true only for `ConfigDefault` (Q-O4).
- **FR-008**: `BrandAssetDataUri` takes the type from PNG / JPEG / WebP magic bytes and accepts other bytes only from
  inline-safe assets; empty bytes are refused.
- **FR-009**: `ColorMath::mix()` equals CSS `color-mix(in srgb, a p%, b)` rounded half up; luminance uses the 0.03928
  threshold like UiKit's emitter; `shades()` returns UiKit's derived tokens in hex; `contrastWarnings()` returns the
  failed checks of section 3.3 (4.5 / 4.5 / 4.5 / 3).

## Success criteria

- **SC-001**: **14/14** production files under `src/` are mapped in [`code-inventory.md`](code-inventory.md)
  (`git ls-files src | wc -l` → 14).
- **SC-002**: `src/` has 100% line coverage from `tests/Unit` (CI gate).

- CI green: tests on PHP 8.2 to 8.5, PHPStan max with no ignores, CS, Rector dry run, Igor, 100% coverage of `src/`.

## Non-goals

- No I/O: the package never reads files, the network or a database (readers are an interface the host implements).
- No framework wiring: no bundle, container extension, configuration tree, controller, Twig function or console command.
- No default provider and no admin UI: storing and editing a brand belongs to the host or to a bundle that depends on this package.
- The scope id is a selector, not an authorization.

## Validation commands

```bash
make test              # PHPUnit
make test-coverage     # 100% of src/
make coverage-check
make cs-check
make phpstan           # level max, no ignores
make rector-dry
make igor
git ls-files src | wc -l   # 14, equals SC-001
```

## Related documentation

- [`docs/SPEC-DRIVEN-DEVELOPMENT.md`](../../docs/SPEC-DRIVEN-DEVELOPMENT.md): how behaviour is specified and validated
- [`docs/SPEC-KIT.md`](../../docs/SPEC-KIT.md): Spec Kit manual
- [`docs/INSTALLATION.md`](../../docs/INSTALLATION.md): installation
- [`docs/CONFIGURATION.md`](../../docs/CONFIGURATION.md): configuration
- [`docs/USAGE.md`](../../docs/USAGE.md): integrator usage
