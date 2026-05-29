# Case 3 — control: same content with no enclosing fence

The table below is **not** inside a code fence. Both `rumdl check` and
`rumdl check --fix` should agree that there is exactly **one** MD058 violation
here (missing blank line before the table). This case is the control; it
demonstrates that `check` and `fix` produce *consistent* results when the
content is real markdown rather than illustrative content inside a fence.

## Section
| a | b |
| - | - |
| 1 | 2 |

End of file.
