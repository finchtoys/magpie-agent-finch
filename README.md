# magpie-plugin

Finch's plugin for [Magpie](https://usemagpie.ai/), and the file contract it relies on.

## What is here

- [`packages/finch`](packages/finch) — `@magpie-community/agent-finch`. It adds Finch to
  Magpie's Agents page: pick one of Magpie's models in Finch's row and Magpie writes it
  into Finch's supported external-model integration file,
  `~/.finch/config/integrations/magpie.json`. Finch watches that file and imports it
  through its own model-settings transaction, so the model catalog and the default model
  update without a restart.
- [`docs/external-model-integration.md`](docs/external-model-integration.md) — the file
  contract itself, for any outside tool that wants Finch to use its models.

The plugin's runtime is a single import-free file for Magpie's moejs sandbox: no
dependencies, no `main` and no install hooks.

## Where the plugin is published

- Magpie installs it through the community registry: it is submitted to
  [magpie-community/plugins](https://github.com/magpie-community/plugins) as
  `@magpie-community/agent-finch`, and that is the copy Magpie reads and publishes from.
- This repository is Finch's own home for the source. The files under `packages/finch/`
  are the same package; changes are made here and then submitted there.

## Status

Finch reads `config/integrations/` in the next release. A released Finch older than that
has no integration file support yet, so the Agents row would connect to a Finch that
ignores it.

## Development

The package has no dependency install step; it needs [Bun](https://bun.sh/) for its
tests, and TypeScript 5.x on `PATH` for the optional type check:

```sh
cd packages/finch
bun run test      # descriptor and connect() unit tests
bun run typecheck # strict JS type check of the runtime agent
```

The tests use synthetic inputs. They are not a Magpie moejs load or a Finch desktop
acceptance run.

## License

MIT. See [LICENSE](LICENSE).
