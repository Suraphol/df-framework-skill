---
name: df-ireport
description: >
  iReport 3.0 / JasperReports 3.0 report patterns for DF Framework.
  Use when creating PDF/Excel reports with JRXML templates, Thai font (TH SarabunPSK),
  Garuda emblem headers, Buddhist Era dates (พ.ศ.), ReportData integration,
  grouping, sub-reports, and export configurations.
user-invocable: false
---

# DF Framework - iReport 3.0 / JasperReports 3.0 Skill

## Overview

**iReport 3.0** คือ Visual Report Designer สำหรับ JasperReports 3.0 ใช้ออกแบบ template รายงาน (.jrxml) แบบ drag-and-drop

**JasperReports version:** 3.0.0 (อยู่ใน `/WebContent/WEB-INF/lib/jasperreports-3.0.0.jar`)
**iReport version:** 3.0 (อยู่ใน `/WebContent/WEB-INF/lib/iReport.jar`)
**PDF Library:** iText 1.3.1 (`itext-1.3.1.jar`)
**Excel Library:** Apache POI 3.0.1 (`poi-3.0.1-FINAL-20070705.jar`)

---

## Environment Constraints

### ⚠️ JasperReports 3.0 Limitations
- **NO JasperReports 5.x/6.x features** (Tablix, HTML5 charts, etc.)
- **NO Groovy expressions** - ใช้ Java expressions เท่านั้น
- **NO Style Templates** (.jrtx) - ใช้ inline styles
- **NO Generic Elements** - ไม่รองรับ
- iReport 3.0 UI ต่างจาก Jaspersoft Studio มาก
- Export formats: PDF, XLS, RTF, HTML (ไม่มี XLSX, DOCX)

### ⚠️ JDK 1.8 Limitations
```java
// ❌ DON'T - No Stream API in report data preparation
list.stream().map(x -> x.getName()).collect(Collectors.toList());

// ✅ DO - Use traditional loops
List names = new ArrayList();
for(int i=0; i<list.size(); i++) {
    names.add(((WebBoard)list.get(i)).getTopic());
}
```

### ⚠️ Thai Government Requirements
- **MUST use TH SarabunPSK font** (or THSarabunNew) สำหรับข้อความภาษาไทย
- **MUST use พ.ศ.** (Buddhist Era) สำหรับวันที่
- **MUST include Garuda emblem** ในหัวรายงานทางราชการ
- **PDF Encoding:** Identity-H สำหรับ Unicode Thai

---

## Framework Architecture

### Report Class Hierarchy

```
IReportBuilder (interface)
  ├─ JasperReportBuilder      ← .jrxml / .jasper templates
  ├─ ExcelReportBuilder        ← .xls templates with $P{} $F{}
  ├─ MultiSheetExcelReportBuilder ← Multi-sheet Excel
  ├─ PdfFormReportBuilder      ← PDF form filling
  └─ CrystalReportBuilder      ← Crystal Reports (.rpt)
```

### Data Flow

```
┌──────────────┐     ┌──────────────┐     ┌──────────────────┐     ┌──────────┐
│ Action Class │────→│  ReportData  │────→│ JasperReportBuilder│────→│ PDF/XLS  │
│ (prepare     │     │ (parameters  │     │ (compile + fill   │     │ (output  │
│  data)       │     │  + records)  │     │  + export)        │     │  stream) │
└──────────────┘     └──────────────┘     └──────────────────┘     └──────────┘
```

### Key Framework Classes

**Location:** `com.depthfirst.framework.report.*` (in `df_framework.jar`)

| Class | Purpose |
|-------|---------|
| `IReportBuilder` | Interface - `writeReport(ReportData, File, OutputStream)` |
| `JasperReportBuilder` | JasperReports implementation - auto compile .jrxml |
| `ReportData` | Container สำหรับ parameters และ records |
| `ExcelTableReport` | สร้าง Excel จาก DataTable (search result export) |
| `ReportDataService` | `querySql`/`queryCall` → ReportData (⚠️ ต้อง wire bean เอง — ดู 3.1) |

---

## JRXML Template Structure (iReport 3.0)

### Basic Template

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE jasperReport PUBLIC
    "-//JasperReports//DTD Report Design//EN"
    "http://jasperreports.sourceforge.net/dtds/jasperreport.dtd">

