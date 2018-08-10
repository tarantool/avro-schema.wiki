# Feature description

`get_names`, `get_types` feature provides information on the structure of a data flattened by a schema

Those two methods return Lua tables (arrays) of the same length as a flattened data array. An item at a position `x` describes what is stored at the flattened data at the position `x`.

* **get_names** — describes names (from a schema) of fields in a flattened data
* **get_types** — describes types of fields in a flattened data

**Notes**:
* Complex types (maps, arrays, nullable records, union) are not described recursively and represented as a string (as any other type).
* `get_names`, `get_types` can be called only for schemas of `record` type (`record` is a root object)

## API
`get_names`, `get_types` can be called in two ways:
* `avro_schema.get_names(handle, service_fields)` (`service_fields` should be passed explicitly)
* `compiled.get_names()` (`service_fields` are passed automatically) (`compiled` is the object returned by `avro_schema.compile`)

## get_names
A name of a field is constructed by joining a path in the schema to the field by `.` (**dotted notation**) (see examples below).

Return value description:
* **primitive_type, array, map** — name in the dotted notation
* **union** — takes two places: `<name>.$type$`, `<name>`
* **service_field** — `$service_field$`

## get_types

Return value description:
* **primitive_type, array, map** — just name of the type (`array`, `int`...)
* **union** — takes two places: `union_type`,`union_value`
* **service_field** — just name of the type
* **nullable type** — name of the type, folowed by `*`

## Examples

The schema:
```
local service_fields = {"string", "int"} 
local schame = json.decode([[
 {"type": "record", "name": "X", "fields":[
        {"name": "x1", "type":"string*"},
        {"name": "x2", "type": {
            "type":"record", "name": "Y", "fields": [
                {"name":"y1", "type": "string"},
                {"name":"y2", "type": "long"}]}},
        {"name": "x3", "type": {
            "type":"record*","name": "Z", "fields": [
                {"name":"z1", "type": "string*"},
                {"name":"z2", "type": "long*"}]}},
        {"name": "x4", "type": ["int", "string*" ]},
        {"name": "x5", "type": {"type": "array*", "items": "int*"}},
        {"name": "x6", "type": {"type": "map", "values": "float"}},
        {"name": "x7", "type": {"type": "fixed*", "name":"W", "size":5}}
    ]}
]]
local ok, handle = schema.create(get_names_types)
local service_fields = {"string", "int"}
local ok, compiled = schema.compile({handle, service_fields = service_fields})
```

get_names:
```
compiled.get_names()
-- result
    {"$service_field$", "$service_field$", "x1","x2.y1","x2.y2","x3",
        "x4.$type$", "x4","x5","x6","x7"},
```
get_types:
```
compiled.get_types()
-- result
    {"string", "int", "string*","string","long","record*",
        "union_type","union_value", "array*","map","fixed*"},
```