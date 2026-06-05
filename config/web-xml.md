---
name: df-web-xml
description: >
  web.xml deployment descriptor patterns for DF Framework (Servlet 2.3, Tomcat 5.5).
  Use when configuring filters (encoding, Hibernate, security), servlets (Struts, DWR),
  session timeout, error pages, and tag libraries.
user-invocable: false
---

# DF Framework - web.xml Configuration Skill

## Overview

**web.xml** เป็นไฟล์ Deployment Descriptor สำหรับ Java Web Application บน Servlet Container (Tomcat 5.5)

**Location:** `/WebContent/WEB-INF/web.xml`

**Servlet Specification:** Servlet 2.3 (Tomcat 5.5)

---

## Environment Constraints

### ⚠️ ข้อจำกัดจาก Tomcat 5.5 / Servlet 2.3

```xml
<!DOCTYPE web-app PUBLIC
    "-//Sun Microsystems, Inc.//DTD Web Application 2.3//EN"
    "http://java.sun.com/dtd/web-app_2_3.dtd">
```

**ข้อจำกัด:**
- ❌ **ไม่มี Annotation Support** (`@WebServlet`, `@WebFilter`)
- ❌ **ไม่มี Async Servlet**
- ❌ **ไม่มี WebSocket Support**
- ✅ **ต้อง configure ทุกอย่างใน XML**

---

## Element Order (Required by Spec)

```
1. display-name
2. context-param
3. filter
4. filter-mapping
5. listener
6. servlet
7. servlet-mapping
8. session-config
9. welcome-file-list
10. error-page
11. taglib
```

**⚠️ สำคัญ:** ต้องเรียงตามลำดับนี้ ไม่งั้น Tomcat จะ error

---

## Context Parameters

### Pattern จากโค้ดจริง

```xml
<!-- System property key สำหรับ web app root -->
<context-param>
    <param-name>webAppRootKey</param-name>
    <param-value>webapp.root</param-value>
</context-param>

<!-- Spring context configuration location -->
<context-param>
    <param-name>contextConfigLocation</param-name>
    <param-value>/WEB-INF/applicationContext.xml</param-value>
</context-param>
```

### ✅ DO

```xml
<!-- ใช้ webAppRootKey สำหรับ log4j -->
<context-param>
    <param-name>webAppRootKey</param-name>
    <param-value>webapp.root</param-value>
</context-param>
```

**ใช้ใน log4j.properties:**
```properties
log4j.appender.file.File=${webapp.root}/WEB-INF/logs/app.log
```

### ❌ DON'T

```xml
<!-- DON'T - ไม่ระบุ contextConfigLocation -->
<listener>
    <listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
</listener>
<!-- จะ error เพราะ ContextLoaderListener ต้องการ contextConfigLocation -->
```

---

## Filters

### Filter Execution Order (จากโค้ดจริง)

```
Request
  ↓
1. SetCharacterEncoding (UTF-8)
  ↓
2. hibernateFilter (Open Session In View)
  ↓
3. threadLocalFilter (ThreadLocal management)
  ↓
4. checkUserSessionFilter (Security)
  ↓
5. monitoring (JavaMelody)
  ↓
Servlet
```

---

### 1. SetCharacterEncoding Filter (MUST BE FIRST)

```xml
<filter>
    <filter-name>SetCharacterEncoding</filter-name>
    <filter-class>org.springframework.web.filter.CharacterEncodingFilter</filter-class>
    <init-param>
        <param-name>encoding</param-name>
        <param-value>UTF-8</param-value>
    </init-param>
</filter>

<filter-mapping>
    <filter-name>SetCharacterEncoding</filter-name>
    <url-pattern>/*</url-pattern>
</filter-mapping>
```

**วัตถุประสงค์:**
- บังคับให้ทุก request/response ใช้ UTF-8 encoding
- **ต้องเป็น filter แรกสุดเสมอ**
- ป้องกันตัวอักษรไทยเป็น `????`

