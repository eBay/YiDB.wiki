## Metadata
````
git clone https://github.com/eBay/YiDB.git to see the scripts behind all the examples on this site.
````

## List metadatas in given repository

YiDB provides URI to list all metadatas in a given repsitory. For example, to list all metadata in "cmsdb" repository, use follwing URI.

````
GET /repositories/cmsdb/metadata
````

Create metadata in repositories

create a metadata in the given repository.

````
POST /repositories/cmsdb/metadata
 
{
    "name": "ApplicationService1",
    "repository":"cmsdb",
    "pluralName": "ApplicationService1s",
     "fields": {
        "manifestversion": {
            "name": "manifestversion",
            "dataType": "string",
            "defaultValue": "manifest-1.0"
        },
        "applicationId": {
            "name": "applicationId",
            "dataType": "string",
            "mandatory": true
        }
    }
}
````

## Query given metadata

Query given metadata on given repository.

````
GET /repositories/cmsdb/metadata/ApplicationService
````

## Update metadata

Update a metadata class.

````
POST /repositories/cmsdb/metadata/ApplicationService1
 
{
    "name": "ApplicationService1",
    "repository":"cmsdb",
    "pluralName": "ApplicationService1s",
     "fields": {
        "manifestversion": {
            "name": "manifestversion",
            "dataType": "string",
            "defaultValue": "manifest-1.0"
        },
        "applicationId": {
            "name": "applicationId",
            "dataType": "string",
            "mandatory": true
        },
        "manifestversion1": {
            "name": "manifestversion1",
            "dataType": "string",
            "defaultValue": "manifest-1.0"
        }
    }
}
````

## Update metadata - expression on field

Update a metadata class, add meta field, and make the field value as a computed from a customzied expression.

````
POST /repositories/cmsdb/metadata/ServiceInstance
 
{
    "name": "ServiceInstace",
    "repository":"cmsdb",
    "pluralName": "ServiceInstances",
     "fields": {
        "newActiveManifestDiff": {
            "name": "newActiveManifestDiff",
            "dataType": "boolean",
            "expression": "function getDiff() {var ref = $activeManifestRef; var cur = $activeManifestCur;
    if(ref == null || ref == \"\" || ref == \"null\") {
        if(cur == \"null\" || cur == null || cur == \"\") {
            return false;
        };
        return true;
    };
    ref = ref[0];
    if(ref == null || ref == \"\" || ref == \"null\") {
        if(cur == \"null\" || cur == null || cur == \"\") {
            return false;
        };
        return true;
    };
    return ref != cur; }
    getDiff();"
 
        }
    }
}
````

## Query all indexes

Get all indexes on the given metaclass.

````
GET /repositories/cmsdb/metadata/ApplicationService/indexes
````

## Add an index

Add an index to the given metadata.

````
POST /repositories/cmsdb/metadata/ApplicationService/indexes
 
{
       "indexName": "appIdIndex",
       "keyList": ["appId"],
       "indexOptions": ["unique"]
}

"indexOPtions" includes
unique, sparse, hashed
They are mongo supported index type
````

## Delete index

Delete the given indexe from given metadata.

````
DELETE /repositories/cmsdb/metadata/ApplicationService/indexes/appIdIndex
````

## Define JS Expression

Define JS expression on metadata field.

1, Define a metadata contains JS expression

````
POST /repositories/cmsdb/metadata
{
    "name": "ResourceCapacity1",
    "repository": "cmsdb",
    "pluralName": "ResourceCapacity1s",
     "fields": {
        "total": {
            "mandatory": true,
            "dataType": "long",
            "defaultValue": 1,
            "cardinality": "One"   
        },
        "used": {
            "mandatory": true,
            "dataType": "long",
            "defaultValue": 0,
            "cardinality": "One"   
        },
        "reserved": {
            "mandatory": true,
            "dataType": "long",
            "defaultValue": 1,
            "cardinality": "One"   
        },
        "available": {
            "mandatory": false,
            "dataType": "long",
            "expression": "$total - $used - $reserved",
            "cardinality": "One"
        }
    }
}
````

