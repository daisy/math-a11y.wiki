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


# Proposed New Math AutoCorrect Codes
## Currency and Basic Numbers
|Name | Symbol | Keystrokes to produce the symbol | Recommended autocorrect code(s) | Notes |
| -- | -- | -- | -- | -- |
|Cents sign| ¢ | a2 Alt + x | \cents |Commonly used to help young students understand money-related arithmetic.|

## Geometry and Measurement
|Name | Symbol | Keystrokes to produce the symbol | Recommended autocorrect code(s) | Notes |
| -- | -- | -- | -- | -- |
|Circle | ◯ | 25ef Alt + x | \circle | The circle symbol at the left is larger than the letter    O, but could possibly be confused with the letter O. Note that the command \odot    produces a circle symbol with a dot inside, &#x2299;, which is read as “circle dot operator.”|
|Line | $`\overleftrightarrow{AB}`$  | (AB)\tvec\<sp>\<sp><hr>Use the Accent category of the equation toolbar. | \line | Kudos to Brian for the tip on using the \tvec command! <br>Note that \overbar and \overline instead produce a segment symbol above the letters without arrows on each end, like &#x203E; .|
|Measured angle | &#x2221;  | 2221 Alt + x | \measangle<br>\measuredangle |  
|Right angle | ⦜ | 299c Alt + x | \rightangle <br>\90angle | This symbol does not seem to appear in any of the galleries of Word’s equation toolbar.|
|Triangle | △ | 25b3 Alt + x | \triangle | This is read as “white up-pointing triangle.”|
|Not parallel | &#x2226;  | 2226 Alt + x <hr>/\parallel| \notparallel |  

## Inequalities and Relations
|Name | Symbol | Keystrokes to produce the symbol | Recommended autocorrect code(s) | Notes |
| -- | -- | -- | -- | -- |
|Not less than | &#x226E;  | 226e Alt + x<hr>/< | \notless<br>\notlt| The symbol is not rendering properly in Edge or Chrome (OK in Firefox).|
|Not greater than | &#x226F;  | 226f Alt + x<hr>/> | \notgreater<br>\notgt| The symbol is not rendering properly in Edge or Chrome (OK in Firefox).|
|Neither less than nor equal to | &#x2270;  | 2270 Alt + x <hr>/\le| \notleq<br> \notle | The symbol is not rendering properly in Edge or Chrome (OK in Firefox).|
|Neither greater than nor equal to | &#x2271;  | 2271 Alt + x<hr>/\ge | \notgeq<br> \notge| The symbol is not rendering properly in Edge or Chrome (OK in Firefox).|
|Must greater than| &#x226B; | \gg | \muchgreater ||
|Must less than| &#x226A; | \ll | \muchless ||
|Not almost equal to | &#x2249;  | 2249 Alt + x<hr>/\approx | \notapprox | The symbol is not rendering properly in Edge or Chrome (OK in Firefox).|
|Not congruent to |  &#x2247; | 2247 Alt + x <hr>/\cong| \notcong |  

## Set Theory
|Name | Symbol | Keystrokes to produce the symbol | Recommended autocorrect code(s) | Notes |
| -- | -- | -- | -- | -- |
|Not a subset of | &#x2284;  | 2284 Alt + x <hr>/\subset| \notsubset |  
|Not a superset of | &#x2285;  | 2285 Alt + x<hr>/\superset | \notsuperset |  
|Neither a subset of nor equal to | &#x2288; | 2288 Alt + x <hr>/\subseteq | \notsubseteq |  
|Neither a superset of nor equal to | &#x2289;  | 2289 Alt + x <hr>/\superseteq| \notsuperseteq|  
|Subset of with not equal to | &#x228a; | 228a Alt + x <hr>/\subseteq | \subsetnoteq|  
|Superset of with not equal to | &#x228b;  | 228b Alt + x <hr>/\superseteq| \supersetnoteq|  

## Number Theory
|Name | Symbol | Keystrokes to produce the symbol | Recommended autocorrect code(s) | Notes |
| -- | -- | -- | -- | -- |
|Divides; is divisible by | &#x2223; | 2223 Alt + x<hr>/mid|\divide<br>\divides|This alias directly describes the meaning of the symbol, making it more intuitive, especially for users who may not be familiar with the existing \mid code. It avoids conflicts with existing codes (like \div for division).|
|Does not divide; is not divisible by | &#x2224;  | 2224 Alt + x | \notdivide<br>/\divide<br>/\divides | | 

## Logic Operations
|Name | Symbol | Keystrokes to produce the symbol | Recommended autocorrect code(s) | Notes |
| -- | -- | -- | -- | -- |
|Conjunction (AND), logical AND | &#x2227; | \vee  |\and<br>\land||
|Disjunction (OR), logical OR | &#x2228; | \wedge |\or<br>\lor||
|Not AND (NAND)| &#x22bc; | 22bc Alt + x | \nand | |
|Not OR (NOR)| &#x22bd; | 22bd Alt + x | \nor ||
|Exclusive OR (XOR) | &#x2295; | \oplus | \xor ||
|Exclusive NOR (XNOR)| &#x2299; | \odot | \xnor ||

## Logic Proofs and Reasoning
|Name | Symbol | Keystrokes to produce the symbol | Recommended autocorrect code(s) | Notes |
| -- | -- | -- | -- | -- |
|Proves| &#x22a2; | \vdash | \proves ||
|Tautology (Always True)| &#x22a4; | \top | \tautology ||
|Contradiction (Always False| &#x22a5; | \bot |\false<br>\contradiction ||
|Implication (If...then)| &#x2192; | \rightarrow | \implication ||
|Biconditional (If and only if)| &#x2194; | \leftrightarrow | \biconditional ||
|Forces| &#x22a9; | 22a9 Alt + x | \forces ||
|Entailment| &#x22a8; | \models | \entailment <br>\true||

