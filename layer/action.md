---
name: df-action-layer
description: >
  Struts 1.x Action layer patterns for DF Framework.
  Use when creating or modifying Action classes (BaseDomainAction, DispatchAction),
  handling doSave/doDelete/goCreate/goUpdate, transaction management with
  processCommit/processRollback, file uploads, and user session/rights checks.
user-invocable: false
---

# DF Framework - Action Layer Skill

## Overview

**Action Classes** คือ Controller layer ใน MVC pattern ที่จัดการ HTTP requests และ orchestrate business logic

**Framework:** Struts 1.x DispatchAction pattern

---

## Environment Constraints

### ⚠️ JDK 1.8 Limitations

```java
// ❌ DON'T - No Stream API
list.stream().filter(x -> x.isActive()).collect(Collectors.toList());

// ✅ DO - Use traditional loops
List result = new ArrayList();
for(int i=0; i<list.size(); i++) {
    if(((WebBoard)list.get(i)).getIsActive().equals("Y")) {
        result.add(list.get(i));
    }
}

// ✅ DO - Enhanced for loop
for(Object obj : list) {
    WebBoard item = (WebBoard)obj;
    if("Y".equals(item.getIsActive())) {
        result.add(item);
    }
}
```

---

## Action Hierarchy (จากโค้ดจริง)

```
BaseAction (framework base)
  ↓
BaseUserAction (user session & security)
  ↓
BaseDomainAction (CRUD operations)
  ↓
BaseDlaAction (project-specific base)
  ↓
WebBoardAction (concrete implementation)
```

**Location in codebase:**
- BaseAction: `/com/depthfirst/framework/struts/BaseAction.java`
- BaseUserAction: `/com/depthfirst/framework/struts/BaseUserAction.java`
- BaseDomainAction: `/com/depthfirst/framework/struts/BaseDomainAction.java`
- WebBoardAction: `/com/depthfirst/project/dla/struts/WebBoardAction.java`

---

## Method Naming Conventions (จากโค้ดจริง)

### Lifecycle Methods

```java
public class WebBoardAction extends BaseDlaAction {
    
    // Initialize action/form (called once per session)
    public void init(ActionMapping mapping, ActionForm form,
            HttpServletRequest request, HttpServletResponse response) {
        super.init(mapping, form, request, response);
        // Load lookup data
    }
    
    // Default entry point
    public ActionForward unspecified(ActionMapping mapping, ActionForm form,
            HttpServletRequest request, HttpServletResponse response) {
        return initPage(mapping, form, request, response);
    }
    
    // Initialize page
    public ActionForward initPage(ActionMapping mapping, ActionForm form,
            HttpServletRequest request, HttpServletResponse response) {
        return list(mapping, form, request, response);
    }
}
```

### Navigation Methods (go*)

```java
// Navigate to create form
public ActionForward goCreate(ActionMapping mapping, ActionForm form,
        HttpServletRequest request, HttpServletResponse response) {
    try {
        BaseForm baseForm = (BaseForm)form;
        if(!form.isCanCreate())
            return unauthorized(mapping, form, request, response);
        
        setFormData(mapping, form, request, response, 
            newFormData(mapping, form));
        baseForm.setFormMode(BaseForm.FORM_CREATE);
        
    } catch(Exception e) {
        processException(mapping, form, request, response, e);
    }
    return form(mapping, form, request, response);
}

// Navigate to update form
public ActionForward goUpdate(ActionMapping mapping, ActionForm form,
        HttpServletRequest request, HttpServletResponse response) {
    try {
        BaseForm baseForm = (BaseForm)form;
        if(!form.isCanUpdate())
            return unauthorized(mapping, form, request, response);
        
        if(hasDomainId(request))
            setFormData(mapping, form, request, response,
                loadFormBaseDomain(mapping, request, baseForm));
        
        baseForm.setFormMode(BaseForm.FORM_UPDATE);
        
        saveUsageLog(mapping, form, request, response, null);
    } catch(Exception e) {
        processException(mapping, form, request, response, e);
    }
    return form(mapping, form, request, response);
}

// Navigate to view form
public ActionForward goView(ActionMapping mapping, ActionForm form,
        HttpServletRequest request, HttpServletResponse response) {
    try {
        BaseForm baseForm = (BaseForm)form;
        if(hasDomainId(request))
            setFormData(mapping, form, request, response,
                loadFormBaseDomain(mapping, request, baseForm));
        
        baseForm.setFormMode(BaseForm.FORM_VIEW);
        
        saveUsageLog(mapping, form, request, response, null);
    } catch(Exception e) {
        processException(mapping, form, request, response, e);
    }
    return form(mapping, form, request, response);
}

// Navigate after save (customize redirect)
public ActionForward goAfterSave(ActionMapping mapping, ActionForm form,
        HttpServletRequest request, HttpServletResponse response) {
    return list(mapping, form, request, response);
}
```

