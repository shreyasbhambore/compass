Yes. At this point I would give Emergent **one complete product-level prompt**, not separate prompts. The prompt should tell it to build the **entire working prototype**, including the learner app, admin CMS, schemas, renderer, content formats, sample content, preview, import/export, and the visual system.

I would also make one correction to the earlier architecture: **don't build seven independent page systems**. Build **one schema-driven content engine** with format-specific templates. That is what will make the platform scalable.

Copy everything below into Emergent:

---

# MASTER PROMPT — AI ENGINEERING LEARNING PLATFORM + CONTENT CMS

Build a **complete, polished, responsive AI Engineering learning platform and content management system**.

This is a **functional product prototype**, not a static landing page and not merely a UI mockup.

The platform has two major sides:

1. **Learner-facing AI Engineering learning application**
2. **Admin-facing schema-driven content management system**

The core product philosophy is:

> **Understand AI Engineering concepts in minutes, not hours.**

The product should NOT look like Udemy, Coursera, a traditional LMS, or a page containing one giant infographic.

It should feel like:

> **A visual technical textbook + modern coding IDE + engineering knowledge base + interview preparation platform.**

The reference images supplied with this project should be used as inspiration for the **information density, visual teaching style, diagrams, cards, code examples, and educational structure**, but do NOT reproduce them as giant images.

The actual website should be composed from:

* HTML
* CSS
* structured JSON
* reusable cards
* code blocks
* responsive tables
* SVG diagrams
* optimized images
* interactive components

The learner should be able to read, copy, search, interact with, and practice the content.

---

# 1. CORE ARCHITECTURE

Build the application around this hierarchy:

```text
Bundle
   ↓
Course
   ↓
Module
   ↓
Content
   ↓
Content Format
```

Example:

```text
AI Engineer
│
├── Python for AI Engineers
│   ├── Fundamentals
│   │   ├── Variables
│   │   ├── Functions
│   │   ├── Default Arguments
│   │   └── *args / **kwargs
│   │
│   ├── Advanced Python
│   │   ├── Generators
│   │   ├── Decorators
│   │   ├── Context Managers
│   │   └── Async
│
├── Machine Learning
│
├── Deep Learning
│
├── Transformers & LLMs
│
├── RAG
│
├── AI Agents
│
├── LLMOps
│
└── AI System Design
```

Every content item has a `content_type`.

Initial supported formats:

```text
topic
scenario
comparison
coding
debugging
system_design
cheatsheet
```

The architecture must allow additional formats to be added later without rewriting the entire application.

---

# 2. MOST IMPORTANT PRODUCT PRINCIPLE

Do NOT store a lesson as one giant infographic image.

Instead:

```text
Content JSON
      ↓
Schema validation
      ↓
Content renderer
      ↓
Reusable components
      ↓
HTML + SVG + Images + Code
      ↓
Responsive learner page
```

The uploaded infographic examples should look like inspiration for the final rendered experience, but the actual page must remain structured and interactive.

---

# 3. USER ROLES

Create three roles:

```text
Admin
Editor
Reviewer
```

Permissions:

### Admin

Can:

* create bundles
* create courses
* create modules
* create content
* edit content
* import JSON
* export JSON
* upload images
* create diagrams
* preview
* submit for review
* approve
* publish
* archive
* manage users
* view analytics

### Editor

Can:

* create content
* edit drafts
* import JSON
* upload assets
* preview
* submit for review

Cannot directly publish.

### Reviewer

Can:

* review submitted content
* approve
* reject
* add review comments
* preview

Only Admin can publish.

---

# 4. CONTENT LIFECYCLE

Every content item has:

```text
Draft
   ↓
Review
   ↓
Approved
   ↓
Published
   ↓
Archived
```

Allow:

```text
Draft → Edit
Draft → Review
Review → Approved
Review → Rejected
Approved → Published
Published → Archived
```

Show status clearly in the admin UI.

---

# 5. ADMIN DASHBOARD

Create a professional admin dashboard.

Navigation:

```text
Overview
Bundles
Courses
Modules
Content
Assets
Schemas
Reviews
Users
Analytics
Settings
```

Dashboard cards:

```text
Total Bundles
Total Courses
Total Modules
Total Content
Drafts
Pending Reviews
Published
Recently Updated
```

Also show:

```text
Content by Format
Topic
Scenario
Comparison
Coding
Debugging
System Design
Cheat Sheet
```

And:

```text
Recently created
Recently edited
Pending review
Recently published
```

Do not over-gamify the admin dashboard.

---

# 6. BUNDLE SYSTEM

Admin can click:

**+ New Bundle**

Example:

```text
AI Engineer Mastery
```

Bundle fields:

```text
Name
Slug
Description
Thumbnail
Status
Courses
Order
```

Inside Bundle:

```text
+ Add Course
```

---

# 7. COURSE SYSTEM

Admin creates:

```text
Course
```

Example:

```text
AI Engineering
```

Fields:

```text
Title
Description
Difficulty
Estimated completion time
Thumbnail
Tags
Status
```

Inside course:

```text
+ Add Module
```

---

# 8. MODULE SYSTEM

Example:

```text
RAG
```

Fields:

```text
Module title
Description
Icon
Order
Difficulty
```

Inside module:

