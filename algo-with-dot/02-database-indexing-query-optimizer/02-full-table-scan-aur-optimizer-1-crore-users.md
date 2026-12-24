## Scenario
Users mein 1 crore rows hain: 50 lakh ACTIVE, 50 lakh INACTIVE. Status par index hai.
```sql
SELECT * FROM users WHERE status = 'ACTIVE';
```
Index hone ka matlab ye nahi ki DB hamesha index hi use karega. Is query ko 50 lakh rows chahiye. Index se pointers/keys dhundhkar itni rows fetch karna kabhi-kabhi sequentially table padhne se mehenga hota hai. Isliye full scan reasonable choice ho sakta hai.

## Kaun decide karta hai?
Query optimizer multiple execution plans ki estimated cost compare karta hai:
- total table rows, distinct values (cardinality), value distribution/statistics;
- predicate kitni rows match karega (selectivity; few rows = highly selective);
- index structure, requested columns, row size, cache aur I/O costs.
Optimizer estimated cheapest plan select karta hai; data distribution change hone par plan badal sakta hai. Fixed universal “50% par full scan” threshold nahi hai.

## Full scan aur kab?
Small table, bahut common value, query large fraction return kare, ya predicate normal index ke liye usable na ho (e.g. column par function bina corresponding expression index, leading wildcard). Rare status agar sirf 100 rows mein hai toh status index useful ho sakta hai. Covering index (query ke required columns index mein hi available) cost ko change kar sakta hai.

## Why distinct values alone enough nahi?
Distinct count high hone se equality lookup often selective hota hai; par particular value ka distribution important hai. 2 distinct values mein bhi 99.99% ACTIVE aur 0.01% INACTIVE ho sakte hain. INACTIVE lookup highly selective hoga. EXPLAIN se actual chosen plan check karo.