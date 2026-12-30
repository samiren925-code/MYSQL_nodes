SQL学习

1. 使用数据库

```sql
use sql_store;

select customer_id
from customers
-- where customer_id = 1
-- order by first_name
```

### 第二章，选择子句

**2.1 select子句**

```sql
select 
  first_name,
  last_name,
  points, // 字段名
  (points+10)*100 as discount_factor // 表达式 
  distinct state // 去除重复的
from customers

其中as是取别名：(points+10)*100名叫discount_factor
```

​	**2.2  where子句  --  筛选**

//   >, >=, <, <=, =, !=, <>

```sql
from orders
where order_date >= '2019-01-01'
```

​	**2.3  AND, OR, NOT运算符**

AND运算符优先级最高，

```sql
select *
from customers
where birth_date >= '1990-01-01' or points > 1000 and state = 'VA'
-- where birth_date >= '1990-01-01' or (points > 1000 and state = 'VA')
-- where NOT birth_date >= '1990-01-01' or (points > 1000 and state = 'VA')
因为and优先级高，所以and连接的先执行
```

**IN运算符**    **NOT IN运算符**

判断某个字段的值是不是括号里面的其中一个值

```sql
select *
from customers
where state in ('VA', 'FL', 'GA')
```

**between运算符**

```sql
select *
from customers
where points between 1000 and 3000
```

**LIKE运算符**

%表示任意字符数

_表示单字符

```sql
select *
from customers
where last_name LIKE 'b%'
```

**REGEXP运算符**  --  正则表达式

```sql
select *
from customers
where last_name REGEXP '^field$' 
-- ^表示开头 $表示结尾 |表示或者 []表示匹配任意在括号里列举的单字符 eg:[a-h]e,表示ae,be,ce...he都可以
select *
from customers
where last_name REGEXP 'field|mac|rose' // 包含field或者mac或者rose
```

```sql
-- 第一个练习
select *
from customers
where first_name REGEXP 'ELKA|AMBUR'
-- 第二个练习
select *
from customers
where last_name REGEXP 'EY$|ON$'
-- 第三个练习
select *
from customers
where last_name REGEXP '^MY|SE'
-- 第四个练习
select *
from customers
where last_name REGEXP 'b[ru]'
```

**IS NULL运算符**

搜索缺失了属性的记录

```sql
select *
from orders
where shipped_date IS NULL
```

**ORDER BY子句**

调整排序 -- 升序降序

```sql
select first_name, last_name, 10 as points
from customers
order by first_name desc 或者  order by 1, 2 ->这个是列设置排，不过不建议使用
```

练习

```sql
select * , quantity*unit_price as total_price
from order_items
where order_id = 2
ORDER BY quantity*unit_price ASC
```

**limit子句**

限定查询返回的记录

eg,获取前三个顾客的记录

```sql
select *
from customers
Limit 3
```

eg,对于分页要拿到数据，跳过前六条，获取第三条

```sql
select *
from customers
Limit 6,3
```

练习

```sql
select *
from customers
order by points desc
Limit 3
```

子句顺序不能乱，如下：

where

order by

limit

### 第三章

3.1 内连接

```sql
select order_id, o.customer_id, first_name, last_name
from orders o
join customers c
  on o.customer_id = c.customer_id
```

练习

```sql
SELECT oi.product_id, quantity, oi.unit_price, p.name
FROM order_items oi
JOIN products p
  ON oi.product_id = p.product_id
```

3.2 跨数据库连接

