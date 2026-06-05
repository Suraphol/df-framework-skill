---
name: df-application-context
description: >
  Spring 2.x applicationContext.xml configuration for DF Framework.
  Use when adding service beans, configuring SessionFactory, transaction management,
  interceptors (NLS_SORT, rollback), shared baseDomainDAO, HBM registration,
  and response message codes.
user-invocable: false
---

# DF Framework - applicationContext.xml Configuration Skill

## Overview

**applicationContext.xml** เป็นไฟล์ Spring Bean Configuration หลักของโครงการ ทำหน้าที่เป็น **IoC Container** ที่ wire ทุก layer เข้าด้วยกัน

**Location:** `/WebContent/WEB-INF/applicationContext.xml`

**Spring Version:** 2.x (XML-based, ไม่ใช่ annotation-based)

---

## Environment Constraints

### ⚠️ Spring 2.x Limitations

```xml
<!-- DTD-based (ไม่ใช่ XSD schema) -->
<!DOCTYPE beans PUBLIC "-//SPRING//DTD BEAN//EN"
    "http://www.springframework.org/dtd/spring-beans.dtd">
```

- ❌ **ห้ามใช้ annotation-based config** (`@Component`, `@Service`, `@Autowired`)
- ❌ **ห้ามใช้ component-scan** (`<context:component-scan>`)
- ❌ **ห้ามใช้ Java config** (`@Configuration`, `@Bean`)
- ✅ **ต้อง define ทุก bean ใน XML เท่านั้น**

---

## Architecture Diagram

```
applicationContext.xml
├── import responseMessage.xml          ← Error/Success messages ภาษาไทย
│
├── ═══ Session Factory Layer ═══
│   ├── hibernateProperties             ← /WEB-INF/hibernate.properties
│   ├── hbmList                         ← [ums.hbm.xml, lookup.hbm.xml, ...]
│   ├── hibernateSessionFactory         ← LocalSessionFactoryBean
│   ├── hibernateTemplate               ← HibernateTemplate
│   └── hibernateDaoSupport (abstract)  ← Parent สำหรับ DAO
│
├── ═══ Transaction Layer ═══
│   ├── transactionManager              ← HibernateTransactionManager
│   └── baseTransaction (abstract)      ← TransactionProxyFactoryBean
│       ├── save*, update*, delete*     → PROPAGATION_REQUIRED
│       ├── process*, approve*, cancel* → PROPAGATION_REQUIRED
│       └── * (all others)              → PROPAGATION_REQUIRED, readOnly
│
├── ═══ Interceptor Layer ═══
│   ├── rollbackDomainInterceptor       ← File cleanup on rollback
│   ├── threadSqlInterceptor            ← NLS_SORT=THAI_DICTIONARY
│   └── baseServiceWrapper (abstract)   ← ProxyFactoryBean + interceptors
│
├── ═══ DAO Layer ═══
│   └── baseDomainDAO                   ← Shared DAO (o.id desc)
│
├── ═══ Service Layer ═══
│   ├── BaseDomainService               ← Generic CRUD service
│   ├── UserManagementService           ← UMS module
│   ├── LookupService                   ← Dropdown data
│   └── DlaService                      ← Project-specific DLA module
│
├── ═══ Utility Layer ═══
│   ├── ExcelReportBuilder              ← Pooled report builder (maxSize=1)
│   └── UploadFileService               ← File upload/download
│
└── ═══ JDBC Templates ═══
    ├── JdbcOracle                      ← oracle.jdbc.driver.OracleDriver
    ├── JdbcSqlServer                   ← net.sourceforge.jtds.jdbc.Driver
    ├── JdbcDB2                         ← com.ibm.db2.jcc.DB2Driver
    ├── JdbcMySql                       ← com.mysql.jdbc.Driver
    └── JdbcPostgreSQL                  ← org.postgresql.Driver
```

---

## Section 1: Session Factory

### Bean Dependency Chain

```
hibernateProperties → hibernateSessionFactory ← hbmList
                              ↓
                      hibernateTemplate
                              ↓
                      hibernateDaoSupport (abstract)
                              ↓
                         baseDomainDAO
```

### จากโค้ดจริง

