# System Management
````
git clone https://github.com/eBay/YiDB.git to see the scripts behind all the examples on this site.
````

## List monitors

Query cms system monitors.

````
GET /monitors
````

## Query system monitor

Query system monitor with the given name.

````
GET /monitors/latencyRead_1m
````

## Query system state

Query current system state.

````
GET /states
````

## Set system state

Set the system state.

````
PUT /states
 
{
    "state": "normal"
}
````

## Get configuration

Get system level configurations.

````
GET /config
````

## Set configuration

Set system level configurations.

````
PUT /states
 
{
    "SysAllowFullTableScan":true
 
}
````

## List all service status

Query all service status of YiDB.

````
GET /services
````

## Query given service status

Query the status of the given service.

````
GET /services/healthyService
````

## Set service status

Set the service status of the YiDB server.

````
PUT /services/healthyService
 
{
    "healthyService": "running"
}
````