# pydantic-ai-fs

This project is included in [pydantic-ai-toolbox](https://github.com/wachawo/pydantic-ai-toolbox/blob/main/docs/FILESYSTEM.md).

## Install

```bash
pip install pydantic-ai-toolbox
```

## Usage

```python
from pydantic_ai import Agent
from pydantic_ai_toolbox import FilesystemToolset

fs = FilesystemToolset(
    root="./workspace",
    read_only=False,
    max_bytes=1_000_000,
    max_glob_results=500,
)

agent = Agent("openai:gpt-4o", toolsets=[fs])
agent.run_sync('Create a file named "notes.txt" with the text "hello".')
agent.run_sync("List every file in the sandbox root.")
```

Full reference and a runnable example: [FILESYSTEM.md](https://github.com/wachawo/pydantic-ai-toolbox/blob/main/docs/FILESYSTEM.md).