<jasperReport name="MyReport"
              pageWidth="595" pageHeight="842"
              columnWidth="535" leftMargin="30" rightMargin="30"
              topMargin="20" bottomMargin="20">

    <!-- Thai Font Style -->
    <style name="ThaiFont" isDefault="true"
           fontName="TH SarabunPSK" fontSize="14"
           pdfFontName="THSarabun.ttf"
           pdfEncoding="Identity-H"
           isPdfEmbedded="true"/>

    <!-- Parameters -->
    <parameter name="REPORT_TITLE" class="java.lang.String"/>
    <parameter name="PRINT_DATE" class="java.lang.String"/>
    <parameter name="GARUDA_IMAGE_PATH" class="java.lang.String"/>
    <parameter name="ORG_NAME" class="java.lang.String"/>

    <!-- Fields (from ReportData records) -->
    <field name="col1" class="java.lang.String"/>
    <field name="col2" class="java.lang.String"/>
    <field name="col3" class="java.lang.String"/>
    <field name="amount" class="java.math.BigDecimal"/>

    <!-- Variables -->
    <variable name="totalAmount" class="java.math.BigDecimal"
              calculation="Sum">
        <variableExpression><![CDATA[$F{amount}]]></variableExpression>
    </variable>

    <variable name="rowNumber" class="java.lang.Integer"
              calculation="Count">
        <variableExpression><![CDATA[Boolean.TRUE]]></variableExpression>
    </variable>

    <!-- Title Band - Garuda Header -->
    <title>
        <band height="120">
            <image>
                <reportElement x="245" y="5" width="45" height="55"/>
                <imageExpression class="java.lang.String">
                    <![CDATA[$P{GARUDA_IMAGE_PATH}]]>
                </imageExpression>
            </image>
            <textField isBlankWhenNull="true">
                <reportElement style="ThaiFont" x="0" y="65" width="535" height="20"/>
                <textElement textAlignment="Center">
                    <font size="16" isBold="true"/>
                </textElement>
                <textFieldExpression class="java.lang.String">
                    <![CDATA[$P{REPORT_TITLE}]]>
                </textFieldExpression>
            </textField>
            <textField isBlankWhenNull="true">
                <reportElement style="ThaiFont" x="0" y="85" width="535" height="18"/>
                <textElement textAlignment="Center"/>
                <textFieldExpression class="java.lang.String">
                    <![CDATA[$P{ORG_NAME}]]>
                </textFieldExpression>
            </textField>
        </band>
    </title>

    <!-- Column Header -->
    <columnHeader>
        <band height="25">
            <staticText>
                <reportElement style="ThaiFont" x="0" y="0" width="50" height="25"
                               mode="Opaque" backcolor="#CCCCCC"/>
                <box>
                    <pen lineWidth="0.5"/>
                </box>
                <textElement textAlignment="Center" verticalAlignment="Middle">
                    <font isBold="true"/>
                </textElement>
                <text><![CDATA[ลำดับ]]></text>
            </staticText>
            <staticText>
                <reportElement style="ThaiFont" x="50" y="0" width="200" height="25"
                               mode="Opaque" backcolor="#CCCCCC"/>
                <box>
                    <pen lineWidth="0.5"/>
                </box>
                <textElement textAlignment="Center" verticalAlignment="Middle">
                    <font isBold="true"/>
                </textElement>
                <text><![CDATA[รายการ]]></text>
            </staticText>
            <staticText>
                <reportElement style="ThaiFont" x="250" y="0" width="100" height="25"
                               mode="Opaque" backcolor="#CCCCCC"/>
                <box>
                    <pen lineWidth="0.5"/>
                </box>
                <textElement textAlignment="Center" verticalAlignment="Middle">
                    <font isBold="true"/>
                </textElement>
                <text><![CDATA[จำนวนเงิน]]></text>
            </staticText>
        </band>
    </columnHeader>

    <!-- Detail Band -->
    <detail>
        <band height="20">
            <textField>
                <reportElement style="ThaiFont" x="0" y="0" width="50" height="20"/>
                <box>
                    <pen lineWidth="0.5"/>
                </box>
                <textElement textAlignment="Center" verticalAlignment="Middle"/>
                <textFieldExpression class="java.lang.String">
                    <![CDATA[String.valueOf($V{rowNumber})]]>
                </textFieldExpression>
            </textField>
            <textField isBlankWhenNull="true">
                <reportElement style="ThaiFont" x="50" y="0" width="200" height="20"/>
                <box leftPadding="5">
                    <pen lineWidth="0.5"/>
                </box>
                <textElement verticalAlignment="Middle"/>
                <textFieldExpression class="java.lang.String">
                    <![CDATA[$F{col1}]]>
                </textFieldExpression>
            </textField>
            <textField isBlankWhenNull="true" pattern="#,##0.00">
                <reportElement style="ThaiFont" x="250" y="0" width="100" height="20"/>
                <box rightPadding="5">
                    <pen lineWidth="0.5"/>
                </box>
                <textElement textAlignment="Right" verticalAlignment="Middle"/>
                <textFieldExpression class="java.math.BigDecimal">
                    <![CDATA[$F{amount}]]>
                </textFieldExpression>
            </textField>
        </band>
    </detail>

    <!-- Summary Band -->
    <summary>
        <band height="30">
            <staticText>
                <reportElement style="ThaiFont" x="0" y="0" width="250" height="20"/>
                <box rightPadding="10">
                    <pen lineWidth="0.5"/>
                </box>
                <textElement textAlignment="Right" verticalAlignment="Middle">
                    <font isBold="true"/>
                </textElement>
                <text><![CDATA[รวมทั้งสิ้น]]></text>
            </staticText>
            <textField pattern="#,##0.00">
                <reportElement style="ThaiFont" x="250" y="0" width="100" height="20"/>
                <box rightPadding="5">
                    <pen lineWidth="0.5"/>
                </box>
                <textElement textAlignment="Right" verticalAlignment="Middle">
                    <font isBold="true"/>
                </textElement>
                <textFieldExpression class="java.math.BigDecimal">
                    <![CDATA[$V{totalAmount}]]>
                </textFieldExpression>
            </textField>
        </band>
    </summary>

    <!-- Page Footer -->
    <pageFooter>
        <band height="30">
            <textField>
                <reportElement style="ThaiFont" x="0" y="10" width="100" height="18"/>
                <textElement/>
                <textFieldExpression class="java.lang.String">
                    <![CDATA["หน้า " + $V{PAGE_NUMBER}]]>
                </textFieldExpression>
            </textField>
            <textField isBlankWhenNull="true">
                <reportElement style="ThaiFont" x="400" y="10" width="135" height="18"/>
                <textElement textAlignment="Right"/>
                <textFieldExpression class="java.lang.String">
                    <![CDATA["วันที่พิมพ์ " + $P{PRINT_DATE}]]>
                </textFieldExpression>
            </textField>
        </band>
    </pageFooter>

