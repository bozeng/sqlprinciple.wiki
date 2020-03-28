Welcome to the sqlprinciple wiki!
1. Not select *
2. Try to limit the return numbers of records using Limit.
3. Try to not use OR in where clause, using UNION or range comparsion like > or <.
4. Use '**%' not '%**' or '%***%'
5. Not put any internal function on columns like select user_name from date_formate(birth_day, '%Y-%m') = '2001-12', use select user_name from birth_day >= '2001-12-01' and birth_day <='2001-12-31'
6. avoid using != <>, using > and <
7. avoid using distinct
8. avoid using union all, using union instead.
9. using varchar(nvarchar) to replace char(nchar)
10. avoid to using index on columns that can't distingush records, composite index can be hit when column order is the same within composite index.