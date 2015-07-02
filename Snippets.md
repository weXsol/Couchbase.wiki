Using default demo data: list al design documents in `beersample`:

```xquery
xquery version "3.0";

import module namespace couchbase = "http://exist-db.org/couchbase/db" 
                at "java:org.exist.couchbase.xquery.CouchbaseModule";

let $clusterId := couchbase:connect("couchbase://localhost")
let $design := couchbase:list-design-documents($clusterId, "beer-sample")
let $close := couchbase:close($clusterId)

return $design
```