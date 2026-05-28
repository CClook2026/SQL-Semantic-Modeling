---
name: sql-semantic-modeling
description: Maintains evidence-driven SQL semantic models and generates base SQL drafts. Use when initializing or updating SQL semantic models, remembering natural language or SQL as metrics/relationships/entities/business terms, auditing model conflicts, or when generating SQL or SQL-related code logic.
---

# SQL Semantic Modeling

## Purpose

Use this skill to maintain a lightweight SQL semantic model and to generate base SQL drafts before project-specific code conversion.

The model is evidence-driven. It separates:

- `entities`: business objects, table mappings, primary keys, soft-delete rules, stable enums, and evidence-backed field-level foreign keys.
- `relationships`: named reusable entity associations or business paths only.
- `metrics`: business metric definitions, parameters, measures, filters, paths, examples.
- `business_terms`: scoped natural-language terms and aliases.
- `evidence`: where each entity or relationship fact came from.

## Always Follow

1. Keep `relationships` pure: only describe named entity associations or reusable business paths. Do not store metric filters, query parameters, or business measures in relationships.
2. Keep `entities` minimal: table mapping, primary key, soft delete, stable enum fields, evidence-backed field-level foreign keys, and confirmed stable semantics only. Ordinary query fields usually belong in `metrics`.
3. Treat `entities.*.foreign_keys` as atomic field facts only, such as `sales_order.customer_id -> customer.id`. Do not put filters, measures, query parameters, path names, or multi-hop chains in entity foreign keys.
4. Prefer confirmed `relationships` when generating SQL. Use entity foreign keys only as fallback path hints when no relationship path exists or when auditing missing relationships.
5. `business_terms` must be scoped by entity, metric, or domain context. Do not treat words like "已过账", "数量", or "金额" as global truths.
6. Initializing or updating `entities`, entity foreign keys, and `relationships` requires evidence. If there is no evidence, keep the item as draft and do not treat it as confirmed.
7. Conflicting updates must be confirmed by the user before changing existing model facts.
8. Generate base SQL only. Let the outer task convert it to `LambdaQueryWrapper`, XML, annotations, `MD.query*`, or other project-specific styles after checking local patterns.
9. When generating SQL for delete semantics, never generate physical `DELETE`. Generate a logical delete `UPDATE ... SET <soft_delete_field> = 1 ...` using the modeled soft-delete field, usually `deleted`.
10. Do not compile or run validation commands unless the user explicitly asks.

## Files

Default project files live under:

```text
.cursor/skills/sql-semantic-modeling/semantic_model/
```

Read these files before using the model:

- `DATA_SOURCE.md`: user-maintained contract describing available data sources and how to interpret them.
- `semantic-model.yaml`: current semantic model.
- `evidence.yaml`: evidence registry and confidence policy.

`DATA_SOURCE.md` is an interface contract, not a connector. Follow its instructions to read local docs, DDL, schema exports, common SQL, relation notes, or other user-provided sources. Do not assume a fixed external data format.

## Commands

### `/sql-semantic init`

Build an initial draft model from the codebase and any sources declared in `DATA_SOURCE.md`.

Look for evidence from:

- Entity-table mapping: `@TableName`, `@Table`, XML `resultMap`, Mapper, Repository.
- Entity foreign key evidence: database physical foreign keys, DDL constraints, explicit schema relation notes, exported model relation metadata, repeated joins, Service batch `IN` lookups.
- Relationship evidence: XML `join`/`on`, `association`, `collection`, Service assembly, batch `IN` queries, source-declared relation notes.
- Query logic: `LambdaQueryWrapper*`, `QueryWrapper`, `MD.query*`, `@Select`, XML SQL.
- Existing SQL examples that reveal logical chains.

Output or write only evidence-backed candidates. Mark uncertain inference as `draft` with `confidence: low`. If evidence only proves `table.field -> other_table.id`, record it as an entity foreign key first; promote it to a `relationship` only when the association is reusable, named, or business-meaningful.

### `/sql-semantic update`

Refresh the model from sources declared in `DATA_SOURCE.md`.

Use this for schema docs, field comments, dictionary values, source-declared relationships, DDL, SQL examples, or other external data. Produce a diff first. Do not silently overwrite existing facts.

### `/sql-semantic remember`

Use user-provided natural language or SQL to add or update semantic facts.

Typical additions:

- New or updated `metrics`.
- Scoped `business_terms`.
- Metric parameters, measures, filters, examples.
- Evidence-backed `entities`, entity foreign keys, or `relationships`.

If the new input conflicts with existing facts, stop and ask the user how to resolve it.

### `/sql-semantic generate`

Generate a base SQL draft from the current semantic model.

Process:

1. Match user intent to scoped `business_terms`.
2. Select the best `metric`.
3. Resolve parameters, measure, filters, and explicit relationship paths.
4. If no relationship path is available, try to connect entities through `entities.*.foreign_keys`. Treat this as a draft inferred path, report it as lower confidence, and cite each foreign key used.
5. Generate SQL with default soft-delete filters where modeled.
6. If the intent is deletion, generate logical delete SQL only: `UPDATE <table> SET <soft_delete_field> = 1 WHERE ...`; do not generate `DELETE FROM`.
7. Report uncertainty and cite the model facts used.

### `/sql-semantic audit`

Review the semantic model for:

- Entities, entity foreign keys, or relationships without evidence.
- Conflicting joins for the same entity pair.
- Relationships that duplicate or contradict entity foreign keys.
- Missing relationships that should be promoted from repeatedly used foreign-key paths.
- Global terms that should be scoped.
- Metrics with duplicated business meaning.
- Metrics whose examples disagree with parameters, filters, or measures.
- Relationships carrying filters or measures.

## Conflict Handling

When a new fact conflicts with an existing fact, present the conflict clearly and ask the user to choose. Do not auto-fix.

Conflict examples:

- Existing relationship: `delivery_note.rel_sls_order_id = sales_order.id`; new source says `delivery_note.so_code = sales_order.so_code`.
- Existing entity foreign key: `delivery_note.rel_sls_order_id -> sales_order.id`; new source says it references `sales_order.so_code`.
- Existing term: delivery note "已过账" means `biz_status = POSTED`; new SQL uses `status = AUDITED`.
- Existing metric measure is `settle_qty`; new SQL says the same metric should sum `actual_qty`.

Resolution options should usually include:

- Keep existing fact and record the new input as an exception or low-confidence candidate.
- Update the existing fact.
- Add a scoped new fact.
- Ask for more evidence.

## Model Boundary

This skill does not own project implementation style. For SQL-related coding:

1. Use this skill to produce the base source SQL and explain semantic assumptions.
2. Then inspect the project module's existing style.
3. Convert the SQL into the local pattern only after the base SQL is clear.

Do not put ordinary fields into `entities` just because they appear in one query. Prefer:

- `entities.*.foreign_keys` only for evidence-backed fields that reference another entity key.
- `metrics.parameters` for query inputs such as contract code or id.
- `metrics.measure` for aggregation fields.
- `metrics.filters` for metric-specific state or time constraints.
- `business_terms` for scoped natural-language aliases.

