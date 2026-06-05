---
name: df-struts-config
description: >
  Struts 1.x struts-config.xml configuration for DF Framework.
  Use when adding action mappings, form beans, BaseDomainActionMapping properties
  (serviceName, baseDomainClassName, searchConditionClassName, defaultOrderBy),
  URL routing, and user rights/page code setup.
user-invocable: false
---

# DF Framework - struts-config.xml Configuration Skill

## Overview

**struts-config.xml** เป็นไฟล์ Struts 1.x configuration ที่กำหนด URL routing, form binding, และ action mapping

**Location:** `/WebContent/WEB-INF/*-struts-config.xml`

**Struts Version:** 1.1 (DispatchAction pattern, `parameter="cmd"`)

---

## Environment Constraints

### ⚠️ Struts 1.1 DTD

```xml
<!DOCTYPE struts-config PUBLIC
    "-//Apache Software Foundation//DTD Struts Configuration 1.1//EN"
    "http://jakarta.apache.org/struts/dtds/struts-config_1_1.dtd">
```

- ❌ **ไม่ใช่ Struts 2** (Struts 2 เป็นคนละ framework)
- ❌ **ไม่มี annotation-based routing**
- ❌ **ไม่มี convention-over-configuration** สำหรับ URL routing
- ✅ **ต้อง define ทุก action ใน XML**

---

## Architecture: How URL Routing Works

```
Browser Request: /dla/webboard.do?cmd=doSave
                          │              │
                          ▼              │
                  web.xml: *.do          │
                     ↓ ActionServlet     │
                          │              │
                          ▼              │
            struts-config.xml            │
            path="/dla/webboard"         │
                     ↓                   │
             WebBoardAction              │
                     ↓                   │
            parameter="cmd" ─────────────┘
                     ↓
            WebBoardAction.doSave()
                     ↓
            forward: "form" → /dla/webboardForm.jsp
                  or "list" → /dla/webboardList.jsp
```

---

## File Organization

```
WebContent/WEB-INF/
├── login-struts-config.xml     ← Login module (scope=request)
├── ums-struts-config.xml       ← User Management module (scope=session)
└── dla-struts-config.xml       ← DLA module (scope=session)
```

### Registration in web.xml

```xml
<servlet>
    <servlet-name>action</servlet-name>
    <servlet-class>org.apache.struts.action.ActionServlet</servlet-class>
    <init-param>
        <param-name>config</param-name>
        <param-value>
            /WEB-INF/login-struts-config.xml,
            /WEB-INF/ums-struts-config.xml,
            /WEB-INF/dla-struts-config.xml
        </param-value>
    </init-param>
</servlet>
```

---

## Section Structure

```xml
<struts-config>
    <data-sources></data-sources>          <!-- 1. ไม่ใช้ (ใช้ Spring แทน) -->
    <form-beans>...</form-beans>           <!-- 2. Form definitions -->
    <global-exceptions></global-exceptions><!-- 3. ไม่ใช้ (ใช้ Action catch แทน) -->
    <global-forwards>...</global-forwards> <!-- 4. Global navigation -->
    <action-mappings>...</action-mappings> <!-- 5. URL → Action routing -->
    <message-resources ... />              <!-- 6. Message bundles (optional) -->
</struts-config>
```

---

## Section 1: Form Beans

### จากโค้ดจริง (ums-struts-config.xml)

```xml
<form-beans>
    <!-- Simple CRUD - ใช้ BaseForm ได้เลย -->
    <form-bean name="UMS001" type="com.depthfirst.framework.struts.BaseForm" />
    <form-bean name="UMS002" type="com.depthfirst.framework.struts.BaseForm" />

    <!-- Complex forms - ใช้ custom form -->
    <form-bean name="UMS003" type="com.depthfirst.framework.ums.struts.PageForm" />
    <form-bean name="UMS004" type="com.depthfirst.framework.ums.struts.RoleForm" />
    <form-bean name="UMS005" type="com.depthfirst.framework.ums.struts.UserForm" />
    <form-bean name="UMS006" type="com.depthfirst.framework.ums.struts.UserUsageLogForm" />
</form-beans>
```

### จากโค้ดจริง (login-struts-config.xml)

```xml
<form-beans>
    <form-bean name="Login" type="com.depthfirst.framework.ums.struts.LoginForm" />
    <form-bean name="Home"  type="com.depthfirst.framework.struts.BaseForm" />
</form-beans>
```

