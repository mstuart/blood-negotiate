# blood-negotiate

Choose a response media type, language, or content coding from the representations your server can send. Pass the request's header values and your available offers to `negotiate`. You get the selected value, its position in your list, and its effective quality.

[Get started](docs/pages/start.md) · [Negotiation guide](docs/pages/guide.md) · [API reference](docs/pages/api.md) · [Examples](examples/)

## Install in an application

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a C compiler supported by Blood. The library has no package dependencies and requests no capabilities.

You need a Git checkout of `blood-negotiate`. If you downloaded a source archive, extract it to a new directory and create a local revision there first.

```sh
git init -b main
git add -- src package.blood package.lock LICENSE
git commit -m "Import blood-negotiate 0.1.0"
```

From your application's root, replace the example path with the absolute path to your checkout. Use a path without spaces.

```sh
lib=/absolute/path/to/blood-negotiate
blood pkg add "file://$lib" --name=negotiate --rev="$(git -C "$lib" rev-parse HEAD)"
blood check --frozen
```

For shared projects, use a Git URL accessible to every developer and CI runner. The remote must contain the pinned commit. Commit `package.blood` and `package.lock` together.

## Choose a response format

Save this test as `media_tests.blood` in your application's source directory. Change the namespace to match your package name.

```blood
namespace examples

test "serve JSON when the client excludes HTML" {
    let fields: Vec<str> = ["text/*, text/html;q=0", "application/json;q=0.8"]
    let offers: Vec<str> = ["text/html", "application/json"]
    let result = negotiate.media(fields, offers)?
    assert result == .Some(negotiate.Choice {
        value: "application/json", index: 1, quality: 800,
    })
}
```

Run `blood test --engine native --frozen`. The exact HTML exclusion overrides `text/*`, so the server selects JSON. The result preserves the spelling of the server's offer. Its zero-based index is 1 and its quality is 800 thousandths.

## Choose a selector

Pass all values of one field as a slice of strings, without the header name. List concrete offers in server preference order.

| Request header | Select an offer | Parse once for reuse |
| --- | --- | --- |
| `Accept` | `media(values, offers)` | `accept(values)` |
| `Accept-Language` | `language(values, offers)` | `accept_language(values)` |
| `Accept-Encoding` | `encoding(values, offers)` | `accept_encoding(values)` |

Each selector returns `Option<Choice>` and can fail with `Error`. A valid request with no acceptable offer returns `.None`. Decide whether to return HTTP 406 or use a fallback under your application's policy. Malformed input and invalid server offers produce errors. If the response can vary by request header, include each relevant field name in `Vary`.

The [quality example](examples/quality_tests.blood) reuses parsed preferences. Call `prefs.quality(offer)` for one candidate or `prefs.choose(offers)` to select from a list. A quality of 0 excludes the offer. The highest quality is 1000.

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

## Verify the package

From the library root, run the package tests and the consumer examples.

```sh
blood check --frozen --offline
blood lint --frozen
blood test --engine native --frozen --offline
bash scripts/check-examples.sh
```

## Build the documentation

Use Node.js 24, npm, and Info-ZIP's `zip` command. From the library root, run the following commands and open [the local site](http://127.0.0.1:4181).

```sh
cd docs
npm ci --ignore-scripts
npm run check
npx playwright install chromium
npm test
npm start
```

[MIT license](LICENSE)