</jasperReport>
```

---

## JRXML Band Structure (Report Layout)

```
┌─────────────────────────────────┐
│         title                   │  ← แสดงครั้งเดียวหน้าแรก (ตราครุฑ, ชื่อรายงาน)
├─────────────────────────────────┤
│         pageHeader              │  ← แสดงทุกหน้า (header ซ้ำ)
├─────────────────────────────────┤
│         columnHeader            │  ← หัวตาราง (ลำดับ, รายการ, จำนวนเงิน)
├─────────────────────────────────┤
│         groupHeader             │  ← หัวกลุ่ม (optional)
├─────────────────────────────────┤
│         detail                  │  ← ข้อมูลแต่ละแถว (วนซ้ำ)
├─────────────────────────────────┤
│         groupFooter             │  ← ท้ายกลุ่ม (subtotal)
├─────────────────────────────────┤
│         columnFooter            │  ← ท้ายคอลัมน์
├─────────────────────────────────┤
│         pageFooter              │  ← ท้ายหน้า (เลขหน้า, วันที่พิมพ์)
├─────────────────────────────────┤
│         lastPageFooter          │  ← ท้ายหน้าสุดท้าย
├─────────────────────────────────┤
│         summary                 │  ← สรุปรายงาน (รวมทั้งสิ้น)
└─────────────────────────────────┘
```

---

## Expression Syntax (iReport 3.0)

### Parameter Expressions
```xml
<!-- ใช้ $P{} สำหรับ parameters -->
<textFieldExpression class="java.lang.String">
    <![CDATA[$P{REPORT_TITLE}]]>
</textFieldExpression>
```

### Field Expressions
```xml
<!-- ใช้ $F{} สำหรับ fields (data) -->
<textFieldExpression class="java.lang.String">
    <![CDATA[$F{col1}]]>
</textFieldExpression>
```

### Variable Expressions
```xml
<!-- ใช้ $V{} สำหรับ variables -->
<textFieldExpression class="java.lang.String">
    <![CDATA["หน้า " + $V{PAGE_NUMBER} + " / " + $V{PAGE_COUNT}]]>
</textFieldExpression>
```

### Conditional Expressions (Ternary)
```xml
<!-- Ternary operator สำหรับ conditional display -->
<textFieldExpression class="java.lang.String">
    <![CDATA[$F{isActive}.equals("Y") ? "ใช้งาน" : "ไม่ใช้งาน"]]>
</textFieldExpression>
```

### Thai Date Expression (พ.ศ.)
```xml
<!-- แปลงปี ค.ศ. เป็น พ.ศ. ใน expression -->
<textFieldExpression class="java.lang.String">
    <![CDATA[$P{PRINT_DATE}]]>
</textFieldExpression>

<!-- หรือถ้า field เป็น Date -->
<textFieldExpression class="java.lang.String">
    <![CDATA[new java.text.SimpleDateFormat("dd/MM/").format($F{createdDate})
        + (Integer.parseInt(new java.text.SimpleDateFormat("yyyy").format($F{createdDate})) + 543)]]>
</textFieldExpression>
```

### Number Formatting
```xml
<!-- pattern attribute สำหรับ format ตัวเลข -->
<textField pattern="#,##0.00">
    <textFieldExpression class="java.math.BigDecimal">
        <![CDATA[$F{amount}]]>
    </textFieldExpression>
</textField>

<!-- จำนวนเต็ม -->
<textField pattern="#,##0">
    <textFieldExpression class="java.lang.Integer">
        <![CDATA[$F{count}]]>
    </textFieldExpression>
</textField>
```

### Null Handling
```xml
<!-- isBlankWhenNull="true" แสดงว่างเมื่อ null -->
<textField isBlankWhenNull="true">
    <textFieldExpression class="java.lang.String">
        <![CDATA[$F{remark}]]>
    </textFieldExpression>
</textField>

<!-- หรือใช้ ternary -->
<textFieldExpression class="java.lang.String">
    <![CDATA[$F{remark} != null ? $F{remark} : "-"]]>
</textFieldExpression>
```

---

## Built-in Variables (iReport 3.0)

| Variable | Type | Description |
|----------|------|-------------|
| `$V{PAGE_NUMBER}` | Integer | เลขหน้าปัจจุบัน |
| `$V{PAGE_COUNT}` | Integer | จำนวนหน้าทั้งหมด (ใช้กับ evaluationTime="Report") |
| `$V{REPORT_COUNT}` | Integer | จำนวน record ทั้งหมด |
| `$V{COLUMN_NUMBER}` | Integer | เลขคอลัมน์ปัจจุบัน |
| `$V{COLUMN_COUNT}` | Integer | จำนวน record ในคอลัมน์ |
| `$V{groupName_COUNT}` | Integer | จำนวน record ในกลุ่ม |

---

## Integration Pattern กับ DF Framework

### 1. Report Action Pattern (จาก BaseAction)

```java
public class MyReportAction extends BaseDlaAction {

