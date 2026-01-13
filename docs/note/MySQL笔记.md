# 一、SQL（基础）

SQL（Structured Query Language）是一种用于管理和操作关系型数据库的标准语言。SQL 语句可以分为几类，包括数据查询语言（DQL）、数据操纵语言（DML）、数据定义语言（DDL）和数据控制语言（DCL）。下面是一些常见 SQL 语句的语法和示例。

## 1. 数据查询语言（DQL）

DQL 主要用于查询数据库中的数据，最常用的语句是 `SELECT`。

### 基本查询

```mysql
SELECT column1, column2, ...
FROM table_name;
```

### 带条件的查询（where）

```mysql
SELECT column1, column2, ...
FROM table_name
WHERE condition;
```

### 排序（order by）

```mysql
SELECT column1, column2, ...
FROM table_name
ORDER BY column1 [ASC|DESC];
```

### 分组和聚合（group by & having）

```mysql
SELECT column1, AGGREGATE_FUNCTION(column2)
FROM table_name
GROUP BY column1
HAVING AGGREGATE_CONDITION;
```

## 2. 数据操纵语言（DML）

DML 用于插入、更新和删除数据。

### 插入数据（insert）

```mysql
INSERT INTO table_name (column1, column2, ...)
VALUES (value1, value2, ...);
```

### 更新数据（update）

```mysql
UPDATE table_name
SET column1 = value1, column2 = value2, ...
WHERE condition;
```

### 删除数据（delete）

```mysql
DELETE FROM table_name
WHERE condition;
```

## 3. 数据定义语言（DDL）

DDL 用于定义或修改数据库结构。

### 创建表（create table）

```mysql
CREATE TABLE table_name (
    column1 datatype [constraints],
    column2 datatype [constraints],
    ...
);
```

### 修改表（alter table）

```mysql
ALTER TABLE table_name
ADD column_name datatype [constraints];	#增加字段以及约束

ALTER TABLE table_name
DROP COLUMN column_name;	#删除字段

ALTER TABLE table_name
MODIFY COLUMN column_name new_datatype [new_constraints];	#修改字段数据类型
```

### 删除表（drop table）

```mysql
DROP TABLE table_name;
```

## 4. 数据控制语言（DCL）

DCL 用于管理数据库权限和事务。

### 用户管理（user management）

```mysql
-- 查询用户
USE mysql;
SELECT * FROM user;

-- 创建用户
CREATE USER 'username'@'host' IDENTIFIED BY 'password';

-- 修改用户密码
ALTER USER 'username'@'host' IDENTIFIED WITH mysql_native_password BY '新密码';

-- 授予权限
GRANT privileges ON database.table TO 'username'@'host' [WITH GRANT OPTION];

-- 查看用户权限
SHOW GRANTS FOR 'username'@'host';

-- 撤销权限
GRANT privileges ON database.table TO 'username'@'host' [WITH GRANT OPTION];

-- 删除用户
DROP USER 'username'@'host';
```

### 事务控制（transaction）

```mysql
START TRANSACTION;
SAVEPOINT savepoint_name;
ROLLBACK TO SAVEPOINT savepoint_name;
COMMIT;
ROLLBACK;
```

# 二、函数（基础）

在 MySQL 中，有许多内置函数可以帮助你执行各种数据处理任务。这些函数可以用于字符串操作、日期和时间处理、数学计算等方面。下面是一些常用的 MySQL 函数示例：

## 1.聚合函数

- COUNT()：计算行数。

  ```sql
  SELECT COUNT(*) FROM users;
  ```

- SUM()：计算总和。

  ```sql
  SELECT SUM(salary) FROM employees;
  ```

- AVG()：计算平均值。

  ```sql
  SELECT AVG(salary) FROM employees;
  ```

- MAX()，MIN()：找出最大值和最小值。

  ```sql
  SELECT MAX(salary), MIN(salary) FROM employees;
  ```

## 2.字符串函数

- CONCAT()：连接两个或多个字符串。

  ```sql
  SELECT CONCAT('Hello', ' ', 'World') AS Greeting;
  ```

- LOWER()，UPPER()：将字符串转换为小写或大写。

  Sql浅色版本

  ```sql
  SELECT LOWER('HELLO'), UPPER('world');
  ```

- SUBSTRING()：从字符串中提取子字符串。

  ```sql
  SELECT SUBSTRING('Hello World', 7, 5);
  ```

- TRIM()：去除字符串首尾的空格。

  ```sql
  SELECT TRIM('   Hello World   ');
  ```

- REPLACE()：替换字符串中的某些字符。

  ```sql
  SELECT REPLACE('Hello World', 'World', 'MySQL');
  ```

## 3.数值函数

- ABS()：返回数字的绝对值。

  ```sql
  SELECT ABS(-10);
  ```

- ROUND()：四舍五入数字。

  ```sql
  SELECT ROUND(123.456, 2);
  ```

- FLOOR()，CEILING()：向下取整或向上取整。

  ```sql
  SELECT FLOOR(123.987), CEILING(123.123);
  ```

## 4.日期和时间函数

- NOW()：获取当前日期和时间。

  ```sql
  SELECT NOW();
  ```

- CURDATE()，CURTIME()：分别获取当前日期和时间。

  ```sql
  SELECT CURDATE(), CURTIME();
  ```

- DATE_FORMAT()：格式化日期输出。

  ```sql
  SELECT DATE_FORMAT(NOW(), '%Y-%m-%d %H:%i:%s');
  ```

- DATEDIFF()：计算两个日期之间的天数差。

  ```sql
  SELECT DATEDIFF('2024-01-01', '2023-12-31');
  ```

  DATE_ADD(date,INTERVAL expr type)：返回一个日期或者时间加上一个时间间隔expr后的时间值。

  ```mysql
  SELECT DATA_ADD(now(),INTERVAL 100 day);#返回当前时间100天后的日期
  ```

## 5.控制流函数

- IF(condition, value_if_true, value_if_false)：函数用于检查第一个参数是否为 NULL，如果是，则返回第二个参数的值，否则返回第一个参数的值。

  ```sql
  SELECT IF(1 > 2, 'True', 'False');
  ```

- IFNULL(expression, value_if_null)：判断为空。

  ```mysql
  SELECT name, IFNULL(email, 'no_email@example.com') AS email FROM customers;
  ```

- CASE：多条件判断。

  ```mysql
  CASE
      WHEN condition1 THEN result1
      WHEN condition2 THEN result2
      ...
      ELSE result_else
  END
  ```

# 二、约束（基础）

在关系型数据库中，约束（Constraints）用于确保数据的完整性和一致性。约束可以应用于表的列上，以限制该列可以接受的值。MySQL 支持多种类型的约束，每种约束都有其特定的作用。以下是一些常见的约束类型及其概述：

## 1. 主键约束（Primary Key）

主键约束用于唯一标识表中的每一行记录。主键必须是唯一的且不允许为空（NOT NULL）。

- 语法：

  ```mysql
  CREATE TABLE table_name (
      column1 datatype PRIMARY KEY,
      column2 datatype,
      ...
  );
  ```

- 示例：

  ```mysql
  CREATE TABLE students (
      id INT AUTO_INCREMENT PRIMARY KEY COMMENT '学生ID',
      name VARCHAR(50) NOT NULL COMMENT '学生姓名',
      math INT COMMENT '数学成绩',
      english INT COMMENT '英语成绩',
      chinese INT COMMENT '语文成绩'
  );
  ```

## 2. 外键约束（Foreign Key）

外键约束用于建立和加强两个表数据之间的链接关系。外键列的值必须在另一个表的主键列中存在。

- 语法：

  ```mysql
  CREATE TABLE table_name (
      column1 datatype,
      column2 datatype,
      ...
      FOREIGN KEY (column1) REFERENCES parent_table(parent_column)
  );
  
  ALTER TABLE 表名 ADD CONSTRAINT 外键名 FOREIGN KEY (外键字段名) REFERENCES 主表(主表字段名)
  ```

- 示例：

  ```mysql
  CREATE TABLE courses (
      course_id INT AUTO_INCREMENT PRIMARY KEY,
      course_name VARCHAR(100)
  );
  
  CREATE TABLE enrollments (
      enrollment_id INT AUTO_INCREMENT PRIMARY KEY,
      student_id INT,
      course_id INT,
      FOREIGN KEY (student_id) REFERENCES students(id),
      FOREIGN KEY (course_id) REFERENCES courses(course_id)
  );
  ```

## 3. 唯一约束（Unique）

