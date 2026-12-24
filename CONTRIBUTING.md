# Contributing

This repository holds the specification and the test vectors of Tabane.

## Reporting a problem

Open an issue at <https://github.com/sakuzu/tabane/issues>, in English or Japanese.

- For a mistake or an unclear point of the specification, name the section
- For a vector that seems wrong, name the file and the case, and say what your implementation gives
- A problem of an implementation belongs to its repository:
  [tabane-ts](https://github.com/sakuzu/tabane-ts/issues) or
  [tabane-go](https://github.com/sakuzu/tabane-go/issues)

Do not open an issue for a security problem: see [SECURITY.md](SECURITY.md).

## Proposing a change

Open an issue first, so that the change can be agreed on before you write it. A pull request that
fixes a typing mistake needs none.

The files of `vectors/` are written by the tests of tabane-ts, so a change to them starts there.

Contributions are taken under the license of the repository, the Apache License 2.0
([LICENSE](LICENSE), section 5).
