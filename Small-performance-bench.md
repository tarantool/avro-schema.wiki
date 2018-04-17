Lenovo carbon x1 4gen core i7 (2+2), 16G.

It can be repeated by anyone by calling `make bench`.

test case:
```
local ok, person = avro.create({
    type = 'record',
    name = 'Person',
    namespace = 'Person',
    fields = {
        { name = 'FirstName', type = 'string' },
        { name = 'LastName',  type = 'string' },
        { name = 'Class',     type = 'string' },
        { name = 'Age',       type = 'long'   },
        {
            name = 'Sex',
            type = {
                type = 'enum',
                name = 'Sex',
                symbols = { 'FEMALE', 'MALE' }
            }
        },
        {
            name = 'Stats',
            type = {
                type = 'record',
                name = 'Stats',
                fields = {
                    { name = 'Strength',     type = 'long' },
                    { name = 'Perception',   type = 'long' },
                    { name = 'Endurance',    type = 'long' },
                    { name = 'Charisma',     type = 'long' },
                    { name = 'Intelligence', type = 'long' },
                    { name = 'Agility',      type = 'long' },
                    { name = 'Luck',         type = 'long' }
                }
            }
        },
        {
            name = 'Journal',
            type = {
                type  = 'array',
                items = 'string'
            }
        }
    }
})

local data  = {
    FirstName = 'John',
    LastName  = 'Doe',
    Class     = 'TechWizard',
    Age       = 17,
    Sex       = 'MALE',
    Stats     = {
        Strength     = 3,
        Perception   = 5,
        Endurance    = 1,
        Charisma     = 4,
        Intelligence = 9,
        Agility      = 3,
        Luck         = 6
    },
    Journal   = {
        'You are standing at the end of a road before a small brick building.',
        'Around you is a forest.',
        'A small stream plows out of the building and down a gully.',
        'You enter the forest.',
        'You are in a valley in the forest besides a stream tumling along a rocky end.',
        'You feel thirsty!'
    }
}
```

Bench results:
```
0.136784 M RPS msgpack(lua t)
0.163364 M RPS msgpackdecode(mp)
0.141340 M RPS validate(lua t)
0.081345 M RPS flatten(lua t)
0.236103 M RPS flatten(mp)
0.076580 M RPS unflatten(lua t)
0.138150 M RPS unflatten(mp)
0.114998 M RPS flatten_mp(lua t)
0.794399 M RPS flatten_mp(mp)
0.161607 M RPS unflatten_mp(lua t)
1.017178 M RPS unflatten_mp(mp)
0.758820 M RPS flatten_mp(mp)   optimizations off
0.981680 M RPS unflatten_mp(mp) optimizations off
```

`lua t` means that lua table is used as an input

`mp` means that messagepack is used as an inpunt
