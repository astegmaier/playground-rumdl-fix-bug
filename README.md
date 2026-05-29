# rumdl `check` vs `--fix` disagreement — minimal reproduction

Reproduces a bug in [rumdl](https://github.com/rvben/rumdl) **0.2.3** where
`rumdl check --fix` applies fixes that `rumdl check` does not report as
violations. In one case the fix actively **corrupts file content**.

> **Status: fixed upstream in rumdl 0.2.4.**
> - Issue: [rvben/rumdl#643](https://github.com/rvben/rumdl/issues/643)
>   — "myst: nested backticks are not handled correctly" (filed against 0.2.3 by henryiii).
> - Fix: commit
>   [`bd23ad15`](https://github.com/rvben/rumdl/commit/bd23ad15e02499100f9d76ed24e9aae16b8750b6)
>   — "fix(embedded): gate markdown code block formatting behind code-block-tools opt-in",
>   landed directly on `main` (no PR), released in 0.2.4.
>
> This repo pins **0.2.3** via `pnpm` so the bug is still reproducible for
> investigation, regression-testing, or historical reference. Bump the
> `rumdl` devDependency to `0.2.4` to confirm the fix (see Step 5 below).

## TL;DR

`rumdl check` honors the documented "embedded markdown linting is opt-in" gate
(`[code-block-tools.languages.markdown]`). `rumdl check --fix` did not — it
ran the recursive embedded formatter unconditionally, silently rewriting the
contents of ```` ```markdown ```` fences that `check` never reported.

The fixer's own output exposes the discrepancy:

```text
Fixed: Fixed 4/2 issues in 3 files
       ^^^^^   ^
       │       └── number of issues `check` reported
       └────────── number of fixes `--fix` applied
```

## Setup

```bash
git clone <this-repo> && cd playground-rumdl-fix-bug
pnpm install        # installs rumdl@0.2.3 pinned in package.json
pnpm rumdl:check    # uses node_modules/.bin/rumdl, not any global install
```

`package.json` pins `rumdl@0.2.3` exactly. `node_modules/.bin/rumdl` is the
binary used by every script — your global rumdl (whatever version) is not
involved.

## Repository contents

| File | Role | Expected `check` result | Actual `--fix` behaviour (0.2.3) |
|---|---|---|---|
| `case1-md058-in-fence.md` | Table wrapped in a ```` ```markdown ```` fence (illustrative content) | 0 issues | Applies MD058 fix inside the fence |
| `case2-nested-fence-corruption.md` | Nested fence inside a blockquote, wrapped in a four-backtick fence (illustrative content) | 0 issues | **Corrupts** the inner fence markers: ` > ``` ` becomes ` > `text `` ` |
| `case3-control-no-fence.md` | Same table as Case 1 but **not** inside a fence | 2 issues (MD022, MD058) | Applies 2 fixes — `check` and `--fix` agree ✅ |

## Reproduce

### Step 1 — `pnpm rumdl:check`

```text
case3-control-no-fence.md:9:1: [MD022] Expected 1 blank line below heading [*]
case3-control-no-fence.md:10:1: [MD058] Missing blank line before table [*]

Issues: Found 2 issues in 1/3 files
Run `rumdl fmt` to automatically fix 2 of the 2 issues
```

Only **case 3** (the control, no enclosing fence) is reported. Cases 1 and 2
are correctly silent — their tables/fences live inside ```` ```markdown ```` fences.

### Step 2 — `pnpm rumdl:fmt-diff` (preview without writing)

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

Would fix: Would fix 4/2 issues in 3 files
```

**Note `4/2`** — four fixes proposed, two issues actually reported by `check`.
The extra two fixes target the inside-fence content from cases 1 and 2.

### Step 3 — `pnpm rumdl:fix` (apply for real, then `git diff`)

```bash
pnpm rumdl:fix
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

### Step 5 — confirm 0.2.4 fixes it

```bash
pnpm add -D rumdl@0.2.4
pnpm rumdl:check     # still reports 2 issues (case 3 only)
pnpm rumdl:fmt-diff  # now reports "Would fix: 2/2 issues in 1 file" — the bug is gone
```

## Why this matters

In documentation-heavy repos, ```` ```markdown ```` fences are common — they're
how authors illustrate "here's what valid markdown looks like" without the
linter touching the example. Running `rumdl check --fix` unattended on 0.2.3 can:

1. **Silently change** files the linter never flagged (surprising — `check`
   should be a sound preview of `--fix`).
2. **Actively corrupt** content when the illustrative example contains nested
   fences — the very thing the outer fence exists to escape.

Discovered while migrating Microsoft Loop's `office-bohemia` monorepo from
markdownlint to rumdl. Five real files in that repo exhibited the same pattern
and one of them was case 2 — a Copilot markdown reference document whose
nested-fence-in-blockquote example was being mangled by `rumdl fmt`.

## Root cause (per the upstream fix commit)

From [`bd23ad15`](https://github.com/rvben/rumdl/commit/bd23ad15e02499100f9d76ed24e9aae16b8750b6):

> Embedded markdown linting is documented as opt-in via the built-in "rumdl"
> tool in `[code-block-tools.languages.markdown]`. The check path honored that
> gate, but the fix path ran the recursive embedded formatter unconditionally,
> so `rumdl check --fix` and `rumdl fmt` silently rewrote the contents of
> ```` ```markdown ```` code blocks that `check` never reported. For documents
> that show MyST/RST examples this corrupted content the author wrote verbatim
> inside a fence.

The fix gates both `--fix`-path call sites with `should_lint_embedded_markdown`,
matching the check path. After 0.2.4, embedded-markdown reformatting is only
performed when the user opts in — restoring the invariant that `--fix` only
changes what `check` reports.
