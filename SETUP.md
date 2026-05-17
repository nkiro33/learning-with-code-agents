# Learning Agent Setup Guide

This guide explains how to configure and use the two learning agents: **Code Writer** and **Code Reviewer**. Read this once before starting your project.

---

## Directory Structure

Your project should include the following docs at the root level:

```
your-project/
├── docs/
│   ├── SETUP.md              ← this file
│   ├── course-content.md     ← you fill this in once, never change it again
│   ├── progress.md           ← you update this as you go
│   └── AGENT-NOTES.md        ← written by the agents, do not edit manually
└── ... (your project files)
```

---

## Step 1: Fill in `course-content.md`

Open `docs/course-content.md` and complete all sections. This file is **set once and never changed** — it represents the full scope of your course from start to finish.

The agents use it to know what you are expected to learn, what is out of scope, and whether any issues you encounter stem from missing prerequisites.

> See the template in `docs/course-content.md` for the exact sections to fill in.

---

## Step 2: Fill in `progress.md` (and keep it updated)

Open `docs/progress.md` and fill in your starting state. **Update this file regularly** as you progress through the course — ideally after each study session or before asking for a review.

Focus on writing:
- What topics you have covered so far
- Any topics you are finding difficult or unclear

The reviewer uses this to calibrate feedback. If your progress is out of date, the reviewer will ask whether to proceed on the current state or wait for you to update it.

> See the template in `docs/progress.md` for the exact sections to fill in.

---

## Step 3: Commit before every review

Each time you want a review, **commit your changes first**. The reviewer always runs git commands at the start of a session to inspect what has changed. It will not rely on pasted code as its primary source.

If you have uncommitted changes when the reviewer starts, it will ask whether it should commit them before proceeding.

Commit messages are generated automatically by the reviewer based on what was added and what is new in your progress file. You do not need to write them yourself.

---

## The Two Agents

### Code Writer

The writer's job is to write exactly what you ask — nothing more.

- It does **not** suggest improvements, alternatives, or best practices unless you ask.
- It will ask clarifying questions if your request is too vague to implement unambiguously.
- It writes code; it does not teach.

**Asking for approach guidance (use sparingly):**
You can ask the writer to help you think through *how* to build something — for example, "should I use a function or a class here?" or "how should I structure this feature given what I know?". When you do this, the writer will read your `course-content.md` and `progress.md` to give you contextual guidance.

> ⚠️ **This is not recommended as a habit.** Figuring out the approach yourself is a core part of learning. Use this only when you are genuinely stuck on direction, not as a shortcut to skip design thinking. The writer will remind you of this each time.

### Code Reviewer

The reviewer's job is to give you feedback calibrated to where you are in the course.

- It always reads your `course-content.md` and `progress.md` before reviewing.
- It always runs git commands first to see what has changed.
- It suggests changes; it does not rewrite your code unless you explicitly ask.
- It flags issues outside your current course scope and explains briefly why — then asks if you want to know more.
- If an issue is caused by a missing prerequisite, it will tell you clearly.
- It logs its findings to `AGENT-NOTES.md` for continuity.

---

## `AGENT-NOTES.md`

This file is maintained by the agents. Do not edit it manually.

It records what was flagged in each review session, what you asked to have explained, and any unresolved issues. Both agents read it at the start of a session to avoid repeating themselves and to stay consistent across sessions.

---

## Quick Reference

| I want to...                        | Use...        | Notes                                              |
|-------------------------------------|---------------|----------------------------------------------------|
| Write a specific piece of code      | Code Writer   | Be specific. Vague requests will prompt questions. |
| Think through how to build something| Code Writer   | Not recommended often — see above.                 |
| Get feedback on my code             | Code Reviewer | Commit first.                                      |
| Track what I've learned             | `progress.md` | Update before each review session.                 |
| See what was flagged before         | `AGENT-NOTES.md` | Read-only for you.                              |
