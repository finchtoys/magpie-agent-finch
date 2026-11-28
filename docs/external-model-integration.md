# External model integration

A contract for outside tools — model gateways, proxies, scripts — that want Finch to
use their models. The writer never touches Finch's own model store: it writes one
small JSON file in its own directory, and Finch reads that file and imports it
**through its own model-settings transaction**.

The usual use is exposing a local or remote gateway as a single provider in Finch.
The [Magpie agent plugin](./finch.agent.js) in this repository (see the
[README](./README.md)) does exactly that.

## 1. Directory and files

| Item | Value |
| --- | --- |
| Directory | `<Finch home>/config/integrations/` — `~/.finch/config/integrations/` in a production install |
| File | `<id>.json` — one file per integration; the file name must equal the document's `id` |
| Ownership | The file belongs to the tool that writes it; Finch only reads it. Deleting the file removes the integration. |
| When it is read | The writer may change the file whenever it likes. Finch syncs once at startup, then watches the directory and syncs on change — no restart is needed. |

`id` must match `^[a-z0-9][a-z0-9._-]{0,31}$`. It also decides:

- the generated provider id: `integration-<id>`. The `integration-` prefix is reserved
  for integration files, so do not create a provider with that prefix by hand.
- the file name: `<id>.json`.

## 2. Document format (`schemaVersion` 1)

```json
{
  "schemaVersion": 1,
  "id": "magpie",
  "name": "Magpie",
  "protocol": "openai-completions",
  "baseUrl": "http://127.0.0.1:3425/v1",
  "apiKey": "magpie-finch",
  "headers": { "x-tenant": "ops" },
  "defaultModel": "claude/claude-opus-5-5",
  "models": [
    {
      "requestModel": "claude/claude-opus-5-5",
      "name": "Claude Opus 5.5",
      "contextLength": 200000,
      "supportsVision": true,
      "supportsThinking": true,
      "supportsThinkingModeSwitch": false,
      "thinkingModes": ["on"],
      "reasoningLevels": ["low", "medium", "high"],
      "defaultReasoningEffort": "medium",
      "instant": false,
      "enabled": true
    }
  ]
}
```

| Field | Required | Notes |
| --- | --- | --- |
| `schemaVersion` | yes | Only `1` is accepted today. |
| `id` | yes | The integration id, as above; must equal the file name without the extension. |
| `name` | yes | The provider name shown in Finch. |
| `protocol` | yes | One of `anthropic-messages`, `openai-completions`, `openai-responses`, `openai-codex-responses`. |
| `baseUrl` | yes | An `http(s)` address. This is the address Finch actually requests, for example a gateway's `/v1`. |
| `apiKey` | no | The upstream key. **On disk it is envelope-encrypted by Finch**; write it in plain text. |
| `headers` | no | Provider-level extra request headers (at most 16). Finch's own reserved names (`authorization`, `user-agent`, `content-type` and similar) are rejected. |
| `models` | yes | Non-empty. `requestModel` is the name sent upstream — for a gateway such as Magpie, its catalog id like `claude/claude-opus-5-5`. Must not repeat. |
| `models[].name` | yes | The display name. |
| `models[].contextLength` | yes | A positive integer context window. **Finch's model definition does not accept an unknown window**: leave a model with an unknown window out of the file. |
| `models[].supports*`, `instant` | no | Capability flags; omitting one means "unknown". |
| `models[].thinkingModes` | no | Explicit thinking modes: `[]`, `["on"]`, or `["on", "off"]`. When present, Finch derives `supportsThinking` and `supportsThinkingModeSwitch` from it. |
| `models[].reasoningLevels` | no | Supported reasoning levels from `low`, `medium`, `high`, `xhigh`, `max`. |
| `models[].defaultReasoningEffort` | no | Default reasoning level when thinking is enabled; must be an entry in `reasoningLevels`. |
| `models[].enabled` | no | Defaults to `true`. **The file is the only source of a model's enabled state.** |
| `defaultModel` | no | Set a model as Finch's default by writing its `requestModel`. It must be one of this document's own `models` and must be `enabled`. |

## 3. What Finch does with it

1. **Import.** Finch reads the file, projects it onto the custom provider
   `integration-<id>` and writes it through `ModelSettingsService`. Stable-id
   assignment, provider ordering, model ordering, the credential envelope and the
   write journal all stay Finch's job. A writer never edits `config/models.json`,
   `config/providers.json` or `state/model-migration.json` itself.
2. **Stable model ids.** The same `requestModel` keeps the same internal id across
   syncs. Renaming it or changing its context window in the file does not change that
   id, so a user's default model, pins and existing conversations keep working.
3. **Provider position.** The provider is appended to the end of the model list on the
   first sync and keeps its position afterwards, so the user's own ordering is not
   disturbed.
4. **Default model.** Finch changes the default model only when a document declares
   `defaultModel`. When several documents declare one, the first by `id` wins. A
   `defaultModel` that points at a model with `enabled: false` is ignored.
5. **Removal.** If the file is deleted, or the document is empty (an empty file or
   `{}`, which is what Magpie leaves on disconnect), the next sync removes that
   provider and its models and clears any default-model reference to it. The user's own
   providers, default model and pins are untouched.
6. **Invalid is not a removal.** If the file is still there but cannot be read or
   understood — bad JSON, an unknown schema, an invalid field — Finch keeps the last
   good result for that integration and only logs a diagnostic. A mistyped file should
   never delete a user's provider, and it does not block Finch's startup or any other
   model configuration.
7. **In the UI.** An integration provider is an ordinary custom provider. Editing it in
   the UI is temporary: the next sync (a file change, or restarting Finch) overwrites
   it from the file. To make a change last, change the file.

## 4. Recommendations

- A local loopback gateway usually does not check the key, but write an attributable
  value anyway, for example `magpie-finch`.
- Write only your own file. Do not write another integration's file, and do not write
  Finch's model store.
- Finch creates the directory at startup if it is missing. You do not have to create it
  first, but tolerate the directory not existing yet when you write — `mkdir -p` first.
- No restart is needed after a change: the directory watch triggers a sync. If the
  gateway's address changes, rewrite `baseUrl`.

## 5. Reference implementation

- Magpie side: [`finch.agent.js`](./finch.agent.js) in this repository writes
  `<Finch home>/config/integrations/magpie.json`. It is a connect-only agent: it hands
  over the whole eligible catalog and writes the model Magpie selected as
  `defaultModel`.
- End-to-end manual test:

```sh
cat > ~/.finch/config/integrations/magpie.json <<'JSON'
{ "schemaVersion": 1, "id": "magpie", "name": "Magpie",
  "protocol": "openai-completions", "baseUrl": "http://127.0.0.1:3425/v1",
  "apiKey": "magpie-finch",
  "models": [{ "requestModel": "claude/claude-opus-5-5", "name": "Claude Opus 5.5", "contextLength": 200000 }] }
JSON
```

Deleting that file removes the integration again.

## 6. Why a separate file

Writing `config/models.json` directly would mean reproducing Finch's whole storage:
four files, a write journal, a stable-id registry and a credential envelope, where an
invalid value **blocks** model-configuration loading rather than degrading quietly.
Every schema change would break every writer. The integration file keeps "what an
outside tool wants" separate from "how Finch stores it", so both sides can evolve on
their own.

One file per integration, rather than one shared file, also means the `id` does the
deduplication: it is at once the provider id, the file name and the watch key, with no
registry to maintain.
