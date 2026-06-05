---
name: df-hibernate-cfg
description: >
  Hibernate 3.x configuration for DF Framework (hibernate.properties + Spring integration).
  Use when configuring database connections (Oracle, C3P0), SessionFactory,
  HBM mapping registration, dialect settings, and logging.
user-invocable: false
---

# DF Framework - Hibernate Configuration Skill

## Overview

**Hibernate Configuration** ใช้ properties file + Spring XML integration (ไม่ใช่ hibernate.cfg.xml แบบ standalone)

**Configuration Style:** Hibernate properties ถูก load ผ่าน Spring `LocalSessionFactoryBean`

**Location:**
- Properties: `/WebContent/WEB-INF/hibernate.properties`
- Spring Integration: `/WebContent/WEB-INF/applicationContext.xml`
- HBM Mapping Files: `/src/*.hbm.xml`

---

## Real Configuration from hibernate.properties

**Location:** `/WebContent/WEB-INF/hibernate.properties`

```properties
hibernate.connection.driver_class=net.bull.javamelody.JdbcDriver

hibernate.connection.driver=oracle.jdbc.driver.OracleDriver

hibernate.connection.url=jdbc:oracle:thin:@192.168.5.200:1521:dfdb
hibernate.connection.username=doe_skill
hibernate.connection.password=admin
hibernate.dialect=org.hibernate.dialect.OracleDialect

hibernate.c3p0.min_size=0
hibernate.c3p0.max_size=1
hibernate.c3p0.timeout=1800
#hibernate.hbm2ddl.auto=update
#hibernate.show_sql=true
```

---

## Architecture: Spring-Hibernate Integration

```
hibernate.properties
        │
        ▼
PropertiesFactoryBean (hibernateProperties)
        │
        ▼
LocalSessionFactoryBean (hibernateSessionFactory)
    ├── hibernateProperties ──► hibernate.properties
    └── mappingResources ──► hbmList (ums.hbm.xml, lookup.hbm.xml, dla.hbm.xml)
        │
        ├──► HibernateTemplate (hibernateTemplate)
        │       └── cacheQueries = false
        │
        ├──► HibernateDaoSupport (hibernateDaoSupport)
        │       ├── sessionFactory
        │       └── hibernateTemplate
        │
        └──► HibernateTransactionManager (transactionManager)
```

---

## Key Components

### 1. SessionFactory Configuration (applicationContext.xml)

```xml
<!-- Load hibernate.properties -->
<bean id="hibernateProperties" class="org.springframework.beans.factory.config.PropertiesFactoryBean">
    <property name="location"><value>/WEB-INF/hibernate.properties</value></property>
</bean>

<!-- HBM mapping file list -->
<bean id="hbmList" class="java.util.ArrayList">
    <constructor-arg index="0">
        <list>
            <value>ums.hbm.xml</value>
<!--        <value>dla.hbm.xml</value> -->
            <value>lookup.hbm.xml</value>
        </list>
    </constructor-arg>
</bean>

<!-- Hibernate 3 SessionFactory via Spring -->
<bean id="hibernateSessionFactory" class="org.springframework.orm.hibernate3.LocalSessionFactoryBean">
    <property name="mappingResources"><ref bean="hbmList"/></property>
    <property name="hibernateProperties"><ref bean="hibernateProperties"/></property>
</bean>
```

### 2. HibernateTemplate

```xml
<bean id="hibernateTemplate" class="org.springframework.orm.hibernate3.HibernateTemplate">
    <property name="sessionFactory"><ref bean="hibernateSessionFactory"/></property>
    <property name="cacheQueries"><value>false</value></property>
</bean>
```

### 3. HibernateDaoSupport (abstract parent)

```xml
<bean id="hibernateDaoSupport" class="org.springframework.orm.hibernate3.support.HibernateDaoSupport" abstract="true">
    <property name="sessionFactory"><ref bean="hibernateSessionFactory"/></property>
    <property name="hibernateTemplate"><ref bean="hibernateTemplate"/></property>
</bean>
```

### 4. Transaction Manager

```xml
<bean id="transactionManager" class="org.springframework.orm.hibernate3.HibernateTransactionManager">
    <property name="sessionFactory"><ref local="hibernateSessionFactory"/></property>
</bean>
```

---

## JDBC Driver Configuration

### JavaMelody Monitoring Wrapper

```properties
# Outer driver (monitoring wrapper)
hibernate.connection.driver_class=net.bull.javamelody.JdbcDriver

# Actual Oracle driver (passed to JavaMelody)
hibernate.connection.driver=oracle.jdbc.driver.OracleDriver
```

