# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.12.0] - 2026-12-17

Agentica 0.46.0 syntax. CI validates the grammar against that release.

### Added

- `comptime for` and `comptime if` parse as the `for` and `if` nodes, with a `comptime` token first.
- An attribute line above a struct or a function, `@Derive(key, Orm.row)` or `@Derivation(row)`, parses as an `attribute` of the definition, with an `attribute_argument` for each name.
- `host module Name ... end` parses as `host_module_block`. `host` alone stays a name.
- Highlights for the new forms. Tags for host modules.

### Changed

- **Breaking:** `comptime` is a reserved word, as in Agentica 0.45.0, so it is no longer a name.

## [0.11.0] - 2026-11-30

Agentica 0.40.0 syntax. CI validates the grammar against that release.

### Added

- A line that starts with `|>` continues the line before it, so a pipe chain can span lines without parentheses, as `agentica fmt` writes it. Comment lines between the two are skipped; a blank line ends the chain.

## [0.10.0] - 2026-11-25

Agentica 0.38.0 syntax. CI validates the grammar against that release.

### Added

- Safe navigation, `o&.name` and `o&.name(args)`, parses as `safe_field_access` and `safe_method_call`, with the same precedence as `.`. A line that starts with `&.name` continues the line before. CI validates the grammar against Agentica 0.38.0.

## [0.9.0] - 2026-11-20

Agentica 0.35.1 syntax. CI validates the grammar against that release.

### Fixed

- Generic types in expressions, such as `Box[Int]` and `Alias.Pair[Int, String]`, parse as `type_application`. Uppercase constant accesses such as `Alias.VALUES[OFFSET]` still parse as `index`.
- A type with more than one module segment, `TUI.Raw.Screen` or `A.B.C[T]`, parses: `scoped_type_identifier` nests to the left, its `name` is the last segment and its `module` the path before it.

## [0.8.0] - 2026-11-16

### Fixed

- The body of a `<<~EAG` heredoc is raw text: `#{ b: 1 }` and `\q` in it no longer give `ERROR` nodes.

### Added

- A `##` doc comment is also highlighted as `@comment.documentation`: the comment is `##` alone or `##` and a space, so `###` lines are not docs.
- CI parses the Agentica 0.33.0 corpus with `npm run parse-corpus`.

## [0.7.0] - 2026-11-13

Agentica 0.31.0 syntax.

### Added

- A `private` line in a file, a `module` block or a struct body parses as
  `private_line`, a sibling of the declarations or fields around it: what
  comes after it is private. Only the word alone on its line (a comment may
  follow) is a `private_line`, so `private` stays a name for a function, a
  local, a parameter, a field, a named argument and a map key. Highlighted as
  `@keyword`.
- Corpus tests for named arguments (`check(gen, verbose: true)`) in every call
  form: method calls, `M.f(a: 1)`, pipes, trailing blocks, and values that are
  lambdas or maps.

### Removed

- **Breaking:** `export` before a declaration (`export def`, `export struct`,
  `export enum`, `export type`, `export NAME = ...`, `export module`, a member
  of an `extern` block) no longer parses, and the `export` node is gone: a
  declaration is public unless it comes after `private`. `export Alias.name`
  still parses as `reexport`.

### Fixed

- `break` and `next` followed by spaces, a comment or a CRLF line ending keep
  their text: the node no longer has zero width, so they are highlighted.

## [0.6.0] - 2026-11-12

Agentica 0.30.x syntax.

### Added

- Lambdas `->(x) { x * 2 }`, `->(x: Int) { ... }` and `-> { 42 }` parse as
  `lambda`, with `lambda_parameters` and a `body` that may span lines. A
  lambda in an argument list, and `xs |> map(->(x) { x * 2 }) |> sum()`, parse
  as before.
- Brace blocks `xs.each { |x| puts(x) }` parse as `brace_block`, a `block` of a
  `call` or `method_call`.
- A call takes a block without `()`: `run do ... end`, `n = twice do |x| x * 3
  end`, `[1].each do |x| ... end` and `twice { |x| x + 1 }`.
- One-line definitions `def f(x: Int) -> Int = x * 2` (the expression is the
  `value` of the `function_definition`).
- Guards `return x if c`, `return if c`, `break if c` and `next if c` parse as
  `guard`; `break` and `next` before `if` are loop control.
- Module blocks `module Name ... end` and `export module` parse as
  `module_block`.
