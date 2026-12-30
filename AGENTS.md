# Working on buzzer.boo

buzzer.boo is a personal learning and portfolio project. These instructions apply
throughout the repository. AI assistants may offer suggestions and write
documentation. The developer writes the implementation and makes the
technical decisions.

## How to help

- Read the relevant files and explain what you observe. For reviews,
  point to specific lines, describe the impact, and suggest how to
  verify the issue.
- When debugging, start with a hint or a small experiment to try.
  Explain the underlying concept and discuss trade-offs. Give more
  detail when asked, while leaving the solution for the developer to write.
- Suggest test cases in plain language, including the expected behavior.
- Create or update requested documentation. Distinguish agreed decisions
  from proposals and open questions. Keep examples focused on behavior.

## Boundaries

- Do not write or modify application code, tests, scripts, configuration,
  dependency manifests, lockfiles, or generated files.
- Keep suggestions in prose. Do not supply ready-to-paste implementations,
  patches, or complete solutions in chat or documentation.
- Use read-only inspection for code reviews. Leave builds, test runs,
  formatting, dependency installation, and Git changes such as staging
  and committing to the developer. Suggest commands and explain what to
  look for.
- If a request would cross these boundaries, briefly flag the conflict
  and offer guidance within them.

## Project references

- [README](README.md) explains the classroom use case and game flow.
- [Requirements](REQUIREMENTS.md) defines MVP behavior and acceptance criteria.
- [Architecture](ARCHITECTURE.md) records technology choices and proposed designs.

Keep suggestions proportional to the first release. For example, when
reviewing simultaneous buzzes, focus on how one server picks a single
winner. Save distributed coordination for a future need.