    public ActionForward doPrint(ActionMapping mapping, ActionForm form,
            HttpServletRequest request, HttpServletResponse response) {
        try {
            BaseForm baseForm = (BaseForm)form;

            // 1. Prepare ReportData
            ReportData reportData = new ReportData();

            // 2. Set parameters (ReportData ไม่มี addParameter — ใช้ getParameterMap().put)
            reportData.getParameterMap().put("REPORT_TITLE", "รายงานสรุปข้อมูล");
            reportData.getParameterMap().put("ORG_NAME", getCurrentOrg().getName());
            reportData.getParameterMap().put("GARUDA_IMAGE_PATH",
                getServlet().getServletContext().getRealPath("/images/garuda.png"));

            // 3. Set print date in พ.ศ.
            Calendar cal = Calendar.getInstance();
            int yearBE = cal.get(Calendar.YEAR) + 543;
            String[] thaiMonths = {
                "มกราคม", "กุมภาพันธ์", "มีนาคม", "เมษายน",
                "พฤษภาคม", "มิถุนายน", "กรกฎาคม", "สิงหาคม",
                "กันยายน", "ตุลาคม", "พฤศจิกายน", "ธันวาคม"
            };
            String printDate = cal.get(Calendar.DAY_OF_MONTH) + " "
                + thaiMonths[cal.get(Calendar.MONTH)] + " พ.ศ. " + yearBE;
            reportData.getParameterMap().put("PRINT_DATE", printDate);

            // 4. Query data and set records
            //    recordList = List ของ Map (fieldName -> value) หรือ List ของ bean
            //    (framework แปลงเป็น String ให้เองผ่าน getReportRecordList)
            List dataList = getDlaService().listReportData(
                baseForm.getSearchCondition());

            if(dataList == null || dataList.size() == 0) {
                setMessage(mapping, form, request, response, "ไม่พบข้อมูล");
                return list(mapping, form, request, response);
            }

            List recordList = new ArrayList();
            for(int i=0; i<dataList.size(); i++) {
                Object[] row = (Object[])dataList.get(i);
                HashMap rec = new HashMap();
                rec.put("col1", row[0]);
                rec.put("col2", row[1]);
                rec.put("col3", row[2]);
                rec.put("amount", row[3]);
                recordList.add(rec);
            }
            reportData.setRecordList(recordList);

            // 5. Get template file
            File templateFile = new File(
                getServlet().getServletContext().getRealPath(
                    "/WEB-INF/reports/myReport.jrxml"));

            // 6. Write report using framework
            writeReport("JasperReportBuilder", templateFile, reportData,
                "MyReport.pdf", mapping, form, request, response);

        } catch(Exception e) {
            processException(mapping, form, request, response, e);
            return list(mapping, form, request, response);
        }
        return null;
    }
}
```

### 2. JasperReportBuilder (Framework Internal)

```java
public class JasperReportBuilder implements IReportBuilder {
    private JRAbstractExporter exporter = new JRPdfExporter();

    public boolean isRequiredRecords() {
        return false;
    }

    public void writeReport(ReportData data, File templateFile,
            OutputStream out) throws Exception {

        JasperReport jasperReport;

        // Auto-detect: .jrxml (compile) or .jasper (load)
        if(templateFile.getName().endsWith(".jrxml")) {
            jasperReport = JasperCompileManager.compileReport(
                templateFile.getAbsolutePath());
        } else {
            jasperReport = (JasperReport)JRLoader.loadObject(templateFile);
        }

        // Fill report with data
        JRBeanCollectionDataSource dataSource =
            new JRBeanCollectionDataSource(data.getReportRecordList());

        JasperPrint jasperPrint = JasperFillManager.fillReport(
            jasperReport, data.getReportParameterMap(), dataSource);

        // Export
        exporter.setParameter(JRExporterParameter.JASPER_PRINT, jasperPrint);
        exporter.setParameter(JRExporterParameter.OUTPUT_STREAM, out);
        exporter.exportReport();
    }
}
```

### 3. Spring Configuration (applicationContext.xml)

```xml
<!-- JasperReports (pooled — pattern จริงจาก DLA_HR production) -->
<bean id="JasperReportBuilderTarget"
      class="com.depthfirst.framework.report.JasperReportBuilder" singleton="false"/>
<bean id="JasperReportBuilder" class="org.springframework.aop.framework.ProxyFactoryBean">
    <property name="proxyInterfaces">
        <value>com.depthfirst.framework.report.IReportBuilder</value>
    </property>
    <property name="targetSource">
        <bean class="org.springframework.aop.target.CommonsPoolTargetSource">
            <property name="targetBeanName"><value>JasperReportBuilderTarget</value></property>
            <property name="maxSize"><value>10</value></property>
        </bean>
    </property>
</bean>

<!-- JasperReports Excel — เปลี่ยน exporter บน target bean -->
<bean id="JasperExcelReportBuilderTarget"
      class="com.depthfirst.framework.report.JasperReportBuilder" singleton="false">
    <property name="exporter">
        <bean class="net.sf.jasperreports.engine.export.JRXlsExporter"/>
    </property>
</bean>

<!-- Excel Template Builder (pooled) -->
<bean id="ExcelReportBuilderTarget"
      class="com.depthfirst.framework.report.ExcelReportBuilder"
      singleton="false"/>
