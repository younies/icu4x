# Units in ICU4X: Design Overview

| | |
| :--- | :--- |
| **Author** | Younies Mahmoud ([@younies](https://github.com/younies)) |
| **Status** | Draft |
| **Epic** | [#8157](https://github.com/unicode-org/icu4x/issues/8157) (Units Formatter Graduation) |
| **Detailed design** | [HackMD](https://hackmd.io/4OB0gqeXRdGSTEb-E-WaCw), with the smaller details and discussions (also as [units.md](https://github.com/younies/icu4x/blob/design-doc-units-outline/documents/design/number/units.md)) |
| **Updated** | 2026-12-30 |

## Summary

**Goal:** ICU4X formats units for many kinds of apps and for ECMAScript, and each app ships only the data it needs.

An app chooses two things:

1. **The category** it uses. An app that shows only distances ships only the length data, not mass or volume.
2. **The tier,** which is how many units of that category it needs. An app starts small, and moves up one step when it needs more:

| Tier | The app gets | Example for an app in the US |
| :--- | :--- | :--- |
| **Tiny** | The units that its region uses, and a few basic ones | `mile`, `foot` |
| **Light** | Also the units that other regions use | `kilometer` |
| **Heavy** | Every unit in CLDR (Unicode's locale data) | `furlong` |

## Scope

We want ICU4X to support the following features when dealing with units:

### 1. Formatting units

The caller can format any value in any given unit, for any locale, in a long, short, or narrow width.

| Input | Locale | Long | Short |
| :--- | :--- | :--- | :--- |
| 5 `kilometer` | `en-US` | 5 kilometers | 5 km |
| 5 `kilometer` | `fr` | 5 kilomètres | 5 km |

This includes any arbitrary unit, even one that has no entry in CLDR or no known category there, such as `square-foot-per-hour` or `bit-per-second`.

### 2. Smart units: the unit that the locale uses

The caller gives a value, its unit, and a usage, which says what is measured. ICU4X picks the unit that the locale prefers for this usage, converts the value, and formats it.

| Input | Usage | Locale | Output (long) |
| :--- | :--- | :--- | :--- |
| 1.88 `meter` | `person-height` | `en-US` | 6 feet, 2 inches |
| 1.88 `meter` | `person-height` | `de-CH` | 188 Zentimeter |

The output can be a mixed unit, such as feet and inches.

We may also expose mixed unit formatting on its own. The caller chooses the output units, without a usage. For example, 1.88 `meter` as `meter-and-centimeter` in `en-US` is "1 meter, 88 centimeters".

> **Note:** Mixed unit formatting can be part of formatting units (1) or of smart units (2). This is still open.

### 3. Grammatical features

In many languages, a unit changes with the sentence around it. ICU4X supports two features for this:

- **Gender:** the caller gets the gender of a unit, to make the words around it agree. In German, `day` is masculine and `hour` is feminine: "**der** Tag", but "**die** Stunde".
- **Case:** the caller asks for a grammatical case, and gets the unit in this case.

| Input | Locale | Case | Output (long) |
| :--- | :--- | :--- | :--- |
| 3 `day` | `de` | Nominative | 3 Tage |
| 3 `day` | `de` | Dative, as in "in 3 Tagen" | 3 Tagen |

### 4. What ECMAScript needs

ICU4X supports everything that ECMAScript's `Intl.NumberFormat` ([ECMA-402](https://tc39.es/ecma402/#numberformat-objects)) needs to format units, including its number options, such as digits, notation, and sign. For example, ECMAScript has `percent` as a unit:

```js
new Intl.NumberFormat("en", { style: "unit", unit: "percent", unitDisplay: "long" }).format(50); // "50 percent"
```

## Plan

We propose to follow what ECMAScript needs: first what is in the standard today, then what the TC39 proposals add. TC39 is the committee that develops ECMAScript.

| Step | What we ship | In ECMAScript | What we have today (experimental) |
| :--- | :--- | :--- | :--- |
| **1. Formatting units** | Pre-built units, units with `-per-`, compact notation, and display names | In the standard: 45 units, and any two of them joined by `-per-` | 5 of the 9 categories that these units need |
| **2. Smart units** | The unit that the locale uses, and mixed units | In three proposals | Unit conversion |
| **3. Grammatical features** | Gender and case | Not in the standard | Not started |

A **pre-built** unit has its own entry in CLDR for the locale. A simple unit, such as `meter`, is pre-built in every locale. A non-simple unit, such as `mile-per-hour`, can be pre-built in some locales and not in others (see [Terminology](#terminology)).

**Step 1** needs two things that we don't have yet:

- **Four more categories:** angle, concentration (for `percent`), digital, and temperature.
- **Names of non-pre-built units:** only 5 of the 1,980 possible `-per-` pairs have an entry in CLDR, such as `mile-per-hour`, and not in every locale. We build the names of the others.

**Step 2** follows three TC39 proposals:

- [Smart Unit Preferences](https://github.com/tc39/proposal-smart-unit-preferences) (Stage 1, championed by the author of this design) adds a `usage` option to `Intl.NumberFormat`. This is what our smart units formatter does: it picks the unit for the locale, converts the value, and formats it.
- [Amount](https://tc39.es/proposal-amount/) (Stage 2) can also pick the unit from a usage and a locale. But it returns the converted value and its unit, with no formatting. **Open:** do we also expose this step on its own? In this design, only the smart units formatter picks the unit, and it always formats.
- [Intl Sequence Units](https://tc39.es/proposal-intl-sequence-units/) (Stage 2) formats mixed units (see [the mixed unit formatter](#proposal-for-discussion-a-mixed-unit-formatter)).

# API

This is how the parts of the API fit together. Every type has a category, `C`, and it is the same `C` along the arrows: a `MeasureUnit<Length>` goes only into a `MeasureUnitFormatter<Length>`. The dashed box is a proposal that is still open.

```mermaid
flowchart TB
    NAME["<b>A constant</b><br/>Length::MILE"] --> UNIT
    STR["<b>From a string</b><br/>MeasureUnit::&lt;Length&gt;<br/>::try_from_str(#quot;mile#quot;)"] --> UNIT
    UNIT["<b>MeasureUnit&lt;C&gt;</b><br/>A unit and its category C:<br/>Length, Speed, ... or Any"]

    subgraph FMT["<b>MeasureUnitFormatter&lt;C&gt;</b>: formats a value in a given unit"]
        direction TB
        NORMAL["<b>Normal</b><br/>5 miles"]
        COMP["<b>Compact</b><br/>1.2M miles"]
        CASE["<b>With a case</b><br/>German: 3 Tagen"]
        BOTH["<b>Compact with a case</b><br/>German: 1,2 Millionen<br/>Kilometern"]
        NORMAL ~~~ CASE
        COMP ~~~ BOTH
    end

    UNIT --> FMT
    UNIT --> DISP["<b>UnitDisplayName&lt;C&gt;</b><br/>The name, with no number.<br/>English: miles"]
    UNIT --> GEN["<b>UnitGrammaticalGender&lt;C&gt;</b><br/>The gender of a unit.<br/>German: Tag is masculine"]

    FMT -->|is used by| SMART["<b>SmartMeasureUnitFormatter&lt;C&gt;</b><br/>Picks the unit for the locale.<br/>US: 1.88 m → 6 feet, 2 inches"]
    FMT -.->|is used by| MIXED["<b>MixedUnitFormatter&lt;C&gt;</b><br/>Proposal, to discuss:<br/>1 meter, 88 centimeters"]

    classDef input fill:#f1f3f4,stroke:#5f6368,color:#202124
    classDef core fill:#1967d2,stroke:#0d2b5c,color:#ffffff
    classDef api fill:#e8f0fe,stroke:#1967d2,color:#0d2b5c
    classDef idea fill:#ffffff,stroke:#5f6368,color:#202124,stroke-dasharray:5 5
    classDef variant fill:#ffffff,stroke:#1967d2,color:#0d2b5c
    class NAME,STR input
    class UNIT core
    class SMART,DISP,GEN api
    class NORMAL,COMP,CASE,BOTH variant
    class MIXED idea
    style FMT fill:#e8f0fe,stroke:#1967d2,color:#0d2b5c
```

## Measurement unit

Every API takes a unit as a `MeasureUnit<C>`, where `C` is the category of the unit. So the compiler knows the category, and it can reject a unit of the wrong one.

A category is a type that implements the `MeasureUnitCategory` trait. There is one for each category in CLDR, and one more, `Any`, that accepts every unit:

```rust
pub trait MeasureUnitCategory { /* ... */ }

pub struct Length;
pub struct Area;
// ... one for each CLDR category.

/// Every unit, also one with no known category.
pub struct Any;

pub struct MeasureUnit<C: MeasureUnitCategory> { /* private */ }
```

There are two ways to get a unit:

```rust
// 1. A constant, for the pre-built units of each category. This cannot fail.
impl Length {
    pub const METER: MeasureUnit<Self> = /* ... */;
    // ...
}
impl Area {
    pub const SQUARE_METER: MeasureUnit<Self> = /* ... */;
    // ...
}

// 2. From a CLDR unit ID, for any unit of the category.
impl<C: MeasureUnitCategory> MeasureUnit<C> {
    pub fn try_from_str(id: &str) -> Result<Self, MeasureUnitError>;
}
```

`try_from_str` returns an error if the unit is not in the category. With `Any`, it accepts every valid unit, even one whose category does not exist:

| Category | `try_from_str` with | Result |
| :--- | :--- | :--- |
| `Length` | `"meter"` | `MeasureUnit<Length>` |
| `Length` | `"square-meter"` | Error: it is an area, not a length |
| `Area` | `"square-meter"` | `MeasureUnit<Area>` |
| `Speed` | `"foot-per-minute"` | `MeasureUnit<Speed>`, although it is not pre-built |
| `Any` | `"square-meter"` | `MeasureUnit<Any>` |
| `Any` | `"square-foot-per-hour"` | `MeasureUnit<Any>`, although it has no known category |
| `Any` | `"hello"` | Error: it is not a valid unit ID |

`try_from_str` checks the category itself. For a unit with no CLDR entry, such as `foot-per-minute`, it uses the base units: `meter-per-second` is a speed. The details are internal, and they are not part of this design.

### When CLDR renames a unit

What we do depends on when CLDR deprecated the old name:

- **Before the first release of units in ICU4X:** we don't support the old name, because no ICU4X user has it.
- **After the first release:** we track the change. The new name becomes the main one, and the old name stays as deprecated and gives the new unit.

For example, if CLDR had replaced `metric-ton` with `tonne` after our first release:

```rust
impl Mass {
    pub const TONNE: MeasureUnit<Self> = /* ... */;

    #[deprecated(note = "CLDR replaced `metric-ton` with `tonne`")]
    pub const METRIC_TON: MeasureUnit<Self> = Self::TONNE;
}
```

So the code that uses the old name still compiles, with a warning. `try_from_str("metric-ton")` still works too, and it also gives `tonne`.

- **Open:** whether we also support the old names that ICU4C and ICU4J support, even if CLDR deprecated them before our first release. This would help users who move from ICU to ICU4X. `metric-ton` is one of them.

### Unit aliases

An alias is a pre-built unit that borrows the name of another unit, its target, in the locales where it has no name of its own. CLDR has eight. For example:

| Alias | Target | English, long | Where the name comes from |
| :--- | :--- | :--- | :--- |
| `foodcalorie` | `kilocalorie` | 5 Calories | The alias has its own name in English |
| `year-person`, for the age of a person | `year` | 5 years | The alias has no name in English, so it is the name of `year` |

**Proposal:** an alias is a normal `MeasureUnit<C>`, with its own ID and its own constant, such as `Duration::YEAR_PERSON`. The caller does not need to know that it is an alias.

Datagen finds the name: if the locale has no name for the alias, datagen writes the name of the target. So the formatter always finds an entry, and it does one lookup, as for any other unit. A marker stores the same name only once, so this costs very little.

We also considered keeping both units inside the `MeasureUnit`, and looking up the target at runtime if the alias has no entry. But then every unit is bigger, and every formatter needs a second lookup, only for eight units.

An alias is not a renamed unit: `metric-ton` **is** `tonne`, but `year-person` and `year` are two different units.

## Formatting units

The formatter has a category too. `MeasureUnitFormatter<C>` (a working name) takes its unit when it is created, and the unit must be a `MeasureUnit<C>` of the same category. To format a unit with no known category, or one that is known only at runtime, the caller uses the category `Any`.

The width is how long the name is. The tier is how many units the formatter knows: fewer units means less data (see [Tiers](#tiers-tiny-light-and-heavy)).

```rust
pub struct MeasureUnitFormatter<C: MeasureUnitCategory> { /* private */ }

impl<C: MeasureUnitCategory> MeasureUnitFormatter<C> {
    /// One constructor for each width and tier:
    /// try_new_{long,short,narrow}_{tiny,light,heavy}.
    pub fn try_new_short_tiny(
        prefs: MeasureUnitFormatterPreferences,
        unit: MeasureUnit<C>,
    ) -> Result<Self, DataError>;

    pub fn format(&self, value: &Decimal) -> FormattedMeasureUnit<'_>;
}
```

**Example 1: a unit with a known category**

```rust
let formatter = MeasureUnitFormatter::<Length>::try_new_short_tiny(
    locale!("en-US").into(),
    Length::METER,
)?;
formatter.format(&5.into()); // "5 m"
```

**Example 2: a unit of the wrong category does not compile**

```rust
let formatter = MeasureUnitFormatter::<Length>::try_new_short_tiny(
    locale!("en-US").into(),
    Area::SQUARE_METER, // Compile error: expected `MeasureUnit<Length>`
)?;
```

**Example 3: any unit**

```rust
let formatter = MeasureUnitFormatter::<Any>::try_new_long_heavy(
    locale!("en-US").into(),
    MeasureUnit::<Any>::try_from_str("square-foot-per-hour")?,
)?;
formatter.format(&5.into()); // "5 square feet per hour"
```

**The category also decides the data that an app ships:**

| Category | Data that the app ships | Why |
| :--- | :--- | :--- |
| `Length` | Length | A length, such as `meter`, needs only the length data. |
| `Speed` | Speed, length, and duration | `mile-per-hour` is pre-built, so it is in the speed data. `foot-per-minute` is not, so its name is built from `foot`, a length, and `minute`, a duration. |
| `Any` | All the categories | The unit is known only at runtime, so it can be in any category. |

> **To discuss later:** an app that formats only `mile-per-hour` also ships the length and duration data. It needs them to build a name from the parts, in two cases: for a unit that is not pre-built, such as `foot-per-minute`, and for a locale that has no entry for `mile-per-hour`, such as Kurdish.
>
> For the apps that don't need this, we could add constructors that accept only pre-built units, such as `try_new_long_tiny_only_prebuilt`. They would ship only the speed data, and return an error in a locale that has no entry for the unit.

### Compact formatting

Compact formatting writes a big number in a short way, such as "1.2M mi" for 1,200,000 miles.

**This feature comes from ECMAScript, not from CLDR's units.** In ECMAScript, a unit can have `notation: "compact"`. CLDR has compact patterns for numbers ("1.2M") and for currencies, but not for units. So we combine two things that we already have: ICU4X's `CompactDecimalFormatter` formats the number, and the result goes into the normal unit pattern. We need no new data for units.

The compact length is for the number, and the unit width is for the unit. ECMAScript has both (`compactDisplay` and `unitDisplay`), and the caller can combine them:

| 1,200,000 `mile` in English | Unit: long | Unit: short |
| :--- | :--- | :--- |
| **Compact short** | 1.2M miles | 1.2M mi |
| **Compact long** | 1.2 million miles | 1.2 million mi |

There are two options for the API.

**Option 1 (preferred): separate constructors.** Each constructor has two more versions, which load the compact decimal formatter. The compact part is always at the end of the name, so it is not confused with the width of the unit:

- `_compact`: compact short, which is the default.
- `_compact_long`: compact long.

```rust
impl<C: MeasureUnitCategory> MeasureUnitFormatter<C> {
    /// One for each width and tier:
    /// try_new_{long,short,narrow}_{tiny,light,heavy}_compact.
    pub fn try_new_long_tiny_compact(
        prefs: MeasureUnitFormatterPreferences,
        unit: MeasureUnit<C>,
    ) -> Result<MeasureUnitFormatter<C, CompactDecimalFormatter>, DataError>;

    /// One for each width and tier:
    /// try_new_{long,short,narrow}_{tiny,light,heavy}_compact_long.
    pub fn try_new_long_tiny_compact_long(
        prefs: MeasureUnitFormatterPreferences,
        unit: MeasureUnit<C>,
    ) -> Result<MeasureUnitFormatter<C, CompactDecimalFormatter>, DataError>;
}
```

```rust
let formatter = MeasureUnitFormatter::<Length>::try_new_long_tiny_compact(
    locale!("en").into(),
    Length::MILE,
)?;
formatter.format(&1_200_000.into()); // "1.2M miles"
// With `try_new_long_tiny_compact_long`: "1.2 million miles"
```

The long constructors can also have both the compact number and a [grammatical case](#grammatical-case): `_compact_with_case` and `_compact_long_with_case`. For example, `try_new_long_tiny_compact_long_with_case` with the dative gives "1,2 Millionen Kilometern" in German.

**Option 2: an option of the normal constructors.** The caller passes the compact length as an argument. This needs no new constructors, but the compiler cannot see which option the caller uses. So every app ships the compact data, even if it never uses it.

We prefer option 1, because only the apps that use compact formatting ship its data. `CurrencyFormatter` also has separate constructors for it.

### Unit display names

The caller can also get the name of a unit on its own, without a number, for a label or a menu. `UnitDisplayName<C>` takes the same input as the formatter, a locale and a `MeasureUnit<C>`, and it has the same constructors, one for each width and tier. There is no value, so there is no `format` call: the result is the name.

```rust
pub struct UnitDisplayName<C: MeasureUnitCategory> { /* private */ }

impl<C: MeasureUnitCategory> UnitDisplayName<C> {
    /// One constructor for each width and tier:
    /// try_new_{long,short,narrow}_{tiny,light,heavy}.
    pub fn try_new_long_tiny(
        prefs: UnitDisplayNamePreferences,
        unit: MeasureUnit<C>,
    ) -> Result<Self, DataError>;
}
```

**Example: the name of `meter`**

```rust
let name = UnitDisplayName::<Length>::try_new_long_tiny(
    locale!("fr").into(),
    Length::METER,
)?;
name.to_string(); // "mètres"
```

- **Open:** the name of a non-pre-built unit, such as `foot-per-minute`. CLDR has no display name for it.

## Smart units

`SmartMeasureUnitFormatter<C>` (a working name) takes the locale, the input unit, and a usage when it is created. The locale is part of the preferences (`prefs`), as in every ICU4X formatter. The caller does not choose the output unit: the formatter finds it from the region of the locale, the usage, and the value.

```rust
pub struct SmartMeasureUnitFormatter<C: MeasureUnitCategory> { /* private */ }

impl<C: MeasureUnitCategory> SmartMeasureUnitFormatter<C> {
    /// Also try_new_long and try_new_narrow.
    pub fn try_new_short(
        prefs: MeasureUnitFormatterPreferences,
        input_unit: MeasureUnit<C>,
        usage: &str,
    ) -> Result<Self, DataError>;

    pub fn format(&self, value: &Decimal) -> FormattedSmartMeasureUnit<'_>;
}
```

**Example: the same input in two locales**

```rust
let formatter = SmartMeasureUnitFormatter::<Length>::try_new_long(
    locale!("en-US").into(),
    Length::METER,
    "person-height",
)?;
formatter.format(&"1.88".parse()?); // "6 feet, 2 inches"
// With `de-CH`: "188 Zentimeter"
```

There are no constructors for tiers, because the output is always a unit from the unit preferences.

The formatter of the output unit is a `MeasureUnitFormatter`. So smart units have the same versions of the constructors, at the end of the name:

- `_compact` and `_compact_long`: 2,000,000 `meter` with the usage `road` in `en-US` is "1.2K miles".
- `_with_case`, for the long width: "188 Zentimetern", for the dative in German.
- Both, for the long width: `_compact_with_case` and `_compact_long_with_case`.

- **Open:** what compact does when the output is a mixed unit, such as feet and inches.
- **Open:** whether `Any` works here. A unit with no known category has no unit preferences, so there is no output unit to choose.

### Proposal for discussion: a mixed unit formatter

This part is optional: do we need it or not? It would let the caller choose a mixed unit, such as `meter-and-centimeter`, without a usage.

A `MixedUnit<C>` is a list of units of the same category, from the biggest to the smallest:

```rust
pub struct MixedUnit<C: MeasureUnitCategory> { /* private */ }

impl<C: MeasureUnitCategory> MixedUnit<C> {
    pub fn try_new(units: &[MeasureUnit<C>]) -> Result<Self, MixedUnitError>;
}

let meter_and_centimeter = MixedUnit::<Length>::try_new(&[
    Length::METER,
    Length::CENTIMETER,
])?;
```

There are two ways to use it:

**Option A: the caller gives one value for each unit.** The formatter only formats the values, and it converts nothing. The number of values must be the same as the number of units, or `format` returns an error.

```rust
let formatter = MixedUnitFormatter::<Length>::try_new_long(
    locale!("en-US").into(),
    meter_and_centimeter,
)?;
formatter.format(&[1.into(), 88.into()])?; // "1 meter, 88 centimeters"
formatter.format(&[1.into()])?;            // Error: two units, but one value
```

**Option B: the caller gives an input unit and an output unit.** The output unit can be a mixed unit. The caller gives one value in the input unit, and the formatter converts it and formats it.

```rust
let formatter = ConvertingUnitFormatter::<Length>::try_new_long(
    locale!("en-US").into(),
    Length::METER, // Input unit
    meter_and_centimeter,           // Output unit
)?;
formatter.format(&"1.88".parse()?); // "1 meter, 88 centimeters"
```

| | Option A | Option B |
| :--- | :--- | :--- |
| **Input** | One value for each unit | One value |
| **Conversion data** | Not needed | Needed |
| **Who splits the value** | The caller | ICU4X |

**ECMAScript may need option A.** The TC39 draft [Intl Sequence Units](https://tc39.es/proposal-intl-sequence-units/) (Stage 2) formats units such as `foot-and-inch`. As in option A, the caller gives one number for each unit, a wrong number of values is an error, and nothing is converted.

**To discuss:** do we need option A, option B, both, or neither?

## Grammatical features

There are two features, and they work in different ways. The case changes the output, so the caller gives it to the formatter. The gender describes the unit, so it has its own type.

### Grammatical case

The default case is nominative. For another case, each long constructor has a second version that ends in `_with_case`:

```rust
#[non_exhaustive]
pub enum GrammaticalCase {
    Nominative,
    Accusative,
    Dative,
    Genitive,
    // ... the other cases in CLDR.
}

impl<C: MeasureUnitCategory> MeasureUnitFormatter<C> {
    /// One constructor for each tier: try_new_long_{tiny,light,heavy}_with_case.
    pub fn try_new_long_tiny_with_case(
        prefs: MeasureUnitFormatterPreferences,
        unit: MeasureUnit<C>,
        case: GrammaticalCase,
    ) -> Result<Self, DataError>;
}
```

**Example: German, for a sentence such as "in 3 Tagen"**

```rust
let formatter = MeasureUnitFormatter::<Duration>::try_new_long_tiny_with_case(
    locale!("de").into(),
    Duration::DAY,
    GrammaticalCase::Dative,
)?;
formatter.format(&3.into()); // "3 Tagen"
// With `try_new_long_tiny`: "3 Tage"
```

- **Why separate constructors:** the data of the cases is large, and most apps need only the nominative. With an option, every app that uses the long width would ship all the cases. With separate constructors, only the apps that call them do.
- **Only the long width:** CLDR has no cases for the short and narrow widths, so they have no `_with_case` constructors.
- **Every formatter:** the smart units formatter has `try_new_long_with_case` too, which gives "188 Zentimetern" instead of "188 Zentimeter" for the dative. A mixed unit formatter would work in the same way.

### Grammatical gender

The gender depends only on the unit and the locale, not on the value. So it has its own type, `UnitGrammaticalGender<C>`, which works like `UnitDisplayName<C>`: it takes a locale and a unit, and gives the gender. It has no width, because the gender is the same in all of them.

```rust
#[non_exhaustive]
pub enum GrammaticalGender {
    Masculine,
    Feminine,
    Neuter,
    // ... the other genders in CLDR.
}

pub struct UnitGrammaticalGender<C: MeasureUnitCategory> { /* private */ }

impl<C: MeasureUnitCategory> UnitGrammaticalGender<C> {
    /// One constructor for each tier: try_new_{tiny,light,heavy}.
    pub fn try_new_tiny(
        prefs: UnitGrammaticalGenderPreferences,
        unit: MeasureUnit<C>,
    ) -> Result<Self, DataError>;

    /// `None` if the language has no gender for units, such as English.
    pub fn gender(&self) -> Option<GrammaticalGender>;
}
```

**Example: German**

```rust
let gender = UnitGrammaticalGender::<Duration>::try_new_tiny(
    locale!("de").into(),
    Duration::HOUR,
)?;
gender.gender(); // Some(Feminine), as in "die Stunde"
```

- **Open:** the name. CLDR calls it "gender", and ICU calls it "noun class". We use "grammatical gender" for now.
- **Open:** smart units. The caller needs the gender of the output unit, but only the formatter knows this unit. So the formatted result must also give its output unit.

## ECMAScript needs

Most of what ECMAScript needs is about the number, not the unit. So we follow one rule: **an option for the number belongs to the decimal formatter, and the units formatter reuses it.** We don't design these options again for units.

| ECMAScript needs | In the decimal formatter today? | What we do |
| :--- | :--- | :--- |
| Digits, rounding, and sign | Yes, set on the `Decimal` value | Nothing: `format` already takes a `Decimal` |
| Grouping | Yes, an option of `DecimalFormatter` | Pass it on (design 1) |
| Numbering system | Yes, in the preferences | Nothing: the units formatter takes the same preference |
| Compact notation | Yes, `CompactDecimalFormatter` (unstable) | New constructors (design 1) |
| Scientific and engineering notation | **No** | Add it to the decimal formatter (design 2) |
| Ranges, such as "5–10 km" | **No** | Add number ranges to the decimal formatter, and unit ranges to the units formatter (design 2) |
| Formatting to parts | Yes, for the number | Add a part for the unit in the units formatter (design 2) |

### Design 1: what the decimal formatter supports

The units formatter creates the number formatter itself. It can hold any number formatter that implements ICU4X's `AbstractFormatter` trait, as `CurrencyFormatter` does. The default is `DecimalFormatter`:

```rust
pub struct MeasureUnitFormatter<C: MeasureUnitCategory, N: AbstractFormatter = DecimalFormatter> {
    /* private */
}
```

- **Compact notation:** the `_compact` and `_compact_long` constructors use `CompactDecimalFormatter` (see [Compact formatting](#compact-formatting)).
- **Grouping:** the units formatter takes the option and passes it to the decimal formatter. **Open:** how the caller gives it.

### Design 2: what the decimal formatter does not support

- **Scientific and engineering notation:** we add a new number formatter to the decimal component, and it implements `AbstractFormatter`. Then units get new constructors for it, as for compact notation. Currencies can use it too.
- **Ranges:** this needs both. The decimal component formats the two numbers, "5–10". The units formatter gets a new method, `format_range(&start, &end)`, which picks the plural form of the range and writes the unit once: "5–10 km".
- **Parts:** the units formatter marks which part of the output is the unit, next to the number parts that already exist.

These three don't block the first version of the units API. We can add them later without breaking it.

# Data markers

A data marker names one kind of data, which an app can ship or leave out.

We split the markers by how people use units, so an app can ship only a small portion of the data. But splitting too much makes the API hard to use. To balance the two, we mostly split by three things:

- **Width:** long, short, or narrow.
- **Category:** such as length, area, or speed.
- **Tier:** tiny, light, or heavy, based on which units the users need.

## Formatting units

| Data | Example (English, short) | By category | By width | By tier |
| :--- | :--- | :--- | :--- | :--- |
| **Unit patterns** | `{0} m` | Yes | Yes | Yes |
| **Per-unit patterns** | `{0}/h` | Yes | Yes | Yes |
| **Compound patterns** | `{0}²`, `k{0}` | No | Yes | No |
| **Unit display names** | `m` | Yes | Yes | Yes |

All of them are per locale.

### Unit patterns

These markers format the pre-built units. There is one marker for each category, width, and tier: `UnitsNames{Category}{Width}{Tier}V1`. So each category has nine markers. For `length`:

| | Tiny | Light | Heavy |
| :--- | :--- | :--- | :--- |
| **Long** | `UnitsNamesLengthLongTinyV1` | `UnitsNamesLengthLongLightV1` | `UnitsNamesLengthLongHeavyV1` |
| **Short** | `UnitsNamesLengthShortTinyV1` | `UnitsNamesLengthShortLightV1` | `UnitsNamesLengthShortHeavyV1` |
| **Narrow** | `UnitsNamesLengthNarrowTinyV1` | `UnitsNamesLengthNarrowLightV1` | `UnitsNamesLengthNarrowHeavyV1` |

Each entry has one pattern for each plural form. For `meter` in English, long: `{0} meter` and `{0} meters`.

### Tiers: tiny, light, and heavy

Most apps need only a few units, so the units of a category are split by how likely the locale is to use them. The tiers come from CLDR's unit preferences:

| Tier | Units | Example for `en-US` |
| :--- | :--- | :--- |
| **Tiny** | The essential units, and the units that the region of the locale prefers | `meter`, `foot` |
| **Light** | The units that only other regions prefer | `mile-scandinavian` |
| **Heavy** | The units that no region prefers | `furlong` |

A formatter of one tier also finds the units of the smaller tiers: light finds tiny and light, and heavy finds every unit. If the unit is not in the tier, the constructor returns an error.

**The tier of a unit depends on the locale.** So the same code can work in one locale and return an error in another. An app with many locales should use light or heavy, unless it uses only the essential units:

| `mile` with | `en-US` | `fr` |
| :--- | :--- | :--- |
| `try_new_long_tiny` | 5 miles | Error: France does not prefer miles |
| `try_new_long_light` | 5 miles | 5 miles (the French name is the same) |

This is the size of the unit patterns that an app ships today, for five categories (area, duration, length, mass, and volume) and all the locales. Long includes the short data, because a long formatter uses the short pattern when there is no long one:

| Width | Tier | Size | |
| :--- | :--- | ---: | :--- |
| Short | Tiny | 83 KB | ██ |
| Short | Light | 164 KB | ████ |
| Short | Heavy | 304 KB | ████████ |
| Long | Tiny | 272 KB | ███████ |
| Long | Light | 517 KB | █████████████ |
| Long | Heavy | 940 KB | ████████████████████████ |

So an app that needs only the tiny units ships less than a third of the data.

### Per-unit patterns

Some units have their own pattern for the place after "per". For `hour` in English, it is `{0} per hour` (long) and `{0}/h` (short). The pattern belongs to the unit, so it is split in the same way as the unit patterns: one marker for each category, width, and tier, such as `UnitsPerUnitDurationShortTinyV1` (proposed).

### Compound patterns

These patterns build the name of any non-pre-built unit. They don't belong to a unit, so they have no category. There is one entry for each locale and width, in `UnitsEssentialsV1`:

| Pattern | English, long | English, short |
| :--- | :--- | :--- |
| **Per** | `{0} per {1}` | `{0}/{1}` |
| **Times** | `{0}-{1}` | `{0}⋅{1}` |
| **Power**, for each plural form | `square {0}` | `{0}²` |
| **Prefix**, SI or binary | `kilo{0}` | `k{0}` |

The general "per" pattern is for units that have no per-unit pattern of their own.

**Example:** 5 `square-foot-per-hour` in English, long, needs two patterns:

1. The unit pattern of `square-foot`: `{0} square feet` gives "5 square feet".
2. The per-unit pattern of `hour`: `{0} per hour` gives "5 square feet per hour".

### Unit display names

The name of a unit on its own, without a number, such as "meters" for a label or a menu. There is one marker for each category, width, and tier, such as `UnitsDisplaynameLengthShortTinyV1` (proposed).

> **Note:** The display names could become part of the unit patterns, to reduce the data. They have the same widths (long, short, and narrow), and the name is often already inside a pattern: "meters" is in `{0} meters`. Then we store a name only where no pattern has it, such as "hours" for `{0} hr` in English, short.

## Smart units

Smart units use the unit patterns above, from the tiny and light tiers, and two more kinds of data. Neither depends on the language, so they are stored once for all locales:

| Data | What it has | Marker |
| :--- | :--- | :--- |
| **Unit preferences** | The units that each region prefers, for each usage | One for each category, such as `UnitsPreferencesLengthV1` |
| **Conversion data** | The factor and the offset of each unit | One for all the units: `UnitsInfoV1` |

- **Unit preferences** are found by usage and region. For `person-height` in `US`: `foot-and-inch` from 3 feet up, and `inch` below that.
- **Conversion data** is not split by category or by tier, because it is small: today it is about 4.7 KB for all the units and all the locales. If it grows, we have two ways to split it:
    - **By tier, with only two tiers:** the units in the unit preferences, and all the other units. Then an app can convert between any units in the unit preferences, and it does not ship the rest.
    - **By category:** such as length or mass.

**Example:** 1.88 `meter` as `person-height` in `en-US`, long:

1. The unit preferences give `foot-and-inch`.
2. The conversion data gives 6 feet and 2.02 inches, which rounds to 2 inches.
3. The unit patterns of `foot` and `inch` give "6 feet, 2 inches".

## Grammatical features

| Data | Example (German) | By category | By width | By tier |
| :--- | :--- | :--- | :--- | :--- |
| **Case patterns** | `{0} Tagen` | Yes | Long only | Yes |
| **Gender** | `day` is masculine | Yes | No | Yes |

Both are per locale.

### Grammatical case

Many languages have no cases for units, such as English and French, and the others have different ones. So one marker for each case would give many markers with little or no data. We have two better options. In both, the case is part of the marker attributes, which are the lookup key.

| | Option 1: with the nominative | Option 2: apart from the nominative |
| :--- | :--- | :--- |
| **Markers** | The unit patterns markers also have the cases | One more marker for each category and tier, with all the cases except the nominative |
| **An app that uses only the nominative** | Ships all the cases | Ships no cases |
| **An app that uses cases** | Ships all the cases | Ships all the cases |
| **Downside** | Every app that uses the long width pays for the cases | More markers, with no entries for languages such as English |

**We prefer option 2.** The nominative is the default, and it is already in the unit patterns markers. So an app ships the cases only if it calls a `_with_case` constructor. A marker with no entries for a language costs almost nothing.

For example, `UnitsNamesDurationLongTinyCaseV1` (proposed) has the cases of the tiny duration units:

- **Attributes** (the lookup key): the case and the unit, such as `dative/day`. So a formatter loads only the case and the unit that it needs.
- **Entry:** one pattern for each plural form, as in the unit patterns. For `dative/day` in German: `{0} Tag` and `{0} Tagen`.
- **No entry:** if a case is the same as the nominative, or the language does not have it, the marker has no entry, and the formatter uses the nominative.

### Grammatical gender

The gender has its own API, so it has its own markers: one for each category and tier, such as `UnitsGenderDurationTinyV1` (proposed). The attribute is the unit, such as `day`, and the entry is its gender. A language with no genders for units, such as English, has no entries.

### Open: non-pre-built units

The case and the gender of a unit such as `square-foot-per-hour` depend on its parts, and CLDR has rules for this. These units also need compound patterns for each case and gender.

# Code generation

CLDR has 22 categories and more than 200 pre-built units. The unit patterns alone need 198 markers: nine for each category. Writing all of this by hand is slow, and it is easy to make a mistake. It is also hard to notice when CLDR adds a unit, or changes the name of a unit or a category. So we generate the code:

| What we generate | Example |
| :--- | :--- |
| **Categories** | `Length` |
| **Pre-built units** | `Length::METER` |
| **Data markers** | `UnitsNamesLengthShortTinyV1` |
| **Constructors of the formatters**, one for each width, tier, compact length, and case version | `try_new_long_tiny_compact` |
| **The trie of the simple units**, which `try_from_str` uses to parse a unit | `"meter"` gives the ID 85 |

The data in the markers is not part of this: datagen reads it from CLDR, as for every ICU4X component.

## The tracker file

The generator reads one TOML file, which tracks two things that CLDR does not give us:

1. **The unit IDs.** Each simple unit has a number that never changes, and no other unit can reuse it.
2. **The changes.** Which pre-built units we have, and which ones changed their name.

```toml
[length]
meter = { id = 85, kind = "simple" }

[mass]
gram = { id = 59, kind = "simple" }
tonne = { id = 146, kind = "simple" }
metric-ton = { status = "deprecated", replaced_by = "tonne" }

[energy]
foodcalorie = { id = 49, kind = "simple", alias_of = "kilocalorie" }
```

From the `metric-ton` line, the generator writes the deprecated constant `METRIC_TON` (see [When CLDR renames a unit](#when-cldr-renames-a-unit)). If CLDR renames a category, the tracker keeps the ICU4X name, so no type or marker is renamed.

> **Question for the detailed design:** should the pre-built units that are not simple, such as `mile-per-hour`, also have an ID?
>
> - **With an ID:** every pre-built unit works in the same way. But an ID does not say what the unit is made of, and sometimes we need its parts: to build the name in a locale that has no entry for `mile-per-hour`, or to convert it, because today's conversion data has only simple units. In both cases, we need to know `mile` and `hour`.
> - **Without an ID:** the unit is stored as its parts, `mile` and `hour`, each with its own ID.
>
> We will discuss this in the [detailed design](https://hackmd.io/4OB0gqeXRdGSTEb-E-WaCw), not here.

# Terminology

## Kinds of units

These names come from [UTS #35](https://www.unicode.org/reports/tr35/tr35-general.html#Unit_Identifiers), the specification of CLDR. The first four build on each other: every simple unit is also a single unit, and every single unit is also a core unit.

| Term | Meaning | Examples |
| :--- | :--- | :--- |
| **Simple unit** | One unit, with no prefix and no power | `meter`, `pound`, `hour` |
| **Prefixed unit** | A simple unit with a prefix | `kilometer`, `milligram` |
| **Single unit** | A simple or prefixed unit, with or without a power | `square-foot`, `cubic-centimeter` |
| **Core unit** | One or more single units, joined by a product or by `-per-` | `mile-per-hour`, `kilogram-meter` |
| **Mixed unit** | Units of the same kind in a sequence, the biggest first | `foot-and-inch` |

## Pre-built and non-pre-built units

- **Pre-built unit:** a unit that has its own formatting entry in CLDR's data, such as `meter` or `mile-per-hour`. ICU4X formats it directly from this entry.
- **Non-pre-built unit:** a unit that has no formatting entry, such as `square-foot-per-hour`. ICU4X builds its name from the entries of its parts, `square-foot` and `hour`.

These are our terms. UTS #35 says "explicit translation" and "generated translation".

> **Note:** All simple units are pre-built units in all locales. If a locale has no entry of its own, it inherits the entry of CLDR's root locale.
>
> However, a non-simple unit can have its own entry in some locales and not in others. For example, `mile-per-hour` has one in English, but not in Kurdish (`ku`). Then ICU4X builds the name from the entries of its parts, `mile` and `hour`.

> **Known bug in CLDR:** today, CLDR's root locale also has entries for non-simple units, such as "mi/h" for `mile-per-hour`. So Kurdish inherits "mi/h", instead of a name built from its own words. We expect a fix in CLDR: then there is no data in root for these units, and ICU4X builds the name. [CLDR-19944](https://unicode-org.atlassian.net/browse/CLDR-19944) is about the same problem for date ranges, and it is still in design.

## Category and quantity

- **Category:** the group that CLDR puts a unit in, such as `length` or `speed`. UTS #35 calls it the "grouping". In CLDR's data, the ID of every pre-built unit starts with its category: `mile-per-hour` is `speed-mile-per-hour`.
- **Quantity:** what the unit measures, such as `length` or `voltage`. CLDR gives a quantity to a base unit, and a unit takes the quantity of its base unit: `foot` has the base unit `meter`, so its quantity is `length`. Some units have no quantity, such as `bit-per-second`.

Category and quantity are often the same, but a category can hold several quantities:

| Unit | ID in CLDR's data | Category | Quantity |
| :--- | :--- | :--- | :--- |
| `meter` | `length-meter` | `length` | `length` |
| `volt` | `electric-volt` | `electric` | `voltage` |
| `ampere` | `electric-ampere` | `electric` | `electric-current` |

So `volt` and `ampere` are in the same category, but they measure different things, and one cannot be converted to the other.

**Units with the same quantity are linearly convertible.** The conversion is a factor, plus an offset for temperatures such as `celsius` and `fahrenheit`. For example, `foot` and `meter` both have the quantity `length`, and 1 `foot` is 0.3048 `meter`.

> **Note:** Two units in CLDR are special:
>
> - `beaufort`, a wind scale, has the quantity `speed`, but its conversion is not linear.
> - `generic`, a temperature with no scale ("20°"), has the category `temperature`, but no quantity. It can be formatted, but not converted.
