---
name: df-oracle-patterns
description: >
  Oracle 11g database patterns for DF Framework.
  Use when working with Oracle-specific features: NLS_SORT=THAI_DICTIONARY,
  AutoSequenceIdentifierGenerator, HQL query conventions, Oracle exception handling
  (ORA-00001/01400/02292), optimistic locking, and audit trail.
user-invocable: false
---

# DF Framework - Oracle Database Patterns Skill

## Overview

**Database:** Oracle 11g with Hibernate 3.x abstraction layer

**Driver:** ojdbc8.jar (`oracle.jdbc.driver.OracleDriver`)

**Dialect:** `org.hibernate.dialect.OracleDialect`

**Key Principle:** ใช้ HQL ผ่าน Hibernate เป็นหลัก ไม่ใช้ native SQL โดยตรง ยกเว้น session-level settings

---

## Oracle Connection Configuration

### Real Configuration from hibernate.properties

**Location:** `/WebContent/WEB-INF/hibernate.properties`

```properties
# JDBC Driver (wrapped by JavaMelody for monitoring)
hibernate.connection.driver_class=net.bull.javamelody.JdbcDriver
hibernate.connection.driver=oracle.jdbc.driver.OracleDriver

# Oracle Connection
hibernate.connection.url=jdbc:oracle:thin:@192.168.5.200:1521:dfdb
hibernate.connection.username=doe_skill
hibernate.connection.password=admin

# Oracle Dialect
hibernate.dialect=org.hibernate.dialect.OracleDialect

# C3P0 Connection Pool
hibernate.c3p0.min_size=0
hibernate.c3p0.max_size=1
hibernate.c3p0.timeout=1800
```

### Connection URL Format

```
jdbc:oracle:thin:@{host}:{port}:{sid}
```

| Component | Example | Description |
|-----------|---------|-------------|
| Protocol | `jdbc:oracle:thin` | Oracle Thin JDBC driver |
| Host | `192.168.5.200` | Database server IP/hostname |
| Port | `1521` | Oracle listener port (default) |
| SID | `dfdb` | Oracle instance name |

---

## Thai Dictionary Sorting (NLS_SORT)

### Real Configuration from applicationContext.xml

**Location:** `/WebContent/WEB-INF/applicationContext.xml` (line 66-71)

```xml
<bean id="threadSqlInterceptor" class="com.depthfirst.framework.interceptor.ThreadSqlInterceptor">
    <property name="hibernateTemplate" ref="hibernateTemplate" />
    <property name="sqlList"><list>
        <value>ALTER SESSION SET NLS_SORT=THAI_DICTIONARY</value>
    </list></property>
</bean>
```

### How It Works

```
Client Request
    │
    ▼
baseServiceWrapper (ProxyFactoryBean)
    │
    ├── rollbackDomainInterceptor
    │
    └── threadSqlInterceptor ──► ALTER SESSION SET NLS_SORT=THAI_DICTIONARY
            │
            ▼
    Service Method Execution (with Thai-sorted queries)
```

- `ThreadSqlInterceptor` runs SQL statements **before** every service method call
- Sets Oracle session-level NLS_SORT to `THAI_DICTIONARY`
- ทำให้ ORDER BY สำหรับข้อมูลภาษาไทยเรียงลำดับถูกต้อง (ก-ฮ)
- ไม่ต้อง set ใน SQL แต่ละคำสั่ง เพราะ interceptor จัดการให้ทุก session

### Thai Sorting Behavior

```sql
-- Without NLS_SORT=THAI_DICTIONARY:
-- กรุงเทพ, ชลบุรี, กาญจนบุรี (sorted by Unicode codepoint)

-- With NLS_SORT=THAI_DICTIONARY:
-- กรุงเทพ, กาญจนบุรี, ชลบุรี (sorted by Thai dictionary order)
```

### Interceptor Registration

```xml
<bean id="baseServiceWrapper" class="org.springframework.aop.framework.ProxyFactoryBean" abstract="true">
    <property name="interceptorNames">
        <list>
            <value>rollbackDomainInterceptor</value>
            <value>threadSqlInterceptor</value>
        </list>
    </property>
</bean>
```

---

## Sequence-Based ID Generation

### AutoSequenceIdentifierGenerator

ทุก entity ใช้ `AutoSequenceIdentifierGenerator` สำหรับ Oracle sequence

**Pattern from HBM files:**

