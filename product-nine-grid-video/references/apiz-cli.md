# APIZ CLI Reference

Use the `apiz` CLI as the default execution layer for image, video, audio, task, and tool capabilities.

## Install And Login

Check whether the CLI exists:

```bash
command -v apiz
```

If missing:

```bash
# macOS / Linux
curl -fsSL https://apiz.ai/cli | sh

# Windows
scoop install apiz
```

Login:

```bash
apiz auth login --api-key "$APIZ_API_KEY"
```

Do not print real API keys. Prefer an environment variable or let the user paste the key into their own shell.

## Required Preflight

Always run before generation:

```bash
apiz account balance --json
```

Stop and tell the user the concrete reason if authentication fails, the CLI is missing, or balance is insufficient.

## Model Discovery

```bash
apiz models list --category image --json
apiz models list --category video --json
apiz models list --category audio --json
```

Inspect the selected model:

```bash
apiz models info <model-id> --json
```

Read model docs when schema or examples are unclear:

```bash
apiz models docs <model-id> --lang zh
```

## Generation

Use `--json` by default:

```bash
apiz generate "<prompt>" --model <model-id> --wait --json
```

Add common parameters as needed:

```bash
apiz generate "<prompt>" \
  --model <model-id> \
  --image-url "<image-url>" \
  --image-size "1:1" \
  --wait \
  --json
```

```bash
apiz generate "<prompt>" \
  --model <model-id> \
  --aspect-ratio "9:16" \
  --duration 15 \
  --params '{"image_files":["https://example.com/product.png","https://example.com/grid.png"]}' \
  --wait \
  --json
```

Use `--params '{"key":"value"}'` for schema-specific fields from `apiz models info`.

## Task Results

For async tasks:

```bash
apiz tasks get <task-id> --json
apiz tasks wait <task-id> --json
```

Judge success or failure from `status`, `result`, `error`, and `message`.

## Reporting

For images and videos, summarize:

- Task ID.
- Model ID.
- Key parameters.
- Accessible result URL(s).
- Any error or warning from `error` / `message`.

Do not include API keys in chat output, logs, commits, or generated documentation.
