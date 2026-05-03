

# 🧠 LLM Prompt Reference Extension — MVP Brainstorm

## Project Codename: **PromptPad**

> A lightweight, offline, browser-based prompt engineering reference tool built as an Edge V3 extension (new tab page). Helps Toyota employees — technical and non-technical — discover, build, learn, and reuse LLM prompts with confidence.

---

## 1. 🎯 Core Concept

**PromptPad** is a "Prompt Swiss Army Knife" that combines three modes:

| Mode | What It Does | For Whom |
|---|---|---|
| **🔍 Explore** | Browse prompt techniques & templates by use case | Everyone |
| **🛠️ Build** | Guided wizard that assembles a prompt step by step | Non-technical users |
| **📚 Learn** | Interactive mini-lessons on prompting concepts | Curious learners |

All content is stored in modular JSON files — easy to update, extend, or swap out.

---

## 2. 🏗️ Proposed Architecture

```
promptpad-extension/
│
├── manifest.json                  # Edge V3 manifest
├── newtab.html                    # Main new tab page
│
├── css/
│   ├── variables.css              # Design tokens (colors, spacing, fonts)
│   ├── layout.css                 # Grid, flexbox, responsive
│   ├── components.css             # Cards, buttons, modals, inputs
│   └── animations.css             # Micro-interactions, transitions
│
├── js/
│   ├── app.js                     # Main app controller / router
│   ├── explore.js                 # Explore mode logic
│   ├── builder.js                 # Prompt Builder wizard logic
│   ├── learn.js                   # Learn mode logic
│   ├── favorites.js               # Favorites & history (localStorage)
│   ├── search.js                  # Fuzzy search across all content
│   ├── clipboard.js               # Copy-to-clipboard utility
│   ├── theme.js                   # Light/dark theme toggle
│   └── data-loader.js             # JSON loader & indexer
│
├── data/
│   ├── techniques.json            # Prompt techniques catalog
│   ├── templates.json             # Ready-to-use prompt templates
│   ├── categories.json            # Use-case categories & tags
│   ├── glossary.json              # Prompting terminology definitions
│   ├── lessons.json               # Learn mode content
│   └── builder-flows.json         # Wizard decision trees
│
├── assets/
│   ├── icons/                     # Extension & UI icons (SVG)
│   ├── illustrations/             # Lightweight decorative SVGs
│   └── logo.svg                   # PromptPad logo
│
└── lib/                           # (Optional) Tiny vendored libs
    └── fuse.min.js                # Lightweight fuzzy search (~6KB)
```

### Key Technical Decisions

- **Pure native JS/HTML/CSS** — No frameworks, no build step
- **All data in JSON** — Modular, swappable, versionable
- **localStorage** for favorites, history, preferences, and progress
- **Edge V3 Manifest** — Uses `chrome_url_overrides` for new tab
- **~200KB total** target (excluding icons) — truly lightweight
- **Single Page App** pattern with hash-based routing in vanilla JS

---

## 3. 🎨 UI/UX Design Concept

### Design System: **"Clean Playful"**
A hybrid of Notion's clean minimalism + Duolingo's friendly warmth.

### Color Palette

```
Primary:       #6C5CE7  (Soft Purple — creative, approachable)
Secondary:     #00B894  (Mint Green — success, action)
Accent:        #FDCB6E  (Warm Yellow — highlights, badges)
Background:    #FAFAFA  (Light mode) / #1A1A2E (Dark mode)
Surface:       #FFFFFF  (Light) / #16213E (Dark)
Text Primary:  #2D3436  (Light) / #E8E8E8 (Dark)
Text Muted:    #636E72  (Light) / #A0A0B0 (Dark)
```

### Layout (New Tab Page)

