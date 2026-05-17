# Learning Agents for Serious Skill-Building

This project is a learning workflow built around two focused AI agents: a **Code Writer** and a **Code Reviewer**.

It is designed for learning something substantial, such as a new framework, backend development, a programming technique, or a larger project-based course. It is not meant for tiny scripts or quick one-off questions. The goal is to help you use AI in a disciplined way while still learning the material yourself.

**Quick Start:** Fill in `course-content.md` once, then update `progress.md` as you go. Use the Code Writer agent for writing code, the Code Reviewer for feedback after commits. See [`SETUP.md`](SETUP.md) for the full setup.

---

## Why Use This?

When learning a big topic, it is easy to fall into two bad patterns:

1. **Doing everything manually and getting stuck for too long.**
2. **Letting AI generate everything and not understanding what happened.**

This setup tries to avoid both.

The agents give you the benefits of AI support while keeping you responsible for the learning process. You still decide what you want to build, what you have learned, what you are struggling with, and when your code should be reviewed.

The system is especially useful when you want to:

- Learn a framework through a real project
- Build good coding habits gradually
- Get feedback that matches your current level
- Avoid being overwhelmed by advanced suggestions too early
- Keep track of what you have learned over time
- Use AI without becoming dependent on it

---

## What Problem Does It Solve?

Most AI coding help is too general.

If you ask a normal AI assistant for help, it may:

- Rewrite too much of your code
- Suggest advanced patterns before you are ready
- Skip over the exact thing you are trying to practise
- Give you a perfect solution that teaches you very little
- Forget what you already struggled with in previous sessions

This workflow fixes that by separating responsibilities.

The **Code Writer** writes only what you ask for. It does not take over the project, add extra features, or refactor things without permission.

The **Code Reviewer** checks your code based on your course content and current progress. It gives feedback that is appropriate for where you are, not where an experienced developer would be.

---

## How It Helps You Learn

The setup encourages you to think before asking for help.

Instead of saying:

> Build this feature for me.

You are encouraged to say something more specific:

> Write a function that takes this input and returns this output.

Or:

> Review this committed change and tell me whether I applied the topic correctly.

That matters because the goal is not just to finish the project. The goal is to understand the decisions behind the code.

Over time, this gives you a clearer learning loop:

1. Learn a topic from your course
2. Try to apply it yourself
3. Ask the writer for specific help only when needed
4. Commit your work
5. Ask the reviewer for feedback
6. Update your progress file
7. Continue with better awareness of your strengths and weak points

This makes your learning more intentional.

---

## It Takes Time First, But Saves Time Later

The first setup may feel slower than simply asking AI to code everything.

You need to:

- Fill in your course content
- Track your progress
- Keep your project committed with git
- Let the agents maintain notes
- Be clear about what you want help with

That initial structure takes some effort.

But once it is in place, it saves time later because the agents do not need to rediscover your context every session. They can see what the course covers, what you have already learned, what you are struggling with, and what was flagged before.

This reduces repeated explanations and helps the feedback stay consistent.

For a serious learning project, that trade-off is worth it.

---

## Why There Are Two Agents

The two-agent design prevents AI from doing too much at once.

### Code Writer

The writer is there to speed up implementation when you already know what you want.

It is useful when you need help writing a specific function, class, route, component, or small feature. It should not replace your thinking. You should instruct it clearly and understand what it writes.

This reflects how AI is used in real projects: it can speed up development, but you are still responsible for the design, the requirements, and the final code.

### Code Reviewer

The reviewer is there to slow you down in the right places.

It checks whether your code makes sense, whether you used the current course concepts correctly, and whether any issues are outside your current learning scope.

This helps you avoid copying code without understanding it.

---

## Who This Is For

This workflow is useful if you are learning something large enough to require structure, such as:

- Django
- React
- Flutter
- FastAPI
- SQL
- Machine learning engineering
- Backend development
- Data engineering
- A new programming language
- A full project-based course

It is especially helpful if you want to build a real project while learning, rather than only watching tutorials.

---

## Who This Is Not For

This setup is probably too much if you only want to:

- Solve a small coding problem
- Generate a quick script
- Ask a one-off syntax question
- Experiment without structure
- Build something as fast as possible without caring about learning

For those cases, a normal AI assistant is enough.

---

## What Makes This Different From Normal AI Help?

The important difference is that this system has memory through files.

Your learning context is stored in:

- `course-content.md` — what the course covers
- `progress.md` — what you have learned and what you are struggling with
- `AGENT-NOTES.md` — what the agents have already done or flagged

This means the agents are not just answering isolated questions. They are working within a learning record.

That makes the help more focused and less random.

---

## The Intuition

The intuition behind this setup is simple:

> Use AI like a junior helper, not like a replacement brain.

The writer helps you move faster, but only when you give clear instructions. That forces you to think about the task first.

The reviewer helps you improve, but it does not rewrite everything for you. That forces you to understand and fix your own work.

Together, they create a balance:

- AI speeds up the boring or mechanical parts
- You stay responsible for the thinking
- Reviews keep you honest
- Progress tracking keeps the learning visible

The aim is not to avoid AI. In real-life projects, developers use AI tools. The aim is to use AI in a way that still builds your own skill.

If used properly, this workflow helps you finish projects faster while understanding more, not less.