### CRUD Methods (do*)

```java
// Save (create/update)
public ActionForward doSave(ActionMapping mapping, ActionForm form,
        HttpServletRequest request, HttpServletResponse response) {
    BaseForm baseForm = (BaseForm)form;
    try {
        if(!baseForm.isCanCreate() && !baseForm.isCanUpdate())
            return unauthorized(mapping, form, request, response);
        
        // Check concurrent modification
        long checkFormDataId = Long.MIN_VALUE;
        try { checkFormDataId = Long.parseLong(request.getParameter("checkFormDataId")); }
        catch(Exception e) {}
        
        if(checkFormDataId != Long.MIN_VALUE && baseForm.getFormData() != null
                && checkFormDataId != baseForm.getFormData().getId())
            throw new BaseException("00508", new String[]{});
        
        // Save
        setFormData(mapping, form, request, response,
            getService(mapping).saveBaseDomain(baseForm.getFormData()));
        
        // Success message
        setMessage(mapping, form, request, response,
            getResponseMessageManager().getMessage("00001"));
        
        processCommit();
        
        saveUsageLog(mapping, form, request, response, null);
        
    } catch(Exception e) {
        processException(mapping, form, request, response, e);
        processRollback();
        return form(mapping, form, request, response);
    }
    return goAfterSave(mapping, form, request, response);
}

// Delete
public ActionForward doDelete(ActionMapping mapping, ActionForm form,
        HttpServletRequest request, HttpServletResponse response) {
    try {
        BaseForm baseForm = (BaseForm)form;
        if(!baseForm.isCanDelete())
            return unauthorized(mapping, form, request, response);
        
        if(!validateCheckId(request, true))
            throw new BaseException("00504", new String[]{});
        
        int ind = Integer.parseInt(request.getParameter("data_index"));
        BaseDomain domain = baseForm.getSearchResult().getData()[ind];
        
        if(!isCanDeleteDomain(domain))
            throw new BaseException("00503", new String[]{});
        
        getService(mapping).deleteBaseDomain(domain.getId(),
            getBaseDomainClass(mapping));
        
        setMessage(mapping, form, request, response,
            getResponseMessageManager().getMessage("00002"));
        
        processCommit();
        
        saveUsageLog(mapping, form, request, response, domain.getKeyStr());
        
    } catch(Exception e) {
        processException(mapping, form, request, response, e);
        processRollback();
    }
    return list(mapping, form, request, response);
}
```

### Display Methods

