---
name: df-service-layer
description: >
  Spring 2.x Service layer patterns for DF Framework.
  Use when creating or modifying Service classes (BaseDomainService),
  writing HQL queries, following transaction naming conventions (save*/load*/list*),
  and configuring service beans in applicationContext.xml.
user-invocable: false
---

# DF Framework - Service Layer Skill

## Overview

**Service Layer** คือ Business Logic layer ที่จัดการ transactions และ orchestrate DAO operations

**Framework:** Spring 2.x with XML configuration

---

## Service Hierarchy (จากโค้ดจริง)

```
IBaseDomainService (interface)
  ↓
BaseDomainService (implementation)
  ↓
IDlaService (project interface extends IBaseDomainService)
  ↓
DlaService (project implementation extends BaseDomainService)
```

**Location in codebase:**
- IBaseDomainService: `/com/depthfirst/framework/service/IBaseDomainService.java`
- BaseDomainService: `/com/depthfirst/framework/service/BaseDomainService.java`
- IDlaService: `/com/depthfirst/project/dla/service/IDlaService.java`
- DlaService: `/com/depthfirst/project/dla/service/DlaService.java`

---

## Real Pattern: BaseDomainService

**Location:** `/com/depthfirst/framework/service/BaseDomainService.java`

```java
package com.depthfirst.framework.service;

import java.util.List;
import com.depthfirst.framework.dao.IBaseDomainDAO;
import com.depthfirst.framework.domain.*;
import com.depthfirst.framework.search.*;

public class BaseDomainService implements IBaseDomainService {
    private IBaseDomainDAO baseDomainDAO;
    
    public IBaseDomainDAO getBaseDomainDAO() {
        return baseDomainDAO;
    }
    
    public void setBaseDomainDAO(IBaseDomainDAO baseDomainDAO) {
        this.baseDomainDAO = baseDomainDAO;
    }
    
    // Save (create/update)
    public BaseDomain saveBaseDomain(BaseDomain domain) {
        // Handle multi-domain save
        if(domain instanceof AbstractTempBaseDomain) {
            BaseDomain domains[] = ((AbstractTempBaseDomain)domain).getBaseDomains();
            for(int i=0; i<domains.length; i++)
                domains[i] = this.baseDomainDAO.save(domains[i]);
            return domain;
        }
        return this.baseDomainDAO.save(domain);
    }
    
    // Load by ID
    public BaseDomain loadBaseDomain(Long id, Class baseDomainClass) {
        return this.baseDomainDAO.load(id, baseDomainClass);
    }
    
    // Delete
    public void deleteBaseDomain(Long id, Class baseDomainClass) {
        BaseDomain domain = baseDomainClass != null?
            this.baseDomainDAO.load(id, baseDomainClass):
            this.baseDomainDAO.load(id);
        getBaseDomainDAO().refresh(domain);
        this.baseDomainDAO.delete(domain);
    }
    
    // Search with pagination
    public SearchResult searchBaseDomain(SearchCondition condition, Class baseDomainClass) {
        return this.baseDomainDAO.search(condition, baseDomainClass);
    }
    
    // List all
    public List listBaseDomain(Class baseDomainClass, String orderBy) {
        return this.baseDomainDAO.list(baseDomainClass, orderBy);
    }
    
    // Reload from DB
    public BaseDomain reloadBaseDomain(BaseDomain domain) {
        if(domain == null || domain.isNew()) return domain;
        try {
            domain = getBaseDomainDAO().load(domain.getId(),
                domain.getBaseDomainClass());
        } catch(Exception e) {}
        try {
            getBaseDomainDAO().refresh(domain);
        } catch(Exception e) {}
        return domain;
    }
    
    // Notification management
    protected Notification findNotificationByReferActionId(String referActionId) {
        return (Notification)getBaseDomainDAO().findUnique(
            "select o from Notification as o where o.referActionId=?",
            new Object[]{referActionId});
    }
    
    protected void addNotification(String topic, String message,
            String toLogin, String actionUrl, String referActionId) {
        Notification domain = findNotificationByReferActionId(referActionId);
        if(domain == null)
            (domain = new Notification()).setReferActionId(referActionId);
        domain.setTopic(topic);
        domain.setMessage(message);
        domain.setActionUrl(actionUrl);
        domain.setToLogin(toLogin);
        getBaseDomainDAO().save(domain);
    }
    
    protected void deleteNotification(String referActionId) {
        Notification domain = findNotificationByReferActionId(referActionId);
        if(domain != null) getBaseDomainDAO().delete(domain);
    }
}
```

