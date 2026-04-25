# Notes: Code Mode: Let the Code do the Talking

**Speaker:** Sunil Pai (Cloudflare / Creator of PartyKit)

## Introduction
* The talk introduces the concept of "Code Mode," a new architectural approach for building AI applications where Large Language Models (LLMs) generate and execute code rather than relying entirely on traditional tool calling.
* It aims to solve the scaling issues inherent in current agent architectures by fundamentally changing how models interact with external systems.

## The Problem with Tool Calling at Scale
* **Context Window Overload:** As applications grow and integrate more tools (e.g., Jira, wikis, comprehensive API suites), stuffing hundreds of tools into the LLM's context window breaks the system.
* **Latency and Inefficiency:** The standard approach of exchanging JSON data back-and-forth between the model and the application requires multiple round trips, making it significantly slow and cumbersome.

## The Solution: "Code Mode"
* **Concept:** Instead of using predefined JSON tool calls, the model is instructed to generate executable code (typically JavaScript) that interacts directly with the environment.
* **Key Benefits:**
  * **Type Safety:** Code provides a typed API, enabling type checking and surface-level syntax error detection.
  * **Leverages Training Data:** LLMs are inherently proficient at coding because they have been trained on gigabytes (or terabytes) of code data.
  * **Single-Shot Execution:** Code can execute complex sequences in a single run, eliminating the need for multiple back-and-forth API requests.
  * **Advanced Capabilities:** Unlocks fundamental programming constructs like looping, holding state, sequencing, and parallelization directly within the agent's actions.

## Real-World Application: Cloudflare API Example
* **The Challenge:** Exposing Cloudflare's entire API surface (approximately 2,600 endpoints) as traditional tool calls would consume over 1.2 million tokens per request, which is impossible to manage efficiently.
* **The "Code Mode" Approach:** Instead of exposing every endpoint, they exposed just two tools:
  * `search`: Takes code as input and queries the OpenAPI JSON spec to find the right endpoint.
  * `execute`: Takes the generated code and runs it against the selected APIs.
* **Results:** This approach reduced the required token count by 99.9% (from ~1.2 million to ~1,000 tokens) and allowed complex tasks (like finding and blocking offending IPs during a DDoS attack) to be handled in one seamless execution instead of eight or more round trips.

## Emergent Behavior: Inhabiting the State Machine
* **Example Application:** Kenton Varda (creator of Cloudflare Workers) built a custom whiteboarding canvas (similar to TLDraw or Excalidraw).
* **The Interaction:** He drew an 'X' on the canvas and prompted the model to play tic-tac-toe.
* **The Outcome:** Rather than generating a standalone tic-tac-toe application from scratch, the model inspected the current state of the system (an array of strokes and grid lines), recognized the board, and successfully drew a circle on the canvas to make its move.
* **Takeaway:** Models can transition from merely generating generic programs to actively "inhabiting" and interacting with the specific state machine of an existing application.

## The "Harness" and Sandboxed Execution
* To safely enable Code Mode, developers must build a secure execution environment, often referred to as a "harness" or "sandbox."
* **Attributes of a Secure Sandbox:**
  * **Zero Default Capabilities:** The sandbox should start with no capabilities at all—no network fetches, no exposed APIs.
  * **Explicit Permissions:** Capabilities must be explicitly granted and exposed as APIs to the executing code.
  * **Absolute Observability:** Developers need full visibility into the code's execution to understand exactly what the agent did (and why) at any given time.
  * **Fast Startup:** The environment must be lightweight and fast (e.g., utilizing V8 isolates, WebAssembly, or custom interpreters) to allow for ephemeral, rapid executions.

## Future Implications
* **Generative & Custom UIs:** We are moving toward a future where user interfaces don't have to be static, "lowest common denominator" designs. Agents can dynamically generate perfectly customized UIs on the fly based on a specific user's context (e.g., handling custom e-commerce returns).
* **Long-Running Workflows:** Code Mode opens the door for workflows that maintain state and run for days, months, or even years.
* **Designing for Agents:** Soon, a massive portion of API consumers will be "little robots" (agents). Developers need to optimize the Developer Experience (DX) for agents by providing markdown-based documentation, clear error messages that guide next steps, and easily searchable interfaces.
* **Capability-Based Security:** There will likely be a renewed industry focus on capability-based security models and sandboxing.

## Conclusion
* Historically, there has been a strict boundary: programmers had infinite power to interact with systems via code, while end-users were restricted to basic buttons and forms.
* AI and Code Mode are breaking this boundary down. By letting "the code do the talking," anyone can interact with and manipulate complex software systems using natural language that compiles down to safely executed code.
