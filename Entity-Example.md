## Entity
````
git clone git@github.scm.corp.ebay.com:cloud-cms/cms.open.git to see the scripts behind all the examples on this site.
````

## Query an Entity

Query all entities based on given metadata.

````
GET /repositories/cmsdb/branches/main/ApplicationService
````

## Create Entity

Create an entity based on given metadata.

````
POST /repositories/cmsdb/branches/main/ApplicationService
 
{
    "_type": "ApplicationService",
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

## Get Entity

Query an entity of the given metadata type.

````
GET /repositories/cmsdb/branches/main/ApplicationService/{oid}
````

## Create Entity - expression field

Create an entity based on given metadata, expression field value will be calculated when data is created/updated.

````
POST /repositories/cmsdb/branches/main/ServiceInstance
 
{
  "port": "8080",
  "_branch": "main",
  "manifestRef": ["manifest-5.0", "manifest-1.0"],
  "https": false,
  "_oid": "expressionmetadatacreateoid",
  "name": "srp-app:Raptor-expression-meta",
  "healthStatus": "up",
  "_type": "ServiceInstance",
  "activeManifestDiff": true,
  "activeManifestRef" : ["manifest-5.0"],
  "activeManifestCur" : "manifest-1.0"
}
````

## Get Entity -expression field

Query an entity of the given metadata type.

````
GET /repositories/cmsdb/branches/main/ServiceInstance/{oid}
````

## Modify an Entity

Modify an entity based on given oid.

````
POST /repositories/cmsdb/branches/main/ApplicationService/{oid}
 
{
  "archTier": "app",
  "architecture": "r1",
  "services": [
    {
      "_oid": "4fbb314fc681caf13e283a7a",
      "_type": "ServiceInstance"
    },
    {
      "_oid": "4fbb314fc681caf13e283a7c",
      "_type": "ServiceInstance"
    },
    {
      "_oid": "4fbb314fc681caf13e283a7e",
      "_type": "ServiceInstance"
    },
    {
      "_oid": "4fbb314fc681caf13e283a80",
      "_type": "ServiceInstance"
    },
    {
      "_oid": "4fbb314fc681caf13e283a82",
      "_type": "ServiceInstance"
    },
    {
      "_oid": "4fbb314fc681caf13e283a84",
      "_type": "ServiceInstance"
    },
    {
      "_oid": "4fbb314fc681caf13e283a86",
      "_type": "ServiceInstance"
    },
    {
      "_oid": "4fbb314fc681caf13e283a88",
      "_type": "ServiceInstance"
    },
    {
      "_oid": "4fbb314fc681caf13e283a8a",
      "_type": "ServiceInstance"
    },
    {
      "_oid": "4fbb314fc681caf13e283a8c",
      "_type": "ServiceInstance"
    }
  ]
}
````

## Modify Entity - expression field

Modify an entity based on given metadata, expression field value will be calculated when data is created/updated.

````
POST /repositories/cmsdb/branches/main/ServiceInsance/{oid}
 
{
  "port": "8080",
  "_branch": "main",
  "_oid": "expressionmetadatacreateoid",
  "_type": "ServiceInstance",
  "activeManifestCur" : "manifest-5.0",
  "activeManifestRef" : ["manifest-5.0"]
  }
}
````

## Replace an Entity

Replace an entity based on given oid.

````
PUT /repositories/cmsdb/branches/main/ApplicationService/{oid}
 
{
  "name": "srp-app:Raptor",
  "_version": 0,
  "archTier": "app",
  "architecture": "r1",
  "nugget": "srp",
  "activeManifestDiff": true,
  "label": "srp-app",
  "activeManifestRef": [
    "manifest-2.0"
  ],
  "activeManifestCur": "manifest-1.0",
  "updateStrategies": [
    {
      "_oid": "4fbb314fc681caf13e283a74",
      "_type": "UpdateStrategy"
    },
    {
      "_oid": "4fbb314fc681caf13e283a75",
      "_type": "UpdateStrategy"
    }
  ],
  "services": [
    {
      "_oid": "4fbb314fc681caf13e283a7a",
      "_type": "ServiceInstance"
    },
    {
      "_oid": "4fbb314fc681caf13e283a7c",
      "_type": "ServiceInstance"
    },
    {
      "_oid": "4fbb314fc681caf13e283a7e",
      "_type": "ServiceInstance"
    },
    {
      "_oid": "4fbb314fc681caf13e283a80",
      "_type": "ServiceInstance"
    },
    {
      "_oid": "4fbb314fc681caf13e283a82",
      "_type": "ServiceInstance"
    },
    {
      "_oid": "4fbb314fc681caf13e283a84",
      "_type": "ServiceInstance"
    },
    {
      "_oid": "4fbb314fc681caf13e283a86",
      "_type": "ServiceInstance"
    },
    {
      "_oid": "4fbb314fc681caf13e283a88",
      "_type": "ServiceInstance"
    },
    {
      "_oid": "4fbb314fc681caf13e283a8a",
      "_type": "ServiceInstance"
    },
    {
      "_oid": "4fbb314fc681caf13e283a8c",
      "_type": "ServiceInstance"
    }
  ]
}
````

## Delete an Entity

Delete an entity of the given metadata type.

````
DELETE /repositories/cmsdb/branches/main/ApplicationService/{oid}
````