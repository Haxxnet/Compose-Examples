# References

- https://github.com/JinghaoZhao/podlocal
- https://podlocal.madvincent.app/

# Notes

PodLocal is an open-source (MIT), local-first AI podcast client, speaker-diarized transcriber (`faster-whisper` + zero-`HF_TOKEN` `sherpa-onnx` on Linux/Docker), and knowledge studio with cross-episode BM25 RAG and 11 PKM exports (Obsidian, Notion, Readwise, Logseq, Anki, SRT/VTT, HTML, JSON).

Start the Web Reader on port `8765`:

```bash
docker compose up -d
```

Or run with the bundled offline Ollama sidecar:

```bash
docker compose --profile ollama up -d
docker compose exec ollama ollama pull qwen3:8b
```
