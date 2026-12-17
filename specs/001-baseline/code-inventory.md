# Code inventory (baseline)

**Baseline spec**: [`spec.md`](spec.md)
**Package**: `nowo-tech/brand-contracts`
**Last audited**: 2026-12-17 (audit: `git ls-files src | wc -l` → 14)

Every production file under `src/` is listed here (constitution principle III). Tests under `tests/` are out of scope.

## Providers and scopes

| File | Role | Spec |
| --- | --- | --- |
| `src/BrandProviderInterface.php` | Provider seam | FR-002 |
| `src/ScopedBrandProviderInterface.php` | `getBrandFor(BrandScope)` provider seam | FR-010 |
| `src/BrandScope.php` | Opaque scope id (1 to 191 printable ASCII, no whitespace), re-validated on unserialize | FR-010 |
| `src/BrandScopeResolverInterface.php` | Optional `currentScope(): ?BrandScope` provider port | FR-010 |
| `src/BrandLookup.php` | `brandFor()` / `scopedBrandOrNull()` scope-aware lookup | FR-010 |

## Brand value and slots

| File | Role | Spec |
| --- | --- | --- |
| `src/Brand.php` | Brand value object, defaults, fallback chain, version | FR-003, FR-004, FR-005 |
| `src/BrandAssetSlot.php` | Slot names (5 fixed + `extra.<id>`), validation helpers | FR-001 |

## Colours

| File | Role | Spec |
| --- | --- | --- |
| `src/BrandColors.php` | Seven hex colours of one mode | FR-006 |
| `src/ColorMath.php` | Contrast, mixes, shades, contrast warnings | FR-009 |

## Assets

| File | Role | Spec |
| --- | --- | --- |
| `src/BrandAsset.php` | One resolved image, URL and type rules, inline safety | FR-007 |
| `src/BrandAssetOrigin.php` | `Uploaded` / `ConfigDefault` | FR-007 |
| `src/BrandAssetReaderInterface.php` | Bytes of an asset or variant | FR-008 |
| `src/BrandAssetReadException.php` | Reader failure | FR-008 |
| `src/BrandAssetDataUri.php` | Data URI / media type from sniffed bytes | FR-008 |

## Coverage summary

| Category | Files | Mapped |
| --- | ---: | ---: |
| Providers and scopes | 5 | 5 |
| Brand value and slots | 2 | 2 |
| Colours | 2 | 2 |
| Assets | 5 | 5 |
| **Total `src/` artifacts** | **14** | **14** |
