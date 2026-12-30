**Time complexity**

- A fixed number of basic operations (arithmetic, array indexing, average hash map lookup) is O(1).
- A loop over the input is O(n). Loops one after another _add_, and nested loops _multiply_.
- Halving the search space each step, as in binary search, is O(log n).
- Sorting with a built-in sort is typically O(n log n).
- For recursion, estimate (number of calls) × (work per call). Branching twice at depth `n` can give O(2ⁿ).

Then simplify by dropping constants and smaller terms, so 3n² + 5n + 10 becomes O(n²). Keep separate inputs separate: looping over two different arrays is O(n + m), or O(n × m) if nested.

**Space complexity**

Count the _extra_ memory that grows with the input: new arrays, hash maps, sets and the recursion call stack. A few variables is O(1). The input itself usually isn't counted.

**Example: Two Sum**

python

```python
def two_sum(nums, target):
    seen = {}
    for i, x in enumerate(nums):      # runs up to n times
        if target - x in seen:        # O(1) average
            return [seen[target - x], i]
        seen[x] = i                   # stores up to n entries
```

Time is O(n) × O(1) = **O(n)**, and space is **O(n)** for the hash map. A brute-force nested loop would be O(n²) time but O(1) space.

**Watch for hidden costs.** In Python, `x in some_list`, slicing like `arr[1:]` and `list.pop(0)` are all O(n), even though each is one line.

Also, nested loops aren't always O(n²). In a sliding window, if the inner pointer only moves forward, it takes at most `n` steps _in total_, so the whole thing is O(n).

### Merge Sorted Array
1. What is the time-space complexity of this algorithm?
```
class Solution {
    public void merge(int[] nums1, int m, int[] nums2, int n) {
        int midx = m - 1;
        int nidx = n - 1;
        int right = m + n - 1;

        while (nidx >= 0) {
            if (midx >= 0 && nums1[midx] > nums2[nidx]) {
                nums1[right] = nums1[midx];
                midx--;
            } else {
                nums1[right] = nums2[nidx];
                nidx--;
            }
            right--;
        }        
    }
}
```
 
**Time Complexity: O(m+n)**
The `while` loop runs until `nidx < 0`. Therefore, the total number of iterations is at most \(m+n\).

**Space Complexity: O(1)**
The merge solution uses O(1) auxiliary space because it modifies the existing array instead of creating another array.

### Valid Palindrome
2. What is the time-space complexity of this algorithm?
```
class Solution {
    public boolean isPalindrome(String s) {
        s = s.toLowerCase().replaceAll("[^a-z0-9]", "");
        int left = 0;
        int right = s.length() - 1;

        while (left < right) {
            if (s.charAt(left) != s.charAt(right)) {
                return false;
            }
            left++;
            right--;
        }
        return true;        
    }
}
```
**Time Complexity: O(n)**
1. `s.toLowerCase()` — takes O(n) time because it processes the string.
    
2. `replaceAll("[^a-z0-9]", "")` — takes O(n) time to process the string and remove non-alphanumeric characters.
    
3. The `while` loop — compares characters from both ends, processing at most half the string, which is O(n).
    
Combining these operations:

\[ O(n) + O(n) + O(n) = O(n) \]

**Space Complexity: O(n)**
`toLowerCase()` and `replaceAll()` both create a new string. Therefore, additional memory grows proportionally to the input length.


### Minimum Size Subarray Sum
```
class Solution {  
public int minSubArrayLen(int target, int[] nums) {  
int minLen = Integer.MAX_VALUE;  
int left = 0;  
int curSum = 0;

for (int right = 0; right < nums.length; right++) {  
curSum += nums[right];

while (curSum >= target) {  
if (right - left + 1 < minLen) {  
minLen = right - left + 1;  
}  
curSum -= nums[left];  
left++;  
}  
}

return minLen != Integer.MAX_VALUE ? minLen : 0;  
}  
}
```

**Time Complexity: O(n)**

**Space Complexity: O(1)**