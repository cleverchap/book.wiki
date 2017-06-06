```sql
create table phonebook (id integer, name varchar, sex varchar, address varchar);
insert into phonebook values (1, "1", "1", "001");
insert into phonebook values (2, "1", "1", "002");
insert into phonebook values (3, "1", "1", "003");
insert into phonebook values (4, "1", "1", "004");

select * from phonebook where id in (select max(id) from phonebook group by name, sex);
```