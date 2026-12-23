# Units in ICU4X: pre-built units, mixed unit and smart units

| | |
| :--- | :--- |
| **Author** | Younies Mahmoud ([@younies](https://github.com/younies)) |
| **Status** | Draft for ICU4X team review |
| **Approvals** | Shane Carr ([@sffc](https://github.com/sffc)): pending |
| | Manish Goregaokar ([@Manishearth](https://github.com/Manishearth)): pending |
| | Mark Davis ([@macchiati](https://github.com/macchiati)): pending |
| | Robert Bastian ([@robertbastian](https://github.com/robertbastian)): pending |
| **Issue** | [#8678](https://github.com/unicode-org/icu4x/issues/8678) |
| **Epic** | [#8157](https://github.com/unicode-org/icu4x/issues/8157) (Units Formatter Graduation) |
| **Related** | [#6745](https://github.com/unicode-org/icu4x/issues/6745), [#8125](https://github.com/unicode-org/icu4x/issues/8125), [#8269](https://github.com/unicode-org/icu4x/issues/8269), [#2197](https://github.com/unicode-org/icu4x/issues/2197) |
| **Updated** | 2026-11-18 |

## Terminology

<details>
<summary>CLDR's terms that this doc uses</summary>

| Term | Meaning | Examples |
| :--- | :--- | :--- |
| Simple unit | One unit with no prefix and no power | `meter`, `pound` |
| Compound unit (CLDR also says "complex unit") | Not simple: it has a prefix, a power, a product, or `-per-` | `kilogram`, `square-meter`, `mile-per-hour` |
| Mixed unit (CLDR also says "unit sequence") | Units with the same base unit, listed in a sequence, the biggest first | `foot-and-inch` |
| Width | How long the name is: long, short, or narrow | 5 meters, 5 m, 5m |
| Quantity | What a unit measures, from its base unit | `length`, `voltage` |
| Unit preferences | The units that a region uses for a usage | `person-height` in the US: `foot-and-inch`, or `inch` under 3 feet |
| Usage | What is measured; it selects the unit preferences | `person-height`, `road` |

- Not every unit has a quantity: `generic` has none, and neither do some compound units, such as `bit-per-second`.
- Sources in UTS #35: [Unit Identifiers](https://www.unicode.org/reports/tr35/tr35-general.html#Unit_Identifiers), [Compound Units](https://www.unicode.org/reports/tr35/tr35-general.html#Compound_Units), [Mixed Units](https://www.unicode.org/reports/tr35/tr35-info.html#Mixed_Units), [Quantities and Base Units](https://www.unicode.org/reports/tr35/tr35-info.html#Quantities_and_Base_Units), and [Unit Preferences](https://www.unicode.org/reports/tr35/tr35-info.html#Unit_Preferences).

</details>

<details>
<summary>Terms that are not CLDR's, with CLDR's words for them</summary>

| Term | Meaning | Examples | In CLDR |
| :--- | :--- | :--- | :--- |
| Smart unit formatting | Formatting that picks the unit from the unit preferences, and converts the value | 1.88 `meter` as `person-height` in `en-US`: 6 feet, 2 inches | No term; it uses the unit preferences |
| Unit category | The group of a unit: the first part of a long unit ID (`length-meter`) | `length`, `mass`, `electric` | "Unit type" (`unitType`) |
| Cascading unit | The type that holds a mixed unit | `Length::FOOT_AND_INCH` | "Mixed unit" |
| Tier | A group of units, by how much the unit preferences use them | tiny, light, heavy | No term |
| Fixed unit ID | A number for a unit, which never changes | 85 for `meter` | No term; a CLDR unit ID is text |

- "Unit category" is ICU4X's name (`MeasureUnitCategory`). This doc adds the other terms. "Smart" follows TC39's [Smart Unit Preferences](https://github.com/tc39/proposal-smart-unit-preferences) proposal.
- "Pre-built unit" and "composed unit" are not CLDR's terms either. They are in **Definitions** below.
- A unit category is often broader than a quantity: `electric` has `voltage` and `electric-current`. In CLDR's unit preferences, the `category` attribute is a quantity, not a unit category.
- In ICU, `kilogram` is a "single unit", and a "compound unit" has several units, such as `meter-per-second`.

</details>

<details>
<summary>Examples: simple, compound, or mixed; pre-built or composed</summary>

| Unit | Simple, compound, or mixed | Pre-built or composed | Why |
| :--- | :--- | :--- | :--- |
| `meter` | Simple | Pre-built | One unit, no prefix, no power. |
| `pound` | Simple | Pre-built | One unit, no prefix, no power. |
| `kilogram` | Compound | Pre-built | The prefix `kilo-` on `gram`. |
| `square-meter` | Compound | Pre-built | A power. |
| `mile-per-hour` | Compound | Pre-built | A product with `-per-`. |
| `square-foot-per-hour` | Compound | Composed | No CLDR entry; formatted from `square-foot`, `hour`, and the per-unit rule. |
| `foot-and-inch` | Mixed | Neither | No CLDR entry; `foot` and `inch` are formatted, then joined as a list. |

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

## Definitions

This doc splits units by one question: does CLDR have an entry for the unit?

| Term | Meaning | Examples | In CLDR |
| :--- | :--- | :--- | :--- |
| **Pre-built unit** | A unit that has its own entry in CLDR's locale data | `meter`, `kilogram`, `mile-per-hour` | A unit with an "explicit translation" |
| **Composed unit** | A compound unit with no entry; built from its parts' entries | `square-foot-per-hour` | A unit with a "generated translation" |

- Every simple unit is pre-built. A pre-built unit can also be compound, such as `kilogram` and `mile-per-hour`.
- A mixed unit is neither. It has no entry, and it is formatted from its parts and a list pattern.
- **Pre-built does not depend on the locale.** CLDR's root locale has an entry for each of the 238 pre-built units. So every locale has one: its own, or the one it inherits from its parent locales and root ([Locale Inheritance](https://www.unicode.org/reports/tr35/tr35.html#Locale_Inheritance)). `mile-per-hour` is "5 miles par heure" in `fr`. In `yo`, which has no text of its own, it is root's "5 mi/h".
- **A pre-built unit is never composed.** UTS #35 ([Compound Units](https://www.unicode.org/reports/tr35/tr35-general.html#Compound_Units)) uses the unit's own pattern, found by normal inheritance: "Where such patterns exist, they should be used in preference". It composes a name only "If there is no precomputed form". And "If a unit is not supported by root, then the localization is not supported by CLDR and will fail." ICU does the same.
- **A composed unit in a locale with little data** can mix the locale's text with root's text. UTS #35 calls this a "ransom-note" effect, and says "it may be preferable to abort the process at that point, and then localize the unitId for the root locale."
- **Open:** UTS #35 does not say which one wins when a locale has no text for a pre-built unit but has its own text for the parts. For example, a locale could translate `mile`, `hour`, and "per", but not `mile-per-hour`. Inheriting gives root's "mi/h". Composing gives the locale's own words.
- What depends on the locale is the unit that people use. The unit preferences give it: for speed, the US and the UK use `mile-per-hour`, and other regions use `kilometer-per-hour`. This is smart unit formatting (Scope, part 2).
- ICU says "built-in unit" for a pre-built unit.

## Scope

The design covers three things.

### 1. Formatting a unit

The caller gives a value and its unit. The unit is one of three kinds:

| Kind of unit | Input | Output (English, long) |
| :--- | :--- | :--- |
| **Pre-built unit:** CLDR has its name | 5 `meter` | 5 meters |
| **Composed unit:** its name is built from its parts | 5 `square-foot-per-hour` | 5 square feet per hour |
| **Mixed unit:** several units in a sequence | 5.5 feet as `foot-and-inch` | 5 feet, 6 inches |

### 2. Smart unit formatting

The caller gives a value with its unit, a locale, and a usage. The formatter picks the unit that the locale uses for this usage, converts the value to it, and formats the result.

| Input value | Locale | Usage | Output (long) |
| :--- | :--- | :--- | :--- |
| 1.88 `meter` | `en-US` | `person-height` | 6 feet, 2 inches |
| 1.88 `meter` | `de-CH` | `person-height` | 188 Zentimeter |

### 3. Everything else that ECMAScript needs

On top of the two parts above, the design supports everything else that ECMAScript ([ECMA-402](https://tc39.es/ecma402/#sec-measurement-unit-identifiers)) needs to format units. For example, a value that is already a percentage, such as 50% glucose, is formatted with `percent` as its unit. So it has a width, like any other unit:

```js
new Intl.NumberFormat("en", { style: "unit", unit: "percent", unitDisplay: "long" }).format(50); // "50 percent"
new Intl.NumberFormat("en", { style: "unit", unit: "percent" }).format(50); // "50%"
```

This is not `style: "percent"`, which multiplies the value by 100: there, 0.5 gives "50%", and 50 gives "5,000%".

# Design

This part is the design, in three sections: the API type structure, the data layout, and the tooling that generates the code and the data. Each section covers pre-built units, smart units, and composed units, and says what is still open. The second part, **Discussions**, has the problem, the options, and the committee's notes behind each point.

## API Type Structure

Every formatter has the same shape:

- **Category:** a type, such as `Length` or `Mass`. It names the data markers of the category, so the type selects the data.
- **Input:** a unit type with the category as a type parameter (`C`).
- **Constructors:** one for each width, so an app links only the width it uses.

```rust
/// A category of units. Generated for each category.
pub trait MeasureUnitCategory {
    /// One names marker for each width and tier, such as:
    type DataMarkerShortTiny: DataMarker<DataStruct = UnitsDisplayNames<'static>>;
    // ... nine in total on `main`.
}

pub struct Length;
impl MeasureUnitCategory for Length {
    type DataMarkerShortTiny = UnitsNamesLengthShortTinyV1;
    // ...
}
```

### Pre-built units

- **Input:** `PrebuiltUnit<C>`, the fixed unit ID with its category as a type. Every unit has a constant on its category.
- **Formatter:** `CategorizedFormatter<C>`, with one constructor for each width and tier.

```rust
pub struct PrebuiltUnit<C: MeasureUnitCategory>(pub(crate) u16, pub(crate) PhantomData<C>);

impl Length {
    pub const METER: PrebuiltUnit<Self> = PrebuiltUnit::new(85);
}

impl Mass {
    pub const TONNE: PrebuiltUnit<Self> = PrebuiltUnit::new(146);
    #[deprecated(note = "CLDR replaced metric-ton with tonne")]
    pub const METRIC_TON: PrebuiltUnit<Self> = Self::TONNE;
}

impl<C: MeasureUnitCategory> CategorizedFormatter<C> {
    /// Also try_new_{long,short,narrow}_{tiny,light,heavy}.
    pub fn try_new_short_tiny(
        prefs: CategorizedUnitsFormatterPreferences,
        unit: PrebuiltUnit<C>,
    ) -> Result<Self, DataError>;

    pub fn format_fixed_decimal(&self, value: &Decimal) -> FormattedUnit<'_>;
}
```

- A constructor of a tier finds the units of the tiers before it: `try_new_short_light` finds the tiny and the light units.
- On `main`, the input is still a `CategorizedMeasureUnit<C>`, from a function such as `Length::meter()`.
- **Open:** the name of the formatter (Problem 3), and the fields of `PrebuiltUnit<C>`.

### Smart units

- **Input:** the usage, such as `person-height`, and a value with its unit. The formatter picks the output unit.
- **Output unit:** a pre-built unit, or a cascading unit such as `foot-and-inch`.
- **Formatter:** `SmartUnitsFormatter<C>`, with one constructor for each width. The usage is an argument, so a new CLDR usage needs no new constructor.

```rust
/// A cascading unit, such as `foot-and-inch`: pre-built units of one category,
/// from the biggest to the smallest. The list is private.
pub struct CascadingUnit<C: MeasureUnitCategory>(PrebuiltCascadingUnitsVec<C>);

enum PrebuiltCascadingUnitsVec<C: MeasureUnitCategory> {
    Two([PrebuiltUnit<C>; 2]),
    Three([PrebuiltUnit<C>; 3]),
    Multi(Vec<PrebuiltUnit<C>>),
}

impl Length {
    pub const FOOT_AND_INCH: CascadingUnit<Self> =
        CascadingUnit(PrebuiltCascadingUnitsVec::Two([Self::FOOT, Self::INCH]));
}

impl<C: MeasureUnitCategory> SmartUnitsFormatter<C> {
    /// Also try_new_long and try_new_narrow.
    pub fn try_new_short(prefs: SmartUnitsFormatterPreferences, usage: &str) -> Result<Self, DataError>;
}
```

- A cascading unit has no ID, because CLDR has no entry for a mixed unit.
- **Open:**
    - The format call, which takes the value and its `PrebuiltUnit<C>`.
    - Whether a cascading unit with one part (`One`) is needed.
    - How a cascading unit is formatted. It should be the unit formatting with the list formatting.

### Composed units

- **Input:** `CoreUnit<C>`, which can be any unit of the category, pre-built or composed. It has one variant for each way that a unit is built on pre-built units. The parser picks the variant.
- **Formatter:** `CoreUnitFormatter<C>` (a working name), with one constructor for each width.

```rust
pub enum CoreUnit<C: MeasureUnitCategory> {
    Prebuilt(PrebuiltUnit<C>),
    SemiPrebuilt(SemiPrebuiltUnit),
    PerPrebuilt(PerPrebuiltUnit),
    PrebuiltPerComposed(PrebuiltPerComposedUnit),
    FullyComposed(FullyComposedUnit),
}

impl<C: MeasureUnitCategory> CoreUnit<C> {
    pub fn try_from_str(unit_id: &str) -> Result<Self, InvalidUnitError>;
}

impl<C: MeasureUnitCategory> CoreUnitFormatter<C> {
    /// Also try_new_long and try_new_narrow.
    pub fn try_new_short(prefs: CoreUnitFormatterPreferences, unit: CoreUnit<C>) -> Result<Self, DataError>;
}
```

| Variant | What is pre-built | Example | What it stores |
| :--- | :--- | :--- | :--- |
| `Prebuilt` | The whole unit | `kilometer-per-hour` | The unit ID |
| `SemiPrebuilt` | Both sides of `-per-` | `square-foot-per-hour` | Two unit IDs |
| `PerPrebuilt` | Only the denominator | `kilogram-meter-per-second` | Single units, and a unit ID |
| `PrebuiltPerComposed` | Only the numerator | `gallon-per-100-mile` | A unit ID, single units, and the constant |
| `FullyComposed` | Neither side | `kilogram-meter-per-square-second` | Single units, and the constant |

- **Open:** the whole API. The committee has no decision on it yet.

## Data Layout

For each marker: its name, whether it has a locale, its attributes (the auxiliary key), and the fields of its data struct.

### Pre-built units

| | Names of a pre-built unit |
| :--- | :--- |
| **Marker** | `UnitsNames{Category}{Width}{Tier}V1`, such as `UnitsNamesLengthShortTinyV1` |
| **Locale** | Yes |
| **Attributes** | The unit ID in hexadecimal: `55` for `meter` (ID 85) |
| **Data struct** | `UnitsDisplayNames<'data>` |

```rust
/// One pattern for each plural form, packed.
/// In English, the short patterns of `day` are `{0} day` and `{0} days`.
pub type UnitsDisplayNames<'data> = PluralElementsPackedCow<'data, SinglePlaceholderPattern>;
```

- **Nine markers for each category:** one for each width and tier. An app ships only the categories, the widths, and the tiers that it uses.
- **Widths:** as in CLDR, the long and the narrow markers have a name only where it differs from the short name. So a long or a narrow formatter also reads the short markers.
- **Tiers:** they come from CLDR's unit preferences.
    - Tiny: the essential units, such as `meter`, and the units that the region of the locale uses.
    - Light: the units that other regions use.
    - Heavy: the units that no region's preferences use.
- **On `main`:** the markers are the same, and the attribute is still the CLDR ID, such as `meter`.

The nine markers of `length`. The numbers are the order in which `try_new_long_light` reads them. It stops at the first marker that has the unit.

| | Tiny | Light | Heavy |
| :--- | :--- | :--- | :--- |
| **Long** | `UnitsNamesLengthLongTinyV1` (1) | `UnitsNamesLengthLongLightV1` (2) | `UnitsNamesLengthLongHeavyV1` |
| **Short** | `UnitsNamesLengthShortTinyV1` (3) | `UnitsNamesLengthShortLightV1` (4) | `UnitsNamesLengthShortHeavyV1` |
| **Narrow** | `UnitsNamesLengthNarrowTinyV1` | `UnitsNamesLengthNarrowLightV1` | `UnitsNamesLengthNarrowHeavyV1` |

The size of the baked names of today's five categories, with all the tiers (measured in [#8787](https://github.com/unicode-org/icu4x/pull/8787)):

| The app formats | It links | Size |
| :--- | :--- | ---: |
| Short | The short markers | 304 KB |
| Narrow | The narrow and the short markers | 454 KB |
| Long | The long and the short markers | 940 KB |
| All three widths | All the markers | 1,090 KB |

With one marker for all the widths, every app linked 1,169 KB.

- **Open:** whether the names of a category are split into simple and non-simple units (Problem 5).

### Smart units

A smart units formatter reads three kinds of markers:

```mermaid
flowchart LR
    IN["Input<br/>1.7 meter, en-US, person-height"] --> PREFS["Unit preferences marker<br/>person-height/US gives foot-and-inch"]
    PREFS --> CONV["Conversion marker<br/>1.7 m is 5 ft and 6.929 in"]
    CONV --> NAMES["Names markers<br/>foot and inch"]
    NAMES --> OUT["Output<br/>5 ft 7 in"]

    classDef neutral fill:#f1f3f4,stroke:#5f6368,color:#202124
    classDef marker fill:#e8f0fe,stroke:#1967d2,color:#0d2b5c

    class IN,OUT neutral
    class PREFS,CONV,NAMES marker
```

| | Unit preferences | Conversion data |
| :--- | :--- | :--- |
| **Marker** | `UnitsPreferences{Category}V1`, such as `UnitsPreferencesLengthV1` | `{Category}UnitsInfo{Tier}V1`, such as `LengthUnitsInfoTinyV1` |
| **Locale** | No | No |
| **Attributes** | The usage and the region: `person-height/US` | Open |
| **Data struct** | `UnitPreferences<'data>` | Open, from today's `ConversionInfo` |

```rust
/// The choices of one usage in one region, in CLDR's order.
pub struct UnitPreferences<'data> {
    pub pref_units: VarZeroVec<'data, UnitPreferenceChoiceULE>,
}

pub struct UnitPreferenceChoice<'data> {
    /// Biggest first: one ID for `inch`, two for `foot-and-inch`.
    pub unit_ids: ZeroVec<'data, u16>,
    /// Use this unit when the amount in it is at least this value.
    pub geq: Option<Geq>,
    /// CLDR's `skeleton`.
    pub precision: Option<Precision>,
}

/// CLDR's `geq`, stored exactly: value = mantissa / 10^scale.
pub struct Geq {
    pub mantissa: u16,
    pub scale: u8,
}
```

- **Unit preferences:**
    - One marker for each category, with every usage of the category. For length, CLDR 49 has 9 usages and 47 lists, and 15 of the lists are distinct.
    - Fallback: the formatter does it, as CLDR defines it. A missing usage is cut at its last `-` until one exists, ending at `default`. A missing region uses `001`.
- **Conversion data:**
    - Two markers for each category: `Tiny` has the units of the unit preferences and the essential units, and `Heavy` has the rest.
    - For each unit: the conversion factor (with the offset, if any), the base unit ID, and the reciprocal unit ID. So a conversion between two pre-built units needs no parsing.
    - On `main`, all of it is in one marker with no attributes, `UnitsInfoV1`. Its `ConversionInfo` has the unit ID, the base units, the factor, the offset, and whether the factor is exact. The factor and the offset are each a numerator, a denominator, and a sign.
- **Names:** the tiny and the light names markers of pre-built units. Together they have every unit of the unit preferences, so smart units don't need heavy.
- **Open:**
    - How ICU4X represents the precision.
    - A marker for each category and usage (Option 2). We start with one marker for each category, and then we measure Option 2.
    - The attributes and the fields of the conversion data, and unit IDs grouped by quantity, so it needs no base unit ID.

### Composed units

A composed unit, such as `square-foot-per-hour`, has no entry of its own in CLDR. The formatter builds its name from the names of the pre-built parts (the markers above) and from these markers:

| | Per-unit patterns | Combining patterns |
| :--- | :--- | :--- |
| **Marker** | `UnitsPerUnit{Width}V1`, such as `UnitsPerUnitShortV1` (proposed) | `UnitsEssentialsV1` (on `main`) |
| **Locale** | Yes | Yes |
| **Attributes** | The unit ID | The width: `long`, `short`, or `narrow` |
| **Data struct** | One pattern, such as `{0}/h` for `hour` | `UnitsEssentials<'data>` |

```rust
/// The patterns that combine the parts of a composed unit.
pub struct UnitsEssentials<'data> {
    /// The prefix patterns (`kilo{0}`, `kibi{0}`) and the power patterns
    /// (`square {0}` for each plural form), keyed by `PatternKey`.
    pub prefixes: ZeroMap<'data, PatternKey, str>,
    /// `{0} per {1}`.
    pub per: Cow<'data, str>,
    /// `{0}-{1}`.
    pub times: Cow<'data, str>,
}
```

- **Per-unit patterns:** three markers in total, not split by category. In CLDR 49, only 28 units in 5 categories have a per-unit pattern.
- **Grammatical derivation rules:** the plural form, the gender, and the case of each part. Not designed yet.
- **Open:**
    - The categories that a formatter needs. The parts of a composed unit can be in other categories than the unit. A speed such as `foot-per-minute` needs the name of `foot`, which is a length, and the name of `minute`, which is a duration. So a formatter of speed needs the length and the duration markers next to the speed markers. We need a rule that gives these categories for each category.
    - The per-unit markers above, and the split of the names into simple and non-simple units (both in Problem 5).
    - The data of the grammatical derivation rules.

## Tooling: Generation of Code and Data

### Code generation

Today the category types, their units, and their data markers are written by hand. In the design, one tracker file lists the units, and one generator writes the code from it.

- **Tracker:** one file (TOML for now) with an entry for each unit. For now, an entry has:
    - the CLDR unit ID, such as `meter`,
    - the category, such as `length`,
    - the fixed unit ID,
    - the status: active, deprecated, alias, or removed,
    - the unit that replaced it, or the unit that it is an alias of.
- **What can change:** the fields and the format of the tracker. In the review of [#8858](https://github.com/unicode-org/icu4x/pull/8858), the tracker should keep only what CLDR does not have, such as the unit IDs.
- **Generator:** for each category, it writes the category type (`Length`) with its `MeasureUnitCategory` impl, the unit constants (`Length::METER`), and the data markers (`UnitsNamesLengthShortTinyV1`).
- **Unit IDs:** an ID is a `u16`, and it never changes. A new unit gets a new ID. A deprecated unit keeps its ID, and no other unit gets it. ICU4X assigns the IDs until CLDR has its own.
- **Removed units:** a unit that was deprecated before the first ICU4X release of units stays in the tracker, and it gets no constant.
- **CLDR renames:** the tracker keeps the ICU4X name of a category apart from its CLDR name. So a CLDR rename changes only where datagen looks, and no ICU4X type or marker is renamed.

### Data generation

Datagen reads the CLDR JSON and writes each marker above.

- **Names:** from each locale's `units.json`.
    - The tier of a unit comes from the unit preferences and the list of essential units.
    - A long or a narrow name that is the same as the short name, in the locale or its parents, is not written.
    - An alias, such as `year-person` for `year`, has its own ID. Where CLDR has no entry for the alias, datagen writes the entry of its target, so baked data stores it once.
- **Unit preferences:** from `unitPreferenceData.json`. Datagen writes only the usage and region pairs that CLDR lists.
- **Conversion data:** from the supplemental `units.json`. On `main`, datagen writes it all into `UnitsInfoV1`.
- **Open:** the CLDR JSON in the ICU4X test data has no `skeleton`, so datagen cannot get the precision of the unit preferences yet.

### Approved by the committee

- Code generation from a config file (Problem 1).
- Under Problem 6: the fixed unit IDs, the unit constants, the hexadecimal keys, the tracker with its generator, and the aliases.

# Discussions

The sections below are the discussions behind the design above. Each one has the problem, the options, and the committee's notes and decision.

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

### Problem 1: Categories and their markers are written by hand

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

### Problem 2: The width is an option, and all widths share one marker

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

### Problem 3: The name of the formatter

Do we recommend the current name `CategorizedFormatter`?

**Solution.** We can name it:

- `MeasureFormatter`
- `UnitFormatter`
- `PrebuiltUnitFormatter`
- ... etc.

> **Committee discussion**
> - **Decision:** TBD
> - **Notes:**

### Problem 4: The split into `Core`, `Extended`, and `Outliers`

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

### Problem 5: There is no split based on simple or non-simple units

This will come later, but we can discuss it here. To format composed units, we will need:

1. composition rules
2. simple units
3. per-unit data
4. any compositions

**Solution.** I propose to split the units based on simplicity, for example `UnitsNamesLengthLongCoreSimpleV1` for simple units and `UnitsNamesLengthLongCoreNonSimpleV1` for non-simple units. 
>NOTE: this just if we want the composed units to not have any compostions.

For the per-unit data, I propose 3 markers in total, one per width, keyed by unit ID: `UnitsPerUnitLongV1`, `UnitsPerUnitShortV1`, and `UnitsPerUnitNarrowV1`. The same split as the names (22 categories, 3 widths, 2 tiers, and simple or non-simple) would give 264 per-unit markers, but in CLDR 49 only 28 units in 5 categories have a per-unit pattern.

> **Committee discussion**
> - **Decision:** TBD
> - **Notes:**



### Problem 6: The representation of the pre-built unit

:::info
All simple units are pre-built units and not each  pre-built unit is simple unit

kilogram --> prebuilt and not simple </br>
gram ---> prebuilt and simple
:::

Today the key of a unit's data entry contains the full CLDR ID of the pre-built unit, for example `kilogram`, `kilometer-per-hour`, or `mile-per-hour`.
These long strings make the data marker keys bigger.

#### Proposing fix unit ID

I propose a fixed numeric ID for every pre-built unit, especially the simple ones. The IDs are auto-generated and never change:
- A new unit gets a new ID.
- A deprecated unit keeps its ID, and no other unit reuses it.
    - if the deprecated unit got a replacement ID, we keep the deprecated one pointing to the new one



> The IDs need to be stored in one place, in a data marker or in generated code. Each time the generator runs, it reads the old IDs first, and then gives new IDs only to the new units.



> **Committee discussion**
> - **Decision:** 
>
> Using our IDs until @younies got CLDR to approve their own
> 
> - **Notes:**
> 
> @sffc: I do not like having the `u16` ids defined by ICU4X and I would like the CLDR to define the ids for us
> 
> @younies: I will update the CLDR ticket (ticket number) to ask for a unit id that are maximum integer 16.
> 
> @younies: we want the ids also for the base units and the reciprocal base units
> 
> @sffc: we can have a discussion with a CLDR to make the category has a range of numbers
> 
> @sffc: also we can design how the reciprocal can be produced like the next number or something like that.
>
> @younies what kind of Id we can use, we can use short hash or our own id for now?
>
>@sffc younies can assign the ID in ICU4X first until the CLDR approve them or have another IDs






#### Proposing for the  Units Structure

I propose to have a `stuct PreBuiltUnitID` for the prebuilt unit ids That is categorized


```rust
#[derive(Copy, Clone, Debug, PartialEq, Eq, Hash)]
pub struct PrebuiltUnit<C: MeasureUnitCategory>(pub(crate) u16, pub(crate) PhantomData<C>);

```

The value of this ID should have the following criteria:

1. Once the ID is assigned to a unit, the ID must not change forever
    * For example: if we assign `kilogram` the ID `12`, it must not change for `kilogram` after any CLDR release
1. If a unit ID got deprecated, the ID will be reserved and for the deprecated for unit there will be new ID for it
   * for example: `meteric-ton` has an ID `123` , then replaced by `tonne`.
   * Then we keep `123` for `metric-ton` and `tonne` gets `124`


>**NOTE** `u16` can hold up to 65k unique ids and the units with their aliases right now is `300`, this give us a big span for the changes from CLDR
  
> **Committee discussion**
> - **Decision:** TBD
> - **Notes:**





#### PreBuilt Unit Constants

All the prebuilt units should have a constant in their categories


```rust
impl Mass {
    pub const KILOGRAM: PrebuiltUnit<Self> = PrebuiltUnit::new(75);
    pub const TONNE: PrebuiltUnit<Self> = PrebuiltUnit::new(146); // the new unit gets a new number
    
    // NOTE: we are reserving the metric-ton id which is 123.
    #[deprecated(note = "CLDR replaced metric-ton with tonne")]
    pub const METRIC_TON: PrebuiltUnit<Self> = Self::TONNE; // the replaced unit points to the new unit
}

```

> **Committee discussion**
> - **Decision:**
> 
> LGTM by @younies and @sffc
> - **Notes:**





#### Data Marker Auxillary Keys for Units

Right now the data markup for a category is just a type for `PluralElementsPackedCow<'data, SinglePlaceholderPattern>` with auxilary key of length and units (`short`,  `meter`) for `Length` category.

Now, we can use the units ID in combine to width as following:

For width : long -> `l`, narrow -> `n`, short --> `NONE` as short is the default and each width fall back to it, therefore, the auxillary key should look like

For `meter` which the id is `123` it will be

`l123` --> for long meter
`n123` --> for narrow meter
`123`  --> for short meter




> **Committee discussion**
> - **Decision:** 
> 
> LGTM with using hexadecimal id
> 
> - **Notes:**
> 
> @sffc if we use them as `u16` , it is better to use hexa key, because the auxillary does not know about the number and maybe Bay64
> 
> @younies That is a good idea, I will apply this
> 
> @sffc another suggestion, `123/l` as a field delimiter



#### Prebuilt Units Tracker & Generation

In order to track the units ID and perform the code generation for units, we need to have a file (I prefer `.json` , it can be any type) to track the info of the units along with the units code generator to control the units updating / generation and so on, for example:

1. Unit CLDR ID
    * Such as `meter`, `kilomerter/hour` ... etc
1. Unit Category
    * Such as `Length` for `meter`
1. Units ID
    * For exmple `meter` can has `123`, and the tool must keep `meter` always having a `123` and assign other number to any new unit. then track the number for the new unit too
1. status: `active` or `deprecated`
1. status in the code: `deprecated` --> it will be presented , `removed` --> it will not be represented (this will happen if the unit is deprecated before the first version of units in ICU4X).
1. Conversion Factor , Base Unit, Quantity, Reciprocal Unit ... etc (this will come later)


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


> **Committee discussion**
> - **Decision:** 
> LGTM @sffc and @younies (@sffc suggest using TOML)
> - **Notes:**
> 
> @sffc, maybe use TOML syntax to make comments
> We have them in datagen/source/data or provider/source/data
> 

<details>
<summary>IMPORTANT: Handling CLDR category changes</summary>

##### Handling CLDR category changes

`units_tracker.yaml` separates the permanent ICU4X `name` from an optional `cldr` lookup name, so CLDR category changes do not break ICU4X APIs or data markers. Pre-graduation checks and change-handling rules are tracked in the umbrella issue [#8863](https://github.com/unicode-org/icu4x/issues/8863) (*Umbrella: Pre-graduation audit of unit IDs, names, and categories*).

- **Category rename (or mismatch like `concentr` vs. `concentration`):** Keep `name` fixed in `units_tracker.yaml` and update `cldr` so only datagen's lookup changes. If we also expose the new name in Rust, add a type alias (like `Dangi` -> `KoreanTraditional` in `components/calendar/src/cal/mod.rs`) so baked data is stored once:

```rust
pub type UnitsNamesTallCoreV1 = UnitsNamesLengthCoreV1;
```

- **Unit moving between categories (like `proportion-karat` -> `concentr-karat` in CLDR-9170):** `CategorizedMeasureUnit<OldCat>` and `CategorizedMeasureUnit<NewCat>` are distinct types, so keep (or deprecate) the old constructor for compatibility and let datagen resolve the unit via a per-unit CLDR override or tracker-driven lookup.
- **CLDR dropping category prefixes (planned in UTS #35):** Public ICU4X categories stay intact because `units_tracker.yaml` owns category membership; datagen switches from CLDR's category map to fetching each category's tracked units directly.
</details>


#### Unit Aliases


There are some units (that was exist before (deprecated)) and now they are having an alias so the users can still use them , for example: `week-person` -> `week`. [I do not know why CLDR committee still having them instead of deprecation, I need to as them in the next meeting.]

| Unit | Aliased to |
| :--- | :--- |
| `year-person`, `month-person`, `week-person`, `day-person` | `year`, `month`, `week`, `day` |
| `foodcalorie` | `kilocalorie` |
| `dot`, `dot-per-inch`, `dot-per-centimeter` | `pixel`, `pixel-per-inch`, `pixel-per-centimeter` |


**Proposing for the shape** to have them without assigning them an ID until we need that in the future, if the unit was having ID before, it will keep it.

```rust
impl Duration {

    
    // Unit Alias
    pub const METRIC_TON: PrebuiltUnit<Self> = Self::TONNE; // the replaced unit points to the new unit
}

```

**Proposing for the treatment**

I propose not to include any of the unit aliases to the public API that was introduced before the first Units ICU4X release. Then we keep them as as alias for the other unit as above


> **Committee discussion**
> - **Decision:** 
> LGTM based on the notes below
> @younies and @sffc
> 
> - **Notes:**
> @sffc each unit alias is having its own ID, but if we could not find it in the CLDR data, we need to fall back to their pointer from the alias.
> 
> @younies Do you think 

```rust=
PreBuiltUnit (u16)

Alias(u16, PreBuilt(u16))


```
>@sffc we resolve them in the datagen, so, year-person most of the time will deduplicate against `year`


## Smart Units

:::info
The scope of the smart units here (for now), is to cover all the pre-built units in smart unit, and we will see later how we are going to extended to the composed units

**NOTE**

Mixed units are a mix of single units from the same category, for example: `foot-and-inch` and there is no rule say if the can be mixed in unordered way

So, user can say `inch-and-foot`, `meter-millimeter-centimeter`.

In this section, we are only focussing for now for the cascading version, which 

1. the units are sorted from the biggest to the smallest unit.
2. the units are convertible to each other
3. @sffc the units are integer multiple (not get in)
4. @younies that the units are from the same system, you can have `foot-and-inch` and not `foot-and-centimeter` (suggestion)

So, Cascading Measurement Unit should be like `foot-and-inch` and not `inch-and-foot`

We can generalize this later if we found users needs them.

**Remember** </br>
A single unit is a special case of the cascading measurement unit.

:::success
**Suggestion** </br>
We can support also for a user to have the input unit in a unit and the output in another cascading measurement unit
:::




Smart units are units that the units will be formatted and displayed are differ from the input units , for example:

* input unit is `meter`
* locale is `en-US`
* usage is `person-height`
* Then, the output can be either `foot-and-inch` or `inch` depending on the input value

This means, that we need to design 3 to 4 important sections

1. Units conversion: How are we going to convert from a pre-built unit to another per-built unit
2. Precision in Conversion: There is a new proposal in CLDR coming soon, we need to adapt it (if it comes out).
3. Cascading Units representation
4. Cascading Units conversion
5. Cascading Units formatting


#### Units Conversion

For now, the pre-built units are around 250 units, around 160 unit are simple, this leave us with less than 100 are pre-built unit and not simple.

***Why this important !***

Right now, we already having the conversion data for all the simple units, and in order to convert from simple to pre-built unit, we need to go through parsing process to get the single units (simple unit with square and prefix) in order to get the conversion factors and offset.


**Data Structure**

We propose having all the conversion info of all the pre-built units inroduced in stand alone in a Markers based on two thing
1. Category
2. Existence in UnitPreferences
   * if they are unit preferences or not (including essentail units)
   * We have only two group, tiny and heavy 
       * (because the input can be from a different locale and the output will be in another)



This means we are going to have two Markers per Categor, for Example:

* for category `legnth`:
    * `LengthUnitsInfoTinyV1`
    * `LenghtUnitsInfoHeavyV1`

And the needed infomations are

1. ConversionFactor {including the offset if exist}
1. Base Unit ID
    * Even within the same category, you can have multipe different quantities such as (electricity? I need to check the exact ones)
1. Reciprocal Unit ID
    * exmaple: `mile-per-gallon` to `liter-per-100-kilometer`


**Impact**


This will make the conversion between any two pre-built unit very fast while the user only load the needed category only.


**Alternative Solution**

Keep only the simple units (categorized), then add all the single units of the none simple units in the data, which still a chunck of data (datawise maybe there are some benifits or some drawbacks, but diffenitly more calculations that are needed for now)


> **Committee discussion**
> - **Decision:** 
> LGTM for having conversion data and the reciprocal ID, but we need to find a way to eleminate the base ID
> @younies and @sffc
> - **Notes:**
> 
> @sffc we can try to have the units grouped by quantity so we will not need the base unit id
> 
> @younies we can use the base id for now, so the units formatting split have the same as the units conversion split by 
>
> @sffc putting them by quantity for now, give us a technical advantage
> @younies I will design the units ids by quantity for now. and try to elemenate the need for the base unit id.




#### Cascading Units representation

**Structure**

We can have something like (From AI, approved by me)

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

> **Committee discussion**
> - **Decision:** 
> LGTM with @sffc suggestions
> @sffc and @younies 
> - **Notes:**
> @sffc we need the internal representation as it is and we can have a const constructor, and we can question if we need One or not, and then we can have a  constant constructor for it to



**Constants of PrebuiltCascadingUnits**

The constants are of a  category, next to the pre-built units:


```rust

impl Length {
    pub const FOOT: PrebuiltUnit<Self> = PrebuiltUnit::new(50);
    pub const INCH: PrebuiltUnit<Self> = PrebuiltUnit::new(66);

    pub const FOOT_AND_INCH: CascadingUnit<Self> =
        CascadingUnit(CascadingUnitsVec::Two([Self::FOOT, Self::INCH]));
}

```

- One category for all the parts. Every part has the same C, so a unit of another category in the list is a compile error.
- **Up to five units inline.** `Multi` is for more. The unit preferences have 6 cascading units, and each one has 2 parts:
    - `foot-and-inch`
    - `meter-and-centimeter`
    - `pound-and-ounce`
    - `stone-and-pound`
    - `minute-and-second`
    - `year-person-and-month-person`
- **No ID of its own**, because CLDR has no entry for a mixed unit.
- **Only `CascadingUnit<C>` is public.** The list is private, so we can change how many units are inline later.


> **Committee discussion**
> - **Decision:** LGTM to have constants for CascadingPreBuiltUnit
> @younies  and @sffc
> 
> - **Notes:**


<details>
<summary>Checking the Cascading Units</summary>
**Checking the Cascading Units**

This is an internal implementation part, leaving here just as FYI (still need to be polished)


```rust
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
</details>
    
    
<details>
<summary>Cascading Units Formatting</summary>

#### Cascading Units Formatting

TBD.

> NOTE: it will be just normal units formatting combined with list formatting.

</details>


### Smart Units Data & API

Smart units use the CLDR [unit preferences](https://www.unicode.org/cldr/charts/49/supplemental/unit_preferences.html), which are **the source of the information** that smart units need.

:::info
**Quick Summary**
    
> We can jumb to [my UTW presentation](https://younies.github.io/talks/2026-10-utw-beyond-meters-and-miles/slides.html#/cldr)

Unit preferences give the units that fit a region, a usage, and range of values.

**What CLDR gives for one usage and region**

CLDR gives an ordered list of choices. Each choice has two things:

1. **A unit, chosen by the value:** each choice has a unit and an optional threshold (`geq`). The first choice whose threshold the amount reaches is used.
    * For `person-height` in `US`: `foot-and-inch` from 3 feet up, otherwise `inch`.
2. **A precision for the smallest unit:** each choice can have a rounding rule (`skeleton`). For a mixed unit, it applies to the smallest unit, and the bigger units are whole numbers.
    * For `road` in `US`: a distance of 100 feet or more rounds to the nearest 50 feet (`precision-increment/50`).
    * `person-height` has no rounding rule, so the smallest unit rounds to a whole number: `6.929 in` --> `7 in`.

**Example**

* locale `en-US` --> region `US`
* usage `person-height`
* input `1.7 meters`
* CLDR gives `US` two choices: `foot-and-inch` from 3 feet up, otherwise `inch`
* output `5 ft 7 in`

> 1. Convert to the biggest unit only: `1.7 meters` --> `5.577 ft`
> 2. Keep the whole feet: `5 ft`, with a remainder of `0.577 ft`
> 3. Convert the remainder to the next unit: `0.577 ft` --> `6.929 in`
> 4. Round the last unit: `6.929 in` --> `7 in`
> 5. Result: `5 ft 7 in`

:::

### Design of the Data Marker for the Unit Preferences

**Problem statement**

CLDR has unit preferences data for every category and for every usage. Smart units should load as little data as possible. This covers two kinds of data:

* the unit preferences data itself
* the names data that formats the output units

**Background**

* **Split by category:** the names data is already split by category. So the unit preferences data is split by category too.
* **Split by tier:** the names data is also split by tiers, and the tiers come from the unit preferences:
    * `tiny` has the units that the region of the locale prefers **And the essential units**.
        - NOTE: if want to format the units in `tiny`, we have to support the conversion from the other units especially `light`, because the user can format `foot` in `fr-FR`. Therefore, the converter must convert from `foot` to `meter` and so on.
    * `tiny` and `light` together have every unit in the unit preferences, for all regions.
    * `heavy` has the units outside the unit preferences. Smart units do not use it. It is only needed when the user asks for a specific output unit, and that is the normal formatter.

**Question**

Should the unit preferences data be split by category only, or further, by usage? The two options below answer this.

##### **Option 1:** split the unit preferences data per category

Each category gets its own **standalone** unit preferences data marker:

```rust=
    UnitsPreferencesAreaV1,          "Unit preferences for area units.";
    UnitsPreferencesDurationV1,      "Unit preferences for duration units.";
    /// etc. 
```
    


* The marker has no locale.
* The auxiliary key is the region and the usage: `<usage>/<region>`.
* Example: `person-height/US`.

The data struct can look as follows:

```rust=
/// The preferences of one usage in one region, in CLDR's order.
///
/// Every category's marker uses this one struct,
/// the same way the names markers all use `UnitsDisplayNames`.
pub struct UnitPreferences<'data> {
    pub pref_units: VarZeroVec<'data, UnitPreferenceChoiceULE>,
}

/// One choice in the list.
pub struct UnitPreferenceChoice<'data> {
    /// The unit IDs, biggest first: one ID for `inch`, two for `foot-and-inch`.
    /// The IDs carry no category type, because the marker gives the category.
    pub unit_ids: ZeroVec<'data, u16>,

    /// Use this unit when the amount in it is at least this value.
    /// `None` when CLDR gives no `geq`.
    pub geq: Option<Geq>,

    /// CLDR's `skeleton`. `None` when CLDR gives none.
    pub precision: Option<Precision>,
}

/// CLDR's `geq`, stored exactly: value = mantissa / 10^scale.
/// `0.5` is (5, 1), `2.5` is (25, 1), `300` is (300, 0).
pub struct Geq {
    pub mantissa: u16,
    pub scale: u8,
}

/// TBD: how ICU4X represents the precision.
pub struct Precision;
```

<details>
<summary>Fallback Rules</summary>

<ins>**Fallback in CLDR**</ins>

* **Usage first:** CLDR finds the usage inside the category.
    * If the usage is missing, cut it at the last `-` and try again.
    * Example: `person-height` --> `person` --> `default`.
    * Every category has a `default` usage, so this always ends.
* **Then the region:** CLDR finds the region inside that usage.
    * If the region is missing, use `001`.
    * Every usage has a `001` entry, so this always ends.

<ins>**Fallback in ICU4X Option 1**</ins>

A key in ICU4X does not fall back by itself, so the formatter does the steps. The key is `<region>/<usage>`.

1. **Get the region from the locale:** use `-u-rg` if present, then the region of the locale, then the likely region, then `001`.
2. **Find the usage:** ask for `001/<usage>`.
    * If it is missing, cut the usage at the last `-` and ask again, ending at `default`.
    * This works because every usage has a `001` entry.
3. **Find the region:** ask for `<region>/<usage>` with the usage from step 2.
    * If it is missing, use the `001/<usage>` data from step 2.
4. **Pick the unit:** go through the list and take the first unit whose `geq` the amount reaches.

Examples:

* `en-US`, `person-height`: `001/person-height` exists, and `US/person-height` exists, so the US list is used.
* `de-CH`, `road`: `001/road` exists, and `CH/road` does not, so the `001` list is used.

Datagen writes only the pairs that CLDR lists.
    

</details>

    

**Pros**

* **Same shape as the existing formatter:** the smart units formatter is categorized too, with the same three constructors: `try_new_long`, `try_new_short`, and `try_new_narrow`. The usage is a value passed to the constructor.
* **No API change for a new usage:** when CLDR adds a usage, only the data changes. There is no new marker and no new constructor.

```rust=
SmartUnitsFormatter::<Length>::try_new_long(prefs, "person-height")?;
```

**Cons**

* **The lookup is on our side:** the formatter must pick the usage and the region itself, with the fallback steps for both.
* **More data than needed:** the marker holds every usage of the category. A user who only wants `person-height` also gets the data for `road` and the other length usages.
    * In CLDR 49, [units.xml](https://github.com/unicode-org/cldr/blob/46b7651f1f1f9128cac5a1a7533cfdc51fdb69dd/common/supplemental/units.xml#L455), the length marker holds 9 usages and 47 lists, of which 15 are distinct.
    

##### **Option 2: split the unit preferences data per category and usage**

Each category and usage gets its own data marker. All markers use the same struct.

* **Marker:** onne stand alone per category and usage, such as `UnitsPreferencesLengthPersonHeightV1`.
* **Auxiliary key:** region only.

*Data struct*

> Same as option 1.

###### Markers

```rust=
UnitsPreferencesLengthDefaultV1,      "Unit preferences for length units.";
UnitsPreferencesLengthPersonHeightV1, "Unit preferences for the height of a person.";
UnitsPreferencesLengthRoadV1,         "Unit preferences for road distances.";
UnitsPreferencesMassDefaultV1,        "Unit preferences for mass units.";
UnitsPreferencesMassPersonV1,         "Unit preferences for the weight of a person.";
// ... etc.

```

    
**Constructors**

With a marker per usage, the plain API is one constructor per width and usage. Examples:

* `SmartUnitsFormatter::<Length>::try_new_long_person_height()`
* `SmartUnitsFormatter::<Length>::try_new_short_person_height()`
* `SmartUnitsFormatter::<Length>::try_new_narrow_road()`
* `SmartUnitsFormatter::<Mass>::try_new_long_person()`

**Pros**

* **Minimal data:** the formatter loads the preferences of one usage only.
* **Usage known at compile time:** the constructor names the usage, so there is no usage lookup and no usage fallback at run time.
    - And easy for the user to locate the `usage`

**Cons**

* **More API to maintain:** every usage that CLDR adds means new constructors, one per width.
    * In CLDR 49, length has 9 usages, so 27 constructors for length alone.
    
* **Maintenance**: Maintaining the change of the usage will affect the API each time. 

**Proposal (from AI)**

Make the usage a generated type that names its marker. Then there is one constructor per width, and a new CLDR usage adds only a generated type and a marker.

```rust=
/// A usage of the category `C`. It names the marker with its preferences.
pub trait UnitUsage<C: MeasureUnitCategory> {
    type PreferencesMarker: DataMarker;
}

/// Generated, like the unit constants: one type per CLDR usage.
pub struct PersonHeight;
impl UnitUsage<Length> for PersonHeight {
    type PreferencesMarker = UnitsPreferencesLengthPersonHeightV1;
}

impl<C: MeasureUnitCategory> SmartUnitsFormatter<C> {
    /// One constructor per width, for every usage of the category.
    pub fn try_new_long<U: UnitUsage<C>>(prefs: SmartUnitsFormatterPreferences, usage: U) -> Result<Self, DataError>;
}

// Use:
SmartUnitsFormatter::<Length>::try_new_long(prefs, usage::PersonHeight)?;
```
    


> **Committee discussion (unit preferences data: Option 1 or Option 2)**
> - **Questions:**
>     - Option 1 (marker per category) or Option 2 (marker per category and usage)?
>     - If Option 2: one constructor per width and usage, or the usage as a generated type?
> - **Notes:**
    
>    @younies: I think having option 1 first, then test for option 2.
>
>    @sffc:  I think per application  the user can need more usage per application for lenght, it make sense to start with Auxillary key first for usage and then we check the impact for the option 2.
> - **Decision:** 
> LGTM @sffc @younies


## Composed Units (example: `square-foot-per-hour`)

### What is a composed unit?

A **composed unit** is a unit with no CLDR display-name entry of its own. The formatter builds its localized name from smaller pre-built units and CLDR's combining patterns.

It is formed from simple units using SI or binary prefixes, powers, multiplication, division (`-per-`), and an optional numeric constant after `-per-`.

| Kind | Has own CLDR entry? | Examples |
| :--- | :--- | :--- |
| Pre-built | Yes | `meter`, `kilogram`, `mile-per-hour`, `liter-per-100-kilometer` |
| Composed | No (built from parts) | `kilonewton`, `square-second`, `kilogram-meter`, `square-foot-per-hour`, `gallon-per-100-mile` |

CLDR relies on composition because valid combinations are open-ended. It still stores explicit entries for common non-simple units where combining parts changes spelling or wording, such as Spanish `kilómetros` (versus `kilo{0}` + `metros` = `kilometros`) or English short `mph` for `mile-per-hour`.

### How CLDR formats a composed unit

CLDR builds a composed unit from three inputs for a given locale and width ([UTS #35 Compound Units](https://www.unicode.org/reports/tr35/tr35-general.html#compound-units)):

- Pre-built unit patterns, including `perUnitPattern` (28 units have one in CLDR 49).
- Combining patterns for `per`, `times`, `power2`, `power3`, and SI or binary prefixes.
- Grammatical derivation rules for plural, plus gender and case in `long` width ([Grammatical Derivations](https://www.unicode.org/reports/tr35/tr35-general.html#Grammatical_Derivations)).

<details>
<summary>Step-by-step CLDR algorithm</summary>

To format a value with a unit ID, CLDR runs these steps. Throughout, the derivation rules pick each part's plural form (and gender or case in `long` width).

1. Normalize the unit ID: sort products, merge repeated units and extra `-per-` tokens, and fold constants into one constant after `-per-`. Numerator constants are deprecated. For example, `hour-kilowatt` becomes `kilowatt-hour`, `foot-per-second-per-second` becomes `foot-per-square-second`, and `per-10-10-meter` becomes `per-100-meter`.
2. If the whole unit already has a CLDR entry, use it and stop. Reuse a pre-built entry for any smaller segment too, such as `square-kilometer` instead of `square` plus `kilometer` ([Precomposed Compound Units](https://www.unicode.org/reports/tr35/tr35-general.html#precomposed-compound-units)).
3. Split at `-per-` into a numerator and a denominator. Either side can be empty, not both.
4. Build each single unit from its base name (without `{0}`), wrapped in its prefix pattern, then its power pattern. In `long` width, lowercase the inner name first if the prefix or power pattern has no space.
5. If a side has more than one unit, join them left to right with `times`.
6. If there is a denominator, attach it to the numerator:
    - If it is one unit with a `perUnitPattern` and no constant, plug the numerator into that pattern.
    - If it starts with a constant like `100`, format the denominator with that constant and its plural form, then join with `per`.
    - Otherwise, join the numerator with the denominator's `one` form using `per`.
7. Insert the formatted number at `{0}`.

</details>

#### Building on pre-built units

The main idea behind our design is to reuse pre-built units as high up as possible, and only compose what is missing. The colors below show how much of a unit comes directly from CLDR:

- 🟢 <code style="color:#188038;background:#e6f4ea">pre-built</code>: direct CLDR lookup, no composition.
- 🔵 <code style="color:#1967d2;background:#e8f0fe">partial</code>: reuses at least one pre-built part and combines the rest.
- 🟠 <code style="color:#b06000;background:#fef7e0">composed</code>: built from smaller units and combining patterns.

```mermaid
flowchart TD
    A["Normalize unit ID"] --> B{"Whole unit pre-built?"}
    B -->|Yes| P["Pre-built<br/>Use CLDR entry and stop"]
    B -->|No| C{"Split on -per-<br/>(num and den)"}

    C -->|Both pre-built| S1["Semi-prebuilt<br/>prebuilt-per-prebuilt<br/>(no constant)"]
    C -->|Only den or no num| S3["Per-prebuilt<br/>composed-per-prebuilt"]
    C -->|Only num pre-built| S2["Prebuilt-per-composed"]
    C -->|Neither or no -per-| S4["Fully composed"]

    S1 --> J["Attach denominator, if any<br/>perUnitPattern, constant + per, or per"]
    S3 -->|empty num| J
    S3 -->|has num| CS["Compose missing side(s)<br/>join single units with times"]
    S2 --> CS
    S4 --> CS
    CS --> J
    J --> N["Insert number at {0}"]

    classDef neutral fill:#f1f3f4,stroke:#5f6368,color:#202124
    classDef prebuilt fill:#e6f4ea,stroke:#188038,color:#0d3b1e
    classDef partial fill:#e8f0fe,stroke:#1967d2,color:#0d2b5c
    classDef composed fill:#fef7e0,stroke:#b06000,color:#4a2800

    class A,B,C,J,N neutral
    class P prebuilt
    class S1,S2,S3 partial
    class S4,CS composed
```

- 🟢 **Pre-built:** <code style="color:#188038;background:#e6f4ea">kilometer-per-hour</code> uses its own entry (`3 kilometers per hour`).
- 🔵 **Semi-prebuilt:** <code style="color:#188038;background:#e6f4ea">square-foot</code>-per-<code style="color:#188038;background:#e6f4ea">hour</code> uses `hour`'s `perUnitPattern` (`3 sq ft/h`, `short`), while <code style="color:#188038;background:#e6f4ea">newton</code>-per-<code style="color:#188038;background:#e6f4ea">millimeter</code> uses `per` (`3 newtons per millimeter`).
- 🔵 **Per-prebuilt:** <code style="color:#b06000;background:#fef7e0">kilogram-meter</code>-per-<code style="color:#188038;background:#e6f4ea">second</code> composes the numerator, then attaches `second` (`3 kilogram-meters per second`). With no numerator, per-<code style="color:#188038;background:#e6f4ea">second</code> gives `3 per second`.
- 🔵 **Prebuilt-per-composed:** <code style="color:#188038;background:#e6f4ea">foot</code>-per-<code style="color:#b06000;background:#fef7e0">square-second</code> composes the denominator, then attaches it (`3 feet per square second`). A constant counts as composed: <code style="color:#188038;background:#e6f4ea">gallon</code>-per-<code style="color:#b06000;background:#fef7e0">100-mile</code> gives `3 gallons per 100 miles`.
- 🟠 **Fully composed:** <code style="color:#b06000;background:#fef7e0">kilogram-meter</code>-per-<code style="color:#b06000;background:#fef7e0">square-second</code> composes both sides, then joins them (`3 kilogram-meters per square second`). Without `-per-`, <code style="color:#b06000;background:#fef7e0">kilogram-meter</code> gives `3 kilogram-meters`.

Inside each composed side, every single unit stops at its largest pre-built part (the `cubic-millimeter` step is noted in the spec gaps below):

```mermaid
flowchart LR
    U["Single unit"] --> U1{"Pre-built?"}
    U1 -->|Yes| G["Own entry<br/>kilogram, square-foot"]
    U1 -->|No| U2{"Without power<br/>pre-built?"}
    U2 -->|Yes| B["Pre-built + power<br/>square-second, cubic-millimeter"]
    U2 -->|No| O["Simple + prefix (+ power)<br/>kilonewton, square-hectometer"]

    classDef neutral fill:#f1f3f4,stroke:#5f6368,color:#202124
    classDef prebuilt fill:#e6f4ea,stroke:#188038,color:#0d3b1e
    classDef partial fill:#e8f0fe,stroke:#1967d2,color:#0d2b5c
    classDef composed fill:#fef7e0,stroke:#b06000,color:#4a2800

    class U,U1,U2 neutral
    class G prebuilt
    class B partial
    class O composed
```

<details>
<summary>Examples by case (English, long unless noted)</summary>

| Case | Input | Patterns applied | Output |
| :--- | :--- | :--- | :--- |
| Whole unit pre-built | `3 mile-per-hour` (`short`) | Own entry `{0} mph` (no composition) | `3 mph` |
| SI prefix | `3 kilonewton` | `kilo{0}` + `newtons` | `3 kilonewtons` |
| Binary prefix | `3 kibibyte` | `kibi{0}` + `bytes` | `3 kibibytes` |
| Power | `3 square-second` | `square {0}` + `seconds` | `3 square seconds` |
| Prefix and power | `3 square-hectometer` | `hecto{0}`, then `square {0}`, on `meters` | `3 square hectometers` |
| Product (`times`) | `3 kilogram-meter` | `{0}-{1}`: `kilogram` (`one`), `meters` (`other`) | `3 kilogram-meters` |
| `per` with `perUnitPattern` | `3 square-foot-per-hour` (`short`) | Pre-built `sq ft` + `{0}/h` (not `ft²/hr`) | `3 sq ft/h` |
| `per` without `perUnitPattern` | `3 newton-per-millimeter` | `{0} per {1}` with `millimeter` (`one`) | `3 newtons per millimeter` |
| `per` with constant | `3 gallon-per-100-mile` | `100` makes `mile` plural; uses `per` | `3 gallons per 100 miles` |
| Empty numerator | `3 per-second` | No numerator; `second`'s `{0} per second` | `3 per second` |
| Product, power, and `per` | `3 kilogram-meter-per-square-second` | `times` on numerator; singular `power2` on denominator | `3 kilogram-meters per square second` |

</details>

<details>
<summary>Locale-specific rule examples (long)</summary>

In CLDR 49, `grammaticalDerivations` defines rules for `root`, `de` (accusative case on the denominator of `per`), and `fr` (plural and gender).

| Rule | Locale and input | Why | Output |
| :--- | :--- | :--- | :--- |
| Lowercase on no-space pattern | `de`, `3 square-second` | `Quadrat{0}` has no space, so `Sekunden` lowercases | `3 Quadratsekunden` |
| Product plural | `fr`, `3 kilogram-meter` | `fr` keeps both `times` parts plural | `3 kilogrammes-mètres` |
| Power gender and plural | `fr`, `1` and `3 square-second` | `seconde` is feminine (`carrée` / `carrées`) | `1 seconde carrée`, `3 secondes carrées` |
| Reversed `per` order | `ko`, `3 square-foot-per-hour` | `hour` `perUnitPattern` is `시간당 {0}` (`per` is `{1}당 {0}`) | `시간당 3제곱피트` |

</details>

<details>
<summary>CLDR spec gaps to keep in mind for the design</summary>

- **Powers above 3:** The UTS #35 grammar allows `pow2` through `pow15`, but CLDR 49 only ships `power2` and `power3` patterns.
- **Placeholder position:** The UTS #35 pseudocode removes `{0}` from the first unit and puts it back at the start or end of the final string. It fails when `{0}` is in the middle (such as Swahili `futi {0} za mraba`, where keeping `{0}` inside the numerator with `{0} kwa saa` yields `futi 3 za mraba kwa saa`), and does not specify patterns with no `{0}` (such as Arabic `second` `one`: `ثانية`, `two`: `ثانيتان`).
- **Pre-built sub-segments:** The prose says to reuse a pre-built entry for any segment (showing `square-kilometer`), but the numbered pseudocode always expands down to the simple unit. It also does not explicitly state whether to stop at a pre-built prefixed unit under a power (such as `millimeter` inside `cubic-millimeter`).
- **Pseudocode vs. `grammaticalFeatures.xml`:** In `patternTimes`, the pseudocode applies `times0` to every unit in a product (including the last) and applies `power0` to the unit instead of the power pattern, contradicting the comments in `grammaticalFeatures.xml`.

</details>
    
### Composed Units API

The API is categorized, the same as for pre-built and smart units. The formatter (`CoreUnitFormatter<C>`, a working name) takes one unit type, `CoreUnit<C>`, and has one constructor per width.

```rust=
// A pre-built unit is one type of core unit.
let unit = CoreUnit::Prebuilt(Speed::MILE_PER_HOUR);
let formatter = CoreUnitFormatter::<Speed>::try_new_short(prefs, unit)?;
formatter.format_fixed_decimal(&value); // "3 mph"

// A unit from its ID. The parser picks the type: here, semi-prebuilt.
let unit = CoreUnit::<Speed>::try_from_str("foot-per-minute")?;
let formatter = CoreUnitFormatter::<Speed>::try_new_short(prefs, unit)?;
formatter.format_fixed_decimal(&value); // "3 ft/min"
```

### Core unit

`CoreUnit<C>` is an enum that can represent any unit of the category `C`, pre-built or composed. The name comes from UTS #35's "core unit ID", not from the `Core` tier. It holds one of five types, by what is pre-built in the unit:

```rust=
pub enum CoreUnit<C: MeasureUnitCategory> {
    Prebuilt(PrebuiltUnit<C>),
    SemiPrebuilt(SemiPrebuiltUnit),
    PerPrebuilt(PerPrebuiltUnit),
    PrebuiltPerComposed(PrebuiltPerComposedUnit),
    FullyComposed(FullyComposedUnit),
}
```

| Type | What is pre-built | Example | What it stores |
| :--- | :--- | :--- | :--- |
| `PrebuiltUnit<C>` | The whole unit | `kilometer-per-hour` | The unit ID |
| `SemiPrebuiltUnit` | Both sides of `-per-` | `square-foot-per-hour` | Two unit IDs |
| `PerPrebuiltUnit` | Only the denominator | `kilogram-meter-per-second` | Single units, and a unit ID |
| `PrebuiltPerComposedUnit` | Only the numerator | `gallon-per-100-mile` | A unit ID, single units, and the constant |
| `FullyComposedUnit` | Neither side | `kilogram-meter-per-square-second` | Single units, and the constant |

- A unit ID is the `u16` ID of a pre-built unit. A side's ID has no category, because the two sides can be in different categories: `square-foot` is an area, and `hour` is a duration.
- The single units are today's list (`SingleUnitVec`): each has a power, a prefix, and a unit ID.
- A side can be empty: `per-second` is per-prebuilt, and `kilogram-meter` is fully composed.

The type tells the formatter which path of the diagram above to follow.

### Parsing a core unit

`CoreUnit::<C>::try_from_str` picks the type once. The type depends only on the unit and the list of pre-built units, not on the locale.

1. Parse the unit ID into single units and a constant, as today's `MeasureUnit` parser does, and normalize it.
2. If the whole unit is pre-built, return `Prebuilt`.
3. If not, split at `-per-` and check each side. A pre-built side keeps only its unit ID, and a composed side keeps its single units. A denominator with a constant is always composed.

> **Committee discussion**
> - **Decision:** TBD
> - **Notes:**




<style>
/* Heading colors by depth, for HackMD. GitHub shows this block as text. */
.markdown-body h1 { color: #000000; }
.markdown-body h2 { color: #333333; }
.markdown-body h3 { color: #1967d2; }
.markdown-body h4 { color: #188038; }
.markdown-body h5 { color: #b06000; }
</style>
