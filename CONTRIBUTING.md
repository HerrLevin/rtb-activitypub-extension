# Contributing

This repository holds only the specification. Bugs in the reisetagebu.ch app
belong in [HerrLevin/reisetagebuch](https://github.com/HerrLevin/reisetagebuch).

## How to propose a change

1. Open an issue describing the use case before writing a large PR.
2. In the PR, update `spec.md`, `schema/` and `examples/` **together**. CI
   validates every example against the schema.
3. Mention whether you have implemented the change (or plan to).

## Compatibility rules

- **Additive changes** (a new optional field, a new value in an open set such
  as `foreignIdSourceFormat`) stay within the current `rtbVersion`. This works
  because the schema allows unknown properties and receivers ignore them.
- **Breaking changes** (removing or renaming a field, changing a type, making
  a field required, adding a value to a closed enumeration such as
  `TravelReason`/`TransportMode`) need a new `rtbVersion` and a new schema file
  (`rtb-extension.v2.schema.json`). Older versions stay in the repo.
- The namespace IRI `https://reisetagebu.ch/ns#` never changes.

## License

By contributing you agree that your contribution is released under
[CC0 1.0](LICENSE).
