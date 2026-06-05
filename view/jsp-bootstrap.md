---
name: df-jsp-bootstrap
description: >
  JSP view and Bootstrap patterns for DF Framework.
  Use when creating or modifying JSP pages with Struts Nested Tags,
  Bootstrap 5.3/AdminLTE 4 (current) or Bootstrap 3/AdminLTE 2 (legacy),
  form validation (lang attribute), pagination, column sorting,
  SweetAlert2 messages, and user rights display.
user-invocable: false
---

# DF Framework - JSP View & Bootstrap Skill

## Overview

**JSP Views** คือ Presentation Layer ใน DF Framework ใช้ร่วมกับ Struts Nested Tags และ Bootstrap

**Current Layout:** `_headermenu2.jsp` — Bootstrap 5.3 + AdminLTE 4
**Legacy Layout:** `_headermenu.jsp` — Bootstrap 5 + AdminLTE 2 (skin-blue)

**Taglib:** Struts Nested Tags (`struts-nested.tld`)
**Icons:** Bootstrap Icons 1.11.3 (`bi-*`)
**Alerts:** SweetAlert2
**Datepicker:** Bootstrap Datepicker (Thai locale, พ.ศ.)
**Select:** Select2

---

## Environment Constraints

### ⚠️ Bootstrap 5 (Current)
- ใช้ Bootstrap **5.3.3** + AdminLTE **4.0** (ไม่ใช่ Bootstrap 3)
- CSS classes: `form-select`, `form-label`, `d-flex`, `gap-2`, `g-3`, `me-1`, `ms-auto`
- Icons: Bootstrap Icons (`bi bi-*`), ไม่ใช่ Glyphicon
- Grid: `col-12 col-md-*` (mobile-first)
- Cards แทน Panels

### ⚠️ Bootstrap 3 (Legacy)
- Layout เก่า `_headermenu.jsp` ยังใช้ AdminLTE 2 classes
- CSS classes: `form-group`, `col-xs-*`, `pull-left`, `pull-right`
- Icons: Font Awesome (`fa fa-*`)
- Panels แทน Cards

### ⚠️ Servlet 2.4 / Tomcat 5.5
- ใช้ JSP scriptlet (`<% %>`) ไม่ใช่ EL expressions
- ใช้ Struts Nested Tags ไม่ใช่ JSTL

---

## File Structure

```
WebContent/
├── include/
│   ├── _headermenu2.jsp        ← Current layout (BS5 + AdminLTE 4)
│   ├── _headermenu.jsp         ← Legacy layout (AdminLTE 2)
│   ├── _headerStyleLib.jsp     ← CSS includes
│   ├── _headerScriptLib.jsp    ← JS includes
│   ├── _footermenu.jsp         ← Footer + close tags + init scripts
│   ├── _responseMessage.jsp    ← SweetAlert2 messages
│   ├── _cursor.jsp             ← Pagination component
│   ├── _thorderby.jsp          ← Column sorting component
│   └── _headerpopup.jsp        ← Popup window header
├── js/
│   ├── struts.js               ← doCmd(), doGoto(), doSort(), confirmDelete()
│   ├── validateForm.js         ← Form validation (lang attribute)
│   ├── validateDate.js         ← Thai date validation
│   ├── validateNumber.js       ← Number validation
│   ├── util.js                 ← Utility functions
│   ├── bootstrap-datepicker.js ← Datepicker plugin
│   └── bootstrap-datepicker-thai.js ← Thai locale
├── css/
│   └── custom.css              ← Project custom styles
├── {module}/
│   ├── {entity}List.jsp        ← Search + result list
│   └── {entity}Form.jsp        ← Create/Update/View form
└── WEB-INF/
    └── tld/
        └── struts-nested.tld   ← Struts Nested taglib
```

---

## Page Structure (Bootstrap 5 - Current)

### List View Template

