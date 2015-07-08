### insert-bucket 

```xquery
couchbase:insert-bucket($clusterId as xs:string, $bucket as xs:string?, 
$username as xs:string, $password as xs:string, $parameters as map?) 
as xs:boolean
```
Create new bucket in database. The supported parameters in the map are defined by the setter methods in the [Java Driver](http://docs.couchbase.com/sdk-api/couchbase-java-client-2.1.1/com/couchbase/client/java/cluster/BucketSettings.html):

Parameter | Type | Allowed values
----------|--------| -------
enableFlush | xs:boolean
indexReplicas | xs:boolean
password | xs:string
port | xs:integer
quota | xs:integer
replicas | xs:integer
type | xs:string | "couchbase" or "memcached"

### remove-bucket

```xquery
couchbase:remove-bucket($clusterId as xs:string, $bucket as xs:string?, 
$username as xs:string, $password as xs:string) as xs:boolean
```
Remove bucket from database.

### list-buckets

```xquery
couchbase:list-buckets($clusterId as xs:string, $username as xs:string, 
$password as xs:string) as xs:string*
```
Get names of all buckets.

### Example
For some examples see the [unit tests](https://github.com/dizzzz/Couchbase/blob/master/java/test/src/org/exist/couchbase/test/xquery/bucket.xql)