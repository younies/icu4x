# ICU4X Currency Formatter: Where We Are and What Is Left

*Status as of December 18, 2026 (upstream `main` at `775327ee7f`). Draft for team discussion, written with AI help.*

The currency formatter works for most CLDR cases today, but it is still in `icu_experimental`. Before it can graduate ([#8159](https://github.com/unicode-org/icu4x/issues/8159)), it needs the ECMA-402 pieces, conformance testing, a polish pass, and a few team decisions. The decisions are in the **Decision needed** boxes.

The questions from [this review comment](https://github.com/unicode-org/icu4x/issues/8159#issuecomment-7821590959) are answered in 4.3 (symbol widths), 4.4 (one or many currencies), 4.5 (rounding), 4.6 (input types and the format function), and 2.2 (conformance).

[TOC]

## 1. Current state

- **Where it lives:** `icu_experimental::dimension::currency`, as `CurrencyFormatter<DecimalFormatter>` (full numbers) and `CurrencyFormatter<CompactDecimalFormatter>` (compact numbers). Design doc draft: [#8298](https://github.com/unicode-org/icu4x/pull/8298).
- **Data:** 7 markers. Patterns, symbols, and names are separate, and each currency is its own entry, so a formatter loads only one symbol or one name. Display names are the big cost (2.3 MB); symbols are small (43 KB).
- **APIs:** one constructor per display style (symbol, narrow symbol, ISO code, name, no currency), for full and compact numbers. 13 constructors, each in 3 versions. One format method for all of them (4.6).
- **Options:** one field, `usage`: `Standard` or `Accounting` (ECMA-402 `currencySign`).
- **Rounding:** every amount is rounded to the currency's digits (JPY 0, USD 2, BHD 3). Cash rounding is in review (4.5).
- **How close to CLDR:** 89.9% of the CLDR currency test data (27,138 cases from ICU4J) matched in the December 10 run. Most gaps are in compact formatting (2.2).
- **FFI:** none on `main`. [#8973](https://github.com/unicode-org/icu4x/pull/8973) (open) adds experimental bindings.

### 1.1 Data markers and sizes

Sizes cover all locales in baked data (lookup table + payloads).

| Marker | What it holds | Keyed by | Size |
|---|---|---|---|
| `CurrencyEssentialsV1` | Standard and accounting patterns | Locale | 3.3 KB |
| `CurrencySymbolsV1` | One symbol (short or narrow) | Locale + `USD` (short) or `USDn` (narrow) | 43 KB |
| `CurrencyExtendedDataV1` | Display names by plural form ("1 US dollar", "2 US dollars") | Locale + `USD` | 2.3 MB |
| `CurrencyPatternsDataV1` | Glue pattern for names, such as `{0} {1}` | Locale | 0.3 KB |
| `CurrencyPatternsNoCurrencyV1` | Patterns with no currency in them | Locale | 1.3 KB |
| `CurrencyFractionsV1` | Digits and rounding per currency (also cash) | Nothing (one payload) | 0.4 KB |
| `CurrencyDecimalSymbolsV1` | Separators for currencies that have their own (`pt-PT` PTE, `fr-CH`) | Locale + optional `PTE` | 0.7 KB |

### 1.2 Constructors and inputs

Each constructor comes in three versions: compiled data, `_unstable`, and `_with_buffer_provider`.

| Display style | Full number | Compact |
|---|---|---|
| Symbol | `try_new_symbol` | `try_new_compact_symbol`, `try_new_compact_long_symbol` |
| Narrow symbol | `try_new_symbol_narrow` | `try_new_compact_symbol_narrow`, `try_new_compact_long_symbol_narrow` |
| ISO code | `try_new_code` | `try_new_compact_code`, `try_new_compact_long_code` |
| Name | `try_new_name` | `try_new_compact_name`, `try_new_compact_long_name` |
| No currency | `try_new_no_currency` | (none) |

- Inputs: `CurrencyFormatterPreferences` (locale and `-u-nu`), a `CurrencyType` (ISO code), and `CurrencyFormatterOptions`. Name constructors take no options.
- Output: `format_fixed_decimal(&Decimal)` returns a `Writeable` (4.6).

## 2. What is missing

### 2.1 ECMA-402 (`Intl.NumberFormat` with `style: "currency"`)

- **`formatToParts`:** no `currency` part yet; compact output has no parts at all ([#8455](https://github.com/unicode-org/icu4x/issues/8455), [#8743](https://github.com/unicode-org/icu4x/issues/8743)).
- **Digit and rounding options and `signDisplay`:** not supported. The formatter always rounds to the currency's digits (4.5).
- **`currencyDisplay` as an option:** we use one constructor per style ([#7785](https://github.com/unicode-org/icu4x/issues/7785)). ECMA needs any style and any currency at runtime, so it needs a shim, probably with lazy loading (4.4).
- **Not supported:** accounting with names (no CLDR pattern), `notation: "scientific"` / `"engineering"`.

> [!IMPORTANT]
> **Decision needed: the currency part in `formatToParts`.** One `currency` part for symbol, code, and name (what V8 does), or one part per kind? Details in [#8743](https://github.com/unicode-org/icu4x/issues/8743).

### 2.2 CLDR conformance

Conformance testing is a prerequisite for graduation. It needs two kinds of test data: the generated data and feature-based data.

- **Generated data:** 27,138 cases (106 locales, 153 currencies), with expected values from ICU4J 79.1. In CLDR since [cldr#6302](https://github.com/unicode-org/cldr/pull/6302) (`common/testData/currency`).
- **Feature-based data:** one small file per TR35 feature, with the cases that exercise it, so a failure points to the feature. We need it because the generated data does not reach every feature: no case has a locale or a currency with its own separators (`fr-CH`, `de-AT`, PTE). In draft: [cldr#6258](https://github.com/unicode-org/cldr/pull/6258), [cldr#6259](https://github.com/unicode-org/cldr/pull/6259), [cldr#6261](https://github.com/unicode-org/cldr/pull/6261) (10 features so far).
- **Runner:** draft [conformance#567](https://github.com/unicode-org/conformance/pull/567), with the test type `currency_fmt`, the ICU4X executors, and the report. It runs only the generated data so far.
- **Result (generated data):** 24,388 cases match (89.9%), in the run of December 10 on ICU4X 2.4.0 and on `main` at `cb3017dc17` (same output for both).

| Format | Cases | Match |
|---|---|---|
| Standard and accounting (symbol, narrow symbol, code, name) | 18,646 | 98.1% |
| Compact | 7,992 | 74.0% |
| No currency | 500 | 37.0% |

| Cases | Why they differ | State |
|---|---|---|
| 1,187 | Compact rounds to the currency's digits before compacting (`$0.0083` comes out as `$0.01`) | Open (4.5) |
| 827 | Compact uses decimal compact patterns plus the currency pattern, not CLDR's short `currencyFormats` (sign and spacing differ in `ar`, `he`, `nl`, and others) | Open |
| 315 | No currency: ICU4X follows CLDR's `noCurrency` pattern, ICU4J does not | ICU4X matches CLDR |
| 168 | Ties: ICU4J rounds half-even, ICU4X half-expand | Decision (4.5) |
| 154 | CLDR uses the ISO code as the symbol, and ICU4X showed a parent locale's symbol | [#8652](https://github.com/unicode-org/icu4x/pull/8652) merged on December 18; not run again yet |
| 49 | Name constructors load the root glue pattern instead of the locale's (`ja`, `zh`, `fr-CA`) | Open |
| 46 | No-break space after a symbol that ends with a dot (`Fr.`) | Not checked yet |
| 3 | Per-currency patterns are ignored (`tr` TRY; `en-150` EUR has one too) | Open |
| 1 | `sr-Latn` plural form | [#8899](https://github.com/unicode-org/icu4x/pull/8899) merged on December 18; not run again yet |

> [!IMPORTANT]
> **Decision needed: the conformance bar for graduation.**
> - Does every case have to match, or is it enough that every difference has a known cause and an issue?
> - Does the runner have to be merged and in the conformance CI first?

### 2.3 The PRs that close the gaps

*Run of December 27, 2026, on `main` at `b7d4019264`, with the 178 tests of the CLDR currency behaviours (draft [younies/cldr#27](https://github.com/younies/cldr/pull/27)) in the draft runner [younies/conformance#4](https://github.com/younies/conformance/pull/4).*

`main` passes 154 of the 178 tests. 18 differ, and 6 need an option that the formatter does not have. The PRs below would bring it to 177.

(From AI) The list is an estimate from the run. Only [#9055](https://github.com/unicode-org/icu4x/pull/9055) was run; for the `cf` keyword, the accounting option in its place gives all 6 expected values.

| PR | Tests | Example: expected value | State |
|---|---|---|---|
| Use the locale's unit pattern for names | 3 | `ro` JPY 20: `20 de yeni japonezi` | Draft [#9055](https://github.com/unicode-org/icu4x/pull/9055); all 3 pass with it |
| Read the `-u-cf` keyword | 6 | `en-US-u-cf-account` USD -3.27: `($3.27)` | To do |
| Round ties half-even | 2 | `en` USD 1.125: `$1.12` | Decision (4.5) |
| Put the plus sign where the pattern has the minus sign | 2 | `de-CH` CHF 3.12: `CHF+3.12` | To do |
| Take the grouping sizes from the currency pattern | 1 | `ml` INR 1234567.5: `₹1,234,567.50` | To do |
| Count a letter with its combining marks as a letter | 1 | `kn` RON 12000, narrow, compact: `ಲೀ 12ಸಾ` | To do (a TODO in datagen) |
| Use the pattern of one currency | 1 | `en-150` EUR 1234.5: `€1,234.50` | To do ([#5480](https://github.com/unicode-org/icu4x/issues/5480)), see below |
| Use the decimal separator of one currency in compact | 1 | `et` EEK 1200000, compact: `1.2 mln kr` | Waits on [#8454](https://github.com/unicode-org/icu4x/issues/8454) |
| Let the caller set fraction or significant digits | 6 | `en` USD 12, 0 digits: `$12` | To do; 1 to 3 PRs |
| Use CLDR's short currency patterns in compact | 0 | 821 cases of the generated data | Draft [#9056](https://github.com/unicode-org/icu4x/pull/9056); waits on CLDR, see below |

The last test, `pt-CV` CVE, needs no PR: ICU4X leaves out the empty symbol on purpose ([CLDR-19771](https://unicode-org.atlassian.net/browse/CLDR-19771)).

**#9056 waits on CLDR.** CLDR builds the short currency patterns from the standard currency pattern and the compact decimal pattern ([CLDR-19112](https://unicode-org.atlassian.net/browse/CLDR-19112)). In 778 of the 821 cases that #9056 fixes, the short pattern differs from the locale's other two patterns. If these are data bugs, #9056 would copy them into ICU4X, so it stays a draft until CLDR confirms they are intended ([comment](https://github.com/unicode-org/icu4x/pull/9056#issuecomment-8150108675)):

- [CLDR-19953](https://unicode-org.atlassian.net/browse/CLDR-19953): the compact text differs in 16 locales.
- [CLDR-18009](https://unicode-org.atlassian.net/browse/CLDR-18009) and [CLDR-10718](https://unicode-org.atlassian.net/browse/CLDR-10718): the short patterns have no negative form, so the minus sign moves in `ar`, `he`, `nl`, `fy` and `lo`.

**Pattern of one currency ([#5480](https://github.com/unicode-org/icu4x/issues/5480)).** UTS #35 lets a currency have its own pattern, and "only the _differing_ data will be present" ([Currency-Specific Decimal and Grouping Overrides](https://www.unicode.org/reports/tr35/tr35-numbers.html#currency-specific-decimal-and-grouping-overrides)). In the CLDR 49 JSON, 41 locales have such a pattern, for ESP, EUR, GRD, ITL or TRY. In 34 it differs from the locale's standard pattern: 24 `en-*` locales for EUR (`¤#,##0.00`), 6 `ca` and `eu` locales for ESP, and 4 `it` locales for ITL. A new marker, keyed by locale and currency, would hold a pattern only where it differs from the locale's patterns.

> [!IMPORTANT]
> **Decision needed: the pattern of one currency.**
> - Does it replace the accounting pattern too? ICU4J does: `tr` has `¤#,##0.00` for TRY, so a negative amount is `-₺1.230,05` and not `(₺1.230,05)`. UTS #35 does not say.
> - (From AI) The datagen rule has to follow the fallback chain. `en-AT` has its own EUR pattern, the same as its standard pattern, but without an entry it would fall back to the `¤#,##0.00` of its parent `en-150`.

## 3. Polish

Based on the RelativeTimeFormatter polish review ([#802 comment](https://github.com/unicode-org/icu4x/issues/802#issuecomment-7428155789)).

- **Done:** options are not re-exported; `currencyDisplay` is covered by constructor choice.
- **To do:** module docs, code examples in option docs, the currency part, cleaner marker names, `size_test!` and benchmarks.

> [!IMPORTANT]
> **Decision needed:**
> - **Own crate or not?** Today it is a module in `icu_experimental`.
> - **Option name:** keep `usage`, or rename it to `sign`, close to ECMA's `currencySign` ([#9003](https://github.com/unicode-org/icu4x/pull/9003), in review)?
> - (From AI) **Preferences:** should `-u-cu` (currency) and `-u-cf` (accounting format) be read?
> - **Constructor count:** 13 constructors x 3 versions = 39 functions. Same question as [#8852](https://github.com/unicode-org/icu4x/issues/8852).

<details>
<summary>Full polish checklist</summary>

| Item | Currency today | Status |
|---|---|---|
| Own crate or not | Module in `icu_experimental` | Decide |
| Crate/module-level docs | No module docs in `dimension::currency` | To do |
| Don't re-export options | `options` is its own module, not re-exported (only `CurrencyType` is) | Done |
| Option names follow ECMA | `usage` maps to ECMA `currencySign`, but the name differs | In review ([#9003](https://github.com/unicode-org/icu4x/pull/9003)) |
| Option docs with examples | Docs exist, no code examples | To do |
| Parts | No currency part; compact has no parts | To do ([#8743](https://github.com/unicode-org/icu4x/issues/8743)) |
| ECMA `unit`-like arg (`currencyDisplay`) | Covered by constructor choice; ECMA shim maps it | Done (shim needed) |
| Marker names match the crate | All start with `Currency`, but naming is uneven (`Essentials`, `ExtendedData`, `PatternsData`). `CurrencyDisplaynameV1` is baked (1.7 MB) but the formatter doesn't use it; [#8983](https://github.com/unicode-org/icu4x/pull/8983) (open) adds a `CurrencyDisplayName` type that loads it | To do |
| Stack and data size | No `size_test!`, no benchmarks; input `Decimal` is copied to round | To do |
| Preferences module | `CurrencyFormatterPreferences` lives in `formatter.rs`; `-u-cu` and `-u-cf` are not read | Decide |
| Constructor explosion | 13 constructors x 3 versions = 39 functions | Decide (same question as [#8852](https://github.com/unicode-org/icu4x/issues/8852)) |

</details>

## 4. Discussion

### 4.1 How should we split the currency data?

We already split by data kind, and the constructor picks the size:

- **Code and no-currency** load only patterns, fractions, and separators (about 6 KB for all locales).
- **Symbol** adds symbols (+43 KB for all currencies).
- **Name** adds display names and plural rules (+2.3 MB for all currencies).

The open question is which currencies go into the symbol and name data. The discussion of December 17 ([notes](https://github.com/unicode-org/icu4x/issues/8336#issuecomment-7821174072)) suggests two tiers and a time horizon:

| Tier | What goes in | Use cases (From AI) | Names | Symbols |
|---|---|---|---|---|
| **Light** | The locale's current currencies, plus the essential ones | Prices in the user's own market; the main world currencies | 246 KB (11%) | 16 KB |
| **Heavy** | All other currencies, in use or historic | Converters and wallets; old amounts; ECMA-402, which takes any currency code | 2.06 MB | 32 KB |

Sizes are for 24 essential currencies and a 25-year horizon. The use cases are a first guess, not client data.

- **Current:** legal tender in the locale's region now, or within the horizon. CLDR's `currencyData` has the `from` and `to` dates. `pt-PT` gets EUR, and PTE while it is inside the horizon.
- **Horizon:** 25 or 30 years by default, with a datagen parameter if clients ask for one. It is cheap: 25 years adds 48 currencies (8 KB of names) to "in use today", and 30 years adds 12 more (1.4 KB).
- **The 2002 euro changeover:** FRF, DEM, ITL, and the others leave Light in 2027 with 25 years, and in 2032 with 30.
- **Essential:** CLDR's coverage levels rank 8 currencies first (`USD`, `EUR`, `GBP`, `JPY`, `CNY`, `INR`, `BRL`, `RUB`), then 16 more. With only `USD`, `EUR`, `GBP`, and `JPY`, the Light names shrink to 65 KB (3%).
- **Outside Light:** with only Light data, the formatter shows the ISO code, as it does today when it finds no data.
- (From AI) **Fixed cutoff date:** count the horizon from the CLDR release date, not the build date, so that two datagen runs give the same data.
- (From AI) **Parent locales:** a locale's Light set has to include its parents' Light sets. PKR is Light for `ur` (Pakistan) but not for `ur-IN` (India), so a Light lookup for `ur-IN` falls back to `ur`'s `Rs`, where CLDR has `PKR`. 21 lookups are affected (20 symbols, 1 name).

> [!IMPORTANT]
> **Decision needed: the data split.**
> - Light and Heavy as above, with Heavy as one tier?
> - Essential: CLDR's 24 currencies, or a short list (`USD`, `EUR`, `GBP`, `JPY`)?
> - Horizon: 25 or 30 years?
> - Split the symbols too (43 KB in total), or only the names?
> - Light depends on the locale. The datagen attribute filter sees only the currency, so do we add markers or change datagen?
> - How does this fit the ECMA shim, which can be asked for any currency?

<details>
<summary>Other options we looked at</summary>

- **Option A: no tiers.** Keep what we have, and document how to keep only some currencies with the existing datagen attribute filter.
- **Option B: modern vs. historic.** CLDR lists 307 currencies: 153 are legal tender today, 25 are funds, metals, or test codes (`XAU`, `XDR`, `XTS`), and the rest are historic. `coverageLevels.xml` puts 160 at *moderate* coverage and 145 at *comprehensive*. The comprehensive ones are 33% of our name data (about 0.7 MB) and 7% of symbols (1.7 KB).
- **Option C: tiers by popularity** (from [#7404](https://github.com/unicode-org/icu4x/issues/7404), now closed). Core (the locale's own currency), important, extended. CLDR's coverage file already ranks 8 top currencies (`USD`, `EUR`, `GBP`, `JPY`, `CNY`, `INR`, `BRL`, `RUB`), then 16 more.
- **Option D: tiers for names only.** Ship all symbols (43 KB) and split only the names (2.3 MB).
- **Option E: five tiers** (the December 10 version of this doc): locale current, locale historic, essential, extended, historic. Light is the first three, with the horizon in place of "locale historic". Heavy is the last two.
- The old drafts [#7418](https://github.com/unicode-org/icu4x/pull/7418) (regional, core, and complete markers) and [#7435](https://github.com/unicode-org/icu4x/pull/7435) (a root essentials marker) are closed.

</details>

<details>
<summary>How the tier sizes were measured</summary>

- Source: `provider/data/experimental/fingerprints.csv` at `main` (`775327ee7f`). No Light or Heavy marker was built.
- A script resolves every locale and currency through the fallback chain to a stored entry, picks the tier, and deduplicates each tier the way the exporter does. It reproduces the 25 language-priority test chains of `icu_locale_fallback` that have no subdivision, and with one tier it gives back exactly the stored data (31,927 names, 3,034 symbols).
- Locales: CLDR basic coverage and above, with their parents and children, as in the baked data (530).
- Region of a locale: its region subtag, else CLDR likely subtags (`pt` means Brazil). Macro-regions such as `en-001` and `es-419` have no currency of their own.
- Current currencies: `currencyData` in CLDR 49, without the entries marked `tender="false"`, counted back from December 18, 2026. Essential: coverage variables `%currency40` and `%currency60`.
- A size is the payload bytes plus an estimate for the lookup table (about 6 bytes per identifier).

</details>

### 4.2 Do we keep compact name?

`try_new_compact_name` and `try_new_compact_long_name` match V8 (Node 22, ICU 76) for the same input, but the grammar is wrong in some languages. CLDR has no compact name pattern, so the formatter puts the compact number into the plain `{0} {1}` name pattern.

- `en` USD: `12K US dollars`, `12 thousand US dollars`
- `fr` USD long: `12 millions dollars des États-Unis` (French needs `de`: "12 millions **de** dollars")

> [!IMPORTANT]
> **Decision needed: keep or drop compact name.**
> - **NOTE:** ECMA-402 allows `notation: "compact"` with `currencyDisplay: "name"`, and we match ICU.

### 4.3 How do we store narrow, short, and medium symbols?

**Today**

- `CurrencySymbolsV1` holds one symbol per entry, keyed by locale + `USD` (short) or `USDn` (narrow). A formatter loads one entry.
- 3,034 identifiers (1,802 short, 1,232 narrow) share 828 payloads: 26 KB of payloads and 17 KB of lookup table.
- Equal symbols are stored once, so a narrow symbol that equals the short one costs only its identifier, about 6 bytes.

**Coming: medium symbols** ([CLDR-18147](https://unicode-org.atlassian.net/browse/CLDR-18147), accepted for CLDR 51, maybe 50)

- A new `<symbol alt="medium">`, on the scale narrow, short (unmarked), medium, long, plus the ISO code. `en-US` USD symbols: `$` (narrow), `$` (short), `US$` (medium).
- Medium is filled in "only where needed", and the short symbol must equal the narrow or the medium one. So a locale and currency have at most two different symbols for the three widths.
- A comment on the ticket says: "Need buy in for at least one of ICU/ICU4X to proceed."
- CLDR has no medium data yet, so the numbers below are for narrow.

Layout options (From AI):

| Option | Layout | Cost |
|---|---|---|
| A. One key per width | `USD`, `USDn`, `USDm`, as today | 3,034 identifiers today. Medium adds a third key; how many identifiers depends on data that CLDR does not have yet |
| B. Sparse | `USDn` and `USDm` only where they differ from short; the formatter falls back to short | 2,772 identifiers today (about 1.5 KB less). A second lookup when the entry is absent |
| C. One entry per currency | The short symbol, the one other symbol, and a flag that says whether it is narrow or medium | 2,439 identifiers today (about 3 KB less lookup table). Every formatter loads both symbols. Payload size was not measured |

- B is what units ([#8782](https://github.com/unicode-org/icu4x/pull/8782)) and relative time ([#8867](https://github.com/unicode-org/icu4x/pull/8867)) do. Its datagen rule has to look at the whole fallback chain. Comparing only inside the locale gets 391 narrow lookups wrong: `af` has `NT$` for both widths of TWD, so it would fall back to root's narrow `$`.
- The B and C numbers are computed from the stored data. Nothing was built.

> [!IMPORTANT]
> **Decision needed: the symbol layout.**
> - A, B, or C?
> - (From AI) A and B share the same payloads and differ by about 1.5 KB of lookup table. B matches units and relative time; A is the smallest change.

### 4.4 One currency per formatter, or many?

- **Today:** one currency per formatter. The currency is a constructor argument, and the formatter loads only that currency's symbol or name.
- **Before 2.3:** the symbol formatters took the currency in the format call and loaded one table with the symbols of all currencies of the locale. The name formatters already took one currency in the constructor. [#8145](https://github.com/unicode-org/icu4x/pull/8145) and [#8189](https://github.com/unicode-org/icu4x/pull/8189) moved the currency to the constructor, and [#8235](https://github.com/unicode-org/icu4x/pull/8235) made each symbol its own entry.
- **ECMA-402** has the current shape: `Intl.NumberFormat` takes one `currency` when it is created.
- (From AI) **Who needs many:** a list of prices or rates in many currencies. Today that is one formatter per currency.

> [!IMPORTANT]
> **Decision needed: is a multi-currency formatter in scope for graduation?**
> - (From AI) **Proposal:** no. Graduate the single-currency formatter, and add a multi-currency type later if a client needs it.
> - (From AI) **Shapes for later**, on today's data: a type that is built for a list of currencies and takes the currency in the format call, or a formatter that loads a currency on first use (the ECMA shim probably needs that anyway).
> - (From AI) Loading all currencies of a locale up front would need a per-locale table again.

### 4.5 How should the formatter round?

| What | State |
|---|---|
| Digits per currency (CLDR `digits`: JPY 0, USD 2, BHD 3) | Done since 2.3 ([#8169](https://github.com/unicode-org/icu4x/pull/8169)). The formatter always rounds: `12345.67` JPY is `¥12,346` |
| Cash rounding (CLDR `cashDigits` and `cashRounding`: CHF and CAD to 0.05) | In the data, not used on `main`. In review: [#9003](https://github.com/unicode-org/icu4x/pull/9003) renames the option `usage` to `sign`, and [#9004](https://github.com/unicode-org/icu4x/pull/9004) adds `usage: Cash` ([#8188](https://github.com/unicode-org/icu4x/issues/8188)) |
| Rounding mode | Half-expand. UTS #35 says half-even, ECMA-402 defaults to half-expand, and `CompactDecimalFormatter` rounds half-even |
| Compact | The amount is rounded twice: to the currency's digits, then by the compact formatter. ICU4J rounds once, with the compact rule |
| Caller overrides (ECMA-402 fraction and significant digits, `roundingIncrement`, `roundingMode`) | Not supported. `DecimalFormatter` has no such options either (`DecimalFormatterOptions` has only `grouping_strategy`) |

> [!IMPORTANT]
> **Decision needed: rounding.**
> - **Default mode:** half-even (UTS #35, ICU4J) or half-expand (ECMA-402)? 168 conformance cases depend on it.
> - **Compact:** round once, with the compact rule, as ICU4J does? 1,187 conformance cases depend on it.
> - **Caller overrides:** options of the currency formatter, or shared with the decimal formatter?

### 4.6 Which input types does the format function take?

**Today**

- One method for every constructor, full or compact: `format_fixed_decimal(&self, value: &Decimal) -> impl Writeable + Display`.
- `Decimal` is the only input type. The method copies it, rounds the copy to the currency's digits, and passes the unsigned part to the inner formatter (`DecimalFormatter` or `CompactDecimalFormatter`, through the sealed trait `AbstractFormatter`).
- Compact takes the same `&Decimal`. There is no currency form of `CompactDecimalFormatter::format_with_exponent`.

**Constraints**

- The currency decides the digits and the increment, so the input should be an exact amount, not a number that the caller already rounded ([#8146](https://github.com/unicode-org/icu4x/issues/8146)).
- Callers hold floats, integers, or `(units, nanos)` pairs. Going through `Decimal` costs a conversion and a copy.
- `Decimal` should mean the same thing in `DecimalFormatter` and here.
- This depends in part on Robert's work on a new input/output paradigm.

**Options** (from the [discussion on #8146](https://github.com/unicode-org/icu4x/issues/8146#issuecomment-5622578401))

| Option | Shape | Trade-off |
|---|---|---|
| A. Concrete types | One method per type: `(mantissa, precision)`, `(units, nanos)`, `f64` | The input carries no formatting choices; more methods over time |
| B. Input trait | One method that takes any type with the trait; `Decimal` implements it | Open to user types; one argument only, so pairs need a wrapper |
| C. Configure after creation | The input stays a plain number, and precision is set on the formatter (the plan for the compact formatter) | Needs one design for decimal, compact, and currency |

> [!IMPORTANT]
> **Decision needed: the input type.**
> - A, B, or C? Does it wait for the input/output work?
> - Does compact keep the same signature, or get its own method?