唯一约束确保列中的所有值都是唯一的，但允许有空值（NULL）。

- 语法：

  ```mysql
  CREATE TABLE table_name (
      column1 datatype,
      column2 datatype UNIQUE,
      ...
  );
  ```

- 示例：

  ```mysql
  CREATE TABLE emails (
      id INT AUTO_INCREMENT PRIMARY KEY,
      email VARCHAR(100) UNIQUE
  );
  ```

## 4. 非空约束（Not Null）

非空约束确保列中的值不能为空（NULL）。

- 语法：

  ```mysql
  CREATE TABLE table_name (
      column1 datatype NOT NULL,
      ...
  );
  ```

- 示例：

  ```mysql
  CREATE TABLE employees (
      id INT AUTO_INCREMENT PRIMARY KEY,
      name VARCHAR(50) NOT NULL,
      salary DECIMAL(10, 2) NOT NULL
  );
  ```

## 5. 默认值约束（Default）

默认值约束为列指定一个默认值，当没有显式提供值时，将使用默认值。

- 语法：

  ```mysql
  CREATE TABLE table_name (
      column1 datatype DEFAULT default_value,
      ...
  );
  ```

- 示例：

  ```mysql
  CREATE TABLE orders (
      order_id INT AUTO_INCREMENT PRIMARY KEY,
      order_date DATE DEFAULT CURRENT_DATE(),
      status VARCHAR(20) DEFAULT 'Pending'
  );
  ```

## 6. 检查约束（Check）

检查约束用于限制列的值范围。MySQL 8.0.16 及以上版本支持检查约束。

- 语法：

  ```mysql
  CREATE TABLE table_name (
      column1 datatype CHECK (condition),
      ...
  );
  ```

- 示例：

  ```mysql
  CREATE TABLE products (
      product_id INT AUTO_INCREMENT PRIMARY KEY,
      price DECIMAL(10, 2) CHECK (price > 0)
  );
  ```

## 7. 自动递增（Auto Increment）

自动递增约束用于自动为列生成唯一的值，通常用于主键列。

- 语法：

  ```mysql
  CREATE TABLE table_name (
      column1 datatype AUTO_INCREMENT,
      ...
  );
  ```

- 示例：

  ```mysql
  CREATE TABLE students (
      id INT AUTO_INCREMENT PRIMARY KEY,
      name VARCHAR(50) NOT NULL
  );
  ```

# 三、多表查询（基础）

## 1.内连接（inner join）

内联接返回两个表中满足连接条件的行。

1. 隐式内连接

   ```mysql
   select columns FROM table1,table1 WHERE table1.column = table2.column;
   ```

2. 显式内连接

   ```mysql
   SELECT columns FROM table1 INNER JOIN table2 ON table1.column = table2.column;
   ```

   

## 2.外连接（outer join）

1. 左外连接

   左外连接返回左表中的所有行，以及右表中满足连接条件的行。如果右表中没有匹配的行，则结果集中右表的列将显示为 NULL。

   ```mysql
   SELECT columns
   FROM table1
   LEFT [OUTER] JOIN table2
   ON table1.column = table2.column;
   ```

2. 右外连接

   右外连接返回右表中的所有行，以及左表中满足连接条件的行。如果左表中没有匹配的行，则结果集中左表的列将显示为 NULL。

   ```mysql
   SELECT columns
   FROM table1
   RIGHT [OUTER] JOIN table2
   ON table1.column = table2.column;
   ```

3. 全外连接

   MySQL 不直接支持全外联接，但可以通过 `UNION` 来实现。全外联接返回两个表中的所有行，如果某一行在另一个表中没有匹配的行，则结果集中对应列将显示为 NULL。

   ```mysql
   SELECT columns
   FROM table1
   LEFT JOIN table2
   ON table1.column = table2.column
   UNION
   SELECT columns
   FROM table1
   RIGHT JOIN table2
   ON table1.column = table2.column;
   ```

## 3.自连接（join table on itself）

自连接是指在一个表上进行多次连接，通常用于处理层次结构数据。

```mysql
SELECT t1.column, t2.column
FROM table t1
JOIN table t2
ON t1.column = t2.column;
```

## 4.联合查询（union）

联合查询就是将多次查询的结果合并起来，形成一个新的查询结果集（并集）。

```mysql
SELECT column FROM table1...
UNION[ALL]
SELECT column FROM table2...
```

## 5.子查询

子查询（Subquery）是在另一个查询内部嵌套的查询。子查询可以出现在 `SELECT`、`INSERT`、`UPDATE`、`DELETE` 语句中，也可以在 `FROM` 或 `WHERE` 子句中使用。子查询可以帮助你解决复杂的查询问题，使其更加灵活和强大。以下是一些常见的子查询用法和示例。

### 1. 单行子查询

单行子查询返回一个单一的值。

```mysql
SELECT column1, column2, ...
FROM table1
WHERE column1 = (SELECT column1 FROM table2 WHERE condition);
```

假设有一个 `employees` 表和一个 `departments` 表，你想找到部门编号为 1 的部门经理的名字。

```mysql
SELECT name
FROM employees
WHERE id = (SELECT manager_id FROM departments WHERE department_id = 1);
```

### 2. 多行子查询

多行子查询返回多个值，可以使用 `IN`、`ANY`、`ALL` 等运算符。

```mysql
SELECT column1, column2, ...
FROM table1
WHERE column1 IN (SELECT column1 FROM table2 WHERE condition);
```

假设你想找到所有在部门 1 或部门 2 工作的员工。

```mysql
SELECT name
FROM employees
WHERE department_id IN (SELECT department_id FROM departments WHERE department_id IN (1, 2));
```

### 3. 使用 `EXISTS` 和 `NOT EXISTS`

`EXISTS` 和 `NOT EXISTS` 用于检查子查询是否返回任何行。

```mysql
SELECT column1, column2, ...
FROM table1
WHERE EXISTS (SELECT 1 FROM table2 WHERE condition);
```

假设你想找到所有没有分配项目的员工。

```mysql
SELECT name
FROM employees
WHERE NOT EXISTS (SELECT 1 FROM projects WHERE projects.employee_id = employees.id);
```

### 4. 聚合函数子查询

可以在子查询中使用聚合函数，如 `MAX`、`MIN`、`SUM`、`AVG` 等。

```mysql
SELECT column1, column2, ...
FROM table1
WHERE column1 = (SELECT AGGREGATE_FUNCTION(column1) FROM table2 WHERE condition);
```

假设你想找到工资最高的员工。

```mysql
SELECT name, salary
FROM employees
WHERE salary = (SELECT MAX(salary) FROM employees);
```

### 5. 相关子查询

相关子查询在外部查询的每一行上执行，子查询引用外部查询的列。

```mysql
SELECT column1, column2, ...
FROM table1 t1
WHERE column1 = (SELECT column1 FROM table2 t2 WHERE t2.some_column = t1.some_column);
```

假设你想找到每个部门中工资最高的员工。

```mysql
SELECT e1.name, e1.salary, e1.department_id
FROM employees e1
WHERE e1.salary = (SELECT MAX(e2.salary) FROM employees e2 WHERE e2.department_id = e1.department_id);
```

### 6. 子查询作为列

子查询可以作为列返回一个值。

```mysql
SELECT column1, (SELECT column1 FROM table2 WHERE condition) AS subquery_column
FROM table1;
```

假设你想在员工列表中显示每个员工的部门名称。

```mysql
SELECT e.name, (SELECT d.department_name FROM departments d WHERE d.department_id = e.department_id) AS department_name
FROM employees e;
```

### 7. 子查询作为表

子查询可以作为表出现在 `FROM` 子句中，通常称为派生表。

```mysql
SELECT column1, column2, ...
FROM (SELECT column1, column2, ... FROM table1 WHERE condition) AS derived_table;
```

假设你想找到每个部门中工资最高的员工，并显示他们的详细信息。

```mysql
SELECT e.name, e.salary, e.department_id
FROM employees e
JOIN (SELECT department_id, MAX(salary) AS max_salary FROM employees GROUP BY department_id) AS max_salaries
ON e.department_id = max_salaries.department_id AND e.salary = max_salaries.max_salary;
```

## 6.分页查询（limit）

```mysql
SELECT 字段列表 FROM 表名 LIMIT 起始索引，查询记录数;
```



# 四、事务（基础）

事务（Transaction）是数据库管理中的一个重要概念，用于确保一组数据库操作要么全部成功完成，要么全部不执行。事务具有四个主要特性，通常被称为 ACID 特性：

## 1.ACID 特性