```text
+ Add Content
```

---

# 9. CREATE CONTENT — CRITICAL FLOW

When Admin clicks:

**+ New Content**

First show:

```text
Choose Content Format

┌──────────────────────┐
│ 🧠 Topic             │
│ Learn a concept      │
└──────────────────────┘

┌──────────────────────┐
│ 🎯 Scenario          │
│ Engineering problem  │
└──────────────────────┘

┌──────────────────────┐
│ ⚖ Comparison         │
│ A vs B               │
└──────────────────────┘

┌──────────────────────┐
│ 💻 Coding Problem    │
│ Practice coding      │
└──────────────────────┘

┌──────────────────────┐
│ 🐛 Debugging         │
│ Find the bug         │
└──────────────────────┘

┌──────────────────────┐
│ 🏗 System Design     │
│ Design a system      │
└──────────────────────┘

┌──────────────────────┐
│ 📋 Cheat Sheet       │
│ Quick reference      │
└──────────────────────┘
```

Selecting a format automatically loads the appropriate schema and editor.

---

# 10. DUAL CONTENT EDITOR

Every format must support two editing modes:

```text
[ Visual Editor ] [ JSON Editor ]
```

Both edit the SAME underlying content object.

If Admin changes Visual Editor:

→ JSON updates.

If Admin edits JSON:

→ Visual Editor updates.

Do not create two independent data models.

---

# 11. JSON EDITOR

Create a proper JSON editor with:

* syntax highlighting
* indentation
* line numbers
* formatting
* copy
* paste
* import file
* export
* validation
* error highlighting

Buttons:

```text
Format JSON
Validate
Import
Export
Reset
Preview
Save Draft
Publish
```

If invalid:

```text
❌ Validation failed

question is required.

expected_answer.text must be a string.

diagram.nodes[2].id is missing.
```

Errors should be understandable.

Never simply show:

```text
Unexpected token
```

without context.

---

# 12. IMPORT SYSTEM

Admin should be able to:

```text
Paste JSON
Upload JSON
Paste HTML
Upload HTML
Upload image
```

For JSON:

```text
Validate
→ Preview
→ Save
```

For HTML:

Attempt to transform supported HTML into structured content blocks.

For image:

Allow Admin to upload an image as an illustration/visual block.

However:

**Do not convert the entire learning page into an image.**

Images are only one content block.

---

# 13. PREVIEW

This is extremely important.

Create:

```text
[Edit] [Preview] [Mobile Preview] [Desktop Preview]
```

Preview must use the SAME renderer as the learner application.

Admin should see exactly how the student will see the content.

Do not build a fake preview.

---

# 14. TOPIC FORMAT

The Topic format is for concept education.

Example:

```text
What is RAG?
What are embeddings?
What is attention?
What are Python generators?
What is a context window?
```

The standard Topic structure should support:

```text
Hero
Quick Explanation
Analogy
Visual
Syntax
Example
Technical Explanation
Code
Practice
Rules
Common Mistakes
Use Cases
Interview Questions
Flow Diagram
Quick Remember
Memory Trick
One-line Summary
```

Not every block is mandatory.

The Admin can add/remove/reorder blocks.

---

# 15. TOPIC BLOCK SYSTEM

Create reusable blocks:

```text
Text
Heading
Paragraph
Bullets
Numbered List
Callout
Analogy
Image
Illustration
Code
Table
Comparison
Flowchart
Architecture Diagram
Timeline
Steps
Interview Question
Expandable Answer
Memory Trick
Quick Remember
Summary
Practice
Video
Quote
```

Admin can click:

```text
+ Add Block
```

Then choose block type.

Allow drag-and-drop reordering.

---

# 16. TOPIC VISUAL EXPERIENCE

For a topic like:

### DEFAULT ARGUMENTS

The learner should see:

```text
DEFAULT ARGUMENTS

Provide a default value to a parameter.

If no value is passed,
the default value is used.
```

Then:

```text
🧠 Think of it like...

Restaurant ordering.

If you don't specify a meal,
the restaurant gives you the default.
```

Then visual explanation.

Then:

```text
Syntax
```

Then:

```python
def greet(name="Guest"):
    return f"Hello {name}"
```

Then examples:

```text
greet()
→ Hello Guest

greet("Shreya")
→ Hello Shreya
```

Then:

```text
Rules
Common Mistakes
Use Cases
```

Then:

```text
🎤 Interview Questions
```

Then:

```text
Flow Diagram
```

Then:

```text
Quick Example
Memory Trick
One-line Summary
```

The exact sections can vary because the block architecture is dynamic.

---

# 17. SCENARIO FORMAT — VERY IMPORTANT

Scenario is NOT simply another Topic page.

It is designed for:

> **Real engineering/interview situations.**

Example:

```text
Your production RAG system has
50 million embeddings.

A new embedding model is 40%
more accurate.

You cannot take users offline.

How do you migrate?
```

The learner should experience:

```text
SCENARIO
        ↓
Situation
        ↓
Problem
        ↓
Constraints
        ↓
Question
        ↓
Think First
        ↓
Hints
        ↓
Your Approach
        ↓
Reveal Expert Solution
        ↓
Architecture
        ↓
Technical Explanation
        ↓
Trade-offs
        ↓
Failure Cases
        ↓
Production Considerations
        ↓
Strong Interview Answer
        ↓
Follow-up Questions
        ↓
Summary
```

