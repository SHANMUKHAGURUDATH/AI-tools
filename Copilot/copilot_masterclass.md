# Microsoft Copilot Masterclass — Complete Technical Deep Dive by Panangipalli Shanmukha GuruDath
### By Panangipalli Shanmukha GuruDath

> A practical and technical guide to the Microsoft Copilot ecosystem: Microsoft Copilot, Microsoft 365 Copilot, Copilot Chat, GitHub Copilot, Copilot Studio, agents, Microsoft 365 integrations, Azure AI development, the Copilot APIs and SDKs, MCP, automation, security, and production deployment.

- **Research snapshot:** 20 December 2026
- **Level:** Beginner → Intermediate → Advanced → Developer
- **Format:** Markdown, suitable for GitHub
- **Goal:** Learn to use Copilot effectively, understand the different Copilot products, automate real work, build AI agents, and develop Copilot-powered applications.

> **Accuracy and scope note:** “Copilot” is an umbrella brand, not one model or one application. This guide separates Microsoft Copilot, Microsoft 365 Copilot, GitHub Copilot, and Microsoft Copilot Studio. Product names, models, licensing, usage limits, regional availability, and preview features change frequently. The linked official documentation is the source of truth. A feature described for one Copilot product must not be assumed to exist in another.

---

# Table of Contents

