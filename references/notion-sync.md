# Notion Synchronization

Use the installed Notion connector and follow the active `notion` Skill's safe-update rules.

## Resolve the destination

Use `references/notion-destination.local.md` as the optional machine-local destination record. This file is intentionally excluded from Git.

1. If the local destination record exists, read it and fetch the recorded database. Continue only when the workspace, database title, schema, and data-source ID still match.
2. If the local destination record does not exist, search the connected workspace for the exact database title `创造性AI创意日志`.
3. Reuse one exact compatible match. Stop and report a conflict when multiple exact matches exist.
4. When no compatible database exists, ask for permission to create one in the user's private workspace root. Do not choose a teamspace or shared parent without explicit direction.
5. After locating or creating the database, write the exact workspace name, authenticated user name, database ID, database URL, and data-source ID to `references/notion-destination.local.md`.
6. Never commit the local destination record.

Create a missing database with this schema:

```sql
CREATE TABLE (
  "标题" TITLE,
  "主题" RICH_TEXT,
  "领域" SELECT('研究':blue, '写作':purple, '命名':pink, '内容':orange, '产品':green, '创造性解题':yellow, '其他':gray),
  "类型" SELECT('创意方案':blue, '研究设想':purple, '创作成果':green),
  "状态" SELECT('已选择':blue, '执行中':yellow, '已验证':green, '已归档':gray),
  "摘要" RICH_TEXT,
  "来源" URL,
  "标签" MULTI_SELECT('AI':blue, '研究':purple, '写作':pink, '产品':green, '设计':orange, '实验':yellow, '其他':gray),
  "记录编号" UNIQUE_ID PREFIX 'CAI',
  "创建时间" CREATED_TIME,
  "最后编辑时间" LAST_EDITED_TIME
)
```

Create these views when they do not already exist:

- `最近成果`: table, sort `创建时间` descending
- `按状态看板`: board, group by `状态`
- `研究想法`: table, filter `领域 = 研究`, sort `最后编辑时间` descending
- `创作项目`: table, filter `类型 = 创作成果`, sort `最后编辑时间` descending
- `已归档`: table, filter `状态 = 已归档`, sort `最后编辑时间` descending

## Synchronization gate

Synchronize only after the user approves the final result or explicitly calls it final. Treat that approval as authorization to write this result to the configured database.

Never synchronize:

- Rejected directions or rough drafts
- Long-term memory preferences
- Credentials, API keys, private tokens, or clearly sensitive content
- A result whose title, source, or destination remains ambiguous

## Read before writing

1. Fetch the database before every write.
2. Confirm that the data source and expected property names still exist.
3. Query the data source for the exact `标题` and `来源`. If SQL querying is unavailable, search within the data source and fetch every candidate before comparing exact property values.
4. Update one unambiguous match, create a record when no match exists, and stop with a conflict report when multiple matches exist.
5. Fetch an existing record before updating it. Preserve user and collaborator edits that the requested change does not replace.
6. Prefer targeted property or content updates over full-page replacement.

Use this exact schema:

| Property | Type | Allowed values |
|---|---|---|
| 标题 | Title | Final result title |
| 主题 | Text | Stable topic used to group related results |
| 领域 | Select | 研究、写作、命名、内容、产品、创造性解题、其他 |
| 类型 | Select | 创意方案、研究设想、创作成果 |
| 状态 | Select | 已选择、执行中、已验证、已归档 |
| 摘要 | Text | Dense summary |
| 来源 | URL | Primary paper or webpage when one exists |
| 标签 | Multi-select | AI、研究、写作、产品、设计、实验、其他 |
| 记录编号 | Unique ID | Read-only, prefix `CAI` |
| 创建时间 | Created time | Read-only |
| 最后编辑时间 | Last edited time | Read-only |

## Record content

Before creating or updating a page, read the current Notion-flavored Markdown specification exposed by the connector. Write these sections and omit only sections that truly do not apply:

```markdown
# 原始问题

[The user's original question or a faithful concise version]

# 已核实的事实与来源

[Verified claims with inline links]

# 曾考虑的方向

[Compact summary of the explored alternatives]

# 用户选定的方向

[The approved direction and selection rationale]

# 完整成果

[The final approved result]

# 风险与未决问题

[Known limitations and open questions]

# 下一步

[Concrete next actions]
```

Do not include the page title again in the content when the Notion create-page operation already sets the title property.

## Failure handling

Deliver the result in chat even when Notion is unavailable. State `尚未同步到 Notion` and preserve the exact content needed for a retry. Do not claim success without fetching the created or updated record after the write.
