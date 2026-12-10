# Vertex Language Support

VS Code syntax highlighting for [Vertex](https://github.com/vertex-language/vertex)
`.vs` source files, a module's `vs.mod` and `vs.sum`, and ` ```vertex ` /
` ```vs ` code blocks in Markdown.

The grammar follows `src/doc/reference/grammar.md` in the compiler repo: Rust's
grammar with the usage guide's fourteen exceptions.

## What's highlighted

- `package main`, and the visibilities `public` and `internal` (`internal func`)
- imports: `import "fs"`, `import { HashMap as Map } from "collections"`,
  `import http, { Error } from "http"`
- `@` attributes and their arguments (`@derive(Debug)`, `@cfg(target_os = "linux")`)
- declarations: `func`, flat receivers (`func (t: &Task) isOpen()`), parameters,
  `struct`, `enum`, `union`, `trait`, `class`, `type`, `implement<…>`,
  `let`, `var`, `weak var`, `const`, `static`
- lifetimes without `'`: `&a T`, `&static string`, `<a, T>`, `MutexGuard<a, T>`,
  `for<a>`
- labels without `'`: `outer: loop { break outer }`
- the built-in types (`int32`, `uint`, `float64`, `string`, `never`, `cstring`,
  `c_int`, …) and built-ins (`println`, `format`, `vec[…]`, `assert`, `panic`, …)
- format placeholders in the built-ins' strings: `println("{name} {:?}", x)`, `{{`
- strings: escapes, raw `r#"…"#`, byte `b"…"`, C `c"…"`, chars `'a'`, `b'a'`
- numbers: decimal, hex, octal, binary, floats, suffixes (`1u8`, `2.5f32`)
- doc comments (`///`, `/** */`) with `` `code` ``, nested block comments; Rust's
  `//!` and `/*!` as errors (`///` above `package` documents a package)
- generic brackets told apart from comparisons by spacing: `Vec<T>` vs `a < b`
- Rust keywords Vertex reserves (`fn`, `pub`, `mod`, `move`, …) as errors, as `vsc` reports them

In `vs.mod`: the directives (`module`, `version`, `vertex`, `require`, `link`,
`workspace`) and their `( … )` blocks, module names, the sources `git` and
`path` with `rev`, `tag`, `branch` and `dir`, URLs, versions, `//` comments,
and unknown directives as errors. In `vs.sum`: each line's module, version,
source and checksum.

## Develop

```bash
npm ci
npm test            # checks test/cases.json
node test/tokenize.js dump source.vtx file.vs      # each token and its scopes
node test/tokenize.js dump source.vsmod vs.mod     # the same for vs.mod (source.vssum: vs.sum)
node test/tokenize.js invalid source.vtx **/*.vs   # tokens scoped invalid.*
```

Package and install locally:

```bash
npx @vscode/vsce package
code --install-extension vscode-vertex-*.vsix
```
