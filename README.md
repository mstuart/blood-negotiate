# blood-negotiate

[![Blood checks](https://github.com/mstuart/blood-negotiate/actions/workflows/check.yml/badge.svg?branch=main)](https://github.com/mstuart/blood-negotiate/actions/workflows/check.yml)

Choose a media type, language, or content coding from the HTTP request headers and the representations your Blood server can send.

[Install](#install-in-an-application) · [Get started](docs/pages/start.md) · [Negotiation guide](docs/pages/guide.md) · [API reference](docs/pages/api.md) · [Examples](#run-all-examples)

## Choose a response format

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

The client excludes HTML with `q=0`, even though `text/*` matches it. JSON wins at quality 800 out of 1,000. Index 1 points to the second server offer.

## Install in an application

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a C compiler supported by Blood. The library has no package dependencies and requires no capabilities.

Run these commands from the directory containing your application's `package.blood`. The first fetch needs network access.

```sh
blood pkg add https://github.com/mstuart/blood-negotiate.git --name=negotiate --rev=f7e0efa149d0ec07736fffe4666ea93e3bc6c5c8
blood check --frozen
```

Commit `package.blood` and `package.lock` together. To run the example, save [`media_tests.blood`](examples/media_tests.blood) in your application's source directory, match the namespace to your package name, and run `blood test --engine native --frozen`.

## Choose a selector

Pass the values of one header, without its name, and a list of concrete offers in server preference order.

| Request field | Select once | Parse for reuse |
| --- | --- | --- |
| `Accept` | `media` | `accept` |
| `Accept-Language` | [`language`](examples/language_tests.blood) | `accept_language` |
| `Accept-Encoding` | [`encoding`](examples/encoding_tests.blood) | `accept_encoding` |

Use `.Some(choice)` to select a representation. A valid list with no acceptable offer returns `.None`. If your endpoint requires a match, return 406. [Handle malformed preferences separately](examples/rejection_tests.blood). An `InvalidOffer` error means the server supplied an invalid candidate. Include the request fields that influence the response in `Vary`.

### How the library resolves ties

The most specific matching rule sets each offer's quality. Equally specific rules favor the higher weight. The selector then compares offers by quality, specificity, and server order. [Parse once](examples/quality_tests.blood) to inspect several candidates.

### Handle missing and empty fields

Pass `[]` if the field is absent. All valid offers tie. With `[""]`, media and language selectors find no match and the encoding selector allows only `identity`. Offer `identity` when the server can send uncompressed bytes. See [encoding fallback rules](docs/pages/guide.md#handle-missing-and-empty-fields).

## Input limits

Field values and server offers each have a 16 KiB budget. The parser accepts up to 64 field lines, 128 ranges, 128 offers, and 32 media parameters per item. Language matching uses [basic filtering](https://www.rfc-editor.org/rfc/rfc4647#section-3.3.1). Your application sets headers, translates content, and compresses bytes.

## Run all examples

From the repository root, run the [example project](examples/) with its [pinned dependencies](examples/package.blood). The first run needs GitHub access.

```sh
cd examples
blood pkg lock
blood check --frozen
blood test --engine native --frozen
```

Expect `passed=5` and `failed=0`. To test local changes, return to the repository root and run `bash scripts/check-examples.sh`.

## Verify the package

Run the tests from the root of this repository.

```sh
blood check --frozen --offline
blood test --engine native --frozen --offline
bash scripts/check-examples.sh
```

The script tests the examples in a temporary application with no capabilities.

## Build the documentation

Use Node.js 24, npm, and Info-ZIP's `zip` command. If Chromium is already installed, set `CHROMIUM_PATH` to its executable and skip the browser installation.

```sh
cd docs
npm ci --ignore-scripts
npm run check
npx playwright install chromium
npm test
npm start
```

`npm run check` runs Ultracite. `npm test` builds the site and runs the browser tests. By default, `npm start` serves `http://127.0.0.1:4181`.

## License

[MIT](LICENSE)
