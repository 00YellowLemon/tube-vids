# The Friction is Your Judgment: Managing AI Agents in Codebases

## Overview
This talk by Armin Ronacher and Cristina Poncela Cubeiro discusses the challenges and best practices of integrating AI agents into software development workflows. They argue that while agents offer incredible speed, they can also introduce significant technical debt and unexpected behaviors. The core thesis is that developers must intentionally design "agent-legible" codebases and re-embrace "friction" as a necessary component for exercising human judgment and maintaining system reliability.

## Libraries vs. Products: Where Agents Excel
*   **Agents perform better with libraries than with products.**
*   **Libraries:**
    *   Have clearly defined problems and tight constraints.
    *   Features easily map to the API surface.
    *   Typically have a simple core, making them easier for agents to understand and build upon.
*   **Products:**
    *   Are much harder for agents to manage.
    *   Involve many interacting concerns and components (UI, API responses, feature flags, permissions, billing, etc.).
    *   Heavy intertwining between components makes it impossible for the agent to fit the entire global structure into its context window.
    *   While agents can be reasonable locally, they often struggle or produce flawed code at the global system scale.

## Designing an Agent-Legible Codebase
*   Codebases are now infrastructure for AI agents and must be designed to be legible to them.
*   **Modularization:**
    *   Separate components to allow agents to add features in one spot without corrupting the rest of the system.
    *   Modularize the code flow itself. Clearly define the main steps (e.g., getting user message -> agent loop -> handling output).
    *   Agents tend to add "fuzz" (unexpected behaviors, unnecessary state changes) between these clearly defined steps.
*   **Mechanical Enforcement & Constraints:**
    *   Lean into known patterns; don't fight the reinforcement learning models.
    *   Push complexity to abstraction layers so the agent interacts with a simple core.
    *   **Avoid "Hidden Magic":** Don't use tools that hide intent from the agent (e.g., React Server Actions or ORMs instead of raw SQL, though context dictates the specific choices). If an agent can't see the intent, it can't respect it.
*   **Specific Practices Used by the Speakers' Team (often via linting):**
    *   No bare catch-all exceptions.
    *   Centralize SQL queries into one interface so the agent doesn't miss updates in scattered locations.
    *   Use a single primitive components library for the UI to maintain consistent styling and behavior (e.g., no raw input boxes).
    *   No dynamic imports.
    *   **Enforce unique function names:** Improves token efficiency and accuracy when the agent greps the codebase.
    *   **Erasable Syntax Only TypeScript:** Use JavaScript with type annotations on top to eliminate transpiling indirection. This provides a single source of truth, helping the agent find and fix errors more easily.

## The Role of Human Judgment and Review
*   The goal is to get the agent to produce good code, but humans must "feel the pain" that agents ignore.
*   **Custom Code Review Tools (e.g., PI extension):**
    *   Separate feedback into categories.
    *   *Agent Feedback:* Mechanical bugs or violations of the agent's instructions (MD files) go straight back to the agent to fix.
    *   *Human Call-outs:* Critical changes require human "reactivation" and judgment.
*   **Areas Requiring Human Judgment:**
    *   Database migrations (depend on locks, data size in production).
    *   Permission changes (often under-documented).
    *   Dependency additions (evaluating maintainers, codebase fit).
*   **The Danger of Speed:**
    *   Agent speed is addictive and boosts productivity but is "devious" if relied upon inappropriately.
    *   Agents excel at reproducing bugs or exploring product directions quickly.
    *   Agents struggle with system architecture and creating reliability.

## Re-evaluating "Friction" in Software Engineering
*   Using agents can generate months of technical debt in mere weeks or days.
*   Dropping understanding of your own codebase is frustrating and psychologically difficult, especially when you realize you committed flawed agent-generated code.
*   **The necessity of slowing down:**
    *   Engineering teams traditionally want to eliminate friction in shipping.
    *   However, mechanisms like SLOs (Service Level Objectives) are intentional friction designed to force critical thinking about reliability and staffing.
    *   The assumption that AI agents mean we should remove all friction is false.
*   **Friction is Steering:**
    *   Without friction, there is no steering.
    *   Developers should build a positive association with friction because it is the space where human judgment and experience are applied.