---

# 18. SCENARIO LEARNER UI

Design it like a serious engineering interview.

Top:

```text
SCENARIO
RAG Embedding Migration

Senior AI Engineer
Hard
~12 min
```

Then:

### Situation

```text
Your production RAG system currently
uses 50M embeddings...
```

### Constraints

```text
• No downtime
• Users are active
• New model is more accurate
• Existing system must remain available
```

### Your challenge

```text
How would you migrate the embeddings
without downtime?
```

Then a prominent:

```text
[ Think First ]
```

Give the learner space to think/type their approach.

Then:

```text
[ Show Hint ]
```

Hints are progressively revealed.

Then:

```text
[ Reveal Expert Approach ]
```

Show:

```text
1. Build new index
2. Re-index in background
3. Shadow test
4. Compare retrieval quality
5. Gradually shift traffic
6. Monitor
7. Roll back if necessary
8. Remove old index
```

Then render the architecture diagram.

Then:

```text
Why this works
Trade-offs
Failure modes
Production concerns
```

Finally:

```text
🎤 Interview Answer
```

and:

```text
Follow-up 1
Follow-up 2
Follow-up 3
```

---

# 19. SCENARIO JSON SCHEMA

Support this structure:

```json
{
  "schema_version": "1.0.0",
  "content_type": "scenario",
  "title": "Migrate 50M RAG Embeddings",
  "role": "Senior AI Engineer",
  "difficulty": "hard",
  "estimated_time": 12,

  "context": "...",

  "problem": "...",

  "constraints": [
    "...",
    "..."
  ],

  "question": "...",

  "think": "...",

  "hints": [
    "...",
    "...",
    "..."
  ],

  "expected_answer": {
    "text": "...",
    "steps": [],
    "diagram": {},
    "code": {}
  },

  "tradeoffs": [],

  "failure_cases": [],

  "production_considerations": [],

  "interview_answer": "...",

  "follow_up": [
    "...",
    "...",
    "..."
  ],

  "tags": []
}
```

---

# 20. COMPARISON FORMAT

Support:

```text
RAG vs Fine-tuning
Async vs Multithreading
SQL vs Vector Search
Agents vs Workflows
Embedding Model A vs Model B
```

Structure:

```text
Question
30-second answer
Option A
Option B
Visual comparison
Comparison table
When to use A
When to use B
Trade-offs
Common misconceptions
Decision rule
Interview question
Summary
```

---

# 21. CODING FORMAT

Structure:

```text
Problem
Description
Input
Output
Constraints
Example
Starter Code
Mini IDE
Test Cases
Run
Output
Hints
Solution
Explanation
Common Mistakes
```

Example:

```python
def greet(name="Guest"):
    return f"Hello {name}"
```

User can edit code.

Buttons:

```text
▶ Run
Reset
Copy
Show Hint
Show Solution
```

---

# 22. DEBUGGING FORMAT

Structure:

```text
Bug Scenario
Broken Code
Observed Output
Expected Output
Logs
Question
Investigation Hints
Root Cause
Fixed Code
Explanation
What You Should Remember
```

Use a visual diff between broken and fixed code.

---

# 23. SYSTEM DESIGN FORMAT

Structure:

```text
Problem
Requirements
Constraints
Architecture
Components
Data Flow
Trade-offs
Scalability
Reliability
Security
Monitoring
Cost
Failure Cases
Rollback
Interview Follow-ups
Summary
```

Examples:

```text
Design a production RAG system
Design an AI coding assistant
Design an LLM evaluation platform
Design an AI agent platform
Design ChatGPT
```

Architecture diagrams should be visually prominent.

---

# 24. CHEAT SHEET FORMAT

Create compact reference pages.

Example:

```text
Python Async Cheat Sheet

When to use async
When not to use async
Common syntax
Common mistakes
Useful patterns
Interview points
```

Fast scanning.

---

# 25. CONTENT JSON SCHEMA

Every content item must have:

```json
{
  "schema_version": "1.0.0",
  "content_type": "topic",
  "id": "unique-id",
  "title": "...",
  "slug": "...",
  "description": "...",
  "difficulty": "beginner",
  "estimated_time": 5,
  "tags": [],
  "blocks": []
}
```

Use:

```text
content_type
```

to determine which renderer/template is used.

---

# 26. BLOCK JSON MODEL

Use a generic block model:

```json
{
  "id": "block-001",
  "type": "code",
  "order": 3,
  "data": {}
}
```

Examples:

### Text

```json
{
  "type": "text",
  "data": {
    "text": "RAG retrieves relevant information before generation."
  }
}
```

### Analogy

```json
{
  "type": "analogy",
  "data": {
    "title": "Think of it like...",
    "text": "A researcher checking a knowledge base."
  }
}
```

### Code

```json
{
  "type": "code",
  "data": {
    "language": "python",
    "code": "print('Hello')",
    "copyable": true,
    "runnable": true
  }
}
```

### Image

```json
{
  "type": "image",
  "data": {
    "src": "/assets/rag.webp",
    "alt": "RAG retrieval flow"
  }
}
```

### Diagram

