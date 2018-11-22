## RDBMS 指的是关系型数据库管理系统。
RDBMS 是 SQL 的基础，同样也是所有现代数据库系统的基础，比如 MS SQL Server, IBM DB2, Oracle, MySQL 以及 Microsoft Access。

## SQL Select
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

## 关键词 DISTINCT 用于返回唯一不同的值。
`SELECT DISTINCT 列名称 FROM 表名称`

## WHERE 子句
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

## 引号的使用
请注意，我们在例子中的条件值周围使用的是单引号。
SQL 使用单引号来环绕**文本值**（大部分数据库系统也接受双引号）。如果是**数值**，请不要使用引号。

## AND 和 OR 运算符
AND 和 OR 可在 WHERE 子语句中把两个或多个条件结合起来。
如果第一个条件和第二个条件都成立，则 AND 运算符显示一条记录。
如果第一个条件和第二个条件中只要有一个成立，则 OR 运算符显示一条记录。
`SELECT * FROM Persons WHERE FirstName='Thomas' AND LastName='Carter'`
`SELECT * FROM Persons WHERE firstname='Thomas' OR lastname='Carter'`

## ORDER BY 语句
ORDER BY 语句用于根据指定的列对结果集进行排序。
ORDER BY 语句默认按照升序对记录进行排序。
如果您希望按照降序对记录进行排序，可以使用 DESC 关键字。
`SELECT Company, OrderNumber FROM Orders ORDER BY Company`
`SELECT Company, OrderNumber FROM Orders ORDER BY Company, OrderNumber`
`SELECT Company, OrderNumber FROM Orders ORDER BY Company DESC`
以逆字母顺序显示公司名称，并以数字顺序显示顺序号：
`SELECT Company, OrderNumber FROM Orders ORDER BY Company DESC, OrderNumber ASC`

## INSERT INTO 语句
INSERT INTO 语句用于向表格中插入新的行。
`INSERT INTO Persons VALUES ('Gates', 'Bill', 'Xuanwumen 10', 'Beijing')`
指定所要插入数据的列：
`INSERT INTO Persons (LastName, Address) VALUES ('Wilson', 'Champs-Elysees')`

## Update 语句
Update 语句用于修改表中的数据。
为 lastname 是 "Wilson" 的人添加 firstname：
`UPDATE Person SET FirstName = 'Fred' WHERE LastName = 'Wilson' `
修改地址（address），并添加城市名称（city）：
`UPDATE Person SET Address = 'Zhongshan 23', City = 'Nanjing' WHERE LastName = 'Wilson'`

## DELETE 语句
DELETE 语句用于删除表中的行。
删除所有行
可以在不删除表的情况下删除所有的行。这意味着表的结构、属性和索引都是完整的：
`DELETE FROM table_name`
或者：
`DELETE * FROM table_name`

## TOP 子句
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

## LIKE 操作符
LIKE 操作符用于在 WHERE 子句中搜索列中的指定模式。
`SELECT column_name(s) FROM table_name WHERE column_name LIKE pattern`
`SELECT * FROM Persons WHERE City NOT LIKE '%lon%'`
提示："%" 可用于定义通配符（模式中缺少的字母）。

## SQL 通配符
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

## SQL IN
IN 操作符允许我们在 WHERE 子句中规定多个值。
`SELECT column_name(s) FROM table_name WHERE column_name IN (value1,value2,...)`
选取姓氏为 Adams 和 Carter 的人：
`SELECT * FROM Persons WHERE LastName IN ('Adams','Carter')`

## SQL BETWEEN
操作符 BETWEEN ... AND 会选取介于两个值之间的数据范围。这些值可以是数值、文本或者日期。
如需以字母顺序显示介于 "Adams"（包括）和 "Carter"（不包括）之间的人，请使用下面的 SQL：
`SELECT * FROM Persons WHERE LastName BETWEEN 'Adams' AND 'Carter'`
**重要事项**：不同的数据库对 BETWEEN...AND 操作符的处理方式是有差异的。某些数据库会列出介于 "Adams" 和 "Carter" 之间的人，但不包括 "Adams" 和 "Carter" ；某些数据库会列出介于 "Adams" 和 "Carter" 之间并包括 "Adams" 和 "Carter" 的人；而另一些数据库会列出介于 "Adams" 和 "Carter" 之间的人，包括 "Adams" ，但不包括 "Carter" 。
所以，请检查你的数据库是如何处理 BETWEEN....AND 操作符的！

## SQL Alias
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

## SQL join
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

## SQL UNION 操作符
UNION 操作符用于合并两个或多个 SELECT 语句的结果集。
请注意，UNION 内部的 SELECT 语句必须拥有相同数量的列。列也必须拥有相似的数据类型。同时，每条 SELECT 语句中的列的顺序必须相同。
```
SELECT column_name(s) FROM table_name1
UNION
SELECT column_name(s) FROM table_name2
```
**注释**：默认地，UNION 操作符选取不同的值。如果允许重复的值，请使用 UNION ALL。
### Union & Union All
在数据库中，UNION和UNION ALL关键字都是将两个结果集合并为一个，但这两者从使用和效率上来说都有所不同。
UNION在进行表链接后会筛选掉重复的记录，所以在表链接后会对所产生的结果集进行排序运算，删除重复的记录再返回结果。
而UNION ALL只是简单的将两个结果合并后就返回。这样，如果返回的两个结果集中有重复的数据，那么返回的结果集就会包含重复的数据了。

