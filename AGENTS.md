# AGENTS.md

C# (.NET 8) shop sample host that embeds the vendored lmcode C# runtime (`vendor/lmcode-csharp`) and the canonical portable suite (`sample-suite`). Entry points: `src/Program.cs` (CLI protocol) and `src/Shop.cs` (domain objects).

## Relationships

```repo-map
repo: lmctl-ai/lmcode-csharp-sample
depends_on: lmctl-ai/lmcode-cpp, lmctl-ai/lmcode-csharp
```

## Start here

- Read [durable-memory/index.md](durable-memory/index.md) first; it is the durable project memory (purpose, decisions, build/test, gotchas, status).
- Then read [README.md](README.md) for the usage overview and the entry points named there.

## Build and test

Tests are driven by lmscript: `./test.sh` runs `test.lms` through the compiler named by `LMSCRIPT_BIN` (default `lmscript` on PATH; install with `npm install -g @lmctl-ai/lmctl` or point at a mono-main build when the pins require it). Needs the .NET 8 SDK, Python 3, Node 24 and Bash. `RUN_NATIVE=1 RUNTIME_ID=<rid> ./test.sh` adds the NativeAOT build.

## Rules for agents

- Pinned and vendored content (`*.lock` files, `std/`, `sample-suite/`, `vendor/`, conformance vectors) is canonical elsewhere. Do not hand-edit it; update it through the repo's sync scripts and check the lock afterwards.
- The bytecode format is DSLB v6 only; older versions are refused on purpose.
- Do not edit CI workflows (`.github/workflows/`) as a side effect of other work.
- Never commit secrets, tokens or transcripts. Keep durable-memory Markdown only, one h1 per file, no emoji.
- Keep changes small and update the matching durable-memory chapter when behavior or status changes.
