# leetcode-solutions
Two Sum, visually

As you walk through the array, you ask of each number: "Have I already seen the partner I need to reach the target?" seen is your notebook, storing number → index.

Example: nums = [3, 8, 11, 2, 7], target = 9

index:    0    1    2    3    4
        ┌────┬────┬────┬────┬────┐
nums:   │ 3  │ 8  │ 11 │ 2  │ 7  │
        └────┴────┴────┴────┴────┘

i=0       ▲
          num = 3     need 9 - 3 = 6     seen = {}
                      6 in seen? NO   →  write down 3:0

i=1            ▲
               num = 8     need 9 - 8 = 1     seen = {3:0}
                           1 in seen? NO   →  write down 8:1

i=2                 ▲
                    num = 11    need 9 - 11 = -2    seen = {3:0, 8:1}
                                -2 in seen? NO   →  write down 11:2

i=3                      ▲
                         num = 2     need 9 - 2 = 7     seen = {3:0, 8:1, 11:2}
                                     7 in seen? NO   →  write down 2:3

i=4                           ▲
                              num = 7     need 9 - 7 = 2     seen = {3:0, 8:1, 11:2, 2:3}
                                          2 in seen? YES, at index 3

At i=3, the 2 needed a 7 that hadn't appeared yet. That's fine: we wrote the 2 down, and when 7 arrived, it found the 2. The later number of a pair always finds the earlier one, so one pass is enough.

The loop as a flowchart 
      ┌──────────────────────┐
  ┌──►│ take next num        │
  │   └──────────┬───────────┘
  │              ▼
  │   complement = target - num
  │              ▼
  │   ┌──────────────────────┐  YES
  │   │ complement in seen?  ├──────► return [seen[complement], i]
  │   └──────────┬───────────┘
  │              │ NO
  │              ▼
  └────── seen[num] = i

Why check before storing?

Take nums = [3, 3], target = 6:

Check first (your code)            Store first (bug)
i=0: need 3, seen = {}   → no      i=0: store 3:0
     store 3:0                          need 3, seen = {3:0} → yes!
i=1: need 3, seen = {3:0} → yes         return [0, 0]  ✗ same element twice
     return [0, 1]  ✓

	Time	Space
Brute force	O(n²)	O(1)
This solution	O(n) on average	O(n)