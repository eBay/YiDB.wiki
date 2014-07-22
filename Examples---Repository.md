## Repository

````
git clone https://github.com/eBay/YiDB.git to see the scripts behind all the examples on this site.
````

## Query repositories

Use following query to list all repositories in YiDB.

````
GET /repositories
````

## Create a repositories

Create a repository in YiDB.

````
POST /repositories             
{
    "repositoryName" : "repo1"
}
````

## Query given repository

Use following query to list given repository in YiDB.

````
GET /repositories/cmsdb
````