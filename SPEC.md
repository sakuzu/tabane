# Tabane 1.0.0

This document is the specification of the Tabane format. [README.md](README.md) says what Tabane is
for, and [GUIDE.md](GUIDE.md) explains the format with an example. The specification is in English
only.

## The version

The version is in one place, the title of this document. The bytes of the format
and the answers of the vectors are kept as they are for as long as the major
version stays. There is no minor version: a patch only changes text that is not
normative, or adds vectors, and changes no answer of a vector; every other change
is a new major version. The version of a block and of a manifest is the major
(sections 5 and 7), and a reader refuses one of another. The implementations have
versions of their own.

## Contents

- [Section 1](#1-overview) gives the parts of the format in a few lines
- [Section 2](#2-values) gives the values: their kinds and when two are the same (2.1), their
  canonical bytes (2.2) and their JSON form (2.3)
- [Section 3](#3-bytes) gives the integers, strings and runs every part is written with, the ids
  and the keys of rows (3.1), floats by XOR (3.2), decimal values (3.3) and values from a first
  value (3.4)
- [Section 4](#4-a-page) gives the bytes of a page: its fixed members, then its columns
  of each type (4.1 to 4.6) and the revisions of its cells (4.7)
- [Section 5](#5-a-block) gives a block, and how a writer cuts rows into pages and blocks
- [Section 6](#6-a-file) gives a file: its parts, how they are compressed, and its caches
- [Section 7](#7-a-manifest) gives a manifest: the system of x and y, the entry of each block and
  the extents of a named column
- [Section 8](#8-reading-a-page) says what a reader gives and what it leaves to the user
- [Section 9](#9-test-vectors) says what the vectors hold and how an implementation passes them

## 1. Overview

- A row is an id (an origin and a number, or a text), its place (a parent and a
  key), what created it, the revisions of its cells, optionally a deleted flag,
  and its values of named columns
- A column is of one of four types: `shape` (points nested 0 to 3 deep, with a
  name), `flag` (a flag a row has or not), `value` (one value of section 2 per
  row) and `struct` (an object per row, written as a column per key). The user
  of the format names the columns and gives their types; the format does not
  read the names. Of the values of a column, it reads only whether two are the
  same, in the column the user names for the extents of a manifest
- The points of a row have the dimensions the user gives with the row (`xy`,
  `xyz`, `xym` or `xyzm`); a page holds them in the dimensions of all its
  rows together
- A page is about a thousand rows of one run, written as columns
- A block is a run of rows, cut into pages. The rows may be of many parents, and
  the rows of a parent follow each other. Its content is a head and its pages;
  its file is its content cut into parts, each compressed on its own, and the
  caches the user of the format keeps after the parts of its pages
- A manifest lists the blocks of a set of rows: their digests, their sizes, the
  extents of their points, the ranges of their numbered ids, the parents of their
  rows and the keys of their first and last rows
- The digest of a block or a manifest is the SHA-256 of its content in lowercase
  hex, which names it. It does not depend on how the content was cut into parts
  or compressed, nor on the caches of its file, so two writers of the same content
  give the same digest, and a store may compress a file again without changing
  it

In this document:

- `created` is the revision that created a row, and `deleted` its deleted flag
- A version is that of the format of a block or a manifest (`tabane`), not one of
  the rows a user keeps
- A part is a part of the file of a block (`partEnds` of the vectors, section
  9), not a piece of a shape

Nothing is rounded: a block reads back to the same points, bit for bit, and the
same values. A writer makes every choice from the rows, their keys, the
stem it is given and the sizes it cuts at (section 5), so the same rows with the
same keys and stem, cut at the same sizes, always give the same bytes in every
implementation.

## 2. Values

### 2.1 The values

A value is one of these kinds. There is no undefined. Strings and keys are well-formed Unicode
(no lone surrogate). Arrays and objects nest at most 32 deep (the outermost array or object
counts as 1). They are the values of the `value` and `struct` columns of rows, and the values a
user of the format keeps in a manifest.

| Kind | Value |
| --- | --- |
| null | the null a source holds |
| boolean | true or false |
| number | a float64 |
| big integer | an integer outside -(2^53 - 1) to 2^53 - 1, from -2^63 to 2^64 - 1 |
| decimal | a coefficient (an integer of at most 76 digits) and a scale (0 to 76) |
| string | a string |
| bytes | any run of bytes |
| date | a day of the calendar |
| time | a time of a day |
| date-time | a date and a time, local, UTC or with an offset |
| duration | months, days, seconds and nanoseconds |
| array | a list of values |
| object | values by keys that are strings, each key once, in no order |
| reference | an id that names a record of the user of the format |

A field that has no value is absent, which is not the same as a field whose value is null.

- A number has no type of its own beyond its value: 1 and 1.0 are the same value, 0 and -0 are
  not. NaN and the two infinities are numbers, so that no number a source holds is lost: there
  is one NaN, the same value as itself, and the infinities are values of their own. Where a user
  of the format takes a number to compute with (a point, an offset), it takes a finite one
- A big integer holds an integer a number cannot hold exactly (the 64-bit ids of some sources).
  An integer from -(2^53 - 1) to 2^53 - 1 is always a number and never a big integer, so an
  integer has one value. A big integer is not the number of the same integer: the float64 2^60
  and the big integer 2^60 are two values
- A decimal is a number of base 10 with a scale, the number of digits after the point: 1.10
  (the coefficient 110, the scale 2) and 1.1 (11, 1) are two values. The coefficient has at most
  76 digits, and the scale is 0 to 76
- A date is a day of the proleptic Gregorian calendar, without a time or a zone: the number of
  days since 1970-01-01, from -2^31 to 2^31 - 1
- A time is a time of a day without a date or a zone: the nanoseconds since midnight, 0 to
  86,399,999,999,999
- A date-time is a date and a time: the seconds since 1970-01-01T00:00:00 (rounded down) and the
  nanoseconds within the second (0 to 999,999,999), in one of three zones. A local date-time is
  the time of a wall clock, not an instant: its seconds count from midnight of 1970-01-01 of
  that clock. A UTC date-time is an instant. A date-time with an offset is an instant with the
  offset from UTC in minutes (-1439 to 1439) its source had; its seconds count from
  1970-01-01T00:00:00Z. The instant in microseconds (the seconds times 1,000,000 and the whole
  microseconds of the nanoseconds) is a 64-bit signed integer
- A duration is a length of time: months, days, seconds and nanoseconds within the second, each
  signed. Months and days are kept apart from the seconds, since their length depends on the
  calendar. Months and days are from -2^31 to 2^31 - 1, the seconds from -(2^53 - 1) to
  2^53 - 1, and the nanoseconds from -999,999,999 to 999,999,999, of the sign of the seconds
  (both 0 or more, or both 0 or less)
- A reference names a record by its id: a string of one or more characters. What it names is the
  business of the user of the format; it stays a value when the record is deleted or is not there

Two values are the same value when they are of the same kind and:

- Numbers: both are NaN, or they have the same float64 bits. 1 and 1.0 are the same, 0 and -0
  are not
- Decimals: the coefficient and the scale are the same
- Date-times: the seconds, the nanoseconds, the zone and the offset are the same. The same
  instant with and without an offset, or with two offsets, are different values, and an offset
  of 0 is not UTC
- Durations: each of the four is the same
- References: the ids are the same
- Arrays: the same values in the same order. Objects: the same keys, each with the same value,
  in any order
- Others: the same value of their kind

No kind is the same as another: a date is not the string of its text, a date-time not the number
of its seconds, a big integer not a number, and a reference not the string of its id.

### 2.2 Canonical bytes

Every value has exactly one encoding, so that a hash of a value is the same everywhere. A value
is one byte of its kind and its contents.

| Byte | Kind | Contents |
| --- | --- | --- |
| 0 | null | none |
| 1 | false | none |
| 2 | true | none |
| 3 | integer | a signed variable-length integer |
| 4 | number | 8 bytes of a float64, big-endian |
| 5 | string | a string |
| 6 | array | an unsigned variable-length count, then the values |
| 7 | object | an unsigned variable-length count, then for each key the key as a string and the value |
| 8 | date | the days since 1970-01-01, a signed variable-length integer |
| 9 | date-time | the seconds (signed variable-length), the nanoseconds (unsigned variable-length), then the byte 0 for UTC, or the byte 1 and the offset in minutes (signed variable-length), or the byte 2 for local |
| 10 | bytes | an unsigned variable-length count, then the bytes |
| 11 | big integer | a signed variable-length integer |
| 12 | decimal | the scale (unsigned variable-length), then the coefficient (signed variable-length) |
| 13 | time | the nanoseconds since midnight (unsigned variable-length) |
| 14 | duration | the months, the days, the seconds and the nanoseconds, each signed variable-length |
| 15 | reference | the id as a string, then a byte of the number of members that follow it (0) |

- A string is an unsigned variable-length count of bytes, then its UTF-8
- A number is written as an integer (3) when it is an integer from -(2^53 - 1) to 2^53 - 1 and
  is not -0; any other number is written as a float64, the infinities as they are and NaN with
  the bits `7ff8000000000000` only
- The unsigned variable-length integer puts 7 bits per byte, the lowest first, with 0x80 on
  every byte but the last
- The signed variable-length integer puts the sign in 0x40 of the first byte with the 6 lowest
  bits of the magnitude, 0x80 on every byte but the last, then 7 bits per byte
- Both are written in the fewest bytes. Their values are at most 2^53 - 1 in magnitude, except
  the integer of a big integer (from -2^63 to 2^64 - 1) and the coefficient of a decimal (at
  most 76 digits)
- The keys of an object are in the order of their UTF-8 bytes, each once
- A decimal keeps the zeros at the end of its digits: they are its scale
- The byte after the id of a reference leaves room for members a later version may add; a
  reference of this version has none

A decoder must refuse bytes that are not the canonical encoding of one value: an unknown kind,
bytes that end early or are left over, UTF-8 that is not well formed, a variable-length integer
not in its fewest bytes or out of its range, the integer -0, an integer written as a float64, a
NaN of other bits, keys out of order or repeated, a value nested too deep, a big integer from
-(2^53 - 1) to 2^53 - 1, a scale above 76 or a coefficient of more than 76 digits, a date out of
its range, nanoseconds of 1,000,000,000 or more (of a date-time or a duration) or a time of a
day or more, a date-time out of its range, a mark of a zone other than 0, 1 or 2, an offset of a
day or more, months or days out of their range, the seconds and the nanoseconds of a duration of
two signs, a reference to the empty id or with a member after its id. It never rewrites what it
reads.

The vectors of `vectors/values.json` (section 9) give the bytes of values and bytes every decoder refuses.

### 2.3 The JSON form of values

Where values are written as JSON (as in the test vectors), they take this form.
Each value has one form, which a writer writes; a reader also takes the other texts listed below.

| Kind | JSON |
| --- | --- |
| null, boolean, string, array, object | itself |
| number | a JSON number; NaN, the infinities and -0 are `{"$number": "NaN"}`, `{"$number": "Infinity"}`, `{"$number": "-Infinity"}` and `{"$number": "-0"}`, and an integer outside -(2^53 - 1) to 2^53 - 1 is `{"$number": text}` (`{"$number": "1152921504606847000"}`) |
| big integer | `{"$bigint": "9007199254740993"}` |
| decimal | `{"$decimal": "123.45"}` |
| bytes | `{"$bytes": "AAEC"}` |
| date | `{"$date": "2026-10-16"}` |
| time | `{"$time": "09:30:00.5"}` |
| date-time | `{"$datetime": "2026-10-16T09:30:00+09:00"}` |
| duration | `{"$duration": "P1M2DT3.5S"}` |
| reference | `{"$reference": "1AAAAAAAAAAAA-1A"}` |

An object value whose one key is `$number`, `$bigint`, `$decimal`, `$bytes`, `$date`, `$time`,
`$datetime`, `$duration`, `$reference` or `$object` is wrapped as `{"$object": value}`. A reader
of JSON of numbers keeps an integer outside -(2^53 - 1) to 2^53 - 1 written without a fraction
or an exponent as it is written: a big integer, or a decimal of the scale 0 beyond 64 bits. It
refuses a number of JSON that rounds to an infinity (`1e999`): an infinity has a form of its own.

The texts, which are those of ISO 8601 and RFC 3339 where they have one:

- A number is the shortest text that reads back to the same float64, as ECMAScript writes a
  number (`Number.prototype.toString`: `0.5`, `1e+21`, `1.5e-7`). A float64 that is an integer
  outside -(2^53 - 1) to 2^53 - 1 is written in `$number`, since a reader keeps such digits as a
  big integer
- A big integer is its digits in base 10, with `-` when it is negative, without a leading zero
- A decimal is its digits in base 10, with `-` when it is negative and `.` before the digits of
  its scale, without an exponent and with the zeros of its scale (`1.10`, `0.05`, `100`). Its
  integer part has no leading zero but the one of `0.5`. A decimal of the coefficient 0 is never
  written with `-`
- Bytes are their base64 of RFC 4648, with the padding
- A date is `YYYY-MM-DD`; a year outside 0000 to 9999 is written with a sign and at least 6
  digits (`-000044-03-15`)
- A time is `HH:MM:SS`, then `.` and the digits of the nanoseconds when they are not 0, without
  the zeros at their end (`09:30:00.5`, `09:30:00.000000001`). A reader takes 1 to 9 digits
- A date-time is its date, `T`, its time as a time is written, then nothing for local, `Z` for
  UTC or `+HH:MM` and `-HH:MM` with an offset (`2026-10-16T09:30:00+09:00`): the date and the
  time of a date-time with an offset are the local time of its offset. A reader takes 1 to 9
  digits of a fraction
- A duration is `P`, then the years (`Y`) and the months (`M`) of its months, its days (`D`), and
  after `T` the hours (`H`), the minutes (`M`) and the seconds (`S`) of its seconds, the seconds
  with `.` and the digits of the nanoseconds when they are not 0, without the zeros at their end.
  A year is 12 months, an hour 3,600 seconds and a minute 60. A part that is 0 is left out, and a
  duration of 0 is `PT0S`. A duration whose members are all 0 or less is written with `-` before
  `P` and the parts of their magnitudes (`-P1D`). A reader
  takes every part from `Y` to `S` in that order, each of digits, a fraction only for the
  seconds. A duration with members of both signs has no text in ISO 8601: it is the object
  `{"$duration": {"months": 1, "days": -2, "seconds": 3, "nanoseconds": 500000000}}` of its four
  members, which a reader also takes for the others
- A reference is the id. A reference with members after its id (a later version) is the object
  of its id and its members; a reader of this version refuses it

A writer never sorts by these texts: the text of a date-time is not in the order of its time.

## 3. Bytes

- `byte`: one byte
- `uint`: an unsigned integer, 7 bits per byte, the lowest first, 0x80 on every
  byte but the last, in the fewest bytes, at most 2^53 - 1
- `int`: a signed integer: the sign in 0x40 of the first byte with the 6 lowest
  bits of the magnitude, 0x80 on every byte but the last, then 7 bits per byte,
  in the fewest bytes, at most 2^53 - 1 in magnitude; -0 is not written (the
  signed integer of the canonical bytes of a value)
- `string`: a `uint` of the number of bytes, then the UTF-8
- `run`: a `uint` of the number of bytes, then the bytes
- `floats`: a run of float64 values written as the XOR of each with the one
  before (section 3.2)
- Canonical bytes of a value: section 2.2

A reader refuses what a writer never writes: an integer not in its fewest bytes
or above 2^53 - 1, UTF-8 that is not well formed, bytes that end early or are
left over, an index out of its table, a bit set past the rows. The sections
below say what else of their bytes a writer never writes, which a reader
refuses by this rule. Where a writer takes the shortest of several forms of the
same values (the digits of points, the windows of floats), or writes each
different run of bytes of a dictionary once, a reader does not check that it
did.

The strings and the canonical bytes a `value` and a `struct` column hold are
values, and a reader may open a page without reading them: it refuses the ones
that are not of the format when it reads them (section 8). Every other part of
this rule it checks when it reads the page.

### 3.1 Ids and keys

The id of a row is a numbered id or a text id.

A numbered id is an origin and a number. The origin is a 64-bit number that
names where ids are made; each origin numbers its ids from 1 and never uses a
number twice. The number is from 1 to 2^53 - 1. As text, a numbered id is the
origin in 13 digits of Crockford's base 32 (`0123456789ABCDEFGHJKMNPQRSTVWXYZ`,
uppercase, most significant first, the first digit holding the top 4 bits so it
is `0` to `F`), `-`, and the number in base 32 without leading zeros:
`1AAAAAAAAAAAA-1A`. In a page, an origin is 8 bytes, big-endian.

A text id is a string of one or more characters the user of the format gives,
for a row that keeps the id it had in another format (`b1`, or
`01JBX3K9Q8W2M5N7P4R6T8V0YZ`). A string that is the text of a numbered id is
that numbered id, never a text id; a string that only looks like one
(`1aaaaaaaaaaaa-1`, of lowercase digits) is a text id. The format reads nothing
of a text id but its characters. A text id is in no range of the ids of a
manifest (section 7): a user that finds the block of a row by its text id keeps
its own way to it.

A key is a string of one or more characters that gives a row its place among
the rows of its parent. The key number `i` after the key `stem` is
`stem` followed by the suffix of `i`: one digit for the number of digits of `i`
in base 61, then those digits, written with `1` to `z` of the digits
`0-9A-Za-z` (`1` for 0, `z` for 60). A suffix never holds a `0`, and a larger
`i` gives a larger suffix (0 is `11`, 60 is `1z`, 61 is `221`, 3721 is `3211`).

A row may instead have a key of its own, which the user of the format gives and
which need not follow any stem. Rows of one parent in a page whose keys follow
each other cost a few bytes together; the keys of others are written one by one
(section 4).

### 3.2 Floats by XOR

The 64 bits of each value (its IEEE 754 bits as an integer) are XORed with the
bits of the value before it (0 before the first). The bits are written highest
first, the last byte padded with 0 bits:

- `0`: the XOR is 0
- `10`: there was a window before and the XOR has at least its number of leading
  and of trailing 0 bits: the `64 - lead - trail` bits of that window
- `11`: a new window: `lead` (the number of leading 0 bits, at most 31) in 5
  bits, the number of meaningful bits minus 1 in 6 bits, then those bits
  (`64 - lead - trail` of them, `trail` the number of trailing 0 bits). It
  becomes the window

A NaN is written with the bits `7ff8000000000000` only, whatever the bits of the
NaN given, so a reader refuses a value that is a NaN of other bits.

### 3.3 Decimal values

A value `v` is decimal at `d` digits (0 to 13) when the integer `k` nearest to
`v × 10^d` has at most 2^51 in magnitude and `k / 10^d` is `v`, bit for bit.
`x = v × 10^d` is one float64 product; `k` is `floor(x)`, plus 1 when
`x - floor(x) >= 0.5`; `k / 10^d` is one float64 division; `10^d` is the float64
of the power (exact). -0, NaN and the infinities are never decimal. The fewest
digits of `v` is the smallest `d` it is decimal at. Values are all decimal when
each of them is, and their fewest digits is the largest of the fewest digits of
each. No values (a row of an empty list) are all decimal, and their fewest
digits is 0.

### 3.4 Values from a first value

A value `v` is written from a first value `f` at `d` digits (0 to 13) as a step
`k` and a residual `r`:

- `x = (v - f) × 10^d`: one float64 difference, then one float64 product, `10^d`
  the float64 of the power (exact). `k` is `floor(x)`, plus 1 when
  `x - floor(x) >= 0.5`
- `c = f + k / 10^d`: one float64 division, then one float64 sum, each rounded
  on its own (an implementation does not fuse them into one operation)
- `r` is the bits of `v` minus the bits of `c`: the 64 bits of the IEEE 754
  encoding of each taken as an unsigned integer, and their difference as an
  integer, not modulo 2^64

`v` can be written so when `x` is finite, `k` is at most 2^51 in magnitude and
`r` at most 63 in magnitude. A reader makes `c` from `f`, `k` and `d` in the same
two operations, and `v` is the float64 whose bits are those of `c` plus `r`: the
same bits. A `v` written so is finite, so a reader refuses one that is not. The
first value itself is written as it is, by XOR (section 3.2).

## 4. A page

A page holds `n` rows (1 to 2^20) of one run. Its bytes, in order:

1. `uint` `n`
2. The origins: `uint` count, then 8 bytes each. They are numbered in the order
   they are first named by the runs of numbered ids, then by what created the
   rows, then by the revisions of the cells (in the order of their entries). A
   reader refuses origins out of this order, an origin twice, and an origin
   nothing names
3. The ids: `uint` count of runs, then per run a `uint`. When it is 0, a
   `string` follows, the text id of one row. When it is `o` (1 or more), the run
   is of numbered ids of the origin `o - 1`, and `uint` first number and `uint`
   count (at least 1) follow. The runs cover the rows in order; a run of
   numbered ids is as long as the numbers follow each other, and a text id is a
   run of its own
4. The places: `uint` count, then per place `uint` its number of rows (at least
   1), `string` the parent of the rows (the empty string for none), `byte` form
   of the keys, `string` stem, then by the form:
   - 0 (keys that follow each other): `uint` `first`, the number of the key of
     the first row of the place. Row `r` of the place has the key number
     `first + r` after the stem (section 3.1)
   - 1 (a key per row): per row of the place a `uint`. When it is 0, a `string`
     follows, the key of the row. When it is `k` (1 or more), the row has the key
     `stem` followed by the suffix of `k - 1`
5. What created the rows: `byte` 0 (none: what added the block created them)
   or 1, then `uint` count of runs and per run the revision (`uint` serial,
   `uint` origin, `uint` number) and `uint` count. A run is as long as the
   revision is the same
6. The deleted rows: `byte` 0 when no row is deleted, else 1 and `ceil(n / 8)`
   bytes of the deleted rows, row `r` at bit `r % 8` of byte `r / 8`
7. The columns (section 4.1)
8. The revisions of the cells (section 4.7)

A place is the rows of the page of one parent. The places cover the rows in
order, and the rows of a parent follow each other (section 5), so no two places
of a page are of one parent. A writer writes the stem it is given in every
place. So a reader refuses places that do not cover the rows of the page, a
place of no row, two places of one parent, whether or not they follow each
other, and places of two stems.

A writer takes the form of the keys of each place from the keys of its rows. The
form 0 is written when every row of the place has the key `stem` followed by a
suffix and the numbers of the suffixes follow each other from that of its first
row, whether or not they are the numbers the rows have in the block; the form 1
otherwise. In the form 1, a key that is `stem` followed by the suffix of a number
of at most 2^53 - 2 is written as that number plus 1, and only another key as a
`string`. The numbers of the form 0 are at most 2^53 - 2 too, that of the last
row included. So a reader refuses a form of the keys it does not know, the form 0
of a number above 2^53 - 2, the form 1 of keys the form 0 writes, an empty key,
and a `string` of a key a number writes.

A writer writes an id that is the text of a numbered id in a run of numbered
ids, and only another id as a text id. So a reader refuses an empty text id and
a text id that is the text of a numbered id. A writer writes the longest runs
of numbered ids, so a reader refuses a run of numbered ids that goes on the run
before it: of the origin of that run, from the number after its last. A writer
writes the longest runs of what created the rows too, so a reader refuses a run
of what created the rows of the revision of the run before it.

A writer writes the byte 1 of the deleted rows only when a row is deleted, so a
reader refuses it with no bit set.

### 4.1 The columns

Every row has an id, a place, what created it, a deleted flag and the revisions
of its cells (3 to 6 and 8). Its other values are in columns, each of a name and
a type the user of the format gives. A row may hold no value in a
column. The format does not read the names. Of the values of a column, it reads
only whether two are the same value (section 2.1), in the column the user names
for the extents of a manifest (section 7).

- `uint` the number of columns, then each column in the order of the UTF-8 of
  its name, each name once: the name (`string`), `byte` the type (0 `shape`,
  1 `flag`, 2 `value`, 3 `struct`), then its contents (sections 4.2 to 4.6)
- A column is written when a row holds a value of it: a `flag` column when a
  row has the flag, a `struct` column when a row holds a key. Rows that hold no
  value of a column give the same bytes as rows that do not name it
- A row holds a value in at most one `shape` column
- A null given in a `shape`, a `flag` or a `struct` column is no value; in a
  `value` column it is the value null

A reader refuses a type it does not know, and, as a writer never writes them,
columns out of the order of their names, a name of two columns, and a row that
holds a value in two `shape` columns.

### 4.2 Shapes

A `shape` column holds points nested 0 to 3 deep, each shape with a name the
user of the format gives (the empty string for a shape without one; `Polygon`
and `LineString` are examples of names a user gives). A shape of depth 0 is one
point, of depth 1 a list of points, of depth 2 a list of such lists, of depth 3
a list of those. A point is a list of numbers, one per dimension of its row.

Each row that holds a shape has its dimensions, which the user of the format
gives with the row: `xy`, `xyz`, `xym` or `xyzm`. Every point of the row has one
value per dimension of the row, in that order: x, y, then z when the row has it,
then m when the row has it. A writer refuses a point of another number of
values; it never takes the dimensions of a row from its points, so a point of
three values is never read as one of `xyz` when its row is of `xym`.

The dimensions of a page are those of its rows together: a page of
rows of `xyz` and of `xym` is of `xyzm`. A point is written in the dimensions of
its page: its values at the places of the dimensions of its row, and NaN
(the quiet NaN of the bits `7FF8000000000000`) at the others. A point `[x, y,
m]` of a row of `xym` is `[x, y, NaN, m]` in a page of `xyzm`. A page
of rows of `xy` only is of `xy`, and its bytes do not depend on the dimensions of
other pages.

The format keeps the values of the points as they are given, NaN and the
infinities included, a NaN as the one NaN of the bits `7FF8000000000000` whatever
its bits were (section 3.2): whether a value may be NaN, and what it means, are the
business of the user of the format. A reader gives the points of a row in the
dimensions of its page, and does not tell a NaN a writer put at a dimension
the row does not have from a NaN given as a value. The dimensions of each row
are not written: a user that needs them keeps them in a column of its own.
Whether a list ends at its first point is the business of the user of the
format too: the format neither closes nor opens it.

- `byte` the dimensions of the page: 0 `xy`, 1 `xyz`, 2 `xym`, 3 `xyzm`.
  Every point has their number of values
- `uint` the number of forms (1 to 255), then per form its name (`string`) and
  its depth (`byte`, 0 to 3), in the order of their first row. A form is a name
  and a depth; the shapes of a form are written together
- `n` bytes: the form of each row plus 1 (0 for a row without a shape)
- Each form, in order: the counts of its levels, then its points (section 4.3)

As a writer never writes them, a reader refuses a depth above 3, a name and a
depth of two forms, forms out of the order of their first row, and a form no row
has. Each `shape` column of a page gives the dimensions of the page, so a reader
refuses two `shape` columns of a page of other dimensions.

The counts of the levels, outermost first, each a `run` of `uint`, one per entry
of the level above, over the rows of the form:

- Depth 0: none (one point per row)
- Depth 1: points per row
- Depth 2: lists per row; points per list
- Depth 3: lists per row; lists per list; points per list

### 4.3 The points of a form

Each dimension has a scale and a bit per row of the form. The scale is the
largest of the fewest digits of the values of that dimension of each row whose
values of that dimension are all decimal, or -1 when no row's are. The bit of a
row is set when every value of that dimension of the row is decimal at the
scale.

A row whose bit is not set is written from its first values in that dimension
when it has a value that is not the first of its list, and when there are digits
at which every value of that dimension of the row that is not the first of its
list can be written from the first value of its list (section 3.4). Its digits
are the fewest such. A list is a list of points of the deepest level of the
shape, or the one point of a shape of depth 0, and its first value in a
dimension is the value of its first point. Every other row of the dimension is
written by XOR. The writer takes the digits from the values of the row alone.

When no row of any dimension is written from its first values, the points take one
of the two layouts below. When every dimension has the same scale and the same
bits, they share them:

- `int` the scale
- When the scale is not -1: `ceil(rows / 8)` bytes of the bits, row `r` at bit
  `r % 8` of byte `r / 8`; then one `run` per dimension of `int`: the difference
  of each `k` from the one before in that dimension (0 before the first of the
  form), over the points of the rows of the bit
- One `run` per dimension of `floats`: the values of that dimension of the other
  rows

Otherwise each dimension has its own:

- `int` -2
- Per dimension, in order: `int` its scale; when it is not -1, `ceil(rows / 8)`
  bytes of its bits and a `run` of `int`, the difference of each `k` of that
  dimension from the one before (0 before the first of the form) over the rows
  of its bits; then a `run` of `floats`, its values of the other rows

When a row of any dimension is written from its first values:

- `int` -3
- Per dimension, in order:
  - `int` its scale; when it is not -1, `ceil(rows / 8)` bytes of its bits and a
    `run` of `int`, the difference of each `k` of that dimension from the one
    before (0 before the first of the form) over the rows of its bits
  - `byte` 0 when no row of the dimension is written from its first values, else
    1 and then: `ceil(rows / 8)` bytes of the rows written so; a `run` of `uint`,
    the digits of each of those rows, in their order; a `run` of `floats`, the
    first value of each list of those rows that has a point; a `run` of `int`,
    for each value of those lists that is not the first of its list, its `k`
    minus the `k` of the value before it in its list (the first value has the
    `k` 0); and a `run` of `int`, the residual of each such value
  - A `run` of `floats`: its values of the other rows, written by XOR

The values of a row written from its first values are those of section 3.4, the
first value of each list followed by the values its other points give.

A reader refuses the scales of each dimension when every dimension has the same
scale and the same bits. In every layout, it refuses a `k` above 2^51 in
magnitude. As a writer never writes them, it refuses the layout -3 when no row
of any dimension is written from its first values, a byte other than 0 and 1
before the rows written from their first values, the byte 1 of no such row, a
row of a dimension whose bit is set and that is written from its first values,
digits above 13, a residual above 63 in magnitude, and a row written from its
first values that has no value but the first of its lists. It does not check
that the digits of a row are the fewest.

### 4.4 Flags

A `flag` column is `ceil(n / 8)` bytes of the rows that have the flag, row `r`
at bit `r % 8` of byte `r / 8`. A row without it does not have the flag. A
column that no row has is not written, so a reader refuses one of no bit set.

### 4.5 Value columns

A `value` column holds one value of section 2 per row, as a whole:

- `byte` the form: 0 when every row holds the same value, else 1
- `uint` the number of values (1 for the form 0, at least 1 for the form 1),
  then each value's canonical bytes (`run`), each different value once, in the
  order of its first row
- The form 1: `n` `uint`, the value of each row, numbered from 1, or 0 for a row
  that holds no value

A reader refuses the form 1 of one value every row holds and, as a writer never
writes them, the form 0 of more than one value, values out of the order of their
first row, and a value no row holds.

### 4.6 Struct columns

A `struct` column holds an object per row, written as a column per key. A row of
the empty object holds no key, the same as a row of no value.

`uint` the number of keys (at least 1), then the column of each key in the order
of the UTF-8 of the key: the key (`string`), then:

- `byte` the form: 0 dense (an entry per row) when twice the number of rows that
  hold the key is at least `n`, else 1 sparse (an entry per row that holds it)
- Sparse: `uint` the number of entries, then per entry `uint` its row minus the
  row before minus 1 (the first: its row)
- A `byte` tag per entry: 0 absent (dense only), 1 null, 2 false, 3 true, 4
  float, 5 string, 6 nested, 7 integer, 8 other. A number is an integer when it
  is an integer from -(2^53 - 1) to 2^53 - 1 and not -0, otherwise a float: NaN
  (with the bits `7ff8000000000000` only), the infinities and -0 are floats.
  Nested is an array or an object, other a value of a kind of its own (a big
  integer, a decimal, bytes, a date, a time, a date-time, a duration, a
  reference)
- A `run` of `int`: the integers; a `run` of `floats`: the floats
- A `run` of `uint`: per string or nested entry, its index in the dictionary
- The dictionary: `uint` count, then each entry (`run`): the UTF-8 of a string
  or the canonical bytes of a nested value or of a value of another kind. Each
  different run of bytes is one entry, in the order of the first entry that
  names it. The canonical bytes of an entry of the tag nested are of the kind 6
  or 7, of the tag other of the kinds 8 to 15: a reader refuses an entry whose
  first byte is not of them when it opens the page
- A string and a key are well-formed Unicode: a writer refuses a lone surrogate

As a writer never writes them, a reader refuses keys out of the order of their
UTF-8, a key twice, a key no row holds, the form 0 or 1 where the number of rows
that hold the key gives the other, an integer (as above) under the tag float, entries
of the dictionary out of the order of the entries that name them, and an entry of
the dictionary nothing names.

### 4.7 The revisions of the cells

The cells of a row changed after the row was created, each with its revision. A
cell is a name the user of the format gives (a column, a key, an element of a
shape); the format does not read it.

- `uint` the number of names, then each (`string`), in the order of their UTF-8
- `uint` the number of entries, in the order of their first rows, then of their
  names; per entry `uint` its first row minus the first row of the entry before
  (the first entry: its row), `uint` the number of rows after its first that it
  covers, `uint` the name, then the revision: `uint` serial, `uint` origin,
  `uint` number

An entry gives its revision to the cell of its name in its first row and in each
row it covers after it. A writer writes the longest runs: for each name, the
rows that follow each other and hold the same revision of it are one entry. So
the rows of an entry all hold the revision of its name, and the row after its
last row holds no revision of that name, or another revision of it. A row of no
revision of a name is in no entry of it.

A revision is three numbers the user of the format gives meaning to: `serial`
orders the changes of a set of rows, `origin` names where a change was made (an
origin of the table of the page), `number` counts the changes of that origin.

A reader refuses an entry whose rows go past the rows of the page, and, as a
writer never writes them, entries out of their order, two entries of one name
over one row, and an entry that begins at the row after the last row of the
entry of its name before it and has the same revision. For the same reason it
refuses names out of the order of their UTF-8, a name twice, and a name of no
entry.

## 5. A block

The content of a block:

1. The magic `TBNB` (`54 42 4E 42`)
2. `uint` the version (1)
3. `uint` the number of pages (at least 1), then per page `uint` its
   rows and `uint` its bytes
4. The bytes of each page

The version is the major of the version of this document (its title). A reader
refuses a block of another version: its bytes may mean another thing.

A run of rows is rows in the order the user of the format gives them in: the
rows of a parent follow each other, in the order of their keys. A writer does
not sort them. The user gives a parent for the run (the empty string for none);
a row may have a parent of its own, and a row that gives none, or the empty
string, is under that of the run.

In a run of rows of one parent, a row with a key of its own keeps it, and every
other row has the key its place in the run gives (below). In a run of rows of
two parents or more, every row has a key of its own.

A writer refuses a run that has rows of a parent with rows of another between
them, and a run of two parents or more that has a row without a key of its own.
It refuses them however the run is cut into pages and blocks, so also when each
block alone would be one it writes. A reader that reads the pages of a block
together refuses a block that has rows of a parent with rows of another between
them, and a block of two stems. A reader that reads one page alone does not see
it.

A writer cuts the rows into pages in their order: a page takes rows
while it has fewer than `targetRows` (1,000 when not given) and, unless it is
empty, the points of the next row do not make it more than `targetVertices`
(40,000 when not given). The points of a row are those of its shape. The parents
of the rows do not cut a page or a block: a page ends where it would if every
row were of one parent. The dimensions of the rows do not cut them either: rows
of other dimensions go in one page, of their dimensions together (section 4.2).
`targetRows`, `targetVertices` and `targetBytes` are integers of 1 or more, and
`targetRows` is at most 2^20, the most rows of a page. A writer refuses others.

A writer of a long run cuts it into blocks in the order of its pages: a
block takes pages while their bytes stay within `targetBytes` (4 MiB when
not given), and takes at least one. Block `j` has the stem of the run followed
by the suffix of `j` (section 3.1), and its rows are numbered from 0: the key of
row `i` of block `j`, unless it has a key of its own, is the stem, the suffix of
`j`, the suffix of `i`. A page is written for the block it goes in.

## 6. A file

A file holds a content cut into parts, and the caches that follow its parts:

1. The magic `TBNF` (`54 42 4E 46`)
2. `uint` the number of parts, then per part `byte` method (0 stored, 1 zstd),
   `uint` the bytes of its content, `uint` the bytes stored
3. `uint` the number of caches, then per cache `uint` the part it follows
   (numbered from 0), its name (`string`), `byte` method (0 stored, 1 zstd),
   `uint` the bytes of its content, `uint` the bytes stored
4. The stored bytes of each part, each followed by the stored bytes of its
   caches

The content is the contents of the parts put together. A writer of a block puts
the head of the block (its magic to the bytes of its pages) in one part and
each page in a part of its own, so a reader decompresses and reads the pages
one at a time. A part is compressed when the writer has a compressor and
it gets smaller, else stored. A reader reads the pages a part at a time
when the parts are those of the pages, else reads the whole content.

A cache is bytes the user of the format keeps with a page, so as not to
make them again from its rows. It follows the part of its page, so a reader
gets it with the page. The user of the format names a cache (a string of
one or more characters, which may say what the cache holds and how it was made)
and decides what it holds; the format reads neither.

- A cache follows a part that is one page. The caches are in the order of
  their parts, then of the UTF-8 of their names, a name once per part. A cache
  is compressed as a part is
- The digest of a block is the SHA-256 of its content, without its caches.
  Files of the same digest hold the same content whatever caches they have, so a
  store may add, drop or replace the caches of a file without changing its
  digest
- The user of the format that named a cache checks it against the rows of its
  page before it uses it, and drops it when they do not agree. A reader of
  the format gives the bytes of the caches as they are
- A reader that limits the bytes it decompresses counts those of the caches with
  those of the content

A file has no version of its own: a reader that reads its content refuses it as
section 5 or 7 refuses the content. A reader refuses a file whose stored bytes
are not exactly those its parts and its caches say, a cache after a part that is
not one page, and caches out of their order. As a writer never writes them, it
refuses a name of two caches of a part and a cache without a name.

## 7. A manifest

The content of a manifest is the magic `TBNM` (`54 42 4E 4D`) and the canonical
bytes of one object:

- `tabane`: the major of the version of this document, 1 (its title)
- `coordinateSystem`: `{system}`: the name of the system of x and y of the points of
  every block: its standard name when it has one (`OGC:CRS84`), else a name the
  user of the format gives (`plane`). The format does not read it. What the
  values of z and m are measured from is not in the manifest: the user of the
  format keeps it in the values of the rows that have z or m, and names the
  column of it for the extents of the entries
- `partition`: `{type}`: how the rows were cut into blocks. In version 1 only
  `order`: each block is a run of rows, the rows of a parent after each other in
  the order of their keys (section 5). A reader refuses a type it does not know
- `blocks`: an entry per block, in the order of the rows
- `extra` (optional): an object of values the user of the format keeps with the
  manifest, which the format does not read

An entry of a block:

- `digest`, `rowCount`, `contentBytes` (the length of its content)
- `dimensions`: those of its pages together (section 4.2), `xyz`, `xym` or
  `xyzm`; absent for `xy`, so that the entry of a block of a plane holds nothing
  for it
- `extent`: per dimension of the block `[min, max]` over the values of that
  dimension of every point of its rows that hold no value of the named column
  (below), NaN left out (null for a dimension of none); null when none of those
  rows has a point. The first value of a dimension is both; a later value
  replaces the min when smaller, else the max when larger
- `extents` (optional): for the rows that hold a value of the named column, per
  value `{value, extent}`: the value, and the extent of the points of the rows
  that hold it, made as `extent` is. The values are in the order of their first
  row, each once; absent when no row holds one
- `ids`: per origin of its numbered ids, in the order of the origins (as 64-bit
  numbers, which is the order of their text), `[origin, first, last, count]`:
  the smallest and the largest number of its ids of that origin, and how many
  there are. The ranges tell whether the block may hold a numbered id: one
  outside them is not in the block, and one inside one may be. The sure answer
  is in the runs of ids at the head of its pages (section 4). The ranges name no
  text id, and `ids` is empty when every row of the block has a text id: the
  manifest does not tell which block holds a text id (section 3.1)
- `keyRange`: `{parents, first, last}`: the parents of its rows, in the order of
  the rows, each once (the empty string for none), and the keys of its first and
  last row, as those rows have them, a key of their own included. The first row
  is of the first parent and the last row of the last. The format gives the
  parents no order but that of the rows

A reader refuses `ids` of other than these four members, an origin out of the
order or named twice, a `first` below 1, a `last` below `first` and a `count`
below 1. It refuses `parents` of no parent, of a value that is not a string, and
of a parent twice.

A reader refuses a manifest whose `tabane` is not its own version, as a block of
another version (section 5). It also refuses a member this section does not
name: of the object, of `coordinateSystem`, of `partition`, of an entry, of an item
of `extents` and of `keyRange`. It refuses no member inside `extra` or inside the
`value` of an item of `extents`: they are values the user of the format keeps,
which the format does not read, so any object may be there.

The named column is a `value` column the user of the format names when it
writes a manifest, and optionally a key of the objects it holds. A row holds a
value of it when it holds a value in the column (null included), or, with a key,
when its value is an object that holds the key, and the value is that of the
key. Two rows share an extent when they hold the same value (section 2.1): the
format reads nothing else of the values, and takes them neither as names nor as
units. A user puts there what the values of z and m of a row are measured from,
so that no extent puts together values measured from two things; the rows of a
plane hold no value there and have the one extent `extent`. Without a named
column, every row is in `extent`. The manifest does not name the column: the user keeps it,
as it keeps the names of its columns.

A later version may add other partitions, with the fields their entries need. An
extent has any number of dimensions, so the same manifest serves points of any
system, in a plane, in three dimensions or with time.

## 8. Reading a page

A reader of the format reads a page as it is: the ids (the numbered ids made
as text from their runs, and the text ids as written), the parent and the key of
every row, the key in either form of the keys (made as text from the stem and
the numbers, or as written), what created the rows, the deleted rows, the revisions of the cells
(each entry given to the rows it covers), and each column by its type: the
levels and the points of a `shape` column (each value made again from its `k`,
from the first value of its list, or from its XOR), the bits of a `flag`
column, the values of a `value` column, the columns of the keys of a `struct`
column.

The values of the `value` and `struct` columns may be left as their bytes until
they are asked for. A reader must refuse a string that is not well-formed UTF-8,
and bytes that are not the canonical bytes of a value, when it reads that value:
it never gives another value in its place.

It reads no name of a column, of a form or of a cache, and no meaning of the
dimensions. Of the values of a column, it reads only whether two are the same,
in the column the user names for the extents of a manifest. The user of the
format makes what depends on them from what the reader gives: what each column
means, the dimensions of each row, the extent of each row and an index of space
(they depend on the system of the coordinates and on what z and m are measured
from), and what a cache keeps, made again from the rows when the file has no
cache that agrees with them.

## 9. Test vectors

Every implementation passes the files of `vectors/`. They are written by
[tabane-ts](https://github.com/sakuzu/tabane-ts) from scenarios whose outcomes
were written by hand. The cases of rows hold points of a plane, of three
dimensions and of time.

- `vectors/values.json`: the canonical bytes of values with their JSON form
  (`values`), bytes every decoder refuses (`invalid`), texts of JSON a reader
  takes that a writer does not write, with the bytes of the value they read as
  (`readable`), and texts of JSON every reader refuses (`invalidJSON`, and
  `invalidText` for those a JSON file cannot hold as JSON, each the `text` as a
  string). It also gives the bits of the float64 -0 (`f64`)
- `vectors/rows/`: one file per case of rows: its `input` (the parent, the stem,
  the columns and their types, the cutting, the rows), the `blocks` it gives
  (`digest`; `rows`, `partEnds`, the `content` in hex, the file of stored parts
  `stored` and a file of zstd parts `zstd`; for some the `caches` of the file,
  each its `part`, its `name` and its `content` in hex, and the files of the
  parts and the caches, `withCaches.stored` and `withCaches.zstd`), the `rows`
  read back, and for some a `manifest` (its input, `coordinateSystem`, the
  `namedColumn` when it has one, of its `name` and its `key` when it has one, and
  `extra` when it has one; its `entries`, its `content` and its `digest`). A row,
  given and read back, is its `id`, `parent`, `key`, `deleted` (when it is),
  `created`, `revisions` and `values`; a row given also holds its `dimensions` when it holds
  a shape of other than `xy`. A row given holds `parent` and `key` when it has
  them of its own; a row read back holds the parent (the empty string for none)
  and the key it has, whichever gave them, and its points in the dimensions of
  its page. The values are by the names of their
  columns: a shape is `{name, depth, points}`, a flag `true`, a value of a
  `value` column the value, a value of a `struct` column an object. A row read
  back holds a value only in the columns it holds one of. An id is the text of a
  numbered id or a text id, which the text tells apart (section 3.1). A float that JSON cannot
  write (-0, NaN, the infinities) is
  `{"$f64": "<16 hex digits of its bits, big-endian>"}`, and a value of a kind
  JSON has not is its JSON form (section 2.3)
- `vectors/invalid.json`: the contents of blocks (`blocks`), the files of
  blocks (`files`) and the contents of manifests (`manifests`) every reader
  refuses, the contents of blocks of a value every reader refuses when it reads
  their rows, or before (`values`), and the inputs of rows every writer refuses (`inputs`, each of the
  form of the `input` of a case of rows), each with a `description` of why. A string of an input
  that is not Unicode text holds a lone surrogate, written `\ud800`, for which a language whose
  strings are bytes takes bytes that are not UTF-8

An implementation writes the `content` of every block (and the `entries` and the
`content` of the manifest) from the input, reads the `rows` back from it, reads
the content back from every file, and the caches from the files with caches,
and reads the `entries` back from the content of the manifest. It writes the
file of stored parts and caches, `withCaches.stored`, from the content and the
caches. The bytes of zstd depend on the compressor, so `zstd` is read, never
written to be compared. It refuses every block, every file and every manifest
of `vectors/invalid.json`, the rows of every block of its `values`, and to write
every input of it.
