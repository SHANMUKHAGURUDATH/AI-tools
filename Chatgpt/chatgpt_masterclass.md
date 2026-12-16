# ChatGPT Masterclass – Complete Feature Guide by Panangipalli Shanmukha GuruDath

> **A technical deep dive into the ChatGPT ecosystem: AI models, tools, agents, automation, development, integrations and productivity.**

**Learning level:** Beginner to Advanced  
**Purpose:** Understand ChatGPT beyond ordinary conversations and learn how to use its powerful capabilities to build real-world projects.

---

## Table of Contents

1. [Introduction to ChatGPT](#1-introduction-to-chatgpt)
2. [AI Models and Model Selection](#2-ai-models-and-model-selection)
3. [Prompt Engineering](#3-prompt-engineering)
4. [Memory and Personalization](#4-memory-and-personalization)
5. [ChatGPT Search](#5-chatgpt-search)
6. [Deep Research](#6-deep-research)
7. [Study Mode](#7-study-mode)
8. [File Uploads and Document Intelligence](#8-file-uploads-and-document-intelligence)
9. [Advanced Data Analysis](#9-advanced-data-analysis)
10. [Coding and Codex](#10-coding-and-codex)
11. [Image Generation and Editing](#11-image-generation-and-editing)
12. [Voice Mode and Audio](#12-voice-mode-and-audio)
13. [Video Understanding](#13-video-understanding)
14. [Custom GPTs and GPT Store](#14-custom-gpts-and-gpt-store)
15. [Apps, Plugins and Integrations](#15-apps-plugins-and-integrations)
16. [Projects](#16-projects)
17. [Agent Mode](#17-agent-mode)
18. [ChatGPT Work](#18-chatgpt-work)
19. [Scheduled Tasks and Reminders](#19-scheduled-tasks-and-reminders)
20. [Computer Use](#20-computer-use)
21. [Model Context Protocol (MCP)](#21-model-context-protocol-mcp)
22. [OpenAI API and SDKs](#22-openai-api-and-sdks)
23. [ChatGPT Feature Comparison](#23-chatgpt-feature-comparison)
24. [Practical Project](#24-practical-project)
25. [Technical Exercises](#25-technical-exercises)
26. [Learning Roadmap](#26-learning-roadmap)
27. [Official Resources](#27-official-resources)

---

# 1. Introduction to ChatGPT

ChatGPT is much more than a chatbot.

It is an AI platform that combines:

- Large Language Models (LLMs)
- Reasoning capabilities
- Multimodal AI
- Web search
- Data analysis
- Image generation
- Voice interaction
- Coding assistance
- AI agents
- External integrations
- Application development capabilities

### Three important concepts

| Concept | Meaning | Example |
|---|---|---|
| AI Model | The intelligence that processes information and generates responses | GPT models |
| AI Tool | A capability that the model can use | Web search, code execution |
| Platform Feature | A complete experience combining models and tools | Projects, Custom GPTs, Agent Mode |

### Basic ChatGPT architecture

```text
                  USER
                    |
                    v
             CHATGPT INTERFACE
                    |
                    v
             AI MODEL LAYER
                    |
          +---------+---------+
          |         |         |
          v         v         v
        Text     Reasoning  Multimodal
          |         |         |
          +---------+---------+
                    |
                    v
               TOOL LAYER
                    |
       +------------+------------+
       |            |            |
       v            v            v
   Web Search   Data Analysis  Image Tools
       |            |            |
       +------------+------------+
                    |
                    v
              FINAL RESPONSE
```

This is a conceptual architecture. The actual implementation can involve multiple models, services, tool calls and orchestration components.

---

# 2. AI Models and Model Selection

## What are AI models?

An AI model is a trained computational system that processes input and produces output.

ChatGPT uses OpenAI's GPT model family.

### Important categories of AI models

| Model category | Purpose |
|---|---|
| General-purpose models | Everyday conversations and tasks |
| Reasoning models | Complex logic and problem-solving |
| Multimodal models | Process different types of input |
| Coding-oriented models | Software development and debugging |
| Image-generation models | Create and edit images |
| Speech models | Speech recognition and generation |

### Model selection

Depending on your account and availability, ChatGPT may offer different model choices and modes.

- Instant: Fast everyday responses.
- Thinking: More effort for difficult problems.
- Different model versions: Different capability and performance profiles.
- Reasoning effort settings: Available on eligible paid plans.

### What is reasoning?

Reasoning is the process of working through a problem rather than immediately producing an answer.

Example:

```text
Problem:
Create a student attendance management system.

A reasoning-oriented model can:
1. Understand the requirements.
2. Identify necessary features.
3. Design the database.
4. Plan the application architecture.
5. Generate implementation code.
6. Identify possible errors.
7. Suggest tests.
```

### Free vs Paid

Access depends on subscription, usage limits and product availability.

Free and Go users have Instant and a Think option for harder questions. Eligible paid users can access additional model choices and reasoning effort settings.

### Limitations

- Models can produce incorrect information.
- A larger or more capable model is not automatically correct.
- Model availability changes.
- Different models can have different usage limits.

---

# 3. Prompt Engineering

## What is prompt engineering?

Prompt engineering is the practice of writing effective instructions for AI models.

A well-structured prompt improves clarity, consistency and usefulness.

### Six components of a powerful prompt

| Component | Purpose |
|---|---|
| Role | Defines the AI's role |
| Objective | Describes the task |
| Context | Provides background information |
| Constraints | Defines rules and limitations |
| Output format | Specifies the response structure |
| Examples | Demonstrates expected results |

### Weak prompt

```text
Teach me Python.
```

### Advanced prompt

```text
ROLE:
Act as a senior Python instructor.

OBJECTIVE:
Teach me Python from beginner to intermediate.

CONTEXT:
I am a college student with basic computer knowledge.

CONSTRAINTS:
- Use simple explanations.
- Avoid unexplained technical terminology.
- Include practical examples.
- Teach one topic at a time.

OUTPUT:
1. Concept
2. Explanation
3. Code example
4. Real-world application
5. Practice exercise
6. Quiz
```

### Advanced prompting techniques

1. Role prompting
2. Context-rich prompting
3. Few-shot prompting
4. Structured output prompting
5. Step-by-step task decomposition
6. Constraint-based prompting
7. Iterative refinement

### Practical applications

- Personal tutors
- Business assistants
- Coding assistants
- Research assistants
- Document generators
- Automated content workflows

### Hands-on exercise

Create a prompt that turns ChatGPT into a personal computer science tutor.

Ask it to teach one topic, provide a code example and test your understanding.

---

# 4. Memory and Personalization

## What is ChatGPT Memory?

Memory allows ChatGPT to use relevant information from previous interactions to personalize responses.

### Important concepts

- Memory summary: Useful information retained about the user.
- Chat history context: Relevant information from previous conversations, where supported.
- Personalization: Adapting responses based on relevant context.

### How it works conceptually

```text
Previous Conversations
          |
          v
  Relevant Information
          |
          v
   Memory System
          |
          v
  Future Conversation
          |
          v
  Personalized Response
```

Memory does not mean that the underlying AI model is retrained after every conversation.

### Example

Remembered context:

```text
I am learning AI automation.
I use Windows.
I prefer free tools.
I am new to APIs.
```

Future request:

```text
Suggest a beginner AI automation project.
```

The assistant can use relevant context to recommend an appropriate project.

### Practical applications

- Personalized learning
- Long-term projects
- Writing preferences
- Recurring workflows
- Learning progress

### Limitations

- Memory is not a perfect database.
- It can omit or misunderstand information.
- Availability depends on account settings and product support.
- Sensitive information should be handled carefully.

---

# 5. ChatGPT Search

## What is ChatGPT Search?

Search allows ChatGPT to retrieve current information from the web and produce answers supported by sources.

### How it works

```text
User Question
      |
      v
Identify Search Requirement
      |
      v
Search the Web
      |
      v
Retrieve Relevant Pages
      |
      v
Extract Useful Information
      |
      v
Generate Answer
      |
      v
Provide Citations
```

### Powerful use cases

- Research new AI tools.
- Compare subscription plans.
- Find official documentation.
- Investigate companies.
- Check current technology developments.
- Find tutorials and learning resources.

### Example prompt

```text
Find 10 free AI automation tools.

For every tool, provide:

1. Official website
2. Main purpose
3. Free-plan limitations
4. Paid-plan availability
5. API availability
6. Best beginner project

Prefer official documentation.
```

### Free vs Paid

Search availability and usage limits depend on the ChatGPT plan.

### Limitations

- Search results can be incomplete.
- Some websites block automated access.
- Information may be outdated.
- Sources must be checked for reliability.

---

# 6. Deep Research

## What is Deep Research?

Deep Research is designed for complex investigations involving multiple sources.

It can gather information, compare evidence and prepare detailed reports with citations.

### Search vs Deep Research

| Feature | Search | Deep Research |
|---|---|---|
| Main purpose | Find information | Investigate complex topics |
| Speed | Generally faster | Generally takes longer |
| Scope | Specific questions | Broad research objectives |
| Output | Short answers | Detailed reports |
| Source synthesis | More limited | More extensive |

### How it works

```text
Research Objective
        |
        v
Investigation Planning
        |
        v
Search Multiple Sources
        |
        v
Gather Information
        |
        v
Compare Evidence
        |
        v
Synthesize Findings
        |
        v
Generate Cited Report
```

### Powerful use cases

- Market research
- Academic research
- Technology comparisons
- Competitor analysis
- Industry reports
- Product research

### Example project

```text
Research the AI automation industry.

Investigate:

- 30 automation platforms
- Their features
- Pricing
- Free plans
- API support
- AI capabilities
- Beginner friendliness
- Business applications

Compare the tools and recommend the best five
for a college student.
```

### Free vs Paid

Access and usage allowances vary by plan.

### Limitations

- It can overlook relevant sources.
- It can misinterpret evidence.
- Research findings require verification.
- A detailed report does not automatically mean an accurate report.

---

# 7. Study Mode

## What is Study Mode?

Study Mode is designed to help users understand topics through guided explanations and interactive learning.

### Features

- Guided explanations
- Interactive questions
- Practice exercises
- Knowledge checks
- Step-by-step learning
- Personalized tutoring experiences

### Powerful use cases

- Programming education
- Mathematics
- Exam preparation
- Technical interview preparation
- Language learning
- Computer science education

### Example prompt

```text
Teach me computer networks.

Use a beginner-friendly teaching approach.

Do not give me every answer immediately.

Explain one concept at a time.
Ask questions to check my understanding.
Provide a small exercise after every concept.
```

### Free vs Paid

Availability and usage depend on product support and plan.

### Limitations

Study Mode is not a replacement for textbooks, instructors or independent practice.

---

# 8. File Uploads and Document Intelligence

## What does it do?

ChatGPT can process supported files and use their contents to answer questions.

### Supported file types

Depending on the feature and environment:

- PDF
- DOCX
- PPTX
- XLSX
- CSV
- TXT
- Images

### Powerful capabilities

1. Summarize documents.
2. Extract important information.
3. Compare documents.
4. Answer questions about uploaded material.
5. Generate notes.
6. Extract tables.
7. Prepare study guides.
8. Organize information.

### Technical workflow

```text
Upload File
    |
    v
File Processing
    |
    v
Text/Data Extraction
    |
    v
Context Preparation
    |
    v
Model Processing
    |
    v
Answer Generation
```

The actual processing pipeline varies by file type and product feature.

### Practical example

Upload a college syllabus and ask:

```text
Analyse this syllabus.

Extract:

1. All subjects
2. Units in every subject
3. Important topics
4. Practical topics
5. A 30-day study plan

Only use information from the uploaded file.
Mention anything that is not specified.
```

### Free vs Paid

File uploads are available with plan-dependent limits.

### Limitations

- Scanned PDFs may require OCR.
- Complex tables may be misread.
- Large documents may need section-by-section analysis.
- Extracted figures should be verified.

---

# 9. Advanced Data Analysis

## What is Advanced Data Analysis?

It allows ChatGPT to work with data files and execute code in a secure, isolated environment.

### Capabilities

- Data cleaning
- Statistical analysis
- Spreadsheet analysis
- CSV processing
- Chart generation
- Pattern identification
- Python code execution
- Basic forecasting

### How it works

```text
Upload Dataset
      |
      v
Understand Data Structure
      |
      v
Generate Analysis Code
      |
      v
Execute Code
      |
      v
Inspect Results
      |
      v
Create Charts
      |
      v
Explain Findings
```

### Example project

Upload a CSV containing personal expenses.

```text
Analyse my expenses.

Calculate:

- Total monthly spending
- Highest spending category
- Average daily spending
- Spending patterns
- Possible savings

Create charts and explain the results.
```

### Technical concepts to learn

- Python
- Pandas
- NumPy
- Matplotlib
- CSV processing
- Statistical analysis
- Data visualization

### Free vs Paid

Availability and usage limits depend on subscription.

### Limitations

- Incorrect data produces unreliable conclusions.
- Some calculations need independent verification.
- Data analysis is not a replacement for professional financial advice.

---

# 10. Coding and Codex

## What is ChatGPT Coding?

ChatGPT can assist throughout the software development process.

### Coding capabilities

- Code generation
- Code explanation
- Debugging
- Code review
- Test generation
- Architecture planning
- Documentation
- Database queries
- Website development

## What is Codex?

Codex is an AI coding agent designed to assist with software engineering tasks.

Depending on the available experience, it can:

- Inspect code repositories.
- Modify files.
- Run tests.
- Investigate bugs.
- Implement features.
- Assist with code reviews.

### Example project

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
3. Mark tasks as complete.
4. Set deadlines.
5. Display pending tasks.
6. Make the interface responsive.

Explain the implementation after building it.
```

### Technical concepts to learn

- Git
- GitHub
- HTML
- CSS
- JavaScript
- Python
- APIs
- Databases
- Testing
- Software architecture

### Free vs Paid

Coding assistance and Codex access have different availability and usage limits.

### Limitations

AI-generated code may contain bugs, security vulnerabilities or inefficient logic. Always test it.

---

# 11. Image Generation and Editing

## What does it do?

ChatGPT can create images from text descriptions and edit supported images using natural-language instructions.

### Capabilities

- Image generation
- Image editing
- Visual concepts
- Posters
- Product advertisements
- Illustrations
- UI concepts
- Educational diagrams
- Creative artwork

### Example prompt

```text
Create a futuristic desktop operating system interface.

Design:

- Premium glassmorphism
- Modern taskbar
- Beautiful wallpaper
- Start menu
- Smooth visual hierarchy
- High-quality desktop experience

Make it look like a realistic next-generation
operating system.
```

### Technical concepts

- Text-to-image generation
- Image-to-image transformation
- Diffusion-based image generation
- Image conditioning
- Inpainting
- Outpainting
- Multimodal processing

These are general image-generation concepts; the exact model architecture used by a product may differ.

### Free vs Paid

Image-generation availability and usage limits depend on plan.

### Limitations

- Text inside images may contain errors.
- Detailed layouts may need multiple iterations.
- A generated image is not automatically an editable website or working application.

---

# 12. Voice Mode and Audio

## What is Voice Mode?

Voice Mode allows natural spoken conversations with ChatGPT.

### Capabilities

- Spoken conversations
- Language practice
- Voice-based tutoring
- Hands-free assistance
- Audio interaction
- Speech understanding
- Spoken responses

### Technical architecture

```text
User Speech
     |
     v
Speech Processing
     |
     v
AI Model
     |
     v
Response Generation
     |
     v
Speech Generation
     |
     v
Spoken Response
```

### Important technical concepts

- Automatic Speech Recognition (ASR)
- Speech synthesis
- Text-to-Speech (TTS)
- Audio processing
- Multimodal models

### Example prompt

```text
Act as my English speaking coach.

Talk to me in English.

Ask one question at a time.
Correct my grammar.
Explain my mistakes.
Help me sound more natural.
```

### Free vs Paid

Voice access and usage limits depend on plan and mode.

### Limitations

- Background noise can affect recognition.
- Accents can create transcription errors.
- Technical words may be misunderstood.

---

# 13. Video Understanding

## What is Video Understanding?

ChatGPT can analyse supported video inputs and help explain their contents.

### Potential capabilities

- Explain recorded demonstrations.
- Summarize supported videos.
- Analyse scenes.
- Identify important events.
- Explain screen recordings.
- Help understand tutorials.

### Example

Upload a supported screen recording of a programming tutorial.

```text
Explain this video step by step.

Identify:

1. Software being used.
2. Important actions.
3. Code shown.
4. Errors.
5. Concepts being demonstrated.
6. What I should practise.
```

### Technical concepts

- Video frames
- Image processing
- Temporal information
- Multimodal AI
- Audio-video understanding

### Free vs Paid

Availability depends on supported product features and subscription.

### Limitations

Video understanding is not equivalent to unlimited live video monitoring. Supported formats and input methods matter.

---

# 14. Custom GPTs and GPT Store

## What is a Custom GPT?

A Custom GPT is a specialized version of ChatGPT configured for a particular purpose.

### Configuration options

- Name
- Description
- Instructions
- Knowledge files
- Conversation starters
- Selected tools
- Supported actions

### Example: Personal AI Tutor

Instructions:

```text
You are my personal AI tutor.

Your responsibilities:

- Teach AI tools.
- Explain AI models.
- Teach automation.
- Provide practical projects.
- Give technical exercises.
- Test my knowledge.

Teach one topic at a time.
Use beginner-friendly language.
Include technical details when necessary.
```

### GPT Store

The GPT Store allows users to discover specialized GPTs created by others.

### Technical distinction

A Custom GPT is not a newly trained foundation model.

It is a configured assistant that combines instructions, knowledge and supported capabilities.

### Free vs Paid

Creating and using GPTs have different plan requirements. Availability can change.

### Limitations

- Custom instructions do not guarantee perfect behaviour.
- Knowledge files have limits.
- External integrations require supported configuration.
- A Custom GPT does not automatically have access to every external service.

---

# 15. Apps, Plugins and Integrations

## What are ChatGPT Apps?

Apps connect ChatGPT to external services and information.

Depending on the integration, they may allow ChatGPT to retrieve information or perform supported actions.

### Integration examples

| Service | Potential purpose |
|---|---|
| Google Drive | Access supported documents |
| Slack | Search connected messages |
| Productivity services | Work with external data |
| Developer integrations | Access technical resources |
| MCP integrations | Connect supported external tools |

### Plugin terminology

The original ChatGPT plugin system has evolved.

Modern ChatGPT experiences use connected apps and other integration mechanisms. Availability, permissions and setup differ by app.

### Technical architecture

```text
User
  |
  v
ChatGPT Model
  |
  v
Select App or Tool
  |
  v
Authentication
  |
  v
Permission Check
  |
  v
External Service
  |
  v
Return Result
  |
  v
ChatGPT Response
```

### Powerful use cases

- Search connected documents.
- Retrieve external information.
- Access supported business data.
- Interact with connected applications.
- Build specialized workflows.

### Free vs Paid

Availability depends on plan, region, workspace and the external service.

### Security

- Review requested permissions.
- Do not connect unknown services.
- Avoid exposing sensitive information.
- Approve important actions carefully.

---

# 16. Projects

## What are ChatGPT Projects?

Projects provide dedicated workspaces for organizing related conversations and files.

### Capabilities

- Group related chats.
- Store project files.
- Set project instructions.
- Maintain project-specific context.
- Organize long-term activities.

### Example: AI Learning Lab

Create a project called:

`My AI Learning Lab`

Organize:

```text
My AI Learning Lab/
|
+-- AI Models/
|
+-- AI Chatbots/
|
+-- AI Automation/
|
+-- AI Agents/
|
+-- API Development/
|
+-- MCP/
|
+-- AI Projects/
|
+-- Learning Notes/
```

These folders are an example of an external organization structure; the actual ChatGPT Projects interface has its own organization controls.

### Powerful use cases

- Software development
- Research
- Academic study
- Business planning
- Long-term learning
- Content creation

### Free vs Paid

Projects are available across supported consumer plans. Limits and additional capabilities vary.

### Limitations

Projects do not automatically replace external databases, version control or structured project-management systems.

---

# 17. Agent Mode

## What is an AI Agent?

An AI agent is a system that can work towards a goal by using models, tools and multi-step execution.

### Chatbot vs Agent

| Chatbot | Agent |
|---|---|
| Primarily responds to questions | Can perform supported actions |
| Usually one interaction at a time | Can work through multiple steps |
| Mainly generates information | Can use tools and external systems |
| User directs each step | Can plan intermediate steps |

### ChatGPT Agent Mode

Agent Mode can use supported tools and computer interactions to carry out multi-step tasks.

### Example

```text
Research 15 AI tools suitable for students.

For each tool:

1. Find its official website.
2. Identify its main features.
3. Check free-plan availability.
4. Compare pricing.
5. Organize the information.
6. Prepare a report.
```

### How an agent works

```text
Goal
 |
 v
Task Planning
 |
 v
Tool Selection
 |
 v
Action Execution
 |
 v
Result Inspection
 |
 v
Plan Adjustment
 |
 v
Final Output
```

### Technical concepts

- Agent loop
- Tool calling
- Planning
- Context management
- State
- Execution
- Error recovery
- Human approval

### Free vs Paid

Agent availability and usage are plan-dependent.

### Limitations

- Websites can block automation.
- Actions may require user approval.
- Agents can make mistakes.
- Sensitive operations should remain under human supervision.

---

# 18. ChatGPT Work

## What is ChatGPT Work?

ChatGPT Work is a workspace designed for longer and more substantial tasks.

It can support research, file analysis, work across connected apps and the creation of finished artifacts.

### Capabilities

- Research
- Data analysis
- Document creation
- Spreadsheet preparation
- Presentation creation
- File handling
- Connected application workflows
- Multi-step tasks

### Example project

```text
Prepare a complete AI tools market report.

1. Research relevant AI tools.
2. Compare their features.
3. Analyse their pricing.
4. Prepare a spreadsheet.
5. Create a professional report.
6. Prepare a presentation summarizing findings.
```

### Work vs Agent Mode

Work is a broader environment for carrying out substantial tasks.

Agent Mode is a particular tool-assisted way of executing multi-step tasks.

### Free vs Paid

ChatGPT Work is available to eligible plans and is subject to availability and rollout.

### Limitations

- Some integrations require authorization.
- Some websites and applications may not be supported.
- Important actions require review.
- Task results should be checked.

---

# 19. Scheduled Tasks and Reminders

## What are Scheduled Tasks?

Scheduled Tasks allow supported ChatGPT experiences to perform or initiate recurring activities at specified times.

### Examples

- Daily reminders
- Weekly research summaries
- Learning schedules
- Progress reviews
- Recurring information checks

### Example instruction

```text
Every day at 8 AM:

Remind me to learn one AI tool.

Include:
1. Tool name
2. Main purpose
3. Free-plan limitations
4. One practical example
5. A short exercise

Avoid repeating previously studied tools.
```

### Technical concepts

- Scheduling
- Recurring triggers
- Task execution
- Notifications
- Context and task instructions

### Free vs Paid

Availability and limits depend on the plan and supported experience.

### Limitation

Scheduled ChatGPT tasks are not equivalent to a full automation platform like n8n.

---

# 20. Computer Use

## What is Computer Use?

Computer Use allows supported AI experiences to interact with graphical user interfaces.

Instead of only communicating through APIs, the system can interact with visible interface elements.

### Potential capabilities

- Navigate supported websites.
- Click buttons.
- Fill forms.
- Interact with menus.
- Work with supported applications.
- Perform repetitive graphical tasks.

### API Automation vs Computer Use

| API Automation | Computer Use |
|---|---|
| Uses structured endpoints | Interacts with graphical interfaces |
| Requires API access | Can use visible UI elements |
| Often more predictable | Sensitive to interface changes |
| Structured input and output | Visual interaction |

### Example

A supported agent may navigate a website, search for information and organize the results.

### Limitations

- Websites can change their layouts.
- Visual recognition can fail.
- Some actions require approval.
- Sensitive operations need human supervision.

---

# 21. Model Context Protocol (MCP)

## What is MCP?

Model Context Protocol is an open protocol for connecting AI applications to external tools and data.

It provides a standardized way for AI applications to discover and interact with supported capabilities.

### MCP architecture

```text
             AI APPLICATION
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
       Database   Files     APIs
```

### Important MCP concepts

| Concept | Purpose |
|---|---|
| Host | AI application |
| Client | Establishes communication |
| Server | Exposes capabilities |
| Tools | Actions available to the AI |
| Resources | Data the AI can access |
| Prompts | Reusable instruction templates |

### Example project

Connect an AI assistant to a student database.

The assistant could:

- Retrieve course schedules.
- Search assignments.
- Find study materials.
- Retrieve supported academic information.

### MCP vs API

| API | MCP |
|---|---|
| Interface for software communication | Protocol for AI-tool integration |
| Often application-specific | Standardized integration approach |
| Requires endpoint-specific implementation | Provides a common interaction structure |

### Free vs Paid

MCP is an open protocol. Using it in a specific AI application depends on that application's support and configuration.

### Official resource

https://modelcontextprotocol.io/

---

# 22. OpenAI API and SDKs

## What is the OpenAI API?

The OpenAI API allows developers to integrate supported OpenAI models into their own applications.

ChatGPT is the ready-to-use product.

The API is the developer platform.

### ChatGPT vs OpenAI API

| ChatGPT | API |
|---|---|
| Ready-to-use interface | Programmatic access |
| Subscription-based plans | Separate API billing |
| Built-in experiences | Developer-built applications |
| Limited application customization | More application control |

### Important technical concepts

#### 1. API Keys

Used to authenticate applications.

#### 2. Endpoints

Addresses that accept API requests.

#### 3. SDKs

Software libraries that simplify API integration.

#### 4. JSON

A structured data format commonly used in API communication.

#### 5. Function Calling

Allows a model to request that an application execute a defined function.

#### 6. Streaming

Allows responses to be delivered progressively.

#### 7. Webhooks

Allow applications to exchange event notifications.

### Example Python integration

```python
from openai import OpenAI

client = OpenAI()

response = client.responses.create(
    model="YOUR_SUPPORTED_MODEL",
    input="Explain AI automation to a beginner."
)

print(response.output_text)
```

### Setup concepts

Install the official Python SDK:

```bash
pip install openai
```

Configure the API key using an environment variable:

```bash
# Windows PowerShell
$env:OPENAI_API_KEY="YOUR_API_KEY"
```

Never commit API keys to GitHub or share them publicly.

### Powerful projects

- AI chatbot
- AI customer-support application
- Document summarizer
- AI-powered website
- Personal AI assistant
- Automated report generator

### Free vs Paid

ChatGPT subscriptions and API billing are separate.

API usage can incur costs depending on the model and amount of usage.

### Official resources

- https://platform.openai.com/
- https://developers.openai.com/

---

# 23. ChatGPT Feature Comparison

| No. | Feature | Main purpose |
|---:|---|---|
| 1 | Models | AI intelligence |
| 2 | Prompt Engineering | Control responses |
| 3 | Memory | Personalization |
| 4 | Search | Current information |
| 5 | Deep Research | Detailed investigations |
| 6 | Study Mode | Guided learning |
| 7 | File Uploads | Document understanding |
| 8 | Data Analysis | Data and code processing |
| 9 | Codex | AI-assisted coding |
| 10 | Image Generation | Visual creation |
| 11 | Voice Mode | Spoken conversations |
| 12 | Video Understanding | Video analysis |
| 13 | Custom GPTs | Specialized assistants |
| 14 | Apps and Integrations | External services |
| 15 | Projects | Long-term workspaces |
| 16 | Agent Mode | Multi-step execution |
| 17 | ChatGPT Work | Substantial tasks |
| 18 | Scheduled Tasks | Recurring activities |
| 19 | Computer Use | Graphical interaction |
| 20 | MCP | External tool connectivity |
| 21 | API and SDKs | Application development |

---

# 24. Practical Project

## Project 01: Build Your Own AI Learning Assistant

### Objective

Create a specialized AI assistant that helps you learn AI tools, models, automation and development.

### Features to practise

- Prompt engineering
- Custom GPTs
- Projects
- File uploads
- Web Search
- Study Mode
- Memory

### Step 1: Create a ChatGPT Project

Project name:

`My AI Learning Lab`

### Step 2: Add project instructions

```text
You are my AI technology mentor.

Teach me:

- AI chatbots
- AI models
- AI automation
- AI agents
- APIs and SDKs
- MCP
- AI productivity tools
- Image, video and audio AI

Prioritize free tools.

For every tool, explain:

1. Purpose
2. Technology
3. Features
4. Free vs Paid
5. Practical applications
6. Limitations
7. Mini project
8. Quiz

Teach one topic at a time.
Use practical examples.
Include technical details when necessary.
```

### Step 3: Start the first lesson

```text
Teach me how ChatGPT works internally.

Explain:

- Tokens
- Transformers
- Context windows
- Inference
- Reasoning
- Multimodal models

Use practical examples and simple diagrams.
```

### Step 4: Test your understanding

Ask ChatGPT to create a 10-question quiz.

### Step 5: Maintain progress

Record:

- Tools studied
- Concepts learned
- Projects completed
- Technical skills developed
- Questions to investigate

---

# 25. Technical Exercises

Try answering these questions without immediately searching for the answers.

### Beginner Level

1. What is an AI model?
2. What is the difference between a model and a tool?
3. What is prompt engineering?
4. What is ChatGPT Memory?
5. What is the difference between Search and Deep Research?

### Intermediate Level

6. What is a context window?
7. What is a token?
8. How does Advanced Data Analysis work?
9. What is a Custom GPT?
10. How does an AI agent differ from a chatbot?

### Advanced Level

11. What is an API?
12. What is an SDK?
13. What is function calling?
14. What is MCP?
15. How does Computer Use differ from API automation?
16. What is the difference between inference and training?
17. What is multimodal AI?
18. What is an agent loop?

### Challenge Project

Build a basic AI-powered application using an API.

Requirements:

- A simple web interface
- User input
- AI response
- Error handling
- Secure API-key configuration
- Basic documentation

---

# 26. Learning Roadmap

Follow this recommended learning sequence.

| Stage | Topic | Difficulty |
|---|---|---|
| 1 | ChatGPT models and reasoning | Beginner |
| 2 | Prompt engineering | Beginner |
| 3 | Memory and personalization | Beginner |
| 4 | Search and Deep Research | Beginner |
| 5 | Study Mode | Beginner |
| 6 | File uploads | Beginner |
| 7 | Data Analysis | Intermediate |
| 8 | Coding and Codex | Intermediate |
| 9 | Image, audio and video | Intermediate |
| 10 | Custom GPTs | Intermediate |
| 11 | Apps and integrations | Intermediate |
| 12 | Projects | Intermediate |
| 13 | Agent Mode | Advanced |
| 14 | ChatGPT Work | Advanced |
| 15 | Scheduled Tasks | Intermediate |
| 16 | Computer Use | Advanced |
| 17 | MCP | Advanced |
| 18 | APIs and SDKs | Advanced |

### Recommended learning method

For every feature:

1. Understand what it is.
2. Learn how it works.
3. Identify its technical concepts.
4. Explore free and paid access.
5. Try it in ChatGPT.
6. Complete a practical exercise.
7. Build a mini-project.
8. Document what you learned.

---

# 27. Official Resources

Always prefer official documentation when learning technical features.

| Resource | Link |
|---|---|
| ChatGPT | https://chatgpt.com/ |
| OpenAI Help Center | https://help.openai.com/ |
| ChatGPT Release Notes | https://help.openai.com/en/articles/6825453-chatgpt-release-notes |
| OpenAI Pricing | https://openai.com/pricing |
| OpenAI Developer Platform | https://platform.openai.com/ |
| OpenAI Developer Documentation | https://developers.openai.com/ |
| OpenAI API Reference | https://developers.openai.com/api/reference/ |
| Model Context Protocol | https://modelcontextprotocol.io/ |

---

## Important Notes

- ChatGPT features change frequently.
- Free and paid capabilities can change over time.
- Some features may not be available in every country or account.
- Connected apps may require separate accounts.
- API charges are separate from ChatGPT subscriptions.
- Always check current official documentation before relying on pricing or usage limits.
- Never publish API keys, passwords, access tokens or private credentials in a public repository.
- AI-generated information and code should be verified.

---

## Final Goal

By completing this masterclass, you should understand:

- How ChatGPT and its AI models work.
- How to write advanced prompts.
- How to use research and productivity features.
- How to analyse documents and datasets.
- How to generate images and work with audio.
- How to create specialized GPT assistants.
- How to connect external applications.
- How AI agents work.
- How MCP connects AI to external systems.
- How to build your own AI-powered applications using APIs.

**The ultimate goal is not just to become a good ChatGPT user. It is to become someone who can use, understand, integrate and build with AI.**
