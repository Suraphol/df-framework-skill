---
name: df-dao-layer
description: >
  Hibernate 3.x DAO layer patterns for DF Framework.
  Use when working with BaseDomainDAO, understanding the shared DAO pattern,
  automatic audit trail, CRUD operations (save/load/delete/find/findUnique/search),
  and parameterized HQL queries.
user-invocable: false
---

# DF Framework - DAO Layer Skill

## Overview

**DAO (Data Access Object) Layer** จัดการการเข้าถึงฐานข้อมูลผ่าน Hibernate 3.x

**Pattern:** Shared DAO - ใช้ `baseDomainDAO` bean เดียวสำหรับทุก entity

---

## DAO Pattern (จากโค้ดจริง)

### ⚠️ สำคัญ: ไม่มี Custom DAO Classes

DF Framework ใช้ **Shared DAO Pattern** - มี `BaseDomainDAO` ตัวเดียว ที่ถูก inject เข้า service classes ทั้งหมด

**Location:** `/com/depthfirst/framework/dao/BaseDomainDAO.java`

```java
package com.depthfirst.framework.dao;

import java.sql.*;
import java.util.*;
import org.hibernate.*;
import org.springframework.orm.hibernate3.support.HibernateDaoSupport;
import com.depthfirst.framework.domain.BaseDomain;
import com.depthfirst.framework.search.*;
import com.depthfirst.framework.web.ClientInfo;

public class BaseDomainDAO extends HibernateDaoSupport implements IBaseDomainDAO {
    protected Class baseDomainClass;
    protected String defaultSearchOrderBy = "o.id";
    
    public void setDomainClassName(String baseDomainClassName) throws ClassNotFoundException {
        baseDomainClass = Class.forName(baseDomainClassName);
    }
    
    public void setDefaultSearchOrderBy(String defaultSearchOrderBy) {
        this.defaultSearchOrderBy = defaultSearchOrderBy;
    }
    
    // ========== CRUD Operations ==========
    
    // Save (create/update) with automatic audit fields
    public BaseDomain save(BaseDomain domain) {
        ClientInfo clientInfo = ClientInfo.getCurrentClientInfo();
        
        if(clientInfo != null) {
            if(domain.isNew()) {
                // New record - set created fields
                domain.setCreatedBy(clientInfo.getLogin());
                if(clientInfo.getSuperLogin() != null)
                    domain.setCreatedBySuper(clientInfo.getSuperLogin());
                setCreatedDate(domain);
            }
            
            // All saves - set updated fields
            domain.setUpdatedCount(
                (domain.getUpdatedCount() != null? domain.getUpdatedCount().intValue():0) + 1);
            domain.setLastUpdBy(clientInfo.getLogin());
            if(clientInfo.getSuperLogin() != null)
                domain.setLastUpdBySuper(clientInfo.getSuperLogin());
            domain.setLastUpdIp(clientInfo.getIpAddress());
        }
        
        getHibernateTemplate().saveOrUpdate(domain);
        return domain;
    }
    
    protected void setCreatedDate(BaseDomain domain) {
        domain.setCreatedDate(new java.util.Date());
    }
    
    // Load by ID with refresh
    public BaseDomain load(Long id, Class baseDomainClass) {
        BaseDomain domain = (BaseDomain)getHibernateTemplate().load(baseDomainClass, id);
        refresh(domain);
        return domain;
    }
    
    // Delete
    public void delete(BaseDomain domain) {
        getHibernateTemplate().delete(domain);
    }
    
    // ========== Query Operations ==========
    
    // Search with pagination
    public SearchResult search(SearchCondition condition, Class baseDomainClass) {
        SearchResult ret = new SearchResult();
        ret.setProcessed(true);
        
        try {
            String whereHql = condition.getWhereHql();
            String orderBy = "";
            String countWhereHql = (whereHql != null? whereHql:"");
            
            // Build ORDER BY clause
            if(SearchCondition.hasValue(condition.getOrderBy())) {
                if(condition.getOrderBy().indexOf(" asc")<0 && condition.getOrderBy().indexOf(" desc")<0) {
                    String byStrs[] = condition.getOrderBy().split(",");
                    for(int i=0; i<byStrs.length; i++) {
                        boolean isDesc = byStrs[i].trim().toUpperCase().endsWith(" DESC")
                            || "1".equals(condition.getOrderDesc());
                        
                        byStrs[i] = byStrs[i].trim().toUpperCase().endsWith(" DESC")?
                            byStrs[i].trim().substring(0, byStrs[i].trim().length()-4).trim():
                            byStrs[i].trim();
                        
                        byStrs[i] = byStrs[i].trim().toUpperCase().endsWith(" ASC")?
                            byStrs[i].trim().substring(0, byStrs[i].trim().length()-4).trim():
                            byStrs[i].trim();
                        
                        orderBy += (i>0?", ":" order by ") + byStrs[i] + (isDesc?" desc":" asc");
                        countWhereHql += (SearchCondition.hasValue(countWhereHql)?" and ":"")
                            + byStrs[i] + " is not null";
                    }
                } else {
                    orderBy += " order by " + condition.getOrderBy();
                }
            } else {
                orderBy += " order by " + defaultSearchOrderBy;
            }
            
            // Count query
            String countHql = (SearchCondition.hasValue(condition.getSelectCountHql())?
                condition.getSelectCountHql():"select count(o)") +
                " from " + baseDomainClass.getName() + " as o" +
                (condition.getJoinDomain() != null?", " + condition.getJoinDomain():"") +
                (SearchCondition.hasValue(countWhereHql)?" where " + countWhereHql:"") +
                (SearchCondition.hasValue(condition.getGroupByHql())?condition.getGroupByHql():"");
            
            Query countQuery = getSession().createQuery(countHql);
            for(int p=0, ps=condition.getParameterList().size(); p<ps; p++)
                countQuery.setParameter(p, condition.getParameterList().get(p));
            
            List countLst = countQuery.list();
            if(countLst.size() > 0)
                ret.setSize(((Number)countLst.get(0)).intValue());
            
            if(ret.getSize() == 0) return ret;
            
            // Data query
            String hql = (SearchCondition.hasValue(condition.getSelectHql())?
                condition.getSelectHql():"select o") +
                " from " + baseDomainClass.getName() + " as o" +
                (condition.getJoinDomain() != null?", " + condition.getJoinDomain():"") +
                (SearchCondition.hasValue(whereHql)?" where " + whereHql:"") +
                (SearchCondition.hasValue(condition.getGroupByHql())?condition.getGroupByHql():"") +
                orderBy;
            
            Query query = getSession().createQuery(hql);
            for(int p=0, ps=condition.getParameterList().size(); p<ps; p++)
                query.setParameter(p, condition.getParameterList().get(p));
            
            query.setMaxResults(condition.getPageSize());
            query.setFirstResult(condition.getPosition());
            
            List lst = query.list();
            ret.setData(condition.composeSearchResultData(lst));
            
        } catch(Exception e) {
            logger.error("[condition=" + condition + "]" + e);
            throw new RuntimeException(e);
        }
        
        return ret;
    }
    
    // List all with ordering
    public List list(Class baseDomainClass, String orderBy) {
        return getHibernateTemplate().find(
            "select o from " + baseDomainClass.getName() + " as o order by " + orderBy);
    }
    
    // Find with HQL
    public List find(String hql, Object paramValues[]) {
        return getHibernateTemplate().find(hql, paramValues);
    }
    
    // Find unique result
    public Object findUnique(String hql, Object paramValues[]) {
        List lst = getHibernateTemplate().find(hql, paramValues);
        if(lst == null || lst.size() != 1)
            logger.debug("not unique result[" + hql + "][" + Arrays.asList(paramValues) + "][" + lst + "]");
        return lst != null && lst.size() > 0? lst.get(0):null;
    }
    
    // ========== Session Management ==========
    
    public void refresh(BaseDomain domain) {
        getHibernateTemplate().refresh(domain);
    }
    
    public void flush() {
        getHibernateTemplate().flush();
    }
    
    public void clear() {
        getHibernateTemplate().clear();
    }
    
    public void setFlushMode(FlushMode flushMode) {
        getSession().setFlushMode(flushMode);
    }
    
    public void lock(BaseDomain domain) {
        getHibernateTemplate().lock(domain, LockMode.UPGRADE);
    }
    
    public void detach(Object entity) {
        getHibernateTemplate().evict(entity);
    }
    
    public void attach(Object entity) {
        getHibernateTemplate().persist(entity);
    }
    
    // ========== Native SQL ==========
    
    protected Connection getConnection() {
        return getSession().connection();
    }
    
    public Object[][] querySql(String sql, Object[] params) {
        return JdbcUtil.querySql(getConnection(), sql, params);
    }
}
```

