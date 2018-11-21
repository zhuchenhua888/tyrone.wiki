### RDBMS 指的是关系型数据库管理系统。
RDBMS 是 SQL 的基础，同样也是所有现代数据库系统的基础，比如 MS SQL Server, IBM DB2, Oracle, MySQL 以及 Microsoft Access。

### SQL Select
可以把 SQL 分为两个部分：数据操作语言 (DML) 和 数据定义语言 (DDL)。

- 查询和更新指令构成了 SQL 的 DML 部分：
SELECT - 从数据库表中获取数据
UPDATE - 更新数据库表中的数据
DELETE - 从数据库表中删除数据
INSERT INTO - 向数据库表中插入数据

- SQL 中最重要的 DDL 语句:
CREATE DATABASE - 创建新数据库
ALTER DATABASE - 修改数据库
CREATE TABLE - 创建新表
ALTER TABLE - 变更（改变）数据库表
DROP TABLE - 删除表
CREATE INDEX - 创建索引（搜索键）
DROP INDEX - 删除索引

### 关键词 DISTINCT 用于返回唯一不同的值。
`SELECT DISTINCT 列名称 FROM 表名称`

### WHERE 子句
如需有条件地从表中选取数据，可将 WHERE 子句添加到 SELECT 语句。
SELECT 列名称 FROM 表名称 WHERE 列 运算符 值
`SELECT * FROM Persons WHERE City='Beijing'`
|操作符|描述|
|=	|等于|
|<>	|不等于|
|>	|大于|
|<	|小于|
|>=	|大于等于|
|<=	|小于等于|
|BETWEEN	|在某个范围内|
|LIKE	|搜索某种模式|

### 引号的使用
请注意，我们在例子中的条件值周围使用的是单引号。
SQL 使用单引号来环绕**文本值**（大部分数据库系统也接受双引号）。如果是**数值**，请不要使用引号。

### AND 和 OR 运算符
AND 和 OR 可在 WHERE 子语句中把两个或多个条件结合起来。
如果第一个条件和第二个条件都成立，则 AND 运算符显示一条记录。
如果第一个条件和第二个条件中只要有一个成立，则 OR 运算符显示一条记录。
`SELECT * FROM Persons WHERE FirstName='Thomas' AND LastName='Carter'`
`SELECT * FROM Persons WHERE firstname='Thomas' OR lastname='Carter'`

### ORDER BY 语句
ORDER BY 语句用于根据指定的列对结果集进行排序。
ORDER BY 语句默认按照升序对记录进行排序。
如果您希望按照降序对记录进行排序，可以使用 DESC 关键字。
`SELECT Company, OrderNumber FROM Orders ORDER BY Company`
`SELECT Company, OrderNumber FROM Orders ORDER BY Company, OrderNumber`
`SELECT Company, OrderNumber FROM Orders ORDER BY Company DESC`
以逆字母顺序显示公司名称，并以数字顺序显示顺序号：
`SELECT Company, OrderNumber FROM Orders ORDER BY Company DESC, OrderNumber ASC`

### INSERT INTO 语句
INSERT INTO 语句用于向表格中插入新的行。
`INSERT INTO Persons VALUES ('Gates', 'Bill', 'Xuanwumen 10', 'Beijing')`
指定所要插入数据的列：
`INSERT INTO Persons (LastName, Address) VALUES ('Wilson', 'Champs-Elysees')`

### Update 语句
Update 语句用于修改表中的数据。
为 lastname 是 "Wilson" 的人添加 firstname：
`UPDATE Person SET FirstName = 'Fred' WHERE LastName = 'Wilson' `
修改地址（address），并添加城市名称（city）：
`UPDATE Person SET Address = 'Zhongshan 23', City = 'Nanjing' WHERE LastName = 'Wilson'`

### DELETE 语句
DELETE 语句用于删除表中的行。
删除所有行
可以在不删除表的情况下删除所有的行。这意味着表的结构、属性和索引都是完整的：
`DELETE FROM table_name`
或者：
`DELETE * FROM table_name`

### TOP 子句
TOP 子句用于规定要返回的记录的数目。
对于拥有数千条记录的大型表来说，TOP 子句是非常有用的。
注释：并非所有的数据库系统都支持 TOP 子句。

- SQL Server 的语法：
`SELECT TOP number|percent column_name(s) FROM table_name`
- MySQL 和 Oracle 中的 SQL SELECT TOP 是等价的
- MySQL 语法
`SELECT column_name(s) FROM table_name LIMIT number`
例子
`SELECT * FROM Persons LIMIT 5`
- Oracle 语法
`SELECT column_name(s) FROM table_name WHERE ROWNUM <= number`
例子
`SELECT * FROM Persons WHERE ROWNUM <= 5`
从上面的 "Persons" 表中选取 50% 的记录
`SELECT TOP 50 PERCENT * FROM Persons`

### LIKE 操作符
LIKE 操作符用于在 WHERE 子句中搜索列中的指定模式。
`SELECT column_name(s) FROM table_name WHERE column_name LIKE pattern`
`SELECT * FROM Persons WHERE City NOT LIKE '%lon%'`
提示："%" 可用于定义通配符（模式中缺少的字母）。