```xml
<!-- Hibernate Properties (อ่านจากไฟล์ภายนอก) -->
<bean id="hibernateProperties"
      class="org.springframework.beans.factory.config.PropertiesFactoryBean">
    <property name="location">
        <value>/WEB-INF/hibernate.properties</value>
    </property>
</bean>

<!-- HBM Mapping List (ลงทะเบียน entity mappings) -->
<bean id="hbmList" class="java.util.ArrayList">
    <constructor-arg index="0">
        <list>
            <value>ums.hbm.xml</value>
<!--        <value>dla.hbm.xml</value>  -->
            <value>lookup.hbm.xml</value>
        </list>
    </constructor-arg>
</bean>

<!-- Session Factory -->
<bean id="hibernateSessionFactory"
      class="org.springframework.orm.hibernate3.LocalSessionFactoryBean">
    <property name="mappingResources"><ref bean="hbmList"/></property>
    <property name="hibernateProperties"><ref bean="hibernateProperties"/></property>
</bean>

<!-- Hibernate Template -->
<bean id="hibernateTemplate"
      class="org.springframework.orm.hibernate3.HibernateTemplate">
    <property name="sessionFactory"><ref bean="hibernateSessionFactory"/></property>
    <property name="cacheQueries"><value>false</value></property>
</bean>

<!-- Abstract DAO Support (parent สำหรับ DAO beans) -->
<bean id="hibernateDaoSupport"
      class="org.springframework.orm.hibernate3.support.HibernateDaoSupport"
      abstract="true">
    <property name="sessionFactory"><ref bean="hibernateSessionFactory"/></property>
    <property name="hibernateTemplate"><ref bean="hibernateTemplate"/></property>
</bean>
```

### การเพิ่ม HBM Mapping ใหม่

```xml
<bean id="hbmList" class="java.util.ArrayList">
    <constructor-arg index="0">
        <list>
            <value>ums.hbm.xml</value>
            <value>dla.hbm.xml</value>        <!-- เพิ่มตรงนี้ -->
            <value>lookup.hbm.xml</value>
            <value>mymodule.hbm.xml</value>   <!-- module ใหม่ -->
        </list>
    </constructor-arg>
</bean>
```

### ✅ DO

```xml
<!-- แยก hibernate properties ออกเป็นไฟล์ -->
<bean id="hibernateProperties"
      class="org.springframework.beans.factory.config.PropertiesFactoryBean">
    <property name="location"><value>/WEB-INF/hibernate.properties</value></property>
</bean>
```

### ❌ DON'T

```xml
<!-- DON'T - Hardcode properties ใน applicationContext.xml -->
<bean id="hibernateSessionFactory"
      class="org.springframework.orm.hibernate3.LocalSessionFactoryBean">
    <property name="hibernateProperties">
        <props>
            <prop key="hibernate.dialect">org.hibernate.dialect.Oracle10gDialect</prop>
            <prop key="hibernate.connection.url">jdbc:oracle:thin:@host:1521:sid</prop>
            <!-- ❌ ไม่ควร hardcode credentials -->
        </props>
    </property>
</bean>
```

---

## Section 2: Transaction Management

### Bean Dependency Chain

```
transactionManager  →  baseTransaction (abstract)
                             ↓
                    ┌────────┴────────┐
              BaseDomainService   DlaService  (concrete services)
```

### จากโค้ดจริง

```xml
<!-- Transaction Manager -->
<bean id="transactionManager"
      class="org.springframework.orm.hibernate3.HibernateTransactionManager">
    <property name="sessionFactory"><ref local="hibernateSessionFactory"/></property>
</bean>

<!-- Abstract Transaction Proxy (parent สำหรับ service beans) -->
<bean id="baseTransaction"
      class="org.springframework.transaction.interceptor.TransactionProxyFactoryBean"
      abstract="true">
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

            <!-- Read-only transactions (default) -->
            <prop key="*">PROPAGATION_REQUIRED,readOnly</prop>
        </props>
    </property>
</bean>
```

### ⚠️ Transaction Rules (สำคัญมาก)

**Method name prefix กำหนด transaction type:**

| Prefix | Transaction | ความหมาย |
|--------|-------------|---------|
| `save*` | PROPAGATION_REQUIRED | Read-write, สามารถ INSERT/UPDATE |
| `update*` | PROPAGATION_REQUIRED | Read-write |
| `delete*` | PROPAGATION_REQUIRED | Read-write, สามารถ DELETE |
| `process*` | PROPAGATION_REQUIRED | Read-write, สำหรับ batch processing |
| `approve*` | PROPAGATION_REQUIRED | Read-write, สำหรับ approval workflow |
| `cancel*` | PROPAGATION_REQUIRED | Read-write, สำหรับ cancel operations |
| `loadOrCreate*` | PROPAGATION_REQUIRED | Read-write, load or create if not exist |
| `*` (ทุกอย่างอื่น) | PROPAGATION_REQUIRED, **readOnly** | อ่านอย่างเดียว |

### ✅ DO