```
┌─────────────────────────────────────────────────────┐
│  🧠 PromptPad          [🔍 Search...]    [☀️/🌙]  │
│                                                     │
│  [🔍 Explore]    [🛠️ Build]    [📚 Learn]          │
├─────────────────────────────────────────────────────┤
│                                                     │
│  Welcome back! Here's your Prompt of the Day:       │
│  ┌─────────────────────────────────────────────┐    │
│  │ 💡 Chain-of-Thought Prompting               │    │
│  │ "Break complex reasoning into steps..."     │    │
│  │              [Try It →]  [Learn More]        │    │
│  └─────────────────────────────────────────────┘    │
│                                                     │
│  📂 Browse by Use Case                              │
│  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐      │
│  │ ✍️     │ │ 💻     │ │ 📊     │ │ 🧪     │      │
│  │Writing │ │ Coding │ │Analysis│ │Research│      │
│  └────────┘ └────────┘ └────────┘ └────────┘      │
│  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐      │
│  │ 📋     │ │ 🎨     │ │ 🤝     │ │ ⚙️     │      │
│  │Summary │ │Creative│ │Communi-│ │Process │      │
│  │        │ │        │ │ cation │ │Improve │      │
│  └────────┘ └────────┘ └────────┘ └────────┘      │
│                                                     │
│  ⭐ Your Favorites          📜 Recently Used       │
│  ┌──────────────────┐      ┌──────────────────┐    │
│  │ RICE Framework   │      │ API doc prompt    │    │
│  │ Code Review...   │      │ Meeting summary.. │    │
│  └──────────────────┘      └──────────────────┘    │
│                                                     │
│  🏆 Your Level: Prompt Apprentice (12/30 learned)  │
│  ████████████░░░░░░░░░░░░░ 40%                     │
└─────────────────────────────────────────────────────┘
```

### Micro-interactions & Fun Elements

- **Smooth card hover** — Subtle lift + shadow on category cards
- **Copy confirmation** — Animated checkmark with "Copied!" toast
- **Progress bar** — Fills up as user explores more techniques
- **Emoji-rich** — Every category, technique, and badge uses emoji for visual scanning
- **Keyboard shortcuts** — `/` to focus search, `Esc` to close modals, `1/2/3` to switch modes

---

## 4. 📦 JSON Data Schema Design

### `categories.json`

```json
{
  "categories": [
    {
      "id": "writing",
      "label": "Writing & Editing",
      "icon": "✍️",
      "description": "Draft, rewrite, proofread, and improve text",
      "color": "#6C5CE7",
      "subcategories": [
        "email", "report", "documentation", "creative-writing", "editing"
      ]
    },
    {
      "id": "coding",
      "label": "Coding & Development",
      "icon": "💻",
      "description": "Generate, review, debug, and explain code",
      "color": "#00B894",
      "subcategories": [
        "code-generation", "debugging", "code-review", "architecture", "testing"
      ]
    },
    {
      "id": "analysis",
      "label": "Data & Analysis",
      "icon": "📊",
      "description": "Analyze data, find trends, and build insights",
      "color": "#FDCB6E",
      "subcategories": [
        "data-analysis", "reporting", "forecasting", "comparison"
      ]
    }
  ]
}
```

### `techniques.json`

```json
{
  "techniques": [
    {
      "id": "chain-of-thought",
      "name": "Chain-of-Thought (CoT)",
      "icon": "🔗",
      "difficulty": "beginner",
      "summary": "Ask the LLM to reason step by step before giving a final answer.",
      "when_to_use": [
        "Math or logic problems",
        "Multi-step reasoning tasks",
        "When you need to verify the LLM's logic"
      ],
      "how_it_works": "By explicitly asking the model to 'think step by step', you activate more thorough reasoning pathways, reducing errors on complex tasks.",
      "example_prompt": "Solve this problem step by step:\nA factory produces 450 cars per day. If production increases by 12% in Q2 and then decreases by 5% in Q3, how many cars per day are produced in Q3?",
      "example_output": "Step 1: Q1 production = 450 cars/day\
Step 2: Q2 increase = 450 × 1.12 = 504 cars/day\
Step 3: Q3 decrease = 504 × 0.95 = 478.8 cars/day\
\
Answer: 478.8 cars per day in Q3.",
      "pro_tips": [
        "Add 'Let's think step by step' at the end of your prompt",
        "Works best for math, logic, and multi-factor decisions",
        "Combine with role prompting for even better results"
      ],
      "tags": ["reasoning", "math", "logic", "beginner"],
      "related_techniques": ["tree-of-thought", "self-consistency"],
      "compatible_llms": ["all"]
    },
    {
      "id": "few-shot",
      "name": "Few-Shot Prompting",
      "icon": "🎯",
      "difficulty": "beginner",
      "summary": "Provide a few examples of the desired input-output pattern before your actual request.",
      "when_to_use": [
        "Classification or labeling tasks",
        "Formatting output consistently",
        "When zero-shot results are inconsistent"
      ],
      "how_it_works": "Examples act as implicit instructions. The LLM identifies the pattern and applies it to your new input.",
      "example_prompt": "Classify the sentiment:\n\n'The new Camry handles beautifully' → Positive\
'Delivery was delayed by 3 weeks' → Negative\
'The car is silver' → Neutral\
'This hybrid gets amazing fuel economy' → ",
      "example_output": "Positive",
      "pro_tips": [
        "Use 2-5 examples for best results",
        "Include edge cases in your examples",
        "Keep examples diverse but consistent in format"
      ],
      "tags": ["classification", "formatting", "beginner"],
      "related_techniques": ["zero-shot", "chain-of-thought"],
      "compatible_llms": ["all"]
    }
  ]
}
```

