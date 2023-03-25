# SQL Questions - Basic

**1. What is a DUAL table and why do we need it?**
**A.** DUAL table is a special one-row table present by default in all oracle database installations. 
It is used to select a pseudo columns such as sysdate or user.
It can be used to perform calculations.
It can be used as Sequence generator.

**2. How many columns and rows are present in the DUAL table or Select count(1) from dual;?**
**A.**  1 Row and 1 Column

**3. Can we insert rows in the Dual table?**
**A.** Yes

**4. Can we create a table based on an existing table? 
OR
What is the easiest way to backup a table?**
**A.** Using CTAS or create table as.

**5. Can we drop all the columns from table?**
**A.** No

**6. What are pseudo columns?**
**A.** Same as regular columns but not stored in a table.
You can select from pseudo columns but not insert, update or delete their values. Ex: sysdate, Rowid, RowNum, Currval, NextVal.

**7. What is the difference between count(1) and count(*)?**
**A.** They are the same.
They incur the same amount of work.
They take the same amount of resources.

**8. What is the difference between IN and = operators?**
**A.** 

**9. Max Value IN operator can take?**
**A.** 999

**10. Difference between 'having' and 'where' clauses?**
**A.** having - used after aggregation. where - used before aggregation.

**11. Define 'Delete' & 'Truncate'**
**A.** Delete:
Selectively removes rows using where clause
You can rollback or commit
Truncate:
Removes all rows from the table.
Cannot rollback
Faster
No undo log maintained
It doesn't affect any table's indexes, triggers or dependencies
Cannot use where clause

**12. Can we delete from more than one table simultaneously?**
**A.** Yes.
Delete table1, table2 from table1 inner join table2 where table1.id=table2.id and table2.id = table3.id

**13. How to delete duplicate rows?**
**A.** By using rowid
Delete from department d1 where d1.rowid > (select min(d2.rowid) from department d2 where d1.dept_id = d2.dept_id and d1.dept_name = d2.deptname and d1.branch = d2.branch)

**14. JOINS:**
**1. Inner Join:**
**2. Left Outer Join:**
**3. Right Outer Join:**
**4. Full Outer Join:**
Returns all rows from the left table and right table with nulls in place where the join condition is not met

**15. What is a self join and give an example?**
**A.** A join in which a table is joined with itself. Uses alias.

**16. What happens when a join condition is missed?**
**A.** It performs a Cartesian join (also called as cross join). Each row in the first table is paired with all the rows in the second table. If first table has 10 rows and second table has 5 rows, totally 10*5=50 rows are displayed.
Select * from sales s, customer c;

**17. Which is faster among left outer join and right outer join?**
**A.** There is no difference. It should not really matter to the database engine.