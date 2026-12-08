# n8n-nodes-nexos-ai

n8n community node for [nexos.ai](https://nexos.ai): a **nexos.ai Chat Model** sub-node for AI Agent and
AI Chain workflows. It works like n8n's built-in OpenRouter Chat Model: paste your nexos.ai API key and
pick a model. The base URL is built in.

## Setup

1. **Credential** (`nexos.ai API`): paste your nexos.ai API key. Nothing else to fill in.
2. **Node**: add *nexos.ai Chat Model* to an AI Agent / Basic LLM Chain. The **Model** dropdown is loaded
   live from your account (`GET /v1/models`), so you only see models you may use. You can also type a model
   name or ID via an expression.

## Options

Only options you add are sent. nexos rejects parameters a model does not support (for example `temperature`
on reasoning models) with a 400, so nothing is injected by default.

| Option | Sent as |
|---|---|
| Reasoning Effort (`none` … `xhigh`, `max`) | `reasoning_effort` |
| Verbosity | `verbosity` |
| Maximum Number of Tokens (`-1` = no limit) | `max_completion_tokens` |
| Response Format (Text / JSON) | `response_format` |
| Sampling Temperature, Top P, Frequency / Presence Penalty | `temperature`, `top_p`, `frequency_penalty`, `presence_penalty` |
| Timeout (ms), Max Retries | client-side |

Differences from the OpenRouter node: no *Provider Routing* block (nexos routes server-side), plus
*Verbosity* and the `max` / `none` reasoning levels.

## Base URL

The credential carries a hidden `url` field defaulting to `https://api.nexos.ai/v1` (same pattern as the
OpenRouter credential). It is not shown in the UI. To point at another nexos endpoint, set `url` when creating the
credential through the n8n API/CLI, or change the default in `credentials/NexosAiApi.credentials.ts`.

## Known limitation

Unlike the OpenRouter node, this node cannot normalise `arguments: ""` to `"{}"` for tools without
parameters in non-streaming responses. `@n8n/ai-node-sdk` exposes no fetch hook, and LangChain rebuilds the model
on `bindTools()`, so patching the instance does not survive. Streaming is unaffected. A test
(`it.fails` in `tests/integration`) pins this and will flag when the SDK handles it.

## Development

```bash
npm install
npm run lint        # n8n-node lint (strict, n8n Cloud rules)
npm run typecheck   # src + tests
npm test            # unit + integration (vitest)
npm run build       # n8n-node build -> dist/
npm run dev         # n8n-node dev (needs Docker)
```

Tests: `tests/unit` covers the credential, node description and option mapping. `tests/integration` runs the
real node through `@n8n/ai-node-sdk` `supplyModel` and LangChain against an in-process mock of the nexos.ai API
(global `fetch` stubbed) and asserts on the requests (auth header, body fields, streaming, tool calls, error
handling).

Requires an n8n release that bundles `@n8n/ai-node-sdk` (`aiNodeSdkVersion: 1`).