---

## Spring Configuration

**Location:** `/WebContent/WEB-INF/applicationContext.xml`

```xml
<!-- Single shared DAO bean -->
<bean id="baseDomainDAO" class="com.depthfirst.framework.dao.BaseDomainDAO"
      parent="hibernateDaoSupport">
    <property name="defaultSearchOrderBy"><value>o.id desc</value></property>
</bean>

<!-- Service uses shared DAO -->
<bean id="DlaService" parent="baseServiceWrapper">
    <property name="target">
        <bean parent="baseTransaction">
            <property name="target">
                <bean class="com.depthfirst.project.dla.service.DlaService">
                    <property name="baseDomainDAO" ref="baseDomainDAO" />
                </bean>
            </property>
        </bean>
    </property>
</bean>
```

---

## Automatic Audit Trail

### Fields Populated Automatically

```java
// On INSERT (domain.isNew() == true):
domain.setCreatedBy(clientInfo.getLogin());
domain.setCreatedBySuper(clientInfo.getSuperLogin());
domain.setCreatedDate(new Date());

// On INSERT and UPDATE (all saves):
domain.setUpdatedCount(domain.getUpdatedCount() + 1);
domain.setLastUpdBy(clientInfo.getLogin());
domain.setLastUpdBySuper(clientInfo.getSuperLogin());
domain.setLastUpdIp(clientInfo.getIpAddress());
```