```java
// Display list/search results
public ActionForward list(ActionMapping mapping, ActionForm form,
        HttpServletRequest request, HttpServletResponse response) {
    try {
        BaseForm baseForm = (BaseForm)form;
        SearchResult searchResult = getService(mapping).searchBaseDomain(
            baseForm.getSearchCondition(), getSearchDomainClass(mapping, form));
        baseForm.setSearchResult(transformSearchResult(
            mapping, form, request, response, searchResult));
    } catch(Exception e) {
        processException(mapping, form, request, response, e);
    }
    return super.list(mapping, form, request, response);
}

// Display form (create/update/view)
public ActionForward form(ActionMapping mapping, ActionForm form,
        HttpServletRequest request, HttpServletResponse response) {
    return mapping.findForward("form");
}

// Reset search criteria
public ActionForward resetSearch(ActionMapping mapping, ActionForm form,
        HttpServletRequest request, HttpServletResponse response) {
    try {
        BaseForm baseForm = (BaseForm)form;
        baseForm.setSearchCondition(getNewSearchCondition(mapping, form));
        baseForm.setSearchResult(new SearchResult());
    } catch(Exception e) {
        processException(mapping, form, request, response, e);
    }
    return super.list(mapping, form, request, response);
}
```

### Export Methods

```java
// Export to Excel
public ActionForward exportExcel(ActionMapping mapping, ActionForm form,
        HttpServletRequest request, HttpServletResponse response) {
    BaseForm baseForm = (BaseForm)form;
    TempFileOutputStream tmp = null;
    try {
        DataTable data = exportDataTable(mapping, form, request, response);
        synchronized("_XLS_LOCK") {
            ExcelTableReport.writeXlsReport(data, tmp = new TempFileOutputStream());
        }
        
        response.setContentType("application/octet-stream");
        response.setHeader("Content-Disposition",
            "attachment; filename=" + baseForm.getPageCode() + ".xls");
        tmp.writeTo(response.getOutputStream());
        try { response.getOutputStream().close(); } catch(Exception e) {}
        return null;
        
    } catch(Exception e) {
        processException(mapping, form, request, response, e);
    } finally {
        try { tmp.close(); } catch(Exception e) {}
    }
    return list(mapping, form, request, response);
}
```

---

## Real Pattern: WebBoardAction

**Location:** `/com/depthfirst/project/dla/struts/WebBoardAction.java`