```java
// ✅ Save method = read-write transaction
public void saveWebBoard(WebBoard board) { ... }

// ✅ Process method = read-write transaction
public void processImport(List data) { ... }

// ✅ Load method = read-only (default)
public List listAmphurByProvince(long id) { ... }
```

### ❌ DON'T

```java
// ❌ getXxx = read-only → ไม่สามารถ write ได้!
public DlaOrg getAndUpdateOrg(Long id) {
    DlaOrg org = getBaseDomainDAO().load(id, DlaOrg.class);
    org.setName("New Name");
    getBaseDomainDAO().save(org);  // ❌ FAILS - read-only transaction
    return org;
}

// ✅ แก้ไขโดยใช้ save* prefix
public DlaOrg saveUpdatedOrg(Long id, String name) {
    DlaOrg org = getBaseDomainDAO().load(id, DlaOrg.class);
    org.setName(name);
    getBaseDomainDAO().save(org);  // ✅ Works
    return org;
}
```

---

## Section 3: Interceptors & Service Wrapper

### Bean Dependency Chain

```
rollbackDomainInterceptor ──┐
                            ├──→ baseServiceWrapper (abstract)
threadSqlInterceptor   ─────┘           ↓
                                  ┌─────┴─────┐
                            BaseDomainService  DlaService ...
```

### จากโค้ดจริง

```xml
<!-- Rollback Interceptor: ทำความสะอาด uploaded files เมื่อ rollback -->
<bean id="rollbackDomainInterceptor"
      class="com.depthfirst.framework.interceptor.RollbackDomainInterceptor" />

<!-- Thai Dictionary Sort Interceptor -->
<bean id="threadSqlInterceptor"
      class="com.depthfirst.framework.interceptor.ThreadSqlInterceptor">
    <property name="hibernateTemplate" ref="hibernateTemplate" />
    <property name="sqlList">
        <list>
            <value>ALTER SESSION SET NLS_SORT=THAI_DICTIONARY</value>
        </list>
    </property>
</bean>

<!-- Abstract Service Wrapper (ProxyFactoryBean + interceptors) -->
<bean id="baseServiceWrapper"
      class="org.springframework.aop.framework.ProxyFactoryBean"
      abstract="true">
    <property name="interceptorNames">
        <list>
            <value>rollbackDomainInterceptor</value>
            <value>threadSqlInterceptor</value>
        </list>
    </property>
</bean>
```

### threadSqlInterceptor

**วัตถุประสงค์:**
- Execute `ALTER SESSION SET NLS_SORT=THAI_DICTIONARY` ก่อนทุก service call
- ทำให้ Oracle sort ตัวอักษรไทยถูกต้อง (ก-ฮ)
- ถ้าไม่มีจะ sort ตาม Unicode code point ซึ่งผิดลำดับ

### rollbackDomainInterceptor

**วัตถุประสงค์:**
- Cleanup uploaded files เมื่อ transaction rollback
- ทำงานร่วมกับ `UploadFileService` (useRollback=true)
- เมื่อ save file แล้ว rollback → ลบ file ที่ upload ไว้

---

## Section 4: Shared DAO

### จากโค้ดจริง

```xml
<!-- Shared DAO (ใช้ร่วมกันทุก service) -->
<bean id="baseDomainDAO"
      class="com.depthfirst.framework.dao.BaseDomainDAO"
      parent="hibernateDaoSupport">
    <property name="defaultSearchOrderBy">
        <value>o.id desc</value>
    </property>
</bean>
```

### Key Properties

| Property | Default | วัตถุประสงค์ |
|----------|---------|------------|
| `defaultSearchOrderBy` | `o.id desc` | Default ORDER BY เมื่อไม่ได้ระบุ |

### ✅ DO

```xml
<!-- ใช้ baseDomainDAO ร่วมกัน -->
<bean id="baseDomainDAO" parent="hibernateDaoSupport">
    <property name="defaultSearchOrderBy"><value>o.id desc</value></property>
</bean>
```

### ❌ DON'T

```xml
<!-- DON'T - ไม่สร้าง custom DAO beans -->
<bean id="webBoardDAO" class="com.project.dao.WebBoardDAO"
      parent="hibernateDaoSupport" />
```

---

## Section 5: Service Beans

### Standard Service Pattern (3-layer nesting)

```
baseServiceWrapper (abstract)
  └── proxyInterfaces: IDlaService
      └── baseTransaction (abstract)
          └── DlaService (target)
              └── baseDomainDAO (injected)
```

### จากโค้ดจริง

