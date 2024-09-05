This is a high-level guide of the key functionality for getting started with Harbor and managing the main services.

You'll find many more detailed examples in the [Services](./Services.md) and [Harbor CLI Reference](./Harbor-CLI-Reference.md).

## Getting Started

1. Start Harbor with default services:

```bash
harbor up
```

This will start Ollama and Open WebUI by default.

> [!TIP]
> You can configure default services using [`harbor defaults`](./Harbor-CLI-Reference.md#harbor-defaults)

2. Access the Open WebUI interface:

```bash
harbor open
```

> [!TIP]
> `harbor open` uses `harbor url` under the hood. You can specify a service name to open a specific service URL:
> ```bash
> harbor open <service_name>
> ```

3. To add additional services, use:

```bash
harbor up <service_name>
```

For example:
```bash
harbor up searxng
```

## Managing Models

### Ollama

- List available models:
```bash
harbor ollama list
```

- Pull a new model:
```bash
harbor ollama pull <model_name>
```

### llama.cpp

- Set model to run:
```bash
harbor llamacpp model <huggingface_model_url>
```

- Download model to shared cache:
```bash
harbor hf download <user/repo> <file.gguf>
```

### vLLM

- Set model:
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
