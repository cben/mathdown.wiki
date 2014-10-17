# Survey of syntaxes for math in markdown #

It'd be nice if everybody could agree on the same syntax(es) to denote math fragments in Markdown; alas, as every extension to Markdown, it's a mess :-(
If you're adding math support to your markdown tool, I have one plea: please consider supporting [a subset of] standard LaTeX delimiters before inventing your own.  Also see [discussion on CommonMark](http://talk.commonmark.org/t/mathjax-extension-for-latex-equations/698/4).

I'm taking for granted that the content of the math fragments is LaTeX syntax.  Arguably syntaxes like AsciiMath (MMD used to do this), are a better match for Markdown's philosophy, but most people who care about non-trivial math support already know [some] LaTeX syntax (which is why MMD 3 switched to LaTeX).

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

 5. standalone sub/superscript outside math — unique to [Pandoc](http://johnmacfarlane.net/pandoc/README.html#superscripts-and-subscripts) AFAIK.  Not worth the a separate syntax IMHO.

TODO: arrange this by goals, not syntaxes.
TODO: discuss macros.

## Convertor Engines ##

### LaTeX
Just a reminder: LaTeX supports `$inline$`, `\(inline\)`, `$$display$$` ([deprecated](https://tex.stackexchange.com/questions/503/why-is-preferable-to)), `\[display\]`.
Also some environments enter math mode `\begin{equation}...\end{equation}`.

Escaping

Macro definition appear outside math mode but usually affect math.

### [MultiMarkdown](https://github.com/fletcher/MultiMarkdown/wiki/MultiMarkdown-Syntax-Guide#math-support)
Double backslashes.

### [Pandoc](http://johnmacfarlane.net/pandoc/README.html#math)
By default dollars; optional support for single and/or double backslashes.
`$...$` constrained by heuristic: [opening dollar not followed by space, closing not followed by number](https://groups.google.com/forum/#!msg/pandoc-discuss/KiyMZn1wFHg/lPUzI8U-KukJ).

Smart enough to parse nested $y = x^2 \hbox{ when $x > 2$}$ as single formula.

Recognizes `\begin{foo}...\end{foo}` and `\foo{...}` without any extra delimiters.
[Supports macros](http://johnmacfarlane.net/pandoc/README.html#latex-macros) — recognizes `\def...`, `\newcommand...` without any extra delimiters, pre-expands macros for non-latex output formats.

Also supports [free-standing sub/superscripts](http://johnmacfarlane.net/pandoc/README.html#superscripts-and-subscripts): `H~2~O is a liquid.  2^10^ is 1024.`

### [kramdown](http://kramdown.gettalong.org/syntax.html#math-blocks)
Rather clever single syntax: `$$ ... $$` is display math if alone in a paragraph, inline if on same line with other content; `$$\begin{foo}...\end{foo}$$` outputs raw `\begin{foo}...\end{foo}` without wrapping in math delimiters.

### [MathJax](http://docs.mathjax.org/en/latest/options/tex2jax.html)
[Not a converter in itself but powers math in most online apps.]

Configurable delimiters — by default `\(inline\)`, `$$display$$`, `\[display\]`.
Smart enough to parse `$y = x^2 \hbox{ when $x > 2$}$.` as one expression.
Supports backslash-escaping to prevent parsing as math.

Recognizes `\begin{foo}...\end{foo}` without any extra delimiters.
Supports macros — recognizes `\def...`, `\newcommand...` without any extra delimiters.

### [Jekyde](https://zohooo.github.io/jekyde/latex.html)
Dollars. (although their MathJax config also allows `\(` and `\[`?)

## Sites / Editors ##

To a large degree these rely on one of the above converters for math support.

## Stack Exchange scientific sites such as mathoverflow, [Physics.SE](https://physics.stackexchange.com/editing-help#latex) and [Mathematics.SE](http://meta.math.stackexchange.com/questions/5020/mathjax-basic-tutorial-and-quick-reference)

`$inline$`, `$$display$$`.  Also (undocumented?) recognizes `\begin{foo}...\end{foo}` without any delimiters but only for some environments, e.g. `\begin{equation}` works but `\begin{matrix}` requires surrounding dollars.  Recognizes `\newcommand` and friends inside dollars.

### [Stackedit](https://stackedit.io/#mathjax)
Dollars.

### [Authorea](https://authorea.com)
The site supports (via pandoc) multiple input formats from AsciiDoc to Texile.
In markdown it uses single backslash: `\(inline\)` and  `\[display\]`.  [discussion](https://www.authorea.com/issues/5)

### [Penflip](https://www.penflip.com/blog/mathjax-integration)
Mixed: `\(inline, only on one line\)`, and `$$display, can be multi-line$$`.

### [Markx](https://markx.herokuapp.com)
Dollars, double backslashes.  Buggy, [patch exists](https://github.com/yoavram/markx/pull/47).

### Beegit
Undocumented but seems to support `\\(inline\\)`, `$$display$$`, `\\[display\\]` as well as `\begin{foo}...\end{foo}`.

### [Gitter](http://blog.gitter.im/maths-geeks-take-note/)
Only `$$inline$$` — yep, only inline math in double dollars.

### [Instiki](https://golem.ph.utexas.edu/wiki/instiki/show/Syntax)
`$inline$`, `$$display$$`, `\[display\]`.  The internal math syntax is [itex2MML — has some intentional differeces from TeX](https://golem.ph.utexas.edu/~distler/blog/itex2MMLcommands.html). 

Also supports [theorem-like environments](https://golem.ph.utexas.edu/wiki/instiki/show/Theorems) and references to numbered equations as `(eq:label)` or `\eqref{label}` and embedded SVG as `\begin{svg}<svg...</svg>\end{svg}`.  See https://golem.ph.utexas.edu/wiki/instiki/edit/Sandbox for details.

### [Logdown](http://logdown.com/demo)
Weird overloading of literal syntax:

    Display:
    ```mathjax
    x = \dfrac{-b \pm \sqrt{b^2 - 4ac}}{2a}
    ```
    
    Inline: `$a^2 + b^2 = c^2$`.

### Desktop editors

#### [Retext when configured for math](http://sourceforge.net/p/retext/wiki/MathJax/)
Based on [pymarkups](http://pythonhosted.org//Markups/standard_markups.html#markdown-markup).
`$inline$`, `\(inline\)`, `$$display$$`, `\[display\]` as well as `\begin{foo}...\end{foo}`.

## Testing ##

Testing `It costs between $10 and $20.`:
http://johnmacfarlane.net/babelmark2/?normalize=1&text=It+costs+between+%2410+and+%2420.
Only Maruku (Math-Enabled) recognized it as math.

Testing various syntaxes:
http://johnmacfarlane.net/babelmark2/?normalize=1&text=Inline%3A+%24dollar+%5Csqrt%7Bx%7D%24%2C+%5C(single+backslash+%5Csqrt%7Bx%7D%5C)%2C+%5C%5C(double+backslash+%5Csqrt%7Bx%7D%5C%5C).%0A%0ADisplay%3A+%24%24double+dollar+%5Csqrt%7Bx%7D%24%24%2C+%5C%5Bsingle+backslash+%5Csqrt%7Bx%7D%5C%5D%2C+%5C%5C%5Bdouble+backslash+%5Csqrt%7Bx%7D%5C%5C%5D.%0A

## See also MathType's "Works With..." database ##

They mention every tool/site under the sun, e.g.
http://www.dessci.com/en/products/mathtype/works_with.asp#!target=beegit
although some entries are placeholders, and they don't go into much detail on the exact syntax.

---

## Appendix: notable non-markdown tools ##

  - [Jemdoc](http://jemdoc.jaboc.net/latex.html) (you probably want its [MathJax variant](https://github.com/wsshin/jemdoc_mathjax)): `$inline$` and `\(display\)`.

    > Yes, round brackets instead of square brackets---this is to avoid a conflict with ordinary square brackets that are escaped to avoid being a link.  Sorry.