# Oxc organization inventory

Snapshot of the oxc-project GitHub organization, taken 2026-11-07. Read it only for a request about the whole organization or several of its repos. Refresh any row before you rely on it.

Queried the public GitHub organization API using `type=all&per_page=100&page=N`. Page 1 returned **68 repositories**, fewer than the page size, so pagination terminated with all 68 returned public repositories classified below. The loop advanced only when a page contained 100 items. A redundant page-2 request later hit GitHub's unauthenticated rate limit; that error is **not** evidence of an empty page. No private repositories are claimed. [Inventory endpoint, page 1](https://api.github.com/orgs/oxc-project/repos?type=all&per_page=100&page=1), [GitHub pagination contract](https://docs.github.com/en/rest/using-the-rest-api/using-pagination-in-the-rest-api)

The API supplied `archived`, `fork`, license detection, description, and `pushed_at`. Classifications below are research judgments, using repository descriptions and READMEs. A GitHub `fork=false` flag does not mean source is original: several explicitly describe themselves as forks. An absent license or `NOASSERTION` means **unverified**, not public domain. Source manifests override coarse license detection where checked. A recent push is an activity signal, not proof of release quality or an SLA.

Legend: **T** end-user tool; **L** reusable library; **E** integration/editor/adapter; **I** internal, infrastructure, docs, tests or assets; **F** fork/support component; **A** archived. Categories can overlap. Every repository name links to its owning primary source. `?` means a usable software license was not established by this pass. Non-archived unless marked A.