### Naming Convention

| Pattern | ตัวอย่าง | อธิบาย |
|---------|---------|--------|
| `{MODULE}{NUMBER}` | `UMS001`, `UMS002` | Standard page code |
| `{Name}` | `Login`, `Home` | Special pages |

### Form Class Hierarchy

```
ActionForm (Struts)
  └── BaseForm (framework)
        ├── formData: BaseDomain       ← Entity being edited
        ├── searchCondition            ← Search criteria
        ├── searchResult               ← Search results
        ├── formMode: String           ← FORM_CREATE / FORM_UPDATE / FORM_VIEW
        ├── canCreate, canUpdate, ...  ← User rights flags
        ├── pageCode: String           ← Form bean name (e.g. "UMS001")
        └── pageCmd: String            ← Current cmd parameter
```

**BaseForm จากโค้ดจริง:**

```java
public class BaseForm extends ActionForm {
    private BaseDomain formData;
    private SearchCondition searchCondition = new SearchCondition();
    private SearchResult searchResult = new SearchResult();

    public static final String FORM_CREATE = "FORM_CREATE";
    public static final String FORM_UPDATE = "FORM_UPDATE";
    public static final String FORM_VIEW = "FORM_VIEW";
    private String formMode;

    private boolean canCreate, canUpdate, canDelete,
                    canApprove, canPrint, canProcess;
    private boolean isInit = false;
    private String pageCode = "", pageCmd = "";

    // Editable = (create mode + canCreate) or (update mode + canUpdate)
    public Boolean getEditable() {
        return (FORM_CREATE.equals(formMode) && canCreate)
            || (FORM_UPDATE.equals(formMode) && canUpdate);
    }

    public Boolean getCreateMode() {
        return FORM_CREATE.equals(formMode) && canCreate;
    }

    // Dropdown helper
    public List getIsActiveList() {
        return getLabelValueBeanList(LabelValueConstant.IS_ACTIVE_VALUES);
    }

    // Action URL helper
    public String getActionUrl() {
        return getContextPath() + getActionPath() + ".do";
    }
}
```

### ✅ DO

```xml
<!-- Simple CRUD → ใช้ BaseForm -->
<form-bean name="WEB001" type="com.depthfirst.framework.struts.BaseForm" />

<!-- ต้องการ fields เพิ่ม → สร้าง custom form -->
<form-bean name="WEB002" type="com.depthfirst.project.dla.struts.WebBoardForm" />
```

### ❌ DON'T

```xml
<!-- DON'T - ใช้ Struts DynaActionForm (ไม่เข้ากับ framework) -->
<form-bean name="WEB001" type="org.apache.struts.action.DynaActionForm">
    <form-property name="topic" type="java.lang.String" />
</form-bean>
```

---

## Section 2: Global Forwards

### จากโค้ดจริง (login-struts-config.xml)

```xml
<global-forwards>
    <!-- Login page (fallback when session expired) -->
    <forward name="login" path="/test/right.jsp" />

    <!-- Close popup window -->
    <forward name="close" path="/close.jsp" />

    <!-- Home page (with redirect) -->
    <forward name="home" path="/home.jsp" redirect="true" />
</global-forwards>
```

### Key Forward Names

| Name | Purpose | ใช้โดย |
|------|---------|-------|
| `login` | Session expired → redirect to login | `BaseUserAction.unauthorized()` |
| `close` | Close popup window | Popup actions |
| `home` | Home page | After login success |
| `error` | Error page | `BaseUserAction.execute()` catch block |

### redirect="true"

```xml
<!-- Without redirect: server-side forward (URL stays same) -->
<forward name="list" path="/ums/moduleList.jsp" />

<!-- With redirect: client-side redirect (URL changes) -->
<forward name="home" path="/home.jsp" redirect="true" />
```

---

## Section 3: Action Mappings (Core)

### Required Attributes

```xml
<action
    type="com.depthfirst.framework.struts.BaseDomainAction"        <!-- Action class -->
    className="com.depthfirst.framework.struts.BaseDomainActionMapping"  <!-- Mapping class -->
    path="/ums/module"        <!-- URL path (maps to /ums/module.do) -->
    name="UMS001"             <!-- Form bean name -->
    scope="session"           <!-- Form scope: session or request -->
    validate="false"          <!-- Always false (manual validation) -->
    parameter="cmd">          <!-- Method dispatch parameter -->
```

