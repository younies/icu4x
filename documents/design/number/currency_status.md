# ICU4X Currency Formatter: Where We Are and What Is Left

*Status as of December 10, 2026 (upstream `main` at `34b6fc3825`). Draft for team discussion, written with AI help.*

The currency formatter works for most CLDR cases today, but it is still in `icu_experimental`. Before it can graduate ([#8159](https://github.com/unicode-org/icu4x/issues/8159)), it needs the ECMA-402 pieces, a polish pass, and a few team decisions. The decisions are in the **Decision needed** boxes.

## 1. Current state

- **Where it lives:** `icu_experimental::dimension::currency`, as `CurrencyFormatter<DecimalFormatter>` (full numbers) and `CurrencyFormatter<CompactDecimalFormatter>` (compact numbers). Design doc draft: [#8298](https://github.com/unicode-org/icu4x/pull/8298).
- **Data:** 7 markers. Patterns, symbols, and names are separate, and each currency is its own entry, so a formatter loads only one symbol or one name. Display names are the big cost (2.3 MB); symbols are small (38 KB).
- **APIs:** one constructor per display style (symbol, narrow symbol, ISO code, name, no currency), for full and compact numbers. 13 constructors, each in 3 versions.
- **Options:** one field, `usage`: `Standard` or `Accounting` (ECMA-402 `currencySign`).
- **How close to CLDR:** 89.9% of the CLDR currency test data (27,138 cases from ICU4J) matches. Most gaps are in compact formatting.
- **FFI:** none yet.

<details>
<summary>Data markers and sizes</summary>

Sizes cover all locales in baked data (lookup table + payloads).

| Marker | What it holds | Keyed by | Size |
|---|---|---|---|
| `CurrencyEssentialsV1` | Standard and accounting patterns | Locale | 3.3 KB |
| `CurrencySymbolsV1` | One symbol (short or narrow) | Locale + `USD` (short) or `USDn` (narrow) | 38 KB |
| `CurrencyExtendedDataV1` | Display names by plural form ("1 US dollar", "2 US dollars") | Locale + `USD` | 2.3 MB |
| `CurrencyPatternsDataV1` | Glue pattern for names, such as `{0} {1}` | Locale | 0.3 KB |
| `CurrencyPatternsNoCurrencyV1` | Patterns with no currency in them | Locale | 1.3 KB |
| `CurrencyFractionsV1` | Digits and rounding per currency (also cash) | Nothing (one payload) | Small |
| `CurrencyDecimalSymbolsV1` | Separators for currencies that have their own (`pt-PT` PTE, `fr-CH`) | Locale + optional `PTE` | 0.7 KB |

</details>

<details>
<summary>Constructors and inputs</summary>

Each constructor comes in three versions: compiled data, `_unstable`, and `_with_buffer_provider`.

| Display style | Full number | Compact |
|---|---|---|
| Symbol | `try_new_symbol` | `try_new_compact_symbol`, `try_new_compact_long_symbol` |
| Narrow symbol | `try_new_symbol_narrow` | `try_new_compact_symbol_narrow`, `try_new_compact_long_symbol_narrow` |
| ISO code | `try_new_code` | `try_new_compact_code`, `try_new_compact_long_code` |
| Name | `try_new_name` | `try_new_compact_name`, `try_new_compact_long_name` |
| No currency | `try_new_no_currency` | (none) |

- Inputs: `CurrencyFormatterPreferences` (locale and `-u-nu`), a `CurrencyType` (ISO code), and `CurrencyFormatterOptions`. Name constructors take no options.
- Output: `format_fixed_decimal(&Decimal)` returns a `Writeable`.

</details>

## 2. What is missing

**ECMA-402 (`Intl.NumberFormat` with `style: "currency"`):**

- **`formatToParts`:** no `currency` part yet; compact output has no parts at all ([#8455](https://github.com/unicode-org/icu4x/issues/8455), [#8743](https://github.com/unicode-org/icu4x/issues/8743)).
- **Digit and rounding options and `signDisplay`:** not supported. The formatter always rounds to the currency's digits.
- **Rounding mode:** we round half-expand; UTS #35 says half-even. Cash rounding is in the data but not used.
- **`currencyDisplay` as an option:** we use one constructor per style ([#7785](https://github.com/unicode-org/icu4x/issues/7785)). ECMA needs any style and any currency at runtime, so it needs a shim, probably with lazy loading.
- **Not supported:** accounting with names (no CLDR pattern), `notation: "scientific"` / `"engineering"`.

> [!IMPORTANT]
> **Decision needed: the currency part in `formatToParts`.** One `currency` part for symbol, code, and name (what V8 does), or one part per kind? Details in [#8743](https://github.com/unicode-org/icu4x/issues/8743).

<details>
<summary>CLDR gaps found by the conformance run</summary>

- Compact rounds to the currency's digits before compacting (`$0.0083` comes out as `$0.01`).
- Compact uses decimal compact patterns plus the currency pattern, not CLDR's short `currencyFormats` (sign and spacing differ in `ar`, `he`, `nl`, and others).
- Name constructors load the root glue pattern instead of the locale's (`ja`, `zh`, `fr-CA`).
- Per-currency patterns are ignored (`tr` TRY, `en-150` EUR).
- When CLDR uses the ISO code as the symbol, we show a parent locale's symbol (fix in [#8652](https://github.com/unicode-org/icu4x/pull/8652)).

</details>

## 3. Polish

Based on the RelativeTimeFormatter polish review ([#802 comment](https://github.com/unicode-org/icu4x/issues/802#issuecomment-7428155789)).

- **Done:** options are not re-exported; `currencyDisplay` is covered by constructor choice.
- **To do:** module docs, code examples in option docs, the currency part, cleaner marker names (and drop the unused `CurrencyDisplaynameV1`), `size_test!` and benchmarks.

> [!IMPORTANT]
> **Decision needed:**
> - **Own crate or not?** Today it is a module in `icu_experimental`.
> - **Option name:** keep `usage`, or follow ECMA's `currencySign`?
> - (From AI) **Preferences:** should `-u-cu` (currency) and `-u-cf` (accounting format) be read?
> - **Constructor count:** 13 constructors x 3 versions = 39 functions. Same question as [#8852](https://github.com/unicode-org/icu4x/issues/8852).

<details>
<summary>Full polish checklist</summary>

| Item | Currency today | Status |
|---|---|---|
| Own crate or not | Module in `icu_experimental` | Decide |
| Crate/module-level docs | No module docs in `dimension::currency` | To do |
| Don't re-export options | `options` is its own module, not re-exported (only `CurrencyType` is) | Done |
| Option names follow ECMA | `usage` maps to ECMA `currencySign`, but the name differs | Decide |
| Option docs with examples | Docs exist, no code examples | To do |
| Parts | No currency part; compact has no parts | To do ([#8743](https://github.com/unicode-org/icu4x/issues/8743)) |
| ECMA `unit`-like arg (`currencyDisplay`) | Covered by constructor choice; ECMA shim maps it | Done (shim needed) |
| Marker names match the crate | All start with `Currency`, but naming is uneven (`Essentials`, `ExtendedData`, `PatternsData`). `CurrencyDisplaynameV1` is baked (1.7 MB) but the formatter doesn't use it | To do |
| Stack and data size | No `size_test!`, no benchmarks; input `Decimal` is copied to round | To do |
| Preferences module | `CurrencyFormatterPreferences` lives in `formatter.rs`; `-u-cu` and `-u-cf` are not read | Decide |
| Constructor explosion | 13 constructors x 3 versions = 39 functions | Decide (same question as [#8852](https://github.com/unicode-org/icu4x/issues/8852)) |

</details>

## 4. Discussion

### 4.1 How should we split the currency data?

We already split by data kind, and the constructor picks the size:

- **Code and no-currency** load only patterns, fractions, and separators (about 6 KB for all locales).
- **Symbol** adds symbols (+38 KB for all currencies).
- **Name** adds display names and plural rules (+2.3 MB for all currencies).

The open question is which currencies go into the symbol and name data.

**Recommended (Option E): five tiers that mix locale, popularity, and modern vs. historic.** Each rule comes from CLDR data.

| Tier | What goes in | Example | Names | Symbols |
|---|---|---|---|---|
| 1. Locale current | The currency in use in the locale's region | `pt-PT`: EUR | 8 KB (0.4%) | 2.2 KB |
| 2. Locale historic | Past currencies of that region | `pt-PT`: PTE; `pt` (Brazil): 6 old cruzeiros and cruzados | 9 KB (0.4%) | 0.4 KB |
| 3. Essential | CLDR's top 24 currencies | USD, EUR, GBP, JPY, CAD, CHF, ... | 194 KB (9%) | 3.5 KB |
| 4. Extended | All other currencies in use | AED, KES, VND, ... | 1.2 MB (58%) | 19 KB |
| 5. Historic | All other old currencies, funds, metals | DEM in `ja`, XAU | 676 KB (32%) | 1.4 KB |

- Tiers 1 to 3 cover the common case for about 10% of the name data.
- Tier 2 costs almost nothing (9 KB), so it can always ship with tier 1.
- The formatter tries tiers 1 to 5 in order; if none has the currency, it shows the ISO code, as today.

> [!IMPORTANT]
> **Decision needed: the data split.**
> - Do we go with the five tiers, or one of the simpler options below?
> - Tiers 1 and 2 depend on the locale. The datagen attribute filter sees only the currency, so do we add markers or change datagen?
> - How does this fit the ECMA shim, which can be asked for any currency?
> - Do we close the old drafts [#7418](https://github.com/unicode-org/icu4x/pull/7418) and [#7435](https://github.com/unicode-org/icu4x/pull/7435) (regional / core / complete markers) once we pick?

<details>
<summary>Other options we looked at</summary>

- **Option A: no tiers.** Keep what we have, and document how to keep only some currencies with the existing datagen attribute filter.
- **Option B: modern vs. historic.** CLDR lists 307 currencies: 153 are legal tender today, 25 are funds, metals, or test codes (`XAU`, `XDR`, `XTS`), and the rest are historic. `coverageLevels.xml` puts 160 at *moderate* coverage and 145 at *comprehensive*. The comprehensive ones are 33% of our name data (about 0.7 MB) and 7% of symbols (1.7 KB).
- **Option C: tiers by popularity** (from [#7404](https://github.com/unicode-org/icu4x/issues/7404)). Core (the locale's own currency), important, extended. CLDR's coverage file already ranks 8 top currencies (`USD`, `EUR`, `GBP`, `JPY`, `CNY`, `INR`, `BRL`, `RUB`), then 16 more.
- **Option D: tiers for names only.** Ship all symbols (38 KB) and split only the names (2.3 MB).

</details>

<details>
<summary>How the tier sizes were measured</summary>

- Sizes are payload bytes per (locale, currency) entry from `provider/data/experimental/fingerprints.csv` at `main`.
- Region of a locale: its region subtag, else CLDR likely subtags (`pt` means Brazil). Macro-regions such as `en-001` and `es-419` have no currency of their own, so tiers 1 and 2 are empty for them.
- Current and past currencies of a region: `currencyData` in `supplementalData.xml` (a currency with no end date is current).
- Essential: CLDR coverage variables `%currency40` and `%currency60`. Extended: the other *moderate* currencies.
- 128 of 265 regions have past currencies, at most 6 per region.

</details>

### 4.2 Do we keep compact name?

`try_new_compact_name` and `try_new_compact_long_name` match V8 (Node 22, ICU 76) for the same input, but the grammar is wrong in some languages. CLDR has no compact name pattern, so the formatter puts the compact number into the plain `{0} {1}` name pattern.

- `en` USD: `12K US dollars`, `12 thousand US dollars`
- `fr` USD long: `12 millions dollars des États-Unis` (French needs `de`: "12 millions **de** dollars")

> [!IMPORTANT]
> **Decision needed: keep or drop compact name.**
> - **NOTE:** ECMA-402 allows `notation: "compact"` with `currencyDisplay: "name"`, and we match ICU.
