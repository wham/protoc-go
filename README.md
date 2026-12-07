# protoc-go

[![compliance](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fwham%2Fprotoc-go%2Fmain%2Fdocs%2Fbadge.json)](#compliance)
[![tests](https://github.com/wham/protoc-go/actions/workflows/tests.yml/badge.svg)](https://github.com/wham/protoc-go/actions/workflows/tests.yml)

A pure Go implementation of the Protocol Buffers compiler (`protoc`). Use it as a CLI drop-in replacement, or embed it as a library directly in your Go program, with no `protoc` binary and no subprocess.

protoc-go is the compiler behind [**Kaja**](https://github.com/wham/kaja). Kaja needed a pure-Go `protoc` so it could embed the compiler directly into its binary, which also made it much easier to pass Apple App Store review.

## CLI

```bash
go install github.com/wham/protoc-go/cmd/protoc-go@latest

protoc-go --go_out=. --go_opt=paths=source_relative -I./protos api/v1/service.proto
```

The standard protoc flags work (`--proto_path`, `--descriptor_set_out`, `--decode`, `--encode`, plugins, …). See the [protoc reference](https://protobuf.dev/reference/protoc/) for the full list.

## Library

Compile `.proto` files programmatically and run code-gen plugins:

```go
import "github.com/wham/protoc-go/protoc"

c := protoc.New(protoc.WithProtoPaths("./protos"))

result, err := c.Compile("api/v1/service.proto")
if err != nil {
    log.Fatal(err)
}

files, _ := result.RunPlugin("protoc-gen-go", "paths=source_relative")
for _, f := range files {
    os.WriteFile(f.Name, []byte(f.Content), 0644)
}
```

In-memory sources, `FileDescriptorSet` output, in-process Go plugins and
concurrency guarantees are all in the reference:

[![Go Reference](https://pkg.go.dev/badge/github.com/wham/protoc-go.svg)](https://pkg.go.dev/github.com/wham/protoc-go/protoc)

## Compliance

A [weekly run](.github/workflows/compliance.yml) compiles the same corpus with C++
`protoc` and with protoc-go and compares the output byte for byte.

<!-- BEGIN COMPLIANCE -->
**5609 / 5609 comparisons produce byte-identical output to C++ protoc 36.2**

Last verified 2026-12-07 · commit `9c90598` · Go 1.23.12 on ubuntu26 · [run log](https://github.com/wham/protoc-go/actions/runs/47765736754)

<details><summary>Per-suite results</summary>

| suite | comparisons | result |
| --- | ---: | --- |
| `cli` | 139 | all match |
| `colon_param` | 530 | all match |
| `decode` | 27 | all match |
| `descriptor_set` | 530 | all match |
| `descriptor_set_full` | 530 | all match |
| `descriptor_set_retain` | 530 | all match |
| `descriptor_set_src` | 530 | all match |
| `determinism` | 14 | all match |
| `google` | 106 | all match |
| `mock` | 12 | all match |
| `multi_opt` | 530 | all match |
| `multi_plugin` | 530 | all match |
| `partial` | 2 | all match |
| `pathplugin` | 1 | all match |
| `plugin` | 530 | all match |
| `plugin_descriptor` | 530 | all match |
| `plugin_param` | 530 | all match |
| `stdin` | 8 | all match |

</details>

<details><summary>Performance: C++ protoc vs Go protoc-go vs buf</summary>

Across 16 compile cases: Go faster on 10, C++ faster on 2, tie on 4.

| case | variant | cpp ms(±sd) | go ms(±sd) | buf ms(±sd) | go/cpp | cpp peak MB | go peak MB | buf peak MB | go/cpp |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| startup_empty | descriptor | 1.05±0.02 | 1.91±0.07 | 23.98±0.92 | 1.82 | 5.1 | 5.3 | 43.2 | 1.05 |
| startup_empty | plugin | 3.65±1.44 | 4.63±0.11 | 27.63±22.95 | 1.27 | 5.1 | 5.5 | 43.8 | 1.08 |
| 01_basic_message | descriptor | 1.15±0.03 | 2.13±0.08 | 25.03±0.49 | 1.85 | 4.9 | 6.1 | 44.2 | 1.24 |
| 01_basic_message | plugin | 4.00±3.57 | 5.31±0.18 | 28.52±0.71 | 1.33 | 4.9 | 6.1 | 44.7 | 1.24 |
| bench_tiny | descriptor | 1.92±0.02 | 2.65±0.08 | 27.82±0.41 | 1.38 | 5.4 | 6.6 | 44.7 | 1.22 |
| bench_tiny | plugin | 7.00±0.12 | 7.41±0.80 | 33.32±1.01 | 1.06 | 5.8 | 7.0 | 44.9 | 1.20 |
| bench_small | descriptor | 9.30±0.15 | 5.42±0.20 | 55.65±1.53 | 0.58 | 10.2 | 7.9 | 52.2 | 0.78 |
| bench_small | plugin | 36.21±84.37 | 39.05±8.77 | 79.36±1.67 | 1.08 | 16.8 | 16.6 | 51.5 | 0.99 |
| bench_medium | descriptor | 60.36±1.43 | 18.93±0.20 | 213.74±2.42 | 0.31 | 34.5 | 14.9 | 91.5 | 0.43 |
| bench_medium | plugin | 236.02±111.14 | 133.91±2.83 | 337.05±15.24 | 0.57 | 71.0 | 70.9 | 94.2 | 1.00 |
| bench_large | descriptor | 419.90±6.05 | 89.80±2.60 | 940.60±22.84 | 0.21 | 138.7 | 42.9 | 268.2 | 0.31 |
| bench_large | plugin | 1134.76±21.32 | 601.13±26.22 | 1461.40±31.39 | 0.53 | 312.4 | 314.4 | 309.0 | 1.01 |
| 329_large_stress | descriptor | 63.01±2.94 | 19.32±1.45 | 207.27±8.59 | 0.31 | 34.5 | 14.8 | 87.7 | 0.43 |
| 329_large_stress | plugin | 209.70±3.70 | 131.42±2.89 | 324.43±16.09 | 0.63 | 71.4 | 70.6 | 90.6 | 0.99 |
| bench_multi | descriptor | 37.55±11.42 | 12.21±0.42 | 123.45±4.09 | 0.33 | 20.0 | 14.5 | 84.0 | 0.73 |
| bench_multi | plugin | 151.08±15.60 | 98.20±10.16 | 213.87±14.87 | 0.65 | 51.7 | 51.9 | 85.9 | 1.00 |
| google_corpus | descriptor | 60.41±1.09 | 21.41±0.47 | n/a | 0.35 | 17.4 | 20.6 | n/a | 1.18 |
| google_corpus | plugin | 154.19±2.44 | 83.11±1.91 | n/a | 0.54 | 41.7 | 40.8 | n/a | 0.98 |

buf was not timed on some rows:

- `google_corpus` / `descriptor`: google/protobuf/edition_unittest.proto:17:11:unrecognized `edition` declaration value
- `google_corpus` / `plugin`: google/protobuf/edition_unittest.proto:17:11:unrecognized `edition` declaration value

</details>
<!-- END COMPLIANCE -->

## Versioning

protoc-go has its own version, separate from the C++ protoc release it mirrors.
The two numbers answer different questions:

- **`protoc-go --version`** prints `libprotoc <upstream>`, the C++ release this
  build reproduces. Tooling parses that string and expects protoc's answer, so
  that is what it gets.
- **The Go module version** (`v0.x.y`) describes this project's own API and
  fixes, and follows semver. `protoc-go --protoc_go_version` prints it alongside
  the upstream one, e.g. `protoc-go v0.1.0 (libprotoc 36.0)`.

So `protoc-go v0.4.0` may report `libprotoc 36.0`. We don't renumber the module to
match upstream: protoc majors land about once a year, and chasing them would push
a new import path (`/v33`, `/v34`, …) on everyone for a release with none of our
changes in it. The compliance table above is what says which protoc we match.

## Development

```bash
scripts/test            # compare Go protoc-go output against C++ protoc
scripts/bench           # performance comparison: C++ protoc vs protoc-go vs buf
```

Requires Go 1.23+, plus a C++ `protoc` on your PATH for the comparison suites (e.g. `brew install protobuf`). `scripts/bench` also times [buf](https://github.com/bufbuild/buf) when it is installed; buf is a performance reference point only, never a correctness target.

Releases are cut by a `release: major|minor|patch|none` label on the pull
request, so a change nobody can observe never mints a version.
