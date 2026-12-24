## Case A — city non-indexed, email indexed
```sql
SELECT * FROM users
WHERE city = 'Bengaluru' AND email = 'abc@gmail.com';
```
Maan lo sirf email indexed aur unique hai. Optimizer email index se zero ya one matching row find kar sakta hai, phir us row ki city verify karega. WHERE mein city pehle likhne ka matlab city pehle execute hogi, aisa nahi. SQL declarative hai; optimizer access path choose karta hai.
Non-indexed city ka direct index lookup nahi ho sakta kyunki city index hai hi nahi. Agar indexed predicate expensive hai toh full scan bhi possible hai.

## Case B — city aur email ke separate indexes
```sql
CREATE INDEX idx_city ON users(city);
CREATE UNIQUE INDEX idx_email ON users(email);
```
Ab dono indexes independent hain. Same query mein email unique hai, isliye email index se maximum ek matching non-null email row milti hai. Phir city check. Dono indexes use karna necessary nahi.

Agar dono columns individually unique hain (email aur phone) toh normally ek unique lookup hi sufficient hai, doosri condition verify karenge. Primary key ek hoti hai, unique indexes multiple ho sakte hain.

## Kya DB dono independent indexes use kar sakta hai?
Haan, kuch databases cost-effective ho toh combine karte hain (MySQL/MariaDB index merge; PostgreSQL bitmap AND). Lekin guaranteed nahi. Agar dono weakly selective hain, full scan bhi possible. Index order SQL WHERE condition order se nahi, optimizer ke plan se decide hota hai.