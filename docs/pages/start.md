# Get started

Choose response media types, languages and content encodings from HTTP request headers in Blood.

<!-- download -->

## Verify your checkout

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a supported C compiler. Extract the source archive and run these commands in the library directory.

```sh
blood pkg fetch
blood check --frozen
blood test --engine native --frozen
bash scripts/check-examples.sh
```

The script uses a temporary application and a fresh package cache. Allow Git access to fetch any dependencies. The examples use local fixtures.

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

Read the [guide](guide.md) for more examples and the [API reference](api.md) for signatures.
