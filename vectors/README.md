# Test vectors

Every implementation of Tabane passes these files. [Section 9 of SPEC.md](../SPEC.md#9-test-vectors)
gives their form and what an implementation does with each. They are written by
[tabane-ts](https://github.com/sakuzu/tabane-ts) from its tests, so do not edit them by hand.

- `values.json`: the canonical bytes of values with their JSON form, and the bytes and texts every
  reader refuses
- `invalid.json`: the blocks, files and manifests every reader refuses, and the inputs every writer
  refuses, each with why
- `rows/`: one file per case of rows, with the input, the bytes of its blocks and files, the rows
  read back and, for some, a manifest. The `description` of each file says what it covers. Start with
  `plane.json`, the smallest
