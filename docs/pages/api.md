# API reference

Use the `negotiate` namespace with Blood 0.0.27. The [guide](guide.md) shows how to combine these calls. Use a one-call selector for a single list of offers. To evaluate multiple lists or separate parsing failures from offer failures, keep the returned `Preferences`.

## Limits

Each input list has a 16,384-byte budget. Pass at most 64 field lines, 128 ranges and 128 offers. Each media range accepts 32 parameters besides the quality weight. Qualities use integer thousandths.

## Input rules

Pass one complete field value per string. The parser ignores empty comma-separated elements and recognizes quoted commas inside media parameters. A missing field (`[]`) accepts all offers. A present but empty field (`[""]`) accepts only `identity` for encoding and has no matches for media or language.

A weight defaults to 1000. Write `q` as 0 or 1 with up to three fractional digits. For example, `q=0.125` scores 125. The parser rejects `.5`, `1.01`, quoted weights, and repeated weights. See [RFC 9110 section 12.4.2](https://www.rfc-editor.org/rfc/rfc9110#section-12.4.2).

Pass one concrete candidate per offer. Omit weights, wildcards, surrounding whitespace, and extra list entries. Media parameters are allowed. Selection validates the entire list even if the first candidate is a perfect match.

## Functions and methods

### Preferences.choose

Validate every offer. Choose highest quality, then highest specificity, then earliest server position. `.None` means no acceptable representation, including when the offer list is empty.

```text
pub fn Preferences.choose(prefs: Preferences, offers: [str]) -> Option<Choice> fails { Error }
```

### Preferences.quality

Return 0 for a rejected or unmatched offer and 1 through 1000 otherwise. Implicit identity receives the lowest positive score as a fallback.

```text
pub fn Preferences.quality(prefs: Preferences, offer: str) -> u64 fails { Error }
```

### accept

Parse `Accept`. The supported wildcards are `*/*` and `type/*`. Suffix patterns such as `application/*+json` fail. Parameter names and charset values ignore ASCII case. Other parameter values must match exactly.

```text
pub fn accept(values: [str]) -> Preferences fails { Error }
```

### accept_encoding

Parse `Accept-Encoding`. For a present field, implicit `identity` scores 1 unless `*;q=0` excludes it. An explicit `identity` rule overrides the wildcard. The selector treats `x-gzip` and `x-compress` as aliases for `gzip` and `compress`.

```text
pub fn accept_encoding(values: [str]) -> Preferences fails { Error }
```

### accept_language

Parse `Accept-Language`. A basic range is `*` or a sequence of hyphen-separated subtags. Each subtag contains 1 to 8 ASCII letters or digits. The first accepts letters only. The library checks syntax without consulting a language registry.

```text
pub fn accept_language(values: [str]) -> Preferences fails { Error }
```

### encoding

Select a content coding using Accept-Encoding. Include "identity" in offers if the server can return the representation without compression.

```text
pub fn encoding(values: [str], offers: [str]) -> Option<Choice> fails { Error }
```

### language

Select a language tag using Accept-Language and basic prefix filtering.

```text
pub fn language(values: [str], offers: [str]) -> Option<Choice> fails { Error }
```

### media

Select one concrete media type from the server's offers using Accept.

```text
pub fn media(values: [str], offers: [str]) -> Option<Choice> fails { Error }
```

## Types and errors

### Choice

The selected offer, using its original spelling, zero-based index in the server's list, and effective quality in thousandths.

```text
pub struct Choice {
    pub value: str
    pub index: u64
    pub quality: u64
}
```

### Error

Parsing and selection failures omit the caller's field values.

```text
pub enum Error {
    TooLong
    TooManyLines
    TooManyRanges
    TooManyOffers
    TooManyParameters
    InvalidControl
    InvalidMedia
    InvalidLanguage
    InvalidEncoding
    InvalidQuality
    DuplicateParameter
    InvalidOffer
}
```

| Error                                                | What to check                                                                   |
| ---------------------------------------------------- | ------------------------------------------------------------------------------- |
| `TooLong`                                            | Check the byte budget for field values and offers separately.                   |
| `TooManyLines`, `TooManyRanges`                      | Count all lines and all nonempty ranges across them.                            |
| `TooManyOffers`, `TooManyParameters`                 | Reduce the candidate list or parameters per media item.                         |
| `InvalidControl`                                     | Remove ASCII controls other than horizontal tab, including line breaks and DEL. |
| `InvalidMedia`, `InvalidLanguage`, `InvalidEncoding` | Check syntax and supported wildcard forms for the selected field.               |
| `InvalidQuality`                                     | Check the weight and use only `q` as a parameter on languages and codings.      |
| `DuplicateParameter`                                 | Specify a media parameter once per range. Names ignore ASCII case.              |
| `InvalidOffer`                                       | Check each server offer, including candidates you expect to lose.               |

### Preferences

Parsed preferences own their data. Reuse them for multiple choices.

```text
pub struct Preferences  // opaque
```

## Constants

### MAX_BYTES

Aggregate byte budget for the field values or, separately, the offers.

```text
pub const MAX_BYTES: u64 = 16384
```

### MAX_LINES

```text
pub const MAX_LINES: u64 = 64
```

### MAX_OFFERS

```text
pub const MAX_OFFERS: u64 = 128
```

### MAX_PARAMETERS

Maximum number of media parameters per range or offer, excluding q.

```text
pub const MAX_PARAMETERS: u64 = 32
```

### MAX_RANGES

```text
pub const MAX_RANGES: u64 = 128
```
