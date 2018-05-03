We need at least two alters in those procedures:
1. Add nullability feature
2. Support service fields

## Current state
Test schema:
```
 {"type": "record*", "name": "X", "fields":[
        {"name": "x1", "type":"string*"},
        {"name": "x2", "type": {
            "type":"record", "name": "Y", "fields": [
                {"name":"y1", "type": "string*"},
                {"name":"y2", "type": "long*"}]}},
        {"name": "x3", "type": {
            "type":"record*","name": "Z", "fields": [
                {"name":"z1", "type": "string*"},
                {"name":"z2", "type": "long*"}]}},
        {"name": "x4", "type": ["int", "string*" ]},
        {"name": "x5", "type": {"type": "array", "items": "int*"}},
        {"name": "x6", "type": {"type": "map", "values": "float"}},
        {"name": "x7", "type": {"type": "fixed", "name":"W", "size":5}}
    ]}
```
generates result:

`get_types`: `["string","string","long","string","long",null,null,"array","map","W"]`

`get_names`: `["x1","x2.y1","x2.y2","x3.z1","x3.z2","x4.$type$","x4","x5","x6","x7"]`

## Add nullability feature
Since nullability feature is introduced, at least three changes are required:
1. Encode nullability into type names (`string*`)
2. field of type `record*` is encoded into single array element, while it is still inlined into it's parent record
3. service fields are not reflected

### Encode nullability
Suggestion is to encode nullability the same way as they are in schema. E.g. "string*", "long*"...

### Field record*
As there is only one place for the field `record*` in the array, we have to use only one place.

For `get_names` lets use name of the field which holds the `record*`

For `get_types` lets use `record*`

### Service fields
The problem is that at the moment when one call `get_names` he/she do not provide any information about service fields.
I see two options to solve the issue:
1. Pass service fields along with the schema handles
2. Make `get_names`, `get_types` be the part of compiled schema. Store them along with `flatten` method.
3. Do both.

### Additional fixes
1. `get_types` exports `fixed`s name instead of type. Suggestion, export `fixed` instead
2. `get_types` exports `null` for `union`, suggestion, to return `union`, `null` (because ution takes 2 places)

### Suggestion to change api
The current export protocol makes it impossible to export arrays, unions, internals of `record*`. If there are such a requirements, one of the solutions is to create export protocol which:
1. Contains both: names and types
2. Can export any type (array, union...)
3. Can export inner types (stores subtrees for complex inner type description.


## Code to repeat output
```
local avro = require('avro_schema')
local json = require('json')
local model = [[
 {"type": "record*", "name": "X", "fields":[
        {"name": "x1", "type":"string*"},
        {"name": "x2", "type": {
            "type":"record", "name": "Y", "fields": [
                {"name":"y1", "type": "string*"},
                {"name":"y2", "type": "long*"}]}},
        {"name": "x3", "type": {
            "type":"record*","name": "Z", "fields": [
                {"name":"z1", "type": "string*"},
                {"name":"z2", "type": "long*"}]}},
        {"name": "x4", "type": ["int", "string*" ]},
        {"name": "x5", "type": {"type": "array", "items": "int*"}},
        {"name": "x6", "type": {"type": "map", "values": "float"}},
        {"name": "x7", "type": {"type": "fixed", "name":"W", "size":5}}
    ]}
 ]]

local schema = json.decode(model)
local ok, handle = avro.create(schema)
local types = avro.get_types(handle)
print("types", json.encode(types))
local names = avro.get_names(handle)
print("names", json.encode(names))
```