### ✅ DO

```xml
<!-- ต้องเป็น filter แรก -->
<filter>
    <filter-name>SetCharacterEncoding</filter-name>
    <filter-class>org.springframework.web.filter.CharacterEncodingFilter</filter-class>
    <init-param>
        <param-name>encoding</param-name>
        <param-value>UTF-8</param-value>
    </init-param>
</filter>
```

### ❌ DON'T

```xml
<!-- DON'T - วาง SetCharacterEncoding ไม่ใช่ตัวแรก -->
<filter>
    <filter-name>hibernateFilter</filter-name>
    ...
</filter>
<filter>
    <filter-name>SetCharacterEncoding</filter-name>
    ...
</filter>
<!-- ตัวอักษรไทยจะเป็น ???? -->
```

---

### 2. hibernateFilter (Open Session In View)

```xml
<filter>
    <filter-name>hibernateFilter</filter-name>
    <filter-class>org.springframework.orm.hibernate3.support.OpenSessionInViewFilter</filter-class>
    <init-param>
        <param-name>sessionFactoryBeanName</param-name>
        <param-value>hibernateSessionFactory</param-value>
    </init-param>
</filter>

<!-- Map to specific servlets only (NOT all URLs) -->
<filter-mapping>
    <filter-name>hibernateFilter</filter-name>
    <servlet-name>action</servlet-name>
</filter-mapping>
<filter-mapping>
    <filter-name>hibernateFilter</filter-name>
    <servlet-name>dwr-invoker</servlet-name>
</filter-mapping>
<filter-mapping>
    <filter-name>hibernateFilter</filter-name>
    <servlet-name>glue-soap</servlet-name>
</filter-mapping>

<!-- Map to specific test JSPs if needed -->
<filter-mapping>
    <filter-name>hibernateFilter</filter-name>
    <url-pattern>/test/hql.jsp</url-pattern>
</filter-mapping>
```

**วัตถุประสงค์:**
- เปิด Hibernate Session ตลอดการ process request
- แก้ปัญหา `LazyInitializationException`
- ทำให้ access lazy collections ใน JSP ได้

### ✅ DO

```xml
<!-- Map เฉพาะ servlets ที่จำเป็น -->
<filter-mapping>
    <filter-name>hibernateFilter</filter-name>
    <servlet-name>action</servlet-name>
</filter-mapping>
```

### ❌ DON'T

```xml
<!-- DON'T - Map ทุก URL (performance issue) -->
<filter-mapping>
    <filter-name>hibernateFilter</filter-name>
    <url-pattern>/*</url-pattern>
</filter-mapping>
<!-- Static resources ไม่ต้องการ Hibernate Session -->
```

---

### 3. threadLocalFilter

```xml
<filter>
    <filter-name>threadLocalFilter</filter-name>
    <filter-class>com.depthfirst.framework.web.ThreadLocalServletFilter</filter-class>
    <init-param>
        <param-name>before-action-class-0</param-name>
        <param-value>com.depthfirst.framework.ums.web.UserSessionFilterAction</param-value>
    </init-param>
</filter>

<filter-mapping>
    <filter-name>threadLocalFilter</filter-name>
    <servlet-name>action</servlet-name>
</filter-mapping>
<filter-mapping>
    <filter-name>threadLocalFilter</filter-name>
    <servlet-name>dwr-invoker</servlet-name>
</filter-mapping>
```

**วัตถุประสงค์:**
- จัดการ ThreadLocal variables
- Execute before-actions (เช่น `UserSessionFilterAction`)
- ทำให้ user session accessible จาก anywhere

**การเพิ่ม Before Actions:**
```xml
<init-param>
    <param-name>before-action-class-0</param-name>
    <param-value>com.depthfirst.framework.ums.web.UserSessionFilterAction</param-value>
</init-param>
<init-param>
    <param-name>before-action-class-1</param-name>
    <param-value>com.myproject.CustomFilterAction</param-value>
</init-param>
```

---