```json
{
  "type": "diagram",
  "data": {
    "diagram_type": "flowchart",
    "layout": "TB",
    "nodes": [],
    "edges": []
  }
}
```

---

# 27. DIAGRAM SYSTEM

Build a reusable diagram renderer.

Supported:

```text
Flowchart
Architecture
Pipeline
Sequence
Comparison
Decision Tree
Process
```

Use SVG.

Do not rasterize technical diagrams.

Use reusable node types:

```text
User
API
Database
Vector DB
LLM
Document
Search
Code
Server
Queue
Process
Decision
Success
Warning
Error
```

Admin should be able to build diagrams using:

```text
+ Add Node
+ Add Connection
```

Node fields:

```text
Icon
Title
Description
Style
```

Connection:

```text
From
To
Label
```

Layouts:

```text
Top → Bottom
Left → Right
```

---

# 28. VISUAL STYLE OF DIAGRAMS

Use a consistent design system.

Semantic styles:

```text
primary
secondary
success
warning
danger
info
neutral
```

Do NOT allow content authors to enter arbitrary color codes.

The design system controls colors.

---

# 29. ADMIN DIAGRAM EDITOR

Create:

```text
Diagram Builder
```

with:

```text
Left:
Components

Center:
Canvas

Right:
Selected Node Properties
```

Example:

```text
COMPONENTS

👤 User
🤖 LLM
🗄 Database
🔎 Search
📄 Document
⚙ Process
❓ Decision
```

Drag component onto canvas.

Connect nodes.

Preview instantly.

Save as JSON.

---

# 30. IMAGE / ASSET MANAGEMENT

Admin has:

```text
Assets
```

Support:

```text
Upload
Preview
Rename
Delete
Copy URL
Alt Text
Caption
```

Supported:

```text
WebP
AVIF
JPEG
PNG
SVG
```

Prefer WebP/AVIF for illustrations.

Use SVG for diagrams.

Require alt text for images.

Show image dimensions and file size.

---

# 31. LEARNER APPLICATION

Create separate learner navigation.

```text
Dashboard
Roadmap
Learn
Practice Lab
Interview
System Design
Bookmarks
Progress
Profile
```

---

# 32. LEARNER DASHBOARD

The dashboard should answer:

> **What should I learn next?**

Top:

```text
AI ENGINEER

Understand AI.
Build intuition.
Pass interviews.
```

Show:

```text
Roadmap Progress
Continue Learning
Recommended Next
Weak Areas
Recently Learned
Bookmarked
```

Example:

```text
Continue Learning

Transformer Attention

72% complete

~8 min remaining

[ Continue ]
```

Do not make it excessively gamified.

A small streak/progress indicator is fine.

---

# 33. ROADMAP

Create a visual AI Engineer roadmap:

```text
01 Python
      ↓
02 Math & Statistics
      ↓
03 Machine Learning
      ↓
04 Deep Learning
      ↓
05 Transformers & LLMs
      ↓
06 Prompt Engineering
      ↓
07 RAG
      ↓
08 AI Agents
      ↓
09 LLMOps
      ↓
10 AI System Design
```

Each module displays:

```text
Progress
Number of concepts
Estimated time
Difficulty
```

Clicking a module opens its content.

---

# 34. LEARNING PAGE

Desktop layout:

```text
┌──────────────┬─────────────────────────────────────┐
│ ROADMAP      │                                     │
│              │ Topic                               │
│ Python       │                                     │
│ ML           │ Main Content                        │
│ DL           │                                     │
│ LLM          │                                     │
│ RAG          │                                     │
│ Agents       │                                     │
│              │                                     │
└──────────────┴─────────────────────────────────────┘
```

Left sidebar:

```text
Module
Progress
Concept list
```

Main area:

Content renderer.

Do NOT make the main area one enormous text column.

Use:

```text
cards
sections
diagrams
code
tables
callouts
interactive blocks
```

---

# 35. PROGRESSIVE DISCLOSURE

The learner should not receive every technical detail immediately.

Use:

```text
Quick Learn
      ↓
Understand
      ↓
See Example
      ↓
Technical Details
      ↓
Code
      ↓
Practice
      ↓
Production
      ↓
Interview
```

Buttons:

```text
Show Technical Details
Show Code
Go Deeper
Production Example
Interview Me
```

This is one of the core product principles.

---

# 36. INTERVIEW MODE

Create a dedicated Interview area.

User selects:

```text
Python
ML
Deep Learning
Transformers
RAG
Agents
LLMOps
System Design
```

Then:

```text
Choose difficulty

Beginner
Intermediate
Advanced
Senior
```

Question:

> What is the difference between async and multithreading?

User types answer.

Then:

```text
[ Submit Answer ]
```

Reveal:

```text
Strong Answer

...
```

Then:

```text
What the interviewer was testing

✓ Concurrency
✓ I/O
✓ Event loop
✓ Threads
```

Then:

```text
Common mistakes
```

Then:

```text
Follow-up Question
```

Use curated/pre-written questions for the prototype.

Do NOT require AI generation.

---

# 37. HUMAN VS AI

Include Human vs AI comparison blocks.

Example:

```text
TASK

Summarize a customer complaint
```

Human:

```text
Read
↓
Understand
↓
Identify issue
↓
Summarize
```

AI:

```text
Prompt
↓
LLM
↓
Generated response
```

Then comparison:

```text
Speed
Context
Consistency
Hallucination
Scale
```

Then:

```text
When should an AI engineer trust each?
```

---

# 38. PRACTICE LAB

Create a browser-based coding environment.

Layout:

```text
┌─────────────────────────┬─────────────────────────┐
│ CODE                    │ OUTPUT                  │
│                         │                         │
│ editor                  │ stdout                 │
│                         │ stderr                 │
│                         │ tests                   │
│                         │                         │
│ [ Run ] [Reset]         │                         │
└─────────────────────────┴─────────────────────────┘
```

For prototype, support Python.

Use browser-side execution where practical, such as Pyodide/WebWorker.

Never use unsafe arbitrary server-side execution for untrusted learner code.

Include:

```text
Run
Reset
Copy
Tests
Expected Output
Actual Output
Hints
```

Timeout execution.

---

# 39. SYSTEM DESIGN PRACTICE

Allow learners to inspect architecture diagrams.

For future expansion, structure the system so learners can:

```text
Add component
Remove component
Connect components
Explain decision
Choose database
Choose retrieval strategy
Choose scaling approach
```

For V1, an interactive architecture inspection mode is enough.

---

# 40. SEARCH

Implement global search.

Search:

```text
concepts
questions
scenarios
modules
code
tags
```

Filters:

```text
Format
Difficulty
Module
Estimated Time
Completed
Bookmarked
```

Example:

Search:

```text
attention
```

Results:

```text
Attention
Self-Attention
Multi-Head Attention
Attention Interview Questions
Transformer Architecture
```

---

# 41. BOOKMARKS

Learners can bookmark:

```text
concepts
questions
scenarios
code examples
```

Create:

```text
Bookmarks
```

page.

---

# 42. USER PROGRESS

Track:

```text
Started
Viewed
Completed
Practice completed
Interview completed
Bookmarked
```

Show module progress.

Do not require a complex gamification system.

---

# 43. TOPIC SAMPLE CONTENT

Pre-populate the prototype with realistic examples:

```text
Python Default Arguments
Python Generators
Python Async vs Multithreading
Embeddings
Vector Databases
RAG
Attention
Self-Attention
Transformers
Context Windows
Function Calling
AI Agents
Evaluation
LLMOps
```

At minimum make these sample pages functional:

1. Default Arguments
2. Async vs Multithreading
3. Embeddings
4. RAG
5. Attention
6. Context Window
7. Function Calling

---

# 44. SCENARIO SAMPLE CONTENT

Create these scenarios:

```text
1. Migrate 50M Embeddings Without Downtime

2. RAG Fails on Excel and CSV Data

3. RAG Retrieval Quality Suddenly Drops

4. LLM Latency Doubles in Production

5. AI Agent Calls the Wrong Tool

6. Production LLM Costs Become Too High

7. Build an Evaluation Pipeline for an LLM Application
```

The scenarios should use the visual engineering style shown in the supplied reference images.

---

# 45. SAMPLE RAG SCENARIO

Create this actual content:

```text
Your production RAG system has
50 million embeddings from ada-002.

A new embedding model is 40%
more accurate.

You cannot take users offline.

How do you migrate embeddings
without downtime?
```

Expert approach:

```text
Current Index
       ↓
Background Re-indexing
       ↓
New Index
       ↓
Shadow Testing
       ↓
Compare Quality
       ↓
Gradual Traffic Shift
       ↓
100% New Index
       ↓
Delete Old Index
```

Include:

```text
rollback
monitoring
latency
cost
retrieval quality
failure cases
```

---

# 46. SAMPLE STRUCTURED-DATA RAG SCENARIO

Create:

```text
RAG works well for PDFs.

But when users ask questions about
Excel sheets, pricing tables, and CSV reports,
retrieval becomes unreliable.

How do you fix the system?
```

Show architecture:

```text
User Query
     ↓
Query Router
   ↙       ↘
SQL/Data   Semantic
Path       Search
   ↓          ↓
Structured   Documents
Query
   ↘        ↙
     Merge
       ↓
      LLM
       ↓
   Answer + Citation
```

Explain:

```text
Preserve table structure
SQL/DuckDB/DataFrame path
Semantic embeddings
Hybrid retrieval
Query routing
Accurate numerical computation
Citations
```

---

# 47. DEFAULT ARGUMENTS SAMPLE TOPIC

Create the page inspired by the supplied screenshot.

Structure:

```text
DEFAULT ARGUMENTS

One-line explanation

Analogy

Syntax

Examples

Multiple default arguments

Rules

Common Mistakes

Use Cases

Interview Questions

Flow Diagram

One-line Summary

Quick Example

Memory Trick
```

The visual style should be modernized.

Do not use the uploaded screenshot as the actual page.

Build it from components.

---

# 48. ASYNC VS MULTITHREADING SAMPLE TOPIC

Create a strong visual comparison.

Mental model:

```text
MULTITHREADING

Worker 1 → API
Worker 2 → API
Worker 3 → API
```

versus:

```text
ASYNC

Task 1 ─┐
Task 2 ─┤
Task 3 ─┼→ Event Loop → API
Task 4 ─┤
Task 5 ─┘
```