```xml
<id name="id" type="long" unsaved-value="0">
    <column name="PROVINCE_ID" not-null="true"/>
    <generator class="com.depthfirst.framework.hibernate.AutoSequenceIdentifierGenerator"/>
</id>
```

### Sequence Naming Convention

```
Table Name          → Sequence Name (auto-created)
─────────────────────────────────────────────────
TM_PROVINCE         → SEQ_TM_PROVINCE
TM_AMPHUR           → SEQ_TM_AMPHUR
T_UMS_MODULE        → SEQ_T_UMS_MODULE
T_DLA_WEB_BOARD     → SEQ_T_DLA_WEB_BOARD
```

### All Entities Using AutoSequenceIdentifierGenerator

**From ums.hbm.xml:**

| Entity | Table | ID Column |
|--------|-------|-----------|
| UmsModule | T_UMS_MODULE | MODULE_ID |
| UmsPageType | T_UMS_PAGE_TYPE | PAGE_TYPE_ID |
| UmsPage | T_UMS_PAGE | PAGE_ID |
| UmsRole | T_UMS_ROLE | ROLE_ID |
| UmsRolePrivilege | T_UMS_ROLE_PRIVILEGE | PRIV_ID |
| UmsUser | T_UMS_USER | USER_ID |
| UmsUserRole | T_UMS_USER_ROLE | USER_ROLE_ID |
| UserUsageLog | T_UMS_USER_USAGE | USAGE_ID |

**From lookup.hbm.xml:**

| Entity | Table | ID Column |
|--------|-------|-----------|
| Lookup | TM_LOOKUP | LOOKUP_ID |

**From dla.hbm.xml:**

| Entity | Table | ID Column |
|--------|-------|-----------|
| Region | TM_REGION | REGION_ID |
| Province | TM_PROVINCE | PROVINCE_ID |
| Amphur | TM_AMPHUR | AMPHUR_ID |
| District | TM_DISTRICT | DISTRICT_ID |
| DlaOrg | TM_ORGINFO | ORG_ID |

---

## Table Naming Conventions

### Master Tables: `TM_{ENTITY}`

```
TM_REGION       ← Geographic regions
TM_PROVINCE     ← Thai provinces
TM_AMPHUR       ← Thai districts (อำเภอ)
TM_DISTRICT     ← Thai sub-districts (ตำบล)
TM_ORGINFO      ← Organization info
TM_LOOKUP       ← Lookup/reference data
```

### Transaction Tables: `T_{MODULE}_{ENTITY}`

```
T_UMS_MODULE        ← Application modules
T_UMS_PAGE          ← Web pages
T_UMS_PAGE_TYPE     ← Page types
T_UMS_ROLE          ← User roles
T_UMS_ROLE_PRIVILEGE ← Role privileges
T_UMS_USER          ← User accounts
T_UMS_USER_ROLE     ← User-role mapping
T_UMS_USER_USAGE    ← Usage audit log
T_DLA_WEB_BOARD     ← Web board posts
```

### Column Naming Conventions

| Type | Convention | Example |
|------|-----------|---------|
| Primary Key | `{ENTITY}_ID` | PROVINCE_ID, MODULE_ID, USER_ID |
| Foreign Key | `{REF_ENTITY}_ID` | REGION_ID, AMPHUR_ID, ROLE_ID |
| Name Column | `{ENTITY}_NAME` | PROVINCE_NAME, MODULE_NAME |
| Code Column | `{ENTITY}_CODE` | PROVINCE_CODE, ORG_CODE |
| Description | `{ENTITY}_DESC` | MODULE_DESC, ROLE_DESC |
| Flags | `IS_{FLAG}` | IS_ACTIVE, IS_MENU, IS_AUTO |
| Audit - Created | `CREATED_BY`, `CREATED_DATE` | (standard ทุกตาราง) |
| Audit - Updated | `LAST_UPD_BY`, `LAST_UPD_DATE`, `LAST_UPD_IP` | (standard ทุกตาราง) |
| Version | `UPDATED_COUNT` | (optimistic locking) |
| Order | `{ENTITY}_ORDER` | MODULE_ORDER, PAGE_ORDER |
| Notes | `{PREFIX}_NOTE{N}` หรือ custom | USER_NOTE1, DATA_STEP |

---

## Oracle Data Type Mapping

### Hibernate-to-Oracle Type Mapping

