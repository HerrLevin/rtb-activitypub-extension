# Reisetagebuch ActivityPub extension

An ActivityPub extension for federating structured **location check-ins** and
**public transport trips** on ordinary `Note` objects. Servers that don't know
it still see a normal post. Servers that implement it get coordinates, stops,
times and trip metadata.

- 📄 **[Specification](spec.md)**
- 🧩 [JSON-LD context](context.jsonld) · namespace `https://reisetagebu.ch/ns#`
- ✅ [JSON Schema](schema/rtb-extension.v1.schema.json)
- 💡 [Examples](examples)

Reference implementation: [reisetagebu.ch](https://github.com/HerrLevin/reisetagebuch).

## Contributing

Feedback, implementation reports and proposals are welcome, see
[CONTRIBUTING.md](CONTRIBUTING.md).

## License

[CC0 1.0](LICENSE): implement it however you like.
