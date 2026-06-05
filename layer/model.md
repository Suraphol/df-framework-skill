---
name: df-model-layer
description: >
  Domain/Model entity patterns for DF Framework.
  Use when creating or modifying domain classes (BaseDomain),
  defining fields, collections, display helpers (getXxxStr),
  flag defaults, transient properties, and serialVersionUID.
user-invocable: false
---

# DF Framework - Model/Domain Layer Skill

## Overview

**Domain Model** คือ Entity classes ที่ map กับ database tables ผ่าน Hibernate 3.x HBM XML

**Base Class:** `BaseDomain` (extends Serializable, Comparable)

---

## Domain Hierarchy

```
BaseDomain (framework base)
  ↓
WebBoard (concrete entity)
```

**Location:**
- BaseDomain: `/com/depthfirst/framework/domain/BaseDomain.java`
- WebBoard: `/com/depthfirst/project/dla/domain/WebBoard.java`

---

## Real Pattern: BaseDomain

**Location:** `/com/depthfirst/framework/domain/BaseDomain.java`

```java
package com.depthfirst.framework.domain;

import java.io.Serializable;
import java.util.Date;
import net.sf.cglib.proxy.Enhancer;
import com.depthfirst.framework.util.FormatUtil;

public class BaseDomain implements Serializable, Comparable {
    private static final long serialVersionUID = 5529816635827204553L;
    
    // ========== Primary Key ==========
    private long id;
    
    // ========== Audit Fields (automatic) ==========
    private String createdBy, lastUpdBy, lastUpdIp;
    private String createdBySuper, lastUpdBySuper;
    private Date createdDate, lastUpdDate;
    private Integer updatedCount;  // Optimistic locking
    
    // ========== Getters/Setters ==========
    public long getId() { return id; }
    public void setId(long id) { this.id = id; }
    
    public String getCreatedBy() { return createdBy; }
    public void setCreatedBy(String createdBy) { this.createdBy = createdBy; }
    
    public String getLastUpdBy() { return lastUpdBy; }
    public void setLastUpdBy(String lastUpdBy) { this.lastUpdBy = lastUpdBy; }
    
    public String getLastUpdIp() { return lastUpdIp; }
    public void setLastUpdIp(String lastUpdIp) { this.lastUpdIp = lastUpdIp; }
    
    public String getCreatedBySuper() { return createdBySuper; }
    public void setCreatedBySuper(String createdBySuper) { this.createdBySuper = createdBySuper; }
    
    public String getLastUpdBySuper() { return lastUpdBySuper; }
    public void setLastUpdBySuper(String lastUpdBySuper) { this.lastUpdBySuper = lastUpdBySuper; }
    
    public Date getCreatedDate() { return createdDate; }
    public void setCreatedDate(Date createdDate) { this.createdDate = createdDate; }
    
    public Date getLastUpdDate() { return lastUpdDate; }
    public void setLastUpdDate(Date lastUpdDate) { this.lastUpdDate = lastUpdDate; }
    
    public Integer getUpdatedCount() { return updatedCount; }
    public void setUpdatedCount(Integer updatedCount) { this.updatedCount = updatedCount; }
    
    // ========== Helper Methods ==========
    
    // Check if new (not yet saved)
    public boolean isNew() {
        return getId() == 0;
    }
    
    // Get real class (not CGLIB proxy)
    public Class getBaseDomainClass() {
        Class c = this.getClass();
        return Enhancer.isEnhanced(c)? c.getSuperclass():c;
    }
    
    // Key string for logging
    public String getKeyStr() {
        return "id=" + id;
    }
    
    // Display helpers (Str suffix)
    public String getIdStr() {
        return String.valueOf(getId());
    }
    
    public String getCreatedDateStr() {
        return FormatUtil.formatTimestamp(getCreatedDate());
    }
    
    public String getLastUpdDateStr() {
        return FormatUtil.formatTimestamp(getLastUpdDate());
    }
    
    public String getUpdatedCountStr() {
        return FormatUtil.formatCount(getUpdatedCount());
    }
    
    // ========== Comparable Implementation ==========
    public int compareTo(Object o) {
        return (o instanceof BaseDomain &&
            ((BaseDomain)o).getBaseDomainClass().equals(getBaseDomainClass()))?
            (int)(((BaseDomain)o).getId() - this.getId()):-1;
    }
    
    public boolean equals(Object o) {
        return this.compareTo(o) == 0;
    }
    
    private static final int HASH_PRIME = 37;
    public int hashCode() {
        return getBaseDomainClass().hashCode() * HASH_PRIME + Long.valueOf(id).hashCode();
    }
    
    public String toString() {
        try {
            return super.toString() + "[id=" + id + ", lastUpdDate=" + lastUpdDate + "]";
        } catch(Exception e) {
            return super.toString();
        }
    }
}
```

