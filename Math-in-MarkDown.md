Survey of Syntax for Math in MarkDown
=======================================

$\alpha$

> ### :pencil2: this is a wiki, everyone is welcome to contribute :pencil2:
> [If you don't see an [Edit] button on top, you need to Sign in/up to Github.]

----

Help needed: check and document these:
--------------------------------------

> **[Madoko](https://www.youtube.com/watch?v=Aa-ustkfU4Y&feature=youtu.be) - great new entrant**!;    
> Laverna; gistdeck; [Swipe.to](https://www.swipe.to/blog/smarter-markdown-slides#mathjax-support);   
> [Bookdown](https://bookdown.org/yihui/bookdown/markdown-syntax.html#math-expressions);   
> [LaTeX `markdown` package](https://www.ctan.org/tex-archive/macros/generic/markdown);   
> https://www.npmjs.com/package/gulp-markdown-equations (?);   
> https://www.npmjs.com/package/markdown-it-katex;  
> https://www.npmjs.com/package/markdown-it-asciimath;  
> https://www.npmjs.com/package/markdown-it-simplemath;  
> https://www.npmjs.com/package/markdown-it-texmath;   
> https://www.npmjs.com/package/markdown-it-synapse-math;   
> https://github.com/goessner/mdmath;   
> https://boostnote.io/;
> [MarkDownEdit](https://github.com/mike-ward/Markdown-dit/);
> various [python-markdown extensions](https://github.com/Python-Markdown/markdown/wiki/Third-Party-Extensions#math--latex); https://facelessuser.github.io/pymdown-extensions/extensions/arithmatex/;
> [Gitit](https://github.com/jgm/gitit/blob/master/README.markdown#adding-support-for-math);
> Markdig; https://wyam.io/modules/markdown (based on Markdig);
> [Ornate](https://szeiger.github.io/ornate-doc/math.html);
> [EME](https://github.com/egoist/eme);
> b3log: https://github.com/b3log/solo/issues/12360, https://github.com/b3log/pipe/issues/134 (implemented, need to understand syntax)

TODO: This is becoming useful as a cheatsheet => rearrange this page to be user-oriented before being developer-oriented.

----

It'd be nice if everybody could agree on the same syntax(es) to denote math fragments in Markdown; alas, as every extension to Markdown, it's a mess :-(
If you're adding math support to your markdown tool, I have one plea: please consider supporting [a subset of] standard LaTeX delimiters before inventing your own.  Also see [discussion on CommonMark](http://talk.commonmark.org/t/mathjax-extension-for-latex-equations/698/4).

I'm taking for granted that the *content* of the math fragments is LaTeX syntax.  Arguably syntaxes like AsciiMath (MMD used to do this), are a better match for Markdown's philosophy, but most people who care about non-trivial math support already know [some] LaTeX syntax (which is why MMD 3 switched to LaTeX).

  * [CoffeeTeX](https://github.com/kasperpeulen/CoffeeTeX) is an intriguing new option, based on a lot of unicode.  It's a superset of latex math, so could be used harmlessly(?) with these proposals.  TODO: take a deeper look.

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

 4. Literal-based syntaxes.  Their upside is they are interpreted as literal text by engines that don't understand the syntax.  This avoids runaway misformatting due to `_` or `*`.  I'd say this backward compatibility is not that important for *converters* (if you have a math-rich document, you'll not be happy with a converter that merely doesn't choke on it, you want the math to actually render) but a considerable win for *editors*.

 5. naked latex environment `\begin{foo}...\end{foo}`.
    Pro: simple way to include (almost) arbitrary raw latex.

 6. standalone sub/superscript outside math — unique to [Pandoc](http://johnmacfarlane.net/pandoc/README.html#superscripts-and-subscripts) AFAIK.  Not worth the a separate syntax IMHO.

TODO: arrange this by goals, not syntaxes.
TODO: discuss macros.

Converter Engines
-----------------

### reminder: LaTeX
Just a reminder: LaTeX itself supports `$inline$`, `\(inline\)`, `$$display$$` ([deprecated](https://tex.stackexchange.com/questions/503/why-is-preferable-to)), `\[display\]`.
Also some environments enter math mode e.g. `\begin{equation}...\end{equation}`.

Escaping these is possible (with occasional complications) via `\$` and [`\backslash` / `\textbackslash`](http://tex.stackexchange.com/q/9363).

Macro definition appear outside math mode but usually affect math.

### [MultiMarkdown](http://fletcher.github.io/MultiMarkdown-4/math.html)
MultiMarkdown 2 used ASCIIMathML syntax within (only?) double backslashes.

MultiMarkdown 3 and 4 switched to LaTeX/MathJax syntax, within double backslashes (`\\(inline\\)`, 
`\\[ display \\]`) as well as dollars ( `$inline$` , `$$display$$`).
For `$inline$`, in order to be correctly parsed as math, there must not be any space between the $ and the actual math on the inside of the delimiter, and there must be space on the outside.

It also support Pandoc-style superscript (`y^(a+b)^`) and subscript (`x~y,z~`).  The trailing ^ or ~ delimiter is optional in simple cases.

### [Pandoc](http://johnmacfarlane.net/pandoc/README.html#math)
By default dollars; optional support for single and/or double backslashes.
`$...$` constrained by heuristic: [opening dollar not followed by space, closing not followed by number](https://groups.google.com/forum/#!msg/pandoc-discuss/KiyMZn1wFHg/lPUzI8U-KukJ).

Smart enough to parse nested $y = x^2 \hbox{ when $x > 2$}$ as single formula.

Recognizes `\begin{foo}...\end{foo}` and `\foo{...}` without any extra delimiters.
[Supports macros](http://johnmacfarlane.net/pandoc/README.html#latex-macros) — recognizes `\def...`, `\newcommand...` without any extra delimiters, pre-expands macros for non-latex output formats.

Also supports [free-standing sub/superscripts](http://johnmacfarlane.net/pandoc/README.html#superscripts-and-subscripts): `H~2~O is a liquid.  2^10^ is 1024.`

### [Caoutchouc](https://github.com/corollari/caoutchouc)
Uses a version of pandoc's markdown, extended with AsciiMath (text enclosed by `€...€` is treated as AsciiMath). It also allows embedding LaTeX straight into documents (the same way embedding direct html in markdown is supported), while html is not supported.

Compiles to latex and it's intended use is scientific document writing. It was developed to be used as a replacement of LaTeX for document typesetting, instead of for use as a replacement of markdown.

### [Scholdoc](http://scholarlymarkdown.com/Scholarly-Markdown-Guide.html#math) fork of pandoc

[Scholdoc](http://scholdoc.scholarlymarkdown.com/)/[ScholarlyMarkdown](http://scholarlymarkdown.com/) is notable as the most ambitious effort for science-friendly markdown, adding not just math but also numbered references, figures and other stuff.  Note: it's an experiment in progress, ["a stop-gap measure to quickly test out ideas"](https://news.ycombinator.com/item?id=9204352).

As for math, it supports same dollar syntaxes as Pandoc, as well as literal-based syntaxes:

  * *Exactly 2* backticks for inline math: ``` ``a+b=c`` ```.  Recall that markdown allows any number of surrounding backticks, to delimit literals containing lesser sequence(s) of backticks.  It's almost backward compatible (usage of 2 backticks is quite rare), and you still can use 3 or more to write non-math literals containing backticks.

    The ScholarlyMarkdown use of literal inline delimiters allows for math expressions to prepend numbers, such as ``\approx``5 meters. In contrast, $\approx$5 meters will fail to be recognized as math (as in Pandoc).

  * Fenced literal of `math` "language" for display blocks, also supporting optional label which [can be refernced](http://scholarlymarkdown.com/Scholarly-Markdown-Guide.html#numbered-internal-references):

        ```math #yourmathlabel
        a + b = c
        ```

        Can be referenced with [#yourmathlabel] — rendered as 1, or (#yourmathlabel) — rendered as (1).

      * Display math is automatically wraped in `gathered` [`aligned`] environment if it contains `\\` (and `&`) symbols.  If you want to disable this behavior, use the `math_plain` "language".

  * Fenced block of `math_def` "language" for macro definitions (and I presume other stuff legal in latex preamble?) — whereever it appears in the markdown source, it will be parsed first in the output (nice e.g. if you want to use the macro in the document's title):

        ```math_def
        \newcommand{\foo}{Foo}
        ```

The [markdown renderer for Julia-language docstrings](https://docs.julialang.org/en/stable/manual/documentation/) similarly uses  ``` `` ``` for inline LaTeX equations and ``` ```math ``` for display-mode equations.

### [kramdown](http://kramdown.gettalong.org/syntax.html#math-blocks)
Rather clever single syntax: `$$ ... $$` is display math if alone in a paragraph, inline if on same line with other content; `$$\begin{foo}...\end{foo}$$` outputs raw `\begin{foo}...\end{foo}` without wrapping in math delimiters.

**Criticism:** https://github.com/GitbookIO/kramed/issues/3
This syntax has no way to express display math in middle of paragragh:
> That sounds contradictory, but due to the fact that it is accepted to treat mathematics as part of sentences, it totally makes sense for mathematical equations, even display/block mathematics, to be inside a paragraph.

### [kramed](https://github.com/GitbookIO/kramed/blob/master/test/tests/math.text)
Fork of marked.
Same as kramdown: dual use of `$$...$$` for inline and display.

### [supermarked](https://github.com/ForbesLindesay/supermarked#katex)
Another fork of marked.
Dollars *within literals*: `` `$inline$`, `$$display$$` `` — but also in literal blocks:

```
    $inline typesetting but on its own line?$

and:

    $$display$$
```
[[source](https://raw.githubusercontent.com/ForbesLindesay/supermarked/master/examples/math.md) ->
 [output](https://rawgit.com/ForbesLindesay/supermarked/master/examples/math.html)]

(My personal opinion is that this is not such a great idea because it makes it hard to use the dialect to describe its own math syntax — in general it breaks the "literals are never processed" axiom.
But that applies to some other literal-based syntaxes, and must be weighed against the tool-compatibility benefit...)

### [Hoedown](https://github.com/hoedown/hoedown/blob/master/test/Tests/Math.text)
With `HOEDOWN_EXT_MATH` (`--math`), supports `\\(inline\\)`, `\\[display\\]`, and Kramdown style `$$dwim$$` syntax automatically interpreted as inline or display.
With `HOEDOWN_EXT_MATH_EXPLICIT` added (`--math --math-explicit`), also parses `$inline$` and double dollars become `$$always block$$`.
[I might be wrong, has no docs]

### [Scidown](https://github.com/Mandarancio/scidown#numbered-equation)
Forked from Hoedown, code diverged a lot.
`$inline$`, `$$display$$` and a syntax for numbered equation display:
```
@equation(id)
x = \sum_{i=1}{N} i
@/
```

### [Maruku](https://github.com/bhollis/maruku/blob/master/docs/math.md)

Off by default, math extension has to be [enabled](https://github.com/bhollis/maruku/blob/master/docs/math.md#enabling-the-extension).

`$inline$`, `$$display$$`, `\[display\]`.
Supports a unique nicer syntax for referencing equations:

    Consider (eq:a):

    $$ \alpha = \beta $$        (a)

(`\label` and `\eqref` also work)

### [recommonmark](https://recommonmark.readthedocs.org/en/latest/auto_structify.html#math-formula) parser for Docutils and Sphinx

    ```math
    display
    ```

and ```` ``$ y=\sum_{i=1}^n g(x_i) $`` ````

### [MyST](https://myst-parser.readthedocs.io/en/latest/using/syntax.html) parser for Docutils and Sphinx

    $$
    display
    $$

and `$inline$`.

Also supports generic syntax for any reStructuredText directive/role, so:

    ```{math}
    display
    ```

and `` {math}`inline` `` work [as well](https://github.com/executablebooks/MyST-Parser/pull/17/files).

### [MathJax](http://docs.mathjax.org/en/latest/options/tex2jax.html)
[Not a converter in itself but powers math in most online apps.]

Configurable delimiters — by default `\(inline\)`, `$$display$$`, `\[display\]`.
Smart enough to parse `$y = x^2 \hbox{ when $x > 2$}$.` as one expression.
Supports backslash-escaping to prevent parsing as math.

Recognizes `\begin{foo}...\end{foo}` without any extra delimiters.
Supports macros — recognizes `\def...`, `\newcommand...` without any extra delimiters.

Can also support MathML and AsciiMath — depends on configuration. 

### [KaTeX](https://khan.github.io/KaTeX/)
Much faster (and smaller) than MathJax but supports considerably less constructs so far.
Doesn't yet recognize math by any delimiter, need to call function per math fragment. 
Notable for outputting stable HTML+CSS+webfont that work on all modern browsers, so can run during conversion and work without javascript on client.  (MathJax 2.5 also has "CommonHTML" output but it's bad quality, only usable as preview; the closest server-side option is MathJax-node outputing SVG.)

Not yet used much with markdown. 

### ikiwiki with [mathjax plugin](https://github.com/bk/ikiwiki-plugin-mathjax)

Both display ($$...$$ or \[...\]) and inline ($...$ or \(...\)) math are supported. Just take care that inline math must stay on *one line in your markdown source. A single literal dollar sign in a line does not need to be escaped, but two do.

(alternatively there is a [pandoc plugin](https://ikiwiki.info/plugins/contrib/pandoc/))

### [Jekyde](https://zohooo.github.io/jekyde/latex.html)
Dollars. (although their MathJax config also allows `\(` and `\[`?)

### [Softcover](http://manual.softcover.io/book/softcover_markdown#sec-embedded_math)
Single backslashes.  Supports labels, `\ref` and `\eqref`.

Also [supports but discourages](http://manual.softcover.io/book/softcover_markdown#sec-terrible_math) Leanpub's `{$$}...{/$$}` syntax.

### [Markdeep](https://casual-effects.com/markdeep/features.md.html#toc4)
`$inline$`, requires consistent spaces (or punctuation) either outside or inside of the LaTeX dollar signs to distinguish them from regular text usage.
`$$display$$` as well as `\begin{equation}...\end{equation}` and friends without dollars.  
Uses MathJax, so supports `$\newcommand...$`.

Mentions it also supports AsciiMath but unclear how (probably means you _could_ config MathJax to parse AsciiMath instead of TeX)?

### Markdown-it with [markdown-it-math](https://github.com/runarberg/markdown-it-math) plugin
[Markdown-it](https://github.com/markdown-it/markdown-it) is JS CommonMark-compatible parser.  markdown-it-math supports configurable delimiters:

    $inline$

    $$
    display
    $$

Block delimiters and the expression can be on the same line:

    $$ Also display $$

More importantly, the inner syntax is configurable (by passing alternative convertor) but **defaults to a dialect of [AsciiMath](https://mathup.xyz), not TeX**!

### Markdown-it with [markdown-it-katex](https://github.com/waylonflinn/markdown-it-katex) or [@mdit/plugin-katex] plugin
This differs from the `markdown-it-math` plugin in that uses [KaTeX](https://khan.github.io/KaTeX/)
for rendering, allowing it to work in browsers that don't support MathML (like Chrome).

Supports the standard pandoc syntax:

    $inline$

    $$
    display
    $$

based on [markdown-it-math](https://github.com/runarberg/markdown-it-math)

### Markdown-it with [markdown-it-mathblock](https://github.com/runarberg/markdown-it-mathblock) and [markdown-it-mathspan](https://github.com/runarberg/markdown-it-mathspan) plugins

These plugins differ in that the dollar delimiters follow the same heuristics for inline math as backticks do for code spans and 

    $inline math$
    $$also inline $ math$$
    $$ $also$inline$math $$

    $$ optiona info string
    block math
    $$

    $$$
    $$ dollars included in block math $$
    $$$

If used with the [<la-tex> custom element](https://github.com/runarberg/temml-custom-element) this also allws macros to be defined in a preample:

    $$ preample
    \def\P{\mathbb{P}}
    $$

which will render HTML as:

    <la-tex-preample>\def\P{\mathbb{P}}</la-tex-perample>

The default behavior of the inner syntax is to wrap it html escaped it inside either a `<la-tex>` or a `<math-up>` custom element, depending on which is registered on the page, just like how code is wrapped in a `<code>` and `<pre><code>`.

### [FSharp.Markdown library](http://tpetricek.github.io/FSharp.Formatting/sideextensions.html)
`$inline$`, apparently also allows `$$inline$$`(?).
Has unique syntax for display math with no closing delimiter:

    $$$
    A_{m,n} = \begin{pmatrix}
      ...
    \end{pmatrix}

Lots of examples [here](http://www.aleacubase.com/cudalab/cudalab_usage-math_formatting_on_markdown.html).

### https://github.com/jonschlinkert/remarkable with [remarkable-katex](https://github.com/bradhowes/remarkable-katex) plugin

`$inline$` and `$$display$$`.

### Python-markdown with [various extensions](https://github.com/waylan/Python-Markdown/wiki/Third-Party-Extensions#math--latex)

- https://github.com/mitya57/python-markdown-math: `\(inline\)`, `$$display$$`, `\[display\]`.  `$inline$`. 
And some support for `\begin{foo}...\end{foo}`.
`$inline$` disabled by default, but can be enabled by passing enable_dollar_delimiter=True in the extension configuration.

- https://github.com/mayoff/python-markdown-mathjax: `$inline$`, `$$display$$`.  Implemented with very simplistic regexp, probably has bugs.

### Pelican with [`render_math` plugin](https://github.com/barrysteyn/pelican_plugin-render_math#markdown)

`$inline$` as long as the closing `$` is not preceded by space; `$$display$$`; `\begin{foo}...\end{foo}`.
Apparently this plugin only deals with rendering, you *also* need a Python-markdown extension to protect `_` etc in math from getting parsed as markdown — and the recognized syntaxes might not exactly match.

### [Reveal.js](https://github.com/hakimel/reveal.js/#mathjax)

Reveal.js by has MathJax support and markdown support.  To use them together, without bugs, put formula inside backticks:

    `$inline$` and `\(inline\)`.

    `$$display$$`
    `\[display\]`

Can customize MathJax config, so can be configured to use other delimiters and even AsciiMath.

### [reveal-md](https://github.com/webpro/reveal-md)

Same as Reveal.js — need to put math inside backticks.

### [mdBook](https://github.com/rust-lang-nursery/mdBook/blob/master/book-example/src/format/mathjax.md), "Like Gitbook but implemented in Rust"

Optional support through MathJax, need to configure in book.toml.

As of v0.2.3, "The usual delimiters MathJax uses are not yet supported", need double backslashes: `\\( inline \\)`, `\\[ display \\]`, "Hopefully this limitation will be lifted soon." — so **syntax is not stable yet**.
I suspect it has the usual math-after-markdown bugs...

Sites / Online Editors
----------------------

To a large degree these rely on one of the above converters for math support.

### Stack Exchange scientific sites such as mathoverflow, [Physics.SE](https://physics.stackexchange.com/editing-help#latex), [Mathematics.SE](http://meta.math.stackexchange.com/questions/5020/mathjax-basic-tutorial-and-quick-reference) and [CSTheory.SE](http://cstheory.stackexchange.com/editing-help#latex)

`$inline$`, `$$display$$`.  Also (undocumented?) recognizes `\begin{foo}...\end{foo}` without any delimiters but only for some environments, e.g. `\begin{equation}` works but `\begin{matrix}` requires surrounding dollars.  Recognizes `\newcommand` and friends inside dollars.

  * [Electrical Engineering.SE](https://electronics.stackexchange.com/editing-help#LaTeX) has a weird exception: single `$` does not delimit inline math, `\$...\$` does!?!  (`$$display$$` works as usual.)

### [Github](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/writing-mathematical-expressions)

Supports both literal-based and TeX-like syntax.

The inline literal was copied from GitLab's innovative choice: ``$`inline`$`` + display with `math` "language":

    ```math
    display
    ```

TeX style supports `$inline$` with some undocumented heuristics (`$10 to $20` is interpretted as plain text) and `$$display$$`.  
Apperently the heuristics detect presence of valid math on line-by-line basis?

Rendered with MathJax.

### [Gitlab](https://gitlab.com/gitlab-org/gitlab-ce/blob/master/doc/user/markdown.md#math)

Gitlab invented literal-based syntax with a novel twist: ``$`inline`$`` which decays in other implementations to the literal TeX source surrounded by dollars – nice!  
The great benefit is any existing parser already knows to ignore active markdown chars like `_` inside, avoiding the frequent bugs when people hack in dollars support.  You can actually correctly render this style in post-processing, without touching a parser at all :sparkling_heart: 

Display is blocks with `math` "language":

    ```math
    display
    ```

Later (fully enabled v15.8), I suppose following GitHub, they added `$inline$` (with undocumented heuristics, slightly different from GitHub!) and `$$display$$` support as well.

Rendered with KaTeX.

### [Stackedit](https://stackedit.io/#mathjax)
Dollars.  Smart enough to parse `$y = x^2 \hbox{ when $x > 2$}$.` as one expression.
`\begin{foo}...\end{foo}` outside dollars also works.
Also recognizes `\\\\(inline\\\\)` (yep, that's 4 backslashes) and `\\[display\\]` but I'm not sure they're intentional.

### Dillinger.io
`$$inline$$`.  
Uses markdown-it-math library.  Apparently recognizes `$$$display$$$` but renders it in inline style as well; if real support for distinct inline vs display arrives, syntax may change.

Also support pandoc's standalone `^superscript^` and `~subscript~` syntaxes (markdown-it-sub, markdown-it-sup libraries).


### [Classeur.io](https://raw.githubusercontent.com/classeur/classeur/master/src/optional/markdownSample/markdownSample.md) by author of StackEdit.
`$inline$`, `$$display$$`, `\\(inline\\)`, `\\[display\\]` — only the dollar forms are documented.  
`$inline$` limited by heuristicts akin to pandoc — opening $ can't be followed by space, closing $ can't be preceded by space nor followed by digit.  Other 3 syntaxes not limited in this way.  All 4 can span lines.  
Not rendered in editor (except for making delimiters grey), only in preview.

Also support pandoc's standalone `^superscript^` and `~subscript~` syntaxes (these are also styled in the editor).

Uses https://github.com/classeur/markdown-it-mathjax, markdown-it-sub, markdown-it-sup and [others](https://github.com/classeur/classeur/blob/master/package.json).

### [CodiMD](https://demo.codimd.org/features?both#MathJax) and [HackMD](https://hackmd.io/features?both#MathJax)
(open/proprietary forked from same codebase, explanation [here](https://github.com/hackmdio/codimd#hackmd-ce-became-codimd))

`$inline$`, `$$display$$`, `\\(inline\\)`, `\\[display\\]` — only the dollar forms are documented.  
`$inline$` limited by heuristicts akin to pandoc — opening $ can't be followed by space, closing $ can't be preceded by space nor followed by digit.  Other 3 syntaxes not limited in this way.  All 4 can span lines.  
Also supports `\begin{foo}...\end{foo}`.

Same syntax as Classeur because both use https://github.com/classeur/markdown-it-mathjax.

### [Marxi.co](http://marxi.co/#latex-expression)  (Based on Stackedit; uses SVG to store HTML with math in Evernote.)
Dollars.  Smart enough to parse `$y = x^2 \hbox{ when $x > 2$}$.` as one expression.
`\begin{foo}...\end{foo}` outside dollars also works.

### [CoCalc (former SageMathCloud)](https://github.com/sagemathinc/cocalc/wiki/sagews#-question-i-want-to-annotate-my-worksheet-with-the-markdown-language-how-do-i-make-a-markdown-cell-inside-of-a-worksheet)
`$inline$`, `$$display$$`.  Backslash syntaxes `\(inline\)`, `\[display\]` work too but not sure if documented.
Powered by MathJax (with printing powered by pandoc) so also recognizes stuff like `\begin{foo}...\end{foo}` outside math delimiters.

### [Google Collaboratory](https://colab.research.google.com/notebooks/markdown_guide.ipynb#scrollTo=tPqPXAKKkzaM)
`$inline$`, `$$display$$`.

### [Authorea](https://authorea.com)
The site supports (via pandoc) multiple input formats from AsciiDoc to Texile.
In markdown it uses single backslash: `\(inline\)` and  `\[display\]`.  [discussion](https://www.authorea.com/issues/5)

### [Papeeria](http://blog.papeeria.com/2016/03/papeeria-news-mar-16-meet-latex-powered.html)

Converted by pandoc, compiled by latex.
`$inline$` and `$$display$$`.  `\begin{foo}...\end{foo}` outside dollars also works.

### [Penflip](https://www.penflip.com/blog/mathjax-integration)
Mixed: `\(inline, only on one line\)`, and `$$display, can be multi-line$$`.

### [Markx](https://markx.herokuapp.com)
Dollars, double backslashes.

### socrates.io
`$$inline$$`, `$$$display$$$`.
Suffers from [markdown-symbols-in-math bug](https://github.com/segmentio/socrates/issues/30).

### Beegit
Undocumented but seems to support `\\(inline\\)`, `$$display$$`, `\\[display\\]` as well as `\begin{foo}...\end{foo}`.

### [Leanpub](https://leanpub.com/help/manual#leanpub-auto-mathematical-equations)
`{$$}...{/$$}`.  Used for both inline and display (if the math stands alone in a paragraph).

### Draft [Markua](https://leanpub.com/markua/read) spec
[Markua](http://markua.com/) is a successor to Leanpub Flavored Markdown but published as a neutral spec; independent implementations are beginning e.g. https://github.com/dshafik/markua.

[Inline math](https://leanpub.com/markua/read#math-span) is represented using `{math: mathml}...{/math: mathml}` and `{math: latex}math here too!{/math: latex}`.  
There is also the `{$$}...{/$$}` shorthand which uses the default math language (see below). In addition to this, there is `` `...`$ `` for latex.

[Display math](https://leanpub.com/markua/read#math-blocks) is represented using `{math: latex}` or `{math: mathml}` attributes before a code block:

    {math: latex}
    ```
    \left|\sum_{i=1}^n a_ib_i\right|
    \le
    \left(\sum_{i=1}^n a_i^2\right)^{1/2}
    \left(\sum_{i=1}^n b_i^2\right)^{1/2}
    ```

There is also a shorthand — starting a code block with ```` ```math ```` will use the default math language. Additionally, ```` ```$ ```` will do the latex. 

The default math language in a Markua document is determined by the value of the `math` attribute which is set in the [metadata](https://leanpub.com/markua/read#settings); if unset it's latex.

### [Gitbook](https://help.gitbook.com/format/math.html)
Supported via https://github.com/GitbookIO/plugin-mathjax or https://github.com/GitbookIO/plugin-katex plugins.  Both use kramdown-style double-duty `$$inline$$` (among other text) and `$$display$$` (alone in paragragh), but the exact rule is [different](https://github.com/GitbookIO/plugin-mathjax/issues/15#issuecomment-153316788):

> With GitBook, inline math are differentiated from block math using the first character, example:

    Some inline math $$a = b$$

    And a block of math:
    $$
    a = b
    $$

The [desktop GitBook editor](https://www.gitbook.com/editor) supports the same syntax.

[At some point Gitbook's online editor didn't exactly match the rule — TODO: retest].

### [Gingko](https://gingkoapp.com/faq#card364224844d1c4451ba000051)
Dollars.  `$$display math$$` delimiters only recognized at start/end of line (can be combined with markdown constructs e.g. `> - $$quoted listed math$$` but not `text $$math$$.`).  Both kinds of math can be split across lines.

(Need to choose "Enable LaTeX" from gear menu)

### [Gitter chat](http://blog.gitter.im/maths-geeks-take-note/)
Only `$$inline$$` — yep, only inline math in double dollars.  (can use `$$\displaystyle ...$$` workaround)
Uses KaTeX.

### [Zulip chat](https://zulip.com/help/format-your-message-using-markdown#latex)
`$$inline$$` and fenced block for display:

    ``` math
    Displayed
    ```

### Discourse with [discourse-mathjax](https://meta.discourse.org/t/mathjax-plugin-supports-math-notation-using-latex/12826) plugin
`$inline$`, `$$display$$`, `\(inline\)`, `\[display\]`.

### [Instiki](https://golem.ph.utexas.edu/wiki/instiki/show/Syntax)
`$inline$`, `$$display$$`, `\[display\]`.  The internal math syntax is [itex2MML — has some intentional differeces from TeX](https://golem.ph.utexas.edu/~distler/blog/itex2MMLcommands.html). 

Also supports [theorem-like environments](https://golem.ph.utexas.edu/wiki/instiki/show/Theorems) and references to numbered equations as `(eq:label)` or `\eqref{label}` and embedded SVG as `\begin{svg}<svg...</svg>\end{svg}`.  See https://golem.ph.utexas.edu/wiki/instiki/edit/Sandbox for details.

### [MDwiki](http://dynalon.github.io/mdwiki/#!gimmicks.md)

Math support has to be enabled by including `[gimmick: math]()` anywhere in the page.
`\\(inline\\)` and `$$display$$`.

### [Logdown](http://logdown.com/demo)
Literal-based syntax:

    Display:
    ```mathjax
    x = \dfrac{-b \pm \sqrt{b^2 - 4ac}}{2a}
    ```
    
    Inline: `$a^2 + b^2 = c^2$`.  AFAICT, there is no way to write a literal starting and ending in dollars that won't be interpreted as math.

This resembles Scholdoc's syntax, but I'd say Scholdoc's is better thought out.

### [Editor.md](https://pandao.github.io/editor.md/examples/katex.html)
Kramdown-style `$$...$$` for both inline and display — centered if alone on the line.
Also ```` ```math ```` or ```` ```latex ```` or ```` ```katex ```` (all equivalent) literal blocks for display.
(There are still [some bugs](https://github.com/pandao/editor.md/issues/120) with centering != displaystyle.)

### MarkdownNotes.com
`$$inline$$`, `$$$display$$$`.

### [JaxMark](https://github.com/zohooo/jaxmark)

`$inline$`, `$$display$$`.

### [Writing](https://github.com/josephernest/writing)

Help (Ctrl+Shift+H) documents `$inline$`, `$$display$$`.  Currently also supports `\\\\(inline\\\\)` and `\\[display\\]`, unclear if intentional.
Supports `\begin{foo}...\end{foo}` outside math delimiters.

Conversion/preview engine based on StackExchange's code.

### [Upmath](https://upmath.me/)

Only `$$...$$` syntax, display by default but can start math with `\inline` e.g. `$$\inline x^2$$`.

Math is rendered on server, by [a real Tex Live](https://tex.s2cms.com/), so supports crazy stuff like tikz pictures!  Renders to sharp svg, no blurry images.

### [Mathdown](https://mathdown.net/?doc=help) by yours truly
Dollars and backslashes.
Tries to recognize LaTeX without delimiters like Pandoc but not very robust: `\begin{foo}...\end{foo}`, `\[re]newcommand...}` (greedy till last `}` on the line).

All this only works when the delimiters & math are written on a single line, but I consider that [a bug](https://github.com/cben/CodeMirror-MathJax/issues/3).

### [Jupyter](http://jupyter-notebook.readthedocs.io/en/latest/examples/Notebook/Working%20With%20Markdown%20Cells.html) (previously: IPython Notebook)

`$inline$`, `$$display$$`.

### [GitPitch.com](https://gitpitch.com/docs/rich-media-features/math-formulas/)

Need to [activate MathJax](https://gitpitch.com/docs/rich-media-features/math-formulas/#mathjax-plugin-activation) in `PITCHME.yaml`.

Based on Reveal.js, same syntax — put math inside backticks:

    `$inline$` and `\(inline\)`.

    `$$display$$`
    `\[display\]`

### [Dropbox Paper](https://www.dropbox.com/help/paper/formatting#latex)
It's WYSIWYG, but auto-formats when you type a lot of markdown syntaxes.
To insert inline math type `$$` (becomes `$$|$$`), the formula, and press Enter (or move outside with cursor keys).  To edit, click, or select with arrow keys and press Enter (after editing press Enter again to render).

There is no display math (can use `\displaystyle` hack inside formula, but won't get centered).  Uses KaTeX.

Has markdown export, uses `$$inline$$` syntax.

Browser extensions
------------------

### [Markdown Here](http://markdown-here.com/features.html#math-and-code) browser extension
`$inline$`.  
The documentation has a couple of `$\[display\]$` examples which work but AFAICT this is not officially intended; the author has mentioned the idea of supportting `$$display$$` in the future.  
Markdown Here itself only recognizes the outer $...$ syntax; the inner `\[...\]` syntax works with the default configuration which is to render math via Google Charts API, but this default might change.

### [Markdown Preview Plus](https://github.com/volca/markdown-preview#math-syntax) chrome extension
By default nothing.

1. If "MathJax" option is enabled: `$$display$$`, `\\(inline\\)`, `\\[display\\]`, environments e.g. `\begin{equation}...\end{equation}`.
2. Additionally if "LaTeX delimiters" is also enabled: `$inline$`, `\(inline\)`, `\\[display\\]`.

### [Markdown Viewer](https://github.com/simov/markdown-viewer#mathjax)
Defaults off, need to enable "mathjax" option.  
`$inline$` and `\(inline\)`, `$$display$$` and `\[display\]`.

Desktop editors
---------------

### [Panwriter](https://github.com/mb21/panwriter/#markdown-syntax)
`$inline$`, `$$display$$`, `H~2~O` subscripts, `2^10^` superscripts.
Preview powered by markdown-it with plugins, export by Pandoc.

### R Studio [R Markdown v2](http://rmarkdown.rstudio.com/#embedding-equations)
Based on Pandoc.
`$inline$` (without space between the $s and the math), `$$ display $$`.
Also supports raw MathML (`<math>...</math>`).
Also `superscript^2^` syntax is mentioned in [v1->v2 migration doc](http://rmarkdown.rstudio.com/authoring_migrating_from_v1.html), so I presume pandoc's `subscript~2~` is also supported.

I didn't test this but I have a suspicion the "no space between $ and math" rule was quoted from [pandoc doc](http://rmarkdown.rstudio.com/authoring_pandoc_markdown.html#math) which is not exactly what pandoc actually implements.

#### [R Markdown v1](https://web.archive.org/web/20140721030657/https://support.rstudio.com/hc/en-us/articles/200486328-Equations-in-R-Markdown)
Backslashes, dollars, and WordPress-inspired `$latex ...$` and `$$latex ... $$` syntaxes.
Also supports raw MathML.

### [Retext when configured for math](http://sourceforge.net/p/retext/wiki/MathJax/)
Based on [pymarkups](http://pythonhosted.org//Markups/standard_markups.html#markdown-markup).
`$inline$`, `\(inline\)`, `$$display$$`, `\[display\]` as well as `\begin{foo}...\end{foo}`.

### [Moe](https://github.com/Moeditor/Moeditor/blob/cb5076e28644bde6a71b0572648ff8a2866a744c/views/main/CodeMirror/markdown_math.js#L450-L454)
`$inline$` and `$$display$$`.

### [MacDown](http://macdown.uranusjr.com/features/)
Uses Hoedown.  Math support is optional, has 2 modes:

  - `\\(inline\\)`, `\\[display\\]`, `$$dwim$$` (either inline or display depending on context).
  - `\\(inline\\)`, `\\[display\\]`, `$inline$`, `$$display$$`.

Also documented to support MathML [this simply follows from markdown's *ML pass-through plus MathJax (`TeX-AMS-MML_HTMLorMML` config) rendering MathML even on browsers that don't support it].

### [Haroopad](https://github.com/rhiokim/haroopad#enhanced-markdown-syntax)
Has to be enabled in Preferences (General tab > Enable Mathematics Expression).
Can choose between `$$$inline$$$` or `$inline$` syntax; either way supports `$$display$$`.
Also supports pandoc-like `^superscript^`, `~subscript~`.

See also [Korean doc about math](http://pad.haroopress.com/page.html?f=mathematics-expression) and [examples](http://pad.haroopress.com/page.html?f=sample-mathematics).

### [Uberwriter](https://bazaar.launchpad.net/~w-vollprecht/uberwriter/quickly_trunk/view/head:/help/stump/help.md#L666)
Uses pandoc for export, so supports `$inline$` (with heuristic of no spaces on inside of the dollars), `$$display$$` and raw `\foo{...}` and `\begin{bar}...\end{bar}`.  Plus standalone `~subscript~` and `^superscript^` syntaxes.

The regular preview doesn't render math, but you can preview an individual formula by right-clicking it (Esc to close).  This only works for dollar(s)-delimited math, not the other syntaxes pandoc recognizes.

### [Remarkable](https://github.com/jamiemcg/remarkable)
Didn't find clear documentation of math support.
[Changelog](https://remarkableapp.github.io/change_log.md) mentions pandoc-like `^superscript^`, `~subscript~` and new "MathJax support (slightly buggy)".
It seems `$inline$`, `$$display$$` are the supported syntaxes.
All the above work equally in preview, HTML and PDF export and are not confused by chars significant to markdown (like `*`) inside the math.

`\\[display\\]` and `\begin{foo}...\end{foo}` also work (preview and export) but content that look like markdown markup breaks the rendering — I suppose these are incidental side effect of MathJax running on the full output. (I'll report the issue)

### [Mark Text](https://github.com/marktext/marktext/blob/master/docs/MARKDOWN_SYNTAX.md#math-formulas)

The file syntaxes recognized are:

`$inline$` and
```
$$
display
$$
```

- In preferences -> Markdown, there is a "GitLab compatibility" option that adds partial support for GitLab syntaxes (as of 2021-02, fenced  ```` ```math ```` blocks supported but `` $`inline`$ `` not yet. https://github.com/marktext/marktext/issues/954)

- In preferences -> Markdown, can also enable support for pandoc subscript `H~2~O` & superscript `1^st^` syntax, and pandoc `[^1]` footnote syntax.

However, when editing the behavior is more complex structured editor...  Typing on a blank line $$<kbd>Enter</kbd> is enough to create a display math block; but after that, it becomes impossible to manipulate the `$$` delimiters — cursor can be either on a different line or inside the delimiters :-/  

Can always use View->Source Code Mode menu to switch to markdown source & back into structured mode.

### Atom with [markdown-preview-plus][] / [markdown-preview-katex][] plugins
`$inline$`, `$$display$$`, `\[display\]`.

[markdown-preview-plus]: https://github.com/Galadirith/markdown-preview-plus/blob/v1.4.0/LATEX.md#syntax
[markdown-preview-katex]: https://github.com/abejfehr/markdown-preview-katex/blob/master/LATEX.md#syntax

### [VSCode builtin markdown preview](https://code.visualstudio.com/updates/v1_58#_math-formula-rendering-in-the-markdown-preview)
`$inline$` (if not preceded nor followed by digit or ascii letter).  
`$$display$$`.  

Dollars can be escaped `\$` to disable math meaning, and to include a dollar inside: `$\frac{\$30}{\text{month}}$`.  
Uses KaTeX.

### ["markdown preview enhanced" plugins](https://shd101wyy.github.io/markdown-preview-enhanced/#/math) for [Atom](https://github.com/shd101wyy/markdown-preview-enhanced) and [VSCode](https://github.com/shd101wyy/vscode-markdown-preview-enhanced)

Both powered by https://github.com/shd101wyy/mume which can use KaTeX or MathJax, with configurable delimiters.  Default:

`$inline$`, `\(inline\)`.  
`$$display$$`, `\[display\]` or literal block:

    ```math
    display
    ```

### [Texts.io](http://www.texts.io/support/0020/)
It's a semi-WYSIWYG editor: IIUC editing happens on a document model, which is then [exported](http://www.texts.io/support/0009/) back into markdown.  Most markdown syntaxes can be manually entered and are then [auto-converted](http://www.texts.io/support/0018/) into the internal model — including `$inline$` followed by <kbd>Space</kbd> and `$$` followed by <kbd>Enter</kbd>.

Since version 1.2 defaults to Kramdown-style
```
$$
display
$$
```
and `$$inline$$`; it's possible to configure to use the older `$inline$` style.  Not sure of exact criteria when `$$` is display vs inline.

Conversions are generally Pandoc-powered.

### [Mou](https://twitter.com/mou/status/301241251980779520?lang=en)
`$$display$$` and `$$$inline$$$`.

An older version [documented](https://twitter.com/mou/status/249846806370988032) `\\(inline\\)` and  `\\[display\\]` plus requirement to convert double backslashes to triple (`\\[\begin{vmatrix} ... \\\ ... \end{vmatrix}\\]`); don't know if that's still supported.

### [Notepadqq](https://notepadqq.com/wp/2018/04/introducing-math-rendering-in-notepadqq-1-4/)
Need to enable View -> Math Rendering option.  Supported in all modes, not only in markdown files.
`$inline$`, `$$display$$`.

### Inkdrop with [math plugin](https://github.com/inkdropapp/inkdrop-math)
`$inline$`,
`````
$$
display
$$
`````
and
`````
```math
display
```
`````

### [Typora](https://typora.io)

Typora has math support (see [Math and Academic Functions](https://support.typora.io/Math/#math-block-display-math)). Both `$inline$` and `$$inline$$` would introduce inline math (according to the DOM, tested under Linux and macOS.). One would need to type `$$` followed by an Enter for display math.

`$inline$` could be enabled in the preference panel (default off), Typora also [support](https://support.typora.io/Math/#chemistry-expressions) [mhchem](https://mhchem.github.io/MathJax-mhchem/) for chemistry expressions.

MathJax syntax is supported (tested on macOS).

### [Caret](https://caret.io/)
`$$inline$$`, `$$$ display $$$`.  Uses KaTeX.  Renders math inside the editor.

### [Obsidian.md](https://github.com/obsidianmd/obsidian-docs/blob/master/en/How%20to/Format%20your%20notes.md#math)
`$inline$` with some undocumented heuristics — apparently opening `$` must not be followed by space, closing `$` must not be preceded by space nor followed by a digit.  
`$$display$$`.  
Uses MathJax.

### [Nota.md](https://nota.md/docs/markup-cheatsheet.html)
`$inline$`, `$$display$$`.

### [Supernotes](https://docs.supernotes.app/en/articles/3063489-maths-equations)
`$inline$`,
```
$$
display
$$
```

### [LightPaper for Mac](https://getlightpaper.com)

When Math Rendering enabled (using MathJax) it supports `$inline$`, `\(inline\)`, `$$display$$` and `\[display\]`. This editor allows you to add CSS and JS "script assets" and a callback that will be called
on update, which allows you to drop in KaTeX and support other styles (e.g. [GitLab math]( https://github.com/analog-garage/gitlab-math-util))

### [Marp](https://github.com/yhatt/marp/blob/master/example.md#maths-typesetting) presentation editor
`$inline$` and `$$display$$` (there must be no text on same line before/after display).

### [Deckset](https://docs.decksetapp.com/English.lproj/Formatting/08-formulas.html) presentation editor
kramdown-style `$$inline$$` and
```
$$
display
$$
```

### [Slideas](https://www.slideas.app/documentation/math/) presentation editor
kramdown-style `$$inline$$` and
```
$$
display
$$
```

### [Marked 2](http://marked2app.com/help/MathJax.html) previewer
Not an editor, just a live previewer refreshing every time you save.
Defaults to MultiMarkdown's `\\(inline\\)`, `\\[display\\]`.
Uses MathJax so [can be configured](http://marked2app.com/help/MathJax.html#additionalmathjaxconfiguration) to use other delimiters (and any other MathJax options).

### Emacs with [markdown-mode.el](http://jblevins.org/projects/markdown-mode/) with `markdown-enable-math` turned on
Highlights (and doesn't parse as markdown) `$..$`, `$$..$$`, or `\[..\]`.  But that's all.

### Emacs [MGL-PAX](http://melisgl.github.io/mgl-pax-world/mgl-pax-manual.html#toc-7-3-mathjax) lisp doc generator
[Not sure PAX belongs under "editors" but apparently it's a common lisp markdown docstrings -> HTML generator that runs under Emacs(?)]
`$inline$`, `$$display$$`.

### Qute
Apparently anything MathJax would recognize — dollars, backslashes, some latex constructs without math delimiters...

Qute is no longer developed, but I mention it fondly as its per-paragraph source/rendered toggling was one of the inspirations for Mathdown's in-place formatting and math rendering (the other was Emacs with preview-mode).

Mail clients
------------

### [MailMate](https://manual.mailmate-app.com/preferences#html-styling)

[Untested: mailmate has "raw" and "markdown" modes; doc sounds like this syntax works in both but didn't check.]
`````
~~~asciimath
((n(n+1))/2)^2
~~~

~~~texmath
{\frac{n(n+1)}{2}}^2
~~~
`````
(and `~~~math` shorthand if you only enable one of the syntaxes in preferences)

Inline with double backticks: ``` ``a^2 + b^2 = c^2`` ```


Mobile apps
-----------

### [EQ Writer](http://www.eqeditor.com/writer/)
Double backslashes (powered by MultiMarkdown).

### [neutriNote](https://play.google.com/store/apps/details?id=com.appmindlab.nano)
`\\(inline\\)`, `\\[display\\]`, `$$display`.

### [Markor](https://github.com/gsantner/markor/search?q=delimiters)
Need to enable (Settings -> Formats -> Markdown -> Math).

`$inline$`, `$$display$$`.  Requires delimiters & formula to be on one line.  Uses KaTeX.

---

### Dead
#### notepag.es
`%%inline%%`, `$$display$$`.  
https://web.archive.org/web/20110914060605/http://notepag.es/latexdemo, https://github.com/fivesixty/notepages/issues/22, http://chris-spencer.co.uk/2011/03/11/notepag.es-a-markdown-and-LaTeX-notepad/

---

Appendix: summary table
-----------------------

<table style="text-align: center;">
  <caption></caption>
  <thead>
    <tr> <th> <th colspan="4">LaTeX<th colspan="3">Escaped <th>“Smart”<br> <th rowspan="2">Naked<br>LaTeX
    <tr> <th> <th> <code>$</code> <th> <code>$$</code> <th> <code>\(</code> <th> <code>\[</code> <th> <code>\$</code> <th> <code>\\(</code> <th> <code>\\[</code> <th> <code>$$</code>
<tbody>
    <tr><th style="font-weight: normal; font-style: italic;">Editors/Notebooks
    <tr><th><a href="http://jupyter-notebook.readthedocs.io/en/latest/examples/Notebook/Working%20With%20Markdown%20Cells.html">Jupyter</a> <td> 💚 <td> 💚 <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💛
    <tr><th><a href="https://plus.google.com/115360165819500279592/posts/NCsfZzjMDrD">SageMathCloud</a> <td> 💚 <td> 💚 <td> 💚 <td> 💚 <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💛
    <tr><th><a href="https://www.rstudio.com/wp-content/uploads/2016/03/rmarkdown-cheatsheet-2.0.pdf">RStudio</a> <td> 💚 <td> 💚 <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💔
<tr><th><a href="https://github.com/goessner/mdmath">VSCode (via ext.)</a> <td> 💚 <td> 💚 <td> 💛 <td> 💛 <td> 💔 <td> 💔 <td> 💔 <td> 💛 <td> 💔
    <tr><th style="font-weight: normal; font-style: italic;">Q&amp;A sites
    <tr><th><a href="http://mathoverflow.net/editing-help">MathOverflow</a> <td> 💚 <td> 💚 <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💛
    <tr><th><a href="http://math.stackexchange.com/editing-help#latex">Math.SE</a> <td> 💚 <td> 💚 <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💛
    <tr><th><a href="http://physics.stackexchange.com/editing-help#latex">Physics.SE</a> <td> 💚 <td> 💚 <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💛
    <tr><th><a href="http://cs.stackexchange.com/editing-help#latex">CS.SE</a> <td> 💚 <td> 💚 <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💛
    <tr><th><a href="http://cstheory.stackexchange.com/editing-help#latex">CSTheory.SE</a> <td> 💚 <td> 💚 <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💛
    <tr><th><a href="http://chemistry.stackexchange.com/editing-help#latex">Chemistry.SE</a> <td> 💚 <td> 💚 <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💛
    <tr><th><a href="http://electronics.stackexchange.com/editing-help#latex">Electronics.SE</a> <td> 💔 <td> 💚 <td> 💔 <td> 💔 <td> 💚 <td> 💔 <td> 💔 <td> 💔 <td> 💛
    <tr><th><a href="http://crypto.stackexchange.com/editing-help#latex">Crypto.SE</a> <td> 💚 <td> 💚 <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💛
    <tr><th><a href="http://stats.stackexchange.com/editing-help#latex">Stats.SE</a> <td> 💚 <td> 💚 <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💛
    <tr><th style="font-weight: normal; font-style: italic;">IM/forums
    <tr><th><a href="http://blog.gitter.im/2014/09/16/maths-geeks-take-note/">Gitter</a> <td> 💔 <td> 💚<a href="#" title="Used for inline maths only">*</a> <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💔
    <tr><th><a href="https://meta.discourse.org/t/mathjax-plugin-supports-math-notation-using-latex/12826">Discourse</a> <td> 💚 <td> 💚 <td> 💚 <td> 💚 <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💛
    <tr><th style="font-weight: normal; font-style: italic;">Converters
    <tr><th><a href="http://fletcher.github.io/MultiMarkdown-4/math.html">MultiMarkdown</a> <td> 💚 <td> 💚 <td> 💔 <td> 💔 <td> 💔 <td> 💚 <td> 💚 <td> 💔 <td> 💔
    <tr><th><a href="http://pandoc.org/MANUAL.html#math">Pandoc</a> <td> 💚 <td> 💚 <td> 💛 <td> 💛 <td> 💔 <td> 💛 <td> 💛 <td> 💔 <td> 💔
    <tr><th><a href="https://kramdown.gettalong.org/syntax.html#math-blocks">Kramdown</a> <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💚 <td> 💔
    <tr><th><a href="https://github.com/hoedown/hoedown/blob/master/test/Tests/Math.text">Hoedown</a> <td> 💛 <td> 💛 <td> 💔 <td> 💔 <td> 💔 <td> 💚 <td> 💚 <td> 💚 <td> 💔
    <tr><th><a href="https://github.com/bhollis/maruku/blob/master/docs/math.md">Maruku</a> <td> 💚 <td> 💚 <td> 💔 <td> 💚 <td> 💔 <td> 💔 <td> 💔 <td> 💔 <td> 💔
    <tr> <td>&nbsp;
    <tr> <th> <th> <code>$</code> <th> <code>$$</code> <th> <code>\(</code> <th> <code>\[</code> <th> <code>\$</code> <th> <code>\\(</code> <th> <code>\\[</code> <th> <code>$$</code> <th>naked
</table>

---

Appendix: notable non-markdown tools
------------------------------------

  - [ReLaXed](https://github.com/RelaxedJS/ReLaXed/wiki/Features#equations)
    Uses "pug" language which allows embedding `:markdown-it` blocks ([example](https://github.com/RelaxedJS/ReLaXed-examples/blob/master/examples/paper/paper.pug)).
    `\\(inline\\)`, `$$display$$`.
    Not sure if this only works inside markdown or everywhere (I think MathJax just processes everything).

  - [Jemdoc](http://jemdoc.jaboc.net/latex.html) (you probably want its [MathJax variant](https://github.com/wsshin/jemdoc_mathjax)): `$inline$` and `\(display\)`.

    > Yes, round brackets instead of square brackets---this is to avoid a conflict with ordinary square brackets that are escaped to avoid being a link.  Sorry.

  - [Mathflowy](https://github.com/thricedotted/mathflowy) chrome extension for math in Workflowy: `\(inline\)`, `\[display\]`.

Appendix: Testing syntaxes
--------------------------

Testing `It costs between $10 and $20.`:
http://johnmacfarlane.net/babelmark2/?normalize=1&text=It+costs+between+%2410+and+%2420.
Only Maruku (Math-Enabled) recognized it as math.

Testing various syntaxes:
http://johnmacfarlane.net/babelmark2/?normalize=1&text=Inline%3A+%24dollar+%5Csqrt%7Bx%7D%24%2C+%5C(single+backslash+%5Csqrt%7Bx%7D%5C)%2C+%5C%5C(double+backslash+%5Csqrt%7Bx%7D%5C%5C).%0A%0ADisplay%3A+%24%24double+dollar+%5Csqrt%7Bx%7D%24%24%2C+%5C%5Bsingle+backslash+%5Csqrt%7Bx%7D%5C%5D%2C+%5C%5C%5Bdouble+backslash+%5Csqrt%7Bx%7D%5C%5C%5D.%0A

See also
--------

- MathType's "Works With..." database

  They mention every tool/site under the sun, e.g.
  http://www.dessci.com/en/products/mathtype/works_with.asp#!target=beegit
  although some entries are placeholders, and they don't go into much detail on the exact syntax.

- [MathOverflow: Tools for collaborative paper-writing](https://mathoverflow.net/questions/3044/tools-for-collaborative-paper-writing)

- https://github.com/rhythmus/markdown-resources
- https://github.com/mundimark/awesome-markdown