Maan lo `1 <= k <= nums.length`. Deque mein values nahi, indices rakho, taaki same number do baar aaye toh pata rahe kaunsa wala window se bahar gaya.

```java
import java.util.ArrayDeque;
import java.util.Deque;

class Solution {
    public int[] maxSlidingWindow(int[] nums, int k) {
        Deque<Integer> dq = new ArrayDeque<>();
        int[] result = new int[nums.length - k + 1];
        for (int i = 0; i < nums.length; i++) {
            int left = i - k + 1;
            while (!dq.isEmpty() && dq.peekFirst() < left) {
                dq.removeFirst();
            }
            while (!dq.isEmpty() && nums[dq.peekLast()] <= nums[i]) {
                dq.removeLast();
            }
            dq.addLast(i);
            if (left >= 0) result[left] = nums[dq.peekFirst()];
        }
        return result;
    }
}
```

**Khud try kar:** [2, 3, -1, 5, 7, 1], k = 4. Har step pe bol: kaun expire hua, kaun ab kabhi max nahi ho sakta, aur full window ka max kya hai? **Check:** answers [5, 7, 7]; last deque [7, 1].

**Aur kahan use hota hai?** Latest 5 minutes ka peak traffic ya highest temperature. Minimum chahiye toh comparison ulta. Rolling max-minus-min ke liye do deques. Next Greater Element mein back-pop ka idea similar hai, par expiry nahi hoti, isliye stack kaafi hai.