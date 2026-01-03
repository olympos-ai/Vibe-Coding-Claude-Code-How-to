# Building Software with Claude Code: The Two-File Method

A simple way to stay organized when building software with AI. Use two files to keep your planning and implementation straight.

## What This Is

When you're building software with Claude Code, it's easy to lose track of what you're doing. This method uses two files to keep everything organized:

**PLANNING.md** - What you're building and why
**Task.md** - How you're building it, step by step

## Why This Works

Working with AI on a project can get messy fast. You lose context between sessions, forget what you already built, and end up explaining the same things over and over.

The solution is simple: keep your big-picture strategy separate from your daily tasks. PLANNING.md holds your vision and decisions. Task.md breaks everything down into checkboxes you can actually work through.

Claude Code reads both files and understands exactly where you are in your project.

## How to Use It

### Starting Out

1. Copy the templates to your project
2. Fill out PLANNING.md with your project idea, who it's for, and what features you need
3. Ask Claude to turn your PLANNING.md into a Task.md with checkboxes
4. Start working through the tasks

### Daily Work

Just tell Claude: `@Task.md what should I work on next?`

It'll look at what's done, what's left, and suggest what to tackle. When you finish something, check it off. Claude keeps track and helps you stay on course.

### Example Commands

**Getting started:**
```
"Help me create a PLANNING.md for a YouTube transcript analyzer"
"Based on my PLANNING.md, create a Task.md"
```

**While building:**
```
"@Task.md What's next?"
"Mark authentication as done in @Task.md"
"@Task.md Show me what's left for the MVP"
```

## What Goes Where

**PLANNING.md**
- Project description
- Who you're building for
- Main features
- Tech stack choices
- Why you made certain decisions

**Task.md**
- Step-by-step implementation checklist
- Database schemas
- API endpoints
- Specific technical details
- Testing and deployment steps

## Real Example

Here's how I used this to build Turbotube:

**PLANNING.md had:**
- Vision: AI assistant for YouTube creators
- Target: Content creators first, viewers later
- Core features: Chat with videos, sentiment analysis, collections
- Tech: Next.js, Flask, PostgreSQL, Mistral AI

**Task.md had:**
- Set up Google OAuth (done)
- Create database tables (done)
- Build API endpoints (in progress)
- Add protected routes (todo)
- 170+ tasks total

Result: Shipped MVP in 4 weeks without losing track of anything.

## Tips

**Do:**
- Reference files with @ when talking to Claude (`@Task.md`, `@PLANNING.md`)
- Check off tasks as soon as you finish them
- Break big tasks into smaller checkboxes
- Keep PLANNING.md high-level, Task.md detailed

**Don't:**
- Put API specs in PLANNING.md (that's Task.md stuff)
- Let tasks pile up without checking them off
- Be vague ("implement auth" vs "Set up Google OAuth with session management")

## Templates Included

**PLANNING_TEMPLATE.md** - Strategic planning template
**TASK_TEMPLATE.md** - Implementation checklist template
**HOW_TO_USE_PLANNING_FILES.md** - Detailed guide with examples

## Contributing

Got ideas to make this better? Open an issue or submit a PR. Real-world examples from your projects are especially welcome.

## License

MIT License - use it however you want.
