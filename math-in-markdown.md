# Survey of syntaxes for math in markdown

It'd be nice if everybody could agree on the same syntax(es) to denote math fragments in Markdown; alas, as every extension to Markdown, it's a mess :-(
If you're adding math support to your markdown tool, I have one plea: *please* consider supporting [a subset of] standard LaTeX delimiters before inventing your own.

I'm taking for granted that the content of the math fragments is LaTeX syntax.  Arguably syntaxes like AsciiMath (MMD used to do this), are a better match for Markdown's philosophy, but most people who care about non-trivial math support already know [some] LaTeX syntax (which is why MMD 3 switched to LaTeX).
For output to other formats, notably HTML, you can only hope to support a subset of the syntax)

Multiple syntaxes exist:
 1. dollars: `$inline$` and `$$display$$`.
    Pro: same as LaTeX (`$$` is deprecated TeX syntax but never mind), easiest to write.
    Con: prone to false positives like `$20` — confusing to users who don't write math.
    There are frequently restrictions on when this is recognized.

 2. single backslash: `\(inline\)` and  `\[display\]`
    Pro: same as LaTeX.
    Con: interferes with ability to escape parens and brackets e.g. `\[this is not]\(a link)`

 3. double backslash: `\\(inline\\)` and  `\\[display\\]`
    Pro: doesn't interfere with escaping parens and brackets (introduced by MultiMarkdown for this reason).
    Con: non-standard, ugly.

 4. naked latex environment `\begin{foo}...\end{foo}`.
    Pro: simple way to include (almost) arbitrary raw latex.

 5. standalone sub/superscript syntaxes — only [in Pandoc](http://johnmacfarlane.net/pandoc/README.html#superscripts-and-subscripts) AFAIK.  Not worth the a separate syntax IMHO.

TODO: arrange this by goals, not syntaxes.
TODO: discuss macros.

## Convertor Engines

### [MultiMarkdown](https://github.com/fletcher/MultiMarkdown/wiki/MultiMarkdown-Syntax-Guide#math-support)
Double backslashes.

### [Pandoc](http://johnmacfarlane.net/pandoc/README.html#math)

Also supports [free-standing sub/superscripts](http://johnmacfarlane.net/pandoc/README.html#superscripts-and-subscripts): `H~2~O is a liquid.  2^10^ is 1024.`

### [kramdown](http://kramdown.gettalong.org/syntax.html#math-blocks)
Rather clever single syntax: `$$ ... $$` is display math if on separate lines, inline if on same line;
`$$\begin{foo}...\end{foo}$$` outputs raw `\begin{foo}...\end{foo}` without wrapping in math mode.

## Sites / Editors

TODO: Mathoverflow, Retext, ...

### [Stackedit](https://stackedit.io/#mathjax)
Dollars.

### [Authorea](https://authorea.com)  [discussion](https://www.authorea.com/issues/5)
The site supports (via pandoc) multiple input formats from AsciiDoc to Texile.
In markdown it uses single backslash: `\(inline\)` and  `\[display\]`.

### [Penflip](https://www.penflip.com/blog/mathjax-integration)
Mixed: `\(inline, only on one line\)`, and `$$display, can be multi-line$$`.

### [Markx](https://markx.herokuapp.com)
Dollars, double backslashes.  Buggy, [patch exists](https://github.com/yoavram/markx/pull/47).

## Testing

Testing `It costs between $10 and $20.`:
http://johnmacfarlane.net/babelmark2/?normalize=1&text=It+costs+between+%2410+and+%2420.
Only Maruku (Math-Enabled) recognized it as math.

Testing various syntaxes:
http://johnmacfarlane.net/babelmark2/?normalize=1&text=Inline%3A+%24dollar+%5Csqrt%7Bx%7D%24%2C+%5C(single+backslash+%5Csqrt%7Bx%7D%5C)%2C+%5C%5C(double+backslash+%5Csqrt%7Bx%7D%5C%5C).%0A%0ADisplay%3A+%24%24double+dollar+%5Csqrt%7Bx%7D%24%24%2C+%5C%5Bsingle+backslash+%5Csqrt%7Bx%7D%5C%5D%2C+%5C%5C%5Bdouble+backslash+%5Csqrt%7Bx%7D%5C%5C%5D.%0A


## Pandoc