1. **原子性（Atomicity）**：事务是一个不可分割的工作单位，事务中的所有操作要么全部完成，要么全部不执行。
2. **一致性（Consistency）**：事务必须使数据库从一个一致性状态转变为另一个一致性状态。在事务开始和结束时，数据库都必须处于一致性状态。
3. **隔离性（Isolation）**：事务的执行不受其他事务的干扰。事务的中间状态对其他事务是不可见的。
4. **持久性（Durability）**：一旦事务提交，其对数据库的更改就是永久的，即使系统发生故障也不会丢失。

## 2.事务的基本操作

查看/设置事务提交方式：

```mysql
SELECT @@autocommit; #自动提交
SET @@autocommit=0; #手动提交
```

提交事务：

```mysql
COMMIT;
```

回滚事务：

```mysql
ROLLBACK;
```

在 MySQL 中，可以使用以下语句来管理事务：

1. 开始事务

```mysql
START TRANSACTION;
```

2. 提交事务

```mysql
COMMIT;
```

3. 回滚事务

```mysql
ROLLBACK;
```

4. 保存点

```mysql
SAVEPOINT savepoint_name;
```

5. 回滚到保存点

```mysql
ROLLBACK TO SAVEPOINT savepoint_name;
```

## 3.并发事务的问题以及解决办法

1. **脏读（Dirty Read）：**脏读发生在事务 T1 读取了事务 T2 尚未提交的数据。如果 T2 最终回滚，T1 读取的数据将是无效的。
   - 使用 **读已提交（Read Committed）** 或更高的隔离级别，禁止读取未提交的数据。
2. **不可重复读（Non-Repeatable Read）：**不可重复读发生在事务T1在同一事务中两次读取数据，但在这两次读取之间，事务T2修改了该数据并提交，这样会导致T1事务读取到不同的值；
   - 使用 **可重复读（Repeatable Read）** 或更高的隔离级别，确保在同一事务中多次查询同一数据时，读取到的值保持一致。
3. **幻读（Phantom Read）：**幻读发生在事务 T1 在同一事务中两次执行同一查询，但在这两次查询之间，事务 T2 插入了新的数据行，导致 T1 第二次查询的结果集包含新的行。
   - 使用 **可序列化（Serializable）** 隔离级别，确保事务在执行过程中不会受到其他事务的影响。
4. **死锁（Deadlock）**：死锁发生在两个或多个事务互相等待对方释放资源，导致所有事务都无法继续执行。
   - **超时机制**：设置事务的超时时间，超过一定时间后自动回滚事务。
   - **死锁检测**：数据库系统定期检测死锁，并选择一个事务进行回滚，以解除死锁。
   - **事务排序**：尽量按相同的顺序访问资源，减少死锁的发生概率。
5. **丢失更新（Lost Update）：**丢失更新发生在两个事务同时读取同一数据，然后都对其进行修改，最后提交。后提交的事务覆盖了前一个事务的修改，导致前一个事务的更新丢失。
   - **超时机制**：设置事务的超时时间，超过一定时间后自动回滚事务。
   - **死锁检测**：数据库系统定期检测死锁，并选择一个事务进行回滚，以解除死锁。
   - **事务排序**：尽量按相同的顺序访问资源，减少死锁的发生概率。

## 4.事务的隔离级别

事务的隔离级别决定了事务之间的可见性和并发行为。MySQL 支持以下四种隔离级别：

**隔离级别越高，性能越低**。

1. **读未提交（Read Uncommitted）**：允许事务读取未提交的数据，可能会导致脏读。
2. **读已提交（Read Committed）**：事务只能读取已经提交的数据，但可能会导致不可重复读。
3. **可重复读（Repeatable Read）(默认事务隔离级别)**：事务在整个事务期间可以看到一致的数据，但可能会导致幻读。
4. **可序列化（Serializable）**：最高的隔离级别，完全隔离事务，但性能最低。

查看事务隔离级别：

```mysql
SELECT @@TRANSACTION_ISOLATION;
```

设置隔离级别：

```mysql
SET SESSION|GLOBAL TRANSACTION ISOLATION LEVEL isolation_level;
```

# 五、存储引擎（进阶）

## 1.存储引擎介绍

存储引擎是存储数据、建立索引、更新/查询数据等技术的实现方式。存储引擎是基于表的，而不是基于库的，所以存储引擎也可被称为表类型。

**MySQL的体系结构图：**

