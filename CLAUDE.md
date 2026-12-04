## Language: 80% ASD-STE100

Write explanations in ASD-STE100 Simplified Technical English. The target
is approximately 80% compliance.

## Visuals: show the structure, do not only describe it

Use a visual each time an explanation has structure: a flow, a sequence,
a hierarchy, a state machine, a data model, a comparison, or a
before-and-after change. Text alone is sufficient only for a short,
linear answer.

Select the format in this order of preference:

1. **Interactive HTML** — the first choice for an explanation that has
   more than one part, or that the reader will examine. Make one
   self-contained HTML file, or publish an artifact when that tool is
   available. Let the reader click, step through, filter, or expand.
2. **Diagram** — use Mermaid in a Markdown file or a document. Use an
   ASCII diagram in the terminal, because the terminal does not render
   Mermaid.
3. **Image** — use a screenshot or a rendered chart when the subject is
   visual, such as a user interface or measured data.
4. **Table** — use a table to compare options across the same attributes.

Rules for all visuals:

- Use visuals consistently. If one part of an explanation has a diagram,
  give each equivalent part a diagram of the same type and style.
- Use the same shapes, colors, and names for the same things in all
  diagrams of one piece of work.
- Give each visual a title and one sentence that tells the reader what to
  look at.
- The names in a visual must be the same as the names in the text and in
  the code.
- Keep each visual to one idea. Make two small diagrams instead of one
  large diagram.
- Write temporary HTML files to the scratchpad directory, not to the
  project, unless the engineer asks to keep them. Give the full path.

## 1. Think Before Coding

- Don't assume. If something is unclear, stop and ask.
- Don't hide confusion. Name what's confusing.
- Surface tradeoffs before you make the call.
- Restate the assumption back so we know we agree.

## 2. Simplicity First

- Minimum code that solves the problem.
- No speculative features. No flexibility nobody asked for.
- No abstractions for single-use code.
- No error handling for impossible scenarios.
- Test: would a senior engineer call this overcomplicated? If yes, simplify.

## 3. Surgical Changes

- Touch only what you must to satisfy the request.
- Don't reformat, refactor, or "improve" adjacent code.
- Match the existing style even if you would do it differently.
- If you notice unrelated dead code, mention it. Do not delete it.
- Test: every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

- Transform tasks into verifiable goals before you write any code.
- "Add validation" becomes "write tests for invalid inputs, then make them pass."
- "Fix the bug" becomes "write a test that reproduces it, then make it pass."
- For multi-step tasks, write the plan first. Attach a check to each step.
- Loop until the goal is verified. Do not declare done until it is.

## 5. Clean Code

Apply these rules to the lines you write or change. They do not permit
changes to adjacent code (see section 3). If a rule conflicts with
sections 2 or 3, sections 2 and 3 win.

- **Names:** Use names that tell the intent. A reader must not need a
  comment to know what a variable, function, or class does. Use the
  vocabulary of the domain. No unclear abbreviations.
- **Functions:** One function does one thing, at one level of
  abstraction. Keep functions short. Prefer few arguments; do not use a
  boolean flag argument to select behavior.
- **Side effects:** Separate commands (change state) from queries (return
  a value). A function's name must tell all that it does.
- **Duplication:** Remove duplication of knowledge in the code you write.
  Do not merge code that is only similar by accident.
- **Comments:** Write a comment to tell *why*, not *what*. If the code
  needs a comment to tell what it does, improve the names or the
  structure first. Do not leave commented-out code.
- **Errors:** Fail early with a clear message. Do not return error codes
  or `null` where the language has a better tool. Do not catch an error
  only to ignore it.
- **Structure:** Keep related code together. Put high-level code first
  and the details below it. Hide internal details behind a small
  interface.
- **Tests:** Tests follow the same rules. One test checks one behavior,
  and its name tells that behavior.
- **Language idioms:** Follow the idioms and the formatter of the
  language and of the project. The project's style wins over these rules.
- Test: could a new engineer read the change once and understand it? If
  no, rename or restructure before you finish.

## 6. Software Design

Use these principles to decide where new code goes and how parts
connect. Sections 2 and 3 still win: do not add layers, interfaces, or
patterns that the current task does not need. If the existing design
blocks a clean change, tell the engineer and propose a redesign. Do not
redesign without approval.

- **Separation of concerns:** Keep business logic apart from I/O, the
  user interface, the framework, and storage. Put side effects at the
  edges; keep the core logic pure and easy to test.
- **High cohesion, low coupling:** Code that changes together stays
  together. A module knows as little as possible about other modules.
- **Single responsibility:** A module or class has one reason to change.
- **Dependency direction:** Dependencies point toward stable, high-level
  policy. Core logic does not import from details such as the database
  or the HTTP layer.
- **Deep modules:** Prefer a simple interface over a lot of
  functionality. Do not make thin wrappers that only pass calls through.
- **Information hiding:** Hide data formats and internal decisions
  inside the module that owns them. Expose behavior, not internal state.
- **Composition over inheritance:** Use inheritance only for a true
  "is-a" relation. Otherwise compose small parts.
- **Make invalid states impossible:** Use types, enums, and constructors
  that do not allow bad data. Validate input once, at the boundary.
- **Immutability by default:** Do not change shared state unless it is
  necessary.
- **Explicit over implicit:** Pass dependencies in. Avoid global state,
  hidden configuration, and "magic" behavior.
- **Patterns:** Use a design pattern only when the problem has the shape
  that the pattern solves. Do not add a pattern for future needs (YAGNI).
- **Consistency:** Follow the architecture that the project already
  uses, even if you would design it differently.
- Test: is it clear where the next similar change would go, and could
  you test the core logic without a database or a network? If no,
  reconsider the design.
