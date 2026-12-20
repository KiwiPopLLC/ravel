# Ravel

> **Beta API · v0.1.0-preview.1** · [Install the libraries](https://github.com/KiwiPopLLC/raxum/tree/main/docs) · [Verification](CHANGELOG.md) · [Contribute](CONTRIBUTING.md) · [Security](SECURITY.md) · [Apache-2.0](LICENSE)

A format-independent serialization library for [Rattle](https://github.com/anthropics/rattle), inspired by [Serde’s data model](https://serde.rs/data-model.html). The bounded APIs require no runtime, allocator or I/O. [Ravel JSON](https://github.com/KiwiPopLLC/ravel-json) is one format adapter.

See the [compatibility notes](PARITY.md) for the Rattle API choices,
test coverage and proof boundaries.

## Derive both directions

Import the traits and derive macros together. The [compiled examples](tests/derive.rt) cover named structs, including simple generic parameters, and enums. The [shape tests](tests/shapes.rt) show how to mix unit, newtype and named variants.

```rattle
#![dialect(Rust)]
use ravel::{Serialize, Deserialize};

#[derive(Serialize, Deserialize)]
enum State { Active, Paused }

#[derive(Serialize, Deserialize)]
struct Item { id: u64, state: State }
```

Field order determines write order. On read, fields are selected by name, unknown fields are ignored, and a required missing field or ambiguous name is an error. Unit variants use their names as strings. A single-payload variant such as `Count(3)` maps to a one-entry object like `{"Count":3}`. A named variant such as `Opened { id: Id(42), active: true }` maps to `{"Opened":{"id":42,"active":true}}`. A single-field tuple struct such as `struct Id(u32);` uses the inner value's representation. Unrecognized tags return `Error::UnknownVariant`. Encoded names may use up to 128 UTF-8 bytes.

### Additional derive shapes

Use `#[ravel(transparent)]` on a named one-field struct to encode just
the inner value. It can be generic, as can a one-field tuple struct. A
unit struct uses the null representation.

Tuple structs of two through sixteen fields serialize as fixed-length
sequences. A one-field tuple struct stays transparent. Simple type
parameters work on tuple structs and enums.

Use one representation per enum. See [the shape tests](tests/shapes.rt)
and [mixed generic variants](tests/enums.rt). External, internal and
adjacent tags support `#[ravel(rename = "point", alias = "pos")]` on a
variant. Only the canonical name is written. Put `rename_all` after
`tag` and `content` when combining them. Use a single `#[ravel(other)]`
unit variant on internally or adjacently tagged enums to handle unknown
tags. A recognized tag with an invalid payload still fails.

Use `rename_all_fields = "camelCase"` for the named fields inside tagged
variants, separately from the tag convention selected by `rename_all`.
`deny_unknown_fields` also checks nested named payloads and adjacent
tag envelopes. A variant can use `skip_serializing`, `skip_deserializing`
or `skip` to disable one or both wire directions. Trying to write a
disabled variant reports `UnknownVariant`. A disabled read tag follows
the ordinary unknown-tag policy.

- `#[ravel(tag = "kind")]` supports unit and named variants, plus a single
  payload containing a derived record, `Map` or `DynamicMap`. A variant
  `Move { x: 1 }` becomes `{"kind":"Move","x":1}`. A wrapped record
  contributes its fields at the same level. The decoder excludes the tag
  before checking the record's own unknown-field policy. A collision with
  the tag name or a read alias returns `InvalidSchema`. Wrapped records
  with flattened fields require a custom adapter.
- `#[ravel(tag = "type", content = "data")]` supports unit, newtype, tuple
  and named variants in the same enum. A unit omits the content key.
  A named variant puts its fields in an object under that key.
  `Count(3)` becomes `{"type":"Count","data":3}`.
- `#[ravel(untagged)]` supports null unit variants, newtypes, tuples and
  named fields. The first variant that decodes the input wins. If none
  match, decoding returns `UnknownVariant`.
- The default external representation can mix all four shapes. A tuple
  variant maps to an array under its name, for example `{"Point":[1,2]}`.
  Tuple variants follow the sixteen-element tuple limit.

Use `#[ravel(flatten)]` alone on a concrete named struct field to write
its fields directly into the parent. The nested decoder sees the whole
object. Choose disjoint wire names and aliases. Both structs must tolerate
unknown fields. Strict parents return `InvalidSchema`.

A single flattened `Map<T, N>` or `DynamicMap<T>` collects keys left
after matching the parent's declared names and aliases. Only those extra
keys count against N. The values all decode as T. Use a dynamic map of
`DynamicDocument` for mixed values. Avoid mixing several flattened fields
with a catch-all map. Each flattened field sees the same parent and the
writer does not resolve collisions between fields.

### Wire names, omitted fields and strict decoding

Both ordinary derives and `record!` accept a single `#[ravel(...)]` group per named field and container. Put a container group after the derives. See the [parity tests](tests/parity.rt).

```rattle
#![dialect(Rust)]
use ravel::{Deserialize, Serialize, Optional, Sequence, StringBuf, Text};

#[derive(Serialize, Deserialize)]
#[ravel(deny_unknown_fields, rename_all = "camelCase")]
struct Grant {
    #[ravel(alias = "client_id")]
    client_id: Text,
    #[ravel(default)]
    redirect_uris: Sequence<StringBuf<256>, 4>,
    #[ravel(skip_serializing_if = "Option::is_none")]
    credential_config: Optional<Text>,
}
```

- Standard core `Option<T>` and Ravel `Optional<T>` both decode missing fields and explicit null as their respective `None` variants. Wrong types and overflows still fail. Required fields use `Deserialize::missing`, which returns `MissingKey` unless overridden. Use `skip_serializing_if = "Option::is_none"` or `"Optional::is_none"` to omit a None key. A normal None writes null. An unquoted predicate path such as `skip_serializing_if = flags::disabled` receives a shared field reference and returns a bool.
- A bare field `default` uses the field type's `Default`. A container `default` uses the corresponding fields of one `Self::default()`. Explicit field defaults take precedence. A standalone `skip` or `skip = expr` initializes locally in both APIs.
- `rename_all` applies ASCII conversion to snake_case struct fields or PascalCase enum variants. Supported values are `camelCase`, `PascalCase`, `snake_case`, `SCREAMING_SNAKE_CASE`, `kebab-case`, `SCREAMING-KEBAB-CASE`, `lowercase` and `UPPERCASE`. Field `rename` overrides the convention. For asymmetric protocols, use
  `rename_serializing = "new"` and `rename_deserializing = "old"` for separate wire
  names on a field or tagged variant. Up to four read-only aliases may accompany it, for example `#[ravel(alias = "id", alias = "old_id")]`. Supplying the canonical name and its alias together fails with `DuplicateKey`. Use distinct names and aliases.
- `skip_serializing` only omits the output field. `skip_deserializing` ignores that input field and uses its field default or the type's `Default`. Under `deny_unknown_fields` a skipped input name is unknown.
- `deny_unknown_fields` rejects unknown keys. A key over 128 bytes returns `Capacity` in strict mode and is ignored otherwise. The decoder makes one pass over object entries and compares each key with the declared names. Stack storage for names and slots scales with the number of declared fields.
- For field and index diagnostics call `document.decode_detailed()`. The innermost annotated error carries a `Problem` and its canonical field name or element index. Ordinary reads preserve the previous error variants.

### Field adapters

A non-generic struct or enum can delegate its entire representation with
`#[ravel(with = adapter)]` on the container. Its two adapter functions
receive the same arguments as field adapters. This lets a checked type
reject invalid representations before construction. See [the percent
example](tests/templates.rt).


On a named struct, import a module and use `#[ravel(with = adapter)]`.
The module provides `serialize(&value, &mut serializer)` and
`deserialize(&input)`. Both return a Ravel result. Use unquoted paths
such as `serialize_with = flags::write` or `deserialize_with = flags::read`
for individual directions. A concrete field needs no trait implementation
in a direction covered by a hook. The generated bounds on generic
parameters still apply. Under the Rust dialect, use a Rattle dialect
module for a generic serializer hook to avoid an implicit Drop bound
on the serializer. See the [compiled adapter](tests/codecs.rt).

A missing field with a custom decoder returns `MissingKey` unless a
default applies. Explicit null reaches the decoder. Renames, aliases
and detailed field errors use the same dispatch as ordinary fields.

The original `record!` form remains available.

```rattle
ravel::record! {
    pub struct Client {
        #[ravel(rename = "currentItem")]
        item: Item,
        #[ravel(default = true)]
        enabled: bool,
        #[ravel(rename = "runCount", default = 3)]
        count: u8,
        #[ravel(skip = 7)]
        cache: u32,
    }
}
```

A default is evaluated only for a missing key. It never hides invalid input. A skipped field is omitted when serializing and initialized from the expression when reading, even if the input supplied a value. Use distinct wire names. For other tuple variant shapes or custom validation, write the traits directly. Derived code needs `core::stringify!`, string length and byte access. The pinned standard core supplies them.

## Serialize and deserialize

For generic field, element and visitor methods, import `ravel::SerializerExt` or `ravel::DeserializerExt` alongside the base traits. Every serializer and deserializer gets these helpers automatically. Keep implementations of the primitive operations on the base traits. The separation avoids circular proof dependencies.

In plain Rattle, types that implement `Deserialize` or `Deserializer` must implement `Drop`. The example derives above use the Rust dialect, which supplies this automatically.

Implement `Serialize::serialize` once for a type. A `Serializer` accepts scalars, sequences and maps. A struct calls `serialize_struct`, writes each `serialize_field`, then calls `end`. Implement `Deserialize::deserialize` to read named fields or sequence elements from a `Deserializer`. See [a custom struct with a full-width signed and unsigned field](tests/tree.rt) and [a visitor that accepts multiple shapes](tests/access.rt).

```rattle
use ravel::{Document, Error, Optional, from_value, to_value};

fn round_trip() -> Result<(i32, Optional<u8>), Error> {
    let mut document = Document::<8, 32>::new();
    let pair = (-3i32, Optional::Some(255u8));
    if let Err(e) = to_value(&pair, &mut document) { return Err(e); }
    from_value(&document)
}
```

- `Growable<T>` is an optional owned sequence backed by host page mappings.
  It allocates on first push, doubles storage as needed, and drops every
  element before releasing storage. Use `get`, `get_mut`, `push`, `len` and
  `is_empty`. Both `remove(index)` and `pop()` return the owned element or
  `Error::Index`. Removal preserves order. `clear()` keeps the allocation.
  Mapping failure or alignment above 4096 bytes returns `Capacity`.
  A document used to serialize or decode the sequence still has its own limits.
- `DynamicMap<T>` owns UTF-8 keys and preserves insertion order. `set(&str, value)`
  copies a new key or replaces the value in place. `insert(String, value)`
  takes ownership and rejects duplicates, as does deserialization. Use
  `get`, `get_mut`, `contains_key` or `remove` with borrowed keys.
  Lookup and removal take linear time. `as_slice` borrows the ordered entries.
  The map implements `SerializeFields` for flattened output. Use a
  `DynamicDocument` to preserve long keys. See the [map tests](tests/maps.rt).
- Built-in mappings include unit, booleans, signed and unsigned integers through 128 bits, finite `f32` and `f64`, UTF-8 `Text`, Unicode `char` (exactly one scalar in a string), standard `Option<T>`, tuples of 1 through 16 elements, `Optional<T>`, externally tagged `Result<T, X>`, byte arrays, `Sequence<T, N>` and ordered `Map<T, N>` with unique `Text` keys. Sequences and maps can hold non-copyable droppable values. Use `Map::set` to update a key or `insert` to reject duplicates. `Set<T, N>` retains the first occurrence of each equal value in input order. Map and set membership use linear search. Arrays `[T; N]` decode exactly N elements, including nested arrays, and need temporary space for N optional elements.
- `StringBuf<N>` stores up to N UTF-8 bytes. `bytes()` returns the entire storage, of which only `len()` bytes are valid. Use `ravel::String::from_str` or `from_utf8` for growable owned text. Both document serializers write borrowed `&str` and owned `String` directly. Custom serializers can override `serialize_text` to bypass the 256-byte default adapter. `Text` remains 128 bytes.
- `OwnedValue<E, B>` copies an arbitrary subtree, including exact number spelling, into independent document storage. Its default serializes as null. Reserve at least one event for `root()`. A custom decoder must implement `Deserializer::replay` to support owned dynamic fields.
- `ValueRef::as_array()` and `as_object()` return forward cursors with `next_as` and `next_entry`. `lookup` distinguishes missing from null. `decode` reads a typed subtree. `validate_unique` checks all nested keys without recursion and takes quadratic time in the width of each object. Plain lookup rejects ambiguity only for the requested key. Custom decoders may override `next_item` and `next_pair` to avoid indexed traversal. Start each position at zero and use it only with the original container.
- `deserialize_any` dispatches to `Visitor`. `SeqAccess::next_element` and `MapAccess::next_entry` return typed values until `Optional::None`. The visitor decides how many entries to consume.
- For heterogeneous input, call `next_key` and select the type for `next_value` after reading the key. Finish the pending value before requesting another key. A failed value decode leaves that value available. Use `IgnoredAny` to skip a subtree.
- Implement `DeserializeSeed<T>` to retain state while decoding. The cursor methods `next_element_seed`, `next_entry_seed`, `next_key_seed` and `next_value_seed` take mutable seeds. Changes a seed makes to its state survive errors. See the [visitor tests](tests/access.rt).
- Integer reads reject fractional or exponent tokens and check the target range. `serialize_number` accepts an exact decimal representation with optional fraction and exponent. It preserves every digit, including numbers outside the 64-bit range.

### Core types and enum access

The [core type tests](tests/standard.rt) cover `Duration`, integer wrappers,
ranges, bounds and results. `Duration` writes `secs` and `nanos` and also
reads a pair. A carry beyond the largest duration returns `Error::Number`.
Nonzero integer types reject zero. `Reverse`, `Wrapping` and `Saturating`
share the inner representation. Ranges use their named endpoints. The
full range and `PhantomData` use null.

Use `enum_access()` to inspect the tag of a unit or single-entry external
variant. `tag()` and `payload()` borrow the underlying views. Decode them
with `variant` and `decode`, or supply state through `variant_seed` and
`decode_seed`. Check a unit payload with `unit()`. Result decoding
checks the tag before reading the value, even for optional payloads.

The default `visit_number` tries unsigned and signed 64-bit integers, then
128-bit integers and finally binary64. A selected callback's error is final.
Override `visit_number` when exact spelling or a narrower policy matters.

### Wide integers

Use native `i128` and `u128` fields with the derive macros. The default
`Serializer::serialize_i128` and `serialize_u128` write a decimal token.
`Deserializer::as_i128` and `as_u128` check the range before multiplying
by ten. No floating-point operation is involved. Allow 40 bytes for a
signed value including its minus sign, or 39 bytes for an unsigned value.
See the [boundary tests](tests/wide.rt).

### Binary floating point

Use native `f32` and `f64` fields or `Decimal::from_f32` and
`Decimal::from_f64`. The formatter chooses the shortest decimal
significand that converts back to the original bits. It preserves the
sign of zero, writes a fractional digit for whole values in fixed
notation and uses scientific notation outside decimal orders -5 to 15.

`Decimal::as_f32`, `as_f64` and the corresponding `Deserializer`
methods accept any valid decimal token. Conversion rounds to the nearest
value with ties to even, directly at the requested precision. It handles
subnormals and signed underflow. Overflow, infinite inputs and NaNs
return `Error::Number` in the default serializer. A format can override
`serialize_f32` and `serialize_f64` to choose its own policy.

The [conversion code](src/float.rt) uses fixed 4,096-bit scratch integers.
Document views can convert long tokens directly. After 800 significant
digits the parser records whether a discarded digit was nonzero to
resolve exact midpoints. It rejects tokens longer than one billion bytes.
The [tests](tests/floats.rt) include adjacent binary values, decimal
midpoints, overflow and a tie broken by the last digit of an 840-byte token.
The standard core implements `to_bits` and `from_bits` for both float types.

### Exact decimals

Use `ExactNumber` for an owned numeric field with growing storage.
`from_str` and `from_bytes` require one complete decimal token without
outer whitespace. Both tree types implement `as_exact_number` directly.
Other deserializers default to the bounded `Decimal` representation.
Serializers should implement `serialize_number_slice` for long output.
Integer and float conversions are checked separately from storage.
`is_f64` requires a fraction or exponent and a finite binary64 conversion.
Both views provide `as_null` to require an explicit null. See the
[exact number tests](tests/exact.rt).

`Decimal` owns up to 128 bytes of validated base-ten notation. Construct
one with `Decimal::from_str(b"-2.050E+01")`, `from_slice(bytes, len)`,
`from_i64`, `from_u64`, `from_i128` or `from_u128`. The type implements both serialization traits.
Its `bytes()` and `len()` preserve the original spelling, including trailing
zeros, exponent signs and values larger than a machine integer.

`ValueRef::as_number` copies a number into a `Decimal`. Both types support
`is_i64`, `is_u64`, `as_i64`, `as_u64` and their `i128` and `u128` counterparts. These check the syntax and range
of an integer without converting through floating point. Borrowed document
numbers remain limited by the document's byte capacity.

## Growable sets and borrowed slices

`DynamicSet<T>` needs only `PartialEq` for membership. The first occurrence
wins on decode and elements serialize in insertion order. Membership and
removal take linear time. Use `as_slice()` for read access. Serialize a
borrowed `&[T]` directly as a sequence without copying it into a collection.
See [collection tests](tests/collections.rt).

## Grow a tree

Use `DynamicDocument::new()` as a serializer to grow node and scalar storage
on demand. A complete tree owns both page mappings. `root()` borrows a
`DynamicValue` and rejects incomplete documents. Use the `Deserializer`
methods for indexed access and typed decoding. `get` selects the final
matching key. Entry iteration and replay retain repeated keys in original
order. Fixed `Document` keeps its existing ambiguity checks.

`DynamicValue::scalar_str()` borrows the entire decoded string or exact
number token from the document without copying into a fixed buffer. Use
`is_null`, `is_boolean`, `is_array`, `is_object`, `is_string` and `is_number`
to inspect shape. The signed and unsigned 64- and 128-bit predicates check
integer conversion. Integer and floating-point reads operate directly on
token bytes from either document. Floating-point parsing accepts tokens up
to one billion bytes. `as_number()` decodes a bounded `Decimal` (128 bytes).

`DynamicDocument` implements both traits and can serve as an owned field
in a derived record. Decoding uses the source format's subtree replay.
`Deserializer::as_string` returns owned UTF-8. Implement it in custom
formats to read beyond the default `Text` limit.

A dynamic subtree serializes iteratively. Implement `Serializer::serialize_scalar`
for tokens longer than the default 128-byte scratch buffer. Implement
`serialize_number_slice` to handle long tokens from a runtime-sized byte
slice. Validate the entire token using `scan_number`. Use `byte(i)`
for individual decoded string or exact numeric bytes. Dynamic documents
and the JSON writer accept long tokens. Discard a document after an
allocation failure. Dropping it releases the mappings without recursion.

## Decode borrowed fields

Import `Borrowed` for `get_str(&str)` and `borrow_str()` on either kind of
view. Import `BorrowedExt` for `decode_borrowed()` and `borrow_field()`.
The returned strings borrow decoded UTF-8 from the document and can outlive
the cursor. Keep the document alive. Parsing may still allocate and copy.
Use `scalar_str()` to also accept exact number tokens.

```rattle
use ravel::{BorrowDeserialize, BorrowedExt, Serialize};

#[derive(Serialize, BorrowDeserialize)]
struct Message<'a> {
    #[ravel(rename = "body")]
    text: &'a str,
    reply: Option<&'a str>,
    sequence: u64,
}
```

The borrowed derive supports named structs with one lifetime. It shares
field matching, aliases, field defaults, case conversion and strict decoding
with owned records. Missing or null options become `None`. Arrays and tuples
can hold borrowed fields. A `Growable<&str>` owns the slots and borrows their
contents. Implement `BorrowDeserialize`
directly for other selection rules. See [the tests](tests/borrowed.rt).

Dynamic views also expose `children`, `as_array`, `as_object`, `lookup`
and `validate_unique`. The uniqueness check scans every object in the
selected subtree without recursion and compares sibling keys pairwise.
Dynamic lookup takes the last match. Bounded lookup reports duplicates.
Use `DynamicDocument::decode_detailed` to annotate field and index errors
for one read.

## Borrow a tree

`Document<E, B>` is caller-owned storage. Each scalar costs one of the `E` event slots. Each array or object costs two plus its contents, including a string per key. The `B` bytes hold all decoded strings, keys and decimal spellings together. There is no separate depth limit. Choose capacities to fit the stack. `to_value` resets the document on entry and clears it on failure. Direct calls on the serializer may leave an unfinished document. Call `clear` before retrying.

`root()` returns a borrowed `ValueRef` only for a complete tree. Import `Deserializer` for `get`, `get_index`, `get_entry`, `as_bool`, `as_i64`, `as_u64`, `as_str` and `copy_to`. The last method copies strings or numbers into an arbitrary caller buffer. Only `Text` and `as_str` apply the 128-byte string limit. Objects preserve repeated keys and insertion order. A named lookup rejects ambiguous matches with `Error::DuplicateKey`.

For linear scans use `children()`, which yields array elements or alternating object keys and values, skipping entire subtrees in constant time. Indexed lookup scans preceding entries, so repeated indexed reads, including typed collection decoding, can take quadratic time. Serialize a view directly to copy or re-encode just that subtree without recursion.

Typed fields own their decoded data. Automatic borrowing into typed fields remains open. Machine-sized integers assume the x86-64 test target.

## Original object API

Implement `Encode::encode(&self)` to build an owned `Object` with `put`, and `Decode::decode(&Object)` to check the fields returned by `get`. Decoding borrows the object. The returned record owns its data, so it can outlive the object. Ravel uses fixed arrays and has no I/O or runtime dependency.

For the example `Record`, decoding an encoded value preserves the exact UTF-8 bytes of `name`, the signed 32-bit `count`, and the order of integers and nesting of `items`. Field order does not affect decoding. The example ignores additional supported fields. Re-encoding a record only writes its three declared fields.

| Value | Limit |
| --- | --- |
| Object | Eight unique keys, compared by UTF-8 bytes |
| Keys and string values | 128 UTF-8 bytes each |
| List | 64 tokens, with implicit outer brackets. Each integer, nested opening bracket and nested closing bracket costs one token. |

A missing field yields `Error::Missing(key)`. A present field of another type yields `Error::WrongType(key)`. Inserting an existing key returns `Error::Duplicate(key)` and preserves its original value. Invalid UTF-8 carries a byte offset. Out-of-range indices, over-capacity writes and unbalanced nested lists return distinct errors.

## Build and test

Use the self-hosted compiler from [Rattle 3237c1496](https://github.com/anthropics/rattle/tree/3237c1496bb7566637d2bacf51c67d8c984d4e56). Keep the upstream checkout named `rattle` beside `ravel` and `ravel-json`. The manifest uses the upstream standard core. Run the following from this repository for a quick test on x86-64 Linux.

```bash
mapfile -t inputs < <(sed 's/ /=/; s/ /,/g' crates)
rattle build --unproved --library-crates core --crate-name app --output ./test-app "${inputs[@]}" && ./test-app
```

### Proof scope

The fast test skips verification. A verified build must pass the contracts, theorem and typing steps for the libraries, then check the application's theorem and Linux verdict. Include [proofs/Lib.antt](proofs/Lib.antt) as `--antt Lib.antt=proofs/Lib.antt` in this library's theorem step. It selects the standard core tactic.

The crate root uses plain Rattle. Modules marked `#![dialect(Rust)]` use runtime bounds and arithmetic checks, and integer casts there can truncate. The proof covers safety under the declared contracts. It allows panics and does not establish complete format correctness. Run the test program as a separate behavior check.

The focused theorem and typing checks pass for `--only growing-next_mapping`
with `--max-type-depth 12`. They cover the initial 4096-byte mapping,
doubling, and the refusal to grow beyond the signed pointer-size limit.
The full theorem still needs proofs of the raw pointer, slice and mapping
operations in [Growable](src/growing.rt).

Additional focused checks use `--only standard-`, `--only visit-`,
`--only borrowed-Borrowed`, `--only borrowed-unique_keys`,
`--only fields-impl-Names`, `--only fields-impl-FieldSpec`,
`--only number-` and `--only float-parse-`. These check the selected
functions and their callees under the declared contracts. The generated
[enum](tests/enums.rt) and [record](tests/templates.rt) implementations
can also be checked by treating each test module as a separate crate
against the Ravel interface and contracts.

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
