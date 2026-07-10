# DF Framework - Skills Index

## Quick Reference Guide

DF Framework skills จากโค้ดจริงในโครงการ

---

## Configuration Files

### [web.xml](config/web-xml.md)
- Servlet 2.3 (Tomcat 5.5)
- Filter chain: Encoding → Hibernate → ThreadLocal → Security
- Session timeout, error pages
- **ต้องอ่านก่อนเริ่ม project**

### [applicationContext.xml](config/applicationContext-xml.md)
- Spring 2.x XML configuration
- Transaction management
- Shared baseDomainDAO pattern
- Service proxy configuration

### [struts-config.xml](config/struts-config-xml.md)
- Struts 1.x action mappings
- BaseDomainActionMapping properties
- Form beans
- Global forwards

### [hibernate-cfg.xml](config/hibernate-cfg-xml.md)
- Hibernate 3.x session factory (via Spring LocalSessionFactoryBean)
- Connection pool (C3P0)
- Dialect: Oracle 11g
- JavaMelody JDBC monitoring
- HBM file registration

---

## Layer Architecture

### [Action Layer](layer/action.md)
- Struts DispatchAction pattern
- Method naming: `do*`, `go*`
- Transaction management: `processCommit()`, `processRollback()`
- WebBoardAction real example

**Key Pattern:**
```java
public ActionForward doSave(...) {
    try {
        getService(mapping).saveBaseDomain(form.getFormData());
        processCommit();
    } catch(Exception e) {
        processException(...);
        processRollback();
        return form(...);
    }
    return goAfterSave(...);
}
```

### [Service Layer](layer/service.md)
- BaseDomainService hierarchy
- HQL query patterns
- Transaction naming: `save*` (write), `load*` (read)
- DlaService real example

**Key Pattern:**
```java
public List listAmphurByProvince(long provinceId) {
    return getBaseDomainDAO().find(
        "select o from Amphur as o where o.province.id=? order by o.name",
        new Object[]{provinceId});
}
```

### [DAO Layer](layer/dao.md)
- Shared baseDomainDAO pattern (NO custom DAOs)
- Automatic audit trail
- HQL queries (NOT native SQL)

**Key Pattern:**
```java
// Use getBaseDomainDAO() everywhere
baseDomainDAO.find(hql, params)
baseDomainDAO.findUnique(hql, params)
baseDomainDAO.save(domain)  // Auto-populates audit fields
```

### [Model/Domain Layer](layer/model.md)
- BaseDomain hierarchy
- HBM XML mapping (NOT annotations)
- Display helpers: `getXxxStr()`
- Collections initialized in field declaration

**Key Pattern:**
```java
public class WebBoard extends BaseDomain {
    private static final long serialVersionUID = 4247402308875863838L;

    // References
    private DlaOrg createdOrg;

    // Properties
    private String topic, detail;

    // Flags with defaults
    private String isActive = "Y";

    // Collections (initialize in field)
    private List replyList = new ArrayList();

    // Display helpers
    public String getReadCountStr() {
        return FormatUtil.formatCount(readCount);
    }
}
```

### [SearchCondition](layer/search-condition.md)
- Reflection-based WHERE building: property `xxx` + `getXxxField()` / `getXxxLikeField()` / `getXxxHql()`
- `getMoreHql()` / `getJoinDomain()` override hooks
- Array property → `IN (?, ?, ...)`; `hasValue()` null checks
- Paging/sorting: `orderBy`, `orderDesc`, `position`, `pageSize`

**Key Pattern:**
```java
public class ProductCondition extends SearchCondition {
    private String name;                                 // → upper(o.name) like upper(?)
    public String getNameLikeField() { return "o.name"; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
}
```

---

## Database

### [Hibernate Mapping](database/hibernate-mapping.md)
- HBM XML configuration
- AutoSequenceIdentifierGenerator (required)
- Table naming: TM_* (master), T_{MODULE}_* (transaction)
- Relationships: many-to-one, one-to-many