**Architecture:**
```
Application → JavaMelody JdbcDriver → Oracle JDBC Driver → Oracle DB
                  │
                  └── Records SQL execution time, count, errors
```

- `driver_class` = JavaMelody wrapper (intercepts all JDBC calls for monitoring)
- `driver` = actual Oracle JDBC driver (delegated to by JavaMelody)
- ถ้าไม่ต้องการ monitoring ใช้ `hibernate.connection.driver_class=oracle.jdbc.driver.OracleDriver` ตรงๆ

### Oracle Connection URL Format

```properties
hibernate.connection.url=jdbc:oracle:thin:@{host}:{port}:{sid}
```

| Part | Value | Description |
|------|-------|-------------|
| Protocol | `jdbc:oracle:thin` | Oracle Thin JDBC driver |
| Host | `192.168.5.200` | Database server IP |
| Port | `1521` | Oracle listener port (default) |
| SID | `dfdb` | Oracle database SID |

---

## C3P0 Connection Pool

### Configuration

```properties
hibernate.c3p0.min_size=0      # Minimum idle connections
hibernate.c3p0.max_size=1      # Maximum pool size
hibernate.c3p0.timeout=1800    # Idle timeout in seconds (30 minutes)
```

### Library JARs

```
/WebContent/WEB-INF/lib/
    c3p0-0.9.0.jar                      # C3P0 core
    c3p0-oracle-thin-extras-0.9.5.2.jar # Oracle-specific extensions
```

### Production Recommendations

```properties
# Development (current)
hibernate.c3p0.min_size=0
hibernate.c3p0.max_size=1
hibernate.c3p0.timeout=1800

# Production (recommended)
hibernate.c3p0.min_size=5
hibernate.c3p0.max_size=20
hibernate.c3p0.timeout=1800
hibernate.c3p0.max_statements=50
hibernate.c3p0.idle_test_period=300
```

---

## Hibernate Dialect

```properties
hibernate.dialect=org.hibernate.dialect.OracleDialect
```

| Dialect | Hibernate Version | Oracle Version |
|---------|-------------------|----------------|
| `OracleDialect` | Hibernate 3.x | Oracle 8i+ |
| `Oracle9Dialect` | Hibernate 3.x | Oracle 9i+ |
| `Oracle10gDialect` | Hibernate 3.x | Oracle 10g+ |

**Note:** Project ใช้ `OracleDialect` (base dialect) ซึ่ง compatible กับ Oracle 11g

---

## HBM Mapping File Registration

### Pattern: hbmList Bean

```xml
<bean id="hbmList" class="java.util.ArrayList">
    <constructor-arg index="0">
        <list>
            <value>ums.hbm.xml</value>       <!-- User Management -->
            <value>lookup.hbm.xml</value>     <!-- Lookup/Reference -->
            <value>dla.hbm.xml</value>        <!-- Project module -->
        </list>
    </constructor-arg>
</bean>
```

### HBM Files in Project

| File | Package | Entities |
|------|---------|----------|
| `ums.hbm.xml` | `com.depthfirst.framework.ums.domain` | UmsModule, UmsPageType, UmsPage, UmsRole, UmsRolePrivilege, UmsUser, UmsUserRole, UserUsageLog |
| `lookup.hbm.xml` | `com.depthfirst.framework.domain` | Lookup |
| `dla.hbm.xml` | `com.depthfirst.project.dla.domain` | Region, Province, Amphur, District, DlaOrg |

### How HBM Files are Located

- HBM files อยู่ใน `/src/` directory
- Spring `LocalSessionFactoryBean` จะหาจาก classpath
- ชื่อไฟล์ต้องตรงกับที่ระบุใน hbmList

---

## Disabled/Commented Features

### DDL Auto-Update

```properties
#hibernate.hbm2ddl.auto=update
```

- **ปิดอยู่** - schema management ทำด้วยมือ (manual DDL)
- ไม่ใช้ auto-create หรือ auto-update ใน production
- ใช้ Oracle sequences ที่สร้างโดย AutoSequenceIdentifierGenerator

### SQL Logging

```properties
#hibernate.show_sql=true
```

- **ปิดอยู่** - เปิดเฉพาะตอน debug
- ใช้ log4j แทน:
  ```properties
  # Uncomment to see SQL
  #log4j.category.org.hibernate.SQL=debug, test
  ```

### Schema SQL Wrapper (Commented)

```xml
<!-- <bean id="sqlWrapper" class="com.depthfirst.framework.report.HbmSchemaSqlWrapper" init-method="init">
    <property name="hbmList"><ref bean="hbmList"/></property>
</bean> -->
```

