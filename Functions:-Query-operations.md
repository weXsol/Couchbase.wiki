### query 

```xquery
couchbase:query($clusterId as xs:string, $bucket as xs:string?, 
$design as xs:string, $view as xs:string, $parameters as map(*)?) 
as map(*)*
```
Execute a [View Query](http://docs.couchbase.com/admin/admin/Views/views-querying.html) in the database. The supported parameters in the map are defined by the setter methods in the [Java Driver](http://docs.couchbase.com/sdk-api/couchbase-java-client-2.1.1/com/couchbase/client/java/view/ViewQuery.html):

Parameter | Value type
----------|-----------
debug | xs:boolean
descending | xs:boolean
development | xs:boolean
endkey | xs:string
endkey_docid | xs:string
group | xs:boolean
group_level | xs:integer
inclusive_end | xs:boolean
key | xs:string
limit | xs:integer
reduce | xs:boolean
skip | xs:integer
startkey | xs:string
startkey_docid | xs:string

### Examples
For some examples see the [unit tests](https://github.com/dizzzz/Couchbase/blob/master/java/test/src/org/exist/couchbase/test/xquery/query.xql)