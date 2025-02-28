# Note: Work in Progress - not a finalized document

# Relevant Discussions
This page is the product of the following two discussions:
- [Let's Generate a List of Aliases for Existing Math AutoCorrect Codes](https://github.com/daisy/math-a11y/discussions/25)
- [Let's Generate a List of Missing Math AutoCorrect Codes for Commonly Used Symbols](https://github.com/daisy/math-a11y/discussions/26)

For reference, there is a complete list of the MathAutoCorrect shortcodes in MS Word 365 in the wiki: [Reference List Math Autocorrect Entries in MS Word 365 (Alphabetical)](https://github.com/daisy/math-a11y/wiki/Reference-List-Math-Autocorrect-Entries-in-MS-Word-365-(Alphabetical))

# Background and Need
The Microsoft Word Equation Editor's UnicodeMath linear input system, with its AutoCorrect short codes, is a crucial tool for users who rely on screen readers to create and edit mathematical content. While the existing system of short codes is comprehensive, many of these codes were designed to reflect the visual appearance of symbols (e.g., \cup for union, \cap for intersection) rather than their mathematical meaning. This creates unnecessary cognitive load for several key user groups:

 - Screen reader users who cannot see the visual representation
 - Students learning mathematical concepts for the first time
 - Teachers and content creators who need to work efficiently
 - Users whose primary language isn't English

The goal of this page is to enhance math accessibility through intuitive Math AutoCorrect short codes. While the existing codes are maintained for users who prefer them, these additional short codes provide many benefits:

1. Improved Accessibility
   - Provides meaning-based alternatives to shape-based codes
   - Aligns with how mathematical concepts are verbalized by screen readers
   - Reduces the need to memorize non-intuitive symbol names

2. Enhanced Learning Support
   - Matches the language used in classroom instruction
   - Reflects how concepts are explained in textbooks

3. Increased Efficiency
   - Offers intuitive alternatives that are easier to remember
   - Reduces the need to consult documentation

4. Better User Experience
   - Provides clear, purpose-driven alternatives (e.g., \union vs \cup)
   - Improves consistency with mathematical terminology
   - Supports both novice and advanced users

# Implementation Approach
The additions proposed should:
 - Focus on commonly used mathematical operations 
   - focus on those that particularly benefit students in elementary through undergraduate education
   - support building intuitive connections between symbols and their meanings to enhance mathematical understanding
 - Note the distinction of focusing on cases where the current code creates unnecessary cognitive load rather than cases where learning the notation itself is valuable:
    - Add alternatives when the current code reflects arbitrary visual appearance
    - Don't replace conventional codes when the symbol itself is part of mathematical vocabulary (Preserve conventional notation where it serves pedagogical value)
 - Complement rather than replace existing codes
 - Avoid conflicts with existing codes
 - Follow consistent naming patterns
 - Prioritize clarity over brevity

# Proposed New Math AutoCorrect Entries for Commonly Used Symbols

## How to Read These Tables
Each section contains a table organizing proposed new Math AutoCorrect entries by mathematical category. The tables have six columns:
1. Name - Description of the symbol
2. Symbol - The mathematical symbol
3. Unicode Hex Value - The Unicode hexadecimal value for the symbol
4. Existing Entries(s) - Current AutoCorrect entries(s) if any exist, or "None" if the symbol has no current AutoCorrect entry
5. Proposed New Alternative(s) - Proposed new or alternative AutoCorrect entry(s), shown in `backticks`
6. Notes - Additional context or important information

Multiple proposed codes for a single symbol are separated by commas.

## Currency Symbols
|Name|Symbol|Unicode Hex Value|Existing Entry(s)|Proposed New/Alternative(s)|Notes|
|----|------|----|----|----------------|-----|
|Cents sign|¢|U+00A2|None|`\cents`|Commonly used to help young students understand money-related arithmetic.|

# Numbers
|Name|Symbol|Unicode Hex Value|Existing Entry(s)|Proposed New Alternative(s)|Notes|
|----|------|----|----|----------------|-----|
|Repeating decimal|‾|N/A|`\overbar`, `\overline`|`\repeat`|Common in early algebra; current codes don't reflect mathematical meaning|
|Repeating decimal|‾|N/A|`\overbar`, `\overline`|`\repeating`|Common in early algebra; current codes don't reflect mathematical meaning|

## Basic Symbols and Operations
|Name|Symbol|Unicode Hex Value|Existing Entry(s)|Proposed New/Alternative(s)|Notes|
|----|------|----|----|----------------|-----|
| Infinity |∞|U+221E |`\infty`|`\infinity`||
| Square root |√|U+221A |`\sqrt`|`\2root`||
| Cube root |∛|U+221B |`\cbrt`|`\3root`||
| Fourth root |∜|U+221C |`\qdrt`|`\4root`||
|Composition|∘|U+2218 |`\circ`|`\comp`||
|Degrees|°|U+00B0|`\degree`|`\deg`||
|Radians|㎭|U+33AD|N\A|`\rad`||
|Join|⋈|U+22C8|`\bowtie`|`\join`||
|End of proof, QED|∎|U+220E|N/A|`\qed`||


## Geometry and Measurement
|Name|Symbol|Unicode Hex Value|Existing Entry(s)|Proposed New/Alternative(s)|Notes|
|----|------|----|----|----------------|-----|
|Circle|◯|U+25EF|None|`\circle`|The circle symbol is larger than the letter O, but could possibly be confused with the letter O. Note that `\odot` produces ⊙, which is read as "circle dot operator."|
|Circle with dot inside|⊙|U+2299 |`\odot`|`\circledot`||
|Line|$`\overleftrightarrow{AB}`$|N/A|None|`\line`|Uses the \tvec command.|
|Segment|‾|N/A|`\overbar`, `\overline`|`\seg`|Direct connection to mathematical terminology|
|Measured angle|∡|U+2221|None|`\measangle`||
|Right angle|∟|U+221F|None|`\rightangle`|This symbol does not appear in any of the galleries of Word's equation toolbar.|
|Triangle|△|U+25B3|None|`\triangle`|This is read as "white up-pointing triangle."|
|Parallelogram|▱|U+25B1|`\underline`|`parallelogram`|
|Not parallel to|∦|U+2226|N/A|`\notparallel`| Using `/\parallel` does not work.|
|Ray|→|U+20D7 |`\vec`|`\ray`|Students learn rays before vectors in geometry; current code creates unnecessary cognitive load by using vector terminology for a basic geometric concept|
|Arc|⌢|U+23DC |`\overparen`|`\arc`|Current code reflects shape rather than mathematical meaning; new code matches standard geometric terminology and verbal expression|

## Inequalities and Relations
|Name|Symbol|Unicode Hex Value|Existing Entry(s)|Proposed New/Alternative(s)|Notes|
|----|------|----|----|----------------|-----|
|Not less than|≮|U+226E|`/<`|`\nlt`|The symbol is not rendering properly in Edge or Chrome (OK in Firefox).|
|Not less than|≮|U+226E|`/<`|`\notlt`|The symbol is not rendering properly in Edge or Chrome (OK in Firefox).|
|Not greater than|≯|U+226F|`/>`|`\ngt`|The symbol is not rendering properly in Edge or Chrome (OK in Firefox).|
|Not greater than|≯|U+226F|`/>`|`\notgt`|The symbol is not rendering properly in Edge or Chrome (OK in Firefox).|
|Neither less than nor equal to|≰|U+2270|`/\le`|`\nleq`|The symbol is not rendering properly in Edge or Chrome (OK in Firefox).|
|Neither less than nor equal to|≰|U+2270|`/\le`|`\notle`|The symbol is not rendering properly in Edge or Chrome (OK in Firefox).|
|Neither greater than nor equal to|≱|U+2271|`/\ge`|`\nge`|The symbol is not rendering properly in Edge or Chrome (OK in Firefox).|
|Neither greater than nor equal to|≱|U+2271|`/\ge`|`\notge`|The symbol is not rendering properly in Edge or Chrome (OK in Firefox).|
|Neither greater than nor equal to|≱|U+2271|`/\ge`|`\ngeq`|The symbol is not rendering properly in Edge or Chrome (OK in Firefox).|
|Neither greater than nor equal to|≱|U+2271|`/\ge`|`\notgeq`|The symbol is not rendering properly in Edge or Chrome (OK in Firefox).|
|Logical not|¬|U+00AC|`\neg`|`\not`||
|Much greater than|≫|U+226B|`\gg`|`\muchgreater`||
|Much less than|≪|U+226A|`\ll`|`\muchless`||
|Not almost equal to|≉|U+2249|`/\approx`|`\notapprox`|The symbol is not rendering properly in Edge or Chrome (OK in Firefox).|
|Not congruent to|≢|U+2247|`/\cong`|`\notcong`||

## Integration
|Name|Symbol|Unicode Hex Value|Existing Entry(s)|Proposed New Alternative(s)|Notes|
|----|------|----|----|----------------|-----|
|Double integral|∬|U+222C |`\iint`|`\doubleint`|More intuitive than repeating the letter|
|Triple integral|∭|U+222D |`\iiint`|`\tripleint`|More intuitive than repeating the letter|
|Double prime|″|U+2033|`\pprime`|`\dprime`|||||
|Double prime|″|U+2033|`\pprime`|`\doubleprime`|||||
|Triple prime|‴|U+2034|`\ppprime`|`\tprime`|||||
|Triple prime|‴|U+2034|`\ppprime`|`\tripleprime`|||||
|Quadruple prime|⁗|U+2057|`\pppprime`|`\qprime`|||||
|Quadruple prime|⁗|U+2057|`\pppprime`|`\quadprime`|||||

## Set Theory
|Name|Symbol|Unicode Hex Value|Existing Entry(s)|Proposed New/Alternative(s)|Notes|
|----|------|----|----|----------------|-----|
|Union|∪|U+222A|`\cup`|`\union`||
|Union|⋃|U+22C3|`\bigcup`|`\Union`||
|Intersection|∩|U+2229 |`\cap`|`\intersection`||
|Intersection|⋂|U+22C2 |`\bigcap`|`\Intersection`|||Parallelogram|▱|U+25B1|`\underline`|`parallelogram`|
|Not a subset of|⊄|U+2284|`/\subset`|`\notsubset`||
|Not a superset of|⊅|U+2285|`/\superset`|`\notsuperset`||
|Neither a subset of nor equal to|⊈|U+2288|`/\subseteq`|`\notsubseteq`||
|Neither a superset of nor equal to|⊉|U+2289|`/\superseteq`|`\notsuperseteq`||
|Subset of with not equal to|⊊|U+228A|`/\subseteq`|`\subsetnoteq`||
|Superset of with not equal to|⊋|U+228B|`/\superseteq`|`\supersetnoteq`||
|Element of; belongs to|∈|U+2208|`\in`|`\belongs`||
|Element of; belongs to|∈|U+2208|`\in`|`\element`|Pairs with `\notelement`|
|Contains as member|∋|U+220B|`\ni`|`\contains`|Current code (`\ni`) is counterintuitive as it could be read as "not in". New code matches how the symbol is verbally expressed ("contains as a member").|
|Contains as member|∋|U+220B|`\ni`|`\owns`|Current code (`\ni`) is counterintuitive as it could be read as "not in". This alternative is how it is frequently expressed.|
|Power set|℘|U+2118|`\wp`|`\powerset`||
|Set complement|∁|U+2201|N/A|`\complement`||

## Number Theory
|Name|Symbol|Unicode Hex Value|Existing Entry(s)|Proposed New/Alternative(s)|Notes|
|----|------|----|----|----------------|-----|
|Divides; is divisible by|∣|U+2223|`\mid`|`\divide`|This alias directly describes the meaning of the symbol, making it more intuitive, especially for users who may not be familiar with the existing `\mid` code.|
|Does not divide; is not divisible by|∤|U+2224|None|`\notdivide`||

## Logic/Boolean Operations
|Name|Symbol|Unicode Hex Value|Existing Entry(s)|Proposed New/Alternative(s)|Notes|
|----|------|----|----|----------------|-----|
|Conjunction (AND), logical AND|∧|U+2227|`\vee`|`\and`||
|Conjunction (AND), logical AND|∧|U+2227|`\vee`|`\land`||
|Disjunction (OR), logical OR|∨|U+2228|`\wedge`|`\or`||
|Disjunction (OR), logical OR|∨|U+2228|`\wedge`|`\lor`||
|Not AND (NAND)|⊼|U+22BC|None|`\nand`||
|Not OR (NOR)|⊽|U+22BD|None|`\nor`||
|Exclusive OR (XOR)|⊕|U+2295|`\oplus`|`\xor`||
|Exclusive NOR (XNOR)|⊙|U+2299|`\odot`|`\xnor`||

## Logic Proofs and Reasoning
|Name|Symbol|Unicode Hex Value|Existing Entry(s)|Proposed New/Alternative(s)|Notes|
|----|------|----|----|----------------|-----|
|Proves|⊢|U+22A2|`\vdash`|`\proves`||
|Tautology (Always True)|⊤|U+22A4|`\top`|`\tautology`||
|Contradiction (Always False)|⊥|U+22A5|`\bot`|`\false`||
|Contradiction (Always False)|⊥|U+22A5|`\bot`|`\contradiction`||
|Implication (If...then)|→|U+2192|`\rightarrow`|`\implication`||
|Implication (If...then)|→|U+2192|`\rightarrow`|`\implies` ||
|Biconditional (If and only if)|↔|U+2194|`\leftrightarrow`|`\biconditional`||
|Implication, double arrow (If...then)|⇒|U+21D2|`\rightarrow`|`\Implication`||
|Implication, double arrow (If...then)|⇒|U+21D2|`\rightarrow`|`\Implies` ||
|Biconditional, double arrow (If and only if)|⇔|U+21D4|`\leftrightarrow`|`\Biconditional`||
|Forces|⊩|U+22A9|None|`\forces`||
|Entailment|⊨|U+22A8|`\models`|`\entailment`||
|Entailment|⊨|U+22A8|`\models`|`\true`||
|For all|∀|N/A|`\forall`|`\foreach`|Matches common programming terminology and verbal description|
|There exists|∃|N/A|`\exists`|`\forsome`|Matches common verbal description|