- Tool สำหรับ generate DDL จาก HBM files
- ปิดอยู่ใน production

---

## Logging Configuration

**Location:** `/src/log4j.properties`

```properties
# Hibernate logging - ERROR only
log4j.category.org.hibernate=error, test

# Enable SQL logging (uncomment for debug)
#log4j.category.org.hibernate.SQL=debug, test

# Framework logging
log4j.category.com.depthfirst.framework=error, test

# Project logging - DEBUG level
log4j.category.com.depthfirst.project=debug, test

# Console output
log4j.appender.test=org.apache.log4j.ConsoleAppender
log4j.appender.test.layout=org.apache.log4j.PatternLayout
log4j.appender.test.layout.ConversionPattern=%d{yyyy/MM/dd HH:mm:ss} %5p (%F:%L) [%t] - %m%n
```

### Debug SQL Logging (เฉพาะตอน development)

วิธีเปิด SQL logging:

**วิธีที่ 1:** hibernate.properties
```properties
hibernate.show_sql=true
```

**วิธีที่ 2:** log4j.properties (แนะนำ)
```properties
log4j.category.org.hibernate.SQL=debug, test
```

**วิธีที่ 3:** log4j file appender (สำหรับ log ลงไฟล์)
```properties
log4j.category.org.hibernate=DEBUG, hibernate
log4j.appender.hibernate=org.apache.log4j.DailyRollingFileAppender
log4j.appender.hibernate.DatePattern='-'yyyy-MM-dd'.log'
log4j.appender.hibernate.ImmediateFlush=true
log4j.appender.hibernate.File=c:/logs/hibernate
log4j.appender.hibernate.layout=org.apache.log4j.PatternLayout
log4j.appender.hibernate.layout.ConversionPattern=%d{yyyy/MM/dd HH:mm:ss.SSS} %5p - %m%n
```

---

## Library JARs

### Hibernate Stack

```
/WebContent/WEB-INF/lib/
    hibernate3.jar                       # Hibernate 3.x core
    hibernate-annotations.jar            # Hibernate Annotations (NOT used for mapping)
    hibernate-commons-annotations.jar    # Commons annotations
    hibernate-tools.jar                  # Hibernate Tools
```

### Database Stack

```
/WebContent/WEB-INF/lib/
    ojdbc8.jar                           # Oracle JDBC driver
    c3p0-0.9.0.jar                       # Connection pool
    c3p0-oracle-thin-extras-0.9.5.2.jar  # Oracle-specific pool extras
```

### Spring ORM Stack

```
/WebContent/WEB-INF/lib/
    spring.jar               # Spring core
    spring-orm.jar           # Spring ORM (Hibernate3 integration)
    spring-hibernate.jar     # Spring-Hibernate bridge
    spring-dao.jar           # Spring DAO support
    spring-aop.jar           # Spring AOP (for transactions)
```

---

## Environment Constraints

### Hibernate 3.x

```java
// ✅ DO - Use Hibernate 3.x APIs
getSession().createQuery("from WebBoard o where o.isActive=?")
    .setString(0, "Y")
    .setMaxResults(10);

// ✅ DO - Use HibernateTemplate
getHibernateTemplate().find(hql, params);
getHibernateTemplate().saveOrUpdate(domain);

// ❌ DON'T - No JPA EntityManager
EntityManager em = entityManagerFactory.createEntityManager();

// ❌ DON'T - No CriteriaBuilder (JPA 2.0)
CriteriaBuilder cb = em.getCriteriaBuilder();
```

### Spring-Hibernate Integration

```java
// ✅ DO - BaseDomainDAO extends HibernateDaoSupport
public class BaseDomainDAO extends HibernateDaoSupport implements IBaseDomainDAO {
    // getHibernateTemplate() available
    // getSession() available
    // getSessionFactory() available
}

// ❌ DON'T - No @Transactional annotation
@Transactional
public void save(Entity e) { }

// ❌ DON'T - No @PersistenceContext
@PersistenceContext
private EntityManager em;
```

---

## DO and DON'T

### ✅ DO

1. **Use hibernate.properties for connection settings**
```properties
hibernate.connection.url=jdbc:oracle:thin:@host:1521:sid
hibernate.dialect=org.hibernate.dialect.OracleDialect
```

2. **Register new HBM files in hbmList**
```xml
<bean id="hbmList" class="java.util.ArrayList">
    <constructor-arg index="0">
        <list>
            <value>ums.hbm.xml</value>
            <value>lookup.hbm.xml</value>
            <value>newmodule.hbm.xml</value>  <!-- Add new module -->
        </list>
    </constructor-arg>
</bean>
```