### BaseDomainActionMapping Properties (set-property)

**จาก `BaseDomainActionMapping.java`:**

```java
public class BaseDomainActionMapping extends ActionMapping {
    private String serviceName;                    // ✅ Required
    private String baseDomainClassName;             // ✅ Required
    private String searchConditionClassName;        // Optional
    private String searchResultExporterClassName;   // Optional
    private String defaultOrderBy;                  // Optional
    private String defaultOrderDesc;                // Optional
    private boolean initSearch = true;              // Optional (default: true)
    private String logChangeFields;                 // Optional
    private String logChangeLabels;                 // Optional
}
```

| Property | Required | ค่าตัวอย่าง | วัตถุประสงค์ |
|----------|----------|------------|------------|
| `serviceName` | ✅ | `"DlaService"` | Spring bean name ของ service |
| `baseDomainClassName` | ✅ | FQN ของ entity | Domain class ที่ action จัดการ |
| `searchConditionClassName` | ❌ | FQN ของ condition | Custom search condition class |
| `searchResultExporterClassName` | ❌ | FQN ของ exporter | Custom Excel export class |
| `defaultOrderBy` | ❌ | `"o.createdDate desc"` | Default sort order |
| `defaultOrderDesc` | ❌ | `"1"` | Default sort descending |
| `initSearch` | ❌ | `true` (default) | Auto-search on page load |
| `logChangeFields` | ❌ | `"topic,detail,isActive"` | Fields to track for change log |
| `logChangeLabels` | ❌ | `"หัวข้อ,รายละเอียด,สถานะ"` | Thai labels for change log |

### Forward Definitions

```xml
<!-- Required forwards -->
<forward name="form" path="/ums/moduleForm.jsp" />  <!-- Form page -->
<forward name="list" path="/ums/moduleList.jsp" />  <!-- List page -->

<!-- Optional custom forwards -->
<forward name="password" path="/ums/userPassword.jsp" />
<forward name="session"  path="/ums/userSession.jsp" />
<forward name="modulePage" path="/ums/roleModulePage.jsp" />
```

---

## Real Patterns from Codebase

### Pattern 1: Simple CRUD (BaseDomainAction + BaseForm)

```xml
<form-bean name="UMS001" type="com.depthfirst.framework.struts.BaseForm" />

<action type="com.depthfirst.framework.struts.BaseDomainAction"
        className="com.depthfirst.framework.struts.BaseDomainActionMapping"
        path="/ums/module" name="UMS001"
        scope="session" validate="false" parameter="cmd">

    <set-property property="serviceName"
                  value="BaseDomainService" />
    <set-property property="baseDomainClassName"
                  value="com.depthfirst.framework.ums.domain.UmsModule" />
    <set-property property="defaultOrderBy"
                  value="o.order,o.code" />

    <forward name="form" path="/ums/moduleForm.jsp" />
    <forward name="list" path="/ums/moduleList.jsp" />
</action>
```

**เมื่อไหร่ใช้:** CRUD ธรรมดาที่ไม่ต้องการ custom logic ใดๆ

---

### Pattern 2: Custom Action + Custom Search + Excel Export

```xml
<form-bean name="UMS003" type="com.depthfirst.framework.ums.struts.PageForm" />

<action type="com.depthfirst.framework.ums.struts.PageAction"
        className="com.depthfirst.framework.struts.BaseDomainActionMapping"
        path="/ums/page" name="UMS003"
        scope="session" validate="false" parameter="cmd">

    <set-property property="serviceName"
                  value="BaseDomainService" />
    <set-property property="baseDomainClassName"
                  value="com.depthfirst.framework.ums.domain.UmsPage" />
    <set-property property="searchConditionClassName"
                  value="com.depthfirst.framework.ums.domain.UmsPageCondition" />
    <set-property property="searchResultExporterClassName"
                  value="com.depthfirst.framework.ums.domain.UmsPageCondition" />
    <set-property property="defaultOrderBy"
                  value="o.module.order,o.pageType.order,o.order,o.code" />

    <forward name="form" path="/ums/pageForm.jsp" />
    <forward name="list" path="/ums/pageList.jsp" />
</action>
```

**เมื่อไหร่ใช้:** ต้องการ custom search, custom Excel export, custom action logic

---

### Pattern 3: Custom Service + Multiple Forwards

