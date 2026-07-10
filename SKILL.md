---
name: df-framework
description: >
  DF Framework architecture patterns and coding conventions for Java web applications
  using Struts 1.x + Spring 2.x + Hibernate 3.x + Oracle 11g + JDK 1.8.
  Covers all layers (Action, Service, DAO, Model), XML configuration,
  HBM mapping, Oracle patterns, JSP/Bootstrap views, and iReport/JasperReports.
user-invocable: false
---

# DF Framework Skill

## Overview

DF Framework เป็น Java Web Application Framework ประกอบด้วย:

- **Struts 1.x** — MVC (DispatchAction)
- **Spring 2.x** — DI, AOP (XML config only)
- **Hibernate 3.x** — ORM (HBM XML mapping only)
- **Oracle 11g** — Database (ojdbc8)
- **JDK 1.8** — NO Stream API, NO lambdas
- **Bootstrap 5.3 + AdminLTE 4** — Current UI
- **iReport 3.0 / JasperReports 3.0** — Reports

## Critical Constraints

- **NO annotations** — ทุกอย่างใช้ XML configuration
- **NO Stream API / lambdas** — JDK 1.8 style เท่านั้น ใช้ traditional for loops
- **NO custom DAOs** — ใช้ shared baseDomainDAO เท่านั้น
- **NO native SQL** — ใช้ HQL เท่านั้น
- **NO JPA annotations** — ใช้ HBM XML mapping เท่านั้น

## Canonical Reference

คู่มือฉบับเต็มที่ verify ทุก signature กับ source ใน `df_framework.jar` แล้ว อยู่ที่
`/Users/suraphol/workspace@DF8/df_framework/docs/agent-guide/` (README.md เป็นสารบัญ) —
ถ้าเนื้อหาใน skill ขัดกับคู่มือนั้น ให้ยึดคู่มือใน repo เป็นหลัก

## Supporting Files

Detailed patterns for each area:

### Layer Architecture
- [Action Layer](${CLAUDE_SKILL_DIR}/layer/action.md) — Struts DispatchAction, doSave/doDelete, processCommit/processRollback
- [Service Layer](${CLAUDE_SKILL_DIR}/layer/service.md) — BaseDomainService, HQL queries, transaction naming
- [DAO Layer](${CLAUDE_SKILL_DIR}/layer/dao.md) — Shared baseDomainDAO, audit trail, CRUD
- [Model Layer](${CLAUDE_SKILL_DIR}/layer/model.md) — BaseDomain, fields, collections, display helpers
- [SearchCondition](${CLAUDE_SKILL_DIR}/layer/search-condition.md) — reflection-based WHERE building: xxxField/xxxLikeField/xxxHql, getMoreHql, paging

### Configuration
- [web.xml](${CLAUDE_SKILL_DIR}/config/web-xml.md) — Servlet 2.3, filter chain, session config
- [applicationContext.xml](${CLAUDE_SKILL_DIR}/config/applicationContext-xml.md) — Spring beans, transaction, interceptors
- [struts-config.xml](${CLAUDE_SKILL_DIR}/config/struts-config-xml.md) — Action mappings, form beans
- [hibernate-cfg.xml](${CLAUDE_SKILL_DIR}/config/hibernate-cfg-xml.md) — SessionFactory, C3P0, Oracle dialect

### Database
- [Hibernate Mapping](${CLAUDE_SKILL_DIR}/database/hibernate-mapping.md) — HBM XML, AutoSequenceIdentifierGenerator, naming conventions
- [Oracle Patterns](${CLAUDE_SKILL_DIR}/database/oracle-patterns.md) — NLS_SORT, sequences, HQL, error handling

### View
- [JSP & Bootstrap](${CLAUDE_SKILL_DIR}/view/jsp-bootstrap.md) — Struts Nested Tags, BS5/AdminLTE 4, form validation, pagination

### Report
- [iReport 3.0](${CLAUDE_SKILL_DIR}/report/ireport3.md) — JRXML, Thai fonts, Garuda headers, Buddhist Era dates, ReportDataService wiring

### Utilities & File Upload
- [Utilities & File Upload](${CLAUDE_SKILL_DIR}/util/util-fileupload.md) — FormatUtil/DateUtil/LabelValueBeanUtil/HibernateLazyUtil quick map, UploadFileService fileId flow
