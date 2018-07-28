Many say the Romans had no concept of negative numbers, or numbers larger than 3,999 they definitely had sophisticated financial systems, and clearly understood the concept of debits and credits, and debt owed. [(See this wikipedia page for more information on it's history.)](https://en.wikipedia.org/wiki/Roman_finance). To this end, I created a robust integer type to give this old world system the attention and credit it deserves today. 

This all came from an idea I had: What would a modern Roman Numeral system have to look like?

Roman Numbers, at a minimum, ***contain*** the natural counting numbers from 1 to 3,999.

| Roman      | Decimal      | Comments                         |
|:----------:| ------------:| -------------------------------- |
|     I      |            1 | One                              |
|     V      |            5 | Five                             |
|     X      |           10 | Ten                              |
|     L      |           50 | Fifty                            |
|     C      |          100 | One Hundred                      |
|     D      |          500 | Five Hundred                     |
|     M      |        1,000 | One Thousand                     |
| MMMCMXLIX  |        3,999 | Largest Traditional Roman number |

The processing rules are as follows:

| No  | Rule                                                                                                                           |
|:---:| ------------------------------------------------------------------------------------------------------------------------------ |
| I   | Roman numbers are read from left to right, highest order to lowest and summed together.                                          |
| II   | Repeated numbers which can be represented by a larger digit are reduced to the higher digit. V L D, or 5, 50, and 500 are never repeated because a Ten's digit exists VV would be X, LL would be C, and DD would be M. |
| III   | A Tens digit may only be repeated 3 times.                                                                                     |
| IV   | Add like numerals until you reach a different number.                                                                          |
| V   | Negation: If a lesser number is in front of a larger number, subtract the lesser number from the next number.                            |
| VI   | Negation: Only one lesser number can be written before a larger number.                                                                  |

From here on out things get a little fuzzy and subject to interpretation. The Ancient romans weren't really known as math scholars. There are multiple systems out there for supporting the "Big" numbers. I think we've struck a solid compromise which should satisfy most of the people out there. If you are a purist and don't want to take part in any of the Tom foolery that's about to unfold, hop on down to the Reference section. RInt() follows the VI golden rules above out of the box. Just don't ever enter a number less than I or greater than MMMCMXLIX, and go on living your happy life. No worries, you won't sail off the edge of the planet.

### Zero

If we're going to support negative numbers we have to deal with Zero so we can cross over into the nether region. During my intensive II hour study of Ancient Rome, while they may not of had a number for Zero, they had a concept of nothing, or "Nulla." While tempted to use nil, we chose to use the word Nulla instead for compatibility. No need to bring unwrapping into every calculation we're going to do. When importing numbers RInt also supports N for zero, however it's displayed as Nulla. I found one vague reference to it, and it was easy enough to include.

**Extended rule VII: Nulla equals Zero. Does N make more sense?**

### Negative Numbers:

In the practical sense, negative numbers represent the opposite of what ever the number represents. They had the sense of debits and credits in financial systems and being short. To denote negative numbers as in debitum, credit or Debt Owed, we've decided to follow modern day Accounting Practices and denote them with "cr" as a default. Because I haven't found any references to this being a common practice, I've added a static default to the struct. If you ever run across historical evidence of a specific symbol being used, ***PLEASE*** let me know.

**Extended rule VIII: Negative numbers must be denoted with a sign of some sort, the default is "cr".**

### Big Numbers

There are several competing methods to denote a big number.

Option 1: just put as many Ms as you need. MMMMMMMMMM would be 10,000. You can quickly see the problem. MMMMMMMMMM MMMMMMMMMM MMMMMMMMMM MMMMMMMMMM MMMMMMMMMM MMMMMMMMMM MMMMMMMMMM MMMMMMMMMM MMMMMMMMMM MMMMMMMMMM is only 100,000.

Option 2: use the C and latin character Ɔ characters instead of lines. While this was used for a while, My problem with this is who wants to go pull up your emoji map out every time to add Ɔ? Some systems used the symbols to mean multiply by 100 or 1,000.

Option 4: Using an over-score or a line above the number to represent that the digit is to be multiplied by 1,000  an M̄ with one line on top would be 1 million, 2 lines, 1 billion. The problem with this is trying to represent text like this in a string can be difficult. We'd need to be able to draw 6 lines to get to 1 quintillion.

Option 4: Use parens or brackets to denote over-scores. They're readily available on your keyboard. (M) is one million ((((((M)))))) 1,000,0000,0000,0000,0000,0000, one quintillion.

Okay great, now we've got a way to represent Big numbers. However, should (I) be allowed? Because M exists and it's part of the base Roman numerals, I say no. Like the base rule # 2 about the "5s" (I) would be equal to M and should not be allowed to avoid confusion. That said, it was a widely adopted method. To that end, we support it on import, however, it's modified to M.

| Roman |   Decimal | Comments       |
|:-----:| ---------:| -------------- |
|  (I)  |     1,000 | on import only |
|  (V)  |     5,000 |                |
|  (X)  |    10,000 |                |
|  (L)  |    50,000 |                |
|  (C)  |   100,000 |                |
|  (D)  |   500,000 |                |
|  (M)  | 1,000,000 | one million    |

In keeping with over-score tradition we consolidate like magnitudes, for example:((M)MMCM)ILII 1,002,900,042.

**Extended rule IX: Numerals inside parens are multiplied by 1,000 for each paren.**

**Extended rule X: (I), (II), (III) shouldn't really be used because M, MM, and MMM exist. 

Please let me know if you have any questions or comments! 

