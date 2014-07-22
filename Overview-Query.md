# 1. Overview

The query service provides an imperative style query language that defines the traversal path of graph/tree data model. The query language supports Boolean filter, attribute selection and implicit join that will extract a tree result from graph data set. For example, ApplicationService[@name = "comp-iq"].groups[@name = "columns"].groups[@name = "col1"].serviceInstances will return service instances under column 1 of comp-iq application. The query language also provides SQL like utilities such as sort, limit, skip, hint, explain and etc.

# 2. Query Language

### 2.1. Query Syntax
     <query>  ::= <anchor-type> <group-by> <match-filter> <output-projection> { "." <relation-attribute> <group-by> <match-filter> <output-projection> } 
     <anchor-type>  ::= <!-- matches any type defined in the metadata. serves as an anchor point for the query -->
     <match-filter>  ::= “[” <expression> “]” <!-- filters out match objects immediately preceding filter.  see Filter Operators below for syntax -->
     <group-by>  ::= “<” <attributelist> “>” <!-- the groupby list -->
     < output-projection>  ::= "{" "*" | <attribute> {"," <attribute> } "}" <!-- attribute list -->
     <attribute>  ::= "@" <identifier> <!-- attribute name -->
     <relation-attribute>  ::= <!-- relationship attribute name on object. must be a relational attribute -->
     <expression>  ::= <!-- Boolean expression and attribute expression -->

### 2.2. Filter Operators
|Operators | Description |	Examples|
| -------------|-------------| -----|
|= != < > <= >=	|comparison	|[@name = "foo"]|
|=~	|regex match	|[@name =~ "^s.*"]|
|in	|List membership	|[@versions in (“1.0”, “1.1”)]|
|and or	|Boolean	|[(@name = "foo") and (@healthStatus = "healthy")]|
|exists	|attribute existance	|[exists @label]|
|not|	Boolean	|[not (@versions in (“1.0”, “1.1”))]|

### 2.3. Parameters
|Name	|Description	|Supported Value	|Mandatory	|Default Value|	Example|
| -------------|-------------| -----| -----| -----|-----|
| skip | An array of numbers which indicats the records to be skipped, used for pagination |  | no | 0 | skip=10,10 | 
| limit | An array of max number of records to be get from backed database |  | no | 1000 | limit=50,20 | 
| sortOn | properties to sort on the result |  | no | null | sortOn=type, resourceId | 
| sortOrder | sorting ascending or descending |asc;desc | no | asc | sortOrder=asc,desc | 
| hint | hint the query result | | no | null | hint=1 | 
| allowFullTableScan |  | true;false | no | false | allowFullTableScan=true | 
| maxFetch | A number of the max fetch size when query database. This size ONLY affects the sub query. |  | no | null | maxFetch=1000 | 
| mode |  | uri;normal;count |  | uri | mode=uri | 
| explain | Show query explanation or not | true;false | no | false | explain=true | 

### 2.4. Query Pagination

Basically, YiDB query is built on backend database query result. Since YiDB doesn't control the low-level data storage. For join query, the join data must be fetched and present in memory. YiDB query support two different mode: SKIP_BASED and ID_BASED. The reason to support two kinds of pagination comes from practice of the traditional database queries. These two mode of query is controlled by "paginationMode" query parameter, and both of them would return an "pagination" json section as connecting between two pages.
  
|Mode	|Structure	|Description|
| -------------|-------------| -----|
|SKIP_BASED	|skip/limit number (array for multiple class join), hint, maxFetch(sub query only), sortOn, sortOrder|	Typical concept of skip for large result. For single metaclass query, the skip simple means ignore # of entities which match the query. For joined queries, the skip/limit are overridden and extended to be arrays of numbers, which means the specific skip/limit on each joined metaclases. This extended array skip/limit pagination has fundamental difference for the traditional pagination. It's affect on query are determined by query executed order, means it's highly depended on the query planner. This is an exposure of YiDB internal mechanism, the detailed description stated in below section.|
|ID_BASED	|cursor value (a json representation for single metaclass query, OR an array of object id for joined query), hint, maxFetch(sub query only), sortOn, sortOrder|	erridden and extended to be arrays of numbers, which means the specific skip/limit on each joined metaclases. This extended array skip/limit pagination has fundamental difference for the traditional pagination. It's affect on query are determined by query executed order, means it's highly depended on the query planner. This is an exposure of YiDB internal mechanism, the detailed description stated in below section.|

### 2.5. Aggregation

Aggregations are operations that process data records and return computed results. YiDB provides a rich set of aggregation operations that examine and perform calculations on the data sets. Aggregations can be used in match-fitler expression and output-projections.

For example,
ServiceInstance<@activeManifestDiff>[ $count() > 1] { @activeManifestDiff, $sum(@_pversion), $avg(@_version), $count() }

|Operators |	Description|
| -------------|-------------|
|$count|	Returns the count of the objects in a group.|
|$avg|	Returns an average of all the values in a group.|
|$max|	Returns the highest value in a group.|
|$min|	Returns the lowest value in a group.|
|$sum|	Returns the sum of all the values in a group.|