Then explain:

```text
I/O-bound
CPU-bound
Threads
Event loop
Context switching
Memory
Python GIL
Real AI API use cases
```

---

# 49. RENDERING ENGINE

Build a reusable renderer:

```text
ContentRenderer
│
├── TextBlock
├── HeadingBlock
├── BulletBlock
├── CalloutBlock
├── AnalogyBlock
├── CodeBlock
├── TableBlock
├── ImageBlock
├── DiagramBlock
├── InterviewBlock
├── PracticeBlock
├── MemoryBlock
├── SummaryBlock
└── VideoBlock
```

Format renderer:

```text
TopicRenderer
ScenarioRenderer
ComparisonRenderer
CodingRenderer
DebuggingRenderer
SystemDesignRenderer
CheatSheetRenderer
```

Do not duplicate components unnecessarily.

---

# 50. TABLE RENDERING

Tables must be actual HTML tables.

Do not make table screenshots.

Desktop:

normal table.

Mobile:

horizontal scroll or responsive stacked cards.

Use:

```text
thead
tbody
caption
headers
```

for accessibility.

---

# 51. CODE RENDERING

Code blocks should include:

```text
language
syntax highlighting
Copy
Run if runnable
```

For runnable code:

```text
▶ Run
```

Show:

```text
Output
Tests
Execution status
```

---

# 52. IMAGE RULE

Use images only where the image itself communicates something useful.

Examples:

```text
analogy illustration
character illustration
visual metaphor
complex artwork
```

Do NOT use images for:

```text
normal text
code
tables
simple flowcharts
architecture diagrams
```

Those should remain HTML/SVG.

---

# 53. PERFORMANCE

Implement:

```text
lazy loading
responsive images
WebP/AVIF
SVG diagrams
code splitting
dynamic loading for heavy diagram/code libraries
browser caching
compressed assets
```

Avoid giant assets.

The learner page should feel fast.

---

# 54. ACCESSIBILITY

Implement:

```text
keyboard navigation
semantic HTML
proper heading hierarchy
alt text
ARIA where appropriate
accessible buttons
accessible code editor
visible focus states
sufficient contrast
```

SVG diagrams should contain meaningful titles/descriptions.

---

# 55. MOBILE

The entire product must work on mobile.

Desktop:

```text
sidebar + main content
```

Mobile:

```text
top navigation
collapsible roadmap
single-column content
horizontal code scrolling
responsive diagrams
responsive tables
```

Do not simply shrink the desktop UI.

Reflow it properly.

---

# 56. DESIGN SYSTEM

Use a clean professional technical-learning aesthetic.

Visual direction:

```text
Off-white / white background
Dark navy typography
Restrained blue/purple primary accent
Small amount of orange for actions/highlights
Soft borders
Rounded cards
Clean shadows
Generous spacing
Technical diagrams
Excellent code blocks
```

Avoid:

```text
excessive gradients
glassmorphism everywhere
huge animations
childish illustrations
badges everywhere
confetti
gaming UI
massive paragraphs
overcrowded cards
traditional LMS appearance
```

The product should feel serious enough for:

```text
software engineers
AI engineers
developers
technical interview candidates
working professionals
```

---

# 57. TYPOGRAPHY

Use:

```text
Large strong page headings
Medium section headings
Short paragraphs
Readable line length
Monospace code
Strong visual hierarchy
```

Never create paragraph walls.

Prefer:

```text
short sentence
+
diagram
+
example
+
callout
```

over:

```text
500-word paragraph
```

---

# 58. DESIGN PRINCIPLE

Every concept should answer:

```text
What is it?
        ↓
Why does it matter?
        ↓
What is the mental model?
        ↓
What does it look like?
        ↓
How does it work technically?
        ↓
Can I implement it?
        ↓
Where is it used?
        ↓
What can go wrong?
        ↓
Can I explain it in an interview?
```

---

# 59. CONTENT QUALITY RULE

Do not fill the prototype with meaningless placeholder text such as:

```text
Lorem ipsum
Sample content
This is an example
```

Use realistic AI Engineering content.

The prototype should feel like a real product.

---

# 60. ADMIN CONTENT GENERATION

Add an optional button:

```text
Generate Draft
```

Admin can enter:

```text
Topic:
RAG
```

Then choose:

```text
Format:
Topic
```

The system can generate a structured draft following the selected schema.

For the prototype, this can be mocked if no LLM API is configured.

The important part is that generated content must follow the same JSON schema.

Admin can edit everything before publishing.

---

# 61. SCHEMA VALIDATION

Implement validation for:

```text
required fields
field types
enums
arrays
minimum lengths
maximum lengths
schema_version
content_type
```

Each format has its own schema.

Store:

```text
schema_version: 1.0.0
```

The architecture must allow future versions:

```text
1.0.0
1.1.0
2.0.0
```

---

# 62. DATA STORAGE FOR PROTOTYPE

If a full backend is available, use it.

If not, build the prototype with a clean abstraction layer and use:

```text
local database / localStorage / mock API
```

Do NOT hard-code the content directly into UI components.

The application must behave as if the content comes from the CMS.

This is extremely important.

---

# 63. DATA SEPARATION

Separate:

```text
content data
design system
rendering logic
user progress
admin state
assets
```

