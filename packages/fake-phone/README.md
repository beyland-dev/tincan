# @beyland/tincan-fake-phone

A scripted iPhone for Tincan. It implements `@beyland/tincan-core`'s `PhonePort` from JSON scenarios,
for tests, demos and developing without a phone or Bluetooth hardware.

> Most people want the [Tincan desktop app](https://tincan.beyland.app/download.html) or the
> [`@beyland/tincan`](https://www.npmjs.com/package/@beyland/tincan) command line, not this package.
> It's published as a building block of Tincan and its API may change between 0.x releases.

```sh
TINCAN_FAKE_PHONE=fixtures/scenarios/busy-group.json tincan daemon
```

Scenarios use synthetic data only (555 numbers, made-up names). Tincan's automated tests run against
this fake phone and never touch a real one.

## Links

- Website and docs: <https://tincan.beyland.app/docs.html>
- Source, issues and architecture: <https://github.com/beyland-studio/tincan>
  ([docs/architecture.md](https://github.com/beyland-studio/tincan/blob/main/docs/architecture.md))
- Security policy: <https://github.com/beyland-studio/tincan/blob/main/SECURITY.md>

## License

MIT. Apple and iPhone are trademarks of Apple Inc.; Tincan is not affiliated with or endorsed by Apple.
