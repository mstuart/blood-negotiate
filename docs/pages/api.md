# API reference

Use the `negotiate` namespace with Blood 0.0.27. The [guide](guide.md) shows how to combine these calls. The signatures below show public members only.

## Limits

Each input list has a 16,384-byte budget. Pass at most 64 field lines, 128 ranges and 128 offers. Each media range accepts 32 parameters besides the quality weight. Qualities use integer thousandths.

## Functions and methods

### Preferences.choose

Validate every offer. Choose highest quality, then highest specificity, then earliest server position. None means no acceptable representation.

```text
pub fn Preferences.choose(prefs: Preferences, offers: [str]) -> Option<Choice> fails { Error }
```

### Preferences.quality

Return 0 for a rejected or unmatched offer and 1 through 1000 otherwise. Implicit identity receives the lowest positive score as a fallback.

```text
pub fn Preferences.quality(prefs: Preferences, offer: str) -> u64 fails { Error }
```

### accept

Parse Accept values. Pass an empty slice when the header is absent.

```text
pub fn accept(values: [str]) -> Preferences fails { Error }
```

### accept_encoding

Parse Accept-Encoding, preserving the distinction between absent and empty.

```text
pub fn accept_encoding(values: [str]) -> Preferences fails { Error }
```

### accept_language

Parse Accept-Language using RFC 4647 basic language ranges.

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
