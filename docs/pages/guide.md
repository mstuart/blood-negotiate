# Negotiation guide

Resolve client preferences, quality values, wildcard matches and explicit exclusions.

Run `bash scripts/check-examples.sh` in the library root to try each example in a separate consumer package. Start with the [installation instructions](start.md).

## Choose a selector

Pass all values of one field as a slice of strings, without the header name. List concrete offers in server preference order.

| Request header    | Select an offer            | Parse once for reuse      |
| ----------------- | -------------------------- | ------------------------- |
| `Accept`          | `media(values, offers)`    | `accept(values)`          |
| `Accept-Language` | `language(values, offers)` | `accept_language(values)` |
| `Accept-Encoding` | `encoding(values, offers)` | `accept_encoding(values)` |

Each selector returns `Option<Choice>` and can fail with `Error`. A valid request with no acceptable offer returns `.None`. Decide whether to return HTTP 406 or use a fallback under your application's policy. Malformed input and invalid server offers produce errors. If the response can vary by request header, include each relevant field name in `Vary`.

The quality example reuses parsed preferences. Call `prefs.quality(offer)` for one candidate or `prefs.choose(offers)` to select from a list. A quality of 0 excludes the offer. The highest quality is 1000.

### How the library resolves ties

For each offer, the most specific matching rule determines its quality. Among equally specific rules, the higher quality wins. Across offers, the selector compares quality first, then specificity, then server order.

- Media ranges support `*/*`, `type/*`, and exact media types. Required parameters must match. More matching parameters break ties at the same type specificity. Charset comparisons ignore ASCII case. Other parameter values are case sensitive.
- Language ranges use [RFC 4647 basic filtering](https://www.rfc-editor.org/rfc/rfc4647#section-3.3.1). A range such as `fr` matches `fr-CA`. More matching subtags take precedence. The library checks subtag syntax without consulting a language registry.
- Content codings match by name or `*`. The aliases `x-gzip` and `x-compress` match `gzip` and `compress`.

### Handle missing and empty fields

Use `[]` for an absent header. Every offer receives quality 1000. Use `[""]` for a present empty field. Empty media and language lists match nothing. An empty encoding field allows only unencoded content.

Include `identity` in your encoding offers when you can serve uncompressed bytes. For a present field with no explicit identity weight, the library assigns identity the lowest positive score, 1, as a fallback. A matching coding at the same quality wins. The rule `*;q=0` excludes implicit identity. An explicit `identity` rule takes precedence over the wildcard.

See [RFC 9110 section 12.5](https://www.rfc-editor.org/rfc/rfc9110#section-12.5) for the request fields. The fallback score and tie order are library policies.

## Input limits

The parser accepts up to 64 field lines, 128 nonempty ranges, and 32 media parameters per item, excluding the quality weight. Selection accepts up to 128 offers. Header values and offers each have a separate 16 KiB total budget.

## Choose a regional translation

Choose a language with basic filtering. A specific exclusion wins over a broader preference.

```blood
namespace examples

test "choose a regional translation" {
    let fields: Vec<str> = ["fr, en;q=0.5"]
    let choice = negotiate.language(fields, ["en-US", "fr-CA"])?
    assert choice is .Some(hit) && hit.value == "fr-CA"
}
```

## Distinguish a missing field from an empty one

Offer `identity` if the server can send an uncompressed response. Explicit exclusions can make every offer unacceptable.

```blood
namespace examples

test "distinguish a missing field from an empty one" {
    let offers: Vec<str> = ["gzip", "identity"]
    let missing = negotiate.encoding([], offers)?
    let empty = negotiate.encoding([""], offers)?
    assert missing is .Some(hit) && hit.value == "gzip"
    assert empty is .Some(hit) && hit.value == "identity"
    assert negotiate.encoding(["*;q=0"], offers)? == .None
}
```

## Reuse preferences across media offers

Parse the field once to query several offers. Inspect the effective weight before committing to a representation.

```blood
namespace examples

test "reuse preferences across media offers" {
    let prefs = negotiate.accept(["text/*;q=0.5, text/plain;format=flowed"])?
    assert prefs.quality("text/plain")? == 500
    assert prefs.quality("text/plain; format=flowed")? == 1000
    assert prefs.quality("image/png")? == 0
    let choice = prefs.choose(["image/png", "text/plain"])?
    assert choice is .Some(hit) && hit.index == 1
}
```

See the [API reference](api.md) for the complete list of declarations.
