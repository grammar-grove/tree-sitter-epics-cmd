# tree-sitter-epics-cmd

[![CI](https://github.com/grammar-grove/tree-sitter-epics-cmd/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-epics-cmd/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for EPICS IOC shell command files (`.cmd`), maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Forked from [epics-extensions/tree-sitter-epics](https://github.com/epics-extensions/tree-sitter-epics), with only the history of the
`epics-cmd` directory carried over, at commit `294034b687ec3f71bd9d678b593b640f4bf3b18e`. The shared macro helper from upstream's
`common/common_grammar.js` is bundled as `grammar/common_grammar.js`. Upstream changes are merged in by hand; the
[polyrepo](https://github.com/grammar-grove/polyrepo) records the last synced commit.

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

[MIT](LICENSE), with the upstream author's copyright retained.