---

## Real Pattern: DlaService

**Location:** `/com/depthfirst/project/dla/service/DlaService.java`

```java
package com.depthfirst.project.dla.service;

import java.util.*;
import com.depthfirst.framework.search.SearchCondition;
import com.depthfirst.framework.service.BaseDomainService;
import com.depthfirst.framework.ums.web.UserSession;
import com.depthfirst.project.dla.domain.*;

public class DlaService extends BaseDomainService implements IDlaService {
    
    // List districts by province
    public List listAmphurByProvince(long provinceId) {
        return getBaseDomainDAO().find("select o from Amphur as o" +
            " where o.province.id=? order by o.name",
            new Object[]{provinceId});
    }
    
    // List sub-districts by district
    public List listDistrictByAmphur(long amphurId) {
        return getBaseDomainDAO().find("select o from District as o" +
            " where o.amphur.id=? order by o.name",
            new Object[]{amphurId});
    }
    
    // List sub-districts by province
    public List listDistrictByProvince(long provinceId) {
        return getBaseDomainDAO().find("select o from District as o" +
            " where o.amphur.province.id=? order by o.amphur.name, o.name",
            new Object[]{provinceId});
    }
    
    // List organizations by district
    public List listOrgByAmphur(long amphurId) {
        return getBaseDomainDAO().find("select o from DlaOrg as o" +
            " where o.amphur.id=? order by o.code",
            new Object[]{amphurId});
    }
    
    // List provinces by region
    public List listProvinceByRegion(long regionId) {
        return getBaseDomainDAO().find("select o from Province as o" +
            " where o.region.id=? order by o.name",
            new Object[]{regionId});
    }
    
    // Get user's organization
    public DlaOrg getUserOrg(UserSession userSession) {
        try {
            if(SearchCondition.hasValue(userSession.getNote4())) {
                return (DlaOrg)getBaseDomainDAO().load(
                    Long.parseLong(userSession.getNote4()), DlaOrg.class);
            } else {
                return null;
            }
        } catch(Exception e) {
            throw new UserOrgException(e);
        }
    }
    
    // Get user's province
    public Province getUserProvince(UserSession userSession) {
        try {
            return (Province)getBaseDomainDAO().load(
                Long.parseLong(userSession.getNote3()), Province.class);
        } catch(Exception e) {
            throw new UserOrgException(e);
        }
    }
    
    // Count organizations with filters
    public Integer countOrg(String provinceId, String amphurId, String orgTypes) {
        StringBuffer hql = new StringBuffer("select count(*) from DlaOrg as o where 1=1");
        List con = new ArrayList();
        
        if(SearchCondition.hasValue(amphurId)) {
            hql.append(" and o.amphur.id = ?");
            con.add(amphurId);
        }
        
        if(SearchCondition.hasValue(provinceId)) {
            hql.append(" and o.amphur.province.id = ?");
            con.add(provinceId);
        }
        
        if(SearchCondition.hasValue(orgTypes))
            hql.append(" and " + DlaConstant.getOrgTypesHql("o.type", orgTypes));
        
        return (Integer)getBaseDomainDAO().findUnique(hql.toString(),
            con.toArray(new Object[]{}));
    }
    
    // Get organization by ID with refresh
    public DlaOrg getOrg(String id) {
        DlaOrg ret = (DlaOrg)getBaseDomainDAO().findUnique(
            "select o from DlaOrg as o where o.id=?",
            new Object[]{id});
        
        if(ret != null)
            getBaseDomainDAO().refresh(ret);
        
        return ret;
    }
    
    // List organizations by province
    public List listOrgByProvince(long provinceId) {
        return getBaseDomainDAO().find("select o from DlaOrg as o" +
            " where o.amphur.province.id=? order by o.type, o.name",
            new Object[]{provinceId});
    }
}
```

---

## Method Naming Conventions

| Pattern | Usage | Example |
|---------|-------|---------|
| `save*` | Create/update (transactional) | `saveBaseDomain()` |
| `load*` | Get by ID | `loadBaseDomain()` |
| `delete*` | Delete (transactional) | `deleteBaseDomain()` |
| `search*` | Search with pagination | `searchBaseDomain()` |
| `list*` | List all or filtered | `listAmphurByProvince()` |
| `get*` | Get single result | `getUserOrg()`, `getOrg()` |
| `count*` | Count records | `countOrg()` |
| `find*` | Find with criteria | `findNotificationByReferActionId()` |

