# Frontends

This section covers services that can provide you with an interface for interacting with the language models.

### [Open WebUI](https://docs.openwebui.com/)

> Handle: `webui`
> URL: [http://localhost:33801](http://localhost:33801)

![Demo GIF from official Open WebUI docs](https://docs.openwebui.com/assets/images/demo-d3952c8561c4808c1d447fc061c71174.gif)

![GitHub stars](https://img.shields.io/github/stars/open-webui/open-webui?style=social)
![GitHub forks](https://img.shields.io/github/forks/open-webui/open-webui?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/open-webui/open-webui?style=social)
![GitHub repo size](https://img.shields.io/github/repo-size/open-webui/open-webui)
![GitHub language count](https://img.shields.io/github/languages/count/open-webui/open-webui)
![GitHub top language](https://img.shields.io/github/languages/top/open-webui/open-webui)
![GitHub last commit](https://img.shields.io/github/last-commit/open-webui/open-webui?color=red)
![Hits](https://hits.seeyoufarm.com/api/count/incr/badge.svg?url=https%3A%2F%2Fgithub.com%2Follama-webui%2Follama-wbui&count_bg=%2379C83D&title_bg=%23555555&icon=&icon_color=%23E7E7E7&title=hits&edge_flat=false)
[![Discord](https://img.shields.io/badge/Discord-Open_WebUI-blue?logo=discord&logoColor=white)](https://discord.gg/5rJgQTnV4s)
[![](https://img.shields.io/static/v1?label=Sponsor&message=%E2%9D%A4&logo=GitHub&color=%23fe8e86)](https://github.com/sponsors/tjbck)

Extensible, self-hosted interface for AI that adapts to your workflow. Open WebUI provides plenty of features and QoL goodies for working with LLMs. Notably:
- Model management - create model instances with pre-configured settings, chat with multiple models at once
- Prompt library
- Persistent chat history
- Document RAG

#### Starting

`webui` is one of the default services in Harbor, so you don't need to specify anything special to start it.

```bash
# webui is one of the
# default services
harbor up
```

See [`harbor defaults`](./Harbor-CLI-Reference.md#harbor-defaults) on managing default services.

#### Configuration

You can configure Open WebUI in three ways:
- Via WebUI itself: changes are saved in the `webui/config.json` file, Harbor may override them on restart
  - Copy config changes to the `webui/configs/config.override.json` in order to persist them over Harbor's default config
- Via [environment variables](https://docs.openwebui.com/getting-started/env-configuration/): changes are applied after restarting the Harbor

```bash
# Override the WebUI image version
harbor webui version dev-cuda

# Override WebUI default name
harbor webui name "Jarvis"

# Specify custom secret for JWT tokens
harbor webui secret sk-203948

# Set to DEBUG for more visibility
harbor webui log DEBUG
```

---

### [ComfyUI](https://github.com/comfyanonymous/ComfyUI)

> Handle: `comfyui`
> URL: [http://localhost:34031](http://localhost:34031)

[![Website][website-shield]][website-url]
[![Dynamic JSON Badge][discord-shield]][discord-url]
[![Matrix][matrix-shield]][matrix-url]
<br>
[![][github-release-shield]][github-release-link]
[![][github-release-date-shield]][github-release-link]
[![][github-downloads-shield]][github-downloads-link]
[![][github-downloads-latest-shield]][github-downloads-link]

[matrix-shield]: https://img.shields.io/badge/Matrix-000000?style=flat&logo=matrix&logoColor=white
[matrix-url]: https://app.element.io/#/room/%23comfyui_space%3Amatrix.org
[website-shield]: https://img.shields.io/badge/ComfyOrg-4285F4?style=flat
[website-url]: https://www.comfy.org/
<!-- Workaround to display total user from https://github.com/badges/shields/issues/4500#issuecomment-2060079995 -->
[discord-shield]: https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fdiscord.com%2Fapi%2Finvites%2Fcomfyorg%3Fwith_counts%3Dtrue&query=%24.approximate_member_count&logo=discord&logoColor=white&label=Discord&color=green&suffix=%20total
[discord-url]: https://www.comfy.org/discord

[github-release-shield]: https://img.shields.io/github/v/release/comfyanonymous/ComfyUI?style=flat&sort=semver
[github-release-link]: https://github.com/comfyanonymous/ComfyUI/releases
[github-release-date-shield]: https://img.shields.io/github/release-date/comfyanonymous/ComfyUI?style=flat
[github-downloads-shield]: https://img.shields.io/github/downloads/comfyanonymous/ComfyUI/total?style=flat
[github-downloads-latest-shield]: https://img.shields.io/github/downloads/comfyanonymous/ComfyUI/latest/total?style=flat&label=downloads%40latest
[github-downloads-link]: https://github.com/comfyanonymous/ComfyUI/releases

![ComfyUI Screenshot](https://raw.githubusercontent.com/comfyanonymous/ComfyUI/master/comfyui_screenshot.png)
</div>

This ui will let you design and execute advanced stable diffusion pipelines using a graph/nodes/flowchart based interface.

#### Starting

```bash
# [Optional] Pre-pull the comfyui images, ~4GB
# otherwise will be pulled on start
harbor pull comfyui

# Start the service
# Note that this will
harbor up comfyui

# [Recommended] see service logs to monitor
# initial downloads and setup
harbor logs comfyui -n 100

# [Optional] once started, open the UI
# in your default browser
harbor open comfyui
```

Click "Load Default"

Harbor uses [AI Dock](https://github.com/ai-dock/comfyui) to run ComfyUI. By default, it has authentication enabled and required to access the service.

```bash
# Get current login credentials
harbor comfyui user
harbor comfyui password

# Set new login credentials
harbor comfyui user me
harbor comfyui password mypassword

# Disable/enable web AI Dock auth altogether
harbor comfyui auth false

# Underlying config aliases and ENV variables
harbor config get comfyui.user     # HARBOR_COMFYUI_USER
harbor config get comfyui.password # HARBOR_COMFYUI_PASSWORD
harbor config get comfyui.auth     # HARBOR_COMFYUI_AUTH
```

Harbor uses AI Dock setup that includes a provisioning script for Flux models compatible with the Open WebUI. You can find provisioning script documentation [here](https://github.com/ai-dock/base-image/wiki/4.0-Running-the-Image#provisioning-script), and list of available scripts in the AI Dock's ComfyUI repo [here](https://github.com/ai-dock/comfyui/tree/main/config/provisioning).

#### Configuration

By default, Harbor will load ComfyUI pre-configured to run FLUX models.

ComfyUI is mainly configured via the UI itself. Harbor will use the `comfyui` folder in the workspace to store the configuration files.

```bash
# Show ComfyUI workspace folder
echo $(harbor home)/comfyui
```

> [!IMPORTANT]
> ComfyUI uses `pip` dependencies for managing custom nodes. Those are not automatically synced to the local workspace, so won't automatically persist between Harbor restarts.

```bash
# Sync workspace after updating the nodes
harbor comfyui workspace sync
```

Additional configuration via Harbor CLI:

```bash
# See current version
harbor comfyui version

# Set the version to use
# Accepts package tags from
# AI Dock GHCR: https://github.com/ai-dock/comfyui/pkgs/container/comfyui
harbor comfyui version latest-rocm
```

##### Open WebUI

When running ComfyUI, Open WebUI will also be pre-configured to run a FLUX-based workflow for generating images.

Please refer to the [official Open WebUI documentation](https://docs.openwebui.com/tutorial/images/#setting-up-open-webui-with-comfyui) to adjust the image generation workflow.


#### Documentation

- [ComfyUI Community Documentation](https://docs.comfy.org/get_started/introduction)
- [ComfyUI Community Manual](https://blenderneko.github.io/ComfyUI-docs/)
- [AI Dock Wiki](https://github.com/ai-dock/base-image/wiki)
- [Open WebUI and ComfyUI](https://docs.openwebui.com/tutorial/images/#setting-up-open-webui-with-comfyui)

---

### [LibreChat](https://github.com/danny-avila/LibreChat)

> Handle: `librechat`
> URL: [http://localhost:33891](http://localhost:33891)

<p align="center">
  <a href="https://librechat.ai">
    <img src="https://raw.githubusercontent.com/danny-avila/LibreChat/main/client/public/assets/logo.svg" height="256">
  </a>
</p>

<p align="center">
  <a href="https://discord.librechat.ai">
    <img
      src="https://img.shields.io/discord/1086345563026489514?label=&logo=discord&style=for-the-badge&logoWidth=20&logoColor=white&labelColor=000000&color=blueviolet">
  </a>
  <a href="https://www.youtube.com/@LibreChat">
    <img
      src="https://img.shields.io/badge/YOUTUBE-red.svg?style=for-the-badge&logo=youtube&logoColor=white&labelColor=000000&logoWidth=20">
  </a>
  <a href="https://docs.librechat.ai">
    <img
      src="https://img.shields.io/badge/DOCS-blue.svg?style=for-the-badge&logo=read-the-docs&logoColor=white&labelColor=000000&logoWidth=20">
  </a>
  <a aria-label="Sponsors" href="https://github.com/sponsors/danny-avila">
    <img
      src="https://img.shields.io/badge/SPONSORS-brightgreen.svg?style=for-the-badge&logo=github-sponsors&logoColor=white&labelColor=000000&logoWidth=20">
  </a>
</p>

Enhanced ChatGPT Clone: Features OpenAI, Assistants API, Azure, Groq, GPT-4 Vision, Mistral, Bing, Anthropic, OpenRouter, Vertex AI, Gemini, AI model switching, message search, langchain, DALL-E-3, ChatGPT Plugins, OpenAI Functions, Secure Multi-User System, Presets, completely open-source for self-hosting. More features in development.

#### Starting

```bash
# Will start librechat alongside
# the default webui
harbor up librechat
```

If you want to make LibreChat your default UI, please see the information below:
```bash
# Replace the default webui with librechat
# afterwards, you can just run `harbor up`
harbor defaults rm webui
harbor defaults add librechat

# You'll also want to set librechat as a main UI
harbor config set ui.main librechat

# That'll allow you to open the librechat
# directly with
harbor open
harbor qr
harbor tunnel
```

#### Configuration

LibreChat comes with a lot of features and settings that can be adjusted to your liking. Harbor will keep all the relevant files in the `librechat` folder of the workspace.

- [Official Configuration reference](https://www.librechat.ai/docs/configuration)
- [./librechat/librechat.yml](../blob/main/librechat/librechat.yml) - main configuration file
- [./librechat/.env](../blob/main/librechat/.env) - service-specific environment variables

---

### [HuggingFace ChatUI](https://github.com/huggingface/chat-ui)

> Handle: `chatui`
> URL: [http://localhost:34021](http://localhost:34021)

**Find the docs at [hf.co/docs/chat-ui](https://huggingface.co/docs/chat-ui/index).**

![Chat UI repository thumbnail](https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/chatui-websearch.png)

A chat interface using open source models, eg OpenAssistant or Llama. It is a SvelteKit app and it powers the [HuggingChat app on hf.co/chat](https://huggingface.co/chat).

#### Starting

```bash
# [Optional] pre-pull the images
# (otherwise will be pulled on start)
harbor pull chatui

# Start the service
harbor up chatui
```

Harbor will automatically use SearxNG for Web Search feature in ChatUI if started together

![Searxng in ChatUI](./chatui-searxng.png)

```bash
harbor up searxng chatui
```

If you want to make HuggingFace ChatUI your default UI, please see the information below:

```bash
# Replace the default webui with ChatUI
# afterwards, you can just run `harbor up`
harbor defaults rm webui
harbor defaults add chatui

# You'll also want to set ChatUI as a main UI
harbor config set ui.main chatui

# That'll allow you to open the ChatUI
# directly with
harbor open
harbor qr
harbor tunnel
```


#### Configuration

ChatUI is automatically configured to run with backends supporting OpenAI-compatible APIs: Ollama, llama.cpp, TabbyAPI, etc. Note that ChatUI requires models that support system role.

When running with a backend that supports running multiple models at the same time (Ollama, LiteLLM, etc.), you'll need to specify the exact model to be used.

```bash
harbor config set chatui.ollama.model llama3.1
# Ollama model has an alias
harbor chatui model llama3.1

harbor config set chatui.litellm.model tgi
```

It's possible to adjust the image ChatUI will use:

```bash
# See current version, "latest" by default
harbor chatui version

# Set the version to use
harbor chatui version sha-55645e4
# Same as above
# Also can be set in the .env file
harbor config set chatui.version sha-55645e4
```

You can specify additional _configuration environment variables_ in the `chatui/configs/chatui.config.yml` file. [Official configuration docs](https://huggingface.co/docs/chat-ui/configuration/overview).

---

### [Lobe Chat](https://github.com/lobehub/lobe-chat)

> Handle: `lobechat`
> URL: [http://localhost:34071](http://localhost:34071)

![Lobe Chat splash image](https://raw.githubusercontent.com/lobehub/lobe-chat/main/public/og/cover.png)

Lobe Chat - an open-source, modern-design AI chat framework. Supports Multi AI Providers( OpenAI / Claude 3 / Gemini / Ollama / Azure / DeepSeek), Knowledge Base (file upload / knowledge management / RAG )

#### Starting

```bash
# Will start lobechat alongside
# the default webui
harbor up lobechat
```

If you want to make LobeChat your default UI, please see the information below:
```bash
# Replace the default webui with lobechat
# afterwards, you can just run `harbor up`
harbor defaults rm webui
harbor defaults add lobechat
```

#### Configuration

LobeChat is automatically connected to `ollama` if it's running.

> [!NOTE]
> LobeChat only works with a **predefined** set of models, you can select one when UI is started.

Additional configuration can be done via `override.env` in the `lobechat` service folder.

```bash
# See the full path to the override.env file
echo $(harbor home)/lobechat/override.env

# Edit the file with your favorite editor
vscode $(harbor home)/lobechat/override.env
```

---

### [hollama](https://github.com/fmaclen/hollama)

> Handle: `hollama`
> URL: [http://localhost:33871](http://localhost:33871)

![Hollama UI screenshot](https://raw.githubusercontent.com/fmaclen/hollama/main/tests/docs.test.ts-snapshots/session.png)

A minimal web-UI for talking to Ollama servers.
Run with `harbor up hollama`. Unfortunately, there's no way to pre-configure Ollama URL, so has to be done manually.

```bash
# Grab the URL
harbor url ollama
# First visit should land you right on
# the settings page to set the copied URL
harbor open hollama
```

---

### [PAR LLAMA](https://github.com/paulrobello/parllama)

> Handle: `parllama`
> URL: -

![PAR LLAMA UI screenshot](./parllama.png)

TUI for Ollama.

PAR LLAMA is an amazing terminal UI for interacting with Ollama. Everything you'd expect from a modern chat interface, but in the terminal.

#### Starting

```bash
# Ollama should be one of the
# running services in order to be reachable by parllama
harbor up ollama

# 1. Shortcut
harbor parllama

# 2. Via harbor run - the underlying command is different
harbor run parllama

# 3. Via interactive service shell
harbor shell parllama
$ parllama
```

#### Configuration

`parllama` service will store its global cache on the host.

```bash
# ~/.parllama
harbor config get parllama.cache

# Adjust if needed, note that this
# won't move previously stored cache
harbor config set parllama.cache /path/to/cache
```

---

### [BionicGPT](https://github.com/bionic-gpt/bionic-gpt)

> Handle: `bionicgpt`
> URL: [http://localhost:33901](http://localhost:33901)

![BionicGPT UI screenshot](./bionicgpt.png)

#### Starting

```bash
# [Optional] BionicGPT requires quite a
# few services. You might want to pull them
# ahead of starting the service
harbor pull bionicgpt

# Will start bionicgpt alongside
# the default webui
harbor up bionicgpt
```

Harbor can't configure BionicGPT ahead of time as connectivity configuration is stored in Postgres and can be adjusted via the UI after service starts.

BionicGPT supports `ollama` and Open-AI compatible backends out of the box.

---

# Backends

This section covers services that provide the LLM inference capabilities.

### [Ollama](https://ollama.com/)

> Handle: `ollama`
> URL: [http://localhost:33821](http://localhost:33821)

<div align="center">
 <img alt="ollama" height="200px" src="https://github.com/ollama/ollama/assets/3325447/0d0b44e2-8f4a-4e99-9b52-a5c1c741c8f7">
</div>

![Official Ollama logo](https://dcbadge.vercel.app/api/server/ollama?style=flat&compact=true)

Ergonomic wrapper around llama.cpp with plenty of QoL features.

Ollama is connected directly to the Open WebUI as the main LLM backend.

#### Starting

Ollama is one of the default services, so you don't need to specify anything special to start it.

```bash

harbor up
```

See [`harbor defaults`](./Harbor-CLI-Reference.md#harbor-defaults) on managing default services.

#### Models

You can discover new models via Ollama's [model library](https://ollama.com/library).

Management of the models is possible right from the [Open WebUI Admin Settings](http://localhost:33801/admin/settings/). The models are stored in the global ollama cache on your local machine.

Alternatively, you can use `ollama` CLI itself.

```bash
# Show the list of available models
harbor ollama list

# Pull a new model
harbor ollama pull phi3
```

More generally, you can use a full `ollama` CLI, when the corresponding service is running.

```bash
# Ollama service should be running to access the cli
harbor ollama --help
# See the envrionment variables
# supported by ollama service
harbor ollama serve --help

# Access Ollama CLI commands
harbor ollama version
```

#### Configuration

You can specify Ollama's environment variables (run `harbor ollama serve --help` for reference) in the `.env` and `docker-compose.ollama.yml` files.

```bash
# Configure ollama version, accepts a docker tag
harbor config set ollama.version 0.3.7-rc5-rocm
```

#### API

Retreive the endpoint for `ollama` service with:
```bash
harbor url ollama
```

Additionally, you can find a small [HTTP playbook](./http-catalog/ollama.http) in the [http-catalog](./http-catalog) folder.

---

### [llama.cpp](https://github.com/ggerganov/llama.cpp)

> Handle: `llamacpp`
> URL: [http://localhost:33831](http://localhost:33831)

![llama](https://user-images.githubusercontent.com/1991296/230134379-7181e485-c521-4d23-a0d6-f7b3b61ba524.png)

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Server](https://github.com/ggerganov/llama.cpp/actions/workflows/server.yml/badge.svg)](https://github.com/ggerganov/llama.cpp/actions/workflows/server.yml)
[![Conan Center](https://shields.io/conan/v/llama-cpp)](https://conan.io/center/llama-cpp)

LLM inference in C/C++. Allows to bypass Ollama release cycle when needed - to get access to the latest models or features.

#### Starting

`llamacpp` docker image is quite large due to dependency on CUDA and other libraries. You might want to pull it ahead of time.

```bash
# [Optional] Pull the llamacpp
# images ahead of starting the service
harbor pull llamacpp
```

Start Harbor with `llamacpp` service:

```bash
harbor up llamacpp
```

#### Models

You can find GGUF models to run on Huggingface [here](https://huggingface.co/models?sort=trending&search=gguf). After you find a model you want to run, grab the URL from the browser address bar and pass it to the `harbor config`

```bash
# Quick lookup for the models
harbof hf find gguf

# 1. With llama.cpp own cache:
#
# - Set the model to run, will be downloaded when llamacpp starts
#   Accepts a full URL to the GGUF file (from Browser address bar)
harbor llamacpp model https://huggingface.co/user/repo/file.gguf

# 2. Shared HuggingFace Hub cache, single file:
#
# - Locate the GGUF to download, for example:
#   https://huggingface.co/bartowski/Meta-Llama-3.1-70B-Instruct-GGUF/blob/main/Meta-Llama-3.1-70B-Instruct-Q4_K_M.gguf
# - Download a single file: <user/repo> <file.gguf>
harbor hf download bartowski/Meta-Llama-3.1-70B-Instruct-GGUF Meta-Llama-3.1-70B-Instruct-Q4_K_M.gguf
# - Locate the file in the cache
harbor find Meta-Llama-3.1-70B-Instruct-Q4_K_M.gguf
# - Set the GGUF to llama.cpp
#   "/app/models/hub" is where the HuggingFace cache is mounted in the container
#   "llamacpp.model.specifier" is the "raw" config key for model specifier
#   "-m /path/to/file.gguf" is llama.cpp native CLI argument to set the model to run
harbor config set llamacpp.model.specifier -m /app/models/hub/models--bartowski--Meta-Llama-3.1-70B-Instruct-GGUF/snapshots/83fb6e83d0a8aada42d499259bc929d922e9a558/Meta-Llama-3.1-70B-Instruct-Q4_K_M.gguf


# 3. Shared HuggingFace Hub cache, whole repo:
#
# - Locate and download the repo in its entirety
harbor hf download av-codes/Trinity-2-Codestral-22B-Q4_K_M-GGUF
# - Find the files from the repo
harbor find Trinity-2-Codestral-22B-Q4_K_M-GGUF
# - Set the GGUF to llama.cpp
#   "/app/models/hub" is where the HuggingFace cache is mounted in the container
#   "llamacpp.model.specifier" is the "raw" config key for model specifier
#   "-m /path/to/file.gguf" is llama.cpp native CLI argument to set the model to run
harbor config set llamacpp.model.specifier -m /app/models/hub/models--av-codes--Trinity-2-Codestral-22B-Q4_K_M-GGUF/snapshots/c0a1f7283809423d193025e92eec6f287425ed59/trinity-2-codestral-22b-q4_k_m.gguf
```

> [!NOTE]
> Please, note that this procedure doesn't download the model. If model is not found in the cache, it will be downloaded on the next start of `llamacpp` service.

Downloaded models are stored in the global `llama.cpp` cache on your local machine (same as native version uses). The server can only run one model at a time and must be restarted to switch models.

#### Configuration

You can provide additional arguments to the `llama.cpp` CLI via the `LLAMACPP_EXTRA_ARGS`. It can be set either with Harbor CLI or in the `.env` file.

```bash
# See llama.cpp server args
harbor run llamacpp --server --help

# Set the extra arguments
harbor llamacpp args '--max-tokens 1024 -ngl 100'

# Edit the .env file
HARBOR_LLAMACPP_EXTRA_ARGS="--max-tokens 1024 -ngl 100"
```

You can add `llamacpp` to default services in Harbor:

```bash
# Add llamacpp to the default services
# Will always start when running `harbor up`
harbor defaults add llamacpp

# Remove llamacpp from the default services
harbor defaults rm llamacpp
```

#### `llama.cpp` CLIs and scripts

`llama.cpp` comes with a lot of helper tools/CLIs, which all can be accessed via the `harbor exec llamacpp` command (once the service is running).

```bash
# Show the list of available llama.cpp CLIs
harbor exec llamacpp ls

# See the help for one of the CLIs
harbor exec llamacpp ./scripts/llama-bench --help
```

---

### [vLLM](https://github.com/vllm-project/vllm)

> Handle: `vllm`
> URL: [http://localhost:33911](http://localhost:33911)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vllm-project/vllm/main/docs/source/assets/logos/vllm-logo-text-dark.png">
    <img alt="vLLM" src="https://raw.githubusercontent.com/vllm-project/vllm/main/docs/source/assets/logos/vllm-logo-text-light.png" width=55%>
  </picture>
</p>

A high-throughput and memory-efficient inference and serving engine for LLMs

#### Models

- [Official vLLM models](https://docs.vllm.ai/en/latest/models/supported_models.html)
- [Quantization kernels](https://docs.vllm.ai/en/latest/quantization/supported_hardware.html)

Once you've found a model you want to run, you can configure it with Harbor:

```bash
# Quickly lookup some of the compatible quants
harbor hf find awq
harbor hf find gptq

# This propagates the settings
# to the relevant configuration files
harbor vllm model google/gemma-2-2b-it

# To run a gated model, ensure that you've
# also set your Huggingface API Token
harbor hf token <your-token>
```

#### Starting

```bash
harbor up vllm
```

Models served by vLLM should be available in the Open WebUI by default.

#### Configuration

- [Engine CLI Arguments](https://docs.vllm.ai/en/latest/models/engine_args.html)
- [Environment Variables](https://docs.vllm.ai/en/latest/serving/env_vars.html)

You can configure specific portions of vllm via Harbor CLI:

```bash
# See original CLI help
harbor run vllm --help

# Get/Set the extra arguments
harbor vllm args
harbor vllm args '--dtype bfloat16 --code-revision 3.5'

# Select attention backend
harbor vllm attention ROCM_FLASH

harbor config set vllm.host.port 4090

# Get/set desired vLLM version
harbor vllm version # v0.5.3
# Command accepts a docker tag
harbor vllm version latest
```

You can specify more options directly via the `.env` file.

---

### [TabbyAPI](https://github.com/theroyallab/tabbyAPI)

> Handle: `tabbyapi`
> URL: [http://localhost:33931](http://localhost:33931)

<p align="left">
    <img src="https://img.shields.io/badge/Python-3.10%20|%203.11%20|%203.12-blue" alt="Python 3.10, 3.11, and 3.12">
    <a href="/LICENSE">
        <img src="https://img.shields.io/badge/License-AGPLv3-blue.svg" alt="License: AGPL v3"/>
    </a>
    <a href="https://discord.gg/sYQxnuD7Fj">
        <img src="https://img.shields.io/discord/545740643247456267.svg?logo=discord&color=blue" alt="Discord Server"/>
    </a>
</p>

<p align="left">
    <a href="https://theroyallab.github.io/tabbyAPI">
        <img src="https://img.shields.io/badge/Documentation-API-orange" alt="Developer facing API documentation">
    </a>
</p>

<p align="left">
    <a href="https://ko-fi.com/I2I3BDTSW">
        <img src="https://img.shields.io/badge/Support_on_Ko--fi-FF5E5B?logo=ko-fi&style=for-the-badge&logoColor=white" alt="Support on Ko-Fi">
    </a>
</p>

An OAI compatible exllamav2 API that's both lightweight and fast

#### Models

- Supports same set of models as exllamav2

##### HuggingFaceDownloader

```bash
# Quickly lookup models
harbor hf find exl2

# Using HuggingFaceDownloader
harbor hf dl -m Annuvin/gemma-2-2b-it-abliterated-4.0bpw-exl2 -s ./hf
harbor hf dl -m bartowski/Phi-3.1-mini-4k-instruct-exl2 -s ./hf -b 8_0

# If pulling from the closed or gated repo
harbor hf token <your-token>

# You can then use model specifier
harbor tabbyapi model Annuvin/gemma-2-2b-it-abliterated-4.0bpw-exl2
harbor tabbyapi model bartowski/Phi-3.1-mini-4k-instruct-exl2
```

##### Native HF CLI

```bash
# Download with a model specifier
harbor hf download ChenMnZ/Mistral-Large-Instruct-2407-EfficientQAT-w2g64-GPTQ
# With a specific revision
harbor hf download turboderp/Llama-3.1-8B-Instruct-exl2 --revision 6.0bpw

# Grab actual name for the folder
harbor find ChenMnZ

# Set the model to run
harbor config set tabbyapi.model.specifier /hub/models--ChenMnZ--Mistral-Large-Instruct-2407-EfficientQAT-w2g64-GPTQ/snapshots/f46105941fa36d2663f77f11840c2f49a69d6681/
```

#### Starting

TabbyAPI exposes an OpenAI-compatible API and can be used with related services directly.

```bash
# [Optional] Pull the tabbyapi images
harbor pull tabbyapi

# Start the service
harbor up tabbyapi

# [Optional] Set additional arguments
harbor tabbyapi args --log-prompt true

# See TabbyAPI docs
harbor tabbyapi docs
```

#### Configuration

- [Server options](https://github.com/theroyallab/tabbyAPI/wiki/02.-Server-options)

---

### [Aphrodite Engine](https://github.com/PygmalionAI/aphrodite-engine)

> Handle: `aphrodite`
> URL: [http://localhost:33921](http://localhost:33921)

![aphrodite](https://raw.githubusercontent.com/PygmalionAI/aphrodite-engine/main/assets/aphrodite.png)

PygmalionAI's large-scale inference engine

#### Starting

```bash
# [Optional] pre-pull the image, ~5GB
harbor pull aphrodite

# Start the service
harbor up aphrodite

# [Optional] When loading closed/gated models
# provision the token
harbor hf token <your-token>
```

#### Models

- [Official Quantization docs](https://aphrodite.pygmalion.chat/pages/quantization/support-matrix.html)
- [Supported Model Architectures](https://aphrodite.pygmalion.chat/pages/usage/models.html)

```bash
# Open HF Search to find the models
harbor find gptq

# Download model repo to the global HF cache
# user/repo format
harbor hf download infly/INF-34B-Chat-AWQ

# Get/set the model to run
# in the aphrodite engine
harbor aphrodite model infly/INF-34B-Chat-AWQ
```

#### Configuration

- [Official Engine Options docs](https://aphrodite.pygmalion.chat/pages/usage/openai.html#command-line-arguments-for-the-server)

```bash
# Get/Set the extra arguments for
# the aphrodite engine
harbor aphrodite args
```

---

### [mistral.rs](https://github.com/EricLBuehler/mistral.rs)

> Handle: `mistralrs`
> URL: [http://localhost:33951](http://localhost:33951)

Blazingly fast LLM inference.

<p align="center">
| <a href="https://ericlbuehler.github.io/mistral.rs/mistralrs/"><b>Rust Documentation</b></a> | <a href="https://github.com/EricLBuehler/mistral.rs/blob/master/mistralrs-pyo3/API.md"><b>Python Documentation</b></a> | <a href="https://discord.gg/SZrecqK8qw"><b>Discord</b></a> | <a href="https://matrix.to/#/#mistral.rs:matrix.org"><b>Matrix</b></a> |
</p>

Mistral.rs is a fast LLM inference platform supporting inference on a variety of devices, quantization, and easy-to-use application with an Open-AI API compatible HTTP server and Python bindings.

#### Starting

```bash
# [Optional] Pull the mistralrs images
harbor pull mistralrs

# Start the service
harbor up mistralrs

# Verify service health and logs
harbor mistralrs health
harbor logs mistralrs -n 200
```

#### Models

- [Official compatibility matrix](https://github.com/EricLBuehler/mistral.rs?tab=readme-ov-file#supported-models)
- [Supported architectures in the CLI](https://github.com/EricLBuehler/mistral.rs?tab=readme-ov-file#run-with-the-cli)

```bash
# Open HF Search to find compatible models
harbor hf find gemma2
```

##### Plain models

```bash
# For "plain" models:
# Download the model to the global HF cache
harbor hf download IlyaGusev/gemma-2-2b-it-abliterated
# Set model/type/arch
harbor mistralrs model IlyaGusev/gemma-2-2b-it-abliterated
harbor mistralrs type plain
harbor mistralrs arch gemma2
# Gemma 2 doesnt't support paged attention
harbor mistralrs args --no-paged-attn
# Launch, mistralrs
# Running model will be available in the webui
harbor up mistralrs
```

##### ISQ

mistral.rs supports an interesting technique of [in situ quantization](https://github.com/EricLBuehler/mistral.rs/blob/master/docs/ISQ.md)

```bash
# Gemma2 from the previous example
# IlyaGusev/gemma-2-2b-it-abliterated
# nvidia-smi > 5584MiB

# Enable ISQ
harbor mistralrs isq Q2K
# Restart the service
harbor restart mistralrs
# nvidia-smi > 2094MiB

# Disable ISQ if not needed
harbor mistralrs isq ""
```

The difference will increase for models with larger `Linear` layers. Note that ISQ will affect the performance of the model.

##### GGUF models

Harbor mounts global `llama.cpp` cache to the `mistralrs` service as a `gguf` folder. You can download models in the same way as for `llama.cpp`.

```bash
# Set the model type to GGUF
harbor mistralrs type gguf

# - Unset ISQ off, as it's not supported
# for GGUF models
# - For GGUFs, architecture is inferred from the file
harbor mistralrs isq ""
harbor mistralrs arch ""

# Example 1: llama.cpp cache

# [Optional] See which GGUFs were already downloaded for the llama.cpp
# `config get llamacpp.cache` is also a folder Harbor will mount for Mistral.rs
ls $(eval echo "$(harbor config get llamacpp.cache)")

# Use "folder" specifier to point to the model
# "gguf"          - mounted llama.cpp cache
# "-f Model.gguf" - the model file
harbor mistralrs model "gguf -f Phi-3-mini-4k-instruct-q4.gguf"

# Example 2: HF cache

# [Optional] Grab the folder where the model is located
harbor hf scan-cache

# Use "folder" specifier to point to the model
# "hf/full/path"  - mounted HF cache. Note that you need
#                   a full path to the folder with .gguf
# "-f Model.gguf" - the model file
harbor mistralrs model "hf/hub/models--microsoft--Phi-3-mini-4k-instruct-gguf/snapshots/999f761fe19e26cf1a339a5ec5f9f201301cbb83/ -f Phi-3-mini-4k-instruct-q4.gguf"

# When configured, launch
harbor up mistralrs
```

#### Configuration

Specify extra args via the Harbor CLI:

```bash
# See available options
harbor run mistralrs --help

# Get/Set the extra arguments
harbor mistralrs args --no-paged-attn
```

---

### [openedai-speech](https://github.com/matatonic/openedai-speech)

> Handle: `tts`
> URL: [http://localhost:33861/](http://localhost:33861/)

An OpenAI API compatible text to speech server.

#### Starting

```bash
# [Optional] Pull the tts images
# ahead of starting the service
harbor pull tts

# Sping up Harbor with the TTS instance
harbor up tts
```

Upon the first start, service will initialise its cache and download the necessary models. You can find both in the `tts` folder in the Harbor workspace.

#### Configuration

`openedai-speech` runs two types of models out of the box - `tts-1` (via [piper tts](https://github.com/rhasspy/piper), very fast, runs on cpu) and `tts-1-hd` (via [xtts_v2](https://github.com/idiap/coqui-ai-TTS)  with voice cloning, fast but requires around ~4Gb of VRAM).

##### tts-1

You can map your [Piper voices](https://rhasspy.github.io/piper-samples/) via the [./tts/config/voice_to_speaker.yaml](./tts/config/voice_to_speaker.yaml) file.

Download more voices from the official Piper repo [here](https://github.com/rhasspy/piper/blob/master/VOICES.md).

##### tts-1-hd

[xtts_v2](https://github.com/idiap/coqui-ai-TTS) provides you with a voice cloning feature. It can deliver very pleasant and natural sounding voices with appropriate samples. See the [official repo guide](https://github.com/matatonic/openedai-speech?tab=readme-ov-file#coqui-xtts-v2) on how to set up the voice cloning.

You can find more detailed documentation about `openedai-speech` configuration in the [official repository](https://github.com/matatonic/openedai-speech?tab=readme-ov-file#openedai-speech).

---

### [Parler](https://github.com/huggingface/parler-tts)

> Handle: `parler`
> URL: [http://localhost:33971](http://localhost:33971)

![Parler logo](https://huggingface.co/datasets/parler-tts/images/resolve/main/thumbnail.png)

Parler-TTS is a lightweight text-to-speech (TTS) model that can generate high-quality, natural sounding speech in the style of a given speaker (gender, pitch, speaking style, etc).

#### Starting

```bash
# [Optional] pre-pull the images
# (otherwise will be pulled on start, ~4Gb due to PyTorch)
harbor pull parler

# [Optional] pre-download the parler model
# (otherwise will be downloaded on start)
harbor hf download $(h parler model)

# Start with Parler
harbor up parler

# Open WebUI pre-configured with Parler as voice backend
harbor open
```

#### Configuring

```bash
# Configure model and the voice

# See the current model
# parler-tts/parler-tts-mini-v1 by default
# you can also use older parler models
harbor parler model

# Set new model, for example Parler large
harbor parler model parler-tts/parler-tts-large-v1

# See the current voice prompt
harbor parler voice

# Set the new voice prompt
harbor parler voice "Gary speeks in calm and reassuring tone."

# You'll need to restart after reconfiguring either
harbor restart
```

---

### [text-generation-inference](https://github.com/huggingface/text-generation-inference)

> Handle: `tgi`
> URL: [http://localhost:33851/](http://localhost:33851/)

<a href="https://www.youtube.com/watch?v=jlMAX2Oaht0">
  <img width=560 width=315 alt="Making TGI deployment optimal" src="https://huggingface.co/datasets/Narsil/tgi_assets/resolve/main/thumbnail.png">
</a>

<br/>

<a href="https://github.com/huggingface/text-generation-inference">
  <img alt="GitHub Repo stars" src="https://img.shields.io/github/stars/huggingface/text-generation-inference?style=social">
</a>
<a href="https://huggingface.github.io/text-generation-inference">
  <img alt="Swagger API documentation" src="https://img.shields.io/badge/API-Swagger-informational">
</a>


A Rust, Python and gRPC server for inference from HuggingFace.

#### Starting

TGI's API is not fully compatible with Open Webui, so you also need to use `litellm` if you need to connect them together.

```bash
# [Optional] Pull the tgi images
# ahead of starting the service
harbor pull tgi

# Harbor's litellm is pointing to the tgi
# by default as well
harbor up tgi litellm

# You should now see a new "tgi" model in the Open WebUI
```

#### Models

TGI downloads the models on its own when the service is started. Harbor's instance of the `tgi` will use your global Huggingface cache. TGI supports [multiple quantisation types](https://huggingface.co/docs/text-generation-inference/en/basic_tutorials/launcher#quantize) and one must be specified alongside the model name.

- [Supported model architectures](https://huggingface.co/docs/text-generation-inference/en/supported_models)
- [Quantisation types with links to HF search](https://huggingface.co/docs/text-generation-inference/en/basic_tutorials/launcher#quantize)

When you located the model you're interested to run, Harbor can be configured as following:

```bash
# Specify the repository to run
harbor tgi model repo/model
# Also, specify the type of quant TGI should use
harbor tgi quant awq

# [Optional] some repos store specific version in a revision rather than all together, it can be specified as well
harbor tgi revision 4.0bpw

# [Optional] configure any additional arguments
# that might be needed for a specific model
harbor tgi args '--rope-factor 4.0'

# Alternatively, you can provide a full
# set of args for the TGI CLI in one go
harbor config set tgi.model.specifier '--model-id repo/model --quantize awq --revision 3_5'

# To run a gated model, ensure that you've
# also set your Huggingface API Token
harbor hf token <your-token>
```

TGI will serve one model at a time and must be restarted to switch models.

#### Configuration

In addition to specifying the model, you can provide extra environment variables in the `.env` file or extra arguments to pass to the TGI CLI as defined in the [TGI Cli Options](https://huggingface.co/docs/text-generation-inference/en/basic_tutorials/launcher#quantize)

```bash
# .env
ROPE_SCALING=linear

# CLI
harbor tgi args '--rope-factor 4.0'
```

#### CLI tools

You can run `text-generation-inference` CLIs with `harbor run`:

```bash
# Prints server help
harbor run tgi --help

# Launch a shell and explore on your own
harbor shell tgi
```

When `tgi` service is running, you can access embedded tools via `exec`:

```bash
harbor exec tgi text-generation-server --help
```

---

### [lmdeploy](https://lmdeploy.readthedocs.io/en/latest/get_started.html)

> Handle: `lmdeploy`
> URL: WIP

A toolkit for deploying, and serving LLMs.

WIP

---

### [AirLLM](https://github.com/lyogavin/airllm/tree/main)

> Handle: `airllm`
> URL: [http://localhost:33981](http://localhost:33981)

![airllm_logo](https://github.com/lyogavin/airllm/blob/main/assets/airllm_logo_sm.png?v=3&raw=true)

[**Quickstart**](#quickstart) |
[**Configurations**](#configurations) |
[**MacOS**](#macos) |
[**Example notebooks**](#example-python-notebook) |
[**FAQ**](#faq)

**AirLLM** optimizes inference **memory** usage, allowing 70B large language models to run inference on a single 4GB GPU card without quantization, distillation and pruning. And you can run **405B Llama3.1** on **8GB vram** now.

Note that above is true, but don't expect a performant inference. AirLLM loads LLM layers into memory in small groups. The main benefit is that it allows a "transformers"-like workflow for models that are much much larger than your VRAM.

> [!NOTE]
> AirLLM requires a GPU with CUDA by default, can't be run on CPU.

#### Starting

```bash
# [Optional] Pre-build the image
# Needs PyTorch and CUDA, so will be quite large
harbor build airllm

# Start the service
# Will download selected models if not present yet
harbor up airllm

# See service logs
harbor logs airllm

# Check it's running
curl $(harbor url airllm)/v1/models
```

#### Configuration

AirLLM only supports specific models, see original [README](https://github.com/lyogavin/airllm/blob/main/README.md) for details.

> [!NOTE]
> Default context size is 128, according to official examples

For funsies, Harbor also adds an OpenAI-compatible API to AirLLM, so you can enjoy 40m of wait per request when "chatting" with Llama 3.1 405B.

```bash
# Set the model to run
harbor airllm model meta-llama/Meta-Llama-3.1-8B-Instruct

# Set the context size to use
harbor airllm ctx 1024

# Set the compression
harbor airllm compression 4bit
```

---

### [SGLang](https://github.com/sgl-project/sglang)

> Handle: `sglang`
> URL: [http://localhost:34091](http://localhost:34091)

<div align="center">
<img src="https://raw.githubusercontent.com/sgl-project/sglang/main/assets/logo.png" alt="logo" width="400"></img>

[![PyPI](https://img.shields.io/pypi/v/sglang)](https://pypi.org/project/sglang)
![PyPI - Downloads](https://img.shields.io/pypi/dm/sglang)
[![license](https://img.shields.io/github/license/sgl-project/sglang.svg)](https://github.com/sgl-project/sglang/tree/main/LICENSE)
[![issue resolution](https://img.shields.io/github/issues-closed-raw/sgl-project/sglang)](https://github.com/sgl-project/sglang/issues)
[![open issues](https://img.shields.io/github/issues-raw/sgl-project/sglang)](https://github.com/sgl-project/sglang/issues)
</div>

SGLang is a fast serving framework for large language models and vision language models.

#### Starting

```bash
# [Optional] Pre-pull the image
harbor pull sglang
```

#### Configuration

SGLang is similar to vLLM in the models it can run, so the configuration is similar.

```bash
# Quickly lookup some of the compatible quants
harbor hf find awq
harbor hf find gptq

# Download with HF CLI
harbor hf download bartowski/Meta-Llama-3.1-70B-Instruct-GGUF

# Set the model to run using HF specifier
harbor sglang model google/gemma-2-2b-it

# To run a gated model, ensure that you've
# also set your Huggingface API Token
harbor hf token <your-token>
```

You can specify additional args via `harbor sglang args`:

```bash
# See original CLI help for available options
harbor run sglang --help

# Set the extra arguments via "harbor args"
harbor sglang args --context-length 2048 --disable-cuda-graph
```

- [Official SGLang Documentation](https://sglang.readthedocs.io/en/latest/index.html)
- [Supported Model architectures](https://sglang.readthedocs.io/en/latest/backend.html#supported-models)

---

# Satellite services

Additional services that can be integrated with various Frontends and Backends to enable more features.

### [SearXNG](https://github.com/searxng/searxng)

> Handle: `searxng`
> URL: [http://localhost:33811/](http://localhost:33811/)

![SearXNG Logo](https://raw.githubusercontent.com/searxng/searxng/master/src/brand/searxng.svg)

A free internet metasearch engine which aggregates results from various search services and databases.

#### Starting

Spin up with `harbor up searxng`.

```bash
# [Optional] Pull the searxng images
# ahead of starting the service
harbor pull searxng

# Start the service
harbor up searxng

# You can also use SearXNG on its own
harbor open searxng
```

When running SearXNG, Open WebUI is automatically configured to use it for the Web RAG functionality.

![Screenshot of Open WebUI Web RAG Functionality](./seaxng-webrag.png)

#### Configuration

Can be configured via the files in the `searxng` folder. [Configuration reference](https://docs.searxng.org/user/configured_engines.html).

---

### [Perplexica](https://github.com/ItzCrazyKns/Perplexica)

> Handle: `perplexica`
> URL: [http://localhost:34041/](http://localhost:34041/)

![video-preview](https://raw.githubusercontent.com/ItzCrazyKns/Perplexica/master/.assets/perplexica-screenshot.png)

Perplexica is an AI-powered search engine. It is an Open source alternative to Perplexity AI

#### Starting

```bash
# [Optional] Pull the perplexica images
# ahead of starting the service
harbor pull perplexica

# Start the service, it makes
# little sense to run it without searxng
harbor up perplexica searxng

# [Optional] Open the service in browser
harbor open perplexica
```

#### Configuration

Harbor will pre-connect Perplexica to `searxng` and `ollama` services, if running together. You can also provide API keys for the LLM APIs supported by the Perplexica.

```bash
# [Optional] Set the API keys for supported backends

# OpenAI, via keys pool
harbor openai keys add <your key>
# OpenAI, via Harbor config as a main key
harbor config set openai.key <your key>

# Groq, via Harbor config
harbor config set groq.key <your key>

# Anthropic, via Harbor config
harbor config set anthropic.key <your key>
```

Apart from that, you may use `perplexica/override.env` in the Harbor workspace for additional local configuration overrides. Unfortunately, some of the settings (Embeddings config) can't be pre-configured so have to be done via the Perplexica UI.

---

### [Dify](https://docs.dify.ai/)

> Handle: `dify`
> URL: [http://localhost:33961/](http://localhost:33961/)

![cover-v5-optimized](https://github.com/langgenius/dify/assets/13230914/f9e19af5-61ba-4119-b926-d10c4c06ebab)

<p align="center">
  <a href="https://cloud.dify.ai">Dify Cloud</a> ·
  <a href="https://docs.dify.ai/getting-started/install-self-hosted">Self-hosting</a> ·
  <a href="https://docs.dify.ai">Documentation</a> ·
  <a href="https://cal.com/guchenhe/60-min-meeting">Enterprise inquiry</a>
</p>

<p align="center">
    <a href="https://dify.ai" target="_blank">
        <img alt="Static Badge" src="https://img.shields.io/badge/Product-F04438"></a>
    <a href="https://dify.ai/pricing" target="_blank">
        <img alt="Static Badge" src="https://img.shields.io/badge/free-pricing?logo=free&color=%20%23155EEF&label=pricing&labelColor=%20%23528bff"></a>
    <a href="https://discord.gg/FngNHpbcY7" target="_blank">
        <img src="https://img.shields.io/discord/1082486657678311454?logo=discord&labelColor=%20%235462eb&logoColor=%20%23f5f5f5&color=%20%235462eb"
            alt="chat on Discord"></a>
    <a href="https://twitter.com/intent/follow?screen_name=dify_ai" target="_blank">
        <img src="https://img.shields.io/twitter/follow/dify_ai?logo=X&color=%20%23f5f5f5"
            alt="follow on Twitter"></a>
    <a href="https://hub.docker.com/u/langgenius" target="_blank">
        <img alt="Docker Pulls" src="https://img.shields.io/docker/pulls/langgenius/dify-web?labelColor=%20%23FDB062&color=%20%23f79009"></a>
    <a href="https://github.com/langgenius/dify/graphs/commit-activity" target="_blank">
        <img alt="Commits last month" src="https://img.shields.io/github/commit-activity/m/langgenius/dify?labelColor=%20%2332b583&color=%20%2312b76a"></a>
    <a href="https://github.com/langgenius/dify/" target="_blank">
        <img alt="Issues closed" src="https://img.shields.io/github/issues-search?query=repo%3Alanggenius%2Fdify%20is%3Aclosed&label=issues%20closed&labelColor=%20%237d89b0&color=%20%235d6b98"></a>
    <a href="https://github.com/langgenius/dify/discussions/" target="_blank">
        <img alt="Discussion posts" src="https://img.shields.io/github/discussions/langgenius/dify?labelColor=%20%239b8afb&color=%20%237a5af8"></a>
</p>

Dify is an open-source LLM app development platform. Dify's intuitive interface combines AI workflow, RAG pipeline, agent capabilities, model management, observability features and more, letting you quickly go from prototype to production.

#### Starting

```bash
# [Optional] Pull the dify images
# ahead of starting the service
harbor pull dify

# Start the service
harbor up dify

harbor open dify
```

When started for the first time - you'll be asked to create an admin account.

Dify enables implementing some quite advanced workflows with high degree of specialization. For example:

![dify-harbor](./dify-harbor.png)

On this screenshot, we have two Dify workflows:
- Web Llama . [download](./dify-sample-webllama.yml)
- Advanced Web RAG . [download](./dify-sample-webrag.yml)

Web Llama classifies User input to detect if a Web Search is needed, or if the input can be answered directly. If a search is needed, it launches the "Advanced Web RAG" workflow.

Advanced Web RAG workflow transforms the User input into a query for SearXNG, then uses code to scrape the links from the search results. The links are then passed to the Web Scraper and a summarization model to generate a response.

Then, Web Llama generates a final response based on the Web RAG.

Neat!

#### Configuration

Unfortunately, there's no direct way to configure Dify via Harbor CLI. So, all the configuration should be done via Dify UI.

However, Dify provides good integration guides for relevant services.


##### Ollama

[Dify + Ollama](https://docs.dify.ai/guides/model-configuration/ollama)

```bash
# Get your ollama URL for dify
# Note the "-i" flag - the URL is internal to Docker
harbor url -i ollama

# See which models are available
harbor ollama list
```

![dify-ollama](./dify-ollama.png)

Ensure to also setup the Embedding model to be better equipped for Dify's RAG pipeline.

##### SearXNG

Dify can use SearXNG in a similar way to what Open WebUI does, however you can be much more specific with what LLM will search for when conifugring the workflow.

[Dify + SearXNG](https://docs.dify.ai/guides/tools)


```bash
# SearXNG should be running to be
# available for Dify
harbor up searxng

# Get the URL for the SearXNG
harbor url -i searxng

# Open the Dify UI
harbor open dify
```

![dify-searxng](./dify-searxng.png)

#### Integration

Once you've configured one or more interesting workflows - they can be integrated back with the rest of the Harbor via an OpenAI-compatible (-ish) API.

Harbor runs an custom `dify-openai` proxy that can translate requests from OpenAI API to Dify API.

In order to use it, for example:
- Configure the Workflow/Agent/Chatbot in Dify
- Create the API key for your workflow, copy it
- Point Dify OpenAI proxy to the workflow

```bash
harbor config set dify.openai.workflow <workflow-key>

# Remember to restart the stack
harbor restart dify webui
```

Done!

Here's a cool example based on the sample workflows from above:

![dify-webui](./dify-webui.png)

- WebUI uses Dify "Web Llama" workflow as a chat backend
- Dify runs the whole workflow as outlined in the "Starting" section of this guide

---

### [Plandex](https://github.com/plandex-ai/plandex)

> Handle: `plandex`
> URL: [http://localhost:33941/](http://localhost:33941/)

<div align="center">
 <a href="https://plandex.ai">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/plandex-logo-dark.png"/>
    <source media="(prefers-color-scheme: light)" srcset="images/plandex-logo-light.png"/>
    <img width="400" src="images/plandex-logo-dark-bg.png"/>
 </a>
 <br />
</div>

<p align="center">
  <a href="#install">
    <b>30-Second Install</b>
  </a>
   ·
  <a href="https://plandex.ai">
    <b>Website</b>
  </a>
   ·
  <a href="https://docs.plandex.ai/">
    <b>Docs</b>
  </a>
   ·
  <a href="#more-examples-">
    <b>Examples</b>
  </a>
   ·
  <a href="https://docs.plandex.ai/hosting/self-hosting">
    <b>Self-Hosting</b>
  </a>
</p>

AI driven development in your terminal. Designed for large, real-world tasks.

#### Starting

Kudos to @whipash for the rolling release images for Plandex.

```bash
# [Optional] pre-pull related images
harbor pull plandex

# [Optional] check that dockerized plandex
# CLI functions as expected
harbor plandex --help # Should print Plandex CLI help
```

Plandex uses a client-server architecture. It means that to use the CLI you still need to have the service running in the background.

```bash
# Run plandex service
harbor up plandex

# Run healthcheck against the Plandex service
harbor plandex health # should print "OK"
```

- [Plandex + Harbor + Ollama](./services/plandex.md) - example setup and configuration
- [Official documentation](https://docs.plandex.ai/intro)

---

### [🚅 LiteLLM](https://docs.litellm.ai/docs/)

> Handle: `litellm`
> URL: [http://localhost:33841/](http://localhost:33841/)

LLM API Proxy/Gateway.

LiteLLM is very useful for setups where the target LLM backend is either:
- Not supported by Harbor directly
- Doesn't have an OpenAI-compatible API that can be plugged into Open WebUI directly (for example, `text-generation-inference`)

`litellm` is also a way to use API-based LLM providers with Harbor.

#### Starting

```bash
# [Optional] Pull the litellm images
# ahead of starting the service
harbor pull litellm

# Start the service
harbor up litellm
```

You'll likely want to start it with at least one of the compatible LLM backends, or pointing to an external API ahead of time, see below.

Harbor's LiteLLM service is configured with a DB and an API key, so that you can access LiteLLM UI. The UI is available on the `/ui` endpoint of the service.

```bash
# Open LiteLLM API docs
harbor open litellm
# Open LiteLLM UI directly
harbor litellm ui
```

You can login with the default credentials: `admin` / `admin`. To adjust either modify the `.env` file or use the `harbor` CLI:
```bash
# Set the new credentials
harbor litellm username paole
harbor litellm password $(tr -dc 'A-Za-z0-9!?%=' < /dev/urandom | head -c 10)
```

#### Configuration

Harbor runs LiteLLM in the [proxy mode](https://docs.litellm.ai/docs/proxy/configs). In order to configure it, you'll need to edit [./litellm/config.yaml](./litellm/config.yaml) file according to the documentation.

For example:

```yaml
model_list:
  # What LiteLLM client will see
  - model_name: sllama
    litellm_params:
      # What LiteLLM will send to downstream API
      model: huggingface/repo/model
      # This can be pointed to one of the compatible Harbor
      # backends or to the external API compatible with the LiteLLM
      api_base: http://tgi:80
  - model_name: llamaster
    litellm_params:
      model: bedrock/meta.llama3-1-405b-instruct-v1:0
      aws_region_name: us-west-2
```

Please see [official LiteLLM documentation](https://docs.litellm.ai/docs/) for plenty of additional examples.

---

### [langfuse](https://github.com/langfuse/langfuse)

![Langfuse screenshot](./langfuse.png)

🪢 Open source LLM engineering platform.

#### Starting

Spin up with:
```bash
# [Optional] Pull the langfuse images
# ahead of starting the service
harbor pull langfuse

# Start the service
harbor up langfuse
```

The value is in connecting Langfuse to the other services with OpenAI-compatible APIs, such as `litellm`. In order to do that - you should setup public/secret keys (unforrunately no way to pre-configure on Harbor's end).

When langfuse is running, open its UI with:
```bash
harbor open langfuse
```
You'll land on the Project's dashboard - open the "Settings" and create new API keys.

Grab the values from the opened modal and pass them back to the Harbor:

```bash
harbor config set langfuse.secret_key '<secret key>'
harbor config set langfuse.public_key '<public key>'
```

---

### [● Open Interpreter](https://github.com/OpenInterpreter/open-interpreter)

> Handle: `opint`
> URL: -

<p align="center">
    <a href="https://discord.gg/Hvz9Axh84z">
        <img alt="Discord" src="https://img.shields.io/discord/1146610656779440188?logo=discord&style=flat&logoColor=white"/></a>
    <a href="https://github.com/OpenInterpreter/open-interpreter/blob/main/docs/README_JA.md"><img src="https://img.shields.io/badge/ドキュメント-日本語-white.svg" alt="JA doc"/></a>
    <a href="https://github.com/OpenInterpreter/open-interpreter/blob/main/docs/README_ZH.md"><img src="https://img.shields.io/badge/文档-中文版-white.svg" alt="ZH doc"/></a>
    <a href="https://github.com/OpenInterpreter/open-interpreter/blob/main/docs/README_ES.md"> <img src="https://img.shields.io/badge/Español-white.svg" alt="ES doc"/></a>
    <a href="https://github.com/OpenInterpreter/open-interpreter/blob/main/docs/README_IN.md"><img src="https://img.shields.io/badge/Hindi-white.svg" alt="IN doc"/></a>
    <a href="https://github.com/OpenInterpreter/open-interpreter/blob/main/LICENSE"><img src="https://img.shields.io/static/v1?label=license&message=AGPL&color=white&style=flat" alt="License"/></a>
</p>

Open Interpreter lets LLMs run code (Python, Javascript, Shell, and more) locally. You can chat with Open Interpreter through a ChatGPT-like interface in your terminal.

#### Starting

> Note that Harbor uses shortened `opint` service handle. For the CLI, you are free to use either official `interpreter` or `opint` alias.

Harbor will allow you running `interpreter` as if it was installed on your local machine. A big disclaimer is that Harbor only allows for the features of `interpreter` that are compatible with Docker runtime. [Official Docker Intergration](https://docs.openinterpreter.com/integrations/docker) outlines those nicely.

We'll refer to the service as `opint` from now on.

```bash
# Pre-build the image for convenience
harbor build opint

# opint is only configured to run
# alongside the LLM backend service (ollama, litellm, mistral.rs),
# check that at least one of them is running, otherwise
# you'll see connection errors
harbor ps

# See official CLI help
harbor opint --help
```

#### Configuration

##### Profiles

See [official profiles doc](https://docs.openinterpreter.com/guides/profiles)

```bash
# See where profiles are located on the host
# Modify the profiles as needed
harbor opint profiles

# Ensure that specific model is unset before
# setting the profile
harbor opint model ""
harbor opint args --profile <name>

# [Alternative] Set via opint.cmd config
# Note, it resets .model and .args
harbor opint cmd --profile <name>
```

##### Ollama

`opin` is pre-configured to run with `ollama` when it is also running.

```bash
# 0. Check your current default services
# ollama should be one of them
# See ollama models you have available
harbor defaults
harbor ollama models

# 1.1 You want to choose as big of a model
# as you can affort for the best experience
harbor opint model codestral

# Execute in the target folder
harbor opint
```

##### vLLM

```bash
# [Optional] If running __multiple__ backends
# at a time, you'll need to point opint to one of them
harbor opint backend vllm

# Set opint to use one of the models from
# /v1/models endpoint of the backend
harbor opint model google/gemma-2-2b-it

# Execute in the target folder
harbor opint
```

##### Other backends

To check if a backend is integrated with `opint` - lookup `compose.x.opint.<backend>.yml` file in the Harbor workspace.

The setup is identical to `vllm`:
- if running multiple backends, ensure that `opint` is pointed to one of them
- ensure that `opint` is configured to use one of the models from the backend's OpenAI API

---

### [cloudflared](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)

> Handle: `cfd`
> URL: -

Cloudflare Tunnel provides you with a secure way to connect your resources to Cloudflare without a publicly routable IP address.

> [!WARN]
> Exposing your computer resources to the internet can be dangerous. Bad things can happen. Be careful.

#### Starting

By default, Harbor will not start any tunnels.

```bash
# Launch your harbor as usual
harbor up

# Expose the the default UI
# to the internet
harbor tunnel

# Expose a specific service
harbor tunnel litellm

# Stop all currently established tunnels
harbor tunnel stop
```

#### Configuration

If you're confident you want a service to be exposed to the internet by default, Harbor can be configured to start a tunnel for it automatically.

```bash
# See current automatic tunnels
harbor tunnels

# Add a new tunnel as a default
harbor tunnels add webui

# When starting next time, Harbor
# will also spin up a tunnel for the webui
harbor up

# Remove a tunnel from the default list
harbor tunnels rm webui

# Clean tunnels list
harbor tunnels rm
```

---

### [cmdh](https://github.com/pgibler/cmdh)

> Handle: `cmdh`
> URL: -

#### Starting

`cmdh` is a CLI-only service that tries to generate a bash command from your input. Be advised that it works best with larger models. Expect acceptable results from `codestral` and above.

> [!INFO]
> Harbor runs patched version of `cmdh` that uses Ollama json format and has a slightly tweaked system prompt.

Harbor mounts `$PWD` to the service, so it can work with it directly. The `$PWD` will match those of a host, but be aware that only the child directories are actually available.

```bash
# Go where you'd run the command
# "z" is from pazi-jump
z cache
cd ~/.cache/huggingface

harbor cmdh 'find all the ggufs here'

user@os:~/.cache/huggingface$ ▼ harbor cmdh 'find all the ggufs here'
✔ Retrieving command... find all the ggufs here
desired command: find / -type f -name "*.gguf"
assistant message: The 'find' command is a powerful utility that searches for files and directories in a specified path. In this case, it will search the entire file system from root (/) for any files with the extension '.gguf'. The options used ensure that only regular files are considered, not directories or other types of files.
? Choose an option: Run desired command
Running: find / -type f -name "*.gguf"
/home/everlier/.cache/huggingface/gguf/llama3-simpo-expo-q8_0.gguf
/home/everlier/.cache/huggingface/gguf/llama3-simpo-expo-q2_k.gguf
/home/everlier/.cache/huggingface/gguf/llama3-simpo-expo-q4_k.gguf
/home/everlier/.cache/huggingface/gguf/phi-3-mini-128k-instruct.Q4_K_M.gguf
/home/everlier/.cache/huggingface/Tess-v2.5-Phi-3-medium-128k-14B-Q6_K.gguf
```

#### Configuration

##### Ollama

You should select a model for the `cmdh` to use.

```bash
# Set cmdh to use ollama (if not already set)
harbor cmdh host ollama

# See what's currently available
harbor ollama list

# See currently configured model
harbor cmdh model

# Set the model to run
harbor cmdh model codestral
```

##### OpenAI

`cmdh` should also work with OpenAI-compatible APIs.

```bash
# Note the casing - required by library
harbor cmdh host OpenAI

# Point cmdh to OpenAI API
harbor cmdh key <key>
harbor cmdh url <url>

# Set the model to run
harbor cmdh model gpt-3.5-turbo
```

---

### [fabric](https://github.com/danielmiessler/fabric)

> Handle: `fabric`
> URL: -

<div align="center">

<img src="https://github.com/danielmiessler/fabric/blob/main/images/fabric-logo-gif.gif" alt="fabriclogo" width="400" height="400"/>
</div>

![Static Badge](https://img.shields.io/badge/mission-human_flourishing_via_AI_augmentation-purple)
<br />
![GitHub top language](https://img.shields.io/github/languages/top/danielmiessler/fabric)
![GitHub last commit](https://img.shields.io/github/last-commit/danielmiessler/fabric)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

<p class="align center">
<code>fabric</code> is an open-source framework for augmenting humans using AI.
</p>

#### Starting

`fabric` is a CLI, so it doesn't need to be started on its own. It can be used in the same way as `cmdh` or `opint` on an ad-hoc basis.

```bash
# [Optional] prebuild the fabric images
harbor build fabric

# First run - you'll have to run through setup
# otherwise the CLI will continue ignoring the commands
harbor fabric --setup

# Check if service patterns are loading
# as expected - indicating everything is working
harbor fabric --list
```

#### Configuration

###### Ollama

Harbor automatically connects `fabric` to a running `ollama` instance. Additionally, you can configure a specific model to run.

```bash
# Should display same list as "harbor ollama ls"
harbor fabric --listmodels

# Set the model to run
harbor fabric model llama3.1:70b
```

###### Other backends

Ufortunately not supported, `fabric` doesn't allow configuring of the base URLs, so it can't talk to a custom OpenAI endpoint.

#### Usage

> [!INFO]
> Note, during testing, `fabric` didn't seem to work with large contexts with ollama, so be cautious about the input size.

`fabric` is essentially a CLI for a library of very useful and diverse prompts to accomplish all kinds of tasks. Harbor supports the default pipe pattern when working with a CLI. Here are a few examples:

```bash
# Create a quiz about Harbor CLI - Neat!
cat $(h home)/harbor.sh | head -n 150 | h fabric --pattern create_quiz --stream
# > Subject: Bash Scripting and Container Management (Harbor CLI)
#   * Learning objective: Understand and utilize basic container management functions in a bash script
#    - Question 1: Which command is used to view the logs of running containers?
#      Answer 1: The `logs` or `l` command is used to view the logs of running containers.
#
#    - Question 2: What does the `exec` function in the Harbor CLI do?
#      Answer 2: The `exec` function in the Harbor CLI allows
#      you to execute a specific command inside a running service container.
#
#    - Question 3: How can you run a one-off command in a service container using the Harbor CLI?
#      Answer 3: You can use the `run` command followed by the name of
#      the service and then the command you want to execute, like so: `./harbor.sh run <service> <command>`.

# Why not generate some tags for the Harbor CLI
cat $(h home)/harbor.sh | head -n 50 | h fabric -sp create_tags
#   harbor_cli bash_script ollama nvidia gpu docker
#   llamacpp tgi lite_llm openai vllm aphrodite tabbyapi
#   mistralrs cloudflare parllama plandex open_interpreter fabric hugging_face

# Or a character card for DnD
cat $(h home)/harbor.sh | head -n 100 | h fabric -sp create_npc
#  Harbor CLI Character:
#
# Background: A former sailor and now a coder in the bustling
# city of Port Adrift, Alister was once known for his #adventurous
# spirit. He's since settled down and transformed his hobbies
# into professional opportunities, but he still has a knack for getting into trouble.
#
# Stats:
# - Strength: 14
# - Dexterity: 16 (due to his sailing experience)
# - Constitution: 12
# - Intelligence: 18
# - Wisdom: 10
# - Charisma: 15
```

---

### [txtai RAG](https://github.com/neuml/rag)

> Handle: `txtairag`
> URL: [http://localhost:33991/](http://localhost:33991/)

<p align="center">
    <img src="https://raw.githubusercontent.com/neuml/rag/master/images/overview.png"/>
</p>

<p align="center">
    <a href="https://github.com/neuml/rag/releases">
        <img src="https://img.shields.io/github/release/neuml/rag.svg?style=flat&color=success" alt="Version"/>
    </a>
    <a href="https://github.com/neuml/rag">
        <img src="https://img.shields.io/github/last-commit/neuml/rag.svg?style=flat&color=blue" alt="GitHub last commit"/>
    </a>
    <a href="https://github.com/neuml/rag/issues">
        <img src="https://img.shields.io/github/issues/neuml/rag.svg?style=flat&color=success" alt="GitHub issues"/>
    </a>
</p>

🚀 Retrieval Augmented Generation (RAG) with txtai. Combine search and LLMs to find insights with your own data.


#### Starting

```bash
# [Optional] pre-pull the images
harbor pull txtairag

# Start txtai RAG
harbor up txtairag

# Open the RAG Streamlit Web UI
harbor open txtairag
```

- [Rag App features](https://github.com/neuml/rag?tab=readme-ov-file#graph-rag)

#### Configuration

> [!INFO]
> Type `:settings` as a message in the chat to see the current settings.

```bash
# See where `txtai` cache is located by default
harbor txtai cache

# txtairag will use two folders in this space:
# - `data` for the input data to be indexed
# - `embeddings` for persisting embeddings (index) content
```

By default, `txtairag` is configured to:
- run with the `ollama` backend, it can, however, run the inference via `transformers` package directly if needed
- persist embeddings in the `txtai` cache
- use the `neuml/txtai-wikipedia-slim` as base embeddings to work with

```bash
# "harbor txtai rag" is a namespace for the
# txtai RAG service. See available commands and options:
harbor txtai --help
harbor txtai rag --help

# Setting another model
harbor txtairag model llama3.1:8b-instruct-q8_0
# [Tip] See available models
harbor ollama ls

# Switching to different embeddings
# Arxiv - science papers ~6Gb
harbor txtai rag embeddings neuml/txtai-arxiv
# Wikipedia - general knowledge ~8Gb
harbor txtai rag embeddings neuml/txtai-wikipedia

# Switch to completely local embeddings
harbor txtai rag embeddings ""
# Remove embeddings folder in the txtai cache
rm -rf $(harbor txtai cache)/embeddings

# [Optional] Add something to the /data to seed
# the initial version of the new index
echo "Hello, world!" > $(harbor txtai cache)/data/hello.txt
```

#### Integration

Here's an example using `fabric` and `txtairag`:

```bash
# [Optional] set fabric to use same model as
# the currently used by txtai
harbor fabric model $(harbor txtai rag model)

# [Tip] Ensure data folder is present
mkdir -p "$(eval echo $(harbor txtai cache))/data"

# 1. Split harbor.sh CLI into chunks of 150 lines
# 2. Pass each chunk to fabric to extract insights
# 3. txtairag will index the file on the next start
tmpdir=$(mktemp -d) && \
split -l 25 $(harbor home)/README.md "$tmpdir/chunk_" && \
for chunk in "$tmpdir"/chunk_*; do
  cat "$chunk" | harbor fabric --pattern extract_insights >> "$(eval echo $(harbor txtai cache))/data/harbor_quiz.txt"
done && \
rm -r "$tmpdir"

# [Optional] Check the file
cat "$(eval echo $(harbor txtai cache))/data/harbor_quiz.txt" | head -n 10
# * Harbor automates the setup of SearXNG, enabling Web RAG in Open WebUI, upon its execution.
# * Users can easily switch between alternative LLM inference backends using the "harbor up" command.
# * Multiple frontends such as LibreChat and BionicGPT can be run concurrently with Harbor's CLI.
# * Custom models can be loaded for supported backends like LlamaCPP, facilitating personalization of services.

# Restart the txtairag service
harbor restart txtairag
```

Use advanced RAG over your data!

![txtairag](./txtairag.png)

---

### [TextGrad](https://github.com/zou-group/textgrad)

![Logo](https://raw.githubusercontent.com/zou-group/textgrad/main/assets/logo_full.png)

<!--- BADGES: START --->
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/zou-group/TextGrad/blob/main/examples/notebooks/Prompt-Optimization.ipynb)
[![GitHub license](https://img.shields.io/badge/License-MIT-blue.svg)][#license-gh-package]
[![Arxiv](https://img.shields.io/badge/arXiv-2406.07496-B31B1B.svg)][#arxiv-paper-package]
[![Documentation Status](https://readthedocs.org/projects/textgrad/badge/?version=latest)][#docs-package]
[![PyPI - Python Version](https://img.shields.io/pypi/pyversions/textgrad)][#pypi-package]
[![PyPI](https://img.shields.io/pypi/v/textgrad)][#pypi-package]
[![Conda - Platform](https://img.shields.io/conda/pn/conda-forge/textgrad?logo=anaconda&style=flat)][#conda-forge-package]
[![Conda (channel only)](https://img.shields.io/conda/vn/conda-forge/textgrad?logo=anaconda&style=flat&color=orange)][#conda-forge-package]

[#license-gh-package]: https://lbesson.mit-license.org/
[#arxiv-paper-package]: https://arxiv.org/abs/2406.07496
[#docs-package]: https://textgrad.readthedocs.io/en/latest/?badge=latest
[#pypi-package]: https://pypi.org/project/textgrad/
[#conda-forge-package]: https://anaconda.org/conda-forge/textgrad
<!--- BADGES: END --->

An autograd engine -- for textual gradients!

TextGrad is a powerful framework building automatic ``differentiation'' via text. TextGrad implements backpropagation through text feedback provided by LLMs, strongly building on the gradient metaphor.

#### Starting

```bash
# [Optional] pre-build if needed
harobr build textgrad

# Start the service
harbor up textgrad

# Open JupyterLab server
harbor open textgrad
```

#### Configuration

Change Jupyterlab server port on yout host
```bash
harbor config set textgrad.host.port 8888
```

---

### [aider](https://github.com/paul-gauthier/aider)

> Handle: `aider`
> URL: [http://localhost:34011/](http://localhost:34011/)

Aider lets you pair program with LLMs,
to edit code in your local git repository.
Start a new project or work with an existing git repo.
Aider works best with GPT-4o & Claude 3.5 Sonnet and can
[connect to almost any LLM](https://aider.chat/docs/llms.html).

<p align="center">
  <img
    src="https://aider.chat/assets/screencast.svg"
    alt="aider screencast"
  >
</p>

#### Starting

Harbor runs `aider` in a CLI mode.

```bash
# [Optional] pre-pull if needed
harbor pull aider

# See available options
harbor aider --help
```

When running `aider`, Harbor will mount current working directory as a container workspace. This means that running `aider` from a subfolder in a git repo will mask away the fact it's a git repo within the container.

```bash
# Run aider in the current directory
harbor aider

# Aider supports browser/GUI mode
# "Network URL" will be open-able in your browser
harbor aider --gui
```

#### Configuration

`aider` is pre-configured to automatically work with the LLM backends supported by Harbor. You only need to point it to the correct model.

```bash
# Lists active services
harbor ls -a # nothing

# Will try using OpenAI API
harbor aider

# Run one of supported backends
harbor up vllm webui
harbor ls -a # webui vllm

# Set a new model for aider as the model that
# vllm is currently using
harbor aider model $(harbor vllm model)
# Or set a specific model
harbor aider model "microsoft/Phi-3.5-mini-instruct"

# Will use vLLM model
harbor aider

# Let's run with Ollama
harbor down
# "ollama" specifier is not needed if ollama
# is one of the default services
harbor up ollama
# Will use Ollama config now, ensure to point
# it to the correct model!
harbor aider
```

You can configure aider in Harbor via:
- specifying [supported CLI args](https://aider.chat/docs/config/options.html)
- `aider/override.env` file, [official .env reference](https://aider.chat/docs/config/dotenv.html)
- `aider/confgis/aider.config.yml` file, [official config reference](https://aider.chat/docs/config/aider_conf.html)
  - Note, that Harbor will override certain portions of this config to connect Aider to the LLM backends

---

### [aichat](https://github.com/sigoden/aichat)

> Handle: `aichat`
> URL: http://localhost:34051 (only in `--serve` mode)

[![CI](https://github.com/sigoden/aichat/actions/workflows/ci.yaml/badge.svg)](https://github.com/sigoden/aichat/actions/workflows/ci.yaml)
[![Crates](https://img.shields.io/crates/v/aichat.svg)](https://crates.io/crates/aichat)
[![Discord](https://img.shields.io/discord/1226737085453701222?label=Discord)](https://discord.gg/mr3ZZUB9hG)

AIChat is an all-in-one AI CLI tool featuring Chat-REPL, Shell Assistant, RAG, AI Tools & Agents, and More.

#### Starting

```bash
# [Optional] pre-build the image
harbor build aichat
```

`aichat` is a CLI service, so it's not expected to be running permanently with `harbor up`. Instead, you'll be running one-off commands with it.

```bash
# Run aichat commands
harbor aichat --help

# Launch the REPL
harbor aichat
```

#### Configuration

By default `aichat` will connect to `ollama` as an LLM backend. `aichat` uses OpenAI-compatible endpoints for configuration, please be aware about [context truncation](./Compatibility.md#ollama---truncated-input).

```bash
# Get/set the model for aichat
harbor aichat model codestral
```

When using different backends, you will want to adjust the `aichat model` accordingly.

```bash
# Start with vllm
harbor up vllm

# Set the model for aichat
# to the same as vllm
harbor aichat model $(harbor vllm model)

# Use aichat
harbor aichat
```

> [!WARN]
> Harbor pre-confiugures `aichat` to run with compatible LLM backends, however it wasn't tested with all of them. Please, report any issues you encounter.

Harbor uses custom-built image of `aichat` until official images are available, so to update to the latest version you'll need to rebuild:

```bash
# Note "--no-cache" flag to ensure the latest version
harbor build --no-cache aichat
```

`aichat` relies on some local files for configuration. Access with this shortcut:

```bash
# See where the current aichat workspace is located
harbor config get aichat.config.path
# Use custom config folder
harbor config set aichat.config.path /opt/aichat/config

# Open current workspace in the File Manager
harbor aichat workspace
```

- [Official aichat wiki](https://github.com/sigoden/aichat/wiki)

---

### [autogpt](https://github.com/Significant-Gravitas/AutoGPT)

> Handle: `autogpt`
> URL: http://localhost:34061

[![Discord Follow](https://dcbadge.vercel.app/api/server/autogpt?style=flat)](https://discord.gg/autogpt) &ensp;
[![Twitter Follow](https://img.shields.io/twitter/follow/Auto_GPT?style=social)](https://twitter.com/Auto_GPT) &ensp;
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> [!INFO]
> Unfortunately, official Docker images are not configurable to run with
> local models, so this service support is half-baked.

**AutoGPT** is a powerful tool that lets you create and run intelligent agents. These agents can perform various tasks automatically, making your life easier.

#### Starting

```bash
# [Optional] pre-pull the image
harbor pull autogpt

# Start the service
harbor up autogpt
```

#### Configuration

You can adjust `override.env` in the AutoGPT workspace to configure the service.

```bash
# See the full path to the override.env file
echo $(harbor home)/autogpt/override.env

# Edit the file with your favorite editor
vscode $(harbor home)/autogpt/override.env
```

---

### [omnichain](https://github.com/zenoverflow/omnichain/tree/main)

> Handle: `omnichain`
> URL: [http://localhost:34081](http://localhost:34081)

Efficient visual programming for AI language models

![omnichain UI screenshot](./omnichain.png)
- [Getting started](https://omnichain.zenoverflow.com)
- [Setup](https://omnichain.zenoverflow.com/docs/setup)
- [LLM Support](https://omnichain.zenoverflow.com/docs/llm-backends)
- [API](https://omnichain.zenoverflow.com/docs/chains-api)
- [Examples](https://omnichain.zenoverflow.com/examples/basic-chatbot)

#### Starting

```bash
# [Optional] pre-build the image
harbor build omnichain

# Start the service
harbor up omnichain

# [Optional] Open the UI
harbor open omnichain
```

#### Configuration

By default, Omnichain is not pre-configured with any external connections, as everything is specific for any given chain. It means that you'd connect specific chains to the LLM backends in Harbor upon creating them.

Harbor runs a custom version of the `omnichain` that was made compatible with `webui`. You'll see your chains as models in your Workplace there.

When running, Harbor will mount a workspace folder to the container. You can access it with:

```bash
# Open omnichain workspace in the file manager
harbor omnichain workspace

# See where the workspace is located,
# the folder is relative to $(harbor home)
harbor config get omnichain.workspace
```

In the workspace, following folders are used:
- `custom_nodes` - will provide files for the [Custom Nodes](https://omnichain.zenoverflow.com/docs/custom-nodes) functionality
- `data` - `omnichain` persistence: chains, avatars, etc.
- `files` - fill be available as `/app/omnichain/files` in your chains, that can be used with File nodes

Please refer to official documentation for more information:
- [Official Omnichain documentation](https://omnichain.zenoverflow.com/docs/setup)
- [Omnichain examples](https://omnichain.zenoverflow.com/examples/basic-chatbot)

#### Example

To make the testing easier, you can use a sample chain that was pre-configured to work with `ollama` in Harbor.

- [HarborChat.json](https://github.com/av/harbor/blob/main/omnichain/examples/HarborChat.json) - chat with Harbor CLI

![Import HarborChat](./omnichain-import.png)

---

### `bench`

> Handle: `bench`
> URL: -

![Screenshot of Apache Superset with the data from the bench](./bench-superset.png)

`bench` is a built-in benchmark service for measuring the quality of LLMs. It has a few specific design goals in mind:
- Work with OpenAI-compatible APIs (not running LLMs on its own)
- Benchmark tasks and success criteria are defined by you
- Focused on chat/instruction tasks

`bench` uses another LLM as a judge to evaluate the quality of the responses.

Detailed documentation is available the dedicated [Harbor Bench](./Harbor-Bench.md) wiki page

#### Starting

```bash
# [Optional] pre-build the image
harbor build bench

# Run the benchmark
# --name is required to give this run a meaningful name
harbor bench --name starting
```

#### Configuration

To run `bench` - you'll want to configure the tasks and LLMs to run them.

See all configuration options:
```bash
harbor config list | grep BENCH
```

---

### [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness)

> Handle: `lmeval`
> URL: -

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.10256836.svg)](https://doi.org/10.5281/zenodo.10256836)

This project provides a unified framework to test generative language models on a large number of different evaluation tasks.

#### Starting

```bash
# [Optional] pre-build the image
harbor build lmeval
```

> [!INFO]
> You can use either `lmeval` or `lm_eval` alias for invoking the service. These docs will use `lmeval`.

```bash
# [Optional] see the help
harbor lmeval --help

# [Optional] see available tasks
harbor lmeval --tasks list
```

After the configuration is complete (see below), run evals with:

```bash
harbor lmeval --tasks gsm8k --limit 10
```

#### Configuration

Harbor's `lmeval` service is mainly intended to be run against OpenAI-compatible APIs, rather than running models on its own, although the latter is also possible.

In other words, the workflows are optimised for running `lm_eval` with the `--model local-completions`, which is also the default.

```bash
# local-completions is the default
# See other supported "types":
# https://github.com/EleutherAI/lm-evaluation-harness/blob/main/README.md#model-apis-and-inference-servers
harbor lmeval type

# Get/set the model and the API url
harbor lmeval model
harbor lmeval model meta-llama/Meta-Llama-3-8B-Instruct
harbor lmeval api
harbor lmeval api $(harbor url -i vllm)
```

> [!TIP]
> `harbor url` works when a given service is running, `-i` is for retrieving the URL to be used within the service containers.

Above commands are aliases for the `harbor lmeval args get/set model/base_url` respectively. You can manage the rest of the `--model_args` in a dictionary format as follows:

```bash
# See the help on working with dict args
harbor lmeval args -h

# See current args
harbor lmeval args ls
harbor lmeval args

# Get arg value
harbor lmeval args get model

# Set arg value
harbor lmeval args set model $(harbor vllm model)
```

Here is a list of sample args from the official docs:

```bash
# "model" is the model ID that is sent to the API
harbor lmeval args set model llama3.1:8b

# "base_url" is the URL of the API, from _within_
# the container, use "harbor url -i" to get it
harbor lmeval args set base_url $(harbor url -i ollama)

# "num_concurrent" is the number of concurrent
# requests to make to the completion API
harbor lmeval args set num_concurrent 4

# "tokenized_requests" is a boolean flag that
harbor lmeval args set tokenized_requests False

# "tokenizer" is the name of the tokenizer to use
harbor lmeval args set tokenizer gpt2
```

Harbor connects cache and results folders from your host to the `lmeval`:

```bash
# Open cache folder in the file manager
harbor lmeval cache
# Open results folder in the file manager
harbor lmeval results
```

- [Official CLI Interface docs](https://github.com/EleutherAI/lm-evaluation-harness/blob/main/docs/interface.md)
- [Guide on API model args](https://github.com/EleutherAI/lm-evaluation-harness/blob/main/docs/API_guide.md#templateapi-arguments)

##### Ollama example

> [!NOTE]
> When running with `ollama`, `llamacpp` and other services that do not use HuggingFace repo specifier (user/model), you'll need to manually point `lmeval` to use the correct tokenizer. Most typically, you can use an official repo of the base model as a tokenizer specifier.

```bash
# Start ollama
harbor up
# Pick the model to test
harbor ollama ls
# Configure lmeval
harbor lmeval model llama3.1:8b
harbor lmeval api $(harbor url -i ollama)/v1/completions
harbor lmeval args tokenizer set meta-llama/Meta-Llama-3-8B-Instruct

# Run the eval
harbor lmeval --tasks gsm8k --limit 10
```

##### llama.cpp example

```bash
# Start with llamacpp
harbor up llamacpp
# Pick the model to test
curl -s $(harbor url llamacpp)/v1/models | jq -r '.data[].id'

# Configure lmeval
harbor lmeval model <model id>
harbor lmeval api $(harbor url -i llamacpp)/v1/completions
harbor lmeval args tokenizer set <hf repo id>

# Run the eval
harbor lmeval --tasks gsm8k --limit 10
```