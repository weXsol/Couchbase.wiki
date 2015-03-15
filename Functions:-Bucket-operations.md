## Bucket operations

### insert-bucket 

```xquery
couchbase:insert-bucket($clusterId as xs:string, $bucket as xs:string?, 
$username as xs:string, $password as xs:string, $parameters as map?) 
as xs:boolean
```
Create new bucket in database. The supported parameters in the map are defined in the [Java Driver](http://docs.couchbase.com/sdk-api/couchbase-java-client-2.1.1/com/couchbase/client/java/cluster/BucketSettings.html):

Parameter | Type | Allowed values
----------|--------| -------
enableFlush | boolean
indexReplicas | boolean
password | string
port | int
quota | int
replicas | int
type | string | "couchbase" or "memcached"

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