```xml
<!-- Generic CRUD Service -->
<bean id="BaseDomainService" parent="baseServiceWrapper">
    <property name="proxyInterfaces">
        <value>com.depthfirst.framework.service.IBaseDomainService</value>
    </property>
    <property name="target">
        <bean parent="baseTransaction">
            <property name="target">
                <bean class="com.depthfirst.framework.service.BaseDomainService">
                    <property name="baseDomainDAO" ref="baseDomainDAO" />
                </bean>
            </property>
        </bean>
    </property>
</bean>

<!-- User Management Service -->
<bean id="UserManagementService" parent="baseServiceWrapper">
    <property name="proxyInterfaces">
        <value>com.depthfirst.framework.ums.service.IUserManagementService</value>
    </property>
    <property name="target">
        <bean parent="baseTransaction">
            <property name="target">
                <bean class="com.depthfirst.framework.ums.service.UserManagementService">
                    <property name="baseDomainDAO" ref="baseDomainDAO" />
                </bean>
            </property>
        </bean>
    </property>
</bean>

<!-- Lookup Service (มี init-method) -->
<bean id="LookupService" parent="baseServiceWrapper">
    <property name="proxyInterfaces">
        <list>
            <value>com.depthfirst.framework.service.ILookupService</value>
            <value>com.depthfirst.framework.webservice.IProcessService</value>
        </list>
    </property>
    <property name="target">
        <bean parent="baseTransaction">
            <property name="target">
                <bean class="com.depthfirst.framework.service.LookupService"
                      init-method="doInitLookup">
                    <property name="baseDomainDAO" ref="baseDomainDAO" />
                </bean>
            </property>
        </bean>
    </property>
</bean>

<!-- Project-specific DLA Service -->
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

---

## Section 6: Response Messages

### จากโค้ดจริง (responseMessage.xml)

```xml
<import resource="responseMessage.xml"/>
```

```xml
<bean id="responseMessageManager"
      class="com.depthfirst.framework.message.ResponseMessageManager">

    <!-- Exception translators -->
    <property name="exceptionWrapperList">
        <list>
            <bean class="com.depthfirst.framework.message.HibernateExceptionWrapper" />
            <bean class="com.depthfirst.framework.message.OracleHibernateExceptionWrapper" />
        </list>
    </property>

    <!-- Message codes (Thai) -->
    <property name="messageMap">
        <map>
            <!-- ═══ Success codes ═══ -->
            <entry key="00001"><value>บันทึกข้อมูลเรียบร้อย</value></entry>
            <entry key="00002"><value>ลบข้อมูลเรียบร้อย</value></entry>
            <entry key="00003"><value>อนุมัติข้อมูลเรียบร้อย</value></entry>
            <entry key="00004"><value>ยกเลิกข้อมูลเรียบร้อย</value></entry>
            <entry key="00005"><value>ดำเนินการเรียบร้อย</value></entry>
            <entry key="00006"><value>ประมวลผลข้อมูลเรียบร้อย</value></entry>
            <entry key="00007"><value>ผ่านการพิจารณาข้อมูลเรียบร้อย</value></entry>

            <!-- ═══ Error codes ═══ -->
            <entry key="00500"><value>ระบบผิดพลาดกรุณาติดต่อเจ้าหน้าที่ดูแลระบบ</value></entry>
            <entry key="00501"><value>ไม่สามารถบันทึกข้อมูลได้เนื่องจากข้อมูลซ้ำซ้อน</value></entry>
            <entry key="00502"><value>ไม่สามารถบันทึกข้อมูลได้เนื่องจากข้อมูลไม่ครบถ้วน</value></entry>
            <entry key="00503"><value>ไม่สามารถลบข้อมูลได้เนื่องจากมีข้อมูลอื่นอ้างอิงถึงข้อมูลนี้</value></entry>
            <entry key="00504"><value>ไม่สามารถบันทึกข้อมูลได้เนื่องจากข้อมูลถูกแก้ไขก่อนหน้า</value></entry>
            <entry key="00505"><value>ไม่ได้ใช้งานระบบเกินเวลาที่กำหนด กรุณาเข้าสู่ระบบอีกครั้ง</value></entry>
            <entry key="00506"><value>ผู้ใช้ไม่มีสิทธิใช้งานระบบ</value></entry>
            <entry key="00508"><value>ไม่พบข้อมูลที่ใช้ออกรายงาน</value></entry>

            <!-- ═══ Login error codes ═══ -->
            <entry key="00510"><value>ไม่พบรหัสผู้ใช้ในระบบ</value></entry>
            <entry key="00511"><value>ไม่พบรหัสผู้ใช้ในระบบ Active Directory</value></entry>
            <entry key="00512"><value>รหัสผ่านไม่ถูกต้อง</value></entry>
            <entry key="00513"><value>รหัสผู้ใช้ถูกระงับการใช้งาน</value></entry>
            <entry key="00514"><value>รหัสผู้ใช้เข้าระบบเกินจำนวนที่กำหนด</value></entry>
            <entry key="00515"><value>รหัสผ่านเดิมไม่ถูกต้อง</value></entry>
            <entry key="00520"><value>รหัสผ่านหมดอายุ</value></entry>
            <entry key="00521"><value>กรุณาเปลี่ยนรหัสผ่านเพื่อเริ่มต้นการใช้งาน</value></entry>
            <entry key="00522"><value>รหัสผู้ใช้ใกล้หมดอายุ</value></entry>

            <entry key="00530"><value>เกิดข้อผิดพลาดในการนำเข้าข้อมูล $(0) รายการ</value></entry>
        </map>
    </property>