### `templates.json`

```json
{
  "templates": [
    {
      "id": "email-professional",
      "name": "Professional Email Drafter",
      "icon": "📧",
      "category": "writing",
      "subcategory": "email",
      "technique_used": ["role-prompting", "constraint-setting"],
      "difficulty": "beginner",
      "description": "Generate a polished professional email with appropriate tone.",
      "prompt_template": "You are a professional communication specialist.\n\
Write an email with the following details:\
- **Purpose:** {{purpose}}\
- **Recipient:** {{recipient}}\
- **Tone:** {{tone}}\
- **Key Points:**\
{{key_points}}\
\
Keep the email concise (under {{max_words}} words). Use a clear subject line.",
      "variables": [
        { "key": "purpose", "label": "What is the email about?", "type": "text", "placeholder": "Request project timeline update" },
        { "key": "recipient", "label": "Who is it for?", "type": "text", "placeholder": "Team lead, senior manager, client" },
        { "key": "tone", "label": "Desired tone", "type": "select", "options": ["Formal", "Friendly", "Urgent", "Diplomatic"] },
        { "key": "key_points", "label": "Key points to include", "type": "textarea", "placeholder": "- Deadline is May 15\
- Need status on Phase 2\
- Budget concern" },
        { "key": "max_words", "label": "Max word count", "type": "number", "default": 200 }
      ],
      "tags": ["email", "writing", "communication", "beginner"]
    }
  ]
}
```

### `builder-flows.json`

```json
{
  "flows": [
    {
      "id": "universal-builder",
      "name": "Universal Prompt Builder",
      "steps": [
        {
          "step": 1,
          "question": "What do you want the AI to do?",
          "field": "task",
          "type": "select",
          "options": [
            { "value": "write", "label": "✍️ Write something", "next": 2 },
            { "value": "analyze", "label": "📊 Analyze or summarize", "next": 2 },
            { "value": "code", "label": "💻 Help with code", "next": 2 },
            { "value": "brainstorm", "label": "💡 Brainstorm ideas", "next": 2 },
            { "value": "explain", "label": "🎓 Explain a concept", "next": 2 },
            { "value": "other", "label": "⚙️ Something else", "next": 2 }
          ]
        },
        {
          "step": 2,
          "question": "Describe your specific task in a sentence or two.",
          "field": "description",
          "type": "textarea",
          "placeholder": "e.g., Write a summary of our Q3 supply chain report for leadership",
          "next": 3
        },
        {
          "step": 3,
          "question": "Who is the intended audience?",
          "field": "audience",
          "type": "text",
          "placeholder": "e.g., Senior management, engineering team, customers",
          "next": 4
        },
        {
          "step": 4,
          "question": "What tone or style should the AI use?",
          "field": "tone",
          "type": "select",
          "options": [
            { "value": "professional", "label": "Professional" },
            { "value": "casual", "label": "Casual & Friendly" },
            { "value": "technical", "label": "Technical & Precise" },
            { "value": "simple", "label": "Simple & Plain Language" }
          ],
          "next": 5
        },
        {
          "step": 5,
          "question": "Any specific format for the output?",
          "field": "format",
          "type": "select",
          "options": [
            { "value": "paragraph", "label": "Paragraph" },
            { "value": "bullets", "label": "Bullet Points" },
            { "value": "table", "label": "Table" },
            { "value": "code", "label": "Code Block" },
            { "value": "email", "label": "Email Format" },
            { "value": "any", "label": "No Preference" }
          ],
          "next": 6
        },
        {
          "step": 6,
          "question": "Any constraints or rules the AI should follow?",
          "field": "constraints",
          "type": "textarea",
          "placeholder": "e.g., Keep under 300 words, avoid jargon, include data sources",
          "next": "generate"
        }
      ],
      "output_template": "{{role_sentence}}\n\
**Task:** {{description}}\
\
**Audience:** {{audience}}\
\
**Tone:** {{tone}}\n\
**Output Format:** {{format}}\
\n{{constraints_sentence}}"
    }
  ]
}
```

### `lessons.json`