```java
package com.depthfirst.project.dla.struts;

import javax.servlet.http.*;
import org.apache.struts.action.*;
import com.depthfirst.framework.domain.BaseDomain;
import com.depthfirst.framework.search.SearchCondition;
import com.depthfirst.framework.struts.BaseForm;
import com.depthfirst.framework.web.ClientInfo;
import com.depthfirst.project.dla.domain.*;

public class WebBoardAction extends BaseDlaAction {
    
    // Override doSave - Add file upload
    public ActionForward doSave(ActionMapping mapping, ActionForm form,
            HttpServletRequest request, HttpServletResponse response) {
        try {
            WebBoardForm webBoardForm = (WebBoardForm)form;
            WebBoard webBoard = (WebBoard)webBoardForm.getFormData();
            
            if(webBoard.isNew()) {
                webBoard.setLoginName(getUserSession(request).getNote1());
                if(SearchCondition.hasValue(getUserSession(request).getNote4()))
                    webBoard.setCreatedOrg(getCurrentOrg());
                webBoard.setCreatedIp(ClientInfo.getCurrentClientInfo().getIpAddress());
                
                // File upload
                if(webBoardForm.getFormFile() != null && webBoardForm.getFormFile().getFileSize() > 0) {
                    if(webBoardForm.getFormFile().getFileSize() <= 512000) {
                        webBoard.setFileId(getUploadFileService().saveFormFile(
                            "webboard", webBoardForm.getFormFile()));
                    } else {
                        setMessage(mapping, form, request, response,
                            "ไฟล์แนบต้องมีขนาดไม่เกิน 500K.");
                        return list(mapping, form, request, response);
                    }
                }
            }
        } catch(Exception e) {
            processException(mapping, form, request, response, e);
            processRollback();
            return form(mapping, form, request, response);
        }
        return super.doSave(mapping, form, request, response);
    }
    
    // Override goAfterSave - Conditional redirect
    public ActionForward goAfterSave(ActionMapping mapping, ActionForm form,
            HttpServletRequest request, HttpServletResponse response) {
        WebBoardForm webBoardForm = (WebBoardForm)form;
        return BaseForm.FORM_VIEW.equals(webBoardForm.getFormMode())?
            form(mapping, form, request, response):
            list(mapping, form, request, response);
    }
    
    // Override goView - Increment read count
    public ActionForward goView(ActionMapping mapping, ActionForm form,
            HttpServletRequest request, HttpServletResponse response) {
        ActionForward ret = super.goView(mapping, form, request, response);
        try {
            WebBoardForm webBoardForm = (WebBoardForm)form;
            WebBoard webBoard = (WebBoard)webBoardForm.getFormData();
            webBoard.addReadCount();
            getDlaService().saveBaseDomain(webBoard);
        } catch(Exception e) {
            processException(mapping, form, request, response, e);
        }
        return ret;
    }
    
    // Custom method - Soft delete
    public ActionForward doHidden(ActionMapping mapping, ActionForm form,
            HttpServletRequest request, HttpServletResponse response) {
        try {
            WebBoardForm webBoardForm = (WebBoardForm)form;
            int ind = Integer.parseInt(request.getParameter("data_index"));
            BaseDomain domain = webBoardForm.getSearchResult().getData()[ind];
            
            WebBoard webBoard = (WebBoard)getDlaService().loadBaseDomain(
                domain.getId(), WebBoard.class);
            webBoard.setIsActive("N");
            getDlaService().saveBaseDomain(webBoard);
            
        } catch(Exception e) {
            processException(mapping, form, request, response, e);
            processRollback();
        }
        return list(mapping, form, request, response);
    }
    
    // Custom method - Add reply
    public ActionForward doAddReply(ActionMapping mapping, ActionForm form,
            HttpServletRequest request, HttpServletResponse response) {
        try {
            WebBoardForm webBoardForm = (WebBoardForm)form;
            WebBoard webBoard = (WebBoard)webBoardForm.getFormData();
            
            WebBoardReply reply = new WebBoardReply();
            reply.setWebBoard(webBoard);
            reply.setDetail(webBoardForm.getReply());
            
            if(reply.getDetail() != null && !"".equals(reply.getDetail())) {
                // File upload for reply
                if(webBoardForm.getFormFile() != null && webBoardForm.getFormFile().getFileSize() > 0) {
                    if(webBoardForm.getFormFile().getFileSize() <= 512000) {
                        reply.setFileId(getUploadFileService().saveFormFile(
                            "webboard", webBoardForm.getFormFile()));
                    } else {
                        setMessage(mapping, form, request, response,
                            "ไฟล์แนบต้องมีขนาดไม่เกิน 500K.");
                        return form(mapping, form, request, response);
                    }
                }
                
                reply.setCreatedBy(getUserSession(request).getLogin());
                reply.setCreatedDate(new Date());
                reply.setCreatedIp(ClientInfo.getCurrentClientInfo().getIpAddress());
                reply.setLoginName(getUserSession(request).getNote1());
                
                webBoard.setLastReplyDate(reply.getCreatedDate());
                webBoard.setLastReplyName(reply.getLoginName());
                webBoard.getReplyList().add(reply);
            }
        } catch(Exception e) {
            processException(mapping, form, request, response, e);
        }
        return doSave(mapping, form, request, response);
    }
    
    // Override init - Load lookup data
    public void init(ActionMapping mapping, ActionForm form,
            HttpServletRequest request, HttpServletResponse response) {
        super.init(mapping, form, request, response);
        try {
            WebBoardForm webBoardForm = (WebBoardForm)form;
            webBoardForm.setProvinceList(getDlaService().listBaseDomain(
                Province.class, "o.name"));
        } catch(Exception e) {
            processException(mapping, form, request, response, e);
        }
    }
    
    // Override setFormData - Load transient data
    protected void setFormData(ActionMapping mapping, ActionForm form,
            HttpServletRequest request, HttpServletResponse response, BaseDomain domain) {
        super.setFormData(mapping, form, request, response, domain);
        try {
            WebBoard webBoard = (WebBoard)domain;
            webBoard.setFileInfo(getUploadFileService().getFileInfo(webBoard.getFileId()));
            
            WebBoardReply reps[] = (WebBoardReply[])webBoard.getReplyList().toArray(
                new WebBoardReply[]{});
            for(int r=0; r<reps.length; r++)
                reps[r].setFileInfo(getUploadFileService().getFileInfo(reps[r].getFileId()));
                
        } catch(Exception e) {
            processException(mapping, form, request, response, e);
        }
    }
    
    // Override doDelete - Cleanup files
    public ActionForward doDelete(ActionMapping mapping, ActionForm form,
            HttpServletRequest request, HttpServletResponse response) {
        try {
            WebBoardForm webBoardForm = (WebBoardForm)form;
            int ind = Integer.parseInt(request.getParameter("data_index"));
            BaseDomain domain = webBoardForm.getSearchResult().getData()[ind];
            
            WebBoard webBoard = (WebBoard)getDlaService().loadBaseDomain(
                domain.getId(), WebBoard.class);
            
            // Delete attached file
            getUploadFileService().deleteFileId(webBoard.getFileId());
            
            // Delete reply files
            WebBoardReply reps[] = (WebBoardReply[])webBoard.getReplyList().toArray(
                new WebBoardReply[]{});
            for(int r=0; r<reps.length; r++)
                getUploadFileService().deleteFileId(reps[r].getFileId());
                
        } catch(Exception e) {
            processException(mapping, form, request, response, e);
            processRollback();
        }
        return super.doDelete(mapping, form, request, response);
    }
}
```