### ClientInfo Setup

**Location:** `ThreadLocalServletFilter` sets ClientInfo

```java
// In UserSessionFilterAction (before-action)
ClientInfo clientInfo = new ClientInfo();
clientInfo.setLogin(userSession.getLogin());
clientInfo.setSuperLogin(userSession.getSuperLogin());
clientInfo.setIpAddress(request.getRemoteAddr());
ClientInfo.setCurrentClientInfo(clientInfo);
```

---

## DAO Method Patterns

### 1. Save Pattern

```java
// Automatic audit fields
BaseDomain domain = new WebBoard();
domain.setTopic("Test");
// Framework automatically sets:
// - createdBy, createdDate (if new)
// - lastUpdBy, lastUpdDate, lastUpdIp, updatedCount (always)
baseDomainDAO.save(domain);
```

### 2. Load Pattern

```java
// Load by ID with automatic refresh
WebBoard webBoard = (WebBoard)baseDomainDAO.load(1L, WebBoard.class);
// Already refreshed - has latest data from DB
```

### 3. Delete Pattern

```java
// Load first, then delete
WebBoard webBoard = (WebBoard)baseDomainDAO.load(1L, WebBoard.class);
baseDomainDAO.refresh(webBoard);
baseDomainDAO.delete(webBoard);
```

### 4. Find Pattern (List)

```java
// HQL query returning list
List list = baseDomainDAO.find(
    "select o from WebBoard as o where o.isActive=? order by o.createdDate desc",
    new Object[]{"Y"});
```

### 5. FindUnique Pattern (Single Result)

```java
// HQL query returning single result
WebBoard webBoard = (WebBoard)baseDomainDAO.findUnique(
    "select o from WebBoard as o where o.id=?",
    new Object[]{1L});
```

### 6. Count Pattern

```java
// Count query
Integer count = (Integer)baseDomainDAO.findUnique(
    "select count(o) from WebBoard as o where o.isActive=?",
    new Object[]{"Y"});
```

### 7. Search Pattern (with Pagination)

```java
// Search with SearchCondition
SearchCondition condition = new WebBoardCondition();
condition.setTopic("test");
condition.setOrderBy("o.createdDate desc");
condition.setPageSize(10);
condition.setPosition(0);

SearchResult result = baseDomainDAO.search(condition, WebBoard.class);
// result.getData() = array of WebBoard
// result.getSize() = total count
```

---

## Environment Constraints

### ⚠️ Hibernate 3.x Syntax

