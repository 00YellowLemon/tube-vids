# AI Coding For Real Engineers - Workshop Notes

## Overview
These notes capture the key insights from Matt Pocock's workshop on applying software engineering fundamentals to AI-assisted coding. The core thesis is that working with AI is similar to working with human engineers—fundamental software engineering practices still apply and are crucial for success.

## Core Constraints of LLMs
LLMs have two primary constraints that developers must work around:
*   **The Smart Zone vs. The Dumb Zone:**
    *   **Smart Zone:** Occurs at the start of a conversation when the context window is relatively empty. Attention relationships are least strained, and the LLM performs its best work.
    *   **Dumb Zone:** As tokens are added, the complexity scales quadratically (like adding teams to a football league). The LLM's decision-making degrades the more context you add.
    *   *Threshold:* The degradation becomes noticeable around 40% capacity or approximately 100k tokens.
*   **The "Memento" Effect:**
    *   LLMs continuously forget and reset to their base state.
    *   Every clear of the context resets the LLM back to just the system prompt.
    *   It is critical to keep the system prompt tiny; bloated system prompts consume context window space and push the LLM into the "dumb zone" prematurely.

## Best Practices for Session Management
*   **Keep Tasks Small:** Don't bite off more than the AI can chew. Stick to small, manageable tasks to remain in the "Smart Zone."
*   **Avoid Constant Compacting:** While some developers like "compacting" (summarizing history to save tokens), it is often better to completely clear the context and rely on the AI's "Memento" nature. Maintain a consistent base state.
*   **Token Monitoring:** It is essential to monitor exact token usage during every coding session to know how close the LLM is to entering the dumb zone.

## The Flaws of the "Specs-to-Code" Movement
*   The "specs-to-code" approach (writing a document, giving it to an AI, and ignoring the generated code to only tweak the specs if something breaks) is ineffective.
*   This approach is essentially "vibe coding."
*   Developers must look at the code, understand it, and shape it. The codebase is the battleground.

## The Workflow: From Idea to Implementation

### 1. The Grilling Session (Alignment)
*   **Goal:** Reach a shared understanding ("design concept") with the AI agent, not just generate a plan.
*   **Method:** Use specific prompts/skills (like a "Grill Me" skill) to force the LLM to interview you relentlessly about the requirements, edge cases, and design constraints.
*   **Benefit:** Resolves dependencies and clarifies the plan *before* any code is written, ensuring you and the agent are on the same wavelength.
*   **Sub-agents:** Utilize sub-agents to explore the codebase in isolation and return a summary, saving tokens in the main orchestration context.

### 2. Creating a PRD and Kanban Board
*   **PRD (Product Requirements Document):** The grilling session culminates in a PRD, which acts as a "destination document."
*   **Kanban Board:** Break the PRD down into small, parallelizable tickets with strict blocking relationships.
*   **Tracer Bullets / Vertical Slices:** Instead of building horizontal layers (e.g., all database schema, then all API), build vertical slices (e.g., one complete feature end-to-end) to get faster feedback and reduce risk.

### 3. Execution Loops
*   **Multi-phase plans vs. Loops:** Instead of asking the AI for a rigid 4-step plan, use a loop (like the "Ralph Wiggum" approach) where the AI continuously makes small changes toward the destination.
*   **Push vs. Pull Context:**
    *   *Pull:* Allow the implementation agent to "pull" skills or context when it needs to (e.g., answering a question).
    *   *Push:* Push strict context (like coding standards) to the automated code reviewer.

### 4. QA and Code Review
*   **Implementation & Review Segregation:** Use a fast/cheaper model (like Claude Sonnet) for implementation and a smarter model (like Claude Opus) for automated code review.
*   **Continuous QA:** QA shouldn't just be at the end. While the AI is implementing, humans can QA the output and add more blocking issues back to the Kanban board.
*   **Prototype for Frontend:** Frontend is highly visual and hard for AI. Use the AI to generate 3 quick, throwaway prototypes to get visual feedback early, then feed that feedback into the actual implementation plan.

## System Architecture and Continuous Refactoring
*   Maintain a constant awareness of the codebase's shape. AI should not be used as a blind compiler.
*   **Automated Loops (e.g., Sand Castle):** Use tools to run agents AFK (Away From Keyboard) in isolated, containerized worktrees (Git branches). Parallelize tasks across multiple agents, then use a "Merger Agent" to handle conflicts, tests, and types.
*   **Architectural Improvement:** Periodically run agents to analyze the codebase architecture, identify coupling, and suggest refactoring candidates (e.g., extracting logic, isolating modules for testing).

## Summary
AI coding is not about abandoning engineering principles but doubling down on them. Break tasks down, ensure strong alignment before coding, maintain code quality through review, and respect the constraints of the AI's context window.
