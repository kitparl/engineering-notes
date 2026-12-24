## Tera exact example: city + email
```sql
SELECT * FROM users
WHERE city = 'Bengaluru' AND email = 'abc@gmail.com';
```
Email unique index hai toh at most ek matching row milegi. City filter karna cheap hai. Composite (city, email) add karne se is exact query mein usually bahut little additional benefit milega, kyunki email already highly selective hai. Composite kabhi covering lookup ya different query pattern mein useful ho sakta hai; bina measure kiye create mat karo.

## Jab composite genuinely helpful hai
1 crore users; Bengaluru ke 1 lakh users, unmein 50,000 ACTIVE (illustrative data).
```sql
SELECT * FROM users
WHERE city = 'Bengaluru' AND status = 'ACTIVE';
```
Separate city index se 1 lakh candidates laa kar status filter ho sakta hai. Status index se 50 lakh active candidates mil sakte hain, so city likely more selective. Optimizer index combine kar sakta hai ya doosra plan choose kar sakta hai.

```sql
CREATE INDEX idx_city_status ON users(city, status);
```
Composite B-tree mein pehle city group, phir us city ke andar status sorted hota hai. Database zyada directly Bengaluru + ACTIVE ke 50,000 matching index entries tak pahunch sakta hai. Ye actual page reads/time ka claim nahi hai; plan data aur engine par depend karta hai.

## Leftmost prefix (kyun order matter karta hai?)
(city, status) B-tree mein city leading column hai.
- WHERE city='Bengaluru': generally efficiently usable.
- WHERE city='Bengaluru' AND status='ACTIVE': generally efficiently usable.
- WHERE status='ACTIVE' alone: usually efficient leading-key lookup nahi; skip-scan/other plans kuch engines mein possible hain.
WHERE mein conditions ka textual order matter nahi karta; index definition mein columns ka order matter karta hai. (city, email) city-only queries support kar sakta hai, email-only ke liye independent unique email index useful rehta hai.

## Decision
Frequent multi-column queries, meaningful selectivity, relevant ORDER BY, ya covering access ke liye composite consider karo. Extra storage/write overhead, index order aur redundant indexes bhi evaluate karo. Separate indexes independent filters ke liye flexible hain. Unique(email) ko composite unique(city,email) se replace mat karo agar email globally unique hona chahiye: woh alag constraint hai. EXPLAIN aur measured workload se decision lo.