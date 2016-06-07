## Overall Design

Data transformation like `flatten` is a 3-step process:
  1. *preprocessing* — MsgPack input converted to another format easily digestible by Lua code;
  2. *transformation* – performed by generated Lua code;
  3. *post processing* — the inverse of step #1.

Pre- and post processing are performed by a library written in C. Generated Lua code JIT-s well.

[![flatten-benchmark](https://gist.githack.com/anonymous/75d93b0649c2104deb4608ca5765b1f6/raw/39c30d8b7990ddde97318663882a6f008500c59d/g.svg)](https://gist.githack.com/anonymous/75d93b0649c2104deb4608ca5765b1f6/raw/39c30d8b7990ddde97318663882a6f008500c59d/g.svg)

Profiling reveals that pre- and post processing together are responsible for <30% execution time. Some 60% are spent executing JIT-ed Lua code. No garbage produced — no GC. Less than 1% was spent in the interpretor. For convenience, the resulting MsgPack is returned as a Lua string. Remarkably, 10% are spent in `lj_str_new` converting raw memory buffer to a Lua string.

## Preprocessing
MsgPack is challenging because of the variable length encoding. For instance, an integer takes 1-3-5 or 9 bytes, depending on the value. Parsing it in Lua is a bad idea because the tracing JIT compiler performs poorly when the code uses (unbiased) conditions a lot. Preprocessing turns MsgPack into equivalent fixed length data representation, defined as follows:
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
  * String length is `xlen`. The data is located at `xoff` offset in the input buffer (relative to the end of buffer!)
  * Array/Map item stores the number of elements (`xlen`). Actual elements follow in subsequent items.
  * To skip map/array contents, add `xoff` to the current position.

Example. `{Foo=42,Bar='Hello',Junk={1,2,3,4,5,6,7}}` encodes as:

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

Implementation detail: a *Type* takes 1 byte while a *Value* takes 8 and requires 8 byte alignment. To save memory, *Type*-s and *Value*-s are stored separately in 2 parallel arrays.

## Post Processing

Post processing consumes the same inflated MsgPack representation as produced during preprocessing, with a few differences:

  * Arrays/Maps may have invalid `xoff`.
  * 3 additional pseudo-types are recognised: `CString` (18), `CBin` (19) and `Copy` (20).
  * `CString`/`CBin` are like `String`/`Bin` but refers to the second buffer (installed by transformation program; stores constants).
  * `Copy` inserts a blob verbatim into the output buffer.
  * If `String`/`Bin`/`CString`/`CBin` or `Copy` has `xoff == 0xffffffff` the *pointer* to the data is in the next item (of unspecified type)!