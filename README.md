# Ravel

A format-independent serialization library for [Rattle](https://github.com/anthropics/rattle), inspired by [Serde’s data model](https://serde.rs/data-model.html). Ravel owns no runtime, allocator or I/O. [Ravel JSON](https://github.com/KiwiPopLLC/ravel-json) is one format adapter.

[Serde compatibility and remaining differences](PARITY.md)

## Derive both directions

Import the traits and derive macros together. The [compiled examples](tests/derive.rt) cover named structs, including simple generic parameters, and enums. The [shape tests](tests/shapes.rt) show how to mix unit, newtype, tuple and named variants.

```rattle
#![dialect(Rust)]
use ravel::{Serialize, Deserialize};

#[derive(Serialize, Deserialize, Drop)]
enum State { Active, Paused }

#[derive(Serialize, Deserialize, Drop)]
struct Item { id: u64, state: State }
```

Field order determines write order. On read, fields are selected by name, unknown fields are ignored, and a required missing field or ambiguous name is an error. Unit variants use their names as strings. A single-payload variant such as `Count(3)` maps to a one-entry object like `{"Count":3}`. A named variant such as `Opened { id: Id(42), active: true }` maps to `{"Opened":{"id":42,"active":true}}`. A single-field tuple struct such as `struct Id(u32);` uses the inner value's representation. Tuple structs with 2 through 16 fields use arrays. Tuple variants put that array under the variant name, for example `{"Pair":[7,true]}`. The decoder also accepts unit tags with null payloads and named variants with positional arrays in field order. Positional inputs without default or skip attributes require the exact field count. Unrecognized tags return `Error::UnknownVariant`. Encoded names may use up to 128 UTF-8 bytes.

Use `record!` to define a struct with custom field mappings. The enclosing macro consumes these field attributes.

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

A default is evaluated only for a missing key. It never hides invalid input. A skipped field is omitted when serializing and initialized from the expression when reading, even if the input supplied a value. Use distinct wire names. For variants with multiple unnamed fields or custom validation, write the traits directly. Derived code needs `core::stringify!`, string length and byte access. The pinned standard core supplies them.

## Serialize and deserialize

For generic field, element and visitor methods, import `ravel::SerializerExt` or `ravel::DeserializerExt` alongside the base traits. Every serializer and deserializer gets these helpers automatically. Keep implementations of the primitive operations on the base traits. The extension traits group helpers that rely on the base operations.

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

- Built-in mappings include unit, booleans, signed and unsigned integers through 128 bits, finite `f32` and `f64`, UTF-8 `Text`, tuples of 1 through 16 elements, `Optional<T>`, externally tagged `Result<T, X>`, byte arrays, `Sequence<T, N>` and ordered `Map<T, N>` with unique `Text` keys. Both collections hold copyable values. Any fixed array of serializable elements can be written. To read arrays of other element types, use `Sequence`.
- `deserialize_any` dispatches to `Visitor`. `SeqAccess::next_element` and `MapAccess::next_entry` return typed values until `Optional::None`. The visitor decides how many entries to consume.
- Integer reads reject fractional or exponent tokens and check the target range. `serialize_number` accepts an exact decimal representation with optional fraction and exponent. It preserves every digit, including numbers outside the 64-bit range.

### Characters and replacement decoding

Native `&str` values use `Serializer::serialize_text`. Documents copy
directly into the remaining byte capacity. The default adapter stages up
to 256 bytes for implementations that only accept fixed arrays.

`Document::deduplicate_keys()` visits every object in a complete tree and
keeps the last value at each key's first position. It rejects incomplete
documents. Repeated keys require a second document during rebuilding.
Ordinary serialization preserves repeated entries for callers that need
to diagnose them.

A Rattle `char` serializes as one UTF-8 scalar through `serialize_char`.
The default `deserialize_char` asks for a string. The character visitor
rejects empty strings and multiple scalars, including a base letter
followed by a combining mark. Both the standalone and Rokio bootstrap
cores provide checked `char::from_u32`. The [scalar tests](tests/scalars.rt)
round-trip every Unicode scalar and reject surrogate code points.

Use `T::deserialize_in_place(&view, &mut value)` for a target with
`Drop`. The default implementation decodes a replacement first and
preserves the old value on failure. Custom implementations can reuse
storage. `IgnoredAny::deserialize` calls `deserialize_ignored_any` to
skip a validated subtree. The default calls `visit_unit`. Parsing the
original input still requires enough document storage for skipped data.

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
notation and uses scientific notation outside decimal orders -6 to 12 for
`f32` and -5 to 15 for `f64`.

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

`Decimal` owns up to 128 bytes of validated base-ten notation. Construct
one with `Decimal::from_str(b"-2.050E+01")`, `from_slice(bytes, len)`,
`from_i64`, `from_u64`, `from_i128` or `from_u128`. The type implements both serialization traits.
Use `as_str()` for an owned `Text` copy. Its `bytes()` and `len()` preserve the original spelling, including trailing
zeros, exponent signs and values larger than a machine integer.

`ValueRef::as_number` copies a number into a `Decimal`. Both types support
`is_i64`, `is_u64`, `as_i64`, `as_u64` and their `i128` and `u128` counterparts. These check the syntax and range
of an integer without converting through floating point. Borrowed document
numbers remain limited by the document's byte capacity.

## Borrow a tree

`Document<E, B>` is caller-owned storage. Each scalar costs one of the `E` event slots. Each array or object costs two plus its contents, including a string per key. The `B` bytes hold all decoded strings, keys and decimal spellings together. There is no separate depth limit. Choose capacities to fit the stack. `to_value` resets the document on entry and clears it on failure. Direct calls on the serializer may leave an unfinished document. Call `clear` before retrying.

`root()` returns a borrowed `ValueRef` only for a complete tree. Use `get`, `get_index`, `len` and the scalar accessors directly. Import `Deserializer` for `get_entry` and `copy_to`. The last method copies strings or numbers into an arbitrary caller buffer. Only `Text` and `as_str` apply the 128-byte string limit. Objects preserve repeated keys and insertion order. A named lookup rejects ambiguous matches with `Error::DuplicateKey`.

For linear scans use `children()`, which yields array elements or alternating object keys and values, skipping entire subtrees in constant time. Indexed lookup scans preceding entries, so repeated indexed reads, including typed collection decoding, can take quadratic time. Serialize a view directly to copy or re-encode just that subtree without recursion.

### Borrow typed fields

`from_value` produces owned values. To keep references into the document,
derive `BorrowDeserialize` and choose a type parameter for each borrowed
field type. The capacity in `BorrowedStr` is the document byte capacity.

```rust
use ravel::{BorrowDeserialize, BorrowedStr, Document, Optional, PathError, from_value_borrowed};

#[derive(BorrowDeserialize, Drop)]
struct Item<T> { title: T, note: Optional<T>, count: u8 }

fn read<'a>(doc: &'a Document<16, 256>) -> Result<Item<BorrowedStr<'a, 256>>, PathError> {
    from_value_borrowed(doc)
}
```

`BorrowedStr` and `BorrowedBytes` both read a document string without
copying its contents. Use `len`, `byte`, `equals` and `copy_to` to inspect
it. Byte indices refer to decoded UTF-8. Serialization emits a string
for `BorrowedStr` and uses `serialize_bytes` for `BorrowedBytes`. When a
payload starts at a nonzero offset, serialization uses a temporary buffer
of the document's byte capacity. Keep the document unchanged until the
last use of each borrow.

The derive accepts plain named structs as objects or positional arrays.
For wire names and defaults, use `borrowed_record!` to generate both
`Serialize` and `BorrowDeserialize`.

```rust
ravel::borrowed_record! {
    #[ravel(rename_all = "camelCase", deny_unknown_fields)]
    struct Profile<S> {
        #[ravel(alias = "name")]
        display_name: S,
        #[ravel(default = 7u8)]
        visit_count: u8,
    }
}
```

Both `name` and `displayName` are accepted, but supplying both is an
error. Serialization writes `displayName`. An explicit `rename` overrides
the container rule. The macro also accepts `skip`, `skip_serializing`,
`skip_serializing_if` and `skip_deserializing` with the same syntax as
`record!`. Skipping input consumes no array position. Missing trailing
positions require explicit defaults even for optional types. Borrowed
records do not support flattening.

Missing optional object fields and nulls decode to `Optional::None`.
Use tuples, `Sequence`, `Map`, a nested borrowed struct, or `ValueRef` as a
field type. Collections still require Copy items and maps own their Text
keys. Wrap an existing owned decoder in `Owned<T>` to mix the two APIs.
An owned decoder's error path stops at the wrapper. Use
`value.deserialize_borrowed()` for subtrees or `as_borrowed_str()` and
`as_borrowed_bytes()` for individual strings. See [tests](tests/borrowed.rt).

Machine-sized integers assume the x86-64 test target.

## Original object API

Implement `Encode::encode(&self)` to build an owned `Object` with `put`, and `Decode::decode(&Object)` to check the fields returned by `get`. Decoding borrows the object. The returned record owns its data, so it can outlive the object. Ravel uses fixed arrays and has no I/O or runtime dependency.

For the example `Record`, decoding an encoded value preserves the exact UTF-8 bytes of `name`, the signed 32-bit `count`, and the order of integers and nesting of `items`. Field order does not affect decoding. The example ignores additional supported fields. Re-encoding a record only writes its three declared fields.

| Value | Limit |
| --- | --- |
| Object | Eight unique keys, compared by UTF-8 bytes |
| Keys and string values | 128 UTF-8 bytes each |
| List | 64 tokens, with implicit outer brackets. Each integer, nested opening bracket and nested closing bracket costs one token. |

A missing field yields `Error::Missing(key)`. A present field of another type yields `Error::WrongType(key)`. Inserting an existing key returns `Error::Duplicate(key)` and preserves its original value. Invalid UTF-8 carries a byte offset. Out-of-range indices, over-capacity writes and unbalanced nested lists return distinct errors.

Map visitors can use `next_key()` followed by `next_value()` to choose
a different value type for each field. A second key before its value
returns `Error::Unbalanced`. A failed conversion leaves the cursor in
place. Decode an unwanted validated subtree as `IgnoredAny` to skip it.

## Owned strings and tuple conversions

Use `ravel::String<8192>` for an owned value larger than the 128-byte
`Text` limit. The capacity counts UTF-8 bytes. Choose enough space in
the document and output buffer as well. `push_str(&bytes, len)` checks
the prefix before appending. Read only the first `len()` bytes from
`as_bytes()`. Clearing a string resets its length and keeps its storage.
Object names and numeric tokens retain their separate limits.

A pair of `serialize` and `deserialize` functions in a module can convert
newtype structs, tuple positions and named enum fields. The JSON tests use
a one-based index on the wire.

```rattle
// Index uses a scalar on the wire. Indices uses an array.
ravel::record! { struct Index(#[ravel(with = slot)] pub u8); }
ravel::record! {
    struct Indices(
        #[ravel(with = slot)] u8,
        #[ravel(serialize_with = slot::serialize)] u8,
        #[ravel(deserialize_with = slot::deserialize, default = 7)] u8,
    );
}
```

On named variant fields put rename and alias attributes before the
conversion attribute. A missing trailing value uses its default. An
invalid present value fails that variant, allowing an untagged enum to
try its next candidate.

## Build and test

Use the self-hosted compiler from [Rattle 3237c1496](https://github.com/anthropics/rattle/tree/3237c1496bb7566637d2bacf51c67d8c984d4e56). Keep the upstream checkout named `rattle` beside `ravel` and `ravel-json`. The manifest uses the upstream standard core. Run the following from this repository for a quick test on x86-64 Linux.

```bash
mapfile -t inputs < <(sed 's/ /=/; s/ /,/g' crates)
rattle build --unproved --library-crates core --crate-name app --output ./test-app "${inputs[@]}" && ./test-app
```

For the bootstrap build, use `crates-bootstrap` in place of `crates`.
Rokio integrations use the same source with Rokio's bootstrap core.
Keep the Ravel, Ravel JSON and Rokio revisions together. The bootstrap
cores supply the runtime checks for Rust dialect modules on Linux x86-64.
Import `ravel::SerializerExt` and `ravel::DeserializerExt` for generic
field, element and visitor helpers.

### Proof scope

The expanded API has passed behavioral tests only. See the
[current proof status](PARITY.md#standard-core-and-bootstrap-builds). The verification
inputs here apply to the standard core manifest. The bootstrap adapters
have no formal verification.

The fast test skips verification. A verified build must pass the contracts, theorem and typing steps for the libraries, then check the application's theorem and Linux verdict. Include [proofs/Lib.antt](proofs/Lib.antt) as `--antt Lib.antt=proofs/Lib.antt` in this library's theorem step. It selects the standard core tactic.

The crate root uses plain Rattle. Modules marked `#![dialect(Rust)]` use runtime bounds and arithmetic checks, and integer casts there can truncate. A completed proof would cover safety under the declared contracts. It would allow panics and would not establish complete format correctness. Run the test program as a separate behavior check.

A successful test exits with zero. This build skips proofs. Use trusted
local fixtures only.

`DeserializeSeed` carries state into `SeqAccess::next_element_seed`, `MapAccess::next_key_seed` and `next_value_seed`. Failed conversions leave the cursor on the same item. Primitive arrays of booleans, integers and floats require exactly the destination length.

`Document::take()` returns the complete tree in independent storage of the same capacity and leaves a single null at the root. This copies the bounded buffers. An empty or unfinished document returns `Error::Unbalanced` and stays unchanged.

`Document::root_mut()` returns an exclusive `Slot` for a complete tree.
`select_key(key, len)` and `select_index(index)` descend on success.
Use `borrow_mut()` for a shorter selection while keeping the parent
cursor. Read through `get()`, replace from another document's
`ValueRef` with `replace`, or extract a subtree with `take`. A failed
lookup or edit leaves the selection and tree unchanged. Replacement
replays the enclosing tree into one temporary document. A nested take
also returns a full-capacity document. `sort_keys()` sorts just the
current object and `sort_all_objects()` includes its descendants.

`Document::sort_all_objects()` stably sorts each object's keys in UTF-8 byte order. It uses constant extra storage and quadratic time for wide objects. It preserves array order, repeated keys and number spellings. An incomplete document returns `Error::Unbalanced`.

`Serializer::serialize_entry` dispatches through `serialize_key` followed by `serialize_value`. Formats can specialize key encoding independently of value encoding.

`Serializer::collect_seq(items)` and `collect_map(pairs)` emit one item at a
time. Use `sequence.iter()` or `map.iter()` for borrowed items in insertion
order. Both cursors support `len`, `next` and `next_back`. To generate values
directly, implement `ravel::ser::Iterator` with an associated `Item` and
`next(&mut self) -> core::option::Option<Self::Item>`. Map items are pairs. The
bootstrap core lacks Rust's `IntoIterator`, and the opening callbacks take
no length hint. Collected items must support `Serialize` and `Drop`.

Pass `&mut iter` to keep the cursor. A failed element or entry consumes
that item and leaves the rest unread. The serializer stops before `end`
and may contain a partial compound. Clear a directly used document before
retrying. See the [collection tests](tests/collect.rt).

Both `core::option::Option<T>` and `ravel::Optional<T>` map missing fields and null values to `None` in derived records. Explicit defaults take precedence on missing fields. Present values of the wrong type remain errors. Custom types may override `Deserialize::missing_field`.

### Editing sequences

Format adapters can implement `Deserializer::sequence_len` and
`get_index` for an alternate list view. Both `Sequence` and
`deserialize_seq` use that length, including `SeqAccess::size_hint`.
The default accepts arrays only. Tuple decoding uses `tuple_len`
separately. The Raxum form adapter uses this distinction to expose
one scalar as a singleton list and a map as ordered pairs.

`Deserializer::is_none<T>` controls absent values for `Optional<T>` and
`core::option::Option<T>`. It defaults to null. A text format can also check
`T::is_numeric_or_bool()` when deciding how to interpret an empty
component. This leaves ordinary document and JSON semantics unchanged.

`Sequence<T, N>` supports `get_mut`, `insert`, `remove`, `swap_remove`,
`pop`, `truncate`, `clear`, `capacity` and `is_empty` for copyable elements.
Insertion accepts indices through the current length. Removal requires an
existing index. An invalid index or a full destination leaves the sequence
unchanged. Use `remove` to preserve order or `swap_remove` to fill the
vacated slot with the final element in constant time.

### Typed visitor callbacks

Use the numeric `deserialize_i8` through `deserialize_i128` methods, their
unsigned counterparts, or `deserialize_f32` and `deserialize_f64` to check
the requested type before invoking a visitor. Small integer callbacks
forward to the matching signed or unsigned 64-bit callback by default.
The default `visit_number` tries unsigned and signed 64-bit integers,
then 128-bit integers, then f64. Override it for original decimal text
or exact handling of numbers beyond 128 bits.

`deserialize_option` calls `visit_none` for null and `visit_some` otherwise.
Newtypes forward the input to `visit_newtype_struct`. Structs accept
maps or sequences. Tuples check length before visiting. The Rattle
methods take a mutable visitor and omit Serde's static type and field
names. String callbacks borrow the input deserializer. Document views
call `visit_borrowed_str`. Both that callback and `visit_string` forward
to `visit_str` by default. The latter also receives the temporary UTF-8
view from the default `visit_char`. These callbacks do not transfer
ownership or extend the input lifetime.

### Record aliases and positional inputs

In `record!`, use `#[ravel(rename = "newId", alias = "oldId")]`
to accept either spelling and serialize only the canonical name.
List aliases after any rename and before any default. Multiple
`alias = "..."` entries are allowed. Two input names for the same
field are a duplicate key. Keep each field's spellings distinct from
those of other fields.

Derived named structs and `record!` also read arrays in declaration
order. Skipped fields consume no element. Only explicit defaults allow
omitting trailing elements, even for optional fields. Extra elements
return `Error::Index`. See [record tests](tests/derive.rt).

### Enum visitors

`Deserializer::deserialize_enum` passes a bare string or a one-entry
object to `Visitor::visit_enum`. Consume `EnumAccess` with `variant` or
`variant_seed` to decode the tag. The returned `VariantAccess` exposes
`unit_variant`, `newtype_variant`, `newtype_variant_seed`, `tuple_variant`
and `struct_variant`. A bare string can only represent a unit. Tuple
payloads must have the requested length. Struct payloads accept a map
or sequence. These are concrete access types over a Ravel deserializer
and omit Serde's static field and variant name lists. See the
[custom visitor](tests/access.rt).

### Flattened records

Inside `ravel::record!`, mark a named record or `Map<T, N>` field with
`#[ravel(flatten)]` to emit its entries directly in the surrounding object.
A flattened record requires object input. Multiple named records can be
flattened and nested. Use distinct field names and aliases across the
records. Overlapping names are not resolved by consumption order.

A flattened map receives keys left over after the outer and nested
records' names and aliases have been excluded. Put one such map last
among the flattened fields. Its capacity counts only the remaining
entries. Key names use the existing 128-byte text limit. The lookup
scans the schema for each candidate key and allocates no temporary
document. Scalars and unimplemented custom flattening return
`Error::TypeMismatch`. See [the round trip](tests/derive.rt).

### Directional field options

Inside `record!`, use `#[ravel(skip_serializing)]` for an input-only
field. It still participates in decoding, so provide a default if the
field can be missing. Use `#[ravel(skip_deserializing = 5)]` to initialize
an output-only field locally. It consumes no positional input.

`#[ravel(skip_serializing_if = zero, rename = "n", default = 0)]` omits
the entry when `fn zero(value: &u32) -> bool` returns true. Supply a
function identifier and put the directional option before rename, aliases
and defaults. The predicate only runs during serialization. See
[the directional record tests](tests/derive.rt).

### Custom field codecs

Use `record!` on an owned named struct to change a field's wire format.
For example, [the switch test](tests/derive.rt) stores a Boolean as
the integer 0 or 1. Its `Flag` type needs neither serialization trait.

```rust
#[ravel(serialize_with = write_flag, deserialize_with = read_flag, alias = "old", default = Flag(false))]
is_on: Flag,
```

The encoder takes `&Flag` and `&mut S` for `S: ravel::Serializer` and
returns `Result<(), ravel::Error>`. Write exactly one value. The decoder
takes `&D` for `D: ravel::Deserializer` and returns
`Result<Flag, ravel::Error>`. Use `input.deserialize_value::<u8>()`
to read the wire value before validating it.

For a pair of functions named `serialize` and `deserialize` in the same
module, use `#[ravel(with = binary)]`. See the [binary adapter](tests/derive/binary.rt).
Nested paths such as `with = codecs::binary` work too. Each function
has the same signature as its corresponding hook above.

Either hook can stand alone. Give function paths in the order
shown, followed by optional rename, aliases and default. A missing field
with a custom decoder requires an explicit default to be accepted, even
for an optional type. Defaults bypass the decoder. A present null goes
through the decoder. The same rules apply to positional input.

### Untagged enums

Use the container option inside `record!` to try alternatives in declaration
order. A successful variant serializes as its payload without a wrapper.

```rust
ravel::record! {
    #[ravel(untagged)]
    enum Input { Small(u8), Large(u32), Entry { id: u32 }, Pair(u32, bool), Empty }
}
```

Here 4 decodes as Small, 300 as Large, and null as Empty. Named variants
match objects only. Plain tuple variants require the exact array length.
Alternatives read the same immutable document, which can mean repeated
work for overlapping schemas. If all attempts fail, decoding reports
`Error::UnknownVariant`. This form applies to the whole enum and does
not support per-variant options. See [derive tests](tests/derive.rt).

### Tagged enums

```rust
ravel::record! {
    #[ravel(tag = "type", content = "data")]
    enum Event { End, Id(u8), Pair(u8, bool), Open { id: u8 } }
}
```

Adjacent tagging encodes a discriminator and a sibling payload. Unit
variants omit the payload. An explicit null also decodes as a unit.
Two-element inputs can supply the tag and payload positionally.
For internal tagging use `#[ravel(tag = "type")]` with unit,
named or single-field variants. The latter may wrap a named record,
map, internally tagged enum or unit. For example, `Open(User)` emits the
tag alongside the fields of `User`. The decoder hides the outer tag from
the payload, even for strict records and nested maps. Use distinct names
for each tag and payload key. Positional records can also follow a leading
discriminator in an array. Scalars cannot contribute object entries.
Internal tuple variants, numeric tags and per-variant options remain
unsupported.

Object field order is immaterial. Duplicate input tags and direct named-variant
conflicts return errors at runtime. Missing newtype content uses the wrapped
type's missing-field policy. See [shape tests](tests/shapes.rt).

### Record containers

In `ravel::record!`, put `#[ravel(deny_unknown_fields)]` before a
named struct to reject unrecognized object keys with
`Error::UnknownField(Text)`. Renames and aliases count as recognized names.
Skipped input fields do not. Positional input keeps the usual length checks.
Use this option on closed records without flattened maps. Ordinary records
still ignore extra keys.

Use `#[ravel(transparent)]` on a named struct with one plain field to
delegate serialization and deserialization directly to its field type.
See [the examples](tests/derive.rt).

Formats that expose both named and ordered fields can override
`Deserializer::tuple_len` and `get_index` for heterogeneous tuples.
The default requires an array. Tuples still reject length mismatches
with `Error::Index`. This lets the Raxum path adapter decode a route's
captures by name or in pattern order. Both tuples and tuple structs
call `check_tuple_struct_len` before decoding their elements.

Primitive integer, floating point, boolean and character decoders call
`Deserializer::expect_scalar` before conversion. A text format can
record the requested type for diagnostics even when the implementation
reads a wider integer first. The hook defaults to doing nothing.
`isize` and `usize` use the 64-bit Serde wire types. Unit decoding calls
`deserialize_unit`, so adapters can accept a unit in a format-specific
way. The document decoder still requires a null value.

### Naming all fields

Use `#[ravel(rename_all = "camelCase")]` above a named struct inside
`ravel::record!` to map `user_id` to `userId` in both directions.
The supported Serde field rules are `lowercase`, `UPPERCASE`, `PascalCase`,
`camelCase`, `snake_case`, `SCREAMING_SNAKE_CASE`, `kebab-case` and
`SCREAMING-KEBAB-CASE`. As in Serde, lowercase and snake_case leave
field identifiers unchanged. Case conversion affects ASCII letters.

An explicit field rename overrides the rule. Aliases still refer to
literal input keys. Combine with `deny_unknown_fields` in the same
container attribute. Positional decoding is unchanged. The rule applies
to this struct's fields only.

### Naming enum variants

The same eight `rename_all` rules apply to enum variants in `record!`.
Use just the naming rule for external tags or combine it with `tag`
and optional `content` for internal and adjacent representations.

```rattle
ravel::record! {
    #[ravel(rename_all = "snake_case", tag = "kind")]
    enum Job { StartNow { job_id: u32 }, HTTPReady }
}
```

The wire names are `start_now` and `h_t_t_p_ready`. As in Serde, each
capital begins a word. Variant fields retain their original names by default.
The conversion handles ASCII letters and returns `Error::Capacity` if
separator insertion exceeds 128 bytes. Use `rename_all_fields` to apply a separate
struct field rule to every named variant.

```rust
ravel::record! {
    #[ravel(tag = "event_type", rename_all = "snake_case", rename_all_fields = "camelCase")]
    enum Event { CreateUser { user_id: u8 }, NoOp }
}
```

The first variant above encodes as `{"event_type":"create_user","userId":1}`
for user 1. External, internal, adjacent and untagged enums support the
field rule. Tag and content keys stay literal. Tuple elements and nested
types retain their own representations. A field renamed to the internal
tag produces `Error::DuplicateKey` during encoding and decoding. Serde can
diagnose this at derive time. The same check covers field aliases that
conflict with the internal tag.

### Enum overrides and input aliases

Inside `record!`, use separate attributes in this order on each variant.
The attributes are optional. Repeat `alias` for additional accepted names.

```rust
ravel::record! {
    #[ravel(tag = "action", rename_all_fields = "camelCase")]
    enum Action {
        #[ravel(rename = "edit")]
        #[ravel(alias = "update")]
        #[ravel(rename_all = "kebab-case")]
        EditUser {
            #[ravel(alias = "uid")]
            user_id: u8,
            #[ravel(rename = "active")]
            is_active: bool,
        },
    }
}
```

For example, `{"action":"update","uid":2,"active":true}` encodes back
as `{"action":"edit","user-id":2,"active":true}`. A field's explicit
`rename` wins over the variant's `rename_all`, which wins over the enum's
`rename_all_fields`. Aliases are literal input names. Supplying both
`uid` and `user-id` gives `Error::DuplicateKey`. For untagged enums the
decoder can try the next variant. The attribute syntax is more limited
than Serde's. Use one option per attribute in the order shown, with
field renames before field aliases.

### Accepting new tags

Use `#[ravel(other)]` on the final unit variant of an externally,
internally or adjacently tagged enum to accept unknown tag names.
Known variants and their aliases still validate their payloads. The
catch-all consumes a unit payload under the usual rules for that
representation. It serializes with its own name or rename and loses
the original tag.

```rust
ravel::record! {
    #[ravel(tag = "kind")]
    enum Message {
        Count { n: u8 },
        #[ravel(other)]
        Unknown,
    }
}
```

Here `{"kind":"Later","n":3}` decodes as `Message::Unknown`.
Both `{"kind":"Count"}` and `{"n":3}` fail.

### Mixing tagged variants with untagged fallbacks

Put `#[ravel(untagged)]` last among the variant's attributes and group
all such variants at the end. This works with external, internal and
adjacent tags.

```rust
ravel::record! {
    #[ravel(tag = "t", content = "c")]
    enum Message {
        Known(u8),
        #[ravel(untagged)]
        Legacy { c: bool },
        #[ravel(untagged)]
        Raw(u8),
    }
}
```

The decoder tries the tagged representation first. A missing tag, unknown
tag or invalid payload lets each fallback try the original input in order.
For example, `{"t":"Known","c":true}` decodes as `Legacy { c: true }`
and writes back as `{"c":true}`. A bare number selects `Raw`. Serialization
uses the selected variant directly. When every attempt fails, the decoder
returns `Error::UnknownVariant`. The macro rejects a tagged variant after
a fallback.

### Directional names and skipped variants

A variant can have different names on input and output. Put the rename
first, then aliases, the field naming rule and finally a skip attribute.

```rust
ravel::record! {
    enum Message {
        #[ravel(rename(serialize = "current", deserialize = "legacy"))]
        #[ravel(alias = "v1")]
        Update(u8),
        #[ravel(skip_serializing)]
        Import(u8),
        #[ravel(skip_deserializing)]
        Export(u8),
        #[ravel(skip)]
        Local,
    }
}
```

Both `{"legacy":2}` and `{"v1":2}` encode back as `{"current":2}`.
Add `current` as an alias to accept that spelling too. A one-sided
rename leaves the other direction subject to the enum's `rename_all`.

A skipped write returns `Error::UnknownVariant` before emitting the
variant. Skipping a read removes both the name and its aliases from
consideration. Untagged input tries the remaining alternatives in order.
A variant with `skip` remains constructible and its payload needs neither
wire trait. Use only one skip attribute per variant.

### Defaults and skips on named variant fields

After any rename and aliases, add one field policy. For example,

```rust
fn zero(n: &u8) -> bool { *n == 0 }

ravel::record! {
    enum Request {
        Save {
            #[ravel(skip_serializing)]
            pin: u8,
            #[ravel(alias = "quantity")]
            #[ravel(skip_serializing_if = zero, default = 0)]
            count: u8,
            #[ravel(skip_deserializing = 5)]
            server: u8,
        },
    }
}
```

Here `pin` is required on input and omitted from output. Missing `count`
becomes zero, so the serializer omits it. An explicit null or duplicate
alias still fails. The decoder ignores incoming `server` and sets it to
five. Use `default = expr` alone to fill only an absent field, or
`skip = expr` to ignore a field in both directions and initialize it
locally. An input-only field can use `skip_serializing, default = expr`.

These options apply to named fields across all four representations.
External and internal positional input skips locally initialized fields
without consuming an element. Untagged decoding can fall through to a
later variant when a present value fails to decode. For whole variants
use the skip attributes above. See [the tests](tests/derive.rt).

### Tuple field defaults and skips

`record!` accepts attributes on tuple structs and on external, adjacent
and untagged tuple variants with 2 through 16 elements.

```rust
fn is_zero(value: &u8) -> bool { *value == 0 }

ravel::record! {
    struct Counts(
        pub u8,
        #[ravel(skip = 7)] u8,
        #[ravel(skip_serializing_if = is_zero, default = 0)] pub u8,
    );
}
```

`Counts(1, 9, 0)` writes as `[1]`. Decoding that array yields
`Counts(1, 7, 0)`. A skipped field needs neither wire trait.
`skip_deserializing = expr` also initializes a local field without
consuming input, but writes its value. `skip_serializing` reads a field
and omits it on output. Pair either serialization skip with
`default = expr` to accept a missing trailing element. Omitting a
middle element shifts later values left. No placeholder is inserted.

Defaults apply only after the input ends. Extra values and missing
required elements return `Error::Index`. A present value must decode
as its declared type. Fixed-arity adapters can override
`Deserializer::check_tuple_struct_len` to check the number of input
fields before applying defaults. Ordinary arrays and unannotated tuples
keep their fixed length. Single-field newtypes use the scalar derives.
See [tuple shape tests](tests/shapes.rt).

### Binary values

`ByteBuf<N>` uses `Serializer::serialize_bytes` and
`Deserializer::deserialize_byte_buf`. It accepts an array of integers
from 0 through 255 or the bytes of a decoded string. Its length can be
less than capacity. Read only the first `len()` bytes of `as_bytes()`.
The byte visitor hooks receive a borrowed input view and use `copy_to`
for caller-owned storage. This differs from Serde's owned Vec handoff.
A value longer than N returns `Error::Capacity`.

### Custom display and externally tagged variants

`Serializer::collect_str(&value)` invokes `ravel::ser::Display::fmt`
once. Write valid UTF-8 fragments with `Formatter::write_str(bytes, len)`
and compose integers, bools, chars, Text and custom Display values with
`Formatter::write(&value)`. The formatter buffers at most 4096 UTF-8 bytes
and calls `serialize_str` only after successful formatting. Propagate
each write failure. The destination handles escaping. This bootstrap
trait covers a subset of Rust's Display implementations.

Derived externally tagged tuple and named-field variants call
`serialize_tuple_variant(tag, len)` or `serialize_struct_variant(tag, len)`.
Here len is the tag's byte length. Emit elements or fields, then call
`end_variant()` once. The default closes both the body and the outer
map. A serializer using a different representation can override these
hooks together. Ravel uses a single mutable serializer and omits Serde's
enum name, numeric variant index and length hints.

### Locating a failed decode

`from_value_with_path(&document)` returns the same typed result as
`from_value` on success. On failure, `PathError::into_inner()` recovers
the original error. Read `failure.path.as_bytes()` up to
`failure.path.len()` for a diagnostic such as `rows[1].id`.
A missing key points at its containing object. The root has an empty
path. Paths longer than 128 bytes set `is_truncated()` and return no
partial text. Keys can contain dots, brackets and control characters.
Escape the diagnostic when logging it. Use a JSON pointer for lookup.

For custom implementations, decode children through `field`, `element`
or `child.deserialize_value::<T>()`. Direct calls to `T::deserialize`
can bypass the child location. Each tracked read uses a synchronous
cursor scoped to that call. On error it walks the document to the
failed node, skipping unrelated subtrees. The inclusive token indices
`start_token()` and `end_token()` count keys and closing markers.
See [the tests](tests/path.rt) for direct and over-capacity paths.