---

## DAO Access Pattern

### ✅ DO - Use baseDomainDAO

```java
public class DlaService extends BaseDomainService implements IDlaService {
    // ✅ Injected by Spring
    // ✅ Access via getBaseDomainDAO()
    
    public List listAmphurByProvince(long provinceId) {
        return getBaseDomainDAO().find(
            "select o from Amphur as o where o.province.id=? order by o.name",
            new Object[]{provinceId});
    }
}
```

### ❌ DON'T - Create custom DAO

```java
// DON'T
public class DlaService extends BaseDomainService implements IDlaService {
    private DlaDAO dlaDAO;  // ❌ Don't create custom DAO
    
    public void setDlaDAO(DlaDAO dlaDAO) {
        this.dlaDAO = dlaDAO;
    }
}
```

---

## HQL Query Patterns

### Simple Query

```java
// List query
public List listAmphurByProvince(long provinceId) {
    return getBaseDomainDAO().find(
        "select o from Amphur as o where o.province.id=? order by o.name",
        new Object[]{provinceId});
}

// Unique result query
public DlaOrg getOrg(String id) {
    return (DlaOrg)getBaseDomainDAO().findUnique(
        "select o from DlaOrg as o where o.id=?",
        new Object[]{id});
}
```

### Dynamic Query Building

```java
public Integer countOrg(String provinceId, String amphurId, String orgTypes) {
    StringBuffer hql = new StringBuffer("select count(*) from DlaOrg as o where 1=1");
    List params = new ArrayList();
    
    if(SearchCondition.hasValue(amphurId)) {
        hql.append(" and o.amphur.id = ?");
        params.add(amphurId);
    }
    
    if(SearchCondition.hasValue(provinceId)) {
        hql.append(" and o.amphur.province.id = ?");
        params.add(provinceId);
    }
    
    if(SearchCondition.hasValue(orgTypes))
        hql.append(" and " + DlaConstant.getOrgTypesHql("o.type", orgTypes));
    
    return (Integer)getBaseDomainDAO().findUnique(
        hql.toString(), params.toArray(new Object[]{}));
}
```

### Nested Property Query

```java
// Access nested properties with dot notation
public List listDistrictByProvince(long provinceId) {
    return getBaseDomainDAO().find(
        "select o from District as o where o.amphur.province.id=? " +
        "order by o.amphur.name, o.name",
        new Object[]{provinceId});
}
```

---

## Spring Configuration Pattern

**Location:** `/WebContent/WEB-INF/applicationContext.xml`

```xml
<!-- Service Bean Configuration -->
<bean id="DlaService" parent="baseServiceWrapper">
    <property name="proxyInterfaces">
        <value>com.depthfirst.project.dla.service.IDlaService</value>
    </property>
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

**Transaction Rules (from applicationContext.xml):**

```xml
<bean id="baseTransaction" class="org.springframework.transaction.interceptor.TransactionProxyFactoryBean" abstract="true">
    <property name="transactionManager" ref="transactionManager"/>
    <property name="transactionAttributes">
        <props>
            <!-- Read-write transactions -->
            <prop key="save*">PROPAGATION_REQUIRED</prop>
            <prop key="update*">PROPAGATION_REQUIRED</prop>
            <prop key="delete*">PROPAGATION_REQUIRED</prop>
            <prop key="process*">PROPAGATION_REQUIRED</prop>
            <prop key="approve*">PROPAGATION_REQUIRED</prop>
            <prop key="cancel*">PROPAGATION_REQUIRED</prop>
            <prop key="loadOrCreate*">PROPAGATION_REQUIRED</prop>
            
            <!-- Read-only transactions -->
            <prop key="*">PROPAGATION_REQUIRED,readOnly</prop>
        </props>
    </property>
</bean>
```

**⚠️ สำคัญ:** Method names determine transaction type!

---

## Environment Constraints

### ⚠️ JDK 1.8 Limitations

```java
// ❌ DON'T - No Stream API
public List getActiveOrgs(List orgs) {
    return orgs.stream()
        .filter(o -> "Y".equals(o.getIsActive()))
        .collect(Collectors.toList());
}