## SQL SELECT INTO
SELECT INTO 语句从一个表中选取数据，然后把数据插入另一个表中。
SELECT INTO 语句常用于创建表的备份复件或者用于对记录进行存档。

## SQL CREATE DATABASE 语法
`CREATE DATABASE database_name`

## SQL CREATE TABLE 语法
```
CREATE TABLE 表名称
(
列名称1 数据类型,
列名称2 数据类型,
列名称3 数据类型,
....
)
```

## SQL 约束
约束用于限制加入表的数据的类型。
可以在创建表时规定约束（通过 CREATE TABLE 语句），或者在表创建之后也可以（通过 ALTER TABLE 语句）。

- NOT NULL
NOT NULL 约束强制列不接受 NULL 值。
NOT NULL 约束强制字段始终包含值。这意味着，如果不向字段添加值，就无法插入新记录或者更新记录。

- UNIQUE
UNIQUE 约束唯一标识数据库表中的每条记录。
UNIQUE 和 PRIMARY KEY 约束均为列或列集合提供了唯一性的保证。
PRIMARY KEY 拥有自动定义的 UNIQUE 约束。
**注意**，每个表可以有多个 UNIQUE 约束，但是每个表只能有一个 PRIMARY KEY 约束。

### 增加 UNIQUE 约束
MySQL:
```
CREATE TABLE Persons
(
Id_P int NOT NULL,
LastName varchar(255) NOT NULL,
FirstName varchar(255),
Address varchar(255),
City varchar(255),
UNIQUE (Id_P)
)
```
SQL Server / Oracle / MS Access:
```
CREATE TABLE Persons
(
Id_P int NOT NULL UNIQUE,
LastName varchar(255) NOT NULL,
FirstName varchar(255),
Address varchar(255),
City varchar(255)
)
```
### 修改 UNIQUE 约束
MySQL / SQL Server / Oracle / MS Access:
```
ALTER TABLE Persons
ADD UNIQUE (Id_P)
```
### 撤销 UNIQUE 约束
MySQL:
```
ALTER TABLE Persons
DROP INDEX uc_PersonID
```
SQL Server / Oracle / MS Access:
```
ALTER TABLE Persons
DROP CONSTRAINT uc_PersonID
```

## SQL PRIMARY KEY 约束
PRIMARY KEY 约束唯一标识数据库表中的每条记录。
主键必须包含唯一的值。
主键列不能包含 NULL 值。
每个表都应该有一个主键，并且每个表只能有一个主键。
```
CREATE TABLE Persons
(
Id_P int NOT NULL,
LastName varchar(255) NOT NULL,
FirstName varchar(255),
Address varchar(255),
City varchar(255),
CONSTRAINT pk_PersonID PRIMARY KEY (Id_P,LastName)
)
```
### Primary Key & Unique Key
从技术的角度来看，Primary Key和Unique Key有很多相似之处。但还是有以下区别： 
一、作为Primary Key的域/域组不能为null。而Unique Key可以。 
二、在一个表中只能有一个Primary Key，而多个Unique Key可以同时存在。 
更大的区别在逻辑设计上。Primary Key一般在逻辑设计中用作记录标识，这也是设置 
Primary Key的本来用意。而Unique Key只是为了保证域/域组的唯一性。

UNIQUED 可空，可以在一个表里的一个或多个字段定义；PRIMARY KEY 不可空不可重复，在一个表里可以定义联合主键；
简单的说，primary key = unique +  not null 
一个表只能有一个主键，但是可以有好多个UNIQUE，而且UNIQUE可以为NULL值，如员工的电话号码一般就用UNIQUE，因为电话号码肯定是唯一的，但是有的员工可能没有电话。

## FOREIGN KEY
一个表中的 FOREIGN KEY 指向另一个表中的 PRIMARY KEY。
FOREIGN KEY 约束用于预防破坏表之间连接的动作。
FOREIGN KEY 约束也能防止非法数据插入外键列，因为它必须是它指向的那个表中的值之一。

## SQL CHECK 约束
CHECK 约束用于限制列中的值的范围。
如果对单个列定义 CHECK 约束，那么该列只允许特定的值。
如果对一个表定义 CHECK 约束，那么此约束会在特定的列中对值进行限制。
SQL Server / Oracle / MS Access:
```
CREATE TABLE Persons
(
Id_P int NOT NULL CHECK (Id_P>0),
LastName varchar(255) NOT NULL,
FirstName varchar(255),
Address varchar(255),
City varchar(255)
)
```

## SQL DEFAULT 约束
DEFAULT 约束用于向列中插入默认值。
如果没有规定其他的值，那么会将默认值添加到所有的新记录。
```
CREATE TABLE Persons
(
Id_P int NOT NULL,
LastName varchar(255) NOT NULL,
FirstName varchar(255),
Address varchar(255),
City varchar(255) DEFAULT 'Sandnes'
)
```

