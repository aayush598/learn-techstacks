# 85. Text Justification

**Difficulty:** Hard | **Pattern:** Greedy Line Packing + Space Distribution | **One-line idea:** Pack as many words as fit in each line, then distribute spaces evenly; left-justify the last line.

## 1. Problem (simple words)

You are given a list of words and a number `maxWidth`.
Arrange words into lines so that each line has exactly `maxWidth` characters and is fully justified (left and right edges aligned).

Rules:
- Greedy: put as many words as possible in each line.
- Distribute extra spaces evenly between words. If spaces do not divide evenly, left gaps get one more space.
- Last line should be left-justified, with single spaces between words and spaces at the end.
- A line with only one word should be left-justified.

Input: `words`, `maxWidth`. Output: list of justified lines.

## 2. Sample Input / Output

Example 1
```
Input:  words = ["This","is","an","example","of","text","justification."], maxWidth = 16
Output: [
  "This    is    an",
  "example  of text",
  "justification.  "
]
Explanation: First two lines are fully justified. Last line is left-justified.
```

Example 2
```
Input:  words = ["What","must","be","acknowledgment","shall","be"], maxWidth = 16
Output: [
  "What   must   be",
  "acknowledgment  ",
  "shall be        "
]
Explanation: Single-word middle line and last line are left-justified.
```

## 3. Brute Force Idea

Try all possible line breaks and choose one that looks justified. This is like word wrap optimization and can explode combinatorially.

But the problem already gives greedy rule: pack maximum words per line. So we do not need to try all breaks; only spacing is needed.

## 4. Optimal Approach (step by step)

Pattern: **Greedy packing + space distribution**.

Intuition:
- First decide which words go in current line.
- Then format that line according to whether it is last line / single word / normal full line.

Steps:
1. Walk through words with index `i`.
2. Find `j` such that words `i..j-1` fit in `maxWidth` with at least one space between them.
3. Compute `line_len` = sum of word lengths.
4. If last line or only one word: join with single spaces, pad right with spaces.
5. Else distribute `total_spaces = maxWidth - line_len` across `gaps = j-i-1`.
   - `space_each = total_spaces // gaps`
   - `extra = total_spaces % gaps` (first `extra` gaps get +1)
6. Build line and append. Set `i = j`.

Dry run Example 1, line 1: words `This,is,an`, chars 8, width 16, spaces 8, gaps 2 -> 4 and 4.

Pseudo-code:
```text
i=0
while i<n:
    take max words fitting
    if last or one word: left justify
    else: distribute spaces evenly
```

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    vector<string> fullJustify(const vector<string>& words, int maxWidth) {
        vector<string> res;
        int i = 0, n = (int)words.size();

        while (i < n) {
            int lineLen = (int)words[i].size();
            int j = i + 1;
            while (j < n && lineLen + 1 + (int)words[j].size() <= maxWidth) {
                lineLen += 1 + (int)words[j].size();
                ++j;
            }

            int gaps = j - i - 1;
            bool isLastLine = (j == n);
            string line;

            if (isLastLine || gaps == 0) {
                for (int k = i; k < j; ++k) {
                    if (k > i) line += ' ';
                    line += words[k];
                }
                line += string(maxWidth - (int)line.size(), ' ');
            } else {
                int totalChars = 0;
                for (int k = i; k < j; ++k) totalChars += (int)words[k].size();
                int totalSpaces = maxWidth - totalChars;
                int spaceEach = totalSpaces / gaps;
                int extra = totalSpaces % gaps;

                for (int k = i; k < j; ++k) {
                    line += words[k];
                    if (k < j - 1) {
                        int spaces = spaceEach + (k - i < extra ? 1 : 0);
                        line += string(spaces, ' ');
                    }
                }
            }

            res.push_back(line);
            i = j;
        }

        return res;
    }
};

int main() {
    Solution sol;
    vector<string> words1 = {"This", "is", "an", "example", "of", "text", "justification."};
    vector<string> words2 = {"What", "must", "be", "acknowledgment", "shall", "be"};

    for (const string& line : sol.fullJustify(words1, 16)) {
        cout << '"' << line << "\"\n";
    }
    cout << "---\n";
    for (const string& line : sol.fullJustify(words2, 16)) {
        cout << '"' << line << "\"\n";
    }
    return 0;
}
```

## 6. Complexity

| Measure | Value | Reason |
|---------|-------|--------|
| Time | O(total characters) | Each word is placed into output once. |
| Space | O(total characters) | Output lines storage; formatting uses small extra space. |

## 7. Edge Cases & Common Mistakes

- Last line must be left-justified, not fully justified.
- Single-word line: pad spaces on right.
- Extra spaces must go to left gaps first.
- Off-by-one in fitting words: remember at least one space between words.
- Do not add trailing space before right padding logic; build exact width.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Text Justification II (min badness)** - optimize raggedness/cost - DP word wrap.
- **Word Wrap (greedy line length)** - simple line break - greedy by width.
- **Split message based on limit** - split with suffix like "1/3" - greedy + length calculation.
- **Arrange words in rows and columns** - formatting - string padding.
- **Sentence Screen Fitting** - how many times sentence fits screen - DP/greedy with cycle.
- **Reverse problem: parse justified text** - recover words - split by whitespace.
- **Center justify title** - different alignment - compute left/right padding.
- **Right justify text** - align right edge - pad left.
- **Justify with variable-width font** - width not char count - use pixel widths instead of len.

## 9. Quick Revision Notes

- Pack maximum words per line first.
- Normal line: distribute spaces evenly, left gaps get extra.
- Last line or one word: left-justified.
- Always produce exact `maxWidth` characters.

## 10. Interview Tips

- Clearly separate "which words fit" from "how to format line".
- Mention the three formatting cases: normal, last, single-word.
- Test with a single long word and last line behavior.
- Time budget: 5 min logic, 10 min careful implementation, 3 min tests.
