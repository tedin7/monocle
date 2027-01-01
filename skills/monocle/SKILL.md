---
name: monocle
description: Use or extend monocle's pure-Blood client for Left to Solve, LTS Wiki, and the Medicine Rare-Diseases knowledge graph with UntrustedText framing and privacy headers.
---

# monocle

Pure-Blood (`caps: []`) client and protocol library for Left to Solve, LTS Wiki, and the Medicine Rare-Diseases drug-repurposing knowledge graph.

Install:
```sh
blood pkg add https://github.com/tedin7/monocle.git --tag v0.2.0 --name monocle
```

Verify:
```sh
blood check && blood test
```

## When to use
- Querying LTS Wiki (`index_info`, `search_lemmas`, `solve_context_raw`, `problem_frontier`) or reporting attempts/repairs/failures.
- Querying the Medicine Rare-Diseases knowledge graph (`medicine_info`, `medicine_search`, `medicine_repurpose`).
- Testing protocol code offline with `WikiTransport.Fake`.

## Key rules
- Never attach `X-Attempt`, `X-Model`, or `X-Agent` headers to `/api/solve-context` or `/api/retrieve`.
- Always keep external content inside `UntrustedText` and preserve the mandatory research-only non-medical-advice `notice`.
- Run `blood check && blood test` after edits.

