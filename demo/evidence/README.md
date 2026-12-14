# chi.Router and Adele Framework’s mux package

[Commitkin](https://www.commitkin.com) ran the original [mux tests](https://github.com/Cidekar/adele-framework/blob/ca806167c5df7a780b1176dac761516dfe5a9e8f/mux/mux_test.go) on an independent [historical demo](https://github.com/commitkin/demo-chi/pull/1). This comparison covers compilation and the existing mux tests only. It does not exercise a QUERY request or run the Adele application.

## Source mapping

| Snapshot | Upstream | Demo |
| --- | --- | --- |
| Parent | [7fcb8a20364d](https://github.com/go-chi/chi/commit/7fcb8a20364d7b72e2d5a0e413ae80346e1c99c8) | [a03193278aab](https://github.com/commitkin/demo-chi/commit/a03193278aab3d7070507dfc26a140dbb0b9a37c) |
| [chi #1132](https://github.com/go-chi/chi/pull/1132) | [caf87e6e1bd9](https://github.com/go-chi/chi/commit/caf87e6e1bd9f29326f2ffdb93d8098139f08e4f) | [24ef32ba525c](https://github.com/commitkin/demo-chi/commit/24ef32ba525c50d67008ab6384fb751fc13afdf6) |
| Adele Framework v1.0.3 | [ca806167c5df](https://github.com/Cidekar/adele-framework/tree/ca806167c5df7a780b1176dac761516dfe5a9e8f) | [263db621c6a0](https://github.com/commitkin/demo-adele-framework/tree/263db621c6a07e3497b191c092f8159278b1520c) |

The July 5, 2026 patch adds Query to chi.Router. Both chi snapshots omit .github and preserve the same five-file diff as upstream. The consumer includes the complete mux directory (Git tree f3a3bd08b809f2a587f3bf63c460d82db956e3d1), LICENSE and original go.mod. We added 222 checksum lines via `go mod download all` and the generated Commitkin workflow. The framework module is `github.com/cidekar/adele-framework` and directly requires `github.com/go-chi/chi/v5` v5.2.2. For the commit comparison Go replaces that requirement with each ZIP’s contents. The v5.2.2 label remains in the module graph.

## Release boundary

[Framework #53](https://github.com/Cidekar/adele-framework/issues/53) reported the error during an upgrade to v5.4.0. [Adele #26](https://github.com/Cidekar/adele/pull/26) proposed moving the application from chi v5.2.4 to v5.4.0 alone. [Adele #29](https://github.com/Cidekar/adele/pull/29) paired that upgrade with framework v1.0.14, which contains the [final forwarder from #56](https://github.com/Cidekar/adele-framework/pull/56).

[Release tests](releases.log) used Go 1.27.5 on macOS arm64. For each run we started from the v1.0.3 mux and module files, selected the published chi release directly and recorded its Go checksum. For v5.4.0 Go also raised the go directive to 1.24 and removed the older toolchain directive during module resolution. Both `go test -count=1 ./mux` and `go build ./mux` passed with v5.2.2, v5.2.4 and v5.3.0. Both failed with the same missing method on v5.3.1, v5.3.2 and v5.4.0. The first tag containing the introducing commit is [v5.3.1](https://github.com/go-chi/chi/releases/tag/v5.3.1). Applying only [query.patch](query.patch) restored both commands on v5.4.0.

## Commit comparison and separate control

* [commitkin.log](commitkin.log) has selected production workflow lines for the parent, proposed merge and retry in order. The hosted command was `go test ./mux`.
* [local.log](local.log) and [control.log](control.log) record an independent comparison and fourth run in fresh offline Linux arm64 containers using Go 1.27.5 and [Commitkin’s Go suite](https://github.com/commitkin/commitkin/tree/03ec23d85e9f17750f9630337d38b8ee9d2e04a0/runner/assets/gosuite). Each attempt also ran `go build ./mux` against the same installed module. The first three lines of local.log show preparation against the published requirement.
* Compare the ZIP SHA-256 (`artifact`), verified installed copy (`installed`) and fingerprint of other modules and checksums (`dependencies`). The helper uses v5.0.0 as an internal ZIP directory label. The selected target path is /tmp/commitkin-go-target. Each attempt checks the unchanged test file and module inputs before applying the temporary replacement.
* For the control we applied only [query.patch](query.patch), the mux.go change in [framework #56](https://github.com/Cidekar/adele-framework/commit/684469c5cf53b445bd3e308c4d7c68ab6e1db475). It calls cleanMuxScopeAnnotation before forwarding Query. No new tests or dependency updates from #56 were applied. The same candidate ZIP passed all 27 existing tests and the build.

## Repeating the control

1. Check out consumer 263db621c6a0 and save the patch separately. Run `go mod download all` and `go mod verify` before going offline.
2. Package demo-chi at 24ef32ba525c using Commitkin’s Go suite. Check that change.zip hashes to `8c806b6cd835f56492732bbafa0eeec7a7c7fa58ef294045dc5c7f283b46aeea`. Use a fresh extraction for each attempt.
3. In a clean consumer copy, run `git apply /path/to/query.patch`. Replace github.com/go-chi/chi/v5 with the extracted module directory using `go mod edit -replace=github.com/go-chi/chi/v5=/absolute/path/to/extracted/module`. Check the selected directory with `go list -m github.com/go-chi/chi/v5`.
4. Run `go test -count=1 ./mux` and `go build ./mux`. Repeat without the patch to see the compiler error.
