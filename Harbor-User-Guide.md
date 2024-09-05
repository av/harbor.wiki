This is a high-level guide of the key functionality for getting started with Harbor and managing the main services.

You'll find many more detailed examples in the [Services](./Services.md) and [Harbor CLI Reference](./Harbor-CLI-Reference.md).

## Getting Started

Start Harbor with default services:

```bash
harbor up
```

This will start Ollama and Open WebUI by default. These two are default services

> [!TIP]
> You can configure default services using [`harbor defaults`](./Harbor-CLI-Reference.md#harbor-defaults)

Access the Open WebUI interface:

```bash
harbor open
```

`harbor open` uses `harbor url` under the hood. You can specify a service name to open a specific service URL:
```bash
# See the URL
harbor url <service handle>
harbor open <service handle>
```

To add additional services, use:

```bash
harbor up <service handle>
```

> [!TIP]
> Every service in Harbor will have its own dedicated "handle" that can be used with most compatible commands. You'll find all the handles in the [Services](./Services.md) section. For example, Open WebUI has the handle `webui`.

For example:
```bash
harbor up searxng
```

## Running LLMs

### Ollama

Ollama is the default LLM backend due to its convenience for the end-user, it's main benefit is that it determines system resources and features very well automatically.

List available models:
```bash
harbor ollama list
```

Pull a new model:
```bash
harbor ollama pull <model_name>
```

> [!TIP]
> You can run any `ollama` commands via `harbor ollama ...`

### llama.cpp

Set model to run:
```bash
harbor llamacpp model <huggingface_model_url>
```

Download model to shared cache:
```bash
harbor hf download <user/repo> <file.gguf>
```

### vLLM

Set model:
```bash
harbor vllm model <model_name>
```

## Configuring Services

### Open WebUI

- Set custom name:
```bash
harbor webui name "My Assistant"
```

- Set log level:
```bash
harbor webui log DEBUG
```

### llama.cpp

- Set extra arguments:
```bash
harbor llamacpp args '--max-tokens 1024 -ngl 100'
```

### vLLM

- Set extra arguments:
```bash
harbor vllm args '--dtype bfloat16'
```

## Using Satellite Services

### SearXNG (Web Search)

1. Start SearXNG:
```bash
harbor up searxng
```

2. Open WebUI will automatically use it for Web RAG functionality

### Text-to-Speech

1. Start TTS service:
```bash
harbor up tts
```

2. Configure voices in ```tts/config/voice_to_speaker.yaml```

## Accessing Service URLs

Get URL for any service:
```bash
harbor url <service_name>
```

## Viewing Logs

```bash
harbor logs <service_name>
```

## Stopping Services

Stop all services:
```bash
harbor down
```