// ✅ DO - Use traditional loops
public List getActiveOrgs(List orgs) {
    List result = new ArrayList();
    for(int i=0; i<orgs.size(); i++) {
        DlaOrg org = (DlaOrg)orgs.get(i);
        if("Y".equals(org.getIsActive())) {
            result.add(org);
        }
    }
    return result;
}
```

---

## DO and DON'T

### ✅ DO

1. **Extend BaseDomainService**
```java
public class DlaService extends BaseDomainService implements IDlaService {
    // ✅ Correct hierarchy
}
```

2. **Use getBaseDomainDAO() for all data access**
```java
public List listAmphurByProvince(long provinceId) {
    return getBaseDomainDAO().find(hql, params);
}
```

3. **Use SearchCondition.hasValue() for null checks**
```java
if(SearchCondition.hasValue(amphurId)) {
    hql.append(" and o.amphur.id = ?");
    params.add(amphurId);
}
```

4. **Use traditional loops**
```java
for(int i=0; i<list.size(); i++) {
    DlaOrg org = (DlaOrg)list.get(i);
}
```

5. **Follow transaction naming conventions**
```java
// Transactional (read-write)
public void saveBaseDomain(BaseDomain domain) { }
public void deleteBaseDomain(Long id) { }

// Read-only
public List listBaseDomain() { }
public BaseDomain loadBaseDomain(Long id) { }
```

### ❌ DON'T

1. **Don't create custom DAO classes**
```java
// DON'T
public class DlaDAO extends BaseDomainDAO { }
```

2. **Don't use Hibernate Session directly**
```java
// DON'T
getSession().createQuery(hql).list();

// DO
getBaseDomainDAO().find(hql, params);
```

3. **Don't use Stream API**
```java
// DON'T
list.stream().filter(x -> x.isActive()).collect(Collectors.toList());
```

4. **Don't violate transaction naming conventions**
```java
// DON'T - getName() will be read-only, can't save
public DlaOrg getName(Long id) {
    DlaOrg org = loadBaseDomain(id, DlaOrg.class);
    org.setName("New Name");
    getBaseDomainDAO().save(org);  // ❌ Will fail - read-only transaction
    return org;
}

// DO - Use proper prefix for write operations
public DlaOrg saveName(Long id, String newName) {
    DlaOrg org = loadBaseDomain(id, DlaOrg.class);
    org.setName(newName);
    getBaseDomainDAO().save(org);
    return org;
}
```

---

## Common Patterns

### 1. List by Parent Pattern

```java
public List listAmphurByProvince(long provinceId) {
    return getBaseDomainDAO().find(
        "select o from Amphur as o where o.province.id=? order by o.name",
        new Object[]{provinceId});
}
```

### 2. Count with Filters Pattern

```java
public Integer countOrg(String provinceId, String amphurId) {
    StringBuffer hql = new StringBuffer("select count(*) from DlaOrg as o where 1=1");
    List params = new ArrayList();
    
    if(SearchCondition.hasValue(amphurId)) {
        hql.append(" and o.amphur.id = ?");
        params.add(amphurId);
    }
    
    if(SearchCondition.hasValue(provinceId)) {
        hql.append(" and o.amphur.province.id = ?");
        params.add(provinceId);
    }
    
    return (Integer)getBaseDomainDAO().findUnique(
        hql.toString(), params.toArray(new Object[]{}));
}
```

### 3. Get with Refresh Pattern

```java
public DlaOrg getOrg(String id) {
    DlaOrg ret = (DlaOrg)getBaseDomainDAO().findUnique(
        "select o from DlaOrg as o where o.id=?",
        new Object[]{id});
    
    if(ret != null)
        getBaseDomainDAO().refresh(ret);  // Refresh from DB
    
    return ret;
}
```

### 4. Load with Exception Handling Pattern

```java
public DlaOrg getUserOrg(UserSession userSession) {
    try {
        if(SearchCondition.hasValue(userSession.getNote4())) {
            return (DlaOrg)getBaseDomainDAO().load(
                Long.parseLong(userSession.getNote4()), DlaOrg.class);
        } else {
            return null;
        }
    } catch(Exception e) {
        throw new UserOrgException(e);
    }
}
```

---

## Summary

### Key Points
- ✅ Extend `BaseDomainService`
- ✅ Use `getBaseDomainDAO()` for all data access
- ✅ Follow transaction naming conventions (`save*`, `load*`, `list*`)
- ✅ Use traditional loops (no Stream API)
- ✅ Use `SearchCondition.hasValue()` for null checks
- ✅ Build dynamic HQL with StringBuffer and parameter list
- ✅ Use `findUnique()` for single results, `find()` for lists

### Transaction Rules
- `save*`, `update*`, `delete*`, `process*`, `approve*`, `cancel*` → Read-write
- `load*`, `list*`, `get*`, `search*`, `count*` → Read-only