</bean>
```

### การใช้ Message Codes ใน Action

```java
// Success message (code 00001)
setMessage(mapping, form, request, response,
    getResponseMessageManager().getMessage("00001"));
// → "บันทึกข้อมูลเรียบร้อย"

// Error from exception
processException(mapping, form, request, response, e);
// → Framework แปลง exception → Thai error message อัตโนมัติ

// Exception wrappers:
// UniqueViolationException → "00501" → "ข้อมูลซ้ำซ้อน"
// ReferenceDataException  → "00503" → "มีข้อมูลอื่นอ้างอิง"
// MultiUserException      → "00504" → "ข้อมูลถูกแก้ไขก่อนหน้า"
```

### การใช้ Message Codes ที่ถูกต้องใน Action

**จากโค้ดจริงใน `BaseDomainAction.doSave()`:**

```java
// Success
setMessage(mapping, form, request, response,
    getResponseMessageManager().getMessage("00001"));

// Delete success (ใน doDelete)
setMessage(mapping, form, request, response,
    getResponseMessageManager().getMessage("00002"));
```

**จากโค้ดจริงใน `BaseDomainAction.doDelete()`:**

```java
// Concurrent modification check
if(!validateCheckId(request, true))
    throw new BaseException("00504", new String[]{});
    // → "ไม่สามารถบันทึกข้อมูลได้เนื่องจากข้อมูลถูกแก้ไขก่อนหน้า"

// Cannot delete (has references)
if(!isCanDeleteDomain(domain))
    throw new BaseException("00503", new String[]{});
    // → "ไม่สามารถลบข้อมูลได้เนื่องจากมีข้อมูลอื่นอ้างอิงถึงข้อมูลนี้"
```

---

## Section 7: Utility Beans

### Excel Report Builder (Object Pool)

```xml
<!-- Prototype target -->
<bean id="ExcelReportBuilderTarget"
      class="com.depthfirst.framework.report.ExcelReportBuilder"
      singleton="false"/>

<!-- Pooled proxy (max 1 concurrent export) -->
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

### Upload File Service

```xml
<bean id="UploadFileService"
      class="com.depthfirst.framework.fileupload.UploadFileService">

    <!-- Root directory สำหรับเก็บไฟล์ -->
    <property name="rootDir">
        <bean class="java.io.File" init-method="mkdirs">
            <constructor-arg index="0" value="D:/DF/upload" />
        </bean>
    </property>

    <!-- Date format สำหรับ subdirectory (yyyyMMdd) -->
    <property name="dateFormat">
        <bean class="java.text.SimpleDateFormat">
            <constructor-arg index="0" value="yyyyMMdd" />
            <constructor-arg index="1">
                <bean class="java.util.Locale">
                    <constructor-arg index="0" value="en" />
                    <constructor-arg index="1" value="US" />
                </bean>
            </constructor-arg>
        </bean>
    </property>

    <!-- Transaction-aware file management -->
    <property name="useRollback"><value>true</value></property>
    <property name="useCommit"><value>true</value></property>
</bean>
```

**File Storage Structure:**
```
D:/DF/upload/
├── 20240115/
│   ├── abc123.pdf
│   └── def456.jpg
├── 20240116/
│   └── ghi789.docx
```

### ⚠️ เปลี่ยน rootDir ตาม environment

```xml
<!-- Development (Windows) -->
<constructor-arg index="0" value="D:/DF/upload" />

<!-- Production (Linux) -->
<constructor-arg index="0" value="/opt/df/upload" />
```

---

## Section 8: JDBC Connection Templates

### จากโค้ดจริง