```java
// ✅ DO - Hibernate 3.x Criteria API
Criteria criteria = getSession().createCriteria(WebBoard.class);
criteria.add(Restrictions.eq("isActive", "Y"));
criteria.setMaxResults(10);
List list = criteria.list();

// ✅ DO - HQL
List list = getSession().createQuery("from WebBoard o where o.isActive=?")
    .setString(0, "Y")
    .setMaxResults(10)
    .list();

// ❌ DON'T - JPA 2.x CriteriaBuilder (not available)
CriteriaBuilder cb = em.getCriteriaBuilder();
CriteriaQuery<WebBoard> cq = cb.createQuery(WebBoard.class);
```

---

## DO and DON'T

### ✅ DO

1. **Use shared baseDomainDAO**
```java
// In Service
public class DlaService extends BaseDomainService {
    // ✅ Use getBaseDomainDAO() from parent
    public List listAmphur() {
        return getBaseDomainDAO().find("select o from Amphur as o", new Object[]{});
    }
}
```

2. **Let framework handle audit fields**
```java
// ✅ Framework automatically sets audit fields
baseDomainDAO.save(domain);
```

3. **Use parameterized queries**
```java
// ✅ Prevent SQL injection
baseDomainDAO.find("select o from WebBoard as o where o.id=?", new Object[]{id});
```

4. **Use HQL with entity names**
```java
// ✅ Use entity name (not table name)
"select o from WebBoard as o"  // ✅

// ❌ Not table name
"select o from T_DLA_WEB_BOARD as o"  // ❌
```

5. **Always use "o" as alias**
```java
// ✅ Convention
"select o from WebBoard as o where o.isActive=?"
```

### ❌ DON'T

1. **Don't create custom DAO classes**
```java
// DON'T
public class WebBoardDAO extends BaseDomainDAO {
    // ❌ Don't create custom DAOs
}
```

2. **Don't manually set audit fields**
```java
// DON'T
webBoard.setCreatedBy(username);  // ❌ Framework does this
webBoard.setCreatedDate(new Date());  // ❌ Framework does this
```

3. **Don't use native SQL**
```java
// DON'T (unless absolutely necessary)
getSession().createSQLQuery("SELECT * FROM T_DLA_WEB_BOARD");

// DO - Use HQL
baseDomainDAO.find("select o from WebBoard as o", new Object[]{});
```

4. **Don't concatenate SQL strings**
```java
// DON'T - SQL injection risk
"select o from WebBoard as o where o.id=" + id  // ❌

// DO - Use parameters
"select o from WebBoard as o where o.id=?"  // ✅
```

5. **Don't use Hibernate Session directly**
```java
// DON'T
getSession().save(domain);  // ❌

// DO
baseDomainDAO.save(domain);  // ✅
```

---

## Common Patterns in Services

### Service Layer Uses DAO

```java
public class DlaService extends BaseDomainService implements IDlaService {
    
    // ✅ Use getBaseDomainDAO() for queries
    public List listAmphurByProvince(long provinceId) {
        return getBaseDomainDAO().find(
            "select o from Amphur as o where o.province.id=? order by o.name",
            new Object[]{provinceId});
    }
    
    // ✅ Use getBaseDomainDAO() for single result
    public DlaOrg getOrg(String id) {
        DlaOrg ret = (DlaOrg)getBaseDomainDAO().findUnique(
            "select o from DlaOrg as o where o.id=?",
            new Object[]{id});
        
        if(ret != null)
            getBaseDomainDAO().refresh(ret);
        
        return ret;
    }
}
```

---

## Summary

### Key Points
- ✅ **Shared DAO Pattern** - One `baseDomainDAO` for all entities
- ✅ **Automatic Audit Trail** - Framework sets created/updated fields
- ✅ **Optimistic Locking** - `updatedCount` incremented automatically
- ✅ **HQL not SQL** - Use entity names, not table names
- ✅ **Parameterized Queries** - Always use `?` placeholders
- ✅ **Alias Convention** - Always use `o` as entity alias

### Audit Fields (Automatic)
```
INSERT:
- createdBy, createdBySuper, createdDate

ALL SAVES:
- lastUpdBy, lastUpdBySuper, lastUpdIp
- updatedCount (increment)
```

### Method Summary
```
save(domain)                    - Create/update
load(id, class)                 - Load by ID
delete(domain)                  - Delete
find(hql, params)               - List query
findUnique(hql, params)         - Single result
search(condition, class)        - Paginated search
refresh(domain)                 - Refresh from DB
```