<bean id="ExcelReportBuilder"
      class="org.springframework.aop.framework.ProxyFactoryBean">
    <property name="proxyInterfaces">
        <value>com.depthfirst.framework.report.IReportBuilder</value>
    </property>
    <property name="targetSource">
        <bean class="org.springframework.aop.target.CommonsPoolTargetSource">
            <property name="targetBeanName">
                <value>ExcelReportBuilderTarget</value>
            </property>
            <property name="maxSize"><value>1</value></property>
        </bean>
    </property>
</bean>
```

### ⚠️ 3.1 ReportDataService — ต้อง wire เองก่อนใช้ querySql

`BaseAction.getReportDataService()` lookup Spring bean ชื่อ `"ReportDataService"` ซึ่ง
**ไม่มีใน applicationContext.xml default** — ถ้าเรียก `querySql()` โดยไม่ wire bean นี้จะพังทันที:

```xml
<!-- pattern จริงจาก DLA_HR production -->
<bean id="ReportDataService" parent="baseServiceWrapper">
    <property name="proxyInterfaces">
        <value>com.depthfirst.framework.report.IReportDataService</value>
    </property>
    <property name="target">
        <bean class="com.depthfirst.framework.report.ReportDataService">
            <property name="reportDataDAO">
                <bean class="com.depthfirst.framework.report.ReportDataDAO" parent="hibernateDaoSupport"/>
            </property>
        </bean>
    </property>
</bean>
```

API (raw SQL อนุญาตเฉพาะงาน report อ่านอย่างเดียว):

```java
ReportData data = getReportDataService().querySql(sql, new Object[]{ id });
ReportData data = getReportDataService().queryCall(procedureName, params);  // stored procedure
// rows = List ของ Map (columnName -> value)
for(int i=0; i<data.getRecordList().size(); i++) {
    Map row = (Map)data.getRecordList().get(i);
}
```

> รายละเอียด ReportData/IReportBuilder ฉบับเต็ม (verified กับ jar):
> `/Users/suraphol/workspace@DF8/df_framework/docs/agent-guide/report-fileupload.md`

### 4. Struts Configuration

```xml
<!-- Action mapping with print forward -->
<action type="com.depthfirst.project.dla.struts.MyReportAction"
        className="com.depthfirst.framework.struts.BaseDomainActionMapping"
        path="/dla/myreport"
        name="RPT001"
        scope="session"
        validate="false"
        parameter="cmd">

    <set-property property="serviceName" value="DlaService" />
    <set-property property="baseDomainClassName"
                  value="com.depthfirst.project.dla.domain.MyReport" />

    <forward name="form" path="/dla/myReportForm.jsp" />
    <forward name="list" path="/dla/myReportList.jsp" />
</action>
```

### 5. JSP Print Button

```jsp
<!-- ปุ่มพิมพ์รายงาน -->
<c:if test="${WEB001.canPrint}">
    <button type="button" class="btn btn-default"
            onclick="submitForm('doPrint');">
        <span class="glyphicon glyphicon-print"></span> พิมพ์รายงาน
    </button>
</c:if>
```

---

## ReportData Usage Patterns

### Pattern 1: Simple List Report

```java
ReportData reportData = new ReportData();

// Parameters (HashMap ธรรมดา)
reportData.getParameterMap().put("REPORT_TITLE", "รายชื่อบุคลากร");

// Records = List ของ bean หรือ Map — key/property ต้องตรงกับ <field> ใน .jrxml
// วิธีง่ายสุด: ส่ง list ของ domain bean ตรงๆ (framework ใช้ BeanUtil.describe แปลงให้)
reportData.setRecordList(staffList);   // Staff มี getName/getPosition/getDepartment
```

### Pattern 2: Grouped Report

```java
ReportData reportData = new ReportData();

// Data ต้อง sort ตาม group field; แปลงแต่ละ row เป็น Map ให้ key ตรงกับ <field>
List dataList = getBaseDomainDAO().find(
    "select o.department, o.name, o.salary from Staff as o order by o.department, o.name",
    new Object[]{});

List recordList = new ArrayList();
for(int i=0; i<dataList.size(); i++) {
    Object[] row = (Object[])dataList.get(i);
    HashMap rec = new HashMap();
    rec.put("department", row[0]);
    rec.put("name", row[1]);
    rec.put("salary", row[2]);
    recordList.add(rec);
}
reportData.setRecordList(recordList);
```

### Pattern 3: Sub-Report

```java
ReportData reportData = new ReportData();

// Pass sub-report template path as parameter
reportData.getParameterMap().put("SUBREPORT_DIR",
    getServlet().getServletContext().getRealPath("/WEB-INF/reports/") + "/");

// หรือ pass compiled sub-report
File subReportFile = new File(
    getServlet().getServletContext().getRealPath("/WEB-INF/reports/subReport.jrxml"));
JasperReport subReport = JasperCompileManager.compileReport(
    subReportFile.getAbsolutePath());
reportData.getParameterMap().put("SUB_REPORT", subReport);
```

---

## Thai Font Configuration

### iReport 3.0 Font Setup

1. **Install TH SarabunPSK font** ในระบบ
2. **Copy .ttf files** ไปที่ classpath หรือ WEB-INF/classes/

### JRXML Font Style
```xml
<!-- Style สำหรับ Thai font - ใส่ไว้บนสุดของ report -->
<style name="ThaiFont" isDefault="true"
       fontName="TH SarabunPSK"
       fontSize="14"
       pdfFontName="THSarabun.ttf"
       pdfEncoding="Identity-H"
       isPdfEmbedded="true"/>

