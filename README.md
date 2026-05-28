# SQL Semantic Modeling Skill

用于维护证据驱动的 SQL 语义模型，并在转换为项目代码风格前生成基础 SQL 草稿。

## 适用场景

- 初始化或更新 SQL 语义模型。
- 将自然语言、SQL 示例沉淀为指标、关系、实体或业务术语。
- 审计模型中的冲突、缺失证据和重复语义。
- 根据语义模型生成基础 SQL。

## 核心模型

- `entities`：业务对象、表映射、主键、软删除、稳定枚举、字段级外键事实。
- `relationships`：已命名、可复用的实体关联或业务路径。
- `metrics`：业务指标定义，包括参数、度量、过滤、路径和示例。
- `business_terms`：有作用域的自然语言术语和别名。
- `evidence`：实体、外键、关系和指标事实的来源。

## 常用命令

- `/sql-semantic init`：从项目代码和数据源初始化语义模型草稿。
- `/sql-semantic update`：根据数据源刷新模型，先产出 diff，不静默覆盖事实。
- `/sql-semantic remember`：把用户提供的自然语言或 SQL 记录为语义事实。
- `/sql-semantic generate`：从当前语义模型生成基础 SQL，并说明使用的模型事实和不确定性。
- `/sql-semantic audit`：检查模型中无证据、冲突、重复和边界错误的问题。

## 文件结构

```text
.
├── SKILL.md
└── semantic_model/
    ├── DATA_SOURCE.md
    ├── evidence.yaml
    └── semantic-model.yaml
```

使用前先在 `semantic_model/DATA_SOURCE.md` 中声明项目可用的数据源，例如 DDL、schema 导出、关系说明、常用 SQL 或代码位置。
