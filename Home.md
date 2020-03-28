Welcome to the sqlprinciple wiki!

1. Not select
2. Try to limit the return numbers of records using Limit.
3. Try to not use OR in where clause, using UNION or range comparsion like > or <.
4. Use like '***%' not '%***' and '%****%'
5. Do not put any internal function on columns like select user_name from date_formate(birth_day, '%Y-%m') = '2001-12', use select user_name from birth_day >= '2001-12-01' and birth_day <='2001-12-31'
6. Do not using != <>, using > and <
7. Try to not use distinct
8. Do not using union all, using union instead.
9. Using varchar(nvarchar) instead of char(nchar)
10. Avoid to using index on columns that can't distingush records, composite index can be hit when column order is the same within composite index.