```jsp
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
<%@ taglib uri="/WEB-INF/tld/struts-nested.tld" prefix="nested"%>

<%@ include file="/include/_headermenu2.jsp" %>

<nested:form action="/{module}/{entity}">
<nested:define id="pageCode" property="pageCode" type="String" />
<input type="hidden" name="cmd" value="" />
<input type="hidden" name="data_index" value="" />

<!-- ═══════════ SEARCH CARD ═══════════ -->
<div class="card shadow-sm mb-3">
  <div class="card-header bg-light">
    <h5 class="mb-0"><i class="bi bi-search me-2"></i>ค้นหาข้อมูล</h5>
  </div>
  <div class="card-body">
    <div class="row g-3">
      <div class="col-12 col-md-4">
        <label class="form-label">ชื่อ</label>
        <nested:text styleClass="form-control" property="searchCondition.name"
          size="50" maxlength="200" />
      </div>
      <div class="col-12 col-md-4">
        <label class="form-label">สถานะ</label>
        <nested:select styleClass="form-select" property="searchCondition.isActive">
          <option value="">ทั้งหมด</option>
          <nested:optionsCollection property="isActiveList" />
        </nested:select>
      </div>
    </div>
  </div>
  <div class="card-footer d-flex gap-2 flex-wrap">
    <button type="button" class="btn btn-primary btn-sm" onclick="doGoto(0)">
      <i class="bi bi-search me-1"></i>ค้นหา
    </button>
    <button type="button" class="btn btn-outline-secondary btn-sm"
      onclick="doCmd('listAll')">แสดงทั้งหมด</button>
    <button type="button" class="btn btn-outline-secondary btn-sm"
      onclick="doCmd('resetSearch')">เริ่มค้นหาใหม่</button>
    <button type="button" class="btn btn-outline-success btn-sm"
      onclick="doCmd('exportExcel')">
      <i class="bi bi-file-earmark-excel me-1"></i>ส่งออก Excel
    </button>
  </div>
</div>

<!-- ═══════════ RESULTS TABLE ═══════════ -->
<div class="card shadow-sm">
  <div class="card-body p-0">
    <nested:notEmpty property="searchResult.data">
      <div class="table-responsive">
        <table class="table table-hover align-middle mb-0">
          <thead class="table-light">
            <tr>
              <th style="width:40px">#</th>
              <% String thOrderBy[][] = {
                  {"ชื่อ", "o.name"},
                  {"สถานะ", "o.isActive"}
              }; %>
              <%@ include file="/include/_thorderby.jsp" %>
              <th style="width:100px"></th>
            </tr>
          </thead>
          <tbody>
            <nested:define id="searchCondition" property="searchCondition"
              type="com.depthfirst.framework.search.SearchCondition" />
            <nested:iterate property="searchResult.data" id="result" indexId="ind">
              <tr>
                <td class="text-end text-muted small">
                  <%= ind.intValue()+searchCondition.getPosition()+1 %>
                </td>
                <td><nested:write name="result" property="name" /></td>
                <td><nested:write name="result" property="isActive" /></td>
                <td class="text-center">
                  <a class="btn btn-info btn-sm" title="ดูข้อมูล"
                    href="javascript:doCmd('goView', <%= ind %>)">
                    <i class="bi bi-eye"></i>
                  </a>
                  <nested:equal name="<%= pageCode %>" property="canUpdate" value="true">
                    <a title="แก้ไข" class="btn btn-warning btn-sm"
                      href="javascript:doCmd('goUpdate', <%= ind %>)">
                      <i class="bi bi-pencil"></i>
                    </a>
                  </nested:equal>
                  <nested:equal name="<%= pageCode %>" property="canDelete" value="true">
                    <a title="ลบข้อมูล" class="btn btn-danger btn-sm"
                      href="javascript:doCmd('doDelete', <%= ind %>)">
                      <i class="bi bi-trash3"></i>
                    </a>
                  </nested:equal>
                </td>
              </tr>
            </nested:iterate>
          </tbody>
        </table>
        <%@ include file="/include/_cursor.jsp" %>
      </div>
    </nested:notEmpty>
    <nested:empty property="searchResult.data">
      <nested:equal property="searchResult.processed" value="true">
        <p class="text-center text-muted p-3 mb-0">ไม่พบข้อมูลตามเงื่อนไข</p>
      </nested:equal>
    </nested:empty>
  </div>
  <nested:equal property="canCreate" value="true">
    <div class="card-footer">
      <button type="button" class="btn btn-success btn-sm" onclick="doCmd('goCreate')">
        <i class="bi bi-plus-circle me-1"></i>เพิ่มข้อมูล
      </button>
    </div>
  </nested:equal>
</div>

</nested:form>

<%@ include file="/include/_footermenu.jsp" %>
```

### Form View Template

```jsp
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
<%@ taglib uri="/WEB-INF/tld/struts-nested.tld" prefix="nested"%>

<%@ include file="/include/_headermenu2.jsp" %>

<nested:form2 action="/{module}/{entity}" styleClass="needs-validation" novalidate="true">
<nested:define id="editable" property="editable" type="Boolean" />
<input type="hidden" name="cmd" value="" />
<nested:hidden property="formData.id" />

<!-- ═══════════ MAIN CARD ═══════════ -->
<div class="card shadow-sm mb-3">
  <div class="card-header bg-light">
    <h5 class="mb-0">
      <i class="bi bi-lightning me-2"></i>
      <nested:write property="formModeStr" />ข้อมูล
    </h5>
  </div>
  <div class="card-body">
    <div class="row g-3">
      <div class="col-12 col-md-6">
        <label class="form-label">ชื่อ <span class="text-danger">*</span></label>
        <nested:text property="formData.name" styleClass="form-control"
          size="50" maxlength="200"
          lang="property['ชื่อ',required,,200]" required="true"
          readonly="<%= !editable.booleanValue() %>" />
      </div>
      <div class="col-12 col-md-4">
        <label class="form-label">หมวดหมู่</label>
        <nested:text property="formData.category" styleClass="form-control"
          size="30" maxlength="100"
          lang="property['หมวดหมู่',,,100]"
          readonly="<%= !editable.booleanValue() %>" />
      </div>
      <div class="col-12 col-md-2">
        <label class="form-label">สถานะ</label>
        <nested:select property="formData.isActive" styleClass="form-select"
          lang="property['สถานะ']"
          disabled="<%= !editable.booleanValue() %>">
          <nested:optionsCollection property="isActiveList" />
        </nested:select>
      </div>
      <div class="col-12">
        <label class="form-label">รายละเอียด</label>
        <nested:textarea property="formData.description" styleClass="form-control"
          cols="60" rows="4"
          lang="property['รายละเอียด',,,4000]"
          readonly="<%= !editable.booleanValue() %>" />
      </div>
    </div>
  </div>
</div>

<!-- ═══════════ STICKY FOOTER BUTTONS ═══════════ -->
<div class="bg-white border-top py-2 px-3 position-sticky bottom-0 d-flex gap-2">
  <nested:equal property="editable" value="true">
    <button type="button" class="btn btn-success" onclick="doCmd('doSave')">
      <i class="bi bi-save me-1"></i>บันทึก
    </button>
  </nested:equal>
  <button type="button" class="btn btn-outline-secondary" onclick="doCmd('list')">
    <i class="bi bi-arrow-left me-1"></i>กลับไป
  </button>
</div>

</nested:form2>

<%@ include file="/include/_footermenu.jsp" %>
```

