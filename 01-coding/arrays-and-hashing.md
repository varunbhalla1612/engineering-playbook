# Arrays & Hashing

1. [Contains Duplicate](#contains-duplicate)
2. [Valid Anagram](#valid-anagram)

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
