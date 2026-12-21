# Awesome Fastify

A production-minded, tested guide to Fastify services and plugins.

> This is an independent learning resource, not an official project of the framework or language maintainers.

## Who this is for

Node.js developers designing JSON APIs with explicit schemas and plugins.

## Decision notes

- Encapsulated plugins make dependencies and decoration scope visible.
- JSON schemas can drive validation and serialization.
- `inject()` enables network-free request tests.

## Practical exercise

Build an inventory API as two encapsulated plugins: storage and HTTP routes. Add JSON schemas, test with `inject()`, and confirm a decoration does not leak outside its intended scope.

### Review checklist

- [ ] Inputs are validated at the transport boundary.
- [ ] Error responses are intentional and covered by tests.
- [ ] Framework-specific state does not leak into the domain layer without a reason.
- [ ] Shutdown, timeouts, logging, and sensitive-data handling are documented.
- [ ] A small load test reflects the expected payload and middleware stack.

## Curated official resources

| Resource | Link |
|---|---|
| Fastify getting started | [Open](https://fastify.dev/docs/latest/Guides/Getting-Started/) |
| Plugin guide | [Open](https://fastify.dev/docs/latest/Guides/Plugins-Guide/) |
| Testing guide | [Open](https://fastify.dev/docs/latest/Guides/Testing/) |
| Fastify source | [Open](https://github.com/fastify/fastify) |

The machine-readable version is in [resources.json](resources.json). Each entry records why it belongs in the path and when it was last reviewed.

## Verify the directory

Requires Node.js 20 or newer. No packages are installed and the check does not make network requests.

```bash
npm test
```

The test checks the resource schema, unique HTTPS URLs, README coverage, project-specific notes, and required community files.

## Limitations

- Plugin registration order matters and should be covered by tests.
- Schemas must be reviewed as carefully as route code.
- Performance results change with logging, validation, serialization, and workload.
- Links are curated, not mirrored; upstream pages can move between review cycles.
- Inclusion is based on practical usefulness and official provenance, not sponsorship.

## Contributing and security

See [CONTRIBUTING.md](CONTRIBUTING.md) for link and content proposals. Please use [SECURITY.md](SECURITY.md) for private vulnerability reports. This project follows the [Contributor Covenant](CODE_OF_CONDUCT.md).

## License

MIT © 2026 Jen Johns John. See [LICENSE](LICENSE).