---

## Real Pattern: WebBoard Entity

**Location:** `/com/depthfirst/project/dla/domain/WebBoard.java`

```java
package com.depthfirst.project.dla.domain;

import java.text.DecimalFormat;
import java.util.*;
import com.depthfirst.framework.constant.LabelValueConstant;
import com.depthfirst.framework.domain.BaseDomain;
import com.depthfirst.framework.fileupload.FileInfo;
import com.depthfirst.framework.util.FormatUtil;

public class WebBoard extends BaseDomain {
    private static final long serialVersionUID = 4247402308875863838L;
    
    // ========== Entity References (Many-to-One) ==========
    private DlaOrg createdOrg;
    
    // ========== Simple Properties ==========
    private String topic, detail, loginName, email, contactNo, contactName;
    private String fileId, lastReplyName, createdIp;
    
    // ========== Flags (with defaults) ==========
    private String isActive = "Y";
    private String isPin = LabelValueConstant.IS_NOT_ACTIVE;
    private String canReply = LabelValueConstant.IS_ACTIVE;
    
    // ========== Numeric Properties ==========
    private Integer readCount;
    
    // ========== Date Properties ==========
    private Date lastReplyDate;
    
    // ========== Collections (One-to-Many) ==========
    private List replyList = new ArrayList();
    
    // ========== Transient Properties (not persisted) ==========
    private transient FileInfo fileInfo;
    
    // ========== Getters/Setters ==========
    
    public DlaOrg getCreatedOrg() { return createdOrg; }
    public void setCreatedOrg(DlaOrg createdOrg) { this.createdOrg = createdOrg; }
    
    public String getTopic() { return topic; }
    public void setTopic(String topic) { this.topic = topic; }
    
    public String getDetail() { return detail; }
    public void setDetail(String detail) { this.detail = detail; }
    
    public String getLoginName() { return loginName; }
    public void setLoginName(String loginName) { this.loginName = loginName; }
    
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
    
    public String getFileId() { return fileId; }
    public void setFileId(String fileId) { this.fileId = fileId; }
    
    public String getIsActive() { return isActive; }
    public void setIsActive(String isActive) { this.isActive = isActive; }
    
    public String getIsPin() { return isPin; }
    public void setIsPin(String isPin) { this.isPin = isPin; }
    
    public String getCanReply() { return canReply; }
    public void setCanReply(String canReply) { this.canReply = canReply; }
    
    public Integer getReadCount() { return readCount; }
    public void setReadCount(Integer readCount) { this.readCount = readCount; }
    
    public Date getLastReplyDate() { return lastReplyDate; }
    public void setLastReplyDate(Date lastReplyDate) { this.lastReplyDate = lastReplyDate; }
    
    public List getReplyList() { return replyList; }
    public void setReplyList(List replyList) { this.replyList = replyList; }
    
    // ========== Display Helpers (Str suffix) ==========
    
    public String getReadCountStr() {
        return FormatUtil.formatCount(getReadCount() != null? getReadCount().intValue():0);
    }
    
    public String getIdStr() {
        return (new DecimalFormat("00000")).format(getId());
    }
    
    public String getReplyCountStr() {
        return FormatUtil.formatCount(getReplyList().size());
    }
    
    public String getCreatedDatetimeStr() {
        return FormatUtil.formatDatetime(getCreatedDate());
    }
    
    public String getLastReplyDatetimeStr() {
        return FormatUtil.formatDatetime(getLastReplyDate());
    }
    
    public String getIsPinLabel() {
        return LabelValueConstant.getIsActiveLabel(getIsPin());
    }
    
    public String getCanReplyLabel() {
        return LabelValueConstant.getIsActiveLabel(getCanReply());
    }
    
    // ========== Action Helpers ==========
    
    public void addReadCount() {
        setReadCount((getReadCount() != null? getReadCount().intValue():0) + 1);
    }
    
    // ========== Transient Properties ==========
    
    public FileInfo getFileInfo() { return fileInfo; }
    public void setFileInfo(FileInfo fileInfo) { this.fileInfo = fileInfo; }
}
```