**Key Pattern:**
```xml
<class name="Province" table="TM_PROVINCE" batch-size="10">
    <id name="id" type="long" unsaved-value="0">
        <column name="PROVINCE_ID" not-null="true"/>
        <generator class="com.depthfirst.framework.hibernate.AutoSequenceIdentifierGenerator" />
    </id>
    <property name="name" column="PROVINCE_NAME" length="100" />
    <many-to-one name="region" column="REGION_ID" class="Region" />
</class>
```

### [Oracle Patterns](database/oracle-patterns.md)
- Oracle 11g specific patterns
- AutoSequenceIdentifierGenerator + sequence naming
- NLS_SORT=THAI_DICTIONARY via Spring AOP interceptor
- Oracle exception → Thai message mapping
- HQL query conventions (alias `o`, positional params)
- ojdbc8 driver + C3P0 connection pool

---

## View (JSP + Bootstrap)

### [JSP & Bootstrap](view/jsp-bootstrap.md)
- Struts Nested Tags (`nested:form`, `nested:text`, `nested:iterate`)
- Bootstrap 5.3 + AdminLTE 4 (Current: `_headermenu2.jsp`)
- Bootstrap 3 + AdminLTE 2 (Legacy: `_headermenu.jsp`)
- Bootstrap Icons (`bi bi-*`)
- SweetAlert2 for messages
- Form validation (`lang` attribute)
- Pagination (`_cursor.jsp`) + Column sorting (`_thorderby.jsp`)
- User rights: `canCreate`, `canUpdate`, `canDelete`, `canPrint`

**Key Pattern (BS5 - List):**
```jsp
<nested:form action="/module/entity">
<div class="card shadow-sm mb-3">
  <div class="card-header bg-light">
    <h5 class="mb-0"><i class="bi bi-search me-2"></i>ค้นหา</h5>
  </div>
  <div class="card-body">
    <div class="row g-3">
      <div class="col-12 col-md-4">
        <label class="form-label">ชื่อ</label>
        <nested:text styleClass="form-control" property="searchCondition.name" />
      </div>
    </div>
  </div>
  <div class="card-footer d-flex gap-2">
    <button class="btn btn-primary btn-sm" onclick="doGoto(0)">ค้นหา</button>
  </div>
</div>
```

---

## Report

### [iReport 3.0 / JasperReports 3.0](report/ireport3.md)
- iReport 3.0 Visual Designer + JasperReports 3.0.0
- JRXML template structure (bands, expressions, styles)
- Thai font: TH SarabunPSK + Identity-H encoding
- Thai Government: ตราครุฑ, พ.ศ., ลงชื่อ footer
- ReportData + JasperReportBuilder integration
- ⚠️ `ReportDataService` bean ต้อง wire เองก่อนใช้ `querySql()` (default ไม่มี)
- Export: PDF (default), XLS, RTF, HTML
- Sub-report, Grouping, Variables

**Key Pattern:**
```java
public ActionForward doPrint(...) {
    ReportData reportData = new ReportData();
    reportData.getParameterMap().put("REPORT_TITLE", "รายงานสรุป");
    reportData.getParameterMap().put("GARUDA_IMAGE_PATH", getRealPath("/images/garuda.png"));
    // recordList = List ของ Map/bean, key ตรงกับ <field> ใน .jrxml
    List recordList = new ArrayList();
    for(int i=0; i<list.size(); i++) {
        Object[] row = (Object[])list.get(i);
        HashMap rec = new HashMap();
        rec.put("col1", row[0]);  rec.put("col2", row[1]);  rec.put("amount", row[2]);
        recordList.add(rec);
    }
    reportData.setRecordList(recordList);
    File template = new File(getRealPath("/WEB-INF/reports/myReport.jrxml"));
    writeReport("JasperReportBuilder", template, reportData,
        "Report.pdf", mapping, form, request, response);
}
```

---

## Utilities & File Upload

### [Utilities & File Upload](util/util-fileupload.md)
- `com.depthfirst.framework.util` (~85 classes) — เช็คก่อนเขียน helper เองเสมอ
- `FormatUtil` (getXxxStr pattern), `DateUtil.toStartDate/toEndDate`, `NumberUtil.thaiBaht`
- `LabelValueBeanUtil` (dropdown), `HibernateLazyUtil` (lazy-init ก่อน export/DWR), `BeanComparator`
- `UploadFileService`: fileId flow, ICommitService/IRollbackService (stage จนกว่า processCommit), `/download/*`

