# A guide to Tabane

[日本語](GUIDE.ja.md)

This guide follows one building from its values to the bytes of a file and a manifest, then gives
the ideas behind the format. It restates [SPEC.md](SPEC.md) and adds no rule of its own: where the
two seem to differ, SPEC.md is right. For what Tabane is and when to use it, see
[README.md](README.md).

## One building, from a value to a file

The building, as a source gives it:

```json
{"type":"Feature","id":"b1","properties":{"name":"Building 1","height":12.5},"geometry":{"type":"Polygon","coordinates":[[[139.7671,35.6812],[139.7675,35.6812],[139.7675,35.6815],[139.7671,35.6815],[139.7671,35.6812]]]}}
```

Every byte below is what the specification gives, and what tabane-ts and tabane-go write.

### Its values

The id `b1`, the name and the height are values ([section 2.1](SPEC.md#21-the-values)). In the JSON
form of values ([section 2.3](SPEC.md#23-the-json-form-of-values)) they are written as they are.
Their canonical bytes ([section 2.2](SPEC.md#22-canonical-bytes)), in hex:

```text
"b1"                                 05 02 62 31
"Building 1"                         05 0a 42 75 69 6c 64 69 6e 67 20 31
12.5                                 04 40 29 00 00 00 00 00 00
12                                   03 0c
{"name":"Building 1","height":12.5}  07 02
                                       06 68 65 69 67 68 74   04 40 29 00 00 00 00 00 00
                                       04 6e 61 6d 65         05 0a 42 75 69 6c 64 69 6e 67 20 31
```

The first byte is the kind. A string (5) is its number of bytes, then its UTF-8. 12.5 is not an
integer, so it is a float64 (4), big-endian; the integer 12 would be an integer (3). An object (7)
is its number of keys, then each key and its value, the keys in the order of their UTF-8 (`height`
before `name`) whatever order the source gave them. So the object has one encoding, and its SHA-256
is the same everywhere.

The decimal 12.50 (`{"$decimal": "12.50"}`) is another value: `0c 02 a2 13`, the scale 2 and the
coefficient 1250. It is not the number 12.5, nor the decimal 12.5 (`0c 01 bd 01`).

### Its row

A row has an id. Here it is a numbered id: an origin of 13 digits of base 32 and a number
([section 3.1](SPEC.md#31-ids-and-keys)), and the user keeps `b1` as a value. A user that keeps the
ids a source gave may instead give the row the text id `b1`
([section 3.1](SPEC.md#31-ids-and-keys)). The user names the columns and gives their types
([section 4.1](SPEC.md#41-the-columns)). For this building, one way to name them:

```json
{"geometry": "shape", "fid": "value", "properties": "struct"}
```

The row, in the form of the vectors ([section 9](SPEC.md#9-test-vectors)):

```json
{
  "id": "1AAAAAAAAAAAA-1",
  "values": {
    "geometry": {
      "name": "Polygon",
      "depth": 2,
      "points": [[[139.7671, 35.6812], [139.7675, 35.6812], [139.7675, 35.6815],
                  [139.7671, 35.6815], [139.7671, 35.6812]]]
    },
    "fid": "b1",
    "properties": {"name": "Building 1", "height": 12.5}
  }
}
```

- `geometry` is a `shape` column ([section 4.2](SPEC.md#42-shapes)). `Polygon` is a name the user
  gives; the format does not read it. The depth 2 says the points are a list of lists of points. The
  last point is the first again because the source gave it so: the format neither closes nor opens a
  list
- The row is of `xy`, which the user gives with the row: every point is two numbers
- `fid` is a `value` column ([section 4.5](SPEC.md#45-value-columns)): one value per row, kept as a
  whole
- `properties` is a `struct` column ([section 4.6](SPEC.md#46-struct-columns)): an object per row,
  written as a column per key, so the heights of all the rows are together and the names of all the
  rows are together

Each row of a block is under a parent, here the id `0000000000000-1` the user gives for all of them,
and the rows follow the key `V` ([section 3.1](SPEC.md#31-ids-and-keys) and [5](SPEC.md#5-a-block)).
This row has no key of its own, so its place gives it one: as the first of the first block, it has
the key `V1111`, the stem `V`, the suffix `11` of block 0 and the suffix `11` of row 0. A user may
also give a row a key of its own, in `key` next to its `id`, and a parent of its own, in `parent`. A
block may hold rows of many parents, and then each row has a key of its own. A page writes the keys
of such rows one by one, unless they are the stem and numbers that follow each other
([section 4](SPEC.md#4-a-page)).

### Its page

The page of this one row is 155 bytes ([section 4](SPEC.md#4-a-page)). Each line below is a part of
it:

```text
01                                  1 row
01 15 29 4a 52 94 a5 29 4a          1 origin, its 8 bytes (1AAAAAAAAAAAA)
01 01 01 01                         1 run of ids: the origin 0 plus 1, from the number 1, 1 row
01 01                               1 place, of 1 row
0f 30 30 30 30 30 30 30 30 30 30    its parent, 15 bytes: 0000000000000-1
   30 30 30 2d 31
00 03 56 31 31 00                   its keys from the stem V11, from the number 0
00                                  no record of what created the rows: what added the block did
00                                  no row deleted
03                                  3 columns, in the order of their names
03 66 69 64 02                      fid, value
   00 01 04 05 02 62 31               one value every row holds: "b1"
08 67 65 6f 6d 65 74 72 79 00       geometry, shape
   00                                 the dimensions xy
   01 07 50 6f 6c 79 67 6f 6e 02      1 form: the name Polygon, the depth 2
   01                                 the form of the row, plus 1
   01 01                              lists per row: 1
   01 05                              points per list: 5
   04 01                              the scale 4 for x and y, row 0 decimal at it
   08 a7 ce aa 01 04 00 44 00         x: 1397671, then +4, 0, -4, 0
   07 8c c7 2b 00 03 00 43            y: 356812, then 0, +3, 0, -3
   00 00                              x and y that are not decimal: none
0a 70 72 6f 70 65 72 74 69 65 73 03 properties, struct
   02                                 2 keys
   06 68 65 69 67 68 74 00 04         height, dense, a float
   00 04 c2 74 02 90 00 00            no integers, the float 12.5 by XOR, no index, no dictionary
   04 6e 61 6d 65 00 05               name, dense, a string
   00 00 01 00                        no integers, no floats, the string 0 of the dictionary
   01 0a 42 75 69 6c 64 69 6e 67      the dictionary: "Building 1"
      20 31
00 00                               no revisions of cells
```

A reader gives these as columns. tabane-ts (`readBlock`) gives the points as one `Float64Array` of
the 10 numbers `139.7671, 35.6812, 139.7675, …`, with the offsets of the levels `[0, 1]` and `[0,
5]`, and the heights of the rows as a `Float64Array` of `[12.5]`.

### Its block

The block ([section 5](SPEC.md#5-a-block)) is a head and its pages, 164 bytes:

```text
54 42 4e 42      TBNB
01               the version 1
01               1 page
01 9b 01         of 1 row and 155 bytes
…                the 155 bytes of the page
```

Its digest is the SHA-256 of these 164 bytes:
`ed96198f6ad6b7ddc26260cb96c9d3daba543be34f9e7c4c9cfb8aba45adfe3f`. By default a page takes up to
1,000 rows and 40,000 points, and a block up to 4 MiB of pages, so a thousand buildings like this
one make one page, and their next thousand a second.

### Its file

The file ([section 6](SPEC.md#6-a-file)) cuts the content into parts, the head of the block and each
page, so that a reader decompresses one page at a time. Its table, before the parts:

```text
54 42 4e 46      TBNF
02               2 parts
00 09 09         the head: stored, 9 bytes, 9 stored
00 9b 01 9b 01   the page: stored, 155 bytes, 155 stored
00               no caches
```

With zstd, the page is `01 9b 01 96 01`: compressed, 155 bytes in 150 (with the zstd of Node). The
head stays stored, as zstd does not make it smaller. The bytes of zstd depend on the compressor; the
content, and so the digest, do not.

A user that keeps the triangles of the building, so as not to make them again, puts them in a cache
after the part of its page, under a name it gives. Here the cache is named `triangles` and holds the
six bytes `00 01 02 00 02 03`, which mean what the user says; the format reads neither the name nor
the bytes:

```text
54 42 4e 46
02
00 09 09
00 9b 01 9b 01
01                                    1 cache
01 09 74 72 69 61 6e 67 6c 65 73      after the part 1: the name triangles
00 06 06                              stored, 6 bytes, 6 stored
```

The parts follow, the 6 bytes of the cache after the page. The content is the same 164 bytes, so the
digest is the same.

### Its manifest

The manifest ([section 7](SPEC.md#7-a-manifest)) of this one block, in the JSON form of values:

```json
{
  "tabane": 1,
  "coordinateSystem": {"system": "OGC:CRS84"},
  "partition": {"type": "order"},
  "blocks": [
    {
      "digest": "ed96198f6ad6b7ddc26260cb96c9d3daba543be34f9e7c4c9cfb8aba45adfe3f",
      "rowCount": 1,
      "contentBytes": 164,
      "extent": [[139.7671, 139.7675], [35.6812, 35.6815]],
      "ids": [["1AAAAAAAAAAAA", 1, 1, 1]],
      "keyRange": {"parents": ["0000000000000-1"], "first": "V1111", "last": "V1111"}
    }
  ]
}
```

The entry has no `dimensions`, as the block is of `xy`, and no `extents`, as no column is named for
them. Its `ids` say that the block holds numbered ids of one origin, numbered from 1 to 1, one of
them. Its content is `TBNM` and the canonical bytes of the object, 328 bytes, which begin `54 42 4e
4d 07 04 06 62 6c 6f 63 6b 73 06 01 07 06`: an object of 4 keys, the first `blocks`, an array of 1,
an object of 6 keys. Its digest is
`e0ee1f8a853d3624753543b22715d1769341ed49f7c8c501ccec6d3332d62f96`.

## The ideas behind it

### Named columns

A row has fixed members: its id, its place, what created it, a deleted flag and the revisions of its
cells. Every other value is in a column the user names, of one of four types: `shape`, `flag`,
`value` and `struct` ([section 4.1](SPEC.md#41-the-columns)). The format reads no name: `geometry`,
`fid` and `properties` above could be any names. So the same format holds the rows of any user, and
the user keeps what each column means. A row that
holds no value of a column gives the same bytes as a row that does not name it, so a column costs
nothing in the rows that do not use it.

### Dimensions, z and m

Each row has the dimensions the user gives with it: `xy`, `xyz`, `xym` or `xyzm`
([section 4.2](SPEC.md#42-shapes)). x and y are the dimensions of the system the manifest names;
what z and m are (a height, a time, a measure) and what they are measured from is for the user. A
page is of the dimensions of its rows together. A row of `xyz` and a row of `xym` in one page make
it `xyzm`, and the point `[x, y, m]` of the second is written `[x, y, NaN, m]`. A reader does not
tell that NaN from a NaN given as a value, so a user that needs the dimensions of each row keeps
them in a column of its own.

Values of z or m measured from two things are not put in one extent. The user keeps what they are
measured from in a `value` column and names it when it writes a manifest. Each value of that column
gets an extent of its own in `extents` ([section 7](SPEC.md#7-a-manifest)). The rows of a plane hold
no value there and have the one extent `extent`.

### Canonical bytes and digests

Every value has one encoding ([section 2.2](SPEC.md#22-canonical-bytes)), and a writer makes every
choice from the rows, their keys, their stem and the sizes it cuts at: where a page and a block end,
the order of the origins and of the entries of a dictionary, whether a key is dense or sparse, which
scale or digits the points take, how long a run of revisions is. So the same rows, with the same
keys and stem and cut at the same sizes, give the same bytes in every implementation, and the
SHA-256 of the content is the digest that names the block ([section 1](SPEC.md#1-overview)). How the
content is cut into parts and compressed is not in the digest, so a store may compress a file again
without changing it.

### Caches outside the content

Triangles, outlines and other things a user makes from the rows depend on what the rows mean, which
the format does not know. So the format does not make them, and keeps them out of the content: a
cache follows the part of its page, and the digest of the block is the hash of the content without
its caches ([section 6](SPEC.md#6-a-file)). A store may add, drop or replace the caches of a file
without changing its digest. The user that named a cache checks it against the rows of its page
before it uses it, and drops it when they do not agree.

### Floats by XOR

The floats of a `struct` column, and the points that are neither decimal nor written from a first
value (below), are written as the XOR of the 64 bits of each value with those of the value before it
([section 3.2](SPEC.md#32-floats-by-xor)). Close values share their high bits, so their XOR has many
leading zeros, and the same value again costs one bit. The height 12.5 alone is the bits
`4029000000000000`: a new window of 1 leading zero bit and 15 meaningful bits, `c2 74 02 90`. A
second 12.5 adds the one bit `0`, which still fits in those 4 bytes. 12.5 then 12.75 gives `c2 74 02
9e 00 40`.

### Decimal values

A source often writes its coordinates with a few decimal digits, as this building has 4. A value is
decimal at `d` digits when `v × 10^d` rounds to an integer `k` that divides back to `v`, bit for bit
([section 3.3](SPEC.md#33-decimal-values)). 139.7671 is decimal at 4 digits, `k` 1397671. The points
of a row whose values are decimal are written as the differences of their `k`
([section 4.3](SPEC.md#43-the-points-of-a-form)): the five values of x of the building are the 8
bytes `a7 ce aa 01 04 00 44 00`, against 40 bytes of float64. The values of a row that are not all
decimal at the scale, such as a row holding 0.30000000000000004, are written from their first values
(below) or by XOR. Nothing is rounded either way: the reader divides `k` by `10^d` and gets the same
bits.

### Points from a first value

A shape moved by an amount that is not decimal is not decimal any more. The building moved by
1/30000 in x has the x `139.76713333333333, 139.76753333333335, 139.76753333333335,
139.76713333333333, 139.76713333333333`, of no digits. Its values still keep steps of 10^-4 from
each other, so the row is written from the first value of each of its lists
([section 3.4](SPEC.md#34-values-from-a-first-value)): the first value as a float, and each other
value as its step `k` from the first at the fewest digits that give every value back (4 here: `k` is
4, 4, 0, 0) and a residual, the units of the last place by which the float of the first value plus
`k / 10^4` misses the value (0 here). The x of the moved building, after the mark `43` (-3) of the
third form of the points of [section 4.3](SPEC.md#43-the-points-of-a-form):

```text
41                                  no scale (-1)
01 01                               rows from their first values: row 0
01 04                               its digits: 4
0a c3 ec 06 17 88 c5 b3 44 ad 20    the first value of its list, by XOR
04 04 00 44 00                      k: +4, 0, -4, 0 from the one before
04 00 00 00 00                      the residuals: 0, 0, 0, 0
00                                  no other row by XOR
```

The steps are those of the building before it moved. A row rotated or scaled has steps of many
digits and is written at more of them. A row that no digits give back with residuals of at most 63
(a value close to 0 beside values far from it) is written by XOR. A reader adds `k / 10^d` to the
first value and the residual to the bits of the sum, and gets the same bits.

A decimal value of [section 2.1](SPEC.md#21-the-values) is another thing: a value of base 10 of its
own kind, with a coefficient and a scale, for a source that holds numbers of base 10 (`1.10` and
`1.1` are two values).
