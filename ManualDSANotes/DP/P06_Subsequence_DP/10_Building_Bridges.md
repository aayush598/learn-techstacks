# 10. Building Bridges

## 1. Problem
North bank positions and south bank positions. Connect pairs with non-crossing bridges. Max bridges.

## 2. Solution
Sort by north; if tie sort south ascending. Find LIS by south.

## 3. Edge cases
- duplicate coordinates
- same north different south
- already sorted

## 4. Question bank
- GFG Bridges in a graph / Building Bridges
- LC 354 Russian Doll
- Non-crossing lines
- Activity/interval compatibility

## 5. Why sort matters
Crossing happens when order reverses. Sorting one dimension and taking LIS on other gives max non-crossing.