---

## Transaction Management Pattern

### ✅ DO - Always use processCommit/processRollback

```java
public ActionForward doSave(ActionMapping mapping, ActionForm form,
        HttpServletRequest request, HttpServletResponse response) {
    try {
        // Business logic
        getService(mapping).saveBaseDomain(form.getFormData());
        
        setMessage(mapping, form, request, response, "บันทึกข้อมูลเรียบร้อยแล้ว");
        
        processCommit();  // ✅ Commit transaction
        
    } catch(Exception e) {
        processException(mapping, form, request, response, e);
        processRollback();  // ✅ Rollback transaction
        return form(mapping, form, request, response);
    }
    return goAfterSave(mapping, form, request, response);
}
```

### ❌ DON'T - Forget transaction management

```java
// DON'T - Missing processCommit/processRollback
public ActionForward doSave(ActionMapping mapping, ActionForm form,
        HttpServletRequest request, HttpServletResponse response) {
    try {
        getService(mapping).saveBaseDomain(form.getFormData());
        // ❌ Missing processCommit()
    } catch(Exception e) {
        processException(mapping, form, request, response, e);
        // ❌ Missing processRollback()
        return form(mapping, form, request, response);
    }
    return goAfterSave(mapping, form, request, response);
}
```

---

## Service Access Pattern

```java
// Get service from mapping
protected IBaseDomainService getService(ActionMapping mapping) {
    String serviceName = ((BaseDomainActionMapping)mapping).getServiceName();
    return (IBaseDomainService)getApplicationContext().getBean(serviceName);
}

// Project-specific service
protected IDlaService getDlaService() {
    return (IDlaService)getApplicationContext().getBean("DlaService");
}
```

---

## User Session & Security

```java
// Get user session
UserSession userSession = getUserSession(request);
String loginName = userSession.getNote1();
String orgId = userSession.getNote4();

// Get current organization
DlaOrg currentOrg = getCurrentOrg();

// Check user rights
if(!form.isCanCreate())
    return unauthorized(mapping, form, request, response);

// Save usage log
saveUsageLog(mapping, form, request, response, null);
```

---

## Form Data Management

```java
// Get form and domain
BaseForm baseForm = (BaseForm)form;
WebBoard webBoard = (WebBoard)baseForm.getFormData();

// Get selected item from search result
int ind = Integer.parseInt(request.getParameter("data_index"));
WebBoard selected = (WebBoard)baseForm.getSearchResult().getData()[ind];

// Load domain by ID
if(hasDomainId(request))
    setFormData(mapping, form, request, response,
        loadFormBaseDomain(mapping, request, baseForm));
```

