# ComfyUI Compatibility

The validated compatibility baseline is ComfyUI 0.34.0. Protocol changes must
be confirmed against local fakes, a configured live service, or official
ComfyUI source before changing the client.

## Endpoints in use

The current client uses:

- `/system_stats` for health and system information
- `/object_info` for node and resource discovery
- `/prompt` for workflow submission
- `/history/{prompt_id}` for execution history and completion
- `/view` for generated image retrieval
- `/upload/image` for source image upload
- `/interrupt` and `/queue` for the current cancellation and queue baseline

Workflows must be API-format node maps. The client rejects UI-format workflow
exports. Custom-node workflows require every referenced node and input to be
provided by the configured ComfyUI instance.

## WebSocket behavior

The standard-library WebSocket transport supports `status`, `progress`,
`executing`, `executed`, cached execution, binary previews, and
`execution_error` events. It uses the same `clientId` as REST queueing.
REST polling remains available as the completion fallback.

## Protocol cautions

Upstream documentation identifies global `/interrupt` and queue mutation
endpoints as deprecated in favor of prompt-specific job APIs. They remain the
compatibility baseline for this client. Keep the legacy path available until a
supported-version matrix confirms the replacement.

Before changing protocol behavior:

1. Verify endpoint and response schemas against the target ComfyUI version.
2. Add unit tests using the local fake HTTP server.
3. Add or update an opt-in live integration flow.
4. Record the compatibility change in the source repository's
   `docs/comfyui-compatibility.md`.

DeepWiki is a supplemental upstream reference, not a substitute for local
fakes, configured live flows, or official ComfyUI source/API schemas.