## SQL CREATE INDEX语句
CREATE INDEX 语句用于在表中创建索引。
在不读取整个表的情况下，索引使数据库应用程序可以更快地查找数据。
**索引**
您可以在表中创建索引，以便更加快速高效地查询数据。
用户无法看到索引，它们只能被用来加速搜索/查询。
**注释**：更新一个包含索引的表需要比更新一个没有索引的表更多的时间，这是由于索引本身也需要更新。因此，理想的做法是仅仅在常常被搜索的列（以及表）上面创建索引。

SQL CREATE INDEX 语法
在表上创建一个简单的索引。允许使用重复的值：
```
CREATE INDEX index_name
ON table_name (column_name)
```
注释："column_name" 规定需要索引的列。

SQL CREATE UNIQUE INDEX 语法
在表上创建一个唯一的索引。唯一的索引意味着两个行不能拥有相同的索引值。
```
CREATE UNIQUE INDEX index_name
ON table_name (column_name)
```

## SQL 撤销索引、表以及数据库
通过使用 DROP 语句，可以轻松地删除索引、表和数据库。

## SQL ALTER TABLE 语句
ALTER TABLE 语句用于在已有的表中添加、修改或删除列。

SQL ALTER TABLE 语法
- 如需在表中添加列，请使用下列语法:
```
ALTER TABLE table_name
ADD column_name datatype
```

- 要删除表中的列，请使用下列语法：
```
ALTER TABLE table_name 
DROP COLUMN column_name
```
注释：某些数据库系统不允许这种在数据库表中删除列的方式 (DROP COLUMN column_name)。

- 要改变表中列的数据类型，请使用下列语法：
```
ALTER TABLE table_name
ALTER COLUMN column_name datatype
```

## SQL AUTO INCREMENT
Auto-increment 会在新记录插入表中时生成一个唯一的数字。
我们通常希望在每次插入新记录时，自动地创建主键字段的值。
我们可以在表中创建一个 auto-increment 字段。

用于 SQL Server 的语法
下列 SQL 语句把 "Persons" 表中的 "P_Id" 列定义为 auto-increment 主键：
```
CREATE TABLE Persons
(
P_Id int PRIMARY KEY IDENTITY,
LastName varchar(255) NOT NULL,
FirstName varchar(255),
Address varchar(255),
City varchar(255)
)
```
MS SQL 使用 IDENTITY 关键字来执行 auto-increment 任务。
默认地，IDENTITY 的开始值是 1，每条新记录递增 1。
要规定 "P_Id" 列以 20 起始且递增 10，请把 identity 改为 IDENTITY(20,10)
要在 "Persons" 表中插入新记录，我们不必为 "P_Id" 列规定值（会自动添加一个唯一的值）：
```
INSERT INTO Persons (FirstName,LastName)
VALUES ('Bill','Gates')
```
上面的 SQL 语句会在 "Persons" 表中插入一条新记录。"P_Id" 会被赋予一个唯一的值。"FirstName" 会被设置为 "Bill"，"LastName" 列会被设置为 "Gates"。

## SQL CREATE VIEW 语句
什么是视图？
在 SQL 中，视图是基于 SQL 语句的结果集的可视化的表。
视图包含行和列，就像一个真实的表。视图中的字段就是来自一个或多个数据库中的真实的表中的字段。我们可以向视图添加 SQL 函数、WHERE 以及 JOIN 语句，我们也可以提交数据，就像这些来自于某个单一的表。
注释：数据库的设计和结构不会受到视图中的函数、where 或 join 语句的影响。
```
CREATE VIEW view_name AS
SELECT column_name(s)
FROM table_name
WHERE condition
```

## SQL 日期
当我们处理日期时，最难的任务恐怕是确保所插入的日期的格式，与数据库中日期列的格式相匹配。
只要数据包含的只是日期部分，运行查询就不会出问题。但是，如果涉及时间，情况就有点复杂了。
在讨论日期查询的复杂性之前，我们先来看看最重要的内建日期处理函数。
SQL Server 使用下列数据类型在数据库中存储日期或日期/时间值：
- DATE 格式 YYYY-MM-DD
- DATETIME 格式: YYYY-MM-DD HH:MM:SS
- SMALLDATETIME 格式: YYYY-MM-DD HH:MM:SS
- TIMESTAMP 格式: 唯一的数字

## SQL NULL 值
如果表中的某个列是可选的，那么我们可以在不向该列添加值的情况下插入新记录或更新已有的记录。这意味着该字段将以 NULL 值保存。
NULL 值的处理方式与其他值不同。
NULL 用作未知的或不适用的值的占位符。
注释：无法比较 NULL 和 0；它们是不等价的。
无法使用比较运算符来测试 NULL 值，比如 =, <, 或者 <>。
我们必须使用 IS NULL 和 IS NOT NULL 操作符。
```
SELECT LastName,FirstName,Address FROM Persons
WHERE Address IS NULL
```






