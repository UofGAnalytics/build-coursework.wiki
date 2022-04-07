The previous compiler, BOLDTools converted coursework as: 

1. RMarkdown -> LaTeX with [Knitr](https://yihui.org/knitr)
2. LaTeX -> PDF (or HTML) with [Pandoc](https://pandoc.org) 

In this compiler, the journey goes: 

1. RMarkdown -> Markdown with [Knitr](https://yihui.org/knitr)
2. Markdown with embedded TeX -> HTML with embedded TeX with [Remark](https://remark.js.org)
3. HTML with embedded TeX -> HTML with accessible rendered SVG equations with [MathJax](https://www.mathjax.org)
4. HTML -> PDF with [Puppetteer](https://pptr.dev)

The real-world difference is at no point is the document entirely LaTeX using this compiler.  Previously, LaTeX could be used in place of equivalent Markdown syntax, which although not idiomatic RMarkdown, worked anyway.  Unfortunately now it probably wont work— TeX should only be used for math equations.

Below is a conversion chart for anyone looking for the "Markdown way" to format content which is currently done with LaTeX.

| Old version | Convert to |
|------------|------------|
| latex tables | markdown tables |
| texttt | \`\`| 
| etc | etc|