---

## Field Patterns

### 1. Entity References (Many-to-One)

```java
// Many-to-One relationship
private DlaOrg createdOrg;
private Province province;
private Amphur amphur;

public DlaOrg getCreatedOrg() { return createdOrg; }
public void setCreatedOrg(DlaOrg createdOrg) { this.createdOrg = createdOrg; }
```

### 2. Simple Properties

```java
// String properties
private String topic, detail, loginName;

// Numeric properties
private Integer readCount;
private Long amount;

// Date properties
private Date createdDate, lastReplyDate;
```

### 3. Flags with Defaults

```java
// Boolean flags as String (Y/N)
private String isActive = "Y";
private String isPin = LabelValueConstant.IS_NOT_ACTIVE;
private String canReply = LabelValueConstant.IS_ACTIVE;
```

### 4. Collections (One-to-Many)

```java
// Initialize in field declaration (NOT in constructor)
private List replyList = new ArrayList();

public List getReplyList() { return replyList; }
public void setReplyList(List replyList) { this.replyList = replyList; }
```

### 5. Transient Properties

```java
// Transient = not persisted to DB
private transient FileInfo fileInfo;

public FileInfo getFileInfo() { return fileInfo; }
public void setFileInfo(FileInfo fileInfo) { this.fileInfo = fileInfo; }
```

---

## Display Helper Methods

### Pattern: getXxxStr()

```java
// Format count
public String getReadCountStr() {
    return FormatUtil.formatCount(getReadCount() != null? getReadCount().intValue():0);
}

// Format date
public String getCreatedDatetimeStr() {
    return FormatUtil.formatDatetime(getCreatedDate());
}

// Format ID with padding
public String getIdStr() {
    return (new DecimalFormat("00000")).format(getId());
}

// Get label from constant
public String getIsPinLabel() {
    return LabelValueConstant.getIsActiveLabel(getIsPin());
}
```

---

## Action Helper Methods

```java
// Increment counter
public void addReadCount() {
    setReadCount((getReadCount() != null? getReadCount().intValue():0) + 1);
}

// Add item to collection
public void addReply(WebBoardReply reply) {
    getReplyList().add(reply);
}
```

---

## Naming Conventions

### Field Names

| Type | Pattern | Example |
|------|---------|---------|
| Simple property | camelCase | `topic`, `loginName` |
| Boolean flag | `is` prefix | `isActive`, `isPin` |
| Capability flag | `can` prefix | `canReply`, `canEdit` |
| Reference | Entity name | `createdOrg`, `province` |
| Collection | plural + `List`/`Set` | `replyList`, `provinceSet` |
| Transient | Any + `transient` keyword | `transient FileInfo fileInfo` |

### Method Names

| Type | Pattern | Example |
|------|---------|---------|
| Display helper | `getXxxStr()` | `getReadCountStr()`, `getCreatedDatetimeStr()` |
| Label helper | `getXxxLabel()` | `getIsPinLabel()`, `getStatusLabel()` |
| Action helper | `addXxx()`, `doXxx()` | `addReadCount()`, `addReply()` |
| Standard getter | `getXxx()` | `getTopic()`, `getIsActive()` |
| Standard setter | `setXxx()` | `setTopic()`, `setIsActive()` |