---

## Naming Conventions

| Pattern | Usage | Example |
|---------|-------|---------|
| `do*` | CRUD operations | `doSave()`, `doDelete()`, `doHidden()` |
| `go*` | Navigation | `goCreate()`, `goUpdate()`, `goView()`, `goAfterSave()` |
| `list()` | Display list | `list()` |
| `form()` | Display form | `form()` |
| `init*()` | Initialization | `init()`, `initPage()` |
| `reset*()` | Reset operations | `resetSearch()` |
| `export*()` | Export data | `exportExcel()` |

---

## Common Patterns

### 1. File Upload Pattern

```java
if(form.getFormFile() != null && form.getFormFile().getFileSize() > 0) {
    if(form.getFormFile().getFileSize() <= 512000) {  // 500K limit
        webBoard.setFileId(getUploadFileService().saveFormFile(
            "webboard", form.getFormFile()));
    } else {
        setMessage(mapping, form, request, response,
            "ไฟล์แนบต้องมีขนาดไม่เกิน 500K.");
        return list(mapping, form, request, response);
    }
}
```

### 2. Concurrent Modification Check

```java
long checkFormDataId = Long.MIN_VALUE;
try { checkFormDataId = Long.parseLong(request.getParameter("checkFormDataId")); }
catch(Exception e) {}

if(checkFormDataId != Long.MIN_VALUE && form.getFormData() != null
        && checkFormDataId != form.getFormData().getId())
    throw new BaseException("00508", new String[]{});
```

### 3. Collection Management Pattern

```java
// Add item to collection
webBoard.getReplyList().add(reply);

// Remove item from collection
WebBoardReply reply = (WebBoardReply)webBoard.getReplyList().remove(
    Integer.parseInt(request.getParameter("data_index")));

// Iterate collection
WebBoardReply reps[] = (WebBoardReply[])webBoard.getReplyList().toArray(
    new WebBoardReply[]{});
for(int r=0; r<reps.length; r++) {
    // Process reply
}
```

---

## DO and DON'T

### ✅ DO

1. **Always extend BaseDomainAction**
```java
public class WebBoardAction extends BaseDomainAction { }
```

2. **Use processCommit/processRollback**
```java
processCommit();    // ✅
processRollback();  // ✅
```

3. **Call super methods when overriding**
```java
public ActionForward doSave(...) {
    // Custom logic
    return super.doSave(mapping, form, request, response);
}
```

4. **Use traditional loops (JDK 1.8 constraint)**
```java
for(int i=0; i<list.size(); i++) {
    WebBoard item = (WebBoard)list.get(i);
}
```

### ❌ DON'T

1. **Don't bypass framework base classes**
```java
// DON'T
public class WebBoardAction extends DispatchAction { }

// DO
public class WebBoardAction extends BaseDomainAction { }
```

2. **Don't forget exception handling**
```java
// DON'T
public ActionForward doSave(...) {
    getService(mapping).saveBaseDomain(form.getFormData());
    // Missing try-catch
}
```

3. **Don't use Stream API (JDK 1.8 constraint)**
```java
// DON'T
list.stream().filter(x -> x.isActive()).collect(Collectors.toList());
```

4. **Don't manually set audit fields**
```java
// DON'T - Framework does this
webBoard.setCreatedBy(username);
webBoard.setCreatedDate(new Date());
```

---

## Summary

### Key Points
- ✅ Extend `BaseDomainAction` for CRUD operations
- ✅ Use method naming conventions: `do*`, `go*`
- ✅ Always use `processCommit()` / `processRollback()`
- ✅ Use traditional loops (no Stream API)
- ✅ Call `super` methods when overriding
- ✅ Check user rights before operations
- ✅ Handle file uploads with size validation
- ✅ Clean up resources in catch/finally blocks

### Method Flow
```
initPage() → list() → [User Action]
  ↓
goCreate() → form()
  ↓
doSave() → goAfterSave() → list()
```
