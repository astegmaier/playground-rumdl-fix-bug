# Case 2 — content corruption inside nested fence

This file demonstrates a *corrupting* fix: the example below is a `markdown`
illustration of how to write a blockquote containing a fenced code block. The
outer fence uses **four** backticks so the inner three-backtick fence can
appear literally inside it.

The fixer mutates the inner fence markers themselves.

````markdown
> ```
> console.log('Hello World!');
> ```
````

End of file.