### 4. checkUserSessionFilter (Security)

```xml
<filter>
    <filter-name>checkUserSessionFilter</filter-name>
    <filter-class>com.depthfirst.framework.ums.web.CheckUserSessionFilter</filter-class>
    <init-param>
        <param-name>exclude-prefix-0</param-name>
        <param-value>/login.do</param-value>
    </init-param>
</filter>

<filter-mapping>
    <filter-name>checkUserSessionFilter</filter-name>
    <servlet-name>downloadFile</servlet-name>
</filter-mapping>
<filter-mapping>
    <filter-name>checkUserSessionFilter</filter-name>
    <servlet-name>action</servlet-name>
</filter-mapping>
<filter-mapping>
    <filter-name>checkUserSessionFilter</filter-name>
    <url-pattern>/monitoring</url-pattern>
</filter-mapping>
```

**วัตถุประสงค์:**
- ตรวจสอบว่า user login แล้วหรือยัง
- Redirect ไปหน้า login ถ้ายังไม่ได้ login
- ตรวจสอบ user rights

### ✅ DO

```xml
<!-- ต้อง exclude login page -->
<init-param>
    <param-name>exclude-prefix-0</param-name>
    <param-value>/login.do</param-value>
</init-param>

<!-- Exclude public APIs -->
<init-param>
    <param-name>exclude-prefix-1</param-name>
    <param-value>/public/</param-value>
</init-param>
```

### ❌ DON'T

```xml
<!-- DON'T - ไม่ exclude /login.do -->
<filter>
    <filter-name>checkUserSessionFilter</filter-name>
    <filter-class>com.depthfirst.framework.ums.web.CheckUserSessionFilter</filter-class>
    <!-- Missing exclude-prefix -->
</filter>
<!-- จะเกิด redirect loop -->
```

---

### 5. monitoring Filter (JavaMelody)

```xml
<filter>
    <filter-name>monitoring</filter-name>
    <filter-class>net.bull.javamelody.MonitoringFilter</filter-class>
</filter>

<filter-mapping>
    <filter-name>monitoring</filter-name>
    <url-pattern>/*</url-pattern>
</filter-mapping>
```

**Access URL:**
```
http://localhost:8080/yourapp/monitoring
```

**⚠️ Security:**
- ควร protect ด้วย `checkUserSessionFilter`

---

## Listeners

### จากโค้ดจริง

```xml
<!-- Spring ApplicationContext Loader (REQUIRED) -->
<listener>
    <listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
</listener>

<!-- JavaMelody Session Listener -->
<listener>
    <listener-class>net.bull.javamelody.SessionListener</listener-class>
</listener>

<!-- Web Service Loader -->
<listener>
    <listener-class>com.depthfirst.framework.webservice.ApplicationContextWebServiceLoaderListener</listener-class>
</listener>
```

**ลำดับการทำงาน:**
```
1. ContextLoaderListener → โหลด Spring context
2. SessionListener → Monitor sessions
3. WebServiceLoaderListener → Register web services
```

### ✅ DO

```xml
<!-- ContextLoaderListener ต้องมาก่อน -->
<listener>
    <listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
</listener>
```

---

## Servlets

### 1. ActionServlet (Struts)

```xml
<servlet>
    <servlet-name>action</servlet-name>
    <servlet-class>org.apache.struts.action.ActionServlet</servlet-class>
    <init-param>
        <param-name>config</param-name>
        <param-value>
            /WEB-INF/login-struts-config.xml,
            /WEB-INF/ums-struts-config.xml
        </param-value>
    </init-param>
    <init-param>
        <param-name>debug</param-name>
        <param-value>2</param-value>
    </init-param>
    <init-param>
        <param-name>detail</param-name>
        <param-value>2</param-value>
    </init-param>
    <init-param>
        <param-name>validate</param-name>
        <param-value>true</param-value>
    </init-param>
    <load-on-startup>1</load-on-startup>
</servlet>

<servlet-mapping>
    <servlet-name>action</servlet-name>
    <url-pattern>*.do</url-pattern>
</servlet-mapping>
```