### SQL 通配符
在搜索数据库中的数据时，SQL 通配符可以替代一个或多个字符。
SQL 通配符必须与 LIKE 运算符一起使用。
在 SQL 中，可使用以下通配符：
|通配符|	描述|
|%|	替代一个或多个字符|
|_|	仅替代一个字符|
|[charlist]|	字符列中的任何单一字符|
|[^charlist]或者[!charlist]|不在字符列中的任何单一字符|
从上面的 "Persons" 表中选取居住的城市不以 "A" 或 "L" 或 "N" 开头的人：
`SELECT * FROM Persons WHERE City LIKE '[!ALN]%'`

### SQL IN
IN 操作符允许我们在 WHERE 子句中规定多个值。
`SELECT column_name(s) FROM table_name WHERE column_name IN (value1,value2,...)`
选取姓氏为 Adams 和 Carter 的人：
`SELECT * FROM Persons WHERE LastName IN ('Adams','Carter')`

### SQL BETWEEN
操作符 BETWEEN ... AND 会选取介于两个值之间的数据范围。这些值可以是数值、文本或者日期。
如需以字母顺序显示介于 "Adams"（包括）和 "Carter"（不包括）之间的人，请使用下面的 SQL：
`SELECT * FROM Persons WHERE LastName BETWEEN 'Adams' AND 'Carter'`
**重要事项**：不同的数据库对 BETWEEN...AND 操作符的处理方式是有差异的。某些数据库会列出介于 "Adams" 和 "Carter" 之间的人，但不包括 "Adams" 和 "Carter" ；某些数据库会列出介于 "Adams" 和 "Carter" 之间并包括 "Adams" 和 "Carter" 的人；而另一些数据库会列出介于 "Adams" 和 "Carter" 之间的人，包括 "Adams" ，但不包括 "Carter" 。
所以，请检查你的数据库是如何处理 BETWEEN....AND 操作符的！

### SQL Alias
- 表的 SQL Alias 语法
`SELECT column_name(s) FROM table_name AS alias_name`
- 列的 SQL Alias 语法
`SELECT column_name AS alias_name FROM table_name`
假设我们有两个表分别是："Persons" 和 "Product_Orders"。我们分别为它们指定别名 "p" 和 "po"。
现在，我们希望列出 "John Adams" 的所有定单。
```
SELECT po.OrderID, p.LastName, p.FirstName
FROM Persons AS p, Product_Orders AS po
WHERE p.LastName='Adams' AND p.FirstName='John'
```

### SQL join
Join 和 Key
有时为了得到完整的结果，我们需要从两个或更多的表中获取结果。我们就需要执行 join。

数据库中的表可通过键将彼此联系起来。主键（Primary Key）是一个列，在这个列中的每一行的值都是唯一的。在表中，每个主键的值都是唯一的。这样做的目的是在不重复每个表中的所有数据的情况下，把表间的数据交叉捆绑在一起。

```
SELECT Persons.LastName, Persons.FirstName, Orders.OrderNo
FROM Persons
INNER JOIN Orders
ON Persons.Id_P = Orders.Id_P
ORDER BY Persons.LastName
```

- INNER JOIN: 内连接,表中存在至少一个匹配 =JOIN
- JOIN: 如果表中有至少一个匹配，则返回行
- LEFT JOIN: 即使右表中没有匹配，也从左表返回所有的行
- RIGHT JOIN: 即使左表中没有匹配，也从右表返回所有的行
- FULL JOIN: 只要其中一个表中存在匹配，就返回行

### SQL UNION 操作符
UNION 操作符用于合并两个或多个 SELECT 语句的结果集。
请注意，UNION 内部的 SELECT 语句必须拥有相同数量的列。列也必须拥有相似的数据类型。同时，每条 SELECT 语句中的列的顺序必须相同。
```
SELECT column_name(s) FROM table_name1
UNION
SELECT column_name(s) FROM table_name2
```
**注释**：默认地，UNION 操作符选取不同的值。如果允许重复的值，请使用 UNION ALL。

### SQL SELECT INTO
SELECT INTO 语句从一个表中选取数据，然后把数据插入另一个表中。
SELECT INTO 语句常用于创建表的备份复件或者用于对记录进行存档。
SQL SELECT INTO 语法
您可以把所有的列插入新表：

SELECT *
INTO new_table_name [IN externaldatabase] 
FROM old_tablename
或者只把希望的列插入新表：

SELECT column_name(s)
INTO new_table_name [IN externaldatabase] 
FROM old_tablename
SQL SELECT INTO 实例 - 制作备份复件
下面的例子会制作 "Persons" 表的备份复件：

SELECT *
INTO Persons_backup
FROM Persons
IN 子句可用于向另一个数据库中拷贝表：

SELECT *
INTO Persons IN 'Backup.mdb'
FROM Persons
如果我们希望拷贝某些域，可以在 SELECT 语句后列出这些域：

SELECT LastName,FirstName
INTO Persons_backup
FROM Persons
SQL SELECT INTO 实例 - 带有 WHERE 子句
我们也可以添加 WHERE 子句。

下面的例子通过从 "Persons" 表中提取居住在 "Beijing" 的人的信息，创建了一个带有两个列的名为 "Persons_backup" 的表：

SELECT LastName,Firstname
INTO Persons_backup
FROM Persons
WHERE City='Beijing'
SQL SELECT INTO 实例 - 被连接的表
从一个以上的表中选取数据也是可以做到的。

下面的例子会创建一个名为 "Persons_Order_Backup" 的新表，其中包含了从 Persons 和 Orders 两个表中取得的信息：

SELECT Persons.LastName,Orders.OrderNo
INTO Persons_Order_Backup
FROM Persons
INNER JOIN Orders
ON Persons.Id_P=Orders.Id_P