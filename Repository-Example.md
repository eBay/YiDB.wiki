## Repository

````
git clone git@github.scm.corp.ebay.com:cloud-cms/cms.open.git to see the scripts behind all the examples on this site.
````

## Query repositories

Use following query to list all repositories in CMS.

````
GET /repositories
````

## Create a repositories

Create a repository in CMS.

````
POST /repositories             
{
    "repositoryName" : "repo1"
}
````

## Query given repository

Use following query to list given repository in CMS.

````
GET /repositories/cmsdb
````