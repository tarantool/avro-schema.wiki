Lenovo carbon x1 4gen core i7 (2+2), 16G

test case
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

Results debug=false
```
table msgpack:          0.171237 M RPS                                                                                                                                                                         
table validate:         0.200753 M RPS                                                                                                                                                                         
table flatten:          0.101188 M RPS                                                                                                                                                                         
mp    flatten:          0.293791 M RPS                                                                                                                                                                         
table unflatten:        0.093882 M RPS                                                                                                                                                                         
mp    unflatten:        0.169791 M RPS                                                                                                                                                                         
table flatten_mp:       0.139154 M RPS                                                                                                                                                                         
mp    flatten_mp:       0.967592 M RPS                                                                                                                                                                         
table unflatten_mp:     0.192685 M RPS                                                                                                                                                                         
mp    unflatten_mp:     1.270555 M RPS                                                                                                                                                                         
mp    unflatten_mp 2:   1.284870 M RPS                                                                                                                                                                         
```
Results debug=true
```                                          
benchmark started...                                                                                   
table msgpack:          0.172796 M RPS             
table validate:         0.184891 M RPS             
table flatten:          0.100114 M RPS                                                                                                                                                                         
mp    flatten:          0.283397 M RPS                                                                 
table unflatten:        0.093732 M RPS             
mp    unflatten:        0.169996 M RPS                                                                 
table flatten_mp:       0.139913 M RPS             
mp    flatten_mp:       0.890827 M RPS                                                                 
table unflatten_mp:     0.194137 M RPS                                                                 
mp    unflatten_mp:     1.139467 M RPS             
mp    unflatten_mp 2:   1.172227 M RPS               
```
`table` means that lua table is used as an input
`mp` means that messagepack is used as an inpunt