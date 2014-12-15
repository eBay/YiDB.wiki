# 1. Overview

YiDB is totally drievn by metadata model. The metadata model is based on object-oriented paradigm that can support graph/tree data model. The metadata can contain two types of field: attribute field define payload of entity and relationship field define relationship between entity. The metadata is extensible by inheritance: child metadata can inherit fields from parent metadata.

# 2. Metadata Data Model

## 2.1. Repository

Respository is a self-contained data collection under YiDB management. You can think it as database in mysql. YiDB supports multiple data repositories for desired data isolation.

Each repository has it's own metadata. It means the scope of metadata is repository.

We won't support data reference across the repository. If user want reference data across repository, he must implement it by himself. For example, define 2 fields "xxx_repository" and "xxx_oid".

Repository only have one "repositoryName" filed.

## 2.2. MetaClass

MetaClass defines a type of entities, each MetaClass has a name and it is globally unique. MetaClass can have multiple MetaFields.


| attribute        | mongo datatype           | default  | comments  |
| ------------- |-------------| -----| -----|
|_id | string |  |mongoDB internal ObjectID
|name | string |  |unique name
|pluralName | string |  |unique plural name, plural name can be null|
|parent | string |  |the parent metaclass. Any meta class can have only one parent. Fields in parent metaclasses will be inherit into this metaclass.
|description | string |  | 
|repository | string |  |repository name that it belong to
|lastModified | date | $now | 
|fields | Map |  |fields

## 2.3. MetaField

Field defines the attribute/relationship of a Class, Field name is unique within a Class.

### 2.3.1. Attribute Field
|attribute	|mongo datatype	|default	|mandatory	|comments|
| -------------|-------------| -----| -----| -----|-----|
| name | string |  | yes | name of this field |
| description | string |  |  | description of this field |
| <span>dataType</span> | string | &quot;string&quot; | yes | possible value &quot;string&quot;,&quot;integer&quot;,&quot;long&quot;,&quot;double&quot;,&quot;boolean&quot;,&quot;date&quot;,&quot;enumeration&quot;,  &quot;json&quot;, &quot;relationship&quot; |
| cardinality | string | &quot;one&quot; |  | &quot;one&quot;, &quot;many&quot; |
| defaultValue | as datatype |  |  |  |
| mandatory | boolean | false |  |  |
| enumValues | string[] |  |  | enum values |
| expression | string |  |  | js expression |
| validation | string |  |  | js to validate the field value | 

### 2.3.2. Relationship Field
|attribute|mongo datatype|default|mandatory|comments|
| -------------|-------------| -----| -----| -----|-----|
|name|string||yes|name of this field|
|dataType|string||yes|must be reference|
|cardinality|string|&quot;one&quot;||&quot;one&quot;, &quot;many&quot;|
|refDataType|string||yes|referenced metaclass name|
|relationType|string|&quot;Reference&quot;||&quot;Reference&quot;, &quot;Embedded&quot;: The embedded relationship will store the target object in the source object. For example, Interface is embedded in NodeServer.interfaces &quot;CrossRepository&quot;&quot;Inner&quot;: An inner class could not be created standalone. Its life-cycle is managed by its host class.YiDB should support cascading deletion when deleting host class object. E.g. The inner class objects should be deleted recursively.|
|consistencyType|string|Normal|yes|&quot;Normal&quot;, &quot;Strong&quot;:If a reference is Strong reference, YiDB server will do dataintegrity check while creating/updating ordeleting runtime data.|

