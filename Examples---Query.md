## Query Examples

### Match Filter
1, Query the entities under the condition of {query}=ApplicationService.
````
GET repositories/cmsdb/branches/main/query/ApplicationService
````

2, Query the entities under the condition of {query}=ApplicationService[@label="srp-app"].
````
GET repositories/cmsdb/branches/main/query/ApplicationService[@label="srp-app"]
````

3, Query the entities under the condition of {query}=ServiceInstance[@domain =~ "ebay.*" and @activeManifestDiff = false].
````
GET repositories/cmsdb/branches/main/query/ServiceInstance[@domain =~ "ebay.*" and @activeManifestDiff = false]
````

### Attribute Projection
1, Query the entities under the condition of {query}=ApplicationService[@label="srp-app"]{*}.
````
GET repositories/cmsdb/branches/main/query/ApplicationService[@label="srp-app"]{*}
````

2, Query the entities under condition of {query}=ApplicationService[@label="srp-app"]{@label, @activeManifestDiff, @updateStrategies}.
````
GET repositories/cmsdb/branches/main/query/ApplicationService[@label="srp-app"]{@label, @activeManifestRef, @updateStrategies}
````

### Relationship Join
1, Query the entities under the condition of {query}=ApplicationService[@label = "srp-app"]{*}.serviceInstances[@resourceId = "si-resourceId-03"]{*}.runsOn[@healthState = "healthy"]{*}.
````
GET repositories/cmsdb/branches/main/query/ApplicationService[@label = "srp-app"]{*}.serviceInstances[@resourceId = "si-resourceId-03"]{*}.runsOn[@healthState = "healthy"]{*}
````

### Pagination
1, Query the entities under the condition of {query}=ServiceInstance[@resourceId =~ "si-resourceId.*" and @activeManifestDiff = false] .
````
GET repositories/cmsdb/branches/main/query/ServiceInstance[@resourceId =~ "si-resourceId.*" and @activeManifestDiff = false]?mode=uri&limit=10&paginationMode=ID_BASED
````

### Aggregation
1, Aggregate query for the entities count in different status: ServiceInstance<@healthStatus>{ @activeManifestDiff, $count() } .
````
GET repositories/cmsdb/branches/main/query/ServiceInstance<@activeManifestDiff>{ @activeManifestDiff, $count() }
````

### Left Outer Join
1, Query the entities under the condition of {query}=Rack[@resourceId="LVS:LVS01:01-400:16:05"]+.assets[@assetType="Server"]{@resourceId,@assetType,@healthState,@healthState._lastmodified,@manufacturer,@locationCode}.asset!AssetServer{*}. 
````
GET repositories/cmsdb/branches/main/query/Rack[@resourceId="LVS:LVS01:01-400:16:05"]+.assets[@assetType="Server"]{@resourceId,@assetType,@healthState,@healthState._lastmodified,@manufacturer,@locationCode}.asset!AssetServer{*}
````

2, Comparing with inner join {query}=Rack[@resourceId="LVS:LVS01:01-400:16:05"].assets[@assetType="Server"]{@resourceId,@assetType,@healthState,@healthState._lastmodified,@manufacturer,@locationCode}.asset!AssetServer{*}. 
````
GET repositories/cmsdb/branches/main/query/Rack[@resourceId="LVS:LVS01:01-400:16:05"].assets[@assetType="Server"]{@resourceId,@assetType,@healthState,@healthState._lastmodified,@manufacturer,@locationCode}.asset!AssetServer{*}
````

### Reverse Relationship Join
1, Query the given networkcontroller of AssetServer, and fetch its subnet information. This is compound queries used in resource searching. Left query is also used: 
````
GET repositories/cmsdb/branches/main/query/AssetServer.networkControllers[@resourceId="005056B603F8"].port.networkPorts!Vlan.subnets{*}+.(gateway{*}&&broadcast{*})
````

### Sub query
1, Get subnets for a given network device: 
````
GET repositories/cmsdb/branches/main/query/BridgeGroup[@networkDevices=& NetworkDevice[@asset =& Asset[@resourceId="ASSET00225292"]]].vlans{@subnets}.subnets{*}
````

### Set query
1, Get the application service information, with its detailed service instance, and update strategy: 
````
GET repositories/cmsdb/branches/main/query/ApplicationService{*}.(serviceInstances[@resourceId=~"si-resourceId.*"]{*} && updateStrategies{*})
````

Note:
If you want to paste your query string in a browser or something like that, please remember to ENCODE it first.
query string after encode
Server%5B%40status%3D%22Validated%22%5D.asset%7B*%7D.rack%5B%40name%3D%22F2%22%5D
