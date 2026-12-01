# Agent instructions

## Project overview

- BlazingNotes is a .NET 11 solution. Keep project target frameworks and package choices consistent with the existing project files.
- The solution is under `src/BlazingNotes.sln`. Projects are split into `Logic`, `Infrastructure`, `UI`, `WasmApp`, `ServerApp`, and `Logic.Tests`.
- The server and WebAssembly app have different persistence needs. The accepted architecture decisions are in `docs/decisions/`; read the relevant ADR before changing storage or JavaScript interop.
- For local use, always start `BlazingNotes.WasmApp` on `http://localhost:8400`; notes are stored in browser-local storage for that origin. `ServerApp` uses separate SQLite storage and must use HTTP port `8402` (HTTPS port `8401`).

## Working in the repository

- Follow the existing patterns and keep changes focused. Check related callers and tests when changing shared logic or UI.
- Do not edit generated or build output under `bin/` or `obj/`.
- Before adding or changing a dependency, inspect the affected `.csproj` and prefer existing packages and abstractions.
- For database migrations, inspect and use the existing scripts in `scripts/` rather than guessing the `dotnet ef` arguments.
- Update relevant documentation or ADRs when an implementation changes an accepted architectural decision.

## Build and tests

Run commands from the repository root:

```sh
dotnet build src/BlazingNotes.sln
dotnet test src/BlazingNotes.sln
```

For a focused change, run the relevant test project or test filter first; run the full solution checks when practical. If a command fails because an SDK, workload, or dependency is missing, report that explicitly and install/restore only what the failure requires.

When starting an application with `dotnet run`, use its console output to confirm startup and readiness. Do not use `curl` for website readiness checks.
