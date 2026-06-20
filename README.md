# Server Deployments

Sanitized, reproducible deployment templates derived from the services running on the owner's Ubuntu server. This repository contains deployment configuration only. It does not claim ownership of upstream source code and never includes runtime databases, model weights, credentials, logs, or private server state.

## Included projects

| Directory | Running project | Upstream/source |
|---|---|---|
| `learning/` | Phonics English Teacher | https://github.com/fryeggs/learning-phonics-teacher |
| `litellm/` | LiteLLM proxy | https://github.com/BerriAI/litellm |
| `llamacpp/` | llama.cpp CUDA server | https://github.com/ggml-org/llama.cpp |
| `ollama/` | Ollama | https://github.com/ollama/ollama |
| `qdrant/` | Qdrant | https://github.com/qdrant/qdrant |
| `sub2api/` | Sub2API with PostgreSQL and Redis | https://github.com/fryeggs/sub2api |

## Safety boundary

- Copy `.env.example` to `.env` and replace every `replace-me` value before use.
- Keep `.env`, databases, GGUF models, backups, logs, and TLS/private keys outside Git.
- `DATA_ROOT` is the persistent host-data root. The templates never require the original server's personal paths.
- Tailscale Serve, DNS, firewall, routing, Docker daemon, and system services are deliberately not changed by these Compose files.
- The templates mirror the running topology, including host networking where the audited server requires it. Review ports before using them on another host.

## Validation

Validate without starting containers:

```bash
cp .env.example .env
docker compose --env-file .env -f learning/docker-compose.yml config
docker compose --env-file .env -f litellm/docker-compose.yml config
docker compose --env-file .env -f llamacpp/docker-compose.yml config
docker compose --env-file .env -f ollama/docker-compose.yml config
docker compose --env-file .env -f qdrant/docker-compose.yml config
docker compose --env-file .env -f sub2api/docker-compose.yml -f sub2api/docker-compose.override.yml config
```

Do not run every stack at once without checking host port and GPU capacity. Each directory is an independent deployment template.