```xml
<form-bean name="UMS005" type="com.depthfirst.framework.ums.struts.UserForm" />

<action type="com.depthfirst.framework.ums.struts.UserAction"
        className="com.depthfirst.framework.struts.BaseDomainActionMapping"
        path="/ums/user" name="UMS005"
        scope="session" validate="false" parameter="cmd">

    <set-property property="serviceName"
                  value="UserManagementService" />
    <set-property property="baseDomainClassName"
                  value="com.depthfirst.framework.ums.domain.UmsUser" />
    <set-property property="searchConditionClassName"
                  value="com.depthfirst.framework.ums.domain.UmsUserCondition" />

    <forward name="form"     path="/ums/userForm.jsp" />
    <forward name="list"     path="/ums/userList.jsp" />
    <forward name="password" path="/ums/userPassword.jsp" />
    <forward name="session"  path="/ums/userSession.jsp" />
</action>
```

**เมื่อไหร่ใช้:** Module ที่มีหลายหน้า, ใช้ project-specific service

---

### Pattern 4: Login Action (scope=request)

```xml
<form-bean name="Login" type="com.depthfirst.framework.ums.struts.LoginForm" />

<action type="com.depthfirst.framework.ums.struts.LoginAction"
        path="/login" name="Login"
        scope="request" validate="false" parameter="cmd">

    <forward name="password"        path="/password.jsp" />
    <forward name="node"            path="/node.jsp" />
    <forward name="passwordExpired" path="/passwordExpired.jsp" />
</action>
```

**เมื่อไหร่ใช้:** Login page ที่ไม่ต้อง check user session, ใช้ `scope="request"` เพราะไม่ต้องเก็บ form state

---

### Pattern 5: List-only (no form view)

```xml
<form-bean name="UMS006" type="com.depthfirst.framework.ums.struts.UserUsageLogForm" />

<action type="com.depthfirst.framework.ums.struts.UserUsageLogAction"
        className="com.depthfirst.framework.struts.BaseDomainActionMapping"
        path="/ums/userUsageLog" name="UMS006"
        scope="session" validate="false" parameter="cmd">

    <set-property property="serviceName"
                  value="UserManagementService" />
    <set-property property="baseDomainClassName"
                  value="com.depthfirst.framework.ums.domain.UserUsageLog" />
    <set-property property="searchConditionClassName"
                  value="com.depthfirst.framework.ums.domain.UserUsageLogCondition" />

    <!-- List only - no form forward -->
    <forward name="list" path="/ums/userUsageLogList.jsp" />
</action>
```

**เมื่อไหร่ใช้:** หน้า search/report ที่ไม่ต้องการ create/update

---

## How BaseDomainAction Reads Properties

**จาก `BaseDomainAction.java`:**

```java
// 1. Get service from mapping's serviceName
protected IBaseDomainService getService(ActionMapping mapping) {
    String serviceName = ((BaseDomainActionMapping)mapping).getServiceName();
    return (IBaseDomainService)getApplicationContext().getBean(serviceName);
}

// 2. Get domain class from mapping's baseDomainClassName
protected Class getBaseDomainClass(ActionMapping mapping) throws Exception {
    return mapping instanceof BaseDomainActionMapping?
        Class.forName(((BaseDomainActionMapping)mapping).getBaseDomainClassName()):null;
}

// 3. Create search condition from mapping's searchConditionClassName
protected SearchCondition getNewSearchCondition(ActionMapping mapping, ActionForm form) {
    SearchCondition ret = new SearchCondition();
    ret.setPageSize(Integer.MAX_VALUE);

    if(mapping instanceof BaseDomainActionMapping) try {
        BaseDomainActionMapping m = (BaseDomainActionMapping)mapping;

        // Custom search condition class
        if(SearchCondition.hasValue(m.getSearchConditionClassName()))
            ret = (SearchCondition)Class.forName(m.getSearchConditionClassName()).newInstance();

        // Default order by
        if(SearchCondition.hasValue(m.getDefaultOrderBy()))
            ret.setOrderBy(m.getDefaultOrderBy());

        if(SearchCondition.hasValue(m.getDefaultOrderDesc()))
            ret.setOrderDesc(m.getDefaultOrderDesc());
    } catch(Exception e) {
        logger.error("getNewSearchCondition[" + mapping + "]", e);
    }
    return ret;
}

// 4. Read change log fields from mapping
public ActionForward execute(ActionMapping mapping, ...) {
    if(logChangeFields == null) {
        String fields = ((BaseDomainActionMapping)mapping).getLogChangeFields();
        logChangeFields = fields != null? fields.split(","):new String[]{};
        String labels = ((BaseDomainActionMapping)mapping).getLogChangeLabels();
        logChangeLabels = labels != null? labels.split(","):new String[]{};
    }
    return super.execute(mapping, ...);
}
```