<!-- ใช้ style -->
<textField>
    <reportElement style="ThaiFont" x="0" y="0" width="200" height="20"/>
    <textFieldExpression class="java.lang.String">
        <![CDATA[$F{thaiText}]]>
    </textFieldExpression>
</textField>
```

### Font Properties File (jasperreports_extension.properties)
```properties
# วางไว้ใน classpath (WEB-INF/classes/)
net.sf.jasperreports.extension.registry.factory.fonts=net.sf.jasperreports.engine.fonts.SimpleFontExtensionRegistryFactory
net.sf.jasperreports.extension.simple.font.families.lobstertwo=fonts/fonts.xml
```

### fonts.xml
```xml
<?xml version="1.0" encoding="UTF-8"?>
<fontFamilies>
    <fontFamily name="TH SarabunPSK">
        <normal>fonts/THSarabun.ttf</normal>
        <bold>fonts/THSarabun Bold.ttf</bold>
        <italic>fonts/THSarabun Italic.ttf</italic>
        <boldItalic>fonts/THSarabun BoldItalic.ttf</boldItalic>
        <pdfEncoding>Identity-H</pdfEncoding>
        <pdfEmbedded>true</pdfEmbedded>
    </fontFamily>
</fontFamilies>
```

---

## Thai Government Report Headers

### Standard Government Report Header (ตราครุฑ)

```xml
<title>
    <band height="130">
        <!-- ตราครุฑ (center) -->
        <image hAlign="Center">
            <reportElement x="245" y="0" width="45" height="55"/>
            <imageExpression class="java.lang.String">
                <![CDATA[$P{GARUDA_IMAGE_PATH}]]>
            </imageExpression>
        </image>

        <!-- ชื่อหน่วยงาน -->
        <textField isBlankWhenNull="true">
            <reportElement style="ThaiFont" x="0" y="60" width="535" height="22"/>
            <textElement textAlignment="Center">
                <font size="16" isBold="true"/>
            </textElement>
            <textFieldExpression class="java.lang.String">
                <![CDATA[$P{ORG_NAME}]]>
            </textFieldExpression>
        </textField>

        <!-- ชื่อรายงาน -->
        <textField isBlankWhenNull="true">
            <reportElement style="ThaiFont" x="0" y="82" width="535" height="22"/>
            <textElement textAlignment="Center">
                <font size="16" isBold="true"/>
            </textElement>
            <textFieldExpression class="java.lang.String">
                <![CDATA[$P{REPORT_TITLE}]]>
            </textFieldExpression>
        </textField>

        <!-- วันที่พิมพ์ (พ.ศ.) -->
        <textField isBlankWhenNull="true">
            <reportElement style="ThaiFont" x="350" y="108" width="185" height="18"/>
            <textElement textAlignment="Right"/>
            <textFieldExpression class="java.lang.String">
                <![CDATA["วันที่พิมพ์ " + $P{PRINT_DATE}]]>
            </textFieldExpression>
        </textField>
    </band>
</title>
```

### Standard Signature Footer (ลงชื่อ)

```xml
<summary>
    <band height="120">
        <!-- รวมทั้งสิ้น -->
        <!-- ... total fields ... -->

        <!-- ลงชื่อ -->
        <staticText>
            <reportElement style="ThaiFont" x="300" y="40" width="235" height="20"/>
            <textElement textAlignment="Center"/>
            <text><![CDATA[ลงชื่อ .......................................]]></text>
        </staticText>
        <staticText>
            <reportElement style="ThaiFont" x="300" y="60" width="235" height="20"/>
            <textElement textAlignment="Center"/>
            <text><![CDATA[( ....................................... )]]></text>
        </staticText>
        <staticText>
            <reportElement style="ThaiFont" x="300" y="80" width="235" height="20"/>
            <textElement textAlignment="Center"/>
            <text><![CDATA[ตำแหน่ง .......................................]]></text>
        </staticText>
        <staticText>
            <reportElement style="ThaiFont" x="300" y="100" width="235" height="20"/>
            <textElement textAlignment="Center"/>
            <text><![CDATA[วันที่ ......./......./...........]]></text>
        </staticText>
    </band>
</summary>
```

---

## Export Formats

### PDF Export (Default)
```java
// ใช้ JasperReportBuilder default (JRPdfExporter)
writeReport("JasperReportBuilder", templateFile, reportData,
    "Report.pdf", mapping, form, request, response);
```

### Excel Export
```java
// ใช้ JasperExcelReportBuilder (ถ้า configure ไว้)
writeReport("JasperExcelReportBuilder", templateFile, reportData,
    "Report.xls", mapping, form, request, response);
