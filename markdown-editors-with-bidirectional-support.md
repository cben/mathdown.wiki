Mathdown's bidi support is really very bad, even with (undiscoverable) `?dir=rtl` mode, due to CodeMirror bidi being limited, and me being stuck on an old CodeMirror.
https://github.com/cben/mathdown/issues/23

## Editors with bidi support

Decent alternatives I found, especially with math support:

- retext (GTK editor — great bidi; conversion via python-markups).  Enable WebKit option for stylable preview.

- https://gitlab.gnome.org/somas/apostrophe (uses GTK).
  
  Con: it applies "negative margin" to LTR (but not RTL!) header and list lines, so the `#` and bullets / numbers protrude to the left of the main body of text.  I see why people try this trick, but IMHO it's very confusing to understanding markdown indentation rules :-1:

- 

## Improving HTML output

P.S. The export and preview in most editors that use a real layout engine can be much improved by starting the doc with something like:
```
<style>
*{ text-align: start; unicode-bidi: isolate; }
pre, code, .sourceCode, .ltr { direction: ltr; text-align: left; unicode-bidi: -webkit-isolate; unicode-bidi: -moz-isolate; unicode-bidi: isolate; }
</style>

<div dir=auto markdown=1>

```
(and closing with a `</div>` if feeling generous ;-)
note: the empty lines around `<div` and `</div>` are important for CommonMark parsers to treat following text as markdown, not HTML.

This is still suboptimal.  A good converter would slap `dir=auto` on like _every element_.  This _can not_ be simulated by any value of CSS.

TODO: explore `unicode-bidi: plaintext;`.  It does auto-detect some directions, but in funny ways, e.g. list bullets still remain on right side but LTR text will be left-aligned...  This actually has some benefits on a mixed list, but it shows it's not equivalent to setting dir=auto or dir=ltr.