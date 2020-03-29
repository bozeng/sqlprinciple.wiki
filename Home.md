# Top 10 SQL Principle

### **1. Not select***
### **2. Try to limit the return numbers of records using Limit**
    select user_name, user_id from users where user_name = 'patrick' limit 1;
### **3. Try to not use OR in where clause, using UNION or range comparsion like > or <**
    bad: select user_name, user_id from users where user_status =0 or user_status = 1;
    good: select user_name, user_id from users where user_status>1;
### **4. Use like 'abc%' not '%abc' and '%abc%'**
    bad: select user_id from users where user_name like '%patrick%'; -- miss index of user_name
    good: select user_id from users where user_name like 'patrick%'; -- this will hit index of user_name
### **5. Do not put any internal function on columns**
    bad: select user_name from users where date_formate(birth_day, '%Y-%m') = '2001-12';
    good: select user_name from users where birth_day >= '2001-12-01' and birth_day <='2001-12-31';
### **6. Do not use negative clause like !=, <>, not in / not exists, using > or < , union**
    bad: select user_name from users where user_status != 2;
    good: select user_name from users where user_status <2 union
         select user_name from users where user_status>2;
### **7. Try to not use distinct, especially distinct***
    bad: select distinct * from users;
    good: select distinct user_name from users;
### **8. Do not use union all, using union instead**
    bad: select user_id from users where user_id = 1 
        union 
        select user_id from users where age = 10;
    good: select user_id from users where user_id =1
        union all
        select user_id from users where age = 10;
### **9. Using varchar(nvarchar) instead of char(nchar)**
### **10. Avoid to create index on columns that can't distingush records much, composite index can be hit when column order is the same within composite index**
    create composite index on (user_name, password) of users table,
    good: select user_name, user_id from users where user_name = ? and password = ?;
          select user_name, user_id from users where password = ? and user_name = ?;
          select user_name, user_id from users where user_name = ?;
    bad: select user_name, user_id from users where password = ? -- can not hit the index