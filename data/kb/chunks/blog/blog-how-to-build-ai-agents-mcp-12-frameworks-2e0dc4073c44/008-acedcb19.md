---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"How
topic: how-to-build-ai-agents-with-mcp-12-framework-comparison-2025-clickhouse
ch_version_introduced: '3.10'
last_updated: '2026-11-30'
chunk_index: 8
total_chunks_in_doc: 22
---

24 ) as agent: 25 query = "Tell me about UK property prices over the last five years" 26 print(f"User: {query}") 27 async for chunk in agent.run_stream(query): 28 print(chunk.text, end="", flush=True) 29 print("nn") 30 31asyncio.run(run_with_mcp()) ``` Copy command

Although the Microsoft Agent Framework is clearly designed for building AI agents on Azure, you can use OpenAI and Anthropic models directly without using Azure . To use Anthropic models with the Microsoft Agent Framework, you can provide the parameter `base_url="https://api.anthropic.com/v1/"` when initializing the client.

The Microsoft Agent Framework defaults to having all tools available, but you can provide an allowlist via the [`allowed_tools`](https://github.com/microsoft/agent-framework/blob/8967269d3eba4bb84544a710e9d675fe216d220c/python/packages/core/agent_framework/_mcp.py#L727) parameter.

📄 [View the full Microsoft Agent Framework example](https://clickhouse.com/docs/use-cases/AI/MCP/ai-agent-libraries/microsoft-agent-framework)
  

🧪 [Try the Microsoft Agent Framework notebook](https://github.com/ClickHouse/examples/blob/main/ai/mcp/microsoft-agent-framework/microsoft-agent-framework.ipynb)

## Google Agent Development Kit \#

[Google Agent Development Kit](https://google.github.io/adk-docs/) (ADK) is a framework for developing and deploying AI agents. While it includes optimizations for Gemini and the Google ecosystem, it’s designed to be model\-agnostic and deployment\-agnostic, with compatibility for other frameworks.

According to their docs, it “attempts to make agent development feel more like traditional software development, providing developers with tools to create, deploy, and orchestrate agentic architectures for both simple tasks and complex workflows”.

The Google Agent Development Kit supports both Python and Java \- it’s one of the only major SDKs we’ve come across that offers support for Java. We’ll continue to use Python, and install the SDK via pip:

```
1pip install google-adk
```
Copy command
And now for the code:

```
1from google.adk.agents import LlmAgent
2from google.adk.tools.mcp_tool.mcp_toolset import MCPToolset
3from google.adk.tools.mcp_tool.mcp_session_manager import StdioConnectionParams
4from mcp import StdioServerParameters
5
6
7root_agent = LlmAgent(
8  model='gemini-2.5-flash',
9  name='database_agent',
10  instruction='Help the user query a ClickHouse database.',
11  tools=[
12    MCPToolset(
13      connection_params=StdioConnectionParams(
14        server_params = StdioServerParameters(
15          command='uv',
16          args=[
17              "run",
18              "--with", "mcp-clickhouse",
19              "--python", "3.10",
20              "mcp-clickhouse"
21          ],
22          env=env
23        ),
24        timeout=60,
25      ),
26    )
27  ],
28)
```
Copy command

This one is a bit different, as you only define the agent \- there isn’t an easy way (at least that we could find) to call the agent in code. Instead, there are various commands that you can execute from the terminal to run the agent. For example, we can launch a web UI by running the following:
