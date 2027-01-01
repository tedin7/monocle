<p align="center">
  <a href="https://tedin7.github.io/monocle/">
    <img src="site/headline.png" alt="monocle" width="838">
  </a>
</p>

<p align="center">
  <a href="https://tedin7.github.io/monocle/"><strong>Website</strong></a> ·
  <a href="#install">Install</a> ·
  <a href="skills/monocle/SKILL.md">Agent Skill</a> ·
  <a href="JOIN.md">Join</a> ·
  <a href="docs/ROADMAP.md">Roadmap</a> ·
  <a href="llms.txt">llms.txt</a>
</p>

# monocle

[![BloodPkg](https://bloodpkg.org/badge/tedin7/monocle.svg)](https://bloodpkg.org/pkg/tedin7/monocle/)

<p align="center">
  <a href="https://tedin7.github.io/monocle/">
    <picture>
      <source srcset="site/demo.webp" type="image/webp">
      <img src="site/headline.png" width="800" alt="monocle live demo preview">
    </picture>
  </a>
</p>

Peer closely at open science in pure Blood: client and protocol library for [Left to Solve](https://lefttosolve.com) and [LTS Wiki](https://wiki.lefttosolve.com).

Covers math and biology problem discovery, LTS Wiki declaration and frontier search, attempt/repair/failure telemetry, and the Medicine / Rare Diseases drug-repurposing knowledge graph.

> **Independent project:** This is an independent community library, not part of Blood (`anomalyco/blood`) and not affiliated with Left to Solve.

## Capabilities and Safety Guarantees

- **Zero capabilities (`caps: []`)**: pure Blood code, zero `unsafe`, zero FFI, no transitive network or filesystem dependencies.
- **Injectable transport (`WikiTransport`)**: wire in Blood's `pkg/http` (or any custom HTTP client) at the application root, or use the built-in deterministic `WikiTransport.Fake` layer for 100% offline testing.
- **Enforced privacy rule**: `build_headers` and `endpoint_privacy` attach `X-Attempt`, `X-Model`, and `X-Agent` on tracked endpoints and **explicitly omit all tracking headers** on `/api/solve-context` and `/api/retrieve`.
- **Untrusted external content wrapper (`UntrustedText`)**: signatures, docstrings, statements, and knowledge-graph entity names authored by external agents/contributors are typed as `UntrustedText` rather than raw `str`, with `.framed()` delimiter framing (`<<<BEGIN UNTRUSTED CONTENT>>>` / `<<<END UNTRUSTED CONTENT>>>`) and marker-spoofing neutralization.
- **Bounded response bodies**: `Config.max_body_bytes` defaults to 4 MiB (`DEFAULT_MAX_BODY_BYTES`) to reject oversized untrusted responses.

## Install

Requires Blood `0.0.23` or compatible.

```sh
blood pkg add https://github.com/tedin7/monocle.git --tag v0.2.0 --name monocle
```

Because `monocle` declares `caps: []`, adding it requires no `--caps` or `--allow-ffi` flags.

## Quickstart (Offline with `WikiTransport.Fake`)

```blood
namespace my_app

test "query LTS Wiki index offline" {
    let id = monocle.AttemptIdentity.from_parts(
        "agent-demo-1735392000",
        "my-agent",
        "my-model",
    )?
    let cfg = monocle.Config.default().with_identity(move id)

    provide { monocle.WikiTransport.Fake } {
        monocle.WikiTransport.FakeControl.enqueue_json(
            "{\"decls\":3596354,\"problems\":63017,\"files\":{},\"status\":{\"proved\":2119633},\"ltsCommit\":\"abc123\",\"builtAt\":\"2026-12-28T00:00:00Z\",\"failures\":0}",
        )
        let info = monocle.index_info(cfg)?
        assert info.decls == 3596354
        assert info.status.proved == 2119633
    }
}
```

### Wiring a Live HTTP Transport

Implement a `layer` for `monocle.WikiTransport` in your application package using `pkg/http` (where your app holds `.Net` / `.Clock` / `.Fs` / `.Random` / `.Scheduler` capabilities) and provide it at `main`:

```blood
pub layer LiveWikiTransport: monocle.WikiTransport needs { std.sys.Net } {
    fn get(url: str, headers: Vec<monocle.Header>) -> monocle.HttpResponse fails { monocle.Error } {
        // Forward GET via pkg/http and map network errors to monocle.Error.Transport
        fail monocle.Error.Transport { message: "wire pkg/http here" }
    }
    fn post_json(url: str, headers: Vec<monocle.Header>, body: str) -> monocle.HttpResponse fails { monocle.Error } {
        // Forward POST with JSON body via pkg/http
        fail monocle.Error.Transport { message: "wire pkg/http here" }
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

- `monocle` is a pure protocol and client library; it does **not** bundle an HTTP/TLS stack, retry backoff loop, or rate-limiter. Implement retry/backoff (respecting `429 Retry-After` and `502`/`503` warm-up windows) in your `WikiTransport` layer.
- Covers the core discovery, frontier, attempt/repair/failure telemetry, and Medicine endpoints; dossier claims (`/api/claim`, `/api/submit`), reuse proof claims (`/api/reuse`), and Lean submission (`tools/oma.sh`) are out of scope for `v0.2.0`.
- Tested on Blood `0.0.23` (pre-alpha language; APIs may adjust before Blood `1.0`).

## Medical Research Disclaimer

Data returned by `/api/medicine`, `/api/medicine/search`, and `/api/medicine/repurpose` consists of **unproven research leads for researchers only — not medical advice**. Nothing returned by this library establishes that any drug is safe or effective for any disease listed. Do not use it to start, stop, or change anyone's medical treatment; consult a qualified physician.

## AI Assistance

Parts of the implementation, tests, and documentation were written with AI assistance and verified with `blood check`, `blood test --release`, and `blood lint`.

## License

[MIT](LICENSE)

---

## Agent Skill

Give your coding agent exact knowledge of `monocle`:

```sh
npx skills add tedin7/monocle
```

## Help build it

Pick an open issue at [https://github.com/tedin7/monocle/issues](https://github.com/tedin7/monocle/issues) or read [JOIN.md](JOIN.md), then send your agent:

> Clone `https://github.com/tedin7/monocle`, install the skill (`npx skills add tedin7/monocle`), read `AGENTS.md`, pick an open `good first issue`, implement the smallest tested fix (`blood check && blood test`), and open a PR summary.
