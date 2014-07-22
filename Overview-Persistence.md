# 1. Overview

The persistence service provides CRUD API for the runtime entity of metadata. The entity can be flat-structure or embedded-structure that conformed to the metadata definition. Besides the basic functionality, it also supports some advanced features: version based optimistic locking, audit tracing, reference integrity, security access control of data, branching and advanced data browser.

# 2. Entity Data Model

Each entity contains internal fields which are used by YiDB for management.

| attribute | mongo datatype | default | comments |
| -------------| -------------| -----:| -----| 
| _oid | string |  | entity internal ObjectID | 
| _type | string |  | entity's metadata type | 
| _branch | string |  |  name of the branch entity belongs to | 
| _version | integer |  | entity version. It is increased each time the entity is updated. | 
| _createtime | date |  | create time of entity | 
| _lastmodified | date |  | time of the last modify operation | 
| _status | string |  | entity status: "active", "deleted" | 
| _comment | string |  | entity internal ObjectID | 
| _user | string |  | user name | 
| _modifier | string |  | the modifier of the last modification | 
| _creator | string |  | the creator of entity | 
| _hostentity | string |  | the host path of an inner entity | 
| _metaversion | string |  | metadata version that the entity belongs to | 
| _deleteflag | string |  | entity is deleted |

# 3. Entity Operation

YiDB supports the following entity-level operations.

### 3.1. Create
````
POST /repositories/<repository name>/branches/main/B   
{
   B's body   
}
````


### 3.2. Modify
````
POST /repositories/<repository name>/branches/main/B<b-oid>
{
   B's body
}
````

### 3.3. Replace
````
PUT /repositories/<repository name>/branches/main/B<b-oid>
{
   B's body
}
````

### 3.4. Delete
````
DELETE /repositories/<repository name>/branches/main/B<b-oid>
````

### 3.5. Push values to Array Field
````
POST /repositories/<repository name>/branches/main/B<b-oid>/B<field name>/actions/push
{
   "value1",
   "value2"
}
````

### 3.6. Pull values from Array Field
````
POST /repositories/<repository name>/branches/main/B<b-oid>/B<field name>/actions/pull
{
   "value1",
   "value2"
}
````

### 3.7. Delete Field
````
Delete /repositories/<repository name>/branches/main/B<b-oid>/B<field name>
````

### 3.8. Batch Create
````
POST /repositories/<repository name>/branches/main/entities
[
   { A's body },
   { B's body },
   { C's body }
]
````

### 3.9. Batch Modify
````
PUT /repositories/<repository name>/branches/main/entities
[
   { A's body },
   { B's body },
   { C's body }
]
````

### 3.10. Batch Delete
````
Delete /repositories/<repository name>/branches/main/entities
[
  { "oid": <oid-1>, "type": <type-1> },
  { "oid": <oid-2>, "type": <type-2> },
  { "oid": <oid-3>, "type": <type-3> }
]
````