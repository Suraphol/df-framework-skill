---
name: df-hibernate-mapping
description: >
  Hibernate 3.x HBM XML mapping patterns for DF Framework.
  Use when creating or modifying entity-to-table mappings, configuring
  AutoSequenceIdentifierGenerator, many-to-one/one-to-many relationships,
  composite unique keys, and database naming conventions (TM_*/T_*).
user-invocable: false
---

# DF Framework - Hibernate Mapping Skill

## Overview

**Hibernate Mapping** ใช้ XML-based configuration (Hibernate 3.x HBM files) ไม่ใช่ annotations

**Location:** `/src/*.hbm.xml`

---

## Real Pattern from dla.hbm.xml

**Location:** `/src/dla.hbm.xml`

```xml
<?xml version="1.0"?>
<!DOCTYPE hibernate-mapping PUBLIC
    "-//Hibernate/Hibernate Mapping DTD//EN"
    "http://hibernate.sourceforge.net/hibernate-mapping-3.0.dtd">

<hibernate-mapping package="com.depthfirst.project.dla.domain">

    <!-- Region Master Table -->
    <class name="Region" table="TM_REGION" batch-size="10">
        <id name="id" type="long" unsaved-value="0">
            <column name="REGION_ID" not-null="true"/>
            <generator class="com.depthfirst.framework.hibernate.AutoSequenceIdentifierGenerator" />
        </id>
        <property name="name" column="REGION_NAME" length="100" unique="true" />

        <!-- One-to-Many Set -->
        <set name="provinceSet" table="TM_PROVINCE" order-by="PROVINCE_NAME" inverse="true">
            <key column="REGION_ID" />
            <one-to-many class="Province" />
        </set>
    </class>

    <!-- Province Master Table -->
    <class name="Province" table="TM_PROVINCE" batch-size="10">
        <id name="id" type="long" unsaved-value="0">
            <column name="PROVINCE_ID" not-null="true"/>
            <generator class="com.depthfirst.framework.hibernate.AutoSequenceIdentifierGenerator" />
        </id>
        <property name="name" column="PROVINCE_NAME" length="20" unique="true" />
        <property name="code" column="PROVINCE_CODE" length="5" />
        <property name="lat" column="LAT" />
        <property name="lon" column="LNG" />

        <!-- Many-to-One -->
        <many-to-one name="region" column="REGION_ID" class="Region" />
    </class>

    <!-- Amphur (District) with Composite Unique Key -->
    <class name="Amphur" table="TM_AMPHUR" batch-size="10">
        <id name="id" type="long" unsaved-value="0">
            <column name="AMPHUR_ID" not-null="true"/>
            <generator class="com.depthfirst.framework.hibernate.AutoSequenceIdentifierGenerator" />
        </id>

        <!-- Composite unique key: province + name -->
        <many-to-one name="province" column="PROVINCE_ID" class="Province"
                     unique-key="provinceAmphur" />
        <property name="name" column="AMPHUR_NAME" length="50"
                  unique-key="provinceAmphur" />

        <property name="code" column="AMPHUR_CODE" length="5" />
        <property name="lat" column="LAT" />
        <property name="lon" column="LNG" />
    </class>

    <!-- Organization Master Table -->
    <class name="DlaOrg" table="TM_ORGINFO" batch-size="10">
        <id name="id" type="long" unsaved-value="0">
            <column name="ORG_ID" not-null="true"/>
            <generator class="com.depthfirst.framework.hibernate.AutoSequenceIdentifierGenerator" />
        </id>

        <many-to-one name="amphur" column="AMPHUR_CODE" class="Amphur" />

        <property name="code" column="ORG_CODE" length="7" unique="true" />
        <property name="name" column="ORG_NAME" length="255" />
        <property name="type" column="ORG_TYPE" length="1" />
        <property name="size" column="ORG_SIZE" length="1" />

        <!-- Flexible note fields -->
        <property name="note1" column="DATA_STEP" length="1" />
        <property name="note2" column="DATA_STEP_DATE" length="10" />
        <property name="note3" column="IS_ACTIVE" length="5" />
    </class>

</hibernate-mapping>
```

---

## Key Components

### 1. ID Generation (ALWAYS use AutoSequenceIdentifierGenerator)

```xml
<id name="id" type="long" unsaved-value="0">
    <column name="REGION_ID" not-null="true"/>
    <generator class="com.depthfirst.framework.hibernate.AutoSequenceIdentifierGenerator" />
</id>
```

### 2. Simple Properties

```xml
<property name="name" column="PROVINCE_NAME" length="100" unique="true" />
<property name="code" column="PROVINCE_CODE" length="5" />
```

### 3. Many-to-One Relationships

```xml
<many-to-one name="province" column="PROVINCE_ID" class="Province" />
```

### 4. One-to-Many (Set with ordering)

```xml
<set name="provinceSet" table="TM_PROVINCE" order-by="PROVINCE_NAME" inverse="true">
    <key column="REGION_ID" />
    <one-to-many class="Province" />
</set>
```

### 5. Composite Unique Key

```xml
<many-to-one name="province" column="PROVINCE_ID" class="Province"
             unique-key="provinceAmphur" />
<property name="name" column="AMPHUR_NAME" length="50"
          unique-key="provinceAmphur" />
```

---

## Database Naming Conventions

| Type | Pattern | Example |
|------|---------|---------|
| Master Tables | `TM_{ENTITY}` | TM_PROVINCE, TM_AMPHUR |
| Transaction Tables | `T_{MODULE}_{ENTITY}` | T_DLA_WEB_BOARD |
| Primary Key | `{ENTITY}_ID` | PROVINCE_ID, AMPHUR_ID |
| Foreign Key | `{REF_ENTITY}_ID` | REGION_ID, PROVINCE_ID |
| Properties | `{PROPERTY}` | PROVINCE_NAME, ORG_CODE |

---

## DO and DON'T

### ✅ DO

1. **Use AutoSequenceIdentifierGenerator**
```xml
<generator class="com.depthfirst.framework.hibernate.AutoSequenceIdentifierGenerator" />
```

2. **Set batch-size**
```xml
<class name="Province" table="TM_PROVINCE" batch-size="10">
```

3. **Use inverse="true" for one-to-many**
```xml
<set name="provinceSet" inverse="true">
```

### ❌ DON'T

1. **Don't use annotations**
```java
// DON'T
@Entity
@Table(name="TM_PROVINCE")
```

2. **Don't use other generators**
```xml
<!-- DON'T -->
<generator class="native" />
<generator class="sequence" />
```

---

## Summary

- ✅ XML-based HBM files (NOT annotations)
- ✅ Use AutoSequenceIdentifierGenerator
- ✅ batch-size="10" for performance
- ✅ Table naming: TM_* (master), T_{MODULE}_* (transaction)
- ✅ Column naming: {ENTITY}_ID for keys