```xml
<!-- Oracle (Primary) -->
<bean id="JdbcOracle" class="com.depthfirst.framework.qms.struts.QueryConfigTemplate">
    <property name="daoClassName"
              value="com.depthfirst.framework.qms.dao.JdbcPoolQueryDAO" />
    <property name="defaultConfigMap">
        <map>
            <entry key="Driver" value="oracle.jdbc.driver.OracleDriver" />
            <entry key="URL"    value="jdbc:oracle:thin:@host:1521:sid" />
            <entry key="Username" value="" />
            <entry key="Password" value="" />
            <entry key="Min"    value="1" />
            <entry key="Max"    value="5" />
        </map>
    </property>
</bean>

<!-- SQL Server -->
<bean id="JdbcSqlServer" class="com.depthfirst.framework.qms.struts.QueryConfigTemplate">
    <property name="daoClassName"
              value="com.depthfirst.framework.qms.dao.JdbcPoolQueryDAO" />
    <property name="defaultConfigMap">
        <map>
            <entry key="Driver" value="net.sourceforge.jtds.jdbc.Driver" />
            <entry key="URL"    value="jdbc:jtds:sqlserver://host:1433/database" />
            <entry key="Username" value="" />
            <entry key="Password" value="" />
            <entry key="Min"    value="1" />
            <entry key="Max"    value="5" />
        </map>
    </property>
</bean>

<!-- MySQL -->
<bean id="JdbcMySql" class="com.depthfirst.framework.qms.struts.QueryConfigTemplate">
    <property name="daoClassName"
              value="com.depthfirst.framework.qms.dao.JdbcPoolQueryDAO" />
    <property name="defaultConfigMap">
        <map>
            <entry key="Driver"   value="com.mysql.jdbc.Driver" />
            <entry key="URL"
                   value="jdbc:mysql://host/database?characterEncoding=UTF-8&amp;useUnicode=true" />
            <entry key="Username" value="" />
            <entry key="Password" value="" />
            <entry key="Min"      value="1" />
            <entry key="Max"      value="5" />
        </map>
    </property>
</bean>

<!-- PostgreSQL -->
<bean id="JdbcPostgreSQL" class="com.depthfirst.framework.qms.struts.QueryConfigTemplate">
    <property name="daoClassName"
              value="com.depthfirst.framework.qms.dao.JdbcPoolQueryDAO" />
    <property name="defaultConfigMap">
        <map>
            <entry key="Driver"   value="org.postgresql.Driver" />
            <entry key="URL"      value="jdbc:postgresql://localhost/database" />
            <entry key="Username" value="" />
            <entry key="Password" value="" />
            <entry key="Min"      value="1" />
            <entry key="Max"      value="5" />
        </map>
    </property>
</bean>
```

---

## Section 9: DWR Configuration

**Location:** `/WebContent/WEB-INF/dwr.xml`

DWR (Direct Web Remoting) ช่วยเรียก Java methods จาก JavaScript

```xml
<!DOCTYPE dwr PUBLIC
    "-//GetAhead Limited//DTD Direct Web Remoting 1.0//EN"
    "http://www.getahead.ltd.uk/dwr/dwr10.dtd">

<dwr>
  <allow>
    <!-- JavaScript services -->
    <create javascript="UserSessionService" creator="new">
        <param name="class"
               value="com.depthfirst.framework.ums.dwr.UserSessionService" />
    </create>

    <create javascript="DlaService" creator="new">
        <param name="class"
               value="com.depthfirst.project.dla.dwr.DlaService" />
    </create>

    <!-- Domain converters (bean ↔ JavaScript object) -->
    <convert match="com.depthfirst.framework.ums.web.UserSession" converter="bean" />
    <convert match="com.depthfirst.project.dla.domain.Amphur"     converter="bean" />
    <convert match="com.depthfirst.project.dla.domain.District"   converter="bean" />
    <convert match="com.depthfirst.project.dla.domain.DlaOrg"     converter="bean" />
  </allow>
</dwr>
```

### การใช้งานใน JSP

```jsp
<script src="<c:url value='/dwr/interface/DlaService.js'/>"></script>
<script>
DlaService.listAmphurByProvince(provinceId, function(data) {
    // data = List of Amphur objects (auto-converted)
    for(var i=0; i<data.length; i++) {
        // data[i].id, data[i].name
    }
});
</script>
```

---

## How to Add a New Service Bean

### Step-by-step

**1. สร้าง Service Interface:**
```java
package com.depthfirst.project.mymodule.service;

import com.depthfirst.framework.service.IBaseDomainService;
import java.util.List;

public interface IMyModuleService extends IBaseDomainService {
    List listItemsByCategory(long categoryId);
}
```

