---
name: df-util-fileupload
description: >
  DF Framework utility classes (com.depthfirst.framework.util) and file upload
  (com.depthfirst.framework.fileupload). Use when formatting dates/numbers/Thai text,
  building dropdowns, date-range queries, lazy-loading, or handling file upload/download.
user-invocable: false
---

# DF Framework - Utilities & File Upload Skill

> **Canonical references (verified against jar sources):**
> - `/Users/suraphol/workspace@DF8/df_framework/docs/agent-guide/util-classes.md`
> - `/Users/suraphol/workspace@DF8/df_framework/docs/agent-guide/report-fileupload.md`

## Rule: Search `framework.util` Before Writing Any Helper

~85 utility classes exist in `df_framework.jar`. Never write helpers for dates, numbers,
strings, beans, files, Excel/CSV, HTTP, or JSON without checking first:

```bash
unzip -l WebContent/WEB-INF/lib/df_framework.jar | grep 'framework/util' | grep -i <keyword>
```

## Most-Used Utilities (quick map)

| Need | Use |
|---|---|
| `getXxxStr()` display helpers on domain | `FormatUtil.formatDate/formatNumber` + matching `parseXxx` (project-wide formats — never raw `SimpleDateFormat`) |
| Date-range HQL bounds | `DateUtil.toStartDate(...)` (00:00:00) / `DateUtil.toEndDate(...)` (23:59:59) |
| Dropdown lists for `<nested:optionsCollection>` | `LabelValueBeanUtil.toLabelValueBeanList(list, "label", "value")`, `getYearLabelValueBeans(...)` (Thai Buddhist years) |
| Thai baht text for documents | `NumberUtil.thaiBaht(amount)`; null-safe math: `NumberUtil.add/subtract/sum` |
| Thai text wrap/truncate (no spaces) | `ThaiStringUtil.wordwrap / getTextsInLength` |
| Force-load lazy collections before session closes (export/DWR/threads) | `HibernateLazyUtil.initializeAll(domain)` / `initialize(domain, fields[])` |
| `IN (...)` clause building | `QueryUtil.toPreparedWhereSetQuery(vals)` |
| Bean copy/clone, nested property access | `BeanUtil.copyProperties / cloneBean / getProperty` |
| Sort without streams | `Collections.sort(list, new BeanComparator("name"))` |
| Read/write Excel & CSV | `ExcelUtil.readSheet / writeExcelTable`, `CsvUtil`, `XlsRowDataReader`/`CsvRowDataReader` (`IRowDataReader`) |
| Outbound HTTP | `HttpUtil.processHttp(url, encoding, isPost, paramMap)` |
| Expiring tokens (email links, tickets) | `TokenUtil.toToken(value, minutes)` / `toValue(token, minutes)` |
| Zip / images / multi-page TIFF | `ZipUtil`, `ImageUtil` |

## File Upload Flow (UploadFileService)

`getUploadFileService()` on any Action returns the wired `UploadFileService` bean.
`save*` methods return a **fileId** `dirName/yyyyMMdd/<GUID>_<fileName>` (relative to the
bean's `rootDir`) — store it on the domain's persistent `filePath` property.

**Transaction-aware:** `UploadFileService implements ICommitService, IRollbackService` —
saved files are staged until the Action's `processCommit()`, and removed on
`processRollback()`. Save files and domain data in the same try block; never commit
before the DB save succeeds.

```java
// domain: private transient FormFile formFile;  +  private String filePath;
Product p = (Product)form.getFormData();
if(p.getFormFile()!=null && SearchCondition.hasValue(p.getFormFile().getFileName())) {
    if(SearchCondition.hasValue(p.getFilePath()))
        getUploadFileService().deleteFileId(p.getFilePath());   // replace old file
    p.setFilePath( getUploadFileService().saveFormFile("product", p.getFormFile()) );
}
```

JSP: `<nested:form enctype="multipart/form-data">` + `<nested:file property="formData.formFile"/>`.
Download: `DownloadFileServlet` at `/download/*`:

```jsp
<a href="<%= ctxPath %>/download/<nested:write property="formData.filePath"/>">ดาวน์โหลด</a>
```

Extras: `ResizeUploadFileAction` (image resize hook via `actionList`),
`DirectUploadFileService` (AJAX upload), `ITempFileHolder` (multi-request uploads),
`FileInfo` (`getFileName/getFileSizeStr/getFileIdUrl`).
