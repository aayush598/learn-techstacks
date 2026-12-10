# 2. KMP Automaton + DP

## Idea
DP where transition is "append char, what is new pattern prefix match length?"
Use KMP prefix function / automaton.

## Questions
- Count strings of length n not containing pattern
- LC 1397 Find All Good Strings (digit DP + KMP)
- Password/string construction with forbidden substring

## Edge cases
- pattern overlap
- mod
- alphabet size
