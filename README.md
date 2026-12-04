# JSON Schema Agent | A2A + MCP

A compact experiment combining Agent-to-Agent (A2A) routing, Model Context Protocol (MCP) tools and local Ollama inference to infer JSON Schema from JSON documents.

## Architecture

```mermaid
flowchart LR
 C[CLI client] --> O[Orchestrator :8000]
 O -->|JSON filename| A[Schema agent :8002]
 O -->|General text| L[Ollama]
 A --> T[MCP analyze_schema tool]
 T --> L
```

| File | Responsibility |
| --- | --- |
| [main.py](main.py) | Interactive A2A client |
| [orchestrator/orchestrator.py](orchestrator/orchestrator.py) | Routes JSON references to the schema agent |
| [agents/schema_agent.py](agents/schema_agent.py) | Reads referenced files and invokes the registered MCP tool |
| [agents/schema_tool.py](agents/schema_tool.py) | Defines the MCP tool and the local model prompt; can also run on port 8001 |

## Local experiment

The code uses `python_a2a`, FastMCP and Ollama. The configured model is `gemma3:4b`. Use a compatible Python environment and install the listed dependencies:

```bash
python -m pip install -r requirements.txt
ollama pull gemma3:4b
```

With Ollama running, use separate terminals from the repository root:

```bash
python agents/schema_agent.py
python orchestrator/orchestrator.py
python main.py
```

Create a harmless local sample JSON file and enter its filename in the interactive client. The tools return model-generated schema text; they do not independently validate it against the JSON Schema specification.

## Boundaries

Research prototype. The tool currently processes the first item in a multi-document request. The schema agent opens filenames provided by the caller, and the servers bind to all interfaces without authentication. **Do not expose them to untrusted networks or send sensitive documents.** Use a local isolated environment with only test files. Dependency and protocol compatibility have not been rerun in this documentation audit.