| Hibernate/Java Type | Oracle Type | HBM Example |
|---------------------|-------------|-------------|
| `long` (id) | NUMBER(19) | `<id name="id" type="long">` |
| `String` (short) | VARCHAR2(N) | `<property name="code" length="10"/>` |
| `String` (long) | VARCHAR2(4000) | `<property name="detail" length="4000"/>` |
| `Integer` | NUMBER(10) | `<property name="loginFailedCount"/>` |
| `Date` (timestamp) | TIMESTAMP | `<timestamp name="lastUpdDate"/>` |
| `Date` (property) | DATE | `<property name="fromDate"/>` |

### VARCHAR2 Length Examples from HBM

```xml
<!-- Short codes -->
<property name="code" column="PROVINCE_CODE" length="5" />
<property name="isActive" column="IS_ACTIVE" length="1" />

<!-- Medium text -->
<property name="name" column="MODULE_NAME" length="50" />
<property name="login" column="USER_LOGIN" length="20" />
<property name="password" column="USER_PASSWORD" length="100" />
<property name="remark" column="USER_REMARK" length="200" />

<!-- Long text -->
<property name="name" column="ORG_NAME" length="255" />

<!-- Maximum VARCHAR2 (Oracle limit: 4000 bytes) -->
<property name="detail" column="DETAIL" length="4000" />
```

---

## Optimistic Locking

### Timestamp-based Locking

```xml
<!-- From ums.hbm.xml - ทุก entity ที่ต้องการ optimistic locking -->
<class name="UmsModule" table="T_UMS_MODULE" batch-size="10">
    <id name="id" type="long" unsaved-value="0">
        <column name="MODULE_ID" not-null="true"/>
        <generator class="com.depthfirst.framework.hibernate.AutoSequenceIdentifierGenerator"/>
    </id>
    <timestamp name="lastUpdDate" column="LAST_UPD_DATE" />
    <!-- ... -->
</class>
```

- `<timestamp>` column ใช้สำหรับ optimistic locking
- Hibernate ตรวจ LAST_UPD_DATE ก่อน UPDATE
- ถ้าค่าไม่ตรงกัน → `StaleObjectStateException` → แปลเป็น error code 00504

### Exception Handling for Concurrent Modification

```xml
<!-- From responseMessage.xml -->
<entry key="00504"><value>ไม่สามารถบันทึกข้อมูลได้เนื่องจากข้อมูลถูกแก้ไขก่อนหน้า</value></entry>
```

---

## Oracle Exception Handling

### Real Configuration from responseMessage.xml

```xml
<bean id="responseMessageManager" class="com.depthfirst.framework.message.ResponseMessageManager">
    <property name="exceptionWrapperList">
        <list>
            <bean class="com.depthfirst.framework.message.HibernateExceptionWrapper" />
            <bean class="com.depthfirst.framework.message.OracleHibernateExceptionWrapper" />
        </list>
    </property>
    <property name="messageMap">
        <map>
            <!-- Unique constraint violation -->
            <entry key="00501"><value>ไม่สามารถบันทึกข้อมูลได้เนื่องจากข้อมูลซ้ำซ้อน</value></entry>
            <!-- Not-null constraint violation -->
            <entry key="00502"><value>ไม่สามารถบันทึกข้อมูลได้เนื่องจากข้อมูลไม่ครบถ้วน</value></entry>
            <!-- Foreign key constraint (cannot delete) -->
            <entry key="00503"><value>ไม่สามารถลบข้อมูลได้เนื่องจากมีข้อมูลอื่นอ้างอิงถึงข้อมูลนี้</value></entry>
            <!-- Optimistic locking (concurrent modification) -->
            <entry key="00504"><value>ไม่สามารถบันทึกข้อมูลได้เนื่องจากข้อมูลถูกแก้ไขก่อนหน้า</value></entry>
        </map>
    </property>
</bean>
```

### Oracle Error Code Mapping

| Oracle Error | Hibernate Exception | Framework Code | Thai Message |
|-------------|---------------------|----------------|-------------|
| ORA-00001 (unique) | `ConstraintViolationException` | 00501 | ข้อมูลซ้ำซ้อน |
| ORA-01400 (not null) | `PropertyValueException` | 00502 | ข้อมูลไม่ครบถ้วน |
| ORA-02292 (FK child) | `ConstraintViolationException` | 00503 | มีข้อมูลอื่นอ้างอิง |
| N/A | `StaleObjectStateException` | 00504 | ข้อมูลถูกแก้ไขก่อนหน้า |