**2. สร้าง Service Implementation:**
```java
package com.depthfirst.project.mymodule.service;

import com.depthfirst.framework.service.BaseDomainService;
import java.util.List;

public class MyModuleService extends BaseDomainService implements IMyModuleService {
    public List listItemsByCategory(long categoryId) {
        return getBaseDomainDAO().find(
            "select o from Item as o where o.category.id=? order by o.name",
            new Object[]{categoryId});
    }
}
```

**3. เพิ่ม Bean ใน applicationContext.xml:**
```xml
<bean id="MyModuleService" parent="baseServiceWrapper">
    <property name="proxyInterfaces">
        <value>com.depthfirst.project.mymodule.service.IMyModuleService</value>
    </property>
    <property name="target">
        <bean parent="baseTransaction">
            <property name="target">
                <bean class="com.depthfirst.project.mymodule.service.MyModuleService">
                    <property name="baseDomainDAO" ref="baseDomainDAO" />
                </bean>
            </property>
        </bean>
    </property>
</bean>
```

**4. เพิ่ม HBM ใน hbmList (ถ้ามี domain ใหม่):**
```xml
<bean id="hbmList" class="java.util.ArrayList">
    <constructor-arg index="0">
        <list>
            <value>ums.hbm.xml</value>
            <value>lookup.hbm.xml</value>
            <value>mymodule.hbm.xml</value>  <!-- เพิ่ม -->
        </list>
    </constructor-arg>
</bean>
```

**5. เข้าถึง Service ใน Action:**
```java
protected IMyModuleService getMyModuleService() {
    return (IMyModuleService)getApplicationContext().getBean("MyModuleService");
}
```

---

## How Actions Access Services (BaseAction → getApplicationContext)

**จาก BaseAction.java:**

```java
// BaseAction provides Spring ApplicationContext access
protected ApplicationContext getApplicationContext() {
    return WebApplicationContextUtils.getWebApplicationContext(
        getServlet().getServletContext());
}

// Get service by bean name
protected IUploadFileService getUploadFileService() {
    return (IUploadFileService)getApplicationContext().getBean("UploadFileService");
}

// Get message manager
protected ResponseMessageManager getResponseMessageManager() {
    return (ResponseMessageManager)getApplicationContext().getBean("responseMessageManager");
}
```

**จาก BaseDomainAction.java:**

```java
// Get service from action mapping's serviceName property
protected IBaseDomainService getService(ActionMapping mapping) {
    String serviceName = ((BaseDomainActionMapping)mapping).getServiceName();
    return (IBaseDomainService)getApplicationContext().getBean(serviceName);
}
```

### processCommit / processRollback

**จาก BaseAction.java:**

```java
// Commit: เรียก commit() ของทุก ICommitService beans
protected void processCommit() {
    Map serviceMap = getApplicationContext().getBeansOfType(ICommitService.class);
    if(serviceMap == null) return;
    String keys[] = (String[])serviceMap.keySet().toArray(new String[]{});
    for(int i=0; i<keys.length; i++) try {
        ((ICommitService)serviceMap.get(keys[i])).commit();
    } catch(Exception e) {
        logger.error("processCommit[" + keys[i] + "]", e);
    }
}

// Rollback: เรียก rollback() ของทุก IRollbackService beans
protected void processRollback() {
    Map serviceMap = getApplicationContext().getBeansOfType(IRollbackService.class);
    if(serviceMap == null) return;
    String keys[] = (String[])serviceMap.keySet().toArray(new String[]{});
    for(int i=0; i<keys.length; i++) try {
        ((IRollbackService)serviceMap.get(keys[i])).rollback();
    } catch(Exception e) {
        logger.error("processRollback[" + keys[i] + "]", e);
    }
}
```

**UploadFileService** implements ทั้ง `ICommitService` และ `IRollbackService`:
- `commit()` → finalize uploaded files
- `rollback()` → delete uploaded files ที่ยัง pending

---

## DO and DON'T Summary

### ✅ DO

1. **ใช้ 3-layer nesting pattern สำหรับ service beans**
```xml
<bean id="XxxService" parent="baseServiceWrapper">
    <property name="proxyInterfaces"><value>IXxxService</value></property>
    <property name="target">
        <bean parent="baseTransaction">
            <property name="target">
                <bean class="XxxService">
                    <property name="baseDomainDAO" ref="baseDomainDAO" />
                </bean>
            </property>
        </bean>
    </property>
</bean>
```

