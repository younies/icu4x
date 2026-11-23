# Units in ICU4X: pre-built units, composed units, and their data

| | |
| :--- | :--- |
| **Author** | Younies Mahmoud ([@younies](https://github.com/younies)) |
| **Status** | Draft for ICU4X team review |
| **Issue** | [#8678](https://github.com/unicode-org/icu4x/issues/8678) |
| **Epic** | [#8157](https://github.com/unicode-org/icu4x/issues/8157) (Units Formatter Graduation) |
| **Related** | [#6745](https://github.com/unicode-org/icu4x/issues/6745), [#8125](https://github.com/unicode-org/icu4x/issues/8125), [#8269](https://github.com/unicode-org/icu4x/issues/8269), [#2197](https://github.com/unicode-org/icu4x/issues/2197) |
| **Updated** | 2026-11-18 |

## Terminology

| Term in this doc | Meaning | Examples | Name in UTS #35 |
| :--- | :--- | :--- | :--- |
| Pre-built unit | A unit that has its own CLDR entry to format it | `meter`, `kilogram` | A unit with an "explicit translation"; a "precomposed" unit |
| Composed unit | A unit with no CLDR entry; formatted from other units' data and combining rules | `square-foot-per-hour` | A unit with a "generated translation" |
| Simple unit | One unit without a prefix or a power | `pound`, `gram`; not `kilogram` | "Simple unit" |
| Non-simple unit | A unit with a prefix or a power, or made of several units | `kilogram`, `square-meter`, `mile-per-hour` | "Complex unit", or "compound unit" |
| Unit category | CLDR's group for a unit; the first part of a long unit ID such as `length-meter` | `length`, `speed`, `mass` | "unitType", or "grouping" |
| Unit quantity | What a unit measures, from its base unit; often narrower than the category, and not every unit has one: `generic` and some composed units don't | `voltage` and `electric-current`; both are in the `electric` category | "Quantity" |

>**NOTE:** 
>A pre-built unit can be simple or non-simple. A composed unit could not be simple: CLDR 49 has an entry for every simple unit, so a simple unit is always pre-built.

<details>
<summary>Examples of pre-built and composed units</summary>

| Unit | Pre-built or composed | Simple or non-simple | Why |
| :--- | :--- | :--- | :--- |
| `meter` | Pre-built | Simple | One unit, no prefix, no power. |
| `pound` | Pre-built | Simple | One unit, no prefix, no power. |
| `kilogram` | Pre-built | Non-simple | The prefix `kilo-` on `gram`. |
| `square-meter` | Pre-built | Non-simple | A power. |
| `mile-per-hour` | Pre-built | Non-simple | A product with `-per-`. |
| `square-foot-per-hour` | Composed | Non-simple | No CLDR entry; formatted from `square-foot`, `hour`, and the per-unit rule. |
</details>

<details>
<summary>UTS #35 unit identifiers</summary>

UTS #35 names unit identifiers by their structure
([Unit Identifiers](https://www.unicode.org/reports/tr35/tr35-general.html#Unit_Identifiers)). Each
level includes the levels above it. The tracker's `complexity` field uses the first five names.

| Name in UTS #35 | What it adds | Examples |
| :--- | :--- | :--- |
| Simple unit ID | Nothing | `meter`, `foot`, `pound-force` |
| Prefixed unit ID | A prefix | `kilometer`, `centigram` |
| Single unit ID | A power | `square-foot`, `cubic-centimeter` |
| Core unit ID | Products and `-per-` | `kilometer-per-hour`, `kilogram-meter` |
| Mixed unit ID | `-and-` between units of one kind | `foot-and-inch` |
| Long unit ID | The category in front; to be deprecated | `length-meter` |

</details>

ICU calls a pre-built unit a built-in unit, and has three levels: single, compound, and mixed.

## Requirements

1. We need to support and format:
    - pre-built units,
    - composed units, which also use the per-unit data entry (`perUnitPattern`),
    - mixed units,
    - units that are converted for the locale (locale-aware unit conversion).

2. We need to support every option that ECMAScript has for formatting a unit:
    - Width (`unitDisplay` in ECMAScript; CLDR calls it the length): long, short, or narrow.
    - Rounding and digits: integer, fraction, and significant digits, `roundingMode`, `roundingIncrement`, `roundingPriority`, and `trailingZeroDisplay`.
    - Notation (`notation`): standard, scientific, engineering, or compact.
    - Sign display (`signDisplay`).
    - Grouping (`useGrouping`).
    - Numbering system (`numberingSystem`).
    - Output: a string, formatted parts, and ranges.

## Pre-built Units (example: `meter` and `kilogram`)

### What we need to format a pre-built unit

1. The unit's data entry from the CLDR data, found by:
    - the unit ID,
    - the locale,
    - the width (`long`, `short`, or `narrow`).
2. The locale's plural rules, to pick the pattern for the number from this data entry. Note: the plural rules apply to all the widths, `narrow`, `short`, and `long`.


### Current implementation

The units code is in [`icu_experimental`](https://github.com/unicode-org/icu4x/tree/main/components/experimental/src/dimension/units). It formats pre-built units in only five categories, which are written by hand: area, duration, length, mass, and volume.

#### The API (categorized units)

##### Core architecture

-   **Definition:** [`CategorizedFormatter<C>`](https://github.com/unicode-org/icu4x/blob/main/components/experimental/src/dimension/units/categorized_formatter.rs#L58) formats units for a specific category `C` (like [`Length`](https://github.com/unicode-org/icu4x/blob/main/components/experimental/src/measure/category/mod.rs#L68) or [`Mass`](https://github.com/unicode-org/icu4x/blob/main/components/experimental/src/measure/category/mod.rs#L73)), which determines the underlying data used.
-   **Settings:**
    -   **Inputs:** Takes preferences (locale + numbering system), a unit, and options.
    -   **Options:** only the width: `short` (the default), `long`, or `narrow`.

##### Constructor lookup order

Each of the three constructors searches cumulative tiers of data to find the unit:

| Constructor | Data searched, in order |
| :--- | :--- |
| **`try_new_core`** | `Core` |
| **`try_new_extended`** | `Core`, then `Extended` |
| **`try_new_outlier`** | `Core`, then `Extended`, then `Outlier` |

**Code example**

```rust
let formatter = CategorizedFormatter::<Area>::try_new_core(
    locale!("de-DE").into(),
    Area::square_meter(),
    UnitsFormatterOptions::default(),
)?;

let value = Decimal::from_str("1000")?;

// Formats the value using "de-DE" rules
// Expected Output: "1.000 m²" (German uses "." as a thousands separator)
formatter.format_fixed_decimal(&value); 
```

#### The units data

There are **15 markers**: 3 for each of the 5 categories. The three tiers say where CLDR's unit preferences use a unit:

| Tier | Which units | Example marker |
| :--- | :--- | :--- |
| **`Core`** | Units that the preferences use in the locale's region | [`UnitsNamesLengthCoreV1`](https://github.com/unicode-org/icu4x/blob/main/components/experimental/src/dimension/provider/units/categorized_display_names.rs#L39) |
| **`Extended`** | Units that the preferences use only in other regions | [`UnitsNamesLengthExtendedV1`](https://github.com/unicode-org/icu4x/blob/main/components/experimental/src/dimension/provider/units/categorized_display_names.rs#L41) |
| **`Outlier`** | Units that the preferences don't use | [`UnitsNamesLengthOutlierV1`](https://github.com/unicode-org/icu4x/blob/main/components/experimental/src/dimension/provider/units/categorized_display_names.rs#L43) |

> **_NOTE:_** The ICU4X committee uses the names tiny, light, and heavy.

-   **[Lookup Key](https://github.com/unicode-org/icu4x/blob/main/components/experimental/src/dimension/units/categorized_formatter.rs#L68-L78):** A unit's entry is retrieved using the **locale** and a composite key made of
    1. The **width** 
    2. The **CLDR unit ID**
    3. E.g., `short-meter`.
-   **Plural Forms:** The retrieved entry contains the formatting patterns, with one pattern mapped for each plural form.

    > **_NOTE:_** Every width (`long`, `short`, and `narrow`) has plural forms. For example, in English the `short` patterns of `day` are `{0} day` and `{0} days`.

#### Problems with the current implementation

Each problem below covers both the API and the data, where they are affected.

##### Problem 1: Categories and their markers are written by hand

The five category types, their 16 units, and the 15 data markers are all written by hand.

**Solution.** One code generator writes all three from CLDR:

- the category types, such as `Length` and `Mass`,
- the unit constants of each category (see `PrebuiltUnit` below),
- the data markers of each category, such as `UnitsNamesLengthCoreV1`.

>NOTE
> The generator must keep track of  each CLDR categories & the pre-built units in ICU4X, so a CLDR rename doesn't rename anything in ICU4X.
>If CLDR introduced a new category name, we can use type alias, so the data is stored once. For example, if CLDR renamed `length` to `tall`:

```rust
pub type UnitsNamesTallCoreV1 = UnitsNamesLengthCoreV1;
```

Two separate markers with the same data would store it twice: baked data removes duplicates
inside one marker, not across markers.

ICU4X already keeps the old name of a renamed type as an alias. For example, in `components/calendar/src/cal/mod.rs`:

```rust
#[deprecated(since = "2.1.0", note = "use `KoreanTraditional`")]
pub type Dangi = KoreanTraditional;
```

> **Committee discussion**
> - **Decision:** Use the template system.
> - **Notes:** It should be generated from a config file, by code generation.

##### Problem 2: The width is an option, and all widths share one marker

Today the width (`long`, `short`, or `narrow`) is passed in the options, and one marker holds
the data of all three widths. So every formatter ships all three widths.

**Solution.** Split both the data and the API by width, so an app ships only the width it uses.

*Data:* one marker per category and width:

- `UnitsNamesLengthLongCoreV1`
- `UnitsNamesLengthShortCoreV1`
- `UnitsNamesLengthNarrowCoreV1`

> **Committee discussion (data)**
> - **Decision:** Category level. LGTM: @manish, @sffc, @younies.
> - **Notes:**
>     - @sffc: hyper-specific markers, like the finest of granularity. For example: `MeterLengthLongV1`, `MeterLengthShortV1`, and `MeterLengthNarrowV1`.
>     - @manish: my view is that we do not need to be hyper-specific. In other things we have everything in the marker; in units, there is no locale dependence. I think the categorized marker is good here, and I feel more comfortable with it.
>     - @sffc: the category is the right level here, because for smart units we will need all the length units. Hyper-specific markers are not necessary, especially if we have tiny, light, and heavy.
>     - @younies: we already have some markers at the category level.

*API:* there are two ways to choose the width:

| Choice | Example | Cost |
| :--- | :--- | :--- |
| Three formatter types | `CategorizedFormatterLong`, `CategorizedFormatterShort`, `CategorizedFormatterNarrow` | Three types to name, document, and keep the same |
| Constructors per width on one type | `CategorizedFormatter::try_new_long_core` | More constructors on one type |

The currency formatter already uses the second shape (`try_new_symbol`, `try_new_name`, `try_new_code`), so I propose that one.

> **Committee discussion (API)**
> - **Decision:** LGTM.
> - **Notes:**

*Data, after measuring the split:* I first implemented one marker per width in [#8767](https://github.com/unicode-org/icu4x/pull/8767) and measured the baked data. One marker per width costs an app that uses more than one width, because a name that is the same in two widths is stored in each marker. Baked data removes duplicates only inside one marker. In CLDR 49, 4,149 of the 7,638 short entries (54%) are the same as the narrow entry of the same locale and unit.

So I propose two markers per category and tier: one for `long`, and one for `short` and `narrow` together. #8767 now implements this.

- `UnitsNamesLengthLongTinyV1`: the key is the unit, such as `meter`.
- `UnitsNamesLengthShortNarrowTinyV1`: the key is the width and the unit, such as `short-meter` and `narrow-meter`.

The API is still one constructor per width, such as `try_new_long_tiny`, `try_new_short_tiny`, and `try_new_narrow_tiny`. The short and the narrow constructors load the same marker.

Size of the baked data of the five categories, all tiers (lookup and payloads). A column is what an app ships when it uses only those widths:

| Layout | Long only | Short only | Narrow only | Short and narrow | All three widths |
| :--- | ---: | ---: | ---: | ---: | ---: |
| One marker for all widths (before #8767) | 1,169 KB | 1,169 KB | 1,169 KB | 1,169 KB | 1,169 KB |
| One marker per width (first version of #8767) | 749 KB | 304 KB | 307 KB | 611 KB | 1,360 KB |
| **`long`, and `short` with `narrow` (#8767 now)** | 749 KB | 508 KB | 508 KB | 508 KB | 1,257 KB |
| The same, with only the essential units in tiny (test) | 721 KB | 472 KB | 472 KB | 472 KB | 1,193 KB |

The same for the tiny tier alone:

| Layout | Long only | Short only | Narrow only | Short and narrow | All three widths |
| :--- | ---: | ---: | ---: | ---: | ---: |
| One marker for all widths (before #8767) | 342 KB | 342 KB | 342 KB | 342 KB | 342 KB |
| One marker per width (first version of #8767) | 217 KB | 83 KB | 84 KB | 167 KB | 384 KB |
| **`long`, and `short` with `narrow` (#8767 now)** | 217 KB | 145 KB | 145 KB | 145 KB | 362 KB |
| The same, with only the essential units in tiny (test) | 78 KB | 69 KB | 69 KB | 69 KB | 147 KB |

What the tables show:

- An app that uses `short` and `narrow`, or all three widths, ships 103 KB less with the merged marker (21 KB less in the tiny tier).
- An app that uses only `short` or only `narrow` ships about 200 KB more (about 62 KB more in the tiny tier), because it gets the other width too.
- An app that uses only `long` ships the same.
- Against one marker for all widths, the merged layout saves 420 KB for an app that uses only `long`, and 661 KB for an app that uses `short`, `narrow`, or both.
- For an app that needs all three widths, one marker for all widths is still the smallest: 88 KB less than the merged layout. An ECMAScript implementation is such an app, because the width is chosen at run time.

The last row of each table is a test of another rule for the tiers (see Problem 4), on the same layout as #8767. Today tiny has the essential units and the units that the unit preferences use in the locale's region. In the test, tiny has only the essential units, light has every other unit that the unit preferences use in any region, and heavy has the rest. What the test shows:

- Tiny gets 215 KB smaller for all three widths (362 KB to 147 KB). It has only the ten units of the duration formatter and `meter`, so area, mass, and volume have nothing in tiny.
- Tiny and light together get 63 KB smaller (688 KB to 625 KB), and so do all tiers together. The tier of a unit no longer depends on the region, so the entry of a locale is in the same marker as the entry of its parent, and 2,479 fewer entries are stored.
- The cost: an app that formats the units its region prefers, such as `kilometer` or `mile`, needs the light constructors. It ships 625 KB, where it ships 362 KB today.
- It fixes [#8125](https://github.com/unicode-org/icu4x/issues/8125). Every locale has the same units in tiny, so the root locale can't hide the locale's own name. With the test data, `en-US` long `square-meter` formats as "1,000 square meters" from the light constructor, and the tiny constructor returns an error.

> **_NOTE:_** These numbers are from an AI assistant, and they need a review. Every row is measured: it is from the `fingerprints.csv` that datagen wrote for that layout. The test row is not in a PR.

> **Committee discussion (data, after measuring)**
> - **Decision:** TBD
> - **Notes:**

##### Problem 3: The name of the formatter

Do we recommend the current name `CategorizedFormatter`?

**Solution.** We can name it:

- `MeasureFormatter`
- `UnitFormatter`
- `PrebuiltUnitFormatter`
- ... etc.

> **Committee discussion**
> - **Decision:** TBD
> - **Notes:**

##### Problem 4: The split into `Core`, `Extended`, and `Outlier`

Distinguishing between `Core` and `Extended` causes some issues:

- There will be different data in `Core` based on the locale, which will not help in deduplication, especially in the short and narrow data.
- With locale fallback, a request for `meter` in `Core` for `en-US` goes from `en-US` to `en` to `und`. `und` has a `Core` entry for `meter`, so the user gets the root name, and not an error that tells them to use `Extended`.

**Solution.** I propose to combine `Core` and `Extended` into just `Core`. Then there is only `Core` for all the units in the unit preferences, and `Outlier` for the other units.

> **Committee discussion**
> - **Decision:** We can have a set of units that is always in tiny (like `meter`, and `week`, which the duration formatter uses). The extra units are the locale-specific units from the unit preferences. Then there are light and heavy. LGTM: @manish, @sffc, @younies, Henri (`meter` in tiny).
> - **Notes:**
>     - @manish: there are smart units. We want core to be used for the locale, and the first point is interesting to me.
>     - @sffc: on the comment from Henri, that we want to make the other locale: I am not sure if the deduplication is a problem, and it is infrastructure.
>     - @younies: if it is just an infrastructure issue, we can keep tiny, light, and heavy.
>     - @manish: we can have a set of units that is always in tiny (like `meter`, and `week`, which the duration formatter uses), and the extra units are the locale-specific units from the unit preferences.

##### Problem 5: There is no split based on simple or non-simple units

This will come later, but we can discuss it here. To format composed units, we will need:

1. composition rules
2. simple units
3. per-unit data

**Solution.** I propose to split the units based on simplicity, for example `UnitsNamesLengthLongCoreSimpleV1` for simple units and `UnitsNamesLengthLongCoreNonSimpleV1` for non-simple units.

For the per-unit data, I propose 3 markers in total, one per width, keyed by unit ID: `UnitsPerUnitLongV1`, `UnitsPerUnitShortV1`, and `UnitsPerUnitNarrowV1`. The same split as the names (22 categories, 3 widths, 2 tiers, and simple or non-simple) would give 264 per-unit markers, but in CLDR 49 only 28 units in 5 categories have a per-unit pattern.

> **Committee discussion**
> - **Decision:** TBD
> - **Notes:**

##### Problem 6: The representation of the pre-built unit IDs

Today the key of a unit's data entry contains the full CLDR ID of the pre-built unit, for example `kilogram`, `kilometer-per-hour`, or `mile-per-hour`.
These long strings make the data marker keys bigger.

**Solution.** I propose a fixed numeric ID for every pre-built unit, especially the simple ones. The IDs are auto-generated and never change:
- A new unit gets a new ID.
- A removed unit keeps its ID, and no other unit reuses it.


The IDs need to be stored in one place, in a data marker or in generated code. Each time the generator runs, it reads the old IDs first, and then gives new IDs only to the new units.


**How to do it in ICU4X.** ICU4X already has the two pieces:
- `components/experimental/src/measure/parser/ids.rs` is a table from the name of a simple unit to its ID. It has 158 names, it is edited by hand, and its rule is "Identifiers are immutable".
- `cargo make codegen` writes Rust files from text files that are checked in. For example, it writes `components/properties/src/enum_values.rs` from the files in `components/properties/data/`. `cargo make codegen-check` fails when the two are out of sync.
Suggested steps:
1. Add a checked-in file, `units_info.json` (see "How the code generator tracks the IDs" below), with an entry per unit: the ID, the CLDR name, and its status. Its first version comes from today's `ids.rs`, so no existing ID changes.
2. Add a step to `cargo make codegen` that reads this file and the CLDR unit list. It appends each new unit with the next free ID, flags a unit that CLDR removed, and never changes or deletes a line.
3. The same step writes the Rust code from the file: the parser table for the simple units, and the `PrebuiltUnit` constants. A removed unit becomes a `#[deprecated]` constant.
4. Datagen puts the ID in the key in place of the name: `short-85` where it is `short-meter` today, or just `85` with a marker per width.
Notes:
- The non-simple pre-built units, such as `kilometer-per-hour`, aren't in `ids.rs` today. They get new IDs after the existing ones.
- The IDs go in generated code and not in a data marker, because the `PrebuiltUnit` constants need them at compile time. The `UnitsIdV1` marker is already filled from `ids.rs`.
- The formatter takes the ID from the constant, so it doesn't need the name table at run time.

> **_NOTE:_** "How to do it in ICU4X" is a suggestion from an AI assistant, and it needs a review.

> **Committee discussion**
> - **Decision:** TBD
> - **Notes:**

##### Problem 7: Units that take their patterns from another unit

In CLDR's `root.xml`, 8 units have no patterns of their own. Each one points to another unit with an `<alias>`:

| Unit | Aliased to |
| :--- | :--- |
| `year-person`, `month-person`, `week-person`, `day-person` | `year`, `month`, `week`, `day` |
| `foodcalorie` | `kilocalorie` |
| `dot`, `dot-per-inch`, `dot-per-centimeter` | `pixel`, `pixel-per-inch`, `pixel-per-centimeter` |

The alias gives the first unit the patterns of the second unit. It is not a rename: both units are valid.

In the CLDR 49 data, the 8 units are in two groups:

- The four `-person` units: the alias is a replacement. The unit always uses the patterns of the pre-built unit it points to, because no locale has patterns for it that differ. `year-person`, `month-person`, and `week-person` have no entry in any locale. `day-person` has an entry in 161 locales: 139 have only the gender, and 22, such as German, repeat the long patterns of `day`. I think that is a bug in the CLDR data, and it needs to be solved in CLDR.
- `foodcalorie` and the three `dot` units: the alias is a fallback. Most locales have their own patterns for these units, and they differ from the second unit. For example, English has `{0} Calories` for `foodcalorie` and `{0} kilocalories` for `kilocalorie`. 365 locales have patterns for `foodcalorie` that differ from the patterns of `kilocalorie`, and 385 to 423 locales have such patterns for each `dot` unit. The alias applies only in a locale that has no patterns for the unit.

The problem for ICU4X is that cldr-json, which it reads, has no entry for a unit in a locale that has no patterns for it. For example, in cldr-json 49 German has nothing for `year-person`. So ICU4X finds no data for it, although CLDR resolves it to `year`.

Two of these units, `year-person` and `month-person`, are in the unit preferences (usage `person-age`), and no locale has its own patterns for them today.

**Solution.** Datagen follows the alias when it writes the data:

- The generator keeps the 8 aliases in its unit table. They are in CLDR's `root.xml`.
- For each locale and width, if the unit has no patterns of its own, datagen writes its entry with the patterns of the unit it is aliased to.
- The unit keeps its own ID and its own constant, such as `Duration::YEAR_PERSON`. So nothing changes in the API when a locale adds its own patterns later.
- When both units are in the same marker, the baked data stores the patterns once, because it removes duplicates inside one marker.

> **_NOTE:_** This problem and its solution are a suggestion from an AI assistant, and they need a review.

> **Committee discussion**
> - **Decision:** TBD
> - **Notes:**

#### Current implementation of the measure units (`MeasureUnit`)

`MeasureUnit` is a struct that holds the parts of a unit:

```rust
pub struct MeasureUnit {
    id: Option<&'static str>,    // the CLDR ID; only the category constructors set it
    single_units: SingleUnitVec, // the single units; no allocation for one or two units
    constant_denominator: u64,   // 0 when there is no constant
}
```

```rust
// icu::experimental::measure::provider::single_unit
pub struct SingleUnit {
    pub power: i8,           // e.g. 2 for square-, -1 when after "per"
    pub si_prefix: SiPrefix, // SI or binary prefix
    pub unit_id: u16,        // index into hand-written table (157 units, measure/parser/ids.rs)
}
```


```rust
// Example: "liter-per-100-kilometer"
MeasureUnit {
    id: None,
    single_units: [
        SingleUnit { power:  1, si_prefix: { power: 0, base: Decimal }, unit_id: liter }, // liter
        SingleUnit { power: -1, si_prefix: { power: 3, base: Decimal }, unit_id: meter }, // per kilometer
    ],
    constant_denominator: 100,
}
```

**16 hand-written constructors:** 
Duration 10 · Mass 2 · Volume 2 · Length 1 · Area 1

#### Problems with the current implementation of the measure units (`MeasureUnit`)

The `MeasureUnit` struct is very efficient for the internal representation of a measure unit, in a way that we can:
- convert the unit (extract the units conversion data)
- know the internal structure like
    - How many single units
    - Constant and so on

But a user who needs just to format a pre-built unit needs just to have the unit to format it.

For example: `Length::METER` or `Mass::KILOGRAM`.

##### Proposal for `PrebuiltUnit`

Having a struct called `PrebuiltUnit` that holds the ID of the pre-built unit. The category is a type parameter, and the units are constants on their category, as shown in the examples below:

```rust
pub struct PrebuiltUnit<C: MeasureUnitCategory>(u16, PhantomData<C>); // the unit ID
```

- The numbers are the unit IDs that the parser table has today.
- `PhantomData` is there because Rust doesn't allow a type parameter that no field uses.
- The category in the type is what lets a formatter ship the data of one category only.
- It is a struct with constants and not an enum, because the units are 238 and grow with each CLDR release. ICU4X's guide (`documents/design/enums_or_ids.md`) asks whether the set is fixed and whether it has 30 or fewer items. Both answers are no here, and that points to an ID.

##### The constant table of each category

Each category struct lists all the pre-built units of its category as constants. The constants are generated, and each one holds a `u16` number:

- **The number is unique forever.** A number is never changed and never given to another unit, even after its unit is removed.
- **A new unit gets the next free number.**
- **A replaced unit.** When CLDR replaces a unit with a new unit, the new unit gets a new number. The old constant stays, is marked `#[deprecated]`, and points to the new constant. This keeps track of the deprecated units, and code that uses the old constant still works.
- **An alias.** A unit that CLDR lists as an alias of another unit in the same category gets a constant too. The constant points to the unit it is an alias of, so it has no number of its own.
- **When to keep deprecated constants.** Before our first stable release, a replaced unit is removed and not kept. From the first release on, a replaced unit is kept as a deprecated constant.

For example, if CLDR replaced `metric-ton` with `tonne` after our first release:

```rust
impl Mass {
    pub const KILOGRAM: PrebuiltUnit<Mass> = PrebuiltUnit(75, PhantomData);
    pub const TONNE: PrebuiltUnit<Mass> = PrebuiltUnit(146, PhantomData); // the new unit gets a new number

    #[deprecated(note = "CLDR replaced metric-ton with tonne")]
    pub const METRIC_TON: PrebuiltUnit<Mass> = Mass::TONNE; // the replaced unit points to the new unit
}
```

An alias is written the same way as the replaced unit, but without `#[deprecated]`:

```rust
impl Length {
    pub const METER: PrebuiltUnit<Length> = PrebuiltUnit(85, PhantomData);
    pub const METRE: PrebuiltUnit<Length> = Length::METER; // a hypothetical alias of meter
}
```

Because the replaced unit and the alias are the same value as their target, the data has one entry for the target only.

##### How the data is represented

Datagen uses the unit's ID number in the data key, and not the CLDR name of the pre-built unit. Today the key is the width and the name, for example `short-kilogram`. With the ID, if the ID of `KILOGRAM` is `158`:

| | Key of the data entry |
| :--- | :--- |
| Today | `short-kilogram` |
| With the ID, one marker for all widths | `short-158` |
| With the ID, one marker per width (see Problem 2) | `158` |

> **_NOTE:_** If we split the markers by width (CLDR calls it the length), as we agreed in Problem 2, the width is in the marker and not in the key. So the key is the ID only, for example `158`.

- **Smaller data.** A key such as `158` is at most 5 digits, while a name such as `kilometer-per-hour` is often more than 10 characters. Every entry in every locale has a key, so this reduces the size of the generated data.
- **The formatter needs no name table.** It takes the ID from the constant, such as `Mass::KILOGRAM`, and builds the key from the number.
- **Replaced units and aliases add no data.** Their constants have the same ID as their target, so they load the target's entry.
- **The ID never changes**, so a key in data built with an older version still finds the same unit.

##### How the code generator tracks the IDs

A checked-in file, `units_info.json`, is the source of truth for the code generation of all the units. The code generator updates it from the CLDR data first, and then writes all the Rust code and the datagen tables from it.

The file keeps track of:

- **The ID of every unit**, including the units that are no longer in CLDR, so that no ID is ever reused.
- **New units**, which get the next free ID.
- **Deprecated units**: units that CLDR replaced after our first release, and the ID of the unit that replaced each one.
- **Removed units**: units that CLDR replaced before our first release. Their IDs stay reserved, but no constant is generated for them.
- **Aliases**, and the unit each one is an alias of.
- **The category** of each unit.

Later, the file can hold more information that the generator or the formatter needs, for example whether a unit is simple, prefixed, single, core, or mixed (see the UTS #35 levels in [Terminology](#terminology)).

A draft of one entry for each status:

```json
{
  "next_id": 159,
  "units": {
    "kilogram":   { "id": 75,  "category": "mass",   "status": "active" },
    "tonne":      { "id": 146, "category": "mass",   "status": "active" },
    "metric-ton": { "id": 140, "category": "mass",   "status": "deprecated", "replaced_by": "tonne" },
    "meter":      { "id": 85,  "category": "length", "status": "active" },
    "metre":      {            "category": "length", "status": "alias", "alias_of": "meter" },
    "old-unit":   { "id": 12,  "category": "length", "status": "removed" }
  }
}
```

The code generator runs in two phases:

**Phase 1: update `units_info.json` from the CLDR data.**

1. It reads `units_info.json` and the CLDR unit data.
2. It gives each unit that is new in CLDR the next free ID, and increases `next_id`.
3. It marks each unit that CLDR replaced as `deprecated` if we have had our first release, or as `removed` if not.
4. It never changes or deletes the ID of a unit.

**Phase 2: generate the code from `units_info.json` only.**

5. It writes the Rust code from the file: the constants of each category, the parser table, and the tables that datagen uses to put the ID in the keys.

> **_NOTE:_** Phase 2 reads only `units_info.json`, and not the CLDR data. So a reviewer can see every change to the units in the diff of `units_info.json`, before any code changes.

> **_NOTE:_** Phase 1 fails if a new ID would exceed `u16::MAX` (65,535), and we need to make a decision then. This is very unlikely: today there are about 300 IDs, so CLDR can add, deprecate, and replace units for a very long time before we reach the limit.

`cargo make codegen-check` fails if `units_info.json` or the generated code is out of date with the CLDR data.

> **_NOTE:_** This replaces the checked-in text file in Problem 6. The first version of `units_info.json` comes from today's `ids.rs`, so no existing ID changes.

> **Committee discussion**
> - **Decision:** TBD
> - **Notes:**

## Pre-built Unit Conversion

Today, [`UnitsInfoV1`](https://github.com/unicode-org/icu4x/blob/main/components/experimental/src/units/provider.rs#L21) stores [`ConversionInfo`](https://github.com/unicode-org/icu4x/blob/main/components/experimental/src/units/provider.rs#L86) for simple units, and `ConverterFactory` expands units into base-unit power maps at runtime. We will keep this general marker for simple units (used for general and composed units, and possibly removed later) alongside a new set of per-category markers for pre-built units.

Each category gets its own locale-less marker (`LengthUnitsInfoV1`, `MassUnitsInfoV1`, etc.), looked up by `unit_id` as an auxiliary key (`DataMarkerAttributes`). It uses `attributes_domain = "units"` without `is_singleton = true` (matching [`TransliteratorRulesV1`](https://github.com/unicode-org/icu4x/blob/main/components/experimental/src/transliterate/provider.rs#L32-L40), since `is_singleton = true` rejects attribute-keyed entries). A converter or formatter for category `C` then loads only the two requested `unit_id` entries from `C`'s marker.

Because CLDR's pre-built units are a fixed set (`238` units in CLDR 49), datagen can precompute each unit's conversion to its base unit ahead of time. We assign a fixed `UnitId` to each canonical base dimension and track those IDs in `units_info.json`, so we never compare base-unit lists at runtime. Below, we split this design into three parts for discussion: standard unit-to-unit conversion, unit-to-reciprocal conversion, and custom conversion code for special units such as `beaufort`.

### 1. Unit-to-unit conversion

Each pre-built unit's entry holds the ID of its base unit and how the unit converts to that base unit:

```rust
/// The entry of one pre-built unit.
pub struct ConversionInfo {
    pub base_unit: UnitId,
    pub conversion: Conversion,
}

/// How a unit converts to its `base_unit`.
#[non_exhaustive]
pub enum Conversion {
    /// `base = value * factor`
    Factor(IcuRatio),
    /// `base = value * factor + offset`
    FactorAndOffset { factor: IcuRatio, offset: IcuRatio },
}
```

For example:

| Unit | `base_unit` | `conversion` |
| :--- | :--- | :--- |
| `foot` | `meter` | `Factor(0.3048)` |
| `celsius` | `kelvin` | `FactorAndOffset { factor: 1, offset: 273.15 }` |
| `fahrenheit` | `kelvin` | `FactorAndOffset { factor: 5/9, offset: 2298.35/9 }` |
| `kilometer-per-hour` | `meter-per-second` | `Factor(1000/3600)` |

> **_NOTE:_** `exactness` (`Exact` vs `Approximate`) and zero-copy byte encoding for `IcuRatio` follow today's [`ConversionInfo`](https://github.com/unicode-org/icu4x/blob/main/components/experimental/src/units/provider.rs#L86). The stored entry holds the kind as a tag without fields next to those bytes, because `#[zerovec::make_ule]` does not take an enum with fields.

To convert a value between two pre-built units in the same category, the converter checks `from.base_unit == to.base_unit` and builds one of today's [`UnitsConverterInner`](https://github.com/unicode-org/icu4x/blob/main/components/experimental/src/units/converter.rs#L80) variants (`f1` and `o1` are the first unit's factor and offset, `f2` and `o2` are the second unit's, and a missing offset is `0`):

- **Proportional (both entries are `Factor`):** Multiply by `f1 / f2`. For example, 3 `foot` to `meter` builds `Proportional { factor: 0.3048 }` and gives `0.9144`.
- **Offset (one or both entries are `FactorAndOffset`):** Multiply by `f1 / f2` and add `(o1 - o2) / f2`. For example, 100 `celsius` to `fahrenheit` builds `Offset { factor: 9/5, offset: 32 }` and gives `212`.
- **Different `base_unit`:** Return an error. Units in the same CLDR category are not always convertible (`duration` splits `year` and `month` from `second` and `night`, `electric` has 6 groups, `concentr` has 5).

```rust
enum UnitsConverterInner {
    /// `value * factor`
    Proportional { factor: IcuRatio },
    /// `value * factor + offset`
    Offset { factor: IcuRatio, offset: IcuRatio },
}

impl UnitsConverterInner {
    fn try_new(from: &ConversionInfo, to: &ConversionInfo) -> Option<Self> {
        if from.base_unit == to.base_unit {
            return Some(match (&from.conversion, &to.conversion) {
                (Conversion::Factor(f1), Conversion::Factor(f2)) => {
                    Self::Proportional { factor: f1 / f2 }
                }
                (c1, c2) => {
                    let ((f1, o1), (f2, o2)) = (c1.factor_and_offset(), c2.factor_and_offset());
                    Self::Offset { factor: f1 / f2, offset: (o1 - o2) / f2 }
                }
            });
        }
        None
    }

    fn convert(&self, value: f64) -> f64 {
        match self {
            Self::Proportional { factor } => value * factor,
            Self::Offset { factor, offset } => value * factor + offset,
        }
    }
}
```

> **Committee discussion**
> - **Decision:** TBD
> - **Notes:**

### 2. Unit-to-reciprocal conversion

Some pre-built units in the same category measure inverse quantities, so their base units are reciprocals of each other rather than equal:

- `mile-per-gallon` (`meter-per-cubic-meter`) and `liter-per-100-kilometer` (`cubic-meter-per-meter`) in `consumption`.
- `ohm` and `siemens` in `electric`.

To support these pairs without runtime base-unit algebra, we assign a `UnitId` to the reciprocal of each canonical base dimension in `units_info.json` and add `reciprocal_unit` to `ConversionInfo`:

```rust
pub struct ConversionInfo {
    pub base_unit: UnitId,
    pub reciprocal_unit: UnitId, // ID of the reciprocal of `base_unit`
    pub conversion: Conversion,
}
```

| Unit | `base_unit` | `reciprocal_unit` | `conversion` |
| :--- | :--- | :--- | :--- |
| `mile-per-gallon` | `meter-per-cubic-meter` | `cubic-meter-per-meter` | `Factor(1609.344/0.003785411784)` |
| `liter-per-100-kilometer` | `cubic-meter-per-meter` | `meter-per-cubic-meter` | `Factor(0.001/100000)` |

The converter keeps today's `Reciprocal` variant. When `from.base_unit != to.base_unit`, it checks `from.base_unit == to.reciprocal_unit`: if both entries are `Conversion::Factor`, it builds `Reciprocal { factor: f1 * f2 }`.

```rust
enum UnitsConverterInner {
    Proportional { factor: IcuRatio },
    Offset { factor: IcuRatio, offset: IcuRatio },
    /// `1 / (value * factor)`
    Reciprocal { factor: IcuRatio },
}

// Added before `None` in `UnitsConverterInner::try_new`:
if from.base_unit == to.reciprocal_unit {
    if let (Conversion::Factor(f1), Conversion::Factor(f2)) = (&from.conversion, &to.conversion) {
        return Some(Self::Reciprocal { factor: f1 * f2 });
    }
}
```

For 30 `mile-per-gallon` to `liter-per-100-kilometer`, `factor` is `(1609.344/0.003785411784) * (0.001/100000)` and `1 / (30 * factor)` gives about `7.84`.

> **_NOTE:_** Check `from.base_unit == to.base_unit` before `from.base_unit == to.reciprocal_unit` so dimensionless units (`percent`, `radian`), whose base and reciprocal are the same, do not match as reciprocal. Alternatively, `reciprocal_unit` can be `Option<UnitId>`.

> **Committee discussion**
> - **Decision:** TBD
> - **Notes:**

### 3. Custom conversion for specific units (example: `beaufort`)

CLDR has conversions that a factor and an offset cannot describe. Such a unit sets `special` instead of `factor` and `offset` ([UTS #35, Unit Conversion](https://www.unicode.org/reports/tr35/tr35-info.html#Unit_Conversion)). Today the only one is `beaufort` in `speed`:

```xml
<convertUnit source='beaufort' baseUnit='meter-per-second' special='beaufort' systems="metric_adjacent"/>
```

Today ICU4X ignores `special` in datagen and defaults a missing `factor` to `1`, so `beaufort` converts as `1 meter-per-second` ([#8673](https://github.com/unicode-org/icu4x/issues/8673)). If we decide not to ship custom conversion code yet, datagen should skip `special` units (write no `ConversionInfo` entry for them) so requesting a converter returns an error instead of a wrong number ([#8674](https://github.com/unicode-org/icu4x/pull/8674)).

The Beaufort scale is a list of whole numbers from `0` to `17`, where each number stands for a range of wind speeds. ICU supports it in code ([`units_converter.cpp`](https://github.com/unicode-org/icu/blob/main/icu4c/source/i18n/units_converter.cpp)) with a table of the lowest speed of each number in `meter-per-second` (`minMetersPerSecForBeaufort`) and two functions:

- **From `beaufort` to `meter-per-second` (`scaleToBase`):** Round the value to the nearest whole number (values above `17` clamp to `17`) and return the middle of its range.
- **From `meter-per-second` to `beaufort` (`baseToScale`):** Find the range that holds the speed and return its number.

If we want to support custom conversions like `beaufort` in ICU4X, we add a `Custom` variant to `Conversion`, with one `CustomConversion` variant per supported `special` value in CLDR:

```rust
#[non_exhaustive]
pub enum Conversion {
    Factor(IcuRatio),
    FactorAndOffset { factor: IcuRatio, offset: IcuRatio },
    Custom(CustomConversion),
}

#[non_exhaustive]
pub enum CustomConversion {
    Beaufort,
}
```

- **One kind per entry:** UTS #35 does not allow `special` together with `factor` or `offset`, and the enum enforces that. `beaufort` gets `ConversionInfo { base_unit: meter_per_second, reciprocal_unit: second_per_meter, conversion: Custom(Beaufort) }`, while the scale table and its two functions live in code.
- **Future `special` values:** A new `special` value in CLDR gets no entry until its variant and functions are added, so converting it returns an error.
- **Simple-unit marker:** `UnitsInfoV1` needs the same `Custom` kind if general and composed converters also support `beaufort`.

On the converter side, `UnitsConverterInner` gets a `Custom` variant that converts in two steps through `base_unit` (`to.from_base(from.to_base(value))`) when `from.base_unit == to.base_unit` and either unit is `Custom`:

```rust
enum UnitsConverterInner {
    Proportional { factor: IcuRatio },
    Reciprocal { factor: IcuRatio },
    Offset { factor: IcuRatio, offset: IcuRatio },
    /// Two steps through `base_unit`, where one or both steps use custom code.
    Custom { from: Conversion, to: Conversion },
}

// Example call: 5 `beaufort` to `kilometer-per-hour`
let converter = UnitsConverterInner::try_new(&beaufort, &kilometer_per_hour)?; // `Custom`
let result = converter.convert(5.0); // 33.84
```

**Example: `beaufort` and `kilometer-per-hour`**

| Beaufort number | Lowest speed (`meter-per-second`) |
| :--- | :--- |
| 4 | 5.5 |
| 5 | 8.0 |
| 6 | 10.8 |

- **5 `beaufort` to `kilometer-per-hour`:** Range `5` is `8.0` to `10.8`, whose middle is `9.4` `meter-per-second`. Dividing by `kilometer-per-hour`'s factor `1000/3600` gives `33.84` `kilometer-per-hour`.
- **36 `kilometer-per-hour` to `beaufort`:** Multiplying by `1000/3600` gives `10` `meter-per-second`, which falls in `8.0` to `10.8`, giving `5` `beaufort`. Because Beaufort results are whole numbers, converting `10` `meter-per-second` to `beaufort` and back gives `9.4` `meter-per-second`.
- **Exact range boundaries:** At `8.0` `meter-per-second`, ICU4J returns `5` `beaufort`, whereas ICU4C returns the number below for 6 of the 18 boundaries (`4` for `8.0`). To confirm with ICU.

<details>
<summary>Full Rust sketch combining all three parts and the <code>beaufort</code> helpers</summary>

```rust
enum UnitsConverterInner {
    Proportional { factor: IcuRatio },
    Reciprocal { factor: IcuRatio },
    Offset { factor: IcuRatio, offset: IcuRatio },
    Custom { from: Conversion, to: Conversion },
}

impl UnitsConverterInner {
    fn try_new(from: &ConversionInfo, to: &ConversionInfo) -> Option<Self> {
        if from.base_unit == to.base_unit {
            return Some(match (&from.conversion, &to.conversion) {
                (Conversion::Factor(f1), Conversion::Factor(f2)) => {
                    Self::Proportional { factor: f1 / f2 }
                }
                (Conversion::Custom(_), _) | (_, Conversion::Custom(_)) => {
                    Self::Custom { from: from.conversion.clone(), to: to.conversion.clone() }
                }
                (c1, c2) => {
                    let ((f1, o1), (f2, o2)) = (c1.factor_and_offset()?, c2.factor_and_offset()?);
                    Self::Offset { factor: f1 / f2, offset: (o1 - o2) / f2 }
                }
            });
        }
        if from.base_unit == to.reciprocal_unit {
            if let (Conversion::Factor(f1), Conversion::Factor(f2)) = (&from.conversion, &to.conversion) {
                return Some(Self::Reciprocal { factor: f1 * f2 });
            }
        }
        None
    }

    fn convert(&self, value: f64) -> f64 {
        match self {
            Self::Proportional { factor } => value * factor,
            Self::Reciprocal { factor } => 1.0 / (value * factor),
            Self::Offset { factor, offset } => value * factor + offset,
            Self::Custom { from, to } => to.from_base(from.to_base(value)),
        }
    }
}

impl Conversion {
    fn factor_and_offset(&self) -> Option<(f64, f64)> {
        match self {
            Self::Factor(factor) => Some((*factor, 0.0)),
            Self::FactorAndOffset { factor, offset } => Some((*factor, *offset)),
            Self::Custom(_) => None,
        }
    }

    fn to_base(&self, value: f64) -> f64 {
        match self {
            Self::Factor(factor) => value * factor,
            Self::FactorAndOffset { factor, offset } => value * factor + offset,
            Self::Custom(custom) => custom.to_base(value),
        }
    }

    fn from_base(&self, base: f64) -> f64 {
        match self {
            Self::Factor(factor) => base / factor,
            Self::FactorAndOffset { factor, offset } => (base - offset) / factor,
            Self::Custom(custom) => custom.from_base(base),
        }
    }
}

impl CustomConversion {
    fn to_base(self, value: f64) -> f64 {
        match self {
            Self::Beaufort => beaufort_to_base(value),
        }
    }

    fn from_base(self, base: f64) -> f64 {
        match self {
            Self::Beaufort => base_to_beaufort(base),
        }
    }
}

/// Lowest speed of each Beaufort number 0..=17 in `meter-per-second` (last value closes range 17).
const BEAUFORT_LOWEST_SPEEDS: [f64; 19] = [
    0.0, 0.3, 1.6, 3.4, 5.5, 8.0, 10.8, 13.9, 17.2, 20.8, 24.5, 28.5, 32.7, 36.9, 41.4, 46.1, 51.1, 55.8, 61.4,
];

fn beaufort_to_base(value: f64) -> f64 {
    let number = (value.abs().round() as usize).min(17);
    (BEAUFORT_LOWEST_SPEEDS[number] + BEAUFORT_LOWEST_SPEEDS[number + 1]) / 2.0
}

fn base_to_beaufort(speed: f64) -> f64 {
    let speed = speed.abs();
    let number = BEAUFORT_LOWEST_SPEEDS[..18].iter().rposition(|lowest| *lowest <= speed).unwrap_or(0);
    number as f64
}
```

The sketch uses `f64` for values and treats a factor as a plain number to stay short. Today's converter is generic over the number type, so the custom functions need a conversion across each supported number type.

</details>

> **_NOTE:_** The `Conversion` and `CustomConversion` enums, the `Custom` converter variant, and the examples in this section are from an AI assistant, and they need a review.

> **Committee discussion**
> - **Decision:** TBD
> - **Notes:**

## Cascading Pre-built Units (example: `foot-and-inch`)

TBD

## Smart Pre-built Units

TBD


## Single Units

A single unit is a simple unit with an optional prefix and an optional power: `meter`, `kilometer`, `square-kilometer`. A composed unit is made of single units. So before the composed units, this section says how one single unit inside a composed unit is formatted, and how we represent it.

### How a single unit is formatted

UTS #35 ([Compound Units](https://www.unicode.org/reports/tr35/tr35-general.html#compound-units)) builds a single unit from three kinds of data:

| Data | Example (English, long) |
| :--- | :--- |
| The pattern of a unit | `{0} meters` |
| The prefix pattern | `kilo{0}` |
| The power pattern | `square {0}` |

The numbered steps of UTS #35 always go down to the simple unit: they take off the power and the prefix, take the name from the simple unit's pattern, and put it in the prefix pattern and then in the power pattern. This is step 3 below.

UTS #35 then adds a rule ([Precomposed Compound Units](https://www.unicode.org/reports/tr35/tr35-general.html#precomposed-compound-units)): "At each point in the process, if there is a precomposed form for a segment of the unitId, then that precomposed form should be used instead." Its example is `square-kilometer`, which is step 1 below.

Step 2 is not written out in UTS #35. It is our reading of the same rule, at the point after the power is taken off: the rest of the unit, such as `millimeter`, has its own entry. To confirm with CLDR.

So we look for the largest pre-built part:

1. **The whole single unit is pre-built.** Use its pattern. For 3 `square-kilometer`: `{0} square kilometers`.
2. **The unit without its power is pre-built.** Take the name from its pattern, and put the name in the power pattern. For 3 `cubic-millimeter`: `{0} millimeters` and `cubic {0}` give `{0} cubic millimeters`.
3. **Only the simple unit is pre-built.** A simple unit always is. Take the name from its pattern, put it in the prefix pattern, and then in the power pattern if there is a power. For 3 `square-hectometer`: `{0} meters`, `hecto{0}`, and `square {0}` give `{0} square hectometers`.

The result is a pattern for one plural form. The Composed Units section says how the patterns of several single units are joined, and where the number goes.

In the long width, when the prefix or power pattern has no space, UTS #35 lowercases the name first: German `Quadrat{0}` and `Sekunden` give `Quadratsekunden`.

The largest pre-built part matters, because a unit that is built from its simple unit can read differently from its own entry:

| Unit | Locale and width | Its own entry | Built from the simple unit |
| :--- | :--- | :--- | :--- |
| `kilometer` | Spanish, long | kilómetros | kilometros |
| `kilometer` | Chinese, long | 公里 | 千米 |
| `square-foot` | English, short | sq ft | ft² |

UTS #35 warns about this too: generated names "may have the wrong spelling in languages where orthographic changes are needed when combining words" ([Unit Identifiers](https://www.unicode.org/reports/tr35/tr35-general.html#Unit_Identifiers)). The right column is what ICU gives: ICU uses a unit's own entry only when the unit is a whole side of the composed unit, and builds it from the simple unit inside a product.

The cost is data: a formatter for composed units needs the entries of the non-simple pre-built units too, such as `kilometer` and `square-meter`, and not only the simple units (see Problem 5).

### Which plural form a single unit takes

The plural form depends on where the single unit is in the composed unit. CLDR gives the rules in its `deriveComponent` data ([Grammatical Derivations](https://www.unicode.org/reports/tr35/tr35-general.html#Grammatical_Derivations)). Today it has rules for the root locale, German, and French, and the German plural rules are the same as the root's.

| Part | Root | French |
| :--- | :--- | :--- |
| The last single unit of the numerator | The form of the number | The form of the number |
| The single units before it | `one` | The form of the number |
| Every single unit of the denominator | `one` | `one` |
| Inside a single unit: the unit under the prefix or the power | The form of the single unit | The form of the single unit |
| Inside a single unit: the power pattern | `one` | The form of the single unit |

- For example, 3 `kilogram-meter-per-square-second` is "3 kilogram-meters per square second" in English. In French, both units of the numerator are plural: "kilogrammes-mètres par seconde carrée".
- With a constant, the denominator takes the form of the constant: "per 100 kilometers".
- The prefix pattern has no plural forms.
- CLDR has the same kind of rules for the grammatical case and for the gender. The power pattern also depends on the gender of the unit: French has "mètre carré" and "seconde carrée".

### The structure of a single unit

The three steps above give three types of single unit:

| Type | The single unit is | Examples |
| :--- | :--- | :--- |
| Pre-built single unit | A pre-built unit | `meter`, `kilometer`, `square-meter` |
| Powered pre-built unit | A pre-built simple or prefixed unit, with a power | `square-second`, `cubic-millimeter` |
| General single unit | A pre-built simple unit with a prefix, and maybe a power | `kilonewton`, `square-hectometer` |

```rust
enum SingleUnit {
    Prebuilt(PrebuiltUnit),
    PoweredPrebuilt { unit: PrebuiltUnit, power: u8 },
    General { simple_unit: PrebuiltUnit, prefix: SiPrefix, power: u8 }, // power is 1 when there is none
}
```

**Why this structure.** The type says which entry to load and which patterns to apply. It depends only on the unit and on CLDR's list of pre-built units, and not on the locale. So it is decided once, when the unit is created.

**Open points**

- **Two types named `SingleUnit`.** Today's `SingleUnit` struct (power, prefix, and unit ID) is part of `MeasureUnit`, and the conversion data stores it. This enum is for formatting. One of the two needs another name.
- **The category of `PrebuiltUnit`.** `PrebuiltUnit<C>` has the category in its type, and a list of single units holds units of different categories. So this enum needs a pre-built unit type without the category.
- **Powers above 3.** UTS #35 allows `pow4` to `pow15`, and CLDR has patterns for the powers 2 and 3 only. ICU returns an error for a higher power. We need to say what we do.
- **The name of a unit without the number.** Types 2 and 3 take the name out of a pattern. UTS #35 says to fail when `{0}` is in the middle of the pattern, and doesn't cover a pattern with no `{0}`.
- **The plural form of the power pattern.** CLDR's root rule gives it the form `one`. ICU gives it the form of the single unit, and that is the correct text in Polish: 5 `square-second` is "5 sekund kwadratowych". UTS #35's numbered steps also seem to apply the two values of the rule the other way around from the comments in the data. To confirm with CLDR.

> **_NOTE:_** The checks against CLDR, UTS #35, and ICU in this section, and the open points, are from an AI assistant, and they need a review.

> **Committee discussion**
> - **Decision:** TBD
> - **Notes:**



## Composed Units

A composed unit has no CLDR entry of its own. It is formatted from the entries of its parts and the locale's combining patterns. For example, `square-foot-per-hour` has no entry, and it is formatted from `square-foot` and `hour`.

Before the structure of a composed unit, this is how a unit is formatted in general.

### How a unit is formatted

Take a unit `unitx-per-unity`, where `unitx` is the numerator and `unity` is the denominator. There are four cases:

1. **`unitx-per-unity` is a pre-built unit.** It has its own CLDR entry, and we use it. Example: `kilometer-per-hour`.
2. **`unitx` and `unity` are both pre-built units.** I call this a **semi-prebuilt unit**. Example: `square-foot-per-hour`.
    1. Format the number with the pattern of `unitx` for the number's plural form: `{0} square feet` gives "3 square feet".
    2. If `unity` has a per-unit pattern, put that result in it: `{0} per hour` gives "3 square feet per hour".
    3. If not, use the locale's `per` pattern (`{0} per {1}`) with the singular name of `unity`. For example, 3 `newton-per-millimeter` is "3 newtons per millimeter".
3. **Neither `unitx` nor `unity` is a pre-built unit.** This is a **composed unit**. Example: `kilogram-meter-per-square-second`.
    1. Compose `unitx` with the number from its single units, with the locale's power, prefix, and `times` patterns: "3 kilogram-meters".
    2. Compose the name of `unity` the same way: "square second".
    3. Join them with the `per` pattern: "3 kilogram-meters per square second".
4. **Only one of `unitx` and `unity` is a pre-built unit.** The pre-built one is handled as in case 2, and the other one as in case 3.
    - If the numerator is pre-built, I call it a **numerator-semi-prebuilt unit**. Example: `foot-per-square-second`.
    - If the denominator is pre-built, I call it a **denominator-semi-prebuilt unit**. Example: `kilogram-meter-per-second`.

Notes on these steps:

- **The number stays where the pattern of `unitx` puts it.** It isn't always first: for 3 `square-foot-per-hour`, Swahili has "futi 3 za mraba kwa saa" and Korean has "시간당 3제곱피트". About 7% of the unit patterns in CLDR don't start with `{0}`.
- **The per-unit pattern has no plural forms.** A unit has one per width. Only 28 units have one, and they are the same units in every locale.
- **The name of `unity` is singular.** CLDR has a rule for this per locale (`deriveComponent` for `per`), and today it gives the form `one` in every locale.
- **A constant is only in the denominator**, right after `per`, as in `gallon-per-100-mile`. UTS #35 deprecates a constant in the numerator. With a constant, `unity` takes the plural form of the constant ("per 100 miles"), so its per-unit pattern can't be used.

### The structure of a composed unit

This means we need four structs next to the pre-built unit:

```rust
enum GeneralUnit {
    PrebuiltUnit(PrebuiltUnit),
    SemiPrebuiltUnit(SemiPrebuiltUnit),
    NumeratorSemiPrebuiltUnit(NumeratorSemiPrebuiltUnit),
    DenominatorSemiPrebuiltUnit(DenominatorSemiPrebuiltUnit),
    ComposedUnit(ComposedUnit),
}

struct SemiPrebuiltUnit {
    numerator: PrebuiltUnit,
    denominator: PrebuiltUnit,
}

struct NumeratorSemiPrebuiltUnit {
    numerator: PrebuiltUnit,
    denominator: Vec<SingleUnit>,
    constant_denominator: u64, // 0 when there is no constant
}

struct DenominatorSemiPrebuiltUnit {
    numerator: Vec<SingleUnit>,
    denominator: PrebuiltUnit,
}

struct ComposedUnit {
    numerator: Vec<SingleUnit>,
    denominator: Vec<SingleUnit>,
    constant_denominator: u64, // 0 when there is no constant
}
```

- A denominator with a constant counts as not pre-built. So the constant is only in the two structs whose denominator is a list of single units. For example, `gallon-per-100-mile` is a `NumeratorSemiPrebuiltUnit`.
- A unit with no `-per-` that isn't pre-built, such as `kilogram-meter`, is a `ComposedUnit` with an empty denominator.

**Why this structure.** The type of the unit tells the formatter which steps to follow, so each kind has its own fast formatting code.

The kind depends only on the unit and on CLDR's list of pre-built units, and not on the locale. So it is decided once, when the unit is created.

**Open points**

- **The category of `PrebuiltUnit`.** `PrebuiltUnit<C>` has the category in its type, and the two sides have different categories (`Area` and `Duration` in `square-foot-per-hour`). So these structs need two category parameters, or a pre-built unit type without the category.
- **The name `ComposedUnit`.** In [Terminology](#terminology), a composed unit is any unit with no CLDR entry, which covers all four structs. Here `ComposedUnit` is only the kind where neither side is pre-built.
- **A pattern with `{0}` in the middle, or with no `{0}`.** We need the name of a unit without the number in two places: for `unity` when it has no per-unit pattern, and for each single unit of a side that we compose. Some patterns have `{0}` in the middle (Swahili `square-foot` is `futi {0} ya mraba`), and some have none (the Arabic pattern of `second` for the form `one` is only the name). UTS #35 says to fail for the first, and doesn't cover the second. We need a rule for both.
- **UTS #35's numbered steps place the number differently.** As written, they take `{0}` out of the pattern of `unitx` and put it back at the start or the end of the whole result. ICU keeps it where `unitx` has it, like the steps above. To confirm with CLDR.

> **_NOTE:_** The checks against CLDR, UTS #35, and ICU in this section, and the open points, are from an AI assistant, and they need a review.

> **Committee discussion**
> - **Decision:** TBD
> - **Notes:**

## Mixed Units
TBD


## Smart Units

TBD

## Compact Units

TBD


## Proposal

## Goals and non-goals

## ICU4X today

## Design

## Alternatives considered

## Testing

## Open questions

## Decisions needed

## Design questions

## Questions for the committee

## Appendix B: Data needed by each category in option 2

<style>
/* Heading colors by depth, for HackMD. GitHub shows this block as text. */
.markdown-body h1 { color: #000000; }
.markdown-body h2 { color: #333333; }
.markdown-body h3 { color: #1967d2; }
.markdown-body h4 { color: #188038; }
.markdown-body h5 { color: #b06000; }
</style>
