# Case 1 — MD058 misfire inside ```markdown fence

This file is a documentation-style markdown that contains an *example* of markdown
output inside a fenced code block. The table at line 9 is **inside** a
```` ```markdown ```` fence — i.e. it is illustrative content, not real markdown.

A correct linter must not touch it.

```markdown
# Title

## Section
| a | b |
| - | - |
| 1 | 2 |
```

End of file.