2, Create an entity based on the above metadata.
````
POST /repositories/cmsdb/branches/main/ResourceCapacity1
{
    "_type": "ResourceCapacity1",
    "_branch": "main",
    "_oid": "expressionmetadatacreateoid",
    "total": 100,
    "used": 30,
    "reserved": 20
}
````

3, Get the created entity to check the value of the expression field should be 50 = 100 - 30 - 20.
````
GET /repositories/cmsdb/branches/main/ResourceCapacity1/{oid}
````

## Define CrossRepository Relationship

Define CrossRepository Relationship on metadata field.

1, Create new repository "cross_repo_test"
````
POST /repositories
{
    "repositoryName": "cross_repo_test"
}
````

2, Create a new entity of "ApplicationService" type on "cmsdb" repository
````
POST /repositories/cmsdb/branches/main/ApplicationService
{
    "_type": "ApplicationService",
    "_oid": "applicationServiceRefOid",
    "archTier": "app",
    "architecture": "r1",
    "nugget": "srp",
    "name": "srp-app:Raptor-10",
    "activeManifestDiff": true,
    "label": "srp-app-10",
    "activeManifestRef": [
           "manifest-2.0"
    ],
    "activeManifestCur": "manifest-1.0"
}
````

3, Create a metadata which has a reference to other metadata in the other repository.
````
POST /repositories/cross_repo_test/metadata
{
    "name": "RefApplicationService",
    "pluralName": "RefApplicationServices",
    "repository": "cross_repo_test",
    "fields": {
        "raptorApplicationService": {
            "name": "raptorApplicationService",
            "dataType": "relationship",
            "relationType": "CrossRepository",
            "refRepository": "cmsdb",
            "refDataType": "ApplicationService",
            "cardinality": "Many"
        }
    }
}
````

4, Create an entity based on the created metadata. 
````
POST /repositories/cross_repo_test/branches/main/RefApplicationService
{
    "_type": "RefApplicationService",
    "repository": "cross_repo_test",
    "_oid": "crossrepositoryoid",
    "raptorApplicationService": [{
        "_oid":"applicationServiceRefOid",
        "_type":"ApplicationService"
    }]
}
````

5, Get the created entity to check CrossRepository reference value.
````
GET /repositories/cross_repo_test/branches/main/RefApplicationService/{oid}
````

## Define Inner Relationship

Define Inner Relationship on metadata field.

1, Create an inner metadata. 
````
POST /repositories/cmsdb/metadata
{
    "name": "DoorLock",
    "pluralName": "DoorLocks",
    "repository": "cmsdb",
    "fields": {
        "name": {
            "name": "name",
            "dataType": "string",
            "cardinality": "One",
            "mandatory": false
        }
    },
    "embed": false,
    "inner": true
}
````

2, Create an outer metadata which has inner type reference. 
````
POST /repositories/cmsdb/metadata
{
    "name": "DoorTest",
    "pluralName": "DoorTests",
    "repository": "cmsdb",
    "fields": {
        "name": {
            "name": "name",
            "dataType": "string",
            "cardinality": "One",
            "mandatory": false
        },
        "lock": {
            "name": "lock",
            "dataType": "relationship",
            "cardinality": "Many",
            "mandatory": false,
            "refDataType": "DoorLock",
            "relationType": "Inner",
            "sourceDataType": "DoorTest"
        }
    }
}
````

3, Create an outer entity based on outer metadata. 
````
POST /repositories/cmsdb/branches/main/DoorTest
{
    "_type": "DoorTest"
    "_oid": "door4innertestoid",
    "name": "DoorForTest",
    "_branch": "main"
}
````

4, Create an inner entity based on inner metadata and attache to outer entity (DoorTest -> lock). 
````
POST /repositories/cmsdb/branches/main/DoorLock
{
    "_type": "DoorLock",
    "_oid": "lock4innertestoid",
    "name": "LockForTest",
    "_branch": "main"
}
````

5, Get the created outer entity and check the inner reference there. 
````
GET /repositories/cmsdb/branches/main/DoorTest/{oid}
````