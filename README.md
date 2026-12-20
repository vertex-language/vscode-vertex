# Vertex Language Support

Syntax highlighting in VS Code for [Vertex](https://github.com/vertex-language/vertex):
`.vs` source files, a module's `vs.mod` and `vs.sum`, and ` ```vertex ` / ` ```vs `
code blocks in Markdown. Up to date with **Vertex 0.2.1** and the v2 errors (`raises`, `raise`, `try … except`)
that follow it.

## Install

The extension isn't on the Marketplace, so install it from a package. VS Code won't
update it on its own, so reinstall after each release.

```bash
npm ci
npx @vscode/vsce package
code --install-extension vscode-vertex-8.2.0.vsix
```

To see which version is installed: `code --list-extensions --show-versions | grep vertex`.

## Develop

```bash
npm test                                         # checks test/cases.json
node test/tokenize.js dump source.vtx file.vs    # each token and its scopes (source.vsmod, source.vssum)
node test/tokenize.js invalid source.vtx **/*.vs # tokens scoped invalid.*
node test/tokenize.js bare source.vtx **/*.vs    # words with no scope, most common first
```

The `.vs` grammar follows `src/doc/reference/grammar.md` in the compiler repo, plus the
`macro` items Vertex 0.2 added. The `vs.mod` and `vs.sum` grammars follow the Pkl
reader in `src/tools/vertex`. To check against a Vertex checkout, run `invalid` over
its sources. The only expected hits are the compiler's own tests of rejected syntax:

```bash
find ../vertex -name '*.vs' -not -path '*/target/*' -print0 | xargs -0 node test/tokenize.js invalid source.vtx
```

Release notes are in [CHANGELOG.md](CHANGELOG.md).
