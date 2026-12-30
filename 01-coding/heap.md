# Heaps in Python · Quick revision

**Does every push sort the list? No.** In a min-heap, each parent is smaller than or equal to its children. The smallest value is at the root. A max-heap reverses the rule.

## One heap, two views

Python's `heapq` uses a min-heap by default. Read the tree level by level, left to right.

~~~text
     1          index    0  1  2  3  4
   /   \        heap    [1, 2, 8, 5, 3]
  2     8
 / \
5   3
~~~

Why can 8 come before 3? They aren't parent and child. Only the parent-child order matters.

## Push 2: sift up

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

Before          Append 2        Swap 2 and 3
     1               1               1
   /   \           /   \           /   \
  3     8    ->   3     8    ->   2     8
 /               / \             / \
5               5   2           5   3

[1,3,8,5]       [1,3,8,5,2]     [1,2,8,5,3]
~~~

**Why is the parent 3?** Look at the middle tree, before the swap.

~~~python
heap_before_swap = [1, 3, 8, 5, 2]
i = 4                    # index of the new 2
parent = (i - 1) // 2    # index 1
heap_before_swap[parent] # value 3 before the swap
~~~

Swap because 2 < 3. Stop at the new parent because 1 is already smaller than 2.

**Index shortcut:** `//` rounds down, so `3 // 2` gives 1. Both indices 3 and 4 have parent index 1. For a node at index `i`, its children are at `2*i + 1` and `2*i + 2` if those indices exist.

## Pop 1: sift down

Move the last value (3) to the root. Swap with the smaller child (2, not 8). Stop because 3 is smaller than 5.

~~~text
Before          Move 3 up       Swap 3 and 2
     1               3               2
   /   \           /   \           /   \
  2     8    ->   2     8    ->   3     8
 / \             /               /
5   3           5               5
~~~

~~~python
print(heap[0])                # 1 (peek, no removal)
print(heapq.heappop(heap))    # 1
print(heap)                   # [2, 3, 8, 5]
while heap:
    print(heapq.heappop(heap))  # 2, 3, 5, 8 in order
~~~

**Repeated pops give sorted output and empty the heap.** Reading the list does neither.

### Worst-case pop: all the way down

Start with [1, 2, 3, 4, 5, 6, 8]. Pop 1 and move the last value, 8, to the root.

~~~text
Before         Move 8 up      Swap with 2    Swap with 4
     1              8              2              2
   /   \          /   \          /   \          /   \
  2     3   ->   2     3   ->   8     3   ->   4     3
 / \   / \       / \   /        / \   /        / \   /
4   5 6   8    4   5 6        4   5 6        8   5 6
~~~

Follow **8**. It swaps with the smaller child each time: first 2, then 4. It travels down one path, at most one swap per level. That's **O(log n)** in the worst case.

## Does every push take log n steps?

**No.** Start each example from [1, 2, 8, 5, 3]. The next open spot is under 8.

~~~text
Push 10: stop       Push 0: swap with 8, then with 1
     1                   1               1               0
   /   \               /   \           /   \           /   \
  2     8             2     8         2     0         2     1
 / \   /             / \   /    ->   / \   /    ->   / \   /
5   3 10            5   3 0         5   3 8         5   3 8
~~~

- **Best case O(1):** 10 is larger than 8. One comparison, no swaps.
- **Worst case O(log n):** 0 climbs to the root. Two swaps here, at most one per level in any heap.

Each level fits twice as many nodes: 1, 2, 4, 8, ... Doubling the heap size adds just one level. Even with a million elements, a push needs at most about **20 parent comparisons**.

| Operation | Time |
|---|---|
| Peek: `heap[0]` | O(1) |
| Push or pop | O(log n) worst case |
| Build with n individual pushes | O(n log n) worst case |
| Build with `heapq.heapify(values)` | O(n) |

**Max-heap shortcut for numbers:** Push `-value` and negate the popped result. The most negative number represents the largest original value.


## Python heapq cheat sheet

~~~python
import heapq

heap = [8, 3, 5]
heapq.heapify(heap)         # Make a min-heap in place
heapq.heappush(heap, 2)     # Insert 2
print(heap[0])              # Peek: 2 stays in the heap
print(heapq.heappop(heap))  # Remove and return 2
print(heap[0])              # Now the minimum is 3
~~~

## When to think of a heap

- Find the top K items or the Kth largest or smallest value.
- Repeatedly get the minimum or maximum as items change.
- Process the next task by priority rather than arrival time.
