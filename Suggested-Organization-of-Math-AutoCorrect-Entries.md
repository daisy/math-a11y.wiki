# Result

We have created a sample HTML page that demonstrates how the above expected behavior could be achieved: [List of Commonly Used Math AutoCorrect Entries in Word 365](https://daisy.github.io/math-a11y/docs/ms-math/Listv2-of-Commonly-Used-Math-AutoCorrect-Entries-in-Word-365.html) and created an issue for it: [Improve list of Math AutoCorrect Codes found on the "Linear format equations using UnicodeMath and LaTeX in Word" support page #49](https://github.com/daisy/math-a11y/issues/49)

That HTML page is a result of the discussions and the developmental work that was performed on this wiki page and produced an HTML version of our recommended listing of Math AutoCorrect Entries as an improvement to the existing table of Math AutoCorrect codes on the [Linear format equations using UnicodeMath and LaTeX in Word](https://support.microsoft.com/en-us/office/linear-format-equations-using-unicodemath-and-latex-in-word-2e00618d-b1fd-49d8-8cb4-8d17f25754f8) support.microsoft.com page. 

## Background and Need
Math AutoCorrect in Word provides many codes for creating math expressions from the keyboard, but these codes can be challenging to find and use effectively. While these codes are powerful tools for entering mathematical expressions, their current documentation is difficult to navigate and not optimally organized for learning and reference.

See [Microsoft support page on needs improvement - Issue #12](https://github.com/daisy/math-a11y/issues/12) for background information and discussion.

## Implementation Approach
 - This page should create one list which is organized into categories indicating usage with the goal of making the commonly used Math AutoCorrect entries easier to find
 - The symbols by grade listing page is documentation what would specifically be created to support TVI's, and not for Microsoft. The page with that effort has been moved to [Math AutoCorrect Entries Organized by Grade Level](https://github.com/daisy/math-a11y/wiki/Math-AutoCorrect-Entries-Organized-by-Grade-Level)

# List of Commonly Used Math AutoCorrect Entries in Word 365
## How to Use This Guide
This reference organizes Math AutoCorrect entries by mathematical category to help you quickly find the codes you need. Each section contains commonly used symbols within that area of mathematics. The examples show basic usage patterns that you can adapt for your needs.

For teachers and students: Start with the Basic Arithmetic Operations and Common Mathematical Relationships sections. Other sections can be explored as needed for your specific subject area.

## Notes:
- **Important**: The AutoCorrect entries are case-sensitive.
- When spaces are important in the UnicodeMath examples provided below, a space is represented by the characters \<sp\>. 
- In UnicodeMath, you can negate most mathematical relations by prefixing them with a forward slash (/). For example, typing `/=` produces $`\not =`$ (not equal), and `/\subset` produces $`\not\subset`$ (not a subset). This convention provides a consistent, intuitive way to create negated relations that is easier to use than remembering separate AutoCorrect entries for each negated symbol.
- You can find these Math AutoCorrect codes directly in Microsoft Word: Open the Equation Toolbar > Expand the Conversions menu > View Equations Options > Select the "Math AutoCorrect" tab.
- See [Reference List Math Autocorrect Entries in MS Word 365 (Alphabetical)](https://github.com/daisy/math-a11y/wiki/Reference-List-Math-Autocorrect-Entries-in-MS-Word-365-(Alphabetical)) for a complete list of the Math AutoCorrect entries found in Microsoft Word 365 (sorted alphabetically by keyword).
- If no Math AutoCorrect entry exists for a common symbol listed below, we have provided the hexadecimal value for the symbol. Windows users can type the hexadecimal value and then press Alt+x to produce the symbol.
- For information on inserting a symbol that does not have a Math AutoCorrect entry, see [Insert a check mark or other symbol](https://support.microsoft.com/en-us/office/insert-a-symbol-09b3d8e6-cd92-423a-9f5e-7f813e7e4b9e).

## Basic Symbols and Operations 
| Description | Keyword | Symbol | Example Usage | LaTeX Equivalent | Example Output | Notes |
|-------------|---------|---------|---------------|------------------|----------------|--------|
| Addition | + | + | a+b | `a + b` | $`a + b`$ | Basic operator; no AutoCorrect needed |
| Subtraction/Minus | - | − | a-b | `a - b` | $`a - b`$ | Basic operator; no AutoCorrect needed |
| Multiplication (dot) | \cdot | ⋅ | a \cdot\<sp\>b | `a \cdot b` | $`a \cdot b`$ | |
| Multiplication (times) | \times | × | a \times\<sp\>b | `a \times b` | $`a \times b`$ | |
| Division sign | \div | ÷ | 6\div\<sp\>3 | `6\div 3` | $`6\div 3`$ | |
| Exponent/Power | ^ |  | x^2\<sp\> | `x^{2}` | $`x^{2}`$ | Basic operator; no AutoCorrect needed |
| Repeating decimal | \overbar | ‾ | 4.\overbar(3) | `4.\overline{3}` | $`4.\overline{3}`$ | |
| Plus or Minus | \pm | ± | a\pm\<sp\>b | `a \pm b` | $`a \pm b`$ | Can also type `+-` |
| Minus or Plus | \mp | ∓ | a\mp\<sp\>b | `a \mp b` | $`a \mp b`$ | Can also type `-+` |
| Square Root | \sqrt | √ | \sqrt\<sp\>x\<sp\> | `\sqrt{x}` | $`\sqrt{x}`$ | |
| Cube Root | \cbrt | ∛ | \cbrt\<sp\>x\<sp\> | `\sqrt[3]{x}` | $`\sqrt[3]{x}`$ | |
| Fourth Root | \qdrt | ∜ | \qdrt\<sp\>x\<sp\> | `\sqrt[4]{x}` | $`\sqrt[4]{x}`$ | |
| Subscript | _ |  | x_1\<sp\> | `x_{1}` | $`x_{1}`$ | Basic operator; no AutoCorrect needed |
| Cents sign | a2 Alt+x | ¢ | 50 a2 Alt+x | `50¢` | $`50¢`$ | |
| Infinity | \infty | ∞ | x \to \infty\<sp\> | `x \rightarrow \infty` | $`x \rightarrow \infty`$ |  |
| Pi | \pi | π | \pi\<sp\> | `\pi` | $`\pi`$ | For circles and trigonometry |
| Factorial | ! | ! | n! | `n!` | $`n!`$ | Basic operator; no AutoCorrect needed |
| Composed with | \circ | ∘ | (f\circ\<sp\>g)(x) | `(f\circ g)(x)` | $`(f\circ g)(x)`$ | |

## Fractions
| Description | Keyword | Symbol | Example Usage | LaTeX Equivalent | Example Output | Notes |
|-------------|---------|---------|---------------|------------------|----------------|--------|
| Stacked fraction | / | | 6/3\<sp\> | `\frac{6}{3}` | $`\frac{6}{3}`$ | Basic operator; no AutoCorrect needed |
| Skewed (bi-level) fraction | \sdivide | | 6\sdivide\<sp\>3 | | N/A | Cannot create skewed fractions in the core LaTeX/on this wiki |
| Linear fraction | \ldivide | | 6\ldivide\<sp\>3 | `6/3` | $`6/3`$ | |

## Common Mathematical Relationships
| Description | Keyword | Symbol | Example Usage | LaTeX Equivalent | Example Output | Notes |
|-------------|---------|---------|---------------|------------------|----------------|--------|
| Equal | = | = | a = b | `a = b` | $`a = b`$ | Basic operator; no AutoCorrect needed |
| Not Equal | \ne | ≠ | a \ne\<sp\>b | `a \neq b` | $`a \neq b`$ | Also available: `\neq` or `/=` |
| Less Than | < | < | a < b | `a < b` | $`a < b`$ | Basic operator; no AutoCorrect needed |
| Not Less Than | /< | ≮ | a /< b | `a \not< b` | $`a \not< b`$ |  |
| Greater Than | > | > | a > b | `a > b` | $`a > b`$ | Basic operator; no AutoCorrect needed |
| Not Greater Than | /> | ≯ | a /> b | `a \not> b` | $`a \not> b`$ |  |
| Less Than or Equal | \le | ≤ | a \le\<sp\>b | `a \leq b` | $`a \leq b`$ | Also available: `\leq` or `<=` |
| Neither Less Than Nor Equal to | /\le | ≰ | a /\le\<sp\>b | `a \not\leq b` | $`a \not\leq b`$ |  |
| Greater Than or Equal | \ge | ≥ | a \ge\<sp\>b | `a \geq b` | $`a \geq b`$ | Also available: `\geq` or `>=` |
| Neither Greater Than Nor Equal | /\ge | ≱ | a /\ge\<sp\>b | `a \not\geq b` | $`a \not\geq b`$ |  |
| Approximately Equal | \approx | ≈ | a \approx\<sp\>b | `a \approx b` | $`a \approx b`$ | |
| Proportional To | \propto | ∝ | a \propto\<sp\>b | `a \propto b` | $`a \propto b`$ | |
| Congruent to | \cong | ≅ | A\cong\<sp\>B| `A\cong B` | $`A\cong B`$ | | 
| Not congruent to | /\cong | ≇ | A/\cong\<sp\>B| `A\not\cong B` | $`A\not\cong B`$ | | 
| Similar to | \sim | ∼ | ABC\sim\<sp\>DEF | `ABC\sim DEF` | $`ABC\sim DEF`$ | |
| Not similar to | /\sim | ≁ | ABC/\sim\<sp\>DEF | `ABC\not\sim DEF` | $`ABC\not\sim DEF`$ | |

## Sets and Logic
| Description | Keyword | Symbol | Example Usage | LaTeX Equivalent | Example Output | Notes |
|-------------|---------|---------|---------------|------------------|----------------|--------|
| Element Of | \in | ∈ | x \in\<sp\>A | `x \in A` | $`x \in A`$ | |
| Not Element Of | \notin | ∉ | x \notin\<sp\>A | `x \notin A` | $`x \notin A`$ | Also available: `/\in` |
| Contains as member | \ni | ∋ | A\ni\<sp\>x | `A\ni x` | $`A\ni x`$| | |
| Subset of | \subset | ⊂ | A \subset\<sp\>B | `A \subset B` | $`A \subset B`$ | |
| Not a Subset of | /\subset | ⊄ | A /\subset\<sp\>B | `A \not\subset B` | $`A \not\subset B`$ | |
| Subset or equal to    | \subseteq    | ⊆ | A\subseteq\<sp\>B | `A \subseteq B` | $`A \subseteq B`$ | |
| Neither a Subset of nor equal to | /\subseteq    | ⊈ | A/\subseteq\<sp\>B | `A \not\subseteq B` | $`A \not\subseteq B`$ | |
| Superset of             | \superset      | ⊃ | A\superset\<sp\>B | `A \supset B` | $`A \supset B`$ | |
| Not a Superset of       | /\superset     | ⊅ | A/\superset\<sp\>B | `A \not\supset B` | $`A \not\supset B`$ | |
| Superset or equal to    | \superseteq    | ⊇ | A\superseteq\<sp\>B | `A \supseteq B` | $`A \supseteq B`$ | |
| Neither Superset of Nor Equal to    | /\superseteq    | ⊉ | A/\supseteq\<sp\>B | `A \not\supseteq B` | $`A \not\supseteq B`$ | |
| Union | \cup | ∪ | A \cup\<sp\>B | `A \cup B` | $`A \cup B`$ | |
| Intersection | \cap | ∩ | A \cap\<sp\>B | `A \cap B` | $`A \cap B`$ | |
| Biconditional | \leftrightarrow | ↔ | P\leftrightarrow\<sp\>Q | `P\leftrightarrow Q` | $`P\leftrightarrow Q`$ | |
| Implication | \rightarrow | → | P\rightarrow\<sp\>Q | `P\rightarrow Q` | $`P\rightarrow Q`$ | |
| And | \wedge | ∧ | P \wedge\<sp\>Q | `P \wedge Q` | $`P \wedge Q`$ | |
| Or | \vee | ∨ | P \vee\<sp\>Q | `P \vee Q` | $`P \vee Q`$ | |
| Not | \neg | ¬ | \neg\<sp\>P | `\neg P` | $`\neg P`$ | |
| Not AND (NAND) | 22bc Alt + x | ⊼ | P 22bc Alt + x Q | `P\barwedge Q` | $`P\barwedge Q`$ |
| Not OR (NOR) | 22bd Alt + x | ⊽ | P 22bd Alt + x Q|  |  | TODO |
| Exclusive OR (XOR) | \oplus | ⊕ | P \oplus\<sp\>Q | | | TODO |
| Exclusive NOR (XNOR) | \odot | ⊙ | P \odot\<sp\>Q | | | TODO |
| For All | \forall | ∀ | \forall\<sp\>x | `\forallx` | $`\forall x`$ | |
| There Exists | \exists | ∃ | \exists\<sp\>x | `\existsx` | $`\exists x`$ | |

## Special Sets
| Description | Keyword | Symbol | Example Usage | LaTeX Equivalent | Example Output | Notes |
|-------------|---------|---------|---------------|------------------|----------------|--------|
| Empty Set | \emptyset | ∅ | A = \emptyset\<sp\> | `A = \emptyset` | $`A = \emptyset`$ | |
| Complex Numbers|\doubleC| ℂ | z\in\doubleC\<sp\>| `z\in\mathbb{C}` | $`z\in ℂ`$ | |
| Integers|\doubleZ| ℤ | n\in\doubleZ\<sp\>| `z\in\mathbb{Z}` | $`z\in ℤ`$ | |
| Natural numbers|\doubleN | ℕ | x\in\doubleN\<sp\>| `x\in\mathbb{N}` | $`x\in ℕ`$ | |
| Rational Numbers|\doubleQ| ℚ | q\in\doubleQ\<sp\>| `q\in\mathbb{Q}` | $`q\in ℚ`$ | |
| Real Numbers|\doubleR| ℝ | y\in\doubleR\<sp\> | `y\in\mathbb{R}` | $`y\in ℝ`$ | |

## Greek Letters (Common)
| Description | Keyword | Symbol | Example Usage | LaTeX Equivalent | Example Output | Notes |
|-------------|---------|---------|---------------|------------------|----------------|--------|
| Alpha | \alpha | α | \alpha | `\alpha` | $`\alpha`$ | For angles/radiation |
| Beta | \beta | β | \beta | `\beta` | $`\beta`$ | For angles/radiation |
| Chi | \chi |χ | \chi | `\chi` | $`\chi`$ | Used in statistics |
| Delta | \delta | δ | \delta | `\delta` | $`\delta`$ | For change in a value |
| Capital Delta | \Delta | Δ | \Delta | `\Delta` | $`\Delta`$ | For change in a value |
| Gamma | \gamma | γ  | \gamma | `\gamma` | $`\gamma`$ | For angles/radiation |
| Lambda | \lambda | λ | \lambda | `\lambda` | $`\lambda`$ | For wavelength |
| Mu | \mu | μ | \mu | `\mu` | $`\mu`$ | for micro-prefix or friction |
| Omega | \omega | ω | \omega | `\omega` | $`\omega`$ | For angular velocity |
| Pi | \pi | π | \pi | `\pi` | $`\pi`$ | For circles and trigonometry |
| Phi | \phi | φ | \phi | `\phi` | $`\phi`$ | For angles |
| Rho | \rho | ρ | \rho | `\rho` | $`\rho`$ | For density in physics |
| Capital Sigma | \Sigma | Σ | \Sigma | `\Sigma` | $`\Sigma`$ | For summations |
| Tau | \tau | τ | \tau | `\tau` | $`\tau`$ | Time constant, torque |
| Theta | \theta | θ | \theta | `\theta` | $`\theta`$ | For angles |

## Calculus and Analysis
| Description | Keyword | Symbol | Example Usage | LaTeX Equivalent | Example Output | Notes |
|-------------|---------|---------|---------------|------------------|----------------|--------|
| Limit | lim | lim | lim_{x\to\infty} | `\lim_{x \to \infty}` | $`\lim_{x \to \infty}`$ | Text function; no AutoCorrect needed |
| To; right arrow | \to | → | x\to\<sp\>\infty\<sp\> | `x \rightarrow \infty` | $`x \rightarrow \infty`$ | Also available: `\rightarrow` |
| Infinity | \infty | ∞ | x\to\<sp\>\infty\<sp\> | `x \rightarrow \infty` | $`x \rightarrow \infty`$ |  |
| Prime | \prime | ' | f\prime(x) | `f'(x)` | $`f'(x)`$ | |
| Double prime | \pprime | ″ | f\pprime(x) | `f''(x)` | $`f''(x)`$ | |
| Triple prime | \ppprime | ‴ | f\ppprime(x) | `f'''(x)` | $`f'''(x)`$ | |
| Quadruple prime | \pppprime | ⁗ | f\pppprime(x) | `f''''(x)` | $`f''''(x)`$ | |
| Integral | \int | ∫ | \int_0^1\<sp\>x^2\<sp\>dx | `\int_0^1 x^2 dx` | $`\int_0^1 x^2 dx`$ | |
| Double Integral | \iint | ∬ | \iint\<sp\>f(x,y)dxdy | `\iint f(x,y)dxdy` | $`\iint f(x,y)dxdy`$ | |
| Triple Integral | \iiint | ∭ | \iiint\<sp\>f(x,y,z)dxdydz | `\iiint f(x,y,z)dxdydz` | $`\iiint f(x,y,z)dxdydz`$ | |
| Partial Derivative | \partial | ∂ | \partial\<sp\>f/\partial\<sp\>x | `\frac{\partial f}{\partial x}` | $`\frac{\partial f}{\partial x}`$ | |
| Sum | \sum | ∑ | \sum\<sp\>x_i\<sp\> | `\sum x_{i}` | $`\sum x_{i}`$ | |
| Product | \prod | ∏ | \prod\<sp\>x_i\<sp\> | `\prodx_{i}` | $`\prod x_{i}`$ | |
| Delta/Change | \Delta | Δ | \Delta\<sp\>x | `\Delta x` | $`\Delta x`$ | |
| Gradient/Nabla | \nabla | ∇ | \nabla\<sp\>f | `\nabla f` | $`\nabla f`$ | |

## Vectors and Geometry
| Description | Keyword | Symbol | Example Usage | LaTeX Equivalent | Example Output | Notes |
|-------------|---------|---------|---------------|------------------|----------------|--------|
| Line Segment (overbar) | \overbar | | \overbar(AB) | `\overline{AB}` | $`\overline{AB}`$ | |
| Line (left right arrow above) | \tvec | | (AB)\tvec\<sp\>\<sp\> | `\overleftrightarrow{AB}` | $`\overleftrightarrow{AB}`$ | |
| Vector | \vec | ⃗ | \vec{v} | `\vec{v}` | $`\vec{v}`$ | Adds arrow accent to character |
| Angle sign | \angle | ∠ | \angle\<sp\>ABC | `\angle ABC` | $`\angle ABC`$ | |
| Right angle sign | 221f Alt+x | ∟ | 221f Alt+x A | `∟A` | $`∟A`$ | Currently no AutoCorrect entry available |
| Perpendicular | \perp | ⊥ | A\perp\<sp\>B | `A \perp B` | $`A \perp B`$ | |
| Not perpendicular to | /\perp | ⊥̸ | \overbar(AB)\<sp\>/\perp\<sp\>\overbar(DF) | `\overline{AB} \not\perp \overline{DF}` | $`\overline{AB}\not\perp\overline{DF}`$ | |
| Parallel | \parallel | ∥ | A\parallel\<sp\>B | `A \parallel B` | $`A \parallel B`$ | |
| Not parallel to | /\parallel | ∦ | \overbar(AB)\<sp\>/\parallel\<sp\>\overbar(CD)| `\overline{AB}\not\parallel\overline{CD}` | $`\overline{AB}\not\parallel\overline{CD}`$| |
| Congruent to | \cong | ≅ | A\cong\<sp\>B| `A\cong B` | $`A\cong B`$ | | 
| Not congruent to | /\cong | ≇ | A/\cong\<sp\>B| `A\not\cong B` | $`A\not\cong B`$ | | 
| Similar to | \sim | ∼ | ABC\sim\<sp\>DEF | `ABC\sim DEF` | $`ABC\sim DEF`$ | |
| Not similar to | /\sim | ≁ | ABC/\sim\<sp\>DEF | `ABC\not\sim DEF` | $`ABC\not\sim DEF`$ | |
| Pi | \pi | π | \pi | `\pi` | $`\pi`$ | For circles and trigonometry |
| Degree | \degree | ° | 90\degree | `90^\circ` | $`90^\circ`$ | |
| Triangle | 25b3 Alt+x | △ | 25b3 Alt+x ABC | `\triangle ABC` | $`\triangle ABC`$ | Currently no AutoCorrect entry available |
| Parallelogram | \underline | ▱ | \underline\<sp\>ABCD | `▱ ABCD` | $`▱ ABCD`$ | |
| Circle | 25ef Alt+x | ◯ | 25ef Alt+x A | `\bigcirc A` | $`◯A`$ | Currently no AutoCorrect entry available |
| Circle with dot inside | \odot | ⊙ | \odot\<sp\>A | | | TODO |
| Arc | \overparen | ⌢ | \overparen(AB)\<sp\> | `\overparen{AB}` | $`\overparen{AB}`$ | |

## Chemistry and Physics
| Description | Keyword | Symbol | Example Usage | LaTeX Equivalent | Example Output | Notes |
|-------------|---------|---------|---------------|------------------|----------------|--------|
| Right Arrow | \rightarrow | → | A\rightarrow\<sp\>B | `A \rightarrow B` | $`A \rightarrow B`$ | Also available: `\to` or `->` |
| Left Right Arrow | \leftrightarrow | ↔ | A\leftrightarrow\<sp\>B | `A \leftrightarrow B` | $`A \leftrightarrow B`$ | |
| Approximately | \approx | ≈ | pH\approx\<sp\>7 | `pH \approx 7` | $`pH \approx 7`$ | |
| Plus or Minus | \pm | ± | 5\pm\<sp\>0.1 | `5 \pm 0.1` | $`5 \pm 0.1`$ | Can also type `+-` |
| Degrees Celsius | \degc | ℃ | 25\degc\<sp\> | `25\,^{\circ}\mathrm{C}` | $`25\,^{\circ}\mathrm{C}`$ | |
| Degrees Fahrenheit | \degf | ℉ | 25\degf\<sp\> | `25\,^{\circ}\mathrm{F}` | $`25\,^{\circ}\mathrm{F}`$ | |
| Much Less Than | \ll | ≪ | m_e\ll\<sp\>m_p | `m_e \ll m_p` | $`m_e \ll m_p`$ | Can also type `<<` |
| Much Greater Than | \gg | ≫ | F_g\gg\<sp\>F_e | `F_g \gg F_e` | $`F_g \gg F_e`$ | Can also type `>>` |

## Matrix and Array Operations
| Description | Keyword | Symbol | Example Usage | LaTeX Equivalent | Example Output | Notes |
|-------------|---------|---------|---------------|------------------|----------------|--------|
| Bare Matrix | \matrix | ■ | \matrix(a&b@c&d) | `\begin{matrix} a & b \\ c & d \end{matrix}` | $`\begin{matrix} a & b \\ c & d \end{matrix}`$ | |
| Matrix with Square Brackets | 24E2 Alt+x | ⓢ | 24E2 Alt+x (a&b@c&d) | `\begin{bmatrix} a & b \\ c & d \end{bmatrix}` | $`\begin{bmatrix} a & b \\ c & d \end{bmatrix}`$ | Currently no AutoCorrect entry available. Can also type `24E2 Alt+x` |
| Matrix with Curly Braces | 24C8 Alt+x | Ⓢ | 24C8 Alt+x (a&b@c&d) | `\begin{Bmatrix} a & b \\ c & d \end{Bmatrix}` | $`\begin{Bmatrix} a & b \\ c & d \end{Bmatrix}`$ | Currently no AutoCorrect entry available. Can also type `24C8 Alt+x` |
| Matrix with Parentheses | \pmatrix | ⒨ | \pmatrix(a&b@c&d) | `\begin{pmatrix} a & b \\ c & d \end{pmatrix}` | $`\begin{pmatrix} a & b \\ c & d \end{pmatrix}`$ | |
| Matrix with Single Vertical Bars | 24B1 Alt+x | ⒱ | 24B1 Alt+x (a&b@c&d) | `\begin{vmatrix} a & b \\ c & d \end{vmatrix}` | $`\begin{vmatrix} a & b \\ c & d \end{vmatrix}`$ | Currently no AutoCorrect entry available. Can also type `24B1 Alt+x` |
| Matrix with Double Vertical Bars | \Vmatrix | ⒩ | \Vmatrix(a&b@c&d) | `\begin{Vmatrix} a & b \\ c & d \end{Vmatrix}` | $`\begin{Vmatrix} a & b \\ c & d \end{Vmatrix}`$ | |
| Vertical Bar/Determinant | \vert | \| | \vert\<sp\>A\vert | `\lvert A \rvert` | $`\lvert A \rvert`$ | Also available: `\|` (pipe character) |
| Matrix Column Separator | & | & | \matrix(a&b@c&d) |  | | Basic operator; no AutoCorrect needed |
| Matrix Row Separator | @ | @ | \matrix(a&b@c&d) |  | | Basic operator; no AutoCorrect needed |

## Miscellaneous Common Symbols
| Description | Keyword | Symbol | Example Usage | LaTeX Equivalent | Example Output | Notes |
|-------------|---------|---------|---------------|------------------|----------------|--------|
| Therefore | \therefore | ∴ | A=B, \therefore\<sp\>B=A | `A=B,\ \therefore B=A` | $`A=B,\ \therefore B=A`$ | |
| Because | \because | ∵ | \because\<sp\>A=B, B=C | `\because A=B,\ B=C` | $`\because A=B,\ B=C`$ | |
| Horizontal ellipsis centered vertically | \cdots | ⋯ | 1 + 2 + \cdots\<sp\>+ n | `1 + 2 + \cdots + n` | $`1 + 2 + \cdots + n`$ | |
| Vertical ellipsis centered horizontally | \vdots | ⋮ | \vdots\<sp\> | `\vdots` | $`\vdots`$ | |
| Downward-slanting diagonal ellipsis | \ddots | ⋱ | \ddots\<sp\> | `\ddots` | $`\ddots`$ | |
| General ellipsis (used in lists) | \dots | … | 1, 2, 3,\dots\<sp\> | `1, 2, 3,\dots` | $`1, 2, 3,\dots`$ | Also available: `\ldots` |

## Related pages
- For information in adding, editing, viewing all Math AutoCorrect entries, or adjusting their settings, see [MICROSOFT SHOULD CREATE THIS PAGE](https://www.bing.com/search?q=MS+Word+add%2C+edit%2C+view+all+math+autocorrect+entries%2C+or+adjust+their+settings&form=QBLH&sp=-1&ghc=1&lq=0&pq=ms+word+add%2C+edit%2C+view+all+math+autocorrect+entries%2C+or+adjust+their+settings&sc=7-78&qs=n&sk=&cvid=975C5FEA4EB646D48CA9E228E3D32454&ghsh=0&ghacc=0&ghpl=)
- For information on using these Math AutoCorrect entries to create math expressions using the Equation Editor, please see: [MICROSOFT SHOULD CREATE THIS PAGE: something more comprehensive than the current support page but at a lower reading level than the UnicodeMath
A Nearly Plain-Text Encoding of Mathematics UTN](https://www.bing.com/search?q=support.microsoft.com+word+how+to+write+math+using+the+UnicodeMath+linear+format+equation+editor&form=QBLH&sp=-1&ghc=1&lq=1&pq=support.microsoft.com+word+how+to+write+math+using+the+unicodemath+linear+format+equation+editor&sc=0-96&qs=n&sk=&cvid=559ACE86BE004B8FB62E8FC64BF09736&ghsh=0&ghacc=0&ghpl=)

