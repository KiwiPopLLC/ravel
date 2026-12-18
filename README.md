# Ravel

Ravel is a planned serialization library for [Rattle](https://github.com/anthropics/rattle). The goal is to describe how a type maps to data once and reuse that description across formats.

**Status** — Design stage. No implementation has been released.

## First milestone

Round-trip a record containing a string, a number, and a list through an in-memory encoder and decoder. Specify which values must survive the round trip unchanged and how decoding reports a missing field.

[Ravel JSON](https://github.com/KiwiPopLLC/ravel-json) will be the first format implementation.
