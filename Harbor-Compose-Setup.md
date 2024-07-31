There are a few key points to how Harbor uses Docker that are instrumental for the integration of all the services together.

## Dynamic multi-file configuration

Docker offers a [multi-file configuration capabilities](https://docs.docker.com/compose/multiple-compose-files/) out of the box. However, it's rarely scaled beyound a few files. The main reason is that it quickly becomes non-trivial to reference multiple files dynamically for various scenarios.

Harbor solves it by using a dynamic file-matcher that revolves around the service handles (`ollama`, `webui`, `tts`, etc.). Those are matched against the docker compose files in the repo to form a set of services and related configurations to run.

It starts with a simple direct match rule, wheer compose file includes the service handle. For example:

```bash
# handle
ollama

# compose file
compose.ollama.yml
```

In addition to that, there're a couple of additional rules:

#### Multi-service file

File name uses `OR` for default segment matching:

```bash
# Will match whenever either litellm
# langfuse or postgres handles are mentioned
compose.litellm.langfuse.postgres.yml

# All of these would match
harbor up litellm
harbor up langfuse
harbor up postgres
```

It allows to create setups where, for example, multiple backends are all using the same DB instance.

#### Cross-service file

When there's an `.x.` in the file name, all mentioned handles are required to be present:

```bash
# Will only match when both litellm and langfuse
# handles are mentioned
compose.x.litellm.langfuse.yml

# Match
harbor up litellm langfuse

# No match
harbor up litellm
harbor up langfuse
```

This allows implementing cases where one services has a direct impact on configuration of another.

#### Environment-specific files

Matched automatically, for example:
```bash
# Will be included to any "harbor up" if
# calls if the nvidia container toolkit
# and drivers are installed
compose.service.nvidia.yml
```

#### Default services

Default services are picked from the config and are always included. They can be set via the `.env` file or the CLI:

```bash
# Via .env
harbor config list | grep SERVICES_DEFAULT
# SERVICES_DEFAULT="webui ollama"

# Via CLI
harbor config get services.default
# webui ollama
```

Apart from these, harbor also always mentions root `compose.yml` file, which is the base for all the services.

## Shared environment

The `.env` file is used for all the services at once. It's done for the end-user convenience at the expense of potential conflicts. When service's env is overly abstract - Harbor will prefer to use prefixed `HARBOR_` variables and add them via `environment` section in the compose file.