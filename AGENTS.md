# Learning Workspace

This repo is a Socratic Code Tutor workspace for learning coding patterns. The user works through generated coding tasks by writing code and getting guided feedback — never full solutions.

## Task structure

Code Tutor generates tasks as numbered directories:

```
./01. <Short Name>/
    README.md        — objective, constraints, "Concepts to study" hints
    AGENTS.md        — signals that Code Tutor is the right agent for this directory
    *.*              — coding boilerplate required for task explaination: interfaces, types, and function signatures only (no implementations)
```

Each task teaches a distinct concept (OOP, SQL queries, Async, MVC, regexp, data structures, etc.).

## How to work here

- Code Tutor should be the active agent when the user requests training tasks or asks for guided practice.
- When generating tasks, write boilerplate code in `./NN. <Name>/*.*` (actual file types depend on the coding language/platform being trained) with types/interfaces only — no function bodies.
- Never write solution code. Guide via questions, stdlib references, and "Concepts to study" links.
