# P06 — Two Pointers + Greedy (Easy)

## Pattern
Use two pointers when array is sorted or when you can move left/right to improve answer.

---

## 1) Pair with Target Sum (Sorted Array)

### Question
Given a sorted array, find two numbers whose sum is `target`.

### Easy explanation
- if sum is too small, move left pointer right (increase sum)
- if sum is too big, move right pointer left (decrease sum)

### Input
`nums=[1,2,3,4,6], target=6`

### Output
`(2,4)`

```python
def pair_with_target_sum(nums, target):
    left = 0
    right = len(nums) - 1

    while left < right:
        current_sum = nums[left] + nums[right]

        if current_sum == target:
            return (nums[left], nums[right])
        elif current_sum < target:
            left += 1
        else:
            right -= 1

    return None


# Example
print(pair_with_target_sum([1, 2, 3, 4, 6], 6))  # (2, 4)
```

---

## 2) Container With Most Water

### Question
Heights array represents vertical lines.
Pick two lines that hold most water.

### Easy explanation
Area = `min(height[left], height[right]) * width`.
Move the smaller height pointer, because width will shrink anyway.

### Input
`[1,8,6,2,5,4,8,3,7]`

### Output
`49`

```python
def max_area(heights):
    left = 0
    right = len(heights) - 1
    best_area = 0

    while left < right:
        width = right - left
        height = min(heights[left], heights[right])
        area = width * height
        best_area = max(best_area, area)

        # move smaller wall
        if heights[left] < heights[right]:
            left += 1
        else:
            right -= 1

    return best_area


# Example
print(max_area([1, 8, 6, 2, 5, 4, 8, 3, 7]))  # 49
```

---

## 3) Squares of a Sorted Array

### Question
Array is sorted but may contain negatives.
Return squares in sorted order.

### Easy explanation
Biggest square will be at left end or right end (because of negative numbers).

### Input
`[-4,-1,0,3,10]`

### Output
`[0,1,9,16,100]`

```python
def sorted_squares(nums):
    n = len(nums)
    result = [0] * n

    left = 0
    right = n - 1
    position = n - 1  # fill from largest to smallest

    while left <= right:
        left_square = nums[left] * nums[left]
        right_square = nums[right] * nums[right]

        if left_square > right_square:
            result[position] = left_square
            left += 1
        else:
            result[position] = right_square
            right -= 1

        position -= 1

    return result


# Example
print(sorted_squares([-4, -1, 0, 3, 10]))  # [0, 1, 9, 16, 100]
```

---

## 4) Valid Palindrome

### Question
Check if string is palindrome, ignoring non-alphanumeric chars and case.

### Input
`"A man, a plan, a canal: Panama"`

### Output
`True`

```python
def is_palindrome(s):
    left = 0
    right = len(s) - 1

    while left < right:
        while left < right and not s[left].isalnum():
            left += 1
        while left < right and not s[right].isalnum():
            right -= 1

        if s[left].lower() != s[right].lower():
            return False

        left += 1
        right -= 1

    return True


# Example
print(is_palindrome("A man, a plan, a canal: Panama"))  # True
```

---

## 5) Remove Duplicates from Sorted Array

### Question
Remove duplicates in-place from sorted array.
Return number of unique elements.

### Easy explanation
Use one pointer to write next unique value.

### Input
`[0,0,1,1,1,2,2,3,3,4]`

### Output
`5`, array starts as `[0,1,2,3,4,...]`

```python
def remove_duplicates(nums):
    if not nums:
        return 0

    write_index = 1  # place for next unique value

    for i in range(1, len(nums)):
        if nums[i] != nums[i - 1]:
            nums[write_index] = nums[i]
            write_index += 1

    return write_index


# Example
nums = [0, 0, 1, 1, 1, 2, 2, 3, 3, 4]
k = remove_duplicates(nums)
print(k, nums[:k])  # 5 [0, 1, 2, 3, 4]
```

---

## 6) Minimize Maximum Pair Sum

### Question
Pair up array elements into `n/2` pairs.
Minimize the maximum pair sum.

### Easy explanation
Pair smallest with largest to balance sums.

### Input
`[3,5,2,3]`

### Output
`7` (pairs `(2,5)` and `(3,3)`)

```python
def min_pair_sum(nums):
    nums.sort()

    left = 0
    right = len(nums) - 1
    answer = 0

    while left < right:
        pair_sum = nums[left] + nums[right]
        answer = max(answer, pair_sum)
        left += 1
        right -= 1

    return answer


# Example
print(min_pair_sum([3, 5, 2, 3]))  # 7
```