![一文搞懂MySQL体系架构！！_mysql架构图-CSDN博客](https://img-blog.csdnimg.cn/20210303232240506.png)

1. **连接层：**最上层是一些客户端和链接服务，主要完成一些类似连接处理、授权认证以及相关的安全方案。服务器也会为安全接入的每个客户端验证它所具有的操作权限。
2. **服务层：**第二层架构主要完成大多数的核心服务功能，如SQL接口，并完成缓存的查询，SQL的优化和分析，不分内置函数的执行。所有夸存储引擎的功能也在这一层实现，比如过程化SQL，函数等等。
3. **引擎层：**存储引擎真正的负责了MySQL中数据的存储和提取，服务器通过API和存储引擎进行通信。不同的存储引擎具有不同的功能，我们可以根据自己的需求来选取合适的存储引擎。索引在这一层实现，所以不同的存储引擎索引结构也不一样。
4. **存储层：**主要是将数据存储在文件系统之上，并完成与存储引擎的交互。

1.查看建表语句：

```mysql
show create table account; #在MySQL5.5之后默认的存储引擎为InnoDB
```

2.创建表时，可以指定存储引擎：

```mysql
create table 表名(...) ENGINE = INNODB;
```

3.查看当前数据库支持的存储引擎：

```mysql
show engines;
```

![image-20241102172218084](MySQL笔记/image-20241102172218084.png)

## **2.常用的存储引擎**

![image-20241102213612120](MySQL笔记/image-20241102213612120.png)

### 1.InnoDB

InnoDB 是 MySQL 最常用的一种存储引擎，以其支持事务处理、行级锁定和外键约束而著称。InnoDB 存储引擎的设计目标是处理高并发负载和大容量数据。

**InnoDB 的主要特点：**

1. **事务支持**：
   - InnoDB 支持 ACID（原子性、一致性、隔离性、持久性）事务。
   - 支持多版本并发控制（MVCC），允许多个事务并发执行而不会相互干扰。
2. **行级锁定**：
   - InnoDB 使用行级锁定，而不是表级锁定，这大大提高了并发性能。
   - 支持共享锁（读锁）和排他锁（写锁）。
3. **外键约束**：
   - InnoDB 支持外键约束，确保数据的完整性和一致性。
4. **崩溃恢复**：
   - InnoDB 支持崩溃恢复，能够自动恢复因系统故障导致的未提交事务。
5. **高性能**：
   - InnoDB 通过缓冲池（Buffer Pool）和日志文件（Redo Log、Undo Log）等机制，实现了高性能的数据读写操作。
6. **全文索引**：
   - 从 MySQL 5.6 开始，InnoDB 支持全文索引。

![image-20241102211742006](MySQL笔记/image-20241102211742006.png)

- TableSpace：表空间
- Segment：段
- Extent：区
- Page：页
- Row：行

### 2.MyISAM

MyISAM 是 MySQL 的一个早期存储引擎，虽然在现代应用中不如 InnoDB 常见，但它仍然有一些特定的用途和优势。MyISAM 主要用于读密集型应用，不支持事务处理，但具有较高的读取性能和较低的资源消耗。

**1. 表结构**

- 表文件：
  - MyISAM 表的数据和索引分别存储在三个文件中：
    - `.frm`：存储表的定义。
    - `.MYD`：存储数据。
    - `.MYI`：存储索引。

**2. 存储特点**

- **表级锁定**：
  - MyISAM 使用表级锁定，这意味着在写操作期间，整个表会被锁定，其他写操作和读操作都需要等待。
  - 优点：实现简单，开销小。
  - 缺点：不适合高并发写操作。
- **全文索引**：
  - MyISAM 支持全文索引，适用于需要全文搜索的应用。
- **压缩表**：
  - MyISAM 支持压缩表，可以减少存储空间的占用。
  - 压缩表是只读的，不能进行写操作。
- **延迟更新索引**：
  - MyISAM 支持延迟更新索引，可以提高批量插入的性能。

### 3.Memory

**1.存储特点**

- **内存存储**：
  - `MEMORY` 表的数据完全存储在内存中，不持久化到磁盘。
  - 这使得 `MEMORY` 表具有非常高的读写性能，但数据在服务器重启或关闭时会丢失。
- **表结构**：
  - `MEMORY` 表的数据和索引都存储在内存中。
  - 表结构定义存储在 `.frm` 文件中。

**2. 锁机制**

- 表级锁定：
  - `MEMORY` 表使用表级锁定，这意味着在写操作期间，整个表会被锁定，其他写操作和读操作都需要等待。
  - 优点：实现简单，开销小。
  - 缺点：不适合高并发写操作。

**3. 索引类型**

- **哈希索引**：
  - `MEMORY` 表支持哈希索引，哈希索引在查找特定值时非常高效。
  - 哈希索引不支持范围查询。
- **B-Tree 索引**：
  - `MEMORY` 表也支持 B-Tree 索引，适用于范围查询和排序。

# 六、索引（进阶）

**索引（index）**是帮助MySQL高效获取数据的数据结构（有序）。通过索引，数据库可以快速定位到所需的数据，而无需扫描整个表。索引的使用可以显著提高查询性能，但也会增加写操作的开销和存储空间的占用。

**索引的优缺点：**

![image-20241105155234761](MySQL笔记/image-20241105155234761.png)

## 1.索引的数据结构

### 1.B+树索引

B树：

![image-20241105174917298](MySQL笔记/image-20241105174917298.png)

B+树：

![image-20241105175144545](MySQL笔记/image-20241105175144545.png)

**B+ 树是一种多路搜索树**，具有以下特点：

1. **每个节点可以包含多个键和子节点指针**。
2. **所有数据记录都存储在叶子节点中**。

3. **所有叶子节点形成一个有序链表**，支持顺序访问。
4. **内部节点只包含键和子节点指针**，不存储实际数据。

**与 B 树的区别：**

- **B 树**：
  - 内部节点和叶子节点都可以存储数据。
  - 搜索、插入和删除操作可以在内部节点和叶子节点中进行。
  - 适用于需要在内部节点和叶子节点中存储数据的场景。
- **B+ 树**：
  - 只有叶子节点存储数据，内部节点只用于导航。
  - 所有数据记录都在同一层次，支持高效的顺序访问。
  - 适用于需要高效顺序访问和随机访问的场景。

### 2.哈希索引

哈希索引是一种基于哈希表的数据结构，用于快速查找数据。与 B+ 树索引不同，哈希索引通过哈希函数将键值转换为哈希码，然后使用哈希码直接定位到数据存储的位置。

**1.哈希索引的特点**

- **高效查找**：通过哈希函数直接定位到数据存储的位置，查找时间复杂度接近 O(1)。
- **不支持范围查询**：哈希索引不支持范围查询和排序，因为数据不是按顺序存储的。
- **哈希冲突**：不同的键值可能产生相同的哈希码，需要处理哈希冲突。



**InnoDB使用B+Tree索引结构的原因：**

- 相对与二叉树，层级更少，搜索效率高。
- 对于B-Tree，无论是叶子结点还是非叶子节点，都会保存数据，这样会导致存储的键值变少，指针随之减少，要同样保存大量数据，只能增加树的高度，导致性能降低，而B+Tree非叶子节点可以存放大量的键值以索引数据，效率更高。
- 相对于哈希索引，B+Tree支持范围匹配以及排序操作，而哈希只支持等值匹配。



## 2.索引分类

索引的常规分类：

![image-20241105181207867](MySQL笔记/image-20241105181207867.png)

在InnoDB存储引擎中，根据索引的存储形式，又可分为下面两种：

![image-20241105205221439](MySQL笔记/image-20241105205221439.png)

聚簇索引选取规则：

- 如果存在主键，主键索引就是聚集索引。
- 如果主键不存在，将使用第一个唯一索引（unique）作为聚簇索引。
- 如果没有主键，也没有合适的唯一索引，则InnoDB会自动生成一个rowid作为隐藏的聚簇索引。

二级索引：

二级索引的叶子结点只会存放该行的id值。

![image-20241105205552246](MySQL笔记/image-20241105205552246.png)

**回表查询：**

例如：select * from emp where name = ‘Kit’；

首先会在二级索引中找到Kit的id，然后在聚簇索引中找到该id对应的行数据。

**思考：**

![image-20241105210056982](MySQL笔记/image-20241105210056982.png)

## 3.索引语法

- 创建索引

  ```mysql
  create [unique|fulltext] index index_name on table_name(index_column_name,...); #多个列可以创建联合索引
  ```

- 查看索引

  ```mysql
  show index from table_name;
  ```

- 删除索引

  ```mysql
  drop index index_name on table_name;
  ```

## 4.索引的使用规则

- **最左前缀法则**

  如果索引已用了多列（联合索引），要遵循最左前缀法则。最左前缀法则指的是查询从索引的最左列开始，并且不跳过索引中的列。如果跳过某一列，该索引后面的字段的索引将会**失效**。

  ![image-20241107173449625](MySQL笔记/image-20241107173449625.png)**索引为idx_user_pro_email_age：当profession不存在的时候，该索引右边的email，age索引就会失效。**

- **范围查询**

  如果查询条件中有范围查询（>，<），则该条件右边字段的索引就会**失效**。所以我们在条件允许的情况下尽量用（>=,=<）。

- **索引列的运算**

  不要在索引列上进行运算操作，否则索引将会从该字段开始**失效**。

- **隐式类型转换**

  字符串类型的字段使用时不加引号，索引会从该字段开始**失效**。

- **模糊查询**

  如果仅仅是尾部的模糊匹配，索引不会失效，如果是头部的模糊匹配，索引将会**失效**。

  ``` mysql
  explain select * from tb_user where profession like '软件%';   #不失效
  explain select * from tb_user where profession like '%软件';   #失效
  ```

- **or连接的条件**

  用or分隔开的条件，如果or前后的列只要有一列没有索引，那么or涉及的索引都**不会生效**。

- **数据分布影响**

  如果MySQL评估使用索引比全表扫描更慢，则不使用索引。

- **SQL提示**

  这是一种优化数据库的重要手段，在SQL语句中加入一些人为的一些提示来达到优化目的。

  ```MYSQL
  explain select * from table_name use|ignore|force index(index_name) where ...;
  #use 建议使用该索引
  #ignore 忽略该索引
  #force 强制使用该索引
  ```

- **覆盖索引**

  尽量使用覆盖索引（查询使用了索引，并且需要返回的列，再改索引中已经能全部找到），减少select *。

  ```mysql
  explain select id, name from tb_user where name = '张三';
  # （假如name字段已经创建了索引）这时不会用到回表查询，因为name的索引中的叶子结点包含主键id的数据
  ```

- **前缀索引**

  当字段类型为字符串的时候，当建立索引的时候，需要引用很长的字符串，这会让索引的体积变得很大，查询的时候会浪费磁盘空间。**此时可以只将字符串的一部分前缀建立索引**，大大降低索引空间，从而提高索引效率。

  ```mysql
  create index index_name on table(columun(n)) # n是需要截取字符串的长度
  ```

**n的大小可以根据索引的选择性来决定，而选择性是指不重复的索引值与数据表总记录的壁纸，索引选择性越高则查询效率越高，唯一索引的选择性是1，性能最高。**

```mysql
  select count(distinct column)/count(*) from table_name; # 计算索引的选择性大小
```



- **单列索引和联合索引**

  尽量使用联合索引。

  ![image-20241108120801895](MySQL笔记/image-20241108120801895.png)

## 5.索引的设计原则

建立索引的主要目的是提高查询性能，但需要根据具体的查询需求和表结构来决定。以下是一些常见的建立索引的场景：

- 频繁用于查询条件的列
- 主键和外键
- 高选择性的列
- 排序和分组的列
- 覆盖索引
- 联合查询的列
- 全文搜索的列

# 七、SQL优化（进阶）

## 1.SQL性能分析

查询sql语句执行频次：

```MySQL
show [global|session] status like 'com_______';
```

### 1.慢查询日志

慢查询日志记录了所有执行时间超过指定参数（long_query_time，单位：秒，默认10秒）的所有SQL语句的日志。

MySQL 的慢查询日志默认没有开启，需要在MySQL的配置文件（/etc/mysql/my.cnf）中配置信息：

```mysql
[mysqld]
# 开启MySQL慢日志查询开关
slow_query_log = 1

#slow_query_log_file参数用于指定慢查询日志文件的存放路径，如果没有指定参数slow_query_log_file。系统默认会给一个缺省的文件(host_name)-slow.log
slow_query_log_file=/var/lib/mysql/atguigu-slow.log 

#设置日志时间为2秒
long_query_time = 2
log_output=FILE

```

查看慢查询日志是否开启：

```mysql
show variables like 'slow_query_log';
```

### 2.profile详细

show profiles能够在做SQL优化的时候帮助我们了解时间都耗费到哪里去了。

```mysql
select @@have_profiling #查看mysql是否支持profile操作
```

开启profiling：

```MYSQL
set [session|global] profiling = 1;
```

查看每条SQL的耗时的基本情况：

```mysql
show profiles;
```

查看指定query_id的SQL语句各个阶段的耗时情况：

```mysql
show profile [cpu] for query query_id; #[cpu]表示使用cpu的使用情况
```

### 3.explain执行计划

explain或者desx命令获取mysql如何执行select语句的信息，包括select语句执行过程中瑞和进行连接和连接的顺序。

```MYSQL
explain|desc select ....
```

![image-20241107105505215](MySQL笔记/image-20241107105505215.png)

- **id：**select查询的序列号，表示查询执行select子句或操作表的顺序（id相同，执行顺序从上到下；id不同，值越大，越先执行）。
- **select_type：**表示select的类型，常见的有simple（简单表，即不用表连接或者子查询）、primary（主查询，即最外层的查询）、union（union中的第二个或者后面的查询语句）、subquery（子查询）。
- **type：**表示连接类型，性能由好到差连接类型为
  - **Null**：性能无敌高。
  - **system**：表中只有一行数据，这是 `const` 类型的特例。
  - **const**：表最多有一个匹配行，该行在查询开始时被读取。通常用于主键或唯一索引的等值查询。
  - **eq_ref**：对于每个来自前一个表的行组合，从该表中读取一行。通常出现在使用主键或唯一索引的连接查询中。
  - **ref**：对于每个来自前一个表的行组合，从该表中读取所有匹配的行。通常出现在使用非唯一索引的连接查询中。
  - **range**：只检索给定范围内的行，使用索引来选择行。
  - **index**：全索引扫描，比全表扫描快，但仍然扫描了索引中的所有行。
  - **all**：全表扫描，效率最低，需要扫描表中的每一行。
- **possible_key：**显示可能应用在这张表上的索引，一个或者多个。
- **key：**实际使用的索引，如果为Null，则没有使用索引。
- **key_len：**所用到索引的字节数，该值为索引字段最大可能得长度，并非实际使用的长度，在不损失精度的前提下，越短越好。
- **rows：**mysql人为所必须要执行查询的行数，在Innodb中该数值是一个估计值。
- **filtered：**表示返回结果的行数占需要读取行数的百分比，该值越大越好。
- **extra：**额外进行的操作
  - using index condition：查找使用了索引，但是需要回表查询。
  - using where;using index：查找使用了索引，但是需要的数据都在索引列中能找到，所以不需要回表查询。
  - using temporary：用到了临时表。

## 2.insert优化

- **批量插入**

  在批量插入数据的时候尽量避免使用多个insert语句，而是将数据尽量都放在一条insert语句里面，避免数据库的多次连接与断开。

- **手动提交事务**

  由于MySQL默认是自动提交事务的，每次执行insert的时候都会涉及到事务的开启与提交，所以建议设置成手动提交事务。

- **逐渐顺序插入**

  主键的插入顺序也会影响性能，主键乱序插入的性能会低于主键顺序插入的性能。

- **大批量插入数据**

  如果需要一次性大批量插入数据，使用insert语句插入性能比较低，此时可以使用MySQL数据库提供的**load**指令进行插入：

  ```mysql
  # 在客户端连接服务端的时候加上参数 --local-infile
  mysql --local-infile -u root -p
  
  # 设置全局参数local_infile为1，开启本地加载文件导入数据的开关
  set global local_infile = 1;
  
  # 执行load指令将准备好的数据记载到表中
  load data local infile '/path/your_data/' into table 'table_name' fields terminated by '列分隔符' lines terminated by '行分隔符';
  ```

## 3.主键优化

在InnoDB存储引擎中，表数据都是根据主键顺序组织存放的，这种存储方式的表被称为索引组织表（index organized table **IOT**）。

![image-20241108154134012](MySQL笔记/image-20241108154134012.png)

键和指针还有数据都是存放在逻辑结构page中的，所以在数据的增加或者删除时就会出现：

- **页分裂**

  页可以为空，也可以部分填充，也可以完全填充。每个页包含了2-N行数据（如果一行数据过大会出现行溢出），根据主键排列。

  - 顺序插入：每页溢出就会在后面添加一个页，在此之间还会维护一个双向指针。

    ![image-20241108154714026](MySQL笔记/image-20241108154714026.png)

  - 乱序插入：先判断插入的位置，如果该位置插入会溢出，则会开辟一个新的页，将预想插入的页的一半数据放入新的页中，将要插入的数据按顺序放入新的页中，然后重新维护页之间的指针以保证数据的顺序正确。

    - 第一步

    ![image-20241108160056027](MySQL笔记/image-20241108160056027.png)

    - 第二步

    ![image-20241108160031171](MySQL笔记/image-20241108160031171.png)

    - 第三步

    ![image-20241108160135256](MySQL笔记/image-20241108160135256.png)

    - 第四步

    ![image-20241108160155879](MySQL笔记/image-20241108160155879.png)

- **页合并**

  当删除一行记录的时候，实际上记录并没有被物理删除，只是记录被标记（flaged）为删除并且它的空间变得允许被其他记录声明使用。

  当页中的删除记录达到MERGE_THRESHOLD（默认为页的一半），InnoDB会开始寻找前后的页判断是否可以将两个页合并以优化空间。

  ![image-20241108160749716](MySQL笔记/image-20241108160749716.png)

  ![image-20241108160811913](MySQL笔记/image-20241108160811913.png)

  MERGE_THRESHOLD：合并页的阈值，可以自己设置，在创建表或者创建索引的时候可以指定。

  ```mysql
  SET GLOBAL innodb_merge_threshold = 50; # 这种方式会在MySQL重启后失效
  ```

- 主键的设计原则

  1.满足业务需求的情况下，尽量降低主键的长度。（减少二级索引叶子节点存储数据的大小）

  2.插入数据的时候，尽量选择顺序插入，选择使用AUTO_INCREMENT自增主键。

  3.尽量不要使用UUID做主键或者是其他自然主键，如身份证号码。

  4.尽量避免对主键的修改

## 4.order by优化

1. extra的值中含有Using filesort：通过标的索引或者全表扫描，读取满足条件的数据行，然后在排序缓冲区sort buffer中完成排序操作，所有不是通过索引直接返回排序结果的排序都是filesort。

2. extra的值中含有Using index：通过有序索引顺序扫描直接返回有序数据，不需要额外排序，操作效率高。

```mysql
create index index_name on table(column asc|desc) 
#可以在字段后面添加desc或者asc来让索引以降序或者升序排列
```

![image-20241108184658296](MySQL笔记/image-20241108184658296.png)

- 根据排序字段建立合适的索引，多字段排序时，也要遵循最左前缀法则

- 尽量使用覆盖索引

- 多字段排序，顺序不同的时候，要注意联合索引在创建时候的规则（ASC/DESC）

- 如果不可避免出现filesort，大数据排序的时候，可以适当的增加缓冲区的大小sort_buffer_size（默认256K）

  ```mysql
  show variables like 'sort_buffer_size'; #查看缓冲区的大小
  ```


## 5.group by优化

- 使用覆盖索引：覆盖索引是指查询所需的所有列都在索引中，不需要回表查询实际的数据行。

- 选择合适的索引：选择性高的列作为 `GROUP BY` 的第一个列。
- 减少分组列的数量：尽量减少group by子句中列的数量，以减少排序和分组的复杂度。
- 使用子查询：通过子查询的预处理数据，减少主查询的复杂度。

## 6.limit优化

- 使用覆盖索引来避免回表查询。
- 也可以用子查询来进行优化

## 7.count优化

在MyISAM引擎中，它将一个表的数据都存在了磁盘上，因此执行count(*)的时候会直接返回这个数，效率很高。

在InnoDB引擎中，它在执行count(*)的时候需要一行一行的从引擎中读取出来，然后累加，性能比较低。

**count的用法：**

- count(主键)：InnoDB会遍历整张表，把每一行的id值给取出来，返回给服务层。服务层拿到后直接进行累加（主键不会为null）。
- count(非主键的字段)：InnoDB也会遍历整张表，把每一行的id值给取出来，返回给服务层。服务层会判断该值是否为空，不为空则会累加。如果该字段有not null约束则不用判断直接累加。
- count(1)：InnoDB也会遍历整张表，但不会取值。服务层对于返回的每一行，放一个数字“1”进去，直接按行进行累加。
- count(*)：InnoDB引擎并不会把全部字段取出来，而是专门做了优化，不取值，服务层直接按行进行累加。

**按效率排序：count(非主键的字段)<count(主键)<count(1)≈count(*)**

## 7.update优化

在InnoDB引擎中又三大特性：事务，外键，行级锁。

- InnoDB的行级锁是针对索引加的锁，不是针对记录加的锁，并且该索引不能失效，否则就会升级为表锁。（**即在更新的时候where后面的更新条件需要有索引，并且也要满足索引的使用规则**）。

- 避免频繁更新索引列。

- 使用in子句或者case语句来进行批量更新：

  ```MYSQL
  -- 单个更新
  UPDATE users
  SET status = 'active'
  WHERE user_id = 123;
  
  UPDATE users
  SET status = 'inactive'
  WHERE user_id = 456;
  
  -- 批量更新
  UPDATE users
  SET status = CASE
      WHEN user_id = 123 THEN 'active'
      WHEN user_id = 456 THEN 'inactive'
  END
  WHERE user_id IN (123, 456);
  ```

- 使用事务将多个update语句放在一个事务中，减少锁的竞争，确保数据的一致性和完整性。

# 八、视图/存储过程/触发器（进阶）

## 1.视图（view）

视图（view）是一种虚拟存在的表，视图中的数据并不在数据库中实际存在，行和列的数据来自定义视图中查询使用的表，并且是在使用视图时动态生成的。

### 1.基本语法

- 创建视图

  ```mysql
  create [or replace] view 视图名称[(列表名称)] as select语句 
  [with [cascaded|local] check option]
  ```

- 查询视图的语句跟查询表一样

  ```mysql
  select * from 视图名称
  ```

- 修改视图

  ```mysql
  create [or replace] view 视图名称[(列表名称)] as select语句 
  [with [cascaded|local] check option]
  #或者
  alter view 视图名称[(列表名称)] as select语句 
  [with [cascaded|local] check option]
  ```

- 删除视图

  ```mysql
  drop view [if exists] 视图名称
  ```


### 2.视图的检查选项

当使用with check option子句创建视图时，mysql会通过视图检查正在更改的每个行，例如插入，更新，删除以符合试图定义。

MySQL允许基于另一个视图创建，它还会检查依赖视图中的规则以保持一致性。为了确定检查的范围，MySQL提供了两个选项：CASCADED和LOCAL，默认为前者。

- cascaded：当视图v2中有cascaded的检查选项，v1中也视为加入了该检查选项。（视图v2是基于视图v1生成的）
  ![image-20241109142126695](MySQL笔记/image-20241109142126695.png)

- local：当视图v2有local的检查选项，则会去检查v1中是否有检查选项，如果有则会筛选出满足条件的选项，如果没有则跳过。（视图v2是基于视图v1生成的）

  ![image-20241109142529004](MySQL笔记/image-20241109142529004.png)

- 两者区别：cascaded的约束会向上传递，让上一个视图也带上cascade检查选项，而local只会向上检查上一个视图是否有检查选项。

### 3.视图的更新以及作用

要使视图可以更新，则需要保持视图中的行与基础表中的行之间的关系是一对一。如果视图包含以下任何一项，则视图不可更新：

1. 聚合函数或者是窗口函数
2. 去重distinct
3. 分组group by
4. 分组后筛选having
5. 联合查询union 或者 union all

作用：

- **简单**：视图不仅可以简化用户对数据的理解，也可以简化他们的操作。比如**那些经常被使用的查询可以定义为视图，从而使得用户不必为以后得操作每次都指定全部的条件。**
- **安全**：数据库可以授权，但不能授权到特定的行和列上。**可以通过视图用户只能查询和修改他们所见到的数据。**
- **数据独立**：**视图可以帮助用户屏蔽真的表结构变化带来的影响。**

## 2.存储过程

MySQL 的存储过程（Stored Procedure）是一组预编译的 SQL 语句，它们被存储在数据库服务器中，可以被应用程序调用。存储过程可以提高代码的复用性、减少网络传输开销，并且可以通过参数传递实现动态查询。

### 1.基本语法

- 创建

  ```mysql
  create procedure 存储过程名字(参数)
  begin
  	-SQL语句
  END;
  ```

- 调用

  ```mysql
  call 存储过程名字(参数)；
  ```

- 查看

  ```mysql
  select * from information_schema routines where routine_schema = '...'
  show create procedure 存储过程名字;
  ```

- 删除

  ```mysql
  drop procedure [if exists]存储过程名字;
  ```

### 2.变量

1. 系统变量：系统变量分为全局变量和会话变量。

   ```mysql
   # 查看系统变量
   show [session|global] variables like '...';
   select @@[session|global].系统变量名;
   #设置系统变量
   set [session|global] 系统变量名 = value;
   ```

2. 用户定义变量：用户根据需要自己定义变量，不用提前声明，直接用“@变量名”使用就行。作用域为当前连接。

   ```mysql
   SET @var_name = 'Hello, World!';
   SET @var_name := 'Hello, World!';
   #在查询中直接赋值
   SELECT @var_name := column FROM table LIMIT 1;
   SELECT column into @var_name FROM table LIMIT 1;
   #使用
   select @var_name;
   ```

3. 局部变量：根据需要定义在局部生效的变量，访问之前需要DECLARE声明。作用域在BEGIN...END内，可作为输入参数。

   ```mysql
   declare 变量名 变量类型 [default];
   #赋值
   set 变量名 = val;
   set 变量名 := val;
   SELECT @var_name := column FROM table
   ```

### 3.参数（in，out，inout）

![image-20241112160756916](MySQL笔记/image-20241112160756916.png)

```mysql
create procedure 存储过程名字(in,out,inout 参数名 参数类型)
begin
	-SQL语句
END;
```

### 4.循环

1.while：`WHILE` 循环在每次迭代前检查条件，如果条件为真，则执行循环体内的语句。

```mysql
[while_label:] WHILE condition DO
    statement_list
END WHILE [while_label]
```

2.repeat untill：`REPEAT` 循环类似于 `DO...WHILE` 循环，在每次迭代后检查条件，如果条件为真，则继续执行循环。

```mysql
[repeat_label:] REPEAT
    statement_list
UNTIL condition
END REPEAT [repeat_label]
```

3.loop：`LOOP` 是最基本的循环结构，它会一直执行直到遇到 `LEAVE` 语句退出循环，或者遇到`ITERATE`跳出当前循环。

```mysql
[loop_label:] LOOP
    statement_list
END LOOP [loop_label]
```

### 5.游标（cursor）

在MySQL中，游标（Cursor）是一种从数据库中获取多行记录并逐行处理的方法。游标允许你在存储过程中对查询结果集进行逐行操作。下面是游标的声明、打开、读取和关闭的基本语法和示例。

游标的生命周期：

1. **声明游标**：定义游标并关联一个查询。
2. **打开游标**：执行与游标关联的查询，获取结果集。
3. **读取游标**：从结果集中提取一行数据。
4. **关闭游标**：释放游标占用的资源。

语法：

1. 声明游标：声明必须在变量之前

```mysql
DECLARE cursor_name CURSOR FOR select_statement;
```

- `cursor_name` 是游标的名称。
- `select_statement` 是一个SELECT查询，用于定义游标的结果集。

2. 打开游标

```mysql
OPEN cursor_name;
```

3. 读取游标

```mysql
FETCH cursor_name INTO variable_list;
```

- `variable_list` 是一个或多个变量，用于存储从游标中读取的列值。

4. 关闭游标本

```mysql
CLOSE cursor_name;
```

- 条件处理程序（handler）

  在MySQL存储过程中，`HANDLER` 用于定义当特定条件发生时应采取的行动。最常见的用法是定义一个 `CONTINUE HANDLER` 或 `EXIT HANDLER` 来处理错误或特殊情况，例如当游标没有更多行可读取时。

  常见的 `HANDLER` 类型

  1. **CONTINUE HANDLER**：当指定的条件发生时，执行处理程序，然后继续执行后续的代码。
  2. **EXIT HANDLER**：当指定的条件发生时，执行处理程序，然后退出当前的块（如 `BEGIN...END` 块）。

  ```mysql
  DECLARE handler_type HANDLER FOR condition_value_or_sqlstate_value
      handler_statement;
  ```

### 6.存储函数

## 3.触发器

在MySQL中，触发器（Trigger）是一种特殊的存储过程，它在特定的数据库事件（如插入、更新或删除）发生时自动执行。触发器可以用于维护数据完整性、执行复杂的数据验证逻辑、记录审计日志等。

MySQL支持以下类型的触发器：

- **BEFORE 触发器**：在插入、更新或删除操作之前执行。
- **AFTER 触发器**：在插入、更新或删除操作之后执行。

触发器的语法：

```mysql
CREATE TRIGGER trigger_name
{BEFORE | AFTER} {INSERT | UPDATE | DELETE}
ON table_name
FOR EACH ROW
BEGIN
    -- 触发器体
END;
```

#  九、锁（进阶）

锁（Lock）是计算机科学和数据库系统中的一种重要机制，用于管理多个进程或线程对共享资源的并发访问。锁的主要目的是确保数据的一致性和完整性，防止多个进程或线程同时修改同一数据，从而避免数据冲突和不一致的情况。

- **锁的分类**：
  1. **按锁的粒度分类**：表锁、行锁、页锁。
  2. **按锁的类型分类**：共享锁、排他锁。
  3. **按锁的范围分类**：意向锁、间隙锁、临键锁。
  4. **按锁的持续时间分类**：短锁、长锁。
  5. **按锁的兼容性分类**：兼容锁、不兼容锁

## 1.全局锁

**全局锁就是对整个数据库实例加锁，加锁后整个实例就处于只读状态，后续的DML语句，DDL语句和已经更新操作的事务提交语句都将被阻塞。**

典型的使用场景就是做全库的逻辑备份，对所有的表进行锁定，从而获取一致性视图，保证数据的完整性。

![image-20241109215353434](MySQL笔记/image-20241109215353434.png)

mysql dump是mysql提供的一个数据备份的工具。

- 加全局锁

  ```mysql
  flush tables with read|write lock;
  ```

- 数据备份

  ```mysql
  mysqldump -u host_name -p password database_name > name.sql 
  # name.sql是指定存放的sql文件
  ```

- 解锁

  ```mysql
  unlock tables;
  ```

**全局锁存在的问题**：

1. 如果在主库上备份，那么在备份期间都不能执行更新删除等操作，业务基本上就得停摆。
2. 如果在从库上备份，那么在备份期间从库不能执行主库同步过来的二进制日志（binlog），会导致主从延迟。

在InnoDB引擎中，我们可以在备份时加上 --single-transaction 参数来完成不加锁的一致性数据备份：

```mysql
mysqldump -u(host_name) -p(password) database_name > name.sql 
# --single-transaction 是通过快照读实现的
```

## 2.表级锁（Table-Level Locks）

表级锁，每次操作锁住整张表。锁定粒度大，发生锁冲突的概率最高，并发度最低。

表级锁分为三类：

1. 表锁（table lock）
2. 元数据锁（meta data lock，MDL）
3. 意向锁（Intent Locks）

### 1.表锁

表锁主要分为两类：

1. **共享表锁**或称为**读锁**（read lock）

   - 多个事务可以同时持有共享表锁。
   - 如果有事务持有共享表锁，其他事务不能获得排他表锁（X锁）。
   - 适用于只读操作，如 `SELECT` 语句。

   ![image-20241110134003919](MySQL笔记/image-20241110134003919.png)

2. **排他表锁**或称为**写锁**（write lock）

   - 有一个事务可以持有排他表锁。
   - 如果有事务持有排他表锁，其他事务不能获得共享表锁（S锁）或排他表锁（X锁）。
   - 适用于写操作，如 `INSERT`、`UPDATE` 和 `DELETE` 语句。

   ![image-20241110134059123](MySQL笔记/image-20241110134059123.png)

加表锁：

```mysql
lock tables 表名1,.... read|write;
```

释放锁：

```mysql
unlock tables;
```

### 2.元数据锁（meta data lock，MDL）

MDL加锁过程是系统自动控制，无需显式使用，在访问一张表的时候会自动加上。MDL锁主要作用的维护表元数据的数据一致性，在表上有活动事务的时候，不可以对元数据进行写入操作。为了避免DML与DDL的冲突，保证读写的正确性。

在MySQL5.5中引用MDL，当对一张表进行增删改查的时候会加上**MDL读锁（共享锁）**；当对表结构进行变更操作的时候会加上**MDL写锁（排他锁**）。

![image-20241110142943609](MySQL笔记/image-20241110142943609.png)

**元数据锁存放在performance_schema数据库中的metadata_locks表中**：

```mysql
select object_type,object_schema,object_name,lock_type,lock_duration from performance_schema.metadata_locks;
```

### 3.意向锁（Intent Locks）

意向锁是数据库系统中用于管理多级锁定机制的一种锁。意向锁用于表示事务打算在某个数据项上获取锁，但尚未实际获取。通过意向锁，数据库系统可以确保在获取更低级别的锁之前，不会与其他事务发生冲突。

1. **意向共享锁（IS）：与表共享锁（read）兼容，与表排他锁（write）互斥。**

   ```mysql
   select ... lock in share mode # 添加意向共享锁
   select ... for share
   ```

2. **意向排他锁（IX）：与表共享锁（read）以及表排他锁（write）都互斥。**

   ```mysql
   #由DQL和DML语句和select ... for update添加
   ```

3. **意向锁之间不会互斥。**

**元数据锁存放在performance_schema数据库中的data_locks表中**：

```mysql
select object_schema,object_name,lock_type,lock_mode,lock_data from performance_schema.data_locks;
```

## 3.行级锁（Row-Level Locks）

行锁是数据库系统中一种细粒度的锁定机制，用于确保在并发环境下对表中特定行的访问是安全的。行锁可以显著提高系统的并发性能，因为它允许多个事务同时访问表中的不同行，而不会相互干扰。

行级锁分为三类：

1. 行锁（record lock）
2. 间隙锁（gap lock）
3. 临键锁（next-key lock）

### 1.行锁（record lock）

锁定单行记录的锁，防止其他事物对此进行更新和删除。在rc和rr的隔离级别支持。

行锁中也分为两类：

1. **共享锁（Shared Lock，S锁）**：允许多个事务同时读取同一行，但阻止任何事务修改该行。

   - 多个事务可以同时持有共享锁。
   - 如果有事务持有共享锁，其他事务不能获得排他锁（X锁）。
   - 适用于只读操作，如 `SELECT` 语句。

   ```mysql
   select ... lock in share mode # 添加共享锁
   select ... for share # 添加共享锁
   
   select ... for update # 添加排他锁
   ```

2. **排他锁（Exclusive Lock，X锁）**：阻止任何其他事务读取或修改同一行。

   - 有一个事务可以持有排他锁。
   - 如果有事务持有排他锁，其他事务不能获得共享锁（S锁）或排他锁（X锁）。
   - 适用于写操作，如 `INSERT`、`UPDATE` 和 `DELETE` 语句。

![image-20241110151928286](MySQL笔记/image-20241110151928286.png)

**注意**：

1. **针对唯一索引进行检索时，对已存在的记录进行等值匹配，将会自动优化成行锁**
2. **InnoDB的行锁是针对索引加的锁，不通过索引条件检索数据，InnoDB会对表中的所有记录加锁，此时行锁会升级为表锁。**

### 2.间隙锁（gap lock）/临键锁（next-key lock）

**间隙锁**锁定索引记录间隙（不含该记录），确保索引的间隙不变，防止其他事务在这个间隙中进行**insert**，产生幻读。在rr隔离级别支持。

- **防止幻读**：在可重复读（Repeatable Read）隔离级别下，为了防止其他事务在已读取的数据之间插入新数据，InnoDB 会使用间隙锁。
- **范围查询**：在执行范围查询时，InnoDB 会锁定查询范围内的所有间隙。

**临键锁**是行锁和间隙锁的组合，同时锁住数据和前面的间隙。在rr隔离级别支持。

- **防止幻读**：在可重复读（Repeatable Read）隔离级别下，为了防止其他事务在已读取的数据之间插入新数据，InnoDB 会使用临键锁。
- **范围查询**：在执行范围查询时，InnoDB 会使用临键锁来锁定查询范围内的所有记录及其前后的间隙。

默认情况下，InnoDB 存储引擎在可重复读（Repeatable Read）的事务隔离级别运行时，会使用临键锁（Next-Key Locks）进行搜索和索引扫描，以防止幻读。临键锁结合了行锁和间隙锁的功能，确保在事务执行期间，其他事务不能在已读取的数据之间插入新数据，从而避免幻读。

**注意**：

1. 索引上的**等值**查询（**唯一索引**），给不存在的记录加锁时，优化为间隙锁。

   ```MYSQL
   select * from students where id = 13 for share;
   # 当id = 13不存在的时候会锁住13所在的间隙
   ```

2. 索引上的**等值**查询（**非唯一索引**），会向右遍历时最后一个值不满足查询需求时，临键锁退化为间隙锁。

   ```mysql
   select * from students where math = 55 for share;
   ```

   ![image-20241110185256633](MySQL笔记/image-20241110185256633.png)

   - **不能插入的 `id`**：
     - `id = 6`
     - `id = 16`
   - **受临键锁影响的 `id` 范围**：
     - 不能插入 `id < 6` 的记录。
     - 不能插入 `id > 6` 且 `id < 16` 的记录。
     - 不能插入 `id > 16` 且 `id < 12` 的记录。

3. 索引上的**范围**查询（**唯一索引**），会将范围内的所有记录加上锁。

   ```mysql
   select * from students where id between 13 and 16 for share;
   # 13到16之间的数据都会被锁（包括13和16）
   ```
   
4. 索引上的**范围**查询（**非唯一索引**）：



# 十、InnoDB存储引擎

## 1.逻辑存储结构

![image-20241111160642759](MySQL笔记/image-20241111160642759.png)

InnoDB 存储引擎的逻辑存储结构主要包括以下几个部分：

1. **表空间（Tablespace）**：表空间（即ibd文件）是有一个或者多个数据文件组成，用于存储iInnoDB表的数据。**默认情况下每一个表会有一个表空间**。
2. **段（Segment）**：分为数据段，索引段，回滚段等，InnoDB是索引组织表，数据段就是B+树的叶子结点，索引段就是B+树的非叶子结点。段是由每一个或者多个区构成。
3. **区（Extent）**：表空间中的单元结构，每个区的大小通常会1MB（64个页面），当需要分配空间给某个段时，InnoDB会从表空间中分配一个或者多个区。
4. **页（Page）**：InnoDB中的最小的磁盘管理单元，大小通常为16KB。每一页可以存储多条记录。页有不同的类型，包括数据页，索引页，undo页，系统页等，为保证页的连续性，InnoDB每次会从磁盘申请4-5个区。
5. **行（Row）/记录（Record）**:InnoDB的数据是按行进行存放的，每行会包含实际的数据字段以外还会存放元数据信息，如**事务的id**和**回滚指针**。

## 2.架构

![image-20241111163935594](MySQL笔记/image-20241111163935594.png)

## 3.事务原理

基础概念在第四章事务有所讲到。

事务的**原子性**，**一致性**，以及**持久性**是由redo log（重做日志）和undo log（回滚日志）实现的。而**隔离性**是由锁和MVCC（多版本并发控制）实现的。

![image-20241112104826265](MySQL笔记/image-20241112104826265.png)

### 1.redo log

重做日志，记录的是事务提交时数据页的物理修改，**是用来实现事务的持久性。**

该日志文件由两部分组成：重做日志缓冲（redo log buffer）以及重做日志文件（redo log file），前者是在内存中，后者是在磁盘中。当事务提交之后会把所有修改信息都存在到该日志文件中，用于再刷新脏页到磁盘，发生错误时，进行数据恢复使用。

![image-20241112112307120](MySQL笔记/image-20241112112307120.png)

在事务执行的过程中，对数据库的每一次更改操作都会首先记录在日志缓冲区中，当事务提交的时，日志缓冲区中的日志记录也会被**同步**写入到日志文件中，在某些情况下，日志缓冲区的日志记录也会定期**异步**的写入到日志文件中，以减少磁盘I/O的操作频率。

日志文件通常是循环使用的当一个日志文件写满后，会切换到下一个日志文件。当所有日志文件都写满后，会从头开始覆盖旧的日志记录。

### 2.undo log

回滚日志是数据库系统中用于支持事务的**回滚**操作和**多版本并发控制（MVCC）**的重要机制。它记录了事务执行过程中对数据的旧版本信息，以便在需要时恢复数据到事务开始前的状态。

- **日志记录**：每个回滚日志记录描述了一个特定的数据库**更改（DML）**操作，包括旧版本的数据。
- **段（Segment）**：回滚日志通常存储在单独的段中，这些段可以是独立的文件或表空间的一部分

**回滚日志的清理：**

- **垃圾回收（Garbage Collection）**：为了防止回滚日志无限增长，数据库系统会定期清理不再需要的回滚日志记录。具体步骤如下：
  - **检查活跃事务**：确定当前活跃事务的列表。
  - **清理记录**：删除所有不再需要的回滚日志记录，即那些不再被任何活跃事务或读视图引用的记录。（例如insert语句产生的日志在事务提交后就会被删除，而在update和delete的时候不仅在回滚时需要，在快照读的时候也需要，不会理解被删除）

## 4.MVCC（多版本并发控制）

### 1.基本概念

**多版本并发控制（Multi-Version Concurrency Control，简称 MVCC）**是数据库系统中的一种并发控制机制，用于提高并发性能，同时确保数据的一致性。MVCC 通过为数据项生成多个版本来实现这一点，每个版本对应于事务的不同时间点。

- 当前读：读取的是记录的最新版本，读取时还要保证其他并发事务不能修改当前记录，所以会对读取的记录进行加锁。如select ... for update, select ... for share,update,insert,delete都是当前读。
- 快照读： 一般的select（不加锁）就是快照读，读取的是记录数据的可见版本，有可能是历史数据，不加锁，是非阻塞读。
  - 在RC隔离级别下：每次select都会生成一个快照读。
  - 在RR隔离级别下：开始事务后第一个不同的select语句才是快照读。
  - 在S隔离级别下：快照读会变成当前读（加上表锁）。

### 2.MVCC的实现原理

- 记录中的隐藏字段：DB_ROW_ID（仅在没有主键的时候才会有），DB_TRX_ID，DB_ROLL_PTR。可以在表文件（ibd）文件中用下面的命令来查看字段详细：

  ```mysql
  ibd2sdi 表文件名.ibd
  ```

  - DB_ROW_ID：隐藏主键
  - DB_TRX_ID：最近修改事务的ID，记录插入这条记录或者最后一次修改该记录事务的ID。
  - DB_ROLL_PTR：回滚指针，指向这条记录的上一个版本，用于配合undo log，指向上一个版本。

- undo log版本链

  ![image-20241112135137937](MySQL笔记/image-20241112135137937.png)

  不同的事务或相同的事务对同一条数据进行修改，会让该数据的undo log日志生成一条记录版本的链表，链表头部是最近的旧记录，链表尾部是最早的旧记录。

- readview（读视图）

  读视图是快照读SQL执行时MVCC提取数据的依据，记录并维护系统当前活跃事务的id。包含四个核心字段：m_ids、min_trx_id、max_trx_id、creator_trx_id。

  1. m_ids：当前活跃事务id的集合。
  2. min_trx_id：最小活跃事务的id
  3. max_trx_id：预分配事务id，当前最大事务id+1（因为事务id是自增的）
  4. creator_trx_id：读视图创建者的id

  **版本链数据访问规则：**

  1. trx_id = creator_trx_id ->可以访问，说明数据是当前事务更改的。

  2. trx_id < min_trx_id ->可以访问，说明数据已经提交。

  3. trx_id > max_trx_id ->不可访问，说明该事务是在readview生成之后才开启。

  4. min_trx_id  <= trx_id  <= max_trx_id & trx_id not in m_ids ->可以访问，说明数据已经提交。

     在不同的隔离级别下，生成readview的时机不同。

     RC：在事务中的每次执行快照读的时候生成readview。

     ![image-20241112142301183](MySQL笔记/image-20241112142301183.png)

     RR：仅在事务中第一次执行快照读的时候生成readview。

     ![image-20241112142336805](MySQL笔记/image-20241112142336805.png)

# 十一、其他问题

## 1.远程连接MySQL数据库的步骤

1. 将系统中的防火墙3306端口打开。

   ```mysql
   #在ubuntu系统中的防火墙默认是ufw
   #查看防火墙状态
   ufw status 
   #放行3306端口
   ufw allow 3306
   #重启防火墙
   ufw reload
   ```

2. 给角色授予权限。

   ```mysql
   #创建用户
   CREATE USER 'newuser'@'localhost' IDENTIFIED BY 'password';
   # 给予权限
   GRANT permission_type ON database_name.* TO 'username'@'host';
   ```

3. 远程登录。