```json
{
  "lessons": [
    {
      "id": "lesson-01",
      "title": "Why Prompts Matter",
      "icon": "🌱",
      "order": 1,
      "difficulty": "beginner",
      "estimated_minutes": 3,
      "content": [
        {
          "type": "text",
          "value": "An LLM is only as good as the instructions you give it. A well-crafted prompt can be the difference between a useless response and a brilliant one."
        },
        {
          "type": "comparison",
          "bad_prompt": "Tell me about cars.",
          "good_prompt": "List the top 5 differences between hybrid and fully electric vehicles in a comparison table. Include cost, range, maintenance, environmental impact, and charging infrastructure.",
          "explanation": "The good prompt specifies quantity, format, and exact comparison criteria."
        },
        {
          "type": "quiz",
          "question": "Which prompt will give a more useful result?",
          "options": [
            "Summarize this.",
            "Summarize this 10-page report in 5 bullet points, focusing on financial risks and action items for Q4."
          ],
          "correct": 1,
          "explanation": "The second prompt specifies length, format, focus areas, and timeframe."
        }
      ],
      "badge": {
        "name": "First Steps",
        "icon": "🌱"
      }
    }
  ]
}
```

### `glossary.json`

```json
{
  "terms": [
    {
      "term": "Zero-Shot",
      "definition": "Asking the LLM to perform a task without providing any examples.",
      "related": ["few-shot", "one-shot"]
    },
    {
      "term": "Hallucination",
      "definition": "When an LLM generates information that sounds plausible but is factually incorrect or fabricated.",
      "related": ["grounding", "RAG"]
    },
    {
      "term": "Temperature",
      "definition": "A parameter controlling randomness in LLM output. Lower = more focused and deterministic. Higher = more creative and varied.",
      "related": ["top-p", "sampling"]
    }
  ]
}
```

---

## 5. ✨ Feature Ideas — Ranked by Impact vs. Effort

### 🟢 MVP (Must Have — Low/Medium Effort, High Impact)

| # | Feature | Description |
|---|---|---|
| 1 | **Category Card Grid** | Visual grid of use-case categories with emoji icons and color coding |
| 2 | **Technique Detail View** | Expandable cards showing summary, when to use, examples, pro tips |
| 3 | **Template Browser** | Browse and filter ready-to-use templates by category/difficulty |
| 4 | **Variable Fill-In** | Click a template → fill in `{{variables}}` → get assembled prompt |
| 5 | **Copy to Clipboard** | One-click copy with animated confirmation toast |
| 6 | **Search** | Fuzzy search across techniques, templates, and glossary |
| 7 | **Favorites** | Star any technique/template, view in favorites panel (localStorage) |
| 8 | **Dark/Light Mode** | Toggle with system preference detection |
| 9 | **Difficulty Badges** | Beginner 🟢 / Intermediate 🟡 / Advanced 🔴 tags on all content |
| 10 | **Prompt of the Day** | Rotates through techniques daily (deterministic based on date) |

### 🟡 V2 (Nice to Have — Medium Effort, High Value)

| # | Feature | Description |
|---|---|---|
| 11 | **Guided Prompt Builder Wizard** | Step-by-step form that assembles a structured prompt |
| 12 | **Learn Mode** | Mini-lessons with good/bad prompt comparisons |
| 13 | **Interactive Quizzes** | Multiple choice quizzes after each lesson |
| 14 | **Progress Tracker** | Track which techniques user has explored, badge unlock |
| 15 | **Recently Used** | History of last 20 copied/built prompts |
| 16 | **Glossary Panel** | Searchable A-Z glossary of prompting terms |
| 17 | **Technique Comparison** | Side-by-side view of two techniques |

### 🔴 V3 (Future — Higher Effort, Differentiating)

| # | Feature | Description |
|---|---|---|
| 18 | **Prompt Playground** | Editable text area with syntax highlighting for `{{variables}}` |
| 19 | **Export/Import JSON** | Let users export their favorites/custom templates as JSON |
| 20 | **Community Templates** | Internal sharing of custom templates (would need backend) |
| 21 | **LLM-Specific Tips** | Toggle to show tips specific to ChatGPT vs Claude vs Gemini |
| 22 | **Prompt Analyzer** | Paste in an existing prompt and get suggestions for improvement |
| 23 | **Gamification Leaderboard** | Points system for learning engagement |

---

## 6. 📂 Proposed Content Categories (30 Techniques, ~60 Templates)

### Techniques (~30)

