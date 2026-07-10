---
name: df-search-condition
description: >
  SearchCondition reflection-based query building for DF Framework declarative search.
  Use when creating search/filter conditions: xxxField, xxxLikeField, xxxHql,
  getMoreHql, IN clauses, paging and sorting fields.
user-invocable: false
---

# DF Framework - SearchCondition Skill

> **Canonical reference (verified against jar sources):**
> `/Users/suraphol/workspace@DF8/df_framework/docs/agent-guide/base-classes.md`
> (section "SearchCondition / SearchResult")

## How It Works

`SearchCondition` (`com.depthfirst.framework.search`) builds the HQL WHERE clause
**by reflection over the subclass's own bean properties**. For each property `xxx`
declared on the subclass (not on `SearchCondition` itself) whose value passes
`hasValue()`:

| Companion getter on the subclass | Effect |
|---|---|
| (none) | `o.xxx = ?` |
| `String getXxxField()` → `"o.name"` | overrides the column path (`.`-less names get `o.` prefix) |
| `String getXxxLikeField()` → `"o.name"` | `upper(o.name) like upper(?)`, value wrapped `%value%` |
| `String getXxxHql()` | replaces the generated condition entirely |
| `Object getXxxValue()` | substitutes the bound parameter value |
| property is array with >1 element | `o.xxx in (?, ?, …)` |

All conditions are ANDed. Override hooks: `getMoreHql()` (extra static conditions),
`getJoinDomain()` (e.g. `"join o.itemList item"`), `getSelectHql()`,
`getSelectCountHql()`, `getGroupByHql()`, `reset()` (for `cmd=resetSearch`).

Paging/sorting state bound from JSP hidden fields: `orderBy`, `orderDesc` (`"1"`=desc),
`position` (row offset), `pageSize` (default 10).

## Example

```java
public class ProductCondition extends SearchCondition {
    private String name;                                 // → upper(o.name) like upper(?)
    public String getNameLikeField() { return "o.name"; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    private Long prodTypeId;                             // → o.prodType.id = ?
    public String getProdTypeIdField() { return "o.prodType.id"; }
    public Long getProdTypeId() { return prodTypeId; }
    public void setProdTypeId(Long prodTypeId) { this.prodTypeId = prodTypeId; }

    public String getMoreHql() { return "o.isActive = 'Y'"; }
}
```

Register in struts-config:

```xml
<set-property property="searchConditionClassName" value="com.depthfirst.project.ts.domain.ProductCondition" />
```

## Rules

- Getter AND setter required for a property to participate (write method must exist).
- Use `SearchCondition.hasValue(obj)` for all null/empty checks (handles null, empty
  string, empty array, empty collection).
- `SearchResult` = `int size` (total count) + `BaseDomain[] data` (current page) +
  `boolean processed` (true after a search ran — JSPs use it for the "no data" message).
