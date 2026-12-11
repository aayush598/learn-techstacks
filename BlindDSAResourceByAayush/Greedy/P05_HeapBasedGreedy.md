# P05 — Heap-Based Greedy (Easy)

## Pattern
Use a heap (priority queue) when you repeatedly need the smallest or largest item.

- Min-heap: gives smallest first.
- Max-heap in Python: push negative values.

---

## 1) Minimum Cost to Connect Ropes

### Question
You are given rope lengths.
You can connect only two ropes at a time.
Cost of connecting two ropes = sum of their lengths.
After connecting, the new rope is put back.
Find minimum total cost to connect all ropes into one.

### Easy explanation
Always connect the two smallest ropes first.
Big ropes become more expensive if carried forward many times.

### Input
`[4,3,2,6]`

### Output
`29`

```python
import heapq


def minimum_cost_to_connect_ropes(ropes):
    if len(ropes) <= 1:
        return 0

    min_heap = ropes[:]
    heapq.heapify(min_heap)

    total_cost = 0

    while len(min_heap) > 1:
        first = heapq.heappop(min_heap)
        second = heapq.heappop(min_heap)

        cost = first + second
        total_cost += cost

        heapq.heappush(min_heap, cost)

    return total_cost


# Example
print(minimum_cost_to_connect_ropes([4, 3, 2, 6]))  # 29
```

---

## 2) Task Scheduler

### Question
Tasks are represented by letters like `A`, `B`.
Same task needs cooldown `n` between two same executions.
Each task takes 1 unit time. Idle is allowed.
Find minimum total intervals.

### Easy explanation
The most frequent task controls the schedule.
Place the most frequent task first with gaps, then fill gaps with others.

### Input
`tasks=['A','A','A','B','B','B'], n=2`

### Output
`8` (`A B idle A B idle A B`)

```python
from collections import Counter


def least_interval(tasks, n):
    frequency = Counter(tasks)
    max_frequency = max(frequency.values())

    # how many tasks have this max frequency
    max_count = 0
    for task in frequency:
        if frequency[task] == max_frequency:
            max_count += 1

    # frame made by most frequent task
    frame_size = (max_frequency - 1) * (n + 1) + max_count

    return max(len(tasks), frame_size)


# Example
print(least_interval(['A', 'A', 'A', 'B', 'B', 'B'], 2))  # 8
```

---

## 3) Reorganize String

### Question
Rearrange characters so no two same characters are adjacent.
Return any valid string, or `""` if impossible.

### Easy explanation
Always place the character with highest remaining count.
After placing it, wait one step before using it again.

### Input
`"aab"`

### Output
`"aba"` (or another valid answer)

```python
import heapq
from collections import Counter


def reorganize_string(s):
    max_heap = []
    for char, count in Counter(s).items():
        heapq.heappush(max_heap, (-count, char))  # negative for max-heap

    result = []
    previous_count = 0
    previous_char = ''

    while max_heap:
        count_negative, char = heapq.heappop(max_heap)
        result.append(char)

        # put previous char back after one step
        if previous_count < 0:
            heapq.heappush(max_heap, (previous_count, previous_char))

        # current char is now used once
        previous_count = count_negative + 1
        previous_char = char

    answer = ''.join(result)
    if len(answer) == len(s):
        return answer
    return ''


# Example
print(reorganize_string('aab'))  # aba
```

---

## 4) Kth Largest Element

### Question
Find the kth largest number in array.

### Easy explanation
Keep a min-heap of size `k`.
The smallest in this heap is the kth largest overall.

### Input
`nums=[3,2,1,5,6,4], k=2`

### Output
`5`

```python
import heapq


def kth_largest(nums, k):
    min_heap = nums[:k]
    heapq.heapify(min_heap)

    for number in nums[k:]:
        if number > min_heap[0]:
            heapq.heapreplace(min_heap, number)

    return min_heap[0]


# Example
print(kth_largest([3, 2, 1, 5, 6, 4], 2))  # 5
```

---

## 5) Course Schedule III

### Question
Each course is `[duration, lastDay]`.
You can take courses in some order.
Return maximum number of courses you can finish.

### Easy explanation
Take courses by earlier deadline.
If total time becomes too much, remove the course that took longest duration.

### Input
`[[100,200],[200,1300],[1000,1250],[2000,3200]]`

### Output
`3`

```python
import heapq


def schedule_course(courses):
    # sort by deadline
    courses.sort(key=lambda course: course[1])

    max_heap_durations = []  # store negative durations
    total_time = 0

    for duration, last_day in courses:
        total_time += duration
        heapq.heappush(max_heap_durations, -duration)

        # if deadline exceeded, remove longest course
        if total_time > last_day:
            longest_duration = -heapq.heappop(max_heap_durations)
            total_time -= longest_duration

    return len(max_heap_durations)


# Example
print(schedule_course([[100, 200], [200, 1300], [1000, 1250], [2000, 3200]]))  # 3
```

---

## 6) IPO (Maximize Capital)

### Question
You can do at most `k` projects.
You start with capital `w`.
Each project needs `capital[i]` and gives `profit[i]`.
Choose projects to maximize final capital.

### Easy explanation
Among projects you can afford now, pick the one with highest profit.
After profit is added, more projects may become affordable.

### Input
`k=2, w=0, profits=[1,2,3], capital=[0,1,1]`

### Output
`4`

```python
import heapq


def find_maximized_capital(k, w, profits, capital):
    projects = sorted(zip(capital, profits))  # (needed_capital, profit)

    available_profits = []  # max-heap using negative values
    i = 0

    for _ in range(k):
        # add all projects we can afford now
        while i < len(projects) and projects[i][0] <= w:
            needed_capital, profit = projects[i]
            heapq.heappush(available_profits, -profit)
            i += 1

        if not available_profits:
            break

        # do most profitable available project
        best_profit = -heapq.heappop(available_profits)
        w += best_profit

    return w


# Example
print(find_maximized_capital(2, 0, [1, 2, 3], [0, 1, 1]))  # 4
```