| # | Technique | Difficulty |
|---|---|---|
| 1 | Zero-Shot Prompting | 🟢 Beginner |
| 2 | Few-Shot Prompting | 🟢 Beginner |
| 3 | Role / Persona Prompting | 🟢 Beginner |
| 4 | Chain-of-Thought (CoT) | 🟢 Beginner |
| 5 | Step-by-Step Instructions | 🟢 Beginner |
| 6 | Constraint Setting | 🟢 Beginner |
| 7 | Output Format Specification | 🟢 Beginner |
| 8 | RICE Framework | 🟡 Intermediate |
| 9 | CRISP Framework | 🟡 Intermediate |
| 10 | Iterative Refinement | 🟡 Intermediate |
| 11 | Negative Prompting | 🟡 Intermediate |
| 12 | Delimiter Usage | 🟡 Intermediate |
| 13 | Self-Consistency | 🟡 Intermediate |
| 14 | Prompt Chaining | 🟡 Intermediate |
| 15 | Template / Fill-in-the-Blank | 🟡 Intermediate |
| 16 | Contextual Grounding | 🟡 Intermediate |
| 17 | Audience Tailoring | 🟡 Intermediate |
| 18 | Comparison Prompting | 🟡 Intermediate |
| 19 | Socratic Prompting | 🟡 Intermediate |
| 20 | Reverse Prompting | 🟡 Intermediate |
| 21 | Tree-of-Thought | 🔴 Advanced |
| 22 | Meta-Prompting | 🔴 Advanced |
| 23 | Recursive Summarization | 🔴 Advanced |
| 24 | Multi-Persona Debate | 🔴 Advanced |
| 25 | ReAct (Reason + Act) | 🔴 Advanced |
| 26 | Prompt Decomposition | 🔴 Advanced |
| 27 | Emotional / Tone Steering | 🔴 Advanced |
| 28 | Few-Shot + CoT Hybrid | 🔴 Advanced |
| 29 | System Message Design | 🔴 Advanced |
| 30 | RAG Prompt Patterns | 🔴 Advanced |

### Template Categories (~60 templates spread across)

- ✍️ **Writing & Editing** — Emails, Reports, Documentation, Proofreading
- 💻 **Coding & Dev** — Code Gen, Review, Debug, Explain, Test Cases
- 📊 **Data & Analysis** — Summarize data, Trends, Comparisons
- 🧪 **Research & Learning** — Explain concepts, Literature review, Q&A
- 📋 **Summarization** — Meeting notes, Documents, Long-form content
- 🎨 **Creative & Brainstorm** — Ideation, Naming, Marketing copy
- 🤝 **Communication** — Presentations, Proposals, Stakeholder updates
- ⚙️ **Process & Strategy** — Decision frameworks, Root cause, SWOT

---

## 7. 🗺️ Phased Roadmap

```
MVP (2-3 weeks)
├── New tab page shell with routing
├── Category grid + Technique browser
├── Template browser with variable fill-in
├── Copy to clipboard
├── Fuzzy search
├── Favorites (localStorage)
├── Dark/Light mode
├── Prompt of the Day
├── 30 techniques + 40 templates in JSON
└── Responsive layout

V2 (2-3 weeks after MVP)
├── Guided Prompt Builder wizard
├── Learn mode with 10 mini-lessons
├── Interactive quizzes
├── Progress tracker + badges
├── Glossary panel
├── Recently used history
├── Technique comparison view
└── 20 additional templates

V3 (Future)
├── Prompt Playground with syntax highlighting
├── Export/Import user data
├── LLM-specific tips toggle
├── Prompt Analyzer (paste & improve)
├── Template sharing
└── Extended gamification
```

---

## 8. 🎮 Fun & Engagement Ideas

- **🎲 Random Prompt Challenge** — "Can you use this technique for your next task? Try it!" button
- **💡 Did You Know?** — Random prompting tips that appear on each new tab open
- **🏅 Badge System** — Unlock badges like "Explorer" (viewed 10 techniques), "Builder" (built 5 prompts), "Scholar" (completed 5 lessons)
- **📈 Streak Counter** — "You've opened PromptPad 5 days in a row!"
- **🎨 Theme Accents** — Let users pick an accent color for personalization
- **⚡ Keyboard-First** — Power users can navigate entirely with keyboard shortcuts
- **🔄 Before/After Comparisons** — Show weak vs. strong prompts side by side with animated toggle

---

## Next Steps

Would you like me to:

1. **🚀 Build the full MVP code** — Complete `manifest.json`, `newtab.html`, all JS modules, CSS, and JSON data files ready to sideload?
2. **📝 Flesh out all 30 techniques** — Complete the full `techniques.json` with detailed content?
3. **📐 Create a more detailed wireframe** — ASCII or described UI for each view/screen?
4. **🎨 Start with a specific module** — e.g., just the Prompt Builder wizard or just the Explore mode?

Let me know how you'd like to proceed! 🚀