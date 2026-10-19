- [[Home]]

## What is a regular expression?
- Symbolic notation used to represent patterns in text
- The pattern is a general description for a set of strings
- Example: *.txt
- Some common rules, but syntax can differ by programming language

## Metacharactors
### Anchors
Symbol | Meaning | Example
| - | - | - |
^ | Beginning of a line or string | ^Error
& | End of a line or string  | failed$

### Bracket Expressions and Character Classes
Symbol | Matches | Example | Sample Match
| - | - | - | - |
. | Any single character except a newline in common regex tools | .ry | Carry, nary, Mary, berry, bryn
[abc] | Any one character from the set | [aeiou] | Babe, egg, nice, go, on, up, pun
[^abc] | Any one character not in the set | [^0-9] | Any non-digit character
[A-Z] | A character in the range from A to Z | [a-z] [0-9] | a, b, c, d, 1, 2, 3

### Quantifiers
| Symbol | Meaning | Example | Matches | 
| - | - | - | - |
`.` | Any single character in common regex tools | c.t | cat, cot
`*` | Zero or more times | ab*C | ac, abbc, abbbbbbbbc
`+` | One or more | [0-9]+ | 8, 45, 6790, 0011010
`?` | Zero or more preceding item | colou?r | color, colour
`{n}` | exactly n times | [0-9]{3} | 563, 222, 091
`{n,}` | At least n times | A{2,} | AA, AAAA, AAAAAAA
`{m,n}` | Between m and n (inclusive) times | [0-9]{2,4} | 12, 123, 1234
