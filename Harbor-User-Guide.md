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

Llama.cpp own cache:
```bash
harbor llamacpp model <full hugging face gguf URL>

# Example
harbor llamacpp model https://huggingface.co/cognitivecomputations/dolphin-2.9.4-llama3.1-8b-gguf/blob/main/dolphin-2.9.4-llama3.1-8b-Q4_K_S.gguf
```

The model will be downloaded and cached on the next `harbor up` with `llamacpp` service.

> [!TIP]
> You can quickly jump to HuggingFace model lookup with `harbor hf find` command:
> ```bash
> harbor hf find dolphin gguf
> ```

Use shared HuggingFace hub cache:
```bash
# Download
harbor hf download <user/repo> <file.gguf>

# Locate the file
harbor find file.gguf

# Set the path to the model
harbor config set llamacpp.model.specifier -m /app/models/<path to file.gguf>
```

### vLLM

Set model:
```bash
harbor vllm model <user/repo>

# Example
harbor vllm model google/gemma-2-2b-it
```

> [!TIP]
> You can set HuggingFace Hub token to access gated/private models:
> ```bash
> harbor hf token <your HF token>
> ```
> This token will be pre-configured for services that might need it for such purpose.

## Configuring Services

There are three layers of configuration in Harbor:

### Service CLIs

For the most common/frequent configs, Harbor provides CLI aliases, one such example is configuration of service models:
```bash
# Setting service model via CLI alias
harbor llamacpp model https://huggingface.co/lm-kit/gemma-2-2b-gguf/blob/main/gemma-2-2B-Q8_0.gguf
harbor tgi model google/gemma-2-2b-it
harbor vllm model google/gemma-2-2b-it
harbor aphrodite model google/gemma-2-2b-it
harbor tabbyapi model google/gemma-2-2b-it-exl2
harbor mistralrs model google/gemma-2-2b-it
harbor opint model google/gemma-2-2b-it
harbor cmdh model google/gemma-2-2b-it
harbor fabric model google/gemma-2-2b-it
harbor parler model parler-tts/parler-tts-large-v1
harbor airllm model meta-llama/Meta-Llama-3.1-8B-Instruct
harbor txtai rag model llama3.1:8b-instruct-q6_K
harbor aider model llama3.1:8b-instruct-q6_K
harbor chatui model llama3.1:8b-instruct-q6_K
harbor aichat model llama3.1:8b-instruct-q6_K
```

> [!NOTE]
> As you can see above, services accept different values for the model specifier, depending on their internal configuration. Refer to [Services](./Services.md) docs for detailed instructions on how to configure each service.

Versions:
```bash
# Setting service version via CLI alias
harbor vllm version 0.5.3
harbor webui version main
harbor mistralrs version 0.3
harbor chatui version latest
harbor comfyui version latest-cuda
```

> [!TIP]
> Most Service CLIs will also have dedicated help entries showing all available options:
> ```bash
> harbor <service> --help
> ```

### Harbor Config

Service CLIs are aliases for the underlying Harbor Config. It can be accessed directly via `harbor config` command:

```bash
# Usage help
harbor config --help
```

`harbor config` works with the `.env` file as a key/value store, allowing you to set and get configuration values for services.

```bash
# See all configuration options
harbor config ls
# WEBUI_NAME    Harbor
# VLLM_VERSION  v0.5.3
# ... Many more options

# Get a specific value, accepts various aliases
harbor config get VLLM_VERSION
harbor config get vllm_version
harbor config get vllm.version

# Set a value, accepts same aliases as above
harbor config set webui.name v0.5.3
```
See a more detailed overview in the [`harbor config` CLI reference](./Harbor-CLI-Reference.md#harbor-config)

### Using configuration files

Most of the services can be configured via either `.env` or a specific `yaml`, `json`, `toml` configuration (refer to service docs for specifics).

Harbor will either track where such files are stored on the host or will contain them in its workspace.

```bash
# Show the path to the Harbor workspace
harbor home

# Open workspace in the file manager
open $(harbor home)

# Shortcut for VS Code users
harbor vscode
```

You can find all the external tracked configuration folders by listing related configurations:

```bash
harbor config ls | grep CONFIG_PATH
```

Certain services will also have a dedicated cache folder, which can be found in the same way:
```bash
harbor config ls | grep CACHE
```

When you have a specific config key, you can open it in the file manager using:
```bash
open $(eval echo "$(harbor config get hf.cache)")
```

## Using Satellite Services

### SearXNG (Web Search)

Start SearXNG
```bash
harbor up searxng
```
Open WebUI will automatically use it for Web RAG functionality

### Text-to-Speech

Start TTS service:
```bash
harbor up tts
```
Configure voices in ```tts/config/voice_to_speaker.yaml```

## Accessing Service URLs

Get URL for any service:
```bash
harbor url <service handle>
```

## Viewing Logs

```bash
harbor logs <service handle>
```

## Stopping Services

Stop all services:
```bash
harbor down
```
