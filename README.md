# Formula sheet template for LaTeX, with a place for conditions

A two-column formula sheet in one file. Each entry has a name, a formula, and **the condition under which the formula is true**. The condition is set at the right edge, so you can see it before you use the formula.

![Preview of the template: a one-page probability sheet with 23 formulas in two columns](preview/main.png)

## Use it

1. Download `main.tex`. It is the only file you need.
2. Replace the entries below `YOUR SHEET STARTS HERE`.
3. Compile with pdfLaTeX, XeLaTeX or LuaLaTeX.

```latex
\topic{Events}
\entry{Conditional probability}{P(A\mid B)=\frac{P(A\cap B)}{P(B)}}{$P(B)>0$}
\entry{Complement}{P(A^{c})=1-P(A)}{}
```

The three arguments are the name, the formula without `$` signs, and the condition. Leave the last one empty if there is none.

- For A4 paper, change `letterpaper` to `a4paper`.
- About 35 entries of this size fit on one page. There is no warning when the page is full: a longer sheet runs on to page 2.
- It needs only packages that come with a normal TeX installation: geometry, iftex, fontenc, lmodern, amsmath, amssymb and multicol.
- It prints in black and white. There are no colored boxes.

The example is a sheet of 23 basic probability formulas. You can keep it, change it or delete it.

## Checked and not checked

- It compiles without errors, warnings or overfull boxes in TeX Live 2023, 2024 and 2026 with all three engines.
- The 23 formulas were checked with a program (algebra and small cases), except the definitions and three well-known theorems.
- Not checked: printing on paper, and online editors. Please check every formula you rely on.

## A larger paid version

We also sell a version for US$4. Everything you need for a normal sheet is in the free file. The paid one saves you the layout work if you want small print.

| | This template | Paid version |
|---|---|---|
| Paper | Letter or A4, portrait | Letter or A4, portrait or landscape, chosen in one settings line |
| Columns | 2 | 1 to 4 |
| Text size | 10 pt | chosen in the settings, for example 7.5, 8 or 9 pt |
| Example | probability, 23 formulas | calculus and linear algebra, 52 formulas on one page |
| Sharing the template file | allowed (LPPL) | not allowed |

The `\sheettitle`, `\topic` and `\entry` commands are the same in both, so you can move your sheet across. [See the paid version on Gumroad](https://yagiyamapress.gumroad.com/l/formula-sheet-latex?utm_source=github&utm_medium=repo&utm_campaign=formula-sheet-latex-template).

## License

`main.tex` is under the [LaTeX Project Public License 1.3c](LICENSE) or later. It is exempt from conditions 6b and 6d, as its header says: you can share a sheet you made from it without listing your changes or adding the original. What you type into the sheet, and the PDF, are yours. No credit is needed.

Made by Yagiyama Press. The status is author-maintained. We do not promise support, but you can open an issue if something does not compile.