---

## How User Rights Work

**จาก `BaseUserAction.execute()`:**

```java
public ActionForward execute(ActionMapping mapping, ActionForm form, ...) {
    BaseForm baseForm = (BaseForm)form;

    // pageCode = form-bean name (e.g. "UMS001")
    baseForm.setPageCode(mapping.getName());
    baseForm.setPageCmd(request.getParameter(mapping.getParameter()));

    UserSession userSession = getUserSession(request);

    // Check page access right
    if(userSession == null || !userSession.checkRight(baseForm.getPageCode()))
        return unauthorized(mapping, form, request, response);

    // Set granular rights (from UMS role configuration)
    baseForm.setCanCreate(  userSession.checkRight(baseForm.getPageCode(), UserSession.CREATE)  );
    baseForm.setCanUpdate(  userSession.checkRight(baseForm.getPageCode(), UserSession.UPDATE)  );
    baseForm.setCanDelete(  userSession.checkRight(baseForm.getPageCode(), UserSession.DELETE)  );
    baseForm.setCanApprove( userSession.checkRight(baseForm.getPageCode(), UserSession.APPROVE) );
    baseForm.setCanPrint(   userSession.checkRight(baseForm.getPageCode(), UserSession.PRINT)   );
    baseForm.setCanProcess( userSession.checkRight(baseForm.getPageCode(), UserSession.PROCESS) );

    // First visit → init()
    if(!baseForm.isInit())
        init(mapping, form, request, response);

    return super.execute(mapping, form, request, response);
}
```

**ความสัมพันธ์:**
- `form-bean name="UMS001"` → `pageCode = "UMS001"`
- UMS Role config กำหนดว่า user มีสิทธิ์ CREATE, UPDATE, DELETE ฯลฯ สำหรับ page code นั้นๆ
- Action ตรวจสอบ rights ก่อนทำ operations (เช่น `goCreate` ต้อง `canCreate`)

---

## scope: session vs request

### session (default สำหรับ CRUD pages)

```xml
<action ... scope="session" ...>
```

- Form ถูกเก็บใน `HttpSession`
- State คงอยู่ระหว่าง requests (search results, form data)
- เหมาะกับ: CRUD pages ที่ต้อง navigate ไป-กลับ

### request (สำหรับ stateless pages)

```xml
<action ... scope="request" ...>
```

- Form ถูกสร้างใหม่ทุก request
- ไม่เก็บ state
- เหมาะกับ: Login page, public pages

---

## Template: New Module Action Mapping

### Minimal (Simple CRUD)

```xml
<!-- form-bean -->
<form-bean name="DLA001"
           type="com.depthfirst.framework.struts.BaseForm" />

<!-- action-mapping -->
<action type="com.depthfirst.framework.struts.BaseDomainAction"
        className="com.depthfirst.framework.struts.BaseDomainActionMapping"
        path="/dla/webboard" name="DLA001"
        scope="session" validate="false" parameter="cmd">

    <set-property property="serviceName"
                  value="DlaService" />
    <set-property property="baseDomainClassName"
                  value="com.depthfirst.project.dla.domain.WebBoard" />

    <forward name="form" path="/dla/webboardForm.jsp" />
    <forward name="list" path="/dla/webboardList.jsp" />
</action>
```

### Full (Custom Action + Search + Change Log)

```xml
<!-- form-bean -->
<form-bean name="DLA001"
           type="com.depthfirst.project.dla.struts.WebBoardForm" />

<!-- action-mapping -->
<action type="com.depthfirst.project.dla.struts.WebBoardAction"
        className="com.depthfirst.framework.struts.BaseDomainActionMapping"
        path="/dla/webboard" name="DLA001"
        scope="session" validate="false" parameter="cmd">

    <set-property property="serviceName"
                  value="DlaService" />
    <set-property property="baseDomainClassName"
                  value="com.depthfirst.project.dla.domain.WebBoard" />
    <set-property property="searchConditionClassName"
                  value="com.depthfirst.project.dla.domain.WebBoardCondition" />
    <set-property property="defaultOrderBy"
                  value="o.createdDate desc" />
    <set-property property="logChangeFields"
                  value="topic,detail,isActive" />
    <set-property property="logChangeLabels"
                  value="หัวข้อ,รายละเอียด,สถานะ" />

    <forward name="form" path="/dla/webboardForm.jsp" />
    <forward name="list" path="/dla/webboardList.jsp" />
</action>
```

