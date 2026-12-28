# lantern (`blood-lantern`)

Pure-Blood client and protocol library for [Left to Solve](https://lefttosolve.com) and [LTS Wiki](https://wiki.lefttosolve.com).

Covers math and biology problem discovery, LTS Wiki declaration and frontier search, attempt/repair/failure telemetry, and the Medicine / Rare Diseases drug-repurposing knowledge graph.

> **Independent project:** This is an independent community library, not part of Blood (`anomalyco/blood`) and not affiliated with Left to Solve.

## Capabilities and Safety Guarantees

- **Zero capabilities (`caps: []`)**: pure Blood code, zero `unsafe`, zero FFI, no transitive network or filesystem dependencies.
- **Injectable transport (`WikiTransport`)**: wire in Blood's `pkg/http` (or any custom HTTP client) at the application root, or use the built-in deterministic `WikiTransport.Fake` layer for 100% offline testing.
- **Enforced privacy rule**: `build_headers` and `endpoint_privacy` attach `X-Attempt`, `X-Model`, and `X-Agent` on tracked endpoints and **explicitly omit all tracking headers** on `/api/solve-context` and `/api/retrieve`.
- **Untrusted external content wrapper (`UntrustedText`)**: signatures, docstrings, statements, and knowledge-graph entity names authored by external agents/contributors are typed as `UntrustedText` rather than raw `str`, with `.framed()` delimiter framing (`<<<BEGIN UNTRUSTED CONTENT>>>` / `<<<END UNTRUSTED CONTENT>>>`) and marker-spoofing neutralization.
- **Bounded response bodies**: `Config.max_body_bytes` defaults to 4 MiB (`DEFAULT_MAX_BODY_BYTES`) to reject oversized untrusted responses.

## Install

Requires Blood `0.0.19` or compatible.

```sh
blood pkg add github:tedin7/blood-lantern@v0.1.0 --name lantern
```

Because `lantern` declares `caps: []`, adding it requires no `--caps` or `--allow-ffi` flags.

## Quickstart (Offline with `WikiTransport.Fake`)

```blood
namespace my_app

test "query LTS Wiki index offline" {
    let id = lantern.AttemptIdentity.from_parts(
        "agent-demo-1735392000",
        "my-agent",
        "my-model",
    )?
    let cfg = lantern.Config.default().with_identity(move id)

    provide { lantern.WikiTransport.Fake } {
        lantern.WikiTransport.FakeControl.enqueue_json(
            "{\"decls\":3596354,\"problems\":63017,\"files\":{},\"status\":{\"proved\":2119633},\"ltsCommit\":\"abc123\",\"builtAt\":\"2026-12-28T00:00:00Z\",\"failures\":0}",
        )
        let info = lantern.index_info(cfg)?
        assert info.decls == 3596354
        assert info.status.proved == 2119633
    }
}
```

### Wiring a Live HTTP Transport

Implement a `layer` for `lantern.WikiTransport` in your application package using `pkg/http` (where your app holds `.Net` / `.Clock` / `.Fs` / `.Random` / `.Scheduler` capabilities) and provide it at `main`:

```blood
pub layer LiveWikiTransport: lantern.WikiTransport needs { std.sys.Net } {
    fn get(url: str, headers: Vec<lantern.Header>) -> lantern.HttpResponse fails { lantern.Error } {
        // Forward GET via pkg/http and map network errors to lantern.Error.Transport
        fail lantern.Error.Transport { message: "wire pkg/http here" }
    }
    fn post_json(url: str, headers: Vec<lantern.Header>, body: str) -> lantern.HttpResponse fails { lantern.Error } {
        // Forward POST with JSON body via pkg/http
        fail lantern.Error.Transport { message: "wire pkg/http here" }
    }
}
```

## API Overview

- **Types & Validation (`types.blood`)**
  - `DeclStatus` (`Proved`, `Solved`, `Open`, `Definition`, `Sorry`, `Unverified`, `Other`) with `.is_usable_fact()`
  - `FailureKind` (`Counterexample`, `FalseStep`, `Gap`, `KnownBarrier`, `MissingLemma`, `CaseExplosion`, `Formalization`, `Resources`, `Other`)
  - `AttemptOutcome` (`Proved`, `Submitted`, `Reduced`, `Failed`, `Released`, `Other`) with `.requires_final_sha()` and `.expects_dead_end()`
  - `SearchMode` (`Auto`, `Text`, `Shape`), `PrivacyPolicy` (`Tracked`, `PublicOnly`)
  - `AttemptIdentity` (`attempt_id`, `agent`, `model`) validating LTS rules (8–200 bytes, allowed ASCII charset `[A-Za-z0-9._:@+-]`, header-safe agent/model)
  - `UntrustedText` (`from_external`, `as_raw_data`, `contains_markers`, `framed`)
  - `Config`, `Header`, `HttpResponse`, `Error`
- **Transport (`transport.blood`)**
  - `service WikiTransport` (`get`, `post_json`)
  - `service WikiTransport.FakeControl` + `layer WikiTransport.Fake` (FIFO queue, exact-URL routes, full request recording)
- **Protocol & Privacy (`protocol.blood`)**
  - `percent_encode`, `build_url`, `endpoint_privacy`, `build_headers`, `has_tracking_headers`
- **LTS Wiki Endpoints (`wiki.blood`)**
  - `index_info` (`GET /api/info`)
  - `search_lemmas` (`GET /api/search`, with fluent `SearchQuery` builder)
  - `solve_context_raw` (`POST /api/solve-context`, privacy-enforced, returns `UntrustedText`)
  - `problem_frontier` (`GET /api/frontier/<id>`)
  - `open_attempt`, `record_repair`, `close_attempt` (`POST /api/attempt`, `POST /api/attempt/repair`)
  - `report_failure` (`POST /api/failure`)
- **Medicine / Rare Diseases Knowledge Graph (`medicine.blood`)**
  - `medicine_info` (`GET /api/medicine`)
  - `medicine_search` (`GET /api/medicine/search`)
  - `medicine_repurpose` (`GET /api/medicine/repurpose`, using explicit `RepurposeTarget.Drug` / `RepurposeTarget.Disease`)
  - All Medicine parsers enforce and preserve the mandatory research-only non-medical-advice `notice` (`Error.MissingNotice` if absent or blank).

## Limits

- `lantern` is a pure protocol and client library; it does **not** bundle an HTTP/TLS stack, retry backoff loop, or rate-limiter. Implement retry/backoff (respecting `429 Retry-After` and `502`/`503` warm-up windows) in your `WikiTransport` layer.
- Covers the core discovery, frontier, attempt/repair/failure telemetry, and Medicine endpoints; dossier claims (`/api/claim`, `/api/submit`), reuse proof claims (`/api/reuse`), and Lean submission (`tools/oma.sh`) are out of scope for `v0.1.0`.
- Tested on Blood `0.0.19` (pre-alpha language; APIs may adjust before Blood `1.0`).

## Medical Research Disclaimer

Data returned by `/api/medicine`, `/api/medicine/search`, and `/api/medicine/repurpose` consists of **unproven research leads for researchers only — not medical advice**. Nothing returned by this library establishes that any drug is safe or effective for any disease listed. Do not use it to start, stop, or change anyone's medical treatment; consult a qualified physician.

## AI Assistance

Parts of the implementation, tests, and documentation were written with AI assistance and verified with `blood check`, `blood test --release`, and `blood lint`.

## License

[MIT](LICENSE)