Do not mix content text directly into components.

Bad:

```text
<Component>
  RAG retrieves documents...
</Component>
```

Good:

```text
<Component data={content} />
```

---

# 64. ADMIN CONTENT EXAMPLE

The Admin should be able to create:

```text
Bundle:
AI Engineer

Course:
AI Engineering

Module:
RAG

Content:
What is RAG?

Format:
Topic
```

Then add:

```text
Quick Explanation
Analogy
Diagram
Example
Code
Common Mistakes
Use Cases
Interview Questions
Summary
```

Click:

```text
Preview
```

and immediately see the final learner page.

Then:

```text
Save Draft
→ Submit for Review
→ Approve
→ Publish
```

---

# 65. ADMIN CONTENT LIST

Create a searchable content table:

```text
Title
Format
Course
Module
Difficulty
Status
Updated
Author
Actions
```

Actions:

```text
Edit
Preview
Duplicate
Export
Archive
```

Filters:

```text
Format
Status
Course
Module
Difficulty
Author
```

---

# 66. DUPLICATE CONTENT

Allow:

```text
Duplicate
```

This creates a new draft.

Useful for creating similar lessons quickly.

---

# 67. VERSION HISTORY

For every published item, maintain:

```text
Version 1
Version 2
Version 3
```

Show:

```text
Changed by
Date
Status
```

Allow Admin to inspect previous versions.

For prototype, version history can be stored locally/mock-backed.

---

# 68. IMPORT / EXPORT

Allow:

```text
Export JSON
Import JSON
```

Also support bulk:

```text
Import ZIP
```

where feasible.

Each file should be validated before import.

---

# 69. ANALYTICS

Create an Analytics section.

Track prototype events:

```text
content_view
content_complete
code_run
test_passed
test_failed
hint_shown
interview_started
interview_completed
bookmark_added
search
```

Show basic charts:

```text
Most viewed topics
Most practiced topics
Most completed topics
Popular scenarios
Code run count
Interview completion
```

Use mock data if necessary.

---

# 70. SEARCH ENGINE

Create a simple local search/index abstraction.

Search across:

```text
title
description
tags
module
content text
questions
```

The architecture should later be replaceable with a real search engine.

---

# 71. ROUTING

Create proper routes/pages:

```text
/
 /login
 /dashboard
 /roadmap
 /learn
 /learn/:contentId
 /practice
 /interview
 /system-design
 /bookmarks
 /progress
 /profile

 /admin
 /admin/bundles
 /admin/courses
 /admin/modules
 /admin/content
 /admin/content/new
 /admin/content/:id
 /admin/assets
 /admin/reviews
 /admin/schemas
 /admin/users
 /admin/analytics
 /admin/settings
```

---

# 72. DEMO LOGIN

For the prototype, provide demo accounts:

```text
Admin
Editor
Reviewer
Learner
```

Clearly label them as demo accounts.

Role-based routing should work.

---

# 73. LEARNER PROFILE

Show:

```text
Learning progress
Completed concepts
Interview performance
Practice performance
Bookmarks
Recently viewed
```

Keep it simple.

---

# 74. NO UNNECESSARY GAMIFICATION

Do NOT turn this into:

```text
XP
Coins
100 badges
leaderboards
avatars
loot boxes
```

The core value is:

> **Understanding per minute.**

Progress indicators are useful.

Gamification is secondary.

---

# 75. VISUAL INFORMATION HIERARCHY

A typical Topic page should visually feel like:

```text
┌─────────────────────────────────────┐
│ TITLE                               │
│ One-line idea                      │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ 🧠 THINK OF IT LIKE                 │
│ Analogy                             │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ VISUAL                              │
│                                     │
│          Diagram                    │
│                                     │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ EXAMPLE                             │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ UNDER THE HOOD                      │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ CODE                                │
│                                     │
│ [Copy] [Run]                       │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ COMMON MISTAKES                     │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ INTERVIEW                           │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ SUMMARY                             │
└─────────────────────────────────────┘
```

This is the visual language.

---

# 76. IMPORTANT: DO NOT OVERLOAD THE SCREEN

Even if content contains:

```text
15 blocks
```

don't necessarily show all 15 blocks as equally prominent.

Use hierarchy.

For example:

```text
Core idea
Analogy
Diagram
Example
```

are visually prominent.

Advanced sections can use:

```text
accordion
expandable card
tabs
```

This creates progressive disclosure.

---

# 77. CONTENT BLOCK POSITIONING

Allow Admin to control block order.

Example:

```text
1. Explanation
2. Analogy
3. Diagram
4. Example
5. Code
6. Common Mistakes
7. Interview
```

Another lesson could use:

```text
1. Problem
2. Diagram
3. Code
4. Production Reality
5. Interview
```

Same renderer, different data.

---

# 78. THE CORE ENGINE

Build this conceptual architecture:

