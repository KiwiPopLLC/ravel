# Ravel

A bounded, format-independent serialization library for [Rattle](https://github.com/anthropics/rattle). The [reference schema](src/record.rt) and [round-trip tests](tests/main.rt) show how to share one field mapping with [Ravel JSON](https://github.com/KiwiPopLLC/ravel-json).

## Mapping a type

Implement `Encode::encode(&self)` to build an owned `Object` with `put`, and `Decode::decode(&Object)` to check the fields returned by `get`. Decoding borrows the object. The returned record owns its data, so it can outlive the object. Ravel uses fixed arrays and has no I/O or runtime dependency.

For the example `Record`, decoding an encoded value preserves the exact UTF-8 bytes of `name`, the signed 32-bit `count`, and the order of integers and nesting of `items`. Field order does not affect decoding. The example ignores additional supported fields. Re-encoding a record only writes its three declared fields.

| Value | Limit |
| --- | --- |
| Object | Eight unique keys, compared by UTF-8 bytes |
| Keys and string values | 128 UTF-8 bytes each |
| List | 64 tokens, with implicit outer brackets. Each integer, nested opening bracket and nested closing bracket costs one token. |

A missing field yields `Error::Missing(key)`. A present field of another type yields `Error::WrongType(key)`. Inserting an existing key returns `Error::Duplicate(key)` and preserves its original value. Invalid UTF-8 carries a byte offset. Out-of-range indices, over-capacity writes and unbalanced nested lists return distinct errors.

## Reproduce the checks

Use Linux, Rustup, Git, Bash, GNU utilities, Python 3 and a C toolchain.
On ARM Linux install x86-64 QEMU user mode.
Use paths without whitespace. From this checkout, set up the sibling
Rattle tree once, then run the checks.

```bash
git clone https://github.com/anthropics/rattle.git ../rattle
git -C ../rattle checkout --detach 3237c1496bb7566637d2bacf51c67d8c984d4e56
rustup toolchain install nightly-2026-08-15 --profile minimal
(cd ../rattle/antt && cargo +nightly-2026-08-15 build --locked --release -p antt \
  --config profile.release.lto=false --config profile.release.codegen-units=16)
bash tools/test.sh ../rattle
```

The tests execute x86-64 Linux programs produced by Rattle Stage 0 with a
minimal bootstrap core. Stage 0 uses `--unproved` and does not verify source
contracts or borrows. Restrict this experiment to trusted local inputs.