2. **ตั้งชื่อ method ให้ตรงกับ transaction rule**
```java
public void saveXxx()   { }  // ✅ write
public List listXxx()   { }  // ✅ read-only
public void deleteXxx() { }  // ✅ write
```

3. **ใช้ `ref="baseDomainDAO"` ร่วมกัน**
```xml
<property name="baseDomainDAO" ref="baseDomainDAO" />
```

4. **แยก hibernate.properties ออกเป็นไฟล์**
```xml
<property name="location"><value>/WEB-INF/hibernate.properties</value></property>
```

### ❌ DON'T

1. **ห้ามใช้ annotation-based config**
```java
// ❌ DON'T
@Service
@Transactional
public class DlaService { }

@Autowired
private IBaseDomainDAO baseDomainDAO;
```

2. **ห้ามใช้ component-scan**
```xml
<!-- ❌ DON'T -->
<context:component-scan base-package="com.depthfirst" />
```

3. **ห้ามตั้งชื่อ method ผิด transaction rule**
```java
// ❌ DON'T - getXxx is read-only, can't write
public void getAndSave(Long id) {
    domain = load(id);
    domain.setName("new");
    save(domain);  // ❌ FAILS
}
```

4. **ห้ามสร้าง custom DAO beans**
```xml
<!-- ❌ DON'T -->
<bean id="webBoardDAO" class="WebBoardDAO" parent="hibernateDaoSupport" />
```

5. **ห้าม hardcode credentials ใน XML**
```xml
<!-- ❌ DON'T -->
<entry key="Password" value="secretpassword123" />
```

---

## Troubleshooting

### ปัญหา: Transaction read-only exception

```
org.springframework.dao.InvalidDataAccessApiUsageException:
    Write operations are not allowed in read-only mode
```

**สาเหตุ:** Method name ไม่ match write transaction prefix

**แก้ไข:** เปลี่ยนชื่อ method ให้ขึ้นต้นด้วย `save*`, `update*`, `delete*`, `process*`, `approve*`, หรือ `cancel*`

---

### ปัญหา: Thai sorting ผิดลำดับ

**สาเหตุ:** ไม่มี `threadSqlInterceptor` ใน interceptor chain

**แก้ไข:** ตรวจสอบว่า `baseServiceWrapper` มี `threadSqlInterceptor`:
```xml
<bean id="baseServiceWrapper" abstract="true">
    <property name="interceptorNames">
        <list>
            <value>rollbackDomainInterceptor</value>
            <value>threadSqlInterceptor</value>  <!-- ต้องมี -->
        </list>
    </property>
</bean>
```

---

### ปัญหา: Bean not found

```
org.springframework.beans.factory.NoSuchBeanDefinitionException:
    No bean named 'MyService' is defined
```

**สาเหตุ:** ลืม define bean ใน applicationContext.xml

**แก้ไข:** เพิ่ม bean definition ตาม standard pattern

---

### ปัญหา: HBM mapping not found

```
org.hibernate.MappingException:
    Resource not found: mymodule.hbm.xml
```

**สาเหตุ:** ลืมเพิ่ม HBM ใน `hbmList`

**แก้ไข:**
```xml
<bean id="hbmList" class="java.util.ArrayList">
    <constructor-arg index="0">
        <list>
            ...
            <value>mymodule.hbm.xml</value>  <!-- เพิ่ม -->
        </list>
    </constructor-arg>
</bean>
```

---

## Summary

### Bean Categories

| Category | Bean IDs | Purpose |
|----------|----------|---------|
| Session Factory | `hibernateSessionFactory`, `hibernateTemplate` | Hibernate setup |
| Transaction | `transactionManager`, `baseTransaction` | TX management |
| Interceptors | `rollbackDomainInterceptor`, `threadSqlInterceptor` | Cross-cutting |
| DAO | `baseDomainDAO` | Shared data access |
| Services | `BaseDomainService`, `DlaService`, ... | Business logic |
| Utilities | `ExcelReportBuilder`, `UploadFileService` | File/report |
| Messages | `responseMessageManager` | Thai messages |
| JDBC | `JdbcOracle`, `JdbcMySql`, ... | External DB |

### Key Points
- ✅ Spring 2.x DTD-based XML (ไม่ใช่ annotations)
- ✅ 3-layer nesting: `baseServiceWrapper` → `baseTransaction` → concrete service
- ✅ Transaction determined by **method name prefix**
- ✅ Shared `baseDomainDAO` for all services
- ✅ `threadSqlInterceptor` executes `NLS_SORT=THAI_DICTIONARY`
- ✅ `rollbackDomainInterceptor` cleans up files on rollback
- ✅ `responseMessageManager` translates exceptions → Thai messages