---

## Page Structure (Bootstrap 3 - Legacy)

### Legacy List View Template

```jsp
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
<%@ taglib uri="/WEB-INF/tld/struts-nested.tld" prefix="nested"%>

<%@ include file="/include/_headermenu.jsp" %>

<nested:form action="/{module}/{entity}">
<nested:define id="pageCode" property="pageCode" type="String" />
<input type="hidden" name="cmd" value="" />
<input type="hidden" name="data_index" value="" />

<!-- ═══════════ SEARCH PANEL ═══════════ -->
<div class="box box-primary">
  <div class="box-header with-border">
    <h3 class="box-title"><i class="fa fa-search"></i> ค้นหาข้อมูล</h3>
  </div>
  <div class="box-body">
    <div class="row">
      <div class="col-md-4">
        <div class="form-group">
          <label>ชื่อ</label>
          <nested:text styleClass="form-control" property="searchCondition.name"
            size="50" maxlength="200" />
        </div>
      </div>
      <div class="col-md-4">
        <div class="form-group">
          <label>สถานะ</label>
          <nested:select styleClass="form-control" property="searchCondition.isActive">
            <option value="">ทั้งหมด</option>
            <nested:optionsCollection property="isActiveList" />
          </nested:select>
        </div>
      </div>
    </div>
  </div>
  <div class="box-footer">
    <button type="button" class="btn btn-primary btn-sm" onclick="doGoto(0)">
      <i class="fa fa-search"></i> ค้นหา
    </button>
    <button type="button" class="btn btn-default btn-sm"
      onclick="doCmd('resetSearch')">เริ่มค้นหาใหม่</button>
    <button type="button" class="btn btn-success btn-sm"
      onclick="doCmd('exportExcel')">
      <i class="fa fa-file-excel-o"></i> ส่งออก Excel
    </button>
  </div>
</div>

<!-- ═══════════ RESULTS TABLE ═══════════ -->
<div class="box box-primary">
  <div class="box-body table-responsive no-padding">
    <nested:notEmpty property="searchResult.data">
      <table class="table table-hover table-striped">
        <thead>
          <tr>
            <th style="width:40px">#</th>
            <% String thOrderBy[][] = {
                {"ชื่อ", "o.name"},
                {"สถานะ", "o.isActive"}
            }; %>
            <%@ include file="/include/_thorderby.jsp" %>
            <th style="width:100px"></th>
          </tr>
        </thead>
        <tbody>
          <nested:define id="searchCondition" property="searchCondition"
            type="com.depthfirst.framework.search.SearchCondition" />
          <nested:iterate property="searchResult.data" id="result" indexId="ind">
            <tr>
              <td><%= ind.intValue()+searchCondition.getPosition()+1 %></td>
              <td><nested:write name="result" property="name" /></td>
              <td><nested:write name="result" property="isActive" /></td>
              <td class="text-center">
                <a class="btn btn-info btn-xs"
                  href="javascript:doCmd('goView', <%= ind %>)">
                  <i class="fa fa-eye"></i>
                </a>
                <nested:equal name="<%= pageCode %>" property="canUpdate" value="true">
                  <a class="btn btn-warning btn-xs"
                    href="javascript:doCmd('goUpdate', <%= ind %>)">
                    <i class="fa fa-pencil"></i>
                  </a>
                </nested:equal>
                <nested:equal name="<%= pageCode %>" property="canDelete" value="true">
                  <a class="btn btn-danger btn-xs"
                    href="javascript:doCmd('doDelete', <%= ind %>)">
                    <i class="fa fa-trash"></i>
                  </a>
                </nested:equal>
              </td>
            </tr>
          </nested:iterate>
        </tbody>
      </table>
      <%@ include file="/include/_cursor.jsp" %>
    </nested:notEmpty>
    <nested:empty property="searchResult.data">
      <nested:equal property="searchResult.processed" value="true">
        <p class="text-center text-muted">ไม่พบข้อมูลตามเงื่อนไข</p>
      </nested:equal>
    </nested:empty>
  </div>
  <nested:equal property="canCreate" value="true">
    <div class="box-footer">
      <button type="button" class="btn btn-success btn-sm" onclick="doCmd('goCreate')">
        <i class="fa fa-plus-circle"></i> เพิ่มข้อมูล
      </button>
    </div>
  </nested:equal>
</div>

</nested:form>

<%@ include file="/include/_footermenu.jsp" %>
```

---

## Bootstrap 5 vs Bootstrap 3 Class Mapping

### Layout & Container

| Purpose | Bootstrap 5 (Current) | Bootstrap 3 (Legacy) |
|---------|----------------------|---------------------|
| Container | `card` | `box box-primary` |
| Header | `card-header bg-light` | `box-header with-border` |
| Body | `card-body` | `box-body` |
| Footer | `card-footer` | `box-footer` |
| Title | `<h5 class="mb-0">` | `<h3 class="box-title">` |

