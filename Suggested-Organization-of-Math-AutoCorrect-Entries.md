# Work in Progress!
## To-do list:
 - Settle on table column headers
 - Include any relevant entries from the list of new Math AutoCorrect entries we are suggesting
 - Find a way to indicate the entries that are new/suggested (don't currently exist)
 - Ensure examples are as general and basic as possible
 - Get speech text from MathCAT ClearSpeak Verbose for each example

## Background and Need
 - See [Microsoft support page on needs improvement](https://github.com/daisy/math-a11y/issues/12) for background information and discussion.
## Implementation Approach
 - This page should create one list which is organized into categories indicating usage with the goal of making the commonly used Math AutoCorrect entries easier to find
 - The symbols by grade listing page is documentation what would specifically be created to support TVI's, and not for Microsoft. The page with that effort has been moved to [Math AutoCorrect Entries Organized by Grade Level](https://github.com/daisy/math-a11y/wiki/Math-AutoCorrect-Entries-Organized-by-Grade-Level)

# List of Commonly Used Math AutoCorrect Entries in Word 365
## Notes:
- **Important**: The codes are case-sensitive.
- When spaces are important in the UnicodeMath examples provided below, a space is represented by the characters \<sp\>. 
- See [Reference List Math Autocorrect Entries in MS Word 365 (Alphabetical)](https://github.com/daisy/math-a11y/wiki/Reference-List-Math-Autocorrect-Entries-in-MS-Word-365-(Alphabetical)) for a complete list of the Math AutoCorrect entries found in Microsoft Word 365 (sorted alphabetically by keyword).
- For information on inserting a symbol that does not have a Math AutoCorrect entry, see [Insert a check mark or other symbol](https://support.microsoft.com/en-us/office/insert-a-symbol-09b3d8e6-cd92-423a-9f5e-7f813e7e4b9e).

### Basic Arithmetic
| **Description** | **Syntax** | **Example in UnicodeMath** | **Professional Output** |
|----|----|----|----|
| Addition | + | 6+3 | $` 6+3 `$ |
| Subtraction | - | 6-3 | $` 6-3 `$ |
| Multiplication (times sign) | \times | 6\times\<sp\>3 | $` 6\times 3 `$ |
| Multiplication (dot) | \cdot | 6\cdot\<sp\>3 | $` 6\cdot 3 `$ |
| Division sign | \div | 6\div\<sp\>3 | $` 6\div 3 `$ |

### Fractions
| **Description** | **Syntax** | **Example in UnicodeMath** | **Professional Output** |
|----|----|----|----|
| Stacked fraction | / | 6/3 | $` \frac{6}{3} `$ |
| Skewed fraction | \sdivide | 6\sdivide\<sp\>3 | $` \frac{6}{3} `$ |
| Linear fraction | \ldivide | 6\ldivide\<sp\>3 | $` 6/3 `$ |

### Equality/Inequality Symbols
| **Description** | **Syntax** | **Example in UnicodeMath** | **Professional Output** |
|----|----|----|----|
| Equals | = | x=10 | $` x = 10 `$ |
| Not Equal | \ne | x\ne\<sp\>10 | $` x \neq 10 `$ |
| Less than | \< | x\<10 | $` x < 10 `$ |
| Greater than | \> | x\>10 | $` x > 10 `$ |
| Less than or equal | \le | x\le\<sp\>10 | $` x \leq 10 `$ |
| Greater than or equal | \ge | x\ge\<sp\>10 | $` x \geq 10 `$ |

### Geometry
| **Description** | **Syntax** | **Example in UnicodeMath** | **Professional Output** |
|----|----|----|----|
| Line (overbar) | \overbar | \overbar(AB) | $$\overline{AB}$$ |
| Line (left right arrow above) | \tvec | (AB)\tvec\<sp\>\<sp\> | $$\overleftrightarrow{AB}$$ |
|degree symbol|\degree|90\degree\<sp\>|$`90°`$|
|Angle sign| \angle | \angle\<sp\>A | $$\angle A$$ |
|Right angle sign| 221f Alt+x | 221f Alt+x A | $$∟A$$ |
|Measured angle|2221 Alt+x|2221 Alt+x ABC=45\degree\<sp\>|$`\measuredangle ABC=45°`$|
|pi|\pi|A=\pi r^2|$`A=\pi r^2`$|
|Parallel to|\parallel|\overbar(AB)<sp>\parallel<sp>\overbar(CD)|$`\overline{AB}\parallel\overline{CD}`$|
|Not parallel to|/\parallel|\overbar(AB)<sp>/\parallel<sp>\overbar(CD)|$`\overline{AB}\not\parallel\overline{CD}`$|
|Perpendicular to| \perp | \overbar(AB)\<sp\>\perp\<sp\>\overbar(CD) | $$\overline{AB}\perp\overline{CD}$$ |
|Not perpendicular to|/\perp| \overbar(AB)\<sp\>/\perp\<sp\>\overbar(DF) | $$\overline{AB}\not\perp\overline{DF}$$ |
|Triangle| 25b3 Alt+x | 25b3 Alt+x ABC | $$\bigtriangleup ABC$$ |
|Circle| 25ef Alt+x | 25ef Alt+x A | $$◯A$$ |

### Set Membership and Relations:
| **Description**        | **Syntax**   | **Example in UnicodeMath**    | **Professional Output**         |
|------------------------|--------------|--------------------------------|---------------------------------|
|Element of              | \in          | x\in\<sp\>A                    | $`x \in A`$                     |
|Subset of               | \subset      | A\subset\<sp\>B                | $`A \subset B`$                 |
|Superset of             | \supset      | A\supset\<sp\>B                | $`A \supset B`$                 |
|Subset or equal to      | \subseteq    | A\subseteq\<sp\>B              | $`A \subseteq B`$               |
|Superset or equal to    | \supseteq    | A\supseteq\<sp\>B              | $`A \supseteq B`$               |

### Set Operations:
| **Description** | **Syntax** | **Example in UnicodeMath** | **Professional Output** |
|----|----|----|----|
|Union|\cup|A\cup\<sp\>B|$`A\cup B`$|
|Intersection|\cap|A\cap\<sp\>B|$`A\cap B`$|
|Set minus|\setminus|A\setminus\<sp\>B|$`A\setminus B`$|

### Special Sets:
| **Description** | **Syntax** | **Example in UnicodeMath** | **Professional Output** |
|----|----|----|----|
|Empty set|\emptyset|A=\emptyset\<sp\>|$`A=\emptyset`$|
|Complex Numbers|\C|z\in\C|$`z\in\mathbb{C}`$|
|Integers|\Z|n\in\Z\<sp\>|$`z\in\mathbb{Z}`$|
|Natural numbers|\N|x\in\N|$`x\in\mathbb{N}`$|
|Rational Numbers|\Q|q\in\Q\<sp\>|$`q\in\mathbb{Q}`$|
|Real Numbers|\R|y\in\R\<sp\>|$`y\in\mathbb{R}`$|

### Matrices 
| **Description** | **Syntax** | **Example in UnicodeMath** | **Professional Output** |
|----|----|----|----|
|Bare matrix|\matrix<br>() around contents<br>& to separate columns<br>@ to separate rows|\matrix(a&b@c&d)|$`\begin{matrix} a & b \\ c & d \end{matrix}`$|
|Matrix in parentheses|\pmatrix<br>() around contents<br>& to separate columns<br>@ to separate rows|\pmatrix(a&b@c&d)|$`\begin{pmatrix} a & b \\ c & d \end{pmatrix}`$|
|Matrix in square brackets|[ ] around bare matrix markup<br>\matrix<br>() around contents<br>& to separate columns<br>@ to separate rows|[\matrix(a&b@c&d)]|$`\begin{bmatrix} a & b \\ c & d \end{bmatrix}`$|
|Matrix in vertical lines|\| \| around bare matrix markup<br>\matrix<br>() around contents<br>& to separate columns<br>@ to separate rows|[\|\matrix(a&b@c&d)\||$`\begin{vmatrix} a & b \\ c & d \end{vmatrix}`$|
|Matrix in double vertical lines|\Vmatrix<br>() around contents<br>& to separate columns<br>@ to separate rows|\Vmatrix(a&b@c&d)|$`\begin{Vmatrix} a & b \\ c & d \end{Vmatrix}`$|

### Ellipses
| **Description** | **Syntax** | **Example in UnicodeMath** | **Professional Output** |
|----|----|----|----|
|Horizontally Centered Ellipsis|\cdots|\pmatrix(a_11&a_12&\cdots&a_1n)|$`\begin{pmatrix} a_{11} & a_{12} & \cdots & a_{1n} \end{pmatrix}`$|
|Vertical Ellipsis|\vdots|\pmatrix(a_11@a_21@\vdots@a_n1)|$`\begin{pmatrix} a_{11} \\ a_{21} \\ \vdots \\ a_{n1} \end{pmatrix}`$|
|Downward-slanting Ellipsis (left diagonal ellipsis)|\ddots|\pmatrix(a_11&a_12&\cdots&a_1n@a_21&a_22&\cdots&a_2n@ \vdots&\vdots&\ddots&\vdots@a_m1&a_m2&\cdots&a_mn)|$`\begin{pmatrix}a_{11} & a_{12} & \cdots & a_{1n} \\ a_{21} & a_{22} & \cdots & a_{2n} \\ \vdots & \vdots & \ddots & \vdots \\ a_{m1} & a_{m2} & \cdots & a_{mn} \end{pmatrix}`$|
|General ellipsis (used in lists)|\dots|1, 2, 3,\dots|$` 1, 2, 3,\dots `$|
|Low ellipsis (aligned at the baseline of text)|\ldots|1, 2, 3,\ldots|$` 1, 2, 3,\ldots `$|

## Related pages
- For information in adding, editing, viewing all Math AutoCorrect entries, or adjusting their settings, see [MICROSOFT SHOULD CREATE THIS PAGE](https://www.bing.com/search?q=MS+Word+add%2C+edit%2C+view+all+math+autocorrect+entries%2C+or+adjust+their+settings&form=QBLH&sp=-1&ghc=1&lq=0&pq=ms+word+add%2C+edit%2C+view+all+math+autocorrect+entries%2C+or+adjust+their+settings&sc=7-78&qs=n&sk=&cvid=975C5FEA4EB646D48CA9E228E3D32454&ghsh=0&ghacc=0&ghpl=)
- For information on using these Math AutoCorrect entries to create math expressions using the Equation Editor, please see: [MICROSOFT SHOULD CREATE THIS PAGE: something more comprehensive than the current support page but at a lower reading level than the UnicodeMath
A Nearly Plain-Text Encoding of Mathematics UTN](https://www.bing.com/search?q=support.microsoft.com+word+how+to+write+math+using+the+UnicodeMath+linear+format+equation+editor&form=QBLH&sp=-1&ghc=1&lq=1&pq=support.microsoft.com+word+how+to+write+math+using+the+unicodemath+linear+format+equation+editor&sc=0-96&qs=n&sk=&cvid=559ACE86BE004B8FB62E8FC64BF09736&ghsh=0&ghacc=0&ghpl=)

<!--
94,∫,\int,High (9-12)
93,∞,\infty,High (9-12)

5,$$\alpha$$,\alpha,High (9-12)
19,$$\beta$$,\beta,High (9-12)
73,$$\gamma$$,\gamma,High (9-12)
24,$$\mu$$,\mu,High (9-12)

39,$$\cup$$,\cup,High (9-12)
27,$$\cap$$,\cap,High (9-12)

190,Σ,\sigma,High (9-12)

91,∈,\in,High (9-12)
203,⊂,\subset,High (9-12)

153,∂,\partial,High (9-12)
94,∫,\int,High (9-12)
-->
