# Heaps in Python · Quick revision

**Does every push sort the list? No.** A min-heap keeps the smallest value at the root. Each parent is at most as large as its children. Siblings can be in either order. A max-heap reverses the rule.

## One heap, two views

Python's `heapq` uses a min-heap by default. Read the tree one level at a time, left to right.

~~~text
        1           index    0  1  2  3  4
       / \          heap    [1, 2, 8, 5, 3]
      2   8
     / \
    5   3
~~~

Why can 8 come before 3? They aren't parent and child. The parent of 3 is 2, so the rule holds.

## Push up, pop down

~~~python
import heapq

heap = []
for value in [5, 3, 8, 1, 2]:
    heapq.heappush(heap, value)
    print(heap)
~~~

~~~text
Push 5   [5]
Push 3   [3, 5]
Push 8   [3, 5, 8]
Push 1   [1, 3, 8, 5]
Push 2   [1, 2, 8, 5, 3]
~~~

**Push 2:** Append it at the end. Swap with its parent, 3. Stop at 1 because 1 is smaller. This is *sifting up*.

**Pop 1:** Move the last value, 3, to the root. Swap with the smaller child, 2. This is *sifting down*.

~~~python
print(heap[0])                # 1 (peek, no removal)
print(heapq.heappop(heap))    # 1
print(heap)                   # [2, 3, 8, 5]
while heap:
    print(heapq.heappop(heap))  # 2, 3, 5, 8 in order
~~~

**Repeated pops give sorted output and empty the heap.** Reading the list does neither.

## Finding family by index

For index `i`: parent `(i - 1) // 2` (except the root), left child `2*i + 1`, right child `2*i + 2` if those indices exist.

`//` rounds down: `3 // 2 = 1`. So indices 3 and 4 both point back to index 1, which holds 2.

## Why O(log n)?

Each level can hold twice as many values: 1, 2, 4, 8, ... A push or pop follows just one path. Doubling the heap size adds only one level. Even a million values means about **20 levels**, not a million checks.

| Operation | Time |
|---|---|
| Peek: `heap[0]` | O(1) |
| Push or pop | O(log n) worst case |
| Turn a list into a heap: `heapq.heapify(values)` | O(n) |

**Max-heap shortcut for numbers:** Push `-value` and negate the popped result. The most negative number represents the largest original value.
