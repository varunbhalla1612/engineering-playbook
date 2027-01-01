# Arrays & Hashing

1. [Contains Duplicate](#contains-duplicate)
2. [Valid Anagram](#valid-anagram)
3. [Two Sum](#two-sum)
4. [Group Anagrams](#group-anagrams)
5. [Top K Frequent Elements](#top-k-frequent-elements)
6. [Encode and Decode Strings](#encode-and-decode-strings)
7. [Product of Array Except Self](#product-of-array-except-self)

## Contains Duplicate

[NeetCode · Easy](https://neetcode.io/problems/duplicate-integer/question)

Can you stop as soon as you find a repeat?

<details>
<summary>Show approach and solution</summary>

**Intuition:** Keep a set of numbers seen so far. Check each number before adding it.

```python
def hasDuplicate(self, nums: list[int]) -> bool:
    seen = set()
    for num in nums:
        if num in seen:
            return True
        seen.add(num)
    return False
```

**Complexity:** O(n) average time · O(n) worst-case space.

**Remember:** Use a set for membership and a dictionary for extra information, like counts or indices. Checking a list each time can take O(n²) overall.

</details>


## Valid Anagram

[NeetCode · Easy](https://neetcode.io/problems/is-anagram/question)

How can you check whether two strings have the same number of each letter without sorting?

<details>
<summary>Show approach and solution</summary>

**Intuition:** Use one counter per lowercase English letter. Add for each letter in `s` and subtract for each letter in `t`. Every counter must end at zero.

~~~python
def isAnagram(self, s: str, t: str) -> bool:
    if len(s) != len(t):
        return False

    counts = [0] * 26
    for i in range(len(s)):
        counts[ord(s[i]) - ord('a')] += 1
        counts[ord(t[i]) - ord('a')] -= 1

    return not any(counts)
~~~

**Complexity:** O(n) time · O(1) space (26 counters).

**Remember:** For "ab" and "cd", the counts start with [1, 1, -1, -1]. Their sum is zero, but the individual counts are not.

</details>


## Two Sum

[NeetCode · Easy](https://neetcode.io/problems/two-integer-sum/question)

What should you remember about each number so you can return both indices in one pass?

<details>
<summary>Show approach and solution</summary>

**Intuition:** Store the number you still need as the key and the index that needs it as the value. If the current number is a key, you have a pair.

~~~python
def twoSum(self, nums: list[int], target: int) -> list[int]:
    needed = {}
    for i, num in enumerate(nums):
        if num in needed:
            return [needed[num], i]
        needed[target - num] = i
~~~

**Complexity:** O(n) average time · O(n) space.

**Remember:** Check before storing so you never pair a number with itself. For [3, 3] and target 6, the first 3 stores {3: 0}. The second returns [0, 1].

</details>


## Group Anagrams

[NeetCode · Medium](https://neetcode.io/problems/anagram-groups/question)

What key would put "eat" and "tea" in the same group but keep "eats" separate?

<details>
<summary>Show approach and solution</summary>

**Intuition:** Start fresh for each word. Count its lowercase letters, then turn the counts into a tuple so it can serve as a dictionary key.

~~~python
def groupAnagrams(self, strs: list[str]) -> list[list[str]]:
    groups = {}
    for word in strs:
        counts = [0] * 26
        for char in word:
            counts[ord(char) - ord('a')] += 1

        key = tuple(counts)
        if key not in groups:
            groups[key] = []
        groups[key].append(word)

    return list(groups.values())
~~~

**Complexity:** O(n + total characters) average time · O(n) space for n words and a fixed alphabet.

**Remember:** Use `append(word)`. Adding `+ [word]` copies the whole group each time.

</details>


## Top K Frequent Elements

[NeetCode · Medium](https://neetcode.io/problems/top-k-elements-in-list/question) · [Heap refresher](heap.md)

Why can't you just take the first k entries after heapifying?

<details>
<summary>Show approach and solution</summary>

**Intuition:** Store `(-count, number)`. Python compares the first tuple item first, so the highest frequency comes out first.

~~~text
Counts: 1 appears 5 times, 2 twice, 3 four times.  k = 2

          (-5, 1)           Pop 1: (-5, 1) -> 1
          /     \           Pop 2: (-4, 3) -> 3
     (-2, 2)   (-4, 3)

List order: [(-5, 1), (-2, 2), (-4, 3)]
Slice [:2] -> [1, 2]  Wrong: siblings aren't sorted.
Two pops   -> [1, 3]  Correct: each pop restores the heap.
~~~

~~~python
import heapq
from collections import defaultdict

def topKFrequent(self, nums: list[int], k: int) -> list[int]:
    counts = defaultdict(int)
    for num in nums:
        counts[num] += 1

    heap = [(-count, num) for num, count in counts.items()]
    heapq.heapify(heap)
    return [heapq.heappop(heap)[1] for _ in range(k)]
~~~

**Remember:** `heap.pop()` removes the last item. `heapq.heappop(heap)` removes the smallest tuple and restores the heap. `[1]` extracts the number.

**Complexity:** For n inputs and m distinct numbers, counting takes O(n) on average, heapify O(m), and k pops O(k log m). Total: **O(n + k log m)** time and **O(m)** space. If k and m both grow with n, this can reach O(n log n), so it doesn't guarantee the faster follow-up.

</details>


## Encode and Decode Strings

[NeetCode · Medium](https://neetcode.io/problems/string-encode-and-decode/question)

How can you tell where each word ends if it can contain digits, `#`, or even be empty?

<details>
<summary>Show approach and solution</summary>

**Think two slices, not four moving pointers.** Write each word as its length, a #, then the word. Only search for # while reading the length.

~~~text
Index:    0  1  2  3  4  5  6  7  8  9 10 11 12
Text:     3  #  a  #  b  0  #  4  #  1  2  3  4
          ^  ^  ^        ^
          i  j  start    end (next i and j)

s[i:j]       = s[0:1] = "3"    -> read 3 characters
s[start:end] = s[2:5] = "a#b"  -> the middle # is data
~~~

- **i stays put** at the first digit. **j scans** to # so even a length like 10 works.
- **start and end are calculated**, not searched for. Start just after # and add the length. Python excludes the end index.
- **Reset both to end.** The next length begins exactly where the previous slice stops.

| i | j | Length | start | end | Word |
|---|---|---|---|---|---|
| 0 | 1 | 3 | 2 | 5 | "a#b" |
| 5 | 6 | 0 | 7 | 7 | "" |
| 7 | 8 | 4 | 9 | 13 | "1234" |

Even the empty word moves us forward: we consume the prefix 0# and append the empty slice s[7:7].



~~~python
class Solution:
    def encode(self, strs: list[str]) -> str:
        encoded = []
        for word in strs:
            encoded.append(str(len(word)) + "#" + word)
        return "".join(encoded)

    def decode(self, s: str) -> list[str]:
        decoded = []
        i = 0
        j = 0
        while i < len(s):
            while s[j] != "#":
                j += 1

            length = int(s[i:j])
            start = j + 1
            end = start + length
            decoded.append(s[start:end])
            i = end
            j = end

        return decoded
~~~

**Remember:** The inner loop only finds #. The outer loop extracts one whole word per iteration.

**Complexity:** Each function takes O(n) time and O(n) space including output, where n is the encoded length.

</details>


## Product of Array Except Self

[NeetCode · Medium](https://neetcode.io/problems/products-of-array-discluding-self/question)

How can you exclude the current number without dividing or multiplying the whole array again?

<details>
<summary>Show approach and solution</summary>

**Intuition:** Multiply everything strictly to the left (prefix) by everything strictly to the right (suffix). At index 2, skip 4: (2 × 3) × 5 = 30.

~~~text
index       0   1   2   3
nums       [2,  3,  4,  5]
left  ->   [1,  2,  6, 24]
right <-  [60, 20,  5,  1]
            |   |   |   |
result    [60, 40, 30, 24]
~~~

**Why start one position in?** The product of no numbers is 1. The first left value and last right value are already correct.

~~~text
Left:  range(1, 4)      visits 1 -> 2 -> 3   use neighbor i - 1
Right: range(2, -1, -1) visits 2 -> 1 -> 0   use neighbor i + 1
~~~

The stop is excluded. In the backward loop, the first -1 lets us include index 0. The second -1 moves us backward.

~~~python
def productExceptSelf(self, nums: list[int]) -> list[int]:
    n = len(nums)
    left = [1] * n
    right = [1] * n
    result = [1] * n

    for i in range(1, n):
        left[i] = left[i - 1] * nums[i - 1]

    for i in range(n - 2, -1, -1):
        right[i] = right[i + 1] * nums[i + 1]

    for i in range(n):
        result[i] = left[i] * right[i]

    return result
~~~

**Remember:** Multiply by the neighbor, not the current number. The backward loop already reverses direction, so don't reverse the index again.

**Complexity:** O(n) time for three passes · O(n) extra space for the two helper arrays.

</details>