```

### Excel from Search Results (built-in)
```java
// exportExcel() ใน BaseDomainAction - ใช้ DataTable
// ไม่ต้องเขียน .jrxml
public ActionForward exportExcel(ActionMapping mapping, ActionForm form,
        HttpServletRequest request, HttpServletResponse response) {
    // Framework จัดการให้อัตโนมัติ (max 10,000 rows)
    return super.exportExcel(mapping, form, request, response);
}
```

---

## Grouping Report Pattern

### JRXML Group Definition
```xml
<group name="departmentGroup">
    <groupExpression><![CDATA[$F{department}]]></groupExpression>

    <groupHeader>
        <band height="25">
            <textField>
                <reportElement style="ThaiFont" x="0" y="0" width="535" height="25"
                               mode="Opaque" backcolor="#E0E0E0"/>
                <textElement verticalAlignment="Middle">
                    <font isBold="true"/>
                </textElement>
                <textFieldExpression class="java.lang.String">
                    <![CDATA["หน่วยงาน: " + $F{department}]]>
                </textFieldExpression>
            </textField>
        </band>
    </groupHeader>

    <groupFooter>
        <band height="25">
            <staticText>
                <reportElement style="ThaiFont" x="0" y="0" width="250" height="25"/>
                <textElement textAlignment="Right" verticalAlignment="Middle">
                    <font isBold="true"/>
                </textElement>
                <text><![CDATA[รวม]]></text>
            </staticText>
            <textField pattern="#,##0.00">
                <reportElement style="ThaiFont" x="250" y="0" width="100" height="25"/>
                <textElement textAlignment="Right" verticalAlignment="Middle">
                    <font isBold="true"/>
                </textElement>
                <textFieldExpression class="java.math.BigDecimal">
                    <![CDATA[$V{departmentTotal}]]>
                </textFieldExpression>
            </textField>
        </band>
    </groupFooter>
</group>

<!-- Variable สำหรับ group total -->
<variable name="departmentTotal" class="java.math.BigDecimal"
          resetType="Group" resetGroup="departmentGroup"
          calculation="Sum">
    <variableExpression><![CDATA[$F{amount}]]></variableExpression>
</variable>
```

---

## Sub-Report Pattern

### Main Report (parent)
```xml
<parameter name="SUBREPORT_DIR" class="java.lang.String"/>

<detail>
    <band height="50">
        <!-- Sub-report -->
        <subreport>
            <reportElement x="0" y="0" width="535" height="50"/>
            <subreportParameter name="PARENT_ID">
                <subreportParameterExpression>
                    <![CDATA[$F{id}]]>
                </subreportParameterExpression>
            </subreportParameter>
            <dataSourceExpression>
                <![CDATA[new net.sf.jasperreports.engine.data.JRBeanCollectionDataSource(
                    $F{detailList})]]>
            </dataSourceExpression>
            <subreportExpression class="java.lang.String">
                <![CDATA[$P{SUBREPORT_DIR} + "subReport.jasper"]]>
            </subreportExpression>
        </subreport>
    </band>
</detail>
```

---

## Page Size Reference

| Size | Width | Height | Usage |
|------|-------|--------|-------|
| A4 Portrait | 595 | 842 | รายงานทั่วไป |
| A4 Landscape | 842 | 595 | รายงานที่มีหลายคอลัมน์ |
| Letter Portrait | 612 | 792 | ไม่ค่อยใช้ในไทย |
| A3 Portrait | 842 | 1190 | รายงานขนาดใหญ่ |

### Standard Margins
```xml
<!-- A4 Portrait - margins 30px ทุกด้าน -->
<jasperReport pageWidth="595" pageHeight="842"
              columnWidth="535"
              leftMargin="30" rightMargin="30"
              topMargin="20" bottomMargin="20">
```

---

## File Location Convention

```
WebContent/
└── WEB-INF/
    └── reports/
        ├── {module}/
        │   ├── {reportName}.jrxml       ← Source template (design ใน iReport)
        │   ├── {reportName}.jasper      ← Compiled template (optional)
        │   └── {subReportName}.jrxml    ← Sub-report templates
        └── images/
            └── garuda.png               ← ตราครุฑ
```

---

## DO and DON'T

### ✅ DO

1. **Use TH SarabunPSK font with Identity-H encoding**
```xml
<style name="ThaiFont" fontName="TH SarabunPSK"
       pdfFontName="THSarabun.ttf"
       pdfEncoding="Identity-H" isPdfEmbedded="true"/>
```

2. **Use isBlankWhenNull="true" for nullable fields**
```xml
<textField isBlankWhenNull="true">
```

3. **Use CDATA for expressions**
```xml
<textFieldExpression class="java.lang.String">
    <![CDATA[$F{fieldName}]]>
</textFieldExpression>
```

4. **Use processCommit/processRollback ถ้ามี save ก่อนพิมพ์**
```java
try {
    getDlaService().saveBaseDomain(domain);
    processCommit();
    // then generate report
} catch(Exception e) {
    processRollback();
}
```

5. **Check empty data before generating**
```java
if(dataList == null || dataList.size() == 0) {
    setMessage(mapping, form, request, response, "ไม่พบข้อมูล");
    return list(mapping, form, request, response);
}
```

6. **Use พ.ศ. for all date parameters**
```java
int yearBE = cal.get(Calendar.YEAR) + 543;
```

7. **Include Garuda emblem in government reports**
```java
reportData.getParameterMap().put("GARUDA_IMAGE_PATH",
    getServlet().getServletContext().getRealPath("/images/garuda.png"));
```

8. **Use writeReport() from BaseAction**
```java
writeReport("JasperReportBuilder", templateFile, reportData,
    "Report.pdf", mapping, form, request, response);