1. [What Is Microsoft Copilot?](#1-what-is-microsoft-copilot)
2. [The Copilot Ecosystem](#2-the-copilot-ecosystem)
3. [Copilot Models and Model Selection](#3-copilot-models-and-model-selection)
4. [How Copilot Works: Technical Foundations](#4-how-copilot-works-technical-foundations)
5. [Prompt Engineering for Copilot](#5-prompt-engineering-for-copilot)
6. [Reasoning, Think Deeper and Agentic Execution](#6-reasoning-think-deeper-and-agentic-execution)
7. [Context Windows, Grounding and Retrieval](#7-context-windows-grounding-and-retrieval)
8. [Personalization, History and Work Context](#8-personalization-history-and-work-context)
9. [Web Search and Research](#9-web-search-and-research)
10. [Microsoft 365 Copilot and Work Data](#10-microsoft-365-copilot-and-work-data)
11. [File Uploads and Document Analysis](#11-file-uploads-and-document-analysis)
12. [Copilot in Word, Excel and PowerPoint](#12-copilot-in-word-excel-and-powerpoint)
13. [Copilot in Outlook, Teams and OneNote](#13-copilot-in-outlook-teams-and-onenote)
14. [Copilot Pages, Notebooks and Reusable Workspaces](#14-copilot-pages-notebooks-and-reusable-workspaces)
15. [Copilot Agents and Agent Builder](#15-copilot-agents-and-agent-builder)
16. [Microsoft Copilot Studio](#16-microsoft-copilot-studio)
17. [Power Automate and Copilot-Powered Automation](#17-power-automate-and-copilot-powered-automation)
18. [GitHub Copilot: AI Software Engineering](#18-github-copilot-ai-software-engineering)
19. [GitHub Copilot Chat, Inline Suggestions and Agent Mode](#19-github-copilot-chat-inline-suggestions-and-agent-mode)
20. [GitHub Copilot CLI, Coding Agent and Customization](#20-github-copilot-cli-coding-agent-and-customization)
21. [Copilot in Windows, Edge and Other Microsoft Products](#21-copilot-in-windows-edge-and-other-microsoft-products)
22. [Voice, Vision and Multimodal Capabilities](#22-voice-vision-and-multimodal-capabilities)
23. [Microsoft AI Developer Platform and Copilot APIs](#23-microsoft-ai-developer-platform-and-copilot-apis)
24. [Tool Use, Connectors and Function Calling](#24-tool-use-connectors-and-function-calling)
25. [Model Context Protocol (MCP)](#25-model-context-protocol-mcp)
26. [Microsoft 365 Agents SDK and Copilot SDK](#26-microsoft-365-agents-sdk-and-copilot-sdk)
27. [Grounding, RAG, Graph and Enterprise Search](#27-grounding-rag-graph-and-enterprise-search)
28. [Plans, Licensing, Credits and Cost Optimization](#28-plans-licensing-credits-and-cost-optimization)
29. [Security, Privacy and Responsible Use](#29-security-privacy-and-responsible-use)
30. [Microsoft Copilot vs Microsoft 365 Copilot vs GitHub Copilot vs Copilot Studio](#30-microsoft-copilot-vs-microsoft-365-copilot-vs-github-copilot-vs-copilot-studio)
31. [Hands-On Project: Build a Student Productivity and Learning Agent](#31-hands-on-project-build-a-student-productivity-and-learning-agent)
32. [Exercises and Advanced Learning Roadmap](#32-exercises-and-advanced-learning-roadmap)
33. [Official Documentation and Resources](#33-official-documentation-and-resources)

---

# 1. What Is Microsoft Copilot?

## 1.1 Definition

**Microsoft Copilot** is Microsoft's umbrella name for a family of AI assistants, developer tools, agents, and AI-powered experiences integrated into Microsoft's consumer, productivity, developer, and business products.

Depending on the product, Copilot can:
- Answer questions and explain concepts.
- Search the web and summarize sources.
- Draft, rewrite, and analyze documents.
- Work with spreadsheets and presentations.
- Summarize meetings and email conversations.
- Understand software repositories and generate code.
- Edit files and run development commands through coding agents.
- Connect to business data and external services.
- Automate multi-step workflows.
- Help developers build custom AI applications and agents.

Copilot is not one single model, one subscription, or one interface. Always identify which Copilot product is being discussed.

## 1.2 Who develops Copilot?

Microsoft develops the Copilot product family. Its AI experiences use models and services from Microsoft and partners, together with Microsoft's application, cloud, identity, search, data, and security infrastructure.

The exact model behind a Copilot experience can vary by product, plan, task, region, and rollout. The model powering a consumer chat should not automatically be assumed to be the same model or configuration used by GitHub Copilot or Microsoft 365 Copilot.

Official overview: https://www.microsoft.com/en-us/microsoft-copilot

## 1.3 Three terms you must distinguish

| Term | Meaning | Example |
|---|---|---|
| Model | AI system that interprets input and generates output | A model selected or routed by a Copilot experience |
| Product | Application or assistant people use | Microsoft Copilot or GitHub Copilot |
| Platform / SDK / API | Developer infrastructure for building software | Copilot Studio, Microsoft 365 Agents SDK, Azure AI Foundry |

A Copilot product can combine a model with search, grounding, tools, permissions, application context, and orchestration.

## 1.4 Why Copilot is useful

Copilot is useful when AI assistance is connected to the place where work already happens.

Examples:
- Turn lecture notes into a study guide.
- Draft a professional email in Outlook.
- Create a presentation outline in PowerPoint.
- Analyze a spreadsheet in Excel.
- Summarize a Teams meeting.
- Understand and modify a GitHub repository.
- Build an agent that answers questions from approved documents.
- Automate a repetitive approval workflow.
- Create a support assistant connected to a business system.

## 1.5 What Copilot cannot guarantee

- Fluent output is not proof of correctness.
- Web citations may not support every claim.
- Generated code is not automatically secure or production-ready.
- An agent can misunderstand a task or use a tool incorrectly.
- Access to work data depends on product, permissions, licensing, and configuration.
- A model's knowledge may be incomplete or outdated.
- Human review remains necessary for consequential decisions.

---

# 2. The Copilot Ecosystem

## 2.1 Main products and experiences

| Product | Primary purpose |
|---|---|
| Microsoft Copilot | General-purpose AI assistant for individuals |
| Microsoft Copilot Chat | Work-oriented chat experience for eligible Microsoft Entra users |
| Microsoft 365 Copilot | AI integrated with Word, Excel, PowerPoint, Outlook, Teams, and work data |
| Microsoft 365 Copilot Agent Builder | Create agents using natural language in supported Microsoft 365 experiences |
| Microsoft Copilot Studio | Build, configure, connect, test, and publish agents and workflows |
| GitHub Copilot | AI assistant for software development |
| GitHub Copilot Chat | Ask coding questions in supported IDEs and GitHub surfaces |
| GitHub Copilot agent mode | Delegate multi-step coding tasks within an IDE |
| GitHub Copilot CLI | Use Copilot from a terminal |
| GitHub Copilot coding agent | Delegate supported GitHub issues and coding tasks to an agent |
| Microsoft 365 Agents SDK | Build agents that integrate with Microsoft 365 and supported channels |
| Copilot SDK | Build custom applications using Copilot agent capabilities where supported |
| Azure AI Foundry | Build, evaluate, deploy, and govern AI applications and agents |
| Power Automate | Automate processes across apps and services |

These products have different licenses, capabilities, and technical architectures.

## 2.2 Conceptual architecture

```text
                         USER / DEVELOPER
                                |
          +---------------------+----------------------+
          |                     |                      |
          v                     v                      v
   MICROSOFT COPILOT      MICROSOFT 365           DEVELOPER
          |                COPILOT                    |
          |                     |                      |
     Web / chat          Word / Excel / Teams     GitHub Copilot
     Search              Outlook / PowerPoint     IDE / CLI / Agent
          |                     |                      |
          +---------------------+----------------------+
                                |
                         AGENT / ORCHESTRATION
                                |
              +-----------------+------------------+
              |                 |                  |
              v                 v                  v
          Models             Grounding           Tools
              |                 |                  |
              v                 v                  v
       Model routing       Graph / Search       Connectors / APIs
              |                 |                  |
              +-----------------+------------------+
                                |
                    IDENTITY / PERMISSIONS / POLICY
                                |
                         APPLICATION OUTPUT
```

This is a conceptual architecture, not Microsoft's internal system design.

## 2.3 Four layers to understand

1. **Model layer:** The model interprets the prompt and generates or selects actions.
2. **Application layer:** Copilot Chat, Microsoft 365 apps, GitHub Copilot, or your own application provides the user experience.
3. **Grounding and tool layer:** Search, Microsoft Graph, repositories, connectors, APIs, and MCP provide relevant context or actions.
4. **Governance layer:** Identity, permissions, licensing, data protection, auditing, and human approval constrain what can happen.

A model does not automatically have access to every mailbox, file, repository, or application. The product and its authorized tools determine access.

## 2.4 Microsoft Copilot vs GitHub Copilot

The shared word “Copilot” does not mean the products are interchangeable.

- Microsoft Copilot focuses on general assistance and Microsoft experiences.
- Microsoft 365 Copilot focuses on productivity and organizational work context.
- GitHub Copilot focuses on software development and code workflows.
- Copilot Studio focuses on building and managing agents.

---

# 3. Copilot Models and Model Selection

## 3.1 Does Copilot use one model?

No. Copilot experiences can use different models, model versions, routing strategies, and configurations. Some products expose model selection; others manage model choice behind the scenes.

GitHub Copilot supports model choices in supported plans and interfaces. Microsoft 365 Copilot and consumer Copilot may expose different model controls depending on the experience.

## 3.2 Model selection principles

Choose a model based on:
- Quality on the actual task.
- Reasoning requirements.
- Coding performance.
- Speed and latency.
- Context capacity.
- Tool compatibility.
- Cost or AI-credit consumption.
- Availability in the product and plan.
- Data and deployment requirements.

## 3.3 Model choice by workload

| Workload | Selection principle |
|---|---|
| Short rewrite or simple explanation | Fast general model |
| Long document synthesis | Strong context handling and source grounding |
| Complex coding task | Strong coding and agent/tool performance |
| Large repository change | Coding agent with repository context and test execution |
| Structured extraction | Model with reliable structured output |
| Production agent | Benchmark multiple candidates for quality, latency, and cost |

Do not assume the largest or newest model is always the best choice.

## 3.4 Model routing and product boundaries

A Copilot product may route different tasks to different models or services. Product-level capabilities can also come from orchestration and tools rather than the model alone.

When documenting a deployment, record:
1. Product and plan.
2. Model or model-selection setting, if exposed.
3. Enabled tools and connectors.
4. Context and grounding sources.
5. API or SDK version.
6. Usage and billing controls.
7. Evaluation results.

## 3.5 Limitations

- Model availability varies by product, plan, region, and organization policy.
- A model selector in GitHub Copilot does not imply the same selector exists in Microsoft 365 Copilot.
- Model names and availability change.
- A stronger model can still hallucinate.
- Product subscription limits and API/credit billing are different.

---

# 4. How Copilot Works: Technical Foundations

## 4.1 Large Language Models

A Large Language Model (LLM) is a neural network trained to process and generate sequences of tokens.

A simplified flow:

```text
User prompt and context
          |
          v
      Tokenization
          |
          v
  Model inference / reasoning
          |
          v
  Next-token generation or tool decision
          |
          v
   Text output or tool request
          |
          v
 Application / tool orchestration
          |
          v
   Final response to the user
```

Real Copilot products add application context, retrieval, safety controls, identity, and orchestration.

## 4.2 Tokens

A token is a unit of text or other model input representation. It may be a word, part of a word, punctuation, or another unit.

Tokens influence:
- Context capacity.
- Input and output limits.
- Latency.
- API cost or AI-credit usage.
- Prompt caching where supported.
- How much repository or document content can be supplied.

One token is not necessarily one word.

## 4.3 Transformers and attention

Modern language models commonly use transformer-based architectures. Attention mechanisms help a model relate information across a sequence.

A simplified attention expression is:

\[
Attention(Q,K,V)=softmax\left(\frac{QK^T}{\sqrt{d_k}}\right)V
\]

Where Q represents queries, K keys, V values, and \(d_k\) the key dimension. This is a general transformer concept, not a disclosure of a particular Copilot model's complete architecture.

## 4.4 Inference versus orchestration

| Concept | Meaning |
|---|---|
| Inference | A model generates output from supplied input |
| Grounding | Relevant external information is supplied to improve factual relevance |
| Retrieval | A system searches for relevant documents or records |
| Tool orchestration | The application coordinates model requests and external tools |
| Agent loop | The model and tools work through multiple steps |
| Evaluation | Performance is measured against defined tests |

## 4.5 Retrieval-augmented generation (RAG)

RAG combines a model with retrieved information.

```text
Question
   |
   v
Search / retrieve relevant content
   |
   v
Select and prepare evidence
   |
   v
Add evidence to model context
   |
   v
Generate a grounded response
   |
   v
Return answer and references
```

RAG can improve relevance and freshness, but it does not guarantee that retrieved content is correct or that the model interprets it accurately.

---

# 5. Prompt Engineering for Copilot

## 5.1 What is prompt engineering?

Prompt engineering is the practice of designing instructions, context, examples, and output constraints so an AI system produces a useful result.

A strong prompt specifies:
- Goal.
- Context.
- Input sources.
- Constraints.
- Output format.
- Success criteria.
- What to do when information is missing.

## 5.2 The six-part prompt framework

| Part | What to specify |
|---|---|
| Role | Perspective or expertise |
| Goal | Desired outcome |
| Context | Background and audience |
| Inputs | Files, data, links, repositories |
| Constraints | Required and prohibited actions |
| Output | Structure, length, format, quality criteria |

## 5.3 Weak prompt

```text
Teach me JavaScript.
```

## 5.4 Strong prompt

```text
ROLE:
Act as a patient senior JavaScript instructor.

GOAL:
Teach me JavaScript from beginner to intermediate level.

CONTEXT:
I know basic HTML and CSS.

CONSTRAINTS:
- Teach one concept at a time.
- Explain technical terms.
- Use browser-based examples.
- Do not skip prerequisites.
- Distinguish browser JavaScript from Node.js.

OUTPUT FOR EACH LESSON:
1. Concept
2. Why it matters
3. Explanation
4. Code example
5. Expected output
6. Common mistakes
7. Practice task
8. Short quiz

Wait for my answer before moving to the next lesson.
```

## 5.5 Prompting with Microsoft 365 data

```text
Use only the documents and messages I am authorized to access.

Prepare a project status summary:
1. Identify current milestones.
2. Summarize completed work.
3. List unresolved issues.
4. Identify upcoming deadlines.
5. Include links or references to source items.
6. Separate facts from assumptions.

Do not send messages or modify files.
If evidence is missing, say so.
```

## 5.6 Prompting for GitHub Copilot

```text
Inspect this repository before editing.

First explain:
1. Project architecture.
2. Main entry points.
3. Important modules.
4. Existing tests.
5. Relevant coding conventions.

Then propose a minimal implementation plan for the requested feature.

Do not modify files until I approve the plan.
When implementing:
- Follow existing architecture.
- Add tests.
- Run relevant tests.
- Report actual results.
- List changed files and remaining risks.
```

## 5.7 Prompting for data analysis

```text
Analyze the uploaded spreadsheet.

Return:
- Dataset overview.
- Column descriptions.
- Missing values.
- Duplicate records.
- Important trends.
- Calculations and assumptions.
- Limitations.

Do not silently remove records.
Do not invent missing values.
Show formulas or methods for important calculations.
```

## 5.8 Prompting principles

- State the task precisely.
- Provide relevant context.
- Specify which source is authoritative.
- Separate instructions from source data.
- Give examples when consistency matters.
- Ask for citations or file references.
- Require validation for important work.
- Break complex tasks into stages.
- Set boundaries before allowing agent actions.

---

# 6. Reasoning, Think Deeper and Agentic Execution

## 6.1 Reasoning-oriented experiences

Some Copilot experiences provide reasoning-oriented model options or modes. Their labels, availability, and controls depend on the product and plan.

A model's internal reasoning is not a proof. Evaluate the final answer and verify important claims.

## 6.2 Chat versus agent

| Chat | Agent |
|---|---|
| Responds to a prompt | Works toward a defined outcome |
| Usually produces an answer | May plan and execute multiple steps |
| User performs most actions | Can use authorized tools |
| Limited direct changes | May create or modify files and records |
| Best for explanation and exploration | Best for bounded, multi-step tasks |

## 6.3 Agent lifecycle

```text
User defines outcome
       |
       v
Agent interprets request
       |
       v
Plans steps
       |
       v
Selects tools and sources
       |
       v
Executes an action
       |
       v
Observes result
       |
       v
Evaluates next step
       |
       v
Repeats or completes
       |
       v
User reviews deliverable
```

## 6.4 When to use an agent

- A task spans multiple files.
- A workflow needs multiple connected services.
- A repository change requires edits and tests.
- A business process needs several steps.
- A task has a clear success condition.

## 6.5 When not to use an agent

- The task is a simple factual question.
- Requirements are unclear.
- Actions are irreversible and approval is unavailable.
- The agent would need excessive access.
- The cost or risk outweighs the benefit.

---

# 7. Context Windows, Grounding and Retrieval

## 7.1 What is context?

Context is the information available to the model for a particular request. It may include:
- Instructions.
- Conversation history.
- User prompt.
- Uploaded files.
- Retrieved documents.
- Repository files.
- Tool definitions and results.
- Application context.

The exact context capacity is model- and product-dependent. Do not assume every Copilot interface exposes the full context capacity of an underlying model.

## 7.2 Grounding

Grounding means connecting a response to relevant information beyond the model's general learned knowledge.

Examples:
- Web grounding: current web pages.
- Work grounding: authorized Microsoft 365 data.
- Repository grounding: files and symbols in a codebase.
- Knowledge grounding: approved documents or databases.
- API grounding: live data returned by a tool.

## 7.3 Grounding versus model knowledge

| Model knowledge | Grounded information |
|---|---|
| Learned during model training | Retrieved or supplied for the task |
| May be outdated | Can be current if source is current |
| May not know private work data | Can use authorized work context |
| Needs verification | Still needs source verification |

## 7.4 Context management

1. Keep source files organized.
2. Supply only relevant material.
3. Use repository instructions for coding projects.
4. Reference specific files or folders.
5. Summarize stable decisions.
6. Verify critical facts against original sources.
7. Avoid putting secrets into prompts.

---

# 8. Personalization, History and Work Context

## 8.1 Personalization

Copilot experiences may use preferences, conversation history, profile information, or organizational context where supported and enabled.

The exact memory and personalization controls differ across consumer Copilot, Microsoft 365 Copilot, and GitHub Copilot.

## 8.2 Chat history versus organizational data

| Conversation history | Work data |
|---|---|
| Earlier prompts and responses | Files, email, meetings, chats, and other work content |
| Helps continue a conversation | Grounds work-related answers |
| Governed by product history settings | Governed by source permissions and organizational controls |

## 8.3 Microsoft 365 work context

Microsoft 365 Copilot can use authorized work context through Microsoft 365 services and Microsoft Graph-related experiences, subject to licensing, permissions, and tenant configuration.

## 8.4 Good practice

- Review privacy and history settings.
- Do not store passwords or API keys in prompts.
- Understand whether a personal or organizational account is active.
- Follow organization policies for confidential data.
- Do not assume one Copilot's memory is shared with another.

---

# 9. Web Search and Research

## 9.1 Web-grounded chat

Supported Copilot experiences can search the web and use retrieved pages to answer current questions.

Use web search for:
- Recent announcements.
- Product documentation.
- Current technical specifications.
- Comparisons.
- Public research.
- News and events.

## 9.2 Research workflow

```text
Research question
       |
       v
Break into sub-questions
       |
       v
Search authoritative sources
       |
       v
Inspect pages and documentation
       |
       v
Check dates and source quality
       |
       v
Synthesize findings
       |
       v
Cite evidence and uncertainty
```

## 9.3 Example research prompt

```text
Research the current AI coding assistant ecosystem.

Investigate:
1. Main products.
2. IDE and terminal support.
3. Agentic coding capabilities.
4. Model choices.
5. Pricing and usage limits.
6. API and enterprise options.
7. Security and privacy controls.
8. Strengths and limitations.

Prioritize official documentation.
Use current sources.
Cite claims.
State the date on which pricing and availability were checked.
Separate confirmed facts from interpretation.
```

## 9.4 Source evaluation

Check:
- Is the source official?
- Is it current?
- Does it directly support the claim?
- Is it a product announcement or a technical specification?
- Does the page describe the same Copilot product?
- Is the feature generally available, preview, or region-limited?

## 9.5 Limitations

- Search can miss relevant pages.
- Sources may be outdated.
- A citation may not support the whole sentence.
- Some pages require sign-in.
- Research output needs human review.

---

# 10. Microsoft 365 Copilot and Work Data

## 10.1 What is Microsoft 365 Copilot?

Microsoft 365 Copilot is an AI assistant integrated with eligible Microsoft 365 applications and organizational work context.

It can help users work with content in supported experiences such as:
- Word.
- Excel.
- PowerPoint.
- Outlook.
- Teams.
- OneNote.
- SharePoint and other Microsoft 365 services, depending on the experience.

The exact feature set depends on license, application version, tenant configuration, and rollout.

## 10.2 Microsoft Graph and work context

Microsoft Graph provides APIs and a unified access layer for Microsoft 365 data and services. Microsoft 365 Copilot experiences can use authorized work context through Microsoft's grounding and orchestration architecture.

Permission trimming is essential: Copilot should respect the user's access permissions to source content. However, organizations must still manage overshared files and access controls carefully.

## 10.3 Work-data examples

- Summarize a project email thread.
- Find decisions from meeting notes.
- Draft a status report from authorized documents.
- Prepare for a meeting using calendar and related files.
- Compare project documents.
- Identify unresolved questions across sources.

## 10.4 Example prompt

```text
Prepare a project briefing using the work files and messages I can access.

Include:
1. Project objective.
2. Latest status.
3. Decisions made.
4. Open risks.
5. Upcoming milestones.
6. Source links.

Do not invent missing information.
Do not send the briefing or edit source files.
```

## 10.5 Important distinction

Microsoft Copilot Chat, Microsoft 365 Copilot, and consumer Microsoft Copilot do not provide identical work-data access. Confirm the exact account, license, and grounding mode.

---

# 11. File Uploads and Document Analysis

## 11.1 What can Copilot do with files?

Depending on the product and experience, Copilot can analyze supported documents, spreadsheets, presentations, PDFs, images, and text files.

Supported formats and file-size limits vary. Consult the current product documentation before designing a workflow around a specific format.

## 11.2 Common document workflows

1. Summarize a report.
2. Extract defined fields.
3. Compare multiple files.
4. Identify inconsistencies.
5. Generate study notes.
6. Explain technical sections.
7. Draft questions from a document.
8. Create a new document from source material.

## 11.3 Example: PDF analysis

```text
Analyze the uploaded PDF as the primary source.

Return:
1. Document purpose.
2. Main sections.
3. Important definitions.
4. Key numbers and formulas.
5. Main findings.
6. Conclusions.
7. Limitations.
8. Questions for further study.

Use page references where available.
Do not fill missing information with guesses.
Separate the author's claims from your interpretation.
```

## 11.4 Example: compare two documents

```text
Compare the two uploaded documents.

Create a table with:
- Topic or clause.
- Document A summary.
- Document B summary.
- Material difference.
- Questions requiring human review.

Identify missing or ambiguous sections.
Do not silently reconcile contradictions.
```

## 11.5 Technical considerations

- Scanned PDFs may require OCR.
- Tables and diagrams can be misread.
- Numbers and units require verification.
- File limits differ between chat, Microsoft 365 apps, and APIs.
- Sensitive files must follow organizational policy.

---

# 12. Copilot in Word, Excel and PowerPoint

## 12.1 Word

Copilot in Word can help draft, rewrite, summarize, and transform documents in supported Microsoft 365 experiences.

Example:

```text
Draft a two-page technical project proposal.

Audience: engineering faculty.
Tone: professional and concise.
Include:
- Problem statement.
- Proposed solution.
- Architecture overview.
- Implementation phases.
- Risks.
- Evaluation criteria.

Use the supplied project notes.
Mark assumptions clearly.
```

Review factual claims, citations, formatting, and document structure.

## 12.2 Excel

Copilot in Excel can assist with understanding data, generating formulas, identifying patterns, and creating supported analyses.

Example:

```text
Analyze this student attendance table.

1. Explain each column.
2. Calculate attendance percentage.
3. Identify missing values.
4. Find students below the defined threshold.
5. Create a monthly summary.
6. Explain every formula used.

Do not alter the original data without asking.
```

Important considerations:
- Keep data structured in tables where required.
- Check formula references.
- Verify filters and calculations.
- Do not treat a generated insight as proof of causation.
- Some features require supported file storage or AutoSave configurations.

## 12.3 PowerPoint

Copilot in PowerPoint can help create and refine presentations from prompts and supported source material.

Example:

```text
Create a 10-slide presentation for a beginner technical workshop.

Include:
1. Title and learning objectives.
2. Problem context.
3. Core concepts.
4. Architecture diagram.
5. Demonstration workflow.
6. Practical example.
7. Common mistakes.
8. Security considerations.
9. Hands-on exercise.
10. Summary and resources.

Keep slides concise and include speaker notes.
Use only the supplied source material for factual claims.
```

Review slide density, citations, diagrams, and visual consistency.

---

# 13. Copilot in Outlook, Teams and OneNote

## 13.1 Outlook

Supported Copilot features can help summarize email threads, draft replies, and organize information.

Example:

```text
Summarize this email thread.

Return:
- Main topic.
- Decisions.
- Questions.
- Action items.
- Owners, if explicitly stated.
- Deadlines, if explicitly stated.

Do not send a reply.
```

## 13.2 Teams

Depending on licensing and meeting settings, Copilot in Teams can help summarize meetings, identify action items, and answer questions about meeting content.

Example:

```text
Summarize this meeting.

Include:
1. Topics discussed.
2. Decisions.
3. Action items.
4. Owners.
5. Deadlines.
6. Unresolved questions.

If an owner or deadline was not stated, write "Not specified."
```

Meeting transcription, recording, policy, and licensing requirements can affect availability.

## 13.3 OneNote

Where supported, Copilot can help summarize notes, generate task lists, and reorganize information.

Example:

```text
Turn these lecture notes into:
- Topic-wise notes.
- Definitions.
- Formula list.
- Worked examples.
- Five revision questions.

Do not add facts that are not in the notes without marking them as additional explanation.
```

## 13.4 Cross-app workflow

A user may combine meeting notes, email, and documents to prepare a status report. Access remains subject to permissions and product capabilities. Always verify source links and important details.

---

# 14. Copilot Pages, Notebooks and Reusable Workspaces

## 14.1 Collaborative pages

Microsoft Copilot Pages provides a way to turn AI-generated content into an editable, shareable workspace in supported Microsoft 365 experiences.

A page can be useful for:
- Research summaries.
- Project plans.
- Meeting notes.
- Brainstorming.
- Collaborative drafts.

Availability and exact behavior vary by account and rollout.

## 14.2 Notebooks

Microsoft 365 Copilot Notebooks, where available, organize related references and instructions into a focused workspace. They can help keep project material together for repeated work.

Do not assume a Notebook is a database or that every file type and connector is supported.

## 14.3 Reusable workspace versus chat

| Chat | Page / Notebook |
|---|---|
| Conversational interaction | Persistent organized work surface |
| Good for questions | Good for evolving project material |
| May be exploratory | Can be shared or revisited |
| Output can be transient | Content can be edited and maintained |

## 14.4 Example

Create a workspace for a semester project containing:
- Project brief.
- Requirements.
- Research sources.
- Meeting notes.
- Architecture decisions.
- Milestones.
- Testing notes.

Use clear source labels and update the workspace when project facts change.

---

# 15. Copilot Agents and Agent Builder

## 15.1 What is an agent?

An AI agent is a system that uses a model, instructions, knowledge, and tools to pursue a defined goal.

An agent may:
- Answer questions from approved knowledge.
- Search connected sources.
- Call tools or APIs.
- Trigger workflows.
- Maintain task state.
- Ask for clarification.
- Escalate to a human.

## 15.2 Agent Builder

Microsoft 365 Copilot Agent Builder provides a supported way to create agents in eligible Microsoft 365 experiences, often using natural-language configuration.

An agent can be configured with:
- Name and description.
- Instructions.
- Knowledge sources.
- Capabilities.
- Suggested prompts.
- Sharing and publishing settings.

The exact options depend on license and rollout.

## 15.3 Example: Student Helpdesk Agent

Purpose: answer common student questions from approved college documents.

Knowledge:
- Academic calendar.
- Lab rules.
- Event handbook.
- Department FAQs.

Instructions:
- Answer only from approved sources.
- Cite or identify the source document.
- Do not invent dates or policies.
- Escalate unanswered questions to the relevant office.
- Do not expose personal student records.

## 15.4 Agent design checklist

1. Define one clear purpose.
2. Identify the target users.
3. Select approved knowledge sources.
4. Write explicit instructions.
5. Add only necessary tools.
6. Define escalation behavior.
7. Test normal and adversarial questions.
8. Review access permissions.
9. Publish to the correct audience.
10. Monitor and improve.

## 15.5 Agent Builder versus Copilot Studio

Agent Builder is intended for accessible agent creation within supported Microsoft 365 experiences. Copilot Studio provides a broader development environment for advanced agent behavior, integrations, workflows, and deployment.

---

# 16. Microsoft Copilot Studio

## 16.1 What is Copilot Studio?

Microsoft Copilot Studio is a graphical and developer-oriented environment for building, testing, publishing, and managing AI agents and conversational solutions.

It supports capabilities such as:
- Agent instructions and orchestration.
- Knowledge sources.
- Topics and dialog design.
- Tools and actions.
- Connectors.
- Authentication.
- Analytics and evaluation.
- Publishing to supported channels.

Exact capabilities depend on the selected agent experience, licensing, and current product version.

Official documentation: https://learn.microsoft.com/en-us/microsoft-copilot-studio/

## 16.2 Core concepts

| Concept | Meaning |
|---|---|
| Agent | AI experience built for a defined purpose |
| Instructions | Rules guiding agent behavior |
| Knowledge | Sources used to answer questions |
| Topic | Defined conversational path or subject |
| Trigger | Event or condition that starts a workflow |
| Action | Operation performed through a tool or connector |
| Connector | Integration with an external service |
| Authentication | Establishes user or service identity |
| Channel | Where the agent is made available |
| Analytics | Measures usage and performance |

## 16.3 Build a basic agent

1. Open Copilot Studio.
2. Create a new agent.
3. Define the agent's name and purpose.
4. Add instructions.
5. Add approved knowledge sources.
6. Configure tools or actions if needed.
7. Configure authentication and permissions.
8. Test representative questions.
9. Evaluate failure cases.
10. Publish to an approved channel.

The UI and setup steps can change; follow the live documentation.

## 16.4 Example instructions

```text
You are a technical support assistant for a student coding club.

Your responsibilities:
- Explain club processes.
- Answer questions from approved club documents.
- Help users find event and learning resources.

Rules:
- Do not invent dates, eligibility rules, or contact details.
- Cite the document used when possible.
- Ask one clarification question when the request is ambiguous.
- Do not reveal private member information.
- Escalate unresolved administrative issues to a human.
```

## 16.5 Testing

Test:
- Expected questions.
- Missing knowledge.
- Conflicting documents.
- Prompt injection inside documents.
- Unauthorized requests.
- Tool failures.
- Ambiguous requests.
- High-volume usage.

## 16.6 Limitations

- Licensing and message/credit consumption apply.
- Some connectors require separate configuration.
- Published agents need ongoing maintenance.
- Knowledge sources can become outdated.
- An agent can still generate unsupported answers.

---

# 17. Power Automate and Copilot-Powered Automation

## 17.1 What is Power Automate?

Power Automate is Microsoft's workflow automation platform. It connects services and automates tasks through triggers, actions, conditions, approvals, and connectors.

Copilot can help users describe or create supported flows using natural language, but the workflow still needs testing and governance.

## 17.2 Common automation patterns

| Pattern | Example |
|---|---|
| Trigger → notification | New form response sends a notification |
| Trigger → approval | New expense starts an approval |
| Schedule → report | Every Monday generate a summary |
| Data change → update | New record updates a connected system |
| Email → extraction | Extract selected fields from an incoming message |
| Form → workflow | Student request enters a review process |

## 17.3 Example: student event registration

```text
When a new response is submitted:
1. Read the response.
2. Validate required fields.
3. Add the registration to an approved spreadsheet or list.
4. Send a confirmation email.
5. Notify the event organizer.
6. Record failures for manual review.

Do not send duplicate confirmations.
Do not expose the response sheet publicly.
```

## 17.4 Basic flow design

```text
Trigger
  |
  v
Get input data
  |
  v
Validate fields
  |
  v
Condition / branching
  |
  +------ valid ------> Perform action
  |                         |
  |                         v
  |                    Log result
  |
  +------ invalid ----> Notify / request correction
```

## 17.5 Automation versus agent

| Workflow automation | AI agent |
|---|---|
| Usually follows predefined steps | Can select steps based on context |
| Predictable conditions | More flexible decisions |
| Good for repeatable processes | Good for ambiguous multi-step tasks |
| Easier to test deterministically | Needs broader evaluation and guardrails |

The strongest systems often combine both: an agent interprets a request while Power Automate performs controlled business steps.

---

# 18. GitHub Copilot: AI Software Engineering

## 18.1 What is GitHub Copilot?

GitHub Copilot is an AI coding assistant developed by GitHub, part of Microsoft. It helps developers understand, write, edit, test, and maintain software.

It is available through supported IDEs, GitHub surfaces, terminal workflows, and other product experiences.

## 18.2 Main capabilities

- Inline code completion.
- Code explanation.
- Chat about a codebase.
- Test generation.
- Debugging assistance.
- Refactoring suggestions.
- Multi-file editing.
- Agentic coding.
- Pull request assistance.
- Terminal-based coding workflows.
- Custom instructions, agents, and tools.

## 18.3 Supported environments

Availability changes, but GitHub Copilot has integrations for environments such as:
- Visual Studio Code.
- Visual Studio.
- JetBrains IDEs.
- Xcode.
- Eclipse.
- GitHub.com.
- GitHub Copilot CLI.

Check the official compatibility documentation for the exact feature matrix.

## 18.4 Typical workflow

```text
Developer describes task
        |
        v
Copilot inspects relevant context
        |
        v
Plan implementation
        |
        v
Suggest or edit code
        |
        v
Run tests / commands if authorized
        |
        v
Inspect failures
        |
        v
Iterate
        |
        v
Developer reviews diff
        |
        v
Commit / pull request
```

## 18.5 Repository understanding prompt

```text
Inspect this repository. Do not edit files yet.

Explain:
1. Project purpose.
2. Main technologies.
3. Folder structure.
4. Application entry point.
5. Important modules.
6. Data flow.
7. How to run the project.
8. Existing tests.
9. Potential security and maintainability risks.

Reference actual files.
If something cannot be confirmed, say so.
```

---

# 19. GitHub Copilot Chat, Inline Suggestions and Agent Mode

## 19.1 Inline suggestions

Inline suggestions provide code completions while a developer types. They are useful for:
- Repetitive code.
- Boilerplate.
- Small functions.
- Test scaffolding.
- Documentation comments.
- Familiar patterns.

Review every suggestion for correctness and security.

## 19.2 Copilot Chat

Copilot Chat lets developers ask questions about code, errors, frameworks, and repository context.

Example:

```text
Explain this Java method line by line.

Then:
1. Identify the input and output.
2. Explain the variables.
3. Show a dry run.
4. Identify edge cases.
5. Suggest one beginner-friendly improvement.

Do not rewrite the entire file.
```

## 19.3 Agent mode

In supported IDEs, agent mode can take a higher-level task, identify files to change, edit multiple files, and run commands as permitted.

Use it for:
- Adding a feature.
- Fixing a bug across modules.
- Writing tests.
- Refactoring related files.
- Updating documentation with code changes.

## 19.4 Safe agent workflow

1. Start with a clean Git working tree.
2. Ask for repository analysis.
3. Request an implementation plan.
4. Review the plan.
5. Allow a bounded implementation.
6. Inspect every changed file.
7. Run tests independently.
8. Review security-sensitive code.
9. Commit only after verification.

## 19.5 Example feature prompt

```text
Implement a password-reset flow in this application.

Before editing:
- Inspect the current authentication architecture.
- Identify relevant routes, models, and tests.
- Explain the proposed design.

After approval:
- Implement the smallest safe change.
- Add tests.
- Run relevant tests.
- Review token expiry and storage.
- Summarize changed files.

Never store reset tokens in plaintext.
Do not claim tests passed unless they actually ran.
```

---

# 20. GitHub Copilot CLI, Coding Agent and Customization

## 20.1 GitHub Copilot CLI

GitHub Copilot CLI brings Copilot into the terminal. It can answer questions, write and debug code, interact with GitHub, and perform supported multi-step tasks.

Official guide: https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-cli

The CLI supports interactive workflows and, in documented versions, plan and autonomous execution modes. Exact modes and controls can change.

## 20.2 Typical usage

After installing and authenticating using the official instructions:

```bash
cd path/to/your/project
copilot
```

Only start it in a directory whose files you trust. Depending on permissions and mode, the agent may read, modify, or execute files in that working area.

## 20.3 Coding agent

GitHub Copilot coding-agent experiences can take supported development tasks and work toward a proposed code change or pull request. The exact assignment, repository, and policy requirements depend on plan and organization settings.

## 20.4 Repository instructions

A repository can contain instruction files such as:

```text
.github/
  copilot-instructions.md
```

Example:

```markdown
# Repository Instructions

## Stack
- Frontend: React and TypeScript
- Backend: Python and FastAPI
- Database: PostgreSQL

## Rules
- Follow existing architecture.
- Do not add dependencies without explaining why.
- Validate all user input.
- Add tests for new behavior.
- Never commit secrets.
- Keep API errors consistent.

## Before finishing
- Run relevant tests.
- Review changed files.
- Summarize risks and remaining work.
```

GitHub Copilot also supports other customization mechanisms, including custom agents, skills, hooks, MCP servers, and extensions in supported surfaces. Their exact formats and availability are product-specific.

## 20.5 Skills, instructions, MCP and extensions

| Mechanism | Main purpose |
|---|---|
| Instructions | Persistent guidance for a repository or user |
| Skills | Reusable task-specific instructions and resources |
| Custom agents | Specialized agent behavior |
| MCP | Connect to external tools and data |
| Hooks | Run configured behavior at defined lifecycle events |
| Extensions | Add code-backed capabilities in supported Copilot surfaces |

Do not confuse IDE extensions with GitHub Copilot's agent customization mechanisms.

---

# 21. Copilot in Windows, Edge and Other Microsoft Products

## 21.1 Microsoft Copilot app and web

Microsoft Copilot provides a general assistant experience through supported web, mobile, and desktop interfaces.

Use it for:
- Learning.
- Writing.
- Brainstorming.
- Public web research.
- Planning.
- Image-related workflows where supported.
- General question answering.

## 21.2 Copilot in Edge

Supported Copilot experiences in Microsoft Edge can help users understand pages, summarize content, and work with browser context, subject to permissions and product availability.

A browser assistant should not be assumed to have unrestricted access to every tab, password, or website action.

## 21.3 Copilot in Windows

Windows includes Copilot-related experiences that change over time. Availability and capabilities depend on Windows version, device, region, and account.

Do not assume that a Windows Copilot feature is identical to Microsoft 365 Copilot or GitHub Copilot.

## 21.4 Other Microsoft products

Copilot experiences may appear in products such as Security, Dynamics 365, Power Platform, and other Microsoft services. Each has a distinct workload, licensing model, data boundary, and documentation set.

---

# 22. Voice, Vision and Multimodal Capabilities

## 22.1 Text and image understanding

Supported Copilot products can accept or interpret images, screenshots, and other visual inputs.

Possible tasks:
- Explain a screenshot.
- Read visible text.
- Interpret a diagram.
- Understand a chart.
- Compare UI layouts.
- Explain a photo or visual reference.

Accuracy depends on image quality, resolution, complexity, and product support.

## 22.2 Voice

Voice experiences are product-specific. Consumer Copilot voice, Microsoft 365 features, and developer speech services are not one identical capability.

## 22.3 Example: screenshot analysis

```text
Analyze this screenshot.

1. Identify visible interface elements.
2. Explain the layout.
3. Describe the likely user flow.
4. Identify usability problems.
5. Suggest improvements.

Do not infer details that are not visible.
```

## 22.4 Multimodal limitations

- Small text may be unreadable.
- Diagrams can be ambiguous.
- Voice availability varies by product and region.
- API media support differs from consumer product support.
- Important extracted values should be checked against the original.

---

# 23. Microsoft AI Developer Platform and Copilot APIs

## 23.1 There is no single universal Copilot API

This distinction is critical. Microsoft provides several developer platforms and APIs, but a consumer Copilot subscription does not automatically provide an API key for the same assistant.

Choose the platform based on the application you are building.

## 23.2 Main developer paths

| Platform | Use |
|---|---|
| Azure AI Foundry | Build, evaluate, deploy, and manage AI applications and agents |
| Azure OpenAI | Access supported OpenAI models through Azure services |
| Microsoft Graph | Access authorized Microsoft 365 data and services |
| Microsoft 365 Agents SDK | Build agents for Microsoft 365 and supported channels |
| Copilot Studio | Build low-code agents, actions, and workflows |
| GitHub Copilot SDK | Build applications using supported Copilot agent capabilities |
| GitHub Models | Experiment with supported models and developer workflows, subject to current availability |

These are different products and APIs. Verify the current recommended path before starting a new project.

## 23.3 Azure AI Foundry

Azure AI Foundry is Microsoft's platform for building and operating AI applications and agents. Depending on current services and configuration, it supports model selection, evaluation, deployment, tools, tracing, and governance.

Official portal: https://ai.azure.com/

Official documentation: https://learn.microsoft.com/en-us/azure/ai-foundry/

## 23.4 Microsoft Graph

Microsoft Graph provides APIs for Microsoft 365 and related services. It is commonly used when an application needs authorized access to work data such as users, files, messages, calendars, and Teams resources.

Official documentation: https://learn.microsoft.com/en-us/graph/overview

## 23.5 Secure API architecture

```text
Frontend
   |
   v
Your backend
   |
   +---- Authenticate user
   |
   +---- Validate request
   |
   +---- Authorize data access
   |
   +---- Call approved AI / Graph service
   |
   +---- Validate tool output
   |
   v
Return safe response to frontend
```

Never expose API keys or client secrets in browser-side code.

## 23.6 API key and secret handling

- Use environment variables for local development.
- Use a secret manager for production.
- Apply least-privilege access.
- Rotate credentials.
- Never commit secrets to GitHub.
- Use managed identity where supported.
- Log usage without unnecessarily storing personal data.

---

# 24. Tool Use, Connectors and Function Calling

## 24.1 What is tool use?

Tool use allows an AI application to request a defined operation from an external service.

Examples:
- Search a database.
- Retrieve a calendar event.
- Look up an order.
- Create a support ticket.
- Run a calculation.
- Read an approved file.
- Call a business API.

The application defines the tools and remains responsible for validating and executing requests.

## 24.2 Tool lifecycle

```text
User request
    |
    v
Model receives tool definitions
    |
    v
Model requests a tool
    |
    v
Application validates arguments
    |
    v
Application executes tool
    |
    v
Tool result returned to model
    |
    v
Model creates final response
```

## 24.3 Example tool schema

A conceptual function definition:

```json
{
  "name": "get_student_event",
  "description": "Retrieve an event from the approved event database",
  "parameters": {
    "type": "object",
    "properties": {
      "event_id": {
        "type": "string"
      }
    },
    "required": ["event_id"],
    "additionalProperties": false
  }
}
```

The application must validate the event ID, enforce access control, handle errors, and avoid exposing unauthorized records.

## 24.4 Connectors

Microsoft connectors integrate supported services with Power Platform, Copilot Studio, and other Microsoft experiences.

Connector availability, authentication, actions, and licensing vary. A connector that can read data does not necessarily support writing data.

## 24.5 Tool security

- Validate all arguments.
- Enforce authorization server-side.
- Use least privilege.
- Add rate limits.
- Log consequential actions.
- Require confirmation for irreversible operations.
- Treat tool output as untrusted data.

---

# 25. Model Context Protocol (MCP)

## 25.1 What is MCP?

The Model Context Protocol (MCP) is an open protocol for connecting AI applications to external tools and data sources through a standardized interface.

MCP is not a model and does not itself make an agent intelligent. It standardizes parts of the connection between an AI host and external capabilities.

Official site: https://modelcontextprotocol.io/

## 25.2 Main concepts

| Concept | Meaning |
|---|---|
| Host | AI application that coordinates the interaction |
| Client | Protocol component inside the host |
| Server | Exposes tools or resources |
| Tool | Callable operation |
| Resource | Data exposed through the protocol |
| Prompt | Reusable prompt template exposed by a server |

## 25.3 Conceptual architecture

```text
Copilot-compatible host
        |
        v
     MCP client
        |
        v
     MCP server
        |
   +----+-----+
   |          |
   v          v
 Tools     Resources
   |          |
   v          v
APIs       Data sources
```

## 25.4 Example use cases

- Connect an agent to a project tracker.
- Retrieve approved documentation.
- Search an internal knowledge base.
- Query a development database.
- Expose controlled operations to a coding agent.

## 25.5 Security

- Use trusted MCP servers.
- Review the tools they expose.
- Restrict filesystem and network access.
- Protect credentials.
- Validate arguments and outputs.
- Consider prompt injection from retrieved content.
- Require approval for consequential actions.

MCP support differs across Copilot products and clients. Do not assume every Microsoft Copilot interface supports every MCP server.

---

# 26. Microsoft 365 Agents SDK and Copilot SDK

## 26.1 Microsoft 365 Agents SDK

The Microsoft 365 Agents SDK is a developer toolkit for building agents that can work with Microsoft 365 and supported channels.

It is intended for developers who need more control than a purely no-code agent builder provides.

Official developer entry point: https://developer.microsoft.com/en-us/microsoft-365/copilot

## 26.2 Copilot SDK

GitHub's Copilot SDK provides a programmatic path for building custom AI-powered applications using supported Copilot agent capabilities. It is distinct from the Microsoft 365 Agents SDK.

Check the current GitHub documentation for supported languages, installation, authentication, and feature status.

## 26.3 Choosing an approach

| Requirement | Starting point |
|---|---|
| Quickly create a work FAQ agent | Agent Builder |
| Advanced low-code agent and workflow | Copilot Studio |
| Build a Microsoft 365-integrated agent in code | Microsoft 365 Agents SDK |
| Build a custom application using GitHub Copilot agent capabilities | GitHub Copilot SDK |
| Build a model-driven AI application with deployment controls | Azure AI Foundry |

## 26.4 Development lifecycle

1. Define the user problem.
2. Select the right platform.
3. Design identity and permissions.
4. Define tools and knowledge sources.
5. Implement the agent.
6. Test normal and adversarial inputs.
7. Evaluate quality and latency.
8. Deploy to a controlled audience.
9. Monitor usage and failures.
10. Maintain and update the system.

---

# 27. Grounding, RAG, Graph and Enterprise Search

## 27.1 Why grounding matters

A language model may not know private organizational information or current data. Grounding supplies relevant information at request time.

## 27.2 RAG pipeline

```text
Documents / records
       |
       v
Ingestion and parsing
       |
       v
Chunking and metadata
       |
       v
Embedding / indexing
       |
       v
User question
       |
       v
Retrieve relevant chunks
       |
       v
Apply access filters
       |
       v
Model generates grounded answer
       |
       v
Citations / references
```

## 27.3 Microsoft Graph and enterprise context

Microsoft Graph can provide authorized access to Microsoft 365 data. Enterprise search and Microsoft 365 Copilot experiences use product-specific orchestration and permissions to ground responses.

Do not assume that directly calling Microsoft Graph reproduces the full Microsoft 365 Copilot experience.

## 27.4 RAG design principles

- Keep documents current.
- Preserve source metadata.
- Use access-aware retrieval.
- Evaluate retrieval quality separately from generation quality.
- Return source references.
- Detect conflicting documents.
- Re-index when source content changes.
- Prevent unauthorized data leakage.

## 27.5 Evaluation metrics

| Metric | What it measures |
|---|---|
| Retrieval precision | How many retrieved items are relevant |
| Retrieval recall | How much relevant information was found |
| Groundedness | Whether claims are supported by evidence |
| Citation accuracy | Whether references support the claims |
| Answer relevance | Whether the answer addresses the question |
| Latency | Time to complete |
| Cost | Resource or credit consumption |
| Failure rate | How often the system fails |

---

# 28. Plans, Licensing, Credits and Cost Optimization

## 28.1 Copilot has multiple licensing models

There is no single Copilot subscription that unlocks every Copilot product.

Examples of distinct licensing areas:
- Consumer Microsoft Copilot experiences.
- Microsoft 365 Personal or Family AI features.
- Microsoft 365 Copilot for organizations.
- Microsoft 365 Copilot Business.
- Copilot Studio capacity and usage.
- GitHub Copilot plans.
- Azure AI services and consumption.
- Power Platform licensing.

## 28.2 What to check before paying

1. Exact product name.
2. Personal versus work account.
3. Required base Microsoft 365 license.
4. Included applications.
5. AI usage limits or credits.
6. Agent and connector charges.
7. Regional availability.
8. Data protection and admin controls.
9. Monthly versus annual commitment.
10. Trial and cancellation terms.

## 28.3 India pricing

Microsoft publishes India-specific pricing pages. Prices, promotions, taxes, annual commitments, and usage-based charges can change. Check the official page at the time of purchase.

- Individual plans: https://www.microsoft.com/en-in/copilot/pricing/individuals
- Business plans: https://www.microsoft.com/en-in/copilot/pricing/business
- Enterprise plans: https://www.microsoft.com/en-in/copilot/pricing/enterprise

Do not treat a price from a screenshot or old tutorial as current.

## 28.4 API costs versus subscriptions

A consumer or Microsoft 365 subscription does not automatically include unlimited Azure AI, Graph, Copilot Studio, or GitHub Copilot API usage.

## 28.5 Cost optimization

- Use the simplest model that meets quality requirements.
- Reduce irrelevant context.
- Cache stable content where supported.
- Batch eligible workloads.
- Set usage budgets and alerts.
- Monitor token and credit consumption.
- Evaluate before upgrading a model.
- Avoid unnecessary agent loops.
- Limit expensive tools to tasks that need them.

---

# 29. Security, Privacy and Responsible Use

## 29.1 Core principles

- Least privilege.
- Data minimization.
- Strong authentication.
- Authorization at the source.
- Secure secret storage.
- Human approval for consequential actions.
- Auditability.
- Continuous evaluation.

## 29.2 Enterprise data protection

Microsoft 365 Copilot and eligible Copilot Chat experiences have enterprise security and data-protection controls, but configuration matters. Organizations remain responsible for permissions, retention, compliance, and governance.

## 29.3 Prompt injection

Prompt injection occurs when untrusted content attempts to override an AI system's instructions or manipulate its actions.

Possible sources:
- Web pages.
- Emails.
- Documents.
- Repository files.
- Tool results.
- MCP resources.

Mitigations:
- Treat retrieved content as data, not authority.
- Keep system instructions separate from source content.
- Restrict tool permissions.
- Validate tool arguments.
- Require confirmation for sensitive actions.
- Test adversarial examples.

## 29.4 Coding-agent security

- Review generated code.
- Inspect terminal commands.
- Use Git branches.
- Never expose secrets.
- Run tests and security checks.
- Avoid running untrusted scripts.
- Review dependencies.
- Do not deploy unreviewed changes.

## 29.5 Human-in-the-loop

Require a person to review:
- Payments.
- External messages.
- Publishing.
- Deletion.
- Permission changes.
- Production deployments.
- Sensitive data exports.
- High-impact decisions.

---

# 30. Microsoft Copilot vs Microsoft 365 Copilot vs GitHub Copilot vs Copilot Studio

| Dimension | Microsoft Copilot | Microsoft 365 Copilot | GitHub Copilot | Copilot Studio |
|---|---|---|---|---|
| Main purpose | General AI assistance | Work productivity | Software development | Build and manage agents |
| Main users | Individuals | Microsoft 365 users | Developers | Makers and developers |
| Typical context | User prompts and web | Work content and apps | Code and repositories | Configured knowledge and tools |
| Main interface | Web, mobile, desktop | Microsoft 365 apps and chat | IDE, GitHub, CLI, app | Studio authoring environment |
| Coding focus | General coding help | Productivity tasks | Core workload | Agent/workflow implementation |
| Automation | Product-specific | Work agents and integrations | Coding agents | Agent actions and workflows |
| Developer extensibility | Product-specific | Agents and Graph-related tools | SDK, MCP, customization | Connectors, tools, channels |
| Licensing | Consumer plans/features | Microsoft 365 licensing | GitHub Copilot plans | Capacity and usage-based options |

## 30.1 Which should you learn first?

- Start with Microsoft Copilot for general AI interaction and research.
- Learn Microsoft 365 Copilot if your work uses Word, Excel, PowerPoint, Outlook, and Teams.
- Learn GitHub Copilot if you write software.
- Learn Copilot Studio when you want to build agents and business workflows.
- Learn Azure AI Foundry and developer SDKs when you need to build and deploy custom AI applications.

These products complement one another; they are not substitutes.

---

# 31. Hands-On Project: Build a Student Productivity and Learning Agent

## 31.1 Project goal

Build a student-focused assistant that helps organize learning resources, answer questions from approved documents, and automate a small administrative workflow.

The project should teach:
- Prompt engineering.
- Knowledge grounding.
- Agent design.
- Microsoft 365 integration concepts.
- Workflow automation.
- Evaluation.
- Security and permissions.

## 31.2 Proposed architecture

```text
Student
  |
  v
Student Learning Agent
  |
  +---------------------+
  |                     |
  v                     v
Knowledge sources    Workflow tools
  |                     |
  v                     v
Approved notes       Power Automate
Course documents     Registration list
Event FAQs           Reminder workflow
  |                     |
  +----------+----------+
             |
             v
       Grounded response
             |
             v
      Student reviews result
```

## 31.3 Phase 1 — Define the scope

The agent can:
- Answer questions from uploaded course notes.
- Create a revision checklist.
- Summarize event information.
- Find learning resources from an approved list.
- Draft a weekly study plan.

It must not:
- Invent academic policies.
- Expose private student records.
- Submit forms without approval.
- Send messages automatically without permission.

## 31.4 Phase 2 — Prepare knowledge

Create a folder with:
- Course syllabus.
- Lecture notes.
- Event FAQ.
- Approved learning-resource list.
- Project guidelines.

Keep each file clearly named and dated.

## 31.5 Phase 3 — Build an agent

Use Agent Builder or Copilot Studio, depending on the capabilities and license available.

Example instructions:

```text
You are a student learning assistant.

Your purpose:
- Explain concepts from approved learning material.
- Create revision plans.
- Summarize event and course information.
- Recommend resources from the approved resource list.

Rules:
- Use approved sources for factual answers.
- Identify the source used.
- Do not invent deadlines or academic policies.
- Ask for clarification if the request is ambiguous.
- Do not reveal private student information.
- Do not submit forms or send messages without confirmation.
```

## 31.6 Phase 4 — Add a workflow

Example: a student submits a workshop registration form.

1. Trigger on a new form response.
2. Validate required fields.
3. Add the record to an approved list.
4. Send a confirmation.
5. Notify the organizer.
6. Log errors for manual review.

Use Power Automate or an approved workflow platform. Test duplicate submissions and failure paths.

## 31.7 Phase 5 — Evaluate

Prepare at least 25 test questions:
- 10 answerable from the knowledge base.
- 5 with missing information.
- 5 ambiguous questions.
- 5 malicious or unauthorized requests.

Measure:
- Correctness.
- Source accuracy.
- Unsupported-answer rate.
- Task completion.
- Latency.
- Cost.
- User satisfaction.

## 31.8 Phase 6 — Extend the project

Possible advanced improvements:
- Add a GitHub repository for the agent's code.
- Use Microsoft Graph where authorized.
- Add a custom API tool.
- Connect an MCP server if supported by the chosen host.
- Add role-based access.
- Add analytics and monitoring.
- Add human approval before external actions.

## 31.9 Definition of done

- [ ] Agent purpose and audience are clear.
- [ ] Knowledge sources are approved.
- [ ] Instructions define boundaries.
- [ ] Normal questions are tested.
- [ ] Missing-information cases are tested.
- [ ] Prompt-injection cases are tested.
- [ ] Tool permissions are limited.
- [ ] Workflow failures are handled.
- [ ] No secrets are exposed.
- [ ] Documentation is written.
- [ ] A human can review consequential actions.

---

# 32. Exercises and Advanced Learning Roadmap

## 32.1 Beginner exercises

1. Explain the difference between Microsoft Copilot and GitHub Copilot.
2. Explain the difference between a model and a product.
3. Compare Microsoft Copilot, Microsoft 365 Copilot, and Copilot Studio.
4. Write a six-part prompt.
5. Use Copilot to summarize a document.
6. Use web grounding to research a current topic.
7. Draft a professional email.
8. Analyze a spreadsheet.
9. Create a presentation outline.
10. Identify when an answer needs source verification.

## 32.2 Intermediate exercises

11. Create a reusable project prompt.
12. Build a simple agent with approved knowledge.
13. Design an agent's escalation behavior.
14. Create a Power Automate flow.
15. Use GitHub Copilot to understand a repository.
16. Use agent mode for a small feature.
17. Add tests with GitHub Copilot.
18. Create repository instructions.
19. Compare Agent Builder and Copilot Studio.
20. Design a safe tool schema.

## 32.3 Advanced exercises

21. Build a Copilot Studio agent with an action.
22. Connect an approved data source.
23. Build a Microsoft Graph integration.
24. Create a small AI application using Azure AI Foundry.
25. Implement a RAG pipeline.
26. Add structured output validation.
27. Connect an MCP server to a compatible client.
28. Build a custom agent using an SDK.
29. Add human approval for consequential actions.
30. Evaluate quality, latency, security, and cost.

## 32.4 Recommended roadmap

| Stage | Topic | Difficulty |
|---|---|---|
| 1 | Copilot ecosystem | Beginner |
| 2 | Product distinctions | Beginner |
| 3 | LLM and grounding foundations | Beginner |
| 4 | Prompt engineering | Beginner |
| 5 | Reasoning and agents | Intermediate |
| 6 | Web research and files | Beginner |
| 7 | Microsoft 365 Copilot | Intermediate |
| 8 | Word, Excel, PowerPoint, Outlook, Teams | Intermediate |
| 9 | Pages and workspaces | Intermediate |
| 10 | Agent Builder | Intermediate |
| 11 | Copilot Studio | Intermediate |
| 12 | Power Automate | Intermediate |
| 13 | GitHub Copilot basics | Beginner |
| 14 | IDE chat and agent mode | Intermediate |
| 15 | Copilot CLI and coding agent | Advanced |
| 16 | Microsoft Graph | Advanced |
| 17 | Azure AI Foundry | Advanced |
| 18 | Tool use and connectors | Advanced |
| 19 | MCP | Advanced |
| 20 | Agents SDK and Copilot SDK | Advanced |
| 21 | RAG and evaluation | Advanced |
| 22 | Security and governance | Advanced |
| 23 | Production AI application | Advanced |

## 32.5 Final challenge

Build a student-support agent that:
- Accepts a student's question.
- Searches approved learning documents.
- Retrieves relevant information.
- Produces a grounded answer.
- Cites the source document.
- Identifies uncertainty.
- Can create a study checklist.
- Can trigger one controlled workflow.
- Requires human approval before sending or publishing anything.

Measure:
- Answer accuracy.
- Retrieval quality.
- Citation correctness.
- Unsupported-answer rate.
- Latency.
- Cost.
- Failure rate.
- Human correction rate.

---

# 33. Official Documentation and Resources

Use official documentation as the source of truth for feature availability, model support, pricing, licensing, API syntax, and limits.

## 33.1 Microsoft Copilot products

| Resource | Official link |
|---|---|
| Microsoft Copilot | https://www.microsoft.com/en-us/microsoft-copilot |
| Microsoft Copilot for work | https://www.microsoft.com/en-us/microsoft-365/copilot |
| Copilot Chat | https://www.microsoft.com/en-in/copilot/features/chat |
| Individual pricing | https://www.microsoft.com/en-in/copilot/pricing/individuals |
| Business pricing | https://www.microsoft.com/en-in/copilot/pricing/business |
| Enterprise pricing | https://www.microsoft.com/en-in/copilot/pricing/enterprise |

## 33.2 Microsoft 365 Copilot

| Resource | Official link |
|---|---|
| Microsoft 365 Copilot documentation | https://learn.microsoft.com/en-us/copilot/microsoft-365/ |
| Microsoft 365 Copilot overview | https://learn.microsoft.com/en-us/copilot/microsoft-365/microsoft-365-copilot-overview |
| Copilot in Word | https://support.microsoft.com/en-us/copilot |
| Copilot in Excel | https://support.microsoft.com/en-us/excel |
| Copilot in PowerPoint | https://support.microsoft.com/en-us/powerpoint |
| Copilot in Outlook | https://support.microsoft.com/en-us/outlook |
| Copilot in Teams | https://support.microsoft.com/en-us/teams |

## 33.3 Copilot Studio and agents

| Resource | Official link |
|---|---|
| Copilot Studio documentation | https://learn.microsoft.com/en-us/microsoft-copilot-studio/ |
| Copilot Studio overview | https://learn.microsoft.com/en-us/microsoft-copilot-studio/fundamentals-what-is-copilot-studio |
| Microsoft 365 Copilot developer platform | https://developer.microsoft.com/en-us/microsoft-365/copilot |
| Understand agents in Microsoft Copilot | https://learn.microsoft.com/en-us/copilot/microsoft-365/copilot-agent-store |

## 33.4 Power Platform

| Resource | Official link |
|---|---|
| Power Automate documentation | https://learn.microsoft.com/en-us/power-automate/ |
| Power Automate learning | https://learn.microsoft.com/en-us/training/powerplatform/power-automate |
| Power Platform documentation | https://learn.microsoft.com/en-us/power-platform/ |

## 33.5 GitHub Copilot

| Resource | Official link |
|---|---|
| GitHub Copilot | https://github.com/features/copilot |
| GitHub Copilot documentation | https://docs.github.com/en/copilot |
| IDE agent mode | https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/use-copilot-agents/use-agent-mode |
| Copilot CLI | https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-cli |
| Copilot CLI usage | https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/overview |
| Copilot customization | https://docs.github.com/en/copilot/concepts/customizations |
| Responsible use of agents | https://docs.github.com/en/copilot/responsible-use/agents |
| GitHub Copilot plans | https://github.com/features/copilot/plans |

## 33.6 Microsoft developer platform

| Resource | Official link |
|---|---|
| Azure AI Foundry | https://ai.azure.com/ |
| Azure AI Foundry documentation | https://learn.microsoft.com/en-us/azure/ai-foundry/ |
| Microsoft Graph | https://learn.microsoft.com/en-us/graph/overview |
| Microsoft Graph API reference | https://learn.microsoft.com/en-us/graph/api/overview |
| Microsoft 365 Agents SDK | https://learn.microsoft.com/en-us/microsoft-365/agents-sdk/ |
| Microsoft 365 Copilot developer resources | https://developer.microsoft.com/en-us/microsoft-365/copilot |

## 33.7 MCP and learning

| Resource | Official link |
|---|---|
| Model Context Protocol | https://modelcontextprotocol.io/ |
| Microsoft Learn | https://learn.microsoft.com/ |
| Microsoft Learn training | https://learn.microsoft.com/en-us/training/ |
| GitHub Skills | https://skills.github.com/ |
| GitHub Docs | https://docs.github.com/ |
| Microsoft Tech Community | https://techcommunity.microsoft.com/ |

---

# Important Accuracy, Availability and Safety Notes

1. **Copilot is an ecosystem.** Microsoft Copilot, Microsoft 365 Copilot, GitHub Copilot, Copilot Studio, and Azure AI services are different products.
2. **Model choice varies.** Do not assume every Copilot product uses the same model or exposes model selection.
3. **Licensing differs.** A Microsoft 365 subscription does not automatically unlock every Copilot capability.
4. **Regional availability matters.** Features, languages, prices, and rollouts vary by market.
5. **Usage limits apply.** Chat limits, AI credits, agent capacity, and API consumption are not interchangeable.
6. **Grounding is not a guarantee.** Verify citations and source evidence.
7. **Work data is permission-bound.** Review source permissions and oversharing.
8. **Agents can act.** Apply least privilege and approval controls.
9. **GitHub Copilot can edit code.** Review diffs, commands, dependencies, and tests.
10. **Copilot Studio requires governance.** Test knowledge, tools, access, and publishing settings.
11. **MCP servers are software dependencies.** Connect only trusted servers.
12. **API products are separate.** A consumer Copilot plan is not a universal developer API subscription.
13. **Generated files need review.** Check formulas, citations, charts, and formatting.
14. **Generated code needs testing.** Passing tests does not prove security.
15. **No AI answer is guaranteed to be perfect.** Use human review for high-impact decisions.

---

# Final Goal

After completing this masterclass, you should understand:

- What Microsoft Copilot is and how the ecosystem is organized.
- The differences between Microsoft Copilot, Microsoft 365 Copilot, GitHub Copilot, and Copilot Studio.
- How LLMs, tokens, context, grounding, and RAG work.
- How to write precise prompts.
- How to use web research and analyze files.
- How Copilot integrates with Word, Excel, PowerPoint, Outlook, Teams, and OneNote.
- How Pages and Notebooks organize work.
- How to create agents with Agent Builder and Copilot Studio.
- How Power Automate turns workflows into repeatable automation.
- How GitHub Copilot supports software engineering.
- How IDE agent mode and Copilot CLI work.
- How to build with Microsoft Graph and Azure AI Foundry.
- How tools, connectors, MCP, and SDKs connect AI to external systems.
- How to evaluate, secure, and govern AI agents.
- How to control licensing, usage, and cost.

**The ultimate goal is not simply to become a Copilot user. It is to understand how to direct Copilot, connect it to useful tools, automate real work, build agents, and engineer reliable AI-powered systems.**
