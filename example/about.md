# Markdown Showcase

This document exists to demonstrate what renders nicely. Use it as a reference for the formatting features available in your own writing.

## Headings

You're already looking at an `h1` (the document title) and an `h2` (just above this paragraph). Each level has distinct styling — `h2` gets a thin underline, `h3` and `h4` step down progressively in size.

### This is an h3

#### And this is an h4

## Body text

Normal paragraphs render in Georgia at a comfortable reading line-height. **Bold** is bold, *italic* is italic, and ***both at once*** also works. `Inline code` gets a subtle gray background and monospace font.

## Lists

Unordered:

- First item
- Second item, with **emphasis**
- Third item, with `code`
  - Nested items work
  - And go further if needed

Ordered:

1. Step one
2. Step two
3. Step three

## Code blocks

Triple-backtick fenced code blocks render with a bordered background:

```r
library(lavaan)

mod <- '
  FW =~ FW1 + FW2 + FW3 + FW4 + FW5
  DE =~ DE1 + DE2 + DE3 + DE4 + DE5
'

fit <- cfa(mod, data = my_data, estimator = "MLR")
summary(fit, standardized = TRUE, fit.measures = TRUE)
```

```python
def fibonacci(n):
    a, b = 0, 1
    for _ in range(n):
        yield a
        a, b = b, a + b
```

Language hints (`r`, `python`, etc.) don't trigger syntax highlighting in this minimal version — the code just renders cleanly in a monospace font.

## Blockquotes

> The fault, dear Brutus, is not in our stars,
> But in ourselves, that we are underlings.

Multi-paragraph blockquotes work too:

> A quote with a thought.
>
> And a follow-up paragraph.

## Tables

| Construct | α | ω |
|---|---|---|
| Free Will | .84 | .85 |
| Determinism | .77 | .77 |
| Fatalism | .85 | .85 |
| Randomness | .78 | .78 |

Headers, alignment, all standard markdown table syntax.

## Math (KaTeX)

Inline math: $E = mc^2$ and $\alpha + \beta = \gamma$.

Display math:

$$
\omega = \frac{(\sum \lambda_i)^2}{(\sum \lambda_i)^2 + \sum (1 - \lambda_i^2)}
$$

$$
\text{CFI} = 1 - \frac{\max(\chi^2_M - df_M, 0)}{\max(\chi^2_B - df_B, \chi^2_M - df_M, 0)}
$$

KaTeX handles most LaTeX you'd want — Greek letters, fractions, sums, integrals, matrices, aligned equations.

## Links

A regular link: [Project documentation](https://example.com).

In-page navigation works via URL hashes — clicking the back button (top left) returns you to the index.

## Horizontal rules

A `---` on its own line produces a horizontal rule:

---

Useful for separating sections within a long document.

## What's NOT supported

- **Footnotes** — markdown footnote syntax (`[^1]`) doesn't render here. Use parenthetical asides or HTML `<sup>` tags instead.
- **Embedded images** — local images can be referenced via standard markdown image syntax (`![alt](path)`), but they need to be in your repo and the path needs to be relative to `reader.html`.
- **Syntax highlighting** — code blocks render in monospace but without color highlighting. Add highlight.js or Prism if you need it.
- **Diagrams** (Mermaid, etc.) — not included by default. Could be added with another script tag.

## Customizing

Everything visual lives in CSS variables at the top of `reader.html`. The full palette:

```css
--bg, --fg, --fg-muted, --fg-faint
--fg-heading, --fg-subheading
--border, --border-light, --border-mid
--card-bg, --hover-bg, --hover-border
--blockquote-bg, --blockquote-border, --blockquote-fg
--code-bg, --pre-bg, --pre-border
--th-bg, --link
```

Both light and dark themes are defined; the dark theme uses `[data-theme="dark"]` selectors. Edit either palette without touching markup.