---

## Environment Constraints

### ⚠️ JDK 1.8 Limitations
```java
// ❌ DON'T
list.stream().filter(x -> x.isActive()).collect(Collectors.toList());

// ✅ DO
for(int i=0; i<list.size(); i++) {
    if(((WebBoard)list.get(i)).getIsActive().equals("Y")) {
        result.add(list.get(i));
    }
}
```

### ⚠️ Servlet 2.3 (Tomcat 5.5)
- NO annotations (@WebServlet, @WebFilter)
- All configuration in XML
- NO async servlets

### ⚠️ Hibernate 3.x
- HBM XML (NOT annotations)
- NO JPA 2.x features
- NO CriteriaBuilder API

### ⚠️ Spring 2.x
- XML configuration (NOT annotation-based)
- Manual bean definition
- NO @Component, @Service, @Autowired

---

## Quick Start Checklist

### Adding a New Module

1. **[ ] Create Domain Class**
   - Extend BaseDomain
   - Add serialVersionUID
   - Initialize collections in field declaration
   - Add display helpers with `Str` suffix

2. **[ ] Create HBM Mapping**
   - Use AutoSequenceIdentifierGenerator
   - Set batch-size="10"
   - Map relationships

3. **[ ] Create Service**
   - Extend BaseDomainService
   - Implement interface
   - Use getBaseDomainDAO()

4. **[ ] Configure Spring**
   - Add bean in applicationContext.xml
   - Use baseServiceWrapper pattern
   - Inject baseDomainDAO

5. **[ ] Create Action**
   - Extend BaseDomainAction
   - Override doSave/doDelete as needed
   - Use processCommit/processRollback

6. **[ ] Configure Struts**
   - Add to struts-config.xml
   - Set serviceName, baseDomainClassName
   - Define forwards

7. **[ ] Create JSP Views**
   - Form view
   - List view

---

## Common Patterns Summary

### Transaction Management
```java
try {
    service.save(domain);
    processCommit();
} catch(Exception e) {
    processException(...);
    processRollback();
}
```

### Service Access
```java
protected IBaseDomainService getService(ActionMapping mapping) {
    String serviceName = ((BaseDomainActionMapping)mapping).getServiceName();
    return (IBaseDomainService)getApplicationContext().getBean(serviceName);
}
```

### HQL Queries
```java
// List query
List list = baseDomainDAO.find(
    "select o from WebBoard as o where o.isActive=? order by o.createdDate desc",
    new Object[]{"Y"});

// Single result
WebBoard board = (WebBoard)baseDomainDAO.findUnique(
    "select o from WebBoard as o where o.id=?",
    new Object[]{id});
```

### File Upload
```java
if(form.getFormFile() != null && form.getFormFile().getFileSize() > 0) {
    if(form.getFormFile().getFileSize() <= 512000) {
        domain.setFileId(getUploadFileService().saveFormFile("module", form.getFormFile()));
    }
}
```

---

## Naming Conventions

### Classes
- Domain: `{Entity}` (WebBoard, DlaOrg)
- Service Interface: `I{Module}Service` (IDlaService)
- Service Impl: `{Module}Service` (DlaService)
- Action: `{Entity}Action` (WebBoardAction)
- Form: `{Entity}Form` or `BaseForm`
- Condition: `{Entity}Condition` (WebBoardCondition)

### Methods
- **Action:** `do*`, `go*`, `list()`, `form()`, `init*()`
- **Service:** `save*`, `load*`, `delete*`, `list*`, `get*`, `count*`
- **Display:** `getXxxStr()`, `getXxxLabel()`

### Database
- **Master Tables:** `TM_{ENTITY}` (TM_PROVINCE)
- **Transaction Tables:** `T_{MODULE}_{ENTITY}` (T_DLA_WEB_BOARD)
- **Primary Key:** `{ENTITY}_ID` (PROVINCE_ID)
- **Foreign Key:** `{REF_ENTITY}_ID` (REGION_ID)

