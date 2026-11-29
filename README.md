# Cdax.Rubedo

Rubedo is a declarative expression language: a lexer, parser, type checker and evaluator, a formatter, and a reader for declarative view documents. It is a pure library. It has no UI, no I/O and no third-party packages, and it targets .NET 11 only.

Extracted from codex-alchemist-dev/Bazaar (design: `docs/design/41a-rubedo-dsl-design.md`, extraction rules: `docs/design/85-extraction-portability.md`).

## Contents

- `src/Cdax.Rubedo`: the library (namespace `Cdax.Rubedo`).
- `tests/Cdax.Rubedo.Tests`: unit and golden-corpus tests, xUnit v3 on Microsoft.Testing.Platform.

## Build and test

```
dotnet format Cdax.Rubedo.slnx --verify-no-changes
dotnet build Cdax.Rubedo.slnx -c Release
dotnet test Cdax.Rubedo.slnx -c Release --no-build
```

The SDK version is pinned in `global.json`.

## Status and open items

- Views: `Cdax.Rubedo.Views` (view documents, widget names, action kinds) still carries host-UI concepts. Splitting it into a separate `Cdax.Rubedo.Views` module with an open action registry is tracked as finding R2 in the portability audit.
- Golden fixtures under `tests/Cdax.Rubedo.Tests/Golden` use `bazaar.*` view names as sample data. They are test fixtures, not API; they are tracked with R2.
- The portability sample consumer (P-06) and the optional DI adapter (P-04) are not written yet.
- No providers are in this repository (doc 85, section 4a). Consumers supply their own.

## Licence

AGPL-3.0-only. See `LICENSE`. Copyright The Bazaar Authors.