### Exception Wrapper Chain

```
Oracle Exception
    │
    ▼
OracleHibernateExceptionWrapper  ← Oracle-specific errors (ORA-*)
    │
    ▼
HibernateExceptionWrapper        ← Generic Hibernate errors
    │
    ▼
ResponseMessageManager           ← Maps to Thai error message
    │
    ▼
User sees: "ไม่สามารถบันทึกข้อมูลได้เนื่องจากข้อมูลซ้ำซ้อน"
```

---

## HQL Query Patterns (NOT Native SQL)

### Standard List Query

**From DlaService.java:**

```java
public List listAmphurByProvince(long provinceId) {
    return getBaseDomainDAO().find(
        "select o from Amphur as o where o.province.id=? order by o.name",
        new Object[]{provinceId}
    );
}
```

### Count Query with Dynamic Conditions

**From DlaService.java:**

```java
public Integer countOrg(String provinceId, String amphurId, String orgTypes) {
    StringBuffer hql = new StringBuffer("select count(*) from DlaOrg as o where 1=1");
    List con = new ArrayList();

    if(SearchCondition.hasValue(amphurId)) {
        hql.append(" and o.amphur.id = ?");
        con.add(amphurId);
    }

    return (Integer)getBaseDomainDAO().findUnique(
        hql.toString(), con.toArray(new Object[]{})
    );
}
```

### Unique Result Query

**From DlaService.java:**

```java
public DlaOrg getOrg(String id) {
    DlaOrg ret = (DlaOrg)getBaseDomainDAO().findUnique(
        "select o from DlaOrg as o where o.id=?",
        new Object[]{id}
    );
    return ret;
}
```

### HQL Conventions

| Convention | Example |
|-----------|---------|
| Main alias | Always `o` |
| Positional params | `?` (NOT named `:param`) |
| Entity reference | Class name (NOT table name) |
| Property access | Java property (NOT column name) |
| Nested property | Dot notation: `o.province.id` |

---

## Pagination Pattern

### Hibernate-Managed Pagination

**From BaseDomainDAO.java (line 113-118):**

```java
Query query = getSession().createQuery(hql);

// Set parameters
for(int p=0, ps=condition.getParameterList().size(); p<ps; p++)
    query.setParameter(p, condition.getParameterList().get(p));

// Pagination
query.setMaxResults(condition.getPageSize());    // LIMIT
query.setFirstResult(condition.getPosition());   // OFFSET

List lst = query.list();
```

- Hibernate แปลงเป็น Oracle-specific pagination (ROWNUM / analytic functions) อัตโนมัติ
- Default page size: 10 rows (from `SearchCondition.pageSize=10`)
- ไม่ต้องเขียน ROWNUM เอง

---

## LIKE Search with UPPER()

### Real Pattern from SearchCondition.java

```java
// For LIKE fields, generates:
String hql = isLike ? "upper(o."+name+") like ?" : "o."+name+"=?";

// Parameter value is wrapped:
ret.add("%" + ((String)val).trim().toUpperCase() + "%");
```

### Generated HQL Example

```sql
-- For topic search with value "ประกาศ"
SELECT o FROM WebBoard AS o WHERE upper(o.topic) LIKE ?
-- Parameter: %ประกาศ%
```

- ใช้ `upper()` function สำหรับ case-insensitive search
- Oracle `upper()` ทำงานกับ Thai characters ได้ปกติ

---

## Constraint Definitions

### Unique Constraints

**From lookup.hbm.xml (commented SQL):**

```sql
CREATE UNIQUE INDEX I_LOOKUP_TYPE_VALUE ON TM_LOOKUP(LOOKUP_TYPE, LOOKUP_VALUE);
```

**From HBM composite unique-key:**

```xml
<!-- Amphur: province + name must be unique -->
<many-to-one name="province" column="PROVINCE_ID" class="Province" unique-key="provinceAmphur" />
<property name="name" column="AMPHUR_NAME" length="50" unique-key="provinceAmphur" />

<!-- District: amphur + name must be unique -->
<many-to-one name="amphur" column="AMPHUR_ID" class="Amphur" unique-key="amphurDistrict" />
<property name="name" column="DISTRICT_NAME" unique-key="amphurDistrict" length="50" />
```

### Simple Unique Constraint

```xml
<property name="code" column="ORG_CODE" length="7" unique="true" />
<property name="name" column="REGION_NAME" length="100" unique="true" />
```

