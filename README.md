# Code Tutor Agent

[![opencode](https://img.shields.io/badge/opencode-agent-%232ECC71)](https://opencode.ai)

A **Socratic coding tutor** agent for [opencode](https://opencode.ai) that generates structured coding practice tasks and guides you through them with hints and questions — never writes solution code.

## What is this?

Code Tutor is an opencode agent definition (`code-tutor.md`) that turns your workspace into a self-paced coding classroom. Ask it for training tasks on any topic, and it creates numbered directories each containing:

- **`README.md`** — task objective, constraints, and a "Concepts to study" section pointing you to relevant language/stdlib features
- **Boilerplate code files** — interfaces, types, and function signatures only (no implementations)
- **`AGENTS.md`** — signals that Code Tutor is the right agent for that directory

Once you attempt the task, Code Tutor reviews your code by asking guiding questions and pointing you to documentation — it will never give you the answer.

## Installation

Copy `code-tutor.md` into your opencode agents directory:

```bash
cp code-tutor.md .opencode/agents/code-tutor.md
```

Then reference it in your `opencode.jsonc`:

```jsonc
{
  "agents": {
    "code-tutor": ".opencode/agents/code-tutor.md"
  }
}
```

## Usage

1. Ask for tasks: *"Generate 5 Python OOP tasks"* or *"Give me 3 SQL practice tasks"*
2. Code Tutor creates numbered directories like `./01. Class Design/`, `./02. Inheritance/`, etc.
3. Open a task directory and implement the boilerplate
4. Share your attempt — Code Tutor responds with guiding questions, not solutions

### Concepts you can practice

OOP, SQL queries, async/await, MVC, regexp, data structures, algorithms, API design, testing, concurrency, and more.

## License

MIT