**Parameters:**

| Parameter | ค่าแนะนำ | วัตถุประสงค์ |
|-----------|---------|--------------|
| `config` | `/WEB-INF/*-struts-config.xml` | Struts config files (คั่นด้วย comma) |
| `debug` | `2` (dev), `0` (prod) | Debug level |
| `detail` | `2` (dev), `0` (prod) | Detail level |
| `validate` | `true` | Validate XML config |
| `load-on-startup` | `1` | Priority (เลขน้อย load ก่อน) |

### ✅ DO

```xml
<!-- แยก config ตาม module -->
<param-value>
    /WEB-INF/login-struts-config.xml,
    /WEB-INF/ums-struts-config.xml,
    /WEB-INF/dla-struts-config.xml
</param-value>
```

### ❌ DON'T

```xml
<!-- DON'T - debug=2 ใน production -->
<init-param>
    <param-name>debug</param-name>
    <param-value>2</param-value>
</init-param>
<!-- แสดง detailed error messages ออกสู่ user -->
```

---

### 2. DWR Servlet (AJAX)

```xml
<servlet>
    <servlet-name>dwr-invoker</servlet-name>
    <servlet-class>uk.ltd.getahead.dwr.DWRServlet</servlet-class>
    <init-param>
        <param-name>debug</param-name>
        <param-value>true</param-value>
    </init-param>
    <load-on-startup>2</load-on-startup>
</servlet>

<servlet-mapping>
    <servlet-name>dwr-invoker</servlet-name>
    <url-pattern>/dwr/*</url-pattern>
</servlet-mapping>
```

**Debug Page:**
```
http://localhost:8080/yourapp/dwr/
```

### ✅ DO (Production)

```xml
<!-- ปิด debug ใน production -->
<init-param>
    <param-name>debug</param-name>
    <param-value>false</param-value>
</init-param>
```

---

### 3. DownloadFile Servlet

```xml
<servlet>
    <servlet-name>downloadFile</servlet-name>
    <servlet-class>com.depthfirst.project.web.DownloadFileServlet</servlet-class>
    <init-param>
        <param-name>uploadFileServiceName</param-name>
        <param-value>UploadFileService</param-value>
    </init-param>
    <load-on-startup>2</load-on-startup>
</servlet>

<servlet-mapping>
    <servlet-name>downloadFile</servlet-name>
    <url-pattern>/download/*</url-pattern>
</servlet-mapping>
```

**Usage:**
```jsp
<a href="<c:url value='/download/${webBoard.fileId}'/>">
    ดาวน์โหลดไฟล์
</a>
```

---

### 4. GLUE SOAP Servlet

```xml
<servlet>
    <servlet-name>glue-soap</servlet-name>
    <servlet-class>electric.server.http.ServletServer</servlet-class>
    <init-param>
        <param-name>httpRegistryRoot</param-name>
        <param-value>/</param-value>
    </init-param>
    <load-on-startup>1</load-on-startup>
</servlet>

<servlet-mapping>
    <servlet-name>glue-soap</servlet-name>
    <url-pattern>/services/*</url-pattern>
</servlet-mapping>
```

**WSDL URL:**
```
http://localhost:8080/yourapp/services/UserService?wsdl
```

---

### 5. ProjectPatchServlet

```xml
<servlet>
    <servlet-name>ProjectPatchServlet</servlet-name>
    <servlet-class>com.depthfirst.framework.web.ProjectPatchServlet</servlet-class>
    <load-on-startup>1</load-on-startup>
</servlet>

<servlet-mapping>
    <servlet-name>ProjectPatchServlet</servlet-name>
    <url-pattern>/patch_config.xml</url-pattern>
</servlet-mapping>
```

**วัตถุประสงค์:** Version management

---

## Session Configuration

```xml
<session-config>
    <session-timeout>30</session-timeout>
</session-config>
```

**หน่วย:** นาที

**แนะนำ:**
- Back-office system: 30-60 minutes
- High security system: 15 minutes
- Development: 60+ minutes

### ✅ DO

```xml
<!-- ระบุค่าที่เหมาะสม -->
<session-timeout>30</session-timeout>
```

### ❌ DON'T

```xml
<!-- DON'T - ไม่ expire -->
<session-timeout>-1</session-timeout>
<!-- Memory leak, security risk -->
```

---

## Welcome File List

```xml
<welcome-file-list>
    <welcome-file>test/right.jsp</welcome-file>
    <welcome-file>index.jsp</welcome-file>
</welcome-file-list>
```

**ลำดับการค้นหา:**
```
http://localhost:8080/yourapp/
  ↓
1. test/right.jsp
2. index.jsp
3. 404 / directory listing
```

### ✅ DO

```xml
<!-- Redirect to login -->
<welcome-file-list>
    <welcome-file>index.jsp</welcome-file>
</welcome-file-list>
```

```jsp
<!-- index.jsp -->
<%
response.sendRedirect(request.getContextPath() + "/login.do");
%>
```

---

## Error Pages

### จากโค้ดจริง

```xml
<!-- HTTP Error Codes -->
<error-page>
    <error-code>400</error-code>
    <location>/errors/e400.jsp</location>
</error-page>
<error-page>
    <error-code>401</error-code>
    <location>/errors/e401.jsp</location>
</error-page>
<error-page>
    <error-code>403</error-code>
    <location>/errors/e403.jsp</location>
</error-page>
<error-page>
    <error-code>404</error-code>
    <location>/errors/e404.jsp</location>
</error-page>
<error-page>
    <error-code>406</error-code>
    <location>/errors/e406.jsp</location>
</error-page>
<error-page>
    <error-code>503</error-code>
    <location>/errors/e503.jsp</location>
</error-page>

<!-- Catch-all Exception -->
<error-page>
    <exception-type>java.lang.Throwable</exception-type>
    <location>/errors/error.jsp</location>
</error-page>
```

### ✅ DO

```jsp
<!-- /errors/e404.jsp -->
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>ไม่พบหน้าที่ต้องการ</title>
</head>
<body>
    <h1>404 - ไม่พบหน้าที่ต้องการ</h1>
    <p>ขออภัย ไม่พบหน้าที่คุณต้องการ</p>
    <p><a href="<%= request.getContextPath() %>/">กลับหน้าแรก</a></p>
</body>
</html>
```

### ❌ DON'T

```jsp
<!-- DON'T - แสดง stack trace ใน production -->
<%@ page isErrorPage="true" %>
<pre><% exception.printStackTrace(new java.io.PrintWriter(out)); %></pre>
```

---

## Tag Libraries

```xml
<taglib>
    <taglib-uri>/WEB-INF/tld/struts-bean.tld</taglib-uri>
    <taglib-location>/WEB-INF/tld/struts-bean.tld</taglib-location>
</taglib>
<taglib>
    <taglib-uri>/WEB-INF/tld/struts-html.tld</taglib-uri>
    <taglib-location>/WEB-INF/tld/struts-html.tld</taglib-location>
</taglib>
<taglib>
    <taglib-uri>/WEB-INF/tld/struts-logic.tld</taglib-uri>
    <taglib-location>/WEB-INF/tld/struts-logic.tld</taglib-location>
</taglib>
<taglib>
    <taglib-uri>/WEB-INF/tld/struts-nested.tld</taglib-uri>
    <taglib-location>/WEB-INF/tld/struts-nested.tld</taglib-location>
</taglib>
<taglib>
    <taglib-uri>/WEB-INF/tld/struts-template.tld</taglib-uri>
    <taglib-location>/WEB-INF/tld/struts-template.tld</taglib-location>
</taglib>
<taglib>
    <taglib-uri>/WEB-INF/tld/struts-tiles.tld</taglib-uri>
    <taglib-location>/WEB-INF/tld/struts-tiles.tld</taglib-location>
</taglib>
```

