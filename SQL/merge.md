# MERGE 语句

`MERGE` 用一条语句同时完成 **插入 / 更新 / 删除**，常用来把"源数据"同步到"目标表"（即 upsert）。

## 基本语法

```sql
MERGE INTO 目标表 AS T
USING 源数据    AS S
ON  T.关联键 = S.关联键               -- 匹配条件
WHEN MATCHED THEN                     -- 两边都有：更新
    UPDATE SET T.列 = S.列
WHEN NOT MATCHED [BY TARGET] THEN     -- 只有源有：插入
    INSERT (列1, 列2) VALUES (S.列1, S.列2)
WHEN NOT MATCHED BY SOURCE THEN       -- 只有目标有（可选）：通常删除
    DELETE;
```

## 执行流程

1. 按 `ON` 条件，把目标表和源数据做一次匹配。
2. 每行根据匹配结果走到三种分支之一：
   - `MATCHED`：两边都有 → 更新
   - `NOT MATCHED BY TARGET`：源有目标没有 → 插入
   - `NOT MATCHED BY SOURCE`：目标有源没有 → 删除（可选）

## 示例：同步员工表

```sql
MERGE INTO Employees AS Target
USING (VALUES
    ('John', 'Doe',  'john.doe@email.com',  55000, '2024-02-10'),
    ('Jane', 'Smith','jane.smith@email.com',65000, '2024-02-09')
) AS Source (FirstName, LastName, Email, Salary, HireDate)
ON Target.Email = Source.Email
WHEN MATCHED THEN
    UPDATE SET Salary = Source.Salary, HireDate = Source.HireDate
WHEN NOT MATCHED THEN
    INSERT (FirstName, LastName, Email, Salary, HireDate)
    VALUES (Source.FirstName, Source.LastName, Source.Email, Source.Salary, Source.HireDate);
```

效果：

- Email 已存在 → 更新薪资和入职日期
- Email 不存在 → 新增一条员工记录

## 常见用法

- **Upsert（有则更新，无则插入）**：只写 `WHEN MATCHED` + `WHEN NOT MATCHED`
- **全量同步**：再加 `WHEN NOT MATCHED BY SOURCE THEN DELETE`
- **条件更新**：`WHEN MATCHED AND T.Salary <> S.Salary THEN UPDATE ...`

## 注意事项

- 在 SQL Server 中，`MERGE` 语句末尾的分号 `;` **必须**有。
- `ON` 只用于匹配，不要当成过滤条件；过滤应放在 `WHEN ... AND ...` 里。
- 源数据中关联键若有重复，会报错，需先去重。
- 各数据库差异：SQL Server / Oracle 原生支持；PostgreSQL 15+ 才支持；MySQL 没有，用 `INSERT ... ON DUPLICATE KEY UPDATE` 替代。

