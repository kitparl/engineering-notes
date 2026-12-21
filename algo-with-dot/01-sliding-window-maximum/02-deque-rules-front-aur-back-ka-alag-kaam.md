Har naye index `i` par current window ka left edge `i - k + 1` hai.

1. **Front se expiry:** jo index left edge se pehle hai, use front se hatao, chahe uski value sabse badi ho.
2. **Back se comparison:** jab tak back ki value naye number se chhoti **ya barabar** hai, use pop karo. Ruko jab back par bada number mile ya deque khaali ho. Back wala kaam monotonic stack jaisa hai, par front se expiry ke liye deque chahiye. Equal ho toh naya index rakhna kaafi hai: value same hai aur woh baad mein expire hoga.
3. **Back par insert:** naya index hamesha back mein daalo.
4. **Full window ka max record karo:** `i >= k - 1` par front ki value answer mein likho. Deque mein sirf current candidates hain, pichhli windows ke answers nahi.

**Back-pop dry run:** Front `[9, 6, 4]` back. Naya 7: 4 hatao, 6 hatao, 9 par ruko, 7 add karo → `[9, 7]`. Ye sorting nahi hai. Deque pehle se decreasing hai; naya number sirf peeche ke bekaar candidates hataata hai.

**Expiry dry run:** `[8, 3, 2, 1]`, k = 3. Pehli full window par deque `[8, 3, 2]`, max 8. Jab 1 aaye, 8 ko **front** se hatao: bada hai par expired hai. 1 ko back par add karo → `[3, 2, 1]`, max 3.

**O(n) time:** har index ek baar push, zyada se zyada ek baar pop. **O(k) extra space**, output ko chhodkar.

## Har step ke peeche reason

- **Front se expired kyun?** Deque ke indices oldest se newest order mein hote hain: naya hamesha back par jaata hai. Isliye expired indices sirf front se shuru ho sakte hain. Example: jab [8, 3, 2] se [3, 2, 1] banta hai, 8 bhale sabse bada ho, ab woh answer mein count hi nahi ho sakta.
- **Back se chhote ya equal kyun?** Wahan newest bache hue candidates hain. Naya 7 milte hi 4 aur 6 permanently useless: 7 unse bada hai aur unke baad expire hoga. Equal value mein bhi naya candidate same max deta hai, lekin zyada der tak. 9 par rukte hain, kyunki 7 usse beat nahi karta; usse aage front ki taraf values aur badi hongi, toh wahan check karna bekaar hai.
- **Back mein insert kyun?** Naya index sabse recent hai; back isliye uski jagah hai. Chhote back candidates hatane ke baad values badi se chhoti bhi bani rehti hain.
- **Front se max kyun?** Front valid hai aur bache hue candidates mein sabse bada hai. Jo candidates pehle hataaye the, unko koi bada ya equal, newer candidate replace kar chuka tha. Isliye asli window mein koi bada number chhuta nahi hai.