---

## Native SQL Fallback

### JDBC Access Pattern

**From BaseDomainDAO.java (line 180-185):**

```java
protected Connection getConnection() {
    return getSession().connection();
}

public Object[][] querySql(String sql, Object[] params) {
    return JdbcUtil.querySql(getConnection(), sql, params);
}
```

- `querySql()` ใช้สำหรับกรณีที่ต้องใช้ native Oracle SQL
- ใช้เฉพาะกรณีพิเศษที่ HQL ไม่รองรับ
- ผ่าน `JdbcUtil` utility class

### Dialect Access

```java
protected Dialect getDialect() {
    return getSessionFactory() instanceof SessionFactoryImplementor ?
        ((SessionFactoryImplementor)getSessionFactory()).getDialect() : null;
}
```

- DAO สามารถตรวจ Oracle dialect ได้ถ้าจำเป็น
- ใช้สำหรับ dialect-specific logic (ไม่ค่อยใช้)

---

## QMS JDBC Templates

### Oracle JDBC Template

**From applicationContext.xml (line 184-194):**

```xml
<bean id="JdbcOracle" class="com.depthfirst.framework.qms.struts.QueryConfigTemplate">
    <property name="daoClassName" value="com.depthfirst.framework.qms.dao.JdbcPoolQueryDAO" />
    <property name="defaultConfigMap"><map>
        <entry key="Driver" value="oracle.jdbc.driver.OracleDriver" />
        <entry key="URL" value="jdbc:oracle:thin:@host:1521:sid" />
        <entry key="Username" value="" />
        <entry key="Password" value="" />
        <entry key="Min" value="1" />
        <entry key="Max" value="5" />
    </map></property>
</bean>
```

- QMS (Query Management System) รองรับหลาย database
- Configured templates: Oracle, SQL Server, DB2, MySQL, PostgreSQL
- ใช้ connection pool แยกจาก Hibernate SessionFactory

---

## Automatic Audit Trail

### Real Code from BaseDomainDAO.java (line 39-57)

```java
public BaseDomain save(BaseDomain domain) {
    ClientInfo clientInfo = ClientInfo.getCurrentClientInfo();
    if(clientInfo != null) {
        if(domain.isNew()) {
            domain.setCreatedBy(clientInfo.getLogin());
            if(clientInfo.getSuperLogin() != null)
                domain.setCreatedBySuper(clientInfo.getSuperLogin());
            setCreatedDate(domain);
        }
        domain.setUpdatedCount(
            (domain.getUpdatedCount()!=null?domain.getUpdatedCount().intValue():0)+1
        );
        domain.setLastUpdBy(clientInfo.getLogin());
        if(clientInfo.getSuperLogin() != null)
            domain.setLastUpdBySuper(clientInfo.getSuperLogin());
        domain.setLastUpdIp(clientInfo.getIpAddress());
    }

    getHibernateTemplate().saveOrUpdate(domain);
    return domain;
}
```

### Audit Columns (ทุกตาราง)

| Column | Oracle Type | Set When | Source |
|--------|------------|----------|--------|
| CREATED_BY | VARCHAR2 | INSERT only | `ClientInfo.getLogin()` |
| CREATED_DATE | DATE | INSERT only | `new Date()` |
| CREATED_BY_SUPER | VARCHAR2 | INSERT only | `ClientInfo.getSuperLogin()` |
| LAST_UPD_BY | VARCHAR2 | Every UPDATE | `ClientInfo.getLogin()` |
| LAST_UPD_DATE | TIMESTAMP | Every UPDATE | Hibernate `<timestamp>` |
| LAST_UPD_BY_SUPER | VARCHAR2 | Every UPDATE | `ClientInfo.getSuperLogin()` |
| LAST_UPD_IP | VARCHAR2 | Every UPDATE | `ClientInfo.getIpAddress()` |
| UPDATED_COUNT | NUMBER | Every UPDATE | Incremented +1 |

---

## DO and DON'T

### ✅ DO

1. **Use HQL, not native SQL**
```java
// ✅ DO
getBaseDomainDAO().find(
    "select o from WebBoard as o where o.isActive=? order by o.createdDate desc",
    new Object[]{"Y"}
);
```

2. **Use AutoSequenceIdentifierGenerator for all entities**
```xml
<!-- ✅ DO -->
<generator class="com.depthfirst.framework.hibernate.AutoSequenceIdentifierGenerator"/>
```

