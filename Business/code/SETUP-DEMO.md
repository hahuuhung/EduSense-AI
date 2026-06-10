# Phase 0 Demo Setup — AI Teacher

Quick start to run the teacher character demo on Windows.

## Prerequisites

- Python 3.10–3.12
- [uv](https://docs.astral.sh/uv/) package manager
- Ollama installed with model: `qwen2.5:14b` (or `qwen2.5:7b` for weaker GPU)
- Microphone + HTTPS if accessing from non-localhost device

## Steps

### 1. Install dependencies

```powershell
cd e:\DEV28\Open-LLM-VTuber-main
uv sync
```

### 2. Create user config

```powershell
copy config_templates\conf.default.yaml conf.yaml
```

Edit `conf.yaml`:
- Set `character_config` from `Business/code/ai_teacher.yaml` OR copy file to `characters/ai_teacher.yaml`
- Add to `tool_prompts`: `teacher_pedagogy: 'teacher_pedagogy_prompt'` (after copying prompt to `prompts/utils/`)

### 3. Copy pedagogy prompt

```powershell
copy Business\code\teacher_pedagogy_prompt.txt prompts\utils\teacher_pedagogy_prompt.txt
```

### 4. Pull Ollama model

```powershell
ollama pull qwen2.5:14b
```

### 5. Start server

```powershell
uv run run_server.py --verbose
```

Open: http://localhost:12393

### 6. Demo script (5 minutes)

1. Say: "Chào cô, em học Toán lớp 8, hôm nay em muốn học phương trình bậc nhất."
2. Ask: "Em chưa hiểu bước chuyển vế."
3. Share screen with a wrong solution — verify vision feedback.
4. Ask for a quiz: "Cô kiểm tra em một câu nhé."

## Troubleshooting

| Issue | Fix |
|-------|-----|
| Mic not working on phone | Use HTTPS reverse proxy |
| Slow response | Use smaller model or `faster_first_response: true` |
| Vietnamese ASR poor | Switch to sherpa sense_voice in conf |
| Live2D missing | Check `live2d-models/` and model_dict.json |

## Next steps

See `Business/05-technical-roadmap.md` Phase 1.
