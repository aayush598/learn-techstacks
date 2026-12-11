# P04 — Interval / Scheduling Greedy (Easy)

## Pattern
Sort intervals by start or end, then handle overlaps greedily.

---

## 1) Merge Intervals

### Question
Given intervals, merge all overlapping intervals.

### Easy explanation
After sorting by start time, overlapping intervals will be next to each other.
If current starts before previous ends, merge them.

### Input
`[[1,3],[2,6],[8,10],[15,18]]`

### Output
`[[1,6],[8,10],[15,18]]`

```python
def merge_intervals(intervals):
    intervals.sort(key=lambda x: x[0])
    merged = [intervals[0][:]]

    for start, end in intervals[1:]:
        last_start, last_end = merged[-1]

        if start <= last_end:
            # overlap: extend end
            merged[-1][1] = max(last_end, end)
        else:
            merged.append([start, end])

    return merged


# Example
print(merge_intervals([[1, 3], [2, 6], [8, 10], [15, 18]]))
```

---

## 2) Insert Interval

### Question
Insert a new interval into sorted non-overlapping intervals and merge if needed.

### Input
`intervals=[[1,3],[6,9]], new=[2,5]`

### Output
`[[1,5],[6,9]]`

```python
def insert_interval(intervals, new_interval):
    result = []
    i = 0
    n = len(intervals)
    start, end = new_interval

    # intervals completely before new interval
    while i < n and intervals[i][1] < start:
        result.append(intervals[i])
        i += 1

    # merge overlapping intervals with new interval
    while i < n and intervals[i][0] <= end:
        start = min(start, intervals[i][0])
        end = max(end, intervals[i][1])
        i += 1

    result.append([start, end])

    # remaining intervals
    while i < n:
        result.append(intervals[i])
        i += 1

    return result


# Example
print(insert_interval([[1, 3], [6, 9]], [2, 5]))
```

---

## 3) Minimum Meeting Rooms

### Question
Given meeting intervals, find minimum rooms needed so no meetings overlap in same room.

### Easy explanation
Sort by start.
Use a min-heap of meeting end times.
If earliest ending room is free, reuse it; else open a new room.

### Input
`[[0,30],[5,10],[15,20]]`

### Output
`2`

```python
import heapq


def min_meeting_rooms(intervals):
    intervals.sort(key=lambda x: x[0])

    # heap stores end times of rooms currently in use
    end_times_heap = []

    for start, end in intervals:
        if end_times_heap and end_times_heap[0] <= start:
            # reuse room
            heapq.heapreplace(end_times_heap, end)
        else:
            # need new room
            heapq.heappush(end_times_heap, end)

    return len(end_times_heap)


# Example
print(min_meeting_rooms([[0, 30], [5, 10], [15, 20]]))  # 2
```

---

## 4) Non-overlapping Intervals

### Question
Remove minimum intervals so the rest do not overlap.

### Easy explanation
Keep intervals that end earlier (same as activity selection).

### Input
`[[1,2],[2,3],[3,4],[1,3]]`

### Output
`1`

```python
def erase_overlap_intervals(intervals):
    intervals.sort(key=lambda x: x[1])

    kept_count = 0
    current_end = -10**18

    for start, end in intervals:
        if start >= current_end:
            kept_count += 1
            current_end = end

    return len(intervals) - kept_count


# Example
print(erase_overlap_intervals([[1, 2], [2, 3], [3, 4], [1, 3]]))  # 1
```

---

## 5) Video Stitching (Cover range)

### Question
Clips are intervals `[start,end]`.
Find minimum clips to cover `[0, time]`.

### Easy explanation
From current covered end, pick the clip that starts before/at end and goes farthest.

### Input
`clips=[[0,2],[4,6],[8,10],[1,9],[1,5],[2,6]], time=10`

### Output
`3`

```python
def video_stitching(clips, time):
    clips.sort()

    clips_used = 0
    covered_end = 0
    farthest = 0
    i = 0
    n = len(clips)

    while covered_end < time:
        # extend as far as possible using clips that start within covered_end
        while i < n and clips[i][0] <= covered_end:
            farthest = max(farthest, clips[i][1])
            i += 1

        if farthest == covered_end:
            return -1  # cannot extend

        clips_used += 1
        covered_end = farthest

    return clips_used


# Example
print(video_stitching([[0, 2], [4, 6], [8, 10], [1, 9], [1, 5], [2, 6]], 10))  # 3
```

---

## 6) Merge Employee Schedules

### Question
Each employee has busy intervals.
Merge all busy intervals into one union.

### Input
`[[[1,2],[5,6]],[[1,3]],[[4,10]]]`

### Output
`[[1,3],[4,10]]`

```python
def merge_employee_schedules(schedule):
    all_intervals = []
    for employee_intervals in schedule:
        for interval in employee_intervals:
            all_intervals.append(interval[:])

    all_intervals.sort(key=lambda x: x[0])

    merged = [all_intervals[0]]
    for start, end in all_intervals[1:]:
        if start <= merged[-1][1]:
            merged[-1][1] = max(merged[-1][1], end)
        else:
            merged.append([start, end])

    return merged


# Example
print(merge_employee_schedules([[[1, 2], [5, 6]], [[1, 3]], [[4, 10]]]))
```