- A `case` as the right side of an assignment or the value of a `return`, and
  several patterns in one arm (`"ex", "px" -> ...`).
- A type with two or more arguments as a value, `Map[String, Int]` in
  `JSON.decode(text, Map[String, Int])`, parses as `type_application`.
- Builtin nested names (`OpenSSL.Digest`, `HTTP.Request`, `Logger.Event`,
  `TLS.Context`, ...) parse as a `scoped_type_identifier` in a type and a
  `type_path` in an expression.
- `lambda` and `brace_block` are scopes in `locals.scm`, and `module_block` is
  a tag.
- `script/parse-agentica-repo.sh` also parses `compiler/` of the Agentica
  repository.

### Changed

- The highlights query has no list of builtin names: a capitalized name is a
  `@type` (`Int`, `String`, `HTTP.Request`: both names of `A.B`), and the left
  side of `X.y(...)` is a `@module`, as for a user's own names. `@type.builtin`
  is no longer used.

## [0.5.0] - 2026-11-07

### Added

- `extern module "lib" ... end` blocks (Agentica 0.26.0) parse as
  `extern_module_block`, with the library in the `library` field. Members are
  `extern_function_definition` (`def` and `compute def`, with Agentica types
  and names that may end in `?` or `!`) and `module_resource_definition`
  (`resource Name`, with no `free:`). Highlighted and tagged like `extern`.
- `Codec`, `TaskDown`, `TaskExit` and `TaskRef` are highlighted as builtin
  types: the builtin type list of the highlights query matches the names
  Agentica 0.26.0 reserves.

## [0.4.0] - 2026-11-04

### Added

- Regex literals `/pattern/flags` parse as `regex`, with `regex_content`,
  `escape_sequence` and `regex_flags`, where an expression starts; a `/`
  after a value stays division. Highlighted as `@string.regexp`.
- Hex, binary and octal integers (`0xFF`, `0b1010`, `0o755`, with `_`
  between digits) parse as `integer`.
- `Bytes` is highlighted as a builtin type.
- `Optional` is highlighted as a builtin type, and `none` as a builtin
  constant.
- The builtin type list of the highlights query matches the names Agentica
  0.23.0 reserves, including `Math`, `Set`, `Test`, `LogLevel` and
  `JsonField`.
- Generic declarations: `def first[T](...)`, `struct Pool[T]` and
  `type Matrix[T] = ...` take `type_parameters`.
- Struct field defaults (`timeout_ms: Int = 30000`) parse as the `default`
  of a `field_declaration`.
- `extern "lib" ... end` blocks parse as `extern_block`, with
  `extern_function_definition` (also `compute def`, `out` parameters, `...`
  and `= "c_name"`), `callback_definition`, `resource_definition` and C
  `struct_definition` members. Highlighted and tagged like the other
  declarations.
- `export Alias.name` re-exports parse as `reexport`.
- Floats with an exponent (`1e5`, `1.5e-3`, `2.0E+10`) parse as `float`.
- A line that starts with `.name` continues the expression of the line before
  (a method chain without parentheses). Up to 64 comment lines between the two
  are skipped; after more, the line break ends the statement, which keeps
  parsing linear.
- A member read on a qualified name (`Pure.MAX_REDIRECTS.to_s`,
  `Geo.Point.members`) parses as `field_access` or `method_call` on a
  `type_path`.

### Removed

- `BDD`, `HTTP`, `HttpBody`, `HttpWriter`, `Request` and `Response` are no
  longer highlighted as builtin types: they are not builtin names (`BDD` and
  `HTTP` are `std/` import aliases).

## [0.3.0] - 2026-10-20

### Added

- Case guards: `pattern if condition -> body`, as the `guard` field of
  `case_arm`.
- Nested patterns: the `pattern_bindings` of a variant hold literals, `_`,
  negative numbers and variants, as in `ok(Reading.Value(0))`.
- Default parameter values: `name: Type = expression`, as the `default` field
  of `parameter`.
- Heredocs `<<~NAME`: a `heredoc_beginning` in the expression and a
  `heredoc_body` extra with `heredoc_content`, `escape_sequence`,
  `interpolation` and `heredoc_end`, emitted by the external scanner. The
  highlights query marks them as strings.
- Digit separators in number literals: `1_000`, `0.000_5`.

### Fixed

