# Arrays & Hashing

1. [Contains Duplicate](#contains-duplicate)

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
