# Agent Development Kit
[docs](https://google.github.io/adk-docs/)
[samples](https://github.com/google/adk-samples)

> ADK was designed to make agent development feel more like software development
- It is a web dev framework like webpack
  - It is not a library that you can built-on, re-package, release and then reuse. 
  - It is somehow to heavy
- It offers cli `adk`
  - You should not use it as dependency in `pyproject.toml`
  - Install it globally by `pip install google-adk`

## cli `adk`
`adk web`: bootstrap a quickstart website

`adk run`: 
- `adk run <folder-name>` to start interactive chat session
- you can inject prompts into the agent to start by piping text to the command
  - `"Hello" | adk run <folder-name>`

`adk api_server`: bootstrap a local FastAPI server 





