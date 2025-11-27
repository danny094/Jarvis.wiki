Overview
***

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│    LobeChat     │     │   Open WebUI    │     │   other  UI     │
│  (thinks it's   │     │  (thinks it's   │     │                 │
│    Ollama)      │     │    Ollama)      │     │                 │
└────────┬────────┘     └────────┬────────┘     └────────┬────────┘
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│ LobeChat-Adapter│     │OpenWebUI-Adapter│     │  New.  Adapter  │
│   Port: 8100    │     │   Port: 8200    │     │   Port: 8xxx    │
└────────┬────────┘     └────────┬────────┘     └────────┬────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │
                                 ▼
                    ┌────────────────────────┐
                    │      Core-Bridge       │
                    │  (Central logic )      │
                    │  - Meta-Decision       │
                    │  - Classifier          │
                    │  - Memory (MCP)        │
                    │  - Validator           │
                    └────────────┬───────────┘
                                 │
                                 ▼
                    ┌────────────────────────┐
                    │        Ollama          │
                    │   (LLM Backend)        │
                    └────────────────────────┘
```


***
## Directory structure

```
assistant-proxy/
├── adapters/                    # Plugin directory
│   ├── __init__.py
│   ├── base.py                  # Abstract Base Adapter
│   │
│   ├── lobechat/                # LobeChat Plugin
│   │   ├── __init__.py
│   │   ├── adapter.py           # Request/Response Transformation
│   │   ├── main.py              # Standalone FastAPI Server
│   │   └── Dockerfile
│   │
│   └── openwebui/               # Open WebUI Plugin (Template)
│       ├── __init__.py
│       ├── adapter.py
│       └── main.py
│
├── core/                        # Central logic
│   ├── __init__.py
│   ├── models.py                # Internal data models
│   └── bridge.py                # Core-Bridge (Central logic)
│
├── classifier/                  # Message-Classification
├── mcp/                         # Memory-Client
├── modules/                     # Meta-Decision, Validator
├── utils/                       # Logger, Prompt-Builder
│
└── docker-compose.yml           # Docker-configuration

```

