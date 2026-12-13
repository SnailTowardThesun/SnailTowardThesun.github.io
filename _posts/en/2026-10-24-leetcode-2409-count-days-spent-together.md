---
lang: en
author: SnailTowardThesun
title: "LeetCode No.2409: Count Days Spent Together"
categories: LeetCode
tags: [Easy, Math, String]
---

> The overlap length of two closed intervals is `min(leave) - max(arrive) + 1`—that `+1` is the price of counting both endpoints, and it's also the easiest off-by-one point to drop on date problems like this.

## Problem

LeetCode 2409. Count Days Spent Together

Difficulty: **Easy**

Alice and Bob are traveling to Rome for separate business meetings. You are given 4 strings `arriveAlice`, `leaveAlice`, `arriveBob`, and `leaveBob`. Alice will be in the city from `arriveAlice` to `leaveAlice` (**inclusive**), while Bob will be in the city from `arriveBob` to `leaveBob` (**inclusive**).

Each string is a 5-character date in the format `"MM-DD"`, corresponding to the month and day of the date. Return the total number of days that Alice and Bob are in Rome **together**.

Note: You can assume that all the dates occur in the same calendar year, which is **not a leap year** (365 days total).

### Examples

```
Input: arriveAlice = "08-15", leaveAlice = "08-18", arriveBob = "08-16", leaveBob = "08-19"
Output: 3
Explanation: Alice will be in Rome from August 15 to August 18. Bob will be in Rome from August 16 to August 19. They are both in Rome together on August 16th, 17th, and 18th, so the answer is 3.

Input: arriveAlice = "10-01", leaveAlice = "10-31", arriveBob = "11-01", leaveBob = "12-31"
Output: 0
Explanation: Alice leaves on October 31 and Bob arrives on November 1, so there is no day when they are both in the city.
```

## Approach

### Convert to "Day of the Year" First

Because `"MM-DD"` is zero-padded, lexicographical order matches chronological order—so technically you could check overlap directly with string comparisons. However, to **add and subtract** days, converting dates to coordinates on a number line is cleaner: sum the full days of all months before `month` (with February fixed at 28 days in a non-leap year), then add the day of the month to get the 1-indexed day of the year. Convert all four dates once, and everything afterward is pure integer arithmetic.

### Closed-Interval Intersection on a Number Line

The two trips form two closed intervals `[arriveAlice, leaveAlice]` and `[arriveBob, leaveBob]` along the 365-day number line:

- Left endpoint of overlap = `max(both arrival days)`, right endpoint = `min(both departure days)`;
- Number of overlapping days = `min - max + 1`; since both intervals are **closed on both ends**, we need `+1`;
- When the intervals are disjoint (Alice leaves before Bob arrives, or Alice arrives after Bob leaves), the formula above yields a non-positive number, so returning `0` up front is equivalent to `max(0, min - max + 1)`—an explicit branch is simply easier to read.

### Complexity Analysis

Each conversion sums at most 11 months, so both time and space complexity are `O(1)`.

## Implementation

Both versions implement the exact same idea—convert to "day of the year," then intersect the closed intervals. Click a tab to switch languages:

<div class="lang-tabs">
  <input type="radio" id="lt2409-cpp" name="lt2409" checked>
  <input type="radio" id="lt2409-py" name="lt2409">
  <div class="lang-tab-nav">
    <label for="lt2409-cpp">C++</label>
    <label for="lt2409-py">Python</label>
  </div>
  <div class="lang-tab-panels">
    <div class="lang-tab-panel">
{% highlight cpp %}
namespace {
class Solution {
   public:
    int calDays(string date) {
        int ret = 0;

        vector<int> dic{31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31};

        string month = date.substr(0, 2);
        string day = date.substr(3, 2);

        int mo = stoi(month);
        int d = stoi(day);

        for (int i = 0; i < mo - 1; i++) {
            ret += dic[i];
        }

        ret += d;

        return ret;
    }
    int countDaysTogether(string arriveAlice, string leaveAlice, string arriveBob, string leaveBob) {
        int i_arr_alice = calDays(arriveAlice);
        int i_lea_alice = calDays(leaveAlice);
        int i_arr_bob = calDays(arriveBob);
        int i_lea_bob = calDays(leaveBob);
        if (i_arr_alice > i_lea_bob) {
            return 0;
        }
        if (i_arr_bob > i_lea_alice) {
            return 0;
        }
        return min(i_lea_alice, i_lea_bob) - max(i_arr_alice, i_arr_bob) + 1;
    }
};
}  // namespace
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight python %}
class Solution:
    def countDaysTogether(self, arriveAlice: str, leaveAlice: str, arriveBob: str, leaveBob: str) -> int:
        def cal_days(d):
            days = [31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31]
            dds = d.split("-")
            rt = 0
            for i in range(int(dds[0]) - 1):
                rt += days[i]
            rt += int(dds[1])
            return rt

        int_arr_alice = cal_days(arriveAlice)
        int_lea_alice = cal_days(leaveAlice)
        int_arr_bob = cal_days(arriveBob)
        int_lea_bob = cal_days(leaveBob)

        if int_lea_alice < int_arr_bob or int_arr_alice > int_lea_bob:
            return 0

        return min(int_lea_alice, int_lea_bob) - max(int_arr_alice, int_arr_bob) + 1
{% endhighlight %}
    </div>
  </div>
</div>

### Code Walkthrough

**Python version**

