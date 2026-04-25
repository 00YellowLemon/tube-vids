# The Future of MCP (Model Context Protocol)
*David Soria Parra, Anthropic*

## Overview of MCP Applications
* **Definition of MCP Application:** An MCP application is defined as an agent shipping its own interface, not just acting as a plugin or SDK, nor rendered purely on the fly by the model on the client-side.
* **Architecture:** It is served over an MCP server.
* **Portability:** You can take the server and deploy it to the cloud, integrate it into ChatGPT, or plug it into IDEs like VS Code or Cursor, and it will function seamlessly across these environments.

## Programmatic Tool Calling & Orchestration
* **Moving Beyond Simple Tools:** Instead of having a model call one tool after another (which is latency-sensitive and inference-heavy), it is often more effective to let the model orchestrate workflows using an execution environment.
* **Execution Environments (REPL Tools):** Provide the model with a REPL tool or execution environment (e.g., V8 isolate, Python monty, or Lua interpreter). The model writes code, executes it, and composes actions together, saving latency and token usage.
* **Structured Output:** MCP features structured output which allows the model to know the expected return value and type information. This makes composing different tools and functions together much smoother.
* **Integration:** Workflows can be composed not just with simple functions, but with executables, CLIs, and other APIs.

## Designing MCP Servers for Agents
* **Avoid Simple REST Conversions:** Simply converting REST APIs 1-to-1 into an MCP server is discouraged and often results in suboptimal tools.
* **Designing for Agents:** Design APIs and tools specifically for agent interaction, or at the very least, design them how a human would want to interact with them programmatically.
* **Server-side Orchestration:** Orchestration can occur on the client side but also effectively on the server side (e.g., Cloudflare MCP server) by providing execution environments directly to the model.

## Utilizing MCP's Rich Semantics
* **Beyond Basic Functions:** Server authors should leverage the full capabilities of MCP over simple alternatives.
* **Key Features to Use:**
  * Shipping full MCP applications.
  * Shipping "skills" over MCP.
  * Utilizing asynchronous tasks and elicitations.

## Future Roadmap for MCP
### 1. Improving the Core Protocol
* **Stateless Transport Protocol:** Current streamable HTTP can be hard to scale for hyperscalers. A proposal from Google introduces a stateless transport protocol, making it easier to treat MCP servers like standard stateless REST servers (deployable to Cloud Run, Kubernetes, etc.). Expected around June.
* **Agent-to-Agent Communication:** Improving the asynchronous task primitive to support robust agent-to-agent communication.
* **SDK Upgrades:** Releasing TypeScript SDK v2 and Python SDK v2 based on lessons learned over the past year. (Mentions "Fast MCP" as currently being superior to the official Python SDK).

### 2. Deep Integration Everywhere
* **Cross-App Access (Enterprise):** Working with identity providers (Google, Okta) to allow single sign-on (SSO) for MCP servers. Log in once locally, and use MCP servers without continuous re-authentication.
* **Server Discovery:** Establishing standard specifications for discovering servers on well-known URLs automatically. Crawlers, browsers, and agents can ping a website to ask, "Is there an MCP server I can use?" Expected around June.

### 3. Extension Mechanisms
* **Client-Specific Support:** Web-based interfaces can render MCP applications (HTML), whereas CLIs might not.
* **Skills over MCP:** A highly anticipated extension where a large MCP server with many tools can ship the "main knowledge" (skills) alongside the tools, teaching the model exactly how to use them. This removes the need to rely heavily on external plugin registries for instructions.

## Conclusion
* **Connectivity is the Theme for 2026:** The goal is pushing agents to full connectivity.
* **Versatility:** The best agents will use every available method: computer use, CLIs, MCPs, and skills, providing a wide variety of capabilities to ship complex product features seamlessly.
* **Community:** The MCP ecosystem is community-driven and open-source, moving under a foundation to encourage continuous feedback and improvement.
