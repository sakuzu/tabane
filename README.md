# Tabane

[日本語](README.ja.md)

Tabane is a binary format for sets of rows. It writes rows as blocks of columns, names each block by
the SHA-256 of its content, and lists the blocks in a manifest.

- The same rows, with the same keys and stem and cut at the same sizes, give the same bytes in every
  implementation. The digest of a block says what it holds, so it serves as a cache key and as a
  check of what was received
- Two versions of a set of rows share the blocks that did not change. A reader that holds one version
  fetches only the blocks it does not hold
- A reader gets columns as typed arrays, without an object per row
- Points (lines, polygons and the like, of 2 to 4 dimensions) are a type of column, written in few
  bytes and read back bit for bit. Nothing is rounded, and every NaN is read back as one NaN

This repository holds the specification and the test vectors. The implementations are:

- [tabane-ts](https://github.com/sakuzu/tabane-ts): TypeScript, `@sakuzu/tabane` on npm
- [tabane-go](https://github.com/sakuzu/tabane-go): Go, `github.com/sakuzu/tabane-go`

## How it works

```text
rows ──▶ pages ──▶ blocks ──▶ files, one per block, stored under the digest of the block
         columns   a run of         ▲
         of about  pages            │ digest
         1,000 rows            manifest: the blocks of the set, in order, each with its
                               number of rows, its extent and its range of keys
```

A row has an id and values in columns you name. A column has one of four types.

- `shape`: points, as one point, a list, a list of lists, and so on
- `flag`: set or not
- `value`: one value per row
- `struct`: an object per row, written as a column per key

Values are those of JSON, and also dates, times, decimals, 64-bit integers, bytes and others.

To change a set of rows, write the blocks that hold the changed rows again, and a new manifest. The
other blocks and their files stay as they are. A block is written again whole, and it holds at least
one page.

## When to use it

Tabane fits when:

- many readers hold copies of a large set of rows that changes a little at a time
- the rows are kept in storage by content, such as an object store behind a cache
- programs in different languages must agree on the bytes or on a hash of the same rows
- rows carry shapes, and a reader wants the coordinates as arrays

Another format fits better when:

- you query files with existing tools (databases, data frames). Use
  [Apache Parquet](https://parquet.apache.org/), which they read. Nothing but the implementations
  above reads Tabane
- you pass columns between processes in memory. Use [Apache Arrow](https://arrow.apache.org/), whose
  layout is made to be used without decoding
- you write single rows at a high rate. Use a database: changing one row in Tabane writes its block
  again
- a person reads or edits the data. Use JSON or CSV

Parquet and Arrow leave the encoding of a column to the writer, so two writers may give different
bytes for the same rows. In Tabane the format settles it. The writer only chooses the
keys of the rows, the stem they follow (the start that keys share), and the sizes at which pages and
blocks are cut, which have defaults.

Tabane does not say what the columns mean, does not index or search rows, and does not merge the
changes of several writers.

## Documents

- [tabane-ts](https://github.com/sakuzu/tabane-ts#readme) and
  [tabane-go](https://github.com/sakuzu/tabane-go#readme): how to install and use it. Start here to
  use Tabane in a program
- [GUIDE.md](GUIDE.md): the format explained, following one example down to its bytes
- [SPEC.md](SPEC.md): the specification, for those who write an implementation
- [vectors/](vectors/README.md): the test vectors every implementation passes
- [CHANGELOG.md](CHANGELOG.md): the versions
- [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md): how to report a problem

## Versions

The bytes of the format do not change within a major version: what is written by one version of the
format is read by every version of the same major. [SPEC.md](SPEC.md#the-version) gives the rule. The
implementations have versions of their own.

## License

Copyright 2026 SAKAIDA Atsushi. Licensed under the Apache License 2.0 ([LICENSE](LICENSE)).