| # | Repository | Class | Role / license evidence |
|---|---|---|---|
| 1 | [unicode-id](https://github.com/oxc-project/unicode-id) | L/F | Identifier-character tables; manifest MIT OR Apache-2.0. |
| 2 | [estree-conformance](https://github.com/oxc-project/estree-conformance) | I | AST conformance fixtures/checks; ?. |
| 3 | [unicode-id-start](https://github.com/oxc-project/unicode-id-start) | L/F | Identifier properties; GitHub fork; manifest `(MIT OR Apache-2.0) AND Unicode-3.0`. |
| 4 | [javascript-parser-in-rust](https://github.com/oxc-project/javascript-parser-in-rust) | I/A | Archived tutorial, not a maintained parser recommendation; ?. |
| 5 | [oxc](https://github.com/oxc-project/oxc) | T/L | Main monorepo: Oxlint, Oxfmt, parser, transform, minify and Rust infrastructure; MIT. |
| 6 | [oxc-assets](https://github.com/oxc-project/oxc-assets) | I | Logos/artwork; LICENSE is CC-BY-NC-SA-4.0, **not a FOSS software license**. |
| 7 | [bench-javascript-parser-written-in-rust](https://github.com/oxc-project/bench-javascript-parser-written-in-rust) | I | Parser benchmarks; ?. |
| 8 | [bench-linter](https://github.com/oxc-project/bench-linter) | I | Linter benchmarks; ?. |
| 9 | [fuzz-oxc](https://github.com/oxc-project/fuzz-oxc) | I | Fuzzing infrastructure; ?. |
| 10 | [.github](https://github.com/oxc-project/.github) | I | Organization defaults; ?. |
| 11 | [website](https://github.com/oxc-project/website) | I | Official documentation source; ?. |
| 12 | [bench-resolver](https://github.com/oxc-project/bench-resolver) | I | Resolver benchmarks; ?. |
| 13 | [aria-query](https://github.com/oxc-project/aria-query) | L/A | Archived Rust ARIA data port; MIT. Not an accessibility test runner. |
| 14 | [oxc-resolver](https://github.com/oxc-project/oxc-resolver) | L | Rust/Node module resolver; MIT. |
| 15 | [mirrors-oxlint](https://github.com/oxc-project/mirrors-oxlint) | E | pre-commit mirror; ?. |
| 16 | [eslint-plugin-oxlint](https://github.com/oxc-project/eslint-plugin-oxlint) | E | Disables overlapping ESLint rules; MIT. |
| 17 | [oxc-intellij-plugin](https://github.com/oxc-project/oxc-intellij-plugin) | E | JetBrains integration; MIT. |
| 18 | [json-strip-comments](https://github.com/oxc-project/json-strip-comments) | L/F | In-place JSON comments/trailing-comma stripping; Apache-2.0. |
| 19 | [benchmark-files](https://github.com/oxc-project/benchmark-files) | I | Benchmark corpus; ?. |
| 20 | [cargo-release-oxc](https://github.com/oxc-project/cargo-release-oxc) | I | Oxc release management; ?. |
| 21 | [oxc-ecosystem-ci](https://github.com/oxc-project/oxc-ecosystem-ci) | I | Ecosystem compatibility CI; ?. |
| 22 | [playground](https://github.com/oxc-project/playground) | T/I | Interactive exploration of Oxc; MIT. Not a project CI gate. |
| 23 | [backlog](https://github.com/oxc-project/backlog) | I | Collaborator backlog; ?. |
| 24 | [coc-oxc](https://github.com/oxc-project/coc-oxc) | E | coc.nvim lint/format integration; MIT. |
| 25 | [oxc-browserslist](https://github.com/oxc-project/oxc-browserslist) | L/F | Browser-target query engine; MIT. |
| 26 | [setup-rust](https://github.com/oxc-project/setup-rust) | I | Organization Rust CI setup; ?. |
| 27 | [monitor-oxc](https://github.com/oxc-project/monitor-oxc) | I | End-to-end monitoring; ?. |
| 28 | [bench-javascript-transformer-written-in-rust](https://github.com/oxc-project/bench-javascript-transformer-written-in-rust) | I | Transformer benchmarks; ?. |
| 29 | [bench-transformer](https://github.com/oxc-project/bench-transformer) | I | Transform/declaration benchmarks; ?. |
| 30 | [oxc-jest](https://github.com/oxc-project/oxc-jest) | E/A | Archived Jest transformer; license unverified. Do not introduce as a maintained default. |
| 31 | [oxc-node](https://github.com/oxc-project/oxc-node) | T | TypeScript/JSX Node runner; Cargo manifest MIT; root license file not located. |
| 32 | [fast-glob](https://github.com/oxc-project/fast-glob) | L/F | Rust glob matching; MIT; not automatically the npm package of the same name. |
| 33 | [oxlint-action](https://github.com/oxc-project/oxlint-action) | E | GitHub Actions wrapper; license unverified. |
| 34 | [oxc-zed](https://github.com/oxc-project/oxc-zed) | E | Zed integration; MIT. |
| 35 | [oxc-miette](https://github.com/oxc-project/oxc-miette) | L/F/A | Archived diagnostics fork; API detected Apache-2.0, full license expression not verified. |
| 36 | [oxc-index-vec](https://github.com/oxc-project/oxc-index-vec) | L/F | Typed-index vectors; GitHub detects Apache-2.0 but current Cargo package `oxc_index` declares MIT; inspect shipped notices. |
| 37 | [oxc-walker](https://github.com/oxc-project/oxc-walker) | L | JS AST walker/scope helpers; MIT. |
| 38 | [oxc-sourcemap](https://github.com/oxc-project/oxc-sourcemap) | L/F | Sourcemap implementation; manifest BSD-3-Clause (API NOASSERTION). |
| 39 | [template](https://github.com/oxc-project/template) | I | Repository scaffold; MIT. |
| 40 | [oxlint-migrate](https://github.com/oxc-project/oxlint-migrate) | T/E | ESLint flat-config migration CLI; MIT. |
| 41 | [javascript-globals](https://github.com/oxc-project/javascript-globals) | L/F | JS environment global-name data; MIT. |
| 42 | [schemars](https://github.com/oxc-project/schemars) | F | Pre-v1 schema-generation fork; GitHub fork; MIT. |
| 43 | [setup-node](https://github.com/oxc-project/setup-node) | I | Organization Node CI setup; ?. |
| 44 | [oxc-perf-wins](https://github.com/oxc-project/oxc-perf-wins) | I/A | Archived performance records; ?. |
| 45 | [tsgolint](https://github.com/oxc-project/tsgolint) | T/L | Oxlint type-aware backend; MIT. Normally consume through Oxlint. |
| 46 | [release-plz](https://github.com/oxc-project/release-plz) | I | Oxc release orchestration; ?. |
| 47 | [bench-formatter](https://github.com/oxc-project/bench-formatter) | I | Formatter benchmarks; ?. |
| 48 | [release-plz-action](https://github.com/oxc-project/release-plz-action) | F/I | GitHub fork of release-plz Action; Apache-2.0. |
| 49 | [sort-package-json](https://github.com/oxc-project/sort-package-json) | L | Rust package.json sorting; MIT; ordering differs from original npm project. |
| 50 | [editorconfig-parser](https://github.com/oxc-project/editorconfig-parser) | L | Rust EditorConfig parser; MIT. |
| 51 | [prettier-plugin-tailwindcss](https://github.com/oxc-project/prettier-plugin-tailwindcss) | F | GitHub fork; MIT. Prefer owning Tailwind Labs upstream unless Oxc integration needs this fork. |
| 52 | [oxc-toml](https://github.com/oxc-project/oxc-toml) | L/F | Taplo-derived TOML component for Oxfmt; MIT. |
| 53 | [nodejs-built-in-modules](https://github.com/oxc-project/nodejs-built-in-modules) | L | Node built-in module data; MIT. |
| 54 | [oxc-vscode](https://github.com/oxc-project/oxc-vscode) | E | VS Code extension; MIT; verified marketplace ID `oxc.oxc-vscode`. |
| 55 | [mirrors-oxfmt](https://github.com/oxc-project/mirrors-oxfmt) | E | pre-commit mirror; ?. |
| 56 | [oxc-webpack-loader](https://github.com/oxc-project/oxc-webpack-loader) | E | JS/TS transformation loader; MIT. |
| 57 | [oxc-webpack-plugin](https://github.com/oxc-project/oxc-webpack-plugin) | E | JavaScript asset minification; MIT. |
| 58 | [oxfmt-action](https://github.com/oxc-project/oxfmt-action) | E | GitHub Actions wrapper; license unverified. |
| 59 | [security-action](https://github.com/oxc-project/security-action) | I | Organization security CI; ?. Not verified as general consumer security tooling. |
| 60 | [forked-react-compiler](https://github.com/oxc-project/forked-react-compiler) | F/A | Archived React compiler fork; MIT. |
| 61 | [oxc-graphql-parser](https://github.com/oxc-project/oxc-graphql-parser) | L/F | Apollo-derived GraphQL parser for Oxfmt; Apache-2.0. |
| 62 | [oxc-css-parser](https://github.com/oxc-project/oxc-css-parser) | L/F | Raffia-derived CSS/SCSS/Sass/Less parser; MIT; not a preprocessor compiler. |
| 63 | [oxc-yaml-parser](https://github.com/oxc-project/oxc-yaml-parser) | L | YAML 1.2 comment/span-preserving parser; MIT. |
| 64 | [sponsors](https://github.com/oxc-project/sponsors) | I | Sponsorship infrastructure; ?. |
| 65 | [bench-javascript-parser](https://github.com/oxc-project/bench-javascript-parser) | I | Parser benchmarks; ?. |
| 66 | [oxc-markdown-parser](https://github.com/oxc-project/oxc-markdown-parser) | L | CommonMark/GFM parser for formatters; MIT; README describes MDX v3 as future work. |
| 67 | [tsrs](https://github.com/oxc-project/tsrs) | T/L | Rust TypeScript compiler/language-server port; Apache-2.0; pre-stable. |
| 68 | [oxc-htmlish-parser](https://github.com/oxc-project/oxc-htmlish-parser) | L | HTML/Vue/Angular template parser for formatting; MIT; dialect divergences documented. |

Archived repositories: **6** (`javascript-parser-in-rust`, `aria-query`, `oxc-jest`, `oxc-miette`, `oxc-perf-wins`, `forked-react-compiler`). API-marked forks: **4** (`unicode-id-start`, `schemars`, `release-plz-action`, `prettier-plugin-tailwindcss`); the F category deliberately includes additional manually maintained forks described by their authors.

## Evidence limits

- Coverage is **68/68 public repositories returned by the paginated API**, not private organization inventory. No source mirror or downloaded raw-response artifact was persisted; the API query and classified snapshot above are the audit record. The redundant page-2/release-list requests were rate-limited after the successful first inventory and per-repository metadata queries.
