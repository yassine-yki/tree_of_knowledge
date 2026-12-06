# Setting up an AI agent for recurring work

Cred compares an agent to a capable new hire. Give it the files it needs, an example of good work, and a way to check the result. Those details can be reused the next time you hand it a similar job. [Source](../raw/cryptocred-ai-agents.md)

## What to carry forward

- Give each area of work a folder. Start a fresh conversation for each task and keep lasting decisions in the files.
- Brief the agent in ordinary language. Say what you want, where the evidence lives, and how you will judge the finished work.
- Set boundaries for action. Cred lets the agent edit local drafts and asks it to get approval before sending, spending, or publishing.
- Turn recurring feedback into instructions. A correction saved in AGENTS.md can guide the next session.

## How feedback reaches the next task

```mermaid
flowchart TD
    A["Start a task using project files and AGENTS.md"] --> B["Draft and check the work"]
    B --> C{"What needs correcting?"}
    C -->|A detail specific to this task| D["Revise the draft"]
    C -->|A recurring preference| E["Revise the draft and update AGENTS.md"]
    E -->|Next task| A
```
