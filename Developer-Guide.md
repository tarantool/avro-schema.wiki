# Avro internals reference

1. `avro_schema.create(schema)` — take an Avro-schema, validate it, make a private copy (we call it `AST`); this copy is very close to the original schema (references are resolved, nullability marker is extracted...)
2. `avro_schema.validate(schema_handle, data)` — relatively slow validation of the data against the schema; copies the data, substituting default values
3. `avro_schema.compile(schema_handle)` — compile the Avro-schema (produce `flatten`, `unflatten` ...); performed in the following stages:
   * build an `ir` (internal representation) for the schema `AST`; this `ir` has close to the `AST` structure; main goals of this stage:
      * convert a schema to more friendly for generating `il` format
      * check compatibility of `from` and `to` schemas for schema evolution

   * build an `il` (internal language); key points:
      * human-readable and easy to debug (`dump_il='filenale'` option of `compile` method)
      * just a sequence of custom opcodes written to a Lua table
      * `il` for `flatten` and for `unflatten` is so similar, that it is mostly emitted by the same procedures
      * the main goal is to emit JIT (long traces) and GC (heap is not used) friendly code.

   * generate Lua code for the schema; key points:
      * Lua code is just a Lua string
      * code-generation is straight-forward: take next `il` opcode, emit corresponding code

   * compilation itself: just feed Lua code to `loadstring`
   * further optimizations are performed by very efficient LuaJIT itself

# IL and Runtime Overall Design

Data transformation like `flatten` is a 3-step process:

0. [preparation](#preparation) — if Lua object is passed, convert it to a MsgPack;
1. [preprocessing](#pre-processing) — MsgPack input converted to another format easily digestible by Lua code;
2. [transformation](#transformation) — performed by generated Lua code;
3. [postprocessing](#post-processing) — the inverse of step #1.

## Preparation
A Lua input is converted to MsgPack because other stages are adapted to work well with this format.
Conversion from Lua to Msgpack works slower than flatten itself ([benchmarks](https://github.com/tarantool/avro-schema/wiki/Small-performance-bench)). Try pass a data in MsgPack format if possible.

## Pre-processing
MsgPack is challenging because of the variable length encoding. For instance, an integer takes 1-3-5 or 9 bytes, depending on the value's range. Parsing it in Lua is a bad idea because a tracing JIT compiler performs poorly when the code uses (unbiased) conditions a lot. Preprocessing turns MsgPack into equivalent fixed length data representation, defined as follows:
  * Data is a list of items.
  * An item is a *&lt;Type, Value&gt;* tuple.
  * Type is either `Nil` (1), `False` (2), `True` (3), `Long` (4), `Float` (6), `Double` (7), `String` (8), `Bin` (9), `Array` (11) or `Map` (12).
  * Value definition:

```C
struct Value {
    union {
        int64_t        ival;
        uint64_t       uval;
        double         dval;
        struct {
            uint32_t   xlen;
            uint32_t   xoff;
        };
    };
};
```
  * String length is `xlen`. The data is located at `xoff` offset in the input buffer (‘BANK1’, `xoff` is relative to the buffer's end!)
  * Array/Map item stores the number of elements (`xlen`). Actual elements follow in subsequent items.
  * To skip map/array contents, add `xoff` to the current position.

Example. `{"Foo": 42, "Bar": "Hello", "Junk": [1, 2, 3, 4, 5, 6, 7]}` encodes to this custom format as:

```
00000 MAP       3 ->00014
00001.... STR       4 Junk
00002.... ARRAY     7 ->00010
00003........ LONG    1LL
00004........ LONG    2LL
00005........ LONG    3LL
00006........ LONG    4LL
00007........ LONG    5LL
00008........ LONG    6LL
00009........ LONG    7LL
00010.... STR       3 Foo
00011.... LONG   42LL
00012.... STR       3 Bar
00013.... STR       5 Hello
00014
```

Note: item numbers (left column) and indentation were added for presentation only. `00000 MAP 3 ->00014` reads as ‘item #0: a `Map`, size 3, in order to skip the contents, jump to item #14.’

Implementation detail: a *Type* takes 1 byte while a *Value* takes 8 and requires a 8-byte alignment. To save memory, *Type*-s and *Value*-s are stored separately in 2 parallel arrays.

Pre- and post-processing are performed by a library written in C. Generated Lua code JIT-s well.

## Post-processing

Post-processing consumes the same inflated MsgPack representation as produced during preprocessing, with a few differences/extensions:

  * Arrays/Maps may have invalid `xoff`.
  * 3 additional pseudo-types are recognised: `CString` (18), `CBin` (19) and `Copy` (20).
  * `CString`/`CBin` are like `String`/`Bin` but refer to BANK2 (installed by transformation program; stores constants).
  * `Copy` inserts a blob verbatim into the output buffer.
  * If `String`/`Bin`/`CString`/`CBin` or `Copy` has `xoff == 0xffffffff` the *pointer* to the data is in the next item.

This stage produces MsgPack object, which then converted to Lua type for `flatten` or `unflatten` methods. In case the MsgPack object is enough, use `flatten_msgpack` and `unflatten_msgpack` for a higher performance.

## Transformation

Generated Lua code implements data transformation. It is called with the following state:
  * `r.t`/`r.v` — input *Type*/*Value* arrays, mutable.
  * `r.ot`/`r.ov` — output *Type*/*Value* arrays, mutable.
  * `r.b1` — BANK1. `String`-s/`Bin`-s refer to `b1`. Typically `b1` is the initial MsgPack data, immutable.
  * `r.b2` — BANK2. Constants defined by the transformation program, immutable. In order to produce a constant string, a program emits `CString` referencing `b2`.

A program renders `r.ot`/`r.ov`.

A program MAY change `r.t`/`r.v`; eg. to perform type conversion, like `long`→`float`.

A program uses integer variables to track input/output positions.

`Map`-s are unordered so a `flatten` program MUST be prepared to receive fields in any order. The program defines N variables to remember each field's position in the input.

# Implementation details

## Validation Errors

Producing a helpful message on validation failure is an important feature. Some information is readily available, like the type expected/encountered. The full path is computed from the item's position and included in a message.

## IL

Lua code is generated from *Intermediate Language* or IL.

Schema compiler turns a declarative schema IR into a conversion program in IL. 

### Why do we need an IL?
* It allows to keep the compiler simple. Loose code is optimized in a separate pass over the IL.
* In order to produce JIT-friendly code we have to understand loops. IL captures the necessary information. If not the IL it would have to be done in the compiler.
* IL is significantly more readable than the generated Lua code, comes in handy when debugging the compiler.
* IL makes it possible to implement additional backends, like Terra/LLVM.
* IL closely matches execution semantics defined earlier.

### IL Example #1
Consider `Point` schema below (a 2D point):
```json
{
    "name": "Point",
    "type": "record",
    "fields": [
        { "name": "X", "type": "double" },
        { "name": "Y", "type": "double" }
    ]
}
```

Point `unflatten` program in the IL:
```
DECLFUNC    2,	$1
  ISARRAY     [$1]
  LENIS       [$1],	2
  BEGINVAR    $14
  MOVE        $14,	$1
  ISDOUBLE    [$1+1]
  ISDOUBLE    [$1+2]
  CHECKOBUF   $0+5,	[_],	1
  PUTMAPC     [$0],	2
  PUTSTRC     [$0+1],	"X"
  PUTDOUBLE   [$0+2],	[$14+1]
  PUTSTRC     [$0+3],	"Y"
  PUTDOUBLE   [$0+4],	[$14+2]
  ENDVAR      $14
  MOVE        $0,	$0+5
```

IL is a tree of `Opcode`-s and nested blocks. We use Python-like indentation to show the block structure.

A program is a list of functions, declared with `DECLFUNC`. Functions may call each other (factoring out common code; also: handling recursive types). A function has a name (2) and a single parameter to pass the input position (`$1`). Output position is stored in `$0`, which is considered global. `BEGINVAR` declares additional variable. Variable names must be unique within a function. Variable lifetime is limited to the enclosing block, may be explicitly shortened with `ENDVAR`.

The program ensures that input is an array, size 2, of doubles (`ISARRAY`, `LENIS`, `ISDOUBLE`). It ensures that the output buffer has enough capacity (`CHECKOBUF`) and renders the results.

The reverse transformation, `flatten`, employs more IL features:
```
DECLFUNC    1,	$1
  BEGINVAR    $12
  BEGINVAR    $13
  CHECKOBUF   $0+3,	[_],	1
  PUTARRAYC   [$0],	2
  ISMAP       [$1]
  BEGINVAR    $11
  OBJFOREACH  $11,	[$1],	2
    ISSTR       [$11]
    STRSWITCH   [$11]
      SBRANCH     "X"
        ISNOTSET    $12
        MOVE        $12,	$11+1
        ISDOUBLE    [$11+1]
        PUTDOUBLE   [$0+1],	[$11+1]
      SBRANCH     "Y"
        ISNOTSET    $13
        MOVE        $13,	$11+1
        ISDOUBLE    [$11+1]
        PUTDOUBLE   [$0+2],	[$11+1]
  ENDVAR      $11
  ISSET       $12,	$1,	"X"
  ENDVAR      $12
  ISSET       $13,	$1,	"Y"
  ENDVAR      $13
  MOVE        $0,	$0+3
```

`OBJFOREACH` iterates over a `Map`. `STRSWITCH` executes one branch based on the current key. A branch remembers the position in a variable (`X` position in `$12`/ `Y` position in `$13`). In this particular example, the value is copied to the output immediately, but that's not always possible (see **IL example #2**).

Technically, a `Map` could have duplicate keys, hence the `ISNOTSET` check. After a `Map` was parsed, we have `ISSET` check to ensure that every mandatory field was present.
```
  ISSET       $12,	$1,	"X"
```
Basically, it says that `$12` must have a value. Field name (`"X"`) and parent element's position (`$1`) are for error reporting.

A variable yet to receive a value stores `0`, hence `ISSET`/`ISNOTSET` simply compares a value with `0`. It works because record fields never appear in position #0 (because of the leading `Map` element).

### IL Example #2

Assume data points (`Points`) are collected at regular `Interval`-s and stored as `Measurements`.
The default `Interval` is `1.0` and may be omitted.

```json
{
    "type": "record",
    "name": "Measurements",
    "fields": [
        {"name": "Interval", "type": "double", "default": 1.0 },
        {"name": "Points", "type": { "type": "array", "items": "double" } }
    ]
}
```

Measurements' `flatten`:

```
DECLFUNC    1,	$1
  BEGINVAR    $12
  BEGINVAR    $13
  CHECKOBUF   $0+2,	[_],	1
  PUTARRAYC   [$0],	2
  PUTDOUBLEC  [$0+1],	1.000000
  ISMAP       [$1]
  BEGINVAR    $11
  OBJFOREACH  $11,	[$1],	0
    ISSTR       [$11]
    STRSWITCH   [$11]
      SBRANCH     "Interval"
        ISNOTSET    $12
        MOVE        $12,	$11+1
        ISDOUBLE    [$11+1]
        PUTDOUBLE   [$0+1],	[$11+1]
        MOVE        $11,	$11+2
      SBRANCH     "Points"
        ISNOTSET    $13
        MOVE        $13,	$11+1
        ISARRAY     [$11+1]
        SKIP        $11,	[$11+1]
  ENDVAR      $11
  ENDVAR      $12
  ISSET       $13,	$1,	"Points"
  PUTARRAY    [$0+2],	[$13]
  BEGINVAR    $14
  MOVE        $0,	$0+3
  CHECKOBUF   $0,	[$13],	1
  OBJFOREACH  $14,	[$13],	1
    ISDOUBLE    [$14]
    PUTDOUBLE   [$0],	[$14]
    MOVE        $0,	$0+1
  ENDVAR      $14
  ENDVAR      $13
```

Note that `Interval` is optional, hence no `ISSET` check. The function stores the default value (`1.0`) initially. If `Interval` key was passed, the value is updated. That's slightly faster than checking if the variable was set after parsing a `Map` and writing the default value conditionally.

Also note how an `Array` is handled.

## IL generation cycle for flatten
The key `il` generation procedure is `compiler.lua:do_append_convert_record_flatten`.
`il` generation is basically a generation of `il` code for `record` type and its internal fields.

Here is how a general `il` code for a record looks like:
```
01 FIELDVARIABLES_DECLARATION
02 STORE_DEFAULT_VALUES_FOR_FIELDS_WITH_KNOWN_OFFSET
03 ITERATE_OVER_MAP
04   IF FIELD_NAME == FILED_WITH_KNOWN_OFFSET
05      CHECK_IF_FIELDVARIABLE_IS_NOT_ALREADY_SET
06      CHECK_FIELD_TYPE
07      CODE_TO_STORE_VALUE_AND_SET_FIELDVARIABLE
08   IF FIELD_NAME == FIELD_WITH_UNKNOWN_OFFSET
09      CHECK_IF_FIELDVARIABLE_IS_NOT_ALREADY_SET
10      CHECK_FIELD_TYPE
11      STORE_POSITION_OF_DATA_IN_IBUF_TO_FILEDVARIABLE
12   <OTHER FIELDS>
13 CHECK_FIELDS_WITH_KNOWN_OFSET_ARE_SET
14 <THE NEXT CODE IS EMMITTED FOR EACH FIELD WITH UNKNOWN OFFSET>
15 IF_FIELD_IS_FOUND (with help of FILEDVARIABLE)
16   CODE_TO_STORE_VALUE
17 ELSE
18   STORE_DEFAULT_VALUE/RAISE_ERROR
```

The main point is to **split the output data into two parts**:
1. fields with a **known** offset
2. fields with **unknown** offset

Any field which goes **after a field with unknown size** become a **field with unknown offset** (along with the field of unknown size).
Fields with unknown offset cannot be easily flattened, because of the flat nature of the `output buffer`.

During flattening, fields of a known offset are emitted straight to its position.
Flattening of the field of unknown offset is postponed until its offset is known (all previous fields are emitted).

## IL emitting modes
Emitting mode was introduced to handle known/unknown offsets described in the previous section.
Mode is represented as a string with some of the `cxn` letters:
* **c** — check type
* **x** — emit code which flattens the data and writes it to the output buffer
* **n** — push input buffer pointer (`ipv`) forward (place it right after the last processed data)

## Performance overview

[![flatten-benchmark](https://gist.githack.com/anonymous/75d93b0649c2104deb4608ca5765b1f6/raw/39c30d8b7990ddde97318663882a6f008500c59d/g.svg)](https://gist.githack.com/anonymous/75d93b0649c2104deb4608ca5765b1f6/raw/39c30d8b7990ddde97318663882a6f008500c59d/g.svg)

Profiling reveals that pre- and post-processing together are responsible for <30% of the execution time. Some 60% were spent executing JIT-ed Lua code. No garbage produced — no GC. Less than 1% was spent in the interpretor. For convenience, the resulting MsgPack is returned as a Lua string. Remarkably, 10% were spent in `lj_str_new` converting raw memory buffer to string.

More numbers can be found on page [Small-performance-bench](https://github.com/tarantool/avro-schema/wiki/Small-performance-bench).