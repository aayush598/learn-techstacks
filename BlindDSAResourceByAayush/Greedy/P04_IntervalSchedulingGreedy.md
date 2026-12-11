# P04 — Interval and Scheduling Greedy

---

## 1) Merge Intervals

### Question
Merge overlapping intervals.

### Input
`[[1,3],[2,6],[8,10],[15,18]]`

### Output
`[[1,6],[8,10],[15,18]]`

```python
def merge(intervals):
    intervals.sort()
    res=[intervals[0]]
    for s,e in intervals[1:]:
        if s<=res[-1][1]: res[-1][1]=max(res[-1][1],e)
        else: res.append([s,e])
    return res

print(merge([[1,3],[2,6],[8,10],[15,18]]))
```

---

## 2) Insert Interval

### Question
Insert and merge interval.

### Input
`intervals=[[1,3],[6,9]], new=[2,5]`

### Output
`[[1,5],[6,9]]`

```python
def insert(intervals,new):
    res=[]; i=0; n=len(intervals)
    while i<n and intervals[i][1] < new[0]: res.append(intervals[i]); i+=1
    while i<n and intervals[i][0] <= new[1]:
        new[0]=min(new[0],intervals[i][0]); new[1]=max(new[1],intervals[i][1]); i+=1
    res.append(new); res.extend(intervals[i:])
    return res

print(insert([[1,3],[6,9]],[2,5]))
```

---

## 3) Minimum Meeting Rooms

### Question
Min rooms so no overlap.

### Input
`[[0,30],[5,10],[15,20]]`

### Output
`2`

```python
import heapq

def min_meeting_rooms(intervals):
    intervals.sort()
    heap=[] # end times
    for s,e in intervals:
        if heap and heap[0] <= s:
            heapq.heapreplace(heap,e)
        else:
            heapq.heappush(heap,e)
    return len(heap)

print(min_meeting_rooms([[0,30],[5,10],[15,20]]))  # 2
```

---

## 4) Non-overlapping Intervals (min removals)

### Question
Minimum removals to make intervals non-overlapping.

### Input
`[[1,2],[2,3],[3,4],[1,3]]`

### Output
`1`

```python
def erase_overlap_intervals(intervals):
    intervals.sort(key=lambda x:x[1])
    end=-10**18; keep=0
    for s,e in intervals:
        if s>=end:
            keep+=1; end=e
    return len(intervals)-keep

print(erase_overlap_intervals([[1,2],[2,3],[3,4],[1,3]]))  # 1
```

---

## 5) Interval Covering (minimum intervals to cover range)

### Question
Minimum intervals to cover [0,target].

### Input
`clips=[[0,2],[4,6],[8,10],[1,9],[1,5],[2,6]], target=10`

### Output
`3`

```python
def video_stitching(clips,time):
    clips.sort()
    ans=end=i=0; far=0
    while end < time:
        while i < len(clips) and clips[i][0] <= end:
            far=max(far, clips[i][1]); i+=1
        if far==end: return -1
        ans+=1; end=far
    return ans

print(video_stitching([[0,2],[4,6],[8,10],[1,9],[1,5],[2,6]],10))  # 3
```

---

## 6) Employee Free Time / Merge busy

### Question
Merge all employee intervals to find busy union.

### Input
`[[[1,2],[5,6]],[[1,3]],[[4,10]]]`

### Output
`[[1,3],[4,10]]`

```python
def merge_all(schedule):
    all_int=[iv for emp in schedule for iv in emp]
    all_int.sort()
    res=[all_int[0][:]]
    for s,e in all_int[1:]:
        if s<=res[-1][1]: res[-1][1]=max(res[-1][1],e)
        else: res.append([s,e])
    return res

print(merge_all([[[1,2],[5,6]],[[1,3]],[[4,10]]]))
```
