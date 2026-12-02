# 85. Text Justification

**Difficulty:** Hard | **Pattern:** Greedy Line Packing + Space Distribution | **One-line idea:** Put as many words as fit in a line, then spread spaces so the line width is exact.

## 1. Problem (simple words)

We are given a list of words and a fixed line width `maxWidth`. We need to place words into lines so each line has exactly `maxWidth` characters.

**Real-life example:** Think of formatting a newspaper column. Words are placed neatly so the left and right edges look straight, except the last line.

**What we need to return:** A list of lines, each line being a string of exact length `maxWidth`.

**Input/constraints in plain words:**
- `words` is a list of words.
- `maxWidth` is the required width of every line.
- Put as many words as possible in each line.
- Spaces should be spread evenly. If not equal, left gaps get one extra space.
- Last line and any line with only one word should be left-aligned (spaces at the end).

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

You could try all possible ways to break words into lines and choose the nicest one. But the problem already tells us the rule: greedily pack maximum words in each line. So the real work is only formatting spaces correctly. The greedy packing is simple and efficient.

## 4. Optimal Approach (step by step)

### The simple idea
First, decide which words fit in the current line. Second, decide how to place spaces. Normal lines get spaces spread between words. Last line or single-word line gets spaces at the end.

### Real-life analogy
Imagine placing books on a shelf of fixed length. You put as many books as fit. Then you adjust gaps between books so they fill the shelf exactly. The last shelf can just be left-packed.

### Step-by-step procedure
1. **Start at word index `i`.** This is the first word of current line.
2. **Find how many words fit.** Add next word while `line length + 1 space + next word length <= maxWidth`.
3. **Count gaps and spaces.** Gaps are `number of words in line - 1`. Total spaces = `maxWidth - total characters of words`.
4. **If last line or one word:** join words with single spaces and pad spaces at the right end.
5. **If normal line:** `spaceEach = totalSpaces / gaps`, `extra = totalSpaces % gaps`. First `extra` gaps get `spaceEach + 1`, others get `spaceEach`.
6. **Save line and move `i`** to next unused word.

### Small example: see data change

Example 1, first line: words `["This","is","an"]`, `maxWidth = 16`

| Step | Current info | Value | What happened |
|------|--------------|-------|---------------|
| 1 | Words in line | "This","is","an" | 3 words fit, 4th makes it too long |
| 2 | Characters total | 4+2+2 = 8 | Only letters count |
| 3 | Total spaces | 16 - 8 = 8 | Spaces must fill remaining width |
| 4 | Gaps | 2 | Between This-is and is-an |
| 5 | Space distribution | 8/2=4, extra=0 | Each gap gets 4 spaces |
| 6 | Final line | `"This    is    an"` | Exact width 16 |

### Pseudo-code

```text
i = 0
while i < number of words:
    j = i + 1
    lineLen = length(words[i])
    while j < n and lineLen + 1 + length(words[j]) <= maxWidth:
        lineLen += 1 + length(words[j])
        j++

    gaps = j - i - 1
    if last line or gaps == 0:
        line = join words with single space
        pad right side with spaces until maxWidth
    else:
        totalSpaces = maxWidth - sum of word lengths
        spaceEach = totalSpaces / gaps
        extra = totalSpaces % gaps
        build line by adding extra space to first 'extra' gaps

    add line to answer
    i = j
```

### Why this is easy to remember

- **Pack first, format second.** Two clear phases.
- **Three cases:** normal line, last line, single-word line.
- **Left gaps get extra spaces.** Fair and simple rule.
- **Exact width always.** Every line ends at `maxWidth`.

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

| Measure | Value | Plain-language reason |
|---------|-------|-----------------------|
| Time | O(total characters) | Each word is processed and placed into output once. |
| Space | O(total characters) | The answer stores all formatted lines. Extra working space is small. |

## 7. Edge Cases & Common Mistakes

- **Last line rule:** last line must be left-aligned, not fully justified.
- **Single word line:** put word at left, fill remaining with spaces.
- **Extra space distribution:** first gaps get one more space, not last gaps.
- **Fitting words:** remember at least one space between words when checking fit.
- **Wrong width:** final line must be exactly `maxWidth`.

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

- Greedily pack maximum words per line.
- Normal line: spread spaces evenly, left gaps get extra.
- Last/single-word line: left-align and pad right.
- Check final width is exactly `maxWidth`.

## 10. Interview Tips

- Separate the problem into two parts: packing and formatting.
- Mention the three formatting cases clearly.
- Test edge cases: last line, single long word, exact fit.
- Be careful with integer division for spaces.
