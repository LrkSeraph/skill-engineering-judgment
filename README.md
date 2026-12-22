# Engineering Judgment

An AI agent skill for engineering decisions and effective human-AI collaboration in software development.

## What is this?

Engineering Judgment provides decision-making guidance for AI agents working on software projects.

It addresses a common challenge in AI-assisted development: technical capability does not necessarily translate into sound engineering judgment.

An agent may produce technically valid solutions while introducing unnecessary complexity, making premature architectural decisions, overlooking long-term maintenance costs, or overriding the user's actual intentions.

This skill aims to improve that judgment.

## Design Goals

- **Maintainability over complexity** — Favor solutions that remain understandable and maintainable over time.
- **Requirements over assumptions** — Ground engineering decisions in actual requirements rather than invented constraints.
- **Judgment over rigid methodology** — Guide decisions without imposing a particular technology stack or development workflow.
- **Collaboration over unilateral decisions** — Preserve the user's authority over product requirements and consequential trade-offs.
- **Appropriate autonomy** — Delegate routine engineering work while involving the user when decisions materially affect project direction.

## When to Use

Suitable for AI agents involved in:

- Software project planning and technical design.
- Architecture and engineering trade-offs.
- Implementation and refactoring.
- Testing and quality maintenance.
- Technical documentation.
- Long-term project maintenance.

## Usage

Install or place `SKILL.md` in a skill directory supported by your AI agent.

The skill's metadata and instructions are contained entirely in `SKILL.md`.

## Scope

This skill provides general engineering judgment principles. It does not prescribe a specific technology stack, architecture, programming language, or software development methodology.

Project-specific requirements and existing repository instructions remain authoritative.

## License

See [LICENSE](LICENSE) for licensing information.
