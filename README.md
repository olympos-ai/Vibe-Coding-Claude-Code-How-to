# 🚀 Vibe Coding with Claude Code: PLANNING.md + Task.md Methodology

> A systematic approach to building software projects with AI assistance - stay organized, ship faster, and never lose context.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)
[![Claude Code](https://img.shields.io/badge/Built%20with-Claude%20Code-orange)](https://claude.ai/code)

---

## 📖 Table of Contents

- [What is This?](#what-is-this)
- [Why Use This Methodology?](#why-use-this-methodology)
- [Quick Start](#quick-start)
- [The Two-File System](#the-two-file-system)
- [How to Use](#how-to-use)
- [Templates](#templates)
- [Real-World Example](#real-world-example)
- [Best Practices](#best-practices)
- [Contributing](#contributing)
- [License](#license)

---

## 🤔 What is This?

This repository contains a **proven methodology** for building software projects using [Claude Code](https://claude.ai/code) with two complementary planning documents:

1. **PLANNING.md** - Your strategic vision and high-level decisions
2. **Task.md** - Your tactical implementation roadmap with progress tracking

This system helps you:
- ✅ Stay organized throughout development
- ✅ Give Claude Code better context for more relevant suggestions
- ✅ Track progress visually with checkboxes
- ✅ Document decisions for your future self and team
- ✅ Ship projects systematically without getting lost

---

## 💡 Why Use This Methodology?

### The Problem

Building software with AI assistance can get chaotic:
- 😵 Lost context between sessions
- 🔄 Repeating the same explanations to AI
- 📝 Forgetting what you've already built
- 🎯 Unclear priorities and next steps
- 🤷 Mixing strategic decisions with implementation details

### The Solution

**Separate strategy from tactics** using two focused documents:

```
PLANNING.md (The "What" and "Why")
   ↓
   Defines vision, features, and architecture
   ↓
Task.md (The "How" and "When")
   ↓
   Breaks down into actionable implementation steps
   ↓
Claude Code uses both for context
   ↓
Ship features systematically ✨
```

### Benefits

**For Solo Developers:**
- 📊 Visual progress tracking
- 🧠 Offload mental overhead
- 🤖 More effective AI collaboration
- 📚 Documentation built-in

**For Teams:**
- 🎯 Aligned on vision and goals
- 👥 Clear task ownership
- 🚀 Faster onboarding
- 📈 Easy progress reviews

**For AI Collaboration:**
- 🎯 Claude Code understands your project context
- 💡 More relevant and focused suggestions
- ✅ Tracks completed vs. pending tasks
- 🔄 Maintains consistency across sessions

---

## ⚡ Quick Start

### 1. Copy the Templates

Download or copy these three files to your project:

```bash
git clone https://github.com/YOUR_USERNAME/Vibe-Coding-Claude-Code-How-to.git
cd Vibe-Coding-Claude-Code-How-to

# Copy templates to your project
cp PLANNING_TEMPLATE.md /path/to/your/project/PLANNING.md
cp TASK_TEMPLATE.md /path/to/your/project/Task.md
```

### 2. Start with PLANNING.md

Open Claude Code and say:

```
"I want to build [your project idea]. Help me create a PLANNING.md
based on PLANNING_TEMPLATE.md"
```

Claude will guide you through:
- Defining your project vision
- Identifying core features
- Choosing your tech stack
- Planning your architecture

### 3. Break Down into Task.md

Once your PLANNING.md is solid:

```
"Based on PLANNING.md, help me create a detailed Task.md
for implementation using TASK_TEMPLATE.md"
```

Claude will convert your strategic plan into actionable tasks.

### 4. Start Building

```
"@Task.md What should I work on next?"
```

Claude references both files and helps you implement systematically.

---

## 📋 The Two-File System

### PLANNING.md - Strategic Vision

**Purpose:** High-level project planning

**Contains:**
- 🎯 Project description and goals
- 👥 Target audience and use cases
- ⭐ Core features and roadmap
- 🏗️ Technical architecture decisions
- 💰 Business model and revenue strategy
- 📊 Competitive analysis
- 🎨 Marketing and growth strategy

**Update when:**
- Starting a new project
- Making major architectural decisions
- Adding significant features
- Pivoting strategy

**Example from our Turbotube project:**
```markdown
## Project Description
Turbotube is the first AI assistant built specifically for YouTube
– not for PDFs or websites. Analyzes videos and comments in seconds.

## Target Audiences
- Creators: Growth & Community Management
- Viewers: Learning & Research

## Revenue Model
Credit-based system with daily free limit
```

### Task.md - Implementation Roadmap

**Purpose:** Detailed execution tracking

**Contains:**
- ✅ Implementation steps with checkboxes
- 🔧 Technical specifications
- 🗄️ Database schemas
- 🌐 API endpoint definitions
- 🎨 Component specifications
- 🧪 Testing requirements
- 🚀 Deployment tasks

**Update when:**
- Daily as you complete tasks
- Breaking down features into subtasks
- After completing milestones
- Encountering blockers

**Example from our Turbotube project:**
```markdown
### 1. Set Up User Authentication
- [X] Implement login/registration with Google OAuth
- [X] Store user IDs in transcript records
- [ ] Create protected routes
- [ ] Add Apple OAuth

### 2. Extend Data Model
- [X] Add `user_id` column to transcripts table
- [X] Create transcripts table with fields...
- [ ] Set up Row Level Security (RLS)
```

---

## 🎯 How to Use

### Week 1: Planning Phase

**Day 1-2: Create PLANNING.md**
```
You: "Help me create a PLANNING.md for a YouTube transcript analyzer"

Claude: "Let me help you plan this. First, let's clarify:
- Who is your target audience?
- What's the main problem you're solving?
- Do you have a revenue model in mind?"

You: "I want to focus on creators first, viewers later"

Claude: [Creates strategic document with tailored features]
```

**Day 3: Create Task.md**
```
You: "Based on PLANNING.md, create a detailed Task.md starting
with MVP features"

Claude: [Creates implementation roadmap with Phase 1 tasks]
```

### Week 2-4: Development Phase

**Daily Workflow:**

```
Morning:
You: "@Task.md What should I work on next?"
Claude: "Looking at your progress, let's implement authentication
(Section 1). I'll start with Google OAuth..."

Afternoon:
You: "Authentication is done. Update @Task.md and tell me what's next"
Claude: [Marks tasks complete, suggests next priority]

End of Day:
You: "@Task.md Give me a progress report"
Claude: "Completed: 15/45 tasks (33%). Next up: Database schema..."
```

### Week 5+: Review and Iterate

```
You: "Let's review what we've built against PLANNING.md"

Claude: [Compares Task.md progress with PLANNING.md goals]

Completed:
✅ Google OAuth authentication
✅ Database with user and transcript tables
✅ Core API endpoints

Remaining for MVP:
❌ Permission checks and RLS
❌ User profile page
```

---

## 📦 Templates

This repository includes three template files:

### 1. PLANNING_TEMPLATE.md
Strategic planning template with sections for:
- Project description and vision
- Target audience analysis
- Feature roadmap (MVP → Advanced)
- Technical architecture
- Revenue model and pricing
- User journey mapping
- Competitive analysis
- Marketing strategy
- Development roadmap

### 2. TASK_TEMPLATE.md
Implementation tracking template with:
- Detailed task breakdowns
- Progress checkboxes
- Technical specifications
- API endpoint definitions
- Database schema examples
- Testing strategies
- Deployment checklists
- Performance optimization tasks

### 3. HOW_TO_USE_PLANNING_FILES.md
Comprehensive guide covering:
- The two-file system explained
- Step-by-step workflow
- Real-world examples
- Advanced tips and tricks
- Common mistakes to avoid
- Best practices

---

## 🌟 Real-World Example

Here's how I used this system to build [Turbotube](https://turbotube.app):

### PLANNING.md (Strategic Level)
```markdown
# Turbotube - AI Assistant for YouTube

## Vision
First AI assistant built specifically for YouTube creators and viewers

## Target Audiences
1. Content Creators - Growth & Community Management
2. Viewers - Learning & Research

## Core Features
- Chat with video transcripts
- Comment sentiment analysis
- Collection management
- Cross-video knowledge base

## Tech Stack
- Frontend: Next.js 15 + TypeScript + Tailwind
- Backend: Flask (Python 3.13)
- Database: PostgreSQL
- AI: Mistral AI API
- Auth: Auth.js with Google OAuth
```

### Task.md (Tactical Level)
```markdown
### 1. Set Up User Authentication
- [X] Implement Google OAuth login
- [X] Store user IDs in database
- [ ] Add Apple OAuth
- [ ] Create protected routes

### 2. Extend Data Model
- [X] Create users table
- [X] Create transcripts table with:
  - id, user_id, video_id
  - transcript_with_timestamps
  - transcript_plain
  - created_at, youtube_title
- [ ] Set up Row Level Security

### 3. API Endpoints
- [X] POST /save_transcript
- [X] GET /transcripts
- [X] GET /transcripts/:id
- [ ] DELETE /transcripts/:id
- [ ] PUT /transcripts/:id
```

### Result
- ✅ **170+ tasks tracked** systematically
- ✅ **Zero context loss** between coding sessions
- ✅ **Clear progress visibility** at all times
- ✅ **Better AI suggestions** from Claude Code
- ✅ **Shipped MVP** in 4 weeks

---

## 💎 Best Practices

### ✅ Do This

1. **Reference files with @**
   ```
   "@Task.md What's our progress on authentication?"
   "@PLANNING.md What tech stack did we decide on?"
   ```

2. **Update immediately**
   - Mark tasks complete as soon as they're done
   - Document decisions when you make them

3. **Break down large tasks**
   ```markdown
   - [ ] Implement authentication
     - [X] Set up OAuth provider
     - [X] Create login endpoint
     - [ ] Add protected routes
     - [ ] Implement logout
   ```

4. **Keep PLANNING.md high-level**
   - Focus on "what" and "why"
   - Save "how" for Task.md

5. **Make Task.md actionable**
   - Use clear, specific task descriptions
   - Include technical details and specs

### ❌ Avoid This

1. **Don't mix strategy and tactics**
   - ❌ Putting API specs in PLANNING.md
   - ✅ Keep PLANNING.md strategic, Task.md tactical

2. **Don't forget to update**
   - ❌ Completing 10 tasks without checking them off
   - ✅ Update Task.md immediately

3. **Don't be too vague**
   - ❌ "Implement authentication"
   - ✅ "Set up Google OAuth with redirect flow and session management"

4. **Don't overplan**
   - ❌ Planning every detail for 6 months
   - ✅ Detailed plan for 2-4 weeks, high-level beyond that

---

## 🎓 Example Commands

Try these with Claude Code:

**Starting a project:**
```
"Based on PLANNING_TEMPLATE.md, help me create a PLANNING.md
for [my project idea]"
```

**Creating implementation plan:**
```
"Based on my PLANNING.md, create a detailed Task.md using TASK_TEMPLATE.md"
```

**Daily development:**
```
"@Task.md What should I work on next?"
"@Task.md Let's implement section 3 (API Endpoints)"
```

**Tracking progress:**
```
"@Task.md Generate a progress report"
"What percentage of Task.md is complete?"
"Show me all incomplete tasks in @Task.md"
```

**Adding features:**
```
"Add [new feature] to @PLANNING.md and create implementation
tasks in @Task.md"
```

**Strategic decisions:**
```
"@PLANNING.md Should we use PostgreSQL or MongoDB for this project?"
"Based on @PLANNING.md, what's our target audience's biggest pain point?"
```

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. **Share your experience** - Open an issue with your success story
2. **Improve templates** - Submit PRs with template enhancements
3. **Add examples** - Share real-world examples from your projects
4. **Fix issues** - Help improve documentation and clarity

### How to Contribute

1. Fork this repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit your changes (`git commit -m 'Add some improvement'`)
4. Push to the branch (`git push origin feature/improvement`)
5. Open a Pull Request

---

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- Built with [Claude Code](https://claude.ai/code) by Anthropic
- Inspired by the need for better AI-assisted development workflows
- Thanks to the developer community for feedback and contributions

---

## 📞 Questions or Feedback?

- **Issues:** Open an issue in this repository
- **Discussions:** Start a discussion for questions or ideas
- **Twitter:** [@YourTwitterHandle](https://twitter.com/YourTwitterHandle)

---

## ⭐ Show Your Support

If this methodology helped you build better software:

1. ⭐ Star this repository
2. 🐦 Share on Twitter with #VibeCoding
3. 📝 Write about your experience
4. 🤝 Contribute improvements

---

**Happy Building!** 🚀

*Stop building in chaos. Start building with a system.*