### Grid System

| Purpose | Bootstrap 5 | Bootstrap 3 |
|---------|------------|------------|
| Row with gap | `row g-3` | `row` |
| Column | `col-12 col-md-4` | `col-md-4` |
| Form group | (ไม่ต้องใช้) | `form-group` |

### Form Controls

| Purpose | Bootstrap 5 | Bootstrap 3 |
|---------|------------|------------|
| Text Input | `form-control` | `form-control` |
| Select | `form-select` | `form-control` |
| Label | `form-label` | `<label>` (no class) |
| Checkbox | `form-check-input` | (no class) |
| Read-only text | `form-control-plaintext` | `form-control-static` |

### Buttons

| Purpose | Bootstrap 5 | Bootstrap 3 |
|---------|------------|------------|
| Small button | `btn btn-primary btn-sm` | `btn btn-primary btn-sm` |
| Extra small | (ไม่มี btn-xs) | `btn btn-primary btn-xs` |
| Outlined | `btn btn-outline-secondary` | `btn btn-default` |
| Button group | `d-flex gap-2` | (inline) |

### Spacing & Alignment

| Purpose | Bootstrap 5 | Bootstrap 3 |
|---------|------------|------------|
| Margin right | `me-1`, `me-2` | `mr-1` หรือ space |
| Margin left | `ms-auto` | `pull-right` |
| Margin bottom | `mb-0`, `mb-3` | ไม่มี utility |
| Padding | `p-0`, `p-3`, `px-3`, `py-2` | ไม่มี utility |
| Flex | `d-flex gap-2 flex-wrap` | ไม่มี |
| Text align | `text-end` | `text-right` |
| Float | ไม่ใช้ float | `pull-left`, `pull-right` |

### Icons

| Purpose | Bootstrap 5 (Bootstrap Icons) | Bootstrap 3 (Font Awesome) |
|---------|------------------------------|---------------------------|
| Search | `bi bi-search` | `fa fa-search` |
| Add | `bi bi-plus-circle` | `fa fa-plus-circle` |
| Edit | `bi bi-pencil` | `fa fa-pencil` |
| Delete | `bi bi-trash3` | `fa fa-trash` |
| View | `bi bi-eye` | `fa fa-eye` |
| Save | `bi bi-save` | `fa fa-save` |
| Back | `bi bi-arrow-left` | `fa fa-arrow-left` |
| Excel | `bi bi-file-earmark-excel` | `fa fa-file-excel-o` |
| User | `bi bi-person-circle` | `fa fa-user-circle` |
| Group | `bi bi-people` | `fa fa-users` |
| Key | `bi bi-key` | `fa fa-key` |
| Calendar | `bi bi-calendar-range` | `fa fa-calendar` |
| History | `bi bi-clock-history` | `fa fa-clock-o` |
| Print | `bi bi-printer` | `fa fa-print` |
| Menu | `bi bi-list` | `fa fa-bars` |

### Table

| Purpose | Bootstrap 5 | Bootstrap 3 |
|---------|------------|------------|
| Table | `table table-hover align-middle mb-0` | `table table-hover table-striped` |
| Header | `<thead class="table-light">` | `<thead>` |
| Responsive | `<div class="table-responsive">` | `<div class="table-responsive">` |

---

## Core Components

### 1. Struts Nested Tags Reference

#### Form Tags
```jsp
<!-- List form (standard) -->
<nested:form action="/module/entity">

<!-- Edit form (Bootstrap 5 validation) -->
<nested:form2 action="/module/entity" styleClass="needs-validation" novalidate="true">
```

#### Input Tags
```jsp
<!-- Text input -->
<nested:text property="formData.name" styleClass="form-control"
  size="50" maxlength="200"
  lang="property['ชื่อ',required,,200]" required="true"
  readonly="<%= !editable.booleanValue() %>" />

<!-- Password -->
<nested:password property="password1" styleClass="form-control"
  size="20" maxlength="20"
  lang="property['รหัสผ่าน',required,6,15,isPasswordChars]" />

<!-- Textarea -->
<nested:textarea property="formData.description" styleClass="form-control"
  cols="60" rows="4"
  lang="property['รายละเอียด',,,4000]"
  readonly="<%= !editable.booleanValue() %>" />

<!-- Hidden -->
<nested:hidden property="formData.id" />

<!-- Checkbox -->
<nested:checkbox styleClass="form-check-input" property="isSelect" value="Y"
  disabled="<%= !editable.booleanValue() %>" />

<!-- Select -->
<nested:select property="formData.isActive" styleClass="form-select"
  lang="property['สถานะ']"
  disabled="<%= !editable.booleanValue() %>">
  <nested:optionsCollection property="isActiveList" />
</nested:select>

<!-- Select with label/value -->
<nested:select styleClass="form-select" property="searchCondition.roleId">
  <option value=""></option>
  <nested:optionsCollection property="roleList" label="name" value="id" />
</nested:select>

<!-- Datepicker -->
<nested:text property="formData.fromDateStr" styleClass="form-control"
  dataProvide="datepicker" dataDateLanguage="th-th" placeholder="DD/MM/YYYY"
  readonly="<%= !editable.booleanValue() %>"
  lang="property[,,,,,,isDate]" />
```