**Usage in JSP:**
```jsp
<%@ taglib uri="/WEB-INF/tld/struts-bean.tld" prefix="bean" %>
<%@ taglib uri="/WEB-INF/tld/struts-html.tld" prefix="html" %>
<%@ taglib uri="/WEB-INF/tld/struts-logic.tld" prefix="logic" %>
```

---

## Complete Template

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE web-app PUBLIC
    "-//Sun Microsystems, Inc.//DTD Web Application 2.3//EN"
    "http://java.sun.com/dtd/web-app_2_3.dtd">
<web-app id="WebApp_ID">

    <display-name>DF_FRAMEWORK</display-name>

    <!-- Context Parameters -->
    <context-param>
        <param-name>webAppRootKey</param-name>
        <param-value>webapp.root</param-value>
    </context-param>
    <context-param>
        <param-name>contextConfigLocation</param-name>
        <param-value>/WEB-INF/applicationContext.xml</param-value>
    </context-param>

    <!-- Filters (ORDER MATTERS!) -->
    <filter>
        <filter-name>SetCharacterEncoding</filter-name>
        <filter-class>org.springframework.web.filter.CharacterEncodingFilter</filter-class>
        <init-param>
            <param-name>encoding</param-name>
            <param-value>UTF-8</param-value>
        </init-param>
    </filter>
    <filter>
        <filter-name>hibernateFilter</filter-name>
        <filter-class>org.springframework.orm.hibernate3.support.OpenSessionInViewFilter</filter-class>
        <init-param>
            <param-name>sessionFactoryBeanName</param-name>
            <param-value>hibernateSessionFactory</param-value>
        </init-param>
    </filter>
    <filter>
        <filter-name>threadLocalFilter</filter-name>
        <filter-class>com.depthfirst.framework.web.ThreadLocalServletFilter</filter-class>
        <init-param>
            <param-name>before-action-class-0</param-name>
            <param-value>com.depthfirst.framework.ums.web.UserSessionFilterAction</param-value>
        </init-param>
    </filter>
    <filter>
        <filter-name>checkUserSessionFilter</filter-name>
        <filter-class>com.depthfirst.framework.ums.web.CheckUserSessionFilter</filter-class>
        <init-param>
            <param-name>exclude-prefix-0</param-name>
            <param-value>/login.do</param-value>
        </init-param>
    </filter>
    <filter>
        <filter-name>monitoring</filter-name>
        <filter-class>net.bull.javamelody.MonitoringFilter</filter-class>
    </filter>

    <!-- Filter Mappings -->
    <filter-mapping>
        <filter-name>SetCharacterEncoding</filter-name>
        <url-pattern>/*</url-pattern>
    </filter-mapping>
    <filter-mapping>
        <filter-name>hibernateFilter</filter-name>
        <servlet-name>action</servlet-name>
    </filter-mapping>
    <filter-mapping>
        <filter-name>threadLocalFilter</filter-name>
        <servlet-name>action</servlet-name>
    </filter-mapping>
    <filter-mapping>
        <filter-name>checkUserSessionFilter</filter-name>
        <servlet-name>action</servlet-name>
    </filter-mapping>
    <filter-mapping>
        <filter-name>monitoring</filter-name>
        <url-pattern>/*</url-pattern>
    </filter-mapping>

    <!-- Listeners -->
    <listener>
        <listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
    </listener>
    <listener>
        <listener-class>net.bull.javamelody.SessionListener</listener-class>
    </listener>

    <!-- Servlets -->
    <servlet>
        <servlet-name>action</servlet-name>
        <servlet-class>org.apache.struts.action.ActionServlet</servlet-class>
        <init-param>
            <param-name>config</param-name>
            <param-value>
                /WEB-INF/login-struts-config.xml,
                /WEB-INF/ums-struts-config.xml
            </param-value>
        </init-param>
        <init-param>
            <param-name>debug</param-name>
            <param-value>2</param-value>
        </init-param>
        <load-on-startup>1</load-on-startup>
    </servlet>

    <!-- Servlet Mappings -->
    <servlet-mapping>
        <servlet-name>action</servlet-name>
        <url-pattern>*.do</url-pattern>
    </servlet-mapping>

    <!-- Session Configuration -->
    <session-config>
        <session-timeout>30</session-timeout>
    </session-config>

    <!-- Welcome Files -->
    <welcome-file-list>
        <welcome-file>index.jsp</welcome-file>
    </welcome-file-list>

    <!-- Error Pages -->
    <error-page>
        <error-code>404</error-code>
        <location>/errors/e404.jsp</location>
    </error-page>
    <error-page>
        <exception-type>java.lang.Throwable</exception-type>
        <location>/errors/error.jsp</location>
    </error-page>

    <!-- Tag Libraries -->
    <taglib>
        <taglib-uri>/WEB-INF/tld/struts-bean.tld</taglib-uri>
        <taglib-location>/WEB-INF/tld/struts-bean.tld</taglib-location>
    </taglib>
    <taglib>
        <taglib-uri>/WEB-INF/tld/struts-html.tld</taglib-uri>
        <taglib-location>/WEB-INF/tld/struts-html.tld</taglib-location>
    </taglib>
    <taglib>
        <taglib-uri>/WEB-INF/tld/struts-logic.tld</taglib-uri>
        <taglib-location>/WEB-INF/tld/struts-logic.tld</taglib-location>
    </taglib>

</web-app>
```

---

## Troubleshooting

### ปัญหา: ตัวอักษรไทยเป็น ????

**สาเหตุ:**
- `SetCharacterEncoding` ไม่ใช่ filter แรก

**แก้ไข:**
```xml
<!-- ต้องเป็น filter แรกสุด -->
<filter>
    <filter-name>SetCharacterEncoding</filter-name>
    ...
</filter>
```

---

### ปัญหา: LazyInitializationException

**สาเหตุ:**
- ไม่มี `hibernateFilter` หรือ filter ไม่ครอบ servlet

**แก้ไข:**
```xml
<filter-mapping>
    <filter-name>hibernateFilter</filter-name>
    <servlet-name>action</servlet-name>
</filter-mapping>
```

---

### ปัญหา: Session Expired Loop

**สาเหตุ:**
- `/login.do` ไม่ได้ exclude จาก `checkUserSessionFilter`

**แก้ไข:**
```xml
<init-param>
    <param-name>exclude-prefix-0</param-name>
    <param-value>/login.do</param-value>
</init-param>
```

---

## Checklist เมื่อเพิ่ม Module ใหม่

- [ ] เพิ่ม struts-config file ใน `config` parameter
- [ ] `hibernateFilter` ครอบ servlet ที่ใช้ Hibernate
- [ ] `threadLocalFilter` ครอบ servlet ที่ต้องการ user context
- [ ] `checkUserSessionFilter` ครอบ servlet ที่ต้องการ security
- [ ] Exclude public URLs จาก `checkUserSessionFilter`
- [ ] Restart Tomcat (เปลี่ยน web.xml ต้อง restart)

---

## Summary

### Filter Order (CRITICAL)
```
1. SetCharacterEncoding (MUST BE FIRST)
2. hibernateFilter
3. threadLocalFilter
4. checkUserSessionFilter
5. monitoring
```

### Servlet Load Priority
```
1 = Critical (ActionServlet, ProjectPatchServlet)
2 = Secondary (DWR, DownloadFile)
```

### Key Points
- ✅ `SetCharacterEncoding` ต้องเป็น filter แรกเสมอ
- ✅ Map `hibernateFilter` เฉพาะ servlets ที่จำเป็น
- ✅ Exclude `/login.do` จาก `checkUserSessionFilter`
- ✅ ปิด debug mode ใน production
- ✅ Session timeout 30-60 นาที สำหรับ back-office