3. **Use positional parameters with `?`**
```java
// ✅ DO
"select o from Amphur as o where o.province.id=? order by o.name"
```

4. **Use `o` as main entity alias**
```java
// ✅ DO
"select o from WebBoard as o where o.isActive=?"
```

5. **Use Hibernate pagination (setMaxResults/setFirstResult)**
```java
// ✅ DO
query.setMaxResults(condition.getPageSize());
query.setFirstResult(condition.getPosition());
```

6. **Let framework handle NLS_SORT via interceptor**
```xml
<!-- ✅ DO - Configured once in applicationContext.xml -->
<value>ALTER SESSION SET NLS_SORT=THAI_DICTIONARY</value>
```

7. **Follow table naming: TM_* for master, T_{MODULE}_* for transaction**
```xml
<!-- ✅ DO -->
<class name="Province" table="TM_PROVINCE" batch-size="10">
<class name="WebBoard" table="T_DLA_WEB_BOARD" batch-size="10">
```

8. **Use batch-size="10" on every class mapping**
```xml
<!-- ✅ DO -->
<class name="UmsUser" table="T_UMS_USER" batch-size="10">
```

### ❌ DON'T

1. **Don't use native SQL queries**
```java
// ❌ DON'T
getSession().createSQLQuery("SELECT * FROM T_DLA_WEB_BOARD WHERE IS_ACTIVE='Y'");
```

2. **Don't use other ID generators**
```xml
<!-- ❌ DON'T -->
<generator class="native" />
<generator class="sequence"><param name="sequence">MY_SEQ</param></generator>
<generator class="identity" />
```

3. **Don't use named parameters**
```java
// ❌ DON'T
"select o from WebBoard as o where o.isActive=:active"
```

4. **Don't write ROWNUM for pagination**
```java
// ❌ DON'T
"SELECT * FROM (SELECT ..., ROWNUM rn FROM ...) WHERE rn BETWEEN ? AND ?"
```

5. **Don't manually set NLS_SORT in queries**
```java
// ❌ DON'T - Already handled by interceptor
getSession().createSQLQuery("ALTER SESSION SET NLS_SORT=THAI_DICTIONARY").executeUpdate();
```

6. **Don't manually set audit fields**
```java
// ❌ DON'T - BaseDomainDAO.save() handles this
domain.setCreatedBy(username);
domain.setCreatedDate(new Date());
domain.setLastUpdBy(username);
```

7. **Don't use JPA Criteria API**
```java
// ❌ DON'T
CriteriaBuilder cb = em.getCriteriaBuilder();
CriteriaQuery<WebBoard> cq = cb.createQuery(WebBoard.class);
```

---

## Summary

### Oracle Integration Strategy

```
HQL Queries (Hibernate 3.x)
    │
    ├── Entity alias: always "o"
    ├── Positional params: "?"
    ├── Java property names (not column names)
    ├── Nested properties: "o.province.id"
    │
    ▼
Hibernate OracleDialect
    │
    ├── Generates Oracle-compatible SQL
    ├── Handles pagination (ROWNUM)
    ├── Manages sequences (AutoSequenceIdentifierGenerator)
    │
    ▼
Oracle 11g Database
    │
    ├── NLS_SORT=THAI_DICTIONARY (via interceptor)
    ├── Sequences: SEQ_{TABLE_NAME}
    ├── Tables: TM_* (master), T_{MODULE}_* (transaction)
    └── Audit: CREATED_BY, LAST_UPD_BY, LAST_UPD_DATE, etc.
```

### Key Files

```
/WebContent/WEB-INF/hibernate.properties     ← Connection + dialect + C3P0
/WebContent/WEB-INF/applicationContext.xml    ← NLS_SORT interceptor + exception mapping
/WebContent/WEB-INF/responseMessage.xml       ← Oracle error → Thai message mapping
/src/*.hbm.xml                                ← All entity-to-table mappings
```

### Key Points
- ✅ HQL only (no native SQL)
- ✅ AutoSequenceIdentifierGenerator for all IDs
- ✅ NLS_SORT=THAI_DICTIONARY via Spring AOP interceptor
- ✅ Oracle errors mapped to Thai user messages
- ✅ Automatic audit trail via BaseDomainDAO.save()
- ✅ Hibernate handles Oracle pagination
- ✅ batch-size="10" for performance
- ✅ Optimistic locking via `<timestamp>` column