#### Display Tags
```jsp
<!-- Write property -->
<nested:write property="formModeStr" />
<nested:write name="result" property="name" />

<!-- Define variable -->
<nested:define id="pageCode" property="pageCode" type="String" />
<nested:define id="editable" property="editable" type="Boolean" />
<nested:define id="searchCondition" property="searchCondition"
  type="com.depthfirst.framework.search.SearchCondition" />
```

#### Conditional Tags
```jsp
<!-- Equals -->
<nested:equal property="canCreate" value="true">
  <!-- show create button -->
</nested:equal>

<nested:equal name="<%= pageCode %>" property="canUpdate" value="true">
  <!-- show update button -->
</nested:equal>

<!-- Not empty (collection has items) -->
<nested:notEmpty property="searchResult.data">
  <!-- show results table -->
</nested:notEmpty>

<!-- Empty (no results) -->
<nested:empty property="searchResult.data">
  <nested:equal property="searchResult.processed" value="true">
    <p class="text-center text-muted p-3 mb-0">ไม่พบข้อมูลตามเงื่อนไข</p>
  </nested:equal>
</nested:empty>

<!-- Present (property exists) -->
<nested:present property="userRoleList">
  <!-- show role list -->
</nested:present>

<nested:notPresent property="userNodeList">
  <!-- show alternative -->
</nested:notPresent>
```

#### Iteration Tags
```jsp
<nested:iterate property="searchResult.data" id="result" indexId="ind">
  <tr>
    <td><%= ind.intValue()+searchCondition.getPosition()+1 %></td>
    <td><nested:write name="result" property="name" /></td>
  </tr>
</nested:iterate>
```

### 2. Form Validation (lang attribute)

```
lang="property['FieldLabel', required, minLength, maxLength, customValidator, refField, typeValidator]"
```

| Position | Purpose | Example |
|----------|---------|---------|
| 1 | Field label (Thai) | `'ชื่อ'` |
| 2 | Required flag | `required` |
| 3 | Min length | `6` |
| 4 | Max length | `200` |
| 5 | Custom validator function | `isPasswordChars`, `checkToDateStatus` |
| 6 | Reference field | `formData.fromDateStr` |
| 7 | Type validator | `isDate` |

**Examples:**
```jsp
<!-- Required text, max 200 -->
lang="property['ชื่อ',required,,200]"

<!-- Required password, min 6, max 15, custom validator -->
lang="property['รหัสผ่าน',required,6,15,isPasswordChars]"

<!-- Date field -->
lang="property[,,,,,,isDate]"

<!-- To-date with from-date reference -->
lang="property['วันที่สิ้นสุด',,,,isToDate,formData.fromDateStr,isDate]"

<!-- Optional, max 100 -->
lang="property['หมวดหมู่',,,100]"

<!-- Select with custom validator -->
lang="property['',,,,checkToDateStatus]"
```

### 3. JavaScript Functions (struts.js)

```javascript
// Submit form with command
doCmd('doSave')           // Save
doCmd('doDelete', index)  // Delete (shows SweetAlert confirm)
doCmd('goCreate')         // Navigate to create
doCmd('goUpdate', index)  // Navigate to update
doCmd('goView', index)    // Navigate to view
doCmd('list')             // Back to list
doCmd('listAll')          // Show all
doCmd('resetSearch')      // Reset search
doCmd('exportExcel')      // Export Excel

// Pagination
doGoto(0)                 // Go to first page / Search
doGoto(position)          // Go to specific position

// Column sorting
doSort('o.name', 0)       // Sort ascending
doSort('o.name', 1)       // Sort descending

// Checkbox
doCheckAll(form, 'status_all', 'status_ind')  // Check/uncheck all
```

### 4. Required Hidden Fields

```jsp
<!-- ทุก List view ต้องมี -->
<input type="hidden" name="cmd" value="" />
<input type="hidden" name="data_index" value="" />

<!-- ทุก Form view ต้องมี -->
<input type="hidden" name="cmd" value="" />
<nested:hidden property="formData.id" />

<!-- Pagination/Sorting (include อัตโนมัติจาก _cursor.jsp และ _thorderby.jsp) -->
<nested:hidden property="searchCondition.position" />
<nested:hidden property="searchCondition.orderBy" />
<nested:hidden property="searchCondition.orderDesc" />
```

### 5. Column Sorting (_thorderby.jsp)

```jsp
<!-- กำหนด columns ก่อน include -->
<% String thOrderBy[][] = {
    {"ชื่อ", "o.name"},           // sortable column
    {"หมวดหมู่", "o.category"},    // sortable column
    {"สถานะ", "o.isActive"},      // sortable column
    {"รายละเอียด", null}           // null = not sortable
}; %>
<%@ include file="/include/_thorderby.jsp" %>
```

### 6. Pagination (_cursor.jsp)

```jsp
<!-- Include หลัง table, ก่อน </div> ของ table-responsive -->
<%@ include file="/include/_cursor.jsp" %>
```

แสดง: Page size selector + "X ถึง Y จาก Z" + First/Prev/Next/Last buttons

### 7. Message Display (_responseMessage.jsp)

```jsp
<!-- Include อัตโนมัติใน _footermenu.jsp -->
<!-- ใช้ SweetAlert2 -->
<!-- Success: ข้อความที่มีคำว่า "เรียบร้อย" -->
<!-- Error: ข้อความอื่น -->
```