```text
                 ADMIN
                   │
                   ↓
            CONTENT FORMAT
                   │
          ┌────────┴────────┐
          ↓                 ↓
    Visual Editor       JSON Editor
          │                 │
          └────────┬────────┘
                   ↓
             JSON CONTENT
                   ↓
              VALIDATION
                   ↓
                PREVIEW
                   ↓
                PUBLISH
                   ↓
             CONTENT STORE
                   ↓
            CONTENT API
                   ↓
            FORMAT ROUTER
                   ↓
       ┌───────────┼───────────┐
       ↓           ↓           ↓
     TOPIC      SCENARIO    OTHER
       ↓           ↓
   BLOCKS       BLOCKS
       └───────────┬───────────┘
                   ↓
             COMPONENTS
                   ↓
             HTML + SVG
             + Images
             + Code
                   ↓
               LEARNER
```

---

# 79. CODE QUALITY

Build reusable components and clean architecture.

Do not create one giant component containing the entire website.

Use:

```text
components/
pages/
layouts/
schemas/
renderers/
content/
hooks/
services/
utils/
assets/
```

Keep format schemas separate from rendering components.

---

# 80. FUTURE EXTENSIBILITY

The architecture must make it easy to add:

```text
Quiz
Flashcards
Certification
Video lessons
Audio
Projects
Real-world labs
More programming languages
AI interviewer
AI tutor
Team learning
```

without rebuilding the content engine.

---

# 81. PROTOTYPE PRIORITY

Prioritize in this order:

### P0 — Must work

```text
Learner dashboard
Roadmap
Topic renderer
Scenario renderer
Admin dashboard
Bundle/course/module creation
Content creation
JSON editor
Visual editor
Preview
Publish
Sample content
Responsive UI
```

### P1

```text
Practice Lab
Interview Mode
Diagram Builder
Search
Bookmarks
Progress
Comparison
Coding
Debugging
System Design
```

### P2

```text
Analytics
Version history
AI generation
Bulk import
Advanced permissions
```

If something must be simplified, simplify the backend implementation—not the core UX.

---

# 82. MOST IMPORTANT VISUAL REQUIREMENT

The final learner experience should make the supplied screenshots feel like they have been transformed into a **modern interactive website**.

For example:

The supplied Default Arguments infographic becomes:

```text
HTML heading
+
analogy card
+
SVG visual
+
syntax code block
+
interactive examples
+
rules card
+
mistakes card
+
use cases
+
interview questions
+
flow diagram
+
memory trick
+
summary
```

The supplied RAG migration infographic becomes:

```text
Scenario header
+
constraints
+
thinking section
+
interactive hints
+
SVG architecture
+
solution steps
+
production trade-offs
+
rollback strategy
+
monitoring
+
follow-up interview questions
```

The supplied Excel/CSV RAG infographic becomes:

```text
Scenario
+
problem
+
query routing diagram
+
structured data explanation
+
semantic retrieval explanation
+
hybrid retrieval
+
architecture
+
code
+
production considerations
```

---

# 83. FINAL DESIGN PHILOSOPHY

The product must communicate this idea immediately:

> **You don't need a 2-hour tutorial to understand one concept.**

Instead:

```text
Mental Model
      ↓
Visual
      ↓
Example
      ↓
Technical Explanation
      ↓
Code
      ↓
Practice
      ↓
Production
      ↓
Interview
```

The platform should optimize for:

> **Maximum understanding per minute.**

---

# 84. FINAL ACCEPTANCE CRITERIA

Before considering the prototype complete, verify all of the following:

### Learner

* Dashboard works
* Roadmap works
* Topic page works
* Scenario page works
* Comparison page works
* Coding page works
* Debugging page works
* System Design page works
* Cheat Sheet works
* Search works
* Bookmarks work
* Progress works
* Interview Mode works
* Practice Lab works
* Mobile layout works

### Admin

* Login works
* Role system exists
* Bundle creation works
* Course creation works
* Module creation works
* Content creation works
* Format selector works
* Visual editor works
* JSON editor works
* JSON validation works
* Import JSON works
* Export JSON works
* Image upload works
* Diagram builder works
* Preview works
* Draft works
* Review workflow works
* Publish works
* Archive works
* Content list works
* Search/filter works

### Architecture

* Content is JSON-driven
* Components are reusable
* Topic and Scenario use different templates
* Blocks are reusable
* Diagrams are SVG
* Tables are HTML
* Code is real selectable code
* Images are optimized
* Content is not flattened into images
* Schema versions exist
* Renderer is separate from content
* UI is responsive
* Accessibility is considered

---

# 85. FINAL INSTRUCTION TO EMERGENT

**Do not stop after creating a landing page.**

Build the **actual clickable product prototype**.

Populate it with realistic AI Engineering content so that every major screen can be experienced immediately.

The Admin should be able to:

```text
Create Bundle
→ Create Course
→ Create Module
→ Create Content
→ Select Topic/Scenario/etc.
→ Fill form OR paste JSON
→ Upload visual assets
→ Build diagram
→ Validate
→ Preview
→ Save Draft
→ Review
→ Publish
```

The learner should then see:

```text
Dashboard
→ Roadmap
→ Module
→ Content
→ Interactive learning page
→ Practice
→ Interview
→ Progress
```

Most importantly:

> **Build the platform as a schema-driven content engine, not as a collection of hard-coded pages.**

The supplied reference images are the **visual/content inspiration**.

The final product should be a **modern, responsive, interactive AI Engineering knowledge and interview platform whose content can be continuously added by Admin without developers rebuilding the frontend.**

Use realistic sample data and make the entire prototype feel like a coherent product rather than disconnected demo screens.