---

## Environment Constraints

### ⚠️ Hibernate 3.x HBM XML (NOT Annotations)

```java
// ❌ DON'T - No JPA annotations
@Entity
@Table(name="T_DLA_WEB_BOARD")
public class WebBoard extends BaseDomain { }

// ✅ DO - Use HBM XML mapping
// See hibernate-mapping.md skill
```

---

## DO and DON'T

### ✅ DO

1. **Extend BaseDomain**
```java
public class WebBoard extends BaseDomain {
    private static final long serialVersionUID = 4247402308875863838L;
}
```

2. **Initialize collections in field declaration**
```java
// ✅ DO
private List replyList = new ArrayList();

// ❌ DON'T - Initialize in constructor
public WebBoard() {
    this.replyList = new ArrayList();
}
```

3. **Set default values in field declaration**
```java
// ✅ DO
private String isActive = "Y";
private String isPin = LabelValueConstant.IS_NOT_ACTIVE;
```

4. **Use FormatUtil for display methods**
```java
public String getCreatedDateStr() {
    return FormatUtil.formatDate(getCreatedDate());
}
```

5. **Use "Str" suffix for display helpers**
```java
public String getReadCountStr() { }
public String getCreatedDatetimeStr() { }
```

6. **Use transient for non-persistent fields**
```java
private transient FileInfo fileInfo;
```

### ❌ DON'T

1. **Don't use JPA/Hibernate annotations**
```java
// DON'T
@Entity
@Table(name="T_WEB_BOARD")
public class WebBoard { }
```

2. **Don't initialize collections in constructor**
```java
// DON'T
public WebBoard() {
    this.replyList = new ArrayList();
}
```

3. **Don't manually set audit fields**
```java
// DON'T - Framework does this
setCreatedBy(username);
setCreatedDate(new Date());
```

4. **Don't forget serialVersionUID**
```java
// DON'T
public class WebBoard extends BaseDomain {
    // Missing serialVersionUID
}
```

5. **Don't use Java 8+ features**
```java
// DON'T - Optional not supported well
private Optional<String> topic;
```

---

## Common Patterns

### 1. Standard Entity Pattern

```java
public class WebBoard extends BaseDomain {
    private static final long serialVersionUID = 4247402308875863838L;
    
    // References
    private DlaOrg createdOrg;
    
    // Properties
    private String topic, detail;
    
    // Flags with defaults
    private String isActive = "Y";
    
    // Collections
    private List replyList = new ArrayList();
    
    // Getters/Setters
    // Display helpers
    // Action helpers
}
```

### 2. Display Helper Pattern

```java
public String getReadCountStr() {
    return FormatUtil.formatCount(
        readCount != null? readCount.intValue():0);
}

public String getCreatedDatetimeStr() {
    return FormatUtil.formatDatetime(getCreatedDate());
}
```

### 3. Collection Pattern

```java
// Field
private List replyList = new ArrayList();

// Getter/Setter
public List getReplyList() { return replyList; }
public void setReplyList(List replyList) { this.replyList = replyList; }

// Helper
public String getReplyCountStr() {
    return FormatUtil.formatCount(getReplyList().size());
}
```

---

## Summary

### Key Points
- ✅ Extend `BaseDomain`
- ✅ Add `serialVersionUID`
- ✅ Initialize collections in field declaration
- ✅ Set default values in field declaration
- ✅ Use `getXxxStr()` for display helpers
- ✅ Use HBM XML (NOT annotations)
- ✅ Use `transient` for non-persistent fields
- ✅ Framework handles audit fields automatically

### Inherited from BaseDomain
```
- long id
- String createdBy, lastUpdBy, lastUpdIp
- Date createdDate, lastUpdDate
- Integer updatedCount
- isNew(), getIdStr(), getKeyStr()
```

### Field Types
```
Entity References: private DlaOrg createdOrg;
Simple Properties: private String topic;
Flags: private String isActive = "Y";
Collections: private List replyList = new ArrayList();
Transient: private transient FileInfo fileInfo;
```
