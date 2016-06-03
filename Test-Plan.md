# Test Plan

1. **Public API** — basic tests to ensure that functions perform as advertized (incl. invalid input)
  1. `create`
  2. `validate`
  3. `is`
  4. `are_compatible`
  5. `compile`
    1. `flatten`
    2. `unflatten`
    3. `xflatten`
    4. `flatten_msgpack`
    5. `unflatten_msgpack`
    6. `xflatten_msgpack`
  6. `export`
  7. `get_names`
  8. `get_types`
3. **Frontend**
  1. Schema definition is loaded — AVRO types, aliases, namespaces, defaults, incl. errors
    1. Basic types — `null`, `int`, `long`, `float`, `double`, `string` and `bytes`
    2. `array`
    3. `map`
    4. `record`
    5. `fixed`
    6. `enum`
    7. `union`
    8. namespace handling
    9. defaults
  2. Data validated correctly against the schema
      * For each AVRO data type check that validation works.
      * Ensure that missing fields are substituted with defaults.
  3. Mapping different schema versions work
    1. basic types
    2. type promotions
    3. containers — `array`, `map`
    4. `record`-s
    5. `fixed`, matched and mismatched length
    6. `enums`
    7. `unions` — complex rules
4. **IL Codegen** — generated code yields expected results
  1. `flatten`
  2. `unflatten`
  3. `xflatten`
5. **Optimizer** — transformations are correct
6. **Service Fields**
  1. known SF types are accepted by `compile`, generated code behaves as expected
  2. unknown SF types rejected by `compile`
  3. some tests for multiple SF-s in `[ux]?flatten`
  4. same but when input and output schemas are different
  5. invalid data types in tuple at cells corresponding to SF-s are rejected
7. **Hash Collision** — `STRSWITCH` falls back properly when names yield a collision
8. **Runtime**
  1. `universal_decode` — `[ux]?flatten` are omnivorous, excercise all possibilities
  2. `msgpack` encoder and decoder routines — can we use msgpuck tests?
  3. invalid msgpack input — currently segfaults
  4. buffer correctly grown — test with progressively larger arrays up to, say, 10MBs
  5. error messages on data validation errors are nice and include location info
  6. simulate malloc failures