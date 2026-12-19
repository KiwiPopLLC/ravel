# Compatibility with Serde

[Reference source](https://github.com/serde-rs/serde/tree/0233d417233589e5429d6235cacdb93d738d543a/serde_core/src) · [Upstream tests](https://github.com/serde-rs/serde/tree/0233d417233589e5429d6235cacdb93d738d543a/test_suite/tests) · [Build and test](README.md#build-and-test)

## Data model and derives

| Workflow | Ravel checks |
| --- | --- |
| Implement serializers, visitors, seeds and collections | [Access](tests/access.rt), [collectors](tests/collect.rt) |
| Round-trip scalars, wide integers and fixed storage | [Scalars](tests/scalars.rt), [numbers](tests/wide.rt), [document edits](tests/tree.rt) |
| Derive structs, enum representations and field attributes | [Derives](tests/derive.rt), [tuple and variant shapes](tests/shapes.rt) |

Use ordinary derives for simple types and `record!` to consume Ravel
attributes. The JSON adapter exercises the same traits on wire input.
The Raxum path adapter also checks the declared tuple struct width
before accessing any capture.

Trailing untagged variants follow Serde's [mixed enum tests](https://github.com/serde-rs/serde/blob/0233d417233589e5429d6235cacdb93d738d543a/test_suite/tests/test_annotations.rs#L1611).
The [document tests](tests/derive.rt) check precedence, skipped reads,
overlapping numbers and flattened output. Recursive boxed payloads from
the upstream example remain outside the bounded model.

The optional [path-aware decoder](tests/path.rt) follows the field and
index notation used by [serde_path_to_error](https://github.com/dtolnay/path-to-error).
It captures up to 128 bytes of display text. Custom seeds, tagged
payloads and speculative decoders can report an enclosing value or
a previously attempted child.

The [catch-all tests](tests/derive.rt) exercise
[Serde's unit fallback](https://github.com/serde-rs/serde/blob/0233d417233589e5429d6235cacdb93d738d543a/test_suite/tests/test_de.rs#L1731).
Across three tag representations, 1,269 JSON inputs matched Serde on
rejection or reserialized output. The macro rejects non-unit, non-final
and fully untagged uses of `other`. Combining it with a skip policy on
the same variant is unsupported.

The [access tests](tests/access.rt) cover sequence length and primitive
type hints. The Raxum form adapter also exercises alternate sequence
views for repeated fields and ordered pairs. Plain documents keep
array-only sequence access and treat only null as absent.

## Native strings and repeated keys

[Scalar tests](tests/scalars.rt) check native string serialization and
capacity errors. [Document tests](tests/tree.rt) verify that explicit
key deduplication preserves the last value and rejects incomplete input.
The JSON adapter compared native strings and repeated keys with
serde_json across 2,048 literal expressions and 32 nested objects.

[Custom field hooks](tests/derive.rt) follow Serde's
[annotation tests](https://github.com/serde-rs/serde/blob/0233d417233589e5429d6235cacdb93d738d543a/test_suite/tests/test_annotations.rs#L1080).
Across 1,593 JSON inputs the ports matched Rust's decode rejection,
encode rejection or exact output bytes. Cases included positional
records, aliases, unknown and duplicate fields, missing values, nulls
and integer boundaries. The comparison used a required one-based index,
a decode-only field and an encode-only field. The same cases passed
with standalone functions and with a nested `with` module plus qualified
paths for the two directional hooks.

## Standard core and bootstrap builds

The same library sources and test programs passed with both [the upstream
core](crates) and [the bootstrap core](crates-bootstrap). The standard
manifest needs the pinned Rattle checkout as a sibling. Rokio integrations
use Rokio's bootstrap core. Both bootstrap cores rejected out-of-range
indexing, arithmetic overflow and division by zero in separate test processes.

The proof check on the expanded API is incomplete. The pinned compiler
checked the logic and the standard core contracts. The Ravel contracts
step stopped with SIGTRAP under a 14,500,000 KiB virtual memory limit
after earlier runs approached the machine's memory limit. This prevented
checking the Ravel and Ravel JSON theorems. The behavioral results here
carry no formal safety guarantee.

In a separate check, adding only `src/string.rt` and its public export to
Ravel revision `451c124` passed `contracts`, `theorem` and `typing` at
type depth 2. That check excludes the other changes on this branch.

## Typed strings and field conversions

The [string tests](tests/string.rt) exercise `ravel::String<N>` with
caller-selected storage. The JSON adapter round-tripped an 8,192-byte
string and rejected the same input with one byte less space. The [derive
tests](tests/derive.rt) and JSON integration cover custom field conversions.
Across 890 newtype, tuple and enum inputs the adapter matched Serde's serialized
bytes or rejection stage, including missing defaults, alias collisions
and failed conversions.

## Remaining differences

* Field hooks cover owned named records, newtype structs, tuple structs and
  tuple variants of arity 2–16, and named variant fields. Newtype enum
  variants and borrowed derives lack field hooks. Paths use identifiers separated by `::`.
  The attribute accepts no quoted paths or generic arguments.

* Native strings serialize directly into documents. The default
  `serialize_text` adapter for custom serializers holds 256 bytes.

* Documents and collections have caller-selected capacities. Text and
  owned decimal tokens hold 128 bytes. Tuple implementations cover
  through 16 elements. The bounded map and sequence types require
  copyable elements.
* [Borrowed decoding](tests/borrowed.rt) uses a separate
  `BorrowDeserialize` trait tied to the document lifetime. Its derive
  supports plain named structs. `borrowed_record!` adds renaming, aliases,
  strict field checks, skips and defaults. It does not implement the full attribute
  grammar or Serde's generic deserializer lifetime model. Four compiler
  checks rejected returning a local borrow, clearing, taking and reparsing
  a document while a typed view remained live.
* The attribute grammar is narrower than Serde's. Defaults use explicit
  expressions. Flattened maps require disjoint keys. Internally tagged
  tuple variants are unsupported. Check alias collisions and missing
  fields at decode time.

## Reproducing the checks

Follow the README for the manifests and any fixtures. The linked Rattle tests
exercise this port. The Rust links identify the reference behavior. The
self-hosted compiler's `--unproved` mode compiles these tests without
verifying source contracts. Run the resulting programs to check behavior.
