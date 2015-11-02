Starting with XQuery3.1, the language natively supports JSON. In the extension functions the json stucture is provided as a, xquery `map(*)`; 

From a string, this `map(*)` can be created as follows:

```xquery
let $json := '{"user": "bob", "id": 10, "valid": true}'
let $user := parse-json($json)
return
    $user?id
```

the JSON can be serialized with:

```xquery
let $json := serialize($user, 
        <output:serialization-parameters>
            <output:method>json</output:method>
        </output:serialization-parameters>)
```

> note: in a JSON object the order of the name/value pairs are **unordered** !