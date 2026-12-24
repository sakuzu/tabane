# Changelog

All notable changes to the Tabane format and its test vectors are recorded here. This file
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). The versions are those of the
format, apart from the versions of its implementations, and each version published is tagged
`vX.Y.Z`.

## [1.0.0] - 2026-12-24

The first version. The bytes it gives stay as they are for as long as the major version is 1
([The version](SPEC.md#the-version)).

### Added

What the format holds:

- Values of 14 kinds: null, boolean, number, big integer, decimal, string, bytes, date, time,
  date-time, duration, array, object and reference. Each has one encoding in bytes, and a JSON form
  that loses nothing (section 2)
- Rows with an id (numbered, or any text), a parent, a key that orders them, a deleted flag, what
  created them and the revision of each cell changed since (sections 3 and 4)
- Columns named by the user, of four types: `shape`, `flag`, `value` and `struct` (section 4.1)
- Points of x and y, optionally with z, m or both, nested 0 to 3 deep (section 4.2)
- Blocks named by the SHA-256 of their content, in files of parts that are read one by one, stored or
  compressed with zstd (sections 5 and 6)
- Caches, which a user adds to a file without changing the digest of its block (section 6)
- Manifests, with the extent, the ranges of ids and the keys of each block (section 7)
- Test vectors of values, of rows, and of what every reader and every writer refuses (section 9)

What it promises:

- The same rows, with the same keys and stem and cut at the same sizes, give the same bytes in every
  implementation: the format, not the writer, settles how each column is written. How a file is cut
  into parts and compressed is not in the digest
- Nothing is rounded: points and numbers read back bit for bit, and every NaN as one NaN
- A reader refuses what the specification says it refuses, a block or a manifest of another version
  included, and a member of a manifest the specification does not name

What it leaves to the user:

- The meaning of the columns, of the names of shapes and of z and m. A manifest only names the
  system of x and y
- Anything made from the meaning of the rows, such as triangles or an index: it goes in a cache

### Limits

- A page holds at most 2^20 rows
- A row holds a value in at most one `shape` column
- Arrays and objects nest at most 32 deep
- Numbers of ids go up to 2^53 - 1
- A manifest has one way to cut rows into blocks, `order`: runs of rows in their order
- A manifest does not say which block holds a text id