3. **Use Spring-managed SessionFactory**
```xml
<bean id="hibernateSessionFactory" class="org.springframework.orm.hibernate3.LocalSessionFactoryBean">
    <property name="mappingResources"><ref bean="hbmList"/></property>
    <property name="hibernateProperties"><ref bean="hibernateProperties"/></property>
</bean>
```

4. **Disable query cache**
```xml
<property name="cacheQueries"><value>false</value></property>
```

5. **Use C3P0 for connection pooling**
```properties
hibernate.c3p0.min_size=0
hibernate.c3p0.max_size=1
hibernate.c3p0.timeout=1800
```

### ❌ DON'T

1. **Don't use hibernate.cfg.xml**
```xml
<!-- DON'T - Not used in this project -->
<hibernate-configuration>
    <session-factory>
        <property name="connection.url">...</property>
    </session-factory>
</hibernate-configuration>
```

2. **Don't use JPA persistence.xml**
```xml
<!-- DON'T -->
<persistence>
    <persistence-unit name="myPU">
        ...
    </persistence-unit>
</persistence>
```

3. **Don't enable hbm2ddl.auto in production**
```properties
# DON'T in production
hibernate.hbm2ddl.auto=update
hibernate.hbm2ddl.auto=create
hibernate.hbm2ddl.auto=create-drop
```

4. **Don't use annotation-based mapping**
```java
// DON'T - Even though hibernate-annotations.jar exists in lib
@Entity
@Table(name="T_DLA_WEB_BOARD")
public class WebBoard { }
```

5. **Don't configure SessionFactory outside Spring**
```java
// DON'T
Configuration cfg = new Configuration();
cfg.configure("hibernate.cfg.xml");
SessionFactory sf = cfg.buildSessionFactory();
```

---

## Template: Adding New Module's Hibernate Configuration

### Step 1: Create HBM File

สร้าง `/src/newmodule.hbm.xml`:

```xml
<?xml version="1.0"?>
<!DOCTYPE hibernate-mapping
  PUBLIC "-//Hibernate/Hibernate Mapping DTD//EN"
  "http://hibernate.sourceforge.net/hibernate-mapping-3.0.dtd">

<hibernate-mapping package="com.depthfirst.project.newmodule.domain">
    <class name="NewEntity" table="T_NEW_ENTITY" batch-size="10">
        <id name="id" type="long" unsaved-value="0">
            <column name="ENTITY_ID" not-null="true"/>
            <generator class="com.depthfirst.framework.hibernate.AutoSequenceIdentifierGenerator"/>
        </id>
        <timestamp name="lastUpdDate" column="LAST_UPD_DATE" />
        <property name="name" column="ENTITY_NAME" length="200" not-null="true" />
        <property name="isActive" column="IS_ACTIVE" length="1" not-null="true" />
    </class>
</hibernate-mapping>
```

### Step 2: Register in hbmList

```xml
<bean id="hbmList" class="java.util.ArrayList">
    <constructor-arg index="0">
        <list>
            <value>ums.hbm.xml</value>
            <value>lookup.hbm.xml</value>
            <value>newmodule.hbm.xml</value>  <!-- เพิ่มบรรทัดนี้ -->
        </list>
    </constructor-arg>
</bean>
```

### Step 3: Restart Application

- SessionFactory จะ load HBM mapping ใหม่ตอน startup
- AutoSequenceIdentifierGenerator จะสร้าง Oracle sequence อัตโนมัติ

---

## Summary

### Configuration Pattern
```
hibernate.properties → PropertiesFactoryBean → LocalSessionFactoryBean → HibernateTemplate
                                                        │
                                                hbmList (ArrayList) → *.hbm.xml files
```

### Key Settings
- ✅ `org.hibernate.dialect.OracleDialect` (Oracle support)
- ✅ C3P0 connection pool
- ✅ JavaMelody JDBC monitoring wrapper
- ✅ Spring `LocalSessionFactoryBean` (NOT hibernate.cfg.xml)
- ✅ `cacheQueries=false`
- ✅ `hbm2ddl.auto` disabled
- ✅ `show_sql` disabled (use log4j instead)

### File Locations
```
/WebContent/WEB-INF/hibernate.properties    ← Connection + dialect + C3P0
/WebContent/WEB-INF/applicationContext.xml   ← SessionFactory + Template + Transaction
/src/ums.hbm.xml                             ← User Management entities
/src/lookup.hbm.xml                          ← Lookup entity
/src/dla.hbm.xml                             ← Project entities
/src/log4j.properties                        ← Hibernate logging
```
