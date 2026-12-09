# Runtime-block template fixture (throwaway)

Test fixture for a release test of the Trinity agent platform. Each branch holds one small agent template whose
`template.yaml` declares a `runtime:` block. Two branches are wrong on purpose, to show the refusal.

| Branch | `runtime:` block |
|---|---|
| `gemini` | `{type: gemini-cli, model: gemini-3-flash}` |
| `codex` | `{type: codex, model: gpt-5.6-sol}` |
| `opencode` | `{type: opencode, model: ollama/qwen3:4b}` |
| `claude-model` | `{model: claude-sonnet-4-6}` |
| `bad-type` | `{type: gemni}` (unknown runtime, on purpose) |
| `bad-pair` | `{type: opencode, model: qwen3}` (model without a provider, on purpose) |

Nothing here is meant to be used as a real agent. This repository is deleted when the test is done.