**จาก Action:**
```java
setMessage(mapping, form, request, response, "บันทึกข้อมูลเรียบร้อยแล้ว");  // success
setMessage(mapping, form, request, response, "ไฟล์แนบต้องมีขนาดไม่เกิน 500K."); // error
```

### 8. User Rights Pattern

```jsp
<!-- Define pageCode ที่ต้นไฟล์ -->
<nested:define id="pageCode" property="pageCode" type="String" />

<!-- Check create permission -->
<nested:equal property="canCreate" value="true">
  <button onclick="doCmd('goCreate')">เพิ่มข้อมูล</button>
</nested:equal>

<!-- Check update permission (in iterate loop) -->
<nested:equal name="<%= pageCode %>" property="canUpdate" value="true">
  <a href="javascript:doCmd('goUpdate', <%= ind %>)">แก้ไข</a>
</nested:equal>

<!-- Check delete permission -->
<nested:equal name="<%= pageCode %>" property="canDelete" value="true">
  <a href="javascript:doCmd('doDelete', <%= ind %>)">ลบ</a>
</nested:equal>

<!-- Check print permission -->
<nested:equal name="<%= pageCode %>" property="canPrint" value="true">
  <button onclick="doCmd('doPrint')">พิมพ์</button>
</nested:equal>

<!-- Editable/readonly form fields -->
<nested:define id="editable" property="editable" type="Boolean" />
<nested:text property="formData.name"
  readonly="<%= !editable.booleanValue() %>" />
<nested:select property="formData.isActive"
  disabled="<%= !editable.booleanValue() %>">
```

---

## Advanced Patterns

### Checkbox Select All + Bulk Action

```jsp
<!-- Header with bulk action buttons -->
<div class="card-header bg-light d-flex gap-2">
  <nested:equal property="canUpdate" value="true">
    <button type="button" class="btn btn-success btn-sm"
      onclick="if(confirm('ยืนยัน?')) doCmd('doEnableUsers')">
      <i class="bi bi-check-circle me-1"></i>เปิดการใช้งาน
    </button>
    <button type="button" class="btn btn-danger btn-sm"
      onclick="if(confirm('ยืนยัน?')) doCmd('doDisableUsers')">
      <i class="bi bi-x-circle me-1"></i>ปิดการใช้งาน
    </button>
  </nested:equal>
</div>

<!-- Table header with select-all checkbox -->
<th style="width:30px">
  <input type="checkbox" class="form-check-input" name="status_all"
    onclick="doCheckAll(this.form, 'status_all', 'status_ind')" />
</th>

<!-- Row checkbox -->
<td class="text-center">
  <input type="checkbox" class="form-check-input" name="status_ind"
    value="<%= ind.intValue() %>" />
</td>
```

### Multiple Cards in Form

```jsp
<!-- Main info card -->
<div class="card shadow-sm mb-3">
  <div class="card-header bg-light">
    <h5 class="mb-0"><i class="bi bi-person-circle me-2"></i>ข้อมูลหลัก</h5>
  </div>
  <div class="card-body">
    <!-- fields -->
  </div>
</div>

<!-- Additional info card -->
<div class="card shadow-sm mb-3">
  <div class="card-header bg-light">
    <h5 class="mb-0"><i class="bi bi-diagram-3 me-2"></i>ข้อมูลเพิ่มเติม</h5>
  </div>
  <div class="card-body">
    <!-- more fields or nested table -->
  </div>
</div>
```

### Section Divider within Card

```jsp
<div class="col-12">
  <hr class="my-2">
  <h6 class="text-muted"><i class="bi bi-key me-1"></i>ข้อมูลรหัสผ่าน</h6>
</div>
```

### Input Group (Input + Button)

```jsp
<div class="col-12 col-md-6">
  <label class="form-label">รหัสผ่าน <span class="text-danger">*</span></label>
  <div class="input-group">
    <nested:password styleClass="form-control" property="password1"
      size="20" maxlength="20" required="true"
      lang="property['รหัสผ่าน',required,6,15,isPasswordChars]" />
    <button type="button" class="btn btn-outline-secondary"
      onclick="setRandomPassword(this.form)">สุ่ม</button>
  </div>
</div>
```

### Read-only Display (form-control-plaintext)

```jsp
<nested:equal property="editable" value="false">
  <div class="col-12 col-md-6">
    <label class="form-label">เปลี่ยนรหัสผ่านครั้งล่าสุด</label>
    <div class="form-control-plaintext">
      <nested:write property="formData.lastChangePasswordStr" />
    </div>
  </div>
</nested:equal>
```

### Nested Table within Form

```jsp
<div class="table-responsive">
  <table class="table table-hover align-middle">
    <thead>
      <tr>
        <nested:equal property="editable" value="true">
          <th style="width:80px">
            <button type="button" class="btn btn-sm btn-outline-danger"
              onclick="doCmd('doDeleteItem')">
              <i class="bi bi-trash3"></i> ลบ
            </button>
          </th>
        </nested:equal>
        <th>รายการ</th>
      </tr>
    </thead>
    <tbody>
      <nested:iterate id="item" indexId="ind" property="formData.itemList">
        <tr>
          <nested:equal name="<%= pageCode %>" property="editable" value="true">
            <td class="text-center">
              <input type="checkbox" class="form-check-input"
                name="delete_ind" value="<%= ind.intValue() %>" />
            </td>
          </nested:equal>
          <td><nested:write property="name" /></td>
        </tr>
      </nested:iterate>
    </tbody>
  </table>
</div>
```

