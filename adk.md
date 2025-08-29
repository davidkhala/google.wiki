[wiki: AI agent](https://github.com/davidkhala/AI/wiki/agent)
# Agent Development Kit
[docs](https://google.github.io/adk-docs/)
[samples](https://github.com/google/adk-samples)

> ADK was designed to make agent development feel more like software development
- It is a web dev framework like webpack
  - It is not a library that you can built-on, re-package, release and then reuse. You should not use it as dependency in `pyproject.toml`
  - It is somehow too heavy
- It is powered by microsoft pypi `autogen-core` 
- It offers cli `adk`
  - Install it globally by `pip install google-adk`

## cli `adk`
`adk web [AGENTS_DIR]`: bootstrap a quickstart website

`adk run [AGENTS_DIR]`: 
- `adk run <folder-name>` to start interactive chat session
- you can inject prompts into the agent to start by piping text to the command
  - `"Hello" | adk run <folder-name>`

- `adk api_server [AGENTS_DIR]`: bootstrap a local FastAPI server 


- [AGENTS_DIR]: The directory of agents, where each sub-directory is a single agent, containing at least `__init__.py` and `agent.py` files.
  - It is not mandatory. minimum requirement is `root_agent` python object can be found in `__init__.py`


## Tool
- https://google.github.io/adk-docs/tools/#how-agents-use-tools

3 types of tools
### Function Tools: created by you
- Functions/Methods: as a Python/Java standard synchronous function
- Agent-as-Tools: 
- Long Running Funtion Tools: for asynchronous operations or take significant time to complete.
### Built-in-Tools
- [Google Search](https://google.github.io/adk-docs/tools/built-in-tools/#google-search)
- RAG
- Code Execution




