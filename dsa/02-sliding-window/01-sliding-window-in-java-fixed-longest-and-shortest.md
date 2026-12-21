## 30-second revision

**Fixed window** mein size K diya hota hai. **Variable window** mein condition di hoti hai. Dono mein elements contiguous hain, beech ka element skip nahi kar sakte.

| Problem | Kab shrink karna hai? | Answer kab update hoga? |
|---|---|---|
| Fixed size K, maximum sum | Size K se bada ho | Size K par |
| Longest, sum ≤ K | Jab tak sum > K | Shrink ke baad, while ke bahar |
| Shortest, sum ≥ target | Jab tak sum ≥ target | Har removal se pehle, while ke andar |

Neeche ke sum-based dynamic examples mein elements non-negative hain, K ≥ 0 aur target > 0 hai. K aur target yahan sum ke limits hain.

## 1. Fixed size • Maximum sum of K elements

`[2, 1, 5, 1, 3, 2]`, K = 3. Pehla sum 8 hai. Agli window mein 2 nikla aur 1 aaya, toh 8 − 2 + 1 = 7. Saare sums 8, 7, 9, 6 hain. **Best window [5, 1, 3] ka sum 9 hai.**

```java
static long maxSum(int[] a, int k) {
    if (k < 1 || k > a.length) throw new IllegalArgumentException();
    long sum = 0;
    for (int i = 0; i < k; i++) sum += a[i];
    long best = sum;
    for (int right = k; right < a.length; right++) {
        sum -= a[right - k];
        sum += a[right];
        best = Math.max(best, sum);
    }
    return best;
}
```

`right - k` outgoing element ka index hai. Pehli window ka sum hi initial best rakho. Agar saare numbers negative hain toh 0 galat answer dega.

## 2. Variable size • Longest subarray with sum ≤ K

Soch ki ₹7 ka budget hai. Consecutive items mein se maximum kitne le sakta hai? Right se item jodo. Budget cross ho toh left se tab tak hatao jab tak budget mein wapas na aa jao.

**Input** `[2, 1, 5, 1, 3, 2]`, K = 7. Dono pointers inclusive hain. Isliye index 1 se 3 tak length 3 − 1 + 1 = 3 hai.

| right | Add ke baad sum | Left se kya hata? | Valid window | Best length |
|---|---|---|---|---|
| 0 | 2 | — | [2] | 1 |
| 1 | 3 | — | [2, 1] | 2 |
| 2 | 8 | 2 → sum 6 | [1, 5] | 2 |
| 3 | 7 | — | [1, 5, 1] | 3 |
| 4 | 10 | 1 → 9, phir 5 → 4 | [1, 3] | 3 |
| 5 | 6 | — | [1, 3, 2] | 3 |

**Why while?** Right = 4 par pehla removal sum ko 9 tak laata hai. Window abhi bhi invalid hai. Doosra removal zaroori hai. Right isi dauraan fixed rehta hai.

```java
static int longestAtMost(int[] a, long k) {
    int left = 0, best = 0;
    long sum = 0;
    for (int right = 0; right < a.length; right++) {
        sum += a[right];
        while (sum > k) {
            sum -= a[left];
            left++;
        }
        best = Math.max(best, right - left + 1);
    }
    return best;
}
```

**Answer bahar kyun?** Shrink ke baad is right par end hone wali sabse lambi valid window milti hai. Aur shrink karne se length kam hogi. Koi valid non-empty window na mile toh answer 0 hai.

## 3. Variable size • Shortest subarray with sum ≥ target

Ab minimum kitne consecutive items se ₹7 ka target hit hoga? Target milte hi length record karo. Phir left item hata kar dekho ki chhoti window bhi kaam karti hai kya.

**Input** `[2, 3, 1, 2, 4, 3]`, target = 7.

| right | Add ke baad | Removal se pehle valid windows | Shrink ke baad | Best length |
|---|---|---|---|---|
| 0–2 | Sum 2, 5, 6 | Abhi koi nahi | [2, 3, 1] | — |
| 3 | Sum 8 | [2, 3, 1, 2] → 4 | [3, 1, 2] | 4 |
| 4 | Sum 10 | [3, 1, 2, 4] → 4, [1, 2, 4] → 3 | [2, 4] | 3 |
| 5 | Sum 9 | [2, 4, 3] → 3, [4, 3] → 2 | [3] | 2 |

```java
static int shortestAtLeast(int[] a, long target) {
    int left = 0, best = Integer.MAX_VALUE;
    long sum = 0;
    for (int right = 0; right < a.length; right++) {
        sum += a[right];
        while (sum >= target) {
            best = Math.min(best, right - left + 1);
            sum -= a[left];
            left++;
        }
    }
    return best == Integer.MAX_VALUE ? 0 : best;
}
```

**Answer andar kyun?** Last step mein [4, 3] ka sum exactly 7 hai. Pehle length 2 save karo. 4 nikaalte hi [3] bachta hai, jo invalid hai. Loop ke bahar update karoge toh valid answer miss ho jayega.

## Interview checks

- **Time O(n), extra space O(1)** in teeno examples mein. Right aur left dono sirf aage badhte hain. Har element ek baar enter aur maximum ek baar exit karta hai.
- **Equality** ko dhyan se padho. Sum 7 dono examples mein valid hai. Longest mein 7 par rukna hai, shortest mein 7 par answer save karke aur shrink karna hai.
- **Negative numbers** ke saath dynamic sum rule fail ho sakta hai. [5, −3], K = 3 mein 5 ko turant hata diya toh valid [5, −3] miss ho jayega. Fixed-size sum phir bhi kaam karta hai.
- **Strings** mein sum ki jagah character frequencies rakh sakte ho. Longest substring without repeats mein duplicate aate hi left se shrink karo. "abba" ka answer 2 hai.

## Khud se dry run karo

1. [1, 2, 3, 4, 5], K = 8. Longest sum ≤ 8 mein 4 add karte hi left kitni baar move hoga?
2. [1, 2, 3, 4, 5], target = 8. Shortest sum ≥ 8 ki window kya hogi?
3. [1, 2], target = 5. Shortest ka return value kya hai?

**Answers**  
1. Do baar. Sum 10 → 9 → 7. Window [3, 4] bachi, overall best [1, 2, 3] ki length 3 hai.  
2. [4, 5], length 2.  
3. 0, kyunki target kabhi hit nahi hua.