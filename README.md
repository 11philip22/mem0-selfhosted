# mem0-selfhosted

## Start services
```bash
docker compose up ollama -d
docker compose exec ollama ollama pull bge-m3
docker compose exec ollama ollama pull qwen3:14b
docker compose up
```

## Add mcp
```bash
claude mcp add --scope user --transport http mem0 http://127.0.0.1:8081/mcp
```

## Install hooks
```bash
# on mac install postgres first
brew install postgresql
uv tool install git+https://github.com/elvismdev/mem0-mcp-selfhosted.git
mem0-install-hooks
mem0-install-hooks --global
```
