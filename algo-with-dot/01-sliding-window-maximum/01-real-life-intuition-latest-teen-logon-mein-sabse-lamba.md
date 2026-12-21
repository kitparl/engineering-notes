Imagine log ek-ek karke line mein aate hain. Har baar bas latest teen log window mein hain. Deque poori line nahi rakhti, sirf possible tallest candidates.

**Naya banda lamba ho:** purana chhota banda kabhi tallest nahi banega. Naya banda lamba bhi hai aur baad mein window se niklega. Isliye purane chhote ko candidate list se hata sakte hain. **Naya banda chhota ho:** use back par rakho. Purana lamba banda pehle bahar ja sakta hai; tab naya chhota banda useful ho sakta hai.

Array **[2, 3, 5, 2]**, k = 3. Values se trace: `[2] → [3] → [5] → [5, 2]`. Pehli full window `[2, 3, 5]` aur doosri `[3, 5, 2]` ka max **5, 5**. Last step par purana 2 window se nikla, par deque mein woh pehle se nahi tha. Code mein values nahi, **indices** rakho, taaki purana 2 aur naya 2 alag pata chale.

## Ye sab kyun kar rahe hain?

Har window ko dobara scan karoge toh same log baar-baar check honge. Deque sirf un logon ko yaad rakhti hai jo abhi ya baad mein tallest ho sakte hain.

**Purana 2 permanently kyun hata?** Naya 3, 2 se lamba hai aur baad mein aaya hai. Ab jitni bhi future windows mein purana 2 bachega, unmein 3 bhi rahega. Purana 2 kisi answer ko badal hi nahi sakta. Use candidate list se hataya, actual window se nahi.

**Naya 2 kyun rakha?** 5 abhi lamba hai, par pehle aaya tha. Agar next heights 1 aur 1 hon, window [2, 1, 1] banegi. Ab naya 2 hi tallest hai. Use pehle hata dete toh answer galat ho jaata.