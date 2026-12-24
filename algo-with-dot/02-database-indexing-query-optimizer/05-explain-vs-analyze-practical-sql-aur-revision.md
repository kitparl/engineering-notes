## EXPLAIN — plan kya hai?
```sql
EXPLAIN SELECT * FROM users
WHERE city = 'Bengaluru' AND email = 'abc@gmail.com';
```
Normally query result execute karke nahi laata; optimizer ka estimated access plan dikhata hai. MySQL/MariaDB output mein possible_keys (candidate indexes), key (chosen index), type (access method; ALL = full table scan), rows (estimated examined rows) aur filtered (estimated percentage surviving filter) dekho. PostgreSQL mein Seq Scan / Index Scan / Bitmap Scan aur estimated costs/rows dikhte hain.

## Actual execution — kya sach mein hua?
MySQL 8.0.18+ / PostgreSQL:
```sql
EXPLAIN ANALYZE SELECT * FROM users
WHERE city = 'Bengaluru' AND email = 'abc@gmail.com';
```
MariaDB:
```sql
ANALYZE SELECT * FROM users
WHERE city = 'Bengaluru' AND email = 'abc@gmail.com';
ANALYZE FORMAT=JSON SELECT * FROM users
WHERE city = 'Bengaluru' AND email = 'abc@gmail.com';
```
MariaDB tabular ANALYZE mein r_rows/r_filtered actual stats hain; JSON mein detailed timings available. MySQL/Postgres mein actual timing, rows aur loops dekh sakte ho. Estimated aur actual rows compare karo; huge difference outdated stats/skew ya estimate problem ka clue ho sakta hai.
Caution: actual execution hoti hai, production mein expensive SELECT bhi load create kar sakti hai. Data-changing statements ko supported engine mein ANALYZE ke saath run karna side effects kar sakta hai. Test environment/read-only query first.

## ANALYZE TABLE alag hai
```sql
-- MariaDB / MySQL
ANALYZE TABLE users;
-- PostgreSQL
ANALYZE users;
```
Ye table statistics refresh karta hai taaki optimizer correct estimates aur better access plan choose kar sake. Query execution timing inspect karne wala EXPLAIN ANALYZE isse different hai. Large production table par maintenance impact check karo.

## Interview rapid revision
Q: Index hone ke baad full scan kyun? A: Optimizer ka estimated cheaper plan, e.g. 50 lakh rows return karni hain.
Q: WHERE mein non-indexed column first hai? A: Textual order access path decide nahi karta.
Q: Separate unique email aur city index vs composite? A: Email lookup already one row; composite ka incremental benefit low.
Q: Composite kab? A: Common compound predicates, jaise city + status, jo fewer candidates target karein.
Q: EXPLAIN vs actual ANALYZE? A: Estimated plan vs execution statistics. ANALYZE TABLE stats refresh hai.
Practice: Test DB mein synthetic users table banao, indexes ke saath/bina same SELECT ka plan compare karo. Real timing measure karo; hypothetical numbers ko benchmark mat samjho.

References: [MariaDB EXPLAIN](https://mariadb.com/docs/server/reference/sql-statements/administrative-sql-statements/analyze-and-explain-statements/explain), [MariaDB ANALYZE](https://mariadb.com/docs/server/reference/sql-statements/administrative-sql-statements/analyze-and-explain-statements/analyze-statement), [MariaDB ANALYZE TABLE](https://mariadb.com/docs/server/reference/sql-statements/table-statements/analyze-table), [PostgreSQL execution plans](https://www.postgresql.org/docs/current/using-explain.html).