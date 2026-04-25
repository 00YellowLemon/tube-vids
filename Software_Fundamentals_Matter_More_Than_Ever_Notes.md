# Software Fundamentals Matter More Than Ever — Matt Pocock

## Introduction
- **Core Message:** Software fundamentals matter now more than ever in the new age of AI. There is comfort for developers who might feel their skillsets are becoming obsolete.
- **Context:** Matt is teaching a course called "Claude Code for Real Engineers." Building a curriculum for AI coding is challenging because the landscape changes so rapidly.
- **The "Specs-to-Code" Movement:**
    - The idea is that you write a specification, use AI to turn it into code, and if there's a problem, you go back and change the spec instead of touching the code.
    - Matt's experience with this approach was negative. Running the "spec compiler" repeatedly resulted in increasingly degraded, "garbage" code.
    - He describes the "specs-to-code" concept as "visual coding by another name" and fundamentally flawed because it ignores the actual codebase.

## The Cost of Bad Code
- **Seeking Solutions:** Attempting to fix the AI "compiler," Matt looked to classic software engineering texts to define good/bad code for the LLM.
- ***A Philosophy of Software Design* (John Ousterhout):**
    - Defines bad code as "complex code."
    - Complexity is anything that makes a software system hard to understand and modify.
    - A bad codebase is hard to change without causing bugs; good codebases are easy to change.
- ***The Pragmatic Programmer*:**
    - Introduces the concept of "Software Entropy" (systems naturally trending towards collapse).
    - If you only think about an isolated change without considering the overall system design, the codebase continually degrades.
    - This perfectly describes what happens in the "specs-to-code" loop.
- **Refuting "Code is Cheap":**
    - There is a common belief in the AI coding community that "code is cheap."
    - Matt argues the opposite: **"Code is not cheap. Bad code is the most expensive it's ever been."**
    - A hard-to-change codebase prevents you from reaping the benefits of AI coding. AI thrives in a well-structured, good codebase.

## Tip 1: Planning and Context (The "Writer PRD")
- **The Initial Failure Mode:** If you just tell the AI to "build me an app," it will start generating massive amounts of code instantly. The "thinking" phase of an AI often isn't enough; it doesn't plan effectively on its own.
- **Solution - Planning Documents:**
    - Write a detailed planning document before touching the code.
    - Treat the AI as an entity that is highly capable of writing code but entirely lacks context about *why* the code is being written or the broader business domain.
    - Matt uses a specific skill/framework called the **"Writer PRD"** (Product Requirements Document).
    - He sits with the AI, feeds it context, has a dialogue, and co-writes a PRD. This forces the AI to slow down and align on the plan before implementation.

## Tip 2: Ubiquitous Language (Domain-Driven Design)
- **The Communication Gap:** Even with a plan, developers often use different terminology than domain experts. AI might invent new terms or mistranslate concepts, creating a gap between the business logic and the implementation.
- **Domain-Driven Design (DDD):**
    - Matt applies DDD principles, specifically the concept of a "Ubiquitous Language."
    - Ubiquitous Language means developers, domain experts, and the code itself all use the exact same terminology.
- **Implementing Shared Language with AI:**
    - Create a Markdown file containing a list/tables of shared terminology.
    - Ensure definitions are aligned with actual meaning and consistently use these terms when talking to domain experts, writing code, and prompting the AI.
    - Matt built a script/skill that scans a codebase, finds terminology, and generates this "Ubiquitous Language" Markdown file.
    - Passing this document to the AI improves its planning, makes its thinking less verbose, and ensures the implementation tightly aligns with the plan.

## Tip 3: Test-Driven Development (TDD)
- **The Problem of "Outrunning Your Headlights":**
    - Even when the AI knows *what* to build, it often builds it incorrectly.
    - While feedback loops (static types like TypeScript, browser access, automated tests) are essential, AI doesn't use them well naturally. It tries to do too much at once before checking if it works.
    - *The Pragmatic Programmer* calls this "outrunning your headlights" (driving faster than your feedback loop allows).
- **Enforcing Small Steps with TDD:**
    - Use TDD (Test-Driven Development) because it forces the LLM to take small, deliberate steps.
    - Workflow: Write a test -> Make the test pass -> Refactor the code/design.

## Tip 4: Deep Modules vs. Shallow Modules
- **The Challenge of Testing:** Testing is inherently difficult because it requires numerous interdependent decisions (e.g., unit size, what to mock, which behaviors to test).
- **Good Codebases = Testable Codebases:** The better the codebase architecture, the easier it is to test, which leads to better feedback loops for the AI, resulting in better AI-generated code.
- **Deep Modules (John Ousterhout):**
    - A good codebase should have relatively few, large "deep modules."
    - **Deep Modules:** Hide significant functionality and complexity behind a very simple, well-defined interface. You don't need to look inside them to use them.
    - **Shallow Modules:** Have little functionality but complex interfaces.
- **AI and Architecture:**
    - AI easily creates codebases filled with shallow modules (tiny, fragmented blobs of code).
    - This structure is incredibly hard for both humans and AI to navigate. The AI fails to understand the dependencies and gets lost.
    - By restructuring the code into boundaries with deep modules (using a skill Matt calls "Improve Codebase Architecture"), you create a testable codebase that rewards TDD.

## Tip 5: Design the Interface, Delegate the Implementation
- **Cognitive Load:** Even with good feedback loops, shipping code rapidly with AI can cause immense cognitive fatigue. Your brain struggles to keep up with all the information.
- **The Benefit of Deep Modules (Gray Boxes):**
    - Deep modules simplify the codebase, allowing you to treat them as "gray boxes."
    - You focus strictly on designing and testing the **interface** of the module.
    - You delegate the actual **implementation** (what happens inside the blob) to the AI.
    - As long as you have a testable boundary on the outside, you don't need to review the internal implementation meticulously (except for hyper-critical systems like finance).
    - This dramatically reduces cognitive load and "saves your brain."

## Conclusion
- **Continuous Investment in Design:** Following Kent Beck's advice, you must "invest in the design of the system every day." The "specs-to-code" movement is a divestment from design.
- **The Strategic Programmer:**
    - Treat AI as a great "tactical, on-the-ground programmer" (the sergeant).
    - You are the "strategic thinker" operating above the AI.
    - Fulfilling this strategic role requires the deep software fundamental skills that developers have spent the last 20+ years building.
- **Resources:** Matt's specific AI skills/scripts are available on his GitHub repository (`Mac PCO skills`/`mattpocock skills`). He also shares content on YouTube, Twitter, and `aihero.dev`.
