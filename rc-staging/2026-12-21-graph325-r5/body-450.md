## Problem

Part of #325, the `[complete]` spans item; the rest of that issue is already fixed on main. @suhaanthayyil noted there that `[complete]` spans exclude Python decorators and C++ `template<>` lines, while C# attributes are included.

tree-sitter puts that syntax outside the declaration node. Python nests a decorated function or class under `decorated_definition`, and C++ nests a template under one `template_declaration` per head. The parser read the symbol's lines, source range and body hash from the inner node, so on main:

```
1. app.py:13-16 fibonacci_number [complete]              @logged and @functools.lru_cache(...) on 11-12 left out
1. calc.cpp:4-10 accumulate_values [complete]            template <typename T> on 3 left out
1. calc.cpp:15-17 Matrix.scale_matrix_entry [complete]   the member template's head on 14 left out
```

The agent guide says a `[complete]` body needs no re-read, so an agent was told it had the whole definition without the decorators that change what it does. Java, C# and Kotlin keep annotations inside the declaration node, so their symbols already start at them.

## Change

- `declarationWrapper` and `extendEntityToDeclarationWrapper` in parser.go. A Python symbol whose parent is `decorated_definition` starts there. A C++ symbol starts at its outermost `template_declaration`, since an out-of-class member template of a class template has two heads. The start line and body hash come from the wrapper, as `cPlusPlusDeclarationSpan` already does for in-class member template declarations. The signature, name line and end line stay as the declaration node gives them, so compound IDs and `#sig:` suffixes don't change.
- Relations don't change. The symbol keeps its declaration's own first line in a private `declarationLine`, and its byte range stays the declaration's, so the relation scans read from where they read on main (`relationStartLine`, `relationBlockFromLines`): the per-symbol call and route scans, the file-level call scan's masking, the Python decorator route scans, similarity shingles, local reachability, the nearest-candidate tie-break, lexical parents and the dependents count in `diff`. Entities are also still ordered by that line, so `#sig:` ordinals and containers come out as on main. A call in a decorator, such as `@retry(3)` or an aliased `@reg("x")`, stays with the module and resolves through the module's imports, and a decorator argument spelled like a parameter (`@configure(value)` above `def handle(value)`) is not read as the function forwarding it. The synthetic route, tool and workflow records keep their source's declaration line too, so the file-level scan masks a decorated tool handler's synthetic record from the same line as the handler and keeps the module's call to its decorator.
- The search type card renders and points at a container from its declaration line as well. From the first decorator, `@dataclass(frozen=True)` above `class Point` would open a parenthesis before the name, and `searchTypeCardEntryDeclares` drops a container that does that. The search cache and the SQLite store carry the declaration line the way they carry the name line (`SymbolDeclarationLines`, a `declaration_line` column, store v6), so a warm search shows the same card as a cold one.
- The fingerprint, which `diff` uses to pair renames, combines the wrapper text with the fingerprint the declaration already had. `entityFingerprintSource` leaves the name out by dropping the block's first line, which over the whole block would be a decorator, so a renamed decorated function would otherwise show as removed plus added.
- A C++ head counts only when the unmasked source between it and what it heads has no `;`, `{` or `}` outside the head's own parameter list, requires clause and comments. tree-sitter parses the masked source, and the C++ masking blanks a `= delete` line such as `const _Tp* addressof(const _Tp&&) = delete;` while leaving the `template<typename _Tp>` above it, which tree-sitter then nests whatever follows under. In the libstdc++ corpus, before this check, that put a deleted overload's head on two functions and a converting constructor's head on a destructor. Masked attributes, `#if` lines and `_GLIBCXX_NODISCARD` between a head and its declaration keep the head.
- IdentityRevision 15 -> 16, since #449 took 15 for the Markdown fence fix. The goldens are refreshed, and only their header changes.
- A CHANGELOG entry, and a sentence in snapshot-format.md on where a SCIP definition occurrence lands for these declarations.

After this change the three results above read `app.py:11-16`, `calc.cpp:3-10` and `calc.cpp:14-17`, each still `[complete]`.

## Behavior changes worth a look

I compared snapshots from main and from this branch on two corpora: 305 Python files (the 3.13 standard library plus a few packages) and 563 libstdc++ headers.

| | Python | C++ |
|---|---|---|
| symbols whose start moved up | 741 of 7,646 | 6,622 of 23,136 |
| body hash changed | 741 | 6,676 |
| symbol IDs, signatures, end lines, containers or order changed | 0 | 0 |
| relations changed, other than evidence line ranges | 0 | 0 |

- A relation's evidence range is its source symbol's span, so it now starts at the first decorator or head too, and so does a Python route endpoint's location. Everything else on every relation is byte-identical to main.
- An edit to a decorator or a template head is now a body change in `diff`. The 54 C++ body hashes beyond the moved starts are templates whose head sits on the declaration's own line.
- `def`, `impact` and the SCIP definition occurrence report the first decorator or template line, as they already do for an annotated Java method.
- Search reads the whole span, decorators included, when it scores a callee's body or compares related sites for near-duplicates.

Not covered: TypeScript method decorators and Rust `#[...]` attributes are siblings of the declaration rather than a wrapper, so those symbols still start below them. That needs a different rule, deciding which preceding siblings belong to the declaration, so I left it out.

## Tests

`internal/sem/declaration_wrapper_test.go` adds eleven tests:

- Python spans, declaration line, name line and signature for a function with a multi-line decorator call, a `@property` method, an undecorated method and a `@dataclass` class.
- A decorator edit changes the body hash and not the signature.
- C++ spans for a function template, a class template, an in-class member template, an out-of-class member template with two heads and a full specialization, with the relation scans starting below every head.
- A template head edit changes the body hash and not the signature.
- A route decorator below another decorator keeps its route.
- `SearchRepository` returns the decorated function as 4-9 with its decorators and the complete-symbol signal.
- A rename of a decorated function or a function template with an unchanged body keeps its fingerprint and reads as a rename in `compareEntities`, while a decorator or head edit changes it.
- Calls in decorators above a Python class, a function and a tool handler, through an aliased import, and in a class template's default argument stay on the file, and a decorator argument named like a parameter makes no relation from the function.
- The type card shows `class Point:` at its own line under `@dataclass(frozen=True)`.
- The declaration line survives a warm complete cache, a selective view derived from it and the SQLite store.
- No template or plain function takes a head left by a deleted overload, qualified or not, including after an unexpanded macro, while a second head, a requires clause, a reference return type and masked attributes or `#if` lines keep their head.

Seven fail on main. The route, decorator-call and type card tests pass on main and fail if the scans or the card read from the symbol's first line, and the cache test fails if the search cache or the store drops the declaration line. `TestSearchStoreRoundTripsSnapshot` now includes a decorated function, so its store and JSON round trip covers the new column.

`go test ./...` passes except three tests that fail the same way on main in my environment: `TestWorktreeSnapshotCacheProbeDoesNotRunGitFilters` (internal/sem), `TestGitGrepsDoNotRecurseIntoConfiguredSubmodule` (internal/gitutil) and the `TestEnsureRepo*` group (cmd/graph-bench).
