# P07 — Array / Sequence Greedy (Easy)

---

## 1) Maximum Subarray (Kadane)

### Question
Find the contiguous subarray with maximum sum.

### Easy explanation
At each index decide:
- start new subarray here
- or extend previous subarray

### Input
`[-2,1,-3,4,-1,2,1,-5,4]`

### Output
`6` (`[4,-1,2,1]`)

```python
def max_subarray_sum(nums):
    current_sum = nums[0]
    best_sum = nums[0]

    for number in nums[1:]:
        start_new = number
        extend_old = current_sum + number
        current_sum = max(start_new, extend_old)

        best_sum = max(best_sum, current_sum)

    return best_sum


# Example
print(max_subarray_sum([-2, 1, -3, 4, -1, 2, 1, -5, 4]))  # 6
```

---

## 2) Partition Labels

### Question
Split string into as many parts as possible so each letter appears in only one part.

### Easy explanation
For each char, know its last index.
Keep extending current part until we reach the farthest last index seen.

### Input
`"ababcbacadefegdehijhklij"`

### Output
`[9,7,8]`

```python
def partition_labels(s):
    last_index = {}
    for i, ch in enumerate(s):
        last_index[ch] = i

    result = []
    part_start = 0
    part_end = 0

    for i, ch in enumerate(s):
        part_end = max(part_end, last_index[ch])

        if i == part_end:
            result.append(part_end - part_start + 1)
            part_start = i + 1

    return result


# Example
print(partition_labels("ababcbacadefegdehijhklij"))  # [9, 7, 8]
```

---

## 3) Non-decreasing Array

### Question
Can you make array non-decreasing by changing at most one element?

### Easy explanation
When `nums[i] < nums[i-1]`, fix one of them.
Prefer changing `nums[i-1]` when possible, else change `nums[i]`.

### Input
`[4,2,3]`

### Output
`True`

```python
def check_possibility(nums):
    changed = False

    for i in range(1, len(nums)):
        if nums[i] < nums[i - 1]:
            if changed:
                return False

            changed = True

            # if nums[i] is too small, raise nums[i]
            if i >= 2 and nums[i] < nums[i - 2]:
                nums[i] = nums[i - 1]
            # else lowering nums[i-1] is fine

    return True


# Example
print(check_possibility([4, 2, 3]))  # True
```

---

## 4) Wiggle Subsequence

### Question
Find length of longest subsequence where differences alternate positive/negative.

### Input
`[1,7,4,9,2,5]`

### Output
`6`

```python
def wiggle_max_length(nums):
    if len(nums) < 2:
        return len(nums)

    up = 1
    down = 1

    for i in range(1, len(nums)):
        if nums[i] > nums[i - 1]:
            up = down + 1
        elif nums[i] < nums[i - 1]:
            down = up + 1

    return max(up, down)


# Example
print(wiggle_max_length([1, 7, 4, 9, 2, 5]))  # 6
```

---

## 5) Minimum Moves to Equal Array Elements II

### Question
In one move, increment or decrement one element by 1.
Find minimum moves to make all elements equal.

### Easy explanation
Best meeting point is median.

### Input
`[1,2,3]`

### Output
`2`

```python
def min_moves_to_equal(nums):
    nums.sort()
    median = nums[len(nums) // 2]

    moves = 0
    for number in nums:
        moves += abs(number - median)

    return moves


# Example
print(min_moves_to_equal([1, 2, 3]))  # 2
```

---

## 6) Max Chunks To Make Sorted

### Question
Split array into maximum chunks so that sorting each chunk and concatenating gives sorted array.

### Easy explanation
If maximum value seen so far equals current index, we can cut a chunk.

### Input
`[1,0,2,3,4]`

### Output
`4`

```python
def max_chunks_to_sorted(arr):
    chunks = 0
    max_seen = 0

    for i, value in enumerate(arr):
        max_seen = max(max_seen, value)
        if max_seen == i:
            chunks += 1

    return chunks


# Example
print(max_chunks_to_sorted([1, 0, 2, 3, 4]))  # 4
```
