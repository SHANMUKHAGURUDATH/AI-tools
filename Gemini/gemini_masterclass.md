# Google Gemini Masterclass – Complete Feature Guide by Panangipalli Shanmukha GuruDath

> **A technical deep dive into Google's Gemini ecosystem: AI models, multimodal capabilities, research, productivity, agents, automation, development tools, APIs and integrations.**

**Learning level:** Beginner to Advanced  
**Research reference date:** 16 December 2026  
**Purpose:** Understand Google Gemini beyond ordinary conversations and learn how to use its consumer, productivity and developer capabilities to build real-world projects.

> **Accuracy note:** Google's products, model names, subscription benefits, usage limits and regional availability change frequently. This guide separates the Gemini consumer app, Google Workspace, Google AI Studio, Gemini API and Google Cloud Vertex AI. They are related, but they are not interchangeable. Check the official links in the final section before relying on current limits, prices or availability.

---

## Table of Contents

1. [Introduction to Google Gemini](#1-introduction-to-google-gemini)
2. [Gemini Models and Model Selection](#2-gemini-models-and-model-selection)
3. [Prompt Engineering](#3-prompt-engineering)
4. [Memory and Personalization](#4-memory-and-personalization)
5. [Gemini Search and Grounding](#5-gemini-search-and-grounding)
6. [Deep Research](#6-deep-research)
7. [Learning Tools and Guided Learning](#7-learning-tools-and-guided-learning)
8. [File Uploads and Document Intelligence](#8-file-uploads-and-document-intelligence)
9. [Data Analysis and Code Execution](#9-data-analysis-and-code-execution)
10. [Coding, Gemini Developer Tools and Antigravity](#10-coding-gemini-developer-tools-and-antigravity)
11. [Image Generation and Editing](#11-image-generation-and-editing)
12. [Gemini Live and Audio](#12-gemini-live-and-audio)
13. [Video Generation and Understanding](#13-video-generation-and-understanding)
14. [Gems and Skills](#14-gems-and-skills)
15. [Connected Apps and Google Workspace Integrations](#15-connected-apps-and-google-workspace-integrations)
16. [Notebooks and Long-Term Projects](#16-notebooks-and-long-term-projects)
17. [Gemini Agent and Multi-Step Tasks](#17-gemini-agent-and-multi-step-tasks)
18. [Canvas: Documents, Apps and Prototyping](#18-canvas-documents-apps-and-prototyping)
19. [Tasks, Schedules and Automation](#19-tasks-schedules-and-automation)
20. [Computer and Browser Interaction](#20-computer-and-browser-interaction)
21. [Model Context Protocol (MCP) and Tool Integration](#21-model-context-protocol-mcp-and-tool-integration)
22. [Gemini API, Google AI Studio and SDKs](#22-gemini-api-google-ai-studio-and-sdks)
23. [Google Cloud Vertex AI and Enterprise Development](#23-google-cloud-vertex-ai-and-enterprise-development)
24. [Gemini Feature and Product Comparison](#24-gemini-feature-and-product-comparison)
25. [Practical Project: Build Your Own Gemini Learning Assistant](#25-practical-project-build-your-own-gemini-learning-assistant)
26. [Technical Exercises and Learning Roadmap](#26-technical-exercises-and-learning-roadmap)
27. [Official Resources](#27-official-resources)

---

# 1. Introduction to Google Gemini

## What is Google Gemini?

Google Gemini is Google's family of AI models and the ecosystem of products and developer services built around them.

It is much more than a chatbot. Depending on the product, account and enabled features, the ecosystem can provide:

- Large Language Models (LLMs)
- Multimodal understanding and generation
- Text and code generation
- Web information retrieval and grounding
- Deep Research
- Image generation and editing
- Video generation
- Audio and real-time voice interaction
- Document and file analysis
- Learning and study tools
- Google Workspace integrations
- Custom assistants and reusable Skills
- Multi-step agent workflows
- Developer APIs and SDKs
- AI prototyping and application development
- Enterprise AI infrastructure

The word **Gemini** can refer to the model family, the consumer Gemini app, or the broader collection of Google AI products. Always identify which one is being discussed.

## Three important concepts

| Concept | Meaning | Example |
|---|---|---|
| AI model | The trained system that interprets input and generates output | Gemini model family |
| AI tool | A capability a model or application can use | Google Search grounding, code execution |
| Product or platform | A complete experience combining models, tools and interface | Gemini app, AI Studio, Vertex AI |

## Gemini ecosystem at a glance

```text
                       USER / DEVELOPER
                              |
             +----------------+----------------+
             |                |                |
             v                v                v
        GEMINI APP       GOOGLE WORKSPACE   DEVELOPER PLATFORM
             |                |                |
             v                v                v
       Chat / Live       Gmail / Docs       AI Studio
       Research          Sheets / Drive     Gemini API
       Canvas            Slides / Meet      Vertex AI
       Files             Connected Apps     SDKs / Tools
       Tasks
             |                |                |
             +----------------+----------------+
                              |
                              v
                       GEMINI MODELS
                              |
               +--------------+--------------+
               |              |              |
               v              v              v
             Text          Multimodal      Reasoning
               |              |              |
               +--------------+--------------+
                              |
                              v
                   TOOLS / CONNECTED SERVICES
                              |
                              v
                       GENERATED RESULT
```

This is a conceptual diagram, not Google's internal architecture. Actual products can use different models, services, safety systems and orchestration pipelines.

## Major parts of the Gemini ecosystem

| Product | Primary purpose |
|---|---|
| Gemini app | Consumer AI assistant |
| Gemini Live | Natural, real-time voice interaction |
| Deep Research | Multi-source research and reports |
| Canvas | Interactive workspace for content and prototypes |
| Gems / Skills | Reusable customized assistants or instructions |
| Google Workspace with Gemini | AI assistance inside productivity applications |
| Google AI Studio | Experimenting with models and building prototypes |
| Gemini API | Programmatic access for developers |
| Vertex AI | Managed enterprise AI development on Google Cloud |
| Google Antigravity | Agent-oriented software development environment |
| NotebookLM | Source-grounded research and learning workspace |

NotebookLM is a separate Google product, not simply a mode inside the Gemini app. It is included because it complements Gemini-based research and learning workflows.

---

# 2. Gemini Models and Model Selection

## What is a Gemini model?

A Gemini model is a trained AI system that receives input and produces output. Depending on the model, it may process text, images, audio, video, code or structured data.

Google publishes different models and model variants for different performance, latency, cost and capability requirements.

## Important model categories

| Category | Purpose |
|---|---|
| General-purpose models | Everyday assistance and conversations |
| Reasoning models | Complex analysis and problem-solving |
| Fast models | Low-latency, high-throughput applications |
| Multimodal models | Processing multiple media types |
| Coding-oriented models | Software engineering and code tasks |
| Image-generation models | Creating and editing images |
| Video-generation models | Generating video from supported inputs |
| Audio models | Speech recognition, generation and real-time audio |

## Model names and product access

Google's model catalogue changes over time. At the research date of this guide, Google's consumer AI plan pages identify Gemini 4 Hydrogen, Gemini 4 Neon and Gemini 4 Carbon in different subscription tiers. Google Cloud's model catalogue also documents models and variants for developer workloads.

Do not assume that a model shown in the consumer Gemini app has the same identifier, limits or availability in the Gemini API. The API model catalogue is the source of truth for programmatic model IDs.

### How to choose a model

- Use a fast model for simple questions, classification and short responses.
- Use a stronger reasoning model for difficult analysis, planning and complex coding.
- Use a multimodal model when the input includes images, audio or video.
- Use a specialized media model when the task is image, video, music or speech generation.
- Test model quality, latency and cost against your actual workload before deploying.

## What is reasoning?

Reasoning is the model's ability to work through a task that requires multiple connected steps.

Example:

```text
Problem:
Design a student attendance management application.

A capable model-assisted workflow can:
1. Understand the requirements.
2. Identify user roles.
3. Design a database schema.
4. Propose an application architecture.
5. Generate implementation code.
6. Suggest validation and error handling.
7. Create tests.
8. Review the design for weaknesses.
```

A model's explanation of its reasoning is not a guarantee that every internal step is correct. Verify important conclusions.

## Consumer model selection versus API model selection

| Gemini app | Gemini API |
|---|---|
| User selects an available experience or model option | Developer specifies an API model ID |
| Access is controlled by product and plan | Access is controlled by API availability, project and billing |
| Usage limits are product-specific | Quotas, rate limits and billing are API-specific |
| No application code required | Requires an application or API client |

## Free versus paid access

Google offers a free Gemini experience and paid Google AI plans. Google's India plan page currently lists Google AI Plus, Google AI Pro and Google AI Ultra.

The paid tiers provide different levels of model access, usage limits, storage and additional product benefits. The exact model, quota and feature availability must be checked on the live plan comparison page.

**Important:** A Google AI subscription is not the same as Gemini API billing. API usage is governed separately.

## Limitations

- Models can produce incorrect or fabricated information.
- A more advanced model is not automatically correct.
- Model names and availability change.
- Usage limits can vary by account, region and demand.
- Long context does not guarantee perfect recall of every detail.
- Multimodal interpretation can miss small or ambiguous details.

---

# 3. Prompt Engineering

## What is prompt engineering?

Prompt engineering is the practice of writing clear instructions and providing relevant context so an AI model can produce a useful result.

A prompt is not merely a question. It can define the role, objective, source material, constraints, process and expected output.

## Six components of a strong prompt

| Component | Purpose |
|---|---|
| Role | Defines the assistant's perspective |
| Objective | Describes the desired task |
| Context | Supplies relevant background |
| Constraints | Sets rules and boundaries |
| Output format | Specifies the response structure |
| Examples | Demonstrates the expected result |

## Weak prompt

```text
Teach me Python.
```

## Advanced prompt

```text
ROLE:
Act as a senior Python instructor.

OBJECTIVE:
Teach me Python from beginner to intermediate level.

CONTEXT:
I am a college student with basic computer knowledge.

CONSTRAINTS:
- Explain technical terms.
- Use practical examples.
- Teach one concept at a time.
- Do not skip prerequisite concepts.

OUTPUT:
1. Concept
2. Explanation
3. Code example
4. Real-world application
5. Practice exercise
6. Knowledge-check questions
```

## Advanced prompting techniques

1. Role prompting
2. Context-rich prompting
3. Few-shot prompting
4. Structured output prompting
5. Task decomposition
6. Constraint-based prompting
7. Source-grounded prompting
8. Iterative refinement
9. Multimodal prompting
10. Tool-aware prompting

## Multimodal prompting

Gemini can accept supported combinations of text and media. For example, a user may provide an image and ask a question about its contents, or provide a supported video and ask for a summary.

Example:

```text
Analyse this uploaded diagram.

1. Identify the main components.
2. Explain how they connect.
3. Describe the information flow.
4. Identify unclear labels.
5. Explain the architecture to a beginner.

Do not invent labels that cannot be read.
```

## Source-grounded prompting

When working with uploaded files, explicitly tell Gemini whether it may use outside knowledge.

```text
Use only the uploaded PDF as your source.

Extract:
1. Every chapter.
2. Important definitions.
3. Formulas.
4. Examples.
5. Exercises.

If information is missing, say "Not specified in the source."
Do not silently add information from the internet.
```

## Practical exercise

Create a prompt that turns Gemini into a computer science tutor. Ask it to teach one topic, provide a code example, test your understanding and adjust the next lesson based on your answer.

---

# 4. Memory and Personalization

## What is Gemini personalization?

Gemini provides personalization features that can use supported information about your preferences and, when enabled, relevant context from past chats or connected Google services.

The exact personalization controls and available data sources depend on account type, settings, region and product support.

## Important concepts

- **Saved preferences:** Information used to tailor future responses.
- **Past-chat personalization:** Relevant context from earlier Gemini conversations, where supported and enabled.
- **Connected Apps:** Authorized Google services that Gemini can use for relevant requests.
- **Memory controls:** Settings that let users review or manage supported personalization information.
- **Activity controls:** Settings that govern aspects of saved Gemini activity and feature availability.

## Conceptual workflow

```text
Past Chats / User Preferences
             |
             v
     Available Personalization
             |
             v
       Current Request
             |
             v
    Relevant Context Selection
             |
             v
       Gemini Response
```

This is a conceptual illustration, not a description of Google's internal memory implementation.

## Example

A user has told Gemini:

```text
I am learning web development.
I use Windows.
I prefer beginner-friendly explanations.
I want to practise with free tools.
```

Later:

```text
Suggest a beginner project for learning APIs.
```

Where supported, Gemini can use relevant saved context to make the answer more useful.

## Connected information is not the same as memory

For example, asking Gemini to find a meeting in Google Calendar may use a Connected App. That does not mean the meeting has automatically become a permanent memory.

## Limitations

- Personalization can be incomplete or unavailable.
- Past-chat personalization depends on settings and product support.
- Connected Apps require authorization.
- Work and school accounts may have administrator-controlled restrictions.
- Do not treat AI memory as a reliable database.
- Avoid providing sensitive information unless necessary.

Official starting point: [Gemini personalization help](https://support.google.com/gemini/answer/15637730).

---

# 5. Gemini Search and Grounding

## What is Gemini Search?

Gemini can answer questions using its model knowledge and supported access to current information. Depending on the feature, it may retrieve web information and provide links or citations.

## What is grounding?

Grounding means connecting a model's response to external information or a defined source.

For example, Google Search grounding in the Gemini API allows supported API requests to use Google Search results to improve answers about current information.

Grounding is not a guarantee that every statement is correct. The sources and the model's interpretation still need checking.

## Conceptual workflow

```text
User Question
      |
      v
Determine Whether Current Sources Are Needed
      |
      v
Retrieve Relevant Information
      |
      v
Process Source Material
      |
      v
Generate Answer
      |
      v
Provide Supporting Sources
```

## Powerful use cases

- Research current AI products.
- Compare technology platforms.
- Find official documentation.
- Check recent announcements.
- Investigate companies and products.
- Understand changing regulations.
- Collect sources for a research report.

## Example prompt

```text
Research 10 AI automation tools.

For every tool, provide:
1. Official website.
2. Main purpose.
3. Free-plan availability.
4. Paid-plan information.
5. API availability.
6. Main limitations.
7. A beginner project.

Prefer official documentation.
Include sources and the date checked.
Separate confirmed facts from estimates.
```

## Search versus model knowledge

| Model knowledge | Search-grounded response |
|---|---|
| Based on information learned during training | Can use retrieved external sources |
| May not include recent developments | Can access supported current information |
| May answer without citations | May provide source links or grounding metadata |
| Can still be useful for explanations | Useful for verification and current research |

## Limitations

- Search results may be incomplete.
- A source can be outdated or unreliable.
- A citation may support only part of a statement.
- Search snippets can omit important context.
- The model can misunderstand retrieved sources.

---

# 6. Deep Research

## What is Deep Research?

Deep Research is a Gemini app research capability designed for more extensive investigations than a simple question-and-answer interaction.

It can investigate a topic using multiple sources, compare information and produce a structured report. Available source types and limits depend on the product and account.

## Search versus Deep Research

| Feature | Standard search-assisted chat | Deep Research |
|---|---|---|
| Main purpose | Answer a question | Investigate a broader objective |
| Scope | Usually narrower | Multi-part research |
| Process | Retrieve and answer | Plan, investigate and synthesize |
| Output | Conversational response | Structured research report |
| Best for | Quick factual checks | Comparative and extensive research |

## Conceptual workflow

```text
Research Objective
       |
       v
Break Down the Questions
       |
       v
Investigate Sources
       |
       v
Collect Evidence
       |
       v
Compare and Evaluate
       |
       v
Synthesize Findings
       |
       v
Create Cited Report
```

## Powerful use cases

- Market research
- Academic research
- Technology comparisons
- Competitor analysis
- Industry reports
- Product evaluation
- Policy and regulatory research
- Literature reviews

## Example project

```text
Research the AI automation industry.

Investigate:
- Major automation platforms.
- Main features.
- Pricing and free plans.
- API support.
- AI capabilities.
- Integration options.
- Security considerations.
- Beginner friendliness.
- Business applications.

Compare the platforms.
Recommend five options for a student.
Cite important claims and identify missing information.
```

## Limitations

- Research can miss relevant sources.
- Search ranking is not proof of source quality.
- A long report can contain errors.
- Pricing and product features can change.
- Verify important findings against primary sources.

Official guide: [Use Deep Research in Gemini Apps](https://support.google.com/gemini/answer/15719111).

---

# 7. Learning Tools and Guided Learning

## What are Gemini learning tools?

Gemini provides learning-oriented experiences that can help users understand subjects, practise concepts and prepare for assessments.

Depending on availability, Gemini can create:

- Quizzes
- Flashcards
- Practice tests
- Study guides
- Explanations
- Guided learning experiences
- Learning activities based on supplied material

## Example: Create a quiz

```text
Create a 20-question quiz on computer networks.

Requirements:
- 5 beginner questions.
- 10 intermediate questions.
- 5 advanced questions.
- Four options per question.
- Explain the correct answer after I respond.
- Track my score during this session.
- Explain topics I get wrong.
```

## Example: Create flashcards

```text
Create flashcards from my uploaded networking notes.

For each card:
Front: One question or key term.
Back: A concise definition and explanation.

Do not add information that is not in the notes.
```

## Example: Guided learning

```text
Teach me database normalization.

Start with the basic idea.
Explain one normal form at a time.
Use a practical student database example.
Ask a question after each concept.
Wait for my answer before continuing.
```

## Important distinction

A generated quiz or explanation is not automatically an official examination resource. Check answers, especially for high-stakes exams.

## Limitations

- Generated questions may be ambiguous.
- Some exam formats may not be supported.
- Learning experiences vary by feature and account.
- AI feedback can be wrong.
- Independent practice remains essential.

Official guide: [Create quizzes, flashcards and practice tests](https://support.google.com/gemini/answer/16275879).

---

# 8. File Uploads and Document Intelligence

## What does it do?

Gemini Apps can accept supported files and use their contents to answer questions, summarize information and perform analysis.

The supported formats, file-size limits and number of attachments depend on the product and subscription.

## Common file categories

Depending on the current Gemini app support:

- PDF
- Text documents
- Spreadsheets
- Presentations
- Images
- Audio
- Video
- Code and other supported text-based files

Always check the current attachment help page for the exact formats and limits.

## Powerful capabilities

1. Summarize documents.
2. Extract key information.
3. Answer questions about uploaded files.
4. Compare multiple documents.
5. Generate study notes.
6. Explain diagrams and images.
7. Analyse supported datasets.
8. Create structured outputs from source material.

## Conceptual workflow

```text
Upload Supported File
        |
        v
File Ingestion and Processing
        |
        v
Content Extraction / Media Analysis
        |
        v
Relevant Context Selection
        |
        v
Gemini Model Processing
        |
        v
Answer or Generated Artifact
```

The exact processing pipeline varies by file type and product.

## Practical example

Upload a college syllabus.

```text
Analyse this syllabus.

Extract:
1. All subjects.
2. Units in each subject.
3. Important topics.
4. Practical topics.
5. A 30-day study plan.

Use only the uploaded syllabus.
Clearly identify anything that is not specified.
```

## Important technical concepts

- OCR (Optical Character Recognition)
- Document parsing
- Tokenization
- Context windows
- Multimodal processing
- Retrieval and grounding
- Structured extraction

## Limitations

- Scanned pages may be difficult to read.
- Complex tables may be misinterpreted.
- Small text in images may be missed.
- Large files may be subject to limits.
- File support differs between the consumer app and API.
- Verify important extracted values against the original file.

Official guide: [Attach and analyze files in Gemini Apps](https://support.google.com/gemini/answer/14903178).

---

# 9. Data Analysis and Code Execution

## What can Gemini do with data?

Gemini can help explain datasets, write code, analyse supported files and produce structured insights. Specific execution capabilities depend on whether you use the Gemini app, AI Studio, the Gemini API or another Google developer environment.

Do not assume that every code-execution capability available in the Gemini API is exposed in the consumer app.

## Common data-analysis tasks

- Data cleaning
- Spreadsheet interpretation
- Statistical summaries
- CSV analysis
- Chart planning and generation
- Python code generation
- Pattern identification
- Formula explanation
- Basic forecasting
- Report preparation

## Example project

```text
Analyse my uploaded expense dataset.

Calculate:
- Total spending.
- Average daily spending.
- Spending by category.
- Highest spending category.
- Monthly trends.
- Possible savings.

Explain the calculations.
Identify missing or invalid data.
Do not invent missing values.
```

## Developer-side code execution

The Gemini API supports a Code Execution tool for supported models and requests. It allows the model to request execution of generated code in a managed execution environment.

This is different from simply displaying code in a response.

## Technical concepts to learn

- Python
- Pandas
- NumPy
- Matplotlib
- Data cleaning
- Statistical analysis
- JSON
- Code execution
- Data visualization

## Limitations

- Incorrect input data produces unreliable results.
- Generated code may contain errors.
- Execution tools have supported-language and resource limits.
- Do not treat generated analysis as professional financial or legal advice.
- Verify calculations that affect important decisions.

API documentation: [Gemini API tools](https://ai.google.dev/gemini-api/docs/tools).

---

# 10. Coding, Gemini Developer Tools and Antigravity

## Gemini for coding

Gemini can assist with the software development lifecycle.

### Coding capabilities

- Code generation
- Code explanation
- Debugging
- Refactoring
- Code review
- Test generation
- Architecture planning
- Documentation
- SQL and database assistance
- API integration
- Repository understanding

## Google Antigravity

Google Antigravity is Google's agent-oriented development platform. It is designed around delegating software engineering work to agents that can plan and act across supported development surfaces such as the editor, terminal and browser.

Its availability, supported models and limits can change.

### Agent-oriented development workflow

```text
Developer Goal
      |
      v
Agent Plans the Work
      |
      v
Inspect Project
      |
      v
Edit Files / Use Tools
      |
      v
Run Tests and Checks
      |
      v
Inspect Results
      |
      v
Revise and Verify
      |
      v
Developer Reviews Changes
```

## Gemini API versus Antigravity

| Gemini API | Google Antigravity |
|---|---|
| Programmatic model access | Agent-oriented development environment |
| Used to build AI features into software | Used to assist with software engineering |
| Developer controls application workflow | Agents can execute supported development tasks |
| Requires application code | Provides a development interface and agent workflow |

## Example project

```text
Build a student task manager.

Technology:
- HTML
- CSS
- JavaScript
- Local Storage

Features:
1. Add tasks.
2. Delete tasks.
3. Mark tasks complete.
4. Set deadlines.
5. Filter pending tasks.
6. Make the interface responsive.

Before finishing:
- Run available tests.
- Check for errors.
- Explain the implementation.
- List files changed.
```

## Developer tools to explore

- Google AI Studio
- Gemini API
- Google Antigravity
- Google Cloud Vertex AI
- Git
- GitHub
- Python
- JavaScript / TypeScript
- Testing frameworks

## Limitations

- Generated code may contain bugs or security weaknesses.
- Agents can misunderstand requirements.
- Tool execution can fail.
- A successful test run does not prove that software is secure.
- Review file changes and commands before accepting them.

Official starting point: [Google Antigravity](https://antigravity.google/).

---

# 11. Image Generation and Editing

## What does Gemini image generation do?

Google offers image generation and editing capabilities through Gemini experiences and specialized image models.

Google's image-generation branding and model availability can change. Nano Banana is Google's image-generation and editing model family/branding referenced in its current product ecosystem.

## Common capabilities

- Text-to-image generation
- Image editing
- Visual concept development
- Posters and advertisements
- Product concepts
- Illustrations
- UI mockups
- Educational visuals
- Image transformation
- Supported image-based editing workflows

## Example prompt

```text
Create a premium futuristic desktop operating system concept.

Visual requirements:
- Modern glassmorphism.
- Elegant taskbar.
- Beautiful desktop wallpaper.
- Functional-looking start menu.
- Clear visual hierarchy.
- Realistic desktop proportions.
- Professional lighting and polished details.

Make the image look like a next-generation operating system.
```

## Technical concepts

- Text-to-image generation
- Image conditioning
- Image-to-image editing
- Inpainting
- Outpainting
- Diffusion and other generative approaches
- Multimodal input processing

These are general concepts. Do not assume that every Google image model uses the same architecture.

## Consumer app versus API

The Gemini app provides an end-user image experience. The Gemini API exposes supported model capabilities programmatically. Model identifiers, image sizes, output formats, safety rules and quotas can differ.

## Limitations

- Text rendered inside images can be inaccurate.
- Exact brand marks and fine typography may be inconsistent.
- Complex layouts may require multiple iterations.
- A generated image is not automatically a working website.
- Image generation is subject to safety restrictions and usage limits.

Official guide: [Generate and edit images with Gemini Apps](https://support.google.com/gemini/answer/14286560).

---

# 12. Gemini Live and Audio

## What is Gemini Live?

Gemini Live is a conversational experience designed for natural, spoken interaction.

Depending on the device and supported features, users can talk with Gemini, interrupt or redirect the conversation, and use supported visual or contextual inputs.

## Common use cases

- Language practice
- Spoken tutoring
- Brainstorming
- Hands-free assistance
- Explaining something visible to the camera
- Conversational learning
- Real-time assistance

## Conceptual audio workflow

```text
User Speech
    |
    v
Audio Input Processing
    |
    v
Speech / Multimodal Understanding
    |
    v
Model Response
    |
    v
Audio Response Generation
    |
    v
User Hears Response
```

This is a simplified conceptual flow. Gemini Live and the Gemini API Live experience have different interfaces and technical capabilities.

## Example prompt

```text
Act as my English-speaking coach.

Have a natural conversation with me.

- Ask one question at a time.
- Correct my grammar politely.
- Explain mistakes.
- Suggest more natural expressions.
- Increase difficulty gradually.
```

## Audio-generation capabilities

The broader Google AI ecosystem also includes audio-related capabilities such as text-to-speech and Audio Overviews, depending on product and model access.

## Technical concepts

- Automatic Speech Recognition (ASR)
- Text-to-Speech (TTS)
- Audio tokens
- Streaming
- Speech synthesis
- Real-time multimodal interaction
- Audio input and output

## Limitations

- Background noise can affect recognition.
- Accents and technical vocabulary can be misunderstood.
- Network conditions affect real-time interaction.
- Voice output may not be perfectly natural.
- Live consumer features and API Live features are not identical.

Official guide: [Talk naturally with Gemini Live](https://support.google.com/gemini/answer/15274899).

---

# 13. Video Generation and Understanding

## Video generation

Google's video-generation ecosystem includes Veo models and supported Gemini app experiences.

Depending on the available product and plan, users may be able to generate video from prompts and supported visual inputs.

### Example prompt

```text
Create a cinematic 8-second video of a futuristic city at sunrise.

Visual direction:
- Wide establishing shot.
- Soft golden sunlight.
- Detailed futuristic architecture.
- Subtle flying vehicles.
- Smooth camera movement.
- Consistent visual style.

Avoid text overlays and watermarks.
```

## Video understanding

Gemini's multimodal capabilities can process supported video inputs in eligible experiences and API workflows.

Potential tasks include:

- Summarizing a supported video
- Explaining a tutorial
- Identifying important scenes
- Understanding visual demonstrations
- Analysing supported video and audio content
- Answering questions about supplied footage

## API video workflow

The Gemini API supports video input for supported models and formats. Depending on the method, developers may use uploaded files or supported file references.

```text
Video Input
    |
    v
File / Media Processing
    |
    v
Visual and Temporal Information
    |
    v
Gemini Model
    |
    v
Summary / Answers / Analysis
```

## Example prompt

```text
Analyse this programming tutorial video.

Identify:
1. The software being used.
2. Important steps.
3. Code shown.
4. Errors or warnings.
5. Concepts being taught.
6. What I should practise.

Separate visible evidence from your interpretation.
```

## Technical concepts

- Video frames
- Frame sampling
- Temporal understanding
- Audio-video processing
- Multimodal models
- Video generation
- Prompt conditioning

## Limitations

- Supported formats and duration limits vary.
- Small text in video frames can be missed.
- Video summaries may omit details.
- Generated clips may contain visual inconsistencies.
- Video generation is subject to model, region and plan restrictions.

Official guide: [Generate videos with Gemini Apps](https://support.google.com/gemini/answer/16126339).

---

# 14. Gems and Skills

## What were Gems?

Gems are customized versions of Gemini that let users save specialized instructions and, where supported, reference knowledge files.

They were designed for recurring tasks such as tutoring, writing, planning and subject-specific assistance.

## What are Skills?

Skills are reusable instructions and context that Gemini can apply across supported chats and tasks.

Skills can:
- Save recurring instructions.
- Apply a consistent workflow.
- Be used when relevant to a request.
- Be combined with other skills.
- Include supported reference files.
- Be created manually or with Gemini's assistance.

## Important December 2026 transition

Google's official help documentation states that Gems are transitioning to Skills for personal Google Accounts.

- From 17 November 2026, Gems for eligible adult personal accounts became read-only during the transition.
- From 17 December 2026, those Gems are scheduled to be removed from Gemini Apps.
- Work and school account transitions are scheduled for 2027, with different dates for account categories.

Therefore, this guide treats **Skills as the forward-looking reusable customization feature**. Check the live transition page for account-specific timing.

## Example: AI Learning Skill

```text
NAME:
AI Learning Mentor

PURPOSE:
Teach me AI tools, models, automation and development.

INSTRUCTIONS:
- Teach one concept at a time.
- Explain technical terms.
- Prefer practical examples.
- Identify free and paid access separately.
- Use official sources for changing facts.
- Include a hands-on exercise.
- Test my understanding.
- Do not invent product capabilities.
```

## Skills versus a foundation model

A Skill does not mean that Gemini has been retrained. It provides reusable instructions and context to guide the model's behaviour.

## Gems versus Skills

| Gems | Skills |
|---|---|
| Earlier customization feature | Newer reusable-instruction workflow |
| Custom assistant-style experience | Reusable instructions across supported chats and tasks |
| Could include knowledge files | Can include supported reference files |
| Being transitioned for personal accounts | Forward-looking feature |

## Limitations

- Skills have account and age requirements.
- Availability differs across web, mobile, Mac and managed accounts.
- Some Gemini features do not currently work with Skills.
- A Skill cannot guarantee that the model always follows every instruction.
- File types and size limits apply.

Official guides:
- [Create and manage Skills](https://support.google.com/gemini/answer/17094296)
- [Gems-to-Skills transition](https://support.google.com/gemini/answer/18560919)

---

# 15. Connected Apps and Google Workspace Integrations

## What are Connected Apps?

Connected Apps allow Gemini to interact with supported Google services and other integrations, subject to account permissions and availability.

Depending on the connection, Gemini may be able to retrieve information or perform supported actions.

## Google service examples

| Service | Example use |
|---|---|
| Gmail | Find or summarize email information |
| Google Drive | Find and summarize supported files |
| Google Docs | Work with supported document content |
| Google Calendar | Find or manage supported events |
| Google Tasks | Retrieve or manage tasks |
| Google Keep | Work with supported notes and lists |
| Google Photos | Use supported photo workflows |
| GitHub | Understand an imported repository in supported experiences |

The precise capabilities are not identical across personal, work and school accounts.

## Gemini inside Workspace

Google Workspace has Gemini experiences in products such as:

- Gmail
- Docs
- Sheets
- Slides
- Meet
- Drive
- Chat
- Forms
- Vids

Examples include drafting and summarizing emails, refining documents, analysing spreadsheet data, generating presentation content and assisting with meetings.

Access depends on the Workspace edition, Google AI plan, administrator settings and regional availability.

## Example prompt

```text
Using my connected Google Workspace information:

1. Find emails about my upcoming project.
2. Summarize the important decisions.
3. Identify deadlines.
4. Find related Drive documents.
5. Draft a project checklist.

Do not send emails or change files without my approval.
```

## Conceptual architecture

```text
User Request
     |
     v
Gemini
     |
     v
Select Supported Connected App
     |
     v
Check Account and Permissions
     |
     v
Google / External Service
     |
     v
Return Supported Information or Action Result
     |
     v
Gemini Response
```

## Third-party connectors

Some Workspace editions support connectors for external services. Availability may require an eligible subscription and a separate third-party account.

## Security considerations

- Review connected app permissions.
- Use the correct Google account.
- Check administrator restrictions.
- Avoid unnecessary access to sensitive data.
- Review actions before allowing changes.
- Revoke connections you no longer need.

Official guides:
- [Connect Google Workspace to Gemini Apps](https://support.google.com/gemini/answer/15229592)
- [Gemini in Google Workspace](https://support.google.com/a/users/answer/15146419)

---

# 16. Notebooks and Long-Term Projects

## What are Gemini Notebooks?

Gemini Apps provides notebook-oriented organization for supported research and project workflows. Availability and capabilities depend on the account and rollout.

A notebook can help keep related material organized for continued work. Do not assume it has all the capabilities of a general-purpose database or project-management system.

## NotebookLM: a related Google product

NotebookLM is a separate Google AI research and learning product. It is designed around user-provided sources and can help users ask questions about those sources, create summaries and produce supported learning outputs such as Audio Overviews.

## Example: AI Learning Lab

Organize your learning work around:

```text
AI Learning Lab/
|
+-- AI Models/
|
+-- AI Chatbots/
|
+-- AI Automation/
|
+-- AI Agents/
|
+-- APIs and SDKs/
|
+-- MCP/
|
+-- AI Projects/
|
+-- Learning Notes/
|
+-- Research Sources/
```

This is an example external folder structure, not a claim that the Gemini app creates these folders automatically.

## Powerful use cases

- Academic research
- Long-term learning
- Document collections
- Project planning
- Technical documentation
- Research notes
- Source-based question answering

## Example prompt

```text
Help me organize my AI learning project.

For each topic:
1. List the source materials.
2. Summarize what I have learned.
3. Identify unanswered questions.
4. Suggest the next practical exercise.
5. Track completed projects in a structured checklist.
```

## Limitations

- Notebooks and chats are not interchangeable.
- Context and file limits apply.
- NotebookLM is a separate product with its own features and limits.
- Always verify source-grounded answers against original documents.

Official starting points:
- [Gemini Apps Help](https://support.google.com/gemini/)
- [NotebookLM](https://notebooklm.google.com/)

---

# 17. Gemini Agent and Multi-Step Tasks

## What is an AI agent?

An AI agent is a system that uses a model, tools and an execution loop to work toward a goal.

Unlike a basic chatbot interaction, an agent may plan intermediate steps, use tools, inspect results and continue working.

## Gemini agent capabilities

Gemini Apps includes agent-oriented task experiences in supported accounts. These can help with multi-step workflows using available sources and connected services.

Examples documented by Google include tasks involving inbox organization, research, creating files and monitoring certain information.

The exact tools, permissions and actions depend on the user's account and enabled features.

## Chatbot versus agent

| Chatbot | Agent |
|---|---|
| Primarily responds to requests | Can work toward a goal |
| Often answers in one interaction | Can execute multiple steps |
| May not use external tools | Can use supported tools |
| User may direct each step | Can manage intermediate steps |
| Produces information | May also perform supported actions |

## Conceptual agent loop

```text
Goal
 |
 v
Plan
 |
 v
Choose Tool
 |
 v
Execute Action
 |
 v
Inspect Result
 |
 v
Continue / Adjust Plan
 |
 v
Verify Completion
 |
 v
Present Result
```

## Example

```text
Research 15 AI tools for students.

For each:
1. Find the official website.
2. Identify main capabilities.
3. Check free-plan availability.
4. Compare pricing.
5. Find developer API support.
6. Organize results in a table.
7. Create a report with sources.

Do not sign up for services or purchase anything.
```

## Important technical concepts

- Agent loop
- Planning
- Tool calling
- State management
- Context management
- Permissions
- Error recovery
- Human approval
- Verification

## Limitations

- Agents can misunderstand goals.
- Websites and tools may fail.
- Actions may require explicit approval.
- A completed workflow can still contain errors.
- Financial, account and irreversible actions require special care.

Official guide: [Manage tasks and workflows in Gemini Apps](https://support.google.com/gemini/answer/17094507).

---

# 18. Canvas: Documents, Apps and Prototyping

## What is Canvas?

Canvas is a Gemini workspace for creating and refining content in a more interactive environment than a standard chat.

Depending on availability, it can help users work with:

- Documents
- Writing
- Code
- Interactive prototypes
- Small applications
- Content revisions

Google's help documentation describes Canvas as a way to create documents, apps and more.

## Example: Build a simple application

```text
Create a student task manager.

Requirements:
- Modern responsive interface.
- Add and delete tasks.
- Mark tasks complete.
- Filter by status.
- Save tasks locally.
- Show a task counter.

Use HTML, CSS and JavaScript.
Keep the code organized.
Explain how to run the project.
```

## Canvas versus a normal chat

| Normal chat | Canvas |
|---|---|
| Conversation-first | Artifact-first workspace |
| Good for questions and explanations | Good for iteratively editing content |
| Output is primarily conversational | Output can be a working draft or prototype |
| Changes often require another prompt | Supports focused editing workflows |

## Canvas versus AI Studio

| Canvas | Google AI Studio |
|---|---|
| Gemini app creation workspace | Developer model and application prototyping platform |
| Useful for content and lightweight prototypes | Useful for testing models and building AI-powered apps |
| Less developer configuration | More API and model-oriented controls |

## Limitations

- A prototype is not automatically production-ready.
- Generated code needs testing.
- Some features may not be available in every account.
- Complex applications may require a full development environment.
- Review security, accessibility and data handling before deployment.

Official guide: [Create docs, apps and more with Canvas](https://support.google.com/gemini/answer/16047321).

---

# 19. Tasks, Schedules and Automation

## What are Gemini Tasks?

Gemini provides task-oriented experiences that can manage multi-step goals in supported accounts.

## What are Schedules?

Schedules can arrange for supported tasks or actions to run at a specified time or in response to supported conditions.

The exact scheduling options depend on the current product experience.

## What are Skills in automation?

Skills provide reusable instructions that describe how Gemini should carry out a recurring kind of task.

Google describes these as three building blocks:

| Building block | Meaning |
|---|---|
| Task | What should be accomplished |
| Schedule | When or under what condition it should run |
| Skill | How the work should be performed |

## Example

```text
Task:
Help me stay updated on AI developments.

Schedule:
Every weekday morning at 8 AM.

Skill:
Use reliable sources, prioritize official announcements,
summarize the main developments and include source links.
```

## Other automation examples

- Recurring research summaries
- Inbox organization
- Travel monitoring
- Learning reminders
- Task-list preparation
- Supported file generation
- Event-based notifications

## Gemini automation versus workflow platforms

| Gemini task workflows | Traditional automation platforms |
|---|---|
| Natural-language task instructions | Explicit trigger/action workflows |
| AI can interpret context | Usually structured conditions and data |
| Uses supported Gemini tools | Uses platform-specific integrations |
| May require user approval | Can run configured workflows automatically |
| Availability depends on Gemini account | Availability depends on platform plan |

## Limitations

- Schedules may require specific permissions.
- A task may not run if its required integration is unavailable.
- Background execution is not guaranteed for every task type.
- Important actions should be reviewed.
- This is not a replacement for every capability of platforms such as n8n or Make.

Official guides:
- [Manage tasks and workflows](https://support.google.com/gemini/answer/17094507)
- [Create and manage schedules](https://support.google.com/gemini/answer/17094507)

---

# 20. Computer and Browser Interaction

## What is computer interaction?

Some Gemini agent experiences can interact with supported websites or applications through authorized browser or computer workflows.

This is different from a model merely describing what a user should click.

## Potential supported tasks

Depending on the product and permissions:

- Navigate supported websites.
- Retrieve information.
- Interact with visible interface elements.
- Complete supported multi-step workflows.
- Work with connected applications.
- Monitor or manage supported remote-computer sessions.

## API automation versus computer use

| API automation | Computer interaction |
|---|---|
| Uses structured endpoints | Interacts with graphical interfaces |
| Requires API support | Can work through supported UI workflows |
| Often predictable | Sensitive to interface changes |
| Structured request and response | Visual and interaction-based process |

## Example

```text
Open the official documentation website.
Find the installation instructions.
Summarize the required commands.
Do not install software or change system settings.
```

## Safety

- Review browser and app permissions.
- Do not expose passwords or authentication codes.
- Require approval for purchases and irreversible actions.
- Check the destination before submitting forms.
- Monitor remote sessions when supported.

## Limitations

- Websites can change their layout.
- Some actions are blocked.
- Authentication may require user interaction.
- UI automation is less predictable than a well-designed API.
- Not every Gemini account has computer interaction features.

Official help: [Gemini Apps Help](https://support.google.com/gemini/).

---

# 21. Model Context Protocol (MCP) and Tool Integration

## What is MCP?

Model Context Protocol (MCP) is an open protocol for connecting AI applications to external tools and data sources.

It provides a standardized way for an AI application to discover and interact with capabilities exposed by an MCP server.

MCP is not a Gemini-only technology.

## MCP architecture

```text
                 AI HOST
                    |
                    v
                MCP CLIENT
                    |
                    v
                MCP SERVER
                    |
          +---------+---------+
          |         |         |
          v         v         v
        Tools    Resources   Prompts
          |         |         |
          +---------+---------+
                    |
                    v
           External Systems
         APIs / Files / Databases
```

## Important MCP concepts

| Concept | Purpose |
|---|---|
| Host | AI application that uses MCP |
| Client | Communicates with an MCP server |
| Server | Exposes capabilities |
| Tools | Actions an AI application can invoke |
| Resources | Data exposed by a server |
| Prompts | Reusable prompt templates |

## Gemini and MCP

Google's developer ecosystem and supported Gemini experiences can connect to external tools through supported integration mechanisms. Exact MCP support depends on the product: consumer Gemini app, AI Studio, developer SDK, Antigravity or a custom application.

Do not assume that an MCP server can automatically be connected to every Gemini product.

## Example project

Build an MCP server that exposes safe student-information tools:

```text
Tools:
- search_courses
- find_assignments
- get_class_schedule
- search_study_materials
```

A compatible AI client can discover and use those tools according to its configuration and permissions.

## MCP versus API

| API | MCP |
|---|---|
| Application-specific interface | Standardized protocol for AI-tool connectivity |
| Defines endpoints and data contracts | Defines a common client/server interaction pattern |
| Often called directly by application code | Exposes tools and resources to compatible AI clients |
| Can be used without an AI model | Designed to support AI application integrations |

## Security

- Only connect trusted MCP servers.
- Review the tools a server exposes.
- Limit permissions.
- Validate tool arguments.
- Protect credentials.
- Treat tool outputs as untrusted input.
- Require confirmation for sensitive actions.

Official resource: [Model Context Protocol](https://modelcontextprotocol.io/).

---

# 22. Gemini API, Google AI Studio and SDKs

## What is the Gemini API?

The Gemini API allows developers to integrate supported Gemini models into their own applications.

The Gemini app is a ready-to-use product. The API is a developer interface.

## What is Google AI Studio?

Google AI Studio is Google's environment for experimenting with supported generative AI models and prototyping applications.

It can help developers:
- Test prompts.
- Explore available models.
- Experiment with multimodal input.
- Configure supported tools.
- Prototype applications.
- Obtain API setup guidance and code examples.

AI Studio is not the same as the Gemini consumer app or Vertex AI.

## ChatGPT-style application architecture

```text
             YOUR APPLICATION
                    |
                    v
              USER INTERFACE
                    |
                    v
             YOUR BACKEND
                    |
                    v
             GEMINI API CLIENT
                    |
                    v
              GEMINI API
                    |
                    v
               MODEL OUTPUT
                    |
                    v
             YOUR APPLICATION
```

Keep API keys on a trusted backend or use an officially supported secure approach. Do not expose long-lived API secrets in public browser code or GitHub repositories.

## Important API concepts

### 1. API keys

Credentials used to authenticate supported API requests. Protect them as secrets.

### 2. Models

The model identifier specifies which supported model should process the request.

### 3. SDKs

Libraries that simplify communication with the API.

### 4. JSON

A structured format commonly used for requests and responses.

### 5. Function calling

Allows the model to request that your application execute a declared function. Your application remains responsible for executing and validating that function.

### 6. Streaming

Allows output to be delivered progressively.

### 7. Structured outputs

Allows supported requests to constrain model output to a defined structure, such as JSON Schema.

### 8. System instructions

Provide higher-level guidance for model behaviour.

### 9. Multimodal input

Allows supported requests to include text and media.

### 10. Grounding

Connects supported model requests to external information, such as Google Search.

## Other Gemini API capabilities

Depending on model and API support:

- Google Search grounding
- URL context
- Code execution
- Function calling
- Structured outputs
- File handling
- Context caching
- Batch processing
- Live API
- Embeddings
- Multimodal generation and analysis

Each capability has its own supported models, restrictions and billing rules. Check the relevant documentation before implementing it.

## Python example

Install the current Google Gen AI SDK:

```bash
pip install google-genai
```

Example:

```python
from google import genai
import os

client = genai.Client(
    api_key=os.environ["GEMINI_API_KEY"]
)

response = client.models.generate_content(
    model="YOUR_SUPPORTED_MODEL_ID",
    contents="Explain AI automation to a beginner."
)

print(response.text)
```

Replace `YOUR_SUPPORTED_MODEL_ID` with a currently supported model ID from the official model documentation.

## Windows PowerShell environment variable

```powershell
$env:GEMINI_API_KEY="YOUR_API_KEY"
```

For persistent development environments, use a secure secret manager or environment configuration appropriate to your deployment.

## Powerful projects

- AI chatbot
- AI-powered website
- Document summarizer
- Customer-support assistant
- Multimodal question-answering app
- Automated report generator
- Personal learning assistant
- Tool-using AI agent

## Billing

Gemini API billing is separate from Google AI consumer subscriptions. API pricing, free usage, quotas and rate limits depend on the model, project, region and billing configuration.

## Limitations

- API access and model availability can change.
- Rate limits apply.
- Input and output limits vary.
- Model output is not guaranteed to be correct.
- Tool calls must be implemented and validated by the developer.
- API keys must never be committed to public repositories.

Official resources:
- [Google AI Studio](https://aistudio.google.com/)
- [Gemini API documentation](https://ai.google.dev/gemini-api/docs)
- [Gemini API quickstart](https://ai.google.dev/gemini-api/docs/quickstart)
- [Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing)
- [Google Gen AI SDK](https://github.com/googleapis/python-genai)

---

# 23. Google Cloud Vertex AI and Enterprise Development

## What is Vertex AI?

Vertex AI is Google Cloud's managed platform for building, deploying and operating machine-learning and generative AI applications.

It provides a cloud development and operational environment for supported models and AI workloads.

Gemini models can be accessed through Google Cloud's supported model platform, subject to model and region availability.

## Vertex AI versus Google AI Studio

| Google AI Studio | Vertex AI |
|---|---|
| Model experimentation and prototyping | Managed cloud AI platform |
| Developer-friendly model playground | Enterprise development and operations |
| Gemini API-oriented workflows | Google Cloud project and service workflows |
| Useful for learning and prototypes | Useful for governed production systems |

## Common enterprise capabilities

Depending on the Google Cloud services and configuration:

- Model access
- Application development
- Authentication and IAM
- Cloud deployment
- Monitoring
- Logging
- Security controls
- Data governance
- Enterprise integrations
- Model evaluation and operational management

## Example architecture

```text
              BUSINESS APPLICATION
                      |
                      v
                APPLICATION API
                      |
                      v
                 VERTEX AI
                      |
             +--------+--------+
             |                 |
             v                 v
         GEMINI MODEL       OTHER TOOLS
             |                 |
             +--------+--------+
                      |
                      v
              BUSINESS DATA
                      |
                      v
             MONITORING / SECURITY
```

This is a conceptual architecture. Production designs must follow the actual Google Cloud service documentation.

## When should you use Vertex AI?

Consider it when you need:
- Google Cloud integration.
- Enterprise identity and access management.
- Production deployment infrastructure.
- Governance and monitoring.
- Cloud-based application operations.
- A managed environment for supported AI models.

## Limitations

- Cloud configuration can be complex.
- Billing is separate from consumer Gemini subscriptions.
- Model availability varies by region.
- IAM and security require careful configuration.
- Production systems need evaluation, monitoring and incident planning.

Official resource: [Vertex AI generative AI documentation](https://cloud.google.com/vertex-ai/generative-ai/docs).

---

# 24. Gemini Feature and Product Comparison

| No. | Feature / Product | Main purpose |
|---:|---|---|
| 1 | Gemini models | AI intelligence |
| 2 | Prompt engineering | Control model instructions |
| 3 | Memory and personalization | Tailor supported responses |
| 4 | Search and grounding | Use external information |
| 5 | Deep Research | Multi-source investigation |
| 6 | Learning tools | Guided study and practice |
| 7 | File uploads | Document and media understanding |
| 8 | Data analysis | Analyse information and datasets |
| 9 | Coding assistance | Software development support |
| 10 | Antigravity | Agent-oriented development |
| 11 | Image generation | Create and edit images |
| 12 | Gemini Live | Real-time voice interaction |
| 13 | Video generation | Create supported video outputs |
| 14 | Gems / Skills | Reusable custom instructions |
| 15 | Connected Apps | Access supported external services |
| 16 | Workspace with Gemini | AI in productivity applications |
| 17 | Notebooks / NotebookLM | Organize and investigate sources |
| 18 | Agent tasks | Multi-step execution |
| 19 | Canvas | Create and refine artifacts |
| 20 | Tasks and Schedules | Recurring or conditional workflows |
| 21 | Computer interaction | Supported UI automation |
| 22 | MCP | Standardized tool connectivity |
| 23 | Gemini API | Programmatic model access |
| 24 | Google AI Studio | Experiment and prototype |
| 25 | Vertex AI | Managed cloud AI development |

## Which product should you use?

| Goal | Recommended starting point |
|---|---|
| Ask questions and learn | Gemini app |
| Talk naturally with AI | Gemini Live |
| Investigate a broad topic | Deep Research |
| Create flashcards and quizzes | Gemini learning tools |
| Work with Google documents | Gemini in Workspace / Connected Apps |
| Create a reusable assistant workflow | Skills |
| Build a quick prototype | Google AI Studio |
| Add Gemini to your application | Gemini API |
| Build a managed cloud AI solution | Vertex AI |
| Delegate software engineering work | Google Antigravity |
| Research a collection of supplied sources | NotebookLM |

---

# 25. Practical Project: Build Your Own Gemini Learning Assistant

## Project objective

Create a specialized learning assistant that helps you study AI, automation, software development and emerging technologies.

## Features to practise

- Prompt engineering
- Gemini model selection
- Deep Research
- Learning tools
- File uploads
- Connected Apps
- Skills
- Canvas
- Google AI Studio
- Gemini API

## Step 1: Create a learning workspace

Use a Gemini notebook or a separate Google Drive folder to organize your study materials.

Suggested name:

`My Gemini Learning Lab`

Suggested folders:

```text
My Gemini Learning Lab/
|
+-- Gemini Models/
|
+-- Prompt Engineering/
|
+-- AI Research/
|
+-- AI Automation/
|
+-- AI Agents/
|
+-- Gemini API/
|
+-- MCP/
|
+-- AI Projects/
|
+-- Learning Notes/
```

## Step 2: Create a reusable Skill

Name:

`AI Learning Mentor`

Instructions:

```text
You are my AI technology mentor.

Teach me:
- AI models.
- AI chatbots.
- Multimodal AI.
- AI automation.
- AI agents.
- APIs and SDKs.
- MCP.
- AI application development.

For every topic explain:
1. What it is.
2. Why it exists.
3. How it works.
4. Technical concepts.
5. Real-world applications.
6. Free versus paid access.
7. Limitations.
8. A practical project.
9. A knowledge-check quiz.

Prefer official documentation for current product facts.
Separate verified information from assumptions.
Teach one topic at a time.
```

## Step 3: Start the first lesson

```text
Teach me how Google Gemini works.

Explain:
- Tokens.
- Transformers.
- Context windows.
- Inference.
- Reasoning.
- Multimodal models.
- Tool calling.
- Grounding.

Use simple diagrams and practical examples.
Clearly distinguish general AI concepts from Google's
documented implementation details.
```

## Step 4: Practise research

Use Deep Research to investigate an AI topic.

Ask for:
- Official sources.
- Product comparisons.
- Technical capabilities.
- Limitations.
- Citations.
- A summary of unresolved questions.

## Step 5: Practise learning tools

Generate:
- A 10-question quiz.
- 20 flashcards.
- A study guide.
- A practice test.

Check the generated answers against reliable sources.

## Step 6: Build a small application

Use Google AI Studio to prototype an application. Then, if appropriate, use the Gemini API to integrate model functionality into your own project.

## Step 7: Record your progress

Track:

- Models studied.
- Features tested.
- Technical concepts learned.
- Projects completed.
- API experiments.
- Questions to investigate.
- Skills developed.

---

# 26. Technical Exercises and Learning Roadmap

## Beginner level

1. What is Google Gemini?
2. What is the difference between a model and a product?
3. What is prompt engineering?
4. What is multimodal AI?
5. What is Gemini Live?
6. What is grounding?
7. What is Deep Research?
8. What are file uploads used for?
9. What is the difference between a Gem and a Skill?
10. What is Google AI Studio?

## Intermediate level

11. What is a context window?
12. What is a token?
13. What is a multimodal input?
14. What is Google Search grounding?
15. How does function calling work?
16. What is the difference between Canvas and AI Studio?
17. What are Connected Apps?
18. What is an AI agent loop?
19. What is the difference between a Task, Schedule and Skill?
20. What is the Gemini API?

## Advanced level

21. What is an SDK?
22. What is structured output?
23. What is context caching?
24. What is the Gemini Live API?
25. What is MCP?
26. How does MCP differ from a traditional API?
27. What is Google Antigravity?
28. What is Vertex AI?
29. What is the difference between model inference and model training?
30. How should an application validate model-generated tool calls?

## Challenge project

Build a basic Gemini-powered application.

Requirements:

- Simple web interface.
- User input.
- Gemini API integration.
- Response display.
- Loading state.
- Error handling.
- Secure API-key configuration.
- Basic documentation.
- At least one automated test.

## Recommended learning roadmap

| Stage | Topic | Difficulty |
|---|---|---|
| 1 | Gemini ecosystem | Beginner |
| 2 | Models and model selection | Beginner |
| 3 | Prompt engineering | Beginner |
| 4 | Personalization and memory | Beginner |
| 5 | Search and Deep Research | Beginner |
| 6 | Learning tools | Beginner |
| 7 | File analysis | Beginner |
| 8 | Data analysis | Intermediate |
| 9 | Coding assistance | Intermediate |
| 10 | Image, audio and video | Intermediate |
| 11 | Gems and Skills | Intermediate |
| 12 | Connected Apps and Workspace | Intermediate |
| 13 | Notebooks and Canvas | Intermediate |
| 14 | Agents and task workflows | Advanced |
| 15 | Computer interaction | Advanced |
| 16 | MCP | Advanced |
| 17 | Google AI Studio | Intermediate |
| 18 | Gemini API and SDKs | Advanced |
| 19 | Vertex AI | Advanced |
| 20 | Production AI application | Advanced |

## Recommended learning method

For every feature:

1. Understand what it is.
2. Learn how it works.
3. Identify the technical concepts.
4. Check current availability and access requirements.
5. Try the feature.
6. Complete a practical exercise.
7. Build a mini-project.
8. Verify the results.
9. Document what you learned.

---

# 27. Official Resources

Prefer Google's official documentation for current product behaviour, pricing, model identifiers and technical implementation.

## Gemini consumer products

| Resource | Link |
|---|---|
| Gemini app | https://gemini.google.com/ |
| Gemini Apps Help | https://support.google.com/gemini/ |
| Gemini model information | https://support.google.com/gemini/answer/14517446 |
| Gemini product updates | https://gemini.google.com/updates |
| Google AI plans | https://one.google.com/intl/en_in/about/google-ai-plans/ |

## Gemini features

| Resource | Link |
|---|---|
| Deep Research | https://support.google.com/gemini/answer/15719111 |
| File uploads | https://support.google.com/gemini/answer/14903178 |
| Gemini Live | https://support.google.com/gemini/answer/15274899 |
| Learning and quizzes | https://support.google.com/gemini/answer/16275879 |
| Skills | https://support.google.com/gemini/answer/17094296 |
| Gems transition | https://support.google.com/gemini/answer/18560919 |
| Connected Apps | https://support.google.com/gemini/answer/15229592 |
| Google Workspace with Gemini | https://support.google.com/a/users/answer/15146419 |

## Developer platform

| Resource | Link |
|---|---|
| Google AI Studio | https://aistudio.google.com/ |
| Gemini API documentation | https://ai.google.dev/gemini-api/docs |
| Gemini API quickstart | https://ai.google.dev/gemini-api/docs/quickstart |
| Gemini API models | https://ai.google.dev/gemini-api/docs/models |
| Gemini API pricing | https://ai.google.dev/gemini-api/docs/pricing |
| Gemini API tools | https://ai.google.dev/gemini-api/docs/tools |
| Google Gen AI Python SDK | https://github.com/googleapis/python-genai |
| Google AI for Developers | https://ai.google.dev/ |

## Google Cloud and development

| Resource | Link |
|---|---|
| Vertex AI generative AI | https://cloud.google.com/vertex-ai/generative-ai/docs |
| Google Antigravity | https://antigravity.google/ |
| Google Developers Blog | https://developers.googleblog.com/ |
| Model Context Protocol | https://modelcontextprotocol.io/ |
| NotebookLM | https://notebooklm.google.com/ |

---

## Important Notes

- Gemini is both a model family and a collection of products. Do not treat all Gemini features as one application.
- Product features, model names and subscription benefits change.
- Free and paid access can differ by country, account type and rollout.
- Google AI consumer subscriptions and Gemini API billing are separate.
- Google Workspace features can require eligible editions or administrator approval.
- Connected Apps require appropriate permissions.
- Skills and the transition from Gems have account-specific availability and dates.
- API model IDs and supported tools must be checked in current developer documentation.
- Google AI Studio and Vertex AI serve different development needs.
- Generated answers, images, videos and code should be reviewed.
- Never publish API keys, passwords, access tokens or private credentials in a public repository.
- Do not assume that an AI agent has completed an action until the application confirms it.
- For high-impact decisions, independently verify important information.

---

## Final Goal

By completing this masterclass, you should understand:

- What Google Gemini is and how its ecosystem is organized.
- How Gemini models and multimodal AI work at a conceptual level.
- How to write advanced prompts.
- How to use Search, grounding and Deep Research.
- How to use Gemini for learning and study.
- How to analyse files and supported datasets.
- How to work with image, audio and video AI.
- How Gemini Live works as a user experience.
- How Skills customize recurring workflows.
- How Gemini connects with Google Workspace.
- How to use Canvas and notebooks.
- How agent tasks and schedules work.
- How MCP connects AI applications to external tools.
- How to prototype with Google AI Studio.
- How to build applications with the Gemini API.
- How Vertex AI supports managed cloud AI development.
- How to evaluate, test and secure AI-powered applications.

**The ultimate goal is not just to become a good Gemini user. It is to become someone who can understand, operate, integrate and build with Google's AI ecosystem.**
