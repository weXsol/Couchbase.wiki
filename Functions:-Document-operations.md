## Document operations

### get 

```xquery
couchbase:get($clusterId as xs:string, $bucket as xs:string?, 
$documentName as xs:string) as xs:string?
```
Retrieve document from bucket.

### insert

```xquery
couchbase:insert($clusterId as xs:string, $bucket as xs:string?, 
$documentName as xs:string, $payload as xs:string) as empty()
```
Insert JSON formatted document into bucket.

### remove

```xquery
couchbase:remove($clusterId as xs:string, $bucket as xs:string?, 
$documentName as xs:string) as xs:string?
```
Remove document from bucket.

### upsert

```xquery
couchbase:upsert($clusterId as xs:string, $bucket as xs:string?, 
$documentName as xs:string, $payload as xs:string) as empty()
```
Update document or Insert document when not existent yet in bucket.