### Datepicker (Thai locale)

```jsp
<!-- Input with datepicker -->
<nested:text property="formData.fromDateStr" styleClass="form-control"
  dataProvide="datepicker" dataDateLanguage="th-th"
  placeholder="DD/MM/YYYY"
  readonly="<%= !editable.booleanValue() %>"
  lang="property[,,,,,,isDate]" />

<!-- Initialization in _footermenu.jsp -->
<script>
  $('.datepicker').datepicker({language:'th-th', format:'dd/mm/yyyy'})
</script>
```

### Select2

```jsp
<!-- Add class "select2" -->
<nested:select styleClass="form-select select2" property="formData.orgId">
  <option value=""></option>
  <nested:optionsCollection property="orgList" label="name" value="id" />
</nested:select>

<!-- Initialization in _footermenu.jsp -->
<script>
  $('.select2').select2()
</script>
```

---

## DO and DON'T

### ✅ DO

1. **Use `_headermenu2.jsp` for new pages**
```jsp
<%@ include file="/include/_headermenu2.jsp" %>
```

2. **Use `nested:form2` for edit forms (BS5 validation)**
```jsp
<nested:form2 action="/module/entity" styleClass="needs-validation" novalidate="true">
```

3. **Use `nested:form` for list/search pages**
```jsp
<nested:form action="/module/entity">
```

4. **Always include required hidden fields**
```jsp
<input type="hidden" name="cmd" value="" />
<input type="hidden" name="data_index" value="" />
```

5. **Use card layout for Bootstrap 5**
```jsp
<div class="card shadow-sm mb-3">
  <div class="card-header bg-light">
  <div class="card-body">
  <div class="card-footer d-flex gap-2">
```

6. **Use `form-select` for `<select>` in Bootstrap 5**
```jsp
<nested:select styleClass="form-select" property="...">
```

7. **Use Bootstrap Icons (`bi bi-*`)**
```jsp
<i class="bi bi-search me-1"></i>
```

8. **Check user rights before showing buttons**
```jsp
<nested:equal property="canCreate" value="true">
```

9. **Use `readonly` for text, `disabled` for select**
```jsp
<nested:text readonly="<%= !editable.booleanValue() %>" />
<nested:select disabled="<%= !editable.booleanValue() %>">
```

10. **Use sticky footer for form buttons**
```jsp
<div class="bg-white border-top py-2 px-3 position-sticky bottom-0 d-flex gap-2">
```

11. **Use `UTF-8` encoding always**
```jsp
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
```

### ❌ DON'T

1. **Don't use Bootstrap 3 classes in new pages**
```jsp
<!-- DON'T -->
<div class="form-group">
<select class="form-control">
<div class="panel panel-default">
<span class="glyphicon glyphicon-search"></span>
<div class="pull-right">
<button class="btn btn-xs">

<!-- DO -->
<div class="row g-3">
<select class="form-select">
<div class="card shadow-sm">
<i class="bi bi-search"></i>
<div class="ms-auto">
<button class="btn btn-sm">
```

2. **Don't use JSTL tags (`<c:out>`, `<c:if>`)**
```jsp
<!-- DON'T -->
<c:out value="${entity.name}" />
<c:if test="${form.canCreate}">

<!-- DO - Use Struts Nested tags -->
<nested:write name="result" property="name" />
<nested:equal property="canCreate" value="true">
```

3. **Don't forget `_footermenu.jsp`**
```jsp
<!-- DON'T - Missing footer -->
</nested:form>
<!-- page ends without footer -->

<!-- DO -->
</nested:form>
<%@ include file="/include/_footermenu.jsp" %>
```

4. **Don't submit forms directly**
```jsp
<!-- DON'T -->
<button type="submit">บันทึก</button>
<form onsubmit="...">

<!-- DO - Use doCmd() -->
<button type="button" onclick="doCmd('doSave')">บันทึก</button>
```

5. **Don't hardcode context path**
```jsp
<!-- DON'T -->
<img src="/myapp/images/icon.png" />

<!-- DO -->
<img src="<%= request.getContextPath() %>/images/icon.png" />
```

6. **Don't forget `form-label` class in Bootstrap 5**
```jsp
<!-- DON'T -->
<label>ชื่อ</label>

<!-- DO -->
<label class="form-label">ชื่อ</label>
```

7. **Don't mix Bootstrap 3 and 5 classes**
```jsp
<!-- DON'T -->
<div class="form-group col-md-4">  <!-- BS3 form-group + BS5 col -->
  <select class="form-control">     <!-- BS3 for select -->

<!-- DO - Pick one version consistently -->
<div class="col-12 col-md-4">       <!-- BS5 -->
  <select class="form-select">      <!-- BS5 -->
```

---

## Quick Reference

### Common Bootstrap Icons

