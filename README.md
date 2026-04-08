```bash
docker compose up ollama -d
docker compose exec ollama ollama pull bge-m3
docker compose exec ollama ollama pull qwen3:14b
docker compose up
```

```bash
claude mcp add --scope user --transport http mem0 http://127.0.0.1:8081/mcp
```

```bash
uv tool install git+https://github.com/elvismdev/mem0-mcp-selfhosted.git
uvx --from git+https://github.com/elvismdev/mem0-mcp-selfhosted.git mem0-install-hooks
uvx --from git+https://github.com/elvismdev/mem0-mcp-selfhosted.git mem0-install-hooks --global
```

```bash
brew install postgresql
```
