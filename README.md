# 🚀 Day 19 – Reverse String

## 📌 Problem

Write a function that reverses a string.

The input string is given as an array of characters `s`.

You must do this by modifying the input array in-place with `O(1)` extra memory.

### Example

```python
Input: s = ['h','e','l','l','o']
Output: ['o','l','l','e','h']
```

---

# 💡 Approach – Two Pointer Technique

We use two pointers:

* `left` → starts from beginning
* `right` → starts from end

At every step:

* swap characters
* move pointers inward

This continues until both pointers meet.

---

# ⚙️ Python Solution

```python
class Solution:
    def reverseString(self, s):
        left = 0
        right = len(s) - 1

        while left < right:
            s[left], s[right] = s[right], s[left]

            left += 1
            right -= 1
```

---

# 🧠 Dry Run

Input:

```python
['h','e','l','l','o']
```

| Left | Right | Swap  | Array State           |
| ---- | ----- | ----- | --------------------- |
| 0    | 4     | h ↔ o | ['o','e','l','l','h'] |
| 1    | 3     | e ↔ l | ['o','l','l','e','h'] |

Final Answer:

```python
['o','l','l','e','h']
```

---

# ⏱️ Complexity Analysis

| Complexity       | Value |
| ---------------- | ----- |
| Time Complexity  | O(n)  |
| Space Complexity | O(1)  |

---

# 🧠 Key Learning

This problem teaches:

* Two pointer technique
* In-place array manipulation
* Efficient swapping logic

The two-pointer approach is widely used in strings, arrays, and linked list problems.

---

# ⚠️ Important Insight

Using Python slicing like:

```python
s[::-1]
```

creates extra space.

Interviewers usually expect an in-place solution using pointers.

---

# 🔗 LeetCode

Reverse String – LeetCode #344

---

# 📈 Progress Log

✅ Day 19 of DSA Journey
