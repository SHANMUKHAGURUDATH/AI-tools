# Claude Masterclass — Complete Technical Deep Dive By Panangipalli Shanmukha GuruDath

> **A practical and technical guide to Anthropic's Claude ecosystem: Claude models, the Claude app, research, projects, memory, Artifacts, Skills, Connectors, Claude Code, Cowork, browser and computer use, MCP, the Claude API, and enterprise deployment.**

- **Research snapshot:** 20 December 2026
- **Level:** Beginner → Intermediate → Advanced → Developer
- **Format:** Markdown, suitable for GitHub
- **Goal:** Learn to use Claude effectively, understand how its products fit together, and build applications and agentic workflows with Claude.

> **Accuracy and scope note:** Anthropic changes model names, product packaging, prices, usage limits, regional availability, and beta features. This guide distinguishes the consumer Claude app from Claude Code, the Claude API, and cloud-provider offerings. The model and plan information below reflects the official documentation consulted for the research snapshot date. Always check the linked official pages before making purchasing, architecture, or deployment decisions.

---

# Table of Contents

1. [What Is Claude?](#1-what-is-claude)
2. [The Claude Ecosystem](#2-the-claude-ecosystem)
3. [Claude Models and Model Selection](#3-claude-models-and-model-selection)
4. [How Claude Works: Technical Foundations](#4-how-claude-works-technical-foundations)
5. [Prompt Engineering for Claude](#5-prompt-engineering-for-claude)
6. [Extended Thinking, Adaptive Thinking and Effort](#6-extended-thinking-adaptive-thinking-and-effort)
7. [Context Windows, Tokens and Long-Context Work](#7-context-windows-tokens-and-long-context-work)
8. [Memory and Chat Search](#8-memory-and-chat-search)
9. [Web Search and Research](#9-web-search-and-research)
10. [Projects and Project Knowledge](#10-projects-and-project-knowledge)
11. [File Uploads and Document Analysis](#11-file-uploads-and-document-analysis)
12. [Code Execution, Data Analysis and File Creation](#12-code-execution-data-analysis-and-file-creation)
13. [Artifacts: Documents, Apps and Interactive Outputs](#13-artifacts-documents-apps-and-interactive-outputs)
14. [Claude Skills](#14-claude-skills)
15. [Connectors and Integrations](#15-connectors-and-integrations)
16. [Claude in Google Workspace and Microsoft 365](#16-claude-in-google-workspace-and-microsoft-365)
17. [Claude Cowork and Agentic Knowledge Work](#17-claude-cowork-and-agentic-knowledge-work)
18. [Claude Code: AI Software Engineering](#18-claude-code-ai-software-engineering)
19. [Claude in Chrome and Computer Use](#19-claude-in-chrome-and-computer-use)
20. [Voice and Multimodal Capabilities](#20-voice-and-multimodal-capabilities)
21. [Claude API: Build with Claude](#21-claude-api-build-with-claude)
22. [Tool Use and Function Calling](#22-tool-use-and-function-calling)
23. [Model Context Protocol (MCP)](#23-model-context-protocol-mcp)
24. [Agent SDK, Managed Agents and Long-Running Workflows](#24-agent-sdk-managed-agents-and-long-running-workflows)
25. [Prompt Caching, Batch Processing and Cost Optimization](#25-prompt-caching-batch-processing-and-cost-optimization)
26. [Structured Outputs, Citations and Retrieval](#26-structured-outputs-citations-and-retrieval)
27. [Security, Privacy and Responsible Use](#27-security-privacy-and-responsible-use)
28. [Claude Plans: Free, Pro, Max, Team and Enterprise](#28-claude-plans-free-pro-max-team-and-enterprise)
29. [Claude vs Claude Code vs API vs Cowork](#29-claude-vs-claude-code-vs-api-vs-cowork)
30. [Hands-On Project: Build a Claude-Powered Learning Assistant](#30-hands-on-project-build-a-claude-powered-learning-assistant)
31. [Exercises and Advanced Learning Roadmap](#31-exercises-and-advanced-learning-roadmap)
32. [Official Documentation and Resources](#32-official-documentation-and-resources)

---

# 1. What Is Claude?

## 1.1 Definition

**Claude** is a family of large language models (LLMs) and AI products developed by **Anthropic**.

Claude can understand and generate language, analyse supported images and documents, write and explain code, use tools, and participate in multi-step workflows. Depending on the product and model, it can help with:

- Writing, editing and summarization
- Research and source synthesis
- Software engineering
- Document and spreadsheet analysis
- Presentations and visual artifacts
- Data analysis and code execution
- Connected applications and enterprise knowledge
- Tool-using AI agents
- Browser and computer workflows
- API-based AI application development

Claude is not one single model or one single interface. The name is used for the model family and the product ecosystem.

## 1.2 Who develops Claude?

Anthropic is an AI research and product company. Its published approach to AI development emphasizes model capability, reliability, safety research and responsible deployment.

Claude models are trained using machine-learning methods. Anthropic describes its safety approach through research and methods including **Constitutional AI**. This is an important part of Anthropic's public research, but it does not mean that Claude is always correct, unbiased, or immune to harmful output.

Official overview: https://www.anthropic.com/

## 1.3 Three terms you must distinguish

| Term | Meaning | Example |
|---|---|---|
| Model | The trained AI system that generates responses | Claude Opus 5.5 |
| Product | An application that people use | Claude web app |
| Platform / API | Developer infrastructure for building software | Claude API |

A model can be available through multiple products and cloud providers, but the interface, model identifier, available tools, quotas, and data controls can differ.

## 1.4 Why Claude is useful

Claude is particularly useful when a task requires careful reading, long-form writing, codebase understanding, structured analysis, or repeated work across documents and tools.

Examples:

- Turn a long technical PDF into a study guide.
- Review a software repository and propose a safe refactor.
- Compare multiple contracts and identify differences for human review.
- Create an Excel workbook from supplied data.
- Build an interactive calculator as an Artifact.
- Research a topic using web search and connected sources.
- Delegate a multi-step coding task to Claude Code.
- Connect business tools through approved Connectors or MCP.

## 1.5 What Claude cannot guarantee

- A fluent answer is not proof of correctness.
- A citation does not automatically prove that the cited source supports the whole sentence.
- A generated program is not automatically secure or production-ready.
- A tool-using agent may misunderstand a goal or make a wrong intermediate decision.
- Long context does not guarantee perfect recall.
- Model output should not replace professional judgement in high-impact situations.

---

# 2. The Claude Ecosystem

Claude is a collection of products and developer capabilities. Understanding the boundaries between them is essential.

## 2.1 Main products

| Product | What it is used for |
|---|---|
| Claude app | General AI assistant on web, desktop and mobile |
| Claude Projects | Persistent workspaces with project instructions and knowledge |
| Claude Research | Multi-step research using web search and connected sources |
| Claude Artifacts | Standalone documents, code, designs, dashboards and interactive tools |
| Claude Skills | Reusable instructions, scripts and resources for specialized work |
| Connectors | Connections to external apps, services and data |
| Claude Cowork | Agentic execution for multi-step knowledge work |
| Claude Code | Agentic coding in terminals, IDEs, desktop and supported remote sessions |
| Claude in Chrome | Browser-based assistance and website interaction |
| Claude API | Programmatic model access |
| Claude Agent SDK | Building agentic applications using Claude Code's agent infrastructure |
| Model Context Protocol | Open protocol for connecting AI clients to tools and data |
| Claude Platform | Developer documentation, API and platform capabilities |

Product availability is plan-, region-, device- and organization-dependent.

## 2.2 Conceptual architecture

```text
                         USER / DEVELOPER
                                |
             +------------------+------------------+
             |                  |                  |
             v                  v                  v
        CLAUDE APP          DEVELOPER TOOLS      ENTERPRISE
             |                  |                  |
       +-----+------+       +---+------+       +---+------+
       |     |      |       |          |       |          |
       v     v      v       v          v       v          v
     Chat  Projects Cowork Claude API Claude Code Connectors Governance
       |     |      |       |          |       |          |
       +-----+------+-------+----------+-------+----------+
                                |
                                v
                         CLAUDE MODELS
                                |
                 +--------------+--------------+
                 |              |              |
                 v              v              v
               Text           Vision        Tool use
                 |              |              |
                 +--------------+--------------+
                                |
                                v
                      External tools / data
                                |
                                v
                       Verified application
                           or user output
```

This is a conceptual map, not Anthropic's internal system architecture.

## 2.3 Four layers to understand

1. **Model layer:** The Claude model interprets input and generates output.
2. **Application layer:** Claude app, Claude Code, Cowork or your own software provides the user experience.
3. **Tool layer:** Search, code execution, connectors, MCP servers and computer tools extend what the model can do.
4. **Governance layer:** Permissions, authentication, policies, logging, safety checks and human review constrain actions.

A model alone does not automatically have access to your files, browser, email, terminal or business systems. Access comes from the product and tools that are explicitly available and authorized.

---

# 3. Claude Models and Model Selection

## 3.1 What is a Claude model?

A Claude model is a trained neural network that processes a request and generates an output. Models differ in capability, speed, cost, context size, output limits and supported features.

Anthropic uses model families and model identifiers. Model names and IDs are versioned, and older models can be retired.

## 3.2 Model lineup in the research snapshot

The official Claude Platform model catalogue consulted for **20 December 2026** lists the following latest generally available models:

| Model | Best-fit workload in official guidance | Relative latency | Context window | Maximum output |
|---|---|---:|---:|---:|
| Claude Fable 5.2 | Demanding reasoning and long-horizon agentic work | Moderate | 1M tokens | 128K tokens |
| Claude Opus 5.5 | Long-running agentic coding and knowledge work | Moderate | 1M tokens | 128K tokens |
| Claude Sonnet 5.5 | Strong balance of speed and intelligence; scoped coding and enterprise work | Fast | 1M tokens | 128K tokens |
| Claude Haiku 5.5 | High-volume, latency-sensitive classification, extraction and routing | Fastest | 1M tokens | 128K tokens |

These are API model catalogue specifications, not a promise that every model or limit appears in every Claude app plan.

### API model IDs in the current catalogue

```text
claude-fable-5-2
claude-opus-5-5
claude-sonnet-5-5
claude-haiku-5-5
```

Use the current model catalogue rather than copying model IDs from old tutorials.

Official model catalogue: https://platform.claude.com/docs/en/models/overview

## 3.3 How to select a model

Choose based on the workload, not on the most impressive name.

| Task | Sensible starting choice |
|---|---|
| Simple classification at high volume | Haiku |
| Extraction and routing | Haiku |
| Everyday coding and content tasks | Sonnet |
| Well-scoped software engineering | Sonnet |
| Complex repository work | Opus |
| Long-running agentic coding | Opus |
| Difficult reasoning after evaluation | Fable |
| High-stakes or specialized work | Benchmark candidates against task-specific tests; require human review |

Anthropic recommends testing model choices against the actual task. A smaller model that passes your evaluations can be a better production choice than a larger, slower and more expensive model.

## 3.4 Model selection is not only about intelligence

Consider:

- Quality on your specific task
- Response latency
- Input and output token cost
- Context window requirements
- Tool compatibility
- Reliability
- Rate limits
- Data handling requirements
- Deployment environment

## 3.5 Model IDs and snapshots

An API model ID identifies the model used by a request. Some identifiers are aliases; others can be pinned snapshots.

For reproducible applications:

1. Record the model ID.
2. Record the API version and relevant headers.
3. Keep prompt and tool definitions under version control.
4. Run evaluations before model upgrades.
5. Read migration guides before switching.
6. Monitor latency, quality, refusals and cost.

## 3.6 Limitations

- Model availability differs between Claude app, API and cloud providers.
- The model catalogue changes.
- Model performance varies by task.
- A larger model can still hallucinate.
- Context and output limits are not the same thing.
- API pricing does not describe a Claude subscription's usage limits.

---

# 4. How Claude Works: Technical Foundations

## 4.1 Large Language Models

A Large Language Model is a neural network trained to process and generate sequences of tokens.

At a simplified level:

```text
User input
    |
    v
Tokenization
    |
    v
Neural network processing
    |
    v
Next-token probability distribution
    |
    v
Token selection / decoding
    |
    v
Generated output
```

This diagram is a high-level explanation. Real systems include additional training, inference, safety, routing and product layers.

## 4.2 Tokens

A token is a unit of text or other model input representation. A token can be a word, part of a word, punctuation or another unit.

Token counts affect:

- Input limits
- Output limits
- API cost
- Context capacity
- Prompt caching
- Batch processing

Do not assume one token equals one word.

## 4.3 Transformers and attention

Modern Claude models are based on transformer-style neural network research. Attention mechanisms help the model relate information across a sequence.

A simplified conceptual expression for attention is:

\[
Attention(Q,K,V) =
softmax\left(\frac{QK^T}{\sqrt{d_k}}\right)V
\]

Where:

- \(Q\) = queries
- \(K\) = keys
- \(V\) = values
- \(d_k\) = key dimension

This equation explains a general transformer attention mechanism; it is not a disclosure of Claude's complete architecture.

## 4.4 Training and inference

| Stage | Meaning |
|---|---|
| Pretraining | Learning statistical patterns from large training data |
| Post-training | Refining model behaviour and task performance |
| Inference | Running the trained model to produce an output |
| Tool orchestration | Connecting model decisions to external tools |
| Evaluation | Measuring performance on defined tasks |

## 4.5 Constitutional AI

Anthropic has published research on Constitutional AI. At a high level, this approach uses principles or a "constitution" to guide model critique and revision during training.

Important distinction:

- Constitutional AI is a training and alignment approach.
- It is not a guarantee that every Claude answer follows every principle perfectly.
- It does not eliminate hallucinations, prompt injection, bias or misuse.

Read Anthropic's research: https://www.anthropic.com/research/constitutional-ai-harmlessness-from-ai-feedback

## 4.6 Multimodal processing

Claude models support text and image input in the current model catalogue. Product-specific experiences may support additional media or voice workflows.

A multimodal model can reason over more than plain text, but supported input formats and capabilities depend on the model and product.

---

# 5. Prompt Engineering for Claude

## 5.1 What is prompt engineering?

Prompt engineering is the practice of designing instructions, context and output constraints so that a model produces a more useful response.

Claude performs better when a request clearly states:

- The task
- Relevant context
- Source material
- Constraints
- Desired output
- Success criteria

## 5.2 The six-part prompt framework

| Part | What to specify |
|---|---|
| Role | The perspective or expertise Claude should adopt |
| Goal | What outcome is required |
| Context | Background information and audience |
| Inputs | Files, data, links or examples |
| Constraints | What Claude must or must not do |
| Output | Format, length and quality criteria |

## 5.3 Weak prompt

```text
Teach me JavaScript.
```

## 5.4 Strong prompt

```text
ROLE:
Act as a senior JavaScript instructor.

GOAL:
Teach me JavaScript from beginner to intermediate level.

CONTEXT:
I know basic HTML and CSS.

CONSTRAINTS:
- Explain technical terms.
- Teach one concept at a time.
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

## 5.5 XML-style prompt structure

Claude documentation often uses XML tags to make prompt sections explicit. XML-style tags are a prompting convention, not a special programming language requirement.

```xml
<role>
You are a senior software engineer and patient teacher.
</role>

<context>
The learner knows basic Python but is new to APIs.
</context>

<task>
Explain REST APIs and build a small example.
</task>

<constraints>
Use beginner-friendly explanations.
Do not invent API responses.
</constraints>

<output_format>
Return:
1. Explanation
2. Diagram
3. Python example
4. Exercise
</output_format>
```

Use tags consistently and ensure the content between them is clear.

## 5.6 Few-shot prompting

Few-shot prompting supplies examples of the desired input and output.

```text
Classify support messages as BILLING, TECHNICAL, or OTHER.

Example:
Input: "I was charged twice."
Output: BILLING

Example:
Input: "The app crashes when I log in."
Output: TECHNICAL

Now classify:
Input: "Where can I change my profile photo?"
Output:
```

Examples help demonstrate the expected pattern, but they do not guarantee correct classification.

## 5.7 Prompting with files

```text
Use the uploaded report as the primary source.

Extract:
- Main findings
- Supporting evidence
- Important numbers
- Limitations
- Recommendations made by the author

For every finding, identify the relevant page or section if available.
If the source does not support a claim, say so.
Separate your own interpretation from the author's statements.
```

## 5.8 Prompting for code review

```text
Review this code as a senior engineer.

Check:
1. Correctness
2. Security
3. Performance
4. Maintainability
5. Error handling
6. Test coverage

For each issue:
- Give file and line reference where possible.
- Explain impact.
- Propose a minimal fix.
- State whether you verified the fix.

Do not claim that tests passed unless you actually ran them.
```

## 5.9 Prompting principles

- Put critical instructions clearly and early.
- Separate data from instructions.
- Give examples when output consistency matters.
- State what to do when information is missing.
- Ask for citations when using external sources.
- Require a validation step for important outputs.
- Avoid contradictory requirements.
- Break very large tasks into stages.

---

# 6. Extended Thinking, Adaptive Thinking and Effort

## 6.1 What is model thinking?

Some Claude models support reasoning-oriented processing that allocates additional computation to difficult tasks.

In the API, Anthropic has exposed thinking controls and, in newer models, adaptive thinking behaviour. Names and exact parameters are model-version-specific.

## 6.2 Adaptive thinking

Adaptive thinking allows supported models to decide how much reasoning effort to use for a request, within the configured controls.

The current model catalogue marks adaptive thinking as supported across its latest model lineup; Fable and Opus list adaptive thinking as always on, while Sonnet and Haiku list adaptive thinking.

Check the model-specific documentation for exact behaviour.

## 6.3 Effort levels

The API's effort settings provide a way to trade off reasoning depth, speed and cost for supported models.

The available values and defaults can vary by model and API version. Do not copy an effort value from one model's example into another without checking the model reference.

## 6.4 When to use deeper reasoning

Use more reasoning effort for:

- Multi-step logic
- Complex software architecture
- Difficult debugging
- Long-horizon planning
- Scientific analysis
- Ambiguous requirements
- Large codebase changes

Use lower effort or a faster model for:

- Simple extraction
- Straightforward rewriting
- Classification
- Routing
- Short factual transformations

## 6.5 Important limitation

A model's internal reasoning is not a proof. Evaluate the final result, use tools where appropriate, and independently verify high-impact claims.

Official documentation: https://platform.claude.com/docs/en/build-with-claude/adaptive-thinking

---

# 7. Context Windows, Tokens and Long-Context Work

## 7.1 What is a context window?

A context window is the amount of input and conversation context a model can process for a request.

It can include:

- System instructions
- Developer instructions
- Conversation history
- User messages
- Documents
- Tool definitions
- Tool results
- Other supported input

The maximum output limit is separate from the context window.

## 7.2 Current API model context

The official model catalogue consulted on 20 December 2026 lists a **1-million-token context window** for Claude Fable 5.2, Opus 5.5, Sonnet 5.5 and Haiku 5.5.

This is an API model specification. Do not assume that every consumer app chat, plan, feature or file upload exposes the entire model context capacity.

## 7.3 Why long context is useful

- Large code repositories
- Long reports
- Multiple documents
- Extensive technical specifications
- Long conversations
- Research collections
- Large sets of examples

## 7.4 Long context does not mean perfect memory

A large context window means more information can be supplied to a request. It does not guarantee:

- Perfect recall of every detail
- Equal attention to all parts
- Correct interpretation of every table
- Permanent memory across unrelated chats
- Accurate reasoning over every page

## 7.5 Context management techniques

1. Remove irrelevant content.
2. Keep source files organized.
3. Summarize stable decisions.
4. Use Projects for related work.
5. Use citations and page references.
6. Split unrelated tasks into separate contexts.
7. Use retrieval for large collections.
8. Verify critical details against the original source.

---

# 8. Memory and Chat Search

## 8.1 What is Claude memory?

Claude memory is a personalization capability that can save relevant context from conversations and use it in future conversations, subject to settings and plan support.

According to the official Help Center at the research snapshot date:

- Memory is on by default for Free, Pro, Max and Ultra plans on supported web, desktop and mobile apps.
- Team and Enterprise availability is controlled by organization settings and rollout conditions.
- Claude can save information as individual topics.
- Users can review and edit saved memory in Settings.
- Project memory is separate for each project.
- Cloud Cowork and chat can share memory in supported workflows; local Cowork sessions do not use the same memory behaviour.

Availability can change; consult the current Help Center.

## 8.2 Memory versus chat search

| Memory | Chat search |
|---|---|
| Saves selected context and preferences | Finds relevant details in previous conversations |
| Helps personalize later work | Retrieves past discussion details |
| Can be reviewed and edited in settings | Uses search over previous chats |
| Not a complete transcript | Not a permanent knowledge database |

Chat search on paid plans uses retrieval-augmented generation (RAG) to find relevant past conversations.

## 8.3 Project memory

Each Project can have its own memory. Claude can use the project's context while working in that Project. It does not automatically mean all projects share their private project-specific memory.

## 8.4 Example

You tell Claude:

```text
Remember that I am learning backend development.
I prefer Python examples and beginner-friendly explanations.
I use Windows for development.
```

Later:

```text
Suggest a beginner project to learn authentication APIs.
```

If memory is enabled and the context is relevant, Claude can use the saved preferences.

## 8.5 Privacy and control

- Review what memory contains.
- Turn memory off if you do not want it used.
- Use a chat/task with memory disabled when supported.
- Do not store secrets such as passwords or API keys.
- Understand organization controls on managed plans.
- Deleting a chat and managing memory are distinct controls.

Official guide: https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context

---

# 9. Web Search and Research

## 9.1 Web search

Claude can use supported web search tools to retrieve current information and provide source links or citations.

Web search must be enabled in the product or provided as a tool in the API environment.

## 9.2 Research

Claude Research is a multi-step research experience. Instead of performing only one search, Claude can conduct multiple searches, follow leads and investigate sub-questions based on what it discovers.

The official Help Center describes Research as available on paid plans (Pro, Max, Ultra, Team and Enterprise) through supported Claude web, desktop and mobile experiences. Web search must be enabled.

On mobile, the current Research workflow may search the web without using connectors; start Research on web or desktop when connected sources are needed.

## 9.3 Search versus Research

| Web search in chat | Research |
|---|---|
| Good for targeted questions | Good for broad investigations |
| Often a shorter search-and-answer workflow | Performs multiple searches that build on findings |
| Useful for current facts | Useful for comparing and synthesizing sources |
| Can provide source links | Produces a more developed research response |

## 9.4 Research workflow

```text
Research question
       |
       v
Break into sub-questions
       |
       v
Search the web and enabled sources
       |
       v
Inspect relevant results
       |
       v
Identify gaps and follow-up questions
       |
       v
Synthesize findings
       |
       v
Cite sources and report uncertainty
```

## 9.5 Example research prompt

```text
Research the AI coding assistant market.

Investigate:
1. Main products.
2. Supported IDEs and terminals.
3. Agentic coding capabilities.
4. Pricing and plan restrictions.
5. API and enterprise options.
6. Security and privacy controls.
7. Strengths and limitations.

Prioritize official documentation.
Use recent sources.
Cite claims.
Separate confirmed facts from your interpretation.
Include the date each price or plan was checked.
```

## 9.6 Source evaluation

Check:

- Is the source official?
- Is it current?
- Does it directly support the claim?
- Is the information a marketing claim or a technical specification?
- Does another independent source corroborate it?
- Is a cited page accessible and relevant?

## 9.7 Limitations

- Search results can be incomplete.
- Some sites block automated access.
- Sources can be outdated or biased.
- A citation may not support the exact sentence.
- Research output still needs human review.

Official guide: https://support.claude.com/en/articles/11088861-use-research-on-claude

---

# 10. Projects and Project Knowledge

## 10.1 What are Projects?

Claude Projects are workspaces for organizing related conversations and supplying persistent project context.

A Project can include:
- Project instructions
- Uploaded knowledge files
- Related chats
- Project-specific context and memory, where supported

Projects are useful when a task continues over time and requires consistent context.

## 10.2 Example project

Create a Project named:

`Full-Stack Development`

Add:
- Project instructions
- Your course syllabus
- Technical notes
- API documentation
- Existing project specifications
- Coding conventions

Then ask Claude to work within that context.

## 10.3 Project instructions example

```text
You are my full-stack development mentor.

Project rules:
- Use Python for backend examples.
- Explain database design before writing queries.
- Prefer secure defaults.
- Explain every important dependency.
- Do not invent undocumented API behaviour.
- Use uploaded project documentation as the primary source.
- Distinguish recommendations from requirements.
```

## 10.4 Projects versus memory

| Projects | Account memory |
|---|---|
| Organized around a specific body of work | Personal context across supported chats |
| Contains project instructions and knowledge | Contains relevant saved preferences and context |
| Useful for sustained work | Useful for personalization |
| Project-specific context can be isolated | Account memory can be used across eligible chats |

## 10.5 Limitations

- Project file and usage limits vary by plan.
- Uploaded material may require refresh when source files change.
- A Project is not a relational database.
- Claude can still misread source documents.
- Keep sensitive or confidential material within approved organizational policies.

Official starting point: https://support.claude.com/

---

# 11. File Uploads and Document Analysis

## 11.1 What can Claude do with files?

Claude can work with supported documents, spreadsheets, presentations, images, text, code and other file types.

The exact supported formats and file-size limits depend on the app, API, plan and current documentation.

Common file categories include:

- PDF
- DOCX and other supported Word documents
- XLSX and supported spreadsheet formats
- PPTX presentations
- CSV and TSV
- TXT and Markdown
- JSON, XML, YAML and configuration files
- Images such as PNG, JPEG and WebP
- Jupyter notebooks
- Source code files

## 11.2 Document workflows

Claude can help:
1. Summarize a document.
2. Extract defined fields.
3. Compare two or more files.
4. Identify inconsistencies.
5. Generate study notes.
6. Explain technical sections.
7. Draft questions from a report.
8. Create a new file based on source material.

## 11.3 Example: PDF analysis

```text
Analyze the uploaded PDF.

Return:
1. Document purpose.
2. Table of contents.
3. Main sections.
4. Important definitions.
5. Key numbers and formulas.
6. Conclusions.
7. Limitations.
8. Questions for further study.

Use the document as the source.
If page numbers are available, cite them.
Do not fill missing information with guesses.
```

## 11.4 Example: compare contracts

```text
Compare the two uploaded documents.

Create a table with:
- Clause or topic
- Document A wording summary
- Document B wording summary
- Material difference
- Questions for a qualified reviewer

Do not provide a legal conclusion.
Quote only short relevant excerpts.
Identify missing or ambiguous sections.
```

## 11.5 Technical considerations

- PDFs can contain selectable text or scanned images.
- Tables can be difficult to parse.
- OCR may misread numbers and symbols.
- Very large files can encounter product limits.
- API file handling differs from app uploads.
- Always verify critical figures against the original file.

---

# 12. Code Execution, Data Analysis and File Creation

## 12.1 Code execution

Claude can use supported code-execution capabilities to perform calculations, analyse data and create files.

In Claude app, file creation and code execution can be enabled through the relevant Settings > Capabilities control, depending on plan and organization settings.

## 12.2 What can it create?

Anthropic's current Help Center documents creation and editing of files such as:

- Excel workbooks
- PowerPoint presentations
- Word documents
- PDF files

It can also help produce code, charts, structured datasets and other supported outputs.

## 12.3 Data-analysis workflows

- Clean a dataset
- Calculate descriptive statistics
- Group and aggregate data
- Find anomalies
- Create charts
- Generate spreadsheet formulas
- Explain a statistical method
- Prepare a report

## 12.4 Example

```text
Analyze the uploaded sales CSV.

Calculate:
1. Total revenue.
2. Average order value.
3. Revenue by month.
4. Revenue by product.
5. Top five products.
6. Missing values.
7. Duplicate records.

Create an Excel workbook containing:
- Cleaned data
- Summary tables
- Charts
- Methodology notes

Do not silently remove records.
Explain any data-cleaning decisions.
```

## 12.5 Code execution is not the same as code generation

| Code generation | Code execution |
|---|---|
| Claude writes code as text | A supported environment runs code |
| Output may be untested | Execution can produce results or errors |
| User runs the code separately | The tool runs it in its managed environment |
| No proof of execution | Tool result can provide execution evidence |

## 12.6 Limitations

- Execution environments have resource and network restrictions.
- Some packages or operations may not be available.
- Generated calculations can still be wrong.
- Do not treat a chart as proof that the data is correct.
- Check formulas, assumptions and source records.
- Sensitive data must be handled under the relevant policy.

Official guide: https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude

---

# 13. Artifacts: Documents, Apps and Interactive Outputs

## 13.1 What are Artifacts?

An Artifact is a substantial, self-contained output created by Claude that is useful beyond the immediate chat.

Examples:
- A document
- A presentation
- A design
- A dashboard
- A diagram
- A web page
- A small interactive application
- A data visualization
- A prototype

Artifacts can appear beside the conversation, allowing the user to inspect and iterate on the output.

## 13.2 Current Artifact templates

The official Help Center currently documents template experiences including:

- Docs
- Slides
- Design
- Sheets
- Whiteboards
- Data
- Motion

Availability varies by plan and rollout. In the current help page, Data is limited to eligible paid plans and Motion is limited to Team and Enterprise. Sheets and Whiteboards are rolling out. Verify the live matrix before relying on a template.

## 13.3 Example: interactive calculator

```text
Create an interactive monthly budget calculator.

Inputs:
- Monthly income
- Rent
- Food
- Transport
- Utilities
- Savings goal

Outputs:
- Total expenses
- Remaining balance
- Savings percentage
- Simple visual breakdown

Requirements:
- Validate negative values.
- Update results when inputs change.
- Explain the calculation.
- Use a clean responsive layout.
```

## 13.4 Example: dashboard

```text
Create a dashboard from the uploaded CSV.

Include:
- KPI cards
- Monthly trend
- Category breakdown
- Filter controls
- Data table
- Notes about missing values

Use only the uploaded data.
Make assumptions visible.
```

## 13.5 Artifacts versus ordinary responses

| Ordinary chat response | Artifact |
|---|---|
| Mainly conversational | Standalone deliverable |
| May depend on chat context | Can be reused outside the conversation |
| Good for explanations | Good for documents, prototypes and tools |
| Usually text-first | Can be interactive or visual |

## 13.6 Artifacts versus Claude Code

Artifacts are useful for creating and iterating on deliverables in Claude. Claude Code is a development agent that can work with a project repository, terminal and development tools.

A generated Artifact is not automatically a production application with backend security, database persistence, authentication or deployment.

Official guide: https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them

---

# 14. Claude Skills

## 14.1 What are Skills?

Skills are folders of instructions, scripts and resources that Claude can load dynamically to perform specialized tasks more consistently.

Skills can teach Claude a repeatable workflow, such as:
- Creating documents using brand rules
- Analysing data using a defined process
- Preparing meeting notes
- Writing in a specific format
- Applying coding conventions
- Performing domain-specific tasks

## 14.2 Anthropic Skills and custom Skills

| Type | Description |
|---|---|
| Anthropic Skills | Skills created and maintained by Anthropic |
| Custom Skills | Skills created by a user or organization |

Anthropic documents built-in skills for document creation and other supported workflows. Custom Skills can encode organization-specific procedures.

## 14.3 What is inside a Skill?

A Skill may contain:
- A main instruction file
- Additional reference documents
- Scripts
- Templates
- Supporting resources

The exact structure and metadata requirements must follow the current Skills documentation.

## 14.4 Example Skill structure

```text
ai-learning-mentor/
|
+-- SKILL.md
|
+-- references/
|   +-- learning-style.md
|   +-- project-rubric.md
|
+-- templates/
    +-- lesson-template.md
```

Example `SKILL.md`:

```markdown
---
name: ai-learning-mentor
description: Teach AI concepts with structured explanations and practical exercises.
---

# AI Learning Mentor

When teaching a topic:

1. Explain what it is.
2. Explain why it exists.
3. Describe how it works.
4. Give a practical example.
5. Identify limitations.
6. Provide a hands-on exercise.
7. Ask a short quiz.

Use beginner-friendly language without removing technical accuracy.
Clearly distinguish verified product facts from assumptions.
```

The example is illustrative. Validate frontmatter and folder requirements against the current official Skills specification before deployment.

## 14.5 Skills versus system prompts

| System prompt | Skill |
|---|---|
| Instructions supplied in a request or application | Reusable packaged workflow |
| Often applies broadly to a session | Can be loaded when relevant |
| Usually text | Can include instructions, scripts and resources |
| Application-controlled | Can be user- or organization-created |

## 14.6 Skills versus MCP

A Skill teaches Claude how to perform a workflow. MCP provides a protocol for connecting to tools and resources.

They solve different problems and can be used together.

## 14.7 Limitations

- Skills do not retrain the model.
- A Skill cannot guarantee perfect compliance.
- Scripts require appropriate execution permissions.
- Skill availability differs across Claude products.
- Review third-party Skills before installing or running them.

Official guide: https://support.claude.com/en/articles/12512176-what-are-skills

---

# 15. Connectors and Integrations

## 15.1 What are Connectors?

Connectors allow Claude to access supported external applications and services. Depending on the connector, Claude may retrieve information or perform actions.

Examples of connected services include:
- Google Drive
- Gmail
- Google Calendar
- Slack
- Linear
- GitHub
- Other supported business tools and data systems

The exact connector directory changes over time.

## 15.2 Read and write permissions

A connector may support:
- Read-only access
- Search
- File retrieval
- Creating records
- Updating records
- Sending messages
- Other service-specific actions

Never assume that every connector supports every action.

## 15.3 Permissions model

Claude inherits permissions from the connected service for many connectors. If a user cannot access a particular file or record in the source service, the connector should not grant access to it merely because Claude is connected.

Custom connectors using shared credentials require extra care because those credentials may have broader access.

## 15.4 Example

```text
Use my connected project-management tool.

1. Find open tasks assigned to me.
2. Group them by project.
3. Identify overdue tasks.
4. Draft a prioritized plan.

Do not update or close any task.
```

## 15.5 Connector versus file upload

| File upload | Connector |
|---|---|
| User supplies a file | Claude accesses an authorized service |
| Snapshot of supplied content | Can retrieve current source data |
| User may need to upload again | Connector can query the service again |
| No automatic source-system updates | Some connectors support actions |

## 15.6 Security

- Review permissions before connecting.
- Use least privilege.
- Understand shared credentials.
- Confirm write actions.
- Disconnect unused services.
- Treat retrieved data as untrusted input.
- Follow company data-handling rules.

Official guide: https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities

---

# 16. Claude in Google Workspace and Microsoft 365

## 16.1 Claude with Google Workspace

Supported connectors can let Claude work with Google services such as:
- Gmail
- Google Calendar
- Google Docs
- Google Drive

Depending on the connector and permissions, Claude can search, retrieve, summarize or act on supported data.

## 16.2 Claude with Microsoft 365

Anthropic provides Microsoft 365 integration experiences for eligible plans and organizations. Supported services and capabilities can change, so check the current connector and product documentation.

## 16.3 Example workflow

```text
Prepare a project status report.

Use authorized connected sources:
- Find relevant project emails.
- Review project documents.
- Find upcoming calendar milestones.
- Identify decisions and unresolved issues.
- Draft a report with source references.

Do not send the report or change any source records.
```

## 16.4 Claude inside existing apps

Anthropic also offers extensions and integrations that bring Claude into other work environments. For example, Claude in Chrome supports browser workflows, and Microsoft 365 integrations provide supported ways to work with Microsoft productivity data.

## 16.5 Important distinction

A connector is not necessarily the same as a native embedded assistant inside the source application. Check the product page for the exact user experience and supported operations.

---

# 17. Claude Cowork and Agentic Knowledge Work

## 17.1 What is Claude Cowork?

Claude Cowork brings agentic capabilities associated with Claude Code to knowledge work beyond software development.

It is designed for tasks that involve multiple steps, files, browser actions and connected tools, without requiring the user to operate a terminal.

The current Claude product experience integrates Cowork and chat in supported accounts. The product's packaging and interface have evolved; consult the latest Help Center rather than relying on older standalone Cowork tutorials.

## 17.2 What can Cowork do?

Depending on plan, platform and permissions, Cowork can:
- Work through multi-step tasks
- Use supported browser actions
- Read and create files
- Work with connected services
- Organize information
- Produce documents and other deliverables
- Continue eligible cloud tasks after the user leaves the device
- Allow the user to review and redirect work

## 17.3 Conceptual workflow

```text
User describes outcome
        |
        v
Claude plans steps
        |
        v
Selects available tools
        |
        v
Reads files / browses / uses connectors
        |
        v
Performs intermediate work
        |
        v
Checks results
        |
        v
Creates deliverable
        |
        v
User reviews and approves
```

## 17.4 Cloud and local work

The Cowork Help Center describes cloud sessions running in an isolated environment on Anthropic infrastructure. When local files or the user's browser are needed, the Claude Desktop app can provide the relevant access path.

Local sessions have different properties and may not share every cloud capability, including some memory behaviour.

## 17.5 Example project

```text
Prepare a research-backed project proposal.

1. Read the files in the selected project folder.
2. Identify the project's goals and constraints.
3. Research missing background information.
4. Create a comparison table.
5. Draft a proposal document.
6. Create a presentation outline.
7. List assumptions and unresolved questions.

Do not email, publish or submit anything.
```

## 17.6 Cowork versus Claude Code

| Cowork | Claude Code |
|---|---|
| Knowledge-work tasks | Software engineering tasks |
| Files, browser and business workflows | Repository, terminal and development tools |
| No terminal required for normal use | Terminal-oriented agent workflow |
| Creates work deliverables | Edits and tests codebases |

## 17.7 Safety considerations

- Give access only to necessary folders and services.
- Review file changes.
- Check browser submissions before finalizing.
- Avoid granting broad access to sensitive directories.
- Require approval for irreversible actions.
- Keep backups of important work.

Official guide: https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork

---

# 18. Claude Code: AI Software Engineering

## 18.1 What is Claude Code?

Claude Code is Anthropic's agentic coding tool. It can understand a codebase, plan changes, edit files, run commands and work with development tools under configured permissions.

It is designed to help across the software development lifecycle.

## 18.2 Main capabilities

- Understand repositories
- Search code
- Explain unfamiliar projects
- Generate code
- Edit multiple files
- Debug errors
- Run tests
- Refactor code
- Work with Git
- Use tools and MCP servers
- Support code review workflows
- Handle longer development tasks

The exact capabilities depend on the installation, environment, permissions and account.

## 18.3 Typical workflow

```text
Developer describes task
        |
        v
Claude Code inspects repository
        |
        v
Plans a change
        |
        v
Asks questions when needed
        |
        v
Edits files
        |
        v
Runs tests / commands
        |
        v
Inspects results
        |
        v
Fixes issues
        |
        v
Summarizes changes
        |
        v
Developer reviews diff
```

## 18.4 Install and start

Use the official installation documentation because commands and supported installation methods can change.

Official starting point: https://code.claude.com/docs/

The following is an illustrative command-line workflow; check the current install page for the supported method for your operating system:

```bash
claude
```

Run it from the project directory after installing Claude Code and completing authentication.

## 18.5 Example: understand a repository

```text
Inspect this repository.

Do not edit anything yet.

Explain:
1. Project purpose.
2. Main technologies.
3. Folder structure.
4. Application entry point.
5. Important modules.
6. Data flow.
7. How to run tests.
8. Potential risks or missing documentation.

Reference the actual files you inspected.
```

## 18.6 Example: implement a feature safely

```text
Add password-reset functionality.

First:
- Inspect the existing authentication design.
- Identify relevant routes, models and tests.
- Propose a minimal implementation plan.

Then:
- Implement the feature.
- Add tests.
- Run the relevant test suite.
- Review security implications.
- Summarize changed files.

Do not store reset tokens in plaintext.
Do not claim tests passed unless they ran successfully.
```

## 18.7 Claude Code concepts

| Concept | Meaning |
|---|---|
| Repository context | The code and files Claude can inspect |
| CLAUDE.md | Project guidance file used by Claude Code |
| Tools | Operations Claude Code can request |
| Permissions | Rules governing which actions can run |
| Hooks | Configured automation around tool or lifecycle events |
| MCP | External tool and data integration protocol |
| Subagents | Specialized agent workflows where supported |
| Skills | Reusable workflows and instructions |
| Sessions | Ongoing coding interaction and context |
| Git integration | Working with version control and diffs |

## 18.8 CLAUDE.md

A `CLAUDE.md` file can provide project-specific instructions.

Example:

```markdown
# Project Instructions

## Stack
- Frontend: React and TypeScript
- Backend: Python and FastAPI
- Database: PostgreSQL

## Rules
- Follow existing architecture.
- Do not add dependencies without explaining why.
- Add tests for new behaviour.
- Never commit secrets.
- Validate user input.
- Keep API errors consistent.

## Before finishing
- Run relevant tests.
- Review changed files.
- Summarize risks and remaining work.
```

Keep instructions accurate and concise. A project instruction file is guidance, not a security boundary.

## 18.9 Safety

- Review diffs before committing.
- Understand shell commands before allowing them.
- Use version control.
- Keep secrets outside prompts and source files.
- Use least-privilege permissions.
- Test generated code.
- Never deploy unreviewed code directly to production.

Official resource: https://code.claude.com/docs/

---

# 19. Claude in Chrome and Computer Use

## 19.1 Claude in Chrome

Claude in Chrome is a browser extension experience that can help Claude work with web pages and supported browser interactions.

Depending on permissions and availability, it can:
- Read web page content
- Navigate sites
- Click controls
- Fill supported forms
- Work through browser-based tasks
- Coordinate browser work with other Claude capabilities

## 19.2 Browser automation versus computer use

| Browser automation | Computer use |
|---|---|
| Operates through browser-specific integration | Interacts with a broader computer interface where supported |
| Focused on web pages | May include desktop interface actions |
| Uses page and browser context | Uses visual and interaction context |
| Limited to supported browser environment | Depends on computer-use tool and environment |

## 19.3 Example

```text
Open the official documentation page for this library.

Find:
1. Installation steps.
2. Supported versions.
3. Basic usage.
4. Authentication requirements.
5. Breaking changes.

Summarize the findings and link the source sections.
Do not install anything or change my system.
```

## 19.4 Computer-use API

Anthropic's API documentation includes computer-use tool capabilities for supported models and environments. The model can request actions, but the developer's tool runner is responsible for executing those actions and returning observations.

This is not equivalent to giving the model unrestricted access to every computer.

## 19.5 Risks

- Web pages can contain prompt injection.
- A site may change after the workflow begins.
- A click can have unintended consequences.
- Forms can submit sensitive information.
- UI automation can be less reliable than a structured API.

Use confirmations for payments, account changes, publishing and irreversible actions.

Official product starting point: https://claude.com/product/claude-in-chrome

---

# 20. Voice and Multimodal Capabilities

## 20.1 Text and image input

The current Claude API model catalogue lists text and image input with text output for its latest models.

Image understanding can support tasks such as:
- Describe a screenshot
- Explain a diagram
- Read visible text
- Compare visual elements
- Understand a chart
- Interpret a user interface

Accuracy depends on image quality, resolution, complexity and model support.

## 20.2 Voice

Voice availability is product-specific. Claude app, Claude Code and API audio capabilities should not be treated as one identical feature.

The Claude Code changelog on 15 December 2026 announced voice conversations in Claude Code on web and desktop in beta for Pro, Max, Ultra and Team plans.

Check the latest release notes for availability and supported clients.

## 20.3 Example: screenshot analysis

```text
Analyze this screenshot.

1. Identify visible interface elements.
2. Explain the page layout.
3. Describe the user flow.
4. Identify usability problems.
5. Suggest improvements.

Do not infer information that is not visible.
```

## 20.4 Multimodal limitations

- Small text can be unreadable.
- Diagrams may be ambiguous.
- Image details can be missed.
- Voice availability varies by product.
- Audio/video support in the API must be checked model by model.
- Do not assume the API supports every media feature found in a consumer product.

---

# 21. Claude API: Build with Claude

## 21.1 What is the Claude API?

The Claude API is a developer interface that lets applications send requests to Claude models and receive model outputs.

Use it to build:
- Chatbots
- AI-powered websites
- Document assistants
- Coding assistants
- Customer-support tools
- Data extraction systems
- Research assistants
- Tool-using agents
- Multimodal applications

## 21.2 Claude app versus API

| Claude app | Claude API |
|---|---|
| Ready-to-use assistant | Building block for software |
| User interacts through Anthropic's interface | Developer controls the application |
| Subscription plan and usage limits | API billing, rate limits and model pricing |
| Product-managed tools | Developer configures tools and orchestration |
| No application code required | Requires integration code |

## 21.3 Basic API concepts

- API key
- Model ID
- Messages API
- System prompt
- User and assistant messages
- Tokens
- Streaming
- Tool use
- Structured outputs
- Prompt caching
- Batch processing
- Rate limits
- Usage and billing

## 21.4 Python SDK installation

Use the official Anthropic Python SDK:

```bash
pip install anthropic
```

## 21.5 Minimal Python example

```python
import os
from anthropic import Anthropic

client = Anthropic(
    api_key=os.environ["ANTHROPIC_API_KEY"]
)

message = client.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=1024,
    messages=[
        {
            "role": "user",
            "content": "Explain APIs to a beginner."
        }
    ]
)

for block in message.content:
    if block.type == "text":
        print(block.text)
```

The model ID is based on the research snapshot. Confirm that it is still active in the official model catalogue before running the example.

## 21.6 API key setup

Linux/macOS:

```bash
export ANTHROPIC_API_KEY="your_api_key"
```

Windows PowerShell:

```powershell
$env:ANTHROPIC_API_KEY="your_api_key"
```

For persistent deployments, use a secure secret manager or environment configuration. Never commit API keys to GitHub or expose them in browser-side code.

## 21.7 API request lifecycle

```text
Your application
      |
      v
Validate user input
      |
      v
Construct API request
      |
      v
Authenticate with API key
      |
      v
Anthropic Messages API
      |
      v
Claude model inference
      |
      v
Response / tool request
      |
      v
Your application handles result
      |
      v
Display output or continue tool loop
```

## 21.8 Streaming

Streaming allows an application to receive output incrementally instead of waiting for the entire response.

Useful for:
- Chat interfaces
- Long responses
- Responsive user experience
- Progressive rendering

Streaming does not make the model's answer more accurate; it changes delivery.

## 21.9 API billing

API billing is separate from Claude consumer subscriptions. Charges depend on model, input tokens, output tokens, caching, batch use and other applicable features.

Check current pricing: https://platform.claude.com/docs/en/about-claude/pricing

---

# 22. Tool Use and Function Calling

## 22.1 What is tool use?

Tool use allows Claude to request that an external application perform a defined operation.

Examples:
- Search a database
- Retrieve a weather report
- Look up an order
- Run a calculation
- Create a ticket
- Read a file
- Call a business API

The model does not automatically execute arbitrary functions. Your application defines available tools and decides how to execute and validate requests.

## 22.2 Tool-use lifecycle

```text
User request
    |
    v
Claude receives tool definitions
    |
    v
Claude returns tool-use request
    |
    v
Application validates arguments
    |
    v
Application executes the tool
    |
    v
Application returns tool result
    |
    v
Claude interprets result
    |
    v
Final answer
```

## 22.3 Example tool definition

Illustrative Python structure:

```python
tools = [
    {
        "name": "get_order_status",
        "description": "Look up an order by its order ID.",
        "input_schema": {
            "type": "object",
            "properties": {
                "order_id": {
                    "type": "string",
                    "description": "The customer's order identifier."
                }
            },
            "required": ["order_id"]
        }
    }
]
```

The application must implement `get_order_status`, validate the order ID and enforce access control.

## 22.4 Tool use versus function calling

The terms are often used similarly. Anthropic's API documentation describes tool use: the model returns a structured request to use a tool, and the client executes it.

## 22.5 Tool security

- Validate all arguments.
- Authenticate the user.
- Authorize each operation.
- Restrict tool scope.
- Sanitize data.
- Log important actions.
- Require approval for high-impact operations.
- Treat tool output as untrusted data.

---

# 23. Model Context Protocol (MCP)

## 23.1 What is MCP?

Model Context Protocol is an open protocol for connecting AI applications to external tools and data sources.

It is not exclusive to Anthropic or Claude.

MCP provides a standardized client-server pattern that can expose:
- Tools
- Resources
- Prompts

## 23.2 MCP architecture

```text
                 AI APPLICATION / HOST
                           |
                           v
                      MCP CLIENT
                           |
                           v
                      MCP SERVER
                           |
            +--------------+--------------+
            |              |              |
            v              v              v
          Tools         Resources       Prompts
            |              |              |
            +--------------+--------------+
                           |
                           v
                  External systems
               APIs / files / databases
```

## 23.3 Main components

| Component | Role |
|---|---|
| Host | AI application that contains the MCP client |
| Client | Communicates with an MCP server |
| Server | Exposes capabilities |
| Tool | An action the client can invoke |
| Resource | Data the server exposes |
| Prompt | Reusable prompt template |

## 23.4 Claude and MCP

MCP is used in the Claude ecosystem to connect Claude to external tools and services.

Supported surfaces include Claude app connectors, Claude Desktop, Claude Code and developer integrations. The configuration process and supported transport can vary by surface.

## 23.5 Example student MCP server

```text
Server: student-tools

Tools:
- search_courses
- get_assignments
- get_class_schedule
- find_study_materials

Resources:
- course catalog
- semester calendar

Prompts:
- summarize a course
- prepare an exam plan
```

A compatible Claude client can discover and use the capabilities according to the configured permissions.

## 23.6 MCP versus REST API

| REST API | MCP |
|---|---|
| Application-specific HTTP interface | Standardized protocol for AI tool/data integration |
| Defines endpoints and schemas | Defines a common client/server capability model |
| Called directly by application code | Used by compatible AI clients |
| Can be used by any software | Designed around AI application context and tools |

## 23.7 MCP security

- Use trusted servers.
- Review exposed tools.
- Limit credentials.
- Validate arguments.
- Restrict access to sensitive resources.
- Watch for prompt injection in retrieved data.
- Require confirmation for dangerous actions.
- Keep servers and dependencies updated.

## 23.8 Skills over MCP

Anthropic's Claude Code product updates in November 2026 announced a beta capability for MCP servers to ship Skills alongside tools. This combines reusable workflow guidance with tool access in supported environments.

Check current release notes and documentation for exact support.

Official MCP specification: https://modelcontextprotocol.io/  
Anthropic MCP documentation: https://docs.anthropic.com/en/docs/agents-and-tools/mcp

---

# 24. Agent SDK, Managed Agents and Long-Running Workflows

## 24.1 What is an AI agent?

An AI agent is a system in which a model can pursue a goal through a loop of planning, tool selection, action, observation and further decisions.

A basic chatbot responds to a prompt. An agentic system can perform multiple operations before presenting a result.

## 24.2 Agent loop

```text
Goal
 |
 v
Plan
 |
 v
Select tool
 |
 v
Execute action
 |
 v
Observe result
 |
 v
Evaluate progress
 |
 +----> Continue / revise
 |
 v
Verify outcome
 |
 v
Report to user
```

## 24.3 Claude Agent SDK

Anthropic provides an Agent SDK for developers who want to build agentic applications using Claude Code's agent infrastructure.

The SDK can provide building blocks for:
- Tool orchestration
- Agent execution
- Context handling
- Permission controls
- Multi-step tasks
- Custom integrations

Check the current SDK documentation for supported languages, installation and feature parity.

## 24.4 Managed Agents

Anthropic's platform documentation includes managed agent infrastructure for supported use cases. Managed execution can reduce the amount of orchestration infrastructure a developer needs to operate.

The precise availability and feature set are platform-specific.

## 24.5 Example agent

```text
Goal:
Prepare a weekly engineering status report.

Agent workflow:
1. Read authorized project updates.
2. Retrieve open issues.
3. Identify recently merged pull requests.
4. Group work by project.
5. Identify blockers.
6. Draft the report.
7. Include source references.
8. Ask for review before sending.
```

## 24.6 Agent design principles

- Give the agent a narrow goal.
- Define tool permissions.
- Make state explicit.
- Add stopping conditions.
- Validate tool arguments.
- Handle errors and retries.
- Log actions.
- Add human approval for consequential operations.
- Evaluate success with objective criteria.

## 24.7 Agent versus automation

An agent can choose actions based on context. A conventional automation generally follows a predefined trigger/action workflow.

They can be combined: a deterministic workflow can call an AI agent for a specific reasoning step.

---

# 25. Prompt Caching, Batch Processing and Cost Optimization

## 25.1 Prompt caching

Prompt caching allows an API request to reuse previously processed prompt prefixes.

It can reduce repeated processing cost and latency when requests share a stable prefix.

Good candidates:
- Long system instructions
- Large reference documents
- Repeated examples
- Stable tool definitions
- Repeated conversation context

## 25.2 How caching works

```text
Request with cacheable prefix
          |
          v
Check for reusable cached prefix
          |
      +---+---+
      |       |
     Hit     Miss
      |       |
      v       v
Reuse       Process prefix
prefix      and create cache
      |       |
      +---+---+
          |
          v
    Continue generation
```

Anthropic's API documentation describes automatic and explicit cache breakpoints. The current documentation includes 5-minute and 1-hour cache lifetimes for supported configurations. Pricing and minimum cacheable prompt length are model- and API-specific.

## 25.3 Batch API

The Message Batches API supports submitting groups of requests for asynchronous processing. It is useful when responses do not need to be returned immediately.

Use cases:
- Large-scale classification
- Document extraction
- Offline evaluation
- Bulk summarization
- Dataset processing

Batch pricing and output limits are documented separately from standard synchronous requests.

## 25.4 Cost optimization

1. Use a smaller model when it passes evaluations.
2. Reduce unnecessary context.
3. Cache stable prompt prefixes.
4. Use batch processing for suitable offline workloads.
5. Set output limits.
6. Avoid repeating large documents unnecessarily.
7. Monitor input and output token usage.
8. Evaluate quality and cost together.

## 25.5 Do not optimize only for token cost

A cheaper model that produces inaccurate results can create higher total costs through retries, human review and downstream failures.

Measure:
- Accuracy
- Latency
- Token use
- Failure rate
- Tool-call rate
- Human correction time
- Cost per successful task

Official guide: https://platform.claude.com/docs/en/build-with-claude/prompt-caching

---

# 26. Structured Outputs, Citations and Retrieval

## 26.1 Structured outputs

Structured outputs constrain responses to a specified format, commonly a JSON schema for supported API features.

Useful for:
- Data extraction
- Classification
- Form filling
- API integration
- Database ingestion
- Workflow routing

## 26.2 Example schema

```json
{
  "type": "object",
  "properties": {
    "title": {
      "type": "string"
    },
    "priority": {
      "type": "string",
      "enum": ["low", "medium", "high"]
    },
    "summary": {
      "type": "string"
    }
  },
  "required": ["title", "priority", "summary"],
  "additionalProperties": false
}
```

This is a generic JSON Schema example. Use the exact structured-output request format supported by the current Claude API.

## 26.3 Schema validation

Even when the API constrains the output, applications should validate:
- Required fields
- Types
- Enum values
- Length limits
- Business rules
- Authorization-sensitive values

## 26.4 Citations

Supported Claude research and API workflows can provide citations or source references. Citation behaviour depends on the tool and product.

A robust application should:
1. Preserve source identifiers.
2. Link citations to the correct source.
3. Verify that the cited passage supports the claim.
4. Handle missing sources.
5. Distinguish quoted text from generated explanation.

## 26.5 Retrieval-Augmented Generation (RAG)

RAG is a system design pattern in which an application retrieves relevant external information and provides it to a model as context.

```text
User question
     |
     v
Search / retrieve relevant documents
     |
     v
Rank and filter results
     |
     v
Send selected context to Claude
     |
     v
Generate grounded answer
     |
     v
Return citations / references
```

## 26.6 RAG versus long context

| RAG | Long context |
|---|---|
| Retrieves a subset of relevant information | Supplies a large amount of information directly |
| Useful for large changing collections | Useful for a bounded large document or corpus |
| Requires retrieval infrastructure | Requires context and token management |
| Can reduce irrelevant context | Can include more surrounding material |

They can be combined.

---

# 27. Security, Privacy and Responsible Use

## 27.1 Why security matters

Claude can interact with files, tools, browsers, repositories and business systems. This creates risks beyond an ordinary text response.

## 27.2 Prompt injection

Prompt injection occurs when untrusted content attempts to manipulate the model's instructions.

Examples:
- A webpage tells the model to reveal private data.
- A document includes hidden instructions.
- A repository file asks the agent to run an unsafe command.
- A retrieved email asks the model to forward confidential information.

Treat external content as data, not trusted instructions.

## 27.3 Least privilege

Give Claude only the access necessary for the task.

Examples:
- Read-only connector when updates are unnecessary.
- Limited repository permissions.
- Dedicated working directory.
- Restricted credentials.
- Explicit confirmation before external actions.

## 27.4 Human approval

Require human review for:
- Payments
- Purchases
- Sending external messages
- Publishing content
- Deleting data
- Changing access permissions
- Deploying software
- Legal or financial commitments

## 27.5 API key security

Never:
- Commit keys to GitHub.
- Put secret keys in public frontend code.
- Paste credentials into untrusted tools.
- Share authentication tokens in prompts.

Use environment variables and secret managers.

## 27.6 Data retention and training

Data handling depends on the product, account, plan, settings and contractual terms. Consumer, Team, Enterprise and API arrangements can differ.

Do not assume that all Claude products have identical data retention or model-training terms. Consult Anthropic's current privacy, commercial terms and product-specific documentation.

## 27.7 Evaluation

Build tests for:
- Factual accuracy
- Citation quality
- Tool selection
- Tool argument correctness
- Refusal behaviour
- Prompt injection resistance
- Data leakage
- Cost and latency
- Human correction rate

## 27.8 Responsible deployment checklist

- [ ] Define the system's purpose.
- [ ] Identify sensitive data.
- [ ] Apply least privilege.
- [ ] Protect API credentials.
- [ ] Validate tool inputs.
- [ ] Treat retrieved content as untrusted.
- [ ] Add human approval for consequential actions.
- [ ] Log important operations.
- [ ] Evaluate representative tasks.
- [ ] Monitor failures and update controls.

---

# 28. Claude Plans: Free, Pro, Max, Team and Enterprise

## 28.1 Why plans matter

Claude plans can change:
- Usage limits
- Model access
- Features
- Context and tool availability
- Collaboration
- Administration
- Security controls
- API credits or other benefits

A subscription does not guarantee unlimited usage.

## 28.2 Plan overview

The official Claude pricing page consulted on 20 December 2026 lists the following broad plan categories:

| Plan | Intended audience | General description |
|---|---|---|
| Free | Individuals exploring Claude | Limited usage and core app features |
| Pro | Individuals using Claude regularly | Higher usage and additional capabilities |
| Max | Individuals with heavy usage | Higher usage allowance and priority/advanced access |
| Ultra | Individuals needing the highest individual usage tier, where offered | Highest individual usage tier; availability and terms vary |
| Team | Organizations and collaborative teams | Team administration, collaboration and shared capabilities |
| Enterprise | Larger organizations | Advanced governance, access, security and administration |
| Education | Eligible educational institutions | Institution-wide learning and research offering |

Exact availability and pricing vary by billing country and can change.

## 28.3 Features on the current pricing page

The current official pricing page lists Free features such as chat, web search, file creation and code execution, memory, connected apps and Artifacts, with usage limits.

Pro includes additional usage and access to features such as Projects, Claude Code, task handoff/scheduling and other paid capabilities.

Max provides higher usage than Pro and additional advanced access.

Team and Enterprise add organization-oriented capabilities, administration and controls. Enterprise pricing and usage are structured differently from individual plans.

## 28.4 Pricing snapshot

The pricing page currently displays selected USD reference prices such as:
- Pro: US$17/month with annual billing discount or US$20 month-to-month.
- Max: starting at US$100/month.
- Team: per-seat pricing with standard and premium seats.

These are not guaranteed India prices, do not include applicable tax, and may change. Check the live pricing page for your billing country and current terms.

## 28.5 Subscription versus API billing

| Claude subscription | Claude API |
|---|---|
| Access to consumer/product experiences | Pay for API usage under platform billing |
| Plan usage limits | Token, feature and rate limits |
| Product feature access | Developer model and tool access |
| Not a general API credit balance | Separate API billing and credits where applicable |

Do not assume that buying Pro or Max makes API requests free.

## 28.6 Choosing a plan

- Start with Free to test the basic experience.
- Consider Pro if you use Claude regularly and need paid features.
- Consider Max only if your usage needs justify the price.
- Consider Team for managed collaboration and administration.
- Consider Enterprise for governance and organization-wide controls.
- Consider Education if your institution qualifies.

Always compare the current plan matrix rather than relying on an old screenshot or third-party pricing article.

Official pricing: https://claude.com/pricing

---

# 29. Claude vs Claude Code vs API vs Cowork

These products share Claude models but solve different problems.

| Product | Main purpose | Typical user |
|---|---|---|
| Claude app | General assistance, writing, research and files | Individual or team member |
| Projects | Persistent organized work | Students, researchers, professionals |
| Artifacts | Reusable documents and interactive outputs | Creators, analysts, developers |
| Cowork | Multi-step knowledge work | Professionals and teams |
| Claude Code | Agentic software engineering | Developers |
| Claude in Chrome | Browser-based workflows | Web users and professionals |
| Claude API | Build AI features into software | Developers |
| Agent SDK | Build agentic applications | Software engineers |
| MCP | Connect AI clients to tools and data | Developers and organizations |
| Enterprise | Governed organizational deployment | IT and business leaders |

## Which should you use?

| Goal | Best starting point |
|---|---|
| Learn a subject | Claude app |
| Continue a long-term project | Projects |
| Research a broad question | Research |
| Create a document or interactive tool | Artifacts |
| Apply repeatable instructions | Skills |
| Connect work apps | Connectors |
| Delegate multi-step office work | Cowork |
| Build or refactor a repository | Claude Code |
| Automate a supported website task | Claude in Chrome |
| Build your own AI chatbot | Claude API |
| Build an agentic application | Agent SDK / tool use |
| Connect external tools consistently | MCP |
| Deploy in a managed enterprise environment | Team / Enterprise and appropriate platform services |

---

# 30. Hands-On Project: Build a Claude-Powered Learning Assistant

## 30.1 Project goal

Create a learning assistant that teaches AI, software development and automation using Claude.

The project progresses from no-code usage to API development.

## 30.2 Phase 1 — Create a Project

Project name:

`AI Engineering Learning Lab`

Add:
- Your learning goals
- Course notes
- Documentation
- Project specifications
- Glossary
- Study schedule

Project instructions:

```text
You are my AI engineering mentor.

Teach:
- AI models
- LLMs
- Prompt engineering
- AI agents
- Tool use
- MCP
- APIs
- Software development
- AI safety

For every topic:
1. Explain the concept.
2. Explain why it matters.
3. Explain how it works.
4. Show an example.
5. Identify limitations.
6. Give a practical exercise.
7. Test my understanding.

Use official documentation for current product facts.
Never invent model IDs, prices or product capabilities.
```

## 30.3 Phase 2 — Create a Skill

Create a custom Skill named:

`AI Learning Mentor`

Include:
- Lesson structure
- Explanation style
- Exercise template
- Project rubric
- Reference links

## 30.4 Phase 3 — Research a topic

Use Claude Research:

```text
Research how AI agents work.

Cover:
- Model reasoning
- Tool use
- Agent loops
- State
- Memory
- Retrieval
- MCP
- Human approval
- Security
- Evaluation

Prioritize official technical documentation.
Cite sources and distinguish established facts from proposals.
```

## 30.5 Phase 4 — Analyse learning material

Upload a technical PDF and ask Claude to:
- Extract key terms
- Summarize chapters
- Explain diagrams
- Generate flashcards
- Create a practice quiz

Verify extracted facts against the original source.

## 30.6 Phase 5 — Build an Artifact

Create an interactive study tracker with:
- Topic list
- Progress status
- Study hours
- Completion percentage
- Next lesson
- Notes

Ask Claude to make it editable and explain how its data is stored.

## 30.7 Phase 6 — Build with Claude Code

Create a small web application that uses a local JSON file or a simple database to store learning progress.

Ask Claude Code to:
1. Inspect the project.
2. Propose architecture.
3. Create the application.
4. Add tests.
5. Run tests.
6. Review security.
7. Explain the changes.

## 30.8 Phase 7 — Integrate the Claude API

Create a small backend endpoint that sends a learner's question to the Claude API.

Requirements:
- Keep the API key on the server.
- Validate input.
- Set output limits.
- Handle API errors.
- Display model responses safely.
- Log usage without storing unnecessary personal data.

## 30.9 Phase 8 — Add a tool

Add a tool called `search_learning_resources`.

The tool should:
- Accept a topic.
- Search an approved source collection.
- Return title, URL and short excerpt.
- Validate input.
- Avoid arbitrary URL access.

Then let Claude decide when to use it.

## 30.10 Definition of done

- [ ] Project instructions are clear.
- [ ] A reusable Skill is available.
- [ ] Research output has sources.
- [ ] Uploaded file analysis is verified.
- [ ] Artifact works as intended.
- [ ] Claude Code changes are reviewed.
- [ ] API key is not exposed.
- [ ] Tool arguments are validated.
- [ ] Errors are handled.
- [ ] The project has documentation.

---

# 31. Exercises and Advanced Learning Roadmap

## 31.1 Beginner exercises

1. Explain the difference between Claude and Anthropic.
2. Explain the difference between a model and an application.
3. Compare Claude Opus, Sonnet and Haiku at a conceptual level.
4. Write a six-part prompt.
5. Create a Project with project instructions.
6. Upload a PDF and summarize it.
7. Use web search to answer a current question.
8. Explain the difference between memory and chat search.
9. Create a simple Artifact.
10. Identify when a response needs source verification.

## 31.2 Intermediate exercises

11. Create a custom Skill.
12. Compare two documents.
13. Analyse a CSV file.
14. Create a spreadsheet from supplied data.
15. Connect an approved external service.
16. Design a Cowork task with approval boundaries.
17. Use Claude Code to explain a repository.
18. Ask Claude Code to add tests for a small feature.
19. Design a tool schema.
20. Explain the lifecycle of a tool call.

## 31.3 Advanced exercises

21. Build a Claude API application.
22. Add streaming output.
23. Add structured output validation.
24. Implement prompt caching.
25. Submit an asynchronous batch.
26. Build a simple MCP server.
27. Connect an MCP server to a compatible Claude client.
28. Build a tool-using agent.
29. Add human approval for consequential actions.
30. Evaluate model quality, latency and cost.

## 31.4 Recommended roadmap

| Stage | Topic | Difficulty |
|---|---|---|
| 1 | Claude ecosystem | Beginner |
| 2 | Models and selection | Beginner |
| 3 | LLM technical foundations | Beginner |
| 4 | Prompt engineering | Beginner |
| 5 | Thinking and context | Intermediate |
| 6 | Memory and Projects | Beginner |
| 7 | Search and Research | Intermediate |
| 8 | Files and data analysis | Intermediate |
| 9 | Artifacts | Intermediate |
| 10 | Skills | Intermediate |
| 11 | Connectors | Intermediate |
| 12 | Cowork | Intermediate |
| 13 | Claude Code | Advanced |
| 14 | Browser and computer use | Advanced |
| 15 | API basics | Intermediate |
| 16 | Tool use | Advanced |
| 17 | MCP | Advanced |
| 18 | Agent SDK | Advanced |
| 19 | Caching and batch | Advanced |
| 20 | Security and evaluation | Advanced |
| 21 | Production AI application | Advanced |

## 31.5 Your final challenge

Build an AI research assistant that:

- Accepts a research question.
- Searches approved sources.
- Retrieves relevant documents.
- Uses Claude to synthesize information.
- Returns structured findings.
- Includes source citations.
- Identifies uncertainty.
- Saves a report.
- Requires human review before sending or publishing.

Measure:
- Source accuracy
- Citation correctness
- Answer quality
- Latency
- Cost
- Failure rate
- Human correction rate

---

# 32. Official Documentation and Resources

Use official documentation as the source of truth for model IDs, API syntax, prices, product availability and limits.

## 32.1 Claude products

| Resource | Official link |
|---|---|
| Claude | https://claude.ai/ |
| Claude product overview | https://claude.com/product/overview |
| Claude pricing | https://claude.com/pricing |
| Claude downloads | https://claude.com/download |
| Claude changelog | https://claude.com/changelog |
| Claude Help Center | https://support.claude.com/ |

## 32.2 Claude app features

| Resource | Official link |
|---|---|
| Claude Research | https://support.claude.com/en/articles/11088861-use-research-on-claude |
| Memory and chat search | https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context |
| Connectors | https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities |
| Skills | https://support.claude.com/en/articles/12512176-what-are-skills |
| File creation and editing | https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude |
| Artifacts | https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them |
| Cowork | https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork |

## 32.3 Claude Code

| Resource | Official link |
|---|---|
| Claude Code documentation | https://code.claude.com/docs/ |
| Claude Code product | https://claude.com/product/claude-code |
| Claude Code changelog | https://claude.com/changelog |

## 32.4 Developer platform and API

| Resource | Official link |
|---|---|
| Claude Platform documentation | https://platform.claude.com/docs |
| API quickstart | https://platform.claude.com/docs/en/get-started |
| Models overview | https://platform.claude.com/docs/en/models/overview |
| Choosing a model | https://platform.claude.com/docs/en/about-claude/models/choosing-a-model |
| API pricing | https://platform.claude.com/docs/en/about-claude/pricing |
| Tool use | https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview |
| Prompt caching | https://platform.claude.com/docs/en/build-with-claude/prompt-caching |
| Message Batches | https://platform.claude.com/docs/en/build-with-claude/message-batches |
| Structured outputs | https://platform.claude.com/docs/en/build-with-claude/structured-outputs |
| Computer use | https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool |
| Agent SDK | https://platform.claude.com/docs/en/agent-sdk/overview |

## 32.5 MCP and learning

| Resource | Official link |
|---|---|
| Model Context Protocol | https://modelcontextprotocol.io/ |
| Anthropic MCP documentation | https://docs.anthropic.com/en/docs/agents-and-tools/mcp |
| Anthropic Academy | https://academy.claude.com/ |
| Anthropic research | https://www.anthropic.com/research |
| Anthropic news | https://www.anthropic.com/news |

---

# Important Accuracy, Availability and Safety Notes

1. **Claude is an ecosystem.** Claude app, Claude Code, Cowork, API and cloud-provider offerings are different products and environments.
2. **Model names change.** Use the live model catalogue for current model IDs, context limits and retirement information.
3. **API specifications are not app guarantees.** A 1M-token API context window does not mean every consumer chat or file workflow accepts that much content.
4. **Plans change.** Check the current country-specific pricing page before subscribing.
5. **Usage is limited.** Free and paid plans can have session, weekly or feature-specific limits.
6. **API billing is separate.** A consumer Claude subscription does not automatically include unlimited API use.
7. **Research requires sources.** Review citations and verify important claims.
8. **Memory is not a database.** Review saved context and avoid storing secrets.
9. **Connectors require permission.** Check read/write access and organizational controls.
10. **Cowork and agents can act.** Review permissions and require approval for important operations.
11. **Claude Code can change files and run commands.** Review diffs and terminal operations.
12. **MCP servers are software dependencies.** Only connect trusted servers and limit their permissions.
13. **Generated files need review.** Check formulas, charts, formatting and content.
14. **Generated code needs testing.** Passing tests does not prove security.
15. **No AI answer is guaranteed to be perfect.** Use human review for high-impact decisions.

---

# Final Goal

After completing this masterclass, you should understand:

- What Claude is and how Anthropic's ecosystem is organized.
- The differences between Claude models and model selection.
- How LLMs, tokens, context windows and inference work.
- How to write precise prompts for Claude.
- How adaptive thinking and effort settings work.
- How Claude memory and chat search differ.
- How to conduct source-backed research.
- How Projects organize long-running work.
- How to analyse files and datasets.
- How code execution and file creation work.
- How to create Artifacts and reusable Skills.
- How Connectors integrate external tools.
- How Cowork delegates knowledge work.
- How Claude Code supports software engineering.
- How browser and computer-use workflows work.
- How to build with the Claude API.
- How tool use and MCP connect Claude to external systems.
- How to design agent workflows safely.
- How to optimize cost with caching and batch processing.
- How to secure, evaluate and deploy Claude-powered applications.

**The ultimate goal is not simply to become a Claude user. It is to understand how to work with Claude, direct its tools, build with its models, and engineer reliable AI-powered systems.**
