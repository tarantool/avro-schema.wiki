We need at least two alters in those procedures:
1. Add nullability feature
2. Support service fields

## Current state


## Add nullability feature


## Code to repeat output
```
local avro = require('avro_schema')
local json = require('json')
local model = [[
 {
    "type": "record*",
    "name": "X",
    "fields":[
        {"name": "x1", "type":"string*"},
        {"name": "x2", "type": {
            "type":"record",
            "name": "Y",
            "fields": [
                {"name":"y1", "type": "string*"},
                {"name":"y2", "type": "long*"}]}},
        {"name": "x3", "type": {
            "type":"record*",
            "name": "Z",
            "fields": [
                {"name":"z1", "type": "string*"},
                {"name":"z2", "type": "long*"}]}},
        {"name": "x4", "type": [
            "int",
            "string*"
        ]},
        {"name": "x5", "type": {
            "type": "array", "items": "int*"}
        },
        {"name": "x6", "type": {
            "type": "map", "values": "float"}
        },
        {"name": "x7", "type": {
            "type": "fixed", "name":"W", "size":5}}
    ]
}
 ]]

local schema = json.decode(model)
local ok, handle = avro.create(schema)
local types = avro.get_types(handle)
print("types", json.encode(types))
local names = avro.get_names(handle)
print("names", json.encode(names))
```