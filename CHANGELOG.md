# Changelog

## 8.2.0

Vertex's v2 errors.

- `raises`, `raise`, `try` and `except` are control keywords, and `try` is no longer
  flagged as reserved. The name in `except e { … }` is highlighted as a new variable.
- `func f() raises (func(int)) -> T`: `raises` before a parenthesized error type isn't
  taken for the function's name.

## 8.1.0

Checked against Vertex 0.2.1. Nothing in 0.2.1 needed new `.vs` highlighting.

- `vs.mod` matches what `vertex` reads (`src/tools/vertex/src/manifest.rs`):
  - `links`, not `link`; `members` in `workspace`; `from` in a dependency or `patch`
  - dropped `os` and `arch`, which aren't keys (target blocks use predicates such as
    `macos { … }` and `["all(unix, not(macos))"] { … }`)
- `vs.sum` matches the v2 lockfile (`lockfile.rs`): `["name"] { version; source; checksum; deps }`.
  Dropped `rev` and `dir`, which now live inside `source` (`gh:a/b?tag=v1#sha`).
- Both files: `["quoted"]` keys are highlighted as names, `;` separators, `\u{…}`
  escapes, `///` doc comments, nested `/* */` comments, and `,` flagged as an error
  (Pkl separates with newlines or `;`).
- `.vs`: `self` in a `var self` receiver is highlighted as `self`, not as a new variable.
- Tests cover the v2 `vs.mod` and `vs.sum` forms, which replaced the old bare
  `"name" {` keys that Pkl doesn't accept.
- `vscode-textmate` 9.4.1 for the tests; `bugs`, `homepage` and `keywords` in `package.json`.

## 8.0.0

- Grammars for Vertex 0.2: `macro` items and metavariables, `public import`
  re-exports, and `vs.mod` / `vs.sum` in the v2 Apple Pkl format.

## 7.2.0

- GPU syntax (`kernel func`, `group var`), `float16` / `bfloat16`, SIMD vector types,
  and `@cfg` in `vs.mod`.

## 7.1.0

- `vs.mod` and `vs.sum` highlighting.

## 7.0.0

- `.vs` only: the grammar rewritten for the current dialect. Later 7.0.x changes:
  `internal` highlighted as a visibility, `//!` and `/*!` flagged as errors (Vertex
  dropped inner doc comments), and the new core built-in names.

## 6.0.0 and earlier

- 6.0.0: hand-written grammars kept in step with `vsc`, no generators.
- 4.0.0 – 5.1.0: grammars for `.vs`, `.vir`, `.vsx`, `.vss`, `.vinterface`, `vs.mod`,
  `vs.work` and `vs.sum`. 7.0.0 later dropped all but `.vs`.
- 1.0.0 – 2.0.6: early releases.