| Icon | Class | Usage |
|------|-------|-------|
| Search | `bi bi-search` | ค้นหา |
| Add | `bi bi-plus-circle` | เพิ่มข้อมูล |
| Edit | `bi bi-pencil` | แก้ไข |
| Delete | `bi bi-trash3` | ลบ |
| View | `bi bi-eye` | ดูข้อมูล |
| Save | `bi bi-save` | บันทึก |
| Back | `bi bi-arrow-left` | กลับ |
| Excel | `bi bi-file-earmark-excel` | ส่งออก Excel |
| Print | `bi bi-printer` | พิมพ์ |
| User | `bi bi-person-circle` | ผู้ใช้ |
| Group | `bi bi-people` | กลุ่ม |
| Key | `bi bi-key` | รหัสผ่าน |
| Calendar | `bi bi-calendar-range` | วันที่ |
| History | `bi bi-clock-history` | ประวัติ |
| Check | `bi bi-check-circle` | เปิดใช้งาน |
| X | `bi bi-x-circle` | ปิดใช้งาน |
| Info | `bi bi-lightning` | ข้อมูล |

### Button Styles

| Button | Class | Usage |
|--------|-------|-------|
| Primary | `btn btn-primary btn-sm` | ค้นหา |
| Success | `btn btn-success btn-sm` | เพิ่ม, บันทึก |
| Warning | `btn btn-warning btn-sm` | แก้ไข |
| Danger | `btn btn-danger btn-sm` | ลบ |
| Info | `btn btn-info btn-sm` | ดูข้อมูล |
| Secondary | `btn btn-outline-secondary btn-sm` | กลับ, ยกเลิก |
| Excel | `btn btn-outline-success btn-sm` | ส่งออก Excel |

### Grid Breakpoints

| Breakpoint | Class | Min width |
|------------|-------|-----------|
| Extra small | `col-` | 0px |
| Small | `col-sm-` | 576px |
| Medium | `col-md-` | 768px |
| Large | `col-lg-` | 992px |
| Extra large | `col-xl-` | 1200px |

**Pattern:** `col-12 col-md-{n}` = Full width on mobile, {n}/12 on desktop

### Common Thai Messages

```
"ไม่พบข้อมูลตามเงื่อนไข"     // No results
"ทั้งหมด"                     // All
"ค้นหา"                       // Search
"แสดงทั้งหมด"                 // Show all
"เริ่มค้นหาใหม่"               // Reset search
"ส่งออก Excel"                // Export Excel
"เพิ่มข้อมูล"                  // Add data
"บันทึก"                      // Save
"กลับไป"                      // Go back
"ดูข้อมูล"                     // View
"แก้ไข"                       // Edit
"ลบข้อมูล"                    // Delete
"ยืนยัน"                      // Confirm
"ยกเลิก"                     // Cancel
"หน้าละ X รายการ"             // X items per page
"X ถึง Y จาก Z"              // X to Y of Z
```

---

## Real Code Locations

### Include Files
- Header (Current): `/WebContent/include/_headermenu2.jsp`
- Header (Legacy): `/WebContent/include/_headermenu.jsp`
- CSS includes: `/WebContent/include/_headerStyleLib.jsp`
- JS includes: `/WebContent/include/_headerScriptLib.jsp`
- Footer: `/WebContent/include/_footermenu.jsp`
- Messages: `/WebContent/include/_responseMessage.jsp`
- Pagination: `/WebContent/include/_cursor.jsp`
- Column sort: `/WebContent/include/_thorderby.jsp`

### JavaScript
- Form submit: `/WebContent/js/struts.js`
- Validation: `/WebContent/js/validateForm.js`
- Date validation: `/WebContent/js/validateDate.js`
- Utilities: `/WebContent/js/util.js`

### Example JSP Views
- skillList.jsp: `/WebContent/skill/skillList.jsp`
- skillForm.jsp: `/WebContent/skill/skillForm.jsp`
- userList.jsp: `/WebContent/ums/userList.jsp`
- userForm.jsp: `/WebContent/ums/userForm.jsp`

---

## Summary

### Bootstrap 5 (Current - `_headermenu2.jsp`)
- ✅ ใช้ `card` layout (`card-header`, `card-body`, `card-footer`)
- ✅ ใช้ `form-select` สำหรับ `<select>`
- ✅ ใช้ `form-label` สำหรับ `<label>`
- ✅ ใช้ `d-flex gap-2` สำหรับ button groups
- ✅ ใช้ `me-1`, `ms-auto` สำหรับ spacing
- ✅ ใช้ `bi bi-*` (Bootstrap Icons)
- ✅ ใช้ `position-sticky bottom-0` สำหรับ form footer
- ✅ ใช้ `nested:form2` สำหรับ edit forms

### Bootstrap 3 (Legacy - `_headermenu.jsp`)
- ✅ ใช้ `box` layout (`box-header`, `box-body`, `box-footer`)
- ✅ ใช้ `form-control` สำหรับทุก input/select
- ✅ ใช้ `form-group` ครอบ label + input
- ✅ ใช้ `pull-left`, `pull-right` สำหรับ alignment
- ✅ ใช้ `fa fa-*` (Font Awesome)
- ✅ ใช้ `btn-xs` สำหรับ small buttons ใน table

### ทั้งสอง Version
- ✅ ใช้ Struts Nested Tags (ไม่ใช่ JSTL)
- ✅ ใช้ `doCmd()`, `doGoto()`, `doSort()` จาก struts.js
- ✅ ใช้ hidden field `cmd` และ `data_index`
- ✅ ใช้ `_cursor.jsp` สำหรับ pagination
- ✅ ใช้ `_thorderby.jsp` สำหรับ column sorting
- ✅ ใช้ `lang` attribute สำหรับ validation
- ✅ ตรวจสอบ user rights ด้วย `canCreate`, `canUpdate`, `canDelete`
