# Get started

Choose a media type, language, or content coding from the HTTP request headers and the representations your Blood server can send. This example runs as a native test without a live server.

## Install in an application

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a C compiler supported by Blood. The library has no package dependencies and requires no capabilities.

If you already have a Blood application, open its root directory and skip the setup block. To try the example in a new directory, create a package named `examples`.

```sh
mkdir examples
cd examples
git init
printf '%s\n' 'Package { name: "examples", toolchain: "0.0.27", caps: [] }' > package.blood
```

Add the public Git dependency at a fixed revision. Allow network access for the first fetch.

```sh
blood pkg add https://github.com/mstuart/blood-negotiate.git --name=negotiate --rev=f7e0efa149d0ec07736fffe4666ea93e3bc6c5c8
```

Check that `package.blood` lists `negotiate` and that `package.lock` records the revision. Commit both files together in a shared application.

## Choose a response format

Save this test as `media_tests.blood` next to the new manifest. For an existing application, use its source directory and change `namespace examples` to match the package name.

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

Check the package and run the test from the application root.

```sh
blood check --frozen
blood test --engine native --frozen
```

The new package should report one passing test. The client excludes HTML with `q=0`, even though `text/*` matches it. JSON wins at quality 800 out of 1,000. Index 1 points to the second server offer.

Each element in `fields` represents one complete `Accept` field value. The test uses two lines. The client can also send the same preferences in one comma-separated line. Use `choice.index` to pick the matching encoder in your application.

See the [guide](guide.md) for integration examples and the [API reference](api.md) for limits and failures.

## Run all examples

You can run the [example project](https://github.com/mstuart/blood-negotiate/tree/main/examples) with its own `package.blood`. Extract the example ZIP into an empty directory and run these commands there. Git needs access to GitHub for the first install.

<!-- examples -->

```sh
git init -q
blood pkg lock
blood check --frozen
blood test --engine native --frozen
```

Expect `passed=5` and `failed=0`. Once the dependencies are cached, rerun the tests with `blood test --engine native --frozen --offline`.

## Verify your checkout

To test the library itself, use the [public repository](https://github.com/mstuart/blood-negotiate) or extract the source archive below.

<!-- download -->

Run these commands from the library root.

```sh
blood check --frozen --offline
blood test --engine native --frozen --offline
bash scripts/check-examples.sh
```

The script tests the examples in a temporary application with no capabilities.
