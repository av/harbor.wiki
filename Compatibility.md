Known compatibility issues between the services and models.

## Format

The format of the page is as follows:

```markdown
## Service | Model

Short description of nature/cause of the issue

### Affected Service, Model (or combination)

Description of the issue affects the service or combination of services, possible workaround.
```
## Gemma 2 - System Prompt

Gemma 2 models lack a system prompt.

### `vllm` x `searxng` x `webui`

When WebRAG is enabled, Open WebUI will send requests to the respective backend that will use the system role (for RAG). Such requests will fail with Gemma 2 (or other models without system prompt support) when running against VLLM.

### `cmdh`

`cmdh` needs a system prompt to outline the task.

#### Workaround

Unfortunately - switch to another model. Alternatively, disable WebRAG.

## LiteLLM - Dynamic Dependencies

When LiteLLM starts, it tries to install Node.js and some other packages right at the runtime. This may cause issues when running in a restricted environment or when related CDNs are unavailable.

Diagnostic:

`harbor logs litellm` is stuck at:
```bash
# First candidate
litellm  | Installing Prisma CLI

# Another candidate
litellm  |  * Install prebuilt node (22.5.1) ..... done.
```
### `litellm` x `webui`

When LiteLLM is stuck at the setup phase, WebUI won't load any of the proxied models.

#### Workaround

Restart the service a few times until it starts successfully.

## WebUI - Missing models in the list

WebUI v0.3.11 fails to load models from OpenAI-compatible endpoints when the API key is specified as an empty string (or missing).

Example configuration that'll not work:

```json
{
  "openai": {
		"api_base_urls": [
			"http://mistralrs:8021/v1"
		],
		"api_keys": [
			""
		],
		"enabled": true
	}
}
```

#### Workaround

Setup the endpoint to use an actual API key or a fake API key if supported by the service.

```json
{
  "openai": {
		"api_base_urls": [
			"http://mistralrs:8021/v1"
		],
		"api_keys": [
			"sk-mistralrs"
		],
		"enabled": true
	}
}
```

## Exllama2 - GPTQ

Exllama2 (and related engines - Aphrodite engine, TabbyAPI, etc) only support GPTQ in 4-bits. You can detect this problem when running, for example, a 2-bit GPTQ model and seeing logs like these:

```bash
RuntimeError: q_weight and gptq_qzeros have incompatible shapes
```

#### Workaround

Switch to a 4-bit GPTQ model if possible. Otherwise, switch to another inference backend.

## vLLM - Out of workspace memory in AlignedAlloactor

This is an error between vLLM and FlashInfer attention backend.

#### Workaround

Ensure you're running the latest vLLM version.

```bash
harbor pull vllm
```