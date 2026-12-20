# Ravel and Ravel JSON compatibility

The references are [Serde's data model](https://serde.rs/data-model.html),
[derive attributes](https://serde.rs/attributes.html) and the
[serde_json API](https://docs.rs/serde_json/). The target is the Rattle
core in the [pinned toolchain](AGENTS.md). The two libraries have separate
repositories. Use a matching checkout of
[Ravel JSON](https://github.com/KiwiPopLLC/ravel-json).

## Ravel

| Capability | Rattle API and examples |
| --- | --- |
| Scalars, exact numbers and numeric visitors | Checked integers through 128 bits, binary32 and binary64, characters, booleans, null, bounded `Decimal` and growing `ExactNumber`. See [wide](tests/wide.rt), [floats](tests/floats.rt) and [exact](tests/exact.rt). |
| Optional and tagged results | Both option types distinguish omitted fields from ill-typed values. Result reads the tag before the payload. See [core types](tests/standard.rt). |
| Sequences, maps, structs, tuples and sets | Arrays and borrowed slices, fixed or growing sequences, insertion-ordered sets, bounded or growing UTF-8 maps and flattened maps. See [collections](tests/collections.rt) and [maps](tests/maps.rt). |
| Stateful decoding | Visitors, seeds, sequence and map cursors, external enum access and ignored subtrees. See [access](tests/access.rt). |
| Derives | Named records, generic shapes, tuple and unit structs, transparent wrappers, external, internal, adjacent and untagged enums. See [shapes](tests/shapes.rt) and [enums](tests/enums.rt). |
| Schema changes | Separate wire names for reading and writing, case conversion, aliases, skips, defaults, strict unknown fields, flattening, field adapters and whole-type adapters. See [templates](tests/templates.rt) and [codecs](tests/codecs.rt). |
| Borrowing | `BorrowDeserialize` keeps references tied to their backing storage. Optional fields, arrays, tuples and growing lists can hold borrowed strings. See [borrowing](tests/borrowed.rt). |

## Ravel JSON

| Capability | Rattle API and examples |
| --- | --- |
| Input | Fixed buffers, runtime slices and strings, synchronous readers, typed reads and borrowed records. [Direct borrowing](https://github.com/KiwiPopLLC/ravel-json/blob/main/tests/borrow.rt) retains input slices for unescaped strings. Escaped strings can borrow decoded document storage. |
| Output | Bounded buffers, owned UTF-8 bytes, compact or indented output and [streaming sinks](https://github.com/KiwiPopLLC/ravel-json/blob/main/tests/sink.rt). A failed sink can retain a prefix. |
| Multiple values and fragments | [ByteStream](https://github.com/KiwiPopLLC/ravel-json/blob/main/tests/runtime.rt), fixed streams and incremental readers. A raw fragment preserves original spelling. Typed decoding and embedding are separate operations. |
| Values | Fixed and dynamic documents, JSON literals, [RFC 6901 pointers](https://github.com/KiwiPopLLC/ravel-json/blob/main/tests/paths.rt), batch add, replace, remove, set, [take and nested sorting](https://github.com/KiwiPopLLC/ravel-json/blob/main/tests/values.rt). |
| Object keys | Ordinary maps use strings. The [key_pairs adapter](https://github.com/KiwiPopLLC/ravel-json/blob/main/tests/keys.rt) handles typed keys and retains repeated entries. |
| Errors | Structured causes, byte offsets, computed line and byte column, schema context and signed I/O codes. |

## What differs

- Borrowed document views are immutable. Edits rebuild a document, leaving
  previously borrowed data valid. A failed batch cannot publish partial edits.
- Dynamic lookup takes the last matching key. Bounded lookup rejects
  ambiguity. Iteration preserves duplicates in source order. Call
  `validate_unique` to reject duplicates throughout a tree.
- Fixed-capacity APIs have explicit limits. Derived names use 128-byte
  `Text` and up to four aliases per field or variant. Tuple codecs cover
  one through sixteen positions. Dynamic scalar and tree storage grows
  subject to address space and allocation failures.
- The derive grammar supports simple type parameters and a separate
  one-lifetime borrowed record derive. It does not cover every combination
  of Serde attributes. Use a checked adapter for custom conversions,
  foreign types or a wrapped record with flattened fields.
- Ravel uses the Rattle core. It does not emulate Cargo feature switches,
  Rust procedural macro paths, ownership wrappers or platform types that
  would require a runtime dependency. Explicit storage, trait adapters and
  fallible operations keep the bounded path usable with core alone.

## Verification boundary

The [build instructions](README.md#build-and-test) distinguish executable
tests from AnTT checks. The theorem and typing checks on Ravel JSON and
the test programs use dependency contracts. Ravel's
[page-backed storage](src/growing.rt) still has open obligations for raw
pointers, initialized slices, page operations and destruction. Until those
are discharged, there is no end-to-end verified executable. The proofs
also do not establish equivalence with all Serde behavior.