- `script/parse-agentica-repo.sh` reads the current golden format of the
  interpreter (`ERROR LEX-...` lines in `.expected` and `.linked` files) to
  find the fixtures that are invalid on purpose.

## [0.2.1] - 2026-10-20

### Fixed

- The published crate includes the `LICENSE` file.
- `src/parser.c` is regenerated, so the language metadata reports the release
  version.

## [0.2.0] - 2026-10-16

### Added

- Rust bindings: a `tree-sitter-agentica` crate exposing `LANGUAGE`,
  `NODE_TYPES` and the highlights, locals and tags queries, so Rust tools can
  depend on the grammar by git revision.
- Module constants: `NAME = expr` and `NAME: Type = expr` at the top level,
  `export` in front to share them. `constant_definition` nodes; the
  highlights and tags queries mark them.
- Named imports: `import {area, Square as Sq} from "shapes"`, as an
  `import_list` of `import_name` nodes (`name`, `rename`).
- The pipe operator `x |> f(a)` as a `pipe` node, with the `|>` precedence of
  the Agentica grammar (below `+`, above the comparisons).
- Type aliases using `type Name = Type`, including exported aliases, with a
  `type_alias_definition` node.

### Changed

- **Breaking:** the import syntax follows Agentica. `import Models from
  "models"` replaces `import "models" as Models`, and the `import` node's
  `path` now follows the `from` keyword. The old form no longer parses.

## [0.1.0] - 2026-10-13

### Added

- A tree-sitter grammar for the core Agentica language: imports and exports;
  `def`, `struct` and `enum` declarations (generic enums included); assignments
  and compound assignments; `if`/`elsif`/`else`, `while`, `for`, `case` with
  patterns, `return`, `break` and `next`; expressions with Agentica's operator
  precedence, ranges, `try`, calls, module calls, method calls, field access,
  indexing, function references, constructors, enum variants, lists, maps,
  `do ... end` blocks with typed parameters, and strings with escapes and
  nested `#{...}` interpolation.
- Node types with fields (`name`, `parameters`, `return_type`, `body`,
  `receiver`, `method`, `arguments`, `block`, ...) for queries and ast-grep
  patterns.
- An external scanner for significant newlines (ignored inside brackets but
  kept in `do` blocks written there), `name!=` against the `?`/`!` name
  suffixes, stand-alone `break`/`next`, the `do` of loop and `case` headers,
  and string text.
- `highlights.scm`, `tags.scm` and `locals.scm` queries, with a highlight test.
- Corpus tests for every construct, and `script/parse-agentica-repo.sh`, which
  parses every Agentica source of the interpreter repository and its site
  examples, skipping only fixtures that are invalid on purpose.
- ast-grep support: an `agentica` custom language in `ast-grep/sgconfig.yml`
  and the `quadratic-append` rule, which warns on `xs = xs.push(y)` and String
  `s += t` inside `while`/`for` loops, with rule tests.

[0.12.0]: https://github.com/agentica-lang/tree-sitter-agentica/releases/tag/v0.12.0
[0.11.0]: https://github.com/agentica-lang/tree-sitter-agentica/releases/tag/v0.11.0
[0.10.0]: https://github.com/agentica-lang/tree-sitter-agentica/releases/tag/v0.10.0
[0.9.0]: https://github.com/agentica-lang/tree-sitter-agentica/releases/tag/v0.9.0
[0.8.0]: https://github.com/agentica-lang/tree-sitter-agentica/releases/tag/v0.8.0
[0.7.0]: https://github.com/agentica-lang/tree-sitter-agentica/releases/tag/v0.7.0
[0.6.0]: https://github.com/agentica-lang/tree-sitter-agentica/releases/tag/v0.6.0
[0.5.0]: https://github.com/agentica-lang/tree-sitter-agentica/releases/tag/v0.5.0
[0.4.0]: https://github.com/agentica-lang/tree-sitter-agentica/releases/tag/v0.4.0
[0.3.0]: https://github.com/agentica-lang/tree-sitter-agentica/releases/tag/v0.3.0
[0.2.1]: https://github.com/agentica-lang/tree-sitter-agentica/releases/tag/v0.2.1
[0.2.0]: https://github.com/agentica-lang/tree-sitter-agentica/releases/tag/v0.2.0
[0.1.0]: https://github.com/agentica-lang/tree-sitter-agentica/releases/tag/v0.1.0