- **`cal_days`**: `days` stores the length of each month; the loop accumulates only the full months **prior to** `month`, then adds the day of the month;
- **Two disjoint branches**: `leaveAlice < arriveBob` (Alice leaves before Bob arrives) or `arriveAlice > leaveBob` (Alice arrives after Bob leaves), covering both disjoint directions;
- **Don't drop `+ 1`**: I actually hit this bug in my first draft—omitting it gave `2` instead of `3` on Official Example 1 and was immediately caught by tests.

**C++ version**

- **`date.substr(3, 2)`**: index `2` of `"MM-DD"` is the `-` separator, so the day starts at index `3`. My first draft wrote `substr(2, 2)`, slicing strings like `"-1"`—and `stoi` happily treats the leading hyphen as a minus sign, parsing the day as **-1**;
- **`i < mo - 1`**: the exact same off-by-one trap as Python's `range(int(dds[0]) - 1)`—the loop must sum only full months **before** the current month. Writing `i < mo` included the current month too. Combined, `"08-15"` evaluated to `243 + (-1) = 242` instead of `212 + 15 = 227`—which mapped all four dates of Example 1 to the same value, outputting `1` instead of `3`;
- **Anonymous namespace**: the repository links all `.cpp` solutions into one `tests` executable, so `namespace { ... }` gives `Solution` internal linkage and prevents ODR collisions.

## Test Cases

```python
s = Solution()

# ---- Official examples ----
assert s.countDaysTogether("08-15", "08-18", "08-16", "08-19") == 3  # 08-16 ~ 08-18
assert s.countDaysTogether("10-01", "10-31", "11-01", "12-31") == 0  # Adjacent months, no overlap

# ---- Identical intervals ----
assert s.countDaysTogether("01-01", "12-31", "01-01", "12-31") == 365  # Full non-leap year

# ---- Containment ----
assert s.countDaysTogether("01-01", "12-31", "02-10", "03-10") == 29  # Bob contained: 19 days in Feb + 10 in Mar
assert s.countDaysTogether("06-01", "06-10", "01-01", "12-31") == 10  # Alice contained

# ---- Partial overlap ----
assert s.countDaysTogether("08-15", "09-10", "09-01", "09-20") == 10  # Alice first, cross-month 09-01 ~ 09-10
assert s.countDaysTogether("03-05", "03-12", "03-01", "03-08") == 4  # Bob first, overlap 03-05 ~ 03-08

# ---- Disjoint (adjacent left / right) ----
assert s.countDaysTogether("01-01", "01-10", "01-11", "01-20") == 0  # Alice leaves first
assert s.countDaysTogether("12-20", "12-31", "01-01", "12-19") == 0  # Bob leaves first

# ---- Single-day / single-point boundaries ----
assert s.countDaysTogether("02-25", "02-28", "02-28", "03-05") == 1  # Shares only 02-28 (non-leap year)
assert s.countDaysTogether("01-01", "01-01", "01-01", "01-01") == 1  # Both arrive and leave on the same day
assert s.countDaysTogether("05-05", "05-05", "05-06", "05-06") == 0  # Disjoint single-day trips
assert s.countDaysTogether("05-05", "05-05", "05-05", "05-20") == 1  # Single-day trip lands on endpoint
```

The cases are organized by interval relationship: identical intervals, containment in both directions, cross-month partial overlaps, adjacent non-overlapping intervals, and single-day boundaries. Key anchors include the full year `01-01 ~ 12-31` returning `365` (pinning down the non-leap total), the `02-28` boundary (verifying 28 days in February), and the `leaveAlice == arriveBob` single-point overlap returning `1` (catching any missing `+1`).

The C++ Google Test suite covers the same anchors (official examples, full year `365`, cross-month partial overlap, and a single-day trip inside the other's range)—4 out of 5 tests immediately failed red to expose the two `calDays` bugs described above:

```cpp
TEST(Daily, 2409) {
    Solution s;

    // Example 1: Alice [08-15, 08-18], Bob [08-16, 08-19], 3 overlapping days
    EXPECT_EQ(s.countDaysTogether("08-15", "08-18", "08-16", "08-19"), 3);

    // Example 2: disjoint intervals, 0 overlapping days
    EXPECT_EQ(s.countDaysTogether("10-01", "10-31", "11-01", "12-31"), 0);

    // Edge: identical full-year intervals, 365 overlapping days (non-leap year)
    EXPECT_EQ(s.countDaysTogether("01-01", "12-31", "01-01", "12-31"), 365);

    // Edge: partial overlap, Alice [09-01, 10-19] Bob [09-22, 10-12], 21 overlapping days
    EXPECT_EQ(s.countDaysTogether("09-01", "10-19", "09-22", "10-12"), 21);

    // Edge: Alice stays only one day inside Bob's interval, 1 overlapping day
    EXPECT_EQ(s.countDaysTogether("05-10", "05-10", "05-10", "05-20"), 1);
}
```

## Summary

- Zero-padded `"MM-DD"` strings sort in chronological order, but converting to "day of the year" first makes arithmetic clean and reliable;
- Remember `+1` for closed-interval intersection length, which is equivalent to `max(0, ...)` when handling disjoint intervals;
- Anchoring tests with `365`, `02-28`, and single-day overlap immediately caught both early bugs (off-by-one month loop and missing `+1`), as well as the C++ `substr(2, 2)` + `stoi` negative-day pitfall—boundary tests first beat eyeballing every time.
