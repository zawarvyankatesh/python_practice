# Python Drills — LogicMonitor Associate DevOps Engineer

> Live coding on Zoom, **no AI allowed**. So practice by TYPING from a blank file, out loud, blueprint → dry run → code.
> Difficulty band LM actually uses: **easy → medium**. Focus on logic + fluent syntax.

---

## 0. Your personal syntax gotchas (review before every session)

| Slip | Correct |
|---|---|
| `list.add(x)` | `list.append(x)` · `set.add(x)` · `dict[k] = v` |
| `if x is not "run"` | `if x != "run"` (`is` only for `None`) |
| `str.size()` | `len(str)` |
| `range[0, n]` | `range(0, n)` — parentheses; `stop` is EXCLUDED |
| `if line.find("err")` | `if "err" in line` (`.find` returns index; 0 is falsy, -1 truthy) |
| `x.isdigit()` on an int | `isinstance(x, int)` |
| `print "x"` / `return none` | `print(x)` / `None` |
| `d.get(d[k], 0)` | `d.get(k, 0)` |
| `len(s)/2` for an index | `len(s)//2` (int division) |
| reverse by append | reverse by prepend `op = ch + op`, or `s[::-1]` |

Patterns to have in muscle memory:
```python
d[k] = d.get(k, 0) + 1                          # safe counting
sorted(d.items(), key=lambda x: x[1], reverse=True)   # sort dict by value
[x for x in items if cond]                       # list comprehension
for i in range(n-1, -1, -1):                     # count down
```

---

## Section A — Warmups (you've done these; re-do cold to confirm 0 slips)

1. Top-N status codes from a log file.
2. Retry decorator with exponential backoff.
3. Find unhealthy pods from `kubectl get pods` text.
4. Filter ints from a mixed list + 2nd largest (one pass).
5. Reverse a string without built-ins.
6. Palindrome check (two-pointer).
7. Word frequency; first non-repeated char; sort dict by value; count ERROR lines.

---

## Section B — Fresh problems (attempt COLD, solutions at bottom)

### B1. Find duplicates in a list  *(easy)*
Given `[3, 1, 4, 1, 5, 9, 3, 3]`, return the list of values that appear more than once → `[1, 3]` (each once, any order).

### B2. Check if two strings are anagrams  *(easy)*
`"listen"`, `"silent"` → `True`. `"hello"`, `"world"` → `False`. Ignore case.

### B3. Merge two dicts, summing values for shared keys  *(easy-medium)*
`{"a": 1, "b": 2}` + `{"b": 3, "c": 4}` → `{"a": 1, "b": 5, "c": 4}`.
DevOps context: merging error counts from two log files.

### B4. Remove duplicates but KEEP original order  *(medium)*
`[3, 1, 3, 2, 1, 5]` → `[3, 1, 2, 5]`. (`set()` loses order — handle that.)

### B5. Two-sum  *(medium — very common)*
Given `nums = [2, 7, 11, 15]` and `target = 9`, return the indices of the two numbers that add up to the target → `[0, 1]`. Do it in ONE pass (hint: a dict of value→index).

### B6. Servers above a CPU threshold  *(easy — DevOps)*
Given `{"web1": 45, "web2": 92, "db1": 88, "cache1": 30}` and `threshold=80`, return the names of servers above the threshold, sorted highest-CPU first → `["web2", "db1"]`.

### B7. Group words by their first letter  *(medium)*
`["apple", "banana", "avocado", "cherry", "blueberry"]` →
`{"a": ["apple", "avocado"], "b": ["banana", "blueberry"], "c": ["cherry"]}`.
(Hint: `dict.setdefault(key, []).append(...)` or `collections.defaultdict(list)`.)

### B8. Flatten a nested list  *(medium — recursion)*
`[1, [2, 3, [4, 5]], 6, [7, [8]]]` → `[1, 2, 3, 4, 5, 6, 7, 8]`.

### B9. Most frequent element  *(easy)*
`[1, 3, 3, 2, 3, 1, 1, 1]` → `1` (appears 4 times).

### B10. Count errors per hour from a log  *(medium — DevOps, realistic)*
Each line: `2026-07-26 10:15:02 ERROR ...`. Return a dict of `hour -> count of ERROR lines in that hour`.
Example: two ERROR lines at 10:xx and one at 11:xx → `{"10": 2, "11": 1}`.
(Hint: the hour is `line.split()[1][:2]`.)

