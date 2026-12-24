### Merge Sorted Array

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

Ans: 
Time Complexity: O(m+n)
The `while` loop runs until `nidx < 0`. Therefore, the total number of iterations is at most \(m+n\).

Space Complexity: O(1)
The merge solution uses O(1) auxiliary space because it modifies the existing array instead of creating another array.

### Valid Palindrome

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

Ans: 
Time Complexity:
1. `s.toLowerCase()` — takes O(n) time because it processes the string.
    
2. `replaceAll("[^a-z0-9]", "")` — takes O(n) time to process the string and remove non-alphanumeric characters.
    
3. The `while` loop — compares characters from both ends, processing at most half the string, which is O(n).
    

Combining these operations:

\[ O(n) + O(n) + O(n) = O(n) \]

**Time Complexity: O(n)**

Space Complexity:
toLowerCase() and replaceAll() both create a new string. Therefore, additional memory grows proportionally to the input length.

**Space Complexity: O(n)**