---

## URL to Method Dispatch

### parameter="cmd"

```
URL: /dla/webboard.do?cmd=doSave
                           │
                     parameter="cmd"
                           │
                           ▼
               WebBoardAction.doSave()
```

### Standard cmd Values

| cmd | Method | ทำอะไร |
|-----|--------|--------|
| (empty) | `unspecified()` | Default → `initPage()` → `list()` |
| `list` | `list()` | Execute search |
| `listAll` | `listAll()` | Reset search + list |
| `resetSearch` | `resetSearch()` | Clear search criteria |
| `goCreate` | `goCreate()` | Navigate to create form |
| `goUpdate` | `goUpdate()` | Navigate to update form |
| `goView` | `goView()` | Navigate to view form |
| `doSave` | `doSave()` | Save (create/update) |
| `doDelete` | `doDelete()` | Delete |
| `exportExcel` | `exportExcel()` | Export to Excel |
| Custom | Any method name | Custom action |

### JSP Usage

```jsp
<!-- Link to list page -->
<a href="${form.actionUrl}">รายการ</a>

<!-- Link with cmd -->
<a href="${form.actionUrl}?cmd=goCreate">เพิ่มข้อมูล</a>

<!-- Form submit -->
<html:form action="/dla/webboard.do">
    <html:hidden property="pageCmd" value="doSave"/>
    <html:submit value="บันทึก"/>
</html:form>
```

---

## Naming Conventions

### Path Convention

```
/ums/module          ← /{module}/{entity}
/ums/user            ← /{module}/{entity}
/ums/userUsageLog    ← /{module}/{entityCamelCase}
/dla/webboard        ← /{module}/{entity}
/login               ← /{action} (special)
```

### Form Bean Name Convention

```
UMS001, UMS002, ...  ← {MODULE}{3-digit-number}
DLA001, DLA002, ...
Login, Home          ← Special names
```

### JSP Path Convention

```
/ums/moduleForm.jsp     ← /{module}/{entity}Form.jsp
/ums/moduleList.jsp     ← /{module}/{entity}List.jsp
/dla/webboardForm.jsp
/dla/webboardList.jsp
```

---

## DO and DON'T

### ✅ DO

1. **Always use `className="BaseDomainActionMapping"`**
```xml
<action className="com.depthfirst.framework.struts.BaseDomainActionMapping" ...>
```

2. **Always set `parameter="cmd"`**
```xml
<action ... parameter="cmd">
```

3. **Always set `validate="false"`**
```xml
<action ... validate="false">
```

4. **Always define at least `serviceName` and `baseDomainClassName`**
```xml
<set-property property="serviceName" value="DlaService" />
<set-property property="baseDomainClassName"
              value="com.depthfirst.project.dla.domain.WebBoard" />
```

5. **Always define `form` and `list` forwards**
```xml
<forward name="form" path="/dla/webboardForm.jsp" />
<forward name="list" path="/dla/webboardList.jsp" />
```

6. **Use `scope="session"` for CRUD pages**
```xml
<action ... scope="session" ...>
```

7. **Register struts config in web.xml**
```xml
<param-value>
    /WEB-INF/login-struts-config.xml,
    /WEB-INF/ums-struts-config.xml,
    /WEB-INF/dla-struts-config.xml
</param-value>
```

### ❌ DON'T

1. **Don't forget `className`**
```xml
<!-- ❌ Missing className → set-property won't work -->
<action type="com.depthfirst.framework.struts.BaseDomainAction"
        path="/ums/module" name="UMS001"
        scope="session" validate="false" parameter="cmd">
    <set-property property="serviceName" value="..." />
    <!-- ❌ ERROR: serviceName property not found on ActionMapping -->
</action>
```

2. **Don't use `validate="true"`**
```xml
<!-- ❌ Framework uses manual validation -->
<action ... validate="true" ...>
```