### B11. FizzBuzz  *(easy — still asked)*
Print 1..n; multiples of 3 → "Fizz", of 5 → "Buzz", of both → "FizzBuzz".

### B12. Rotate a list by k  *(medium)*
`[1, 2, 3, 4, 5]`, k=2 → `[4, 5, 1, 2, 3]` (last k elements move to front).

### B13. Find the missing number  *(medium)*
A list holds numbers `1..n` with exactly one missing. `[1, 2, 4, 5]` → `3`.
(Hint: expected sum `n*(n+1)//2` minus actual sum.)

### B14. Validate an IP address  *(medium — DevOps)*
Return True if a string is a valid IPv4 (4 parts, each 0–255). `"10.0.0.1"` → True, `"999.1.1.1"` → False.

### B15. Read JSON, extract fields  *(medium — DevOps)*
Given a JSON file of pods `[{"name": "...", "status": "...", "restarts": n}, ...]`, return the names of pods whose status != "Running" OR restarts > 5.

---

## Section C — Solutions (look ONLY after attempting)

### B1
```python
from collections import Counter
def find_duplicates(nums):
    counts = Counter(nums)
    return [x for x, c in counts.items() if c > 1]
```

### B2
```python
def is_anagram(a, b):
    a, b = a.lower(), b.lower()
    return sorted(a) == sorted(b)          # or Counter(a) == Counter(b)
```

### B3
```python
def merge_sum(d1, d2):
    result = dict(d1)                      # copy so we don't mutate d1
    for k, v in d2.items():
        result[k] = result.get(k, 0) + v
    return result
```

### B4
```python
def dedup_keep_order(nums):
    seen = set()
    out = []
    for x in nums:
        if x not in seen:
            seen.add(x)
            out.append(x)
    return out
```

### B5
```python
def two_sum(nums, target):
    seen = {}                              # value -> index
    for i, x in enumerate(nums):
        need = target - x
        if need in seen:
            return [seen[need], i]
        seen[x] = i
    return None
```

### B6
```python
def busy_servers(cpu, threshold):
    hot = [name for name, val in cpu.items() if val > threshold]
    return sorted(hot, key=lambda name: cpu[name], reverse=True)
```

### B7
```python
def group_by_first_letter(words):
    groups = {}
    for w in words:
        groups.setdefault(w[0], []).append(w)
    return groups
```

### B8
```python
def flatten(lst):
    out = []
    for item in lst:
        if isinstance(item, list):
            out.extend(flatten(item))      # recurse into sub-lists
        else:
            out.append(item)
    return out
```

### B9
```python
from collections import Counter
def most_frequent(nums):
    return Counter(nums).most_common(1)[0][0]
```

### B10
```python
def errors_per_hour(filepath):
    counts = {}
    with open(filepath, "r") as f:
        for line in f:
            if "ERROR" in line:
                parts = line.split()
                hour = parts[1][:2]        # "10:15:02" -> "10"
                counts[hour] = counts.get(hour, 0) + 1
    return counts
```

### B11
```python
def fizzbuzz(n):
    for i in range(1, n + 1):
        if i % 15 == 0:
            print("FizzBuzz")
        elif i % 3 == 0:
            print("Fizz")
        elif i % 5 == 0:
            print("Buzz")
        else:
            print(i)
```

### B12
```python
def rotate(nums, k):
    k = k % len(nums)                      # handle k > len
    return nums[-k:] + nums[:-k]
```

### B13
```python
def missing_number(nums):
    n = len(nums) + 1
    expected = n * (n + 1) // 2
    return expected - sum(nums)
```

### B14
```python
def is_valid_ip(ip):
    parts = ip.split(".")
    if len(parts) != 4:
        return False
    for p in parts:
        if not p.isdigit():
            return False
        if not 0 <= int(p) <= 255:
            return False
    return True
```

### B15
```python
import json
def problem_pods(filepath):
    with open(filepath, "r") as f:
        pods = json.load(f)
    return [p["name"] for p in pods
            if p["status"] != "Running" or p["restarts"] > 5]
```

---

## How to use this file
1. Warm up by re-reading Section 0.
2. Pick 3–4 from Section B. **Type from a blank file, no AI, say your steps out loud.**
3. Check against Section C. Any slip → add it to your Section 0 list.
4. Repeat daily for ~10 days. Fluency, not knowledge, is the goal.