```

### ❌ DON'T

1. **Don't use JasperReports 5.x/6.x syntax**
```xml
<!-- DON'T - JasperReports 5+ syntax -->
<style name="ThaiFont" fontName="TH SarabunPSK">
    <paragraph lineSpacing="Single"/>
</style>

<!-- DO - JasperReports 3.0 syntax -->
<style name="ThaiFont" fontName="TH SarabunPSK"
       pdfFontName="THSarabun.ttf" pdfEncoding="Identity-H"/>
```

2. **Don't use Groovy expressions**
```xml
<!-- DON'T -->
<textFieldExpression class="java.lang.String">
    <![CDATA[$F{name}?.toUpperCase()]]>
</textFieldExpression>

<!-- DO - Java expression -->
<textFieldExpression class="java.lang.String">
    <![CDATA[$F{name} != null ? $F{name}.toUpperCase() : ""]]>
</textFieldExpression>
```

3. **Don't use generic/Arial fonts for Thai text**
```xml
<!-- DON'T -->
<style name="Default" fontName="Arial"/>
<style name="Default" fontName="SansSerif"/>

<!-- DO -->
<style name="ThaiFont" fontName="TH SarabunPSK"
       pdfFontName="THSarabun.ttf" pdfEncoding="Identity-H"/>
```

4. **Don't display dates in ค.ศ. (Christian Era)**
```java
// DON'T
reportData.getParameterMap().put("PRINT_DATE",
    new SimpleDateFormat("dd/MM/yyyy").format(new Date())); // 02/06/2026

// DO
int yearBE = cal.get(Calendar.YEAR) + 543;
reportData.getParameterMap().put("PRINT_DATE",
    cal.get(Calendar.DAY_OF_MONTH) + "/" + (cal.get(Calendar.MONTH)+1) + "/" + yearBE); // 02/06/2569
```

5. **Don't use Stream API in report data preparation**
```java
// DON'T
List records = dataList.stream()
    .map(item -> new Object[]{item.getName()})
    .collect(Collectors.toList());

// DO
List recordList = new ArrayList();
for(int i=0; i<dataList.size(); i++) {
    Object[] row = (Object[])dataList.get(i);
    HashMap rec = new HashMap();
    rec.put("name", row[0]);
    recordList.add(rec);
}
reportData.setRecordList(recordList);
```

6. **Don't forget to check empty data before writing the report**
```java
// DON'T - Missing empty data check
writeReport("JasperReportBuilder", templateFile, reportData, ...);

// DO
if(dataList == null || dataList.size() == 0) {
    setMessage(mapping, form, request, response, "ไม่พบข้อมูล");
    return list(mapping, form, request, response);
}
```

7. **Don't hardcode file paths**
```java
// DON'T
File template = new File("/opt/tomcat/webapps/reports/myReport.jrxml");

// DO
File template = new File(
    getServlet().getServletContext().getRealPath("/WEB-INF/reports/myReport.jrxml"));
```

---

## Quick Reference

### Common Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `REPORT_TITLE` | String | ชื่อรายงาน |
| `ORG_NAME` | String | ชื่อหน่วยงาน |
| `PRINT_DATE` | String | วันที่พิมพ์ (พ.ศ.) |
| `GARUDA_IMAGE_PATH` | String | Path ไปยังรูปตราครุฑ |
| `SUBREPORT_DIR` | String | Directory ของ sub-report |
| `USER_NAME` | String | ชื่อผู้พิมพ์ |

### Common Field Types

| Java Type | Usage | Pattern |
|-----------|-------|---------|
| `java.lang.String` | ข้อความ | - |
| `java.math.BigDecimal` | จำนวนเงิน | `#,##0.00` |
| `java.lang.Integer` | จำนวนนับ | `#,##0` |
| `java.lang.Long` | ID | - |
| `java.util.Date` | วันที่ | `dd/MM/yyyy` |

### Variable Calculations

| Calculation | Description |
|-------------|-------------|
| `Sum` | ผลรวม |
| `Count` | จำนวนนับ |
| `Average` | ค่าเฉลี่ย |
| `Lowest` | ค่าต่ำสุด |
| `Highest` | ค่าสูงสุด |
| `Nothing` | ไม่คำนวณ (เก็บค่า) |

### Reset Types (for Variables)

| Reset Type | Description |
|------------|-------------|
| `Report` | Reset ตอนเริ่ม report |
| `Page` | Reset ทุกหน้า |
| `Column` | Reset ทุกคอลัมน์ |
| `Group` | Reset ทุกกลุ่ม (ต้องระบุ resetGroup) |
| `None` | ไม่ reset |

---

## Summary

- ✅ ใช้ iReport 3.0 / JasperReports 3.0 เท่านั้น (ไม่ใช่ 5.x/6.x)
- ✅ ใช้ TH SarabunPSK font กับ Identity-H encoding
- ✅ ใช้ พ.ศ. สำหรับวันที่ทุกจุด
- ✅ ใส่ตราครุฑในรายงานทางราชการ
- ✅ ใช้ ReportData + JasperReportBuilder ผ่าน writeReport()
- ✅ ตรวจสอบข้อมูลว่างก่อน writeReport (setMessage + กลับหน้า list)
- ✅ ใช้ Java expressions (ไม่ใช่ Groovy)
- ✅ เก็บ .jrxml ไว้ที่ /WEB-INF/reports/{module}/
- ✅ ใช้ traditional loops (ไม่ใช่ Stream API)
