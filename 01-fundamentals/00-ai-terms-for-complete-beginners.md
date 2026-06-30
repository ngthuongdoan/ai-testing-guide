# AI Terms For Complete Beginners

This file explains common AI words in plain QA language.

You do not need to memorize everything. Read once, then come back when a word appears in another guide.

## AI

AI means software that can understand text, answer questions, create drafts, summarize information, explain code, and suggest ideas.

For QA work, think of AI as a fast assistant that can help prepare testing material.

It is not automatically correct.

## Chatbot

A chatbot is the screen where you type a question and AI replies.

Examples:
- ChatGPT.
- Claude.
- Gemini.
- Copilot.

## Prompt

A prompt is the message you type to AI.

Simple example:

```text
Create test cases for login.
```

Better example:

```text
You are a QA assistant.
Create login test cases for a web app.
Include positive, negative, boundary, and security cases.
Do not invent features.
```

QA meaning: A prompt is like giving a task to a teammate.

## Context

Context is the background information AI needs before answering.

Examples of context:
- Requirement.
- Acceptance criteria.
- User role.
- Platform: web, Android, iOS, API.
- Existing bug.
- Error log.
- Test data.

QA meaning: Context is the evidence AI should use.

Bad:

```text
Test checkout.
```

Better:

```text
Checkout supports credit card only.
Users can apply one discount code.
Shipping fee is calculated after address selection.
Create test cases.
```

## Output

Output is AI's answer.

Examples:
- Test case table.
- Checklist.
- Bug report.
- API test list.
- Playwright code draft.
- Katalon step list.

## Hallucination

Hallucination means AI invents something that sounds real.

Examples:
- AI says there is a "Forgot password" button, but the requirement never mentioned it.
- AI says an API returns status `201`, but the API document does not say that.
- AI writes a Playwright locator for a button name it guessed.

QA meaning: Treat hallucination like an unverified assumption.

## Assumption

An assumption is something AI thinks might be true but cannot prove from the provided information.

Good AI output should separate assumptions from confirmed facts.

Prompt:

```text
If something is not provided, list it under Assumptions or Questions.
Do not mix assumptions into the test cases as facts.
```

## Model

A model is the AI engine behind the chatbot.

You usually do not need to care about the model name at the beginning.

QA meaning: Different models may answer differently, so always review the output.

## Token

A token is a small piece of text that AI reads or writes.

You do not need to count tokens manually.

Practical meaning:
- Very long requirements may need to be split into smaller parts.
- AI may forget details in a very long conversation.
- Keep important requirements close to your question.

## Conversation

A conversation is the full chat between you and AI.

AI uses previous messages as context, but it can still miss or forget details.

Practical habit:
- Restate important facts when asking for final output.

## Follow-Up Prompt

A follow-up prompt is your next message after AI answers.

Example:

```text
Review your test cases and remove duplicates.
Add missing boundary cases.
```

QA meaning: Do not expect the first answer to be final.

## Loop

A loop means repeating a small cycle until the result is good enough.

Simple QA AI loop:

1. Ask AI for a first draft.
2. Review the draft.
3. Tell AI what is missing or wrong.
4. Ask AI to improve it.
5. Review again.

Example:

```text
First, create test cases.
Now review them as a senior QA and find gaps.
Now rewrite the final version with only high-value cases.
```

QA meaning: Loop is just review and improve, repeated.

## Skill

In normal language, a skill means a specific ability.

Examples:
- Writing bug reports.
- Creating API test cases.
- Reviewing Playwright tests.
- Explaining Katalon logs.

Some AI tools also use "skill" to mean a prepared set of instructions for a special task.

QA meaning: If you see "AI skill", read it as "AI capability for one type of work."

## Agent

An agent is AI that can do more than answer text. It may use tools, read files, edit files, run commands, or browse pages.

Example:
- A coding agent can open a project, modify files, and run tests.

QA meaning: A chatbot mostly gives advice. An agent can take actions.

Be careful:
- Review what an agent changes.
- Do not let it modify important files without understanding the result.

## Tool

A tool is something AI can use to perform an action.

Examples:
- Browser tool.
- File editor.
- Terminal command.
- GitHub connector.
- Calendar connector.

QA meaning: A tool lets AI interact with real systems, so the risk is higher than plain chat.

## Workflow

A workflow is a repeated process.

Example QA workflow:

1. Read requirement.
2. Ask AI for test scenarios.
3. Review and correct.
4. Ask AI for edge cases.
5. Create final test cases.
6. Execute tests.

QA meaning: Workflow is simply the step-by-step way you work.

## Template

A template is a reusable format.

Example:

```text
Title:
Steps:
Actual result:
Expected result:
Environment:
```

QA meaning: Templates help AI return consistent output.

## System Message

A system message is a hidden or special instruction that tells AI how to behave.

Most beginners do not need to write system messages.

Practical meaning:
- Your normal prompt is enough for daily QA work.

## Few-Shot Example

Few-shot means giving AI examples before asking it to do the task.

Example:

```text
Here is one good bug report:
[example]

Now rewrite this bug report in the same style:
[your notes]
```

QA meaning: Show AI the format you want.

## Chain Of Thought

Some people use this term to mean "AI reasoning step by step."

You do not need to ask for private reasoning.

Better prompt:

```text
Give me the final answer and a short explanation of the main reasons.
```

QA meaning: Ask for evidence and assumptions, not long hidden thinking.

## RAG

RAG means AI answers using provided documents or a knowledge base.

QA example:
- You upload product requirements.
- AI answers based on those requirements.

QA meaning: AI is more useful when it reads the actual source material.

Still verify the answer.

## Fine-Tuning

Fine-tuning means training an AI model to behave better for a specific style or domain.

Beginners usually do not need this.

QA meaning: For daily work, good prompts and good context are enough.

## Embedding

Embedding is a technical way AI stores meaning for search.

Beginners do not need to use this directly.

QA meaning: It helps AI search documents by meaning, not only exact words.

## Temperature

Temperature is a setting that controls how creative or predictable AI answers are.

Low temperature:
- More consistent.
- Better for QA test cases and facts.

High temperature:
- More creative.
- Better for brainstorming.

Most chatbot users do not need to adjust it.

## API

In AI context, API means a way for software to call AI automatically.

QA example:
- A test tool sends a requirement to AI and receives generated test cases.

This is different from product API testing, but the idea is similar: software sends a request and receives a response.

## Connector

A connector lets AI connect to another app.

Examples:
- Gmail.
- Google Drive.
- GitHub.
- Jira.

QA meaning: A connector lets AI read or change real work data. Use carefully.

## Cheat Sheet

| Term | Plain Meaning |
| --- | --- |
| AI | Assistant software that drafts and explains |
| Prompt | Your instruction to AI |
| Context | Background information AI needs |
| Output | AI's answer |
| Hallucination | AI invented something |
| Assumption | Maybe true, not confirmed |
| Loop | Review and improve repeatedly |
| Skill | Specific AI ability |
| Agent | AI that can take actions with tools |
| Tool | Capability AI uses to do something |
| Workflow | Repeatable work steps |
| Template | Reusable format |

