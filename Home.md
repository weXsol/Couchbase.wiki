# Implemented functions 20150303

## Manage connections

```xquery
couchbase:close($clusterId as xs:string) as empty()
```

```xquery
couchbase:connect($connection as xs:string) as xs:string
```

```xquery
couchbase:list-cluster-ids() as xs:string*
```

## Bucket operations

```xquery
couchbase:list-buckets($clusterId as xs:string, $username as xs:string, 
$password as xs:string) as xs:string*
```

```xquery
couchbase:insert-bucket($clusterId as xs:string, $bucket as xs:string?, 
$username as xs:string, $password as xs:string, $parameters as map?) 
as xsb:boolean
```

```xquery
couchbase:remove-bucket($clusterId as xs:string, $bucket as xs:string?, 
$username as xs:string, $password as xs:string) as xs:boolean
```

## Document operations

```xquery
couchbase:get($clusterId as xs:string, $bucket as xs:string?, 
$documentName as xs:string) as xs:string?
```

```xquery
couchbase:insert($clusterId as xs:string, $bucket as xs:string?, 
$documentName as xs:string, $payload as xs:string) as empty()
```

```xquery
couchbase:remove($clusterId as xs:string, $bucket as xs:string?, 
$documentName as xs:string) as xs:string?
```

```xquery
couchbase:upsert($clusterId as xs:string, $bucket as xs:string?, 
$documentName as xs:string, $payload as xs:string) as empty()
```

## Query

```xquery
couchbase:query($clusterId as xs:string, $bucket as xs:string?, 
$design as xs:string, $view as xs:string, $parameters as map?) 
as xs:string*
```