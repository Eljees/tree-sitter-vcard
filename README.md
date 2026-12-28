# tree-sitter-vcard

[![CI](https://github.com/grammar-grove/tree-sitter-vcard/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-vcard/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for vCard, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Forked from [TitouanReal/tree-sitter-vcard](https://github.com/TitouanReal/tree-sitter-vcard) and detached from its fork network. Upstream changes are merged in by hand; the [polyrepo](https://github.com/grammar-grove/polyrepo) records the last synced commit.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

Upstream's grammar is under [Apache-2.0](LICENSE-Apache-2.0) and [MIT](LICENSE), with upstream copyright lines retained; Grammar Grove's changes are under the [MIT License](LICENSE).
