# Units in ICU4X: pre-built units, composed units, and their data

| | |
| :--- | :--- |
| **Author** | Younies Mahmoud ([@younies](https://github.com/younies)) |
| **Status** | Draft for ICU4X team review |
| **Issue** | [#8678](https://github.com/unicode-org/icu4x/issues/8678) |
| **Epic** | [#8157](https://github.com/unicode-org/icu4x/issues/8157) (Units Formatter Graduation) |
| **Related** | [#6745](https://github.com/unicode-org/icu4x/issues/6745), [#8125](https://github.com/unicode-org/icu4x/issues/8125), [#8269](https://github.com/unicode-org/icu4x/issues/8269), [#2197](https://github.com/unicode-org/icu4x/issues/2197) |
| **Updated** | 2026-11-18 |

[TOC]

## Committee decisions

A checked item is decided. In each section, a green box is a decision, and a yellow box is still open.

- [x] Problem 1: use the template system (generated from a config file)
- [x] Problem 2, data: markers at the category level
- [x] Problem 2, API: constructors per width on one type
- [ ] Problem 2, data after measuring: one marker for `long`, and one for `short` and `narrow`
- [ ] Problem 3: the name of the formatter
- [x] Problem 4: a set of units that is always in tiny, then light and heavy
- [ ] Problem 5: split the simple and the non-simple units
- [x] Problem 6, fixed unit ID: our IDs until CLDR approves its own
- [ ] Problem 6, unit structure
- [x] Problem 6, unit constants
- [x] Problem 6, auxiliary keys: with a hexadecimal ID
- [x] Problem 6, tracker and generation (TOML suggested)
- [x] Problem 6, unit aliases
- [x] Smart units, conversion: conversion data and the reciprocal ID (to do: eliminate the base unit ID)
- [x] Smart units, cascading units representation
- [x] Smart units, constants of the cascading units

## Terminology

| Term in this doc | Meaning | Examples | Name in UTS #35 |
| :--- | :--- | :--- | :--- |
| Pre-built unit | A unit that has its own CLDR entry to format it | `meter`, `kilogram` | A unit with an "explicit translation"; a "precomposed" unit |
| Composed unit | A unit with no CLDR entry; formatted from other units' data and combining rules | `square-foot-per-hour` | A unit with a "generated translation" |
| Simple unit | One unit without a prefix or a power | `pound`, `gram`; not `kilogram` | "Simple unit" |
| Non-simple unit | A unit with a prefix or a power, or made of several units | `kilogram`, `square-meter`, `mile-per-hour` | "Complex unit", or "compound unit" |
| Unit category | CLDR's group for a unit; the first part of a long unit ID such as `length-meter` | `length`, `speed`, `mass` | "unitType", or "grouping" |
| Unit quantity | What a unit measures, from its base unit; often narrower than the category, and not every unit has one: `generic` and some composed units don't | `voltage` and `electric-current`; both are in the `electric` category | "Quantity" |

> [!NOTE]
> A pre-built unit can be simple or non-simple. A composed unit can't be simple: CLDR 49 has an entry for every simple unit, so a simple unit is always pre-built.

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

UTS #35 names unit identifiers by their structure ([Unit Identifiers](https://www.unicode.org/reports/tr35/tr35-general.html#Unit_Identifiers)). Each level includes the levels above it. The tracker's `complexity` field uses the first five names.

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

> [!NOTE]
> The ICU4X committee uses the names tiny, light, and heavy.

-   **[Lookup Key](https://github.com/unicode-org/icu4x/blob/main/components/experimental/src/dimension/units/categorized_formatter.rs#L68-L78):** A unit's entry is retrieved using the **locale** and a composite key made of the **width** and the **CLDR unit ID**, for example `short-meter`.
-   **Plural Forms:** The retrieved entry contains the formatting patterns, with one pattern mapped for each plural form.

    > **_NOTE:_** Every width (`long`, `short`, and `narrow`) has plural forms. For example, in English the `short` patterns of `day` are `{0} day` and `{0} days`.

### Problems with the current implementation

Each problem below covers both the API and the data, where they are affected.

### Problem 1: Categories and their markers are written by hand

The five category types, their 16 units, and the 15 data markers are all written by hand.

**Solution.** One code generator writes all three from CLDR:

- the category types, such as `Length` and `Mass`,
- the unit constants of each category (see `PrebuiltUnit` below),
- the data markers of each category, such as `UnitsNamesLengthCoreV1`.

> [!NOTE]
> The generator must keep track of each CLDR category and the pre-built units in ICU4X, so a CLDR rename doesn't rename anything in ICU4X. If CLDR introduces a new category name, we can use a type alias, so the data is stored once. For example, if CLDR renames `length` to `tall`:

```rust
pub type UnitsNamesTallCoreV1 = UnitsNamesLengthCoreV1;
```

Two separate markers with the same data would store it twice: baked data removes duplicates inside one marker, not across markers.

ICU4X already keeps the old name of a renamed type as an alias. For example, in `components/calendar/src/cal/mod.rs`:

```rust
#[deprecated(since = "2.1.0", note = "use `KoreanTraditional`")]
pub type Dangi = KoreanTraditional;
```

:::success
**Committee discussion**

- **Decision:** Use the template system.
- **Notes:** It should be generated from a config file, by code generation.
:::

### Problem 2: The width is an option, and all widths share one marker

Today the width (`long`, `short`, or `narrow`) is passed in the options, and one marker holds the data of all three widths. So every formatter ships all three widths.

**Solution.** Split both the data and the API by width, so an app ships only the width it uses.

*Data:* one marker per category and width:

- `UnitsNamesLengthLongCoreV1`
- `UnitsNamesLengthShortCoreV1`
- `UnitsNamesLengthNarrowCoreV1`

:::success
**Committee discussion (data)**

- **Decision:** Category level. LGTM: @manish, @sffc, @younies.
:::

:::spoiler Discussion notes
- @sffc: hyper-specific markers, like the finest of granularity. For example: `MeterLengthLongV1`, `MeterLengthShortV1`, and `MeterLengthNarrowV1`.
- @manish: my view is that we do not need to be hyper-specific. In other things we have everything in the marker; in units, there is no locale dependence. I think the categorized marker is good here, and I feel more comfortable with it.
- @sffc: the category is the right level here, because for smart units we will need all the length units. Hyper-specific markers are not necessary, especially if we have tiny, light, and heavy.
- @younies: we already have some markers at the category level.
:::

*API:* there are two ways to choose the width:

| Choice | Example | Cost |
| :--- | :--- | :--- |
| Three formatter types | `CategorizedFormatterLong`, `CategorizedFormatterShort`, `CategorizedFormatterNarrow` | Three types to name, document, and keep the same |
| Constructors per width on one type | `CategorizedFormatter::try_new_long_core` | More constructors on one type |

The currency formatter already uses the second shape (`try_new_symbol`, `try_new_name`, `try_new_code`), so I propose that one.

:::success
**Committee discussion (API)**

- **Decision:** LGTM.
:::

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

> [!NOTE]
> These numbers are from an AI assistant, and they need a review. Every row is measured: it is from the `fingerprints.csv` that datagen wrote for that layout. The test row is not in a PR.

:::warning
**Committee discussion (data, after measuring)**

- **Decision:** TBD
- **Notes:**
:::

### Problem 3: The name of the formatter

Do we recommend the current name `CategorizedFormatter`?

**Solution.** We can name it:

- `MeasureFormatter`
- `UnitFormatter`
- `PrebuiltUnitFormatter`
- ... etc.

:::warning
**Committee discussion**

- **Decision:** TBD
- **Notes:**
:::

### Problem 4: The split into `Core`, `Extended`, and `Outlier`

Distinguishing between `Core` and `Extended` causes some issues:

- There will be different data in `Core` based on the locale, which will not help in deduplication, especially in the short and narrow data.
- With locale fallback, a request for `meter` in `Core` for `en-US` goes from `en-US` to `en` to `und`. `und` has a `Core` entry for `meter`, so the user gets the root name, and not an error that tells them to use `Extended`.

**Solution.** I propose to combine `Core` and `Extended` into just `Core`. Then there is only `Core` for all the units in the unit preferences, and `Outlier` for the other units.

:::success
**Committee discussion**

- **Decision:** We can have a set of units that is always in tiny (like `meter`, and `week`, which the duration formatter uses). The extra units are the locale-specific units from the unit preferences. Then there are light and heavy. LGTM: @manish, @sffc, @younies, Henri (`meter` in tiny).
:::

:::spoiler Discussion notes
- @manish: there are smart units. We want core to be used for the locale, and the first point is interesting to me.
- @sffc: on the comment from Henri, that we want to make the other locale: I am not sure if the deduplication is a problem, and it is infrastructure.
- @younies: if it is just an infrastructure issue, we can keep tiny, light, and heavy.
- @manish: we can have a set of units that is always in tiny (like `meter`, and `week`, which the duration formatter uses), and the extra units are the locale-specific units from the unit preferences.
:::

### Problem 5: There is no split based on simple or non-simple units

This will come later, but we can discuss it here. To format composed units, we will need:

1. composition rules
2. simple units
3. per-unit data
4. any compositions

**Solution.** I propose to split the units based on simplicity, for example `UnitsNamesLengthLongCoreSimpleV1` for simple units and `UnitsNamesLengthLongCoreNonSimpleV1` for non-simple units.

> [!NOTE]
> This is only if we want the composed units to not have any compositions.

For the per-unit data, I propose 3 markers in total, one per width, keyed by unit ID: `UnitsPerUnitLongV1`, `UnitsPerUnitShortV1`, and `UnitsPerUnitNarrowV1`. The same split as the names (22 categories, 3 widths, 2 tiers, and simple or non-simple) would give 264 per-unit markers, but in CLDR 49 only 28 units in 5 categories have a per-unit pattern.

:::warning
**Committee discussion**

- **Decision:** TBD
- **Notes:**
:::

### Problem 6: The representation of the pre-built unit

> [!NOTE]
> All simple units are pre-built units, but not every pre-built unit is a simple unit:
>
> - `kilogram`: pre-built and not simple
> - `gram`: pre-built and simple

Today the key of a unit's data entry contains the full CLDR ID of the pre-built unit, for example `kilogram`, `kilometer-per-hour`, or `mile-per-hour`. These long strings make the data marker keys bigger.

#### Proposal: a fixed unit ID

I propose a fixed numeric ID for every pre-built unit, especially the simple ones. The IDs are auto-generated and never change:

- A new unit gets a new ID.
- A deprecated unit keeps its ID, and no other unit reuses it.
    - If the deprecated unit gets a replacement ID, we keep the deprecated one pointing to the new one.

> The IDs need to be stored in one place, in a data marker or in generated code. Each time the generator runs, it reads the old IDs first, and then gives new IDs only to the new units.

:::success
**Committee discussion**

- **Decision:** Using our IDs until @younies got CLDR to approve their own
:::

:::spoiler Discussion notes
- @sffc: I do not like having the `u16` ids defined by ICU4X and I would like the CLDR to define the ids for us
- @younies: I will update the CLDR ticket (ticket number) to ask for a unit id that are maximum integer 16.
- @younies: we want the ids also for the base units and the reciprocal base units
- @sffc: we can have a discussion with a CLDR to make the category has a range of numbers
- @sffc: also we can design how the reciprocal can be produced like the next number or something like that.
- @younies: what kind of Id we can use, we can use short hash or our own id for now?
- @sffc: younies can assign the ID in ICU4X first until the CLDR approve them or have another IDs
:::

#### Proposal: the unit structure

I propose a `struct PreBuiltUnitID` for the pre-built unit IDs. It is categorized:

```rust
#[derive(Copy, Clone, Debug, PartialEq, Eq, Hash)]
pub struct PrebuiltUnit<C: MeasureUnitCategory>(pub(crate) u16, pub(crate) PhantomData<C>);
```

The value of this ID must meet these criteria:

1. Once an ID is assigned to a unit, the ID must never change.
    - For example: if we assign `kilogram` the ID `12`, it must not change for `kilogram` after any CLDR release.
2. If a unit is deprecated, its ID stays reserved, and the unit that replaces it gets a new ID.
    - For example: `metric-ton` has the ID `123`, and then `tonne` replaces it.
    - Then we keep `123` for `metric-ton`, and `tonne` gets `124`.

> [!NOTE]
> `u16` can hold up to 65k unique IDs, and the units with their aliases are `300` right now. This gives us a big span for the changes from CLDR.

:::warning
**Committee discussion**

- **Decision:** TBD
- **Notes:**
:::

#### Pre-built unit constants

Every pre-built unit should have a constant in its category:

```rust
impl Mass {
    pub const KILOGRAM: PrebuiltUnit<Self> = PrebuiltUnit::new(75);
    pub const TONNE: PrebuiltUnit<Self> = PrebuiltUnit::new(146); // the new unit gets a new number

    // NOTE: we are reserving the metric-ton id which is 123.
    #[deprecated(note = "CLDR replaced metric-ton with tonne")]
    pub const METRIC_TON: PrebuiltUnit<Self> = Self::TONNE; // the replaced unit points to the new unit
}
```

:::success
**Committee discussion**

- **Decision:** LGTM by @younies and @sffc
:::

#### Data marker auxiliary keys for units

Right now, the data marker of a category is just a type for `PluralElementsPackedCow<'data, SinglePlaceholderPattern>`, with an auxiliary key made of the width and the unit (`short`, `meter`) for the `Length` category.

Now, we can use the unit ID combined with the width. The width is one letter: `l` for long, `n` for narrow, and nothing for short, because short is the default and each width falls back to it.

For `meter`, whose ID is `123`, the auxiliary keys are:

- `l123`: long meter
- `n123`: narrow meter
- `123`: short meter

:::success
**Committee discussion**

- **Decision:** LGTM with using hexadecimal id
:::

:::spoiler Discussion notes
- @sffc: if we use them as `u16` , it is better to use hexa key, because the auxiliary does not know about the number and maybe Base64
- @younies: That is a good idea, I will apply this
- @sffc: another suggestion, `123/l` as a field delimiter
:::

#### Pre-built units tracker and generation

To track the unit IDs and to generate the units code, we need a file (I prefer `.json`, but it can be any type) that tracks the info of the units, along with the units code generator, which controls how the units are updated and generated. For example, the file tracks:

1. The unit's CLDR ID
    - Such as `meter` and `kilometer-per-hour`.
2. The unit's category
    - Such as `Length` for `meter`.
3. The unit ID
    - For example, `meter` can have `123`. The tool must keep `123` for `meter` always, and assign another number to any new unit. Then it tracks the number of the new unit too.
4. The status: `active` or `deprecated`.
5. The status in the code: `deprecated` means the unit is present in the code, and `removed` means it is not (this happens if the unit was deprecated before the first version of units in ICU4X).
6. The conversion factor, base unit, quantity, reciprocal unit, and so on (this will come later).

```mermaid
graph LR
    CLDR[CLDR data] --> GEN[Units code generator]
    TRACKER[Tracker file] -- old IDs --> GEN
    GEN -- IDs of the new units --> TRACKER
    GEN --> CAT[Category types]
    GEN --> CONST[Unit constants]
    GEN --> MARKERS[Data markers]
```

*This diagram is from an AI assistant. It only shows what Problem 1 and this section say.*

This can look like:

```json
{
  "next_id": 159,
  "units": {
    "kilogram":   { "id": 75,  "category": "mass",   "status": "active" },
    "tonne":      { "id": 146, "category": "mass",   "status": "active" },
    "metric-ton": { "id": 140, "category": "mass",   "status": "deprecated", "replaced_by": "tonne" },
    "meter":      { "id": 85,  "category": "length", "status": "active" },
    "metre":      { "id":  ,  "category": "length", "status": "alias", "alias_of": "meter" },
    "old-unit":   { "id": 12,  "category": "length", "status": "removed" }
  }
}
```

:::success
**Committee discussion**

- **Decision:** LGTM @sffc and @younies (@sffc suggest using TOML)
:::

:::spoiler Discussion notes
- @sffc: maybe use TOML syntax to make comments
- We have them in datagen/source/data or provider/source/data
:::

#### Unit aliases

Some units existed before and are deprecated now, and they have an alias, so users can still use them. For example: `week-person` -> `week`. [I do not know why the CLDR committee still has them instead of deprecating them. I need to ask them in the next meeting.]

| Unit | Aliased to |
| :--- | :--- |
| `year-person`, `month-person`, `week-person`, `day-person` | `year`, `month`, `week`, `day` |
| `foodcalorie` | `kilocalorie` |
| `dot`, `dot-per-inch`, `dot-per-centimeter` | `pixel`, `pixel-per-inch`, `pixel-per-centimeter` |

**Shape.** I propose to have them without an ID until we need that in the future. If the unit had an ID before, it keeps it.

```rust
impl Duration {
    // Unit Alias
    pub const METRIC_TON: PrebuiltUnit<Self> = Self::TONNE; // the replaced unit points to the new unit
}
```

**Treatment.** I propose not to include in the public API any of the unit aliases that were introduced before the first ICU4X units release. Then we keep them as an alias for the other unit, as above.

:::success
**Committee discussion**

- **Decision:** LGTM based on the notes below. @younies and @sffc
:::

:::spoiler Discussion notes
- @sffc: each unit alias is having its own ID, but if we could not find it in the CLDR data, we need to fall back to their pointer from the alias.
- @younies: Do you think

    ```rust
    PreBuiltUnit (u16)

    Alias(u16, PreBuilt(u16))
    ```
- @sffc: we resolve them in the datagen, so, year-person most of the time will deduplicate against `year`
:::

### Smart Units

> [!NOTE]
> The scope of the smart units here (for now) is to cover all the pre-built units in smart units. We will see later how we are going to extend it to the composed units.
>
> Mixed units are a mix of single units from the same category, for example `foot-and-inch`. There is no rule that says whether they can be mixed in an unordered way.
>
> So, a user can say `inch-and-foot` or `meter-millimeter-centimeter`.
>
> In this section, we focus for now only on the cascading version, in which:
>
> 1. The units are sorted from the biggest to the smallest unit.
> 2. The units are convertible to each other.
> 3. @sffc: the units are integer multiples (not get in).
> 4. @younies: the units are from the same system. You can have `foot-and-inch`, and not `foot-and-centimeter` (suggestion).
>
> So, a cascading measurement unit should be like `foot-and-inch`, and not `inch-and-foot`.
>
> We can generalize this later if we find that users need it.
>
> **Remember:** a single unit is a special case of the cascading measurement unit.

> [!TIP]
> **Suggestion:** we can also let a user give the input in one unit and get the output in another cascading measurement unit.

Smart units are units where the formatted and displayed units differ from the input units. For example:

- The input unit is `meter`.
- The locale is `en-US`.
- The usage is `person-height`.
- Then the output can be either `foot-and-inch` or `inch`, depending on the input value.

This means that we need to design these important sections:

1. Units conversion: how we are going to convert from one pre-built unit to another pre-built unit.
2. Precision in conversion: a new proposal is coming soon in CLDR, and we need to adapt to it (if it comes out).
3. Cascading units representation
4. Cascading units conversion
5. Cascading units formatting

#### Units conversion

For now, there are around 250 pre-built units. Around 160 of them are simple, which leaves fewer than 100 pre-built units that are not simple.

**Why this is important.** Right now, we already have the conversion data for all the simple units. To convert from a simple unit to a pre-built unit, we need to go through the parsing process to get the single units (a simple unit with a power and a prefix), in order to get the conversion factors and the offset.

##### Data structure

We propose to put the conversion info of all the pre-built units in standalone markers, based on two things:

1. The category
2. The existence in the unit preferences
    - Whether the units are in the unit preferences or not (including the essential units).
    - We have only two groups, tiny and heavy (because the input can be from one locale and the output in another).

This means that we are going to have two markers per category. For example, for the category `length`:

- `LengthUnitsInfoTinyV1`
- `LengthUnitsInfoHeavyV1`

The needed information is:

1. The conversion factor (including the offset, if it exists)
2. The base unit ID
    - Even within the same category, you can have multiple different quantities, such as (electricity? I need to check the exact ones).
3. The reciprocal unit ID
    - Example: `mile-per-gallon` to `liter-per-100-kilometer`.

##### Impact

This makes the conversion between any two pre-built units very fast, while the user loads only the needed category.

##### Alternative solution

Keep only the simple units (categorized), and then add all the single units of the non-simple units to the data, which is still a chunk of data. (Data-wise, maybe there are some benefits or some drawbacks, but definitely more calculations are needed for now.)

:::success
**Committee discussion**

- **Decision:** LGTM for having conversion data and the reciprocal ID, but we need to find a way to eliminate the base ID. @younies and @sffc
:::

:::spoiler Discussion notes
- @sffc: we can try to have the units grouped by quantity so we will not need the base unit id
- @younies: we can use the base id for now, so the units formatting split have the same as the units conversion split by
- @sffc: putting them by quantity for now, give us a technical advantage
- @younies: I will design the units ids by quantity for now. and try to eliminate the need for the base unit id.
:::

#### Cascading units representation

##### Structure

We can have something like this (from AI, approved by me):

```rust
/// The units of a cascading unit, from the largest to the smallest.
/// Up to five units need no allocation.
#[derive(Clone, Debug, PartialEq, Eq, Hash)]
pub(crate) enum PrebuiltCascadingUnitsVec<C: MeasureUnitCategory> {
    // One(PrebuiltUnit<C>),
    Two([PrebuiltUnit<C>; 2]),
    Three([PrebuiltUnit<C>; 3]),
    // Four([PrebuiltUnit<C>; 4]),
    // Five([PrebuiltUnit<C>; 5]),
    Multi(Vec<PrebuiltUnit<C>>),
}

/// A cascading unit, such as `foot-and-inch`.
#[derive(Clone, Debug, PartialEq, Eq, Hash)]
pub struct PrebuiltCascadingUnit<C: MeasureUnitCategory>(CascadingUnitsVec<C>);

/// A single pre-built unit is a cascading unit with one unit.
impl<C: MeasureUnitCategory> From<PrebuiltUnit<C>> for PrebuiltCascadingUnit<C> {
    fn from(unit: PrebuiltUnit<C>) -> Self {
        Self(CascadingUnitsVec::One(unit))
    }
}
```

:::success
**Committee discussion**

- **Decision:** LGTM with @sffc suggestions. @sffc and @younies
:::

:::spoiler Discussion notes
- @sffc: we need the internal representation as it is and we can have a const constructor, and we can question if we need One or not, and then we can have a constant constructor for it too
:::

##### Constants of the pre-built cascading units

The constants are in the category, next to the pre-built units:

```rust
impl Length {
    pub const FOOT: PrebuiltUnit<Self> = PrebuiltUnit::new(50);
    pub const INCH: PrebuiltUnit<Self> = PrebuiltUnit::new(66);

    pub const FOOT_AND_INCH: CascadingUnit<Self> =
        CascadingUnit(CascadingUnitsVec::Two([Self::FOOT, Self::INCH]));
}
```

- **One category for all the parts.** Every part has the same `C`, so a unit of another category in the list is a compile error.
- **Up to five units inline.** `Multi` is for more. The unit preferences have 6 cascading units, and each one has 2 parts:
    - `foot-and-inch`
    - `meter-and-centimeter`
    - `pound-and-ounce`
    - `stone-and-pound`
    - `minute-and-second`
    - `year-person-and-month-person`
- **No ID of its own**, because CLDR has no entry for a mixed unit.
- **Only `CascadingUnit<C>` is public.** The list is private, so we can change how many units are inline later.

:::success
**Committee discussion**

- **Decision:** LGTM to have constants for CascadingPreBuiltUnit. @younies and @sffc
:::

##### Checking the cascading units

Next time, I need to add the data first, and then test this.

```rust=
/// Assumed: true when the two units convert to each other (they have the same base unit).
fn is_convertible<C: MeasureUnitCategory>(a: PrebuiltUnit<C>, b: PrebuiltUnit<C>) -> bool {
    todo!()
}

/// Assumed: compares the sizes of two convertible units. `foot` is greater than `inch`.
fn compare<C: MeasureUnitCategory>(a: PrebuiltUnit<C>, b: PrebuiltUnit<C>) -> Ordering {
    todo!()
}

#[derive(Copy, Clone, Debug, PartialEq, Eq)]
#[non_exhaustive]
pub enum CascadingUnitError {
    /// No unit was given.
    Empty,
    /// Two of the units don't convert to each other, such as `year` and `day`.
    NotConvertible,
    /// Two of the units have the same size, such as `year` and `year-person`.
    SameSize,
}

impl<C: MeasureUnitCategory> CascadingUnit<C> {
    /// Checks the units, and orders them from the largest to the smallest.
    pub fn try_new(units: &[PrebuiltUnit<C>]) -> Result<Self, CascadingUnitError> {
        let (first, rest) = units.split_first().ok_or(CascadingUnitError::Empty)?;
        if rest.iter().any(|unit| !is_convertible(*first, *unit)) {
            return Err(CascadingUnitError::NotConvertible);
        }

        let mut sorted = units.to_vec();
        sorted.sort_by(|a, b| compare(*b, *a)); // the largest first
        if sorted.windows(2).any(|pair| compare(pair[0], pair[1]) == Ordering::Equal) {
            return Err(CascadingUnitError::SameSize);
        }
        Ok(Self(CascadingUnitsVec::from_sorted(sorted)))
    }
}

impl<C: MeasureUnitCategory> CascadingUnitsVec<C> {
    /// Up to five units go inline, and more stay in the `Vec`.
    fn from_sorted(units: Vec<PrebuiltUnit<C>>) -> Self {
        match *units.as_slice() {
            [a] => Self::One(a),
            [a, b] => Self::Two([a, b]),
            [a, b, c] => Self::Three([a, b, c]),
            [a, b, c, d] => Self::Four([a, b, c, d]),
            [a, b, c, d, e] => Self::Five([a, b, c, d, e]),
            _ => Self::Multi(units),
        }
    }
}
```

<style>
/* Heading colors by depth, for HackMD. GitHub shows this block as text. */
.markdown-body h1 { color: #000000; }
.markdown-body h2 { color: #333333; }
.markdown-body h3 { color: #1967d2; }
.markdown-body h4 { color: #188038; }
.markdown-body h5 { color: #b06000; }
</style>