---

## DO and DON'T Summary

### ✅ ALWAYS DO
- Extend framework base classes
- Use XML configuration (NO annotations)
- Use traditional loops (NO Stream API)
- Use processCommit/processRollback
- Use shared baseDomainDAO
- Initialize collections in field declaration
- Use AutoSequenceIdentifierGenerator
- Follow naming conventions

### ❌ NEVER DO
- Use JPA/Hibernate annotations
- Use Stream API or lambdas
- Create custom DAO classes
- Manually set audit fields
- Use native SQL (use HQL)
- Initialize collections in constructor
- Use other ID generators
- Bypass framework base classes

---

## Real Code Locations

### Framework Classes
- BaseDomain: `/com/depthfirst/framework/domain/BaseDomain.java`
- BaseDomainAction: `/com/depthfirst/framework/struts/BaseDomainAction.java`
- BaseDomainService: `/com/depthfirst/framework/service/BaseDomainService.java`
- BaseDomainDAO: `/com/depthfirst/framework/dao/BaseDomainDAO.java`

### Project Examples
- WebBoard: `/com/depthfirst/project/dla/domain/WebBoard.java`
- WebBoardAction: `/com/depthfirst/project/dla/struts/WebBoardAction.java`
- DlaService: `/com/depthfirst/project/dla/service/DlaService.java`

### View (JSP + Bootstrap)
- Header (Current): `/WebContent/include/_headermenu2.jsp`
- Header (Legacy): `/WebContent/include/_headermenu.jsp`
- Footer: `/WebContent/include/_footermenu.jsp`
- Pagination: `/WebContent/include/_cursor.jsp`
- Column sort: `/WebContent/include/_thorderby.jsp`
- Messages: `/WebContent/include/_responseMessage.jsp`
- JS core: `/WebContent/js/struts.js`
- Validation: `/WebContent/js/validateForm.js`
- Example List: `/WebContent/skill/skillList.jsp`
- Example Form: `/WebContent/skill/skillForm.jsp`

### Report Framework
- IReportBuilder: `/com/depthfirst/framework/report/IReportBuilder.java`
- JasperReportBuilder: `/com/depthfirst/framework/report/JasperReportBuilder.java`
- ReportData: `/com/depthfirst/framework/report/ReportData.java`
- ExcelReportBuilder: `/com/depthfirst/framework/report/ExcelReportBuilder.java`
- PdfFormReportBuilder: `/com/depthfirst/framework/report/PdfFormReportBuilder.java`
- ExcelTableReport: `/com/depthfirst/framework/report/table/ExcelTableReport.java`

### Configuration
- web.xml: `/WebContent/WEB-INF/web.xml`
- applicationContext.xml: `/WebContent/WEB-INF/applicationContext.xml`
- Struts config: `/WebContent/WEB-INF/ums-struts-config.xml`
- HBM files: `/src/dla.hbm.xml`

---

## Tech Stack

- **Java:** JDK 1.8 (NO newer versions)
- **Web Framework:** Struts 1.x
- **ORM:** Hibernate 3.x (XML mapping)
- **IoC Container:** Spring 2.x (XML config)
- **Database:** Oracle 11g (ojdbc8)
- **Server:** Tomcat 5.5 (Servlet 2.4)
- **UI:** Bootstrap 5.3 + AdminLTE 4 (Current), Bootstrap 3 + AdminLTE 2 (Legacy)
- **AJAX:** DWR
- **Report:** iReport 3.0 / JasperReports 3.0, iText 1.3.1, POI 3.0.1
- **Logging:** Log4j

---

## Getting Help

1. Read [web.xml](config/web-xml.md) first
2. Study real patterns in action.md, service.md, dao.md, model.md
3. Check environment constraints (JDK 1.8, Servlet 2.3, Hibernate 3.x)
4. For reports: Read [iReport 3.0](report/ireport3.md) - JRXML templates, Thai fonts, พ.ศ. dates
5. Follow naming conventions strictly
6. Use real code examples from `/com/depthfirst/project/dla/` as templates

**ทุก pattern ในเอกสารนี้มาจากโค้ดจริงในโครงการ**
