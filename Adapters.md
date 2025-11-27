**Foreword**

***

The most important question I faced during development was how to keep the pipeline consistently stable.
Formats from different providers should not disrupt the pipeline in the backend.
Integrating the core bridge directly into the forward layer means instability, as the core system itself always needs to be adjusted.

```
LobeChat 
   │
   ▼  x <<<<<<<< Dignity means you have to adjust the entire bridge for every chat output.
Core-Bridge     
   │
   ├── Meta-Decision
   ├── Classifier  
   ├── Memory (MCP)
   ├── Validator
   │
   ▼
Ollama
   │
   ▼
Reply back
```

The solution is to use modules like plugins. No matter what goes wrong in the module, the core pipeline remains stable.
The adapter translates every UI to be ollama-compatible.



```
LobeChat OpenwebUI Other UI 
   │        |        |
   |        |        |
            ▼
  _____________________

        Adapter           
           │
           ▼  
       Core-Bridge     
           │ 
           ├── Meta-Decision
           ├── Classifier  
           ├── Memory (MCP)
           ├── Validator
           │
           ▼
         Ollama
           │
           ▼
      Reply back
```
***

***


This keeps the core system stable and allows modules to be added like plugins.
They are stored in their own folders within the `Assistant-proxy/adapters` directory.


## Create new adapter

### 1. Create adapter class

```python
# adapters/meinechatui/adapter.py

from adapters.base import BaseAdapter
from core.models import CoreChatRequest, CoreChatResponse, Message, MessageRole

class MeineChatUIAdapter(BaseAdapter):
    
    @property
    def name(self) -> str:
        return "meinechatui"
    
    def transform_request(self, raw_request: dict) -> CoreChatRequest:
        # Raw-Request der Chat-UI → CoreChatRequest
        messages = [
            Message(role=MessageRole.USER, content=raw_request["text"])
        ]
        return CoreChatRequest(
            model=raw_request.get("model", "default"),
            messages=messages,
            source_adapter=self.name,
        )
    
    def transform_response(self, response: CoreChatResponse) -> dict:
        # CoreChatResponse → Format der Chat-UI
        return {
            "reply": response.content,
            "model": response.model,
        }
```

### 2. Creating a FastAPI server

```python
# adapters/meinechatui/main.py

from fastapi import FastAPI, Request
from adapters.meinechatui.adapter import MeineChatUIAdapter
from core.bridge import get_bridge

app = FastAPI()
adapter = MeineChatUIAdapter()
bridge = get_bridge()

@app.post("/chat")
async def chat(request: Request):
    raw_data = await request.json()
    core_request = adapter.transform_request(raw_data)
    core_response = await bridge.process(core_request)
    return adapter.transform_response(core_response)
```

### 3. Zu docker-compose.yml hinzufügen

```yaml
meinechatui-adapter:
  build:
    context: .
    dockerfile: adapters/mychatui/Dockerfile
  ports:
    - "8300:8300"
  environment:
    - OLLAMA_BASE=http://ollama:11434
    - MCP_BASE=http://mcp-sql-memory:8081/mcp
```

## use

### Using Docker Compose

```bash
# Back up the old docker-compose.yml file
mv docker-compose.yml docker-compose.old.yml
mv docker-compose.new.yml docker-compose.yml

# start Services 
docker-compose up -d --build
```

### Register in LobeChat

```
Ollama-URL: http://<server-ip>:8100
```

LobeChat thinks it's talking to Ollama – in reality, everything goes through the Bridge.
## Datenfluss

1. **LobeChat** sends an Ollama-compatible request to `http://server:8100/api/chat`
2. **LobeChat adapter** transforms into `CoreChatRequest`
3. **Core-Bridge** Executes pipeline:
   - Meta-Decision Layer
   - Classifier
   - Memory Retrieval (MCP)
   - Ollama Call
   - Validator
   - Memory Save
4. **Core-Bridge** returns `CoreChatResponse`
5. **LobeChat-Adapter** transformed into Ollama format
6. **LobeChat** indicates answer

## Interne Modelle

```python
@dataclass
class CoreChatRequest:
    model: str
    messages: List[Message]
    conversation_id: str = "global"
    temperature: Optional[float] = None
    source_adapter: str = "unknown"

@dataclass
class CoreChatResponse:
    model: str
    content: str
    done: bool = True
    classifier_result: Optional[dict] = None
    memory_used: bool = False
```