3. **Don't use `parameter` other than `"cmd"`**
```xml
<!-- ❌ Framework expects "cmd" -->
<action ... parameter="method" ...>
```

4. **Don't omit `serviceName`**
```xml
<!-- ❌ NullPointerException when getService() is called -->
<action ...>
    <!-- Missing serviceName -->
    <set-property property="baseDomainClassName" value="..." />
</action>
```

5. **Don't use DynaActionForm**
```xml
<!-- ❌ Not compatible with framework's BaseForm -->
<form-bean name="DLA001" type="org.apache.struts.action.DynaActionForm">
```

6. **Don't mix scope without reason**
```xml
<!-- ❌ CRUD pages need session scope for state -->
<action ... scope="request" ...>
    <!-- search results lost between requests -->
</action>
```

---

## Troubleshooting

### ปัญหา: 404 - Action not found

**สาเหตุ:** Struts config file ไม่ได้ register ใน web.xml

**แก้ไข:** เพิ่มใน `<param-name>config</param-name>`:
```xml
<param-value>
    /WEB-INF/login-struts-config.xml,
    /WEB-INF/ums-struts-config.xml,
    /WEB-INF/dla-struts-config.xml    <!-- เพิ่ม -->
</param-value>
```

---

### ปัญหา: "Property serviceName not found"

**สาเหตุ:** ลืม `className="BaseDomainActionMapping"`

**แก้ไข:**
```xml
<action ...
    className="com.depthfirst.framework.struts.BaseDomainActionMapping"
    ...>
```

---

### ปัญหา: Search results disappear

**สาเหตุ:** `scope="request"` แทนที่จะเป็น `scope="session"`

**แก้ไข:**
```xml
<action ... scope="session" ...>
```

---

### ปัญหา: User rights ไม่ทำงาน

**สาเหตุ:** `form-bean name` ไม่ตรงกับ page code ที่ลงทะเบียนใน UMS

**แก้ไข:** ตรวจสอบว่า form-bean `name` (เช่น `"DLA001"`) ถูกลงทะเบียนเป็น page code ในระบบ UMS

---

### ปัญหา: Custom method ไม่ถูกเรียก

**สาเหตุ:** cmd parameter ไม่ถูกส่ง หรือ method ไม่มีใน Action class

**แก้ไข:** ตรวจสอบ URL มี `?cmd=methodName` และ Action class มี method ชื่อนั้น:
```java
public ActionForward methodName(ActionMapping mapping, ActionForm form,
        HttpServletRequest request, HttpServletResponse response) {
    ...
}
```

---

## Summary

### Anatomy of an Action Mapping

```xml
<action
    type="..."                  ← Action class (extends BaseDomainAction)
    className="...ActionMapping" ← ALWAYS BaseDomainActionMapping
    path="/module/entity"       ← URL path (→ /module/entity.do)
    name="MOD001"               ← Form bean name (= page code for rights)
    scope="session"             ← session (CRUD) or request (login)
    validate="false"            ← ALWAYS false
    parameter="cmd">            ← ALWAYS "cmd"

    <!-- Required properties -->
    <set-property property="serviceName" value="..." />
    <set-property property="baseDomainClassName" value="..." />

    <!-- Optional properties -->
    <set-property property="searchConditionClassName" value="..." />
    <set-property property="defaultOrderBy" value="..." />
    <set-property property="logChangeFields" value="..." />
    <set-property property="logChangeLabels" value="..." />

    <!-- Required forwards -->
    <forward name="form" path="/.../xxxForm.jsp" />
    <forward name="list" path="/.../xxxList.jsp" />
</action>
```

### Checklist เมื่อเพิ่ม Action ใหม่

- [ ] สร้าง `form-bean` (ใช้ `BaseForm` หรือ custom)
- [ ] สร้าง `action` ด้วย `className="BaseDomainActionMapping"`
- [ ] ตั้ง `parameter="cmd"` และ `validate="false"`
- [ ] ตั้ง `serviceName` (ต้องตรงกับ bean ใน applicationContext.xml)
- [ ] ตั้ง `baseDomainClassName` (ต้องตรงกับ HBM mapping)
- [ ] กำหนด `forward name="form"` และ `forward name="list"`
- [ ] Register config file ใน web.xml (ถ้าเป็นไฟล์ใหม่)
- [ ] ลงทะเบียน page code ใน UMS (สำหรับ user rights)
