## Real-life intuition
Socho ek bahut moti kitab hai. Kisi topic ko dhundhne ke liye har page padhna (full scan) ya index mein topic dekhkar seedha us page tak pahunchna (index lookup) possible hai. Database index bhi ek extra data structure hai, jo matching rows ko efficiently locate karne mein help karta hai. Relational databases mein B-tree/B+ tree style indexes commonly use hote hain; har index hash ya tree hi ho, aisa nahi.

Example: users table mein 1 crore rows hain:
```sql
SELECT * FROM users WHERE email = 'abc@gmail.com';
```
Email par suitable index na ho toh bahut rows scan karni pad sakti hain. Email par unique index ho toh database matching row tak efficiently pahunch sakta hai.

## Primary, unique, normal aur composite
- Primary key: table mein ek primary key constraint; ek ya multiple columns ho sakte hain. Unique + NOT NULL identity hoti hai.
- Unique index: repeated non-null values ko rokta hai (NULL behavior database-specific). Ek table mein multiple unique indexes ho sakte hain, jaise email aur phone.
- Normal/non-unique index: repeated values allowed, jaise city.
- Composite index: do ya zyada columns ka combined index, jaise (city, status). Ye unique ya non-unique dono ho sakta hai. Isliye primary aur composite sirf do exclusive types nahi hain.

## Reads fast, writes costlier — kyun?
Index ki entries ko store karna padta hai; isliye extra disk space aur cache/memory pressure ho sakta hai. Insert mein nayi entry, delete mein removal, aur indexed column update hone par index maintenance hoti hai. Jitne zyada indexes, utna potential maintenance overhead. Har update har index ko badalta hai, aisa zaroori nahi.
Interview answer: “An index is an additional data structure that accelerates reads at the cost of storage and write maintenance. I choose indexes based on actual query patterns, not on every column.”