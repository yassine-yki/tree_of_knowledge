# Setting up an AI agent for recurring work

Cred compares an agent to a capable new hire. Give it the files it needs, an example of good work, and a way to check the result. Those details can be reused the next time you hand it a similar job. [Source](../raw/cryptocred-ai-agents.md)

## What to carry forward

- Give each area of work a folder. Start a fresh conversation for each task and keep lasting decisions in the files.
- Brief the agent in ordinary language. Say what you want, where the evidence lives, and how you will judge the finished work.
- Set boundaries for action. Cred lets the agent edit local drafts and asks it to get approval before sending, spending, or publishing.
- Turn recurring feedback into instructions. A correction saved in AGENTS.md can guide the next session.

## Why the workspace matters

Cred uses the word *harness* for the software around the model. Think about what happens when you ask an agent to update a wiki. To do that job it needs to open the existing pages, find the right one, edit it, and read the result. The model can decide which steps to take. The surrounding software provides the file access that makes those steps possible. The project folder supplies a third ingredient: evidence about what a good edit looks like in this particular wiki. [Cred’s guide](../raw/cryptocred-ai-agents.md)

## A worked example from this wiki

Suppose two posts discuss the same idea and you ask, “Add the second post to my wiki.” Creating a new page and expanding the first page are both reasonable readings of that request. Here, the index lets the agent find the existing topic, and the wiki instructions tell it to update the closest match. A useful check is to open the revised page and ask whether a reader can tell what the second author contributed and follow the link back to that post.

Now suppose you review the result and say, “I still don’t understand why the author thinks this works.” The immediate fix is to restore the missing reasoning. If you want that depth throughout the wiki, the lasting fix is to record the preference in the project instructions. A fresh conversation about a different article can then benefit from the same editorial decision.

## How feedback reaches the next task

```mermaid
flowchart TD
    A["Start a task using project files and AGENTS.md"] --> B["Draft and check the work"]
    B --> C{"What needs correcting?"}
    C -->|A detail specific to this task| D["Revise the draft"]
    C -->|A recurring preference| E["Revise the draft and update AGENTS.md"]
    E -->|Next task| A
```

## When should feedback become a standing rule?

A user saying “I guess so?” can settle one question. Imagine a later agent finding those words recorded as binding policy. What question was the user answering? Did they intend the answer to apply next time? The cartoon Minh Nguyen quotes captures how easily a tentative answer can gain authority as it travels through a project’s history. [Post and quoted cartoon](../raw/minhnguyen-agent-rules.md)

Cred explains the benefit of remembering feedback. Nguyen focuses on the cost of remembering it incorrectly. He proposes that agents draft rule changes and that someone review the proposals together once a day. Seeing several incidents side by side helps a reviewer tell a recurring preference from a one-off exception. He also suggests writing Git log entries like short case briefs. A practical version would record what happened, what decision followed, and why. A later maintainer then has a reason to consult before replacing a rule. This is the intuition behind his reference to Chesterton’s fence: learn what problem a practice solved before changing it. [Nguyen’s proposal](../raw/minhnguyen-agent-rules.md)

Consider an example from this wiki. Suppose a summary leaves out a qualification that changes the author’s conclusion. A proposed rule saying “make every summary longer” would preserve an accidental detail of the fix. An incident note saying “the summary generalized from one team to all teams; keep the original scope when restating a claim” explains both the error and a remedy. The next editor can apply that lesson even to a two-sentence entry.

## What can an agent do while you are away?

Minh Nguyen borrows five ideas from organizations that already delegate work. He uses the Toyota Method to sketch an entire workflow and the Viable System Model to think about how an organization can adapt as its ambitions grow. A scale of autonomy from L1 to L5 helps him decide which tasks can finish asynchronously and which need a person. Canon law offers an analogy for reconciling earlier rulings with new instructions. Standing orders give the agent a default when nobody has issued a specific instruction. The post describes uses for these frameworks and leaves the exact level definitions open. [Nguyen’s post](../raw/minhnguyen-autonomy.md)

His quoted example starts with an ordinary blocker: someone else needs to approve paperwork or a pull request. A watch item records what event matters. Access to the relevant messages lets the agent notice that event. Scoped authority determines what it can do next. A useful update can now say which decision has opened up or which authorized task has finished. Nguyen also distinguishes events worth reacting to immediately from items worth checking daily, weekly, or monthly. He reports a large improvement in the usefulness of his own updates, a personal assessment of his setup. [Author’s asynchronous workflow](../raw/minhnguyen-autonomy.md)
