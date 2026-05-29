# rumdl `check` vs `--fix` disagreement — minimal reproduction

Reproduces a bug in [rumdl](https://github.com/rvben/rumdl) **0.2.3** where
`rumdl check --fix` applies fixes that `rumdl check` does not report as
violations. In one case the fix actively **corrupts file content**.

## TL;DR

`rumdl check` correctly skips content inside fenced code blocks. `rumdl check
--fix` does not — it applies fixes to text inside fences as if it were real
markdown. The fixer's own output exposes the discrepancy:

```text
Fixed: Fixed 4/2 issues in 3 files
       ^^^^^   ^
       │       └── number of issues `check` reported
       └────────── number of fixes `--fix` applied
```

## Environment

- `rumdl --version` → `rumdl 0.2.3`
- macOS 14, but reproduces anywhere rumdl 0.2.3 runs.
- No special configuration. `.rumdl.toml` in this repo is empty other than a
  comment; the bug reproduces against stock defaults.

## Repository contents

| File | Role | Expected `check` result | Actual `--fix` behaviour |
|---|---|---|---|
| `case1-md058-in-fence.md` | Table wrapped in a ```` ```markdown ```` fence (illustrative content) | 0 issues | Applies MD058 fix inside the fence |
| `case2-nested-fence-corruption.md` | Nested fence inside a blockquote, wrapped in a four-backtick fence (illustrative content) | 0 issues | **Corrupts** the inner fence markers: ` > ``` ` becomes ` > `text `` ` |
| `case3-control-no-fence.md` | Same table as Case 1 but **not** inside a fence | 2 issues (MD022, MD058) | Applies 2 fixes — `check` and `--fix` agree ✅ |

## Reproduce

```bash
git clone <this-repo> && cd playground-rumdl-fix-bug
rumdl --version    # must be 0.2.3
```

### Step 1 — `rumdl check .`

```text
case3-control-no-fence.md:9:1: [MD022] Expected 1 blank line below heading [*]
case3-control-no-fence.md:10:1: [MD058] Missing blank line before table [*]

Issues: Found 2 issues in 1/3 files (10ms)
Run `rumdl fmt` to automatically fix 2 of the 2 issues
```

Only **case 3** (the control, no enclosing fence) is reported. Cases 1 and 2
are correctly silent — their tables/fences live inside ```` ```markdown ```` fences.

### Step 2 — `rumdl fmt --diff .` (preview without writing)

```text
--- case3-control-no-fence.md
+++ case3-control-no-fence.md (fixed)
…
--- case1-md058-in-fence.md
+++ case1-md058-in-fence.md (fixed)
…
--- case2-nested-fence-corruption.md
+++ case2-nested-fence-corruption.md (fixed)
…

Would fix: Would fix 4/2 issues in 3 files (11ms)
```

**Note `4/2`** — four fixes proposed, two issues actually reported by `check`.
The extra two fixes target the inside-fence content from cases 1 and 2.

### Step 3 — `rumdl check --fix .` (apply for real, then `git diff`)

```bash
rumdl check --fix .
git diff
```

```diff
diff --git a/case1-md058-in-fence.md b/case1-md058-in-fence.md
@@ -10,6 +10,7 @@ A correct linter must not touch it.
 # Title

 ## Section
+
 | a | b |
 | - | - |
 | 1 | 2 |

diff --git a/case2-nested-fence-corruption.md b/case2-nested-fence-corruption.md
@@ -8,9 +8,10 @@ appear literally inside it.
 The fixer mutates the inner fence markers themselves.

 ````markdown
-> ```
+> `text ``
 > console.log('Hello World!');
-> ```
+>
+> `text ``
 ````

diff --git a/case3-control-no-fence.md b/case3-control-no-fence.md
@@ -7,6 +7,7 @@ demonstrates that `check` and `fix` produce *consistent* results when the
 content is real markdown rather than illustrative content inside a fence.

 ## Section
+
 | a | b |
 | - | - |
 | 1 | 2 |
```

The case 3 diff is expected. The case 1 diff is unwanted (mutates an example
inside an illustrative fence). The **case 2 diff is data corruption** — the
three-backtick fence markers `` ``` `` have been rewritten to the literal
string `` `text `` ``, which is no longer valid markdown for what the example
is trying to demonstrate.

### Step 4 — restore

```bash
git restore .
```

## Why this matters

In documentation-heavy repos, ```` ```markdown ```` fences are common — they're
how authors illustrate "here's what valid markdown looks like" without the
linter touching the example. Applying `rumdl check --fix` unattended can:

1. **Silently change** files the linter never flagged (surprising — `check`
   should be a sound preview of `--fix`).
2. **Actively corrupt** content when the illustrative example contains nested
   fences — the very thing the outer fence exists to escape.

Discovered while migrating Microsoft Loop's office-bohemia monorepo from
markdownlint to rumdl. Five real files in that repo exhibited the same pattern
and one of them was case 2 — a Copilot markdown reference document whose
nested-fence-in-blockquote example was being mangled by `rumdl fmt`.

## Likely cause

`rumdl check` runs each rule against a token stream that respects fenced code
block boundaries. The `--fix` pipeline applies replacements based on a
different (looser) view of the document — either text-level regex
substitution, or a token walk that does not filter out content inside
fences. The two paths should share the same "is this token inside a code
fence?" predicate; they currently do not.

Candidate rules involved in this repo's repro: **MD058** (blanks-around-tables)
and **MD022** (blanks-around-headings) for cases 1/3; the case 2 mutation
appears to be from a rule that targets bare ` ``` ` lines without respecting
the enclosing four-backtick fence (possibly MD040, MD046, or fence-closure
logic).

## Suggested fix surface in rumdl

`src/rules/md058_blanks_around_tables.rs` and any rule that produces fixes via
line-level rewriting should consult the same skip-context used by the check
path (see `src/utils/skip_context.rs`) before applying any replacement.
